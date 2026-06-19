# 13. Database Replication: Keeping Copies in Sync

## What is Replication?

Replication means keeping multiple copies of your data on multiple database servers. Like a newspaper that prints thousands of copies — the content is the same on every copy, but many people can read simultaneously without waiting for each other.

Why replicate?
1. **Availability**: If the primary database crashes, a replica takes over
2. **Read scaling**: Spread read queries across multiple servers
3. **Disaster recovery**: Data survives even if an entire data center burns down
4. **Low latency**: Keep copies geographically close to users

```
WITHOUT REPLICATION:

   All reads and writes
         |
         v
   +-------------+
   |  Database   |  <-- single point of failure
   |  (primary)  |      if this dies, system is down
   +-------------+

WITH REPLICATION:

   Writes
     |
     v
+----------+    replication    +----------+    +----------+
| Primary  | ----------------> | Replica 1| -> | Replica 2|
| (leader) |                   | (read)   |    | (read)   |
+----------+                   +----------+    +----------+
                                    ^               ^
                               Reads               Reads
```

---

## Single-Leader Replication (Master-Slave)

The most common pattern. One server is the **primary** (also called master or leader). It accepts all writes. One or more **replicas** (slaves, followers) copy data from the primary and serve reads.

```
SINGLE-LEADER REPLICATION

            WRITE (INSERT/UPDATE/DELETE)
                     |
                     v
            +------------------+
            |    Primary DB    |
            |   (Read+Write)   |
            +------------------+
                 |         |
           replication  replication
           (async)      (async)
                 |         |
         +--------+       +--------+
         |Replica1|       |Replica2|
         |(Read)  |       |(Read)  |
         +--------+       +--------+
              ^                ^
              |                |
           READ              READ
```

### How Replication Works Internally

When you write to the primary, it:
1. Executes the write locally
2. Records the change in a **replication log** (write-ahead log, binlog, etc.)
3. Replicas connect to the primary and stream this log
4. Replicas apply changes from the log to their own storage

```
REPLICATION LOG FLOW

Primary:
  [Write: UPDATE users SET name='Bob' WHERE id=1]
         |
         v
  [WAL/Binlog entry written]  <-- durability + replication
         |
  [Change applied to primary storage]

Replica:
  [Streams WAL/Binlog from primary]
         |
         v
  [Applies same change to replica storage]
         |
         v
  [Data now matches primary... with a slight lag]
```

---

## Replication Lag: The Fundamental Problem

Asynchronous replication introduces **replication lag** — the delay between a write on the primary and that write appearing on replicas. Usually milliseconds to seconds. Sometimes, under heavy load, minutes.

### Why Lag Matters

```
REPLICATION LAG PROBLEM

Time 0ms:   User Alice writes "I changed my username to Alice2"
            -> Primary: username = Alice2

Time 5ms:   Alice immediately visits her profile page
            -> Read goes to Replica 1
            -> Replica 1 hasn't received the update yet!
            -> Replica 1 shows: username = Alice (OLD!)

Time 500ms: Replica finally applies the update
            -> username = Alice2 on replica
```

Alice sees her old username right after changing it. This is **stale read** — reading data that's out of date because the replica hasn't caught up.

### Stale Read Scenarios

```
STALE READ SCENARIOS

Scenario 1: The Phantom Delete
  User deletes their account
  -> Primary: user deleted
  -> User clicks on another page
  -> Read hits replica (still has the user!)
  -> Shows deleted user data!

Scenario 2: The Invisible Post
  User creates a tweet
  -> Primary: tweet exists
  -> User refreshes feed
  -> Read hits replica (tweet not there yet!)
  -> User thinks post failed, clicks again
  -> Creates DUPLICATE post!

Scenario 3: The Counter Lies
  Admin updates product inventory: 10 -> 0 (sold out)
  -> Primary: stock = 0
  -> Customer reads from replica: stock = 10
  -> Customer adds to cart, tries to buy...
  -> Oversold!
```

---

## Read-Your-Writes Consistency

**Read-your-writes** (also called read-your-own-writes) guarantees that after you write something, you will always read your own write back — even if other users might still see the old value.

### Implementation Strategies

**Strategy 1: Route reads to primary after user's own writes**
```
If request is from the user who just wrote:
   -> Route read to primary (always up to date)
If request is from someone else:
   -> Route to replica (might be stale, but that's ok)

Implementation: Track which users wrote recently (Redis: user_id -> last_write_timestamp)
               If user wrote in last 60 seconds -> primary
               Otherwise -> replica
```

**Strategy 2: Route writes and subsequent reads to same replica**
```
User's session is "sticky" to one replica after a write
-> Their reads always go to that same replica
-> Replica lag only affects them if that replica is far behind
Problem: load balancing is uneven
```

**Strategy 3: Read from primary for user's own profile data**
```
Reading other users' data -> replica
Reading your own profile -> primary
Simple rule, but increases primary read load
```

---

## Multi-Leader Replication

Multiple servers can accept writes. Each leader replicates to other leaders.

```
MULTI-LEADER REPLICATION

     US Data Center              EU Data Center
   +------------------+        +------------------+
   |   Leader-US      |<------>|   Leader-EU      |
   |  (accepts writes)|        |  (accepts writes)|
   +------------------+        +------------------+
         |                              |
    [Replica]                      [Replica]
    [Replica]                      [Replica]

User in US writes to Leader-US
User in EU writes to Leader-EU
Leaders sync changes with each other
```

### The Write Conflict Problem

The core challenge: two leaders accept conflicting writes simultaneously.

```
WRITE CONFLICT EXAMPLE

T=0ms: User Alice updates her bio to "I love cats"
       -> Goes to Leader-US

T=0ms: User Alice also has an app tab open in EU
       -> Her slow connection sends the same field update
       -> "I love dogs" -> Goes to Leader-EU

T=100ms: Leaders sync. NOW WHAT?

Leader-US says bio = "I love cats"
Leader-EU says bio = "I love dogs"

Which one wins? The system doesn't know!
```

### Conflict Resolution Strategies

| Strategy | How It Works | Problem |
|----------|-------------|---------|
| Last-Write-Wins (LWW) | Higher timestamp wins | Clock skew means arbitrary winner |
| Primary wins | One leader is "master of masters" | Defeats the purpose of multi-leader |
| Merge | Combine both values | How do you merge "cats" and "dogs"? |
| Custom resolution | Application code decides | Complex, error-prone |
| Conflict-free data types (CRDT) | Math-based data structures that merge deterministically | Only works for certain data types |

**Real talk**: Multi-leader replication is complex and should be avoided unless you have a specific need (multiple geographic data centers that must accept local writes).

---

## Leaderless Replication (Dynamo-Style)

No single leader. Any node can accept writes. Consistency is achieved through quorums.

This is the model used by Amazon DynamoDB (internally), Cassandra, Riak, and Voldemort.

```
LEADERLESS REPLICATION

     Node 1     Node 2     Node 3
   (Replica)  (Replica)  (Replica)
       |           |           |
       +-----------+-----------+
              All equal!
              Any node can be written to or read from

Write: Must succeed on W nodes (write quorum)
Read:  Must succeed on R nodes (read quorum)
Total nodes: N

For consistency: W + R > N
Common setup: N=3, W=2, R=2 (quorum reads and writes)
```

### Quorum Reads and Writes

```
QUORUM EXAMPLE (N=3, W=2, R=2)

WRITE "username=Alice":
  Client writes to all 3 nodes in parallel
  Wait for W=2 nodes to confirm
  Node 1: OK     \
  Node 2: OK      > 2 confirmations -> WRITE SUCCESS
  Node 3: timeout/

READ "username":
  Client reads from all 3 nodes in parallel
  Wait for R=2 responses
  Node 1: Alice (version 5)  \
  Node 2: Alice (version 5)   > Compare versions -> return Alice v5
  Node 3: (timeout)          /

Why does this work?
  W + R > N  =>  2 + 2 > 3
  Write quorum and read quorum MUST overlap by at least 1 node
  That overlapping node has the latest write
  -> Reads always see the latest write
```

### Handling Staleness in Leaderless Systems

If a node misses a write (was down), it will have stale data. Two mechanisms fix this:

**Read Repair**: During a read, if the client sees different versions from different nodes, it writes the latest version back to the stale nodes. Fixes staleness lazily.

**Anti-Entropy**: Background process that compares nodes and copies missing data. Uses Merkle trees to efficiently identify differences.

---

## Synchronous vs Asynchronous Replication

### Synchronous Replication

Write is not confirmed to the client until at least one replica has confirmed it.

```
SYNCHRONOUS REPLICATION

Client -> Primary: "INSERT user Alice"
Primary: Writes locally
Primary -> Replica: "Please apply: INSERT user Alice"
Replica: Applies and responds "done"
Primary -> Client: "Write confirmed!"

Timeline:
Client   |--writes-->|<--confirmed--|
Primary  |--write----|--replicate-->|<--ack--|
Replica               |<--replicate--|--ack->|

Total write time = local write time + network round trip to replica
```

**Guarantee**: If primary crashes immediately after confirming the write, the replica still has the data. No data loss.

**Cost**: Every write waits for at least one replica. If the replica is slow or the network is bad, all writes slow down.

### Asynchronous Replication

Write is confirmed as soon as the primary writes it locally. Replicas catch up later.

```
ASYNCHRONOUS REPLICATION

Client -> Primary: "INSERT user Alice"
Primary: Writes locally
Primary -> Client: "Write confirmed!"  (replica not yet involved)
Primary -> Replica: "Oh by the way, here's the update" (background)

Timeline:
Client   |--writes-->|<--confirmed--|
Primary  |--write----|
Replica               |<----------- LAG -------->|--applied--|

Total write time = just local write time (FAST)
```

**Guarantee**: If primary crashes before replicating, that write is LOST. Replica becomes the new primary and doesn't have the last few writes.

**Trade-off**: Faster writes, but potential data loss on primary crash.

### Which to Use?

| Setting | Recommendation |
|---------|---------------|
| Financial data | Synchronous (no data loss acceptable) |
| User sessions | Async (losing a session is annoying, not catastrophic) |
| Analytics events | Async (losing a click event is fine) |
| Medical records | Synchronous |
| Social media posts | Async |
| Payment records | Synchronous, ideally with 2+ sync replicas |

Most databases default to async but allow you to configure sync for specific replicas.

---

## Failover: When the Primary Dies

When the primary crashes, a replica must become the new primary. This is called **failover**.

```
FAILOVER PROCESS

Step 1: Primary goes down
+----------+           +----------+    +----------+
| Primary  |  X (dead) | Replica 1|    | Replica 2|
+----------+           +----------+    +----------+

Step 2: Detect failure (health checks, heartbeat timeout)
           Orchestrator detects primary is unresponsive after ~30 seconds

Step 3: Elect a new primary
           Most up-to-date replica elected (Replica 1 had less lag)

Step 4: Reconfigure
+----------+           +----------+    +----------+
| Old      |           | NEW      |    |          |
| Primary  |           | Primary  |<---| Replica 2|
| (dead)   |           | (Replica1)|   +----------+
+----------+           +----------+
                            ^
                    All writes go here now

Step 5: Old primary comes back
           Joins as a replica, syncs from new primary
```

### Failover Problems

**Split-brain**: Both old and new primary think they're the primary and accept writes. Writes diverge. Extremely dangerous — can cause data loss or corruption. Solution: fencing — ensure the old primary cannot write (network isolation, killing the process).

**Lost writes with async replication**: If the primary crashes before some writes replicate, those writes are gone. The new primary may have a different history. Solution: sync replication for critical data, or accept the trade-off.

**False failover**: Network blip makes the primary appear dead. Failover triggers. Then both primary and new primary are alive. Split-brain! Solution: longer timeout before failover, robust health checks, quorum-based failover decisions.

---

## PostgreSQL WAL-Based Replication

PostgreSQL uses its Write-Ahead Log (WAL) for replication.

```
POSTGRESQL WAL REPLICATION

Primary Server:
+-------------------------+
| WAL (Write-Ahead Log)   |
|  - Every change logged  |
|  - Before applied to DB |
|  - Crash recovery       |
+-------------------------+
         |
    WAL streaming
         |
         v
Replica Server:
+-------------------------+
| WAL Receiver            |
|  Applies WAL entries    |
|  to its own storage     |
+-------------------------+

Streaming replication: near-real-time (milliseconds lag)
Logical replication: replicate specific tables, supports version upgrades
```

PostgreSQL supports:
- **Physical replication**: Byte-for-byte copy of the data files (must be same PostgreSQL version, same architecture)
- **Logical replication**: Row-level changes (INSERT/UPDATE/DELETE) streamed; supports different schema versions, cross-platform

---

## MySQL Binlog Replication

MySQL uses the Binary Log (binlog) for replication.

```
MYSQL BINLOG REPLICATION

Primary:
+------------------+
|  Binary Log      |
|  (binlog)        |
|  Records all     |
|  DML statements  |
+------------------+
         |
    Binlog dump thread
         |
         v
Replica:
+------------------+    +------------------+
|   I/O Thread     |    |   SQL Thread     |
|  Reads binlog    |--->|  Applies events  |
|  from primary    |    |  to replica DB   |
+------------------+    +------------------+
         |
    Relay Log
    (local copy of binlog)
```

**GTID (Global Transaction ID)**: MySQL 5.6+ assigns each transaction a unique ID. Replicas track which GTIDs they've applied. Makes failover much easier — new primary doesn't need to know binlog file position, just the GTID.

---

## How Instagram Handles Replication for Billions of Photos

Instagram's architecture at scale:

```
INSTAGRAM REPLICATION ARCHITECTURE

PostgreSQL (user data, social graph):
Primary -> 1 synchronous replica (HA) + 5 async replicas (read scaling)

Cassandra (feed, activity, direct messages):
N=3, W=1 (async write), R=1 (fast reads)
Background anti-entropy for consistency

Photos/Videos:
Not in database! Stored on distributed filesystem (similar to HDFS)
Metadata (location, owner) in PostgreSQL
Binary files in object storage (CDN-backed)

Geographic distribution:
Multiple PostgreSQL clusters per region
Cross-region async replication for disaster recovery
```

Key insight: Instagram uses different replication strategies for different data types based on consistency vs availability requirements.

---

## Summary: Replication Model Comparison

| Model | Leaders | Write Target | Read Options | Conflict Possible? | Best For |
|-------|---------|-------------|-------------|-------------------|----------|
| Single-leader | 1 | Primary only | Primary or replicas | No (single writer) | Most web apps |
| Multi-leader | Multiple | Any leader | Any leader or replica | YES | Multi-DC active-active |
| Leaderless | None (all equal) | Any node (quorum) | Any node (quorum) | YES (concurrent writes) | High availability, NoSQL |

---

## 🤖 AGENT DISCUSSION

**Junior**: If replication lag is usually milliseconds, why does it matter?

**Senior**: Because applications do things immediately after writes. "User updates their username, gets redirected to their profile, profile shows old name" — that's a broken user experience happening in milliseconds. In e-commerce, "user buys last item in stock, inventory shows sold out on primary, replica still shows 1 in stock, second user buys it" — now you've oversold. Milliseconds of lag, real business consequences.

**Junior**: How do I know if my replica is falling behind?

**Senior**: Monitor replication lag — it's a standard metric. In PostgreSQL: `SELECT now() - pg_last_xact_replay_timestamp() AS replication_delay;` on the replica. In MySQL: `SHOW SLAVE STATUS\G` shows Seconds_Behind_Master. Set up alerts: if lag exceeds 5 seconds, investigate. If it exceeds 60 seconds, your replica isn't keeping up and you need to reduce load on the primary or increase replica resources.

**Junior**: When should I use multi-leader replication?

**Senior**: Basically only when you have multiple geographic data centers that each need to accept writes with low latency — "active-active multi-region." The canonical example: a global SaaS product where US users must write to a US data center and EU users to an EU data center, and neither can have the 100ms+ round trip to the other continent on every write. The trade-off is conflict resolution complexity. Most systems don't need this — a single leader with read replicas in each region handles most cases.

**Junior**: How does Cassandra decide which version of data is correct during a read?

**Senior**: Cassandra uses timestamps with a "last-write-wins" strategy. Every write has a timestamp (usually the client's clock). When a read gets responses from multiple nodes with conflicting data, the highest timestamp wins. The coordinator also does "read repair" — writes the winning value back to nodes that had older data. The weakness is clock skew: if one server's clock is 2 minutes ahead, it will always "win" regardless of write order. Cassandra mitigates this with hybrid logical clocks.

**Junior**: What is a "read replica" vs a "standby replica"?

**Senior**: A read replica is actively serving reads — it's in the traffic path, handling SELECT queries to offload the primary. A standby replica (hot standby or warm standby) is kept synchronized but not serving user traffic — it exists only for failover. Cold standby means the replica is kept up to date but isn't running — you'd restore from backup and start it when needed. Hot standby is ready to take over in seconds; warm standby takes minutes; cold standby takes hours.

**Junior**: If I use N=3, W=2, R=2 quorum, can I still get stale reads?

**Senior**: If all nodes are up and healthy, no — W + R > N guarantees overlap. But in practice, "sloppy quorums" exist. If a node is slow, the client might time out and use a different node. During network partitions, nodes might accept "hinted handoffs" — writes that go to a temporarily available node meant for a down node. After the node recovers, the hints are delivered. But during that window, reads might miss the write. This is why Cassandra calls itself "eventually consistent" — under partitions, you can get stale reads even with quorum.

**Junior**: How long does MySQL failover take?

**Senior**: With manual failover: however long it takes a human to notice, decide, and execute — could be 30 minutes. With automated tools like Orchestrator or MHA (Master High Availability): 30-90 seconds typically. The bottleneck is the detection delay — you don't want to failover on a 5-second network blip, so you wait 30-60 seconds to confirm the primary is truly dead. AWS RDS Multi-AZ automates this and typically fails over in 60-120 seconds. Aurora is faster — 30-60 seconds — because replicas share the same storage layer.

**Junior**: What is "semi-synchronous replication" in MySQL?

**Senior**: A middle ground between fully synchronous and asynchronous. The primary waits for at least ONE replica to confirm it received the write before acknowledging to the client. But "received" doesn't mean "applied" — the replica has written to its relay log but may not have executed it yet. This guarantees no data loss on primary crash (the write is on at least one replica) but doesn't guarantee the replica can immediately serve the latest data. MySQL calls this "semi-sync." PostgreSQL's `synchronous_commit = remote_write` does something similar.

**Junior**: What is the difference between logical and physical replication in PostgreSQL?

**Senior**: Physical replication copies the raw binary changes to data files — it's essentially streaming the WAL byte-for-byte. The replica is a byte-for-byte copy of the primary, even including table bloat and dead rows. Must be the same PostgreSQL major version and platform. Logical replication streams row-level changes — INSERT, UPDATE, DELETE with actual data values. Allows: different PostgreSQL versions between primary and replica, replicating only specific tables, cross-platform replication, and transformation during replication. Logical is more flexible; physical is simpler and has less overhead.

**Junior**: Can I use replication to do zero-downtime database upgrades?

**Senior**: Yes, and this is one of the best reasons for replication. Setup: create a replica running the new PostgreSQL version using logical replication. Let it catch up. Switch your application to read from the new replica while still writing to the old primary. Then do a brief cutover — point writes at the new version server. Rollback is possible by keeping the old primary running. Companies like GitHub and Shopify have used this pattern to upgrade PostgreSQL versions on billions-of-row tables with zero downtime.

**Junior**: What's the difference between a replica and a backup?

**Senior**: A replica is a live, continuously synchronized copy for availability and read scaling — it's usable as a database right now. A backup is a point-in-time snapshot of data for disaster recovery — typically not a running database, stored as files. You need both. Replicas protect against server failure (if primary dies, replica takes over). Backups protect against data corruption or accidental deletion (if you accidentally DROP TABLE, the replica also drops it immediately — but your backup from yesterday still has it). Never use replicas as your backup strategy.

**Junior**: What happens if a replica falls so far behind that it can never catch up?

**Senior**: This is called "replica divergence." Causes: heavy write load on primary exceeding replica apply speed, slow I/O on replica, network congestion. Symptoms: replication lag keeps growing, never stabilizing. Solutions: increase replica hardware (CPU, I/O), reduce write load on primary (cache more, batch writes), or resync the replica from scratch (take a snapshot of the primary and restore it, then reconnect the replica). In MySQL, you use `STOP SLAVE; RESET SLAVE; START SLAVE;` after restoring from backup. It's painful but sometimes necessary.

**Junior**: What is a "replication slot" in PostgreSQL?

**Senior**: A replication slot is PostgreSQL's mechanism to ensure the primary doesn't delete WAL files that a replica still needs. Without slots, if a replica goes down for a few hours, the primary might overwrite old WAL files (configured by wal_keep_size). When the replica reconnects, it needs WAL that's been deleted — it's broken. A replication slot tells the primary "don't delete WAL until replica X has consumed it." The danger: if a replica is gone a long time, WAL accumulates on the primary and can fill the disk. Monitor slot lag and set a maximum WAL retention limit.

**Junior**: How does AWS Aurora's replication differ from standard MySQL?

**Senior**: Aurora separates storage from compute. Instead of each replica having its own copy of the data, all Aurora instances (primary + up to 15 replicas) share the same distributed storage layer. Writes go to the storage layer once — not replicated to each replica individually. Replicas only need to apply metadata changes, not actual data. This means Aurora replica lag is typically under 100ms regardless of write volume, whereas standard MySQL replicas can fall behind under heavy writes. Failover is also faster because any replica already has the data.

**Junior**: What is a "cascading replica" setup?

**Senior**: Instead of all replicas connecting directly to the primary, replicas can replicate from other replicas. Primary -> Replica A -> Replica B -> Replica C. This reduces load on the primary (only one replication connection) and allows geographic distribution (Replica A in US, B in EU which replicates from A). The trade-off is increased lag at each hop. In PostgreSQL, this is called "cascaded replication." Use it when you have 5+ replicas and the primary is starting to feel the overhead of sending WAL to all of them.

**Junior**: How does Instagram handle the case where a user posts a photo and their friend doesn't see it for 5 minutes?

**Senior**: This is acceptable eventual consistency for social media. Instagram uses Cassandra for the activity feed with asynchronous replication. When you post, a message goes into a queue (Kafka). Async workers fan out the post to your followers' feeds. Followers in the same region see it in seconds; cross-region might take longer. This is intentional — eventual consistency is the right trade-off here. Compare to a bank: if you deposit $1000 and your balance doesn't update for 5 minutes, that's catastrophic. Different applications, different consistency requirements.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

**Q1: What is database replication and what problems does it solve?**

**A**: Replication maintains multiple copies of data across multiple servers. It solves three main problems: (1) Availability — if the primary fails, a replica takes over, minimizing downtime. (2) Read scaling — read traffic distributed across multiple replicas while writes go to one primary. (3) Disaster recovery — geographic replicas survive data center failures. The trade-off is complexity: you now manage multiple servers, deal with replication lag, and must handle failover scenarios.

---

**Q2: Explain the difference between synchronous and asynchronous replication. When would you use each?**

**A**: Synchronous: the primary waits for at least one replica to confirm before acknowledging the write to the client. Zero data loss on primary failure, but higher write latency. Asynchronous: the primary confirms the write immediately after writing locally; replicas catch up in the background. Lower write latency but risk of data loss if the primary fails before replication. Use synchronous for financial transactions, healthcare records, or any data where loss is unacceptable. Use asynchronous for most web applications where losing a few seconds of data is tolerable in exchange for lower latency.

---

**Q3: What is replication lag and how do you handle it?**

**A**: Replication lag is the delay between a write on the primary and that write appearing on replicas. Causes: async replication, slow network, heavy write load. Consequences: stale reads, the "read-your-writes" problem. Solutions: (1) Read from primary for latency-sensitive reads (own profile data). (2) Track write timestamps in application; route reads to primary for N seconds after user's last write. (3) Increase replica resources to keep up with primary. (4) Monitor lag as a metric and alert on high values. (5) Use sync replication for critical data.

---

**Q4: What is the "read-your-writes" consistency guarantee and how is it implemented?**

**A**: Read-your-writes guarantees that after a user writes data, they will always read back their own write — even if other users might see stale data. Implementations: (1) After a user writes, set a Redis key with their user ID and a TTL. For N seconds after, route that user's reads to the primary. (2) Sticky sessions — route a user's requests to the same replica after a write. (3) For specific resources (own profile), always read from primary. The right approach depends on how critical fresh reads are versus the extra load on the primary.

---

**Q5: What is a split-brain in database replication and how do you prevent it?**

**A**: Split-brain occurs during failover when both the old primary and the new primary are running and accepting writes simultaneously. Result: divergent data that's impossible to automatically merge. Prevention: (1) Fencing — ensure the old primary cannot write (network isolation, STONITH - shoot the other node in the head). (2) Quorum-based election — new primary only elected if a majority of nodes agree. (3) Distributed lock service (ZooKeeper, etcd) to coordinate who is the primary. (4) AWS RDS Multi-AZ uses shared storage — old primary can't write because it loses access to the storage volume.

---

**Q6: Explain quorum reads and writes in leaderless replication.**

**A**: In a leaderless system with N replicas, W is the write quorum (minimum nodes that must confirm a write) and R is the read quorum (minimum nodes that must respond to a read). For consistency, W + R > N must hold. Example: N=3, W=2, R=2. A write succeeds when 2/3 nodes confirm. A read succeeds when 2/3 nodes respond. Since W + R = 4 > N = 3, the write quorum and read quorum must overlap by at least 1 node — that overlapping node always has the latest data, ensuring reads see recent writes. Tuning: W=3, R=1 (strong consistency, slow writes) vs W=1, R=3 (fast writes, slower reads).

---

**Q7: How does PostgreSQL streaming replication work?**

**A**: PostgreSQL uses its Write-Ahead Log (WAL) for replication. Every change is first written to the WAL before being applied to the actual data files. The replica connects to the primary via a `walreceiver` process and starts receiving WAL from a specific Log Sequence Number (LSN). The primary's `walsender` process streams WAL records to the replica in near-real-time. The replica's `walreceiver` writes to its own WAL, then the `startup` process applies the WAL to the replica's data files. This is physical (binary) replication — the replica is a byte-for-byte copy. Lag is typically milliseconds on a good network.

---

**Q8: What is the difference between multi-leader and leaderless replication?**

**A**: Multi-leader has multiple designated leaders — each can accept writes, and leaders replicate to each other and to their own followers. Write conflicts occur when two leaders accept conflicting writes on the same record simultaneously. Used in active-active multi-datacenter setups. Leaderless has no designated leaders — any node can accept writes, and consistency is achieved through quorums. All nodes are equal. Used in systems like Cassandra and DynamoDB. Both face write conflicts but handle them differently: multi-leader often detects conflicts at sync time, leaderless resolves conflicts using timestamps or merge functions during reads.

---

**Q9: How would you design a zero-downtime failover for a PostgreSQL database?**

**A**: Use a HA setup: primary + 1 synchronous replica (no data loss) + 1+ async replicas (for reads). Use Patroni (or AWS RDS Multi-AZ) to automate failover. Process: (1) Health check detects primary failure (3 consecutive failures over 30 seconds). (2) Patroni uses distributed consensus (etcd/ZooKeeper) to elect new primary — prevents split-brain. (3) Synchronous replica promoted to primary. (4) Application connection string points to a VIP (virtual IP) or Route 53 health-check endpoint that automatically updates. (5) Old primary, when recovered, demotes itself to replica and resyncs. Total downtime: 30-60 seconds for detection + promotion.

---

**Q10: How does replication help with disaster recovery, and what are its limitations?**

**A**: Replication helps with: hardware failures (shard/server dies — another takes over), single data center failures (geographic replica in another region survives), and read capacity (geo-distributed replicas serve local reads). Limitations: (1) Replication does NOT protect against accidental data deletion — if you run `DELETE FROM users`, all replicas apply it within milliseconds. (2) Replication does NOT protect against data corruption — corrupt data replicates to all replicas. (3) Async replication means recent writes might be lost on primary failure. Complete disaster recovery requires: replication + point-in-time backups + regular restore testing.
