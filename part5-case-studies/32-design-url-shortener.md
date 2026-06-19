# Case Study 32: Design a URL Shortener (like bit.ly / TinyURL)

## Introduction

A URL shortener takes a long URL (e.g., `https://www.example.com/very/long/path/to/article?utm_source=newsletter&utm_medium=email`) and produces a short alias (e.g., `https://bit.ly/3xK9mP`). When a user visits the short URL, they are instantly redirected to the original long URL. This seemingly simple product is one of the most common system design interview questions because it cleanly exercises: hashing and encoding, database selection, caching, high-read throughput, analytics without impacting redirect latency, and horizontal scaling.

### Real-World Scale Numbers

| Service | Daily Shortened URLs | Daily Redirects |
|---------|---------------------|-----------------|
| Bitly   | ~10-15 million/day   | ~600 million/day |
| TinyURL | ~5 million/day       | ~200 million/day |
| Our System (target) | 100 million/day | 1 billion/day |

---

## 1. Requirements Gathering

### Functional Requirements

| # | Requirement | Priority |
|---|-------------|----------|
| 1 | Given a long URL, generate a unique short URL | Must-have |
| 2 | Redirect short URL to original long URL | Must-have |
| 3 | Support custom aliases (user chooses their short code) | Should-have |
| 4 | URL expiry (optional TTL on shortened URLs) | Should-have |
| 5 | Analytics: click count, geo location, referrer, device type | Should-have |
| 6 | User accounts (to manage your URLs, see analytics) | Nice-to-have |
| 7 | Link preview / safety scan (detect malicious URLs) | Nice-to-have |
| 8 | QR code generation for short URL | Nice-to-have |
| 9 | Bulk URL shortening via API | Nice-to-have |
| 10 | Rate limiting per user / API key | Must-have |

### Non-Functional Requirements

| # | Requirement | Target |
|---|-------------|--------|
| 1 | **Write throughput** | 100 million URLs/day (~1,160 writes/sec peak ~5,000/sec) |
| 2 | **Read throughput** | 10:1 read:write ratio → 1 billion redirects/day (~11,600/sec peak ~50,000/sec) |
| 3 | **Redirect latency** | P99 < 10ms (user should not notice the redirect) |
| 4 | **Availability** | 99.99% uptime (< 52 minutes downtime/year) |
| 5 | **Durability** | Once created, a short URL never disappears unless TTL set |
| 6 | **Uniqueness** | Short codes must be globally unique |
| 7 | **Short code length** | 7 characters (base62 → 62^7 = 3.5 trillion unique codes) |
| 8 | **Consistency** | A newly created short URL should be immediately accessible for redirects |
| 9 | **Storage** | 5-year retention minimum |

### Out of Scope

- OAuth social login
- A/B testing (split traffic between multiple long URLs)
- Deep link support (mobile app deep linking)
- Advanced analytics dashboard UI (just API-level analytics)

---

## 2. Back-of-Envelope Estimation

### Write Estimation (URL Shortening)

```
Daily URL creation:      100 million / day
Seconds in a day:        86,400
Average write QPS:       100,000,000 / 86,400 ≈ 1,160 writes/sec
Peak write QPS (3x avg): ~3,500 writes/sec

(Most traffic happens during business hours;
 nighttime traffic is much lower, so peak is ~3x average)
```

### Read Estimation (URL Redirects)

```
Read:write ratio:        10:1
Daily redirects:         100M * 10 = 1 billion/day
Average read QPS:        1,000,000,000 / 86,400 ≈ 11,574 reads/sec
Peak read QPS (3x avg):  ~35,000 reads/sec

This is very read-heavy. Caching will be critical.
```

### Storage Estimation

```
Per URL record:
  short_code:   7 bytes
  long_url:     ~200 bytes (average URL length)
  user_id:      8 bytes
  created_at:   8 bytes (epoch ms)
  expires_at:   8 bytes (nullable)
  custom_alias: 1 byte (boolean flag)
  title:        ~100 bytes (optional, scraped from target page)
  ─────────────────────────────────────
  Total:        ~332 bytes ≈ 500 bytes (with overhead, indexes)

Daily storage:   100M * 500 bytes = 50 GB/day
Monthly:         50 GB * 30 = 1.5 TB/month
5-year storage:  50 GB * 365 * 5 = ~91 TB

Analytics storage (per click event):
  short_code:   7 bytes
  timestamp:    8 bytes
  ip_address:   16 bytes (IPv6)
  country:      2 bytes
  referrer:     ~100 bytes
  user_agent:   ~150 bytes
  ─────────────────────────────────────
  Total:        ~300 bytes per click

Daily analytics: 1B clicks * 300 bytes = 300 GB/day
5-year analytics: ~547 TB

Total 5-year storage: ~640 TB (with 2x replication: ~1.3 PB)
```

### Bandwidth Estimation

```
Inbound (write):
  Avg request size: 500 bytes
  1,160 writes/sec * 500 bytes = 580 KB/sec ≈ 5 MB/sec (trivial)

Outbound (redirect):
  Redirect response: ~300 bytes (HTTP 302 response with Location header)
  11,574 reads/sec * 300 bytes = 3.5 MB/sec (trivial)

Conclusion: This system is NOT bandwidth-bound. It's latency and storage bound.
```

---

## 3. High Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      URL SHORTENER ARCHITECTURE                              │
└─────────────────────────────────────────────────────────────────────────────┘

  Clients (Browser, API, Mobile)
         │
         ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │                    Load Balancer (L7)                           │
  │              (nginx / AWS ALB / GCP Load Balancer)             │
  └──────────────────────┬──────────────────────────────────────────┘
                         │
           ┌─────────────┴─────────────┐
           │                           │
           ▼                           ▼
  ┌────────────────┐         ┌────────────────────┐
  │  Write Service │         │   Read/Redirect     │
  │  (URL Create)  │         │   Service           │
  │                │         │   (URL Lookup)      │
  │  - Validate    │         │                     │
  │  - Encode      │         │  - Cache lookup     │
  │  - Store       │         │  - DB fallback      │
  │  - Return code │         │  - Return 301/302   │
  └───────┬────────┘         └────────┬────────────┘
          │                           │
          │                           │     ┌───────────────────┐
          │                           │     │   Cache Layer     │
          │                           │────▶│   (Redis Cluster) │
          │                           │     │                   │
          │                           │     │ shortCode → longURL│
          │                           │     │ TTL: 24 hours     │
          │                           │     └───────────────────┘
          │                           │
          ▼                           ▼
  ┌──────────────────────────────────────────────────────────────┐
  │                    Primary Database                          │
  │              (PostgreSQL / Cassandra / DynamoDB)             │
  │                                                              │
  │  Table: urls                                                 │
  │  ┌──────────────┬────────────────────────────────────────┐   │
  │  │ short_code   │ long_url, created_at, user_id, ttl ... │   │
  │  └──────────────┴────────────────────────────────────────┘   │
  └──────────────────────────────────────────────────────────────┘
          │
          ▼
  ┌─────────────────────────────────────────────────────────────┐
  │              Analytics Pipeline (Async)                      │
  │                                                             │
  │  Click Event ──▶ Kafka ──▶ Stream Processor ──▶ Analytics  │
  │                            (Flink/Spark)         Database   │
  │                                                  (ClickHouse│
  │                                                  /BigQuery) │
  └─────────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────────┐
  │              Counter Service (for base62 encoding)          │
  │                                                             │
  │  ID Generator ──▶ Zookeeper (distributed counter)          │
  │  OR Snowflake ID (Twitter's distributed ID generator)       │
  └─────────────────────────────────────────────────────────────┘
```

---

## 4. Deep Dive: Encoding Strategies

### 4.1 Option A: MD5 Hash Truncated

```
Algorithm:
1. Compute MD5(long_url) → 128-bit hex string
   "https://example.com/very-long-path"
   → "d41d8cd98f00b204e9800998ecf8427e"

2. Take first 7 characters: "d41d8cd"

3. Check uniqueness in DB — if collision, take next 7 chars
   (shift by 1: "41d8cd9", "1d8cd98", etc.)

Pros:
  + Deterministic: same URL always produces same hash
  + No need for distributed counter
  + Deduplication: same long URL → same short URL (users share link)

Cons:
  - Collision risk: with 100M URLs, birthday paradox means
    ~3% collision rate with 7-char hex (only 268 million combinations)
  - Character set limited: hex uses 0-9, a-f (16 chars), not Base62
  - Collision resolution adds DB reads → latency
  - Harder to support custom aliases with same flow

Collision probability analysis:
  7 hex chars = 16^7 = 268 million combinations
  With 100M URLs: birthday paradox probability ≈ 1 - e^(-n²/2N)
  n=100M, N=268M: ≈ 1 - e^(-5000) ≈ ~85% collision rate!
  
  This means MD5 truncation to 7 chars is NOT viable at this scale.
  You'd need at least 10-11 chars (hex) or switch to Base62.
```

### 4.2 Option B: Base62 Encoding (Recommended)

Base62 uses characters: `0-9, a-z, A-Z` (62 characters total).

```
Base62 alphabet: "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
Index:            0         9 10                          35 36                         61

Capacity calculation:
  7 characters, 62 options each = 62^7 = 3,521,614,606,208 ≈ 3.5 TRILLION unique codes
  At 100M URLs/day: 3.5T / 100M = 35,000 days ≈ 95 years of capacity

Algorithm:
  1. Generate a unique integer ID (e.g., auto-increment or Snowflake ID)
  2. Convert integer to Base62 string

Base62 Conversion Function:
  def to_base62(n):
      alphabet = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
      result = []
      while n > 0:
          result.append(alphabet[n % 62])
          n //= 62
      return ''.join(reversed(result)).zfill(7)

  Example:
    ID = 125          → Base62 = "1z"
    ID = 1,000,000    → Base62 = "4c92"
    ID = 57,731,386,986 → Base62 = "AAAAAAA"  (first 7-char code starting with A)
    ID = 3,521,614,606,207 → Base62 = "ZZZZZZZ"  (last possible 7-char code)

Pros:
  + URL-safe characters (no special chars that need encoding)
  + Extremely large space (3.5 trillion)
  + Short (7 chars looks nice)
  + Fast: O(7) computation

Cons:
  - Requires a globally unique counter/ID generator
  - IDs are sequential → easy to enumerate (security consideration)
  - Different submissions of same long URL get DIFFERENT short codes
    (can be worked around with a lookup table, but adds complexity)
```

### 4.3 Option C: Counter-Based (Snowflake ID)

```
Generate a globally unique integer ID using a distributed ID generator
(like Twitter's Snowflake), then Base62 encode it.

Snowflake ID Format (64-bit integer):
┌──────────────────┬──────────────┬───────────────┬────────────────┐
│ 41 bits          │ 10 bits      │  12 bits       │                │
│ Timestamp (ms)   │ Machine ID   │  Sequence      │                │
│ since epoch      │ (data center │  (per ms, per  │                │
│                  │  + worker)   │   machine)     │                │
└──────────────────┴──────────────┴───────────────┴────────────────┘

Capacity:
  12-bit sequence = 4096 IDs per millisecond per machine
  10-bit machine = 1024 machines
  Total: 4096 * 1024 = ~4 million IDs per millisecond globally

Pros:
  + No central counter (distributed, no SPOF)
  + IDs are time-ordered (useful for analytics)
  + Extremely high throughput
  + Each machine generates IDs independently

Cons:
  - Slightly longer short codes (Snowflake IDs are 64-bit, Base62 of 64-bit = up to 11 chars)
  - Machine clock sync required (NTP)
  - Still sequential (enumerable)

For our system: Use Snowflake-style IDs but take only the low 42 bits
(enough for 4.4 trillion values), giving us clean 7-char Base62 codes.
```

### 4.4 Comparison Table

| Strategy | Uniqueness | Collision | Dedup | Enumerable | Complexity |
|----------|------------|-----------|-------|------------|------------|
| MD5 truncated | Hash-based | High (at scale) | Yes | No | Low |
| Base62 + Counter | Counter-based | None | No | Yes | Medium |
| Base62 + Snowflake | Distributed | None | No | Yes (ordered) | Medium |
| Base62 + Random | Random | Tiny | No | No | Low |

**Recommendation**: Base62 with Snowflake ID generation. Snowflake gives us distributed, high-throughput unique IDs without a central counter bottleneck.

---

## 5. Deep Dive: Collision Handling

### When Can Collisions Occur?

```
Scenario 1 — Hash-based (MD5):
  URL A → MD5 → truncate → "abc1234"
  URL B → MD5 → truncate → "abc1234"  ← collision!

Resolution for hash-based:
  1. Check DB: is "abc1234" already taken?
  2. If yes, try "bc12345" (shift by 1 in MD5 hex string)
  3. Repeat until unique slot found
  4. Risk: long chain of collisions = high latency

  Better: append a salt and re-hash:
    MD5(url + "1") → truncate → try again
    MD5(url + "2") → truncate → try again

Scenario 2 — Counter-based:
  If using a single auto-increment counter:
  - Two machines racing to insert may get same ID (needs DB-level locking)
  
  Solution: Snowflake IDs — each machine has its own namespace (machine_id bits)
  Machine 1 generates: 1xxx, 2xxx, 3xxx (never collides with machine 2)
  Machine 2 generates: 4xxx, 5xxx, 6xxx

Scenario 3 — Custom Aliases:
  User requests custom code "shop" but "shop" already exists.
  Solution: Check existence first; return 409 Conflict if taken.
  User must choose a different alias.
```

---

## 6. Database Choice

### Option A: Relational Database (PostgreSQL / MySQL)

```sql
CREATE TABLE urls (
    short_code    CHAR(7)      PRIMARY KEY,
    long_url      TEXT         NOT NULL,
    user_id       BIGINT       REFERENCES users(id),
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    expires_at    TIMESTAMPTZ,
    is_custom     BOOLEAN      DEFAULT FALSE,
    title         VARCHAR(500),
    click_count   BIGINT       DEFAULT 0,    -- denormalized for fast reads
    is_active     BOOLEAN      DEFAULT TRUE
);

CREATE INDEX idx_urls_user_id ON urls(user_id);
CREATE INDEX idx_urls_long_url ON urls(MD5(long_url));  -- for dedup lookups
CREATE INDEX idx_urls_expires ON urls(expires_at) WHERE expires_at IS NOT NULL;
```

**Pros**: ACID transactions, easy querying, joins with user data, mature tooling.

**Cons**: Hard to scale writes beyond ~10,000 writes/sec without sharding; vertical scaling expensive.

**Verdict**: Good for < 10,000 writes/sec. Use with read replicas for our 11,600 reads/sec.

### Option B: Key-Value Store (DynamoDB / Redis / Cassandra)

```
DynamoDB Table: urls
  Partition Key: short_code (String)
  
  Attributes:
    long_url:    String
    user_id:     Number (optional)
    created_at:  Number (epoch ms)
    expires_at:  Number (epoch ms, for TTL)
    title:       String (optional)
    click_count: Number
    is_active:   Boolean

DynamoDB TTL: Set on expires_at — DynamoDB auto-deletes expired items.

GSI (Global Secondary Index) for user's URLs:
  Partition Key: user_id
  Sort Key: created_at
  → Lets you query "all URLs created by user X, sorted by date"
```

**Pros**: Horizontally scalable to millions of QPS, managed service, built-in TTL, consistent single-digit ms latency.

**Cons**: Limited querying (no rich SQL), eventual consistency by default (configure strongly consistent reads when needed), more expensive at high volume.

**Verdict**: Best choice for this use case at scale. Our primary access pattern is `shortCode → longURL` (perfect for a KV store).

### Final Database Decision

```
Primary storage: DynamoDB (or Cassandra for self-hosted)
  - Optimized for our primary access pattern: shortCode → longURL
  - Horizontally scalable
  - Built-in TTL support

User data: PostgreSQL
  - User accounts, billing, API keys
  - Rich querying needed, relational data

Analytics: ClickHouse or BigQuery
  - Columnar storage optimized for aggregations
  - "Count clicks by country for URL X last 7 days" type queries
  - Write once, read many (WORM analytics pattern)

Cache: Redis Cluster
  - Fronts DynamoDB for redirect reads
  - Target: 80% cache hit rate (most traffic is to top 20% of URLs)
```

---

## 7. Caching Strategy

### The 80/20 Rule for URL Shorteners

```
Observation: 80% of all redirects go to 20% of URLs.
(Pareto principle applies strongly to viral/popular links)

Cache capacity planning:
  Daily active URLs: assume 10M URLs get clicks on any given day
  Top 20%: 2M URLs
  Per URL size in cache: 7 (key) + 200 (value) = ~210 bytes
  Cache size for top 20%: 2M * 210 bytes = ~420 MB

  This fits comfortably in a single Redis instance!
  A $100/month Redis instance (4GB RAM) can hold:
  4GB / 210 bytes = ~19 million URLs in memory

  → Cache the entire active URL space in memory.
```

### Cache Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      CACHING STRATEGY                           │
│                                                                 │
│  Redirect Request arrives for shortCode "abc1234"               │
│              │                                                  │
│              ▼                                                  │
│  ┌───────────────────────┐                                      │
│  │  L1: In-process Cache  │  (per server, ~100MB, LRU)         │
│  │  Hit rate: ~60%        │  Access time: < 1ms                 │
│  └──────────┬────────────┘                                      │
│             │ MISS                                              │
│             ▼                                                   │
│  ┌───────────────────────┐                                      │
│  │  L2: Redis Cluster    │  (shared, ~4GB, LRU)                │
│  │  Hit rate: ~95%       │  Access time: 1-2ms                  │
│  └──────────┬────────────┘                                      │
│             │ MISS                                              │
│             ▼                                                   │
│  ┌───────────────────────┐                                      │
│  │  DynamoDB (Primary)   │  Access time: 5-10ms                │
│  │  Hit rate: 100%       │                                      │
│  └───────────────────────┘                                      │
│             │                                                   │
│             ▼ (populate L2 and L1 on miss)                      │
│                                                                 │
│  Expected P50 latency: < 1ms (L1 hit)                          │
│  Expected P95 latency: < 2ms (L2 hit)                          │
│  Expected P99 latency: < 10ms (DB hit)                         │
└─────────────────────────────────────────────────────────────────┘

Cache Eviction Policy: LRU (Least Recently Used)
Cache TTL: 24 hours (links don't change once created)
Cache invalidation: if URL deleted/deactivated, explicit delete from Redis
```

### Cache Warming

```
Problem: Cold start after deployment or Redis failure.
Solution: Warm the cache proactively.

Option 1 — Lazy warming (default):
  Cache miss → DB query → populate cache → next request is a hit
  Works fine; short warming period with slightly higher DB load

Option 2 — Proactive warming:
  On startup: load top-1M most-accessed URLs from DB into Redis
  Reduces cold-start DB load spike
  Implementation: background job queries analytics DB for top URLs by click count
```

---

## 8. 301 vs 302 Redirect

This is a frequently overlooked but critical design decision.

### HTTP Redirect Types

```
301 Permanent Redirect:
  HTTP/1.1 301 Moved Permanently
  Location: https://original-long-url.com/page

  Browser behavior: CACHE the redirect. Future visits to short URL
  go DIRECTLY to long URL — browser never contacts our server again!

  ✅ Pros:
    - Less load on our redirect servers (browser handles subsequent requests)
    - Faster for repeat visitors (no network round trip)
    - SEO: PageRank passes through 301 (good for link builders)

  ❌ Cons:
    - We CANNOT track clicks (browser bypasses our server on repeat visits!)
    - We cannot update the destination (browser cached the old destination)
    - We lose all analytics data for returning visitors

302 Temporary Redirect:
  HTTP/1.1 302 Found
  Location: https://original-long-url.com/page

  Browser behavior: DO NOT cache. Every visit to short URL goes through
  our servers.

  ✅ Pros:
    - We can track every single click (analytics!)
    - We can update/change the destination URL
    - We can implement A/B testing, geo-targeting
    - We can detect abuse (rate limiting on short code)

  ❌ Cons:
    - Our servers handle every redirect (more load)
    - Slightly higher latency (extra network hop)
    - SEO: 302 does NOT pass PageRank (bad for link builders)
```

### Decision Matrix

```
Use Case                          | Recommended Redirect
──────────────────────────────────┼──────────────────────
Marketing analytics needed        | 302
Click tracking required           | 302
URL destination might change      | 302
Maximum performance, no analytics | 301
SEO/link building use case        | 301
Default for general URL shortener | 302

Our recommendation: 302 by default.
Option: Let users choose (add ?redirect=permanent flag).
Bitly uses 301 for custom domains and 302 by default.
```

---

## 9. Custom Aliases

```
User wants: https://bit.ly/mycoolbrand instead of https://bit.ly/3xK9mP

Implementation:
  1. User provides desired alias "mycoolbrand" in the creation request
  2. System validates:
     a. Length: 3-50 characters
     b. Character set: [a-zA-Z0-9_-] (no spaces, no special chars)
     c. Not a reserved word: ["api", "admin", "login", "help", "about", ...]
     d. Not already taken: query DB for existence
  3. If valid and available: store with short_code = "mycoolbrand"
  4. If taken: return 409 Conflict with message "This alias is already in use"

Reserved words list (must block):
  ["api", "v1", "v2", "admin", "login", "logout", "signup", "register",
   "help", "about", "terms", "privacy", "contact", "status", "docs",
   "blog", "support", "www", "mail", "smtp", "ftp", "static", "assets",
   "images", "css", "js", "fonts", "favicon", "robots", "sitemap"]

Custom alias storage:
  - Same table as regular URLs, just different short_code format
  - No structural difference in DB (custom aliases stored like any other code)
  - Flag is_custom=true for analytics/billing purposes

Pricing consideration:
  - Free tier: system-generated codes only
  - Paid tier: custom aliases (Bitly charges for this)
```

---

## 10. URL Expiry

```
Expiry Implementation Options:

Option 1 — Active Expiry (Periodic Cleanup Job):
  - Store expires_at timestamp in DB
  - Run a background job every hour: DELETE FROM urls WHERE expires_at < NOW()
  - Check expiry on every redirect: if url.expires_at < now → 404

  Pros: Simple, explicit
  Cons: Time between cleanup runs = window where expired URLs still "work"

Option 2 — Passive Expiry (Check at Read Time):
  - On redirect request: read record, check if expires_at < now
  - If expired: return 410 Gone (URL expired, not 404 Not Found)
  - Don't delete immediately (useful for analytics on expired URLs)

  Pros: Expired URLs correctly handled even before cleanup job runs
  Cons: Slightly more logic at read time

Option 3 — DynamoDB Native TTL:
  - Set TTL attribute on each item = expires_at epoch seconds
  - DynamoDB auto-deletes expired items (within 48 hours of expiry)
  - Check at read time for precise expiry (TTL deletion is not instant)

  Pros: Zero infrastructure for cleanup
  Cons: DynamoDB TTL is "eventually deleted" (not instant); need read-time check

Recommended approach: Combination of Option 2 + Option 3:
  - Check expiry at read time (instant, correct behavior)
  - DynamoDB TTL handles eventual deletion (saves storage)
  - Return 410 Gone for expired URLs (better UX than 404)

HTTP response for expired URL:
  HTTP/1.1 410 Gone
  Content-Type: application/json
  {"error": "short_url_expired", "message": "This link has expired.", "expired_at": "2025-01-01T00:00:00Z"}
```

---

## 11. Analytics Without Slowing Redirects

### The Core Challenge

```
Requirement: Track every click with metadata (country, referrer, device, timestamp)
Problem: Writing analytics data synchronously on every redirect adds latency

Option A — Synchronous analytics (BAD):
  Request → Lookup URL → Write analytics → Return redirect
  Latency: 5ms (lookup) + 10ms (analytics write) = 15ms → Too slow!

Option B — Async analytics with Kafka (GOOD):
  Request → Lookup URL → Return redirect (< 2ms)
                │
                └── Publish to Kafka (fire-and-forget, < 0.5ms)
                              │
                              ▼
                    Kafka Consumer → Analytics DB (eventually)

Latency: 5ms (lookup) + 0.5ms (Kafka publish) = 5.5ms → Fast!
```

### Full Analytics Pipeline

```
┌────────────────────────────────────────────────────────────────────┐
│                    ANALYTICS PIPELINE                              │
│                                                                    │
│  Redirect Server                                                   │
│  1. Look up short_code → long_url (from cache)     [< 1ms]        │
│  2. Return 302 redirect response to user           [< 1ms]        │
│  3. Publish click event to Kafka (async)           [< 1ms]        │
│                         │                                          │
│                         ▼                                          │
│  Kafka Topic: "url-clicks"                                         │
│  {                                                                 │
│    "short_code": "abc1234",                                        │
│    "timestamp": 1718784000000,                                     │
│    "ip": "203.0.113.45",                                           │
│    "user_agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 17_0...)",   │
│    "referrer": "https://twitter.com",                              │
│    "accept_language": "en-US,en;q=0.9"                            │
│  }                                                                 │
│                         │                                          │
│                         ▼                                          │
│  Flink Stream Processor (enrichment):                              │
│  - IP → Country/City (using MaxMind GeoIP database)               │
│  - User-Agent → Device type, OS, browser                          │
│  - Referrer → normalized referrer domain                           │
│  - Short code → user_id (for ownership grouping)                  │
│                         │                                          │
│                         ▼                                          │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │   ClickHouse (columnar analytics store)                     │  │
│  │                                                              │  │
│  │   Table: click_events (partitioned by day)                  │  │
│  │   ┌──────────────────────────────────────────────────────┐  │  │
│  │   │ short_code | timestamp | country | device | referrer │  │  │
│  │   │ abc1234   | 1718784.. | US      | mobile | twitter  │  │  │
│  │   └──────────────────────────────────────────────────────┘  │  │
│  │                                                              │  │
│  │   Pre-aggregated tables (for fast dashboard queries):       │  │
│  │   - clicks_by_day:     short_code, date, click_count       │  │
│  │   - clicks_by_country: short_code, date, country, count    │  │
│  │   - clicks_by_referrer: short_code, date, referrer, count  │  │
│  └──────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘

API query example:
GET /api/v1/links/abc1234/analytics?from=2025-01-01&to=2025-06-19&group_by=country

Response:
{
  "short_code": "abc1234",
  "total_clicks": 142857,
  "by_country": [
    {"country": "US", "clicks": 58000, "percent": 40.6},
    {"country": "IN", "clicks": 28571, "percent": 20.0},
    {"country": "GB", "clicks": 14285, "percent": 10.0},
    ...
  ],
  "by_device": [
    {"device": "mobile", "clicks": 85714, "percent": 60.0},
    {"device": "desktop", "clicks": 51428, "percent": 36.0},
    {"device": "tablet", "clicks": 5714, "percent": 4.0}
  ]
}
```

### Click Counter: Increment Strategy

```
Challenge: 11,600 redirects/sec means 11,600 counter increment operations/sec.
A single DB row's click_count cannot sustain this write rate without lock contention.

Solutions:

Option 1 — Write to DB directly (simple, doesn't scale):
  UPDATE urls SET click_count = click_count + 1 WHERE short_code = 'abc1234'
  Problem: ~11,600 writes/sec on potentially hot rows = lock contention

Option 2 — Redis INCR (fast, then batch flush to DB):
  INCR url_clicks:abc1234   (Redis atomic increment, < 1ms)
  Background job: every 60 seconds, flush Redis counters to DB
  
  Pros: Redis INCR is O(1) and extremely fast (millions/sec)
  Cons: Slight inconsistency window (up to 60 seconds delay)
  
Option 3 — Derive from analytics stream:
  Don't maintain click_count in the URLs table at all.
  Query ClickHouse for exact counts when requested.
  Pros: Single source of truth
  Cons: Analytics API response slower than direct count lookup
  
Recommendation: Redis INCR with periodic flush to URLs table (Option 2).
  - Redirect path: Redis INCR (non-blocking, extremely fast)
  - Analytics API: serve from ClickHouse (exact, delayed by stream processing)
  - URLs table click_count: Redis flush every 5 minutes (for rough display)
```

---

## 12. Rate Limiting

```
Why Rate Limiting:
  Without it, a single user could flood the system with 1M URL creation
  requests, exhausting the short code space and crashing the service.

Rate Limit Tiers:
┌────────────────────────────────────────────────────────────────┐
│  Anonymous (no API key):                                       │
│    - 10 URL creations per IP per hour                          │
│    - 100 redirects per IP per minute (anti-scraping)           │
│                                                                │
│  Free registered user:                                         │
│    - 100 URL creations per day                                 │
│    - Unlimited redirects                                        │
│    - No custom aliases                                          │
│                                                                │
│  Paid user (API key):                                          │
│    - 100,000 URL creations per day                             │
│    - Custom aliases                                             │
│    - Analytics API access                                       │
│    - Bulk creation endpoint                                     │
│                                                                │
│  Enterprise:                                                   │
│    - Unlimited creation                                         │
│    - Custom domain (yourcompany.com/xyz → long URL)            │
│    - Dedicated SLA                                             │
└────────────────────────────────────────────────────────────────┘

Implementation: Token Bucket algorithm in Redis
  Key: rate_limit:{user_id}
  Value: remaining token count
  Expiry: window size (e.g., 1 hour)

  On each request:
    tokens = redis.get(f"rate_limit:{user_id}")
    if tokens <= 0:
      return 429 Too Many Requests
    redis.decr(f"rate_limit:{user_id}")
    # process request

  On window reset (background):
    redis.set(f"rate_limit:{user_id}", max_tokens, ex=3600)
```

---

## 13. Full Data Model

### URLs Table (Primary Store)

```sql
-- PostgreSQL schema (or equivalent DynamoDB structure)
CREATE TABLE urls (
    short_code    VARCHAR(50)    PRIMARY KEY,       -- 7-char generated OR custom alias
    long_url      TEXT           NOT NULL,          -- original URL (up to 2048 chars)
    user_id       BIGINT         REFERENCES users(id) ON DELETE SET NULL,
    created_at    TIMESTAMPTZ    NOT NULL DEFAULT NOW(),
    expires_at    TIMESTAMPTZ,                      -- NULL = never expires
    is_custom     BOOLEAN        NOT NULL DEFAULT FALSE,
    is_active     BOOLEAN        NOT NULL DEFAULT TRUE,  -- soft delete
    title         VARCHAR(500),                     -- scraped from <title> tag
    click_count   BIGINT         NOT NULL DEFAULT 0,    -- approximation (Redis-synced)
    
    -- Metadata
    ip_created    INET,                             -- creator's IP
    password_hash VARCHAR(255),                     -- optional password protection
    
    -- Constraints
    CONSTRAINT valid_short_code CHECK (short_code ~ '^[a-zA-Z0-9_-]+$'),
    CONSTRAINT valid_long_url CHECK (long_url ~ '^https?://')
);

-- Indexes
CREATE INDEX idx_urls_user_id_created ON urls(user_id, created_at DESC);
CREATE INDEX idx_urls_long_url_hash ON urls(MD5(long_url));  -- dedup lookup
CREATE INDEX idx_urls_expires ON urls(expires_at) WHERE expires_at IS NOT NULL;
CREATE INDEX idx_urls_created_at ON urls(created_at);       -- for admin queries
```

### Users Table

```sql
CREATE TABLE users (
    id            BIGSERIAL      PRIMARY KEY,
    email         VARCHAR(255)   UNIQUE NOT NULL,
    password_hash VARCHAR(255)   NOT NULL,
    plan          VARCHAR(20)    NOT NULL DEFAULT 'free',  -- free, pro, enterprise
    api_key       VARCHAR(64)    UNIQUE,                   -- for API access
    created_at    TIMESTAMPTZ    NOT NULL DEFAULT NOW(),
    last_login    TIMESTAMPTZ,
    is_active     BOOLEAN        NOT NULL DEFAULT TRUE
);
```

### Click Events Table (ClickHouse — Columnar)

```sql
-- ClickHouse DDL
CREATE TABLE click_events (
    short_code      String,
    user_id         Nullable(UInt64),
    timestamp       DateTime64(3),              -- millisecond precision
    ip_address      IPv6,
    country_code    FixedString(2),             -- ISO 3166-1 alpha-2
    country_name    String,
    city            String,
    device_type     LowCardinality(String),     -- mobile, desktop, tablet, bot
    os              LowCardinality(String),      -- iOS, Android, Windows, macOS
    browser         LowCardinality(String),      -- Chrome, Safari, Firefox
    referrer_domain String,
    referrer_full   String
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (short_code, timestamp)
TTL timestamp + INTERVAL 2 YEAR DELETE;

-- Pre-aggregated materialized view for fast analytics
CREATE MATERIALIZED VIEW clicks_by_day_country
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (short_code, date, country_code) AS
SELECT
    short_code,
    toDate(timestamp) as date,
    country_code,
    count() as click_count
FROM click_events
GROUP BY short_code, date, country_code;
```

---

## 14. API Design

### 14.1 POST /api/v1/shorten — Create Short URL

```
Request:
POST /api/v1/shorten
Authorization: Bearer {api_key}    (optional for anonymous)
Content-Type: application/json

{
  "long_url":     "https://www.example.com/very/long/path/to/article?utm_source=newsletter",
  "custom_alias": "my-article",          // optional, paid users only
  "expires_at":   "2025-12-31T23:59:59Z", // optional
  "title":        "My Article Title",    // optional, else scraped from URL
  "password":     "secret123"            // optional, password-protect link
}

Validation:
  - long_url: required, must be valid HTTP/HTTPS URL, max 2048 chars
  - custom_alias: optional, 3-50 chars, [a-zA-Z0-9_-], not reserved
  - expires_at: optional, must be future datetime
  - password: optional, 4-64 chars

Success Response (201 Created):
{
  "short_url":    "https://short.ly/my-article",
  "short_code":   "my-article",
  "long_url":     "https://www.example.com/very/long/path...",
  "created_at":   "2025-06-19T10:00:00Z",
  "expires_at":   "2025-12-31T23:59:59Z",
  "qr_code_url":  "https://short.ly/qr/my-article",
  "analytics_url": "https://short.ly/api/v1/links/my-article/analytics"
}

Error Responses:
  400 Bad Request:
    {"error": "invalid_url", "message": "The provided URL is not valid."}
  
  409 Conflict:
    {"error": "alias_taken", "message": "The alias 'my-article' is already in use."}
  
  422 Unprocessable:
    {"error": "reserved_alias", "message": "'admin' is a reserved alias."}
  
  429 Too Many Requests:
    {"error": "rate_limit_exceeded", "retry_after": 3600}
```

### 14.2 GET /{shortCode} — Redirect

```
Request:
GET /my-article
Host: short.ly
Referer: https://twitter.com

Success Response (302 Found):
  HTTP/1.1 302 Found
  Location: https://www.example.com/very/long/path/to/article?utm_source=newsletter
  X-Short-URL-Code: my-article
  Cache-Control: no-store, no-cache   (prevent browser caching for analytics)

Error Responses:
  404 Not Found:
    Short code doesn't exist.
    HTTP/1.1 404 Not Found
    Content-Type: application/json
    {"error": "not_found", "message": "This short link does not exist."}
  
  410 Gone:
    Short code existed but has expired.
    HTTP/1.1 410 Gone
    {"error": "link_expired", "message": "This link has expired.", "expired_at": "..."}
  
  403 Forbidden:
    Password-protected link — redirect to password entry page.
    HTTP/1.1 302 Found
    Location: https://short.ly/enter-password?code=my-article

  451 Unavailable For Legal Reasons:
    Link removed due to DMCA/abuse.
```

### 14.3 GET /api/v1/links/{shortCode}/analytics — Analytics

```
Request:
GET /api/v1/links/my-article/analytics
  ?from=2025-06-01
  &to=2025-06-19
  &group_by=day,country,device,referrer
Authorization: Bearer {api_key}

Response:
{
  "short_code":    "my-article",
  "long_url":      "https://www.example.com/...",
  "period": {
    "from": "2025-06-01",
    "to":   "2025-06-19"
  },
  "summary": {
    "total_clicks":   142857,
    "unique_visitors": 98521
  },
  "by_day": [
    {"date": "2025-06-01", "clicks": 8500},
    {"date": "2025-06-02", "clicks": 9200},
    ...
  ],
  "by_country": [
    {"country": "US", "country_name": "United States", "clicks": 58000},
    {"country": "IN", "country_name": "India", "clicks": 28571},
    ...
  ],
  "by_device": [
    {"device": "mobile", "clicks": 85714, "percent": 60.0},
    {"device": "desktop", "clicks": 51428, "percent": 36.0},
    {"device": "tablet", "clicks": 5714, "percent": 4.0}
  ],
  "by_referrer": [
    {"referrer": "twitter.com", "clicks": 42857},
    {"referrer": "direct", "clicks": 35714},
    {"referrer": "linkedin.com", "clicks": 28571},
    ...
  ]
}
```

### 14.4 DELETE /api/v1/links/{shortCode}

```
Request:
DELETE /api/v1/links/my-article
Authorization: Bearer {api_key}

Action: Soft delete (set is_active = false)
  - Don't actually delete the record (preserve analytics, audit trail)
  - Redirects to this code return 404 immediately after deletion

Success Response:
  HTTP/1.1 204 No Content

Error:
  403 Forbidden: You don't own this short URL
  404 Not Found: Short code doesn't exist
```

---

## 15. Scale Deep Dive

### Current System at Baseline

```
Write: 1,160/sec (URL creation)
Read:  11,600/sec (redirects)
Storage: 50 GB/day new URLs + 300 GB/day analytics

Single-region deployment:
  2 Write Service nodes (1,160/sec trivial for 2 nodes)
  4 Read Service nodes (11,600/sec, ~2,900 per node, Redis does heavy lifting)
  1 PostgreSQL primary + 2 read replicas (or DynamoDB on-demand)
  1 Redis cluster (3 nodes, 4GB each)
  1 Kafka cluster (3 brokers)
  1 ClickHouse cluster (3 nodes)
```

### Scaling to 10x (10M URLs/day, 100M redirects/day)

```
Read QPS: 116,000 redirects/sec
Write QPS: 11,600 URL creations/sec

Changes:
1. Scale Read Service: 20-40 nodes (each handles ~3,000-6,000/sec)
2. Scale Redis: Increase cluster to 6 nodes, shard by first char of short_code
3. Scale Write Service: 10-20 nodes
4. Database: DynamoDB (auto-scales), OR PostgreSQL with horizontal sharding
5. CDN caching: For popular URLs, serve redirects from CDN edge (zero latency)
   - CDN is perfect: it's just static key → value redirects
   - CloudFront or Fastly can cache 302 responses with Cache-Control headers
   - "If CDN has it, serve directly. Otherwise, hit redirect servers."
   
CDN caching for redirects:
  Cache-Control: public, max-age=3600   (for URLs that won't change)
  CDN returns 302 without hitting our origin servers at all
  With 80% CDN hit rate: 116,000 * 0.2 = 23,200 requests to origin
  (10x load, but CDN absorbs 80% → effective 2x load on origin servers)
```

### Scaling to 100x (1B URLs/day, 10B redirects/day)

```
Read QPS: 1.16 million redirects/sec
This is genuinely difficult. Approaches:

1. Global CDN: With high CDN hit rate (~90%), origin only handles 116,000/sec
2. Multi-region active-active deployment:
   - US-East, US-West, EU-West, Asia-Pacific
   - Each region serves its local traffic
   - URLs replicated across regions (DynamoDB Global Tables, or Cassandra multi-DC)
   - Read-local: redirect servers read from local DB replica
   - Write-local: URL creation goes to local primary, async replicated globally
   
3. Sharded Redis:
   - 50+ Redis cluster nodes
   - Shard key: first 2 chars of short_code → 62*62 = 3,844 shard spaces → 50 nodes
   
4. Database at 100x:
   - 1B new URLs/day = ~500 GB/day new writes to URL table
   - DynamoDB Global Tables can handle this with proper capacity units
   - OR Cassandra cluster with 100+ nodes, tokened ring, RF=3

Analytics at 100x:
   - 10B clicks/day × 300 bytes = 3 TB/day clickstream to Kafka
   - Kafka: 50+ partitions, 10+ brokers
   - Flink: 50+ task managers for parallel stream processing
   - ClickHouse: 20+ nodes with sharding on short_code
```

### Multi-Region Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    GLOBAL MULTI-REGION SETUP                        │
│                                                                     │
│  ┌───────────────┐    ┌───────────────┐    ┌───────────────────┐   │
│  │   US-EAST     │    │   EU-WEST     │    │   ASIA-PACIFIC    │   │
│  │   (Virginia)  │    │   (Ireland)   │    │   (Singapore)     │   │
│  │               │    │               │    │                   │   │
│  │  CDN PoP      │    │  CDN PoP      │    │  CDN PoP          │   │
│  │     │         │    │     │         │    │     │             │   │
│  │  App Servers  │    │  App Servers  │    │  App Servers      │   │
│  │     │         │    │     │         │    │     │             │   │
│  │  Redis        │    │  Redis        │    │  Redis            │   │
│  │     │         │    │     │         │    │     │             │   │
│  │  DynamoDB     │◄──▶│  DynamoDB     │◄──▶│  DynamoDB         │   │
│  │  (local)      │    │  (local)      │    │  (local)          │   │
│  └───────────────┘    └───────────────┘    └───────────────────┘   │
│         ▲                     ▲                     ▲               │
│         └─────────────────────┴─────────────────────┘               │
│                    DynamoDB Global Tables                            │
│              (multi-master replication, eventual consistency)        │
│                                                                     │
│  DNS-based routing: Route53 latency-based routing                   │
│  User in Tokyo → nearest healthy region (Asia-Pacific)              │
│  Asia-Pacific region down → Route53 fails over to US-East           │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 16. Real-World Architecture: How Bitly Actually Does It

### Bitly's Known Architecture (From Public Talks)

1. **Infrastructure**: AWS-based, uses Go for their backend (switched from Python for performance)
2. **Database**: Cassandra for URL storage (distributed, horizontally scalable KV)
3. **Cache**: Redis for hot URL caching
4. **Analytics**: Custom analytics pipeline using Kafka → Spark → Hadoop
5. **ID generation**: Custom counter service (MySQL-based distributed counter, similar to what Instagram/Twitter use)
6. **Redirect latency**: Claims < 10ms average redirect latency
7. **Scale**: ~600M redirects/day, ~15M new short URLs/day (2023 numbers)

### TinyURL's Approach

TinyURL (the original, founded 2002) is simpler:
- Single sequential auto-increment ID → Base36 encoding (lowercase hex)
- MySQL backend with aggressive caching
- Much simpler than Bitly (no analytics tier)
- Proves that simple approaches work at moderate scale

---

## 17. Trade-offs

### Trade-off 1: Base62 Sequential vs. Random Short Codes

```
Sequential (Counter-based):
  abc1234, abc1235, abc1236 ...
  
  Pros:
    + Guaranteed uniqueness without DB checks
    + Predictable capacity (know exactly how many left)
    + Simple implementation
  
  Cons:
    - Enumerable: competitor/scraper can iterate through all your URLs
    - Security: malicious user can discover internal URLs by incrementing
    - Aesthetically predictable (not "random-looking")

Random (UUID or random Base62):
  3xK9mP, 7qRtY2, m1Nz4W ...
  
  Pros:
    + Not enumerable (security benefit)
    + Each URL looks unique and unrelated
    + No central counter needed
  
  Cons:
    - Collision possible (need DB check on creation; add retry logic)
    - At 3.5 trillion space and 100M URLs: collision probability is tiny but non-zero
    - Slightly more complex (collision retry loop)

Verdict: For a product like Bitly where URL enumeration is a real concern,
random codes are preferred. For an internal tool, sequential is fine.
```

### Trade-off 2: SQL vs. NoSQL for URL Storage

```
SQL (PostgreSQL):
  + Rich queries: "all URLs created by user X that expire this month"
  + ACID transactions (safely handle concurrent custom alias claims)
  + Familiar tooling, mature ecosystem
  + Joins with user/billing data
  
  - Harder to scale writes beyond ~50,000/sec without sharding
  - Sharding adds complexity (which shard has this short_code?)
  - Vertical scaling is expensive

NoSQL (DynamoDB / Cassandra):
  + Horizontal scale: distribute writes across many nodes trivially
  + DynamoDB scales to millions of writes/sec with on-demand pricing
  + Simple access pattern (shortCode → record) suits NoSQL well
  + Managed service (DynamoDB) reduces ops overhead
  
  - Limited querying (no JOINs, no complex filters without secondary indexes)
  - Eventual consistency requires careful read handling
  - DynamoDB: cost can spike with high write volume
  - Less familiar to many engineers

Verdict: For our access pattern (99% of reads are shortCode → longURL lookups),
NoSQL (DynamoDB) is superior. Use PostgreSQL for user/account data only.
```

### Trade-off 3: Caching TTL — Short vs. Long

```
Short TTL (5 minutes):
  + Index changes (URL deactivated) reflected quickly
  + Less stale data served
  - More cache misses → more DB hits → higher latency for some requests
  - Redis memory usage is lower (expired entries evicted sooner)

Long TTL (24 hours):
  + Very high cache hit rate → low latency, low DB load
  + URL data is mostly immutable (once created, destination rarely changes)
  - If URL is deactivated, users may still be redirected for up to 24 hours
    (unless you implement explicit cache invalidation on delete)
  
Recommendation: 24-hour TTL with explicit invalidation on delete/deactivate.
When admin deactivates a URL: DEL url_cache:{short_code} in Redis.
This gives 24-hour TTL's performance benefits while maintaining correctness.
```

### Trade-off 4: Analytics Accuracy vs. Speed

```
Real-time exact counts (direct DB writes):
  + User sees exact click count immediately
  - 11,600 writes/sec to analytics DB is expensive
  - Slows down redirect path if synchronous

Async pipeline with ~1-minute delay:
  + Zero impact on redirect latency (fire-and-forget Kafka publish)
  + Analytics DB can batch writes efficiently (thousands per second)
  - Click counts shown in dashboard are ~1-5 minutes delayed
  
For most use cases, 1-minute delay in analytics is completely acceptable.
User doesn't need to see "142,856 clicks" vs "142,857 clicks" in real time.
They want to see trends, not exact live counts.

Recommendation: Async pipeline. Redirect latency is sacred; analytics can wait.
```

---

## 18. Agent Discussion: Junior vs. Senior Engineer

**Q1: Why do we need a URL shortener at all? Can't people just share long URLs?**

Senior: Long URLs are impractical for several reasons. First, character limits: Twitter's original 140-character limit made long URLs unusable without shortening. Even now, a URL taking 200 characters leaves little room for actual content. Second, print and offline media: a URL like "https://example.com/products/widgets?category=blue&size=large&ref=ad_campaign_123" is impossible to type from a billboard or business card, but "short.ly/sale" is trivial. Third, aesthetics and trust: short URLs look cleaner in emails and SMS. Fourth, tracking: without a URL shortener, you can't easily track how many people clicked a link you shared, or where they came from. The shortener also lets you update the destination URL after sharing (with 302 redirects). These are real business needs, not engineering solutions looking for problems.

**Q2: Why not just use a UUID as the short code?**

Senior: A UUID is 36 characters (e.g., `550e8400-e29b-41d4-a716-446655440000`) — that's not "short" at all. The whole point of URL shortening is brevity. UUID v4 (random) also uses hex + dashes, not a URL-optimized character set. If you stripped hyphens and took only 7 chars, you'd have a 7-char hex code with 16^7 = 268 million combinations — not enough at scale, as we calculated. Base62 with 7 chars gives us 3.5 trillion combinations. UUIDs are excellent for internal identifiers (database primary keys), but the short code that users see should be as short as possible and use a maximally dense character set like Base62.

**Q3: What happens if the same long URL is submitted twice?**

Senior: It depends on your product decision. Option A (deduplication): hash the long URL, look it up in a lookup table, if found return the existing short code. Same long URL always gets same short code. Bitly does this for logged-in users — if you shorten the same URL twice, you get the same short URL. Pros: saves storage space, users sharing same article get unified analytics. Cons: requires an extra DB lookup on every write (indexed by URL hash). Option B (no dedup): always create a new short code for each submission, even if URL was shortened before. Simpler, but two people shortening the same article get different short codes and separate analytics. For an API-driven shortener, Option B is often fine — the API caller is responsible for caching their own short codes. Option A is better for user-facing products where dedup creates a better UX.

**Q4: How would you handle a malicious URL being shortened?**

Senior: This is an abuse prevention challenge. First, check URLs against a blocklist before creating them: Google Safe Browsing API, PhishTank API, and internal blocklists flag known phishing, malware, and CSAM URLs. This check happens synchronously at URL creation time — reject with 422 if the URL is flagged. Second, periodic re-scanning: safe URLs can become malicious after the fact (a site gets compromised). Background jobs re-scan existing URLs against Safe Browsing API and deactivate them if flagged. Third, abuse reports: let users report malicious short URLs through a report button. Human review queue for borderline cases. Fourth, rate limiting on creation to slow down bulk malicious URL creation campaigns. Fifth, honeypot URLs: inject fake "interesting" URLs that only automated crawlers would click; if a short code gets thousands of clicks within seconds of creation, it's likely being spammed. Automatically flag for review.

**Q5: What is the birthday paradox and why does it matter for short code generation?**

Senior: The birthday paradox is the counterintuitive probability result that in a room of just 23 people, there's a 50% chance two share a birthday. It applies to hash collisions: the probability of at least one collision among N generated codes from a space of size S is approximately 1 - e^(-N²/(2S)). For our case: if we use MD5 truncated to 7 hex chars (S = 16^7 = 268M) and create N = 100M URLs, the collision probability is 1 - e^(-100M²/(2×268M)) ≈ 1 - e^(-18,657) ≈ 100%. That's why I calculated earlier that MD5 truncation to 7 hex chars is completely non-viable at 100M URLs. You'd need either a much larger space (Base62 with 62^7 = 3.5T gives very low collision probability) or guaranteed uniqueness via counter-based generation. The birthday paradox is why naive hash-based approaches fail much sooner than people intuitively expect.

**Q6: Why use Redis for caching instead of an in-process cache (like a Python dict)?**

Senior: An in-process cache lives inside a single service process. If you have 10 redirect service nodes, each has its own independent cache. A URL looked up on Node 1 gets cached in Node 1 but not Nodes 2-9. If the next request for the same URL hits Node 2 (due to load balancing), it's a cache miss. Each node's cache is also limited to that node's RAM. Redis is an external shared cache: all 10 nodes share the same Redis cluster. A cache population on Node 1 means all other nodes benefit immediately. Redis also survives service restarts (your cached data doesn't evaporate when you deploy new code). The tradeoff is a network hop to Redis (1-2ms) vs in-process (microseconds), but the consistency and shared benefits far outweigh this. In practice, many systems use both: a tiny in-process L1 cache (last 1000 lookups) to avoid Redis for the very hottest URLs, backed by Redis as L2.

**Q7: How do you prevent two users from simultaneously claiming the same custom alias?**

Senior: This is a classic "check-then-act" race condition. If two users simultaneously submit "shop" as a custom alias, both might read "shop doesn't exist" and then both try to insert, causing a conflict. The solution depends on your database. With PostgreSQL: use a unique constraint on short_code column. Both inserts race, one wins (gets the row), one fails with a unique constraint violation (catches the exception, returns 409 Conflict to the user). With DynamoDB: use a conditional write — PutItem with ConditionExpression "attribute_not_exists(short_code)". If the item already exists, DynamoDB returns ConditionalCheckFailedException. With Redis: use SETNX (Set if Not eXists) as a distributed lock — "SETNX alias:shop user_123" — atomic operation, only one caller succeeds. The key insight: the uniqueness enforcement must happen at the database/storage layer with an atomic operation, not at the application layer with a read-then-write pattern.

**Q8: Why do we need a separate analytics database? Can't we just count rows in the URLs table?**

Senior: The URLs table stores one row per shortened URL (~100M rows at scale). Analytics requires storing one row per click — which at 10:1 read:write ratio means 1 billion rows per day. A single table in PostgreSQL with 1 billion rows inserted per day would grow to 365 billion rows in a year — completely impractical for a regular relational database. Analytics queries also have totally different access patterns from the URL table: "count clicks by country for all URLs created by user X in the last 30 days" is a large aggregation over many rows. ClickHouse is a columnar database designed exactly for this — it compresses columns independently (country column compresses beautifully since there are only ~200 country codes), and aggregations scan compressed column data at extremely high speed. Query that would take minutes in PostgreSQL takes milliseconds in ClickHouse. Different problems need different databases.

**Q9: When a URL is created, should the creator instantly be able to use it?**

Senior: Yes, and this is an important consistency requirement. If a user shortens a URL and immediately shares it, the next person who clicks it must be redirected correctly. This requires read-after-write consistency for the creator's URL. In a distributed system, this means: (1) the write must complete fully to the primary database before returning success to the user; (2) the cache must either be populated immediately on write (write-through cache) or the first read must go to the primary DB (avoiding stale replica reads). In DynamoDB, we'd use strongly consistent reads for the first read after creation, or ensure we write to cache on creation. This is one case where "eventually consistent" is not acceptable — a newly created short URL that returns 404 for the first few seconds is a product failure. After that initial window, eventual consistency is fine.

**Q10: How would you implement URL preview functionality (show where a link goes before clicking)?**

Senior: URL preview means the user hovers or clicks a "preview" button and sees the destination URL without following the redirect. Implementation: First, store the destination URL's title and a screenshot/thumbnail when the URL is shortened (async background job scrapes the destination page, stores title and thumbnail). Second, add a preview endpoint: `GET /{shortCode}+` (Bitly uses `{shortCode}+` convention) or `GET /preview/{shortCode}`. Third, this endpoint returns an HTML page showing: the destination URL, the page title (scraped at creation time), a thumbnail screenshot, safety status (Google Safe Browsing check result), who created it (if public profile). The preview page doesn't redirect — it presents information and lets the user choose to continue. This also helps fight phishing: users can verify "this link SAYS it goes to PayPal, but actually goes to paypa1.com" before clicking.

**Q11: How would you implement A/B testing with a URL shortener?**

Senior: A/B testing means different users clicking the same short URL land on different destination URLs. Example: 50% of clicks on "short.ly/sale" go to Version A of a landing page, 50% go to Version B. Implementation: Add an ab_test_config column to the URLs table storing JSON. On redirect: read the config, use a hashing or random selection algorithm to pick which variant to serve, log which variant was served in analytics. The variant assignment should be sticky (same user always sees same variant) — use user cookie or IP-based hashing for consistency. `variant = hash(user_cookie_id + short_code) % 100 < 50 ? "A" : "B"`. Store the variant in the click event for analytics. The conversion tracking (did the user buy something?) happens on the destination pages, not the shortener, so the shortener just ensures consistent variant assignment and logs the assignment. This is a genuinely valuable feature for marketers.

**Q12: What happens to short URLs if our service shuts down?**

Senior: This is the Link Rot problem and it's a real societal issue — billions of bit.ly links broke when shorteners shut down or changed business models. Mitigation strategies: (1) Use custom domains: if you use your own domain (company.com/abc) instead of bit.ly/abc, you can point it anywhere if the shortener shuts down. (2) Export functionality: let users download all their URLs as a CSV mapping short → long. (3) Open source shortener software that anyone can self-host. (4) Archival: services like the Internet Archive's Wayback Machine are starting to crawl and preserve short URL mappings. From a system design perspective, this is a reminder to design for longevity: don't delete old URLs (storage is cheap), maintain backward compatibility on URL format, and consider your users' dependency on your continued operation. Bitly's shutdown scare in 2011 (when their domain expired accidentally) led many organizations to switch to custom domains.

**Q13: How would you implement geo-targeted redirects?**

Senior: A geo-targeted redirect serves different destination URLs based on the user's geographic location. Example: clicking "short.ly/product" from the US goes to amazon.com, from UK goes to amazon.co.uk, from DE goes to amazon.de. Implementation: Add a geo_rules JSON column to the URL record. On redirect: (1) Identify user's country from IP using in-memory MaxMind GeoLite2 database lookup (local file, microsecond lookup); (2) Match country against geo_rules; (3) If match found, redirect to country-specific URL; else, redirect to default URL. The geo_rules format: `[{"country": "US", "url": "..."}, {"country": "GB", "url": "..."}, {"default": "..."}]`. MaxMind database must be updated monthly (free tier) and is distributed with the application (no external API call needed at redirect time). This feature is enterprise-tier — it requires custom URL configurations and is valuable for multinational marketing campaigns.

**Q14: What is the difference between link shorteners using subdomain vs. path routing?**

Senior: Bit.ly and TinyURL use path routing: the short code is in the path — `bit.ly/3xK9mP`. The domain is the brand, the path is the code. Custom domain features let businesses use their own domain with path routing: `go.company.com/promo`. Some enterprise URL shorteners use subdomain routing — `abc.short.ly` — where the subdomain IS the short code. This approach is rare for short codes (subdomains must be DNS-valid, which restricts characters more than URL paths), but common for personalized sharing (blog.company.com for each blog platform user). Path routing is simpler and more common. Subdomain routing requires wildcard DNS (`*.short.ly → our servers`) and wildcard SSL certificates. Both work, path routing is the industry standard. At the server level, the difference is in routing logic: path routing reads from the URL path `req.path[1:]`; subdomain routing reads from `req.hostname.split('.')[0]`.

**Q15: How would you design the rate limiter for this system?**

Senior: Token bucket is the right algorithm for rate limiting URL creation. Each user (identified by API key or IP) has a "bucket" that fills up with tokens at a fixed rate (e.g., 100 tokens/hour) and is consumed by requests (1 token per URL creation). If the bucket is empty, the request is rejected with 429. Implementation in Redis: use a Lua script to atomically read the current token count, check if sufficient, decrement if so. Use Redis for this because it's shared across all service nodes (a distributed rate limiter). For redirects, rate limiting is less critical (legitimate users just click links), but you might limit to prevent DoS: 1,000 requests/minute per IP for redirects. Use a sliding window algorithm for redirects (more accurate than fixed window): maintain a sorted set of timestamps in Redis, count entries in last 60 seconds, evict older entries. For the API-facing write path, token bucket is preferred because it allows burst (empty bucket fills up when user is idle) while preventing sustained overload.

**Q16: How does the system handle the "thundering herd" problem?**

Senior: The thundering herd occurs when a highly popular URL is shared on a major platform — imagine a tweet from a celebrity with 10M followers. Suddenly 100,000 people click the short URL within seconds. If the URL is not in cache (cache miss), all 100,000 requests hit the database simultaneously. Solutions: (1) **Cache lock / mutex**: when there's a cache miss, only one thread fetches from DB while others wait (mutex). Others poll until the cache is populated. Problem: latency for waiters. (2) **Probabilistic early expiry**: before TTL expires, probabilistically refresh the cache slightly early. "If TTL < 10% of original TTL AND random() < 0.1, refresh now." Prevents a synchronized cache expiry. (3) **Warm cache from write path**: when a URL is created, immediately populate the cache (write-through). This handles the case where a creator shares the URL immediately after creation — cache is already warm. (4) **Cache stampede protection in Redis**: use SETNX to create a lock key when a cache miss occurs. Only the request that gets the lock fetches from DB; others wait and re-check. In practice, write-through caching (option 3) solves most thundering herd issues for URL shorteners since the URL is cached at creation time.

**Q17: Should the redirect service be stateless or stateful?**

Senior: Stateless, definitely. The redirect service should hold no user/session state between requests. Each redirect request is independent: look up short code → return redirect. No session, no authentication, no state machine. This is the correct design because: (1) Stateless services are trivially horizontally scalable — add any number of nodes and any request can go to any node. (2) Failure handling is simple — a stateless node fails, requests route to healthy nodes with zero impact. (3) Load balancing is flexible — L4 (IP hash) or L7 (round-robin) both work, no session affinity required. (4) Deployment is easy — rolling updates, blue/green deployments work without session management complexity. The only "state" the service needs is the URL mapping, which lives in Redis/DynamoDB — external shared state, not local service state. Authentication and analytics are separate concerns handled by dedicated services.

**Q18: What is click fraud and how does the URL shortener analytics mitigate it?**

Senior: Click fraud is the artificial inflation of click counts — a competitor or malicious actor writes a bot that clicks your short URL thousands of times to exhaust your advertising budget or distort your analytics. Detection strategies: (1) **Bot detection**: User-Agent filtering (reject known bot user-agents); behavior analysis (>10 clicks/minute from same IP = likely bot); reCAPTCHA for suspicious patterns. (2) **IP deduplication**: count unique IPs, not total requests. Same IP clicking 100 times = 1 unique visitor in analytics. (3) **Referrer analysis**: clicks with no referrer and no User-Agent are suspicious. (4) **Geographic clustering**: 10,000 clicks all from same /24 IP subnet within 1 minute = bot farm. (5) **Time-series anomaly detection**: sudden 100x traffic spike on an old URL with no obvious cause = flag for review. For analytics, store raw clicks but filter obvious bots before aggregating for dashboard display. Offer both "total clicks" and "unique visitors" metrics.

**Q19: How would you implement URL expiry notifications?**

Senior: Proactive expiry notification means emailing users 7 days before their URL expires. Implementation: (1) When creating a URL with expiry, calculate notification_at = expires_at - 7 days and store it. (2) A background job runs every hour, queries for URLs where `notification_at BETWEEN NOW() - 1 HOUR AND NOW()`. (3) For each match, send a notification email (via SendGrid/SES), set notification_sent = true to prevent duplicate emails. At scale, use a message queue instead of direct email: the job enqueues notification messages to Kafka/SQS, a separate email worker service dequeues and sends emails. This decouples the notification logic from email delivery reliability. Edge cases: URL already expired before notification (if system is behind), owner has unsubscribed from emails (check preferences), URL was already renewed (check expiry date before sending). For URLs expiring very soon (< 1 day) with no response, send an urgent reminder. After expiry, optionally email with a one-click renewal link.

**Q20: How would you add support for custom domains (yourcompany.com/abc)?**

Senior: Custom domains let enterprise users use their own branded domain for short URLs. Implementation: (1) **DNS**: user adds a CNAME record pointing `go.company.com → short.ly` (or our load balancer IP). (2) **TLS**: we provision an SSL certificate for `go.company.com` using Let's Encrypt or ACM. With many custom domains, wildcard cert doesn't help — need per-domain certs. Use Let's Encrypt with automatic renewal. (3) **Routing**: our servers receive a request for `go.company.com/abc`. Read the Host header to identify which custom domain this is. Look up `domain_config` table: `go.company.com → account_id=12345`. (4) **URL lookup**: look up short_code "abc" scoped to account 12345 (not globally, so "abc" can be used by different accounts on different custom domains). Schema change: add domain_id to URLs table, make (domain_id, short_code) the primary key instead of just short_code. (5) **Conflict handling**: on custom domain, you own the namespace. Reserved words still blocked on our default domain, but on your domain you can use any path. Complexity: TLS provisioning at scale requires a certificate management service (we have one per customer domain). This is why custom domains are an enterprise feature — significant operational overhead.

---

## 19. Top 10 Interview Questions with Detailed Answers

### Q1: Design the core redirect flow for handling 100,000 redirects per second.

**Answer:** The redirect flow must be extremely lightweight: (1) Client sends GET /{shortCode}. (2) Load balancer routes to one of N stateless redirect service nodes. (3) Redirect service checks L1 in-process LRU cache (< 1ms). (4) On miss, checks Redis cluster (1-2ms). (5) On miss, reads from DynamoDB with strongly consistent read (5-10ms). (6) Validates: is URL active? Has it expired? Is it password-protected? (7) Returns 302 with Location header to original URL. (8) Asynchronously publishes click event to Kafka (< 0.5ms, fire-and-forget). (9) Populates Redis cache on DB miss (write-through for next request). At 100,000 RPS with 95% Redis hit rate, only 5,000 RPS hit DynamoDB — well within its capacity. The redirect service nodes are stateless and horizontally scalable. Each node can handle ~5,000-10,000 redirects/sec with in-process caching, so you need 10-20 nodes for 100,000 RPS.

### Q2: How do you generate unique 7-character short codes at high throughput without collisions?

**Answer:** Use Base62 encoding of a distributed unique integer ID. Two options: (A) Snowflake ID — each service node generates IDs independently using (timestamp, machine_id, sequence) — no coordination needed, IDs are unique by construction, can generate 4 million IDs per millisecond globally. Encode the lower 42 bits of the Snowflake ID in Base62 for a 7-char code. (B) Database-backed counter — use MySQL with auto_increment or a dedicated counter service (like an etcd-backed atomic counter). Option A (Snowflake) is preferred for high throughput because it requires zero coordination. One caveat: Snowflake IDs are time-ordered and thus enumerable. If enumeration is a security concern, XOR or encrypt the ID before Base62 encoding with a secret key (format-preserving encryption), making the output look random while remaining reversible.

### Q3: What database would you use and why?

**Answer:** DynamoDB (or Cassandra for self-hosted) for URL storage, PostgreSQL for user accounts, ClickHouse for analytics. The URL table's primary access pattern is point lookups by short_code — a perfect KV access pattern. DynamoDB is designed for exactly this: millisecond latency, automatic horizontal scaling, no operational overhead. With on-demand capacity mode, it auto-scales for traffic spikes. DynamoDB's TTL feature natively handles URL expiry. The Global Tables feature enables multi-region replication without custom code. PostgreSQL for user data because we need complex queries: joins between users, their URLs, and billing info; ACID transactions for signup and account management; rich constraints and indexes. ClickHouse for analytics because it's a columnar database optimized for time-series aggregation queries — "count clicks by country for the last 30 days" is a query ClickHouse executes in milliseconds over billions of rows.

### Q4: Explain your caching strategy and what cache eviction policy you'd use.

**Answer:** Two cache layers: L1 in-process LRU cache per redirect node (100MB, ~500,000 URL entries), and L2 shared Redis cluster (4-8GB, ~20 million URL entries). LRU (Least Recently Used) is the correct eviction policy because access patterns follow a power law: a small fraction of URLs get the vast majority of traffic. LRU naturally keeps the hot URLs in cache and evicts the cold ones. TTL is 24 hours because URL destinations are immutable (once created, short_code→URL mapping never changes, only the URL's active status might change). On URL deactivation or deletion, explicitly invalidate both L1 (harder — requires cache invalidation broadcast, or just let it expire) and L2 (DEL shortcode from Redis). Write-through cache on URL creation: immediately after writing to DynamoDB, also write to Redis. This ensures the URL is in cache before anyone tries to use it, avoiding cold-start cache misses for new URLs.

### Q5: How would you design the analytics system to track clicks without affecting redirect latency?

**Answer:** Fully asynchronous analytics pipeline with zero impact on redirect path. On each redirect: after returning the 302 response to the client (or just before), publish a lightweight click event (shortCode, timestamp, headers) to a Kafka topic. The Kafka publish is a local network call within the data center (~0.5ms) and is non-blocking (fire-and-forget with at-least-once delivery). A separate Flink stream processing job consumes from Kafka, enriches events (IP→geo from in-memory MaxMind DB, UA→device type), and writes to ClickHouse. This enrichment and persistence is completely decoupled from the redirect path. ClickHouse receives batched inserts (ClickHouse performs much better with large batches than individual inserts). Analytics queries hit ClickHouse directly, not the URL database. For click counts displayed in the dashboard, use Redis INCR for approximate real-time counts (synced to DB every 5 minutes). For exact historical counts, query ClickHouse.

### Q6: What's the difference between a 301 and 302 redirect and which would you use?

**Answer:** 301 Permanent: browser caches the redirect; future visits skip our servers entirely and go directly to the destination. 302 Temporary: browser does not cache; every visit goes through our servers. For a URL shortener, 302 is almost always correct because: (1) Analytics — we must see every redirect to count clicks; 301 makes returning visitors invisible to our analytics. (2) Updateability — with 302, we can change the destination URL after distribution (e.g., if the destination page moves). With 301, the browser's cached redirect is permanent. (3) Link safety — we can deactivate malicious links that were already distributed; 301-cached links bypass our safety checks. The only case for 301 is a user who explicitly doesn't want analytics and wants maximum redirect performance (e.g., link builder who cares about PageRank passing through). Could expose this as a creation option (`"redirect_type": "permanent"`) for power users. Default must be 302.

### Q7: How would you handle the case where two users try to claim the same custom alias simultaneously?

**Answer:** Use an atomic database operation with uniqueness enforcement. With PostgreSQL: set a UNIQUE constraint on the short_code column. Two concurrent inserts for the same short_code — one succeeds, one fails with a unique constraint violation exception. The application catches this exception and returns a 409 Conflict response. With DynamoDB: use PutItem with a condition expression `attribute_not_exists(short_code)`. DynamoDB guarantees this check-and-set is atomic. The second request gets ConditionalCheckFailedException → 409 to the user. With Redis as a supplementary lock: use SETNX — SET if Not eXists — which is atomic. SETNX("alias_lock:mycoolbrand", user_id) returns 1 if set (you got the lock) or 0 if already set (someone else has it). The key pattern is that uniqueness is enforced at the storage layer with atomic operations, never at the application layer with a read-then-write pattern that has a race window.

### Q8: How would you ensure the system can handle the "viral moment" — a link going from 100 clicks/day to 1 million clicks in one minute?

**Answer:** Multi-layer defense against traffic spikes: (1) CDN layer — if the popular URL is already in CDN edge cache (e.g., Cloudflare), the spike never reaches origin servers. CDN serves 302 redirects at the edge. This is the most powerful defense. (2) In-process cache — if a URL was already clicked before the viral moment, it's in each server's in-process LRU cache. Millions of hits on a cached URL hit only RAM, no network calls. (3) Redis handles cache misses — Redis can handle hundreds of thousands of requests per second. (4) DynamoDB auto-scales — with on-demand capacity mode, DynamoDB automatically provisions more capacity within minutes. (5) Auto-scaling redirect service — set up auto-scaling groups (AWS ASG or Kubernetes HPA) that spin up new redirect nodes when CPU > 60%. New nodes come online in 2-3 minutes. (6) Circuit breakers — if analytics Kafka is overwhelmed, skip the async publish (don't let a secondary system hurt the primary). The viral URL redirect path should be as simple and cacheable as possible.

### Q9: How do you design for exactly-once click counting?

**Answer:** Exactly-once is very difficult in distributed systems — most systems settle for at-least-once delivery with idempotency. For click counting: the click event is published to Kafka with at-least-once semantics (if the publish fails, retry — possible duplicate). Kafka → ClickHouse consumers can deduplicate using a unique event ID: include a UUID in each click event. ClickHouse has a ReplacingMergeTree engine that deduplicates by a version column. For the Redis INCR counter: Redis INCR is atomic but if the redirect server crashes after Kafka publish but before responding to the client, the user might not see the redirect and retries — causing a double Kafka publish and double count. Solution: include a client-side idempotency key in the redirect response (via a cookie or response header), and deduplicate in Kafka consumer. In practice, exactly-once counting is over-engineered for analytics use cases — a 0.01% error rate due to duplicates or missed events is entirely acceptable. Focus engineering effort on at-least-once with deduplication rather than true exactly-once.

### Q10: Walk me through the full lifecycle of a URL from creation to expiry.

**Answer:** Full lifecycle:
(1) **Creation**: User sends POST /api/v1/shorten with long_url. Write service validates the URL (format check, Safe Browsing API). Generates short_code via Base62(SnowflakeID()). Writes record to DynamoDB with optional expires_at. Writes to Redis (write-through cache). Asynchronously scrapes destination page title. Returns short URL to user.
(2) **Distribution**: User shares short URL (Twitter, email, etc.). 
(3) **Redirect (hot path)**: Visitors click link. Redirect service checks L1 → Redis → DynamoDB. Finds record, checks it's active and not expired. Returns 302. Fires Kafka event asynchronously.
(4) **Analytics processing**: Kafka consumer enriches event (geo, device). Writes to ClickHouse. Increments Redis counter for click_count. Every 5 minutes, Redis counters flushed to DynamoDB url record.
(5) **Expiry approaching**: Background job detects expires_at within 7 days. Sends email notification to URL owner.
(6) **Expiry**: expires_at timestamp passes. Next redirect request: service reads record, checks `expires_at < now()`, returns 410 Gone. DynamoDB TTL eventually deletes the record. Redis TTL clears the cache entry. ClickHouse retains click history indefinitely (or up to 2-year TTL). URL owner cannot use the short_code again unless they create a new one (short_code freed back to available pool after DynamoDB TTL deletion).

---

## Summary

The URL shortener case study demonstrates that even seemingly simple systems have deep design complexity at scale. The key architectural decisions and their rationale:

| Decision | Choice | Reason |
|----------|--------|--------|
| Short code generation | Base62 + Snowflake ID | No collisions, no coordination, 3.5T capacity |
| Primary database | DynamoDB | KV access pattern, auto-scales, built-in TTL |
| Caching | Redis + in-process LRU | 95%+ cache hit rate, sub-2ms redirects |
| Redirect type | 302 by default | Enable analytics and link updates |
| Analytics pipeline | Async Kafka → Flink → ClickHouse | Zero latency impact on redirect path |
| Click counter | Redis INCR + batch flush | High-throughput increment, eventual DB consistency |
| Collision handling | Atomic DB constraint | Race-condition-safe alias claiming |
| Expiry | Check at read time + DynamoDB TTL | Instant correctness + automated cleanup |

The most important principle: **the redirect path is sacred**. It must be as fast as possible (< 10ms), with minimal dependencies. Everything else (analytics, counters, notifications) is secondary and should be decoupled from the redirect path via async pipelines.
