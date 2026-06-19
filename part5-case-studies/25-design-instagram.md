# System Design Case Study: Instagram

> "A picture is worth a thousand words — and at Instagram scale, a thousand servers."

---

## 1. Introduction and Scale

Instagram is one of the world's largest photo and video sharing social networks. Originally launched in 2010, it was acquired by Facebook (Meta) in 2012 for $1 billion. Today it operates at staggering scale:

- **500 million Daily Active Users (DAU)**
- **1 billion Monthly Active Users (MAU)**
- **100 million photos/videos uploaded per day**
- **4.2 billion likes per day**
- **500 million Stories views per day**
- **Over 1 trillion photos stored in total**
- **~50 billion photos served per day**
- Peak traffic: millions of requests per second

Understanding how Instagram is architected helps us learn some of the most important distributed systems patterns in use today.

---

## 2. Requirements Gathering

### 2.1 Functional Requirements

**Core Features:**
1. Users can upload photos and short videos
2. Users can follow/unfollow other users
3. Users can view a personalized feed of photos from people they follow
4. Users can like and comment on posts
5. Users can view a user profile and their posts
6. Users can search for people, hashtags, and locations
7. Users can post Stories (photos/videos that disappear after 24 hours)
8. Users receive notifications (likes, comments, follows, mentions)
9. Users can send direct messages (DMs)
10. Users can explore trending content (Explore page)

**Out of Scope (for this design):**
- Live streaming (Instagram Live)
- Shopping features
- Reels (TikTok-like short videos)
- Ads serving

### 2.2 Non-Functional Requirements

1. **High Availability:** 99.99% uptime (< 52 minutes downtime/year)
2. **Low Latency:** Feed load < 200ms p99; Photo upload < 2 seconds
3. **Durability:** Photos must never be lost (11 nines of durability)
4. **Eventual Consistency:** Feed may be slightly stale (seconds), but profile views should be consistent
5. **Scalability:** Must handle 10x traffic spikes (viral posts, events)
6. **Security:** Private accounts, content moderation, NSFW filtering
7. **Global reach:** Users across 200+ countries, need CDN

---

## 3. Back-of-Envelope Estimation

### 3.1 User and Traffic Estimates

```
Daily Active Users (DAU):            500 million
Monthly Active Users (MAU):          1 billion
Photo uploads per day:               100 million
Average photo size (after compress): 200 KB
Average video size:                  3 MB
Percentage video uploads:            15%
Percentage photo uploads:            85%

Daily upload volume:
  Photos: 85M * 200KB  = 17 TB/day
  Videos: 15M * 3MB    = 45 TB/day
  Total:                 62 TB/day = ~2.6 GB/second ingestion

Per year: 62 TB * 365  = ~22 PB/year new content
```

### 3.2 Read QPS (Feed, Profile, Photo Serving)

```
Feed reads per DAU per day:  ~10 sessions * 20 posts/session = 200 posts viewed
Total feed item views/day:   500M * 200 = 100 billion
Per second (feed metadata):  100B / 86400 = ~1.2 million QPS

Photo/video serving:
  Average 50 photos per session, 10 sessions/day
  500M DAU * 500 photos/day = 250 billion photo views/day
  250B / 86400               = ~2.9 million photo serves/second

Peak multiplier (5x):         ~14.5 million photo serves/second at peak
```

### 3.3 Write QPS

```
Photo uploads:    100M / 86400 = ~1,157 uploads/second
Likes:            4.2B / 86400 = ~48,611 like writes/second
Comments:         ~500M / 86400 = ~5,787 comment writes/second
Follow actions:   ~50M / 86400  = ~578 follows/second
```

### 3.4 Storage Estimation (5-year horizon)

```
Content storage:    22 PB/year * 5 = 110 PB
Metadata (DB):
  Posts:            100M posts/day * 365 * 5 = 182.5B posts
                    ~500 bytes/post metadata  = ~91 TB
  Users:            1B users * 1KB/user       = 1 TB
  Likes:            4.2B/day * 365 * 5 * 16B  = ~122 TB
  Followers:        ~30B edges * 16B           = ~480 GB

CDN Cache (hot content): ~2 PB
```

---

## 4. High-Level Design

### 4.1 Architecture Overview

```
                    +------------------------------------------+
                    |              CLIENTS                      |
                    |   iOS App    Android App    Web Browser   |
                    +------------------+-----------------------+
                                       |
                    +------------------v-----------------------+
                    |         LOAD BALANCER / CDN              |
                    |   (CloudFront/Akamai for static assets)  |
                    |   (L7 Load Balancer for API traffic)     |
                    +------+-----------------------------------+
                           |
         +-----------------+-----------------+
         |                 |                 |
+--------v--------+ +------v------+  +-------v--------+
|   API Gateway   | | Media Upload|  | CDN Edge Node  |
| (Auth, Rate     | |  Service    |  | (Photo/Video   |
|  Limiting,      | |             |  |  Delivery)     |
|  Routing)       | +------+------+  +----------------+
+--------+--------+        |
         |          +------v---------+
         |          | Object Storage |
         |          |  (S3) +        |
         |          |  Transcoding   |
         |          | Workers        |
         |          +----------------+
         |
+--------v--------------------------------------------+
|              MICROSERVICES LAYER                     |
|                                                      |
|  +----------+  +----------+  +------------------+   |
|  |  User    |  |  Feed    |  |   Post / Media   |   |
|  |  Service |  |  Service |  |   Service        |   |
|  +----------+  +----------+  +------------------+   |
|                                                      |
|  +----------+  +----------+  +------------------+   |
|  |  Search  |  |  Story   |  |  Notification    |   |
|  |  Service |  |  Service |  |  Service         |   |
|  +----------+  +----------+  +------------------+   |
|                                                      |
|  +----------+  +----------+  +------------------+   |
|  | Comment  |  |  Like    |  |  Follow Graph    |   |
|  | Service  |  |  Service |  |  Service         |   |
|  +----------+  +----------+  +------------------+   |
+------------------------------------------------------+
         |
+--------v--------------------------------------------+
|                  DATA LAYER                          |
|                                                      |
|  +------------+  +-------------+  +--------------+  |
|  | PostgreSQL |  |  Cassandra  |  |    Redis     |  |
|  | (Users,    |  | (Feed,      |  | (Cache,      |  |
|  |  Posts,    |  |  Counters,  |  |  Sessions,   |  |
|  |  metadata) |  |  Stories)   |  |  Feed cache) |  |
|  +------------+  +-------------+  +--------------+  |
|                                                      |
|  +--------------+  +----------------+               |
|  | ElasticSearch|  |   Kafka        |               |
|  | (Search,     |  | (Event Stream, |               |
|  |  Explore)    |  |  Fanout)       |               |
|  +--------------+  +----------------+               |
+------------------------------------------------------+
```

---

## 5. Deep Dive: Each Component

### 5.1 Photo/Video Upload Pipeline

When a user uploads a photo or video, the following pipeline executes:

```
Step 1: Client-side preprocessing
  - Resize to max dimensions for bandwidth savings
  - Strip EXIF data if privacy mode is on
  - Apply filters locally (GPU shaders on device)

Step 2: Presigned URL generation
  - Client requests upload URL from API server
  - Upload service returns S3 presigned URL
  - Client uploads DIRECTLY to S3 (bypasses app servers)
  - This eliminates a massive bandwidth bottleneck

Step 3: S3 Upload Event
  - S3 emits event notification to Kafka topic "media.uploaded"

Step 4: Photo processing workers (Kafka consumers)
  - Generate multiple sizes:
      thumbnail  150 x 150 px  (profile grids, feed grid)
      small      320 px wide   (low-bandwidth clients)
      medium     640 px wide   (standard mobile)
      large     1080 px wide   (Retina/high-res)
  - Convert to WebP for web clients (40% smaller than JPEG)
  - Run NSFW/content moderation ML model
  - Extract metadata (location, device, timestamp)

Step 5: Video processing workers
  - Transcode to multiple bitrates: 360p, 720p, 1080p
  - Generate thumbnail frame (frame at 1 second)
  - HLS segmentation for adaptive bitrate streaming
  - Audio track extraction and processing

Step 6: CDN Push
  - Processed media pushed to CDN edge nodes worldwide
  - Cache-Control: max-age=31536000, immutable

Step 7: Metadata write to PostgreSQL
  - post_id, user_id, caption, media URLs, hashtags
  - Publish to Kafka "post.created" topic

Step 8: Feed Fanout
  - Async fanout worker fans out to followers' feed caches
```

**Key Design Decision — Presigned URLs:**
Rather than routing upload bytes through application servers, we generate a presigned S3 URL and let clients upload directly. This eliminates a bandwidth bottleneck on our API tier.

**Alternatives considered:**
- Chunked multipart upload through API servers: rejected (bandwidth cost, latency)
- WebSocket for upload progress: used only for large video uploads
- Client-side compression: yes, always applied before upload

### 5.2 Feed Generation — The Core Problem

The feed is Instagram's most important feature. When a user opens the app, they see a relevant, recent set of posts from people they follow.

**Two Fundamental Approaches:**

#### Approach A: Fanout on Write (Push Model)

```
When User A (with 1,000 followers) posts:
  - Look up all of User A's followers
  - For EACH follower, append post_id to their feed cache in Redis
  - Feed reads are O(1): just read the pre-computed sorted set

Pros:
  + Read is extremely fast (feed already computed)
  + Feed load time under 10ms
  + Simple read path

Cons:
  - Write amplification: 1 post -> 1,000 Redis writes
  - Celebrity with 200M followers: 1 post = 200M Redis writes
  - Inactive users waste cache space (they never open the app)
  - Storage proportional to total follower edges
```

#### Approach B: Fanout on Read (Pull Model)

```
When User B opens feed:
  - Get list of all users B follows (say 1,000 users)
  - For each followed user, fetch their N most recent posts
  - Merge all results and sort by timestamp
  - Return top K posts

Pros:
  + Write is O(1): just write one post record
  + No storage explosion from fanout
  + No wasted writes for inactive users

Cons:
  - Read is expensive: O(following_count) DB queries per load
  - High latency for users who follow many people
  - Database hotspots on popular accounts' post tables
  - Scales poorly: 1M DAU each following 500 people = 500M queries/feed-load cycle
```

#### Instagram's Actual Approach: Hybrid Model

```
Post Created by User A
         |
         +--- Is User A a "celebrity" (> 1M followers)?
         |
    YES --+                              NO --+
         |                                   |
         v                                   v
  Fanout on Read                     Fanout on Write
  - Post stored once in DB           - Async Kafka worker
  - At read time: merge celeb        - Fan out to all followers
    posts with pre-computed          - Write to Redis sorted set
    personal cache                     per follower
  - Celebrity cache updated:         - Key: "feed:{follower_id}"
    "celeb_posts:{user_id}"          - Score: unix timestamp
    shared by ALL their followers    - Cap: 500 entries
```

**Feed Cache Structure in Redis:**
```
Key:   feed:user:12345
Type:  Sorted Set (ZSET)
Score: Unix timestamp (for time ordering)
Value: Serialized JSON {post_id, author_id, media_url, caption}

Max size: 500 posts per user (ring buffer — remove oldest on overflow)
TTL: 24 hours (refresh when user logs in)

Commands used:
  ZADD feed:user:12345 1705338600 "{post_data}"   -- fanout write
  ZREVRANGE feed:user:12345 0 19                   -- read top 20
  ZREMRANGEBYRANK feed:user:12345 0 -501           -- trim to 500
```

### 5.3 Follower / Following Graph

The social graph is a directed graph (A follows B does not mean B follows A). With 1B users averaging 300 follows each, that is 300 billion directed edges.

**Storage Comparison:**

```
Option 1: PostgreSQL (relational table)
  Pros: ACID, easy queries, familiar tools
  Cons: Slow graph traversal, hard to shard

Option 2: Neo4j (graph database)
  Pros: Native Cypher graph queries, shortest path built-in
  Cons: Operationally complex, harder to scale horizontally

Option 3: Cassandra (wide column)
  Pros: High write throughput, linear scale
  Cons: No joins, limited query flexibility

Option 4: Redis Sets (for hot data)
  Pros: O(1) membership check (SISMEMBER)
  Cons: Memory limited, not durable by default

Instagram uses: PostgreSQL (source of truth) + Redis (hot cache)
```

**PostgreSQL Schema:**
```sql
CREATE TABLE follows (
    follower_id  BIGINT NOT NULL,
    followee_id  BIGINT NOT NULL,
    created_at   TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (follower_id, followee_id)
);

-- CRITICAL: index on followee_id for "get all followers of X"
CREATE INDEX idx_follows_followee ON follows(followee_id);

-- Sharding: partition by follower_id % N
-- For "get all followers of celebrity X": scatter-gather across all shards
```

**Redis Cache (for active users):**
```
Key:  "following:{user_id}"  --> ZSET of {followee_id, timestamp}
Key:  "followers:{user_id}"  --> ZSET of {follower_id, timestamp}
Key:  "follower_count:{user_id}" --> INTEGER counter

Follow event:
  1. Write to PostgreSQL (async via Kafka)
  2. ZADD following:{follower_id} {timestamp} {followee_id}
  3. ZADD followers:{followee_id} {timestamp} {follower_id}
  4. INCR follower_count:{followee_id}
```

### 5.4 Story System (24-Hour Expiry)

Stories are ephemeral content with strict TTL requirements. Key challenges:
- Auto-delete after exactly 24 hours
- Track who viewed each story
- Show unseen stories first
- Support reactions

**Story Data Flow:**
```
1. Upload media to S3 (same pipeline as posts)

2. Write story record:
   stories table:
     story_id   UUID DEFAULT gen_random_uuid()
     user_id    BIGINT
     media_url  TEXT
     created_at TIMESTAMP
     expires_at TIMESTAMP (created_at + interval '24 hours')
     view_count INT DEFAULT 0

3. Add to story feed sorted set in Redis:
   Key:   "story_feed:{user_id}"
   Score: expires_at as Unix timestamp
   Value: story_id

4. TTL enforcement (multiple layers):
   a) Lazy deletion: check expires_at on READ, filter expired stories
   b) Active deletion: background cron job hourly
      DELETE FROM stories WHERE expires_at < NOW()
   c) Redis auto-eviction: stories sorted by expire time
      ZREMRANGEBYSCORE "story_feed:{user_id}" 0 {now}
   d) S3 lifecycle policy: delete media objects after 25 hours
```

**Story Views (Cassandra):**
```cql
-- Cassandra is ideal here:
--   High write throughput (millions of story views/second)
--   Native TTL at column level
--   Wide-column perfect for "given story_id, list viewers"

CREATE TABLE story_views (
    story_id    UUID,
    viewer_id   BIGINT,
    viewed_at   TIMESTAMP,
    PRIMARY KEY (story_id, viewer_id)
) WITH default_time_to_live = 86400;

-- Query: who viewed story X?
SELECT viewer_id, viewed_at FROM story_views WHERE story_id = ?

-- Write (with implicit 24h TTL from table setting):
INSERT INTO story_views (story_id, viewer_id, viewed_at)
VALUES (?, ?, toTimestamp(now()));
```

**Story Ordering (ML-ranked):**
Stories are NOT shown in chronological order. Instagram ranks stories by:
- Recency of relationship (who you DM most)
- Past engagement (who you watch fully vs. skip)
- Mutual follows and interactions
- Story recency (newer stories rank higher)

### 5.5 Search and Discovery

```
Search Infrastructure:

User types in search bar
         |
         v
   Search Service
   (autocomplete, routing)
         |
    +----+------------------------------+
    |                                  |
    v                                  v
ElasticSearch                    Redis Cache
(full-text search,               (pre-cached popular
 fuzzy matching,                  searches: top 50K
 geo queries)                     queries cached 5 min)
    |
    v
Ranking Service
  - Social proximity (do you follow them?)
  - Engagement signals (follower count, post count)
  - Location (nearby accounts/places)
  - Personalization (your past interactions)
```

**ElasticSearch Index Structure:**
```json
{
  "index": "users",
  "mappings": {
    "properties": {
      "username":       { "type": "keyword" },
      "username_prefix":{ "type": "text", "analyzer": "edge_ngram_analyzer" },
      "full_name":      { "type": "text" },
      "bio":            { "type": "text" },
      "follower_count": { "type": "long" },
      "is_verified":    { "type": "boolean" },
      "is_private":     { "type": "boolean" }
    }
  }
}

{
  "index": "hashtags",
  "mappings": {
    "properties": {
      "tag":            { "type": "keyword" },
      "post_count":     { "type": "long" },
      "trending_score": { "type": "float" }
    }
  }
}
```

**Autocomplete (edge n-gram):**
- "cristiano" is indexed as tokens: "c", "cr", "cri", "cris", "crist", etc.
- When user types "cris" → prefix query hits the index instantly
- No full-text scan required — O(log N) lookup

**Explore Page:**
- ML recommendation using collaborative filtering
- Input: likes, saves, time spent, accounts followed
- Output: ranked list of posts user has NOT seen
- Updated every few hours per user (offline Spark job)
- Real-time boost for trending content (viral in last hour)

### 5.6 Notification System

```
Notification Flow:

Action occurs (like, comment, follow, mention)
         |
         v
    Kafka Topic: "notifications"
         |
         v
  Notification Service (consumer group)
         |
    +----+------------------------------+
    |                                  |
    v                                  v
Push Notification                 In-App Notification
Service                           Store (Cassandra)
  - iOS: APNs                       - cassandra.notifications
  - Android: FCM                    - Paginated feed of notifs
  - Fire-and-forget                 - Mark as read tracking
  - Device token per user           - 30-day retention
```

**Aggregation Logic (prevents notification spam):**
```
When 10 people like a photo in 10 minutes:
  DO NOT send: 10 separate "Alex liked your photo" notifications
  DO send:     "Alex and 9 others liked your photo" (1 notification)

Implementation:
  Key: notification_agg:{recipient_id}:{target_id}:{action_type}:{window}
  Window: 10-minute buckets
  Count actors during window
  Collapse into aggregated notification
  Reset on user interaction (they viewed the notification)
```

---

## 6. Data Model

### 6.1 PostgreSQL Schema

```sql
-- Users table
CREATE TABLE users (
    user_id         BIGSERIAL PRIMARY KEY,
    username        VARCHAR(30) UNIQUE NOT NULL,
    email           VARCHAR(255) UNIQUE NOT NULL,
    phone           VARCHAR(20),
    full_name       VARCHAR(100),
    bio             VARCHAR(150),
    profile_pic_url TEXT,
    is_private      BOOLEAN DEFAULT FALSE,
    is_verified     BOOLEAN DEFAULT FALSE,
    is_celebrity    BOOLEAN DEFAULT FALSE,  -- > 1M followers flag
    created_at      TIMESTAMP DEFAULT NOW(),
    follower_count  INT DEFAULT 0,          -- denormalized
    following_count INT DEFAULT 0           -- denormalized
);

-- Posts table
CREATE TABLE posts (
    post_id       BIGINT PRIMARY KEY,        -- Instagram custom 64-bit ID
    user_id       BIGINT REFERENCES users(user_id),
    caption       TEXT,
    location_id   BIGINT REFERENCES locations(location_id),
    created_at    TIMESTAMP DEFAULT NOW(),
    like_count    INT DEFAULT 0,             -- denormalized counter
    comment_count INT DEFAULT 0,            -- denormalized counter
    is_deleted    BOOLEAN DEFAULT FALSE,
    is_carousel   BOOLEAN DEFAULT FALSE      -- multiple media items
);
CREATE INDEX idx_posts_user_id ON posts(user_id, created_at DESC);

-- Post Media (carousel: one post, multiple images/videos)
CREATE TABLE post_media (
    media_id     BIGSERIAL PRIMARY KEY,
    post_id      BIGINT REFERENCES posts(post_id),
    media_type   VARCHAR(10),    -- 'photo', 'video'
    url_thumb    TEXT,           -- 150x150
    url_small    TEXT,           -- 320px wide
    url_medium   TEXT,           -- 640px wide
    url_large    TEXT,           -- 1080px wide
    width        INT,
    height       INT,
    duration_sec FLOAT,          -- for videos only
    sort_order   SMALLINT DEFAULT 0
);

-- Comments
CREATE TABLE comments (
    comment_id  BIGSERIAL PRIMARY KEY,
    post_id     BIGINT REFERENCES posts(post_id),
    user_id     BIGINT REFERENCES users(user_id),
    parent_id   BIGINT REFERENCES comments(comment_id),  -- for replies
    text        VARCHAR(2200),
    created_at  TIMESTAMP DEFAULT NOW(),
    like_count  INT DEFAULT 0
);
CREATE INDEX idx_comments_post ON comments(post_id, created_at DESC);

-- Follows (directed graph)
CREATE TABLE follows (
    follower_id BIGINT,
    followee_id BIGINT,
    created_at  TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (follower_id, followee_id)
);
CREATE INDEX idx_follows_followee ON follows(followee_id);

-- Stories
CREATE TABLE stories (
    story_id    UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    user_id     BIGINT REFERENCES users(user_id),
    media_url   TEXT,
    media_type  VARCHAR(10),
    caption     TEXT,
    created_at  TIMESTAMP DEFAULT NOW(),
    expires_at  TIMESTAMP GENERATED ALWAYS AS
                  (created_at + INTERVAL '24 hours') STORED,
    view_count  INT DEFAULT 0
);
CREATE INDEX idx_stories_expiry ON stories(expires_at)
  WHERE expires_at > NOW();  -- partial index for active stories

-- Hashtags
CREATE TABLE hashtags (
    tag          VARCHAR(100) PRIMARY KEY,
    post_count   BIGINT DEFAULT 0
);

CREATE TABLE post_hashtags (
    post_id      BIGINT,
    tag          VARCHAR(100),
    created_at   TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (post_id, tag)
);
CREATE INDEX idx_post_hashtags_tag ON post_hashtags(tag, post_id DESC);

-- Locations
CREATE TABLE locations (
    location_id  BIGSERIAL PRIMARY KEY,
    name         VARCHAR(200),
    address      TEXT,
    city         VARCHAR(100),
    country      VARCHAR(100),
    lat          DECIMAL(10, 8),
    lng          DECIMAL(11, 8),
    post_count   BIGINT DEFAULT 0
);
CREATE INDEX idx_locations_geo ON locations USING GIST(
    ll_to_earth(lat, lng)
);
```

### 6.2 Cassandra Schema

```cql
-- User feed (time-series, high write, TTL)
CREATE TABLE user_feed (
    user_id    BIGINT,
    created_at TIMESTAMP,
    post_id    BIGINT,
    author_id  BIGINT,
    PRIMARY KEY (user_id, created_at, post_id)
) WITH CLUSTERING ORDER BY (created_at DESC)
  AND default_time_to_live = 604800;  -- 7-day TTL

-- Story views (wide column, TTL)
CREATE TABLE story_views (
    story_id   UUID,
    viewer_id  BIGINT,
    viewed_at  TIMESTAMP,
    PRIMARY KEY (story_id, viewer_id)
) WITH default_time_to_live = 86400;

-- Like counters (CRDT counter type)
CREATE TABLE post_like_counts (
    post_id  BIGINT PRIMARY KEY,
    count    COUNTER
);

-- Notifications
CREATE TABLE notifications (
    user_id         BIGINT,
    created_at      TIMESTAMP,
    notification_id UUID,
    actor_id        BIGINT,
    action_type     TEXT,   -- LIKE, COMMENT, FOLLOW, MENTION
    target_type     TEXT,   -- POST, STORY, COMMENT
    target_id       TEXT,
    is_read         BOOLEAN,
    PRIMARY KEY (user_id, created_at, notification_id)
) WITH CLUSTERING ORDER BY (created_at DESC)
  AND default_time_to_live = 2592000;  -- 30-day TTL
```

---

## 7. API Design

### 7.1 REST API Endpoints

```
Authentication:
  POST   /v1/auth/login
  POST   /v1/auth/logout
  POST   /v1/auth/refresh-token

Users:
  GET    /v1/users/{user_id}                   -- user profile
  PATCH  /v1/users/me                          -- update own profile
  GET    /v1/users/{user_id}/posts             -- user's post grid
  GET    /v1/users/{user_id}/followers         -- follower list (cursor)
  GET    /v1/users/{user_id}/following         -- following list (cursor)
  POST   /v1/users/{user_id}/follow            -- follow a user
  DELETE /v1/users/{user_id}/follow            -- unfollow

Media Upload (2-step):
  POST   /v1/media/upload-url                  -- get presigned S3 URL
  POST   /v1/media/confirm/{upload_id}         -- confirm upload done

Posts:
  POST   /v1/posts                             -- create post
  GET    /v1/posts/{post_id}                   -- get single post
  DELETE /v1/posts/{post_id}                   -- delete post
  POST   /v1/posts/{post_id}/like              -- like post
  DELETE /v1/posts/{post_id}/like              -- unlike post
  GET    /v1/posts/{post_id}/likes             -- who liked (cursor)
  GET    /v1/posts/{post_id}/comments          -- get comments (cursor)
  POST   /v1/posts/{post_id}/comments          -- add comment
  DELETE /v1/posts/{post_id}/comments/{id}    -- delete comment

Feed:
  GET    /v1/feed?cursor={cursor}&limit=20     -- home feed

Stories:
  POST   /v1/stories                           -- create story
  GET    /v1/stories/feed                      -- stories from following
  DELETE /v1/stories/{story_id}               -- delete story
  GET    /v1/stories/{story_id}/viewers        -- who viewed

Search:
  GET    /v1/search?q={query}&type=users|tags|places&cursor=...

Notifications:
  GET    /v1/notifications?cursor=...&limit=20
  PATCH  /v1/notifications/read-all

Explore:
  GET    /v1/explore?cursor=...               -- personalized discovery
```

### 7.2 Sample API Response

```json
GET /v1/feed?limit=20&cursor=eyJwb3N0X2lkIjoxMjM0NX0

HTTP 200 OK
{
  "posts": [
    {
      "post_id": "87654321",
      "author": {
        "user_id": "11223344",
        "username": "nature_photography",
        "profile_pic_url": "https://cdn.example.com/profiles/abc.jpg",
        "is_verified": false
      },
      "media": [
        {
          "type": "photo",
          "url_medium": "https://cdn.example.com/posts/medium/xyz.jpg",
          "url_large":  "https://cdn.example.com/posts/large/xyz.jpg",
          "width": 1080,
          "height": 1350
        }
      ],
      "caption": "Golden hour magic #sunset #photography #nature",
      "like_count": 3241,
      "comment_count": 87,
      "has_liked": false,
      "has_saved": true,
      "location": {
        "name": "Yosemite National Park",
        "city": "California",
        "lat": 37.8651,
        "lng": -119.5383
      },
      "created_at": "2024-01-15T19:45:00Z"
    }
  ],
  "next_cursor": "eyJwb3N0X2lkIjo4NzY1NDMyMH0",
  "has_more": true
}
```

**Why cursor-based pagination?**
- Offset pagination (`LIMIT 20 OFFSET 400`) requires scanning and discarding 400 rows
- New inserts shift offsets, causing duplicate or missed items
- Cursor encodes the last seen item's timestamp or ID
- Always O(log N) with a proper index on the cursor field
- Consistent even during concurrent writes

---

## 8. Scale Deep Dive

### 8.1 Handling 10x Traffic

```
Current baseline:
  - 500M DAU, 1.2M feed QPS, 1.16K upload/sec
  - PostgreSQL: 8 shards, 3 replicas each
  - Redis cluster: 8 nodes
  - Cassandra: 12 nodes

At 10x (5B DAU equivalent):
  Database:
    - Shard PostgreSQL to 64 shards
    - Use Vitess (YouTube's MySQL sharding) or Citus (PostgreSQL extension)
    - Each shard: 1 primary + 3 read replicas
    - Total: 64 * 4 = 256 database instances

  Cache:
    - Redis Cluster: scale from 8 to 64 nodes
    - Consistent hashing for shard assignment
    - Replication factor: 3 for durability

  Fanout Workers:
    - Kafka consumer groups scale horizontally
    - 1,000 fanout worker instances vs current 100
    - Kafka partitions: scale from 128 to 1,280

  CDN:
    - Already handles peak — add more PoPs in underserved regions
    - Origin fetch rate stays low (CDN cache hit rate > 99%)
```

### 8.2 The Kylie Jenner Problem (Celebrity Fanout)

```
The Problem:
  - Kylie Jenner: 400 million Instagram followers
  - She posts a photo
  - Naive fanout: 400 million Redis writes
  - At 100 microseconds/write: 400M * 100μs = 40,000 seconds
  - That is 11+ HOURS to complete the fanout!
  - Meanwhile other users' fanouts are blocked

Solution: Celebrity Post Caching

  For celebrity accounts (> 1M followers):
    - DO NOT fan out to individual follower feeds
    - Maintain a SHARED cache: "celeb_feed:{celeb_id}"
    - Contains celebrity's recent 20 posts
    - ALL 400M followers read from this ONE shared key

  Feed construction for User B who follows Kylie:
  
    def get_feed(user_id):
        # Step 1: Get personal pre-computed feed (non-celebrity posts)
        personal_posts = redis.zrevrange(
            f"feed:{user_id}", 0, 100
        )
        
        # Step 2: Get celebrity IDs this user follows
        celeb_ids = postgres.query("""
            SELECT followee_id FROM follows f
            JOIN users u ON f.followee_id = u.user_id
            WHERE f.follower_id = %s AND u.is_celebrity = TRUE
        """, [user_id])
        
        # Step 3: Fetch from shared celebrity caches (O(1) per celeb)
        celeb_posts = []
        for celeb_id in celeb_ids:
            posts = redis.zrevrange(f"celeb_feed:{celeb_id}", 0, 10)
            celeb_posts.extend(posts)
        
        # Step 4: Merge all posts, sort by timestamp, return top 20
        all_posts = merge_and_rank(personal_posts + celeb_posts)
        return all_posts[:20]

  Kylie posts:
    - 1 write to PostgreSQL
    - 1 write to "celeb_feed:kylie_id" (updates shared cache)
    - Total writes: 2 (instead of 400 million)
    - 400M fans read from ONE shared Redis key: O(1) cost per user
```

### 8.3 CDN Deep Dive

```
Photo Delivery Pipeline with CDN:

User in Tokyo requests photo
         |
         v
DNS Resolution --> CDN PoP in Tokyo
         |
         +--[Cache HIT ~99.9% of reads]---> Return photo
         |                                    latency: 5-15ms
         |
         +--[Cache MISS ~0.1% of reads]--> Forward to CDN Origin
                                               |
                                               v
                                           S3 Bucket (us-east-1)
                                               |
                                               v
                                           Store in Tokyo PoP cache
                                               |
                                               v
                                           Return photo
                                           latency: 200ms (first load only)

Cache-Control Headers by content type:
  Profile photos:   Cache-Control: max-age=86400       (1 day)
  Post photos:      Cache-Control: max-age=31536000, immutable (1 year)
  Post videos:      Cache-Control: max-age=31536000, immutable (1 year)
  Story media:      Cache-Control: max-age=3600        (1 hour, expires anyway)

URL includes content hash for cache busting:
  https://cdn.instagram.com/v/{sha256_hash}/{dimensions}/photo.jpg
  When content changes -> hash changes -> new URL -> automatic invalidation
  Unchanged content -> same URL -> served from cache

Economics at scale:
  Without CDN: 3B photo serves/day * 200KB average
    = 600 TB/day bandwidth from S3
    S3 egress: 600 TB * $0.09/GB = $54,000/DAY = $1.6M/month
  
  With CDN (99.9% hit rate):
    CDN traffic: 600 TB/day -> CDN egress ~$0.01-0.02/GB
    Origin traffic: 600 GB/day (0.1% misses) * $0.09/GB = $54/day
    CDN cost: ~$300K/month vs $1.6M/month
    Savings: $1.3M/month + dramatically lower latency
```

### 8.4 Database Sharding Strategy

```
Instagram's Custom 64-bit ID:

+--41 bits--+--13 bits--+--10 bits--+
| timestamp |  shard ID | sequence  |
+-----------+-----------+-----------+

  41 bits: milliseconds since custom epoch (Jan 1, 2011)
           -> gives ~69 years of IDs
  13 bits: logical shard ID (0 to 8191)
           -> supports up to 8192 database shards
  10 bits: sequence within millisecond per shard
           -> 1024 unique IDs per millisecond per shard

Benefits:
  - K-sortable (roughly time-ordered) without a sort step
  - No central ID coordinator needed (IDs generated per-shard)
  - Shard ID encoded in the ID (can determine shard from ID alone)
  - Globally unique across all shards

Implementation in PostgreSQL:
  CREATE SEQUENCE local_id_seq;

  CREATE OR REPLACE FUNCTION generate_instagram_id(
      our_epoch BIGINT,
      shard_id  INT
  ) RETURNS BIGINT AS $$
  DECLARE
      seq_id     BIGINT;
      now_millis BIGINT;
      result     BIGINT;
  BEGIN
      SELECT nextval('local_id_seq') % 1024 INTO seq_id;
      SELECT FLOOR(EXTRACT(EPOCH FROM clock_timestamp()) * 1000) INTO now_millis;
      result := (now_millis - our_epoch) << 23;
      result := result | (shard_id << 10);
      result := result | seq_id;
      RETURN result;
  END;
  $$ LANGUAGE PLPGSQL;
```

---

## 9. Real-World Instagram Architecture

### 9.1 Historical Evolution

**Phase 1 (2010): The $1 launch**
- 3 engineers built the initial product
- Python / Django monolith
- PostgreSQL on Amazon RDS
- Redis for sessions and feed cache
- Amazon S3 for photo storage
- Nginx as load balancer
- Launched on AWS EC2

**Phase 2 (2011-2012): Rapid growth pre-acquisition**
- 1 million users on launch day; 13M users by end of 2011
- PostgreSQL horizontal sharding (the famous Instagram sharding blog post)
- Custom 64-bit ID generation (described above)
- Introduction of Cassandra for feed and activity
- Redis cluster expansion

**Phase 3 (2012-2016): Post-Facebook acquisition**
- Access to Facebook's massive infrastructure
- Move to Facebook's data centers (while keeping AWS)
- Introduction of Python async workers (Tornado)
- RabbitMQ replaced by Kafka for messaging
- ElasticSearch for search
- HDFS + Hive for data warehousing
- Memcached added as L1 cache above Redis

**Phase 4 (2016-present): Mega scale**
- Python 3 migration completed (2020) — from Python 2 codebase
- Microservices decomposition (gradually, not a big bang rewrite)
- gRPC for service-to-service communication
- Distributed tracing (similar to Zipkin/Jaeger)
- ML inference infrastructure for feed ranking, explore, ads
- IGTV: separate video infrastructure

### 9.2 Why This Exact Tech Stack

**PostgreSQL over MySQL:**
- Better JSON/JSONB support (flexible schema evolution)
- Better full-text search capabilities
- Window functions for complex analytical queries over post data
- Logical replication for downstream Kafka change-data-capture
- Instagram engineers had PostgreSQL expertise

**Cassandra for feeds and activity:**
- Instagram feed is a perfect Cassandra use case:
  - Write-heavy (millions of fanout writes/second)
  - Time-series ordered (clustering by timestamp)
  - TTL support (expire old feed entries automatically)
  - Linear horizontal scaling (add nodes, no downtime)
- Wide row stores entire user feed in one partition
- Reads are single-partition (O(1) fan-in, no joins)

**Redis for cache:**
- Sorted sets for feed ordering (ZADD, ZREVRANGE)
- Sets for follower/following lists (SADD, SMEMBERS)
- Counters (INCR, DECR) for follower/like counts
- Pub/Sub for real-time notification fanout
- Strings for session tokens with TTL

**Kafka for async messaging:**
- Durable event log (replayed if consumers fail)
- Multiple consumer groups (fanout, notification, analytics all consume same event)
- Backpressure handling (consumers process at their own rate)
- Ordered within partition (important for feed ordering)

---

## 10. Trade-offs

### 10.1 Consistency vs. Availability

```
Feature              Consistency    Availability   Decision
----------------------------------------------------------
Home feed            Eventual       Very High      AP (seconds stale OK)
Like counts          Approximate    Very High      AP (counters OK)
Follow/Unfollow      Strong         Medium         CP (must be accurate)
Your own posts       Strong         High           CP (read-your-writes)
Post delete          Eventual       High           AP (propagate async)
User authentication  Strong         Medium         CP (security critical)
Story expiry         Eventual       High           AP (lazy + background)
```

### 10.2 Polyglot Persistence Trade-offs

```
Single DB (e.g., PostgreSQL only):
  Pros:
    + Simple operations (one system to manage)
    + ACID across all data
    + One query language
    + Easy joins across entities

  Cons:
    - Not optimized for all access patterns
    - Time-series and counters are expensive in relational DB
    - Single scaling bottleneck
    - No native TTL

Multi-store (Instagram's approach):
  Pros:
    + Each store optimized for its workload
    + Independent scaling of each tier
    + Native features (Cassandra TTL, Redis data structures)
    + Better performance at scale

  Cons:
    - Operational complexity (4+ systems to manage)
    - No cross-store ACID transactions
    - Data synchronization challenges
    - More failure modes
    - Team needs expertise in multiple systems

Instagram chose polyglot persistence because the performance gains at 500M DAU
justify the operational complexity. At smaller scales (< 10M DAU),
a single PostgreSQL + Redis setup is preferable.
```

### 10.3 Fanout Trade-off Summary

```
                Fanout on Write    Fanout on Read    Hybrid
                ---------------    --------------    ------
Read latency    Very fast (O(1))  Slow (O(N))       Fast for most
Write latency   Slow for celebs   Fast always       Fast always
Storage         High (copies)     Low (one copy)    Medium
Complexity      Low               Low               High
Celebrity issue FATAL             Fine              Handled
Inactive users  Wasted writes     No waste          Partial waste
Instagram uses  No/Yes (non-celeb) No/Yes (celebs)  YES (both)
```

---

## 11. AGENT DISCUSSION — Junior and Senior Engineer Q&A

**Junior:** Why does Instagram need a CDN? Can't we just serve photos from S3 directly?

**Senior:** S3 lives in a specific AWS region, say us-east-1 in Virginia. A user in Tokyo requesting a photo from Virginia has 150-200ms of pure network round-trip latency before a single byte transfers. A CDN edge node in Tokyo serves that same photo in 5-10ms. Now multiply this by 3 billion photo serves per day. The latency difference is enormous for user experience. On top of that, S3 charges for egress bandwidth at around $0.09/GB. CDNs negotiate wholesale rates at massive volume and can be 10x cheaper per byte at Instagram's scale. The math makes CDN non-negotiable.

**Junior:** How does the fanout worker know which users are celebrities? Is someone manually flagging Kylie Jenner?

**Senior:** It is automated and threshold-based. Any user whose follower count crosses a configurable threshold — typically 1 million followers — gets the `is_celebrity` flag set in the users table. A nightly job scans for threshold crossings. The fanout service checks this flag when processing each new post. The interesting edge case is gradual growth: if someone goes from 990,000 to 1.1 million followers while their post is being fanned out, the in-flight fanout job finishes for their existing followers and future posts use the celebrity path. There is a brief window of inconsistency — acceptable because the definition of "celebrity" is itself a heuristic.

**Junior:** Why use cursor-based pagination for the feed instead of just page=1, page=2, page=3?

**Senior:** Offset-based pagination has two serious problems at scale. First, performance: `SELECT ... OFFSET 10000 LIMIT 20` requires the database to read and discard 10,000 rows before returning your 20. With a sorted index this is somewhat mitigated, but it is still wasteful. Second, consistency: imagine you are on "page 5" of the feed. While you were reading, 15 new posts arrived at the top. Now "page 6" will repeat 15 posts you already saw, and another 15 will be skipped entirely. Cursor-based pagination encodes the timestamp or ID of the last item you saw: "give me posts created before 2024-01-15T19:45:00Z". New posts at the top do not affect this query. It is always consistent and always O(log N) with an index on the cursor field.

**Junior:** Two users simultaneously like the same post. Will we get a race condition on the like count?

**Senior:** In PostgreSQL, atomic updates handle this at the row level: `UPDATE posts SET like_count = like_count + 1 WHERE post_id = $1`. The database acquires a row-level lock, increments, and releases. Concurrent increments serialize correctly. No application-level locking needed. For extreme scale — a celebrity post receiving 1,000 likes per second — we offload the counter to Redis: `INCR like_count:{post_id}`. Redis is single-threaded, so INCR is atomic by nature. We periodically flush Redis counters back to PostgreSQL in batch. The count might be slightly behind but will converge. Cassandra has a COUNTER type using CRDTs (conflict-free replicated data types) for distributed increment without coordination — we use that for the denormalized Cassandra copy.

**Junior:** Wouldn't it be simpler to store the follower graph entirely in Redis for speed?

**Senior:** Redis is in-memory — expensive at scale. Instagram's social graph has 300 billion edges. At ~16 bytes per edge, that is ~4.8 terabytes. In Redis, RAM costs roughly $10-$20 per GB in cloud environments, meaning $48,000-$96,000 per month just for the graph in RAM. In PostgreSQL on EBS, that storage costs around $50 per month. The correct approach is cache-aside: keep the source of truth in PostgreSQL (cheap, durable), cache only HOT data — active users' follow lists — in Redis. When a user logs in, load their following set into Redis. When their session expires, evict it. The cache hit rate for active users is nearly 100%. For inactive users, we do a cold database read — they are not frequent enough to matter.

**Junior:** What if the Kafka fanout topic gets backed up? Could users see stale feeds for hours?

**Senior:** Yes, that is a real failure mode we must design for. If Kafka consumer lag grows, newer posts will not appear in followers feeds until the lag is cleared. Mitigations: first, scale consumers horizontally — if lag is growing, add more fanout worker instances. Kafka consumers in the same consumer group automatically partition the work. Second, use a lag alarm: if consumer lag exceeds 60 seconds, page the on-call engineer. Third, fall back to fanout-on-read if lag exceeds a threshold: the feed service detects "my feed cache is more than 5 minutes old" and augments with direct DB queries. This graceful degradation prevents a Kafka slowdown from becoming a user-visible outage.

**Junior:** How do we handle post deletion? If someone deletes a photo, it might be cached in a million places.

**Senior:** This is the cache invalidation problem — famously described as one of the two hard problems in computer science. We use soft deletion: mark `is_deleted = TRUE` in PostgreSQL, do NOT immediately purge from caches. At read time, filter out deleted posts: any post_id in a feed that has `is_deleted = TRUE` in the DB is simply omitted from the response. The ghost entry in Redis feed caches is harmless — it just gets filtered on reads and eventually expires as the Redis sorted set rolls over. For S3 media: we schedule a deletion job after a propagation window (say, 30 minutes) to ensure CDN caches have had time to serve existing requests. We send a CDN purge API call to invalidate the cached objects. After the window, S3 objects are permanently deleted. The brief window where the photo bytes exist but the metadata is soft-deleted is acceptable.

**Junior:** How do Stories' 24-hour TTL work technically? What actually deletes them?

**Senior:** Multiple overlapping mechanisms ensure expiry. First, lazy deletion: every time a story appears in a feed query, we check `expires_at < NOW()` and filter it out. Expired stories simply stop appearing. Second, Redis auto-eviction: the story feed sorted set uses expiry timestamp as the score. We call `ZREMRANGEBYSCORE story_feed:{user_id} 0 {now}` on every feed read — removes expired entries in O(log N). Third, a background scheduled job runs hourly: `DELETE FROM stories WHERE expires_at < NOW()` with an index on expires_at making this fast. Fourth, S3 lifecycle policy: automatically deletes media objects 25 hours after creation. Fifth, Cassandra native TTL on story_views table: rows auto-expire without any application code. The combination of lazy, active, and storage-level cleanup means no single mechanism is critical — defense in depth.

**Junior:** How would you scale the comment system? Comments can go viral too — thousands of comments per minute on a celebrity post.

**Senior:** Comments are somewhat simpler than likes because there are far fewer of them and each is larger (has text content users want to read). The main challenges are: write throughput on viral posts, efficient retrieval of top comments, and nested replies. For write throughput: comments go to PostgreSQL with the post as the partition (post_id in the index). For a viral post getting 1,000 comments per minute — that is 17 writes per second — a single PostgreSQL shard handles this easily. The hot-row problem exists for the comment_count denormalized counter, solved with Redis INCR same as likes. For retrieval: comments are paginated cursor-style, ordered by created_at DESC. A partial index on (post_id, created_at) makes this fast. For top comments: Instagram uses ML ranking (comments from people you follow ranked higher) computed asynchronously and cached. The "top 3 preview" comments you see in the feed are pre-computed and stored in the post's Redis cache entry.

**Junior:** What happens during a major incident — say, the database primary fails during peak traffic?

**Senior:** This is where failover automation matters. PostgreSQL with streaming replication: the primary sends WAL (write-ahead log) to replicas in real time. In a failure, the replica has data within milliseconds of the primary. Automatic failover (using tools like Patroni or AWS RDS Multi-AZ) promotes a replica to primary in 30-60 seconds. During those 60 seconds: read traffic routes to remaining replicas (reads still work), write traffic gets 503 errors or queued in application memory. After promotion: writes resume, application reconnects to new primary address (via DNS failover or load balancer health check). Users experience: 30-60 seconds where feed loads but new posts / likes fail with an error. Instagram shows these as "something went wrong, try again" with retry logic on the client. The client retries automatically after a 2-second backoff. Most users never notice. What they DO notice is a prolonged outage of 10+ minutes, which requires a runbook: manual failover, data divergence checks, cache warming.

**Junior:** How do you detect and remove fake followers and bot accounts?

**Senior:** This is an active ML/fraud detection problem with multiple signal types. Behavioral signals: a real person cannot like 1,000 posts per minute — rate-based anomaly detection flags impossible behavior. Network signals: does your follower cluster consist of accounts all created in the same 24-hour window, with zero posts, all following the exact same 200 accounts? That is a bot farm. Device signals: are 500 different accounts being operated from the same device fingerprint or IP subnet? Account content signals: no posts, no profile photo, username is "user49382943" — classic bot pattern. Third-party lists: known residential proxy networks and VPN exit nodes are flagged. A graph-based ML model runs offline (Spark job) looking for suspicious communities — clusters of accounts with unusual mutual interactions. Detected bots get their likes and follows removed in batch purges. Instagram ran a famous "Great Purge" in 2014 — millions of fake followers disappeared overnight from celebrity accounts.

**Junior:** How would you add "Collab Posts" where two users co-own a post and it appears on both profiles?

**Senior:** The schema change is straightforward: replace the single `user_id` on posts with a `post_collaborators` junction table: `(post_id, user_id, role)` where role is OWNER or COLLABORATOR. The complexity is in the feed fanout. A collab post must fan out to BOTH users' follower bases. If User A (500K followers) and User B (300K followers) collaborate, and they share 100K mutual followers, the fanout should produce: 700K unique feed writes (500K + 300K - 100K deduplicated). Implementation: the fanout worker gets the full set of collaborators, fetches all their follower IDs, deduplicates with a Redis SET (SUNIONSTORE), and fans out once per unique follower. Privacy rule: the collab post is only public if ALL collaborators have public accounts. Deletion semantics: either owner can delete — post disappears from both profiles. The primary owner's `user_id` stays for foreign key and attribution purposes.

**Junior:** What is the most important metric you would monitor in production for the feed system?

**Senior:** The metric I care most about is feed load time at the p99 level — the 99th percentile latency. Not the average (which hides slow outliers) and not the p50 (which is the happy path). P99 feed load time tells you: "what is the experience of your most unfortunate 1% of users?" If p99 is 2,000ms, that is 5 million DAU having a bad experience every day. I would also closely watch: fanout lag (how far behind is the Kafka consumer from real-time?), Redis cache hit rate (if it drops below 95%, something is wrong), CDN hit rate (should be above 99.5%), error rate on the feed endpoint (any spike > 0.1% is alarming), and the celebrity cache freshness (how stale is a celebrity's post cache?). For the fanout specifically: consumer lag in seconds and dead-letter queue depth (posts that failed to fan out). I would set SLOs: feed p99 < 200ms, fanout lag < 30 seconds, CDN hit rate > 99%.

**Junior:** Why did Instagram keep the Django monolith for so long instead of moving to microservices early?

**Senior:** This is one of the most important engineering lessons from Instagram's history. They kept the monolith because IT WORKED and moving would have been high-risk during hyper-growth. Every engineer-hour spent on microservices migration is an engineer-hour NOT spent on product features. At 10M users, their monolith was perfectly adequate. At 100M users, they added more servers (horizontal scaling of the monolith). At 500M users, they started extracting the highest-traffic services first — the ones causing the most pain in the monolith — not everything at once. The trap many companies fall into is "microservices as an architectural ideology" rather than "microservices where they solve a specific pain point." Instagram extracted services when: a component needed to scale independently, different teams needed to deploy without coordination, or a component needed a different language or runtime. Moving too early creates distributed systems problems (network partitions, service discovery, distributed tracing) before you have the scale to justify the complexity.

**Junior:** If you were starting Instagram from scratch today in 2024, what would you do differently?

**Senior:** Great retrospective question. First, I would start on PostgreSQL with pgvector for the ML embedding search, potentially delaying ElasticSearch. pgvector has improved dramatically. Second, I would use a managed Kafka service (Confluent Cloud or MSK) from day one rather than running self-managed Kafka — the operational burden of Kafka is significant. Third, I would consider using a time-series database like TimescaleDB (PostgreSQL extension) for feed and activity data instead of Cassandra — it is operationally simpler for teams already using PostgreSQL. Fourth, I would build GraphQL from day one (not retrofit it) — Instagram's data graph is a perfect fit, and the flexibility saves massive client-server contract negotiation. Fifth, I would invest earlier in observability: distributed tracing, structured logging, and anomaly detection. Instagram had to retrofit these after incidents exposed blind spots. What I would NOT change: the S3 + CDN architecture for media, the Redis sorted set feed cache pattern, and the hybrid fanout model — these are battle-tested at scale.

**Junior:** What is the hardest part of designing Instagram that we have not fully discussed yet?

**Senior:** The ranking algorithm for the feed. We have talked about what CONTENT goes in the feed — posts from people you follow. But Instagram moved away from reverse-chronological order years ago. The "algorithm" decides which posts from your follows you see first, and many users are frustrated by it. The ranking model considers: how likely are you to like this post (based on past behavior with this author)? How much time will you spend looking at it? Will you comment? Will you share it? Will you save it? These are predicted by an ML model trained on hundreds of signals: your past interactions, time of day, device type, content type (video vs photo), post age, caption sentiment. The model runs in real time as you load the feed, re-ranking the 500 cached candidate posts. Getting this right is an enormous ML engineering problem — the training data is billions of user interactions per day, the model must run in under 50ms per feed request, and the evaluation metric (what "good" means for a feed) is philosophically contested (engagement metrics can lead to addictive/harmful content). That is the hardest unsolved problem in the Instagram design.

---

## 12. TOP 10 INTERVIEW QUESTIONS with Detailed Answers

### Q1: Design the Instagram Feed system

**Answer:**
The feed is a personalized, time-ordered stream of posts from followed accounts. The central challenge is fanout — delivering a post to all followers efficiently.

**Architecture decision — Hybrid Fanout:**
Non-celebrity posts (under 1M followers): fanout-on-write. A Kafka consumer picks up the "post.created" event and writes the post_id into each follower's Redis sorted set (`ZADD feed:{follower_id} {timestamp} {post_id}`). Capped at 500 entries.

Celebrity posts (over 1M followers): shared celebrity cache (`celeb_feed:{user_id}`) updated with the new post. At feed read time, the server fetches from the user's personal cache plus all celebrity caches of accounts they follow, merges, sorts by timestamp, and returns top 20.

**Data structure:**
- Redis ZSET: `feed:{user_id}` → score=timestamp, value=post_id
- Feed service de-references post_ids to full post objects from a PostgreSQL read replica or post cache
- Cursor for pagination: encode last timestamp seen

**Throughput math:**
- 100M posts/day, average 500 followers each = 50B fanout writes/day = 578K writes/second
- 200 Kafka partitions, 200 consumer instances each doing 3K writes/second = handled

**Key tradeoffs discussed:** write amplification for popular accounts, inactive user cache waste, latency vs. freshness.

---

### Q2: How would you handle the photo upload and serving pipeline?

**Answer:**
Three phases: upload, processing, delivery.

**Upload:** Client requests presigned S3 URL from API server. Client uploads directly to S3 — this bypasses app server bandwidth entirely. S3 triggers Kafka event on successful upload. Why presigned URLs? Direct S3 upload eliminates our bandwidth cost and the API server bottleneck. At 1,157 uploads/second averaging 200KB each, routing through app servers would require 232 MB/s of upload bandwidth on API servers — instead it goes directly to S3.

**Processing:** Kafka consumers process the uploaded photo asynchronously. For photos: generate 4 sizes (150, 320, 640, 1080px), convert to WebP (30-40% smaller), run NSFW detection ML model, extract EXIF metadata. For videos: transcode to 360/720/1080p using FFmpeg workers, HLS segmentation, thumbnail extraction. Results written back to S3 with deterministic keys including content hash. Post metadata (media URLs, dimensions) written to PostgreSQL.

**Delivery:** CDN edge nodes (CloudFront/Fastly) worldwide. Cache-Control: `max-age=31536000, immutable` for all post media (it never changes after upload). CDN hit rate targets: > 99.9%. The CDN absorbs ~3 billion photo requests per day; only ~3 million go back to S3 (cache misses on first global request after upload).

**Cost insight:** S3 egress without CDN = ~$1.6M/month. With CDN = ~$300K/month. CDN pays for itself.

---

### Q3: Design the Instagram follower graph storage at scale

**Answer:**
The graph has 1B users with an average of 300 follows each = 300B directed edges.

**Storage strategy: PostgreSQL + Redis cache-aside**

PostgreSQL schema:
```sql
follows(follower_id, followee_id, created_at)
PRIMARY KEY (follower_id, followee_id)
INDEX ON followee_id  -- for "get followers of user X"
```

Sharding: partition by `follower_id % N_shards`. To get all followers of a celebrity, scatter-gather across all shards using the followee_id index. With 64 shards, this is 64 parallel queries merged in the application.

Redis cache: for online users, cache their following set as `ZSET following:{user_id}`. Set membership check for "does A follow B?" is `ZSCORE following:{user_id} {target_id}` = O(log N). Evict when session expires.

**Celebrity shard isolation:** celebrity accounts placed on dedicated PostgreSQL shards. Their follower table can have 400M rows — isolating prevents fan-in queries from starving other users on shared shards.

**Consistency:** follow and unfollow are strongly consistent (users expect immediate feedback on their profile). Write to PostgreSQL synchronously. Update Redis cache synchronously. Fanout to feed cache happens asynchronously via Kafka.

**Scale numbers:** 300B edges at ~16 bytes/edge = ~4.8 TB. PostgreSQL on NVMe SSD handles 4.8TB easily. Redis caches only active users — say 50M concurrent active sessions with avg 300 following = 50M * 300 * 8 bytes = ~120 GB of Redis RAM.

---

### Q4: Design Instagram Stories with 24-hour expiry

**Answer:**
Stories require ephemeral storage, sequential playback, view tracking, and strict expiry.

**Storage layers:**
1. Media: S3 with lifecycle policy to delete after 25 hours
2. Metadata: PostgreSQL `stories` table with `expires_at` column (created_at + 24h)
3. Active story feed: Redis ZSET `story_feed:{user_id}` with score=expires_at
4. View tracking: Cassandra `story_views(story_id, viewer_id, viewed_at)` with 24h TTL

**Expiry mechanism (defense in depth):**
- Lazy: filter `expires_at < NOW()` on every read
- Redis: `ZREMRANGEBYSCORE story_feed:{user_id} 0 {now}` on feed access
- Background cron: `DELETE FROM stories WHERE expires_at < NOW()` (with index on expires_at)
- S3 lifecycle: auto-delete media files after 25 hours
- Cassandra: native TTL auto-expires view records

**Story ordering:** NOT simple chronological. ML-ranked by relationship strength (DM frequency, past story views) plus recency. Top contacts' stories appear first.

**View analytics:** Authors see view count + list of viewers. Design: Cassandra wide-column perfect for `SELECT viewer_id FROM story_views WHERE story_id = ?`. At 500M stories/day with avg 100 views each = 50B view writes/day = 578K writes/second — Cassandra handles this with linear scaling.

**Privacy:** For "close friends" stories, store an ACL (access_list) as a Redis SET per story. On read, `SISMEMBER access_list:{story_id} {viewer_id}` is O(1). Fallback to DB lookup for cache misses.

---

### Q5: How do you implement real-time notifications at Instagram scale?

**Answer:**
Two delivery modes: push (app background) and in-app (app foreground).

**Event pipeline:**
Action → Kafka "notifications" topic → Notification Service consumer → aggregation → push delivery + Cassandra persistence.

**Aggregation (critical for UX):** 10 likes in 10 minutes = one notification "Alex and 9 others liked your photo". Aggregation key: `{recipient_id}:{target_id}:{action_type}:{time_bucket}` where time_bucket is a 10-minute window. Redis counter tracks actors in the window. After window expires, flush the aggregated notification.

**Push delivery:** iOS = APNs (Apple Push Notification Service), Android = FCM. Store device token per user in database, updated on each app launch. Fire-and-forget — delivery not guaranteed. Cassandra notification store is backup for in-app display.

**In-app real-time (WebSocket):**
- User opens app → WebSocket connection to Notification Gateway
- Gateway subscribes to Kafka for events matching that user_id
- Events pushed over WebSocket in < 1 second
- 50M concurrent connections → 1,000 gateway instances with async I/O (Tornado/Netty, 50K connections each)
- Consistent hashing routes each user_id to a consistent gateway instance

**Scale math:** 4.2B likes/day = 48,611 like events/second → aggregated → far fewer notifications → APNs/FCM handles millions of push sends/second.

---

### Q6: How do you prevent hot spots in the database?

**Answer:**
Hot spots occur when one row or partition gets disproportionate load.

**Celebrity profile row hotspot:**
Problem: Kylie Jenner's user row gets read millions of times per second.
Solution: Cache in Redis with 1-minute TTL. `GET user_profile:{user_id}` before hitting DB. 99.99% of reads served from Redis. DB gets 1 read per minute for her profile.

**Celebrity post like counter:**
Problem: A viral post gets 10,000 likes/second → `UPDATE posts SET like_count = like_count + 1` contends on one row.
Solution: Offload to Redis `INCR like_count:{post_id}`. Redis is single-threaded, INCR is atomic and O(1). Batch flush to PostgreSQL every 60 seconds. Discrepancy: at most 60 seconds stale — perfectly acceptable for a social counter.

**Celebrity follower table partition:**
Problem: Getting all followers of a celebrity requires reading 400M rows from one shard.
Solution: Dedicated shard for celebrity follower lists. No other users share that shard. Parallel reads from replicas. Pagination with cursor — never read all 400M at once.

**Kafka topic partition hot spots:**
Problem: All messages for a celebrity go to one Kafka partition (if partitioned by author_id).
Solution: Partition fanout by follower_id, not author_id. The celebrity's one post gets split across N partitions based on which follower range each worker handles.

**Request coalescing (dog-pile prevention):**
Problem: Cache expires for a celebrity profile → 50,000 simultaneous requests hit DB.
Solution: Use a distributed lock (Redis SETNX with 5-second TTL). Only ONE request fetches from DB and writes to cache. Others wait and then read from cache. Also known as "thundering herd" protection.

---

### Q7: Explain Instagram's approach to eventual consistency

**Answer:**
Instagram chooses availability over consistency for most features (AP in CAP theorem terms) because social media users tolerate slight staleness.

**Where eventual consistency is accepted:**

Feed staleness: your feed might be 10-30 seconds behind the absolute latest posts. This is fine — nobody notices.

Like count: the count displayed is approximate, refreshed from cache every few seconds. The actual count might be off by dozens or hundreds on viral posts. Irrelevant to users.

Follower count: updated asynchronously. After a celebrity posts, their follower count shown on profiles might be slightly stale for minutes. Acceptable.

**Where strong consistency is required:**

Privacy/access control: if you set your account to private, that change must take effect IMMEDIATELY. Users expect that posts are instantly hidden. Implemented with synchronous writes to the source of truth and immediate cache invalidation.

Your own posts: when you post a photo, you must see it on your profile immediately (read-your-writes consistency). Implemented by routing your own reads to the primary database for a short window after writing.

Authentication and security: if you change your password or revoke a session, that must take effect immediately. Implemented with synchronous writes and cache purging.

**Handling consistency issues gracefully:**
- Optimistic UI: show the user their own action (like, comment) immediately without waiting for server confirmation. Reconcile later.
- Soft errors: if the feed is stale, show a "pull to refresh" indicator rather than a hard error.
- Version vectors: detect when a client has stale data and proactively push updates.

---

### Q8: Design Instagram's search and Explore page

**Answer:**
Two distinct systems with different requirements:

**Search (user-initiated, keyword-driven):**
- ElasticSearch cluster for full-text search across users, hashtags, locations
- Separate indices: users index, hashtags index, locations index
- Autocomplete: edge n-gram tokenizer indexes "instagram" as "i", "in", "ins", ... allowing O(1) prefix matching
- Ranking: follower count + verified status + mutual follow proximity + past interaction history
- Popular query caching: top 50,000 queries cached in Redis with 5-minute TTL

**Explore (algorithmic discovery, shown without user typing):**
- Collaborative filtering: "users who interacted with the same posts as you also liked these posts"
- Content-based filtering: "you like dog photos → here are more dog photos" (image classification ML model)
- Trending detection: posts gaining engagement faster than expected given their age and the author's typical engagement rate
- Offline batch computation: Spark jobs run every 4-6 hours computing personalized recommendations for all active users, stored in Cassandra `explore_feed:{user_id}`
- Real-time layer: blend in trending posts from the last hour using a lightweight online model

**Hashtag feeds:**
- When a user clicks a hashtag: query ElasticSearch for post_ids with that tag, join with PostgreSQL for metadata, paginate with cursor
- Hot hashtags (trending) cached in Redis: `hashtag_top_posts:{tag}` → list of post_ids, refreshed every 15 minutes
- Hashtag index in PostgreSQL: `post_hashtags(tag, post_id DESC)` enables efficient reverse lookup

**Location search:**
- ElasticSearch geo_point queries for "posts near 37.7749, -122.4194"
- Search radius configurable: 1km, 5km, city-level
- Combined with user-facing "Places" pages aggregating all posts tagged at a location

---

### Q9: How does Instagram handle 100 PB of photo storage?

**Answer:**
Instagram stores over 1 trillion photos totaling 100+ petabytes. Key strategies:

**Tiered storage (lifecycle policies):**
```
Hot (< 90 days):     S3 Standard         $23/TB/month
Warm (90d - 1yr):    S3 Standard-IA      $12.50/TB/month
Cold (> 1 year):     S3 Glacier          $4/TB/month
Archive (> 5 years): S3 Glacier Deep     $1/TB/month

At 100 PB total:
  20 PB Hot:   $471K/month
  30 PB Warm:  $384K/month
  30 PB Cold:  $122K/month
  20 PB Archive: $20K/month
  Total: ~$997K/month ≈ $1M/month
```

**Deduplication:** Perceptual hashing (pHash) detects near-identical images. Viral memes uploaded by millions of users can be stored ONCE with reference counting. Conservative estimate: 10-15% storage savings.

**Erasure coding:** S3 uses erasure coding (not 3× replication) for stored objects. Achieves 11 nines (99.999999999%) durability with only ~1.4× storage overhead vs. 3× for naive replication. This alone saves 50% storage cost compared to full replication.

**Multiple resolution storage:** Instead of storing one original + generating on-the-fly, Instagram pre-generates 4 resolutions at upload time. The original (full resolution) moves to Glacier after 90 days. The four derivative sizes stay in Standard or Standard-IA. This trades storage space for CPU and latency savings on reads.

**Metadata separation:** Photo bytes in S3 (blob), photo metadata in PostgreSQL (relational). Losing S3 files is recoverable if metadata is intact (re-transcode originals). Losing PostgreSQL metadata means files in S3 are orphaned and unsearchable. PostgreSQL has PITR (point-in-time recovery) and cross-region replication for the metadata.

---

### Q10: Design Instagram's system to handle 10x sudden traffic spike

**Answer:**
Spikes occur during events: major sports finals, breaking news, celebrity announcements. A 10x spike on 500M DAU baseline means 5B concurrent user activity.

**Auto-scaling layers:**

API servers (stateless): Auto-scaling groups with CPU-based scaling policies. At 70% CPU, launch new instances. Pre-warm instances during scheduled events (Super Bowl, New Year's Eve). Scale from 1,000 to 10,000 instances in 5-10 minutes.

CDN: Self-scaling — CDN handles 10x traffic transparently. Photos are the majority of bytes; CDN absorbs them. Origin pull rate barely changes (cached).

Kafka: Consumer lag monitoring. Auto-scale consumer instances when lag exceeds 30 seconds. Kafka partitions must be pre-scaled (repartitioning requires coordination).

Redis: Redis Cluster handles traffic spikes by routing reads to replica nodes. Read-heavy workloads scale by adding read replicas. Write workloads (INCR for counters) stay on primary but INCR is O(1) and extremely fast.

**Circuit breakers:** If database response time exceeds 500ms, stop sending requests and return cached data. User sees slightly stale feed. This prevents a DB slowdown from cascading into a full service outage.

**Load shedding:** During extreme spikes, selectively drop low-priority operations: analytics events, recommendation model updates, and explore page refreshes are shed first. Core operations (feed read, photo upload, likes) are protected.

**Scheduled event preparation:** For Super Bowl or similar known spikes, Instagram pre-warms caches, increases database connection pool sizes, disables non-critical background jobs, and puts engineering on standby. Pre-scaling is always faster and cheaper than reactive scaling.

**Chaos Engineering:** Instagram regularly runs controlled failure injection (similar to Netflix Chaos Monkey) to validate that auto-scaling and circuit breakers actually work before they are needed in production.

---

*End of Instagram System Design Case Study*

**Summary of Key Architectural Decisions:**
1. Hybrid fanout (write for normal users, read for celebrities) solves the Kylie Jenner problem
2. Presigned S3 URLs eliminate API server bandwidth bottleneck for uploads
3. CDN with immutable cache headers makes photo delivery cheap and fast
4. Polyglot persistence: PostgreSQL for relational, Cassandra for time-series, Redis for cache
5. Cassandra native TTL is the elegant solution for Story expiry
6. Cursor-based pagination for consistency and performance at scale
7. Soft deletion with propagation window handles cache invalidation for deletes
8. Eventual consistency is intentional — social media can tolerate seconds of staleness
9. Instagram's custom 64-bit ID encodes shard ID and is K-sortable without coordination
10. The Django monolith served Instagram well for years — premature microservices is a trap
