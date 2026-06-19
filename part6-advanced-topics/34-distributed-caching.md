# 34. Distributed Caching

> **Target audience:** Senior engineers preparing for Staff/Principal interviews.
> **Reading time:** ~60 minutes. Grab coffee.

---

## Table of Contents

1. [The Mental Model: What Is a Cache and Why Does Distribution Break It?](#mental-model)
2. [Why Distributed Caching Is Hard](#why-hard)
3. [Latency Numbers You Must Memorize](#latency-numbers)
4. [Redis Cluster — Partitioning, Hash Slots, Gossip](#redis-cluster)
5. [Redis Sentinel — HA Without Clustering](#redis-sentinel)
6. [Redis vs Memcached in a Cluster](#redis-vs-memcached)
7. [Cache Coherence — Keeping Nodes in Sync](#cache-coherence)
8. [Write-Through vs Write-Around in Distributed Scenarios](#write-strategies)
9. [Cache Stampede in Distributed Systems](#cache-stampede)
10. [Distributed Locks with Redis — SETNX and Redlock](#distributed-locks)
11. [Redis Pub/Sub for Cache Invalidation](#pubsub-invalidation)
12. [Netflix EVCache — Multi-Region Memcached](#evcache)
13. [Facebook's Memcache at Scale](#facebook-memcache)
14. [McSqueal — MySQL to Memcached Invalidation](#mcsqueal)
15. [Regional vs Global Caching](#regional-vs-global)
16. [Cache Warming](#cache-warming)
17. [Cache Bypass](#cache-bypass)
18. [Pros, Cons, Limitations, and Unsolved Problems](#limitations)
19. [Agent Discussion — 20+ Deep Q&A](#agent-discussion)
20. [Top 10 Interview Questions](#interview-questions)

---

## 1. The Mental Model: What Is a Cache and Why Does Distribution Break It? {#mental-model}

Imagine you are a chef in a restaurant kitchen. Your pantry (the database) is in the basement — it has everything, but it takes 30 seconds to retrieve each item. So you keep a small shelf (cache) next to your stove with the things you use most often. Grabbing salt from the shelf takes 1 second instead of 30.

Now imagine you hire 10 sous chefs, each with their own small shelf. If Chef A puts fresh cream on their shelf and Chef B doesn't know about it, Chef B might run downstairs to grab old cream that expired. Worse, if the recipe changed (the database was updated), Chef A's shelf still has the old version. Now multiply this by 100 chefs across 5 different restaurant locations (data centers), and you begin to understand the distributed caching problem.

**The three fundamental tensions in distributed caching:**

1. **Freshness vs Speed**: The faster you serve data, the more likely it's stale.
2. **Consistency vs Availability**: If a node goes down, do you serve stale data or refuse to answer?
3. **Simplicity vs Scale**: A single cache is easy. A thousand cache nodes introduces coordination problems that are hard to solve correctly.

### The Single-Node Cache (Easy Mode)

```
Client --> [Application Server] --> [Single Redis] --> [Database]
```

Everything is simple here. One cache, one source of truth, no coordination needed.

### The Distributed Cache (Hard Mode)

```
                    [Load Balancer]
                   /       |       \
         [App-1]      [App-2]      [App-3]
            |            |            |
     [Cache-1]    [Cache-2]    [Cache-3]
            \            |            /
                  [Database Cluster]
```

Now you have three cache nodes. Where does key "user:1234" live? What happens when Cache-2 goes down? What if App-1 writes an update — how do Cache-2 and Cache-3 learn about it?

---

## 2. Why Distributed Caching Is Hard {#why-hard}

### 2.1 The Cache Invalidation Problem

Phil Karlton famously said: *"There are only two hard things in Computer Science: cache invalidation and naming things."*

In a distributed system, cache invalidation is multiplied by the number of cache nodes. You must answer:

- **When** should a cached item be considered stale?
- **How** does the invalidation signal propagate to all nodes?
- **What** happens if a node misses the invalidation message?

### 2.2 Partitioning — Where Does This Key Live?

With multiple cache nodes, you need a consistent answer to "which node holds key X?"

**Naive approach — Modulo Hashing:**
```
node = hash(key) % num_nodes
```

Problem: Adding or removing a node changes `num_nodes`, which remaps almost every key. A single node addition causes ~66% of keys to move with 3 nodes → 4 nodes. This is catastrophic.

**Consistent Hashing (the real solution):**

```
Hash Ring (0 to 2^32 - 1)

        0
       / \
  Node A   Node B
  (0-120)  (121-240)
       \ /
      Node C
     (241-360)

Key "user:1234" hashes to 150 → goes to Node B
Key "product:99" hashes to 300 → goes to Node C

When Node D is added between B and C:
Only the keys in the B-D range move. ~25% of keys move, not 75%.
```

**Virtual nodes (vnodes)** extend this — each physical node appears at multiple points on the ring, giving a smoother distribution.

### 2.3 Consistency in Distributed Caches

The CAP theorem applies here:

- **CP cache**: Returns an error or blocks if a node is unreachable (strong consistency).
- **AP cache**: Returns stale data if a node is unreachable (high availability).

Most production caches choose **AP** — stale data is far better than a cache miss storm that hammers the database.

### 2.4 The Race Condition Problem

Consider this sequence with no locking:

```
Time  Thread A (App-1)          Thread B (App-2)
  1   cache miss for "user:1"   cache miss for "user:1"
  2   queries DB: gets v1        queries DB: gets v1
  3   stores v1 in cache         stores v1 in cache (duplicate work)
  4   -- DB update happens --
  5   invalidates cache          (already stored stale v1!)
  6                              serves stale v1 to users
```

This is a race condition where two workers both see a miss and both fetch from the DB. It's wasteful but not catastrophic. The real stampede problem is covered in Section 9.

---

## 3. Latency Numbers You Must Memorize {#latency-numbers}

These numbers are foundational. Interviewers expect you to know them cold.

```
Operation                          Latency         Notes
-----------------------------------------------------------------
L1 cache reference                 0.5 ns          On-chip
L2 cache reference                 7 ns            On-chip
L3 cache reference                 ~30 ns          On-chip
Main memory (RAM) access           100 ns          In-process cache lives here
Local in-process cache read        ~100 ns - 1 µs  HashMap lookup + GC overhead
Redis/Memcached (same DC)          ~0.1 - 1 ms     Network + serialization
Redis/Memcached (cross-region)     ~30 - 200 ms    WAN latency dominates
SSD random read                    ~100 µs         NVMe SSD
HDD random read                    ~10 ms          Spinning disk
Database query (indexed, warm)     1 - 5 ms        Postgres, MySQL
Database query (cold, complex)     10 - 100 ms     Join + disk IO
Database query (cross-DC replica)  50 - 500 ms     Replication lag + WAN
-----------------------------------------------------------------
```

### The Caching Hierarchy in Practice

```
Request hits L1 (in-process)  --> ~500 ns   [cheapest, limited size]
      |
      v
Request hits L2 (local Redis) --> ~0.5 ms   [fast, medium size]
      |
      v
Request hits L3 (remote Redis)--> ~5 ms     [slower, large size]
      |
      v
Request hits Database         --> ~10 ms+   [expensive, authoritative]
```

**Key insight for interviews:** The difference between in-process cache (nanoseconds) and remote cache (milliseconds) is 1000x. In-process caches like Guava Cache, Caffeine (Java), or functools.lru_cache (Python) should be used for hot, rarely-changing data. Remote caches like Redis handle the broader dataset with shared consistency.

---

## 4. Redis Cluster — Partitioning, Hash Slots, Gossip Protocol {#redis-cluster}

### 4.1 The Architecture

Redis Cluster is Redis's built-in sharding solution. It distributes data across multiple nodes with automatic failover.

```
Redis Cluster (6 nodes: 3 primary + 3 replicas)

  Primary-1          Primary-2          Primary-3
  Slots: 0-5460      Slots: 5461-10922  Slots: 10923-16383
      |                   |                   |
  Replica-1          Replica-2          Replica-3

Every node knows about every other node (gossip).
Clients can connect to ANY node and get redirected.
```

### 4.2 Hash Slots — The Partitioning Mechanism

Redis Cluster divides the keyspace into exactly **16,384 hash slots** (not 2^32 like consistent hashing rings).

```python
# How Redis determines which slot a key belongs to
def get_slot(key: str) -> int:
    # If key contains {}, only hash the part inside braces (hash tags)
    if '{' in key and '}' in key:
        start = key.index('{') + 1
        end = key.index('}')
        if start < end:
            key = key[start:end]
    
    return crc16(key) % 16384

# Examples:
# "user:1234"    -> slot 7638 -> Primary-2
# "product:99"   -> slot 2301 -> Primary-1
# "{user:1234}.session" -> slot 7638 (same as user:1234!)
#   ^--- hash tags force related keys to the same slot
```

**Hash tags** are critical for multi-key operations (like MULTI/EXEC transactions). If you need `user:1234` and `user:1234:profile` to be on the same node, use `{user:1234}` and `{user:1234}:profile` as keys.

### 4.3 Node Distribution of Hash Slots

```
Physical mapping (example with 3 primaries):

Primary-1: slots 0     to 5460   (~1/3 of keyspace)
Primary-2: slots 5461  to 10922  (~1/3 of keyspace)
Primary-3: slots 10923 to 16383  (~1/3 of keyspace)

Adding a 4th primary (resharding):
  Primary-4 takes slots from each existing node:
  Primary-1: 0    - 4095
  Primary-2: 5461 - 9556
  Primary-3: 10923- 14398
  Primary-4: 4096 - 5460, 9557 - 10922, 14399 - 16383
```

Only the moved slots' data migrates. The rest stays put. This is the key advantage over naive modulo hashing.

### 4.4 The MOVED and ASK Redirections

When a client sends a command to the wrong node:

```
Client -> Node-1: GET user:1234
Node-1 -> Client: -MOVED 7638 192.168.1.2:6379
Client -> Node-2 (192.168.1.2): GET user:1234
Node-2 -> Client: "john_doe"

During resharding, slots are temporarily in MIGRATING state:
Node-1 -> Client: -ASK 7638 192.168.1.3:6379
Client sends ASKING before the command to Node-3:
Client -> Node-3: ASKING + GET user:1234
Node-3 -> Client: "jane_doe"  (temporary redirect, don't update slot cache)
```

Smart Redis clients (like Jedis, StackExchange.Redis) maintain a local slot-to-node map and update it on MOVED responses. This avoids most redirections after initial warmup.

### 4.5 The Gossip Protocol — How Nodes Discover Each Other

Redis Cluster uses a **gossip protocol** for cluster membership and failure detection. Each node:

1. Every 100ms, selects a few random nodes and sends a PING with cluster state.
2. Receiving nodes reply with PONG, confirming their state and sharing what they know.
3. If a node hasn't been heard from in `cluster-node-timeout` (default: 15 seconds), it's marked as PFAIL (probable failure).
4. When a majority of primaries agree a node is unreachable, it becomes FAIL.

```
Gossip Message Format (simplified):
{
  "sender": "node-2",
  "sender_epoch": 42,
  "known_nodes": [
    {"id": "node-1", "ip": "10.0.0.1", "port": 6379, "flags": "master", "slots": "0-5460"},
    {"id": "node-3", "ip": "10.0.0.3", "port": 6379, "flags": "slave,node-2"},
    {"id": "node-4", "ip": "10.0.0.4", "port": 6379, "flags": "master,fail?"}
  ]
}
```

**Gossip convergence time**: With N nodes, full cluster state convergence takes O(log N) gossip rounds. With 100 nodes, ~7 rounds → ~700ms to propagate a state change.

### 4.6 Automatic Failover

```
Failover Sequence:

1. Primary-2 goes down
2. Replicas of Primary-2 notice lack of PING responses
3. After cluster-node-timeout, they mark Primary-2 as FAIL
4. Replica-2a starts an election:
   a. Increments its configEpoch
   b. Sends FAILOVER_AUTH_REQUEST to all primaries
5. Each primary votes YES if:
   - It hasn't voted in this epoch yet
   - The replica's replication offset is recent enough
6. Replica-2a gets majority votes → promotes itself to primary
7. All nodes update their slot map: slots 5461-10922 now on Replica-2a
8. Original Primary-2 comes back → becomes a replica of new Primary-2a
```

**Minimum cluster size**: Redis Cluster requires at least 3 primary nodes for a majority vote (quorum of 2 out of 3). For production HA, use 6 nodes (3 primary + 3 replica).

---

## 5. Redis Sentinel — HA Without Clustering {#redis-sentinel}

### 5.1 What Sentinel Is and Isn't

Redis Sentinel provides **high availability for a single Redis primary-replica setup** — it does NOT shard data. This is the right choice when:

- Your dataset fits on one machine.
- You need automatic failover.
- You don't want the complexity of cluster mode.

```
Sentinel Architecture:

  [Sentinel-1]  [Sentinel-2]  [Sentinel-3]
       |              |              |
       +------+-------+--------------+
              |
         [Primary]
              |
       +------+------+
       |             |
  [Replica-1]   [Replica-2]

Sentinels monitor the primary and replicas.
Sentinels talk to each other via gossip.
Clients ask Sentinels: "Who is the primary right now?"
```

### 5.2 Failover Process

```
Timeline:
T=0   Primary stops responding
T+Xs  Sentinel-1 marks primary as S_DOWN (subjectively down)
T+Xs  Sentinel-1 asks other sentinels: "Is primary down?"
T+Xs  Sentinel-2, Sentinel-3 confirm: "Yes, also S_DOWN"
T+Xs  Primary is now O_DOWN (objectively down) — quorum reached
T+Xs  Sentinels elect a leader (Raft-like election among themselves)
T+Xs  Leader Sentinel selects the best replica (least replication lag)
T+Xs  Leader sends SLAVEOF NO ONE to chosen replica → it becomes primary
T+Xs  Leader sends SLAVEOF new-primary to other replicas
T+Xs  Leader notifies clients via pub/sub channel +switch-master
```

### 5.3 Sentinel vs Cluster — When to Use Which

| Dimension          | Redis Sentinel          | Redis Cluster                    |
|--------------------|-------------------------|----------------------------------|
| Data sharding      | No (single shard)       | Yes (16,384 slots)               |
| Max data size      | RAM of one machine      | Sum of all primary RAM           |
| Write throughput   | Single primary writes   | Parallel writes across primaries |
| HA                 | Yes (sentinel failover) | Yes (built-in failover)          |
| Complexity         | Low-medium              | High                             |
| Multi-key ops      | Always work             | Requires hash tags for cross-slot|
| Client support     | Sentinel-aware clients  | Cluster-aware clients            |
| Use case           | <100GB, moderate writes | >100GB or high write throughput  |

### 5.4 Sentinel Quorum and Split-Brain

The `quorum` config determines how many Sentinels must agree before declaring a primary down. But there's a subtlety:

```
split-brain scenario (network partition):

Datacenter A: [Sentinel-1] [Sentinel-2] [Primary]
Datacenter B: [Sentinel-3]              [Replica]

Network partition between DC-A and DC-B:

Sentinel-3 thinks Primary is unreachable.
Sentinel-3 alone cannot reach quorum (needs 2 out of 3).
No failover occurs. Good.

But if quorum = 1 (bad configuration):
Sentinel-3 promotes Replica to primary.
Now you have TWO primaries accepting writes.
When partition heals, data is lost/conflicted.

Lesson: quorum must be majority (N/2 + 1) of sentinel count.
```

---

## 6. Redis vs Memcached in a Cluster {#redis-vs-memcached}

### 6.1 Architectural Differences

Memcached is intentionally simple — a high-performance, in-memory key-value store with no built-in clustering. All clustering logic lives in the client. Redis has optional built-in clustering.

```
Memcached Cluster (client-side sharding):

Client Library (e.g., libmemcached, Spymemcached)
  |
  +-- Consistent Hashing Ring (built into client)
  |
  +-> Memcached-1 (shard for keys hashing 0-25%)
  +-> Memcached-2 (shard for keys hashing 25-50%)
  +-> Memcached-3 (shard for keys hashing 50-75%)
  +-> Memcached-4 (shard for keys hashing 75-100%)

Each node is completely independent. No replication. No HA.
If Memcached-2 dies, ~25% of cache is gone. No automatic recovery.

Redis Cluster:

  [Primary-1]--[Replica-1]
       |
  [Primary-2]--[Replica-2]    (server-side sharding + HA)
       |
  [Primary-3]--[Replica-3]

Nodes talk to each other. Clients can connect to any node.
Automatic failover. Server-side slot routing.
```

### 6.2 Feature Comparison

| Feature                   | Memcached                        | Redis                              |
|---------------------------|----------------------------------|------------------------------------|
| Data structures           | String only                      | String, List, Set, ZSet, Hash, Stream, HLL, Geo |
| Persistence               | None (pure memory)               | RDB snapshots + AOF log            |
| Replication               | None (client handles it)         | Built-in primary-replica           |
| Clustering                | Client-side only                 | Built-in (Redis Cluster)           |
| Pub/Sub                   | No                               | Yes                                |
| Scripting                 | No                               | Lua scripts, Redis Functions       |
| Memory efficiency         | Better for pure strings          | Overhead for rich data types       |
| Multi-threading           | Yes (truly multi-threaded)       | 6.0+: I/O threads; commands single-threaded |
| Max value size            | 1 MB default                     | 512 MB                             |
| LRU eviction              | Yes (slab allocator based)       | Yes (multiple policies)            |
| CAS (Compare-and-swap)    | Yes (native CAS command)         | No CAS, but WATCH + MULTI/EXEC     |
| TTL granularity           | Seconds                          | Milliseconds                       |
| Transactions              | No                               | MULTI/EXEC (optimistic)            |

### 6.3 When Facebook Uses Memcached Over Redis

Facebook's famous Memcached paper (covered in Section 13) explains their choice of Memcached:

1. **Multi-threaded**: Memcached uses all CPU cores natively. Facebook's servers often have 32+ cores.
2. **Memory efficiency**: For pure string key-value workloads (which 80%+ of Facebook's cache is), Memcached has less per-key overhead.
3. **Operational simplicity**: No replication state to manage. Cluster logic is entirely in the client library `mcrouter`.
4. **Proven scale**: Memcached has run at massive scale for two decades.

Redis is chosen when you need: persistence, Lua scripting, sorted sets (leaderboards), pub/sub, or streams.

### 6.4 Memory Management: Slab Allocator (Memcached) vs jemalloc (Redis)

```
Memcached Slab Allocator:
  - Memory divided into "slabs" of fixed sizes (e.g., 64B, 128B, 256B...)
  - Each value stored in the smallest slab that fits it
  - Pros: No memory fragmentation, O(1) allocation
  - Cons: Internal fragmentation (a 65-byte value uses a 128-byte slab)
  - Cache is dedicated — Memcached pre-allocates all memory at startup

Redis + jemalloc:
  - jemalloc is a general-purpose allocator with low fragmentation
  - Redis can use memory more efficiently for variable-size values
  - Fragmentation can still occur over time (addressed by active defrag in Redis 4.0+)
```

---

## 7. Cache Coherence — Keeping Multiple Cache Nodes in Sync {#cache-coherence}

Cache coherence is about ensuring all cache nodes agree on the value of a cached item. This is distinct from cache consistency with the database — this is about inter-cache agreement.

### 7.1 The Coherence Problem

```
Scenario: Two cache replicas, no coherence protocol

Time  Event
  1   User changes their name from "Alice" to "Bob"
  2   App writes "Bob" to Cache-Node-1
  3   App reads user profile → hits Cache-Node-2 → gets "Alice" (stale!)
  4   User is confused: "I just changed my name!"
```

### 7.2 Coherence Strategies

**Strategy 1: TTL-Based Eventual Consistency**

The simplest strategy: let stale data expire.

```
Pseudocode:
  SET key value EX 60  # Expires in 60 seconds

  Pros: Simple, no coordination
  Cons: Up to 60 seconds of stale data visible
  Use when: Stale data is tolerable (product catalog, public profiles)
```

**Strategy 2: Write-Invalidate**

When data changes, delete it from all caches. Reads repopulate with fresh data.

```
On write:
  1. Update database
  2. Send DELETE key to all cache nodes (broadcast)
  3. Next read on any node will be a miss → fetches fresh from DB

  Pros: Always consistent after write + miss cycle
  Cons: Brief inconsistency window; thundering herd on popular keys
  Use when: Strong consistency required, moderate update frequency
```

**Strategy 3: Write-Update (Broadcast New Value)**

On write, push the new value to all caches.

```
On write:
  1. Update database
  2. SET key new_value EX ttl on ALL cache nodes

  Pros: No cache miss after writes
  Cons: More network bandwidth; risk of out-of-order updates causing stale data
  Use when: Very hot keys, infrequent writes, small values
```

**Strategy 4: Single-Writer Pattern (Leader Cache)**

Designate one cache node as the authoritative writer. Others are read-replicas.

```
Write path:  App -> Primary Cache -> async replication -> Replica Caches
Read path:   App -> Any Cache Node (for reads)

  Pros: Ordered writes, no conflicts
  Cons: Adds latency on write path; single point of failure for writes
```

### 7.3 The Read-Your-Writes Problem

A particularly nasty coherence problem:

```
User posts a photo:
  1. POST /photo -> App Server A -> saves to DB -> updates Cache-Node-1
  2. User immediately refreshes feed
  3. GET /feed  -> App Server B -> reads from Cache-Node-2 (stale!)
  4. User doesn't see their own photo

Solution: Sticky sessions for reads after writes
  - After a write, store a token: "user X wrote at time T"
  - For N seconds, route user X's reads to the cache node that has the write
  - OR: route reads to the primary DB for N seconds after a write
```

---

## 8. Write-Through vs Write-Around in Distributed Scenarios {#write-strategies}

### 8.1 The Four Cache Write Strategies

```
┌─────────────────────────────────────────────────────────────────┐
│  WRITE-THROUGH                                                  │
│                                                                 │
│  App -> Cache -> Database (synchronous)                         │
│                                                                 │
│  Every write goes to cache AND DB atomically (from app's POV).  │
│  Cache always has the latest data.                              │
│                                                                 │
│  Latency: DB write latency on every write (slow)               │
│  Consistency: Strong (cache always matches DB)                  │
│  Use case: Financial data, inventory counts                     │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  WRITE-AROUND                                                   │
│                                                                 │
│  App -> Database only (bypasses cache)                          │
│  Cache is populated only on reads (lazy/on-demand)              │
│                                                                 │
│  Latency: DB write latency (no cache overhead)                  │
│  Consistency: Cache may be stale until TTL or explicit invalidation│
│  Use case: Write-heavy workloads where data is rarely re-read   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  WRITE-BACK (Write-Behind)                                      │
│                                                                 │
│  App -> Cache (acknowledge) -> DB async later                   │
│                                                                 │
│  Latency: Cache write latency (fast!)                           │
│  Consistency: DB may lag behind cache by seconds/minutes        │
│  Risk: Data loss if cache crashes before DB write               │
│  Use case: Session data, high-frequency counters                │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  CACHE-ASIDE (Lazy Loading)                                     │
│                                                                 │
│  App checks cache -> miss -> App reads DB -> App writes to cache│
│  (App owns the cache population logic)                          │
│                                                                 │
│  Latency: First read is slow (DB + cache write)                 │
│  Consistency: Potentially stale until TTL or explicit invalidation│
│  Use case: Most web applications (the "standard" pattern)       │
└─────────────────────────────────────────────────────────────────┘
```

### 8.2 Write-Through in a Distributed Cache (The Hard Part)

In a single-node cache, write-through is straightforward. Distributed makes it tricky:

```
Distributed Write-Through Problem:
  App Server A writes user:1234 = {name: "Bob"} to:
    - Cache Node 1 (SUCCESS)
    - Cache Node 2 (TIMEOUT!)
    - Database     (SUCCESS)

  Now: Cache-1 and DB have "Bob", Cache-2 still has "Alice".
  If next read goes to Cache-2: stale data!

Solutions:
  1. Two-Phase Write: Write to DB first, then update all cache nodes.
     If any cache update fails, mark the key dirty and retry async.

  2. Synchronous Invalidation + Async Repopulation:
     DELETE from all cache nodes (if delete fails, it's eventually TTL'd out).
     Let cache repopulate lazily on next read.

  3. Use a message queue for cache updates:
     DB write -> Kafka event -> cache update consumers
     All cache nodes subscribe and update themselves.
```

### 8.3 Write-Around in Distributed Scenarios

Write-around is simpler to distribute: just write to the database and do nothing to the cache. The cache naturally evicts stale data via TTL. But you must handle the write-invalidate problem if reads need freshness:

```python
def update_user(user_id: str, data: dict) -> None:
    # Write-around: update DB, delete from cache
    db.update("users", user_id, data)
    
    # Invalidate ALL cache nodes that might have this key
    for cache_node in get_all_cache_nodes():
        try:
            cache_node.delete(f"user:{user_id}")
        except CacheError as e:
            # Log and continue — TTL will eventually expire it
            log.warning(f"Cache invalidation failed on {cache_node}: {e}")
    
    # Optionally, publish an invalidation event
    redis_pubsub.publish("cache:invalidate", f"user:{user_id}")
```

---

## 9. Cache Stampede in Distributed Systems {#cache-stampede}

### 9.1 What Is a Cache Stampede?

A **cache stampede** (also called a **thundering herd**) occurs when a popular cache entry expires and many requests simultaneously hit the backing database.

```
Normal operation (cache warm):
  10,000 req/sec -> cache hits -> 1 req/sec to DB

Cache expires at T=10:
  T=10: 1,000 concurrent requests find cache MISS
  T=10: All 1,000 query the DB simultaneously
  T=10: DB is overwhelmed → slow → timeouts → cascading failure

The more popular the key, the worse the stampede.
```

### 9.2 In Distributed Caches, the Problem Is Worse

In a single-cache setup, you can use a local mutex to let only one thread fetch from the DB. In a distributed system, you have processes across many machines — local mutexes don't span machines.

```
Distributed Stampede:
  App-1 (Node 1): cache miss → starts DB query
  App-2 (Node 2): cache miss → starts DB query (no coordination with App-1!)
  App-3 (Node 3): cache miss → starts DB query
  ...
  App-100:         cache miss → starts DB query
  
  100 simultaneous DB queries for the SAME KEY.
```

### 9.3 Solutions

**Solution 1: Probabilistic Early Expiration (PER)**

Instead of waiting for TTL=0, proactively refresh the cache before it expires:

```python
import math, random, time

def get_with_per(cache, db, key: str, ttl: int, beta: float = 1.0):
    """
    Probabilistic Early Recomputation.
    beta: higher = more aggressive early refresh (default 1.0)
    """
    value, expiry, delta = cache.get_with_metadata(key)
    
    if value is None:
        # Full cache miss — must recompute
        return recompute_and_store(cache, db, key, ttl)
    
    now = time.time()
    remaining = expiry - now
    
    # Probability of early refresh increases as expiry approaches
    # delta = time it took to compute the value last time
    if remaining <= delta * beta * math.log(random.random() * -1):
        # This request "wins" the early refresh lottery
        # Only ONE request will win at a given moment (probabilistically)
        return recompute_and_store(cache, db, key, ttl)
    
    return value

def recompute_and_store(cache, db, key: str, ttl: int):
    start = time.time()
    value = db.fetch(key)
    delta = time.time() - start
    
    # Store value WITH the computation time (delta) as metadata
    cache.set(key, value, ttl=ttl, metadata={"delta": delta})
    return value
```

**Solution 2: Distributed Mutex (Single Fetcher)**

Use a distributed lock (see Section 10) to ensure only ONE process fetches from the DB:

```python
def get_with_lock(cache, db, redis_lock, key: str, ttl: int):
    value = cache.get(key)
    if value:
        return value
    
    lock_key = f"lock:{key}"
    lock_acquired = redis_lock.acquire(lock_key, timeout=5)
    
    if lock_acquired:
        try:
            # Double-check: another process may have populated while we waited
            value = cache.get(key)
            if value:
                return value
            
            value = db.fetch(key)
            cache.set(key, value, ttl=ttl)
            return value
        finally:
            redis_lock.release(lock_key)
    else:
        # Lock not acquired — another process is fetching
        # Wait briefly and retry from cache
        time.sleep(0.05)
        return cache.get(key) or db.fetch(key)  # fallback to DB on second miss
```

**Solution 3: Stale-While-Revalidate**

Serve stale data while asynchronously refreshing:

```python
def get_stale_while_revalidate(cache, db, key: str, ttl: int, stale_ttl: int):
    """
    ttl: how long data is "fresh"
    stale_ttl: how long to serve stale data while refreshing (ttl + stale_ttl total)
    """
    result = cache.get_with_metadata(key)
    
    if result is None:
        # Complete miss — synchronous fetch
        value = db.fetch(key)
        cache.set(key, {"value": value, "computed_at": time.time()}, ttl=ttl+stale_ttl)
        return value
    
    age = time.time() - result["computed_at"]
    
    if age < ttl:
        return result["value"]  # Fresh
    elif age < ttl + stale_ttl:
        # Stale but acceptable — serve it and trigger async refresh
        if not cache.get(f"refreshing:{key}"):  # Prevent duplicate refreshes
            cache.set(f"refreshing:{key}", 1, ttl=30)
            asyncio.create_task(async_refresh(cache, db, key, ttl, stale_ttl))
        return result["value"]  # Return stale
    else:
        # Too stale — synchronous fetch
        value = db.fetch(key)
        cache.set(key, {"value": value, "computed_at": time.time()}, ttl=ttl+stale_ttl)
        return value
```

**Solution 4: Cache Warming Before Expiry**

A background job refreshes popular keys before they expire:

```python
class CacheWarmer:
    def __init__(self, cache, db):
        self.cache = cache
        self.db = db
        self.hot_keys = {}  # key -> access_count in last hour
    
    def record_access(self, key: str):
        self.hot_keys[key] = self.hot_keys.get(key, 0) + 1
    
    async def warming_loop(self):
        """Runs every 30 seconds"""
        while True:
            await asyncio.sleep(30)
            hot_keys = sorted(self.hot_keys.items(), key=lambda x: -x[1])[:1000]
            
            for key, _ in hot_keys:
                ttl_remaining = self.cache.ttl(key)
                if ttl_remaining < 60:  # Less than 60 seconds left
                    value = await self.db.fetch(key)
                    self.cache.set(key, value, ttl=3600)
                    logger.info(f"Pre-warmed key {key}")
```

---

## 10. Distributed Locks with Redis — SETNX and Redlock {#distributed-locks}

### 10.1 Why Distributed Locks?

Single-machine locks (mutexes, semaphores) don't work across process boundaries. When you have 100 app servers, you need a coordination mechanism that all of them can use.

### 10.2 SETNX — The Naive Approach

`SETNX` = SET if Not eXists. Returns 1 if set, 0 if key already existed.

```
Client A: SETNX lock:my_resource "client-A" -> 1 (lock acquired)
Client B: SETNX lock:my_resource "client-B" -> 0 (lock denied)
Client A: ... critical section ...
Client A: DEL lock:my_resource              -> lock released
Client B: SETNX lock:my_resource "client-B" -> 1 (now acquired)
```

**Fatal flaw**: What if Client A crashes before the DEL? The lock is held forever.

**Fix 1**: Add expiry.

```
# Old way (two commands, non-atomic — DANGEROUS):
SETNX lock:my_resource "client-A"
EXPIRE lock:my_resource 10

# Race condition: process dies between SETNX and EXPIRE → stuck lock
# Also: another process might EXPIRE a lock it doesn't hold

# Modern way (atomic, correct):
SET lock:my_resource "unique-id-A" NX PX 10000
# NX = only set if not exists
# PX 10000 = expire in 10,000 milliseconds
```

**Correct release** (must check ownership first):

```lua
-- Lua script (atomic in Redis):
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

This prevents Client B from releasing Client A's lock.

### 10.3 The Redlock Algorithm

SETNX on a single Redis node has a problem: if the Redis node fails after lock acquisition but before the operation completes, you could get two processes in the critical section (if a replica is promoted and doesn't have the lock key).

**Redlock** solves this for N independent Redis instances (not replicas — truly independent):

```
Algorithm (for 5 independent Redis nodes):

1. Get current time T1 (milliseconds)

2. Try to acquire the lock on ALL 5 nodes with:
   SET lock:resource <unique-random-token> NX PX <lock-ttl>
   Use a short timeout per node attempt (e.g., 5ms) to not block too long.

3. Count successful acquisitions. 
   Lock is acquired if: success_count >= 3 (majority = floor(N/2) + 1)
   AND total_elapsed_time < lock_ttl

4. If lock acquired:
   Actual validity time = lock_ttl - elapsed_time - clock_drift_factor
   
5. If lock NOT acquired (or validity time <= 0):
   Release on ALL nodes where acquisition succeeded.
   Wait a random time before retrying (to avoid livelock).

6. To release: send Lua delete script to ALL 5 nodes.
```

```python
import time
import uuid
import redis

class Redlock:
    QUORUM = None  # Computed as floor(N/2) + 1
    CLOCK_DRIFT_FACTOR = 0.01  # 1% drift assumed
    RETRY_COUNT = 3
    RETRY_DELAY = 0.2  # seconds
    
    def __init__(self, redis_nodes: list[redis.Redis], ttl_ms: int = 10000):
        self.nodes = redis_nodes
        self.ttl_ms = ttl_ms
        self.QUORUM = len(redis_nodes) // 2 + 1
    
    def acquire(self, resource: str) -> dict | None:
        token = str(uuid.uuid4())
        
        for attempt in range(self.RETRY_COUNT):
            acquired = 0
            start_time = time.time() * 1000  # ms
            
            for node in self.nodes:
                try:
                    result = node.set(
                        f"lock:{resource}", 
                        token, 
                        nx=True, 
                        px=self.ttl_ms
                    )
                    if result:
                        acquired += 1
                except redis.RedisError:
                    pass  # Treat errors as failed acquisitions
            
            elapsed = time.time() * 1000 - start_time
            validity = self.ttl_ms - elapsed - (self.ttl_ms * self.CLOCK_DRIFT_FACTOR)
            
            if acquired >= self.QUORUM and validity > 0:
                return {"resource": resource, "token": token, "validity": validity}
            else:
                # Release on nodes where we acquired
                self._release_on_nodes(resource, token)
                time.sleep(self.RETRY_DELAY * (0.5 + random.random()))
        
        return None  # Failed to acquire
    
    def release(self, lock: dict) -> None:
        self._release_on_nodes(lock["resource"], lock["token"])
    
    def _release_on_nodes(self, resource: str, token: str) -> None:
        release_script = """
        if redis.call("GET", KEYS[1]) == ARGV[1] then
            return redis.call("DEL", KEYS[1])
        else
            return 0
        end
        """
        for node in self.nodes:
            try:
                node.eval(release_script, 1, f"lock:{resource}", token)
            except redis.RedisError:
                pass
```

### 10.4 Redlock Controversy

Martin Kleppmann published a critique of Redlock arguing it's not safe for distributed systems where process pauses (GC pauses, VM suspension) can cause a lock to expire while still in use:

```
Timeline showing Redlock failure:

T=0    Client A acquires lock (validity: 30s)
T=5    Client A gets a 35-second GC pause (!) or VM suspend
T=35   Lock expires on Redis nodes (TTL reached)
T=36   Client B acquires the lock (valid!)
T=40   Client A's GC pause ends — it thinks it still holds the lock
T=40   Both A and B are in the critical section simultaneously!

Antirez (Redis creator) counter-argues this requires fencing tokens
(monotonic incrementing values) to protect against this. But fencing
requires the downstream resource (DB, file, etc.) to support and
check the fence token — adding complexity.
```

**Bottom line for interviews**: Redlock is appropriate for efficiency-based locks (avoiding duplicate work). For correctness-critical locks (financial transactions), use a system with true linearizability like Zookeeper or etcd.

---

## 11. Redis Pub/Sub for Cache Invalidation {#pubsub-invalidation}

### 11.1 The Problem Pub/Sub Solves

When you have multiple cache nodes or in-process caches (L1 caches in each app server), a write to the database must trigger invalidation across all of them.

```
Without Pub/Sub (polling approach):
  Each app server polls DB every N seconds: "Any updates since I last checked?"
  - Polling adds DB load
  - Latency = polling interval
  - Doesn't scale well

With Pub/Sub (push-based):
  DB update triggers a message to all cache nodes simultaneously
  - Latency = pub/sub delivery time (~1ms)
  - No polling load on DB
  - Scales with number of subscribers (zero extra cost)
```

### 11.2 Redis Pub/Sub Mechanics

```
Publisher (App Server on write):
  PUBLISH cache:invalidate "user:1234"

Subscriber (each App Server, in background thread):
  SUBSCRIBE cache:invalidate
  # Receives: "user:1234"
  # Action: delete from local L1 cache

OR use pattern subscriptions:
  PSUBSCRIBE cache:*
  # Receives all cache:invalidate, cache:refresh, cache:purge events
```

```python
import redis
import threading

class CacheInvalidationBus:
    def __init__(self, redis_client, local_cache):
        self.redis = redis_client
        self.local_cache = local_cache
        self.pubsub = redis_client.pubsub()
    
    def start_subscriber(self):
        """Run in a background thread"""
        self.pubsub.subscribe(**{
            "cache:invalidate": self._handle_invalidation,
            "cache:refresh":    self._handle_refresh,
            "cache:clear_all":  self._handle_clear_all,
        })
        
        thread = threading.Thread(
            target=self.pubsub.run_forever,
            kwargs={"sleep_time": 0.001},
            daemon=True
        )
        thread.start()
    
    def _handle_invalidation(self, message):
        key = message["data"].decode("utf-8")
        self.local_cache.delete(key)
        # Also delete from remote Redis if using a separate L2
        self.redis.delete(key)
    
    def _handle_refresh(self, message):
        key, new_value = message["data"].decode("utf-8").split(":", 1)
        self.local_cache.set(key, new_value)
    
    def _handle_clear_all(self, message):
        self.local_cache.clear()
    
    def publish_invalidation(self, key: str):
        """Called when a write happens"""
        self.redis.publish("cache:invalidate", key)
```

### 11.3 Pub/Sub Limitations and Alternatives

**Redis Pub/Sub Limitations:**

1. **Fire-and-forget**: If a subscriber is disconnected at the time of publish, it misses the message. No persistence.
2. **No acknowledgment**: Publisher doesn't know if any subscriber received the message.
3. **Not durable**: Messages aren't stored. Reconnecting subscriber starts fresh.

**Better alternatives for reliability:**

```
For at-least-once delivery: Use Redis Streams (XADD/XREAD/XACK)
  - Messages persist on stream until acknowledged
  - Subscribers can replay from last processed offset
  - Consumer groups for load-balanced processing

For durable messaging: Use Kafka, RabbitMQ, or SQS
  - Messages survive broker restarts
  - Full consumer group semantics
  - Replay from any offset

For simple invalidation where occasional missed messages are OK:
  Redis Pub/Sub is perfectly fine.
```

### 11.4 Two-Tier Invalidation (L1 + L2)

```
Architecture with L1 (in-process) and L2 (Redis) caches:

  [App-1]              [App-2]              [App-3]
  L1: {user:1 -> X}   L1: {user:1 -> X}   L1: {user:1 -> X}
       |                    |                    |
  [Redis L2 - user:1 -> X]  (shared remote cache)
       |
  [Database - user:1 -> X]

Write happens: user:1 -> Y

  DB update: user:1 = Y
  L2 update: redis.set("user:1", Y) OR redis.delete("user:1")
  L1 invalidation: publish("cache:invalidate", "user:1") to all app servers
  
  Each app server's subscriber thread receives the message:
    app-1.L1.delete("user:1")
    app-2.L1.delete("user:1")
    app-3.L1.delete("user:1")
```

---

## 12. Netflix EVCache — Multi-Region Memcached {#evcache}

### 12.1 Overview

Netflix's **EVCache** (Ephemeral Volatile Cache) is their distributed caching solution, built on top of Memcached. It serves over 30 million operations per second at peak.

The name tells you the philosophy:
- **Ephemeral**: Data can be lost; it's cache, not storage.
- **Volatile**: Data has TTL; it will expire.
- **Cache**: It's a cache layer, not a source of truth.

### 12.2 Architecture

```
Netflix Multi-Region EVCache Architecture:

  US-EAST-1                    EU-WEST-1                    AP-SOUTHEAST-1
  ┌─────────────────┐          ┌─────────────────┐          ┌─────────────────┐
  │  EVCache Cluster │         │  EVCache Cluster │         │  EVCache Cluster │
  │  ┌───┐ ┌───┐   │         │  ┌───┐ ┌───┐   │         │  ┌───┐ ┌───┐   │
  │  │MC1│ │MC2│   │         │  │MC4│ │MC5│   │         │  │MC7│ │MC8│   │
  │  └───┘ └───┘   │         │  └───┘ └───┘   │         │  └───┘ └───┘   │
  │  ┌───┐ ┌───┐   │         │  ┌───┐ ┌───┐   │         │  ┌───┐ ┌───┐   │
  │  │MC2│ │MC3│   │         │  │MC6│ │MC7│   │         │  │MC9│ │MC0│   │
  │  └───┘ └───┘   │         │  └───┘ └───┘   │         │  └───┘ └───┘   │
  └─────────────────┘          └─────────────────┘          └─────────────────┘
           │                            │                            │
           └────────────────────────────┴────────────────────────────┘
                              EVCache Client Library
                         (handles replication across regions)

Writes: Replicated to ALL regions synchronously (or async for non-critical data)
Reads:  From LOCAL region only (locality for latency)
```

### 12.3 Key EVCache Design Decisions

**Decision 1: Replication Groups**

Within a region, EVCache maintains multiple **replication groups** — essentially identical copies of the cache data. This provides:

- **Redundancy**: If one group loses nodes, another has the data.
- **Geographically distributed**: Groups can span availability zones.

```
US-EAST-1 with 3 Replication Groups:
  Group-A: us-east-1a nodes
  Group-B: us-east-1b nodes  
  Group-C: us-east-1c nodes

Writes go to ALL three groups.
Reads can come from ANY group (or a specific one for locality).
```

**Decision 2: Client-Side Replication**

The EVCache client library handles all replication, not the Memcached servers. This keeps the servers simple and moves complexity to the client (echoing the Facebook Memcached approach).

```python
class EVCacheClient:
    def __init__(self, replication_groups: list[list[MemcachedNode]]):
        self.groups = [MemcachedPool(nodes) for nodes in replication_groups]
    
    def set(self, key: str, value: bytes, ttl: int) -> bool:
        results = []
        for group in self.groups:
            try:
                results.append(group.set(key, value, ttl))
            except Exception as e:
                log.error(f"EVCache write failed for group: {e}")
                results.append(False)
        
        # Write is successful if majority of groups succeeded
        return sum(results) > len(self.groups) / 2
    
    def get(self, key: str) -> bytes | None:
        # Try local AZ group first (lowest latency)
        local_group = self._get_local_az_group()
        try:
            value = local_group.get(key)
            if value is not None:
                return value
        except Exception:
            pass
        
        # Fallback to other groups
        for group in self.groups:
            if group == local_group:
                continue
            try:
                value = group.get(key)
                if value is not None:
                    return value
            except Exception:
                pass
        
        return None  # Cache miss — call origin
```

**Decision 3: Zone-Fallback**

EVCache reads always prefer the local AWS availability zone to minimize latency. Only if the local group fails does it try other zones.

**Decision 4: Cross-Region Writes for High-Value Data**

For data that's expensive to recompute (e.g., personalization models, recommendation scores), EVCache replicates writes cross-region. For cheap-to-compute data (e.g., session tokens), it writes locally only and lets other regions cache independently.

### 12.4 EVCache vs Redis Cluster

| Dimension           | EVCache (Memcached)                     | Redis Cluster                          |
|---------------------|-----------------------------------------|----------------------------------------|
| Data structures     | String only                             | Rich (lists, sets, sorted sets...)     |
| Replication         | Client-side, across AZs and regions     | Server-side, primary→replica           |
| Cross-region        | Native support                          | Requires CRDT or custom replication    |
| Persistence         | None                                    | RDB + AOF                              |
| Scale at Netflix    | 30M+ ops/sec                           | Not used at this scale at Netflix      |
| Operational model   | Simple stateless nodes                  | Stateful cluster with slot management  |

---

## 13. Facebook's Memcache at Scale {#facebook-memcache}

### 13.1 The Paper That Changed How We Think About Caching

In 2013, Facebook published *"Scaling Memcache at Facebook"* (NSDI 2013), describing how they operate one of the largest Memcached deployments in the world. It is required reading for any senior engineer.

Key numbers at time of publication:
- **Billions** of cache requests per second
- **Thousands** of Memcached servers
- **Multi-region** deployment (US + EU + Asia)
- **Petabytes** of cached data

### 13.2 Architecture: Clusters Within Regions

```
Facebook's Regional Cache Architecture:

  Region: US-WEST
  ┌──────────────────────────────────────────────────────┐
  │  Frontend Cluster 1          Frontend Cluster 2       │
  │  [Web/App Servers]           [Web/App Servers]        │
  │         │                          │                  │
  │  [memcached pool]          [memcached pool]           │
  │  (client-side sharding)    (client-side sharding)     │
  └──────────────────────────────────────────────────────┘
                    │                 │
          [Regional Pool] (shared across frontend clusters)
          (for data too hot to shard within one cluster)
                    │
          [Storage Cluster] (MySQL + McSqueal)
```

**Key insight**: Facebook does NOT use Memcached clusters in the traditional sense. They use **mcrouter** (a Memcached proxy/router) in front of individual Memcached instances. Each web server connects to mcrouter, which handles:

- Consistent hashing across Memcached pools
- Replication to multiple pools
- Request routing between regional and local pools

### 13.3 The Demand Fill Problem

When thousands of web servers all experience a cache miss simultaneously:

```
1,000 web servers, popular key "trending_videos":
  - All 1,000 hit mcrouter simultaneously
  - All 1,000 see a MISS
  - All 1,000 query MySQL simultaneously
  → MySQL is hit with 1,000 identical queries

Facebook's solution: Leases

SET lease on cache miss:
  - Web server asks for "trending_videos"
  - Memcached returns: MISS + lease token (64-bit ID)
  - Web server fetches from DB
  - Web server stores result WITH lease token

Subsequent servers asking for same key during lease period:
  - Memcached returns: WAIT (lease held by another)
  - Web server waits ~10ms and retries cache
  - When first server stores result, WAIT resolves to HIT

This limits DB fan-out to exactly 1 per stale key.
```

### 13.4 Thundering Herd at Regional Level

When a cache cluster is rebuilt (after failure), millions of requests hit the database. Facebook's solution:

**Gutter pools**: Small (~1% size) clusters that act as fallback when primary Memcached servers are unavailable. Requests that would miss in failed primary pool go to gutter pool (which has its own warm data). This limits the DB exposure during failures.

```
Normal: Web Server -> Primary Pool (e.g., mc001) -> DB (on miss)
Failure: Web Server -> mc001 FAILS
         -> Gutter Pool (mc_gutter) -> DB (on miss, but gutter is smaller)
         
Gutter serves ~1% of traffic (its cache fill rate), drastically
reducing DB load compared to a cold primary.
```

### 13.5 Stale Reads and Replica Lag

Facebook runs MySQL replicas in each data center. Web servers read from local replicas. After a write to the primary MySQL:

```
Timeline:
  T=0  Web Server writes to Primary MySQL (US-EAST)
  T=0  Writes invalidation to Memcached (delete key)
  T+?  Replica MySQL (US-WEST) receives the write (replication lag: 0-200ms)
  T+?  US-WEST reads from MySQL replica — gets stale data
  T+?  US-WEST caches stale data in US-WEST Memcached

Solution: Remote markers (rmarkers)
  1. Before invalidating local cache, set a "remote marker" in Memcached.
  2. Web servers in REMOTE regions that see a cache miss AND a remote marker
     know to read from PRIMARY MySQL (not local replica).
  3. Once replication catches up and the primary write is visible locally,
     the remote marker is removed.
```

---

## 14. McSqueal — MySQL to Memcached Invalidation {#mcsqueal}

### 14.1 The Invalidation Pipeline Problem

With thousands of MySQL tables and millions of cache keys, how does Facebook ensure every write to MySQL triggers the right cache invalidation?

The naive approach: have every application explicitly delete cache keys after DB writes.

Problems:
- **Hard to maintain**: Every developer must remember to invalidate.
- **Race conditions**: Application can crash between DB write and cache delete.
- **Not scalable**: As code evolves, cache dependencies become unclear.

### 14.2 The McSqueal Solution

McSqueal reads MySQL's binary log (binlog) and automatically derives which cache keys need invalidation.

```
Architecture:

  MySQL Primary
       │
       ├── Binlog (sequence of all writes: INSERT, UPDATE, DELETE)
       │
  [McSqueal Daemon]  (reads binlog like a replica)
       │
       ├── Parses each write event
       ├── Maps table + row changes to cache key patterns
       ├── Generates DELETE commands for affected cache keys
       │
  [Invalidation Queue] (Scuba / internal pub-sub)
       │
  [Cache Invalidation Workers]
       │
  [Memcached Pool] -- DELETE user:1234 -- DELETE user_friends:1234
```

### 14.3 Binlog → Cache Key Mapping

```
MySQL Binlog Event:
  UPDATE users SET name = 'Bob' WHERE id = 1234

McSqueal mapping (configured per table):
  table: users
  primary_key: id
  cache_key_templates:
    - "user:{id}"
    - "user_profile:{id}"
    - "user_feed_header:{id}"

McSqueal generates DELETEs:
  - DELETE user:1234
  - DELETE user_profile:1234
  - DELETE user_feed_header:1234
```

This mapping is maintained by engineers as a configuration file, separate from application code.

### 14.4 Ordering and Consistency

Since McSqueal reads from the binlog (which is ordered and persistent), cache invalidations:

1. **Never miss a write**: Binlog is the source of truth. Even if app servers crash, the binlog eventually triggers invalidation.
2. **Are ordered per-row**: Within a single row, invalidations happen in write order.
3. **Cross-row consistency is NOT guaranteed**: Two rows updated in the same transaction may invalidate in different order across different Memcached nodes.

```
Consistency guarantee provided:
  ✓ Eventual invalidation of ALL affected keys
  ✓ Monotonic progress (binlog position only moves forward)
  ✗ Real-time consistency (lag = binlog consumer lag, usually <1s)
  ✗ Cross-key atomicity (different keys may invalidate at different times)
```

---

## 15. Regional vs Global Caching {#regional-vs-global}

### 15.1 The Core Trade-Off

```
Global Cache Architecture:
  ┌───────────────────────────────────────────────────────────────┐
  │  Region A (Users)        ──write──>  [Global Cache Cluster]   │
  │  Region B (Users)        ──write──>  (single authoritative     │
  │  Region C (Users)        ──read───   cache, e.g., US-EAST-1)  │
  └───────────────────────────────────────────────────────────────┘
  
  Pros: Perfect consistency. One place to invalidate.
  Cons: Reads from EU/Asia cross the Atlantic/Pacific (30-200ms added latency)
        Single point of failure for all regions
        Doesn't scale beyond one region's capacity

Regional Cache Architecture:
  ┌───────────────────────────────────────────────────────────────┐
  │  [US Cache]    [EU Cache]    [Asia Cache]                      │
  │       │              │            │                            │
  │  US Users        EU Users    Asia Users                       │
  │  (reads local)  (reads local) (reads local)                   │
  └───────────────────────────────────────────────────────────────┘
  
  Pros: Low latency reads (sub-ms from local cache)
        Regional fault isolation
  Cons: Cache coherence across regions is hard
        Cross-region invalidation adds complexity
```

### 15.2 When to Use Global Cache

- **Admin data**: Small amount of configuration data that rarely changes.
- **Distributed transactions**: When you need guaranteed consistency across all regions.
- **Small organizations**: When you don't yet have multi-region infrastructure.
- **Writes from one region only**: When your write path is centralized.

### 15.3 When to Use Regional Cache

- **High-traffic read-heavy workloads**: Netflix video metadata, Facebook social feeds.
- **User-regional affinity**: Users mostly access their own data (EU users → EU cache).
- **Latency-sensitive**: Gaming, real-time recommendations.
- **Independence**: Regions should be able to operate independently during partitions.

### 15.4 Hybrid: Regional Cache with Global Invalidation

Many large systems use a hybrid approach:

```
Write in US-EAST:
  1. Write to Primary DB (US-EAST)
  2. Invalidate US-EAST regional cache (immediate)
  3. Publish invalidation to global event bus (Kafka)
  
Global Invalidation Workers (one per region):
  - Consume from Kafka
  - Invalidate local regional cache when message arrives
  - Lag: Kafka delivery time (usually <100ms cross-region)

Read in EU-WEST:
  - Hits EU regional cache
  - May get stale data for up to ~100ms after a US write
  - Acceptable for most social/content workloads
```

---

## 16. Cache Warming {#cache-warming}

### 16.1 The Cold Cache Problem

When you deploy a new cache instance (or restart after a failure), it starts completely empty. Every request is a cache miss, hitting the database.

```
Cold cache scenario:
  Normal: 95% cache hit rate → DB handles 5% of traffic
  Cold:   0% cache hit rate → DB handles 100% of traffic
  
  If DB is sized for 5% of traffic (as is typical), a cold cache
  causes immediate DB overload → cascading failures.
```

### 16.2 Cache Warming Strategies

**Strategy 1: Lazy Warming (Cache-Aside)**

Do nothing special. Let the cache warm up naturally as requests come in. Safe but slow — traffic during the warming period hits the database.

Use **circuit breakers** to limit DB fan-out:

```python
class CircuitBreaker:
    def __init__(self, max_db_qps: int, cache, db):
        self.max_qps = max_db_qps
        self.current_qps = 0
        self.cache = cache
        self.db = db
    
    def get(self, key: str):
        value = self.cache.get(key)
        if value:
            return value
        
        if self.current_qps >= self.max_qps:
            # Circuit open: return stale or error rather than hit DB
            return self.cache.get_stale(key) or None
        
        self.current_qps += 1
        try:
            value = self.db.fetch(key)
            self.cache.set(key, value)
            return value
        finally:
            self.current_qps -= 1
```

**Strategy 2: Pre-warming Before Deploy**

Before switching traffic to the new cache, run a warming script:

```python
async def warm_cache(cache, db, hot_keys_source):
    """
    Run this script BEFORE routing traffic to new cache cluster.
    hot_keys_source: file, DB query, or analytics of top-N accessed keys
    """
    hot_keys = await hot_keys_source.get_top_keys(n=1_000_000)
    
    # Batch fetch from DB
    async with db.batch_context() as batch:
        for key in hot_keys:
            batch.add(key)
        
        values = await batch.execute()
    
    # Batch write to cache
    pipeline = cache.pipeline()
    for key, value in zip(hot_keys, values):
        pipeline.set(key, value, ttl=3600)
    pipeline.execute()
    
    logger.info(f"Cache warmed with {len(hot_keys)} keys")
```

**Strategy 3: Cache Shadowing (Mirror Warming)**

Run the new cache cluster in parallel with the existing one, with all writes going to both. The new cache is pre-warmed before it takes any reads.

```
Phase 1 (shadow):
  All writes -> Old Cache + New Cache (shadow)
  All reads  -> Old Cache
  [Wait until New Cache's key distribution matches Old Cache]

Phase 2 (gradual rollout):
  All writes -> Old Cache + New Cache
  1% reads   -> New Cache
  99% reads  -> Old Cache
  [Monitor hit rate on New Cache]

Phase 3 (full cutover):
  All writes -> New Cache
  All reads  -> New Cache
  Old Cache decommissioned
```

**Strategy 4: Snapshot Restoration**

For Redis, take an RDB snapshot from the current cache and load it into the new instance.

```bash
# On existing Redis:
redis-cli BGSAVE  # Create RDB snapshot
scp /var/lib/redis/dump.rdb new-redis-server:/var/lib/redis/

# On new Redis (before starting):
# Place dump.rdb in Redis data directory
# Redis loads it on startup

# Note: This works for Redis but not Memcached (no persistence)
```

**Strategy 5: Read-Through Cache Warming**

Configure the cache layer to automatically fetch from the database on miss without application involvement.

```python
class ReadThroughCache:
    def __init__(self, cache, db, ttl=3600):
        self.cache = cache
        self.db = db
        self.ttl = ttl
    
    def get(self, key: str):
        value = self.cache.get(key)
        if value is not None:
            return value
        
        # Automatic DB fetch — no application code needed
        value = self.db.fetch(key)
        if value is not None:
            self.cache.set(key, value, ttl=self.ttl)
        
        return value
```

---

## 17. Cache Bypass {#cache-bypass}

### 17.1 When to Bypass the Cache

Sometimes the cache is not just unnecessary but harmful. Knowing when to bypass is a mark of senior engineering judgment.

**Bypass scenarios:**

1. **Consistency requirements**: Financial transactions, inventory checks. "How many tickets are left?" needs a DB read — the cache could be stale.

2. **Admin/audit paths**: When you need the ground truth for auditing, reporting, or debugging.

3. **Large, one-time reads**: A data export reading millions of rows would pollute the cache with data never read again, evicting hot data.

4. **Cache thundering herd mitigation**: During recovery from a stampede, deliberately bypass the broken layer.

5. **Debug requests**: When a user reports stale data, support engineers can bypass cache to see what the DB actually has.

6. **Cache validation**: Periodic requests that go around the cache to verify cache correctness.

### 17.2 Implementing Cache Bypass

```python
class CacheAwareDataLayer:
    BYPASS_HEADER = "X-Cache-Bypass"
    BYPASS_PATHS = {"/admin/", "/api/export/", "/api/audit/"}
    
    def get_data(self, request, key: str):
        # Check explicit bypass flag
        if self._should_bypass(request, key):
            return self.db.fetch(key)
        
        # Normal cache-aside
        value = self.cache.get(key)
        if value is not None:
            return value
        
        value = self.db.fetch(key)
        self.cache.set(key, value)
        return value
    
    def _should_bypass(self, request, key: str) -> bool:
        # Admin bypass header (must be authenticated)
        if request.headers.get(self.BYPASS_HEADER) and request.user.is_admin:
            metrics.increment("cache.bypass.admin")
            return True
        
        # Path-based bypass
        for bypass_path in self.BYPASS_PATHS:
            if request.path.startswith(bypass_path):
                metrics.increment("cache.bypass.path")
                return True
        
        # Circuit breaker: if cache is unhealthy, bypass to DB
        if self.cache.health_status() == "DEGRADED":
            metrics.increment("cache.bypass.health")
            return True
        
        return False
```

### 17.3 Cache Bypass Risks

**The Bypass Thundering Herd**: If all requests bypass the cache (e.g., a bad deploy sets the bypass flag on 100% of traffic), your database faces 100x its normal load.

**Mitigation**:
- Rate-limit bypass requests per key per second.
- Alert when bypass rate exceeds a threshold (e.g., 5% of traffic).
- In circuit breaker mode, bypass only a small percentage of traffic.

---

## 18. Pros, Cons, Limitations, and Unsolved Problems {#limitations}

### 18.1 Pros of Distributed Caching

- **Latency reduction**: Sub-millisecond reads vs milliseconds from DB.
- **Throughput multiplier**: Cache absorbs read load, DB focuses on writes.
- **Cost reduction**: Fewer DB instances needed (DB is expensive; cache is cheap per GB).
- **Tail latency smoothing**: P99 latency improves dramatically with caching.
- **Database protection**: Cache acts as a traffic shock absorber during spikes.

### 18.2 Cons and Known Limitations

- **Operational complexity**: Another distributed system to operate, monitor, and tune.
- **Cache coherence burden**: Developers must explicitly manage invalidation.
- **Memory cost**: Cache is all-RAM; RAM is expensive for large datasets.
- **Not a source of truth**: Data loss on cache failure; must always have DB as authoritative.
- **Debugging difficulty**: Stale data bugs are subtle and hard to reproduce.
- **Cold start problem**: New deployments start slow; must implement warming.
- **Size vs freshness trade-off**: Small cache = more misses; large cache = more stale data risk.

### 18.3 Unsolved or Partially-Solved Problems

**Problem 1: Cache Consistency Under Partition**

When a network partition separates cache nodes from the database, you cannot guarantee both availability AND consistency. Existing solutions either sacrifice freshness or availability.

**Problem 2: Cache Poisoning Prevention**

If an attacker or bug writes incorrect data to the cache, it can persist until TTL expiry. There's no simple mechanism to validate cache entries without going to the DB.

**Problem 3: Cross-Region Strongly Consistent Caching**

No widely-adopted solution exists for a distributed cache that provides strong consistency across geographically distributed regions without unacceptable latency. CRDT-based caches (like Riak) provide eventual consistency but not linearizability.

**Problem 4: Dynamic TTL Optimization**

There is no generally applicable algorithm to automatically determine the optimal TTL for a given key, balancing freshness vs. DB load. Current practice is manual tuning or static TTLs.

**Problem 5: Cache Warm-up at Scale**

Warming millions of keys before they're needed (pre-warming) requires knowing which keys WILL be needed — a prediction problem that's not solved in general.

**Problem 6: Hot Key (Hotspot) Mitigation**

A single key accessed by millions of concurrent requests can overwhelm even a Redis primary. Solutions (local mirroring, read replicas, key sharding with suffixes) are complex and application-specific.

**Problem 7: Cache Layer Observability**

Understanding cache behavior at the key level (hit rate per key, eviction patterns, access frequency) is still primitive in most cache systems. You often can't tell WHY you're getting evictions without deep instrumentation.

---

## 🤖 AGENT DISCUSSION {#agent-discussion}

### Q1: Why is 16,384 hash slots specifically chosen for Redis Cluster? Why not 65,536 or 1,000?

**A:** 16,384 is a deliberate trade-off. The cluster's gossip messages include a bitmap of which slots each node owns. A bitmap of 16,384 bits = 2,048 bytes (2KB) per gossip message. This is small enough to send frequently (every 100ms) without consuming significant bandwidth even in a large cluster. If they used 65,536 slots, gossip messages would be 8KB — 4x larger, adding up to meaningful bandwidth overhead at scale. Below 16,384 (say, 1,000 slots), you have poor distribution granularity when resharding or adding nodes. 16,384 was the sweet spot that keeps gossip small while allowing fine-grained slot distribution. Importantly, the maximum recommended cluster size is around 1,000 nodes, and 16,384 slots / 1,000 nodes = ~16 slots per node — still enough granularity for balanced distribution.

---

### Q2: Can a Redis Cluster run without replicas? What are the failure modes?

**A:** Yes, you can run Redis Cluster with only primary nodes (no replicas). The cluster will still function for data distribution and sharding. However, if ANY primary node fails, the cluster becomes unavailable for the slot range that node owned (not just degraded — commands to those slots return CLUSTERDOWN errors). With replicas, the cluster can promote a replica and continue serving requests within the failover timeout (~10-30 seconds). A replica-less cluster has zero tolerance for node failure. For testing or cost-sensitive non-production environments, replica-less is fine. In production, always run at least 1 replica per primary. The minimum recommended production configuration is 6 nodes (3+3).

---

### Q3: How does consistent hashing handle the case where a virtual node placement is unlucky — say, all three primary virtual nodes cluster near each other on the ring?

**A:** This is a real risk with purely random vnode placement. If a physical node's virtual nodes happen to cluster, one arc of the ring becomes very large, overloading the next physical node clockwise. Solutions include: (1) Deterministic placement using a function of node ID and vnode index, ensuring even spacing by construction rather than chance; (2) After initial placement, detect imbalance (any node holding >X% more than average) and re-place problematic vnodes; (3) Using many more vnodes (150+ per node as Cassandra does) — the law of large numbers ensures statistical balance even with random placement. Cassandra uses 256 vnodes by default specifically to smooth out ring imbalance.

---

### Q4: If Redlock requires 5 independent Redis instances, what's the minimum infrastructure setup that makes this safe? Can I use 5 replicas of a single Redis primary?

**A:** No, 5 replicas of a single primary would not satisfy Redlock's requirements. Redlock's safety depends on the N instances being genuinely independent — no shared points of failure. If all 5 are replicas of one primary, and that primary fails, all replicas lose in-flight data. The correct setup: 5 completely separate Redis instances, ideally on separate physical machines, separate power circuits, and separate network paths. In cloud environments: 5 Redis instances in different availability zones (or even different regions for extreme cases). Each runs in standalone mode (not cluster mode — Redlock explicitly does not work correctly across a Redis Cluster). The cost and complexity of 5 standalone instances is why many teams use etcd or Zookeeper (which have consensus built in) for locks that require the highest safety guarantees.

---

### Q5: What happens to in-flight requests during a Redis Sentinel failover? How do clients handle the transition?

**A:** During failover (typically 10-30 seconds), clients may experience failures. The exact behavior depends on client implementation: (1) Some clients fail-fast: return errors until they discover the new primary via Sentinel; (2) Others retry: watch for NOAUTH or READONLY errors that indicate they're talking to a replica or disconnected node, then re-query Sentinel for the new primary address; (3) Modern clients (e.g., Jedis with JedisSentinelPool, StackExchange.Redis) maintain a Sentinel connection and subscribe to the +switch-master pub/sub channel — they update their connection pool within seconds of the failover completing. Best practice: clients should have retry logic with jitter, handle the brief failure window gracefully (return 503 or serve stale), and have circuit breakers to prevent DB overload during the Sentinel failover transition.

---

### Q6: Netflix EVCache replicates writes to all regions synchronously. What are the implications for latency and availability?

**A:** Synchronous cross-region replication means a write to EVCache in US-EAST must wait for confirmation from EU-WEST and AP-SOUTHEAST before returning success to the application. Cross-region WAN latency is typically 80-200ms. This makes synchronous cross-region writes extremely expensive for latency-sensitive write paths. In practice, Netflix uses synchronous replication only for their highest-value data (where the cost of re-computing from origin is very high) and uses asynchronous replication for most cache content. For asynchronous writes, the write returns as soon as the local region confirms, and other regions receive the update eventually (usually within 200ms). For availability: if one region's cache cluster is down, synchronous writes would fail or timeout — Netflix uses quorum-based writes (succeed if majority of regions confirm) to handle regional failures gracefully.

---

### Q7: Facebook's lease mechanism prevents stampedes. But what prevents a stampede immediately after the lease holder fails (before populating the cache)?

**A:** This is a real gap. If the lease holder (the web server that acquired the lease) crashes or takes too long, other servers are stuck waiting. Facebook's implementation has a lease expiry time (typically a few seconds). After the lease expires: (1) Another server can acquire a new lease and fetch from DB; (2) The stampede is limited to one new fetch rather than hundreds — the lease converts a large stampede to a small one (but not zero). Additionally, Facebook monitors lease wait times: if a key consistently takes long to populate (long-running DB query), they increase the lease timeout. For truly slow computations, they use a separate async computation path with a placeholder value ("computing...") returned to users immediately.

---

### Q8: How does McSqueal handle multi-statement transactions in MySQL? If a transaction updates 5 tables, does it generate 5 separate invalidation events?

**A:** Yes, MySQL's binlog in ROW format emits one event per modified row, even within a transaction. The events are wrapped in BEGIN...COMMIT markers. McSqueal sees: BEGIN, row_event(table_A, id=1), row_event(table_B, id=1), row_event(table_C, id=5), row_event(table_D, id=2), row_event(table_E, id=9), COMMIT. McSqueal processes each row event independently and generates its corresponding cache invalidations. The cache invalidations are NOT atomic — table_A's cache key is invalidated before table_E's. During this window, a reader could see the new value for table_A but the old value for table_E. Facebook's engineering culture treats this as acceptable eventual consistency. For strong cross-key consistency, the application must use a different pattern (e.g., read from primary DB, not replica, until all invalidations are processed).

---

### Q9: What's the difference between cache eviction and cache invalidation? Why does it matter?

**A:** **Eviction** is the cache removing items because it's running out of space (LRU removes least recently used, LFU removes least frequently used). The data may still be valid — you just don't have room for it. **Invalidation** is explicitly removing or marking an item as stale because the underlying data changed. The key difference: evicted items were probably correct data you ran out of room for; invalidated items are stale data you must not serve. Conflating them leads to bugs: you might think you're invalidating but you're actually letting items sit until they're evicted (long after the data changed). Also matters for metrics: high eviction rate = your cache is too small; high invalidation rate = your data changes frequently (maybe your TTL is too long, or you're caching volatile data).

---

### Q10: Can you implement a write-through cache with atomicity guarantees using Redis?

**A:** Fully atomic write-through (where cache and DB are updated atomically, with rollback if either fails) is not achievable with Redis alone — you'd need distributed transactions (2PC) between Redis and your database, which is very expensive and fragile. In practice, write-through is implemented with best-effort consistency: (1) Write to DB first; (2) Write to Redis; (3) If Redis write fails, log and allow TTL to naturally expire the stale value. The DB is always the source of truth. Some teams improve this with the Transactional Outbox Pattern: instead of writing to Redis directly, write an "update cache" event to a DB table within the same DB transaction. A background worker reads this outbox and updates Redis. This gives you at-least-once delivery (the event survives crashes) but still not atomic with the cache write.

---

### Q11: How does Redis handle memory pressure? What are the different eviction policies?

**A:** Redis has 8 eviction policies, selected via `maxmemory-policy`:

- `noeviction`: Return error on writes when memory full (safe, but causes errors)
- `allkeys-lru`: Evict least recently used key from ALL keys
- `volatile-lru`: Evict LRU key only from keys WITH a TTL set
- `allkeys-lfu`: Evict least frequently used key from ALL keys
- `volatile-lfu`: Evict LFU key only from keys with TTL
- `allkeys-random`: Evict randomly from ALL keys
- `volatile-random`: Evict randomly from keys with TTL
- `volatile-ttl`: Evict the key with the shortest remaining TTL

For cache use cases: `allkeys-lru` or `allkeys-lfu` are most common. LFU (added in Redis 4.0) is better for workloads with long-lived hot keys — it won't evict a key that was accessed millions of times just because it wasn't accessed in the last few seconds. LRU is better for recency-biased workloads. Redis's LRU is approximate (samples 5 keys by default, picks the least recently used among them) — not exact LRU — for performance reasons.

---

### Q12: Explain the CAP theorem implications of the different caching strategies for a multi-region deployment.

**A:** A multi-region distributed cache must choose between Consistency and Availability when a network partition separates regions. Regional caches (AP): Each region serves its own cache, reads are always available even if inter-region network fails, but data may diverge (stale reads). Global cache (CP): One authoritative cache, all regions must reach it; if network fails, EU region's cache becomes unavailable (or must serve potentially stale local reads). Most large-scale systems choose AP for caches because the cost of unavailability (users get errors) is higher than the cost of brief staleness. The typical mitigation is short TTLs and fast invalidation pipelines, which reduce the staleness window to seconds rather than minutes. Choosing CP makes sense for financial data (inventory counts, account balances) where incorrect reads have real consequences.

---

### Q13: What is cache pollution and how do you prevent it in distributed caches?

**A:** Cache pollution occurs when the cache fills with data that is accessed rarely (or only once), evicting hot, frequently-accessed data. This decreases the effective hit rate. Common causes: (1) Large scans (SELECT * with no WHERE clause — millions of rows loaded into cache, never to be re-read); (2) Cold data prefetching (aggressively prefilling the cache with data users haven't requested yet); (3) Long TTLs on unpopular items. Prevention strategies: (1) Use separate cache pools for "scan" workloads vs. "hot" OLTP workloads; (2) Use LFU eviction (tracks frequency, not just recency — resists scan pollution); (3) Do NOT cache results of administrative queries, batch jobs, or analytics; (4) "Cache on second access" policy: only cache an item if it has been requested at least twice (requires a separate bloom filter or counter to track first-access).

---

### Q14: A cache returns stale data. How do you debug it? Walk through the investigation process.

**A:** Step 1: Confirm the data IS stale in the cache. Use `redis-cli GET <key>` directly and compare to `SELECT * FROM table WHERE id=X` in the DB. Step 2: Check TTL. `redis-cli TTL <key>` — was the TTL set correctly? A very long TTL means you might be reading legitimately stale data. Step 3: Check when the key was last written. Use `redis-cli OBJECT FREQ <key>` or check application logs for SET operations. Step 4: Trace the write path. Was the invalidation code reached? Add a log: "Invalidating cache key X after DB write" and check for it in logs around the time of the relevant DB update. Step 5: Check Pub/Sub delivery. If using pub/sub invalidation, did the invalidation message reach all subscribers? Check subscriber connection status and message receipt logs. Step 6: Check for race conditions in the write path (write-around scenario where DB was updated but cache invalidation failed silently). Step 7: Check cluster topology — is the key actually on the node you think it is? Verify with `redis-cli CLUSTER KEYSLOT <key>`.

---

### Q15: How do you handle the case where the same logical entity is stored under multiple cache keys (denormalization)?

**A:** This is the fan-out invalidation problem. User "Alice" might be cached as: `user:1234` (profile), `user:1234:friends` (friend list), `user:1234:posts` (recent posts), `feed:friend:1` through `feed:friend:5000` (Alice appears in 5,000 friends' feeds). When Alice's profile updates, you must invalidate ALL of these keys. Strategies: (1) Tag-based invalidation: associate all these keys with tag "user:1234". When user updates, invalidate the tag, which triggers deletion of all associated keys. Redis doesn't natively support tags, but libraries like RedisTaggedCache implement this via a SET of keys per tag + iteration delete. (2) Event sourcing: publish a "user.updated" event; each component that maintains derived cache keys subscribes and invalidates its own keys. (3) TTL-based laziness: don't invalidate derived keys at all; let them TTL out. Accept a few seconds of stale denormalized data.

---

### Q16: How does Redis handle persistence during a failover in Redis Cluster?

**A:** When a primary fails and a replica is promoted: (1) The replica has ALL data replicated from the primary up to the point of last replication sync. There may be some recent writes (the last few milliseconds before failure) that hadn't been replicated yet — these are LOST. Redis Cluster does not guarantee zero data loss on failure; it provides best-effort synchronous replication. (2) The new primary starts serving traffic immediately with whatever data it has. (3) If Redis persistence (AOF) is enabled on the primary, the replica can potentially replay the AOF to recover the missing writes — but this is complex and rarely done in practice. (4) The `min-replicas-to-write` and `min-replicas-max-lag` settings can be configured to make primaries refuse writes if replication falls too far behind, reducing data loss at the cost of availability. For truly zero data loss, you need a consensus-based system or synchronous replication with write acknowledgment from the replica before returning success.

---

### Q17: How does a well-designed distributed cache handle schema evolution? For example, when you change the structure of a cached object.

**A:** Schema evolution in distributed caches is tricky because you can't atomically update all cached values simultaneously. Common approaches: (1) Version the cache key: `user:v2:1234` vs `user:v1:1234`. Deploy new code that reads v2, writes v2. Old v1 keys naturally expire via TTL. No migration needed — cold start the new schema. (2) Embed version in the cached value: `{"_v": 2, "name": "Alice", "email": "..."}`. Read code checks `_v` field and upgrades if needed (lazy migration on read). (3) TTL-based rollover: if the schema change is non-breaking (adding a new optional field), old cached values simply lack the new field — code must handle absent fields as defaults. (4) Cache wipe: simplest but causes a cold start. For most changes, option 1 (versioned keys) is safest and most explicit.

---

### Q18: What is the "thundering herd at region launch" problem and how do you solve it?

**A:** When you launch a new region (e.g., a new AWS region for geographic expansion), the regional cache is completely cold. All user requests from that region go to the origin (which may be in another region), or worse, hammer the database. The problem compounds because: (1) Cross-region latency means users in the new region experience terrible performance; (2) The origin (other region) suddenly receives extra load from the new region. Solutions: (1) Shadow traffic period: route a small % of traffic to the new region for weeks before full launch, letting the cache warm naturally with real traffic patterns. (2) Bulk pre-warming: extract popular keys from the source region's cache (using `redis-cli --scan`, or Memcached's cachedump), transfer the data, and load it into the new region before routing traffic. (3) Cache tiering: new region falls back to the nearest warm region for misses, gradually building its own cache. (4) Traffic ramping: route 1% → 5% → 20% → 100% of traffic to the new region over several hours or days.

---

### Q19: When should you NOT use a distributed cache?

**A:** Cache-first design is often over-applied. Avoid distributed caching when: (1) Your data changes every second or faster — the cache hit rate will be near zero and you've added complexity for no benefit. (2) Your queries are unique (each user gets a highly personalized response) — cache hit rate is low because there are too many distinct cache keys. (3) Your database is already fast enough (sub-5ms) and you haven't profiled a bottleneck — premature optimization. (4) Your data must be strongly consistent — if you can't tolerate even a 1-second stale read, you don't want a cache in this path. (5) Your dataset is smaller than available RAM on one machine — a single-instance Redis is simpler than a distributed cache. (6) Regulatory requirements mandate audit trails or encryption-at-rest that your cache doesn't provide — some data should never be cached. The right question is always: what problem does this cache solve, and is the cost (complexity, coherence, ops burden) worth the benefit?

---

### Q20: How do the major cloud providers handle distributed caching, and how do their managed services differ?

**A:** AWS ElastiCache for Redis: Fully managed Redis Cluster or Sentinel, automatic failover, auto-scaling of read replicas, Multi-AZ deployment. Does NOT support cross-region replication natively for Redis Cluster (only for primary-replica mode via Global Datastore). AWS ElastiCache for Memcached: Fully managed Memcached, auto-discovery via configuration endpoint (replaces manual client-side DNS), no replication (Memcached philosophy). GCP Memorystore for Redis: Fully managed Redis, supports Redis Cluster mode since 2023, Memorystore for Valkey (a Redis fork). Azure Cache for Redis: Supports Redis Cluster, Enterprise tier uses Redis Enterprise (from Redis Ltd) with active-active geo-replication — this is the only major cloud managed offering with native strong multi-region consistency (using CRDT-based conflict resolution). For most teams, managed services eliminate the operational overhead of running Redis Cluster yourself (node failures, upgrades, backup, monitoring) at the cost of slightly less configurability and more expense per GB.

---

### Q21: Explain the write-ahead log approach for cache durability in Redis and its performance implications.

**A:** Redis's AOF (Append-Only File) is functionally a write-ahead log for cache durability. Every write command is appended to the AOF file. On restart, Redis replays the AOF to reconstruct state. Three sync modes: (1) `appendfsync always` — fsync after every write. 100% durable, but very slow (disk I/O on every command, typically 1-5K writes/sec max vs. hundreds of thousands without AOF). (2) `appendfsync everysec` — fsync every second. At most 1 second of data loss on crash. ~10-20% throughput reduction vs. no persistence. (3) `appendfsync no` — OS decides when to flush. Maximum throughput, but can lose minutes of data. For a pure cache (where data loss is acceptable — you can repopulate from DB), AOF is often disabled entirely. For Redis used as a data store (session management, rate limiting counters), `everysec` is the typical production choice balancing durability and performance. AOF files are periodically compacted with BGREWRITEAOF which replaces the log with the minimal commands needed to reconstruct current state.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS {#interview-questions}

---

### Question 1: Design a distributed caching layer for a social media feed. How would you handle cache invalidation when a user posts a new photo?

**Answer:**

This is a classic fan-out invalidation problem that tests your understanding of cache architecture at scale.

First, clarify the problem. A social media feed is read-heavy (millions of reads per second vs. thousands of writes per second) and tolerates slightly stale data (users won't notice if a feed updates 2-3 seconds after a post). The cache must scale to tens of millions of DAUs.

**Cache architecture:** Use a regional cache (Redis Cluster or Memcached with mcrouter) per data center. Each cache node holds a partition of all feed objects. Feed pages are cached as: `feed:{user_id}:page:1`, with a TTL of 60-300 seconds. Individual posts are cached as: `post:{post_id}` with a TTL of 24 hours (posts don't change frequently).

**The fan-out problem:** When user Alice (who has 5,000 followers) posts a photo, naive invalidation requires invalidating 5,000 feed cache entries simultaneously. This is a write amplification problem. At scale (celebrities with millions of followers), this is catastrophic.

**Solution — Hybrid push/pull:**
- For users with fewer than N followers (e.g., N=10,000): **push model** — invalidate all followers' feed caches on write. The fan-out is bounded and manageable.
- For "celebrity" users (>N followers): **pull model** — don't cache their posts in followers' feeds. When a follower reads their feed, the application merges: (1) cached feed of non-celebrity posts + (2) live fetch of recent celebrity posts. Celebrity posts are cached separately with a short TTL (5-10s). This trades some read latency for write simplicity.

**Invalidation mechanism:** Use Redis Pub/Sub (or Kafka for reliability) to broadcast invalidation events. When Alice posts, the write path publishes `{"type": "new_post", "user_id": "alice", "post_id": "xyz", "followers": ["bob", "carol", ...]}`. Cache invalidation workers receive this event and delete affected feed cache keys across all cache nodes.

**Read-your-writes:** Alice should see her own post immediately. Use sticky sessions: after posting, Alice's read requests go to the primary database (bypassing cache) for 5 seconds, then return to normal cache-first reads.

**Consistency trade-off:** Accept eventual consistency — followers may see the new post up to TTL (60-300s) late. This is acceptable for social media. Financial systems would require a different approach.

---

### Question 2: What happens when a Redis Cluster node loses its connection to a majority of the cluster? Explain the split-brain scenario and how Redis handles it.

**Answer:**

A split-brain in Redis Cluster occurs when a network partition divides the cluster into two or more groups that cannot communicate with each other.

**The scenario:** Imagine a 6-node cluster (3 primary + 3 replica) split into two groups: Group A (Primary-1, Primary-2, Replica-1, Replica-2) and Group B (Primary-3, Replica-3). Group B is isolated from the others.

**What happens in Group B:** Primary-3 cannot reach Group A nodes. Group A's nodes cannot reach Primary-3. After `cluster-node-timeout` (default 15s), Group A marks Primary-3 as FAIL and elects Replica-3 as the new Primary-3... wait, no. Replica-3 is in Group B. Group A cannot elect a new primary for Group B's slots because Group A doesn't have a valid replica for those slots. Group A's nodes mark Primary-3 slots as unavailable (CLUSTERDOWN) for commands targeting those slots.

**What happens in Group B:** Replica-3 might try to start a failover election. It sends FAILOVER_AUTH_REQUEST to all primaries. However, Group B only has Primary-3 (which is the node being replaced). Group B cannot achieve a majority vote (needs 2 out of 3 primaries). No election succeeds. Primary-3 continues operating (serving slots 10923-16383) thinking it's the legitimate primary.

**After partition heals:** Primary-3 rejoins the cluster. The cluster's configEpoch (a logical clock) resolves the conflict — whichever node has the higher configEpoch wins. If no election happened in Group A (because there was no available replica), Primary-3 simply reconnects and the cluster resumes. If Group A had somehow found a new primary for those slots, Primary-3 would demote to replica.

**Redis's split-brain protection:** The `cluster-require-full-coverage` setting (default: yes) causes all nodes to stop accepting writes if any slot is uncovered. This prevents writing to a partition that doesn't have a majority. For availability, set `cluster-require-full-coverage no`, accepting that the healthy partition serves its slots while the isolated node is unreachable.

**Key insight for interviews:** Redis Cluster prefers availability (AP) in split-brain scenarios. It does not use a Raft-style strong consensus protocol for every write — only for failover elections. This means Redis Cluster can, in theory, serve writes in both partitions during a split, with potential data divergence. This is an intentional trade-off for performance.

---

### Question 3: Explain the Redlock algorithm in detail and the criticism leveled against it by Martin Kleppmann. Where is Redlock safe to use?

**Answer:**

**Redlock mechanics (detailed):** Redlock acquires a lock by writing to a majority (floor(N/2)+1) of N independent Redis instances with a short timeout per attempt. If a majority responds before the lock's TTL expires, the lock is acquired with a validity window = TTL - elapsed_time - clock_drift. If not, all acquired nodes are released. To release: run a Lua script that checks ownership token before deleting.

**Why N must be odd and at least 5:** With 3 nodes, any 1 failure means you need ALL remaining 2 to succeed — too fragile. 5 nodes tolerate 2 simultaneous failures while still achieving majority (3 of 5). The instances must be truly independent (different machines, different AZs) to make N failures truly improbable simultaneously.

**Kleppmann's critique (2016):** Martin Kleppmann published a detailed critique arguing Redlock is unsafe for "correctness" use cases. The core argument: process pauses (GC pauses, VM suspension, slow system calls) can cause a process to believe it still holds a lock after the lock has expired and been acquired by another process. Example: Client A acquires Redlock with 30s TTL. Client A has a 35-second GC pause. Lock expires. Client B acquires the lock. Client A's GC pause ends — it believes it still holds the lock. Both A and B are in the critical section. Kleppmann argues the only safe solution requires **fencing tokens**: a monotonically increasing number returned with the lock. The protected resource (e.g., a database) must check and reject tokens that are not the latest.

**Antirez's response:** Redis creator Salvatore Sanfilippo agreed fencing tokens are a more complete solution but argued that Kleppmann's scenario requires an unrealistically long process pause AND the scenario Kleppmann describes (two processes simultaneously in a critical section) is also possible with Zookeeper locks under similar process pause conditions. The fundamental issue is the asynchronous model of distributed systems.

**Where Redlock IS safe:** Efficiency-based locking, where two processes entering the critical section simultaneously causes redundant work but not data corruption. Examples: duplicate cron job execution, duplicate email send prevention, distributed rate limiting. In these cases, if the lock fails and two processes both proceed, the consequence is at most a duplicate computation — not incorrect data.

**Where Redlock is NOT safe:** Correctness-critical operations: financial transactions, inventory management, any operation where two concurrent executions produce incorrect state. For these, use etcd or Zookeeper (which provide linearizable writes with proper lease mechanisms and fencing).

---

### Question 4: A write to your database must propagate to cache, but your cache and database are separate systems. How do you guarantee at-least-once cache invalidation without 2PC?

**Answer:**

Two-phase commit (2PC) between cache and database is rarely used — it's slow and adds the database as a coordinator for every write. The common solutions trade strict atomicity for eventual consistency with at-least-once delivery.

**Solution 1: Transactional Outbox Pattern**

Within the same database transaction as your write, insert an invalidation event into an `outbox` table:

```sql
BEGIN;
  UPDATE users SET name = 'Bob' WHERE id = 1234;
  INSERT INTO cache_outbox (key, action, created_at) 
    VALUES ('user:1234', 'DELETE', NOW());
COMMIT;
```

A separate outbox processor (Debezium, a custom daemon) reads the `cache_outbox` table and sends the DELETE to cache. Mark processed events with a processed_at timestamp (don't delete them — use for replay). Guarantees: the invalidation event is created if and only if the DB write succeeds (same transaction). The outbox processor delivers it at-least-once (retries on failure). Failure mode: the outbox processor crashes after invalidating cache but before marking the event processed — it will re-process and re-invalidate (idempotent deletes, so safe).

**Solution 2: Change Data Capture (CDC) via Binlog (McSqueal approach)**

Read the database's write-ahead log (MySQL binlog, Postgres WAL). For every committed write, derive the affected cache keys and send invalidations. This is McSqueal's approach at Facebook. At-least-once guarantee comes from the WAL's persistence — the WAL is retained until the consumer (CDC reader) confirms it has processed each offset. If the consumer crashes and restarts, it replays from the last confirmed offset.

**Solution 3: Saga Pattern with Compensating Transactions**

If cache update fails after DB write: log the failed invalidation. A background reconciliation job periodically finds DB records newer than their corresponding cache entries and re-invalidates. This is at-least-once with a potentially large delay on failure (up to the reconciliation interval).

**The key insight:** You're accepting eventual consistency (the invalidation will happen, but maybe not instantly) in exchange for not needing distributed transactions. The window between DB write and cache invalidation is your consistency gap — minimize it through fast pipelines (binlog latency ~1ms) and retry logic.

---

### Question 5: How would you design a cache warming system for a 50TB Redis Cluster being migrated to new hardware?

**Answer:**

50TB of Redis data cannot be warmed via application requests (would take too long) or simple RDB restoration (the data format might differ between hardware/versions). This requires a carefully engineered migration.

**Phase 1: Assessment**

Before anything, understand the data: What is the key distribution? TTL distribution? Access pattern? Use `redis-cli --scan --count 1000` with sampling to get representative key information. What percentage of data is "hot" (accessed frequently) vs "cold" (rarely accessed)? For a 50TB cache, probably 20-30% of keys account for 80% of reads (Pareto principle).

**Phase 2: Strategy Selection**

For a live migration with minimal downtime:

**Option A: Online Resharding (if upgrading within Redis Cluster)**
- Add new nodes to existing cluster (don't remove old ones yet)
- Redis Cluster's `CLUSTER RESHARD` migrates slots one by one
- Traffic continues serving from old nodes until data migrates to new nodes
- After migration completes, decommission old nodes
- Estimated time: ~50TB / (network speed between nodes). At 1Gbps = ~111 hours. At 10Gbps = ~11 hours. Must have 10GbE inter-node links for this to be practical.

**Option B: Read-Replica Promotion**
- Set up new hardware as Redis replicas of existing primary nodes
- Wait for replication to sync (initial RDB copy + ongoing replication)
- Once replica lag is <100ms, perform planned failover: promote replicas to primaries
- Cut-over is seconds (just a pointer switch)
- This is the safest approach: new hardware is fully warm before any traffic touches it

**Option C: Dual-Write Period (for full cluster replacement)**
- New cluster comes up empty
- Configure application to write to BOTH old and new cluster
- Reads come from old cluster (warm)
- After N days (enough to warm the new cluster's hot keys via dual-write), switch reads to new cluster
- Monitor hit rate on new cluster; it should reach the old cluster's hit rate within the dual-write period

**Phase 3: Hot-Key Pre-Warming**

Regardless of strategy, identify the top 5-10M hot keys (keys accessed >100/sec) and explicitly pre-load them before switching traffic. Use Redis keyspace notifications or client-side access logs to identify hot keys.

**Phase 4: Gradual Traffic Migration**

Don't switch 100% of traffic at once. Use weighted routing: 1% new cluster → monitor P99 latency and hit rate → 10% → 50% → 100%. Roll back at any stage if hit rate drops below threshold.

**Monitoring success:** Target hit rate within 5% of old cluster's baseline within 24 hours of full traffic switch.

---

### Question 6: A key is accessed 1 million times per second. Explain the "hot key" problem and all viable solutions.

**Answer:**

A key accessed 1 million times per second is a serious hot key problem. Even a Redis primary handling 100,000-200,000 operations per second will be overwhelmed by a single key at 1M/sec. The key sits on exactly one hash slot, served by exactly one primary node — you cannot scale it by adding more primaries.

**Solution 1: Local In-Process Cache (L1 Cache)**

Keep a small in-process cache (Java's Caffeine, Python's functools.lru_cache) in each application server. Cache the hot key locally with a very short TTL (500ms-2s). If you have 500 app servers, 1M req/sec = 2,000 req/sec per server. Each server accesses Redis once per TTL (500ms), so Redis receives: 500 servers × 2 req/sec = 1,000 req/sec. This reduces Redis load by 1,000x. Trade-off: Up to TTL seconds of stale data per server, and data can vary briefly between servers.

**Solution 2: Key Replication with Suffix Sharding**

Store the hot key on multiple Redis nodes by appending a shard suffix:

```
user:config:1 -> Redis-Node-1
user:config:2 -> Redis-Node-2
...
user:config:10 -> Redis-Node-10

Client reads: 
  key = f"user:config:{random.randint(1, 10)}"
  value = redis.get(key)
```

Now 1M req/sec is spread across 10 nodes = 100K/sec each. Writes must update ALL 10 suffixed keys. Trade-off: Write amplification, and keys can be momentarily out of sync during update propagation.

**Solution 3: Read Replicas per Shard**

Add read replicas specifically to the shard that holds the hot key. Redis Cluster supports multiple replicas per primary, and you can configure client-side logic to send reads to replicas. 10 replicas + 1 primary = 11 nodes serving the hot key.

**Solution 4: Separate Dedicated Cache Pool**

Isolate the hot key on its own dedicated Redis instance (not part of the cluster). Route requests for this key specifically to the dedicated instance. This prevents the hot key from impacting other cache traffic.

**Solution 5: CDN or Edge Cache**

If the hot key is read-only configuration data or public content, push it to a CDN (Cloudflare, Fastly). CDN edge nodes cache it globally, and 1M reads become 0 reads to your Redis (after initial population). TTL on the CDN determines staleness.

**Real-world recommendation:** Layer solutions 1 + 4 (local L1 cache + dedicated pool) for the most common production hot key scenario.

---

### Question 7: How does cache coherence work when you have both an L1 (in-process) cache and an L2 (Redis) cache in a distributed system?

**Answer:**

Two-tier caching (L1 + L2) is extremely common in high-performance systems. L1 gives nanosecond reads; L2 gives consistent shared state. The coherence problem arises when a DB write must invalidate data in L1 caches across ALL application servers.

**The invalidation chain:**

```
DB write happens:
  1. Update primary DB
  2. Delete/update L2 cache (Redis) — one operation
  3. Notify ALL app servers to delete their L1 cache

Step 3 is the hard part: 500 app servers, each with its own L1 cache.
```

**Mechanism: Redis Pub/Sub for L1 Invalidation**

Each app server subscribes to a Redis Pub/Sub channel `cache:invalidate` on startup (in a background thread). When a write happens:

1. Write to DB
2. `redis.publish("cache:invalidate", "user:1234")` (or delete L2 directly + publish)
3. All app servers' background threads receive the pub/sub message
4. Each server deletes `user:1234` from its local L1 cache

Delivery time: ~1ms (pub/sub is near-instantaneous on a LAN). So L1 caches are stale for at most ~1ms after a write.

**Failure mode:** If an app server is momentarily disconnected from Redis Pub/Sub, it misses invalidation messages. Solution: use a short TTL on L1 cache (e.g., 5-10 seconds) as a safety net. Even if a server misses an invalidation, the data expires soon.

**The double-check pattern:** After a pub/sub miss (server reconnects), it should assume its L1 cache is stale and flush it or lower its TTL to ensure rapid expiry.

**Version numbers for coherence:**

A robust approach stores a version counter in Redis alongside each value:

```python
def get(key):
    # Check L1 first
    l1_entry = l1_cache.get(key)
    
    # Verify L1 is not stale by checking version
    current_version = redis.get(f"version:{key}")
    
    if l1_entry and l1_entry.version == current_version:
        return l1_entry.value  # L1 is fresh
    
    # L1 stale or missing — fetch from L2
    value = redis.get(key)
    version = current_version
    
    l1_cache.set(key, L1Entry(value=value, version=version))
    return value
```

This adds a Redis round-trip to every L1 miss but provides strong coherence guarantees.

---

### Question 8: Describe how you would implement cache-aside with TTL for a distributed system, and identify all the race conditions that could lead to data inconsistency.

**Answer:**

Cache-aside (lazy loading) is the most common caching pattern. The application code explicitly checks the cache, falls back to the database on a miss, and populates the cache. Let's enumerate all the race conditions.

**Basic implementation:**

```python
def get_user(user_id: str) -> User:
    key = f"user:{user_id}"
    cached = cache.get(key)
    if cached:
        return deserialize(cached)
    
    user = db.fetch_user(user_id)
    cache.set(key, serialize(user), ttl=3600)
    return user
```

**Race Condition 1: Double DB Fetch**

Two threads both see a cache miss and both query the DB. Result: two identical queries to the DB (wasted work, but not inconsistent). Solution: Probabilistically rare; accept it or use a distributed lock on the fetch.

**Race Condition 2: Stale Write After Invalidation**

```
T=1  Thread A: cache miss, queries DB (gets v1)
T=2  Thread B: writes v2 to DB, deletes cache key
T=3  Thread A: stores v1 in cache (over-writing the deletion!)
T=4  Cache has v1; DB has v2 → inconsistency until TTL
```

Solution: After writing to DB, instead of just deleting the cache key, use a **write timestamp** or **version number**. Cache storage should check: "Is the version I'm storing newer than what's currently in the cache?" Use a Lua script for this check-and-set.

```lua
-- Only cache if version is newer
if redis.call("GET", KEYS[1]..":version") < ARGV[2] then
    redis.call("SET", KEYS[1], ARGV[1])
    redis.call("SET", KEYS[1]..":version", ARGV[2])
    redis.call("EXPIRE", KEYS[1], ARGV[3])
end
```

**Race Condition 3: Cache Population During Invalidation**

```
T=1  Thread A: cache hit (v1)
T=2  Thread B: writes v2 to DB
T=3  Thread B: deletes cache key (key gone)
T=4  Thread A: stores v1 in cache (from its earlier read)
T=5  Cache has v1; DB has v2
```

This is the same as Race Condition 2. The version-based solution handles it.

**Race Condition 4: Expiry During Long Operations**

```
T=1  Thread A: cache hit, starts processing (takes 60 seconds)
T=2  Cache TTL expires for the key
T=3  Thread A: uses the expired (but locally held) value for 60 seconds
```

This is not a cache race condition per se — the application holds a local variable. It becomes a problem only if the application makes additional cache reads expecting fresh data during a long operation.

**Race Condition 5: Cold Start During High Load (Stampede)**

Covered in Section 9. Probabilistic Early Recomputation or distributed locks.

**Summary of protections:**
- Version-stamped writes prevent stale re-population
- Short TTLs (60-300s) bound the inconsistency window
- Distributed locks prevent stampede
- Monitoring: track cache-vs-DB value divergence with periodic sampling

---

### Question 9: Facebook needed to handle cross-datacenter cache invalidation. Walk through the remote marker solution they describe in their Memcache paper.

**Answer:**

Facebook operates multiple datacenters, each with its own MySQL replica and Memcached pool. The challenge: after a write in Datacenter A (primary), the MySQL replica in Datacenter B takes 50-500ms to receive the change. During this window, what should happen when Datacenter B's web servers read data?

**The problem without remote markers:**

```
T=0   User writes profile update (Datacenter A, primary MySQL)
T=0   Datacenter A cache invalidated (DEL user:1234 in A's memcached)
T=0   Replication event in flight (50ms transit time to DC-B)
T=10ms  User's next request routes to Datacenter B
T=10ms  DC-B web server: cache miss (key was pre-existing, not yet invalid in DC-B)
T=10ms  DC-B web server: reads from DC-B MySQL replica → gets OLD value (replica lag!)
T=10ms  DC-B stores OLD value in DC-B's memcached (now stale data is cached!)
T=50ms  Replication completes in DC-B: DC-B cache invalidated
T=55ms  Next reader: cache miss, reads from DC-B replica (now updated), caches correct value
```

The stale data (cached at T=10ms) could persist for the full TTL (hours!) even though the replica caught up at T=50ms.

**The remote marker solution:**

Before invalidating the local (DC-A) cache, set a remote marker (rmarker) in DC-A's memcached: `rmarker:user:1234 = 1` with TTL slightly longer than max expected replication lag.

In DC-B, when a web server sees a cache miss: (1) Check if `rmarker:user:1234` exists in DC-B's memcached (it would have been replicated from DC-A if using replication, OR the rmarker is set in a globally-accessible layer). (2) If rmarker exists: read from REMOTE (DC-A) PRIMARY MySQL, not local replica. This ensures fresh data. (3) Cache the fresh data in DC-B. (4) The rmarker expires after the replication lag window → subsequent reads go back to local replica.

**Why this works:**

The rmarker's presence tells DC-B's web servers: "there's a pending replication event; don't trust the local replica yet." By routing the read to the primary (authoritative) database, DC-B gets the new value and caches it correctly. The rmarker expires once the replication has caught up (expiry time > max expected replica lag).

**Cost:** A small percentage of reads (those within the replication lag window after writes) hit the primary database cross-region — adding 50-200ms latency for those requests. This is acceptable — it's a small fraction of reads, and the alternative is serving incorrect cached data.

---

### Question 10: Your cache hit rate suddenly drops from 92% to 40%. Walk through your diagnosis process and list all possible causes.

**Answer:**

A hit rate drop from 92% to 40% is a critical incident. This halves your cache effectiveness and likely 3-4x your database load. Systematic diagnosis:

**Step 1: Determine when it started**

Check monitoring dashboards for the exact timestamp. Was it correlated with a deployment? A traffic pattern change? A specific event (product launch, bot attack)?

**Step 2: Check for cache evictions**

`redis-cli INFO stats | grep evicted_keys`. If evictions jumped dramatically, your cache is full and evicting data faster than it can be repopulated. Causes: (1) Traffic spike (more data needed than cache capacity); (2) Cache memory reduced (misconfiguration); (3) Large value ingestion polluting the cache (cache pollution). Solution: increase cache memory, or investigate what data is filling the cache (scan for unexpected large keys with `redis-cli --bigkeys`).

**Step 3: Check key distribution changes**

Has the set of keys being requested changed? If your application started requesting keys that don't exist in the cache (new features, user segment changes, attack pattern), you'll see high miss rates on those new key patterns. Check access logs for key patterns and their miss rates.

**Step 4: Check TTL distribution**

Were TTLs recently shortened? If TTLs changed from 3600s to 60s, keys expire 60x faster, requiring 60x more DB reads to maintain the same hit rate. Check recent config changes.

**Step 5: Check for a thundering herd**

Was there a large cache invalidation event (e.g., a DB migration, a cache wipe, a bulk invalidation)? After a mass invalidation, the hit rate drops to near zero and recovers gradually as keys are re-populated. Look for sudden drops in key count.

**Step 6: Check for hot key migration**

In Redis Cluster, if a resharding operation moved a high-traffic hot key to a different slot and that slot's data is cold, hit rate drops while the new slot warms up.

**Step 7: Check for cache node failure**

If a cache node went down and your client is treating the missing node as "miss" (rather than routing to a replica), ~(1/N)% of keys are suddenly always missing. With 10 nodes, one failure = ~10% of keys permanently missing. Combined with thundering herd on DB for those keys, hit rate could drop significantly.

**Step 8: Check application changes**

New code might be bypassing the cache (cache bypass logic changed), generating new cache key patterns (key format change without migration), or forgetting to write to cache after DB reads. Code review recent deployments.

**Step 9: Check for bot/scraper traffic**

Bots requesting random user IDs or product IDs that don't exist will show up as pure cache misses. Check access logs for unusual request patterns.

**Remediation after diagnosis:**

For each cause, the remedy is different: (1) Evictions → scale cache; (2) Short TTLs → tune TTL config; (3) Node failure → restore node and allow replication; (4) New traffic patterns → pre-warm new key patterns; (5) Bot traffic → rate limiting at the edge. Always have alerting on cache hit rate with a threshold (e.g., alert if hit rate < 85%) to catch this before it causes a full DB overload incident.

---

*End of Distributed Caching — Chapter 34*

*Next: Chapter 35 — Message Queues and Event Streaming at Scale*
