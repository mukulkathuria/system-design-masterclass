# Chapter 6: Caching — The Art of Remembering So You Don't Have to Repeat Yourself

---

## What Is Caching?

Imagine you're a student who needs to look up a formula in a textbook. The textbook is in the library on the other side of campus. The first time you need it, you walk all the way there, look it up, and walk back. But you're smart — you write the formula on a sticky note and put it on your desk. Next time you need it, you don't walk to the library. You just look at the sticky note.

That sticky note is a **cache**.

In computing, caching means **storing a copy of data in a location that is faster to access than the original source**. The "library" could be a database, an external API, or a slow disk. The "sticky note" could be RAM, a local process, or a nearby server.

The fundamental trade-off: **you trade storage space for speed**.

> "The fastest way to serve data is to not compute it at all — serve the answer you already computed."

---

## Cache Hit vs Cache Miss

| Scenario | What Happens | Cost |
|----------|-------------|------|
| **Cache Hit** | Data is found in the cache | Fast, cheap |
| **Cache Miss** | Data not in cache → go to origin | Slow, expensive |

**Cache Hit Ratio** = (Cache Hits) / (Cache Hits + Cache Misses) × 100%

- A hit ratio of **90%** means 9 out of 10 requests never touch the database.
- A hit ratio of **50%** is usually a sign something is wrong.
- Top internet companies aim for **95-99%** cache hit ratios.

**Example:** Netflix reports that their CDN cache hit ratio is above **95%**. For every 100 video chunks requested, 95 come from cache. Only 5 require a round-trip to origin servers. Without this, their infrastructure costs would be 20x higher.

---

## Where Can You Cache? The Cache Hierarchy

Think of it as concentric circles — the closer to the user, the faster and smaller:

```
[USER BROWSER]
     |
  [CDN Edge]         ← Geographically close to user
     |
[API Gateway]        ← Request-level cache
     |
[Application Server] ← In-process / local cache
     |
[Distributed Cache]  ← Redis / Memcached (shared across app servers)
     |
[Database Cache]     ← Query cache, buffer pool
     |
[DISK / DATABASE]    ← The source of truth
```

### 1. CPU Cache (L1/L2/L3)
- **L1 cache**: ~4 KB, access in ~1 nanosecond. Inside each CPU core.
- **L2 cache**: ~256 KB, access in ~4 nanoseconds.
- **L3 cache**: ~8 MB, shared across cores, access in ~40 nanoseconds.
- **RAM**: ~4 GB–1 TB, access in ~100 nanoseconds.
- **SSD**: access in ~100 microseconds (1000x slower than RAM).
- **Magnetic disk**: access in ~10 milliseconds (100,000x slower than RAM).

This tells you why we cache: orders-of-magnitude speed differences.

### 2. Browser Cache
- Stores HTML, CSS, JavaScript, images locally.
- Controlled by HTTP headers: `Cache-Control`, `ETag`, `Last-Modified`.
- When you hit "F5" on a page and it loads instantly — browser cache.

### 3. CDN Cache (Content Delivery Network)
- Servers spread around the globe cache static files.
- When a user in Tokyo requests a file, they get it from a Tokyo edge server — not from your data center in Virginia.
- Covered in depth in Chapter 9.

### 4. Application-Level Cache
- Your application keeps frequently used data in memory.
- Examples: Django's `django-cache-framework`, Spring's `@Cacheable`.
- Works great for things that don't change often: configuration, feature flags, user permissions.

### 5. Distributed Cache (Redis / Memcached)
- Shared cache across multiple application servers.
- When you have 100 app servers, you don't want 100 separate copies of the same data.
- Redis and Memcached are the most popular choices.

### 6. Database Cache
- PostgreSQL has a **shared buffer pool** — keeps recently accessed pages in RAM.
- MySQL's **InnoDB buffer pool** does the same.
- **Query cache** (deprecated in MySQL 8) cached query results.

---

## Redis: The Swiss Army Knife of Caching

Redis (Remote Dictionary Server) is not just a cache — it's an in-memory **data structure store**. It supports multiple data types, each with specific use cases.

### Redis Data Structures

#### 1. Strings
The simplest type. Key → Value. The value is a string (which can be serialized JSON, binary, or numbers).

```
SET user:1001:name "Alice"
GET user:1001:name → "Alice"

SET page:home:html "<html>..." EX 3600   # Expires in 1 hour
INCR article:42:views                    # Atomic counter
```

**Use cases:**
- Session tokens (`SET session:abc123 userId:42 EX 1800`)
- Page-level caching
- Counters (view counts, rate limiting)
- Feature flags

#### 2. Hashes
A key maps to a set of field-value pairs. Like a mini dictionary.

```
HSET user:1001 name "Alice" email "alice@example.com" age 30
HGET user:1001 name → "Alice"
HGETALL user:1001 → {name: Alice, email: alice@..., age: 30}
```

**Use cases:**
- User profile objects
- Product catalog items
- Configuration objects
- Shopping cart (HSET cart:user1 productId quantity)

#### 3. Lists
Ordered list of strings. Push/pop from either end (like a deque).

```
LPUSH notifications:user1 "New follower!"
RPUSH notifications:user1 "Your post was liked"
LRANGE notifications:user1 0 9  # Get first 10
```

**Use cases:**
- Recent activity feeds
- Message queues (simple version)
- Latest N items (e.g., last 10 transactions)
- Job queues (LPUSH to add, BRPOP to consume)

#### 4. Sets
Unordered collection of unique strings. Supports fast set operations.

```
SADD online:users "alice" "bob" "carol"
SISMEMBER online:users "alice" → 1 (true)
SINTER online:users premium:users  # Who's online AND premium?
SUNION setA setB                    # Union
SDIFF setA setB                     # Difference
```

**Use cases:**
- Online user tracking
- Unique visitor counting (per page)
- Tags/labels on content
- Social graph (mutual friends = SINTER)

#### 5. Sorted Sets (ZSets)
Like sets, but each member has a **score** (float). Members are sorted by score.

```
ZADD leaderboard 9850 "alice"
ZADD leaderboard 8200 "bob"
ZADD leaderboard 9900 "carol"
ZRANGE leaderboard 0 -1 WITHSCORES REV  # Top scores descending
→ carol:9900, alice:9850, bob:8200

ZRANK leaderboard "alice" → 1  # Rank (0-indexed)
```

**Use cases:**
- Leaderboards / rankings
- Rate limiting (score = timestamp)
- Priority queues
- Twitter-style "top tweets" feeds (score = engagement)

---

## Memcached vs Redis

| Feature | Memcached | Redis |
|---------|-----------|-------|
| Data types | Strings only | Strings, Hashes, Lists, Sets, Sorted Sets, Streams |
| Persistence | None (pure cache) | Optional (RDB snapshots, AOF logs) |
| Replication | No | Yes (primary-replica) |
| Clustering | Client-side sharding | Built-in Redis Cluster |
| Pub/Sub | No | Yes |
| Lua scripting | No | Yes |
| Memory efficiency | More efficient for pure strings | More overhead per key |
| Multi-threading | Yes (multi-core) | Single-threaded (v6+ has I/O threading) |
| Transactions | No | Yes (MULTI/EXEC) |
| When to use | Simple, high-throughput string cache | Rich data structures, persistence needed |

**Bottom line:** Redis has largely won in modern systems. Memcached is faster for pure string caching at extreme scale, but Redis's flexibility wins in almost every real-world scenario.

---

## Cache Eviction Policies

Your cache has a fixed size. When it's full and you need to store something new, something old must go. The strategy for choosing **what to evict** is the eviction policy.

### 1. LRU — Least Recently Used
Evict the item that was accessed **longest ago**.

```
Cache size: 3
Access sequence: A, B, C, A, D

State:    [A, B, C]
Access A: [B, C, A]  ← A moved to front (recently used)
Add D:    Evict B → [C, A, D]
```

LRU assumes that if you haven't used something recently, you probably won't need it soon. **Most popular policy.**

**Redis implementation:** `maxmemory-policy allkeys-lru`

### 2. LFU — Least Frequently Used
Evict the item that has been accessed the **fewest times overall**.

```
Accesses: A×10, B×3, C×7, D×1
Cache full, add E → Evict D (accessed only once)
```

LFU is better for workloads where some items are consistently popular (hot data). But it has a problem: items that were popular in the past but aren't anymore stay too long.

**Solution:** Use decay — decrease access counts over time.

### 3. FIFO — First In, First Out
Evict the item that was **added to the cache first**, regardless of usage.

Simple to implement. But terrible for hot data — if the first item added is accessed constantly, it still gets evicted.

### 4. TTL — Time To Live
Every cache entry has an **expiration time**. After that time, the entry is considered stale and removed.

```
SET session:abc123 "user_data" EX 1800  # Expires after 30 minutes
```

TTL is not really an eviction policy — it's a freshness policy. It works alongside LRU/LFU.

| Policy | Best For | Weakness |
|--------|----------|----------|
| LRU | General purpose, most workloads | Doesn't account for frequency |
| LFU | Consistent access patterns | Old popular items stay too long |
| FIFO | Simple systems, predictable TTL | Evicts recently useful items |
| TTL | Data with natural expiry (sessions, tokens) | Must know how long data is valid |

---

## Cache Invalidation: The Hardest Problem in Computer Science

> "There are only two hard things in Computer Science: cache invalidation and naming things." — Phil Karlton

When data changes in your database, the cached copy is now **stale**. You need a strategy to handle this.

### Strategy 1: TTL-Based (Time-Based Expiry)
Let cache entries expire naturally after a set time.

```
Cache user profile for 5 minutes.
After 5 minutes, next request will re-fetch from DB.
```

- **Pros:** Simple, no extra infrastructure.
- **Cons:** Stale data for up to TTL duration. User changes profile but sees old data for up to 5 minutes.

### Strategy 2: Event-Driven Invalidation
When data changes in DB, **immediately delete or update** the cache entry.

```
User updates profile → DB write succeeds → DELETE user:1001 from Redis
Next request: cache miss → re-fetch fresh data from DB → cache it
```

- **Pros:** Always consistent.
- **Cons:** More complex. What if the delete fails after the DB write? Now you have stale cache indefinitely.

### Strategy 3: Write-Through
On every write, update **both** the cache and the database simultaneously.

```
Write: Update DB + Update Cache (same transaction flow)
Read: Always hits cache (always fresh)
```

---

## Cache Write Strategies

```
┌─────────────────────────────────────────────────────────────────┐
│                    CACHE-ASIDE (Lazy Loading)                   │
│                                                                 │
│  App ──Read──→ Cache                                            │
│                  │ Miss                                         │
│                  ↓                                              │
│               Database ──→ App ──Write──→ Cache                 │
│                                                                 │
│  App writes: App ──Write──→ Database (cache NOT updated)        │
│              Invalidate cache entry if needed                   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    WRITE-THROUGH                                 │
│                                                                 │
│  App ──Write──→ Cache ──Write──→ Database                       │
│  (synchronous — wait for both to succeed)                       │
│                                                                 │
│  Read: App ──Read──→ Cache (always hits)                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    WRITE-BEHIND (Write-Back)                     │
│                                                                 │
│  App ──Write──→ Cache (acknowledge immediately)                 │
│  Cache ──async──→ Database (later, in batches)                  │
│                                                                 │
│  Fast writes! But risk of data loss if cache crashes            │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    WRITE-AROUND                                  │
│                                                                 │
│  App ──Write──→ Database (skip cache entirely)                  │
│  Read: Cache Miss → Fetch from DB → Store in cache              │
│                                                                 │
│  Good for write-once, read-rarely data                          │
└─────────────────────────────────────────────────────────────────┘
```

| Strategy | Write Speed | Read Speed | Consistency | Data Loss Risk |
|----------|------------|------------|-------------|----------------|
| Cache-aside | Fast (no cache write) | Miss on first read | Eventually consistent | Low |
| Write-through | Slower (dual write) | Always fast | Strong | Very Low |
| Write-behind | Very fast | Always fast | Eventually consistent | High (if crash) |
| Write-around | Fast | Slow on first read | Strong | Low |

---

## The Thundering Herd Problem

Imagine a popular cache key expires at midnight. At 12:00:00.001 AM, **10,000 requests** all get a cache miss simultaneously. They all rush to the database to recompute the value. Your database goes from 10 queries/sec to 10,000 queries/sec in a millisecond.

This is the **Thundering Herd** (also called **Cache Stampede**).

### Solution 1: Mutex Lock (Cache Locking)
Only one request recomputes the value. The rest wait.

```python
def get_user(user_id):
    value = cache.get(f"user:{user_id}")
    if value:
        return value
    
    # Acquire lock — only one thread does this
    lock_acquired = cache.set(f"lock:user:{user_id}", 1, nx=True, ex=5)
    if lock_acquired:
        value = db.query(user_id)
        cache.set(f"user:{user_id}", value, ex=300)
        cache.delete(f"lock:user:{user_id}")
    else:
        # Another process is recomputing — wait and retry
        time.sleep(0.1)
        return get_user(user_id)  # Retry
    
    return value
```

### Solution 2: Probabilistic Early Expiration
Instead of waiting for expiry, randomly recompute **before** the TTL expires.

As the key gets closer to its TTL deadline, each request has an increasing probability of triggering a recomputation. This spreads out the recomputation work.

```
TTL = 300 seconds
At t=280 (20 seconds left), each request has ~10% chance of recomputing
At t=290 (10 seconds left), each request has ~50% chance of recomputing
At t=299 (1 second left), probability is very high
```

### Solution 3: Staggered TTLs
Instead of all entries expiring at the same time, add random jitter:

```python
ttl = 300 + random.randint(-30, 30)  # 270–330 seconds
cache.set(key, value, ex=ttl)
```

---

## The Hot Key Problem (Twitter's Beyoncé Problem)

When Beyoncé posts a tweet or announces a tour, **millions of users** simultaneously request her profile and timeline. A single Redis key gets hammered.

This is the **Hot Key Problem**. A single cache server becomes a bottleneck even if you have 100 Redis nodes, because consistent hashing routes a specific key to one node.

### Solutions:

**1. Key Replication**
Store the hot key on multiple nodes and randomly read from any:
```
beyonce:profile:1, beyonce:profile:2, ..., beyonce:profile:20
# Read from random shard
key = f"beyonce:profile:{random.randint(1, 20)}"
```

**2. Local In-Process Cache (L1 Cache)**
Cache hot data inside each application server's memory for a short time (5-30 seconds). Now 100 app servers each serve from local memory, not Redis.

**3. CDN for Hot Read Data**
Push the hot object to CDN and serve from edge. No backend needed.

**4. Read Replicas**
Create read replicas of the hot Redis shard. Reads distributed across replicas.

---

## Cache Warming

When you restart a service or add a new cache server, the cache is **cold** (empty). This causes a thundering herd on your database.

**Cache warming** = pre-populating the cache before traffic hits it.

### Strategies:

**1. Pre-load on startup:**
When a service starts, it immediately loads the top N most popular items into cache.

**2. Shadow traffic:**
Route a copy of production traffic to the new cache during warm-up period.

**3. Lazy warming with circuit breaker:**
Start with a circuit breaker that falls back gracefully to DB while cache fills up.

**4. Backup dump:**
Redis allows saving a snapshot (RDB file). On restart, load this snapshot to restore warm state.

---

## Real World: How Twitter Uses Redis

Twitter serves 300M+ daily active users. Their **home timeline** is a pre-computed, cached fan-out.

**The Problem:** When Lady Gaga (70M followers) posts a tweet, they can't compute 70M timelines on-demand.

**The Solution: Precomputed Timeline Cache**

```
Lady Gaga posts tweet #XYZ
     ↓
Fan-out service writes tweet ID to Redis list
for each of her 70M followers:
    LPUSH timeline:follower_id tweetId
    LTRIM timeline:follower_id 0 799  # Keep only 800 most recent
     ↓
User requests home timeline:
    LRANGE timeline:user_id 0 49  # Get 50 most recent tweets
     ↓
Hydration service fetches tweet content from another cache
     ↓
Return to user
```

**Key Redis structures used:**
- `List` for timeline tweet IDs per user
- `Hash` for tweet content (text, media, author info)
- `Set` for social graph (who follows whom)
- `Sorted Set` for trending topics (score = engagement)

**Scale:** ~65 terabytes of Redis RAM. Timeline requests served in <5ms.

---

## Real World: How Netflix Uses EVCache

Netflix's **EVCache** (Ephemeral Volatile Cache) is built on Memcached, deployed globally.

**The Problem:** Netflix has 230M subscribers. Personalization data (recommended movies, continue watching) must load in milliseconds for every user in 190 countries.

**Their Solution:**

```
User in Tokyo opens Netflix
     ↓
Request hits Netflix app in Tokyo region
     ↓
Check EVCache cluster in Tokyo: HIT → return data (< 1ms)
     ↓
If MISS: fetch from Cassandra in closest region (~20ms)
Write result to EVCache in Tokyo region for next request
```

**Scale:**
- EVCache serves 30 million requests per second
- 3,000+ EVCache servers across 3 AWS regions
- Data is replicated across AWS Availability Zones
- Cache hit ratio: ~99%

**What they cache:**
- User viewing history
- Personalized recommendations (ranked lists)
- Show metadata (title, description, artwork)
- Search index results
- A/B test assignments

---

## ASCII Diagrams: Caching Patterns

### Cache-Aside Pattern (Most Common)
```
                        ┌─────────┐
                        │  Client │
                        └────┬────┘
                             │ Read(key)
                             ↓
                        ┌─────────┐
                        │   App   │
                        └────┬────┘
                             │
               ┌─────────────┼─────────────┐
               │ Get(key)    │             │
               ↓             │             │
          ┌─────────┐   HIT  │             │
          │  Cache  │────────┘             │
          │ (Redis) │                      │
          └────┬────┘                      │
               │ MISS                      │
               ↓                           │
          ┌─────────┐                      │
          │Database │──Result──→App──Set(key,val)──→Cache
          └─────────┘

WRITE:
App ──Write──→ Database
App ──Invalidate or Update──→ Cache
```

### Write-Through Pattern
```
┌────────┐   Write    ┌─────────┐  Write  ┌──────────┐
│ Client │ ─────────→ │   App   │ ──────→ │  Cache   │
└────────┘            └─────────┘         └────┬─────┘
                                               │ Sync Write
                                               ↓
                                          ┌──────────┐
                                          │ Database │
                                          └──────────┘

READ:
Client ──→ App ──→ Cache (always HIT, no DB needed)
```

---

## 🤖 AGENT DISCUSSION

**Junior:** I get that caching is about storing data closer to where you need it. But why don't we just cache everything forever?

**Senior:** Two reasons. First, data goes stale. If a user updates their profile picture and you've cached the old one forever, they'll see a ghost of themselves. Second, memory is finite. You can't hold the entire internet in RAM. You have to make choices about what to keep and what to evict.

**Junior:** What's the difference between TTL expiration and cache invalidation? Aren't they the same thing?

**Senior:** TTL is **passive** — you just wait for the timer to run out. Cache invalidation is **active** — you explicitly remove or update the cached value when the underlying data changes. TTL is simpler but means you tolerate stale data for up to the TTL window. Active invalidation is more complex but keeps data fresh immediately.

**Junior:** Why use Redis sorted sets for a leaderboard? Can't I just sort in the database?

**Senior:** You can, but sorting a million rows in a database on every leaderboard request is expensive. Redis sorted sets are a skip list under the hood — getting the top 10 scores is O(log N), and the data is already in sorted order. Plus it's in memory, so it's microseconds instead of milliseconds.

**Junior:** I heard cache-aside is the most common pattern. Why not just always use write-through?

**Senior:** Write-through means every write hits both the cache and DB — it doubles write latency. For read-heavy systems where writes are rare, that's fine. But for write-heavy systems (like logging, analytics), that latency penalty compounds quickly. Cache-aside lets writes go straight to DB at full speed; the cache is lazily populated on next read.

**Junior:** What's the thundering herd problem again in simple terms?

**Senior:** Imagine a TV show finale. The show ends at 10 PM. At 10:00:01, 500,000 users all try to load the discussion forum. The cached "top comments" entry just expired at 10:00:00. All 500,000 requests get a cache miss simultaneously and hammer your database. The database falls over. The cache was supposed to protect the DB but instead coordinated an attack on it.

**Junior:** How does the mutex lock solution actually work in code?

**Senior:** The first request to get a cache miss sets a special "I'm computing this" flag in Redis using `SET nx` (set only if not exists). Other requests that also get a cache miss see this flag and wait. When the first request finishes computing and writes the value to cache, it removes the flag. Now the waiting requests wake up, hit the cache, and get the value without touching the database.

**Junior:** Is Redis ever a bottleneck itself? Like, can Redis become the slow part?

**Senior:** Absolutely. The hot key problem is exactly this — one Redis node gets 50,000 requests per second for a single key (like a celebrity's profile). Redis is single-threaded per command, so that node can only do so much. The fix is to spread that one hot key across multiple Redis nodes using key replication, or to cache hot data in the application process itself (L1 local cache in front of Redis).

**Junior:** What's the difference between Redis persistence (RDB vs AOF)?

**Senior:** RDB (Redis Database) takes periodic snapshots to disk — like a photo every 5 minutes. Fast recovery, but you lose up to 5 minutes of data on crash. AOF (Append-Only File) logs every write command to disk — like a transaction log. You lose almost no data, but it's slower and the file gets large. Most production systems use both: AOF for data durability, RDB for fast restarts.

**Junior:** When should I NOT cache something?

**Senior:** Don't cache data that changes every request (real-time stock prices), data that's unique per user and accessed rarely, data that's cheaper to compute than to store (simple math calculations), or data that absolutely must be consistent at all times (bank balances being displayed during a transaction). Also don't cache large objects that thrash your memory — one huge object evicting 1000 small popular objects is a net loss.

**Junior:** How does Netflix cache movie thumbnails? The thumbnails change for A/B testing.

**Senior:** Great example. Netflix actually runs thousands of A/B tests on artwork simultaneously. Each user gets assigned to a test bucket. The thumbnail URL includes a version identifier — like `/movie/123/thumbnail?variant=B`. The CDN caches each variant separately. So user in variant A gets one thumbnail, user in variant B gets another. The cache key includes the variant, so both can be cached simultaneously.

**Junior:** What is cache stampede vs thundering herd? Are they different?

**Senior:** Same thing, different names. "Thundering herd" is the broader computer science term (many processes waking up at once). "Cache stampede" specifically refers to this happening due to a cache expiry. Some people use "dog-pile effect" too. All mean: many processes simultaneously discovering a cache miss and all rushing to recompute the same value.

**Junior:** Is it bad to have a very low TTL, like 1 second?

**Senior:** It depends on your traffic. At 1,000 requests/second, a 1-second TTL means your DB gets at most 1 miss per second per key — totally fine. At 10,000 requests/second, you still only get 1 miss per second per key — still fine. The TTL determines freshness, not DB load (load is determined by traffic × miss rate). However, very low TTLs can cause stampedes if you have burst traffic. A 1-second TTL with 100,000 req/sec burst can still flood your DB with 100,000 simultaneous misses if they all hit exactly as the key expires.

**Junior:** What's the practical advice for a startup — Redis or Memcached?

**Senior:** Redis, always, for a startup. Memcached has a narrower performance edge in specific benchmarks for pure string caching. But Redis gives you sorted sets for leaderboards, pub/sub for real-time features, Lua scripting for atomic operations, persistence for durability, and Cluster for scaling. You'll use more of Redis's features than you expect. The operational overhead of managing two systems (Memcached + something else for structured data) isn't worth the marginal speed difference.

**Junior:** How do I know when my cache is doing its job?

**Senior:** Monitor three numbers: cache hit ratio (should be >90% for most use cases), cache latency (Redis should be <1ms for local, <10ms for remote), and database CPU when you deploy the cache (should drop significantly). Also monitor eviction rate — if Redis is evicting lots of keys, your cache is too small and you're getting phantom misses. Set up alerts on hit ratio dropping below your threshold — it usually signals a bug in cache key construction.

**Junior:** What happens if Redis goes down?

**Senior:** Your application must be designed to fall back to the database gracefully. This is why you should never make your app crash if Redis is unavailable — it should degrade gracefully. Use connection pooling with timeouts. Use circuit breakers to stop hitting Redis if it's flapping. Most mature systems also have Redis in high-availability mode with a primary and replicas, plus sentinel or Redis Cluster for automatic failover.

**Junior:** Last one: what's cache warming and when do you do it?

**Senior:** Cache warming is pre-loading your cache with data before traffic arrives, so you don't have a cold start. You do it: (1) after deploying a new service, (2) after clearing a cache due to a bug or migration, (3) when you add a new cache node. Techniques include: loading the top N popular items at startup, replaying a sample of production traffic, or loading from a Redis RDB snapshot file. Without warming, your first few minutes of traffic after a deploy can be very painful — all cache misses hitting an already-stressed deployment.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

### Q1: What is the difference between cache-aside and write-through caching?

**Answer:** In **cache-aside** (lazy loading), the application checks the cache first. On a miss, it fetches from the database and stores in cache. Writes go only to the database (cache is invalidated). In **write-through**, every write goes to both the cache and database synchronously. Cache-aside is better for read-heavy workloads and tolerates stale data; write-through ensures the cache is always fresh but adds write latency. Cache-aside is more common because most systems are read-heavy.

### Q2: What is the thundering herd problem and how do you solve it?

**Answer:** When a popular cache key expires, thousands of simultaneous requests all get a cache miss and simultaneously hit the database to recompute the value. Solutions: (1) **Mutex lock** — first request acquires a lock, others wait; (2) **Probabilistic early expiration** — start recomputing before TTL expires with increasing probability; (3) **Staggered TTLs** — add random jitter to prevent mass simultaneous expiry; (4) **Background refresh** — a separate process recomputes the value before it expires, so the main path always hits the cache.

### Q3: What's the difference between Redis and Memcached? When would you choose each?

**Answer:** Memcached supports only string values, is multi-threaded, has no persistence, and is simpler. Redis supports multiple data structures (strings, hashes, lists, sets, sorted sets), has optional persistence (RDB/AOF), supports replication and clustering, pub/sub, and Lua scripting. Choose Memcached only if you need pure string caching at extreme scale with simpler memory model. In almost all other cases, choose Redis for its flexibility, persistence, and richer feature set.

### Q4: What is a cache eviction policy? Explain LRU vs LFU.

**Answer:** When a cache is full, the eviction policy decides which item to remove. **LRU (Least Recently Used)** evicts the item that hasn't been accessed for the longest time — it assumes recently used items will be used again. **LFU (Least Frequently Used)** evicts the item accessed the fewest times total — it preserves consistently popular items. LRU is better for temporal locality (recent access patterns), LFU is better for frequency-based patterns. LRU is more commonly used because it's simpler and works well for most web workloads.

### Q5: How would you design a caching strategy for a social media timeline?

**Answer:** Use a **precomputed timeline** approach (like Twitter). On write (post creation), fan out the post ID to the follower timelines in Redis lists. On read, fetch the list of post IDs from Redis, then hydrate with post content (also cached, in Redis hashes). For celebrities with millions of followers, fan-out is expensive so you use a hybrid: precompute timelines for regular users, compute-on-read for celebrity follows (merge celebrity posts at read time). Use TTL of several hours; evict oldest entries from list to bound memory.

### Q6: What is a hot key problem and how do you solve it?

**Answer:** A hot key is a single cache key receiving disproportionate traffic (e.g., a celebrity profile). This causes one cache node to become a bottleneck. Solutions: (1) **Key replication** — store the value under multiple keys with a random suffix, read from a random shard; (2) **Local in-process cache** — cache the hot value in each app server's memory for 5-30 seconds, reducing Redis calls by 100x; (3) **CDN** — serve the hot data from CDN for read-only content; (4) **Read replicas** — add Redis replicas for the hot shard to distribute reads.

### Q7: How does cache invalidation work in practice? What are the main challenges?

**Answer:** Cache invalidation is hard because writes can fail at any point. In event-driven invalidation: (1) DB write succeeds but cache delete fails → stale data indefinitely. (2) Cache delete succeeds but DB write fails → inconsistency. Solutions include: using a message queue to reliably propagate invalidation events, using CDC (Change Data Capture) to watch the DB transaction log and invalidate, accepting eventual consistency with TTL as a backstop, or using two-phase invalidation (mark as stale first, then delete after DB confirms).

### Q8: What is cache hit ratio and what's a good number?

**Answer:** Cache hit ratio = cache hits / (cache hits + cache misses) × 100%. A good ratio depends on the workload: for static content CDN it should be 95%+; for application cache (user data) aim for 90%+; for session cache 99%+. A dropping hit ratio is a signal of problems: cache is too small (high eviction rate), TTLs are too short, cache key construction bug (different keys for same data), or traffic pattern shifted to cold data. Monitor it as a key SRE metric.

### Q9: Explain write-behind (write-back) caching. What are the risks?

**Answer:** In write-behind, writes go to the cache only (acknowledged immediately), and the cache asynchronously flushes to the database in batches later. Benefits: very fast write latency, DB writes can be batched and optimized. Risks: (1) **Data loss** — if the cache crashes before flushing, unacknowledged data is lost; (2) **Stale reads** — another system reading directly from DB may see old data; (3) **Ordering** — async writes can arrive out of order. Write-behind is used in CPU L1/L2 cache (hardware manages it), and in write-heavy systems where some data loss is acceptable (like analytics counters).

### Q10: How does Redis handle persistence? What's the difference between RDB and AOF?

**Answer:** Redis has two persistence mechanisms: **RDB (Redis Database)** creates point-in-time snapshots at configurable intervals (every N minutes if M keys changed). Fast to load on restart, compact file, but loses data since last snapshot. **AOF (Append-Only File)** logs every write command to disk, like a transaction log. Can be synced every second (lose 1 second) or every command (no loss but slower). AOF files are larger but can be rewritten (compacted) by Redis automatically. In production, most use both: AOF for durability (lose at most 1 second of data), RDB for fast restarts and backups. For pure cache use (no persistence needed), disable both.
