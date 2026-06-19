# Case Study 28: Design Twitter (X)

> "The hardest problem in distributed systems isn't consistency or availability — it's generating a home timeline for @BarackObama's 130 million followers when he tweets." — Senior Twitter Engineer

---

## 1. Introduction & Scale

Twitter (now rebranded as X) is a microblogging and social networking platform where users post short messages called "tweets" (up to 280 characters). Twitter's unique challenge is the asymmetric follow graph — a few "celebrity" accounts have hundreds of millions of followers while the average user has ~200 followers. This asymmetry makes timeline generation one of the hardest problems in distributed systems.

### Key Scale Numbers (2023-2024)
| Metric | Value |
|--------|-------|
| Monthly Active Users (MAU) | 350-400 million |
| Daily Active Users (DAU) | 238 million (monetizable) |
| Tweets per day | 500 million |
| Tweets per second (average) | 5,787 |
| Tweets per second (peak — World Cup, New Year) | 143,199 (record) |
| Read/Write ratio | ~1000:1 (reads dominate massively) |
| Home timeline requests per second | 300,000 QPS |
| Followers of @BarackObama | 130+ million |
| Followers of @elonmusk | 170+ million |
| Percentage of users who are "celebrities" | <0.01% but generate 10%+ of all tweets read |

### What Makes Twitter Hard?
1. **The Fanout Problem**: @BarackObama tweets → 130M timelines need updating
2. **Read vs. Write asymmetry**: Twitter is read-heavy (1000:1 read/write)
3. **Real-time**: Tweets should appear in followers' timelines within seconds
4. **Trending**: Identify what's trending globally and by region in real-time
5. **Search**: Full-text search over 500M new tweets per day
6. **Mixed workloads**: Regular users (fast fanout on write), celebrities (cannot pre-compute)
7. **Hot keys**: Trending topics cause massive localized read spikes
8. **Chronological vs. algorithmic timelines**: Multiple timeline types to maintain

---

## 2. Requirements Gathering

### Functional Requirements
1. **Tweet**: Post a tweet (text up to 280 chars, optional media, hashtags, @mentions)
2. **Home Timeline**: See tweets from people you follow, reverse chronological + ranked
3. **User Timeline**: See all tweets by a specific user
4. **Follow/Unfollow**: Follow and unfollow users
5. **Like/Retweet/Reply**: Engage with tweets
6. **Trending Topics**: See what's trending globally, nationally, locally
7. **Search**: Search tweets by keyword, hashtag, user
8. **Notifications**: Get notified when someone likes/retweets/mentions you
9. **Direct Messages**: Private messages between users (separate from public tweets)
10. **Spaces**: Live audio conversations (Twitter's answer to Clubhouse)

### Non-Functional Requirements
1. **High Availability**: 99.99% (HAL for timeline reads; slightly lower for writes OK)
2. **Low Latency**: Home timeline load < 800ms (P99), < 200ms (P50)
3. **Eventual Consistency**: Timeline can lag slightly (a few seconds acceptable)
4. **Eventual Durability**: Tweets, once accepted, must never be lost
5. **Scalability**: Handle 10x growth without architectural redesign
6. **Real-time Trending**: Trending topics updated every 30 seconds
7. **Search Freshness**: Tweets searchable within 15 seconds of posting

### Out of Scope
- Twitter Ads system
- Spaces (live audio — different architecture)
- Twitter Blue / Premium features
- Content moderation ML systems (interesting but separate)
- Twitter's recommendation algorithm (Elon made it open-source — see github.com/twitter/the-algorithm)

---

## 3. Back-of-Envelope Estimation

### Users and Tweets
```
Daily Active Users (DAU)    = 238 million
Tweets per DAU per day      = 500M / 238M ≈ 2.1 tweets/user/day
Tweets per second (avg)     = 500M / 86400 = 5,787 tweets/sec
Tweets per second (peak)    = 5,787 × 5 = ~29,000 tweets/sec (5x spike)

Reads per write = 1000:1 (Twitter is extremely read-heavy)
Home timeline reads/sec     = 5,787 × 1000 = 5.79M reads/sec
Or from DAU perspective:
  238M users × 10 timeline loads/day / 86400 = 27,500 timeline loads/sec
  But each timeline load = 20 tweets × 1000 QPS = 300,000 tweet reads/sec ✓
```

### Storage Estimation
```
Tweet object size:
  tweet_id      8 bytes   (64-bit integer, Twitter Snowflake ID)
  user_id       8 bytes
  text          560 bytes (280 chars × 2 for UTF-16 — worst case)
  created_at    8 bytes
  metadata      ~100 bytes (like count, retweet count, reply count, etc.)
  ─────────────────────────
  Total         ~700 bytes per tweet (let's round to 1KB with indices)

Daily tweet storage:
  500M tweets × 1KB = 500GB/day

5-year storage:
  500GB × 365 × 5 = 912TB ≈ 1PB (manageable with compression and tiering)

Media storage:
  ~30% of tweets have images/video
  Average image: 500KB, average video: 10MB
  150M images/day × 500KB = 75TB/day
  50M videos/day × 10MB = 500TB/day
  Total media: ~575TB/day → 210PB/year
  (Handled by dedicated media infrastructure, CDN)
```

### Bandwidth Estimation
```
Tweet write bandwidth:
  5,787 tweets/sec × 1KB = 5.7 MB/s (trivial)

Timeline read bandwidth:
  300,000 reads/sec × 1KB per tweet × 20 tweets per timeline load
  = 6 GB/s (significant)

Media bandwidth:
  Reads dominate: assume each media piece read 50x before it "ages out"
  575TB daily new media × 50 reads = 28.75 PB/day read = 333 GB/s

Total read bandwidth: ~340 GB/s → requires massive CDN
```

### QPS for Key Operations
```
Home timeline reads: 300,000 QPS     ← DOMINANT workload
Tweet writes:          5,787 QPS
User timeline reads:  50,000 QPS
Search queries:       80,000 QPS
Trending topic reads: 200,000 QPS
Like/Retweet writes:  30,000 QPS (10x more than tweet writes)
Follow/Unfollow:         500 QPS
```

---

## 4. High Level Design

### ASCII Architecture Diagram

```
                      ┌──────────────────────────────────────────────────────┐
                      │                      CLIENTS                         │
                      │       iOS      Android      Web      TweetDeck       │
                      └─────────────────────────┬────────────────────────────┘
                                                │ HTTPS / GraphQL / REST
                                                │
                      ┌─────────────────────────▼────────────────────────────┐
                      │                  EDGE LAYER                          │
                      │  GeoDNS  ──  CDN (Static/Media)  ──  DDoS Shield     │
                      └─────────────────────────┬────────────────────────────┘
                                                │
                      ┌─────────────────────────▼────────────────────────────┐
                      │               API GATEWAY / LOAD BALANCER            │
                      │         (L7 routing, auth, rate limiting)            │
                      └──────┬──────────────┬──────────────┬─────────────────┘
                             │              │              │
              ┌──────────────▼──┐   ┌───────▼──────┐  ┌───▼────────────────┐
              │  TWEET SERVICE  │   │ TIMELINE SVC  │  │   SEARCH SERVICE   │
              │  (write path)   │   │ (read path)   │  │   (Elasticsearch)  │
              └───────┬─────────┘   └───────┬───────┘  └────────────────────┘
                      │                     │
              ┌───────▼─────────┐   ┌───────▼───────┐
              │  FANOUT SERVICE │   │  TIMELINE     │
              │  (write fanout  │   │  CACHE        │
              │   to timelines) │   │  (Redis)      │
              └───────┬─────────┘   └───────────────┘
                      │
        ┌─────────────┼──────────────────────────┐
        │             │                          │
┌───────▼──────┐ ┌────▼───────┐  ┌──────────────▼───────────────────────┐
│   TWEET DB   │ │  KAFKA     │  │          SUPPORTING SERVICES          │
│  (MySQL/     │ │  (stream   │  │  ┌──────────┐  ┌──────────────────┐  │
│   Manhattan) │ │   events)  │  │  │  USER    │  │  NOTIFICATION    │  │
└──────────────┘ └────┬───────┘  │  │  SERVICE │  │  SERVICE         │  │
                      │          │  └──────────┘  └──────────────────┘  │
          ┌───────────┼──────┐   │  ┌──────────┐  ┌──────────────────┐  │
          │           │      │   │  │  TREND   │  │  MEDIA SERVICE   │  │
   ┌──────▼──┐ ┌──────▼──┐ ┌▼───┐  │  SERVICE │  │  (S3 + CDN)      │  │
   │ FANOUT  │ │ SEARCH  │ │NOTIF│  └──────────┘  └──────────────────┘  │
   │ CONSUMER│ │ INDEXER │ │CONS │  ┌──────────┐  ┌──────────────────┐  │
   └─────────┘ └─────────┘ └────┘  │  FOLLOW  │  │  AD SERVICE      │  │
                                    │  GRAPH   │  │  (out of scope)  │  │
                                    │  SERVICE │  └──────────────────┘  │
                                    └──────────┘                         │
                                    └──────────────────────────────────┘
                      │
         ┌────────────┴───────────────────────────────────────────────┐
         │                       DATA STORES                          │
         │  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐  │
         │  │   MySQL     │  │  Manhattan  │  │     Redis        │  │
         │  │  (user,     │  │  (KV store  │  │  (timeline cache,│  │
         │  │   follow    │  │   tweets,   │  │   session, rate  │  │
         │  │   graph)    │  │   counters) │  │   limiting)      │  │
         │  └─────────────┘  └─────────────┘  └──────────────────┘  │
         │  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐  │
         │  │ Elasticsearch│  │   Hadoop/  │  │    Gizzard       │  │
         │  │  (tweet     │  │   Spark    │  │  (DB sharding    │  │
         │  │   search)   │  │  (analytics)│  │   middleware)    │  │
         │  └─────────────┘  └─────────────┘  └──────────────────┘  │
         └────────────────────────────────────────────────────────────┘
```

### Core Flows

**Tweet Write Flow:**
```
User tweets "Hello World" with #Hello:

User App          API Gateway        Tweet Service      Kafka
    │                  │                  │               │
    │── POST /tweet ──▶│                  │               │
    │                  │── Validate auth ─▶               │
    │                  │── Rate limit check               │
    │                  │── Forward ───────▶│               │
    │                  │                  │── Write to DB │
    │                  │                  │── Snowflake ID│
    │                  │                  │── Publish ────▶
    │◀── 200 + tweet ──│◀─────────────────│               │
    │                  │                  │        ┌──────┘
    │                  │                  │        │ Kafka consumers:
    │                  │                  │        ├── Fanout Service (→ timelines)
    │                  │                  │        ├── Search Indexer (→ Elasticsearch)
    │                  │                  │        ├── Notification Service (→ @mentions)
    │                  │                  │        └── Trend Aggregator (→ trending)
```

**Home Timeline Read Flow:**
```
User opens Twitter:

User App           API Gateway      Timeline Service    Redis (Cache)    Tweet DB
    │                   │                 │                  │              │
    │── GET /timeline ─▶│                 │                  │              │
    │                   │── Forward ──────▶                  │              │
    │                   │                 │── Check cache ──▶│              │
    │                   │                 │◀── Cache hit ────│              │
    │                   │                 │    [tweet_ids]   │              │
    │                   │                 │── Fetch tweet ─────────────────▶│
    │                   │                 │   details by IDs │              │
    │                   │                 │◀─ Tweet objects ────────────────│
    │◀── 200 + tweets ──│◀────────────────│                  │              │
```

---

## 5. Deep Dive — Component by Component

### 5.1 Tweet Creation and Storage

**Tweet Identifier: Twitter Snowflake**

Twitter's most important technical contribution to distributed systems is **Snowflake** — a way to generate 64-bit unique, roughly-time-ordered IDs without a central coordinator.

```
Snowflake ID (64 bits):
┌──────────────────────────────────────────────────────────────┐
│  41 bits: millisecond timestamp  │ 10 bits: machine ID │12 bits: seq │
│  (since Twitter epoch 2010-11-04)│ (5 datacenter + 5 machine) │      │
└──────────────────────────────────────────────────────────────┘

Benefits:
  - Sortable by time (no secondary sort needed in DB)
  - Distributed generation (no central DB sequence needed)
  - 4096 IDs per millisecond per machine (seq 0-4095)
  - Works until year 2079
  
Example:
  Tweet ID: 1234567890123456789
  Timestamp embedded: 2023-06-15 12:34:56 UTC
  → Sort by tweet_id ≡ Sort by created_at
```

**Why time-ordering matters:**
- Home timeline = last 200 tweets from followed users, sorted by time
- Querying by Snowflake ID gives chronological order without a datetime sort
- Efficient range queries: "give me tweet IDs between X and Y" = time range query

**Tweet Object:**
```json
{
  "tweet_id": 1702345678901234567,
  "user_id": 12345678,
  "text": "Hello World! #Hello",
  "created_at": "2024-06-19T12:34:56Z",
  "in_reply_to_tweet_id": null,
  "quoted_tweet_id": null,
  "is_retweet": false,
  "original_tweet_id": null,
  "media_ids": [8765432198765],
  "hashtags": ["Hello"],
  "mentions": [],
  "urls": [],
  "source": "Twitter for iPhone",
  "lang": "en",
  "like_count": 0,
  "retweet_count": 0,
  "reply_count": 0,
  "quote_count": 0,
  "view_count": 0
}
```

**Storage: Manhattan (Twitter's Custom KV Store)**

Twitter built **Manhattan**, a distributed key-value store, replacing MySQL for tweet storage. Before Manhattan, they used MySQL with Gizzard (a sharding framework). Manhattan provides:
- Horizontal scalability via consistent hashing
- Pluggable storage backends (RocksDB, LevelDB)
- Multi-region replication
- Time-to-live (TTL) support

For tweets: `tweet_id → tweet_object` (simple key-value lookup)
For user timelines: `user_id → sorted_list_of_tweet_ids`

### 5.2 The Fanout Problem — Home Timeline Generation

The home timeline is Twitter's hardest engineering challenge. When someone posts a tweet, how do you update the timelines of all their followers?

**The Two Approaches:**

```
Approach 1: FANOUT ON WRITE (Push model)
  When Alice tweets:
    → Get all of Alice's followers (e.g., 1000 followers)
    → Write Alice's tweet_id to each follower's timeline cache
    → 1000 writes happen asynchronously after the tweet is posted
  
  When Bob (Alice's follower) reads his timeline:
    → Read from his pre-computed timeline cache
    → Result is instant
  
  Cost: O(followers) writes per tweet
  Pros: Fast reads
  Cons: Celebrities with 130M followers → 130M writes per tweet!

Approach 2: FANOUT ON READ (Pull model)
  When Alice tweets:
    → Just store the tweet in the tweet store
    → No immediate fanout
  
  When Bob reads his timeline:
    → Get list of everyone Bob follows (e.g., 500 people)
    → Query the tweet store for recent tweets from each of those 500 people
    → Merge and sort 500 results by time
    → Return top 200
  
  Cost: O(following_count × recent_tweets_per_user) reads per timeline load
  Pros: Simple write path; celebrities don't cause write amplification
  Cons: Slow reads; 500 DB queries per timeline load × 300K req/sec = 150B queries/sec
```

**Twitter's Solution: Hybrid Approach**

```
For REGULAR users (< 1M followers — vast majority):
  → FANOUT ON WRITE
  → When Alice (1000 followers) tweets, write to 1000 timeline caches
  → Bob's timeline load: read from cache (instant!)

For CELEBRITY users (> 1M followers — ~10,000 accounts):
  → FANOUT ON READ (lazy evaluation)
  → @Obama's tweet is NOT written to 130M timelines
  → When Bob loads his timeline:
      1. Fetch pre-computed timeline from cache (all non-celebrity tweets)
      2. Check if Bob follows any celebrities
      3. Fetch recent tweets from each celebrity (small set, cached hot keys)
      4. Merge celebrity tweets into the timeline at read time

The threshold: Twitter uses ~1M followers as the celebrity cutoff.
  Accounts with < 1M followers: write fanout
  Accounts with > 1M followers: read merge at timeline load time
```

**Fanout Service Architecture:**
```
┌─────────────────────────────────────────────────────────────┐
│                     FANOUT SERVICE                          │
│                                                             │
│  Input: Tweet event from Kafka                              │
│    {user_id: alice, tweet_id: 123, followers: 1000}        │
│                                                             │
│  Step 1: Is Alice a celebrity? (check follower count)       │
│    If NO (< 1M followers):                                  │
│      → Get Alice's follower IDs from Follow Graph Service   │
│      → For each follower ID, add tweet_id to their          │
│        Redis timeline sorted set (ZADD timeline:{user_id})  │
│      → Trim to last 800 tweets per user (ZREMRANGEBYRANK)   │
│                                                             │
│    If YES (≥ 1M followers):                                 │
│      → Write tweet only to Alice's own tweet store          │
│      → Update Alice's "recent tweets" hot key in Redis      │
│      → No follower timeline updates                         │
│                                                             │
│  Output: Timeline cache updated for all affected users      │
└─────────────────────────────────────────────────────────────┘
```

**Timeline Cache (Redis):**
```
Data structure: Redis Sorted Set
Key: timeline:{user_id}
Members: tweet_ids
Scores: tweet_id (Snowflake ID, which is time-ordered)

Operations:
  ZADD timeline:bob 1702345678901 123456789    # Add tweet to Bob's timeline
  ZREVRANGE timeline:bob 0 199                 # Get latest 200 tweets
  ZREMRANGEBYRANK timeline:bob 0 -801          # Trim to last 800 entries
  ZCARD timeline:bob                           # Count entries

Memory per user:
  800 tweet IDs × 8 bytes = 6.4KB per user
  238M DAU × 6.4KB = 1.5TB RAM needed for all timelines
  (This is feasible on a large Redis cluster!)
```

### 5.3 User Timeline vs. Home Timeline

**User Timeline** (tweets BY a specific user):
```
"Show me all tweets by @NASA"

Implementation:
  Manhattan: user_tweets:{user_id} → list of tweet IDs (reverse chronological)
  Very simple: just fetch tweet IDs for that user, hydrate tweet objects
  Can be paginated with cursor (tweet_id as cursor)
  
  user_timeline:{nasa_user_id} → [tweet_id_100, tweet_id_99, ..., tweet_id_1]
  
  No fanout problem here — just one user's tweets
```

**Home Timeline** (tweets BY users you follow):
```
"Show me tweets from everyone I follow"

Implementation: The hybrid fanout approach described above.
Pre-computed for most users; merged from celebrity feeds on read.

The "Dual Write" edge case:
  Bob follows both Alice (regular, 1000 followers) and Obama (celebrity, 130M)
  
  Bob's pre-computed timeline cache:
    [alice_tweet_3, alice_tweet_2, alice_tweet_1, ...]
    (Obama's tweets are NOT in this cache)
  
  When Bob requests timeline:
    1. Fetch pre-computed timeline from Redis → [alice_tweet_3, alice_tweet_2, ...]
    2. Fetch Obama's recent tweets (last 200) from Obama's tweet store
    3. In-memory merge of both lists, sort by tweet_id (time), take top 200
    4. Return merged timeline to Bob
    
  This merge happens on every timeline load for users following celebrities.
  But it's O(celebrities_followed × recent_tweets) = small and fast.
```

### 5.4 Trending Topics — Real-Time Counting

Trending topics require counting hashtag occurrences across 500M tweets/day in near-real-time and updating rankings every 30 seconds.

**The Counting Problem:**
```
Naive approach: SELECT hashtag, COUNT(*) FROM tweets 
                WHERE created_at > NOW() - INTERVAL 24 HOUR
                GROUP BY hashtag
                ORDER BY COUNT(*) DESC
                LIMIT 50;

This requires scanning 500M rows every 30 seconds → impossible.
```

**Twitter's Approach: Count-Min Sketch + Stream Processing**

```
Architecture:
  Tweets → Kafka → Storm/Heron topology → Count-Min Sketch → Redis → API

Count-Min Sketch:
  Probabilistic data structure for counting events in a stream
  Fixed memory regardless of number of unique hashtags
  Slight over-counting (no under-counting) → acceptable for trends
  
  Memory: 5 hash functions × 10,000 counters × 4 bytes = 200KB per time window
  
Time windows (rolling):
  5-minute window  → identifies rapidly rising topics
  30-minute window → identifies sustained trends
  24-hour window   → identifies daily trends
  
Trending score = weighted combination:
  score = (count_5min × 3 + count_30min × 2 + count_24hr × 1) × velocity_factor
  
  velocity_factor = current_rate / historical_rate_for_this_hour
  (A hashtag is more "trending" if it's accelerating, not just popular)
```

**Personalized Trends:**
```
Twitter doesn't just show global trends.
Shows trends relevant to:
  - Your country/city (geo-based)
  - Topics you engage with (interest-based)
  
Implementation:
  Global trends: Stream processing (Storm/Spark Streaming)
  Local trends: Pre-segmented by geo cluster
  Personalized: "You + Global trends" filtering based on interest graph
```

### 5.5 Twitter Search

Twitter search is unique: it's not a web crawler indexing the public web — it's indexing 500M fresh tweets per day with a freshness requirement of <15 seconds.

**The Challenge:**
- 500M new documents per day
- Must be searchable within 15 seconds of posting
- Query rate: 80,000 searches/second
- Full-text search across 10+ years of tweets = multi-billion document index

**Architecture:**
```
Write path:
  Tweet posted → Kafka → Search Indexer → Elasticsearch

Elasticsearch configuration:
  - Tweet text tokenized and indexed
  - Hashtags indexed as exact-match terms
  - User ID indexed for user-scoped search
  - Snowflake tweet_id indexed for time-based filtering
  - Language detected and language-specific analyzer applied

Read path:
  Search query "elon musk" →
    Elasticsearch query (text match, time range, language filter) →
    Result tweet_ids →
    Fetch tweet objects from Manhattan →
    Rank by relevance + recency + social signals →
    Return to user

Indexing latency:
  Tweet written → Kafka lag ~2s → Elasticsearch index ~5s
  Total freshness: ~7 seconds (Twitter's SLA is 15s)
```

**Sharding the Index:**
```
Option A: Shard by tweet_id (time-based)
  Pros: Time-range queries hit only recent shards
  Cons: New tweets always go to the same shard (hot write shard)

Option B: Shard by user_id
  Pros: User timeline search hits one shard
  Cons: "All recent tweets about #Olympics" hits ALL shards

Option C: Shard by tweet_id ranges (Twitter's approach)
  Recent tweets (last 7 days): "Realtime index" — high memory, fast
  Older tweets: "Historical index" — on disk, slower
  Very old tweets (>1 year): "Archive index" — compressed, rarely queried

Bluebird Architecture (Twitter's search):
  Lucene-based (same as Elasticsearch)
  Custom sharding and routing
  Tiered index: "earlybird" (real-time) + "fulltext" (historical)
  Earlybird index: ~7 days of tweets, fully in RAM
```

### 5.6 The Celebrity Problem in Detail

Let's quantify the @BarackObama problem:

```
@BarackObama has 130 million followers.
He tweets once.

Fanout on write scenario:
  130M writes to timeline caches
  Each Redis ZADD: ~1 microsecond at peak performance
  130M × 1μs = 130 seconds of Redis time (on one connection!)
  
  With 10,000 Redis connections in parallel:
  130M / 10,000 = 13,000 writes per connection = 13ms (feasible but expensive)
  
  But at $0.004 per million writes (Redis pricing):
  130M writes × $0.004/M = $0.52 per tweet from Obama
  If Obama tweets 5 times/day: $2.60/day, $949/year
  
  There are 10,000 celebrity accounts with >1M followers.
  Average celebrity: 5M followers, 2 tweets/day
  10,000 × 5M × 2 / 1M × $0.004 = $400/day just for celebrity fanout
  
  Conclusion: Fanout on write for celebrities is EXPENSIVE but technically feasible
  Twitter still chooses fanout on READ for celebrities because:
  1. Cost at true celebrity scale (130M followers) is prohibitive
  2. Write amplification from a single tweet causing 130M Redis ops in <5s
     creates massive infrastructure spikes
```

**The Hybrid Merge Implementation:**
```python
def get_home_timeline(user_id: str, count: int = 200) -> List[Tweet]:
    # Get pre-computed timeline from Redis
    pre_computed_tweet_ids = redis.zrevrange(
        f"timeline:{user_id}", 0, count - 1
    )
    
    # Get list of celebrities this user follows
    celebrity_ids = get_celebrity_follows(user_id)  # cached, fast
    
    if not celebrity_ids:
        # Simple path: no celebrities followed
        return hydrate_tweets(pre_computed_tweet_ids)
    
    # Complex path: merge celebrity tweets
    all_tweet_ids = list(pre_computed_tweet_ids)
    
    for celebrity_id in celebrity_ids:
        # Celebrity's recent tweets are cached hot key in Redis
        celeb_tweet_ids = redis.lrange(
            f"user_tweets:{celebrity_id}", 0, 200
        )
        all_tweet_ids.extend(celeb_tweet_ids)
    
    # Sort by Snowflake ID (= chronological sort), take top `count`
    all_tweet_ids.sort(reverse=True)
    top_tweet_ids = all_tweet_ids[:count]
    
    # Hydrate: fetch full tweet objects from Manhattan
    tweets = hydrate_tweets(top_tweet_ids)
    
    return tweets
```

### 5.7 Follow/Unfollow and Timeline Implications

**What happens when Bob follows Alice?**
```
Bob clicks "Follow" on Alice's profile:

1. Write to Follow Graph (MySQL):
   INSERT INTO follows (follower_id, followee_id, created_at) VALUES (bob, alice, NOW())

2. Backfill Bob's timeline with Alice's recent tweets:
   Fetch Alice's last 800 tweets (from user_timeline cache)
   For each recent tweet: ZADD timeline:bob {tweet_id} {score}
   (ZADD is idempotent — safe if already exists)

3. Update follower count:
   Alice's follower_count++ (denormalized counter in Manhattan)

4. Notify Alice (optional):
   "@Bob is now following you" notification → Notification Service
```

**What happens when Bob unfollows Alice?**
```
1. Delete from Follow Graph:
   DELETE FROM follows WHERE follower_id = bob AND followee_id = alice

2. Remove Alice's tweets from Bob's timeline:
   This is the EXPENSIVE part:
   
   Option A: Remove Alice's tweet IDs from Bob's timeline cache
     → Need to find all of Alice's tweets in Bob's timeline (up to 800 entries)
     → Scan Bob's timeline, filter by Alice's user_id
     → Problem: timeline stores tweet_ids, not user_ids directly
     
   Option B: Don't remove immediately. Mark the follow as deleted.
     → On next timeline refresh, filter out ex-follows
     → Lazy cleanup
     
   Option C: Store separate per-followee timeline slices
     → Bob's timeline: union of alice_slice + carol_slice + dave_slice
     → On unfollow: just drop alice_slice
     → Complex but clean

   Twitter chose: lazy cleanup + regeneration on next timeline load
   "Your feed will update shortly after unfollowing"
```

### 5.8 Retweets — Copy vs. Reference

**The Retweet Design Decision:**
```
Option A: Copy on Retweet
  When Bob retweets Alice's tweet:
    Create new tweet object with Bob's user_id, copy of Alice's text,
    reference to Alice's original tweet_id
    
  Pros: Simple; retweeted tweet behaves like a first-class tweet
  Cons: Storage duplication; like counts on original vs. retweet diverge

Option B: Reference on Retweet
  When Bob retweets Alice's tweet:
    Create a "retweet event" record: {bob, alice_tweet_id, timestamp}
    Store reference in Bob's timeline and followers' timelines
    
  Pros: No duplication; "undo retweet" trivial (delete the event)
         Like count on the original is authoritative
  Cons: More complex rendering (need to fetch original tweet)

Twitter chose: REFERENCE model
  A retweet is stored as: {retweeting_user_id, original_tweet_id, retweet_id}
  Timeline cache stores the retweet_id
  When rendering: "Bob retweeted" → show Alice's original tweet
  Like count is on Alice's original tweet_id
  Undo retweet: delete the retweet record, remove from timelines
```

**Edge cases with Reference model:**
```
1. Original tweet deleted after retweet:
   → Retweet record exists but points to deleted tweet
   → Timeline load: retweet_id fetched, original_tweet_id not found
   → Show: "[Tweet Unavailable]"

2. Original user blocks retweeting user:
   → Block doesn't remove existing retweet (controversial)
   → Policy decision: retweet stays, future interaction blocked

3. Quote tweet (tweet with comment):
   → New tweet created with text + reference to original tweet_id
   → Original author sees quote tweet in their notifications
   → Both the original and the quote appear separately in search
```

---

## 6. Data Model

### Users Table (MySQL — sharded by user_id)
```sql
CREATE TABLE users (
    user_id         BIGINT PRIMARY KEY,          -- Snowflake ID
    username        VARCHAR(50) UNIQUE NOT NULL,  -- @handle
    display_name    VARCHAR(100),
    bio             VARCHAR(160),
    location        VARCHAR(100),
    website_url     VARCHAR(512),
    profile_image_url VARCHAR(512),
    banner_image_url  VARCHAR(512),
    followers_count INT DEFAULT 0,
    following_count INT DEFAULT 0,
    tweet_count     INT DEFAULT 0,
    like_count      INT DEFAULT 0,
    created_at      DATETIME DEFAULT NOW(),
    is_verified     BOOLEAN DEFAULT FALSE,        -- Blue checkmark
    is_protected    BOOLEAN DEFAULT FALSE,        -- Private account
    INDEX idx_username (username),
    INDEX idx_created_at (created_at)
);
```

### Tweets Table (Manhattan KV — tweet_id → tweet JSON)
```sql
-- Represented in Manhattan as:
-- Key: tweet:{tweet_id}
-- Value: JSON blob

-- Logical schema for reference:
CREATE TABLE tweets (
    tweet_id            BIGINT PRIMARY KEY,       -- Snowflake ID
    user_id             BIGINT NOT NULL,
    text                VARCHAR(560),             -- 280 chars UTF-16
    lang                CHAR(5),                  -- 'en', 'ja', 'es'
    source              VARCHAR(100),             -- 'Twitter for iPhone'
    in_reply_to_user_id BIGINT,
    in_reply_to_tweet_id BIGINT,
    quoted_tweet_id     BIGINT,
    is_retweet          BOOLEAN DEFAULT FALSE,
    retweet_of_tweet_id BIGINT,
    media_ids           JSON,                     -- [media_id1, media_id2]
    hashtags            JSON,                     -- ["Olympics", "Gold"]
    mentions            JSON,                     -- [user_id1, user_id2]
    urls                JSON,                     -- [{url, expanded_url, title}]
    coordinates         POINT,                    -- Optional geolocation
    place_id            VARCHAR(50),              -- Twitter Places
    created_at          DATETIME NOT NULL,        -- Redundant with Snowflake but useful
    
    -- Denormalized counters (eventually consistent)
    like_count          INT DEFAULT 0,
    retweet_count       INT DEFAULT 0,
    reply_count         INT DEFAULT 0,
    quote_count         INT DEFAULT 0,
    view_count          BIGINT DEFAULT 0,
    
    INDEX idx_user_id_tweet_id (user_id, tweet_id DESC)  -- User timeline query
);
```

### Follow Graph (MySQL — sharded by follower_id)
```sql
CREATE TABLE follows (
    follower_id     BIGINT NOT NULL,
    followee_id     BIGINT NOT NULL,
    created_at      DATETIME DEFAULT NOW(),
    is_muted        BOOLEAN DEFAULT FALSE,
    PRIMARY KEY (follower_id, followee_id),
    INDEX idx_followee_id (followee_id, follower_id)  -- Get all followers of X
);
```

### Timeline Cache (Redis Sorted Sets)
```
Key: timeline:{user_id}
Value: Sorted Set
  Member: tweet_id (BIGINT as string)
  Score: tweet_id (Snowflake → time-ordered)
Max size: 800 entries per user (trim older entries)
TTL: None (user's timeline is persistent in cache until they become inactive)

Celebrity recent tweets:
Key: user_recent_tweets:{celebrity_user_id}
Value: List (LPUSH for each new tweet, LTRIM to keep last 800)
TTL: 24 hours (refreshed on each tweet by the celebrity)
```

### Likes Table (Manhattan KV)
```sql
-- Key: like:{tweet_id}:{user_id}  Value: timestamp
-- Key: user_likes:{user_id}  Value: sorted set of tweet_ids
-- Separate counter: like_count:{tweet_id} → int (atomic increment)

CREATE TABLE likes (
    tweet_id        BIGINT NOT NULL,
    user_id         BIGINT NOT NULL,
    created_at      DATETIME DEFAULT NOW(),
    PRIMARY KEY (tweet_id, user_id),
    INDEX idx_user_id (user_id, tweet_id DESC)  -- "Likes" tab on profile
);
```

### Trending Topics Store (Redis + Persistent)
```
Key: trending:global:5min
Value: Sorted Set
  Member: hashtag (string)
  Score: trend_score (float)
TTL: 5 minutes

Key: trending:US:30min
Value: Sorted Set (geo-filtered)
TTL: 30 minutes

Key: trending:topic:{hashtag}:metadata
Value: Hash {tweet_count, recent_tweet_ids, peak_time, context_text}
TTL: 24 hours
```

---

## 7. API Design

### Tweet Operations
```
POST /2/tweets
Headers: Authorization: Bearer {oauth_token}
Body:
{
  "text": "Hello World! #Hello @twitter",
  "reply": { "in_reply_to_tweet_id": "1234567890" },  // optional
  "media": { "media_ids": ["1146654567674912769"] },    // optional
  "quote_tweet_id": "9876543210",                       // optional
  "geo": { "place_id": "df51dec6f4ee2b2c" }           // optional
}
Response: 201 Created
{
  "data": {
    "id": "1702345678901234567",
    "text": "Hello World! #Hello @twitter",
    "edit_history_tweet_ids": ["1702345678901234567"],
    "created_at": "2024-06-19T12:34:56.000Z"
  }
}

DELETE /2/tweets/:id
Response: 200 { "data": { "deleted": true } }

GET /2/tweets/:id?tweet.fields=created_at,author_id,public_metrics
Response: 200 { "data": { "id": "...", "text": "...", "public_metrics": {...} } }
```

### Timeline Operations
```
GET /2/users/:id/timelines/home
  ?max_results=100
  &pagination_token={next_cursor}
  &tweet.fields=created_at,author_id,public_metrics,attachments
  &expansions=author_id,attachments.media_keys,referenced_tweets.id
  &user.fields=name,username,profile_image_url
  &media.fields=url,width,height,type

Response: 200
{
  "data": [
    {
      "id": "1702345678901234567",
      "text": "Hello World!",
      "created_at": "2024-06-19T12:34:56Z",
      "author_id": "12345678",
      "public_metrics": { "like_count": 1234, "retweet_count": 567 }
    },
    ...
  ],
  "includes": {
    "users": [{"id": "12345678", "name": "Alice", "username": "alice"}],
    "media": [...],
    "tweets": [...]  // referenced/quoted tweets
  },
  "meta": {
    "newest_id": "...",
    "oldest_id": "...",
    "result_count": 100,
    "next_token": "cursor_base64_encoded"
  }
}
```

### Search Operations
```
GET /2/tweets/search/recent
  ?query=elon musk lang:en -is:retweet
  &max_results=100
  &start_time=2024-06-19T00:00:00Z
  &end_time=2024-06-19T23:59:59Z
  &sort_order=recency  // or "relevancy"
  &tweet.fields=created_at,public_metrics,author_id
  
Twitter Query Language operators:
  "exact phrase"        Exact phrase match
  #hashtag              Hashtag search
  @mention              Mentions of user
  from:username         Tweets from specific user
  to:username           Replies to user
  lang:en               Filter by language
  is:retweet            Only retweets
  -is:retweet           Exclude retweets
  has:media             Only tweets with media
  has:links             Tweets with URLs
  place:US              Geo-filtered
  since:2024-01-01      Date range
```

### Follow Operations
```
POST /2/users/:id/following
Body: { "target_user_id": "target_id" }
Response: 200 { "data": { "following": true, "pending_follow": false } }

DELETE /2/users/:source_user_id/following/:target_user_id
Response: 200 { "data": { "following": false } }

GET /2/users/:id/followers
  ?max_results=1000
  &pagination_token={cursor}
Response: 200 { "data": [{user objects}], "meta": {"next_token": "..."} }
```

### Trends
```
GET /1.1/trends/place.json?id=1  // id=1 = Worldwide, id=2459115 = New York
Response:
[{
  "trends": [
    {
      "name": "#Olympics",
      "url": "http://twitter.com/search?q=%23Olympics",
      "promoted_content": null,
      "query": "%23Olympics",
      "tweet_volume": 1234567
    },
    ...
  ],
  "as_of": "2024-06-19T12:00:00Z",
  "created_at": "2024-06-19T11:45:00Z",
  "locations": [{"name": "Worldwide", "woeid": 1}]
}]
```

---

## 8. Scale Deep Dive

### Current State (2024) — Baseline
```
238M DAU
500M tweets/day
300K home timeline reads/second
5,787 tweet writes/second
80K search QPS
```

### 10x Scale (2.38B DAU, 5B tweets/day)
```
Home timeline reads: 3M QPS
Tweet writes: 58K QPS
Search: 800K QPS

Changes:
  - Increase Redis cluster for timeline cache (10x memory → ~15TB)
  - Elasticsearch: 10x shards, 10x indexing throughput
  - Kafka: increase partition count, more consumer groups
  - Manhattan: add more nodes (KV stores scale linearly)
  - Follow graph: partitioning strategy more aggressive sharding
  
Key new bottleneck: The Fanout Service
  At 5B tweets/day, a celebrity with 130M followers posting 5 times/day:
  5 × 130M = 650M write operations for ONE user
  At 10x scale: 6.5B writes just from that one celebrity
  
Solution enhancement at 10x:
  Introduce "tiered celebrity" — top 100 accounts get special treatment
  Their timelines NOT pre-computed for anyone; always merged at read time
  This saves billions of cache writes per day
```

### 100x Scale (Hypothetical — near-total global internet coverage)
```
At 100x, traditional database approaches break down:

Home timeline reads: 30M QPS
  Solution: Each user's timeline computed differently based on activity:
    Active users (logged in today): full cache in Redis
    Semi-active (last 7 days): partial cache, compute on demand
    Dormant (30+ days): no cache; full recompute on first login

Tweet writes: 580K QPS
  Solution: Write sharding more aggressive; regional write clusters
  (US tweets → US cluster, EU tweets → EU cluster)
  Cross-region read-your-writes consistency: accept 30s lag between regions

Search: 8M QPS
  Solution: Read-only replicas of Elasticsearch at CDN edge nodes
  Only real-time index (~7 days) needed at most PoPs
  Historical search centralized

Follow graph at 100x:
  Current MySQL follow graph doesn't scale to 10B users with 200 follows each
  = 2 trillion follow relationships
  Solution: Dedicated graph database (Neo4j, TigerGraph, or custom)
  Or: Key-value store: follower_list:{user_id} → compressed list of user_ids
  
Trending at 100x:
  Global counting requires aggregating across 100+ regions
  Approximate counting with HyperLogLog + Count-Min Sketch per region
  Global merge: each region reports top 10,000 trends → central aggregator merges
```

### 1000x Scale (Far Future)
```
Not realistic in the near future (would require 238B users = everyone on Earth
to be on Twitter and using it 1000x more intensively).

But the architectural changes:
  - Fully decentralized like ActivityPub/Mastodon federation
  - Blockchain-based identity and tweet ownership
  - P2P content delivery (no central CDN)
  - Local-first architecture (tweets cached on device, synced when online)
  
The fundamental limit: A single tweet from a user with 1B followers
in a 1000x world would require 1 TRILLION write operations.
No central infrastructure can handle that — you need P2P.
```

---

## 9. Real-World Architecture: How Twitter Actually Does It

### Technology Stack (Historical and Current)
```
Language evolution:
  2006: Ruby on Rails (the famous "fail whale" era)
  2009: Scala + Java (performance improvements, JVM ecosystem)
  2012+: Mix of Scala, Java, Python, C++ for different services
  2022+: Under Elon Musk, significant infrastructure reduction

Databases:
  MySQL (Gizzard sharding middleware) → users, follow graph
  Manhattan (custom distributed KV store) → tweets, timelines
  Redis → timeline cache, sessions, rate limiting
  Hadoop/HDFS → analytics, logs, ML training data
  Vertica → analytics queries
  
Messaging:
  Kafka → event streaming (tweet events, engagement events)
  Kestrel (custom MQ, now retired) → legacy message queue

Search:
  Lucene-based "Earlybird" servers → real-time tweet indexing
  Custom query routing ("Blender") → federated search across index shards

Caching:
  Twemcache → Twitter's fork of Memcached (optimized for their workload)
  Redis → sorted sets for timelines, pub/sub for real-time features

Infrastructure:
  Ran own data centers (not cloud) until 2021-2022
  Migrating to Google Cloud under Elon (partially)
  Custom hardware (Darwin servers, optimized for their workload)

CDN:
  Akamai for global media delivery
  Own edge PoPs for tweet API traffic
```

### The Famous Twitter Architecture Papers
```
1. "Rainbird" (2011): Real-time analytics on tweet events
   - Custom distributed counter system
   - Used for engagement metrics (likes, retweets viewed)
   
2. "Manhattan" (2014): Custom distributed key-value store
   - Built when MySQL + Gizzard couldn't handle tweet storage scale
   - Multi-tenant, pluggable backends (RocksDB, LevelDB, etc.)
   
3. "Snowflake" (2010): Distributed ID generation
   - Later open-sourced, inspired many similar implementations
   - Used as the tweet ID system to this day
   
4. "Earlybird" (2012): Real-time tweet search
   - Custom Lucene-based search with tweet-specific optimizations
   - Latency: new tweets searchable within ~7 seconds
   
5. "The Flock" (2010): Follow graph storage
   - Custom in-memory graph for following/followers
   - Later moved to MySQL with custom caching layer
```

### The "Fail Whale" Era (2008-2009)
```
Twitter's early outages (the iconic "fail whale" graphic) were caused by:
  1. Ruby on Rails monolith — single process, didn't scale
  2. MySQL scaling issues — too many joins, no sharding
  3. Caching layer (Memcached) cache stampede on popular tweets
  4. Fan-out done synchronously in the web request (blocking tweet creation!)
  
Solutions that fixed it:
  1. Service-oriented architecture (split monolith into services)
  2. MySQL sharding with Gizzard
  3. Asynchronous fanout (Kafka + background workers)
  4. Aggressive caching (Twemcache)
  5. Moved from Ruby to JVM (Scala/Java) for core services
```

### Post-Acquisition Changes (2022-2024)
```
Under Elon Musk's ownership:
  - 75% staff reduction (from ~7,500 to ~1,800 employees)
  - Significant infrastructure cost cutting
  - Removed many data centers, moved to cloud
  - Simplified some complex systems
  - Twitter Blue/Premium as revenue source
  - API monetization (free tier severely restricted)
  
Technical consequences:
  - Search quality degraded (fewer machines indexing)
  - Some features became less reliable
  - But core tweet delivery remained functional
  - Evidence that Twitter was over-engineered for its actual scale
    (too many humans managing infrastructure that could be automated)
```

---

## 10. Trade-offs Discussed

### Trade-off 1: Fanout on Write vs. Fanout on Read
```
Fanout on Write (push):
  Pros: O(1) read (just read from cache); great for high-read scenarios
  Cons: O(followers) writes per tweet; celebrity problem; wasted storage
        (if Bob never opens Twitter, his pre-computed timeline is wasted)

Fanout on Read (pull):
  Pros: O(1) write; no celebrity problem; no wasted storage
  Cons: O(following) reads per timeline load; high read latency;
        cannot support 300K QPS without massive DB fleet

Twitter's choice: Hybrid (write fanout for regular, read merge for celebrities)
This is the RIGHT answer for Twitter's specific access patterns.
Different for other apps: Instagram uses more pull-based (explore page),
Facebook uses more push-based (EdgeRank pre-computation).
```

### Trade-off 2: Chronological vs. Algorithmic Timeline
```
Chronological:
  Pros: Users understand it; transparent; trust it
  Cons: If you follow 500 accounts, you miss important tweets
  
Algorithmic (ranked):
  Pros: Shows you what you "actually want to see"; more engagement
  Cons: Opaque; filter bubble; users feel manipulated; trust issues

Twitter's evolution:
  2006-2022: Chronological (with "while you were away" ranked section)
  2022+: Algorithmic "For You" default, with chronological opt-in
  
The algorithm (Twitter's open-sourced "heavy ranker"):
  300+ features: engagement predictions, social graph affinity,
  content quality, topic relevance, recency
  
Technical implication:
  Algorithmic ranking requires running ML inference at read time:
  Timeline load → fetch candidate tweets → run ranker (ML model) →
  return ranked list → 200ms latency addition
  
  This requires: GPU clusters for online inference, feature stores,
  model serving infrastructure — entirely different system than
  chronological sort.
```

### Trade-off 3: Manhattan KV Store vs. Managed Database
```
Building Manhattan (custom KV store):
  Pros: Perfectly tuned for Twitter's access pattern
        No licensing costs (vs. Oracle)
        Team has full control and understanding
  Cons: Years of engineering effort to build and maintain
        Every new engineer must learn custom system
        No ecosystem of third-party tools

Using a managed database (Cassandra, DynamoDB, Bigtable):
  Pros: Battle-tested, ecosystem support, easier hiring
  Cons: Less control; vendor lock-in; might not fit access patterns perfectly

Twitter chose to build Manhattan because:
  - At their scale (~2008-2014), no managed solution handled their requirements
  - They had the engineering talent (ex-Yahoo! engineers)
  - The control was worth the investment
  
Today (2024): Newer companies should NEVER build custom databases.
Use Cassandra, DynamoDB, or Bigtable. Only at extreme scale
(Twitter's pre-2022 peak) does custom make sense.
```

### Trade-off 4: Retweet as Copy vs. Reference
```
Copy model:
  Pros: Simple DB queries; easy to handle original deletion
  Cons: Storage duplication; like count fragmentation; update anomalies
        (if original tweet text edited, copies don't update)

Reference model (Twitter's choice):
  Pros: No duplication; counts are authoritative on original
  Cons: Two-level fetch (retweet → original); handle deleted originals

Twitter chose reference for storage efficiency and count accuracy.
Most modern platforms (Instagram, TikTok) also use reference model for shares.
The engineering complexity of two-level fetch is manageable.
```

### Trade-off 5: Elasticsearch vs. Custom Search (Earlybird)
```
Elasticsearch:
  Pros: Open-source; maintained by elastic.co; easy to set up
  Cons: Not optimized for Twitter's specific workload (real-time, Snowflake IDs)
        General-purpose means overhead for Twitter's narrow use case

Custom Earlybird (Lucene-based):
  Pros: Optimized for tweet indexing (Twitter-specific optimizations)
  Cons: Maintenance burden; harder to hire for; not battle-tested by community

Twitter uses Earlybird (custom) for real-time search,
Elasticsearch for internal tooling and less latency-sensitive search.

Lesson: Don't build custom search unless you're Twitter-scale AND
have tried Elasticsearch first AND found it lacking.
```

---

## 11. Agent Discussion — Junior vs. Senior Engineer (20+ Q&A)

**Q1: What is the single hardest engineering problem at Twitter?**

Junior: Must be handling 500 million tweets per day at the write side?

Senior: The write side is actually manageable — 5,787 tweets/second is not extreme. The hardest problem is the HOME TIMELINE READ at 300,000 QPS. Every read requires combining tweets from up to 500 different accounts that a user follows, ranked in real-time, with the constraint that new tweets should appear within seconds of being posted. The celebrity problem compounds this — if you follow @Obama, you need his tweets merged in, but you can't afford to precompute his 130M follower timelines. The combination of scale (300K QPS), latency (<800ms P99), freshness (<5 seconds), and the celebrity exception makes this one of the hardest read problems in distributed systems.

---

**Q2: Why does Twitter use Redis sorted sets for timeline storage instead of just a database table?**

Junior: Because Redis is faster than a database?

Senior: That's part of it, but the specific reason is the data structure. A timeline is fundamentally a SORTED LIST — you need the most recent N tweets from followed users, in chronological order. Redis Sorted Sets are a perfect fit because:
1. ZADD to insert a tweet (O(log N))
2. ZREVRANGE to get the latest 200 tweets (O(log N + M) where M is returned items)
3. ZREMRANGEBYRANK to trim old tweets (keep last 800 entries)
4. The score IS the Snowflake tweet_id, which IS the timestamp — no secondary sort

With a SQL database, you'd need: `SELECT tweet_id FROM timeline WHERE user_id = ? ORDER BY tweet_id DESC LIMIT 200`. That requires an index scan, not a direct lookup. Redis reads are microseconds; MySQL reads are milliseconds. For 300K QPS, that difference matters enormously. Redis cluster for timeline cache: 238M users × 800 tweet IDs × 8 bytes = ~1.5TB. Very manageable for a Redis cluster.

---

**Q3: How does Twitter's Snowflake ID enable efficient range queries?**

Junior: Because it contains the timestamp?

Senior: Yes, but the key insight is that the tweet_id IS the sort key AND the time range filter simultaneously. Consider:
- "Get Alice's tweets from the last 24 hours": `WHERE tweet_id BETWEEN snowflake(NOW()-24h) AND snowflake(NOW())`
- No `created_at` column needed in the index — tweet_id alone is sufficient
- Timeline pagination: "give me tweets older than tweet_id X" → `WHERE tweet_id < X ORDER BY tweet_id DESC LIMIT 20`
- This means one B-tree index (on tweet_id) serves BOTH the sort AND the time filter — two queries in one

Without Snowflake, you'd need a composite index on (user_id, created_at, tweet_id) — three columns. With Snowflake, (user_id, tweet_id) is sufficient because tweet_id already encodes time. At Twitter's scale, this halves the index size and write amplification, saving significant storage.

---

**Q4: What happens to Bob's timeline when he follows 500 accounts vs. 5 accounts?**

Junior: With 500 accounts, the fanout is bigger — 500 accounts to pull from?

Senior: The impact depends on which model we're using:

With fanout-on-write (push model, regular users): Bob's follow count doesn't affect Bob's READ performance at all. His timeline is pre-computed regardless of whether he follows 5 or 5,000 accounts. The effect is on the WRITE side — each of those 500 accounts that posts a tweet now does one extra write to Bob's timeline cache.

With fanout-on-read (pull model): Bob following 500 accounts means 500 DB queries per timeline load. This is why pure fanout-on-read doesn't scale.

The REAL impact: If Bob follows 500 accounts and HALF of them are celebrities (>1M followers each), then on every timeline load, 250 celebrity feeds need to be merged. That's 250 Redis reads + a merge operation. Twitter's internal data shows that most users follow very few actual celebrities (maybe 3-5), so the merge is fast.

Twitter limits following to 5,000 accounts (Twitter rules) partially for this reason — an account following 50,000 people would cause unmanageable read-time merge complexity.

---

**Q5: How does the Trending Topics system avoid counting the same tweet's hashtag multiple times?**

Junior: Track which tweet IDs you've already counted?

Senior: That approach doesn't scale — you'd need to store every tweet ID seen in the last 24 hours (500M entries) to deduplicate. Instead, the Count-Min Sketch is a probabilistic approach that ACCEPTS some overcounting. Here's the key insight: for TRENDING purposes, exact counts don't matter. If #Olympics has been mentioned 5,234,123 times and the sketch says 5,234,189 (0.001% overcount), that doesn't change whether it's trending.

The DEDUPLICATION problem that DOES matter is: if one tweet is delivered to 10 analytics consumers (Kafka fanout), does it get counted 10 times? Solution: The Kafka consumer for trending only has ONE consumer group. Each Kafka partition has exactly one consumer — no double counting from the Kafka layer.

What about users posting the same hashtag 1000 times from 1000 fake accounts? That's spam detection, not counting deduplication. Twitter uses rate limiting (max tweets per account) and ML spam classifiers to filter these before they reach the trending counter.

---

**Q6: Walk me through what happens when @BarackObama tweets and how his 130 million followers see it.**

Junior: Obama tweets → server fans out to all 130 million timelines?

Senior: Let's trace the actual hybrid flow:

1. Obama's client POSTs tweet to Twitter API
2. API gateway validates OAuth token (Obama's is verified)
3. Tweet service writes tweet to Manhattan (tweet_id = Snowflake)
4. Tweet service publishes event to Kafka topic "tweet_create"
5. Fanout consumer picks up the Kafka event
6. Fanout consumer: checks Obama's follower count (130M > 1M threshold) → CELEBRITY mode
7. In celebrity mode: NO writes to any follower's timeline cache
8. Obama's tweet IS written to his own user_tweets sorted set (hot key, cached)
9. The fanout consumer is DONE — no 130M writes happened!

Now Bob (a follower) opens Twitter:
10. Timeline service fetches Bob's pre-computed timeline from Redis (100ms)
11. Timeline service checks Bob's celebrity follows list (cached): ["Obama", "Musk", "Taylor Swift"]
12. For each celebrity: fetch their recent tweets hot key from Redis (3ms per celebrity)
13. In-memory merge of Bob's regular timeline + celebrity tweets, sort by tweet_id (1ms)
14. Result set sent to client (total: ~150ms)
15. Bob sees Obama's tweet in his timeline within 150ms of Obama posting (likely much less)

The "magic": Obama tweeting affects ZERO follower timeline caches. It's all done at read time. But because celebrity "recent tweets" are cached in Redis, the read-time merge is fast (microseconds per celebrity).

---

**Q7: Why doesn't Twitter use a graph database for the follow graph?**

Junior: A graph database seems perfect for social networks?

Senior: Graph databases ARE perfect for social TRAVERSAL queries — "find friends of friends" or "show me tweets liked by people I follow." But Twitter's follow graph queries are much simpler:
- "Get all followers of user X" (reverse adjacency list lookup)
- "Get all users that X follows" (adjacency list lookup)
- "Does X follow Y?" (edge existence check)

These are simple key-value lookups! They don't require graph traversal. MySQL with the right indexes handles this perfectly:
```sql
-- Get all followers:
SELECT follower_id FROM follows WHERE followee_id = obama_id LIMIT 1000;
-- Index: (followee_id, follower_id) — covers this query perfectly

-- Does Bob follow Obama?
SELECT 1 FROM follows WHERE follower_id = bob AND followee_id = obama LIMIT 1;
-- Index: (follower_id, followee_id) — covers this query perfectly
```

Graph databases (Neo4j) add overhead for pattern matching and traversal that Twitter doesn't need for basic follow operations. They would add complexity without benefit. Twitter's "social graph" recommendations ("Who to Follow") DO use graph algorithms — but those run in batch (Hadoop jobs) not online, so a graph DB isn't needed there either.

---

**Q8: How does Twitter handle the "cold start" problem for new users with no followers?**

Junior: New users get shown popular tweets?

Senior: Twitter has several strategies for new users (called "onboarding" in Twitter's internal systems):

1. **Interest graph seeding**: During signup, Twitter asks you to select topics (Sports, Music, Tech, etc.) and suggests popular accounts. This seeds your follow graph immediately.

2. **"For You" tab**: The algorithmic timeline doesn't require following anyone — it shows popular tweets based on your inferred interests, location, and device signals. New users see this by default.

3. **Timeline cold start**: If a new user follows 20 accounts and only 3 have posted in the last 24 hours, the timeline would be sparse. Twitter backfills with trending tweets and tweets liked/retweeted by people you follow (second-degree engagement).

4. **Onboarding funnel**: Twitter actively guides new users to follow ≥30 accounts before letting them use the main feed. Data showed that users who follow 30+ accounts have dramatically higher retention.

From a system perspective: the cold start problem is mostly a product/recommendations challenge, not a fundamental infrastructure challenge. The infrastructure handles sparse timelines (just returns fewer tweets) without any issues.

---

**Q9: How do retweets affect the fanout calculation?**

Junior: If Bob retweets Alice's tweet, does it get fanned out again to Bob's followers?

Senior: Yes, and this is where Twitter's write amplification can get extreme. Let's trace a viral tweet:

1. Alice (1000 followers) tweets something clever → 1000 timeline writes (fanout)
2. Bob (50,000 followers) retweets it → retweet event created → 50,000 timeline writes
3. Carol (200,000 followers) retweets it → 200,000 timeline writes
4. @TechCrunch (10M followers) retweets it → 10M timeline writes

Total timeline writes for one original tweet that goes viral:
1,000 + 50,000 + 200,000 + 10,000,000 = ~10.25 million timeline writes

But here's the key: each retweet from a celebrity triggers the celebrity detection. @TechCrunch (10M followers) would be in celebrity mode — their 10M retweet doesn't cause 10M writes. Instead, @TechCrunch's recent tweets (including the retweet) are cached in their hot key.

This is WHY the celebrity threshold exists — it caps the maximum write amplification from any single retweet chain. Without it, one viral tweet could cause hundreds of millions of write operations.

---

**Q10: What's the consistency model for like counts on tweets?**

Junior: Strong consistency — every user should see the same like count?

Senior: Twitter uses EVENTUAL consistency for counters. Here's why:

When you like a tweet:
1. A "like" event is written to Manhattan (strong consistency for the FACT of liking)
2. The like_count on the tweet is incremented via a Redis INCR (atomic, fast)
3. The Redis counter is periodically flushed back to Manhattan/MySQL

The issue: Two users simultaneously see "5,234 likes" on a viral tweet. One likes it, the other likes it at the same millisecond. Without distributed locking (expensive), they might both see "5,235" instead of the correct "5,236."

Twitter's decision: This is acceptable. The exact like count doesn't need to be precise to 1. Users don't notice if a tweet shows "5,235" vs. "5,236." The approximate count (Redis) is good enough. The EXACT count can be reconciled in background batch jobs.

Strong consistency here would require distributed locks or CAS (compare-and-swap) operations across hundreds of servers serving millions of simultaneous like events — adding massive latency for zero user benefit.

The rule: Precision matters for transactions involving money. For social metrics, eventual consistency and approximations are acceptable.

---

**Q11: How does Twitter search index tweets within 15 seconds of posting?**

Junior: Write to Elasticsearch and it's immediately searchable?

Senior: Elasticsearch's near-real-time (NRT) guarantee means new documents appear in search after 1 second (one refresh cycle). But the pipeline includes more steps:

Tweet written (t=0) → Kafka published (t=0.1s) → Kafka consumer lag (t=1-3s) → Earlybird indexing (t=1s) → refresh cycle (t=1s) → searchable (t=3-6s total)

Twitter's Earlybird is actually faster than stock Elasticsearch because:
1. Earlybird refreshes every 1 second (vs. Elasticsearch default of 1 second, but Earlybird is tuned for tweets)
2. Earlybird is sharded by TIME — new tweets go only to the most recent shard, not all shards. This makes the "most recent" shard small and fast to refresh.
3. Earlybird keeps the real-time shard entirely in RAM (no disk I/O for recent tweets)

The 15-second SLA includes: network latency + Kafka lag + indexing + refresh + read path. With optimized infrastructure, Twitter typically achieves 7-10 seconds.

---

**Q12: What is "tweet hydration" and why is it important?**

Junior: Is it like fetching the full tweet object?

Senior: Exactly. Hydration is the process of converting tweet_ids (small numbers) into full tweet objects (rich JSON blobs). Here's why it matters:

Timeline cache stores ONLY tweet_ids (8 bytes each). This is intentional:
- 800 tweet_ids per user = 6.4KB per user = 1.5TB for 238M users ← fits in RAM
- 800 FULL tweet objects (~1KB each) per user = 762MB per user = 181 PETABYTES for all users ← impossible to cache

Hydration flow:
```
Timeline service gets: [tweet_id_1, tweet_id_2, ..., tweet_id_200]
         ↓
Batch hydration: fetch 200 tweet objects from Manhattan
         ↓
Multi-get: manhattan.get_multi([id1, id2, ..., id200])
           (one network roundtrip for all 200 — not 200 separate fetches!)
         ↓
Return rich tweet objects to client
```

The crucial optimization: BATCH MULTI-GET. If you fetched tweets one at a time, 200 tweets × 1ms per fetch = 200ms just for DB calls. With multi-get: 1 roundtrip × 5ms = 5ms for all 200 tweets. This 40x improvement is what makes timeline loads fast enough.

---

**Q13: How does Twitter handle DDoS attacks and rate limiting?**

Junior: Block IP addresses that make too many requests?

Senior: IP-based blocking is the weakest form of rate limiting (easily bypassed with bot farms). Twitter uses layered rate limiting:

Layer 1 — IP-based (at CDN/edge):
  - 300 API requests per 15 minutes per IP (Twitter's documented rate limit)
  - Burst protection: if IP sends 1000 requests in 1 minute, immediate block
  - Implementation: Nginx + Lua or edge firewall rules

Layer 2 — OAuth token-based:
  - Per-app rate limits (enterprise API customers have higher limits)
  - Different limits for different endpoints (search is more restricted than timeline)
  - Tracked in Redis: `INCR rate_limit:{app_id}:{endpoint}:{15min_bucket}`

Layer 3 — User-account-based:
  - Users can only tweet N times per hour (prevents tweet spam)
  - Like/follow rate limits per account
  - New accounts have lower limits (prevents mass account creation for bots)

Layer 4 — Global rate limiting (circuit breaker):
  - If a specific tweet goes viral and causes traffic spike, rate-limit reads of that tweet
  - "Breaking news" tweets get pre-cached aggressively before they go viral

DDoS specific: Anycast + Cloudflare/Akamai DDoS mitigation absorbs volumetric attacks before they reach Twitter's servers. Application-layer DDoS (HTTP floods) handled by WAF rules.

---

**Q14: What's the "thundering herd" problem specific to Twitter and how is it solved?**

Junior: When many users try to read the same viral tweet at once?

Senior: Twitter has two distinct thundering herd scenarios:

**Hot Key Problem:** When @Beyoncé announces she's pregnant on Twitter, that single tweet becomes the hottest key in Manhattan. Millions of people simultaneously want to read that tweet.

Solution: Twitter's "peanut butter" approach — spread the load across many cache layers:
1. CDN caches the tweet's JSON representation (L1 cache at edge)
2. Twemcache (Memcached) cluster caches it (L2 cache at datacenter)
3. Manhattan serves it only on cache miss (L3 — actual storage)

The CDN handles 99%+ of reads for viral tweets. Manhattan sees only cache misses.

**Timeline Cache Miss:** When millions of users simultaneously open Twitter after a major event (election results, Super Bowl) and everyone's cache is cold (they haven't opened Twitter in hours):

Solution: Probabilistic early expiration. Instead of all timelines expiring at the same time, stagger TTLs with jitter: `TTL = base_ttl + random(0, base_ttl * 0.1)`. This prevents synchronized mass-expiration.

Also: Background refresh — proactively refresh timelines for users predicted to open Twitter soon (e.g., active users at their typical daily login time). Don't wait for cache miss; pre-warm before it happens.

---

**Q15: How would you design the "Who to Follow" recommendation system?**

Junior: Suggest popular accounts in topics the user is interested in?

Senior: "Who to Follow" is a two-stage system:

Stage 1 — CANDIDATE GENERATION (reduce from 500M users to ~100 candidates):
  - Follow-graph expansion: Users that Alice's friends follow but Alice doesn't
  - Interest graph: Accounts that frequently post in Alice's interest areas
  - Collaborative filtering: "Users like Alice also follow..."
  - Graph algorithms (batch, Hadoop): PageRank-like scoring for influential accounts

Stage 2 — RANKING (rank ~100 candidates to show top 5):
  - ML model with features:
    * Content overlap (does the candidate tweet about Alice's topics?)
    * Social graph affinity (how many of Alice's friends follow them?)
    * Engagement rate of the candidate's recent tweets
    * Geographic proximity (local accounts for local users)
    * Recency (recently active accounts preferred)
  - The output: top 5 ranked candidates per user

Infrastructure:
  - Stage 1 runs in batch (Spark jobs, every few hours)
  - Results cached per user in Redis (TTL 24 hours)
  - Stage 2 runs online (ML inference) at request time when user opens "Who to Follow"
  - Candidate cache refreshed in background; ranking is fresh per request

---

**Q16: How does Twitter implement the "algorithmic timeline" (For You feed) technically?**

Junior: Run an ML model on candidate tweets?

Senior: Twitter open-sourced this in 2023. It's a multi-stage pipeline:

Stage 1: CANDIDATE GENERATION (~1,500 candidates from ~500M tweets)
  - In-network candidates: tweets from accounts you follow (500 candidates)
  - Out-of-network candidates: tweets from non-followed accounts you might like (1,000 candidates)
    * Using a graph traversal ("SimClusters" algorithm)
    * Based on accounts with similar follower patterns

Stage 2: RANKING (score and rank 1,500 candidates → top 500)
  - "Heavy Ranker" ML model (a neural network with 48M parameters)
  - 300+ features per tweet:
    * Author's historical engagement metrics
    * User's past engagement with this author
    * Tweet content embeddings (semantic similarity to user's interests)
    * Media presence (tweets with media rank higher)
    * Reply count, like count, retweet count
    * Recency score

Stage 3: FILTERING AND HEURISTICS (500 → 50 displayed tweets)
  - Block list filtering (blocked/muted users removed)
  - Diversity: no more than 2 consecutive tweets from same author
  - "You should not be shown" policies (content quality filters)
  - Spam/bot detection scores

Stage 4: MIXING (interleave with "Following" chronological tweets)
  - 50% "For You" (algorithmic) + 50% "Following" (chronological) in one feed
  - Users can toggle between tabs

This pipeline runs EVERY TIME a user opens Twitter (or pulls to refresh) and takes ~100ms end-to-end.

---

**Q17: How do you handle tweet deletion? What if a tweet has been retweeted 10,000 times?**

Junior: Just delete the tweet from the database?

Senior: Tweet deletion is complex because of all the references:

1. **Delete from Manhattan**: tweet_id → marked as deleted (soft delete, not physical delete)
   - Why soft delete? Hard delete would leave dangling references
   - Soft delete: tweet exists but has `is_deleted = true` flag

2. **Evict from caches**:
   - CDN: send cache invalidation for this tweet's URL (fast, CDN supports this)
   - Twemcache: delete the tweet_id key
   - Timeline caches: CAN'T easily remove from 10,000 retweeters' caches
     → Instead: when client fetches timeline and hydrates tweets, deleted tweets
       return a special "deleted" marker → client shows "Tweet unavailable"

3. **Handle the 10,000 retweets**:
   - Don't delete the 10,000 retweet records (too expensive)
   - When clients load those retweets, they fetch the original tweet → find it deleted
   - Clients show "[Original tweet has been deleted]"
   - This is the behavior you've seen on Twitter!

4. **Search index**:
   - Send delete command to Elasticsearch/Earlybird
   - Tweet removed from search results within ~15 seconds
   - (Same latency SLA as indexing)

5. **Legal "hard delete" (GDPR)**:
   - 30 days after soft delete, physical deletion from all storage
   - Except: if under legal hold (lawsuit), deletion paused per legal team instruction

---

**Q18: What causes the "Something went wrong. Try again" error on Twitter?**

Junior: Server is down?

Senior: Twitter's most common error patterns:

1. **Rate limiting (429 Too Many Requests)**: Most common cause. User or app exceeded API limits. Solution: Back off and retry with exponential backoff.

2. **Service degradation (503)**: A specific microservice (search, notifications) is slow or down. Twitter shows generic error because revealing which service is down is a security information leak.

3. **Thundering herd / cascade failure**: Breaking news causes massive traffic spike → search service gets overloaded → circuit breaker opens → timeline loads that include search results fail → domino effect across services.

4. **Database replication lag**: Primary DB is fine, but read replicas are 30 seconds behind. User posts tweet, immediately tries to read it → replica doesn't have it yet → empty result → "Try again" resolves (user retries, eventually hits replica with the tweet).

5. **Kubernetes pod restart**: Under Kubernetes, a pod restarting takes ~30 seconds to become ready. During that 30-second window, load balancer routes requests to the restarting pod → errors.

Twitter's architecture has multiple failure modes, but they're engineered to fail at the component level, not the whole site. The "Fail Whale" era (2008-2009) was whole-site failures. Modern Twitter shows localized errors ("notifications might be delayed") rather than total outages.

---

**Q19: How does Twitter's Kafka usage differ from a typical pub/sub system?**

Junior: Kafka stores messages, whereas traditional pub/sub drops messages after delivery?

Senior: That's the key difference, but Twitter exploits Kafka's durability in specific ways:

**Durability for replay**:
If the Fanout Service crashes while processing Obama's tweet, traditional pub/sub would lose that event. Kafka retains the event (for configurable retention, say 7 days). The Fanout Service restarts and replays from its last committed offset. No tweet is lost, no timeline update is missed.

**Multiple consumer groups**:
One tweet_create event in Kafka is consumed by:
- Fanout Service (timeline updates)
- Search Indexer (Earlybird updates)
- Notification Service (@mention alerts)
- Analytics Pipeline (engagement metrics)
- Ad targeting pipeline (contextual ad signals)

Each consumer group reads independently at its own pace. If the Analytics Pipeline is slow, it doesn't slow down the Fanout Service. They're decoupled.

**Backpressure handling**:
During traffic spikes (Super Bowl halftime), Kafka absorbs the burst:
- Tweet production rate: 5x normal
- Fanout Service processing rate: 1x normal (can't spin up instantly)
- Kafka buffers the backlog (hundreds of thousands of events)
- Fanout Service catches up over the next few minutes
- Timeline updates might lag 2-3 minutes during peak, then normalize

Without Kafka: Either the system drops tweet events under load, or writes block the tweet creation request (unacceptable latency). Kafka decouples production from consumption.

---

**Q20: If you were to redesign Twitter today from scratch, what would you do differently?**

Junior: I'd use Kubernetes and microservices from the start?

Senior: Kubernetes and microservices are fine, but the ARCHITECTURAL decisions matter more. Here's what I'd do differently:

**Keep:**
1. Snowflake IDs — still the best approach for distributed ID generation
2. Hybrid fanout (write for regular, read for celebrities) — still the right model
3. Redis sorted sets for timeline cache — optimal data structure
4. Kafka for event streaming — decoupling is essential at this scale

**Change:**

1. **Start with managed cloud (GCP Spanner or DynamoDB)** instead of custom Manhattan. Twitter spent years building Manhattan that Spanner/DynamoDB handles off-the-shelf today. Only migrate to custom if you outgrow cloud databases.

2. **GraphQL from day one** instead of REST. Twitter's API has dozens of endpoints that clients assemble manually. GraphQL lets clients specify exactly what data they need, reducing over-fetching. Reduces number of API calls (one query instead of 5).

3. **Use ClickHouse for analytics** instead of Vertica/Hadoop for tweet metrics. ClickHouse handles 500M tweets/day analytics queries in seconds, with familiar SQL, on commodity hardware. Easier ops than Hadoop.

4. **Event sourcing for the social graph**: Instead of mutable follow/unfollow records, store immutable events (FollowedEvent, UnfollowedEvent). Rebuild current follow state from events. Makes debugging easier ("why does Bob see Alice's tweets? Who followed whom when?")

5. **ActivityPub compatibility** — the fediverse (Mastodon, etc.) is growing. Building ActivityPub support from the start enables federation and makes Twitter's network effect less of a moat. Harder to do after the fact (Twitter has been exploring Bluesky/AT Protocol instead).

The meta-lesson: Twitter's architecture was CORRECT for its era. The technologies they built (Snowflake, Finagle RPC, Earlybird) were innovative. Today, those problems have open-source or cloud solutions. Start simple, use managed services, and only build custom when you've exhausted commercial options.

---

## 12. TOP 10 Interview Questions with Detailed Answers

### Question 1: Design Twitter's home timeline system

**Answer:**

The home timeline has two components: the write path (when someone tweets) and the read path (when someone loads their feed).

**Write path:**
```
1. Tweet is created → stored in Tweet DB (Manhattan/KV store)
2. Tweet event published to Kafka
3. Fanout Service consumes Kafka event:
   a. Check author's follower count:
      - Regular user (<1M followers): fanout on write
        → Get all follower IDs from Follow Graph
        → ZADD tweet_id to each follower's Redis timeline sorted set
        → Trim to last 800 entries
      - Celebrity (≥1M followers): skip write fanout
        → Only update celebrity's own recent tweets cache
```

**Read path:**
```
1. User requests home timeline
2. Timeline Service fetches user's timeline from Redis:
   ZREVRANGE timeline:{user_id} 0 199
3. Check if user follows any celebrities:
   If yes: fetch celebrity recent tweets from Redis hot keys
           merge in-memory with regular timeline
           sort by tweet_id (= time sort), take top 200
4. Batch hydrate tweet_ids → full tweet objects from Manhattan
5. Return tweets to client
```

**Why this works:**
- Regular users: reads are O(1) from Redis, very fast
- Celebrity handling: O(celebrities_followed) merge at read time, but celebrities_followed is small (~1-5 per typical user)
- Storage: 6.4KB per user timeline × 238M users = 1.5TB Redis — feasible
- Write amplification bounded: max writes per tweet = 1M (celebrity cutoff)

---

### Question 2: How would you design Twitter's search functionality?

**Answer:**

Twitter search has unique requirements: 500M new documents per day, freshness <15 seconds, 80,000 QPS.

**Architecture:**
```
Write path:
  Tweet → Kafka → Search Indexer → Earlybird (real-time)
                                 → Elasticsearch (full-text)

Read path:
  Search query → Search API → Query Parser → 
    Earlybird (last 7 days, in RAM) + Full-text Index (older) →
    Merge results → Rank by relevance + time → Return
```

**Index tiering:**
```
Tier 1 (Earlybird/Real-time): Last 7 days of tweets
  - Entirely in RAM (fast reads)
  - Accepts new tweets immediately (seconds to searchable)
  - Sharded by time (new tweets always go to latest shard)

Tier 2 (Historical): 7 days to 1 year
  - On SSD storage
  - Slightly slower (disk reads)
  - Batch updates acceptable

Tier 3 (Archive): Older than 1 year
  - Compressed on HDD/object storage
  - Very slow (rarely queried)
  - Premium feature for searching old tweets
```

**Query language support:**
Parse `#Olympics lang:en -is:retweet since:2024-01-01`:
1. Tokenize and parse into Lucene query
2. Apply filters (lang, is:retweet, date range)
3. Execute against index tiers
4. Score with: TF-IDF (text relevance) × recency score × engagement score

---

### Question 3: Design the trending topics feature

**Answer:**

**Counting approach:**
```
Count-Min Sketch (CMS) per time window:
  5-minute window   → fast-rising trends
  30-minute window  → sustained trends
  24-hour window    → daily trends

CMS update (for each tweet):
  For each hashtag in tweet:
    For each of K hash functions:
      sketch[hash(hashtag) % width]++

CMS query (count for a hashtag):
  return min(sketch[hash_1(tag) % W], sketch[hash_2(tag) % W], ..., sketch[hash_K(tag) % W])
```

**Trend score:**
```
trend_score(tag, t) = 
  (cms_count(tag, 5min) × 3
 + cms_count(tag, 30min) × 2  
 + cms_count(tag, 24hr) × 1)
×  velocity_factor(tag)

velocity_factor = current_hour_count / historical_average_for_this_hour_of_week
(Accounts for "Sunday sports always has football tags" — normalizes by baseline)
```

**Personalization:**
```
1. Global trending: computed centrally across all tweets
2. Country trending: computed per geo-cluster (US, UK, JP, etc.)
3. City trending: computed per metro area
4. Personalized: global trends filtered by user's interest graph
   (if user never engages with sports, filter out sports trending topics)
```

**Infrastructure:**
```
Kafka → Storm/Spark Streaming topology:
  Topology node 1: Extract hashtags from tweet events
  Topology node 2: Update per-time-window Count-Min Sketches
  Topology node 3: Compute trend scores
  Topology node 4: Update Redis sorted set (ZADD trending:{region} {score} {hashtag})
  
Output: Redis ZREVRANGE trending:US 0 9 → top 10 US trends
Update frequency: every 30 seconds
```

---

### Question 4: How would you handle the celebrity problem at Twitter? Define your approach.

**Answer:**

The celebrity problem: if @BarackObama (130M followers) tweets, fanning out to 130M timeline caches is prohibitively expensive.

**Detection criterion:** Celebrity = user with ≥ 1M followers (configurable threshold)

**Two-tier fanout strategy:**

**Tier 1: Regular users (< 1M followers)** — Fanout on Write
```
When Alice (1K followers) tweets:
  Fanout Service → get Alice's follower IDs (1K) →
  ZADD tweet_id to each follower's Redis timeline →
  Cost: 1K writes per tweet × Twitter's write QPS = manageable
```

**Tier 2: Celebrities (≥ 1M followers)** — Fanout on Read
```
When Obama (130M followers) tweets:
  Fanout Service → detect celebrity → NO fanout →
  Just update Obama's own recent_tweets list in Redis
  
When Bob (follows Obama) loads timeline:
  Timeline Service → fetch pre-computed timeline from Redis (contains non-celebrity tweets) →
  Check Bob's celebrity follows: [Obama, Taylor Swift] →
  Fetch Obama's recent tweets (Redis) + Taylor's recent tweets (Redis) →
  Merge in-memory → return combined timeline
  Cost: O(celebrities_followed) extra Redis reads per timeline load
```

**Edge cases:**
- New celebrity: account gains 1M followers → switch from write-fanout to read-merge. Historical followers who had this person's tweets pre-computed in their timelines: let those age out naturally (timeline is rolling 800 entries). New followers automatically get read-merge.
- Celebrity unfollowed: Bob unfollows Obama → remove Obama from Bob's celebrity_follows list → Obama's tweets no longer merged into Bob's timeline.
- Celebrity posts at 5 QPS (rate limiting): Even if fan behavior causes 300K simultaneous timeline loads by followers, each load just reads Obama's 200-tweet recent list from Redis. Hot key handled by Redis replication (read replicas).

---

### Question 5: Design the retweet system

**Answer:**

Retweet = sharing someone else's tweet to your followers. Design decision: REFERENCE model (not copy).

**Data model:**
```sql
CREATE TABLE retweets (
    retweet_id      BIGINT PRIMARY KEY,  -- Snowflake ID
    retweeting_user_id BIGINT NOT NULL,
    original_tweet_id  BIGINT NOT NULL,
    created_at      DATETIME NOT NULL,
    INDEX idx_original (original_tweet_id, created_at),
    INDEX idx_retweeter (retweeting_user_id, created_at)
);
```

**Retweet flow:**
```
1. Bob retweets Alice's tweet_id 12345:
   a. Create retweet record: {retweet_id: 99999, retweeter: bob, original: 12345}
   b. Increment original tweet's retweet_count (Redis INCR)
   c. Publish retweet event to Kafka
   d. Fanout Service: treat retweet as a tweet from Bob's perspective
      → Write retweet_id 99999 to Bob's followers' timelines
      (Bob's followers see "Bob retweeted Alice's tweet")

2. Timeline rendering:
   Client receives retweet_id 99999
   → Fetch retweet record: {original_tweet_id: 12345}
   → Fetch original tweet: Alice's tweet text
   → Render: "Bob retweeted" + Alice's tweet content

3. Undo retweet:
   → Delete retweet record
   → Decrement original tweet's retweet_count
   → Remove retweet_id from timelines (lazy: timeline loads will return 404 for retweet_id → filtered client-side)
```

**Why not copy model?**
- Storage: if a tweet is retweeted 1M times, 1M copies waste storage
- Count accuracy: likes on the copy vs. the original diverge
- Edit handling: if original tweet is edited, copies go stale
- The two-level fetch overhead (retweet_id → original_tweet_id → tweet content) is only 1 extra join in the DB or 1 extra Redis lookup — negligible.

---

### Question 6: Design Twitter's notification system

**Answer:**

Notifications are triggered by: likes, retweets, replies, @mentions, new followers, DMs, tweet edits.

**Architecture:**
```
Event Source (Kafka) → Notification Processor → Notification Store → Delivery

Events:
  like_event:     {liker_id, tweet_id, tweet_author_id}
  retweet_event:  {retweeter_id, original_tweet_id, tweet_author_id}
  reply_event:    {replier_id, tweet_id, parent_tweet_author_id}
  mention_event:  {tweet_id, mentioned_user_ids}
  follow_event:   {follower_id, followee_id}
```

**Processing:**
```python
def process_like_event(event):
    notification = {
        "recipient_id": event.tweet_author_id,
        "type": "LIKE",
        "actor_id": event.liker_id,
        "tweet_id": event.tweet_id,
        "created_at": now()
    }
    
    # Aggregation: "@Alice and 47 others liked your tweet"
    # Aggregate likes for same tweet within 1 hour
    aggregate_key = f"notif_agg:like:{event.tweet_id}:{hour_bucket}"
    redis.sadd(aggregate_key, event.liker_id)
    redis.expire(aggregate_key, 3600)
    
    # Store notification
    store_notification(notification)
    
    # Deliver
    if is_user_online(event.tweet_author_id):
        push_via_websocket(event.tweet_author_id, notification)
    else:
        push_via_fcm_apns(event.tweet_author_id, notification)
```

**Notification Store:**
```
Key: notifications:{user_id}
Type: Redis List (LPUSH for new notifications, LTRIM to keep last 200)
For older notifications: Cassandra persistent store
TTL: 30 days (notifications older than 30 days are cleared)
```

**Delivery:**
```
Online users: WebSocket push (same connection used for live tweet updates)
Offline users: FCM (Android) or APNs (iOS) push notification
  - Content included (Twitter allows message preview in notification unlike WhatsApp)
  - Example: "@BarackObama liked your tweet: 'Hello world...'"

Rate limiting: Max 1 notification per user per minute (deduplication)
  Anti-spam: If you get 10,000 likes in 1 minute (viral tweet), you
  receive "X is trending and others liked your tweet" not 10,000 individual alerts
```

---

### Question 7: Explain the CAP theorem trade-offs in Twitter's architecture

**Answer:**

Twitter operates under different CAP choices for different subsystems:

**Tweet creation → CP (Consistency + Partition Tolerance)**
```
When you post a tweet, it must be durably stored. If the primary DB is unavailable:
  → Return error to user ("Tweet failed to post")
  → User retries
We choose CONSISTENCY over AVAILABILITY for the write operation.
Reason: A "phantom tweet" (tweet the user thinks posted but didn't) is worse than a visible error.
```

**Home timeline reads → AP (Availability + Partition Tolerance)**
```
If the timeline cache is partially unavailable:
  → Return the tweets we CAN get (available subset)
  → Accept INCONSISTENCY (missing some tweets) over UNAVAILABILITY
  → User might miss some tweets in their timeline temporarily
Reason: "Timeline looks slightly incomplete" is acceptable.
         "Timeline is completely unavailable" is not.
```

**Like and retweet counts → AP with Eventual Consistency**
```
Like counts use Redis (fast, best-effort, eventually persistent):
  → Counts might be slightly stale (Redis → MySQL flush lag)
  → Counts might be slightly inaccurate during network partition
  → This is fine: exact like count has no transactional meaning
Reason: Approximate metrics >> unavailable metrics.
```

**Follow relationship → CP**
```
When Bob follows Alice:
  → This must be persisted reliably (affects Alice's follower count, Bob's feed)
  → Network partition → return error, user retries
Reason: Silently failing to record a follow relationship is a data integrity issue
        that affects both users' experience.
```

**Key takeaway:**
Twitter is not a single CAP choice — it's dozens of independent subsystems each making the right CAP trade-off for their specific requirement. The system appears highly available overall because the components that users care most about (viewing tweets) are AP, while the components where correctness matters (posting, following) are CP.

---

### Question 8: How would you design Twitter to scale to 10x current load?

**Answer:**

10x load: 2.38B DAU, 5B tweets/day, 3M home timeline reads/QPS.

**Layer-by-layer 10x scaling plan:**

**API Layer:**
```
Current: Few thousand API servers
10x: 10x more API servers (stateless, horizontally scalable)
No architecture change needed — just more machines.
```

**Timeline Cache (Redis):**
```
Current: ~1.5TB for 238M user timelines
10x: ~15TB for 2.38B user timelines
Solution: Redis cluster with 150 nodes × 100GB RAM each
Data: consistent hash ring for user_id → Redis node mapping
No architecture change — Redis cluster scales horizontally.
```

**Fanout Service:**
```
Current: handles fanout for 500M tweets/day with regular users
10x: 5B tweets/day
  
Bottleneck: Write throughput to Redis
Current: 500M tweets/day × avg 200 followers = 100B Redis writes/day
10x: 1 trillion Redis writes/day

Solution: Pipeline Redis writes (batch them)
  Instead of 200 individual ZADD calls, use Redis pipeline:
  pipeline.zadd(timeline:user1, ...)
  pipeline.zadd(timeline:user2, ...)
  ... (batch of 100)
  pipeline.execute()
  → 100x fewer network roundtrips
  
Reduce celebrity threshold from 1M to 100K followers at 10x:
  Accounts with 100K-1M followers become "mini-celebrities"
  Use lighter fanout: fanout to only active followers (logged in last 7 days)
  Non-active followers get pull-on-login behavior
```

**Tweet Storage (Manhattan):**
```
Current: 500GB/day text, ~15PB cumulative
10x: 5TB/day text, 150PB cumulative

Solution: Manhattan is designed for horizontal scaling (consistent hashing)
Add more storage nodes. No architecture change.
Storage compression: tweet text compresses 3:1 → effective 50PB at 10x
Tiered storage: tweets older than 1 year moved to cold storage (cheaper)
```

**Search (Earlybird/Elasticsearch):**
```
Current: 500M tweets/day indexed at 80K QPS search
10x: 5B tweets/day at 800K QPS search

Earlybird: 10x more indexing shards
  Split "real-time" index (last 7 days) across 10x more nodes
  Query routing: fan out to all shards, merge results

At 800K search QPS, caching becomes critical:
  Cache top 1M search queries (Memcached): "elon musk", "#Olympics", etc.
  Cache hit rate for popular queries: ~80%
  Effective DB load: 800K × 0.2 = 160K QPS to Earlybird (manageable)
```

---

### Question 9: How does Twitter handle the "missing tweet" problem? (Eventual consistency in timelines)

**Answer:**

The "missing tweet" problem: Alice tweets. Bob follows Alice. Bob loads his timeline immediately. He doesn't see Alice's tweet.

**Why this happens:**
```
Timeline sequence:
  t=0:    Alice posts tweet (Kafka event published)
  t=0.5s: Kafka consumer receives event
  t=1.0s: Fanout Service begins writing to follower timelines
  t=2.0s: Fanout completes (1000 followers updated)
  t=0.1s: Bob loads timeline (BEFORE fanout completes!)
  
  Bob sees a timeline that doesn't include Alice's tweet yet.
```

**This is intentional:** Twitter's SLA for timeline freshness is "eventually consistent." The tweet will appear in Bob's timeline within a few seconds (or on next refresh). This is documented behavior.

**Mitigations:**

1. **Kafka priority queues**: If Bob follows Alice (friend), Alice's tweets get higher priority in the fanout queue vs. accounts Bob rarely interacts with. High-priority tweets fan out faster.

2. **"New Tweets Available" notification**: Twitter client polls a lightweight "has new tweets?" endpoint every 30-60 seconds. When the fanout completes, this endpoint returns true → client shows "See 1 new tweet" button → Bob taps and sees Alice's tweet. This masks the eventual consistency gap.

3. **Read-your-own-writes**: Alice should always see her own tweet immediately. Implementation: After Alice posts, her own timeline is updated SYNCHRONOUSLY (not via Kafka), before returning the success response to Alice's client.

4. **Grace period for recently-active users**: If Bob is in an active session, the fanout for his timeline is prioritized. Dormant users (not logged in) can wait longer for fanout.

---

### Question 10: What are the biggest lessons from Twitter's engineering history?

**Answer:**

Twitter's engineering history contains lessons applicable to any large-scale system:

**Lesson 1: Premature optimization vs. "fail-fast" architecture**
```
Early Twitter used synchronous fanout (tweet → update ALL timelines → return OK).
This worked at 50K users. At 500K users, a popular tweet could make the API
response take 30+ seconds. Lesson: Separate write acknowledgment from
write propagation. Return "tweet posted" immediately; fan out asynchronously.
```

**Lesson 2: The right data structure matters more than the right database**
```
Timeline as MySQL table vs. Redis Sorted Set:
  MySQL: 300K QPS × "SELECT ... ORDER BY created_at DESC LIMIT 200" = database meltdown
  Redis Sorted Set: 300K QPS × ZREVRANGE = trivial (microseconds per operation)
  
The data structure (sorted set) was the key insight. Redis is fast, but
the right data structure on ANY fast storage would work.
```

**Lesson 3: Build for your 99th percentile, not your average**
```
Twitter's average tweet has ~200 followers. If you build only for the average:
  → Your system handles 200 writes per tweet fine
  → @BarackObama tweets → 130M writes → system collapses
  
Always identify and design for your outliers (celebrities, viral content, traffic spikes).
```

**Lesson 4: Distributed systems fail in unexpected ways**
```
"Fail Whale" was caused by a cascade: MySQL slow → web workers hung waiting
→ all web workers occupied → new requests queued → queue full → requests dropped → 503
One slow query took down the whole site.
Lesson: Timeouts, circuit breakers, and bulkheads isolate failures.
A slow DB query should never cascade to a full site outage.
```

**Lesson 5: Optimize for the common case, handle the uncommon case differently**
```
The hybrid fanout (write for regular, read for celebrities) is a perfect example:
  99.99% of accounts have < 1M followers → optimize for them (write fanout)
  0.01% of accounts have > 1M followers → special handling (read merge)
  
Don't design a generic solution that handles both cases equally badly.
Identify the 99% case and optimize ruthlessly for it.
```

**Lesson 6: The human cost of scale**
```
Twitter went from 50 to 5,000 engineers managing increasingly complex systems.
By 2022, complexity had made the system brittle — a change in one service
could cascade to failures elsewhere. The mass layoff (2022-2023) was chaotic,
but the core systems survived, suggesting the system was OVER-staffed
for its actual complexity. 
Lesson: Fight complexity aggressively. Every custom system, every microservice,
every piece of infrastructure requires human maintenance indefinitely.
Build only what you absolutely must.
```

**Lesson 7: Know when to buy vs. build**
```
2006-2012: Twitter had to build everything (no cloud, no managed services)
  Manhattan (KV store), Snowflake (ID gen), Finagle (RPC), Earlybird (search)
  All custom-built because the commercial options didn't exist or didn't scale.

2024: Every one of these has a managed equivalent:
  Manhattan → DynamoDB or Cassandra
  Snowflake → Distributed ID libraries (e.g., sonyflake, flake)
  Finagle → gRPC + Envoy
  Earlybird → Elasticsearch with tuning

Modern companies should NOT recreate Twitter's stack.
Use managed services until you have a concrete reason not to.
```

---

*End of Case Study 28: Design Twitter*

---

**Key Takeaways:**
1. The hybrid fanout (write for regular users, read for celebrities) is Twitter's defining architectural innovation
2. Redis Sorted Sets are the perfect data structure for timeline storage — time-ordered, trimmed, and fast
3. Twitter Snowflake IDs embed timestamps, making tweet_id the sole sort key for chronological timelines
4. The read/write ratio (1000:1) means optimizing reads is far more impactful than optimizing writes
5. Trending topics use probabilistic counting (Count-Min Sketch) — exact counts aren't needed
6. CAP theorem trade-offs differ per subsystem: tweets use CP, timelines use AP, counts use eventual consistency
7. The "fail whale" era teaches us: decouple writes from synchronous fanout; use async pipelines
8. Twitter's open-sourced recommendation algorithm shows: algorithmic timelines require ML infrastructure (feature stores, online inference, ranker training)
9. At scale, the data structure choice matters as much as the database choice
10. Build managed-service-first; only build custom infrastructure when commercial options demonstrably fail
