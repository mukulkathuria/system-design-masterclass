# System Design Case Study: Netflix

> "Netflix is not a streaming company. It is a data company that happens to stream video."

---

## 1. Introduction and Scale

Netflix is the world's largest subscription video-on-demand service. Founded in 1997 as a DVD rental company, it pivoted to streaming in 2007 and has since become the gold standard for large-scale media delivery. As of 2024:

- **238 million paid subscribers** across 190+ countries
- **1 billion+ hours of content streamed per day**
- **~15% of global internet traffic** at peak hours
- **15,000+ titles** in the catalog (movies, series, documentaries)
- **700+ million events processed per day** (play, pause, seek, rating events)
- Peak bandwidth: **500 Gbps** egress from Open Connect CDN
- **36,000+ unique devices** supported (Smart TVs, mobile, tablets, browsers, game consoles)

Netflix's architecture is one of the most studied in the industry. Their engineering blog (netflixtechblog.com) has published hundreds of detailed articles on their systems.

---

## 2. Requirements Gathering

### 2.1 Functional Requirements

**Core Features:**
1. Users can browse and search the content catalog
2. Users can stream video at appropriate quality based on network conditions
3. Users can resume watching where they left off (across devices)
4. Users receive personalized content recommendations
5. Users can create and manage multiple profiles per account (family sharing)
6. Users can download content for offline viewing (mobile)
7. Content metadata (thumbnails, descriptions, ratings) must be displayable
8. Playback history and watchlist management
9. User authentication and device management (max N devices per plan)
10. Content licensing enforcement (different titles available in different countries)

**Out of Scope:**
- Live streaming (Netflix Live — separate system)
- Netflix Games
- DVD rental operations

### 2.2 Non-Functional Requirements

1. **High Availability:** 99.99% uptime — users expect video to start within 2 seconds
2. **Low Latency:** Video start time < 2 seconds; buffering ratio < 0.1%
3. **Scalability:** Handle Super Bowl-level simultaneous streams (10x normal peak)
4. **Adaptive Quality:** Seamlessly adjust resolution based on network bandwidth
5. **Global Reach:** Low-latency delivery in 190 countries via CDN
6. **Fault Tolerance:** Any single component failure must not stop video playback
7. **Security:** DRM (Digital Rights Management) to prevent piracy
8. **Cost Efficiency:** Video delivery is the primary infrastructure cost; must be optimized

---

## 3. Back-of-Envelope Estimation

### 3.1 Scale Numbers

```
Paid subscribers:               238 million
Daily active streamers:         ~100 million (42% of subscribers)
Peak concurrent streams:        ~30 million (30% of daily active)
Average stream duration:        ~80 minutes per session
Hours streamed per day:         1 billion hours
Content library:                15,000+ titles

Bandwidth per stream:
  4K HDR:      25 Mbps
  1080p HD:    8 Mbps
  720p:        4 Mbps
  480p:        1.5 Mbps
  360p:        0.7 Mbps
  Average:     ~5 Mbps (mix of quality levels)

Peak bandwidth at 30M streams:  30,000,000 * 5 Mbps = 150,000 Gbps = 150 Tbps

That is 150 terabits per second of outbound traffic at peak.
No single company can serve that from their own data centers.
This is why Open Connect (CDN) is absolutely critical.
```

### 3.2 Storage Estimation

```
Raw video upload (1 movie, ~2 hours):
  4K RAW (uncompressed): ~700 GB
  After encoding to HEVC (H.265): ~30-40 GB for 4K

Encoded variants per title (resolutions * codecs):
  Resolutions: 240p, 360p, 480p, 720p, 1080p, 4K (2160p)
  Codecs: H.264 (AVC), H.265 (HEVC), AV1 (newest, best compression)
  Audio tracks: multiple languages (English, Spanish, French, etc.)
  Subtitle tracks: 30+ languages per title

  Approximate encoded versions per title: 6 resolutions * 3 codecs = 18 video tracks
  Plus 20 audio languages + 30 subtitle tracks
  Total storage per title: ~100-200 GB

15,000 titles * 150 GB average = 2.25 PB for the full catalog

With geographic replication across Open Connect servers worldwide:
  If each title is stored at 1,000 ISP servers globally (for popular content):
  2.25 PB * 1,000 = 2.25 EB (exabytes) total global storage

Most titles are NOT stored at every location — popularity-weighted:
  Estimated total: ~100-200 PB across all Open Connect appliances
```

### 3.3 Request QPS

```
Catalog browse requests:        100M DAU * 20 browsing sessions = 2B requests/day
                                = 23,148 QPS average

Recommendation API:             100M * 10 page loads = 1B/day = 11,574 QPS

Video manifest requests         30M concurrent * 1 manifest/stream = 30M active
(for starting playback):        Starts: ~5M new streams/hour peak = 1,389/second

Events (play, pause, seek,      30M streams * 1 event/30sec = 1M events/second
quality change):

Search:                         ~100M searches/day = 1,157 QPS
```

---

## 4. High-Level Design

### 4.1 Architecture Overview

```
+------------------------------------------------------------------+
|                         CLIENTS                                   |
|  Smart TV   iOS/Android   Web Browser   Game Console   Tablet     |
+--------------------------------+---------------------------------+
                                 |
                  +-----------------------------+
                  |       Netflix Backend       |
                  |    (AWS Cloud Services)     |
                  +----+-------+------+---------+
                       |       |      |
        +--------------+  +----+  +---+----------+
        |                 |       |              |
+-------v------+  +-------v--+  +-v-----------+ |
| API Gateway  |  | Open     |  | Control     | |
| (Edge Auth,  |  | Connect  |  | Plane       | |
|  Rate Limit, |  | CDN      |  | (Playback   | |
|  Routing)    |  | (Video   |  |  service,   | |
+-------+------+  |  Bytes)  |  |  License)   | |
        |         +----------+  +-------------+ |
        |                                       |
+-------v------------------------------------------------+
|                  MICROSERVICES (700+ services)          |
|                                                         |
|  +-----------+  +-----------+  +--------------------+   |
|  |   User    |  |  Content  |  |  Recommendation    |   |
|  |  Service  |  |  Catalog  |  |  Engine            |   |
|  |           |  |  Service  |  |  (Personalization) |   |
|  +-----------+  +-----------+  +--------------------+   |
|                                                         |
|  +-----------+  +-----------+  +--------------------+   |
|  |  Search   |  |  Billing  |  |  Streaming Service |   |
|  |  Service  |  |  Service  |  |  (Manifest, DRM)   |   |
|  +-----------+  +-----------+  +--------------------+   |
|                                                         |
|  +-----------+  +-----------+  +--------------------+   |
|  |  Account  |  |  Viewing  |  |   Notification     |   |
|  |  Service  |  |  History  |  |   Service          |   |
|  +-----------+  +-----------+  +--------------------+   |
+----------------------------------------------------------+
        |
+-------v------------------------------------------------+
|                    DATA LAYER                           |
|                                                         |
|  +----------+  +-----------+  +----------+             |
|  |  MySQL   |  | Cassandra |  |  Redis   |             |
|  | (billing,|  | (viewing  |  | (session,|             |
|  |  accounts|  |  history, |  |  rate    |             |
|  |  plans)  |  |  counters)|  |  limiting|             |
|  +----------+  +-----------+  +----------+             |
|                                                         |
|  +----------+  +-----------+  +----------+             |
|  |ElasticS. |  |   Kafka   |  |   S3     |             |
|  | (search) |  | (events,  |  | (video   |             |
|  |          |  |  pipeline)|  |  storage)|             |
|  +----------+  +-----------+  +----------+             |
+----------------------------------------------------------+
        |
+-------v----------------------------------+
|        OFFLINE / DATA PIPELINE           |
|                                          |
|  +---------+  +--------+  +-----------+ |
|  |  Spark  |  |  Flink |  | Presto/   | |
|  | (batch  |  | (stream|  | Druid     | |
|  |  ML     |  |  proc) |  | (analytics| |
|  |  train) |  |        |  |  queries) | |
|  +---------+  +--------+  +-----------+ |
+------------------------------------------+
```

---

## 5. Deep Dive: Each Component

### 5.1 Video Upload and Transcoding Pipeline

When Netflix acquires a new title (movie or series), it must be processed before it can be streamed to any subscriber.

```
Content Acquisition
         |
         v
Master Video File (raw, e.g., ProRes 4K, 2-4 TB per movie)
         |
         v
Netflix Studio (on-premise)
    - Quality check
    - Color grading finalization
    - Audio master
         |
         v
Upload to AWS S3 (master storage)
         |
         v
Transcoding Pipeline (AWS Elemental Media Convert + custom workers)
         |
    +----+------------------------------------------------------------------+
    |                                                                        |
    |  Parallel transcoding workers (one per output variant):               |
    |                                                                        |
    |  Video tracks per resolution/codec:                                    |
    |    240p  AVC    (lowest, mobile data-saving)                          |
    |    360p  AVC                                                           |
    |    480p  AVC                                                           |
    |    720p  AVC    (HD)                                                   |
    |    720p  HEVC   (better quality at same bitrate)                      |
    |   1080p  AVC                                                           |
    |   1080p  HEVC                                                          |
    |   1080p  AV1    (Netflix's newest codec, 20% smaller than HEVC)       |
    |   2160p  HEVC   (4K HDR)                                              |
    |   2160p  AV1    (4K, best quality/size ratio)                         |
    |                                                                        |
    |  Audio tracks (encoded to AAC and Dolby Atmos):                       |
    |    English 5.1, English 2.0, English Audio Description                |
    |    Spanish (multiple regional variants), French, German,              |
    |    Japanese, Korean, Portuguese (BR), Mandarin, Arabic ...            |
    |    (20-50 audio tracks per title)                                      |
    |                                                                        |
    |  Subtitle/caption tracks:                                              |
    |    30-50 languages in SRT and TTML format                             |
    +------------------------------------------------------------------------+
         |
         v
HLS / DASH Segmentation
    - Each video track split into 4-second segments (.ts or .mp4 fragments)
    - Manifest files (.m3u8 for HLS, .mpd for DASH) generated
    - Each segment independently decodable (key frames at segment boundaries)
         |
         v
Quality Validation (automated)
    - VMAF (Video Multi-Method Assessment Fusion) score check
    - Bitrate ladder verification
    - Audio sync verification
    - Automated test streams across device simulators
         |
         v
Content Delivery to Open Connect
    - Proactive push to Open Connect appliances at ISPs worldwide
    - Popularity-weighted: new high-anticipated titles pushed to more PoPs
    - Long-tail titles cached at fewer locations (pulled on first request)
```

**Netflix's Innovation — Per-Title Encoding:**
Standard encoding uses a fixed bitrate ladder (1080p always at 8 Mbps). Netflix uses CONTENT-AWARE encoding: a complex action scene needs more bits; a slow talking-heads interview needs fewer. By analyzing each title's visual complexity, Netflix achieves 20% better quality at the same bitrate, or same quality at 20% lower bitrate. This saves significant storage and bandwidth costs.

**Netflix's AV1 push:**
AV1 is an open-source codec (no licensing fees) developed by the Alliance for Open Media (Google, Netflix, Amazon, etc.). Netflix completed the migration to AV1 for many streams in 2021. At 30M concurrent streams:
- HEVC baseline: 30M * 5 Mbps = 150 Tbps
- AV1 savings (20%): 30M * 4 Mbps = 120 Tbps
- Saved: 30 Tbps at peak — enormous bandwidth cost reduction

### 5.2 Open Connect CDN

Open Connect is Netflix's custom-built CDN. Unlike commercial CDNs (Akamai, Cloudfront), Netflix deploys its own hardware servers at ISPs and Internet Exchange Points (IXPs) worldwide.

```
Open Connect Architecture:

Netflix HQ / AWS S3          Open Connect Appliances
(Master Content Store) ====> (Deployed at ISPs globally)
                                      |
                                      | ISP's own network
                                      | (very cheap, zero transit cost)
                                      |
                              Subscriber's Home
                              (Verizon, Comcast, AT&T, etc.)

Traditional CDN flow:
  User --> Internet --> CDN PoP --> Internet --> Netflix S3
  Cost: expensive internet transit at multiple hops

Open Connect flow:
  User --> ISP's internal network --> Open Connect server at ISP
  Cost: near-zero (traffic never leaves the ISP's network)
```

**Why Open Connect is brilliant:**
- ISPs have massive backbone capacity WITHIN their own network (cheap)
- Peering from ISP to the open internet is expensive
- By placing Netflix servers INSIDE the ISP's network, video traffic never crosses expensive internet transit links
- ISPs benefit: less congestion on their internet uplinks
- Netflix benefits: dramatically lower bandwidth costs
- Users benefit: lower latency (server is physically close)

**Open Connect Appliance hardware:**
```
Large OCA (Open Connect Appliance):
  - 100+ TB of NVMe SSD storage
  - 100 Gbps network interface
  - Custom Linux OS (lightweight, optimized for video serving)
  - Located at major ISPs and IXPs: 6,000+ locations, 1,000+ ISPs

Flash OCA (smaller, for mid-size ISPs):
  - 10-20 TB SSD storage
  - 10 Gbps network interface

Content filling (nightly):
  - Netflix's backend identifies which titles are popular in each region
  - Proactively pushes those titles' segments to nearby OCAs during low-traffic hours (2-6 AM local time)
  - This is called "off-peak filling"

Content at play time:
  - Client's playback app connects to the best OCA (lowest latency, highest bandwidth)
  - If OCA doesn't have the segment: fetch from parent OCA or S3 origin, cache locally
  - Client measures multiple OCAs and picks the best one using ABR algorithm
```

**Scale:**
- 6,000+ servers worldwide
- Serves > 95% of Netflix traffic
- Peak: 500+ Gbps from a single large ISP deployment
- Estimated 100+ PB of content stored across all OCAs

### 5.3 Adaptive Bitrate Streaming (ABR)

ABR is what makes Netflix smooth even on variable network connections. The client continuously measures available bandwidth and switches between quality levels seamlessly.

```
ABR Flow:

1. User hits "Play"

2. Client requests manifest file:
   GET https://cdn.netflix.com/titles/avatar/master.m3u8

3. Manifest returned (HLS example):
   #EXTM3U
   #EXT-X-STREAM-INF:BANDWIDTH=500000,RESOLUTION=640x360
   360p_avc.m3u8
   #EXT-X-STREAM-INF:BANDWIDTH=2000000,RESOLUTION=1280x720
   720p_avc.m3u8
   #EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
   1080p_avc.m3u8
   #EXT-X-STREAM-INF:BANDWIDTH=15000000,RESOLUTION=3840x2160
   2160p_hevc.m3u8

4. Client selects quality based on measured bandwidth:
   Measured bandwidth: 3 Mbps
   Safety margin: 80%
   Effective bandwidth: 2.4 Mbps
   Selected: 720p AVC (2 Mbps)

5. Client downloads 4-second segments sequentially:
   GET /titles/avatar/720p/segment_001.ts
   GET /titles/avatar/720p/segment_002.ts
   ...

6. Buffer management:
   - Buffer target: 30 seconds ahead
   - If buffer > 60 seconds: pause downloads, wait
   - If buffer drops below 10 seconds: immediately downgrade quality
   - If buffer drops below 4 seconds: stall (buffering spinner)
   - If bandwidth improves and buffer is healthy: upgrade quality

7. Quality switch:
   Segment N: 720p
   Segment N+1: 1080p (seamless switch at segment boundary)
   User barely notices (720p -> 1080p) or notices briefly (1080p -> 480p)
```

**Netflix's custom ABR algorithm — BOLA (Buffer Occupancy Based Lyapunov Algorithm):**
Unlike simple bandwidth-based ABR, BOLA optimizes for overall playback quality while maintaining a healthy buffer. It considers:
- Current buffer level (more buffer = can afford higher quality risk)
- Available bandwidth (EWMA of last N segment download speeds)
- Estimated future bandwidth (based on time of day, historical patterns)
- Chunk size for each quality level

**Adaptive buffer pre-fetching:**
Netflix's client pre-fetches metadata about upcoming episodes and downloads the first 30-60 seconds of the NEXT episode while you are finishing the current one (during end credits). This makes the "next episode" start instantly.

### 5.4 Personalized Recommendation Engine

Netflix famously ran the Netflix Prize (2006-2009): $1M prize for a 10% improvement in their recommendation algorithm. Today their recommendations drive ~80% of content watched.

```
Recommendation Architecture:

Offline (batch):                                   Online (real-time):
  Spark ML Training Jobs                             Feature Store
       |                                                |
       v                                               v
  Matrix Factorization              Recent viewing history (last 10 items)
  (collaborative filtering)         Current time of day
  Content-based filtering           Current device type
  Deep learning (neural nets)       Country / language preference
  Bandit algorithms (exploration)   Session context
       |                                               |
       v                                               v
  Trained Model Artifacts          +-----------------+
  stored in S3/HDFS                |  Recommendation |
       |                           |  Service (online)|
       v                           +-----------------+
  Cassandra                               |
  (precomputed recs                       v
   per user_id)                   Re-rank with online signals
       |                                  |
       +------------------+---------------+
                          |
                          v
                 Ranked list of recommendations
                 returned to client in < 50ms

Input signals used:
  - What you watched (play events)
  - What you finished vs. abandoned (completion rate)
  - What you rated (thumbs up/down)
  - What you searched for
  - Time of day you watch (morning = different content than midnight)
  - Device you watch on (mobile = shorter content preference)
  - Content you browsed but did NOT watch (negative signal)
  - What similar users watched
  - Content metadata (genre, cast, director, year)
  - Thumbnail A/B test signals (which thumbnail made you click)
```

**Artwork Personalization:**
Netflix personalizes not just WHICH content to recommend, but WHICH THUMBNAIL to show. A thriller fan may see a tense action still from "Stranger Things"; a romance fan may see the same show's character relationship moments. This is called "artwork personalization" and it is powered by:
- User segment classification (action fan, romance fan, etc.)
- Computer vision analysis of available artwork frames
- A/B testing to measure click-through rate by segment
- Contextual bandits: exploit best thumbnail for segment, explore new thumbnails

### 5.5 User Authentication and Device Management

Netflix must enforce subscription plan limits and DRM across 36,000+ device types.

```
Authentication Flow:

1. User enters email + password on Netflix.com or app
   Client sends: POST /api/login {email, password}

2. API Gateway validates credentials against MySQL (hashed with bcrypt)

3. On success: issue tokens
   - Short-lived JWT access token (15 minutes TTL)
   - Long-lived refresh token (30 days TTL, stored in Redis)
   - Session token (stored client-side in secure cookie/keystore)

4. Subsequent API requests:
   - Include JWT in Authorization header
   - API Gateway validates JWT signature (stateless, no DB lookup)
   - If JWT expired: use refresh token to get new JWT

5. Device registration (limited per plan):
   Basic: 1 screen
   Standard: 2 screens
   Premium: 4 screens
   
   Device fingerprint: device type + unique device ID
   Stored in: devices table per user_account_id
   Enforced at: streaming session start

6. Concurrent stream enforcement:
   Redis stores active stream count per account:
     Key: "active_streams:{account_id}"
     Value: count (expires when stream ends or heartbeat stops)
   Check: at stream start, INCR; if count > plan_limit, reject
   Cleanup: client sends heartbeat every 30s; if heartbeat stops, decrement after 60s TTL
```

**DRM (Digital Rights Management):**
Netflix uses Widevine (Google) for Android/Chrome, FairPlay (Apple) for iOS/macOS/Safari, and PlayReady (Microsoft) for Windows devices.

```
DRM Flow:
1. Client requests license for a specific title:
   POST /license-server {title_id, device_certificate, client_info}

2. License server validates:
   - Is user subscribed?
   - Does user have rights to this title in their country?
   - Is device trusted (not blacklisted)?
   
3. License server returns encrypted content key:
   - Content Key encrypted with device's public key
   - Device's TEE (Trusted Execution Environment) decrypts key
   - Video is decrypted ON device, never in plain text in memory
   
4. Playback: device decrypts segments using the content key
   - Even if someone captures the network traffic, they get encrypted bytes
   - Even if they dump device memory during playback, TEE prevents key extraction
```

### 5.6 Data Pipeline: Processing Billions of Events

Netflix generates 700 million+ events per day from all subscriber activities. This data drives recommendations, A/B testing, business analytics, and content decisions.

```
Event Pipeline Architecture:

Client Events (play, pause, seek, quality change, title click)
         |
         v
    Event Collector API
    (Kafka Producer)
         |
         v
+--------+--------------------------------------------------+
|                     KAFKA CLUSTER                          |
|  Topics: user.events, play.events, error.events,           |
|           recommendation.events, ab.test.events            |
|  Scale: 700M events/day = ~8,100 events/second avg        |
|         Peak: ~100,000 events/second                       |
+--------+--------------------------------------------------+
         |
    +----+---------------------------+
    |                               |
    v                               v
REAL-TIME LAYER                BATCH LAYER
(Apache Flink)                 (Apache Spark)
    |                               |
    v                               v
Stream processing:             Batch processing:
- Anomaly detection            - Daily recommendation training
- Real-time A/B test metrics   - Content performance analysis
- Live viewing heatmaps        - Subscriber churn prediction
- Trending content             - Business intelligence reports
- Circuit breaker triggers     - ML model training datasets
    |                               |
    v                               v
Elasticsearch               Amazon S3 / Hive
(real-time dashboards)      (data lake, Presto queries)
    |                               |
    +------+------------------------+
           |
           v
    Cassandra / DynamoDB
    (ML feature store,
     user preference cache)
```

**The Lambda Architecture at Netflix:**
Netflix uses a Lambda architecture — processing the same event stream twice:
1. Speed layer (Flink): process in real time (seconds latency), approximate results
2. Batch layer (Spark): process all historical data (hours latency), exact results
3. Serving layer: merge batch and speed results for complete, accurate output

This pattern ensures that even if the real-time system has minor errors, the batch reprocessing corrects them.

### 5.7 Chaos Engineering — Chaos Monkey

Netflix invented Chaos Engineering. The idea: if your system must tolerate failures, intentionally cause failures in production to ensure your fault tolerance actually works.

```
Chaos Monkey (runs in production):
  - Randomly terminates EC2 instances during business hours
  - Forces engineers to build services that survive instance death
  - "If you can't handle one instance dying, you can't handle AWS failures"

Chaos Kong:
  - Terminates an entire AWS region
  - Tests cross-region failover
  - Ensures Netflix stays up even during regional AWS outages

Latency Monkey:
  - Introduces artificial network latency between services
  - Tests timeout handling and graceful degradation

Conformity Monkey:
  - Identifies services that violate best practices
  - Ensures all services have health endpoints, proper tagging, etc.

Doctor Monkey:
  - Monitors service health metrics
  - Automatically retires unhealthy instances

Key lesson: "Hope is not a strategy. Chaos engineering proves your fault tolerance."
```

**The Circuit Breaker Pattern (Hystrix):**
Netflix built Hystrix, an open-source circuit breaker library. When a downstream service fails:

```
Circuit Breaker States:

CLOSED (normal)
  - All requests pass through
  - Monitor failure rate

     If failure rate > threshold (e.g., 50% in 10 seconds):
     OPEN
       - All requests immediately fail fast
       - No requests go to the broken service
       - Wait for recovery timeout (e.g., 30 seconds)

     After recovery timeout:
     HALF-OPEN
       - Allow one test request through
       - If success: go back to CLOSED
       - If failure: go back to OPEN

Benefits:
  + Fast failure (milliseconds vs waiting for timeout)
  + Cascading failures prevented
  + Service gets breathing room to recover
  + Client can use cached response or fallback
```

**Hystrix in Netflix context:**
```
User requests recommendation
         |
         v
  Hystrix wrapper around
  Recommendation Service call
         |
    [Circuit CLOSED?]
    |               |
   YES              NO (OPEN)
    |               |
    v               v
  Call          Return fallback:
  service       "Popular on Netflix"
                (pre-cached top 20 titles)
                User gets something useful
                instead of error page
```

---

## 6. Data Model

### 6.1 Core Schemas

```sql
-- Users and Accounts
CREATE TABLE accounts (
    account_id      BIGSERIAL PRIMARY KEY,
    email           VARCHAR(255) UNIQUE NOT NULL,
    password_hash   VARCHAR(60),          -- bcrypt hash
    plan_id         INT REFERENCES plans(plan_id),
    country         CHAR(2),              -- ISO country code
    created_at      TIMESTAMP DEFAULT NOW(),
    is_active       BOOLEAN DEFAULT TRUE,
    next_billing_at TIMESTAMP
);

-- Profiles (each account can have multiple profiles)
CREATE TABLE profiles (
    profile_id      BIGSERIAL PRIMARY KEY,
    account_id      BIGINT REFERENCES accounts(account_id),
    name            VARCHAR(50),
    avatar_url      TEXT,
    is_kids         BOOLEAN DEFAULT FALSE,  -- Kids profile = content restrictions
    language        VARCHAR(10),            -- preferred language
    created_at      TIMESTAMP DEFAULT NOW()
);

-- Subscription Plans
CREATE TABLE plans (
    plan_id         INT PRIMARY KEY,
    name            VARCHAR(50),  -- Basic, Standard, Premium
    price_usd       DECIMAL(10,2),
    max_screens     INT,          -- concurrent streams
    video_quality   VARCHAR(10),  -- SD, HD, 4K_HDR
    download_allowed BOOLEAN
);

-- Content Catalog
CREATE TABLE titles (
    title_id        BIGINT PRIMARY KEY,
    name            VARCHAR(255),
    type            VARCHAR(20),  -- 'movie', 'series', 'documentary', 'special'
    description     TEXT,
    release_year    INT,
    rating          VARCHAR(10),  -- G, PG, PG-13, R, TV-MA
    duration_min    INT,          -- for movies
    num_seasons     INT,          -- for series
    maturity_score  INT,          -- 0-100 for kids filtering
    added_at        TIMESTAMP
);

-- Episodes (for series)
CREATE TABLE episodes (
    episode_id      BIGINT PRIMARY KEY,
    title_id        BIGINT REFERENCES titles(title_id),
    season_num      INT,
    episode_num     INT,
    name            VARCHAR(255),
    description     TEXT,
    duration_min    INT,
    air_date        DATE
);

-- Video Assets (transcoded versions)
CREATE TABLE video_assets (
    asset_id        BIGSERIAL PRIMARY KEY,
    title_id        BIGINT,
    episode_id      BIGINT,           -- NULL for movies
    resolution      VARCHAR(10),      -- 240p, 360p, 480p, 720p, 1080p, 2160p
    codec           VARCHAR(10),      -- avc, hevc, av1
    bitrate_kbps    INT,
    storage_url     TEXT,             -- S3 path of master segments
    cdn_path_prefix TEXT,             -- path prefix on Open Connect
    duration_sec    FLOAT,
    segment_count   INT
);

-- Content Rights (which countries have which titles)
CREATE TABLE content_rights (
    title_id        BIGINT,
    country         CHAR(2),
    available_from  DATE,
    available_to    DATE,            -- NULL = indefinite
    PRIMARY KEY (title_id, country)
);

-- Content Genres / Tags (many-to-many)
CREATE TABLE genres (
    genre_id        SMALLINT PRIMARY KEY,
    name            VARCHAR(50)
);

CREATE TABLE title_genres (
    title_id        BIGINT,
    genre_id        SMALLINT,
    PRIMARY KEY (title_id, genre_id)
);

-- Devices
CREATE TABLE user_devices (
    device_id       BIGSERIAL PRIMARY KEY,
    account_id      BIGINT REFERENCES accounts(account_id),
    device_fingerprint  TEXT UNIQUE,
    device_type     VARCHAR(50),    -- SmartTV, iOS, Android, Web, etc.
    device_name     VARCHAR(100),   -- "John's iPhone"
    last_seen_at    TIMESTAMP,
    is_active       BOOLEAN DEFAULT TRUE
);
```

### 6.2 Cassandra Schema (High-Write, Time-Series)

```cql
-- Viewing history (Cassandra: high write, time-series, TTL)
CREATE TABLE viewing_history (
    profile_id  BIGINT,
    watched_at  TIMESTAMP,
    title_id    BIGINT,
    episode_id  BIGINT,
    progress_sec INT,              -- how far through the episode
    completed   BOOLEAN,
    device_type TEXT,
    quality     TEXT,              -- quality level at end of session
    PRIMARY KEY (profile_id, watched_at, title_id)
) WITH CLUSTERING ORDER BY (watched_at DESC)
  AND default_time_to_live = 31536000;  -- 1 year retention

-- Resume position (frequently updated, must be fast)
CREATE TABLE resume_positions (
    profile_id  BIGINT,
    title_id    BIGINT,
    episode_id  BIGINT,
    position_sec INT,             -- seconds into the episode
    updated_at  TIMESTAMP,
    PRIMARY KEY (profile_id, title_id)
);

-- User ratings
CREATE TABLE user_ratings (
    profile_id  BIGINT,
    title_id    BIGINT,
    rating      SMALLINT,         -- 1 = thumbs down, 2 = thumbs up, 3 = two thumbs up
    rated_at    TIMESTAMP,
    PRIMARY KEY (profile_id, title_id)
);

-- Pre-computed recommendations per profile
CREATE TABLE recommendations (
    profile_id   BIGINT,
    row_id       TEXT,            -- "Because you watched...", "Top Picks"
    rank         INT,
    title_id     BIGINT,
    score        FLOAT,
    reason       TEXT,
    generated_at TIMESTAMP,
    PRIMARY KEY (profile_id, row_id, rank)
) WITH default_time_to_live = 86400;  -- Refresh daily

-- Active streaming sessions (for concurrent stream enforcement)
CREATE TABLE active_streams (
    account_id   BIGINT,
    session_id   UUID,
    device_id    BIGINT,
    title_id     BIGINT,
    started_at   TIMESTAMP,
    last_heartbeat TIMESTAMP,
    PRIMARY KEY (account_id, session_id)
) WITH default_time_to_live = 300;  -- 5 min TTL, refreshed by heartbeat
```

---

## 7. API Design

### 7.1 Core REST Endpoints

```
Authentication:
  POST   /v1/auth/login
  POST   /v1/auth/logout
  POST   /v1/auth/refresh
  GET    /v1/auth/devices            -- list registered devices
  DELETE /v1/auth/devices/{id}       -- remove device

Catalog:
  GET    /v1/catalog?genre=action&page=...     -- browse catalog
  GET    /v1/titles/{title_id}                 -- title details
  GET    /v1/titles/{title_id}/episodes        -- episode list (series)
  GET    /v1/titles/{title_id}/similar         -- similar titles
  GET    /v1/search?q={query}&limit=20         -- search

Streaming:
  GET    /v1/play/{title_id}                   -- get playback manifest
  GET    /v1/play/{title_id}/{episode_id}      -- episode-specific manifest
  POST   /v1/license/{title_id}               -- request DRM license
  POST   /v1/stream/start                     -- register stream start
  POST   /v1/stream/heartbeat/{session_id}    -- keep-alive
  POST   /v1/stream/end/{session_id}          -- stream ended

Progress:
  GET    /v1/profiles/{id}/resume/{title_id}  -- get resume position
  PUT    /v1/profiles/{id}/resume/{title_id}  -- update resume position
  GET    /v1/profiles/{id}/history            -- viewing history

Personalization:
  GET    /v1/profiles/{id}/recommendations    -- home page rows
  GET    /v1/profiles/{id}/continue-watching  -- in-progress titles
  GET    /v1/profiles/{id}/my-list            -- user's watchlist
  POST   /v1/profiles/{id}/my-list/{title_id} -- add to watchlist
  DELETE /v1/profiles/{id}/my-list/{title_id} -- remove from watchlist

Ratings:
  PUT    /v1/profiles/{id}/ratings/{title_id} -- rate a title
  GET    /v1/profiles/{id}/ratings            -- list all ratings
```

### 7.2 Playback Manifest Response

```json
GET /v1/play/tt0120338  (Titanic)

HTTP 200 OK
{
  "title_id": "tt0120338",
  "title_name": "Titanic",
  "manifest_url": "https://occ-0-2342-2219.1.nflxso.net/dnm/api/v6/.../master.m3u8",
  "drm": {
    "scheme": "widevine",
    "license_server": "https://widevine-proxy.lic.netflix.com/widevine",
    "certificate_url": "https://www.netflix.com/nqid"
  },
  "resume_position_sec": 3742,
  "audio_tracks": [
    { "language": "en", "codec": "aac", "channels": "5.1", "default": true },
    { "language": "es", "codec": "aac", "channels": "2.0" },
    { "language": "fr", "codec": "aac", "channels": "2.0" }
  ],
  "subtitle_tracks": [
    { "language": "en", "format": "ttml", "forced": false },
    { "language": "es", "format": "ttml", "forced": false }
  ],
  "playback_config": {
    "buffer_goal_sec": 30,
    "min_buffer_sec": 10,
    "max_buffer_sec": 60
  },
  "session_id": "sess_abc123",
  "open_connect_endpoints": [
    { "url": "https://ipv4-c001-lax001.1.nflxso.net/", "priority": 1 },
    { "url": "https://ipv4-c002-lax001.1.nflxso.net/", "priority": 2 }
  ]
}
```

### 7.3 Events API (Telemetry)

```json
POST /v1/events/batch

{
  "session_id": "sess_abc123",
  "profile_id": 12345,
  "events": [
    {
      "type": "QUALITY_CHANGE",
      "timestamp": "2024-01-15T20:30:45.123Z",
      "data": {
        "from_quality": "720p",
        "to_quality": "1080p",
        "reason": "bandwidth_increase",
        "buffer_level_sec": 28.5
      }
    },
    {
      "type": "PROGRESS",
      "timestamp": "2024-01-15T20:31:00.000Z",
      "data": {
        "position_sec": 3790,
        "title_id": "tt0120338"
      }
    }
  ]
}
```

---

## 8. Scale Deep Dive

### 8.1 Handling 10x Traffic (Super Bowl Scale)

```
Normal peak:     30 million concurrent streams
10x peak:       300 million concurrent streams (hypothetical)

At 5 Mbps avg, that is 1,500 Tbps = 1.5 Pbps of streaming traffic.
No company can sustain this from cloud compute alone.

Reality: Netflix pre-positions content at ISPs for exactly this reason.
During a content event (new season drop, major new movie):

  - 90%+ of traffic is content bytes: served by Open Connect (CDN)
  - OCAs scale because they are physical hardware per ISP with large SSD
  - Adding capacity = deploying more OCA hardware (done months in advance)
  - The API/control plane (backend services) handles metadata, auth, recommendations
    This scales on AWS with auto-scaling

API layer scaling for 10x:
  - API services on EC2 with auto-scaling groups
  - At 10x: scale from 10,000 to 100,000 API server instances
  - AWS has enough capacity in multiple regions for this
  - Pre-warming: if a season release is planned, pre-scale hours in advance

Cassandra at 10x:
  - Already designed for horizontal scale
  - Add nodes: data rebalances automatically
  - Linear scaling: 3x nodes = 3x throughput
  - 10x requires: increase from 200 to 2,000 Cassandra nodes

Database (MySQL) at 10x:
  - MySQL for billing and accounts does NOT need to scale 10x
  - Streams starting = authentication events = reads (checking subscription)
  - Read replicas handle this: scale from 20 to 200 read replicas
  - Writes (new subscriptions) are low volume, primary handles them
```

### 8.2 Multi-Region Architecture

```
Netflix operates in 3 AWS regions for redundancy:
  - us-east-1 (primary)
  - us-west-2 (secondary)
  - eu-west-1 (tertiary)

Active-Active-Active: all three regions serve live traffic.
Traffic routing: Route53 latency-based routing.

Data replication:
  - Cassandra: multi-datacenter replication (NetworkTopologyStrategy)
    Write: quorum across regions (EACH_QUORUM or LOCAL_QUORUM)
    Read: LOCAL_QUORUM (read from closest region)
  - MySQL: primary in us-east-1, replicas in us-west-2 and eu-west-1
    Writes: us-east-1 only (synchronous replication to standby)
    Reads: any region (asynchronous replication, slight staleness OK)
  - Redis: per-region, no cross-region sync (session-local data OK)

Regional failover:
  If us-east-1 goes down:
    1. Route53 health check detects failure (< 30 seconds)
    2. Traffic automatically routes to us-west-2 and eu-west-1
    3. Cassandra: us-west-2 and eu-west-1 already have all data
    4. MySQL: us-west-2 replica promoted to primary (< 60 seconds)
    5. Netflix users experience: brief slowdown, then normal service

Chaos Kong validation:
  Netflix regularly terminates an entire region in production to ensure
  this failover actually works in practice, not just in theory.
```

### 8.3 Handling the "New Season" Traffic Spike

```
Scenario: Stranger Things Season 5 drops globally at midnight Pacific time.

Problem: 10-20 million subscribers hit "Play" simultaneously at 12:00 AM.

Preparation (hours before):
  1. Content pre-positioned: every OCA in every major ISP worldwide
     already has all Stranger Things S5 segments (pushed overnight)
  2. API services pre-scaled: auto-scaling group min-instances increased
     from 1,000 to 5,000 before midnight
  3. Recommendation cache warmed: "Stranger Things S5" pre-computed
     into recommendation rows for likely viewers
  4. CDN edge caches warmed: manifest files, thumbnails pre-cached at CDN
  5. Database connection pools increased: MySQL pool size doubled

At 12:00:00 AM:
  - 5 million simultaneous play clicks in the first second
  - 5M manifest requests hit API Gateway
  - API Gateway routes to Playback Service (stateless, scaled to 5K instances)
  - 5M DRM license requests hit license server
  - 5M stream heartbeat registrations in Cassandra

  The content bytes (the actual video) go to Open Connect:
  - OCA already HAS the content in its SSD
  - 5M streams * 5 Mbps = 25 Tbps of OCA traffic
  - Distributed across thousands of ISPs globally
  - Each ISP serves only its own subscribers
  - No single chokepoint

After first minute:
  - New sessions starting at lower rate (e.g., 500K/minute)
  - 30M concurrent streams in steady state
  - OCAs handle the bulk; API layer handles heartbeats + metadata
```

### 8.4 Microservices at 700+ Services

```
Netflix's microservice ecosystem:

Services: 700+
Language: Predominantly Java (Spring Boot), some Python (ML), Node.js (UI)
Communication: REST and gRPC
Service discovery: Eureka (Netflix's own service registry)
Load balancing: Ribbon (client-side load balancer, also Netflix-built)
API Gateway: Zuul (Netflix-built, open-source)

How do 700 services communicate reliably?

  Service A needs data from Services B, C, D
  
  Without fault tolerance:
    A -> B (B is down for 500ms) -> A waits -> A times out after 5 seconds
    Meanwhile, A is serving thousands of requests, each waiting 5 seconds
    A's thread pool exhausts
    A becomes unresponsive
    Upstream service E (which calls A) also starts timing out
    CASCADE: one small failure in B kills A, E, and eventually the whole system
  
  With Hystrix circuit breakers:
    A -> B (B is down) -> Hystrix detects failure rate > threshold
    Circuit OPENS: all future calls to B immediately return fallback (no waiting)
    A's threads are not blocked
    A remains responsive with degraded (not failed) behavior
    B has breathing room to recover
    Circuit eventually tries a test request, B responds, circuit CLOSES

Netflix's rule: every service-to-service call MUST have a circuit breaker.
```

---

## 9. Real-World Netflix Architecture

### 9.1 How Netflix Actually Built It

**2007: Early streaming**
- Monolithic Java application
- MySQL for all data
- Physically deployed in their own data center
- DVD infrastructure repurposed for streaming operations

**2008: The Great Database Corruption**
- A database corruption event caused Netflix to have no DVD shipments for 3 days
- This was the catalyst for the cloud migration
- Reed Hastings and the engineering team decided: we cannot rely on our own infrastructure

**2008-2012: AWS Migration**
- Gradual migration from Netflix's own data center to AWS
- Moved to microservices architecture
- Started open-sourcing tools: Eureka, Ribbon, Hystrix, Zuul, Chaos Monkey
- This made Netflix famous in the microservices world

**2012: Global launch**
- Cassandra adopted for viewing history and activity data
- Kafka introduced for event streaming
- Open Connect CDN launched
- ElasticSearch for search
- HDFS/Hive/Pig for data warehouse

**2015-2018: Data science dominance**
- Spark adopted for ML training
- Personalization becomes the core product differentiator
- Artwork personalization launched
- Video quality improvements: per-title encoding

**2018-2024: Efficiency and quality**
- AV1 codec adoption (open-source, no license fees, 20% better compression)
- Spatial audio (Dolby Atmos) for premium subscribers
- HTTP/3 (QUIC) testing for faster stream startup
- Server-side rendering migration for faster app startup

### 9.2 Tech Stack Details

```
API Services:
  Runtime:      Java (JDK 17+), Spring Boot 3.x
  Framework:    Spring MVC + WebFlux (reactive)
  RPC:          gRPC (between services), REST (client-facing)
  Build:        Gradle
  Container:    Docker + Titus (Netflix's Mesos-based container platform)
  
Databases:
  MySQL:        Billing, accounts, subscription management
                Aurora MySQL on AWS (managed, auto-scaling, Multi-AZ)
  Cassandra:    Viewing history, recommendations, resume positions
                Netflix runs Cassandra on EC2 (self-managed, not AWS Keyspaces)
                Reason: need fine-grained control over compaction and repair
  Redis:        Session cache, rate limiting, active stream count
                ElastiCache for Redis on AWS
  DynamoDB:     Some microservices for simple key-value needs
                Fully managed, no ops overhead

Streaming:
  Protocol:     HLS (iOS, Apple TV), DASH (Android, Web, Smart TV)
  Codec:        H.264/AVC, H.265/HEVC, AV1
  Packaging:    Bento4, FFmpeg (open-source, customized)
  CDN:          Open Connect (custom), AWS CloudFront (fallback)
  DRM:          Widevine (Google), FairPlay (Apple), PlayReady (Microsoft)

Data/ML:
  Batch:        Apache Spark on AWS EMR
  Stream:       Apache Flink (real-time event processing)
  ML Platform:  Metaflow (Netflix open-source, Python ML workflow tool)
  Feature Store: Internal, built on Cassandra + Redis
  Experiment Platform: Netflix XP (A/B testing framework)
  Data Warehouse: Iceberg tables on S3 + Spark/Presto/Trino queries

Observability:
  Metrics:      Atlas (Netflix's time-series metrics system, open-source)
  Tracing:      Zipkin (distributed tracing, Netflix contributed to its creation)
  Logging:      Elasticsearch + Kibana (centralized log aggregation)
  Alerting:     PagerDuty integration with Atlas anomaly detection
  Dashboard:    Grafana

CI/CD:
  SCM:          Git (internal hosted + GitHub)
  Build/Deploy: Spinnaker (Netflix's CD platform, open-source, now used by Google, Apple, etc.)
  Canary:       Automated canary analysis with Kayenta (Spinnaker plugin)
```

---

## 10. Trade-offs

### 10.1 Own CDN (Open Connect) vs. Commercial CDN

```
Commercial CDN (Akamai, Cloudfront):
  Pros:
    + No capital investment (servers are CDN provider's CapEx)
    + Global presence immediately
    + CDN provider handles operations
    + Pay per use (OpEx)
  
  Cons:
    - Expensive at Netflix scale (15% of global internet traffic)
    - Less control over performance optimization
    - Content-unaware (no Netflix-specific optimizations)
    - Shared infrastructure with competitors

Open Connect (Netflix's own CDN):
  Pros:
    + Dramatically lower cost at scale (traffic stays within ISP network)
    + Full control over hardware, OS, serving software
    + Netflix-specific optimizations (content-aware, ABR integration)
    + Partnership value with ISPs (they benefit too)
    + Better performance (servers physically closer to users)
  
  Cons:
    - Massive capital investment (hardware + operations team)
    - Operational complexity (6,000+ servers to manage)
    - Takes years to build the ISP partnership network
    - Not viable for smaller streaming services

Conclusion: At Netflix's scale, Open Connect saves hundreds of millions of
dollars annually. Below ~$50M/year CDN spend, commercial CDN is better.
```

### 10.2 Microservices vs. Monolith

```
Netflix's journey: monolith (2007) -> microservices (2012+)

Monolith advantages they lost:
  + Simple deployment (one artifact)
  + Easy debugging (one log stream)
  + In-process calls (no network overhead)
  + Simple transactions (ACID across all operations)
  + No service discovery needed
  + Easy to run locally

Microservices advantages they gained:
  + Independent scaling (video serving scales differently from billing)
  + Independent deployment (700 teams can deploy without coordination)
  + Technology heterogeneity (Java for APIs, Python for ML)
  + Fault isolation (recommendation service failure doesn't kill playback)
  + Team autonomy (each team owns their service end-to-end)

The microservices cost they pay:
  - 700+ services to monitor and maintain
  - Distributed tracing required (Zipkin)
  - Network latency between services (mitigated with connection pooling)
  - Distributed transaction challenges (no cross-service ACID)
  - Service discovery complexity (Eureka)
  - The "distributed monolith" trap (services too coupled)

Netflix's verdict: microservices right for their scale and team size.
For teams under 20 engineers, a well-structured monolith is almost always better.
```

### 10.3 Consistency vs. Availability

```
Feature                    Consistency   Availability   Choice
--------------------------------------------------------------------
Subscription status        Strong        Medium         CP (must not let
                                                        expired subs stream)
Resume position            Eventual      High           AP (1-2 sec behind OK)
Viewing history            Eventual      High           AP (seconds stale OK)
Recommendations            Eventual      High           AP (daily batch OK)
Content rights (geo)       Strong        Medium         CP (legal requirement)
Payment processing         Strong        Low(er)        CP (financial correctness)
Rating/thumbs              Eventual      High           AP (approximate OK)
Active stream count         Strong        Medium         CP (plan limit enforcement)
Search results             Eventual      High           AP (seconds stale OK)
```

---

## 11. AGENT DISCUSSION — Junior and Senior Engineer Q&A

**Junior:** Netflix streams to 30 million concurrent viewers. How is that even possible technically?

**Senior:** The key insight is: Netflix does NOT serve video from their own servers in any meaningful sense at peak. They have a custom CDN called Open Connect. Netflix has deployed their own servers — called Open Connect Appliances — inside the network infrastructure of virtually every major ISP in the world. Comcast, Verizon, AT&T, Sky, Deutsche Telekom — they all have Netflix servers in their facilities. When a Comcast subscriber in Chicago watches Stranger Things, the video bytes travel from a Netflix server INSIDE Comcast's Chicago data center, over Comcast's internal network, to the subscriber's home. The traffic NEVER touches the public internet. Comcast's internal network has enormous capacity (it has to, to serve all their subscribers anyway). Netflix essentially piggybacks on ISP infrastructure that already exists. The 30 million concurrent streams are distributed across thousands of ISPs globally, so no single server or network handles more than a few hundred thousand streams.

**Junior:** Why does Netflix transcode each movie into 18 different versions? That seems wasteful.

**Senior:** It is wasteful in storage, but it is far less wasteful than the alternative. Think about what happens if you only store ONE version — say, 4K at 25 Mbps. A mobile user on 3G with 1 Mbps of bandwidth tries to watch. They cannot play the 4K version. Their only options are: buffer forever, or not watch at all. Either outcome loses Netflix a subscriber. By pre-computing versions at every quality level from 240p to 4K, Netflix ensures that EVERY subscriber on EVERY network condition can have a smooth playback experience. The storage cost (roughly 100-200 GB per title) is a one-time fixed cost. The benefit — a smooth experience that retains 238 million subscribers — is enormous. Additionally, Netflix uses content-aware encoding: a slow-paced drama needs fewer bits at the same quality as an action movie. They analyze each title and optimize the bitrate ladder per title. A slow arthouse film might need only 70% of the bits a fast action film needs at the same perceptual quality.

**Junior:** What is the purpose of Chaos Monkey? Surely breaking your own production systems is reckless?

**Senior:** This is one of the most counterintuitive but brilliant ideas in modern systems engineering. The mental model shift is: if your system is going to fail anyway (and it will — AWS has outages, servers die, network links go down), then YOU should be the one causing the failures in controlled conditions, not random chance at 3 AM on a Friday. Chaos Monkey randomly terminates EC2 instances during business hours when your best engineers are at work and paying attention. This forces a reckoning: either your service handles instance death gracefully (because of retries, circuit breakers, redundant instances), or it fails badly and you fix it NOW, in a controlled way, with engineers watching dashboards. Netflix discovered hundreds of latent single points of failure this way — services that were supposed to be redundant but actually had subtle dependencies on a single instance. Every failure caused by Chaos Monkey during the day prevents an uncontrolled failure at the worst possible time.

**Junior:** How does Adaptive Bitrate streaming decide to switch from 720p to 1080p mid-video? What is the algorithm?

**Senior:** The algorithm has several components. First, bandwidth estimation: every time the client downloads a video segment, it measures how long the download took and calculates the download speed. It uses an exponentially weighted moving average (EWMA) to smooth out fluctuations — recent measurements count more than old ones. Second, buffer level tracking: the client knows exactly how many seconds of video it has buffered ahead. If the buffer is at 45 seconds, the client can afford to take risks (request a higher quality segment that might take longer to download). If the buffer is at 8 seconds, the client should request the lowest quality that definitely downloads in time. Third, the decision: Netflix's BOLA algorithm (Buffer Occupancy Based Lyapunov Algorithm) mathematically optimizes for maximum average quality while maintaining a buffer above a minimum threshold. It considers both bandwidth AND buffer level together, unlike simpler algorithms that only look at bandwidth. The switch happens at segment boundaries — every 4 seconds, the client decides which quality level to request for the next segment.

**Junior:** How does Netflix know what language to serve each user? Can a user watch in a language different from their country?

**Senior:** Absolutely, and this is one of Netflix's key user experience features. The user's language preference is stored in their profile settings (one account can have multiple profiles, each with different language preferences). When the client requests the playback manifest, it includes the preferred audio language and subtitle language. The manifest includes ALL available audio and subtitle tracks. The client then selects the appropriate tracks. For the audio: the video is the same stream regardless of language — only the audio track switches. For subtitles: the subtitle track is downloaded separately as a tiny text file. This architecture means Netflix only needs ONE set of video encodes per title, but can support 50 languages of audio and 30+ languages of subtitles independently. A family where Dad prefers Japanese audio, Mom prefers English audio, and the kids need subtitles — all can be accommodated with the same video stream.

**Junior:** What happens to my resume position when I switch from watching on my laptop to continuing on my TV?

**Senior:** Your resume position is stored in a Cassandra table keyed on (profile_id, title_id). Cassandra is the right choice here because: it is always available (the service should work even during partial outages), it supports fast single-partition reads (your resume position is always in one partition), and it is eventually consistent in a way that is acceptable — if there is a 1-2 second discrepancy between where you paused and where it resumes, nobody notices. As you watch on your laptop, the client sends progress updates to the backend every 30-60 seconds: "Profile 12345, title tt0120338, position 3790 seconds." The Cassandra write updates (profile_id, title_id) → position_sec. When you open the app on your TV, it reads the resume position with a Cassandra GET. Since writes are acknowledged before the TV read, and since Cassandra replicates synchronously (LOCAL_QUORUM writes), the position is always current within the last update interval (max 60 seconds stale). You might miss up to 60 seconds of progress — acceptable for resume functionality.

**Junior:** Netflix has 700 microservices. How do they prevent one service failure from cascading and taking down the whole platform?

**Senior:** Three main mechanisms. First, circuit breakers (Hystrix): every service-to-service call is wrapped in a circuit breaker. When a downstream service starts failing more than a threshold — say 50% of requests fail in 10 seconds — the circuit trips OPEN. All subsequent calls to that service return immediately with a fallback value (cached result, default value, empty list) WITHOUT actually calling the broken service. This prevents the caller from accumulating blocked threads and timing out itself. Second, bulkheads: service dependencies are isolated into separate thread pools. If the Recommendation Service has 100 threads and all 100 are waiting on a slow dependency, it cannot use those threads for requests from other dependencies. Bulkheads give each external dependency its own thread pool — if one is exhausted, the others still work. Third, graceful degradation: every service is designed with "degraded" modes. If Recommendations fails, the home page shows popular titles instead of personalized ones. Users get a slightly worse experience, not an error page.

**Junior:** How does Netflix prevent unauthorized sharing of passwords or stream across more devices than allowed?

**Senior:** This is an active and ongoing challenge. The technical mechanism for concurrent stream enforcement: a Redis counter tracks active streams per account_id. When you start a stream, the backend does INCR on the counter and checks if it exceeds the plan limit. If it does, the new stream is rejected. When you stop watching, the counter decrements. A heartbeat mechanism keeps the counter accurate: every 30 seconds, the client sends a heartbeat. If heartbeats stop (you closed the app), the stream entry in Cassandra expires via TTL (5 minutes), freeing the slot. The password sharing problem is harder. Netflix's solution (announced 2023): the "household" concept. Your authorized devices are those connecting from your primary home IP range. Using Netflix at a hotel or friend's house is allowed temporarily (there are provisions for travel). But a roommate in another city using your account consistently triggers detection: different city, different IP, different device fingerprint, unusual patterns — machine learning flags this. Netflix now charges for "extra member" households. The technical implementation uses IP geolocation, device registration history, and ML to determine "is this a travel scenario or an unauthorized sharing scenario?"

**Junior:** How does Netflix A/B test at scale? Are some users watching lower quality for an experiment?

**Senior:** Netflix runs 250+ A/B experiments simultaneously (this is from their engineering blog). The experimentation platform is called Netflix XP. Every subscriber is assigned to various experiment buckets — you might be in 30 different experiments right now without knowing it. The assignment is deterministic based on your account_id and the experiment ID: hash(account_id, experiment_id) % 100 determines your bucket (0-49 = control, 50-99 = treatment). This means your bucket is consistent across devices and sessions — you are always in the same bucket for the same experiment. What do they test? Literally everything: thumbnail images (does this thumbnail make more people click the title?), recommendation algorithm variants (does this ranking produce better viewing outcomes?), UI layouts, video quality default settings, start-up time optimizations. For quality experiments: yes, some users might have a slightly different ABR algorithm. But Netflix is not going to make users watch 240p for science — experiments are constrained to sensible ranges. The metrics tracked include viewing hours (primary), start time, buffering ratio, thumbs up rate, and subscriber retention.

**Junior:** What makes Netflix's recommendation system better than a simple "people who watched X also watched Y"?

**Senior:** Simple collaborative filtering ("users who watched X also watched Y") was the state of the art in 2006 when Netflix launched the Netflix Prize. Today's system is dramatically more sophisticated. First, WHAT you watch matters but HOW you watch it matters more. Did you watch the whole movie or abandon it at 40 minutes? Did you pause frequently or watch straight through? Did you watch at midnight (different mood than 2 PM)? Second, RECENCY of signals: what you watched last week matters more than what you watched 3 years ago. Third, CONTEXT: if you have been watching thrillers for the past 2 hours, the recommendation for the next thing should lean into that mood, not suggest a kids comedy. Fourth, MULTI-ARMED BANDIT exploration: Netflix does not just exploit what it knows you like — it occasionally shows you something outside your normal patterns to learn new preferences (exploration). If you always watch dramas but a comedy recommendation gets a high engagement rate, the model updates your preference. Fifth, ARTWORK PERSONALIZATION: showing you the right thumbnail is itself a prediction problem. An action fan and a romance fan both like "Stranger Things" — the action fan should see a thriller-looking thumbnail, the romance fan should see a friendship/relationship thumbnail. This increases click-through rate significantly, leading to more viewing.

**Junior:** How does Netflix measure whether a new feature is working? What is their primary success metric?

**Senior:** This is deceptively nuanced. The naive metric would be engagement: more hours watched = better. But Netflix explicitly rejects this. Their stated primary metric is "member satisfaction" — which they measure through subscriber retention (are subscribers staying subscribed month over month?). A feature that increases watching by 10% but leads to subscriber burnout (people feel they watch too much and cancel) is a BAD feature by this metric. Shorter-term proxies: viewing hours (positive signal), thumbs up rate (positive), abandoned playbacks (negative), time between opening the app and starting to watch (lower is better — less friction), retry rate after errors (lower is better). For A/B tests: Netflix holds experiments for weeks or months, not hours, to measure steady-state behavior. A recommendation algorithm change might look great in day 1 (users click on novelty) but worse in week 4 (the novelty wears off). They also use "holdout groups" — a small percentage of users who never get any new features — to measure the overall cumulative effect of all product improvements on retention over time. The north star is: does this make subscribers want to keep paying for Netflix?

**Junior:** How does Netflix handle an outage in one AWS region? Do some users see errors while others are fine?

**Senior:** Netflix runs active-active across three AWS regions (us-east-1, us-west-2, eu-west-1). Traffic is distributed across all three via Route53 latency-based routing — users connect to the lowest-latency region. If us-east-1 has an outage: Route53 health checks detect the failure within 30 seconds. DNS begins routing us-east-1 traffic to us-west-2 and eu-west-1. Those regions take increased load. Cassandra already has a full replica of all data in us-west-2 and eu-west-1 (NetworkTopologyStrategy with RF=3 per region). MySQL: us-west-2 has a read replica that gets promoted to primary automatically using a tool like AWS Aurora global databases. Redis: not replicated cross-region, but session data is recreated on re-login (short inconvenience). The VIDEO itself comes from Open Connect (ISP-hosted), which has no dependency on AWS region. Open Connect appliances continue serving video uninterrupted during an AWS region outage — users' in-progress streams DO NOT STOP. The only impact is that starting NEW streams or browsing the catalog might have errors for the 30-60 seconds it takes for failover to complete. Netflix validates this with Chaos Kong: they literally terminate an entire AWS region in production during business hours, confirm failover works as expected, then restore. This is how they know their 99.99% availability claim is real, not theoretical.

**Junior:** Last question — what would you say is the single hardest technical challenge Netflix faces today?

**Senior:** Honestly, it is the recommendation problem — not the infrastructure. The infrastructure challenges (CDN, transcoding, ABR) are hard but they are fundamentally engineering problems with known solutions. The recommendation problem is a deep research problem: how do you help 238 million people discover content they will love that they would not have found on their own? The traps are subtle. Optimizing for immediate clicks leads to clickbait thumbnails and misleading recommendations. Optimizing for watch time can lead to addictive but low-quality content (doom-scrolling equivalent for TV). Optimizing for variety can surface irrelevant content. The best recommendation is one that connects a person with a piece of content that genuinely enriches their life — and measuring "enrichment" is an unsolved problem. Netflix also has what I call the "long tail problem": there are 15,000+ titles in the catalog, but 80% of viewing goes to the top 500. The other 14,500+ titles have spent enormous production budgets to create content that few people discover. Good recommendations should surface long-tail content that is genuinely great but unknown. This is the intersection of machine learning, psychology, and content editorial judgment — and nobody has fully solved it.

---

## 12. TOP 10 INTERVIEW QUESTIONS with Detailed Answers

### Q1: Design Netflix's video streaming system

**Answer:**
The core challenge is serving high-quality video to 30M concurrent streams across 190 countries efficiently.

**Key components:**

1. Video storage: Encoded video segments stored in S3. Each title has ~18 video variants (6 resolutions × 3 codecs: AVC, HEVC, AV1) plus 20+ audio tracks and 30+ subtitle tracks.

2. Open Connect CDN: Netflix's custom CDN with servers deployed inside 1,000+ ISPs globally. Video traffic stays within the ISP's network — zero public internet transit cost. 95%+ of traffic served from Open Connect.

3. Adaptive Bitrate (ABR): Client downloads 4-second video segments. Before each segment, measures bandwidth and buffer level. Selects quality (240p through 4K) to maximize quality while maintaining a healthy buffer (target: 30 seconds ahead).

4. Playback start sequence:
   - User clicks play
   - Backend validates subscription, checks content rights for user's country
   - Returns manifest URL + DRM license URL + list of OCA endpoints
   - Client connects to nearest OCA (measured by latency probe)
   - Client requests DRM license (Widevine/FairPlay/PlayReady)
   - Client begins streaming from OCA at appropriate quality

5. Segment structure: Each segment is 4 seconds, starts with an IDR frame (independently decodable). This enables seamless quality switches at segment boundaries.

**Tradeoffs:** Pre-encoding all variants wastes storage but enables low-latency quality switches. Open Connect has high CapEx but massive OpEx savings at scale.

---

### Q2: How does Netflix's transcoding pipeline work?

**Answer:**
Transcoding converts a master video file (often ProRes 4K, 2-4 TB) into many playable variants.

**Pipeline stages:**

1. Ingest: Master file uploaded to S3. Validation checks file integrity and completeness.

2. Scene-level analysis: For per-title encoding, analyze each shot's visual complexity. Complex action scenes need more bits; static talking-head shots need fewer.

3. Parallel transcoding: Workers spawn in parallel, one per output variant. A 2-hour movie might require 200+ parallel workers (18 video tracks × multiple audio tracks). Workers run on EC2 spot instances (cheap, but can be interrupted — retryable jobs).

4. Encoding specifics:
   - H.264/AVC: widest device compatibility
   - H.265/HEVC: 40% better efficiency than AVC, fewer compatible devices
   - AV1: best efficiency (further 20% improvement over HEVC), open-source, no royalties

5. HLS/DASH segmentation: Each encoded video split into 4-second .ts or .fmp4 segments. Manifest files (.m3u8 or .mpd) generated listing all segments and their URLs.

6. Quality validation: VMAF score computed for each output variant. VMAF is a perceptual video quality metric that correlates better with human perception than PSNR or SSIM.

7. Content delivery: Approved content segments pushed to Open Connect nightly.

**Netflix innovation:** Per-title encoding. A film like "Marriage Story" (slow, dialogue-heavy) needs different bit rates than "Avengers" (fast, complex visuals). Netflix encodes each title with optimized bitrate ladders, saving ~20% bandwidth at equivalent quality.

---

### Q3: Design Netflix's recommendation system

**Answer:**
Netflix's recommendations drive ~80% of content watched. The system must handle 238M subscribers with diverse tastes across 190 countries and 15,000+ titles.

**Architecture (offline + online):**

Offline (batch, runs daily/weekly):
- Matrix factorization: decomposes user-item interaction matrix into latent factors. Users and titles are embedded in the same latent space; dot product of user vector and title vector = predicted affinity.
- Deep learning: neural networks that take user history, content metadata, and contextual signals as input, output a predicted rating/watch probability.
- Training data: petabytes of historical interaction events (play, pause, seek, complete, rate, browse) stored in S3/Hive.
- Spark jobs run on AWS EMR: typically 1,000-10,000 Spark worker instances for large training jobs.

Online (real-time):
- Cassandra stores pre-computed recommendations per profile: `recommendations(profile_id, row_id, rank, title_id, score)` refreshed daily.
- At request time: fetch pre-computed list, re-rank using online signals (recent 30 minutes of viewing, current time of day, current device).
- Contextual bandits: balance exploitation (show what you know they like) with exploration (occasionally show something new to learn their preferences).

**What signals matter most:**
- Completion rate (finished vs. abandoned) — strongest signal
- What you watched (content graph)
- Time of day (morning commute vs. late night changes preferences)
- Recent viewing (last 3 episodes of a thriller → continue thriller mood)
- Negative signals: content explicitly skipped on the home page

**Artwork personalization:** The THUMBNAIL shown for a title is personalized. Same title, different thumbnails for different user segments. Increases click-through rate significantly.

---

### Q4: Explain Netflix's Open Connect CDN architecture

**Answer:**
Open Connect is Netflix's proprietary CDN — a network of servers deployed inside ISPs globally.

**Why Netflix built their own CDN:**
- Commercial CDN cost at Netflix scale (15% global internet traffic) would be billions/year
- Open Connect cost model: Netflix provides free hardware to ISPs; ISPs provide rack space and power; video traffic stays within ISP network (zero transit cost for either party)
- Better performance: OCA is physically closer to subscribers than any commercial CDN PoP
- Full control: Netflix can optimize specifically for video serving (unlike general-purpose CDNs)

**How it works:**
1. Netflix deploys OCA hardware at 1,000+ ISPs. Large OCAs: 100+ TB NVMe SSD, 100 Gbps NIC.
2. Nightly off-peak filling: Netflix backend identifies the next day's popular titles by region. During low-traffic hours (2-6 AM local), OCA servers pull those titles' segments from Netflix's S3 origin and cache them locally.
3. At play time: the client's device probes multiple OCA servers to measure latency and bandwidth. Connects to the best-performing OCA. 95%+ of traffic served from local OCA (zero public internet hop).
4. Cache miss: if OCA lacks a segment (long-tail content), it fetches from a parent OCA cluster or S3, caches locally for future requests.

**Scale:** 6,000+ OCA servers, 1,000+ ISPs, 190 countries. Estimated total capacity: 500+ Tbps globally.

**Design insight:** OCA serves only content bytes. All API traffic (manifests, auth, recommendations) goes to Netflix's AWS-hosted backend. This clean separation means OCA can be very simple (Linux + nginx + SSD) while the backend handles all business logic.

---

### Q5: How does Netflix enforce concurrent stream limits?

**Answer:**
Plans allow 1, 2, or 4 concurrent streams per account. Enforcing this requires real-time tracking across all devices.

**Implementation:**

1. Stream registration in Cassandra:
```
active_streams(account_id, session_id, device_id, title_id, last_heartbeat)
TTL: 300 seconds (5 minutes), refreshed by heartbeat
```

2. At stream start:
   - Count active sessions for account_id where last_heartbeat > NOW() - 5 minutes
   - If count >= plan_limit: reject with "Too many streams" error, list active sessions for user to manage
   - If count < plan_limit: insert new session record, begin streaming

3. Heartbeat: client sends heartbeat every 30 seconds while streaming. Each heartbeat updates the `last_heartbeat` timestamp, effectively resetting the 5-minute TTL.

4. Stream end: explicit end event deletes the session immediately. If client crashes or network drops, the TTL ensures cleanup within 5 minutes (user must wait up to 5 minutes to start a new stream after an unclean disconnect).

5. Why Cassandra: strong availability (can tolerate node failures), fast single-partition reads/writes (account_id is the partition key), and TTL support.

**Tradeoffs:** 5-minute cleanup window is a design choice — shorter TTL means more heartbeat overhead; longer TTL means users wait longer after crashes. 5 minutes is Netflix's judgment on the acceptable balance.

---

### Q6: Design Netflix's resume position feature (cross-device continue watching)

**Answer:**
When a user switches from laptop to TV, they should continue exactly where they left off.

**Data model (Cassandra):**
```cql
CREATE TABLE resume_positions (
    profile_id   BIGINT,
    title_id     BIGINT,
    episode_id   BIGINT,
    position_sec INT,       -- seconds into the episode
    updated_at   TIMESTAMP,
    PRIMARY KEY (profile_id, title_id)
);
```

**Write path:** As user watches, client reports progress every 30-60 seconds:
- `PUT /v1/profiles/{id}/resume/{title_id}` with `{"position_sec": 3742, "episode_id": "s02e05"}`
- Backend writes to Cassandra (single-partition write, very fast)
- Quorum write (LOCAL_QUORUM) ensures data in multiple replicas before acknowledging

**Read path:** When user opens Netflix on a new device:
- `GET /v1/profiles/{id}/resume/{title_id}` 
- Cassandra LOCAL_QUORUM read — data guaranteed consistent across replicas
- Returns position_sec, episode_id
- Client shows "Continue Watching from 1:02:22" and seeks to position on play

**Consistency guarantee:** LOCAL_QUORUM writes before acknowledging to the client. LOCAL_QUORUM reads. This means the TV reads will see the laptop's last write within network propagation time (typically milliseconds). Max position discrepancy: 30-60 seconds (the update interval). Acceptable.

**Continue Watching row on home page:** Pre-computed from viewing_history. Sorted by updated_at DESC. Excludes titles with completion_rate > 90% (you finished it). Refreshed every 5 minutes from Cassandra.

---

### Q7: How does Netflix use Kafka and what happens at 700M events/day?

**Answer:**
Netflix uses Kafka as the backbone for all event streaming. Every user action, every service state change, every business event flows through Kafka.

**Topics:**
- `user.events`: play, pause, seek, quality change, buffer events
- `ab.test.events`: A/B test impressions and conversions
- `recommendation.events`: what recommendations were shown and clicked
- `content.events`: title added/removed from catalog, rights changes
- `error.events`: client errors, server errors, transcoding failures

**Scale math:**
- 700M events/day = 8,102 events/second average
- Peak (evening): ~100,000 events/second
- Kafka cluster: ~200 brokers, partitioned by event type and user_id range
- Retention: 7 days (allows consumers to replay if they fall behind)

**Consumers:**
- Flink (real-time): dashboards, anomaly detection, A/B test real-time metrics
- Spark (batch): training data pipelines, daily recommendation updates
- Elasticsearch: error log indexing for debugging
- Data lake: raw events persisted to S3 in Parquet format for historical analysis

**Why Kafka over a message queue:**
- Log-based: consumers can replay events from any point (message queues delete on consume)
- Multiple consumers: same event can be consumed by Flink, Spark, and Elasticsearch independently (consumer groups)
- High throughput: 100K events/second easily handled with 200 brokers
- Ordered within partition: events for a given user are ordered (user_id as partition key)

**Operational challenges:**
- Consumer lag monitoring: if Flink falls behind, real-time dashboards show stale data. Alert if lag > 30 seconds.
- Schema evolution: events change format over time. Netflix uses Avro with Schema Registry — backwards-compatible schema changes are rolled out without consumer downtime.

---

### Q8: Explain Netflix's approach to availability with circuit breakers and chaos engineering

**Answer:**
Netflix targets 99.99% availability (< 52 minutes downtime/year) for a system with 700+ microservices. Two key tools: circuit breakers and chaos engineering.

**Circuit Breakers (Hystrix):**
State machine for each service-to-service dependency:

- CLOSED (healthy): requests pass through, failure rate monitored
- OPEN (broken): all requests fail fast with fallback, no calls to broken service
- HALF-OPEN (testing): after timeout, one test request allowed; success → CLOSED, failure → OPEN

Fallback strategies (ranked by quality):
1. In-memory cache (return stale but fresh-ish data)
2. Static cache (stored in disk/Redis when service was last healthy)
3. Default response (empty list, generic recommendations)
4. Error response (last resort, user sees error message)

Configuration per call: `hystrix.command.{commandKey}.execution.isolation.thread.timeoutInMilliseconds=200`

**Chaos Engineering:**
- Chaos Monkey: randomly kills EC2 instances during business hours → forces services to handle instance death
- Chaos Kong: kills entire AWS region → forces cross-region failover validation
- Latency Monkey: injects 1-2 second latency between services → finds services that don't have proper timeouts
- Failure Injection Testing (FIT): targeted failure injection — simulate specific dependency failures for specific users to measure the user-visible impact

**The culture aspect:** Chaos Engineering only works if there is a blameless post-mortem culture. Engineers must not fear admitting that their service failed during a chaos experiment. At Netflix, a service failing a chaos test is celebrated (we found a latent bug!) not punished.

---

### Q9: How does Netflix do A/B testing at 238M subscribers?

**Answer:**
Netflix runs 250+ simultaneous A/B experiments across the product.

**Assignment:**
- Every subscriber is assigned to experiment buckets deterministically: `assignment = hash(account_id, experiment_id) % 100`
- 0-49: control group, 50-99: treatment group (for a 50/50 split)
- Deterministic means same user always gets same experience across sessions/devices
- Hash prevents cross-experiment correlations (different experiment IDs produce independent assignments)

**What gets tested:**
- Thumbnails: which image makes more users click? Test on small subset before global rollout
- Recommendation algorithms: does this ranking produce more viewing hours / better retention?
- UI layouts: does moving the search bar increase search usage?
- ABR algorithms: does this new algorithm reduce buffering?
- Onboarding flows: which registration flow produces more completions?

**Measurement:**
- Primary metric: subscriber retention (measured over 4-8 week experiment windows — long enough for novelty effects to dissipate)
- Secondary metrics: viewing hours, thumbs up rate, content discovery rate, time-to-play
- Statistical significance: p < 0.05 required, power analysis done pre-experiment to determine sample size needed

**Infrastructure:**
- Every user action (impression, click, play, rate) tagged with experiment bucket
- Events flow through Kafka → data lake (S3 + Spark) for batch metric computation
- Flink for real-time metric monitoring (catch harmful experiments quickly)
- Experiment platform (XP) handles assignment, tracking, and significance testing

**Guardrail metrics:** Even if primary metric improves, experiments are stopped if guardrail metrics degrade (e.g., error rate spikes, playback failures increase). This catches cases where a change improves engagement by worsening reliability.

---

### Q10: How would you design Netflix for 1000x scale (238B subscribers)?

**Answer:**
This is a thought experiment — 238 billion is more humans than exist. But it is useful for exploring what scales and what breaks.

**What already scales:**
- Open Connect CDN: add more OCA servers. Linear hardware cost, but the model works.
- Kafka: add more brokers and partitions. Proven to linear-scale.
- Cassandra: add more nodes. True linear scale.
- Stateless API services: add more EC2 instances.
- Object Storage (S3): effectively unlimited at AWS scale.

**What breaks:**

1. Content catalog: 15,000 titles is manageable. At 1000x users with 1000x content (15M titles — impossible in reality, but hypothetically), ElasticSearch search index becomes enormous. Solution: per-region shard the catalog.

2. Recommendation model training: training a collaborative filtering model on 238B users requires petabytes of interaction data. Training time would be days/weeks. Solution: hierarchical models — train global model, fine-tune per-region or per-user-segment models. Federated learning to train on-device.

3. MySQL for accounts: 238B account rows. Standard MySQL sharding with 1,000 shards (238M rows per shard). Each shard is a manageable single-digit terabytes.

4. DRM license servers: 1000x license requests. Horizontal scaling works, but DRM requires hardware security modules (HSMs). HSM capacity would need to scale proportionally.

5. Open Connect filling: proactively filling 6,000 OCAs with new content requires network capacity proportional to content volume. At 1000x, filling time might require 7 days of off-peak hours. Solution: lazy filling (cache-on-miss), prioritize top content only.

6. The unsolvable: human content creation. 1000x users cannot be served by 1000x content (humans cannot create that fast, and most content would be unwatchable noise). The recommendation problem becomes: how do you find the good content in a catalog of 15M titles? This is a harder ML problem than today's.

**Insight:** Netflix's infrastructure scales with money and hardware. The hard limits are human: creating quality content faster and helping humans discover it effectively.

---

*End of Netflix System Design Case Study*

**Summary of Key Architectural Decisions:**
1. Open Connect CDN is the most important architectural decision — it is what makes the economics work at Netflix's scale
2. Per-title AV1 encoding reduces bandwidth 20% vs HEVC, saving hundreds of millions annually
3. ABR (Adaptive Bitrate) ensures smooth playback on all network conditions — the BOLA algorithm balances quality vs. buffer safety
4. Cassandra for time-series data (viewing history, resume positions) with native TTL and linear scaling
5. Chaos Engineering validates fault tolerance in production — "hope is not a strategy"
6. Circuit breakers (Hystrix) prevent cascading failures across 700+ microservices
7. Multi-region active-active on AWS ensures 99.99% availability across regional outages
8. Recommendations drive 80% of content watched — personalization is the core product moat
9. Lambda architecture (Spark batch + Flink real-time) handles 700M events/day with correctness
10. Spinnaker for automated canary deployments lets 700 teams deploy independently without coordination
