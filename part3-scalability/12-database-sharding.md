# 12. Database Sharding: Splitting the Big Book into Volumes

## What is Sharding?

Imagine you have an encyclopedia with 10 million entries. It's so massive that:
- It takes minutes to find a single entry
- You can't fit it on one bookshelf
- Only one person can write in it at a time

**Sharding** is the solution: split it into 26 volumes — A through Z. Volume A contains entries starting with A, Volume B with B, and so on. Now 26 people can write simultaneously, each volume is small enough to search quickly, and you can put each volume on a different shelf.

In database terms: **sharding** (also called horizontal partitioning) means splitting one large database table across multiple databases. Each database is called a **shard** and holds a subset of the total data.

```
WITHOUT SHARDING:
+------------------------------------------+
|          users table (500M rows)          |
|  id | name    | email        | ...        |
|   1 | Alice   | alice@...    | ...        |
|   2 | Bob     | bob@...      | ...        |
|  ...| ...     | ...          | ...        |
| 500M| ...     | ...          | ...        |
+------------------------------------------+
        (one massive table, one database)

WITH SHARDING (by user_id range):
+------------------+  +------------------+  +------------------+
|   Shard 1        |  |   Shard 2        |  |   Shard 3        |
|  (IDs 1-166M)    |  |  (IDs 166M-333M) |  |  (IDs 333M-500M) |
|  DB Server 1     |  |  DB Server 2     |  |  DB Server 3     |
+------------------+  +------------------+  +------------------+
```

---

## Horizontal vs Vertical Partitioning

These terms are often confused. Let's be precise.

### Vertical Partitioning (Column Splitting)

Split a table by columns. Different groups of columns go to different tables or databases. Think of it as splitting a wide spreadsheet into narrower ones.

```
VERTICAL PARTITIONING

Original users table:
| id | name | email | password_hash | bio | avatar | last_login | created_at |

After vertical partition:
Profile DB:                    Auth DB:                    Activity DB:
| id | name | bio | avatar |   | id | email | password |   | id | last_login |
```

Use this when: some columns are accessed frequently (hot) and others rarely (cold), or columns have different sensitivity levels (keep PII separate).

### Horizontal Partitioning (Sharding)

Split a table by rows. Each shard has the same schema but different subsets of data. This is what most people mean when they say "sharding."

```
HORIZONTAL PARTITIONING (TRUE SHARDING)

Original: 1 table, 100M rows

Shard A: 25M rows | Shard B: 25M rows | Shard C: 25M rows | Shard D: 25M rows
(same columns,     (same columns,       (same columns,       (same columns,
 rows 1-25M)        rows 25M-50M)        rows 50M-75M)        rows 75M-100M)
```

---

## Sharding Strategies

### 1. Range-Based Sharding

Data is split by a range of values. User IDs 1-1,000,000 go to Shard 1; 1,000,001-2,000,000 go to Shard 2.

```
RANGE-BASED SHARDING

Shard Key: user_id

[Shard 1]            [Shard 2]            [Shard 3]
user_id: 1-1M        user_id: 1M-2M       user_id: 2M-3M
+------------+       +------------+       +------------+
| 1  | Alice |       | 1000001|.. |       | 2000001|.. |
| 2  | Bob   |       | 1000002|.. |       | 2000002|.. |
| ...| ...   |       | ...    |.. |       | ...    |.. |
+------------+       +------------+       +------------+
```

**Pros:**
- Simple to understand and implement
- Range queries are efficient ("get all users created in January") — they hit one or few shards
- Easy to add new shards at the high end

**Cons:**
- Hotspot problem: If most new users are being created now, all writes go to the last shard while older shards are idle
- Uneven distribution: Some ranges may have more data than others
- Adding a shard in the middle requires data migration

**Best for:** Time-series data, archival data, or when range queries are common.

---

### 2. Hash-Based Sharding

Apply a hash function to the shard key and use modulo to determine which shard. `shard = hash(user_id) % num_shards`

```
HASH-BASED SHARDING

user_id = 1234
hash(1234) = 9823456789
9823456789 % 4 = 1  ->  goes to Shard 1

user_id = 5678
hash(5678) = 3412345678
3412345678 % 4 = 2  ->  goes to Shard 2

                    +------------------+
                    |  Shard Router    |
                    | hash(id) % 4     |
                    +------------------+
                   /    |    |    \
              [S0]    [S1]  [S2]  [S3]
        (evenly distributed data)
```

**Pros:**
- Excellent data distribution — hash functions spread data evenly
- No hotspots — new data distributed across all shards
- Simple routing logic

**Cons:**
- Range queries are terrible — "get all users created in January" might hit all shards
- Adding or removing shards breaks the hash — all existing data maps to wrong shards (the resharding problem)
- No locality — related data may be on different shards

**Best for:** High-write workloads where even distribution is critical and range queries are rare.

---

### 3. Directory-Based Sharding

Maintain a separate lookup service (directory) that maps each key to its shard. The router consults the directory on every request.

```
DIRECTORY-BASED SHARDING

                    +------------------+
                    |  Lookup Service  |
                    |  (Directory DB)  |
                    | user1 -> Shard 2 |
                    | user2 -> Shard 1 |
                    | user3 -> Shard 3 |
                    +------------------+
                           ^
                           | (query: where is user1?)
                    +------+-------+
                    |  Shard Router|
                    +--------------+
                   /        |       \
              [Shard 1]  [Shard 2]  [Shard 3]
```

**Pros:**
- Maximum flexibility — any distribution strategy, change it at any time
- Can move individual records between shards without changing logic
- Supports heterogeneous shards (different shards can have different capacities)

**Cons:**
- Directory service is now a single point of failure
- Extra network hop for every query (latency)
- Directory itself can become a bottleneck
- Operational complexity of maintaining the directory

**Best for:** When you need maximum flexibility, or when the sharding strategy changes frequently.

---

### 4. Geographic Sharding

Data is sharded by user geography. European users go to EU data centers; US users go to US data centers.

```
GEOGRAPHIC SHARDING

         +------------------+
         |   Global Router  |
         |  (GeoDNS / IP)   |
         +------------------+
         /         |         \
    [US Shard]  [EU Shard]  [ASIA Shard]
    (US users)  (EU users)  (ASIA users)
        |           |            |
    AWS US-EAST  AWS EU-WEST  AWS AP-SE
```

**Pros:**
- Low latency — users connect to geographically close data center
- Data sovereignty compliance (GDPR requires EU data to stay in EU)
- Reduced cross-ocean network costs

**Cons:**
- Users traveling internationally may access wrong shard
- Uneven user distribution (more US users than others)
- Cross-region queries for global operations are expensive

**Best for:** Global applications with regulatory requirements or strict latency goals.

---

## The Hotspot Problem

Even with hash-based sharding, hotspots can occur. Consider Twitter: celebrity accounts get millions of requests per second. Even if users are evenly distributed, Beyoncé's data might be on Shard 3 — Shard 3 gets a million times more reads than any other shard.

```
HOTSPOT PROBLEM

Normal Distribution:       Celebrity Effect:
[S1]: ||||                 [S1]: |
[S2]: ||||                 [S2]: |
[S3]: ||||||||||||||||     [S3]: ||||||||||||||||||||||||||||||||||||
[S4]: ||||                 [S4]: |
       (Shard 3 is HOT)

Why S3? Because hash(beyonce_id) % 4 = 3
```

### Solutions for Hotspots

1. **Add a random suffix**: Instead of `user:123`, shard on `user:123:rand(1-100)`. Now one user's data is spread across 100 virtual shards. But now you need to query all 100 to reconstruct data.

2. **Dedicated shard for hot items**: Move Beyoncé to a dedicated high-capacity shard manually.

3. **Application-level caching**: Cache hot items in Redis so the database rarely gets hit. Most celebrity data is read-mostly — caching works perfectly here.

4. **CDN for hot content**: For media files, serve from CDN edge nodes, not the origin database.

---

## Cross-Shard Queries: The Nightmare

Single-shard queries are fast. Cross-shard queries are painful.

### The Problem

```
CROSS-SHARD QUERY NIGHTMARE

"Find all users who signed up in the last 30 days and have made a purchase"

users table is sharded by user_id across 4 shards
orders table is sharded by order_id across 4 shards

To answer this query:
1. Query ALL 4 user shards for recent signups
2. For each user found, query ALL 4 order shards for their orders
3. Join results in application memory
4. Return final result

Total database queries: potentially 4 + (N_users * 4)
With 1000 recent users: 4004 database queries for 1 app query!
```

### Solutions for Cross-Shard Queries

1. **Denormalize**: Store redundant data in both shards so you rarely need cross-shard joins. Include user info in the orders shard.

2. **Application-level scatter-gather**: Query all shards in parallel, merge in the application layer.

3. **Secondary index on a global search service**: Elasticsearch or Solr can index all shards and answer cross-shard queries efficiently.

4. **Data warehouse**: Copy data to a separate analytics database (Redshift, BigQuery) designed for complex cross-shard queries. Transactional DB for transactions; warehouse for analytics.

5. **Rethink your data model**: Often the need for cross-shard queries signals poor sharding key choice. Choose a shard key that co-locates frequently-joined data.

---

## Resharding: The Painful Migration

You chose 4 shards. Now you have 10x more data and need 16 shards. Resharding is one of the most dangerous operations in database engineering.

```
RESHARDING PROBLEM

Before (4 shards, hash % 4):
user_id=100: hash(100) % 4 = 0  -> Shard 0
user_id=101: hash(101) % 4 = 1  -> Shard 1

After (16 shards, hash % 16):
user_id=100: hash(100) % 16 = 4  -> Shard 4  (MOVED!)
user_id=101: hash(101) % 16 = 5  -> Shard 5  (MOVED!)

Nearly ALL data needs to move!
```

### Why Resharding is Hard

1. **Data migration while serving traffic**: The system can't go offline for days while you move data
2. **Dual-write period**: During migration, writes go to both old and new shard locations
3. **Race conditions**: A write to old shard after it's been copied to new shard creates inconsistency
4. **Rollback**: If migration fails halfway, how do you recover?

### The Solution: Consistent Hashing

Consistent hashing (covered in detail in file 16) solves the resharding problem. Adding a new shard only moves ~1/N of total data, not all of it. This is why Cassandra and DynamoDB use it.

---

## How Real Systems Handle Sharding

### Vitess: Sharding YouTube's MySQL

YouTube's database was a giant MySQL. As YouTube scaled, they needed to shard it without rewriting everything. **Vitess** is the solution — a middleware layer that sits in front of MySQL and handles sharding transparently.

```
VITESS ARCHITECTURE

Applications
     |
+----+----+
| VTGate  |  <-- SQL query router (understands sharding)
+----+----+
     |
+----+------+------+------+
|           |      |      |
[VTTablet] [VTTablet] [VTTablet]  <-- per-shard managers
    |           |         |
[MySQL S1] [MySQL S2] [MySQL S3]   <-- actual MySQL shards
```

Applications write normal SQL. VTGate figures out which shard to route to. It handles cross-shard queries through scatter-gather. Vitess is now open source and used by companies like PlanetScale (Slack, GitHub).

### DynamoDB's Approach

DynamoDB uses consistent hashing internally. You choose a partition key (like user_id). DynamoDB hashes the key and maps it to one of its internal partitions (shards). You don't see the shards — DynamoDB manages them. When a partition gets too hot or too large, DynamoDB splits it automatically.

```
DYNAMODB PARTITION MODEL

Your table:
| PK (user_id) | SK (timestamp) | data |

Internally:
Partition 1: hash range 0-25%    -> stored on nodes A, B, C
Partition 2: hash range 25-50%   -> stored on nodes D, E, F
Partition 3: hash range 50-75%   -> stored on nodes G, H, I
Partition 4: hash range 75-100%  -> stored on nodes J, K, L

Auto-split: if partition 1 exceeds 10GB or 3000 RCU, DynamoDB splits it
```

### Cassandra's Token Ring

Cassandra uses a ring-based consistent hashing approach. Each node owns a range of tokens (hashes). Data is placed on the node that owns the token range matching the data's hash.

```
CASSANDRA TOKEN RING

                    Node A
                   (0-25%)
                  /        \
          Node D             Node B
         (75-100%)           (25-50%)
                  \        /
                    Node C
                   (50-75%)

Each node replicates data to its neighbors for fault tolerance.
New nodes take token ranges from existing nodes — only that range's data moves.
```

---

## Unresolved Problems: Cross-Shard Transactions

This is the hardest problem in sharded systems. Imagine a bank transfer:
- Alice is on Shard 1
- Bob is on Shard 2
- Transfer $100 from Alice to Bob

```
CROSS-SHARD TRANSACTION PROBLEM

Step 1: Debit Alice $100 on Shard 1   [SUCCESS]
Step 2: Credit Bob $100 on Shard 2    [FAILURE - network error]

Result: Alice lost $100, Bob got nothing. Money vanished!
```

### Solutions (All Have Trade-offs)

**Two-Phase Commit (2PC)**: A coordinator asks all shards to "prepare" the transaction, then tells them all to "commit." If any shard fails to prepare, everyone aborts. Works but slow, and the coordinator is a single point of failure.

**Saga Pattern**: Break the transaction into a series of local transactions with compensating transactions for rollback. If Step 2 fails, execute a compensating transaction to refund Alice. Eventually consistent but complex to implement correctly.

**Avoid cross-shard transactions**: Design your data model so that transactions stay within one shard. Co-locate Alice and Bob's accounts on the same shard if they frequently transact together. This is the best solution when possible.

**Google Spanner**: Uses distributed transactions with TrueTime (GPS clocks) to achieve serializable cross-shard transactions. Expensive and complex infrastructure, but it works.

---

## Decision Framework: Should You Shard?

```
DO YOU NEED SHARDING?

Is your database slow?
         |
         v
Have you added indexes?    --> NO --> Add indexes first
         |
        YES
         |
         v
Have you added read replicas? --> NO --> Add replicas first
         |
        YES
         |
         v
Have you added caching?    --> NO --> Add Redis/Memcached first
         |
        YES
         |
         v
Is your database > 1TB or writes > 10K/sec?
         |
        YES
         |
         v
       SHARD
```

Most applications never need sharding. Exhaust all simpler options first.

---

## 🤖 AGENT DISCUSSION

**Junior**: Why not just start with sharding from day one? Seems like it would future-proof the system.

**Senior**: Because sharding multiplies operational complexity by 10x. Cross-shard queries, resharding, distributed transactions, monitoring 16 databases instead of 1 — these all require significant engineering effort. Instagram ran on a single PostgreSQL database for its first 2 years and handled millions of users. They only sharded when they had to. Premature sharding is one of the most expensive architectural mistakes you can make.

**Junior**: What's the best sharding key to choose?

**Senior**: The key that makes most of your queries hit a single shard. For a social network, user_id is usually the right sharding key because most operations are "get data for user X." For an e-commerce app, it might be tenant_id in a multi-tenant system. The goal is colocation — put data together that is queried together. A bad sharding key causes cross-shard queries on every request, which defeats the purpose entirely.

**Junior**: What happens if one shard gets much more data than others over time?

**Senior**: This is called a "hot shard" or unbalanced sharding. With range-based sharding, the newest range fills up first. With hash-based, if the hash function distributes unevenly, some shards get more. Solutions: monitor shard sizes, use consistent hashing (it redistributes more gracefully), or virtual nodes (many virtual shards mapped to fewer physical servers, easier to rebalance).

**Junior**: How does Vitess handle cross-shard queries?

**Senior**: VTGate implements a scatter-gather pattern. If a query can't be routed to one shard, VTGate sends it to all relevant shards in parallel, collects the results, merges them in memory, and returns the combined result. It also handles cross-shard ORDER BY and LIMIT by fetching more results per shard and merging. It works but is slower than single-shard queries. The goal is still to design your queries so most hit a single shard.

**Junior**: Can sharding hurt performance even when queries hit a single shard?

**Senior**: Yes. Network overhead between the application and the shard, connection pool overhead, and the shard routing logic all add latency. A query that used to take 1ms on a local database might take 3ms after sharding due to network hops. At scale, this is worth it. At small scale, you've added latency without benefit.

**Junior**: What is a "fan-out" problem in sharding?

**Senior**: Fan-out happens with operations that affect or read from many shards simultaneously. Twitter's timeline is a classic example: when you post a tweet, it might need to be written to the followers' timelines — and your followers might be on 100 different shards. Writing one tweet requires 100 shard writes. Twitter initially used "push on write" (fan-out on write), writing to all follower timelines, then switched to "pull on read" for celebrities with millions of followers to avoid writing a single tweet to millions of shards.

**Junior**: How does DynamoDB handle resharding automatically?

**Senior**: DynamoDB partitions data using consistent hashing. It monitors each partition for hot throughput (> 3,000 read capacity units or > 1,000 write capacity units) and hot storage (> 10 GB). When a partition is too hot or too large, DynamoDB splits it into two partitions. The split happens transparently — your application doesn't see it. The key is that consistent hashing means only the data in the split partition moves, not all data.

**Junior**: What's the difference between sharding and partitioning?

**Senior**: Technically, partitioning is the general concept of dividing data; sharding is horizontal partitioning across multiple physical machines. Vertical partitioning splits tables by column but usually stays on one machine. In common usage, people often say "sharding" to mean what's formally called "horizontal partitioning across multiple servers." PostgreSQL's native partitioning feature partitions tables for query performance but typically stays on one server — that's partitioning, not sharding.

**Junior**: If I shard by user_id and a query needs data from 3 different users, do I need to query 3 shards?

**Senior**: Potentially, yes — if those 3 users are on 3 different shards. This is the fundamental tension: sharding optimizes for single-entity queries but makes multi-entity queries more expensive. The solution is application-level scatter-gather: query all relevant shards in parallel and merge results in code. This is fine if it happens rarely. If it happens constantly, you've chosen the wrong sharding key.

**Junior**: How do secondary indexes work across shards?

**Senior**: This is genuinely hard. If you shard by user_id and query "find all users with email X@Y.com," you'd have to check all shards because email isn't the shard key. Solutions: (1) Maintain a global secondary index table — a separate database that maps email -> user_id, which you query first, then route to the correct shard. (2) Use a search engine (Elasticsearch) that indexes all shards and handles the cross-shard search. (3) Scatter-gather across all shards in parallel (only feasible at small shard count).

**Junior**: What happens to existing connections when a shard goes down?

**Senior**: All requests that need data from that shard fail until the shard is recovered or fails over to a replica. This is why shards should have their own replication setup — each shard runs as a primary with replicas. The application must handle failures gracefully: retry logic, fallback behavior, and clear error messages. Circuit breakers prevent cascading failures from one bad shard taking down the entire application.

**Junior**: How does MongoDB handle sharding?

**Senior**: MongoDB has built-in sharding. You choose a shard key per collection. A `mongos` process (router) sits in front of the shards and routes queries. MongoDB maintains a `config server` (directory service) that tracks which shard owns which chunk of data. Each chunk is 64 MB by default. The balancer process automatically moves chunks between shards to maintain even distribution. It's similar to Vitess for MySQL but native to MongoDB.

**Junior**: Can I change my sharding key after the fact?

**Senior**: Extremely painful. Your shard key determines data distribution. Changing it means moving all data to new shards based on the new key — while the system stays online. It's essentially rebuilding the entire database from scratch. The right approach: pick your shard key carefully before you shard, model your data access patterns first, and test with production-like data volumes. Some databases like MongoDB technically allow it but it's a major operation.

**Junior**: What is "shard affinity" in multi-tenant architectures?

**Senior**: In multi-tenant SaaS (like Slack or Salesforce), each customer (tenant) gets dedicated shards or a subset of shards assigned to them. This is shard affinity — tenant X always goes to shards 3 and 4. Benefits: tenant isolation (one noisy tenant doesn't impact others), ability to migrate a tenant to bigger shards as they grow, GDPR compliance (EU tenants on EU shards). Used by Shopify, Salesforce, and many enterprise SaaS products.

**Junior**: How do I monitor a sharded system?

**Senior**: Aggregate metrics across all shards: total queries per second, average latency, error rates. But also monitor per-shard to detect imbalances: if Shard 3 has 10x the query rate of others, you have a hotspot. Tools: Datadog or Prometheus with shard-labeled metrics, query execution plans on slow shards, storage size per shard. Set alerts for: shard lag (replica falling behind primary), storage approaching capacity, uneven distribution above a threshold.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

**Q1: What is database sharding and why would you use it?**

**A**: Sharding is splitting a database table horizontally — by rows — across multiple database servers. Each server (shard) holds a subset of the data but has the same schema as others. Use it when a single database can't handle the write throughput, storage requirements, or query load. Common triggers: database CPU constantly maxed out even after indexing and caching, storage exceeding single-server capacity (multiple terabytes), or write throughput requirements exceeding what one server can provide (>10,000 writes/sec).

---

**Q2: What are the main sharding strategies and when would you use each?**

**A**: Range-based: shard by value ranges (user ID 1-1M on Shard 1). Good for time-series data and range queries, but creates hotspots if new data concentrates in one range. Hash-based: shard = hash(key) % num_shards. Even distribution, no hotspots, but range queries hit all shards and resharding is destructive. Directory-based: lookup service maps keys to shards. Most flexible but the directory is a single point of failure. Geographic: route by user location. Reduces latency and supports data sovereignty, but uneven distribution globally.

---

**Q3: What is the resharding problem, and how does consistent hashing solve it?**

**A**: With hash-based sharding using modulo arithmetic (key % N), adding a new shard changes N, causing nearly all keys to map to different shards. Essentially all data must move. Consistent hashing places both keys and shards on a ring using a hash function. Each key belongs to the nearest shard clockwise on the ring. Adding a shard only moves the keys that fall between the new shard and its predecessor — roughly 1/N of total data. This makes online resharding feasible.

---

**Q4: How do you handle cross-shard transactions?**

**A**: Several approaches with different trade-offs. Two-Phase Commit (2PC): a coordinator asks all participants to prepare, then commits all or aborts all if any fail. Ensures consistency but is slow and the coordinator is a bottleneck. Saga pattern: break into local transactions with compensating transactions for rollback — achieves eventual consistency without distributed locks but complex to implement. Best option when possible: design the data model to avoid cross-shard transactions by co-locating frequently transacted data on the same shard.

---

**Q5: What is a hotspot in sharding, and how do you fix it?**

**A**: A hotspot occurs when one shard receives disproportionately more traffic than others. Causes: poor shard key choice (e.g., sharding by date means all current writes go to today's shard), viral content (celebrity accounts, trending items). Fixes: add a random suffix to the shard key for hot items to spread them across multiple virtual shards, move hot items to dedicated high-capacity shards, cache hot data in Redis to reduce database hits, or redesign the shard key to distribute traffic more evenly.

---

**Q6: How would you design a sharding strategy for a social media application?**

**A**: Use user_id as the shard key with consistent hashing. User data, posts, and profile information are co-located on the same shard. Most queries ("get user X's profile," "get user X's posts") hit one shard. For feeds/timelines: maintain a denormalized timeline table per user, sharded by user_id. Fan-out on write for regular users (push posts to followers' timeline shards), fan-out on read for celebrities (too many followers to push to all). Use Elasticsearch for cross-shard search (find users by name/email).

---

**Q7: What is vertical partitioning and how does it differ from sharding?**

**A**: Vertical partitioning splits a table by columns — different groups of columns go to different tables or databases. A user table might be split into: authentication data (user_id, email, password), profile data (name, bio, avatar), and activity data (last_login, created_at). This lets you put hot columns on faster storage and cold columns on cheaper storage, optimize queries, and control access to sensitive data. Sharding (horizontal partitioning) splits by rows — same columns, different rows. You can combine both: vertically partition first, then shard the hot tables horizontally.

---

**Q8: How does Vitess shard MySQL, and what problems does it solve?**

**A**: Vitess adds a sharding layer on top of standard MySQL. VTGate is the query router that accepts SQL from applications, parses it, determines the target shard(s), and routes accordingly. VTTablet manages individual MySQL instances. The application writes standard SQL — it doesn't need to know about shards. Vitess handles: query routing, connection pooling (reduces thousands of app connections to few database connections), query rewriting for cross-shard operations via scatter-gather, and online schema changes without downtime. YouTube used it to shard from one MySQL to many shards while maintaining uptime.

---

**Q9: What are secondary indexes in a sharded database and why are they complicated?**

**A**: A secondary index lets you query on non-shard-key columns. On a single database, this is straightforward. On a sharded database, if you query by a non-shard-key attribute (e.g., email when sharding by user_id), you don't know which shard to hit. Options: local secondary index (each shard indexes its own data — you must query all shards and merge), global secondary index (a separate lookup maps the indexed value to the shard key — faster queries but write overhead, consistency challenges), or external search index (Elasticsearch covering all shards). Each adds complexity and potential consistency issues.

---

**Q10: When should you NOT use sharding?**

**A**: Most situations. Sharding should be the last resort after exhausting: adding database indexes, query optimization, read replicas for read-heavy loads, caching (Redis/Memcached), connection pooling, and vertical scaling. Sharding adds enormous operational complexity — cross-shard queries, distributed transactions, resharding operations, monitoring 10+ databases instead of 1. It makes development harder (ORM queries that work locally may fail on sharded databases). Consider it only when your single database genuinely cannot handle the load after all other optimizations, typically at hundreds of millions of rows and thousands of writes per second.
