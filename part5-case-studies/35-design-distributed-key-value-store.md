# Design a Distributed Key-Value Store (DynamoDB / Redis Cluster / Cassandra)

> **Difficulty**: Staff / Principal Engineer
> **Interview Frequency**: High (FAANG, distributed systems roles)
> **Core Themes**: Consistent hashing, replication, quorums, vector clocks, LSM trees, gossip protocol

---

## 📋 Introduction

A distributed key-value store is the foundational primitive of modern large-scale systems. It provides Get(key), Put(key, value), and Delete(key) operations across a cluster of nodes, surviving node failures and scaling to petabytes of data.

Understanding how to build one tests the deepest layers of distributed systems knowledge — this is why it appears at Staff and Principal Engineer interviews at companies like Amazon, Google, Meta, and LinkedIn.

### Real-World Systems and Their Scale

| System | Scale | Consistency | Primary Use Case |
|--------|-------|-------------|-----------------|
| **Amazon DynamoDB** | Exabytes of data, 10M+ req/sec | Tunable (strong/eventual) | User sessions, carts, metadata |
| **Apache Cassandra** | Petabytes, used by Netflix, Apple | Tunable | Time-series, user activity, IoT |
| **Redis Cluster** | Terabytes, billions of ops/day | Eventual | Caching, sessions, leaderboards |
| **etcd** | Gigabytes | Strong (Raft) | Kubernetes config, service discovery |
| **FoundationDB** | Petabytes | ACID (layer 2) | Snowflake metadata, Apple CloudKit |

### The Amazon Dynamo Paper (2007)

The Dynamo paper published by DeWitt, Hastorun, Jampani, et al. at Amazon (2007) is one of the most influential papers in distributed systems. It introduced or popularized: consistent hashing with virtual nodes, quorum-based reads/writes, vector clocks for conflict detection, hinted handoff, anti-entropy with Merkle trees, and gossip protocol for membership. DynamoDB, Cassandra, Riak, and Voldemort are all descendants of the Dynamo design.

---

## 📝 Requirements Gathering

### Functional Requirements

1. `Get(key)` → Returns value or null if key does not exist
2. `Put(key, value)` → Stores or overwrites the value for a key
3. `Delete(key)` → Removes the key-value pair
4. Keys and values are arbitrary byte arrays (no schema)
5. Key size: max 2KB; Value size: max 400KB (DynamoDB limits)

### Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Read/Write throughput | 10,000 requests/second per node, 1M+ total |
| Latency (p99) | < 10ms for reads, < 20ms for writes |
| Availability | 99.999% (5.26 min/year downtime) |
| Fault tolerance | Survive 2 simultaneous node failures |
| Data scale | 100TB total, growing to 1PB |
| Replication | Data replicated to N=3 nodes by default |
| Consistency | Tunable: strong or eventual |

### Consistency Models Explained

```
STRONG CONSISTENCY:
  After a successful write, every subsequent read reflects that write.
  Real-world: bank balance, inventory count
  Cost: higher latency (must wait for all replicas to confirm)

EVENTUAL CONSISTENCY:
  After a write, reads may return stale data for a brief period.
  Eventually (milliseconds to seconds) all replicas converge.
  Real-world: shopping cart, social media likes
  Cost: application must handle stale reads and potential conflicts

CAUSAL CONSISTENCY:
  If write A causally precedes write B, all processes see A before B.
  "You should see your own writes" — weaker than strong, stronger than eventual
```

---

## 📊 Back-of-Envelope Estimation

### Throughput and Nodes

```
Target: 1,000,000 requests/second (read + write)
Per-node capacity: 10,000 requests/second (conservative)
Number of nodes needed: 1,000,000 / 10,000 = 100 nodes

With N=3 replication:
  Each write goes to 3 nodes
  Write capacity: 100 nodes * 10,000/sec / 3 (replication factor) = ~333,000 writes/sec
  Read capacity (with quorum R=2): reads split across 3 copies
    = 100 * 10,000 / (10,000/3) ~= 300,000 reads/sec
  Total: ~600,000-700,000 ops/sec with headroom for 1M+
```

### Storage

```
Total data: 100TB
Replication factor: N=3
Raw storage needed: 100TB * 3 = 300TB

Per-node storage: 300TB / 100 nodes = 3TB per node
(Modern SSD-based nodes: 8-32TB per node -- easily fits)

Key-value overhead:
  Key index (B-tree/LSM): ~100 bytes overhead per key
  1 billion keys * 100 bytes = 100GB per node (index overhead)
  Bloom filter per SSTable: ~10 bits per key
  1 billion keys * 10 bits = 1.25GB per node (bloom filters)
```

### Network

```
Write path:
  Client --> Coordinator --> 3 replica nodes
  Payload: 2KB average value + 200 byte header
  1M writes/sec * 2.2KB = 2.2GB/s total write traffic
  Per node: 2.2GB/s / 100 nodes = ~22MB/s (very manageable)

Read path (quorum R=2):
  Coordinator queries 2 nodes
  1M reads/sec * 2.2KB = 2.2GB/s total read traffic
  Per node: similar to writes

Gossip protocol:
  Each node gossips to 3 others every second
  Message size: ~100 bytes (cluster state delta)
  100 nodes * 3 * 100 bytes = 30KB/s cluster overhead (negligible)
```

---

## 🏗️ High Level Design (HLD)

### System Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                           CLIENTS                                    │
│  Applications using Get/Put/Delete with configurable consistency     │
└──────────────────────────────┬───────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     CLIENT LIBRARY / SDK                             │
│  - Knows cluster topology (node ring)                                │
│  - Routes requests to correct coordinator                            │
│  - Handles retries and failover                                      │
│  - Configures consistency level (ONE/QUORUM/ALL)                    │
└──────────────────────────────┬───────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     COORDINATOR NODE                                 │
│  - Any node in the cluster can be coordinator                        │
│  - Determines which N nodes own this key (via consistent hash ring)  │
│  - Forwards requests to N replica nodes                              │
│  - Waits for W writes / R reads to acknowledge (quorum)             │
│  - Returns response to client                                        │
└──────────────────────────────┬───────────────────────────────────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
        ┌──────────┐    ┌──────────┐    ┌──────────┐
        │  Node A  │    │  Node B  │    │  Node C  │
        │ Primary  │    │ Replica  │    │ Replica  │
        │ Replica  │    │          │    │          │
        │          │    │          │    │          │
        │ Storage  │    │ Storage  │    │ Storage  │
        │ Engine   │    │ Engine   │    │ Engine   │
        │ (LSM)    │    │ (LSM)    │    │ (LSM)    │
        └──────────┘    └──────────┘    └──────────┘
                               │
                    ┌──────────┼──────────┐
                    ▼          ▼          ▼
             ┌──────────┐ ┌──────────┐ ┌──────────┐
             │  Node D  │ │  Node E  │ │  Node F  │
             │ ...      │ │ ...      │ │ ...      │
             └──────────┘ └──────────┘ └──────────┘
```

### Consistent Hash Ring

```
                    CONSISTENT HASH RING
                    (with virtual nodes)

                          Node A
                        /    vA1
                  vF2 /       \
                 /             \ vA2
         Node F                  \
              \                  vA3
              vF1                 |
               |                 |
              vF3                vB1
               |                 |
         Node E                vB2   Node B
              \                  \
              vE3                 \ vB3
                \                  \
                vE2                vC1
                  \               /
                  vE1          vC2   Node C
                     \        /
                      vD3  vC3
                      /
                   vD2
                  /
                vD1
               Node D

  Each physical node has K=150 virtual nodes (vnodes)
  Total ring positions: 6 nodes * 150 = 900 vnodes
  Key is hashed --> position on ring
  Walk clockwise --> first 3 physical nodes = replicas
```

---

## 🔍 Deep Dive

### 1. Consistent Hashing — Why Not Simple Hashing?

**The problem with naive hashing**: If you use `hash(key) % N` (N = number of nodes), adding or removing one node requires remapping almost ALL keys. In a 100-node cluster, removing one node requires moving 99% of data.

**Consistent hashing solution**: Keys and nodes are both mapped to positions on a circular hash ring (0 to 2^64 - 1). A key is owned by the first node clockwise from its hash position. When you add a node, it only takes over keys that were between it and its predecessor — on average 1/N of the total data. When you remove a node, its keys move to the next clockwise node — again, only 1/N of data moves.

```
┌──────────────────────────────────────────────────────────────────────┐
│           CONSISTENT HASHING: Adding a Node                         │
│                                                                      │
│  BEFORE (3 nodes):                                                   │
│      Ring: A ----- B ----- C ----- (back to A)                     │
│      Key K1 maps to A (closest clockwise from K1's hash)            │
│      Key K2 maps to B                                                │
│      Key K3 maps to C                                                │
│                                                                      │
│  Adding Node D between A and B:                                      │
│      Ring: A -- D -- B ----- C ----- (back to A)                   │
│      Key K1 still maps to A (unchanged)                              │
│      Keys between A and D now map to D (moved from B to D!)        │
│      Key K2 still maps to B (unchanged)                              │
│      Key K3 still maps to C (unchanged)                              │
│                                                                      │
│  Only ~25% of keys moved (those between A and D).                   │
│  With naive hashing, ALL keys would have been remapped.             │
└──────────────────────────────────────────────────────────────────────┘
```

### 2. Virtual Nodes (Vnodes) — Why They Are Essential

Without vnodes, consistent hashing has a load imbalance problem: if nodes happen to cluster together on the ring, some nodes get far more data than others.

```
┌──────────────────────────────────────────────────────────────────────┐
│               VIRTUAL NODES SOLVE LOAD IMBALANCE                    │
│                                                                      │
│  WITHOUT VNODES (3 physical nodes, unlucky placement):               │
│      A ──────────────────── B ─── C ─── A                          │
│        ^                                                             │
│        A covers 80% of the ring, B and C each cover 10%            │
│        A is severely overloaded!                                     │
│                                                                      │
│  WITH VNODES (each node has 3 virtual nodes):                        │
│      vA1 ─ vB1 ─ vC1 ─ vA2 ─ vC2 ─ vB2 ─ vA3 ─ vB3 ─ vC3 ─      │
│      Each physical node covers 33% of ring (much more even)         │
│                                                                      │
│  Additional benefits of vnodes:                                      │
│  - When a node fails, its vnodes distribute data to MANY other nodes│
│    (not just one successor) -- faster recovery, less hotspots       │
│  - When adding a node, take a few vnodes from each existing node    │
│    -- even redistribution without any single-node hotspot           │
│  - Heterogeneous nodes: a bigger node gets more vnodes proportional │
│    to its capacity (e.g., 200 vnodes vs 100 for a smaller node)     │
└──────────────────────────────────────────────────────────────────────┘

Cassandra uses 256 vnodes per node by default.
DynamoDB uses a similar virtual partition approach.
```

### 3. Replication Strategy

In a ring-based system, how are N replicas placed?

```
┌──────────────────────────────────────────────────────────────────────┐
│                    REPLICATION ON THE RING                          │
│                                                                      │
│  N = 3 (replication factor)                                          │
│                                                                      │
│  When storing key K:                                                 │
│  1. Hash K to get position P on ring                                │
│  2. Walk clockwise from P                                            │
│  3. First 3 DISTINCT PHYSICAL NODES encountered are the replicas   │
│     (not first 3 vnodes, which might all be on the same machine)   │
│                                                                      │
│  Example ring: vA1 - vB1 - vA2 - vC1 - vB2 - vC2 - vA3            │
│  Key K hashes between vB1 and vA2:                                  │
│    First node: A (from vA2)                                          │
│    Second node: C (from vC1) -- skip vB2 since we already have A?  │
│    Wait -- correct algorithm:                                        │
│    Walk clockwise, collect 3 distinct physical nodes:               │
│    vA2 -> node A (replica 1)                                         │
│    vC1 -> node C (replica 2)                                         │
│    vB2 -> node B (replica 3)                                         │
│    Done. Replicas: [A, C, B]                                        │
│                                                                      │
│  Cassandra also supports rack/AZ awareness:                          │
│  Ensure replicas are in different racks or Availability Zones        │
│  to survive AZ-level failures                                        │
└──────────────────────────────────────────────────────────────────────┘
```

### 4. Quorum-Based Reads and Writes

The fundamental theorem: R + W > N guarantees that at least one node in any read set overlaps with the write set, ensuring you always read the most recent write.

```
┌──────────────────────────────────────────────────────────────────────┐
│               QUORUM CONFIGURATIONS (N=3)                           │
│                                                                      │
│  Configuration | W | R | R+W | Consistency  | Best For             │
│  ─────────────────────────────────────────────────────────────────  │
│  Write-heavy   | 1 | 3 |  4  | Strong       | Write throughput,    │
│                |   |   |     |              | reads rare           │
│  Read-heavy    | 3 | 1 |  4  | Strong       | Read throughput,     │
│                |   |   |     |              | writes rare          │
│  Balanced      | 2 | 2 |  4  | Strong       | General purpose      │
│  (Dynamo def.) |   |   |     |              | (Dynamo uses this)  │
│  Eventual      | 1 | 1 |  2  | Eventual     | Maximum throughput,  │
│                |   |   |     | (R+W <= N)   | tolerate staleness  │
│                                                                      │
│  WRITE FLOW (W=2, N=3):                                             │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  Client --> Coordinator                                      │   │
│  │    Coordinator sends to 3 nodes simultaneously              │   │
│  │    Waits for 2 SUCCESS responses (W=2)                      │   │
│  │    Returns SUCCESS to client                                  │   │
│  │    3rd node may still be writing (async)                    │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  READ FLOW (R=2, N=3):                                              │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  Client --> Coordinator                                      │   │
│  │    Coordinator sends to 3 nodes simultaneously (or 2)       │   │
│  │    Waits for 2 responses (R=2)                              │   │
│  │    Compares versions (vector clocks)                        │   │
│  │    Returns latest version to client                          │   │
│  │    If conflict detected, triggers READ REPAIR                │   │
│  └──────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
```

### 5. Vector Clocks — Conflict Detection

In distributed systems, "who wrote last?" is not simple — clocks on different servers drift. Vector clocks track causality:

```
┌──────────────────────────────────────────────────────────────────────┐
│                    VECTOR CLOCK EXAMPLE                              │
│                                                                      │
│  Context: Shopping cart. User adds item from phone and laptop        │
│  simultaneously (no network connection between them)                │
│                                                                      │
│  Start: cart = {} , clock = {A:0, B:0, C:0}                        │
│                                                                      │
│  Phone writes to Node A:                                             │
│    cart = {shoes}, clock = {A:1, B:0, C:0}                         │
│                                                                      │
│  Laptop writes to Node B (simultaneously, no sync):                 │
│    cart = {jeans}, clock = {A:0, B:1, C:0}                         │
│                                                                      │
│  Now Node C tries to reconcile:                                      │
│    Value 1: cart={shoes}, clock={A:1, B:0, C:0}                    │
│    Value 2: cart={jeans}, clock={A:0, B:1, C:0}                    │
│                                                                      │
│  Neither clock dominates the other:                                  │
│    {A:1, B:0} is not >= {A:0, B:1} in all dimensions               │
│    This means: CONFLICT (concurrent writes)                          │
│                                                                      │
│  Resolution options:                                                 │
│  1. Return BOTH to client, let application merge                    │
│     (Dynamo's approach for shopping cart -- merge, show all items)  │
│  2. Last Write Wins (LWW): use wall clock timestamp                 │
│     (simpler, may lose data)                                         │
│  3. Semantic merge (application-specific)                           │
│     (set union for cart -- shows {shoes, jeans})                    │
│                                                                      │
│  Vector clock comparison rules:                                      │
│    VC1 < VC2: VC1 happens-before VC2 if every component of          │
│               VC1 <= corresponding component of VC2, and at         │
│               least one component is strictly <                     │
│    CONCURRENT: neither VC1 < VC2 nor VC2 < VC1                     │
└──────────────────────────────────────────────────────────────────────┘
```

### 6. Hinted Handoff — Handling Node Failures During Writes

What happens when a replica node is down during a write?

```
┌──────────────────────────────────────────────────────────────────────┐
│                    HINTED HANDOFF                                    │
│                                                                      │
│  Scenario: Write key K, replicas should go to nodes [A, B, C]       │
│            Node C is temporarily down                                │
│                                                                      │
│  NORMAL WRITE: Send to A, B, C. Wait for W=2 acks.                 │
│                                                                      │
│  WITH HINTED HANDOFF:                                                │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  1. Coordinator sends write to A and B (both succeed)        │   │
│  │  2. Coordinator detects C is unreachable                     │   │
│  │  3. Coordinator sends write to D (next node in ring)         │   │
│  │     with a HINT: "this data belongs to C"                   │   │
│  │  4. D stores the data with hint metadata                     │   │
│  │  5. Write returns SUCCESS (W=2 achieved with A, B)          │   │
│  │                                                               │   │
│  │  When C comes back online:                                    │   │
│  │  6. D detects C is available (via gossip protocol)           │   │
│  │  7. D delivers the hinted data to C                          │   │
│  │  8. D deletes its local copy of the hint                     │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  Result: Writes succeed even with node failures                      │
│          Data is not permanently lost                                │
│          C eventually catches up with missed writes                 │
│                                                                      │
│  Limitation: If C is down for too long, hints expire                │
│  Solution: Anti-entropy (Merkle tree sync) to catch up fully        │
└──────────────────────────────────────────────────────────────────────┘
```

### 7. Anti-Entropy with Merkle Trees

Hinted handoff handles short outages. But for long outages or corrupted data, we need anti-entropy — a process where nodes compare data and fix inconsistencies:

```
┌──────────────────────────────────────────────────────────────────────┐
│                    MERKLE TREE ANTI-ENTROPY                          │
│                                                                      │
│  A Merkle tree is a binary tree where:                               │
│  - Leaf nodes contain hashes of individual key ranges               │
│  - Parent nodes contain hash of their children's hashes             │
│  - Root contains a single hash representing ALL data                 │
│                                                                      │
│                    ROOT: hash(h12, h34)                              │
│                   /                    \                             │
│            h12: hash(h1, h2)     h34: hash(h3, h4)                 │
│           /       \                 /        \                       │
│  h1: hash(    h2: hash(    h3: hash(    h4: hash(                  │
│    keys 0-25)  keys 26-50) keys 51-75) keys 76-100)                │
│                                                                      │
│  NODE A builds Merkle tree over its key range                        │
│  NODE B builds Merkle tree over its key range                        │
│                                                                      │
│  SYNC PROTOCOL:                                                      │
│  1. A sends root hash to B: "My hash is ABC123"                     │
│  2. B compares: "My root hash is ABC999 -- different!"              │
│     "We have inconsistency. Let's find where."                      │
│  3. A sends left child hash: "h12 = DEF456"                         │
│  4. B: "My h12 = DEF456 -- same! Only right subtree differs"       │
│  5. A sends right child hashes, B narrows down to the specific     │
│     key range that differs (e.g., keys 51-75)                       │
│  6. A and B exchange just the keys in range 51-75                   │
│  7. Resolve differences (whichever has newer vector clock wins)     │
│                                                                      │
│  Efficiency: O(log N) messages to find differences                  │
│  vs O(N) if comparing all keys individually                          │
│  Cassandra runs anti-entropy repair on a per-table schedule         │
└──────────────────────────────────────────────────────────────────────┘
```

### 8. Gossip Protocol — Cluster Membership and Failure Detection

How do nodes know which other nodes are alive? In a 1000-node cluster, you cannot have every node check every other node:

```
┌──────────────────────────────────────────────────────────────────────┐
│                    GOSSIP PROTOCOL                                   │
│                                                                      │
│  Every second, each node:                                            │
│  1. Randomly selects 3 peers from known node list                   │
│  2. Sends a HEARTBEAT message containing:                           │
│     - Its own state (generation + heartbeat counter)                │
│     - Latest state it knows for all nodes                           │
│                                                                      │
│  Node state:                                                         │
│  {node_id: "node_05",                                                │
│   generation: 1234567890,   // timestamp of last restart            │
│   heartbeat: 9876543,       // monotonically increasing counter     │
│   status: "NORMAL",         // NORMAL, LEAVING, REMOVING, JOINING  │
│   load: 42.5}               // optional load metric                 │
│                                                                      │
│  INFORMATION PROPAGATION:                                            │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │ Time 0: Node A knows its own state                          │   │
│  │ Time 1: A gossips to B, C, D                                │   │
│  │ Time 2: B gossips to E, F, G (including A's state)         │   │
│  │ Time 3: E gossips to H, I, J (including A, B's states)     │   │
│  │ After log2(N) rounds, ALL nodes know A's state             │   │
│  │ For 1000 nodes: ~10 gossip rounds = ~10 seconds            │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  FAILURE DETECTION (PHI Accrual Failure Detector):                   │
│  Instead of binary "up/down", compute phi score:                    │
│    phi = -log10(probability this node is still alive)               │
│  phi < 4: likely up                                                  │
│  phi > 8: very likely down -- start treating as failed              │
│  This avoids false positives from temporary network hiccups         │
└──────────────────────────────────────────────────────────────────────┘
```

### 9. LSM Tree Storage Engine — Write Path

Most modern KV stores use Log-Structured Merge Trees (LSM trees) instead of B-trees for the storage engine, because LSMs are optimized for write-heavy workloads:

```
┌──────────────────────────────────────────────────────────────────────┐
│                    LSM TREE WRITE PATH                               │
│                                                                      │
│  PUT(key="user:123", value="{name:Alice,age:30}")                   │
│                                                                      │
│  Step 1: Write to WAL (Write-Ahead Log)                             │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  WAL file (append-only on disk):                            │   │
│  │  | timestamp | key      | value        | operation |        │   │
│  │  | 1701234567| user:123 | {name:Alice} | PUT        |        │   │
│  │  WAL purpose: crash recovery (if we crash before flush)    │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  Step 2: Write to MemTable (in-memory sorted structure)             │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  MemTable (Red-Black Tree or Skip List in memory):           │   │
│  │  user:001 -> {name:Bob}                                      │   │
│  │  user:123 -> {name:Alice}   <-- new entry                   │   │
│  │  user:456 -> {name:Carol}                                    │   │
│  │  Size limit: 64MB-256MB                                      │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  Step 3: When MemTable is full, flush to SSTable on disk           │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  SSTable (Sorted String Table -- immutable, on disk):        │   │
│  │  user:001 -> {name:Bob}    @ offset 0                        │   │
│  │  user:123 -> {name:Alice}  @ offset 100                      │   │
│  │  user:456 -> {name:Carol}  @ offset 200                      │   │
│  │                                                               │   │
│  │  Also created: Index file (sparse index for fast lookup)    │   │
│  │                Bloom filter (for quick "does key exist?")   │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  Key insight: ALL writes are sequential (WAL = append, SSTable      │
│  = sequential write). Sequential I/O is 100x faster than random    │
│  I/O on HDD, and 10x faster even on SSD.                           │
└──────────────────────────────────────────────────────────────────────┘
```

### 10. LSM Tree Read Path and Bloom Filters

```
┌──────────────────────────────────────────────────────────────────────┐
│                    LSM TREE READ PATH                                │
│                                                                      │
│  GET(key="user:123")                                                 │
│                                                                      │
│  1. Check MemTable (in-memory, sorted -- O(log n) search)           │
│     Found? Return immediately!                                        │
│     Not found? Continue...                                           │
│                                                                      │
│  2. Check SSTables from newest to oldest:                            │
│     For each SSTable (there may be hundreds):                       │
│     a. Check Bloom Filter: "Does user:123 exist in this file?"     │
│        Bloom filter says NO? SKIP this entire SSTable              │
│        (Bloom filters have NO false negatives -- "no" = definitely  │
│         not there)                                                   │
│        Bloom filter says YES? MIGHT be there (false positives exist)│
│                                                                      │
│     b. If bloom says yes: Use sparse index to find approximate     │
│        position in SSTable file                                      │
│                                                                      │
│     c. Seek to position in SSTable, binary search for exact key    │
│                                                                      │
│     d. Found key? Return value! Done.                               │
│        Not found? Move to next (older) SSTable                      │
│                                                                      │
│  BLOOM FILTER DETAIL:                                                │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  Probabilistic data structure (bit array + k hash functions) │   │
│  │  Size: ~10 bits per element for 1% false positive rate      │   │
│  │  For 1B keys: 10 bits * 1B = 1.25 GB (fits in memory!)     │   │
│  │                                                               │   │
│  │  SET "user:123":                                             │   │
│  │    hash1("user:123") = 42 --> set bit 42                    │   │
│  │    hash2("user:123") = 107 --> set bit 107                  │   │
│  │    hash3("user:123") = 391 --> set bit 391                  │   │
│  │                                                               │   │
│  │  CHECK "user:456":                                           │   │
│  │    hash1("user:456") = 42 --> bit 42 is set (coincidence)  │   │
│  │    hash2("user:456") = 200 --> bit 200 is NOT set --> MISS  │   │
│  │    Result: definitely NOT in this SSTable (no false neg.)   │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  READ AMPLIFICATION problem: In the worst case, must check all     │
│  SSTables. Solved by COMPACTION.                                    │
└──────────────────────────────────────────────────────────────────────┘
```

### 11. Compaction — Keeping the System Healthy

Over time, SSTables accumulate. Old versions of keys exist in multiple files. Deletions are just "tombstone" markers (you cannot delete from an immutable SSTable). Compaction merges and cleans up:

```
┌──────────────────────────────────────────────────────────────────────┐
│                    LSM TREE COMPACTION                               │
│                                                                      │
│  PROBLEM: After many writes, you have:                              │
│  SSTable 1 (oldest): user:001=v1, user:123=v1, user:456=v1         │
│  SSTable 2:          user:001=v2, user:789=v1                       │
│  SSTable 3:          user:123=TOMBSTONE, user:999=v1                │
│  SSTable 4 (newest): user:001=v3, user:789=v2                      │
│                                                                      │
│  To read user:001, must check 4 files -- slow!                     │
│                                                                      │
│  COMPACTION merges SSTables:                                         │
│  Read all 4 SSTables in sorted order (merge sort)                   │
│  For each key: keep only the latest version                         │
│  For tombstones: delete the key entirely                            │
│                                                                      │
│  RESULT (single merged SSTable):                                    │
│  user:001=v3, user:456=v1, user:789=v2, user:999=v1                │
│  user:123 is GONE (tombstone removed)                               │
│                                                                      │
│  COMPACTION STRATEGIES:                                              │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │ SIZE-TIERED (Cassandra default):                             │   │
│  │   Group SSTables by size (similar-sized files together)     │   │
│  │   When group has 4 files, compact them into one larger      │   │
│  │   Good for write-heavy workloads                             │   │
│  │   Problem: high space amplification (2x during compaction)  │   │
│  │                                                               │   │
│  │ LEVELED (LevelDB/RocksDB default, DynamoDB-like):           │   │
│  │   SSTables organized into levels (L0, L1, L2...)           │   │
│  │   L0: 4 files, each up to 64MB                              │   │
│  │   L1: 10 files, total 256MB                                  │   │
│  │   L2: 100 files, total 2.5GB                                │   │
│  │   Each key exists in exactly one file per level (L1+)       │   │
│  │   Good for read-heavy workloads (less read amplification)   │   │
│  │   Problem: higher write amplification                        │   │
│  └──────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
```

### 12. Read Repair

When a coordinator reads from R replicas and finds inconsistent values, it repairs them:

```
┌──────────────────────────────────────────────────────────────────────┐
│                       READ REPAIR                                    │
│                                                                      │
│  Coordinator reads user:123 from nodes A, B, C (R=3):               │
│                                                                      │
│  Node A: user:123 = {name:Alice, age:30} VC={A:3, B:2, C:2}        │
│  Node B: user:123 = {name:Alice, age:30} VC={A:3, B:2, C:2}        │
│  Node C: user:123 = {name:Alice, age:28} VC={A:2, B:2, C:2}        │
│                                (older version!)                      │
│                                                                      │
│  Coordinator detects: C has older version                            │
│  Coordinator: returns the newer version (A, B) to client            │
│  Coordinator: asynchronously sends repair write to C                │
│    PUT user:123 = {name:Alice, age:30} VC={A:3, B:2, C:3}          │
│                                                                      │
│  Result: C is now consistent                                         │
│                                                                      │
│  READ REPAIR MODES:                                                  │
│  - Synchronous: wait for repair before returning (slower but        │
│    stronger consistency)                                             │
│  - Asynchronous: return immediately, repair in background           │
│    (Dynamo/Cassandra default)                                       │
│  - Off: no read repair (must rely on anti-entropy for sync)        │
└──────────────────────────────────────────────────────────────────────┘
```

### 13. Write Path and Read Path — Full State Diagram

```
WRITE PATH (PUT):
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Client                Coordinator           Replica Nodes         │
│    │                       │                    │   │   │          │
│    │── PUT(K,V,VC) ────────►│                    │   │   │          │
│    │                       │── hash(K) ──────────────── ──         │
│    │                       │   --> [A, B, C]     │   │   │          │
│    │                       │── PUT(K,V,VC) ─────►│   │   │          │
│    │                       │── PUT(K,V,VC) ──────────►│   │          │
│    │                       │── PUT(K,V,VC) ─────────────►│          │
│    │                       │                    │   │   │          │
│    │                       │   A: WAL + MemTable │   │   │          │
│    │                       │◄── ACK ────────────│   │   │          │
│    │                       │   B: WAL + MemTable │   │   │          │
│    │                       │◄───── ACK ──────────────│   │          │
│    │                       │   (W=2 achieved)    │   │   │          │
│    │◄── SUCCESS ───────────│                    │   │   │          │
│    │                       │   C: still writing ─────────►ACK      │
│    │                       │   (async, C will finish)              │
└─────────────────────────────────────────────────────────────────────┘

READ PATH (GET):
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Client                Coordinator           Replica Nodes         │
│    │                       │                    │   │   │          │
│    │── GET(K) ─────────────►│                    │   │   │          │
│    │                       │── GET(K) ──────────►│   │   │          │
│    │                       │── GET(K) ──────────────►│   │          │
│    │                       │── GET(K) ─────────────────►│          │
│    │                       │                    │   │   │          │
│    │                       │◄── V1 (VC={A:3}) ──│   │   │          │
│    │                       │◄──── V1 (VC={A:3}) ─────│   │          │
│    │                       │  (R=2 achieved)    │   │   │          │
│    │                       │  versions match! return V1            │
│    │◄── V1 ────────────────│                    │   │   │          │
│    │                       │◄──────── V0 (VC={A:2}) ─────│         │
│    │                       │  (3rd response: stale!)              │
│    │                       │── async repair ──────────────►│        │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🗄️ Data Model

### Internal Data Structures

```
// Key-Value pair stored internally
struct KeyValueEntry {
  key:        bytes       // raw key bytes, max 2KB
  value:      bytes       // raw value bytes, max 400KB
  timestamp:  int64       // wall clock at write time (for LWW)
  vector_clock: map<node_id, int64>  // for causal ordering
  is_deleted: bool        // tombstone marker
  ttl:        int64?      // optional TTL for auto-expiry
  checksum:   uint32      // CRC32 for data integrity
}

// SSTable index entry (sparse -- one per block)
struct IndexEntry {
  key:    bytes   // first key in this block
  offset: int64   // byte offset in SSTable file
}

// Hinted handoff record (stored by backup node)
struct HintedHandoff {
  target_node:   node_id    // which node this data belongs to
  key:           bytes
  value:         bytes
  written_at:    int64
  expire_at:     int64      // hints expire after 3 hours typically
}

// Node state (used in gossip)
struct NodeState {
  node_id:      string
  address:      string     // IP:port
  generation:   int64      // restart timestamp
  heartbeat:    int64      // monotonically increasing
  status:       enum       // NORMAL, JOINING, LEAVING, DOWN
  tokens:       []int64    // vnode positions on the ring
  load:         float64    // storage utilization
}
```

### Configuration Schema

```sql
-- Node registry (bootstrapping -- not used in hot path)
CREATE TABLE cluster_nodes (
  node_id       VARCHAR(36) PRIMARY KEY,
  address       VARCHAR(255) NOT NULL,    -- "192.168.1.5:9042"
  datacenter    VARCHAR(50),
  rack          VARCHAR(50),
  status        VARCHAR(20) NOT NULL,     -- 'NORMAL', 'DOWN', 'JOINING'
  tokens        BIGINT[] NOT NULL,        -- vnode positions
  joined_at     TIMESTAMPTZ DEFAULT NOW(),
  last_seen_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Replication configuration
CREATE TABLE keyspaces (
  name                VARCHAR(100) PRIMARY KEY,
  replication_factor  SMALLINT NOT NULL DEFAULT 3,
  replication_strategy VARCHAR(50) DEFAULT 'SimpleStrategy',
  -- SimpleStrategy: N consecutive nodes on ring
  -- NetworkTopologyStrategy: N nodes per datacenter
  durability          VARCHAR(20) DEFAULT 'synchronous'
);
```

---

## 🌐 API Design

### Client API

```
// Basic operations
GET /v1/keys/{key}
  Response 200: { "value": "<base64 encoded>", "version": "VC_string", "ttl": 3600 }
  Response 404: { "error": "key_not_found" }
  Headers:
    X-Consistency-Level: ONE | QUORUM | ALL  (default: QUORUM)

PUT /v1/keys/{key}
  Body: { "value": "<base64 encoded>", "ttl": 3600, "condition": "if_not_exists" }
  Response 200: { "version": "VC_string" }
  Response 409: { "error": "condition_not_met" }  // for conditional writes
  Headers:
    X-Consistency-Level: ONE | QUORUM | ALL
    X-Vector-Clock: <VC string from previous read>  // for CAS operations

DELETE /v1/keys/{key}
  Response 200: { "deleted": true }
  Headers:
    X-Consistency-Level: QUORUM

// Batch operations
POST /v1/batch
  Body: {
    "operations": [
      { "type": "GET", "key": "user:123" },
      { "type": "PUT", "key": "user:456", "value": "<...>" },
      { "type": "DELETE", "key": "user:789" }
    ],
    "atomicity": "none"  // "none" = best-effort, no transactions
  }
  Response 200: {
    "results": [
      { "key": "user:123", "status": "ok", "value": "<...>" },
      { "key": "user:456", "status": "ok" },
      { "key": "user:789", "status": "ok" }
    ]
  }

// Admin operations
GET /v1/admin/cluster/nodes
  Response 200: { "nodes": [ { "node_id": "...", "status": "NORMAL", "load": 0.42 } ] }

POST /v1/admin/nodes/{node_id}/decommission
  // Gracefully remove a node, migrating its data first

GET /v1/admin/cluster/ring
  Response 200: { "ring": [ { "token": 12345, "node": "node_01" }, ... ] }
```

### Conditional Writes (Compare-and-Swap)

```
// Atomic update: only update if current version matches
PUT /v1/keys/inventory:product_123
  Headers:
    X-Vector-Clock: {A:3,B:2,C:2}  // must match current version
  Body: { "value": "49" }  // decrement from 50

  Success (201): version updated
  Conflict (409): someone else updated it first, retry
  
// This is how you implement atomic counter decrements in a
// distributed KV store without transactions
```

---

## 📈 Scale Deep Dive

### Scaling from 100 Nodes to 1,000 Nodes

```
Scenario: Data volume grows 10x, need to add 900 nodes

Scaling procedure:

1. One node at a time (or 10 at a time):
   a. Start new node with empty storage
   b. Register with seed nodes (2-3 fixed nodes that new nodes contact)
   c. Gossip protocol distributes cluster membership
   d. New node claims vnodes on the ring
   e. Existing nodes stream their data for those vnodes to new node
   f. New node joins ring as NORMAL (starts accepting requests)

2. Token redistribution (Cassandra "add node" process):
   ┌────────────────────────────────────────────────────────────┐
   │  Before (4 nodes, N=3, each node has ~25% of ring):       │
   │  A:25% B:25% C:25% D:25%                                  │
   │                                                            │
   │  Add node E (gets 20% of ring):                           │
   │  A steals ~5% from B (streaming A-->E is wrong)          │
   │  Actual: E claims 20% of existing nodes' token ranges    │
   │  Each of A,B,C,D gives ~5% to E                          │
   │  After: A:20% B:20% C:20% D:20% E:20%                   │
   └────────────────────────────────────────────────────────────┘

3. Zero-downtime scaling:
   - Writes continue to old nodes during data migration
   - New node accepts reads for its range only after streaming completes
   - No coordinator changes needed (clients discover new topology via gossip)
```

### Handling Hotspots

```
┌──────────────────────────────────────────────────────────────────────┐
│                    HOTSPOT PROBLEM AND SOLUTIONS                     │
│                                                                      │
│  Problem: Key "trending:post_12345" receives 50,000 reads/sec       │
│  Single node can only handle 10,000 reads/sec                       │
│                                                                      │
│  Solution 1: Read replicas (increase N for hot keys)                │
│  Normally N=3, for hot keys dynamically increase to N=10            │
│  More copies = more read throughput                                  │
│                                                                      │
│  Solution 2: Application-level caching                              │
│  Client caches hot keys locally (TTL = 1 second for trending data) │
│  Reduces KV store read load dramatically                            │
│                                                                      │
│  Solution 3: Key sharding (scatter-gather)                          │
│  Store counter across multiple keys:                                │
│  "counter:views:post_123:shard_0" through "shard_9"                │
│  Increment random shard, read = sum all shards                      │
│  DynamoDB recommends this for high-throughput counters             │
│                                                                      │
│  Solution 4: Adaptive replication                                   │
│  Monitor per-key request rates                                      │
│  Hot keys automatically get extra replicas                          │
│  Cassandra allows this with per-key replication override           │
└──────────────────────────────────────────────────────────────────────┘
```

### Surviving 2 Node Failures (N=3, W=2, R=2)

```
┌──────────────────────────────────────────────────────────────────────┐
│              FAULT TOLERANCE ANALYSIS (N=3, W=2, R=2)               │
│                                                                      │
│  Scenario: Key K is stored on nodes [A, B, C]                       │
│                                                                      │
│  1 node failure (say C fails):                                       │
│    Writes: W=2, only need A and B -- SUCCEEDS                       │
│    Reads:  R=2, only need A and B -- SUCCEEDS                       │
│    Status: FULLY OPERATIONAL                                         │
│                                                                      │
│  2 node failures (say B and C fail):                                 │
│    Writes: W=2, only A available -- FAILS (cannot achieve W=2)     │
│    Reads:  R=2, only A available -- FAILS                           │
│    Status: KEY IS UNAVAILABLE (but data not lost!)                  │
│    Hinted handoff: if D and E can store hints for B and C's ranges │
│    then writes succeed at W=1 (degraded mode)                       │
│                                                                      │
│  To survive 2 failures with strong consistency:                     │
│    Must have W + R > N AND N > 2                                    │
│    Recommended: N=5, W=3, R=3 (can survive 2 failures and still   │
│    achieve quorum)                                                   │
│                                                                      │
│  DynamoDB's actual approach: multi-AZ replication                   │
│    N=3 across 3 AZs. If one AZ fails (many nodes), the other 2    │
│    AZs still form quorum. AZ failure = 1 logical failure.          │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 🌍 Real-World Architecture

### Amazon DynamoDB

DynamoDB descends from the Dynamo paper but with significant evolution:

- **Consistent hashing**: DynamoDB uses a version of consistent hashing with "virtual partitions"
- **Leader-based replication**: Unlike the leaderless Dynamo paper, DynamoDB uses a Paxos-based leader per partition group for stronger consistency
- **Global Tables**: Cross-region replication for global applications (multi-master eventual consistency across regions)
- **DAX (DynamoDB Accelerator)**: In-memory caching layer, reduces latency from single-digit milliseconds to microseconds
- **Adaptive Capacity**: Automatically rebalances throughput to hot partitions
- **On-demand mode**: No capacity planning needed; DynamoDB auto-scales

```
DYNAMODB ARCHITECTURE (SIMPLIFIED):
┌────────────────────────────────────────────────────────────────────┐
│  Client --> Request Router (like a coordinator)                    │
│                    │                                               │
│                    ▼                                               │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │  Storage Node Group (Paxos-based, 3 nodes per partition)   │  │
│  │  One leader (handles all writes, strong reads)             │  │
│  │  Two followers (handle eventually consistent reads)        │  │
│  └─────────────────────────────────────────────────────────────┘  │
│             │                      │                               │
│             ▼                      ▼                               │
│  B-Tree storage engine      DAX Cluster (optional)                 │
│  (DynamoDB uses B-tree,      In-memory caching                    │
│   not LSM -- optimized       microsecond latency                  │
│   for mixed read/write)                                           │
└────────────────────────────────────────────────────────────────────┘
```

### Apache Cassandra

Cassandra is the most direct implementation of the Dynamo paper, open-sourced by Facebook (2008) and now at Apache:

- **Leaderless replication**: Any node can be coordinator; no leader per partition
- **Tunable consistency**: `ONE`, `QUORUM`, `LOCAL_QUORUM`, `EACH_QUORUM`, `ALL`
- **CQL (Cassandra Query Language)**: SQL-like syntax but with partition key requirements
- **Storage engine**: Commits log (WAL) + MemTable + SSTables + Bloom filters + Compaction
- **Anti-entropy**: `nodetool repair` triggers Merkle tree-based sync
- **Gossip**: Cassandra gossip protocol is called Endpoint State Machine with Phi Accrual failure detector

### Redis Cluster

Redis Cluster differs from consistent hashing — it uses **hash slots**:

```
REDIS CLUSTER ARCHITECTURE:
┌────────────────────────────────────────────────────────────────────┐
│  16,384 hash slots (0 to 16383)                                   │
│  key_hash = CRC16(key) % 16384                                    │
│                                                                    │
│  Slot assignment (6 nodes, 3 primary, 3 replica):                │
│  Primary A: slots 0-5460      | Replica A': slots 0-5460         │
│  Primary B: slots 5461-10922  | Replica B': slots 5461-10922     │
│  Primary C: slots 10923-16383 | Replica C': slots 10923-16383    │
│                                                                    │
│  Adding a node: manually (or with redis-cli --cluster add-node)   │
│  migrate some hash slots to the new node                          │
│                                                                    │
│  Key difference from consistent hashing:                          │
│  - Hash slots are fixed (16,384 total)                           │
│  - Simpler implementation                                         │
│  - Gossip between cluster nodes (every node knows all others)    │
│  - Clients must redirect: "MOVED 3999 127.0.0.1:6381"           │
│    (slot 3999 is on node 127.0.0.1:6381, not this node)        │
└────────────────────────────────────────────────────────────────────┘
```

### etcd — When You Need Strong Consistency

etcd uses **Raft consensus** (not consistent hashing) for strongly consistent, fault-tolerant storage:

- **Use case**: Kubernetes cluster state, service discovery, leader election — NOT user data
- **Raft**: Leader-based consensus. Only the Raft leader handles writes. Leaders elected by majority vote.
- **Linearizable reads**: Every read sees the latest committed write
- **Scale**: Designed for gigabytes, not petabytes. Typically 3-5 nodes.
- **Data model**: Key-value with optional transactions (MVCC)

---

## ⚖️ Trade-offs Discussed

| Design Decision | Option A | Option B | Analysis |
|----------------|----------|----------|----------|
| Storage engine | LSM tree | B-tree | LSM: better write throughput (sequential I/O). B-tree: better read performance (O(log n) single seek). Use LSM for write-heavy (Cassandra), B-tree for balanced (MySQL, DynamoDB) |
| Consistency model | Strong (Raft) | Eventual (leaderless) | Strong: simpler application code, higher latency. Eventual: lower latency, requires conflict resolution in app |
| Replication | Leader-based | Leaderless | Leader: simpler consistency, leader is bottleneck. Leaderless: higher availability, more complex conflict handling |
| Conflict resolution | Vector clocks | LWW | Vector clocks: detects conflicts, needs app resolution. LWW: simple, may silently lose writes (clock skew risk) |
| Ring partitioning | Consistent hash | Hash slots (Redis) | Consistent hash: more flexible, gradual rebalancing. Hash slots: simpler implementation, works well for Redis's use case |
| Failure detection | Heartbeat (timeout) | Phi Accrual | Timeout: simple, high false positive rate. Phi Accrual: adapts to network conditions, fewer false positives |
| Compaction strategy | Size-tiered | Leveled | Size-tiered: fewer write amplification, more space amplification. Leveled: more write amplification, less space amplification, better read performance |
| Anti-entropy | Merkle trees | Full sync | Merkle trees: O(log n) to find differences. Full sync: O(n), impractical at scale |

---

## 🤖 AGENT DISCUSSION

**Junior Engineer (J) and Senior Engineer (S)**

---

**J: Why does adding a node to a cluster using simple hashing (hash % N) require moving almost all the data?**

**S**: Let us say you have 4 nodes and a key that hashes to 17. With `hash % 4 = 1`, the key goes to node 1. Now you add a 5th node. `17 % 5 = 2` — the key now goes to node 2. That is true for almost every key. Mathematically, when N changes to N+1, only 1/(N+1) of keys stay on the same node. The other N/(N+1) need to move. For a 100TB cluster adding one node, you need to move ~99TB of data — during which the cluster is a rebalancing mess. Consistent hashing solves this by making the hash space fixed (0 to 2^64). You only move data that falls between the new node's position and its predecessor. In a balanced ring with 100 nodes, adding one node moves only 1/100 of the data — 1TB instead of 99TB.

---

**J: I understand consistent hashing conceptually, but how do you actually implement the hash ring in code?**

**S**: The ring is implemented as a sorted data structure mapping token positions to node IDs. In Java or Go, a `TreeMap<Long, NodeId>` works well — keys are the vnode positions (token values) and values are the node IDs. To find the coordinator for a key: compute `hash = MD5(key)` or `MurmurHash(key)` as a long, then call `ring.ceilingKey(hash)` to find the first token >= hash (the first node clockwise). If no ceiling (we wrapped around the ring), take the first entry. For N replicas, do this N times walking clockwise, collecting distinct physical nodes. When a node joins, insert all its vnode tokens into the tree and notify the neighbors to stream their data for those ranges. When a node leaves, remove its tokens and the successor nodes take over. The entire ring state is gossiped so every node has the complete map and can route any request.

---

**J: Can you explain the difference between R + W > N and R + W <= N in plain terms?**

**S**: Think of it this way. With N=3 replicas, when you write with W=2, you guarantee that at least 2 of the 3 copies have the latest data. Now when you read with R=2, you are guaranteed to talk to at least one node that has the latest write — because 2 + 2 = 4 > 3, so the write set and read set must overlap by at least one node. Any one common node guarantees you see the latest write. When R + W <= N (e.g., W=1, R=1, N=3): you write to 1 node and read from 1 node. Those might be different nodes. If you write to node A, but then read from node B (which has an older copy), you see stale data. This is eventual consistency — eventually B will sync A's data, but there is a window of staleness. The choice depends on your use case: W=1, R=N is optimized for write throughput and strong read consistency; W=N, R=1 is optimized for read throughput and strong write consistency; W=2, R=2, N=3 is the sweet spot Dynamo uses.

---

**J: How do vector clocks actually work? When do you compare them?**

**S**: A vector clock is a map from node ID to counter. Every node maintains its own counter and increments it with each write. When node A writes a value, it increments A's counter in the vector clock: `{A:1} -> {A:2} -> {A:3}`. When node B receives a write from a client and forwards it, B increments B's counter: `{A:3, B:1}`. The comparison rule: VC1 "happens before" VC2 if every entry in VC1 is less than or equal to the corresponding entry in VC2, with at least one strictly less than. Example: `{A:2, B:1}` happens before `{A:3, B:2}` because 2<=3 and 1<=2. `{A:3, B:1}` and `{A:2, B:3}` are CONCURRENT — neither dominates the other. Concurrent = conflict. We compare vector clocks on READ: the coordinator gets R=2 responses, compares their vector clocks. If one dominates, return the latest. If concurrent (conflict), either return both to the client to merge, or use LWW as the tiebreaker. DynamoDB actually moved away from vector clocks to a simpler "last-writer-wins" model in production due to the complexity of returning multiple versions to clients.

---

**J: What is "read repair" and how does it actually help consistency?**

**S**: Read repair is a background consistency mechanism triggered during reads. When the coordinator reads from R nodes and gets different versions (one node is stale), instead of just returning the result and forgetting about it, the coordinator asynchronously sends a write to the stale node to update it. This way, just by doing reads normally, the system gradually heals inconsistencies without needing a dedicated repair process. It is elegant because the work is done by the natural traffic pattern. However, it has limitations: it only helps for keys that are actively being read. Cold data (rarely read keys) can drift out of sync indefinitely. This is why periodic anti-entropy repair (using Merkle trees) is also necessary to catch ALL inconsistencies, not just hot keys. Cassandra has `nodetool repair` for this purpose, and it is recommended to run it at least once per `gc_grace_seconds` period (default 10 days) to ensure eventual consistency.

---

**J: Why is an LSM tree better than a B-tree for write-heavy workloads?**

**S**: It comes down to I/O patterns. A B-tree stores data in sorted pages on disk. Every write requires finding the right page (random seek), modifying it in place (random write), and updating the index (more random writes). Even a single key-value insertion might cause 5-10 random disk writes. On a spinning disk, random writes are catastrophically slow (3-5ms seek time). Even on SSDs, random writes cause write amplification and wear. An LSM tree converts random writes into sequential writes. Incoming writes go to the MemTable (in-memory) — instant. Periodically, the entire MemTable is flushed to disk as an SSTable in one sequential write (100x faster than random writes). Reads are slower because you might need to check multiple SSTables. The trade-off: LSM has higher write throughput and lower write latency at the cost of higher read latency (mitigated by bloom filters and compaction) and higher CPU usage (compaction is CPU-intensive). Cassandra, RocksDB, LevelDB, and BigTable all use LSM trees. DynamoDB uses B-trees because its workload is more balanced and it can afford the extra read performance.

---

**J: What is a bloom filter and how does it help KV store reads?**

**S**: A bloom filter is a probabilistic data structure that answers "is this element definitely NOT in the set?" with 100% accuracy, or "this element MIGHT BE in the set" with some false positive rate. It is a bit array with K hash functions. To add an element, compute K hash values and set those K bits to 1. To check membership, compute the same K hashes and check if ALL corresponding bits are 1. If any bit is 0, the element is definitely NOT in the set. If all are 1, the element is probably in the set (but might be a false positive). For SSTable reads: each SSTable has a bloom filter of all its keys, stored in memory (about 10 bits per key = 1.25GB for 1 billion keys). Before doing any disk I/O, check the bloom filter. If it says "definitely not here," skip the SSTable entirely — no disk read. This means most SSTable reads are eliminated by the bloom filter. Cassandra's bloom filter reduces disk reads by 80-90% for typical workloads. The false positive rate (checked filter says "maybe yes" but key is not there) causes occasional unnecessary disk reads, but this is tunable: use more bits per key for lower false positive rate.

---

**J: How does the gossip protocol actually detect node failures? What if a slow node is mistakenly marked as dead?**

**S**: Classic gossip failure detection uses a heartbeat timeout: if you have not heard from node X in T seconds, mark it as down. The problem is T must be tuned carefully. Too short: false positives (slow network causes a healthy node to be marked down). Too long: slow detection of real failures. Cassandra uses the Phi Accrual Failure Detector, which is much smarter. Instead of a binary up/down decision, it computes a phi score for each node. The phi score is a continuous value representing the probability that the node has failed, based on the DISTRIBUTION of recent inter-arrival times of heartbeat messages. If heartbeats from node X normally arrive every 1 second with low variance, and suddenly no heartbeat arrives for 5 seconds, phi spikes. If the network is normally noisy (high variance), phi stays lower even with the same 5-second gap. Users set a `phi_convict_threshold` (default 8 in Cassandra). Nodes are "suspected" at phi > 4 but not "convicted" until phi > 8. This adaptive approach dramatically reduces false positives in heterogeneous network environments. The gossip protocol also distinguishes between "I haven't heard from X" versus "no one has heard from X recently" — the latter is more reliable evidence of failure.

---

**J: If hinted handoff handles node failures during writes, why do we also need Merkle tree anti-entropy?**

**S**: Hinted handoff has important limitations. (1) Hints have a maximum storage limit. If the target node is down for hours, the hint store can overflow and hints are lost. (2) If the coordinator node (the one storing hints) itself fails before delivering the hints, the data is permanently lost from the intended replica. (3) Data corruption (bit rot, disk errors) can corrupt SSTables on a node without any write-related failure — hinted handoff does not detect this. (4) If a node was down for longer than `gc_grace_seconds` (the tombstone expiry window), it might "resurrect" deleted data when it comes back online. Anti-entropy Merkle tree repair addresses all of these: it compares ALL data between replicas, not just missed writes. It is the "full sync" mechanism. Think of hinted handoff as a fast-path for short failures and anti-entropy as the comprehensive background repair for any divergence, regardless of cause.

---

**J: How does Cassandra's tombstone work for deletions? What is the gc_grace_seconds setting?**

**S**: In LSM trees, you cannot delete by modifying an SSTable in-place (it is immutable). Instead, a DELETE writes a special "tombstone" marker to the MemTable. The tombstone contains the key and a deletion timestamp. When reading, if the most recent entry for a key is a tombstone, the key is considered deleted. The tombstone persists until compaction. After compaction, the original key and tombstone are both removed (the deletion is "collected"). The problem: if a node was down when the DELETE happened (missed the tombstone), when it comes back up it still has the old value. If we compacted the tombstone away, the resurrected value appears as valid data — a "zombie." `gc_grace_seconds` (default 10 days) is the minimum time a tombstone is kept. The assumption: if you run `nodetool repair` (anti-entropy) at least once every 10 days, all replicas will have received the tombstone before it is garbage collected. Never set gc_grace_seconds to 0 unless you are sure all replicas were healthy during the deletion. This is one of the most dangerous Cassandra operational mistakes.

---

**J: What is the difference between DynamoDB and Cassandra architecturally?**

**S**: Both descend from the Dynamo paper but diverged significantly. DynamoDB: managed service by AWS, uses a Paxos-based leader per partition group (giving stronger consistency guarantees), B-tree storage engine, supports both strongly consistent and eventually consistent reads, global tables for cross-region replication, automatic scaling with no operational burden, but vendor lock-in and opaque implementation. Cassandra: open-source, leaderless replication (every node is equal), LSM tree storage engine, tunable consistency from ONE to ALL, requires manual operational management (repair schedules, compaction tuning, capacity planning), but more flexible and no vendor lock-in. Key architectural difference: DynamoDB has a designated leader per partition, so writes go to the leader and replicate out. Cassandra has NO leader — any replica can accept a write, which means better availability but also the possibility of concurrent writes to the same key on different replicas (requiring conflict resolution). DynamoDB's leader-based model means the leader is a bottleneck for writes to a partition, but it simplifies consistency. Cassandra's leaderless model distributes write load but complicates consistency.

---

**J: How would you handle a scenario where two clients concurrently write different values for the same key?**

**S**: This is the fundamental challenge of leaderless systems. The handling depends on your consistency model. With STRONG consistency (Raft/Paxos-based like etcd): the consensus algorithm ensures only one write wins at a time. Both clients submit their write to the Raft leader. Raft serializes them, one commits first, the other gets an error and must retry. Simple and correct. With EVENTUAL consistency (Dynamo-like): both writes might succeed on different replicas before they are synced. Now you have a conflict. Resolution strategies: (1) Last Write Wins (LWW) — use the timestamp; the write with the higher timestamp wins. Simple, but if clocks are skewed (common in distributed systems), you might lose a recent write. (2) Vector Clocks — detect the conflict, surface both versions to the client. The client application merges them (like Dynamo's shopping cart merging). Complex but no data loss. (3) CRDTs (Conflict-free Replicated Data Types) — design your data structure so that ANY merge of concurrent updates gives a consistent result. Examples: counters (just add them), sets (union), LWW registers. The right answer depends on your data: shopping cart (merge both), bank balance (need strong consistency, use Raft).

---

**J: How do you prevent the entire cluster from going down if one node is constantly crashing and restarting?**

**S**: A repeatedly crashing node (a "flapping" node) is dangerous because every time it transitions up → down → up, it generates gossip traffic and potentially triggers data streaming. Solutions: (1) Exponential backoff on rejoins: when a node restarts repeatedly, require increasing delay before re-admitting to the cluster. (2) Node quarantine: after N failures in a time window, mark the node as "quarantined" and do not admit it back without operator intervention. (3) Graceful degradation: the cluster should function at reduced capacity (with N-1 or N-2 replicas) rather than being disrupted by flapping. (4) Health checks before rejoining: require a new node to pass a health check (disk OK, memory OK, network OK) before being admitted. (5) DynamoDB's approach: AWS manages the infrastructure, so node replacement is automatic and the system does not allow a single bad node to affect the cluster (it is simply replaced). In Cassandra, operators use `nodetool removenode` to permanently remove a failed node and `bootstrap` a new one. The key principle: isolate the bad actor quickly and rebuild from healthy replicas.

---

**J: How does a distributed KV store handle very large values — say a 400KB object?**

**S**: Large values have two main challenges: network bandwidth and storage amplification. For 400KB values, every replication write sends 400KB to each of N=3 replicas — that is 1.2MB per write. At 10,000 writes/second, that is 12GB/s of replication traffic. Solutions: (1) Chunking: split the value into 64KB chunks, store each chunk with its own key, store a manifest under the original key. Useful for very large objects. (2) Blob storage offloading: only store metadata and a reference in the KV store; store the actual large value in S3 or a similar blob store. DynamoDB has a 400KB item size limit for exactly this reason. (3) Compression: compress values before storing. JSON often compresses 5-10x. (4) Replication optimization: use erasure coding instead of full replication for large values (store N fragments across K nodes, can reconstruct from any K-m of them — less storage overhead than full replication). S3 uses erasure coding. For a KV store, the practical advice is: if your values are consistently large (> 100KB), reconsider your data model or offload to blob storage and store references in the KV store.

---

**J: What is split-brain and how do you prevent it?**

**S**: Split-brain occurs when a network partition divides the cluster into two groups that cannot communicate with each other. Each group believes the other is dead and continues accepting writes independently. When the partition heals, you have two divergent histories that must be reconciled. Example: 3-node cluster [A, B, C]. Network partition: [A] cannot talk to [B, C]. Now A gets write key=1 and B gets write key=2 for the same key. Both think they are the primary. This leads to data corruption if not handled carefully. Prevention with quorums: with N=3, W=2, R=2, a partition must have at least 2 nodes to accept writes. If [A] is isolated (1 node), it cannot achieve W=2 — writes fail. [B, C] still have quorum and continue. No split-brain. Prevention with Raft/Paxos (for strong consistency systems like etcd): only the elected leader can accept writes. A leader requires majority vote. In a 3-node cluster split into [A] and [B, C], [B, C] can elect a new leader (majority = 2), [A] cannot (minority = 1). [A] rejects all writes. No split-brain. The general lesson: quorum-based systems with R + W > N are inherently split-brain resistant because you cannot have quorum on both sides of a partition simultaneously if each side has fewer than N/2 + 1 nodes.

---

**J: If I were designing a new distributed KV store from scratch, what would you do differently from Dynamo/Cassandra?**

**S**: With hindsight from 2024, here is what I would do differently. First: use Raft for single-region strong consistency rather than leaderless. The operational complexity of resolving vector clock conflicts in application code was massively underestimated in the Dynamo paper. Most applications want strong consistency and Raft delivers it cleanly (etcd and TiKV prove this works at scale). Second: LSM tree with RocksDB as the storage engine rather than building your own. RocksDB is battle-tested, continuously optimized, and handles the edge cases (write stalls, compaction, WAL recovery) that kill homegrown implementations. Third: built-in multi-tenancy and resource isolation from day one. Dynamo and Cassandra were designed for single-tenant use; adding noisy neighbor protection later is painful. Fourth: structured query language (even a simple one) from day one. CQL was added to Cassandra after the fact. Fifth: native time-to-live support at the storage engine level rather than application-level expiry. Sixth: a real transaction model (DynamoDB added transactions in 2018, Cassandra's lightweight transactions are too limited). FoundationDB showed that you CAN have ACID transactions in a distributed KV store at scale — it is hard but not impossible.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

---

**Q1: Explain consistent hashing and why it is used in distributed key-value stores.**

**Answer**: Consistent hashing solves the data redistribution problem when adding or removing nodes. With naive hashing (`hash(key) % N`), changing N requires rehashing almost all keys. Consistent hashing maps both keys and nodes to positions on a circular hash ring (0 to 2^64). A key is stored on the first node clockwise from its hash position. When adding a node, only keys between the new node and its predecessor need to move — roughly 1/N of all data. When removing a node, only its keys move to the next node. Virtual nodes (vnodes) improve load distribution: each physical node claims K positions on the ring (Cassandra uses 256). Vnodes ensure even data distribution even with unlucky placement, allow heterogeneous node capacities (bigger nodes get more vnodes), and improve recovery speed (failed node's data distributes to many nodes). The ring state is gossiped to all nodes so any node can route any request to the correct replicas.

---

**Q2: What is the CAP theorem and how does it apply to your KV store design?**

**Answer**: The CAP theorem states that a distributed system can guarantee at most two of three properties: Consistency (every read returns the most recent write), Availability (every request receives a response), Partition tolerance (the system continues operating despite network partitions). Since network partitions are inevitable in distributed systems, every distributed system must choose between CP (Consistency + Partition tolerance) and AP (Availability + Partition tolerance). Our KV store chooses AP with tunable consistency. By default (W=2, R=2, N=3), it is CP — quorum requires at least 2 of 3 nodes, and in a partition where one side has only 1 node, writes fail (sacrifice availability for consistency). With W=1, R=1, the store becomes AP — every request returns a response even if data is stale. The CAP theorem is a bit of an oversimplification; PACELC extends it: even without partitions, there is a latency-consistency trade-off. Our tunable quorum directly maps to the PACELC spectrum: higher W and R give stronger consistency at higher latency.

---

**Q3: How do you handle node failures and ensure data is not lost?**

**Answer**: Multi-layered approach: (1) Replication: N=3 copies of every key across distinct nodes (different racks/AZs). Can survive up to N-W = 1 failure without losing write capability. (2) Hinted handoff: when a replica is temporarily unavailable, another node stores the data with a "hint" and delivers it when the target recovers. Handles short outages (hours). (3) Anti-entropy (Merkle trees): periodic background process compares key ranges between replicas using Merkle trees. Detects and repairs any divergence regardless of cause — handles long outages, bit rot, bugs. (4) WAL (Write-Ahead Log): before any mutation hits the MemTable, it is written to a sequential log on disk. If the node crashes before flushing to SSTable, the WAL is replayed on restart. Zero data loss from crashes. (5) Read repair: during normal reads, the coordinator detects stale replicas and asynchronously updates them. These mechanisms together ensure that even complex failure scenarios — simultaneous node crash, network partition, disk corruption — do not result in data loss, and the cluster eventually reaches consistency.

---

**Q4: Explain the LSM tree and why it is used instead of a B-tree for write-heavy KV stores.**

**Answer**: LSM (Log-Structured Merge) trees optimize writes by converting random disk I/O to sequential I/O. Write path: (1) Append write to WAL (sequential, crash recovery). (2) Insert into MemTable (in-memory sorted structure, typically a red-black tree or skip list). (3) When MemTable fills (64-256MB), flush to immutable SSTable on disk (one large sequential write). Read path: (1) Check MemTable. (2) Check SSTables from newest to oldest, using bloom filters to skip files that do not contain the key. (3) Find key using sparse index + binary search within SSTable. Compaction merges SSTables, removing old versions and tombstones. B-trees instead do random reads and writes for every operation — efficient for balanced workloads but slower for write-heavy. LSM is used by Cassandra, RocksDB, LevelDB, BigTable, and influences DynamoDB. The trade-offs: LSM has better write throughput, higher read latency without bloom filters, and requires background compaction (can cause "write stalls" when compaction cannot keep up). B-trees have better read performance and simpler implementation but slower writes and harder to scale for write-heavy workloads.

---

**Q5: What is a quorum and how do you choose the right W, R, N values?**

**Answer**: A quorum is the minimum number of nodes that must agree on a read or write for it to be considered successful. The fundamental property: R + W > N ensures at least one node in the read set overlaps with the write set, guaranteeing you read the latest write. Common configurations for N=3: (1) W=2, R=2 (balanced, Dynamo default): can tolerate 1 node failure for both reads and writes. Best for general-purpose use. (2) W=1, R=3 (write optimized): maximum write throughput, reads are slow (must contact all 3) but always see latest. Use for write-heavy, rarely-read data. (3) W=3, R=1 (read optimized): writes are slow (all must succeed) but reads are fast and always consistent. Use for configuration data that is written once and read millions of times. (4) W=1, R=1 (eventual consistency): maximum throughput, may read stale data. Use for high-throughput analytics or caches where stale data is acceptable. For fault tolerance: to survive k failures with strong consistency, use N=2k+1, W=k+1, R=k+1. For 2 node failures: N=5, W=3, R=3.

---

**Q6: How would you design the cluster membership protocol to handle nodes joining and leaving?**

**Answer**: Cluster membership uses gossip protocol. Each node maintains a local view of all other nodes' states (node ID, address, generation, heartbeat counter, ring tokens, status). Every second, each node selects 3 random peers and exchanges state information — updates are merged (take higher heartbeat/generation). New node joining: (1) Administrator starts new node with seed nodes addresses (2-3 well-known nodes that all nodes know). (2) New node gossips its state to seeds, seeds gossip back all cluster state. (3) New node announces which token ranges (vnodes) it is claiming. (4) Existing nodes responsible for those ranges stream their data to the new node. (5) When streaming completes, new node transitions to NORMAL status and gossip broadcasts this. (6) Coordinators now include new node for requests in its ranges. Node decommissioning: (1) Operator issues decommission command. (2) Node marks itself LEAVING in gossip. (3) Node streams all its data to successor nodes. (4) After streaming, node marks itself DECOMMISSIONED and shuts down. (5) Remaining nodes remove it from their ring view. Failure detection: phi accrual detector computes failure probability per node. At phi > threshold, node is marked DOWN and temporarily excluded from coordinator routing.

---

**Q7: How do Merkle trees enable efficient anti-entropy between replicas?**

**Answer**: Merkle trees enable finding differences between two large datasets by comparing only O(log N) hashes instead of all N data items. Construction: divide the node's key range into leaf segments. Each leaf contains the hash of all key-value pairs in that segment. Parent nodes contain the hash of their children's hashes. The root contains a single hash representing all data. Comparison protocol: Node A sends its root hash to Node B. B compares with its own root. If identical, the nodes are in sync — done. If different, A sends the hashes of its two children. B compares each, identifies which subtree differs. Continue recursively until we identify the specific key range with inconsistency. Exchange and sync only the differing key range. Efficiency: for a tree of depth 20 (1M leaf segments), finding any difference takes at most 40 messages (20 per side). Without Merkle trees, finding which keys differ between two 100TB datasets would require transmitting all keys and their checksums — terabytes of comparison data. Cassandra's `nodetool repair` implements exactly this, comparing SSTables between replica nodes using Merkle trees built over token ranges.

---

**Q8: What is the difference between strong consistency and eventual consistency, and when do you use each?**

**Answer**: Strong consistency: after a write completes, every subsequent read (from any node) sees that write. Implemented via quorum (R + W > N) or leader-based consensus (Raft/Paxos). Higher latency because we must wait for W nodes to confirm writes and R nodes to respond to reads. Use for: financial transactions, inventory counts, user account data, anything where seeing stale data causes incorrect behavior or data loss. Eventual consistency: a write is accepted quickly (W=1), but may not be visible to all readers immediately. Given no new writes, all replicas will eventually converge to the same value (typically milliseconds to seconds). Lower latency, higher availability. Use for: shopping carts (merging concurrent adds), social media likes (approximate count is fine), caches, analytics counters. A common mistake: developers choose eventual consistency for performance and then struggle with the application-level complexity of handling conflicts and stale reads. The latency difference between W=1 and W=2, R=2 in a well-running cluster is often only 1-2ms — not worth the application complexity of handling inconsistencies. Start with strong consistency (W=2, R=2, N=3) and only relax to eventual if you have measured a latency problem and confirmed your application can correctly handle stale reads.

---

**Q9: How would you implement atomic operations like Compare-And-Swap (CAS) in a distributed KV store?**

**Answer**: Atomic CAS is needed for inventory decrement, account debit, and other operations where you must read-modify-write atomically. Naive approach (wrong): GET key, check value, PUT new value — these two operations are NOT atomic in a distributed system. Another request can sneak between the GET and PUT. Correct approaches: (1) Paxos/Raft-based CAS (etcd, DynamoDB conditional writes): use the consensus algorithm to serialize operations. Submit CAS as a single Raft log entry: "if current value == X, set to Y." The leader applies this atomically. No two CAS can interleave. Cost: requires leader round-trip, higher latency. (2) Optimistic Concurrency Control (OCC): GET returns a version number (or vector clock). PUT includes the expected version. Server rejects PUT if current version does not match. Client retries if rejected. Works well for low-contention scenarios. DynamoDB supports this with `ConditionExpression`. (3) CRDT-based (for specific operations): design the data structure to be inherently conflict-free. A PN-Counter (Positive-Negative Counter) supports increment and decrement across nodes by tracking each node's increments and decrements separately and summing on read. No coordination needed. Best for counters and sets where the exact ordering of operations does not matter.

---

**Q10: Walk me through what happens when a client does a read with quorum R=2 on a cluster with N=3 replicas.**

**Answer**: Full read path: (1) Client looks up the responsible nodes using its local ring view (gossiped topology): hash(key) -> ring position -> first 3 distinct physical nodes clockwise = [A, B, C]. (2) Client sends GET(key) to any node — say node B — which acts as coordinator (any node can be coordinator; client chooses via load balancing or random). (3) Coordinator B sends GET(key) to all 3 replica nodes (A, B, C) in parallel (or sends to R=2 and queries the third only if there is a conflict — optimization). (4) A and C respond first with their values and vector clocks. VC(A) = {A:5, B:3, C:3}, VC(C) = {A:5, B:3, C:3}. Values match. R=2 achieved. (5) Coordinator returns the value to client immediately. (6) B's response arrives later: same VC and value. No repair needed. (7) If instead A has VC={A:5} and C has VC={A:4}: A's version is newer (A:5 > A:4). Coordinator returns A's newer value to client. Coordinator asynchronously sends A's value to C (read repair): PUT(key, A's value, VC={A:5}) to C. (8) If A has VC={A:3, B:2} and C has VC={A:2, B:3} (concurrent writes, conflict): coordinator returns BOTH values to client (or applies LWW using timestamps). Client application must merge. This full path takes typically 2-5ms in a well-running cluster with nodes in the same datacenter.

---

*End of Case Study 35: Design a Distributed Key-Value Store*
