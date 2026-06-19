# 16. Consistent Hashing: The Ring That Changed Distributed Systems

## The Problem: Traditional Hashing Breaks When Servers Change

Imagine you have a distributed cache with 4 servers. You need to decide which server stores each key. Simple approach: modulo hashing.

```
SIMPLE MODULO HASHING

4 servers: S0, S1, S2, S3

Formula: server = hash(key) % 4

Key "user:123"  -> hash = 9876543  -> 9876543 % 4 = 3  -> goes to S3
Key "user:456"  -> hash = 7654321  -> 7654321 % 4 = 1  -> goes to S1
Key "user:789"  -> hash = 5432109  -> 5432109 % 4 = 1  -> goes to S1
Key "photo:001" -> hash = 1234567  -> 1234567 % 4 = 3  -> goes to S3
```

This works perfectly... until a server is added or removed.

```
DISASTER: ADDING A SERVER

Before (4 servers): server = hash(key) % 4
After  (5 servers): server = hash(key) % 5

Key "user:123"  -> hash = 9876543  -> 9876543 % 5 = 3  -> S3 (same, ok)
Key "user:456"  -> hash = 7654321  -> 7654321 % 5 = 1  -> S1 (same, ok)
Key "user:789"  -> hash = 5432109  -> 5432109 % 5 = 4  -> S4 (DIFFERENT!)
Key "photo:001" -> hash = 1234567  -> 1234567 % 5 = 2  -> S2 (DIFFERENT!)

When we change from 4 to 5 servers:
~80% of ALL keys map to different servers!

The cache that was full of data is now useless.
Every request that mapped to a different server misses the cache.
All those missed requests hit the database.
Database gets overwhelmed.
SYSTEM GOES DOWN.
```

This is the fundamental problem consistent hashing solves: **how to add or remove servers while moving as little data as possible.**

---

## The Consistent Hashing Ring

### The Core Idea

Instead of a linear hash space (0 to some max), think of the hash space as a **ring** (circle) that wraps around.

```
THE HASH RING

        0
       / \
    360   45
    |       |
   315     90
    |       |
    270---225---180---135
    
Hash space: 0 to 360 (conceptually; real implementations use 0 to 2^32 or 2^64)
```

### Mapping Servers onto the Ring

Hash each server's name/IP to a position on the ring. Each server "owns" the arc of the ring from its position clockwise to the next server.

```
4 SERVERS ON THE RING

hash("Server0") = 45   -> placed at position 45
hash("Server1") = 135  -> placed at position 135
hash("Server2") = 225  -> placed at position 225
hash("Server3") = 315  -> placed at position 315

          S0 (45)
         /        \
    S3(315)       S1(135)
         \        /
          S2 (225)

S0 owns: 315 -> 45 (wrapping around 0)
S1 owns: 45  -> 135
S2 owns: 135 -> 225
S3 owns: 225 -> 315
```

### Mapping Keys onto the Ring

Hash each key using the same hash function. The key belongs to the **first server you encounter going clockwise** from the key's position.

```
KEY PLACEMENT ON THE RING

hash("user:123")  = 90   -> goes clockwise -> hits S1(135) -> S1 owns it
hash("user:456")  = 180  -> goes clockwise -> hits S2(225) -> S2 owns it
hash("photo:001") = 270  -> goes clockwise -> hits S3(315) -> S3 owns it
hash("config:A")  = 350  -> goes clockwise -> wraps to 0, hits S0(45) -> S0 owns it

          S0 (45)
         /        \
[config:A=350]   [user:123=90]
    S3(315)           S1(135)
[photo:001=270]  [user:456=180]
         \        /
          S2 (225)

Visual:
    0 ----45(S0)----135(S1)----225(S2)----315(S3)----360/0
                |          |           |           |
           [user:123]  [user:456]  [photo:001] [config:A]
           (90, goes     (180)       (270)       (350)
            to S1)
```

---

## Adding a Server: Only 1/N Keys Move

Now add a new server S4. Hash it to position 90.

```
ADDING SERVER S4 AT POSITION 90

Before:
    0 ----45(S0)----135(S1)----225(S2)----315(S3)----360/0

After:
    0 ----45(S0)----90(S4)----135(S1)----225(S2)----315(S3)----360/0

What changes?
- S4 is inserted between S0 (45) and S1 (135)
- S4 now owns: 45 -> 90

Keys that were owned by S1 in range 45-90 now move to S4.
All other keys stay where they were!

user:123 (hash=90) -> was S1's, now S4's  [MOVED]
All other keys: UNCHANGED

Only 1 server's worth of data moved out of 4 servers.
Roughly 1/N = 1/4 = 25% of data moves (actually less in this example)
```

```
REMOVING A SERVER: S2 FAILS

Before:
    0 ----45(S0)----90(S4)----135(S1)----225(S2)----315(S3)----360/0

After S2 removed:
    0 ----45(S0)----90(S4)----135(S1)----315(S3)----360/0

What changes?
- S2's data (range 135-225) moves to the NEXT server clockwise: S3
- S3 now owns: 135 -> 315
- All other servers unchanged

Only S2's data moves (1/N of total data).
```

Compare this to modulo hashing: removing one server from N=5 to N=4 would move ~80% of all data. Consistent hashing moves only 1/N ≈ 20%.

---

## Virtual Nodes: Solving Uneven Distribution

### The Problem

With real servers, the ring might not be evenly distributed:

```
UNEVEN RING DISTRIBUTION

hash("Server0") = 10
hash("Server1") = 15    <- very close to S0!
hash("Server2") = 200
hash("Server3") = 205   <- very close to S2!

          (10)S0-(15)S1
         /               \
(205)S3                    \
         \               (200)S2
          S3--------------/

S0 and S1 each own ~5% of the ring
S2 and S3 each own ~45% of the ring!

S2 and S3 are overloaded; S0 and S1 are nearly idle.
```

### The Solution: Virtual Nodes (Vnodes)

Instead of mapping each physical server to one point on the ring, map each physical server to **multiple points** on the ring. These multiple points are called "virtual nodes" or "vnodes."

```
VIRTUAL NODES (VNODES)

Each physical server gets N virtual nodes on the ring:

hash("Server0-vnode1") = 10
hash("Server0-vnode2") = 100
hash("Server0-vnode3") = 190
hash("Server0-vnode4") = 280

hash("Server1-vnode1") = 45
hash("Server1-vnode2") = 135
hash("Server1-vnode3") = 225
hash("Server1-vnode4") = 315

Ring with 2 servers, 4 vnodes each:
                 S0-v1(10)
                /         \
   S0-v4(280)    S1-v1(45)
       |                   |
   S1-v4(315)   S0-v2(100)
       |                   |
   S0-v3(190)   S1-v2(135)
                \         /
                 S1-v3(225)

Data is now spread evenly even with just 2 physical servers.
```

### How Many Vnodes?

More vnodes = better distribution but more memory for the ring metadata.

| Vnodes per server | Distribution | Ring size (100 servers) |
|-------------------|-------------|------------------------|
| 1 | Poor | 100 entries |
| 100 | Good | 10,000 entries |
| 150-200 | Excellent | 15,000-20,000 entries |
| 1000 | Diminishing returns | 100,000 entries |

Cassandra defaults to 256 vnodes per node. DynamoDB uses a similar mechanism internally. For most systems, 100-200 vnodes provides excellent distribution with manageable overhead.

```
BENEFIT OF VNODES DURING SERVER FAILURE

4 servers, 4 vnodes each = 16 ring positions

Server 3 fails:
  S3-vnode1 (at pos 50)   -> nearest successor takes over
  S3-vnode2 (at pos 150)  -> nearest successor takes over
  S3-vnode3 (at pos 250)  -> nearest successor takes over
  S3-vnode4 (at pos 350)  -> nearest successor takes over

S3's load is spread across ALL remaining servers,
not just the server clockwise from S3!

With 1 vnode per server:
  S3 fails -> all its data goes to 1 server -> that server gets +33% load

With 4 vnodes per server:
  S3 fails -> load spread across 3 servers -> each gets +~11% load
              (each server picks up 1-2 of S3's vnodes)
```

---

## Consistent Hashing in Caches

### Cache Distribution

Memcached and Redis Cluster use consistent hashing to distribute cache keys across multiple cache nodes.

```
CACHE CLUSTER WITH CONSISTENT HASHING

3 Redis nodes: R1, R2, R3

hash("user:profile:123") -> lands on R2
hash("product:list:456") -> lands on R1
hash("session:789abc")   -> lands on R3

Request for "user:profile:123" -> route to R2 -> cache hit (or miss -> DB)

Add R4:
  hash("R4") -> position on ring
  ~25% of R1/R2/R3's keys "migrate" to R4
  
  But in caches, migration = gradual expiry, not active data movement.
  Keys that were on old nodes will miss once, fetch from DB, 
  then cache on the new node. The ring adjusts naturally.
```

### Client-Side Consistent Hashing

Applications can implement consistent hashing themselves:

```python
import hashlib
import bisect

class ConsistentHashRing:
    def __init__(self, nodes=None, vnodes=150):
        self.vnodes = vnodes
        self.ring = {}        # position -> node
        self.sorted_keys = [] # sorted positions
        
        if nodes:
            for node in nodes:
                self.add_node(node)
    
    def _hash(self, key):
        return int(hashlib.md5(key.encode()).hexdigest(), 16)
    
    def add_node(self, node):
        for i in range(self.vnodes):
            vnode_key = f"{node}-vnode{i}"
            position = self._hash(vnode_key)
            self.ring[position] = node
            bisect.insort(self.sorted_keys, position)
    
    def remove_node(self, node):
        for i in range(self.vnodes):
            vnode_key = f"{node}-vnode{i}"
            position = self._hash(vnode_key)
            del self.ring[position]
            self.sorted_keys.remove(position)
    
    def get_node(self, key):
        if not self.ring:
            return None
        position = self._hash(key)
        # Find first server position >= key position
        idx = bisect.bisect(self.sorted_keys, position)
        if idx == len(self.sorted_keys):
            idx = 0  # Wrap around to first server
        return self.ring[self.sorted_keys[idx]]
```

---

## Consistent Hashing in Load Balancers

Load balancers use consistent hashing for "sticky" routing without traditional session affinity.

```
LOAD BALANCER WITH CONSISTENT HASHING

Application: video streaming (each server has different video segments cached)

hash(client_ip) -> always routes client to same server
                   even as servers come and go

Before (3 servers):
  Client 192.168.1.1 -> Server A (server A caches their recent videos)
  
Server B added:
  Client 192.168.1.1 -> might route to Server B if their hash lands in B's new arc
  But only ~25% of clients are re-routed, not all of them
  Server A's cache for the other 75% of clients remains valid
  
Traditional round-robin: add a server -> all sticky sessions broken
Consistent hashing: add a server -> only 1/N sessions re-routed
```

---

## Cassandra's Use of Consistent Hashing

Cassandra uses consistent hashing to distribute data across its nodes. Each node is assigned a range of "tokens" — these are positions on the consistent hashing ring.

```
CASSANDRA TOKEN RING

5 Cassandra nodes with tokens:

Node A: token 0
Node B: token 20
Node C: token 40
Node D: token 60
Node E: token 80

Ring (0-100):
   A(0)---B(20)---C(40)---D(60)---E(80)---[back to A]

Data with partition key hashing to 25 -> between B(20) and C(40)
-> stored on C (first node clockwise from 25)

WITH REPLICATION FACTOR 3:
  Data stored at C, D, and E (three consecutive nodes)
  So if C goes down, D and E still have copies

Virtual nodes (vnodes) in Cassandra:
  Rather than assigning one big range per node, Cassandra assigns
  many small token ranges per node. Default: 256 vnodes per node.
  
  Node A doesn't own just "0-20" — it owns 256 small ranges scattered 
  around the ring, interleaved with ranges from other nodes.
```

### Cassandra's Replication on the Ring

```
CASSANDRA REPLICATION (RF=3)

Nodes: N1(0) -> N2(25) -> N3(50) -> N4(75) -> back to N1

Key hashes to position 10 (between N1 and N2):
  Primary replica: N2 (first clockwise from 10)
  Secondary: N3 (next clockwise)
  Tertiary: N4 (next clockwise)

          N1(0)
         /      \
     N4(75)    N2(25)   <- Primary for key at pos 10
         \      /           <- Secondary
          N3(50)            <- Tertiary

If N2 goes down:
  N1 handles reads/writes with coordinator routing to N3 and N4
  Replication factor ensures no data loss
```

---

## DynamoDB's Use of Consistent Hashing

DynamoDB partitions data using consistent hashing internally. Your table's partition key is hashed and mapped to one of DynamoDB's internal "storage nodes."

```
DYNAMODB PARTITIONING

Table: Users
Partition Key: user_id

DynamoDB internal hash ring:
  hash("user:123") -> internal partition P1
  hash("user:456") -> internal partition P2
  hash("user:789") -> internal partition P1

Each partition is stored on multiple servers for HA.
DynamoDB auto-splits partitions:
  - When partition > 10 GB: split into 2
  - When partition hot (>3000 RCU or >1000 WCU): split

Consistent hashing ensures split only affects the split partition's data.
```

---

## Amazon Dynamo Paper: The Origin

The 2007 Amazon Dynamo paper introduced consistent hashing with virtual nodes to the mainstream. Key ideas:

1. **Consistent hashing with vnodes**: Data distributed using a token ring; each physical node gets many virtual token ranges
2. **Replication**: Each key replicated on N successive nodes on the ring
3. **Sloppy quorum**: Reads and writes require W and R nodes; during failures, allow neighboring nodes to temporarily handle requests ("hinted handoff")
4. **Vector clocks**: Track causality across writes for conflict detection
5. **Anti-entropy**: Merkle trees to detect and repair data divergence between nodes

```
AMAZON DYNAMO ARCHITECTURE (simplified)

                  [Coordinator Node]
                 /         |         \
           [Node A]    [Node B]    [Node C]
             (P1)        (P2)        (P3)
              |            |           |
         [Replica]    [Replica]   [Replica]

Consistent hashing tells coordinator which nodes own what.
Quorum reads and writes ensure consistency level.
Hinted handoff handles temporary node failures.
Anti-entropy heals divergence after failures.
```

---

## Alternative: Rendezvous Hashing (HRW)

**Highest Random Weight (HRW)** is an alternative to ring-based consistent hashing.

For each key-server pair, compute a weight = hash(key + server). Assign the key to the server with the **highest weight**.

```
RENDEZVOUS HASHING EXAMPLE

Key = "user:123"
Servers: S1, S2, S3, S4

hash("user:123" + "S1") = 0.82  <- HIGHEST
hash("user:123" + "S2") = 0.31
hash("user:123" + "S3") = 0.67
hash("user:123" + "S4") = 0.45

"user:123" goes to S1 (highest weight)

Adding S5:
hash("user:123" + "S5") = 0.25  <- lower than S1
"user:123" still goes to S1 (unchanged)

Key only moves if S5's weight beats the current winner.
```

**Pros**: Extremely even distribution, simple, no ring data structure needed.
**Cons**: O(N) computation per lookup (must score against all N servers). For small N (< 100), this is fine. For very large N, the ring approach is faster.

---

## Jump Consistent Hashing

Developed at Google, Jump Consistent Hash maps a key to a server index without any data structure.

```
JUMP CONSISTENT HASH ALGORITHM

function JumpHash(key uint64, numBuckets int) int:
    b, j = -1, 0
    while j < numBuckets:
        b = j
        key = key * 2862933555777941757 + 1
        j = floor((b + 1) * (2^31 / ((key >> 33) + 1)))
    return b

Usage:
  JumpHash(hash("user:123"), 4) = 2  -> Server 2
  JumpHash(hash("user:123"), 5) = 2  -> Server 2 (unchanged with 5 servers!)
  JumpHash(hash("user:123"), 6) = 2  -> Server 2 (unchanged!)
  JumpHash(hash("user:456"), 5) = 4  -> Server 4 (moved from Server 1 when we had 4)
```

**Pros**: O(1) time, O(1) space (no ring to store), excellent distribution.
**Cons**: Only works for adding servers at the end (can't remove a server from the middle). Less flexible than ring-based approach.

Used at Google internally. Good for systems where servers are numbered sequentially and you only ever add to the end.

---

## Limitations of Consistent Hashing

### 1. Heterogeneous Server Capacity

Not all servers are equal. A powerful server should handle more keys than a weak server.

```
PROBLEM: EQUAL TREATMENT FOR UNEQUAL SERVERS

Server A: 32 cores, 256GB RAM  (powerful)
Server B: 4 cores, 16GB RAM    (weak)

With equal vnodes:
  Server A: 256 vnodes -> handles ~50% of data
  Server B: 256 vnodes -> handles ~50% of data

Server B is overwhelmed! Server A is underutilized.

SOLUTION: Proportional vnodes
  Server A: 512 vnodes (owns ~67% of ring)
  Server B: 256 vnodes (owns ~33% of ring)
  Ratio matches capacity ratio
```

### 2. Hot Keys

A single extremely popular key (Beyoncé's profile, a viral post) will always land on the same node, regardless of virtual nodes. Virtual nodes distribute keys across nodes but don't split individual keys.

```
HOT KEY PROBLEM

"beyonce:posts" hashes to position 123 -> always goes to Node C
All 10 million reads per second hit Node C.
Node C is overwhelmed.

Solutions:
  1. Application-level cache (Redis) in front of the database
  2. Replicate hot keys to multiple nodes (read from any replica)
  3. Add random suffix for scatter: "beyonce:posts:rand(1-10)"
     -> 10 servers share the load -> merge results on read
```

### 3. Ring Membership Changes Require Coordination

When a server is added or removed, all nodes need to agree on the new ring state. This requires a distributed coordination mechanism (ZooKeeper, etcd, or Gossip protocol).

```
RING MEMBERSHIP COORDINATION

Scenario: Node C added to ring

All existing nodes must be told:
  "Node C exists. It owns tokens X1, X2, X3..."

Without coordination:
  Node A still routes to old owners
  Node B routes to Node C (new state)
  -> Same key, two different servers answer differently
  -> Inconsistency

Solutions:
  Cassandra: Gossip protocol (nodes propagate membership info to peers)
  Redis Cluster: Cluster bus (dedicated protocol for cluster state)
  Production: etcd or ZooKeeper as single source of ring truth
```

---

## Summary: Consistent Hashing vs Modulo Hashing

| Property | Modulo Hashing | Consistent Hashing |
|----------|---------------|-------------------|
| Formula | hash(key) % N | First server clockwise on ring |
| Keys moved on server add | ~(N-1)/N ≈ all | ~1/N |
| Keys moved on server remove | ~(N-1)/N ≈ all | ~1/N |
| Distribution | Even (if N is stable) | Even with vnodes |
| Hot key handling | No | No (same limitation) |
| Implementation complexity | Trivial | Moderate |
| Used in | Toy systems | Production distributed systems |

---

## 🤖 AGENT DISCUSSION

**Junior**: I get that modulo hashing breaks when servers change, but can't you just make a rule "never change the number of servers"?

**Senior**: In theory, sure. In practice, impossible. Servers fail. Traffic grows and you must add capacity. One server crashes at 3 AM and your on-call engineer removes it from the pool. You're doing a planned infrastructure migration. Servers need maintenance and patching — you take them in and out of the pool. The whole point of distributed systems is elasticity. Any design that assumes a fixed number of servers is fundamentally fragile. Consistent hashing lets you treat server changes as routine operations rather than catastrophic events.

**Junior**: Why is 1/N the percentage of data that moves with consistent hashing when adding one server?

**Senior**: When you add a new server to a ring of N existing servers, the new server takes a position somewhere on the ring. It claims ownership of the arc from the previous server's position to its own position. That arc represents roughly 1/(N+1) of the ring. So only the keys in that arc need to move from the previous owner to the new server. All other servers and their data are untouched. With N=100 servers adding 1, only 1% of data moves. With modulo hashing and 100 servers, adding 1 changes the modulus from 100 to 101, which remaps about 99% of all keys.

**Junior**: What's the actual data structure for the ring? How does the lookup work?

**Senior**: The ring is typically implemented as a sorted array or balanced BST (like a TreeMap in Java or SortedDict in Python). The keys of the structure are token positions (integers); the values are server identifiers. To look up which server owns a key: hash the key to get a position, then do a binary search in the sorted array for the first position >= the key's hash. That position's server is the owner. If no position >= key hash exists (key hash is larger than all tokens), wrap around to the first entry. Binary search is O(log M) where M is the number of virtual node entries. With 100 servers × 200 vnodes = 20,000 entries, that's about 15 comparisons — extremely fast.

**Junior**: Cassandra uses 256 vnodes per node. Is there a downside to having so many?

**Senior**: More vnodes mean more overhead during rebalancing. When you add a node to a Cassandra cluster with 256 vnodes per node, the new node needs to receive data from 256 different token ranges scattered across all existing nodes. Each of those 256 ranges requires a streaming operation. With few vnodes, a smaller number of larger streaming operations. More vnodes also means the ring metadata is larger — 100 nodes × 256 vnodes = 25,600 ring entries that every node must store and gossip. For most clusters, 256 is fine. For very large clusters (500+ nodes), some operators reduce vnodes to 64 or 128 to reduce gossip overhead.

**Junior**: How does a client know which server to talk to? Does every client need the whole ring?

**Senior**: Two patterns. Smart client: the client library has the ring and does its own consistent hash routing. Cassandra's Java driver, for example, knows the ring topology via gossip and routes queries directly to the correct node. Fast, but the client is more complex. Proxy pattern: a proxy or load balancer knows the ring and routes requests. Clients only talk to the proxy. Simpler clients, one extra network hop. Memcached clients often use the smart client approach — the client library implements consistent hashing. Redis Cluster supports both: clients can talk to any node and get redirected, or use a library that knows the slot map.

**Junior**: Rendezvous hashing sounds simpler than the ring. Why doesn't everyone use it?

**Senior**: For small numbers of servers, rendezvous hashing is excellent — simpler code, even better distribution. The problem is O(N) per lookup. With 4 cache servers, computing 4 hashes per request is trivial. With 1000 servers, computing 1000 hashes per request adds measurable latency — especially for systems processing millions of requests per second. The ring's O(log M) binary search wins at large scale. Twemproxy (Twitter's memcache proxy) uses rendezvous hashing and it works great for typical cache cluster sizes of 10-50 servers. Choose based on your server count.

**Junior**: How does Redis Cluster implement consistent hashing?

**Senior**: Redis Cluster uses a simpler approach: it divides the key space into exactly 16,384 "hash slots." Each key is assigned a slot via `CRC16(key) % 16384`. Each Redis node owns a range of slots. This is essentially consistent hashing with fixed virtual nodes (16,384 of them), with each physical node owning a contiguous range. Adding a server: move some slots to the new server. Removing: move that server's slots to remaining servers. The slot map (which server owns which slots) is stored in each cluster node and gossiped to clients. Redis Cluster doesn't use a ring data structure — it's a simple array lookup.

**Junior**: What happens when two nodes disagree about the ring state (one knows about a new node, one doesn't)?

**Senior**: Temporarily, you can have inconsistency: a key might be served by different nodes depending on which node routes the request. For a cache, this means cache misses for some requests but no data corruption. For a database like Cassandra, coordinators route requests based on their view of the ring — if they route to a node that doesn't own that token range yet (because the node hasn't received the gossip update), that node will return an error or serve potentially stale data. Cassandra uses Gossip protocol to propagate ring changes, but there's an unavoidable propagation delay. For critical operations, using QUORUM consistency ensures at least a majority of nodes agree, which handles temporary ring inconsistency.

**Junior**: How does consistent hashing help with Cassandra replication?

**Senior**: After finding the primary node for a key (first clockwise node from the key's hash), Cassandra places additional replicas on the next N-1 nodes clockwise on the ring (where N is the replication factor). So if RF=3 and the primary is Node C, replicas go to Node D and Node E. When Node C fails, Node D and Node E still have the data. With virtual nodes, these "next nodes clockwise" might be on different physical machines — vnodes ensure replication truly spreads across different physical machines rather than landing on two vnodes of the same physical server. Cassandra's NetworkTopologyStrategy is smarter — it ensures replicas land on nodes in different racks and data centers.

**Junior**: What is "hinted handoff" in Dynamo/Cassandra?

**Senior**: Hinted handoff handles temporary node failures. If Node C is down and a write should go there, instead of failing the write, a coordinator node temporarily accepts the write "on behalf of" Node C and stores a "hint" — "I have data that belongs to Node C, deliver it when C comes back." When Node C recovers, the coordinator delivers the hinted writes. This is part of what makes Cassandra AP — it accepts writes even when the target node is down, achieving availability at the cost of potential inconsistency (C might come back with slightly stale data before hints are delivered). Hints have a TTL (default 3 hours in Cassandra) — if C is down longer than that, the hint is discarded and C must be repaired via anti-entropy.

**Junior**: Can consistent hashing guarantee even load distribution in practice?

**Senior**: With enough virtual nodes, distribution approaches uniform — mathematically, with 100+ vnodes per server, the coefficient of variation (standard deviation / mean) of load drops to a few percent. In practice, uneven load still happens because the distribution is across keys, not across requests. If 10% of keys receive 90% of requests (power law distribution, which is common in the real world), the servers owning those popular keys will be overloaded regardless of consistent hashing. Consistent hashing guarantees even distribution of keys, not even distribution of access patterns. For hot key handling, you need caching, replication, or application-level sharding of those specific keys.

**Junior**: When should I implement consistent hashing myself vs using a database or cache that does it for me?

**Senior**: Use a system that does it for you whenever possible. Cassandra, DynamoDB, Redis Cluster, CockroachDB — these all implement consistent hashing (or equivalent) and handle the hard parts: membership changes, rebalancing, failure handling. Implement it yourself when: you're building a custom distributed system (message queue, file storage), you're writing a client-side load balancer for a service that doesn't do it natively, or you need fine-grained control over routing that off-the-shelf solutions don't provide. The Python code earlier in this chapter is sufficient for a client-side cache distribution library. Don't implement your own distributed database consistency.

**Junior**: What is the "thundering herd" problem related to consistent hashing?

**Senior**: When a cache server is added to the ring, a fraction of keys (1/N) is moved to it. Initially, the new server's cache is empty. All requests for those keys miss the cache and go to the database — all at once. If 1/N is 10% of your traffic and you have 100,000 requests/second, that's 10,000 requests/second suddenly hitting your database, which was previously handling only write traffic. This can overwhelm the database. Mitigations: warm up the new server gradually before adding it to the ring, use "lazy migration" (keys naturally populate the new server as requests come in), or pre-populate the new server's cache from a snapshot of the data.

**Junior**: Why does Cassandra use Gossip for ring membership instead of a centralized coordinator like ZooKeeper?

**Senior**: This is a core architectural philosophy. ZooKeeper requires a quorum of ZooKeeper nodes to be available, introducing a dependency — if ZooKeeper goes down, Cassandra can't update membership. Cassandra's design is "no single point of failure anywhere." Gossip protocol: each node periodically exchanges state with a few random peers. State propagates through the cluster like a rumor — exponentially fast (in O(log N) rounds, all nodes know new state). Gossip is slower than ZooKeeper for propagating changes (seconds vs milliseconds), but the cluster functions completely independently. No external dependencies. Some other systems (Elasticsearch, Redis Cluster) also use gossip-based discovery for the same reason.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

**Q1: What problem does consistent hashing solve, and why is modulo hashing insufficient?**

**A**: Modulo hashing (server = hash(key) % N) breaks catastrophically when N changes. Adding or removing one server remaps approximately (N-1)/N ≈ 80-99% of all keys to different servers. For a cache, this invalidates almost all cached data at once, creating a massive spike on backend databases. Consistent hashing places both servers and keys on a circular hash space (ring). Adding or removing a server only remaps ~1/N keys — those that fall between the added/removed server and its predecessor on the ring. All other mappings are unchanged, preserving the vast majority of cached data.

---

**Q2: Explain how the consistent hashing ring works.**

**A**: Both servers and keys are hashed using the same hash function onto a circular space (e.g., 0 to 2^32). Servers are placed at their hash positions on the ring. A key is owned by the first server you encounter going clockwise from the key's hash position on the ring. To add a server: hash it to its ring position; it takes ownership of keys between its predecessor server and itself. Only those keys move from the old owner to the new server. To remove a server: all its keys transfer to the next server clockwise. The fundamental guarantee: only ~1/N keys are affected by any single server change.

---

**Q3: What are virtual nodes (vnodes) in consistent hashing, and why are they used?**

**A**: Virtual nodes solve the uneven distribution problem. With one position per physical server, random hash placement leads to unequal arc sizes — some servers own huge arcs (lots of data) and others own tiny arcs. Virtual nodes map each physical server to multiple positions on the ring (typically 100-256 positions). The many positions interleave across the ring, ensuring each server owns many small, evenly distributed arcs. Benefits: much more uniform data distribution, better load spreading when a server fails (its many small arcs distribute load across all remaining servers rather than one successor taking all the load).

---

**Q4: How does Cassandra use consistent hashing?**

**A**: Cassandra assigns each node a set of token ranges on a consistent hash ring. With the default vnodes setting (256 per node), each node owns 256 token ranges scattered across the ring. When you write data, Cassandra hashes the partition key to find its token position and routes the write to the node owning that token range (the coordinator may forward to the correct node). With replication factor R, the data is copied to the next R-1 nodes clockwise on the ring as well. When nodes are added or removed, only the affected token ranges' data moves — a clean, online operation. Cassandra uses Gossip protocol to propagate ring membership changes.

---

**Q5: What is the difference between rendezvous hashing and ring-based consistent hashing?**

**A**: Ring-based: servers placed on a ring data structure; key routed to nearest clockwise server via binary search — O(log M) lookup. Rendezvous (HRW): for each key, compute hash(key + server) for every server; assign to server with highest score — O(N) per lookup. Ring-based is faster at large N (hundreds of servers). Rendezvous has no data structure overhead, perfect distribution without vnodes, and simpler implementation. For small clusters (< ~100 servers), rendezvous is simpler and equally good. For large clusters (1000+ nodes), ring-based binary search is significantly faster. Both move ~1/N data on server changes.

---

**Q6: How would you implement a consistent hash ring for a distributed cache?**

**A**: Use a sorted structure (sorted array or TreeMap) mapping hash positions to server identifiers. To add a server: for each of V virtual nodes, compute hash(serverName + "-vnode" + i) and insert that position into the sorted structure mapping to the server. To remove a server: delete all its virtual node positions. To look up a key: compute hash(key), binary search the sorted structure for the first position >= hash(key). If none found (key hash is larger than all positions), wrap around to the first entry. Python: use bisect module on a sorted list. Java: TreeMap.ceilingKey(). The lookup is O(log(N*V)) — fast for any practical cluster size.

---

**Q7: What happens to data distribution when a server fails in a consistent hash ring with virtual nodes?**

**A**: When a server with V virtual nodes fails, each of its V positions on the ring transfers to the next server clockwise from that position. With evenly distributed virtual nodes, those next-clockwise servers will be different physical servers — the failed server's load is spread across all (or most) remaining servers rather than concentrated on one. For example, with 100 servers and 256 vnodes each: a failed server's 256 positions are distributed among the other 99 servers, each absorbing about 2-3 extra positions. Each surviving server takes on approximately 1/(N-1) more load — a gradual, distributed increase rather than one server getting doubled.

---

**Q8: How does DynamoDB partition data, and what role does consistent hashing play?**

**A**: DynamoDB internally partitions tables using consistent hashing on the partition key. Each key is hashed and mapped to a partition, which is stored on multiple storage nodes for redundancy. DynamoDB manages partitions automatically: when a partition grows beyond 10 GB or becomes throughput-constrained (>3000 RCU or >1000 WCU), DynamoDB splits it into two partitions. Consistent hashing ensures only the split partition's data needs to move — data in other partitions is unaffected. This enables DynamoDB's elastic scaling: the underlying partition count can grow from hundreds to millions transparently as your table grows, with no downtime or data reshuffling outside the split partitions.

---

**Q9: What is Jump Consistent Hashing, and when would you use it?**

**A**: Jump Consistent Hash (Lamping & Veach, 2014) maps a key to a bucket (server index) in O(1) time and O(1) space using only arithmetic — no ring data structure. The algorithm simulates the key jumping through increasing bucket counts, stopping at the right bucket. It guarantees minimal key movement when adding buckets (only 1/N keys move per added bucket) and perfect distribution. Use it when: servers are always numbered 0 to N-1 sequentially, you only add servers at the end (never remove from the middle), and you want maximum simplicity. Limitation: can't remove a server from the middle of the list — can only shrink from the end. Ideal for systems where servers are added progressively, not arbitrarily.

---

**Q10: A cache using consistent hashing has a "hot server" problem — one server is getting much more traffic than others. How do you diagnose and fix this?**

**A**: Diagnosis: monitor per-server request rates. If one server handles significantly more traffic (e.g., 30% while others handle ~17%), it's a hot server. Causes: (1) Hot keys — a few very popular keys all happen to hash to this server. Check which keys have the highest request rate. (2) Uneven virtual node distribution — this server's vnodes ended up owning more of the ring than others. Check ring statistics. Fixes for hot keys: implement application-level caching in front of the cache cluster (Redis in front of Memcached), add a random suffix to hot keys to distribute across multiple servers (then merge on read), or explicitly replicate the hot key to multiple servers. Fixes for uneven vnodes: increase the vnode count or use a better hash function. Long-term: rendezvous hashing provides even better distribution without hot servers.
