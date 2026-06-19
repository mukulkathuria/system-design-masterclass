# System Design Case Study: Design YouTube

## Table of Contents
1. Introduction & Scale Numbers
2. Requirements Gathering
3. Back-of-Envelope Estimation
4. High-Level Design
5. Deep Dive: Core Components
6. Data Model
7. API Design
8. Scale Deep Dive
9. Real-World Architecture (How YouTube Actually Does It)
10. Trade-offs
11. Agent Discussion (Junior vs Senior Engineer)
12. Top 10 Interview Questions & Answers

---

## 1. Introduction & Scale Numbers

YouTube is the world's largest video-sharing platform, owned by Google. Designing YouTube means solving some of the hardest problems in distributed systems: storing and serving petabytes of video, transcoding uploaded content into dozens of formats, and delivering it globally with sub-second start times.

### Current Scale (as of 2024)
- **2 billion+ logged-in users per month** (3+ billion total monthly visitors)
- **500 hours of video uploaded every minute**
- **1 billion hours of video watched every day**
- **30 million+ daily active users**
- **Average session duration**: 40+ minutes
- **Supported resolutions**: 144p, 240p, 360p, 480p, 720p, 1080p, 1440p, 4K, 8K, HDR, 360-degree
- **Number of videos**: 800 million+ (estimated)
- **Daily views**: 5 billion+ video views/day
- **Transcoding**: Each uploaded video → 8-15 output formats/resolutions
- **CDN**: Google's own CDN (Google Global Cache) + edge servers in ISPs worldwide
- **Data transfer**: YouTube accounts for ~15% of global internet traffic

### Why This Is Uniquely Hard
1. **Write once, read many billions of times**: A viral video can go from 0 to 100M views in hours
2. **Transcoding is CPU-intensive**: 1 minute of 4K video takes ~10 minutes to transcode
3. **Adaptive bitrate streaming**: Must serve the right quality for each viewer's bandwidth
4. **The 301 problem**: View counts are an approximation — true exact counting at scale is impossible
5. **Cold vs. hot storage**: 99% of views go to 1% of videos — most videos are never watched again
6. **Global CDN**: A video must load in < 2 seconds everywhere on Earth

---

## 2. Requirements Gathering

### Functional Requirements

#### Viewer Side
- Users can search for videos by keyword, channel, topic
- Users can watch videos in multiple resolutions, auto-adapted to their bandwidth
- Users can pause, seek, fast-forward, and rewind videos
- Users can like, dislike, comment, and share videos
- Users receive personalized video recommendations on homepage
- Users can subscribe to channels and get notifications of new uploads
- Users can watch on any device (mobile, desktop, smart TV, console)
- Users can view approximate real-time view counts

#### Creator Side
- Creators can upload videos (up to 15 GB, up to 12 hours for verified accounts)
- Creators can add title, description, tags, thumbnail, category
- Creators can set video visibility: public, unlisted, private, members-only
- Creators can see analytics: views, watch time, revenue, demographics
- Creators monetize via ads (YouTube Partner Program), memberships, Super Chat
- Creators receive processing status notifications after upload

#### Platform Side
- Store and process all uploaded videos (transcoding pipeline)
- Generate thumbnails automatically, allow custom thumbnail uploads
- Content moderation: detect policy violations, copyright violations (Content ID)
- Ad insertion and tracking for monetized videos
- Real-time trending detection

### Non-Functional Requirements
- **Video playback latency**: < 2 seconds to first frame
- **Seek latency**: < 500ms to resume from any seek position
- **Upload reliability**: Resumable uploads, no data loss on network interruption
- **Availability**: 99.99% uptime for video serving
- **Durability**: 99.999999999% (11 nines) durability for stored videos
- **Scalability**: Handle 10x traffic spikes (viral video, live event)
- **Eventual consistency acceptable**: Comment counts, like counts can lag by seconds
- **Global reach**: < 200ms time to first byte from any location

### Out of Scope
- YouTube Live streaming (separate real-time streaming pipeline)
- YouTube Music (separate product)
- YouTube Kids content moderation details
- Detailed ad targeting algorithm

---

## 3. Back-of-Envelope Estimation

### Upload Volume
```
Videos uploaded per minute:          500 hours of content
Upload volume per day:               500 * 60 * 24 = 720,000 hours/day
                                   = 43,200,000 minutes/day

Average video length:                7 minutes
Number of videos uploaded per day:   43,200,000 / 7 ≈ 6,170,000 videos/day
                                   ≈ 71 video uploads/second

Raw video size (720p, 7 min):        ~700 MB (before compression)
Daily upload ingress:                71 * 700 MB = ~50 GB/second (raw)

After transcoding (8 versions):      Each transcoded version averages 200 MB
Storage per video (all versions):    ~1.6 GB
Daily new storage:                   6,170,000 * 1.6 GB = ~9.9 PB/day

Annual storage growth:               9.9 PB/day * 365 ≈ 3,600 PB/year ≈ 3.6 EB/year
```

### Viewing Volume
```
Video views per day:                 5,000,000,000
Views per second:                    5B / 86,400 = ~57,870 views/sec
Peak views/sec (3x average):         ~174,000 views/sec

Average video bitrate (360p):        0.5 Mbps
Average video bitrate (720p):        2.5 Mbps  ← most common
Average video bitrate (1080p):       8 Mbps

Assume 60% watch at 720p, 30% at 1080p, 10% other:
Avg bitrate = 0.6*2.5 + 0.3*8 + 0.1*1 = 1.5 + 2.4 + 0.1 = 4.0 Mbps per viewer

Peak concurrent viewers:             ~15,000,000 (estimated)
Peak bandwidth:                      15M * 4 Mbps = 60 Tbps (!)

Note: This is why YouTube needs one of the world's largest CDNs.
Google's edge network can deliver 100+ Tbps globally.
```

### Storage Breakdown
```
Video storage (all resolutions, compressed):  3.6 EB/year (new uploads only)
Total video library:                          ~1 EB (estimated cumulative)
Metadata (titles, descriptions, tags):        ~10 TB
User data (accounts, subscriptions, history): ~100 TB
Comment data:                                 ~50 TB
Thumbnail images:                             ~5 PB
Analytics data:                               ~100 PB
```

### QPS for Key Operations
```
Search queries:                      ~50,000 QPS (global)
Recommendation generation:           ~30,000 QPS (homepage loads)
Comment reads:                       ~100,000 QPS
Comment writes:                      ~5,000 QPS
Like/dislike writes:                 ~10,000 QPS
Video metadata reads:                ~200,000 QPS (includes related video panels)
```

---

## 4. High-Level Design

### System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        YOUTUBE SYSTEM ARCHITECTURE                          │
└─────────────────────────────────────────────────────────────────────────────┘

  ┌──────────────────┐          ┌──────────────────┐
  │   Creator        │          │   Viewer          │
  │   (Browser/App)  │          │   (Browser/App)   │
  └────────┬─────────┘          └────────┬──────────┘
           │                             │
  Upload   │ HTTPS                       │ HTTPS / HLS / DASH
           ▼                             ▼
  ┌───────────────────────────────────────────────────────────────┐
  │               API Gateway / Global Load Balancer              │
  │     (Anycast routing, SSL termination, WAF, rate limiting)    │
  └──────────────┬────────────────────────────────────────────────┘
                 │
     ┌───────────┼────────────┬──────────────┬────────────────┐
     │           │            │              │                │
     ▼           ▼            ▼              ▼                ▼
┌─────────┐ ┌─────────┐ ┌─────────┐ ┌───────────┐ ┌──────────────┐
│  Upload │ │  Video  │ │  User   │ │  Search   │ │Recommendation│
│ Service │ │Metadata │ │ Service │ │  Service  │ │   Service    │
│         │ │ Service │ │         │ │           │ │              │
│Chunked  │ │         │ │Auth,    │ │ElasticSrch│ │ ML-based     │
│upload   │ │Bigtable │ │Profile, │ │+ YouTube  │ │ ranking      │
│handling │ │+Spanner │ │Subscript│ │ Search    │ │              │
└────┬────┘ └────┬────┘ └─────────┘ └───────────┘ └──────────────┘
     │           │
     ▼           │
┌─────────────┐  │
│  Transcoding│  │
│  Pipeline   │  │
│             │  │
│  Raw Video  │  │
│     ↓       │  │
│  Validate   │  │
│     ↓       │  │
│  N parallel │  │
│  workers    │  │
│  (per res.) │  │
│     ↓       │  │
│  Segments   │  │
│  (HLS/DASH) │  │
└──────┬──────┘  │
       │         │
       ▼         ▼
  ┌───────────────────────────────────────────┐
  │            Object Storage (Colossus/GFS)   │
  │                                           │
  │  /raw/<video_id>/original.mp4             │
  │  /processed/<video_id>/720p/seg_001.ts    │
  │  /processed/<video_id>/1080p/seg_001.ts   │
  │  /processed/<video_id>/manifest.m3u8      │
  │  /thumbnails/<video_id>/thumb_0.jpg       │
  └──────────────────┬────────────────────────┘
                     │
                     ▼
  ┌───────────────────────────────────────────────────────────────┐
  │                    Global CDN (Google Global Cache)           │
  │                                                               │
  │  PoPs (Points of Presence) at 200+ locations worldwide       │
  │  Edge servers collocated inside major ISPs                    │
  │  Video segments cached at edge for popular content            │
  │                                                               │
  │  [NYC PoP]  [London PoP]  [Tokyo PoP]  [São Paulo PoP]  ... │
  └───────────────────────────────────────────────────────────────┘
                     │
                     ▼
              ┌─────────────┐
              │ Viewer App  │
              │(Video Player│
              │ABR Engine)  │
              └─────────────┘

  ┌──────────────────────────────────────────────────────────────────┐
  │                    Async / Event-Driven Layer                    │
  │                                                                  │
  │  ┌─────────────┐   ┌────────────────┐   ┌──────────────────┐   │
  │  │   Pub/Sub   │   │ View Counter   │   │  Notification    │   │
  │  │  (Kafka)    │   │ (Approx.)      │   │  Service         │   │
  │  │             │   │                │   │  (Subscriptions) │   │
  │  │ upload done │   │ Redis HLL      │   │                  │   │
  │  │ view events │   │ + periodic     │   │ Push / Email     │   │
  │  │ like events │   │ flush to DB    │   │ when creator     │   │
  │  └─────────────┘   └────────────────┘   │ uploads          │   │
  │                                          └──────────────────┘   │
  └──────────────────────────────────────────────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────┐
  │                    Analytics & Data Pipeline                     │
  │                                                                  │
  │  Events → Pub/Sub → Dataflow (Apache Beam) → BigQuery           │
  │                         ↓                                        │
  │                   Bigtable (hot path)                            │
  │                   (real-time creator studio)                     │
  └──────────────────────────────────────────────────────────────────┘
```

---

## 5. Deep Dive: Core Components

### 5.1 Video Upload Pipeline

The upload pipeline must handle:
- Large files (up to 15 GB)
- Unreliable network connections (mobile uploads)
- Multiple concurrent uploads from millions of creators

#### Chunked / Resumable Upload Protocol

YouTube uses the **resumable upload** pattern (also part of the Google APIs standard):

```
Step 1: Initialize upload session
POST /upload/v1/videos?uploadType=resumable
Response: { "upload_url": "https://upload.youtube.com/upload/v1/videos?uploadId=AEnB2Uq..." }

Step 2: Upload chunks (5 MB each by default)
PUT <upload_url>
Content-Range: bytes 0-5242879/1073741824
Body: [chunk 1 data - 5 MB]
Response: 308 Resume Incomplete (more chunks needed)

PUT <upload_url>
Content-Range: bytes 5242880-10485759/1073741824
Body: [chunk 2 data]

... repeat until all bytes uploaded ...

Final chunk:
Response: 200 OK + { "videoId": "dQw4w9WgXcQ" }

On network failure, resume:
PUT <upload_url>
Content-Range: */*
Response: { "range": "bytes=0-5242879" }  ← tells client where to resume from
```

#### Upload Architecture
```
Creator App
    │ (chunked PUT, 5 MB/chunk)
    ▼
Upload Service (stateless, any pod)
    │
    ├── Write chunk to GCS (Google Cloud Storage) bucket: gs://raw-uploads/<upload_id>/chunk_<n>
    ├── Track upload progress in Redis: upload:<upload_id> → { chunks_received, total_size }
    │
    └── On last chunk received:
         ├── Assemble chunks into complete file (or use GCS compose API)
         ├── Validate file: check codec, container format, duration, file integrity
         ├── Publish "upload.complete" event to Pub/Sub
         └── Return videoId to creator
```

**Why chunks?**
- A 1 GB file upload that fails at 99% must resume from 99%, not start over
- Chunks allow parallel upload from multiple connections (browser can open 6 concurrent connections)
- Server can validate each chunk before accepting the next (early termination on malformed content)

### 5.2 Video Processing / Transcoding Pipeline

This is the most computationally expensive part of YouTube.

#### What Transcoding Does
For every uploaded video, YouTube creates:
```
Input: original.mp4 (H.264, 1080p, 30fps, stereo audio)

Output:
  - 2160p (4K)    H.264 / VP9 / AV1  → 15-30 Mbps
  - 1440p (2K)    H.264 / VP9        → 8-16 Mbps
  - 1080p (FHD)   H.264 / VP9        → 4-8 Mbps   ← Most common viewing resolution
  - 720p (HD)     H.264 / VP9        → 2.5-5 Mbps
  - 480p (SD)     H.264              → 1-2 Mbps
  - 360p          H.264              → 0.4-1 Mbps
  - 240p          H.264              → 0.2-0.5 Mbps
  - 144p          H.264              → 0.1-0.2 Mbps

  Audio only:     AAC 128kbps, AAC 48kbps (for background play)

  Thumbnails:     Extracted at T=0, T=25%, T=50%, T=75%, T=100%
                  Stored as 1280x720 JPEG

  Storyboard:     Grid of 100 thumbnails at regular intervals
                  Used for hover preview scrubbing
```

**Codec Evolution:**
- H.264 (AVC): Widest device support, older codec
- VP9: Google's codec, ~30% better compression than H.264 at same quality
- AV1: Newest, royalty-free, ~50% better than H.264, but encode is 50x slower
- YouTube encodes AV1 for popular videos (worth the cost), VP9 for most, H.264 as fallback

#### Transcoding Architecture
```
Pub/Sub: "upload.complete" event
           │
           ▼
    Transcoding Coordinator
           │
           ├── Split video into segments (GoP = Group of Pictures, ~2-10 seconds each)
           │   Typical segmentation: every 2 seconds = 30 segments for a 1-min video
           │
           ├── For EACH output resolution × EACH segment → dispatch to worker pool
           │   = 8 resolutions × 30 segments = 240 parallel tasks for a 1-min video
           │
    Worker Pool (1000s of preemptible VMs / Borg jobs)
           │
           ├── Worker receives: { input_segment_gcs_path, output_resolution, codec }
           ├── Runs FFmpeg: ffmpeg -i input.mp4 -vf scale=1280:720 -c:v libx264 output.ts
           ├── Uploads output segment to GCS
           └── Marks task complete in Coordinator
           │
           ▼ (all segments done for all resolutions)
    Manifest Generator
           ├── Creates HLS manifest (master.m3u8 + per-resolution .m3u8)
           ├── Creates DASH manifest (MPD file)
           └── Updates video metadata: status → "published", storage_paths → [...]
```

**Why segment-based parallel transcoding?**
- A 2-hour movie has 3,600 segments at 2-second intervals
- 3,600 segments × 8 resolutions = 28,800 parallel tasks
- With 28,800 workers: transcoding a 2-hour movie takes ~2 minutes (vs 24+ hours sequential)
- Segments are independent: no dependency between segment 1 and segment 100

**FFmpeg is the core tool:**
```bash
# Example: transcode segment to 720p HLS
ffmpeg \
  -i input_segment.mp4 \           # Input file
  -c:v libx264 \                   # Video codec: H.264
  -preset fast \                   # Encode speed/quality tradeoff
  -crf 23 \                        # Constant rate factor (quality)
  -vf "scale=1280:720" \           # Output resolution
  -c:a aac -b:a 128k \             # Audio: AAC at 128kbps
  -hls_time 2 \                    # 2-second HLS segments
  -hls_segment_filename "seg_%03d.ts" \
  output.m3u8
```

#### Thumbnail Generation
```
Approaches:
1. Auto-generated: Extract frames at regular intervals using FFmpeg
   ffmpeg -i video.mp4 -vf "select=eq(pict_type\,I)" -vsync vfr thumb_%04d.jpg
   → Extracts I-frames (keyframes) for clean thumbnail candidates

2. Creator-selected: During processing, show creator a grid of 3 auto-generated options
3. Custom upload: Verified creators can upload any image (moderated for policy)

Storyboard sprites for hover preview:
   - Sample 100 frames evenly spaced through video
   - Assemble into 10×10 grid image (sprite sheet)
   - Store timing metadata: "thumbnail at grid position [i,j] = video time T"
   - Player downloads one sprite sheet vs 100 individual images
```

### 5.3 Video Storage Architecture

#### Storage Tiers
```
HOT STORAGE (Google Colossus / GFS)
├── Recently uploaded videos (< 30 days old)
├── Trending videos in past 7 days
├── Videos with > 10,000 views
├── All thumbnails and manifests
└── Cost: ~$0.02/GB/month (SSD-backed)

WARM STORAGE (Google Nearline)
├── Videos with 100-10,000 views
├── Videos 30 days - 1 year old
└── Cost: ~$0.01/GB/month (HDD-backed, 3s retrieval latency)

COLD STORAGE (Google Coldline/Archive)
├── Videos with < 100 views (long tail)
├── Videos > 1 year old
├── Original raw uploaded files (never deleted)
└── Cost: ~$0.004/GB/month (tape/deep archive, 5h retrieval latency)

Distribution (80/20 rule in extreme form):
~1% of videos receive ~99% of views (hot content)
~99% of videos are rarely viewed (cold content, long tail)

Economic implication:
Total video storage: ~1 EB (estimated)
1% hot: 10 PB × $0.02 = $200K/month
99% cold: 990 PB × $0.004 = $3.96M/month
Smart tiering saves ~80% vs. keeping everything hot
```

#### File Path Structure
```
Object storage hierarchy:
/raw/<video_id>/
    original.mp4         ← creator's original upload (never deleted)
    upload_metadata.json ← codec info, file size, upload timestamp

/processed/<video_id>/
    master.m3u8          ← HLS master playlist (lists all quality levels)
    720p/
        playlist.m3u8    ← quality-level playlist (lists all segments)
        seg_000.ts       ← 2-second video segment 0
        seg_001.ts
        ...
    1080p/
        playlist.m3u8
        seg_000.ts
        ...
    audio_128k/
        playlist.m3u8
        seg_000.aac
        ...

/thumbnails/<video_id>/
    auto_thumb_0.jpg     ← auto-generated thumbnail options
    auto_thumb_1.jpg
    auto_thumb_2.jpg
    custom_thumb.jpg     ← creator-uploaded thumbnail (if any)
    storyboard.jpg       ← 10×10 grid of preview frames

/captions/<video_id>/
    en.vtt               ← Auto-generated captions (ASR)
    es.vtt               ← Manually uploaded captions
```

### 5.4 Video Serving and Adaptive Bitrate Streaming

#### How ABR (Adaptive Bitrate) Works

The player does NOT download the full video. It downloads **small segments** (2-10 seconds each) and dynamically switches quality based on network conditions.

```
HLS Master Playlist (master.m3u8):
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=1280x720
720p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=8000000,RESOLUTION=1920x1080
1080p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=500000,RESOLUTION=640x360
360p/playlist.m3u8

Quality-level Playlist (720p/playlist.m3u8):
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:2
#EXTINF:2.0,
seg_000.ts
#EXTINF:2.0,
seg_001.ts
#EXTINF:1.8,    ← last segment may be shorter
seg_089.ts
#EXT-X-ENDLIST
```

**ABR Algorithm in the Player:**
```
Every segment download:
1. Measure download speed: downloaded bytes / download time = throughput
2. Estimate buffer health: how many seconds of video are buffered ahead
3. Select next segment quality:
   - If throughput > 8 Mbps AND buffer > 30s → 1080p
   - If throughput > 2.5 Mbps AND buffer > 10s → 720p
   - If throughput > 0.5 Mbps → 360p
   - If buffer < 5s → drop to lowest quality to refill buffer
4. Download next segment at selected quality
5. Repeat
```

**Why range requests matter:**
For seeking, the player needs to find the segment containing time T:
1. Player reads manifest: "seg_045.ts starts at T=90.0s"
2. Player jumps directly to that segment URL
3. Server responds with just that 2-second chunk
4. Seek completes in < 500ms (one round trip + download time)

This is why segmentation is crucial for seeking performance.

#### Video Serving Flow
```
Player requests video
        │
        ▼
1. GET /watch?v=dQw4w9WgXcQ
   → Video Service returns page HTML
   → Includes video metadata (title, description, thumbnail)
   → Includes video_id and initial manifest URL

2. Player requests HLS master manifest:
   GET https://rr1---sn-xyz.googlevideo.com/videoplayback?id=dQw4w9WgXcQ&...
   → CDN edge serves master.m3u8
   
3. Player selects 720p, requests quality playlist:
   GET 720p/playlist.m3u8

4. Player begins downloading first segment:
   GET 720p/seg_000.ts
   → CDN edge serves from cache (MISS first time, HIT for popular videos)
   → If CACHE MISS: CDN fetches from origin (Colossus), caches it

5. After 3-4 segments buffered, playback begins (< 2 second startup)

6. Player continuously downloads next segments in background
   → Switching quality if bandwidth changes
   → Segments are prefetched 1-2 ahead to avoid stalling
```

### 5.5 CDN Architecture

YouTube's CDN is one of the largest private CDNs in the world.

#### Global CDN Topology
```
Colossus/GFS (Origin)
    │  [Expensive, slow to reach from edge]
    │
    ▼
Super PoPs (20-30 globally)
[Cache popular content, large storage]
    │
    ▼
Edge PoPs / ISP Colocation (200+ globally)
[Closest to users, serve most requests]
    │  [Very cheap, low latency]
    ▼
End User

Cache Hit Rates:
- Super PoP: ~80% hit rate for content requested in last 24 hours
- Edge PoP: ~95%+ hit rate for trending content in that ISP's area
- Origin requests: < 5% of total video serving
```

**Google Global Cache (GGC):**
- Google places caching servers INSIDE major ISPs worldwide (not just at data centers)
- An ISP in Lagos, Nigeria can have a Google caching server on their network
- This means YouTube traffic from that ISP stays within the ISP's network entirely
- Dramatically reduces YouTube's transit costs AND improves user latency

**Cache eviction strategy:**
- LRU (Least Recently Used) with popularity weighting
- Viral videos are pinned: even if not accessed in 24h, stay cached because expected to be requested again
- Coordinated eviction: when a new popular video is released, edge PoPs pre-warm the cache

### 5.6 Recommendation Engine

YouTube's recommendation engine is its most impactful and controversial component.

#### Architecture
```
Recommendation Pipeline:

Phase 1: CANDIDATE GENERATION (reduce 800M videos → 1,000 candidates)
├── Collaborative filtering: users who watched A also watched B
├── Content-based filtering: videos with similar tags/topics
├── Matrix factorization (SVD/ALS) on user-video interaction matrix
└── Output: ~1,000 candidate video IDs per user request

Phase 2: RANKING (reduce 1,000 → 20 to show)
├── Deep neural network (DNN) with features:
│   ├── Video features: CTR, watch time %, likes/dislikes ratio, freshness
│   ├── User features: watch history, search history, demographics
│   ├── Context features: device type, time of day, location
│   └── User-video interaction features: previous watches of this creator
├── Objective: maximize expected watch time (not clicks)
└── Output: ranked list of 20 videos

Phase 3: POST-PROCESSING (diversity + policy)
├── Ensure diversity: not all videos from same channel
├── Policy filtering: remove restricted content
├── Freshness injection: ensure some new videos
└── Output: final 20 recommendations
```

**Deep Neural Network Architecture (simplified):**
```
Inputs:
  video_embedding[256] + user_embedding[256] + context_features[50]
                    ↓
           Dense(1024, ReLU)
                    ↓
           Dense(512, ReLU)
                    ↓
           Dense(256, ReLU)
                    ↓
           Dense(1) → predicted watch time (seconds)

Training:
  Objective: predict watch time (not clicks — crucial for avoiding clickbait)
  Training data: user-video watch events with watch time labels
  Update frequency: daily retraining + hourly feature updates
```

**Serving:**
- Candidate generation: pre-computed every few hours per user (Bigtable stores user embeddings)
- Ranking: real-time at request time (~50ms budget)
- A/B testing: continuous experiments with different model versions

### 5.7 View Counting — The 301 Problem

View counting is a deceptively hard problem at YouTube's scale. The famous "301+ views" display that YouTube showed for years was intentional.

#### Why Exact Counting Is Hard
```
At 100,000 concurrent views/second:
- If we do DB write per view: 100,000 writes/second → DB can't handle
- If we use Redis counters: INCR is atomic but 100K/second per video on viral day
- Distributed counters across 1000 nodes: each increments locally, then we need to sum
- Network partitions: if a node fails, did those counts get counted?
- Bot traffic: millions of artificial views must be excluded

YouTube's "301" story:
- In early days, YouTube cached view counts
- After a video crossed 300 views, it switched from cached count to "verified" count
- Verification took time → count appeared stuck at "301 views" for hours
- Now YouTube shows "10M views" early on with a note that it's approximate
```

#### YouTube's Approach: Approximate Counting with Verification
```
Fast Path (approximate, displayed in real-time):
  view event → Pub/Sub → Counter Service
                              │
                        Redis INCR key:<video_id>:views
                              │
                        Displayed as approximate count
                        (may be off by ±5%)

Slow Path (accurate, for analytics and monetization):
  view event → Pub/Sub → Dataflow pipeline
                              │
                        Deduplication: same user, same video, within 24h = 1 view
                        Bot detection: velocity checks, IP analysis, browser fingerprint
                              │
                        BigQuery (authoritative view count)
                              │
                        Periodic write back to video metadata (every 5 minutes)

HyperLogLog for counting unique viewers:
  - Standard counter counts total plays including replays
  - HyperLogLog estimates unique viewers with 1-2% error
  - HyperLogLog uses ~12 KB RAM regardless of how many unique users
  - vs. a HashSet of 100M user IDs = 800 MB RAM
```

**Trade-off accepted**: Displayed count can be wrong by small %. Ad revenue is calculated from the verified slow path, not the fast path.

### 5.8 Comment System at Scale

YouTube has billions of comments. Comment ranking and spam detection are major challenges.

#### Data Model for Comments
```
Comments use a flat model with threading via parent_comment_id:

Top-level comment: parent_comment_id = NULL
Reply: parent_comment_id = <top_level_comment_id>
(Only 1 level of nesting shown in UI)
```

#### Scale Challenges
- Writing 5,000 comments/second (across all videos)
- Reading 100,000 comments/second (comment sections load on every video view)
- Sorting: "Top comments" requires re-ranking when likes change
- Spam: ML model must score every comment before it's shown

#### Architecture
```
Comment Write:
  POST /comments
      │
      ▼
  Spam Filter (ML model, 50ms)
      │ (if spam → soft-delete, never shown)
      ▼
  Comment DB (Spanner — for global strong consistency)
  + Pub/Sub event for notification

Comment Read (high fan-out):
  Video page load → Fetch top 20 comments
      │
      ├── Read from Bigtable (hot comments cached)
      │   Key: video_id → [top 20 comment_ids sorted by score]
      │
      └── Bulk fetch comment content: Spanner reads by comment_id

Comment Like Count:
  Same approximate counting approach as views
  Redis INCR per comment, periodic flush to DB
```

**"Top Comments" ranking:**
- Wilson score lower bound: a comment with 1000 likes and 10 dislikes ranks higher than one with 5 likes and 0 dislikes (statistical confidence)
- Recency: new comments from creator get boosted temporarily
- Replies: comments with many replies ranked higher (signals discussion)

### 5.9 Search at Scale

YouTube search must index 800M+ videos with full-text on title, description, tags, auto-captions.

#### Search Pipeline
```
Indexing (async):
  Video uploaded → transcribed (ASR) → indexed
      │
      ▼
  Elasticsearch cluster
      ├── Title (high weight)
      ├── Description (medium weight)
      ├── Tags (high weight)
      ├── Auto-caption transcript (low weight, noisy)
      └── Channel name (medium weight)

Query Processing:
  User types "how to cook pasta"
      │
      ▼
  Query understanding:
      ├── Spell correction: "psat" → "pasta"
      ├── Entity recognition: "pasta" = food entity
      ├── Intent classification: "how to" = instructional intent
      └── Language detection
      │
      ▼
  Elasticsearch query:
      ├── Full-text BM25 score across all fields
      ├── + Video quality score (CTR, watch time from historical data)
      ├── + Personalization boost (user's history with cooking videos)
      ├── + Freshness boost (recent videos get boost for news queries)
      └── + Policy score (demonetized content ranked lower)
      │
      ▼
  Results page: title, thumbnail, channel, view count, duration
```

**YouTube Search vs Google Search:**
- YouTube has deep integration with Google's Knowledge Graph
- Search quality metrics: did the user click a result? Did they watch > 50% of it?
- If user comes back to search after clicking → bad result signal
- A/B testing: 1% of users see new search algorithm continuously

---

## 6. Data Model

### Core Tables (Spanner / PostgreSQL-like)

```sql
-- Videos (core entity)
CREATE TABLE videos (
    video_id        VARCHAR(11) PRIMARY KEY,  -- YouTube's base64 ID like "dQw4w9WgXcQ"
    channel_id      VARCHAR(24) NOT NULL REFERENCES channels(channel_id),
    title           VARCHAR(100) NOT NULL,
    description     TEXT,
    status          ENUM('uploading', 'processing', 'published', 'unlisted',
                         'private', 'deleted', 'banned'),
    visibility      ENUM('public', 'unlisted', 'private', 'members_only'),
    duration_seconds INTEGER,
    category_id     INTEGER REFERENCES categories(id),
    language        VARCHAR(10),
    upload_date     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at    TIMESTAMPTZ,
    -- Approximate counts (fast path, eventually consistent)
    view_count      BIGINT DEFAULT 0,
    like_count      INTEGER DEFAULT 0,
    dislike_count   INTEGER DEFAULT 0,  -- hidden from public but stored
    comment_count   INTEGER DEFAULT 0,
    -- Storage paths
    original_path   TEXT,   -- gs://raw-uploads/<video_id>/original.mp4
    processed       BOOLEAN DEFAULT FALSE,
    thumbnail_url   TEXT,
    -- SEO and discoverability
    tags            TEXT[],
    has_captions    BOOLEAN DEFAULT FALSE,
    -- Monetization
    monetization_enabled BOOLEAN DEFAULT FALSE,
    content_id_status ENUM('none', 'claimed', 'blocked'),
    -- Indexes
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_videos_channel_id ON videos(channel_id);
CREATE INDEX idx_videos_status ON videos(status);
CREATE INDEX idx_videos_published_at ON videos(published_at DESC);
CREATE INDEX idx_videos_view_count ON videos(view_count DESC);

-- Channels
CREATE TABLE channels (
    channel_id      VARCHAR(24) PRIMARY KEY,
    owner_user_id   UUID NOT NULL REFERENCES users(id),
    handle          VARCHAR(30) UNIQUE,   -- @PewDiePie
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    avatar_url      TEXT,
    banner_url      TEXT,
    subscriber_count BIGINT DEFAULT 0,
    video_count     INTEGER DEFAULT 0,
    verified        BOOLEAN DEFAULT FALSE,
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Subscriptions (fan-out on write architecture)
CREATE TABLE subscriptions (
    subscriber_id   UUID NOT NULL REFERENCES users(id),
    channel_id      VARCHAR(24) NOT NULL REFERENCES channels(channel_id),
    subscribed_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    notifications   ENUM('all', 'personalized', 'none') DEFAULT 'personalized',
    PRIMARY KEY (subscriber_id, channel_id)
);

CREATE INDEX idx_subscriptions_channel ON subscriptions(channel_id);

-- Comments
CREATE TABLE comments (
    comment_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    video_id        VARCHAR(11) NOT NULL REFERENCES videos(video_id),
    author_id       UUID NOT NULL REFERENCES users(id),
    parent_comment_id UUID REFERENCES comments(comment_id),
    text            TEXT NOT NULL CHECK (length(text) <= 10000),
    like_count      INTEGER DEFAULT 0,
    reply_count     INTEGER DEFAULT 0,
    is_pinned       BOOLEAN DEFAULT FALSE,
    is_hearted      BOOLEAN DEFAULT FALSE,   -- creator "hearted" this comment
    status          ENUM('active', 'deleted', 'spam', 'removed_by_policy'),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_comments_video_id ON comments(video_id, created_at DESC);
CREATE INDEX idx_comments_parent ON comments(parent_comment_id);

-- Watch history (user × video)
CREATE TABLE watch_history (
    user_id         UUID NOT NULL REFERENCES users(id),
    video_id        VARCHAR(11) NOT NULL REFERENCES videos(video_id),
    watched_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    watch_duration  INTEGER,  -- seconds watched
    completed       BOOLEAN DEFAULT FALSE,
    last_position   INTEGER DEFAULT 0,  -- resume position in seconds
    device_type     ENUM('mobile', 'desktop', 'tv', 'tablet'),
    PRIMARY KEY (user_id, video_id, watched_at)
);

-- Playlists
CREATE TABLE playlists (
    playlist_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id        UUID NOT NULL REFERENCES users(id),
    title           VARCHAR(150) NOT NULL,
    visibility      ENUM('public', 'unlisted', 'private'),
    video_count     INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE playlist_videos (
    playlist_id     UUID NOT NULL REFERENCES playlists(playlist_id),
    video_id        VARCHAR(11) NOT NULL REFERENCES videos(video_id),
    position        INTEGER NOT NULL,  -- ordering within playlist
    added_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (playlist_id, position)
);
```

### Bigtable Schema (Video Metadata Hot Cache)

```
Row key: video_id (e.g., "dQw4w9WgXcQ")

Column families:
  meta:
    meta:title             "Rick Astley - Never Gonna Give You Up"
    meta:channel_id        "UCuAXFkgsw1L7xaCfnd5JJOw"
    meta:duration          "213"    (seconds)
    meta:thumbnail_url     "https://i.ytimg.com/vi/dQw4w9WgXcQ/maxresdefault.jpg"
    meta:published_at      "1987-07-27T00:00:00Z"

  stats:
    stats:view_count       "1458392847"
    stats:like_count       "14000000"
    stats:comment_count    "2100000"

  storage:
    storage:hls_url        "https://manifest.googlevideo.com/..."
    storage:processed      "1"
    storage:available_resolutions  "144,240,360,480,720,1080"
```

### Redis Data Structures

```
# View counter (approximate, fast path)
Key: "views:<video_id>"
Type: String (counter)
Command: INCR views:dQw4w9WgXcQ

# Trending videos (sorted set by score)
Key: "trending:US:20240115"
Type: Sorted Set
Score: trending_score (views_per_hour × recency_weight × engagement_rate)
Members: video_ids

# User subscription feed (timeline cache)
Key: "feed:<user_id>"
Type: List (most recent videos from subscribed channels)
Max size: 500 entries (older entries evicted)

# HyperLogLog for unique viewer counting
Key: "unique_viewers:<video_id>"
Type: HyperLogLog
Command: PFADD unique_viewers:dQw4w9WgXcQ <user_id>
Count:   PFCOUNT unique_viewers:dQw4w9WgXcQ
Memory:  12 KB regardless of cardinality (vs GB for exact counting)

# CDN cache warm-up queue
Key: "warmup:queue"
Type: List
Value: video_ids that need to be pre-warmed on CDN edge
```

---

## 7. API Design

### Video Upload API

```
# Step 1: Initialize resumable upload
POST /youtube/v3/videos?uploadType=resumable&part=snippet,status
Headers:
  Authorization: Bearer <token>
  Content-Type: application/json
  X-Upload-Content-Type: video/mp4
  X-Upload-Content-Length: 1073741824   (1 GB)
Body: {
  "snippet": {
    "title": "My Amazing Video",
    "description": "This is my video about...",
    "tags": ["tutorial", "cooking"],
    "categoryId": "26"
  },
  "status": {
    "privacyStatus": "public"
  }
}
Response: 200 OK
Headers:
  Location: https://upload.youtube.com/upload/v3/videos?uploadId=AEnB2UpQNMkW...

# Step 2: Upload video data in chunks
PUT https://upload.youtube.com/upload/v3/videos?uploadId=AEnB2UpQNMkW...
Headers:
  Content-Length: 10485760     (10 MB chunk)
  Content-Range: bytes 0-10485759/1073741824
Body: [binary video data]
Response: 308 Resume Incomplete
Headers:
  Range: bytes=0-10485759      (confirms what server received)

# Step 3: Check upload status (after failure)
PUT https://upload.youtube.com/upload/v3/videos?uploadId=AEnB2UpQNMkW...
Headers:
  Content-Range: */1073741824
  Content-Length: 0
Response: 308 Resume Incomplete
Headers:
  Range: bytes=0-52428799     (resume from byte 52428800)
```

### Video Playback API

```
# Get video page (metadata)
GET /youtube/v3/videos?id=dQw4w9WgXcQ&part=snippet,statistics,contentDetails
Response: {
  "items": [{
    "id": "dQw4w9WgXcQ",
    "snippet": {
      "title": "Rick Astley - Never Gonna Give You Up",
      "channelId": "UCuAXFkgsw1L7xaCfnd5JJOw",
      "channelTitle": "Rick Astley",
      "description": "...",
      "thumbnails": { "maxres": { "url": "https://i.ytimg.com/..." } },
      "publishedAt": "1987-07-27T00:00:00Z",
      "tags": ["rick astley", "never gonna give you up", "80s"]
    },
    "statistics": {
      "viewCount": "1458392847",
      "likeCount": "14000000",
      "commentCount": "2100000"
    },
    "contentDetails": {
      "duration": "PT3M33S",   (ISO 8601)
      "definition": "hd",
      "caption": "true"
    }
  }]
}

# Get video streaming URL (internal, returned by video player)
GET /get_video_info?video_id=dQw4w9WgXcQ&hl=en
Response: {
  "streamingData": {
    "hlsManifestUrl": "https://manifest.googlevideo.com/...",
    "adaptiveFormats": [
      { "itag": 137, "mimeType": "video/mp4; codecs=avc1.640028",
        "bitrate": 2500000, "width": 1920, "height": 1080, "url": "..." },
      { "itag": 248, "mimeType": "video/webm; codecs=vp9",
        "bitrate": 1500000, "width": 1920, "height": 1080, "url": "..." }
    ]
  }
}
```

### Comment API

```
# Get comments for a video
GET /youtube/v3/commentThreads?videoId=dQw4w9WgXcQ&part=snippet&order=relevance&maxResults=20
Response: {
  "items": [{
    "id": "Ugy_abc123",
    "snippet": {
      "topLevelComment": {
        "id": "Ugxabc123",
        "snippet": {
          "authorDisplayName": "John Doe",
          "authorProfileImageUrl": "...",
          "textDisplay": "I was rickrolled 37 years later and I have no regrets",
          "likeCount": 45230,
          "publishedAt": "2024-01-15T10:30:00Z"
        }
      },
      "totalReplyCount": 1245
    }
  }],
  "nextPageToken": "CgkIABAAGAUiAwBBBC"
}

# Post a comment
POST /youtube/v3/comments?part=snippet
Body: {
  "snippet": {
    "videoId": "dQw4w9WgXcQ",
    "textOriginal": "This song never gets old!"
  }
}

# Like a video
POST /youtube/v3/videos/rate?id=dQw4w9WgXcQ&rating=like
Response: 204 No Content
```

### Search API

```
GET /youtube/v3/search?part=snippet&q=how+to+cook+pasta&type=video
  &videoDuration=medium&order=relevance&maxResults=20
Response: {
  "items": [{
    "id": { "videoId": "abc123" },
    "snippet": {
      "title": "How to Cook Perfect Pasta — Chef's Guide",
      "channelTitle": "Bon Appétit",
      "publishedAt": "2024-01-10T12:00:00Z",
      "thumbnails": { "medium": { "url": "...", "width": 320, "height": 180 } }
    }
  }]
}
```

---

## 8. Scale Deep Dive

### Current Scale: 500 hours uploaded/minute, 1B hours watched/day

The architecture above handles this with:
- Transcoding: thousands of Borg jobs running FFmpeg in parallel
- Storage: Colossus/GFS distributed across Google's 26 data center regions
- CDN: Google Global Cache serving >95% of video bytes at edge
- Metadata: Bigtable (10M+ QPS read capacity) + Spanner (strong consistency for writes)

### 10x Traffic Spike (Viral Video Event)

```
Scenario: A Super Bowl ad goes viral. 50M concurrent viewers in 30 minutes.

Bottlenecks:
1. CDN origin pull: If video not yet cached at all PoPs, mass cache misses
   → Solution: Pre-warm CDN when a video trends (push to edge before demand hits)
   → Alert: "video view_count doubled in last 60 seconds" → trigger CDN pre-warm

2. Video metadata service: Sudden 10x reads for video info
   → Solution: Bigtable auto-scales horizontally (just add nodes)
   → Cached at API gateway layer with 30-second TTL

3. Comment section: 1M comments in 30 minutes
   → Solution: Rate limit per user (max 10 comments/hour per user)
   → Queue writes via Kafka, async insert to Spanner

4. View counter: 50M views in 30 minutes = ~28,000 views/second for ONE video
   → Solution: Redis INCR handles 100K+ ops/second easily
   → YouTube already handles this — it's a single key increment per view
```

### 100x Traffic (Live Event: World Cup Final)

```
Scenario: FIFA World Cup Final streamed on YouTube. 500M concurrent viewers.

This shifts from VOD to Live Streaming (different architecture):
1. Ingest: Single encoder → multiple redundant ingest points
2. Transcoding: Real-time transcoding with <5 second latency (vs. offline transcoding)
3. CDN: Push video segments to ALL CDN PoPs simultaneously (multicast-like)
4. Chat: Separate "Live Chat" service (Pub/Sub fan-out to all viewers)

For VOD at 100x (hypothetical):
1. Storage: GFS scales linearly — just add storage nodes
2. Metadata reads: Bigtable + additional read replicas
3. CDN: More PoPs, higher cache capacity at edge
4. Cost: ~$50M/day at this scale (YouTube actually loses money on top 0.1% of viral videos)
```

### 1000x Traffic — Planetary Scale

At 1000x, we're beyond what any single company does. Key changes needed:
- Custom video transcoding ASICs (like Google's TPUs, but for video encoding)
- P2P video delivery (allow viewers to serve segments to nearby viewers)
- AV1 everywhere (50% bandwidth savings vs H.264)
- Predictive pre-fetching (download next 30 seconds before user watches)

---

## 9. Real-World Architecture (How YouTube Actually Does It)

### Google Colossus (Successor to GFS)
- Distributed file system that stores all YouTube video data
- Colossus is built on top of Bigtable and stores files as collections of blocks
- Each block is 64 MB, replicated 3x across different failure domains
- Supports exabyte-scale storage with automatic load balancing
- YouTube is one of the largest Colossus tenants at Google

### Bigtable for Video Metadata
- YouTube uses Bigtable for serving video metadata at massive QPS
- Row key: video_id (short string, enables fast lookups)
- Column families: meta (title, description), stats (views, likes), storage (paths)
- Bigtable handles 10M+ QPS reads with sub-10ms latency
- Replication across 3 data center regions for availability

### Google Spanner for Transactional Data
- Strongly consistent, globally distributed relational database
- Used for: user accounts, subscriptions, payments, comments
- TrueTime API: Google's atomic clock + GPS-based time synchronization
- Provides external consistency: transactions appear to execute in real time
- Can execute SQL joins across shards without application-level sharding logic

### Borg for Job Scheduling
- Google's cluster management system (the predecessor to Kubernetes)
- Transcoding jobs submitted to Borg, which schedules them on available machines
- Preemptible VMs: Transcoding is batch work, so it can be preempted by higher-priority jobs
- Borg packs jobs efficiently across machines for high utilization (~60-70%)

### Pub/Sub for Event Streaming
- Google Cloud Pub/Sub (similar to Kafka) for all async event processing
- Topics: video-uploaded, video-processed, view-events, comment-events
- Subscribers: transcoding pipeline, notification service, analytics, search indexer
- At-least-once delivery with deduplication in consumers

### YouTube's Machine Learning Infrastructure (Vertex AI)
- Recommendation model: trained on YouTube's full watch history graph
- Updates: large DNN retrained daily, embedding layers updated hourly
- Serving: TensorFlow Extended (TFX) serving infrastructure
- Feature store: Vertex AI Feature Store for low-latency feature reads at serving time

### BigQuery for Analytics
- All YouTube analytics (creator studio, internal dashboards) run on BigQuery
- Petabytes of watch event data queryable in seconds
- Creator Studio: "How many views did my video get in Denmark last week?"
  → This is a BigQuery query over the analytics event table
- Google's advertising systems also use YouTube viewing data (privacy-compliant)

### Content ID System
- YouTube's proprietary copyright protection system
- Every uploaded video is fingerprinted and compared against a database of copyrighted content
- Rights holders submit their content; Content ID generates an audio+video fingerprint
- New uploads scanned in real-time; matches trigger: monetization, block, or track actions
- Processes 400+ hours/minute of uploads, scanning at >1000x realtime speed
- Used by 9,000+ rights holders including all major music labels and film studios

---

## 10. Trade-offs

### Trade-off 1: Exact vs. Approximate View Counting
- **Exact counting**: Write to DB on every view. At 57,000 views/sec, DB write QPS would destroy the database.
- **Approximate (HyperLogLog + Redis)**: ~2% error. Fast. Cheap. Scales horizontally.
- **YouTube's choice**: Approximate for display, exact for revenue (ad impressions counted precisely via separate system). This is the right call — users don't care if the display says "1.45B" vs "1.458B views."

### Trade-off 2: Segmented vs. Single-file Video Storage
- **Single file (progressive download)**: Simple. Seeking requires downloading from byte 0 to seek point (no random access without byte-range support).
- **Segmented (HLS/DASH)**: Complex to produce, but enables adaptive bitrate and O(1) seeking to any point. Seeking to 50% of video = just start downloading segment N/2.
- **YouTube's choice**: Segmented. The user experience of seamless quality adaptation is worth the added complexity.

### Trade-off 3: Pull CDN vs. Push CDN
- **Pull CDN**: Video is uploaded to origin. CDN pulls it on first request. Cache misses cost origin bandwidth.
- **Push CDN**: When video is processed, immediately push to all CDN PoPs.
- **YouTube's choice**: Hybrid. Default is pull (CDN fetches on first request). For trending videos, proactively push to edge PoPs before demand arrives. This avoids cache stampede on viral videos.

### Trade-off 4: Normalization vs. Denormalization in Metadata
- **Normalized**: Store video-channel relationship as foreign key. Every video metadata read requires a JOIN to get channel name.
- **Denormalized**: Embed channel_name, channel_thumbnail in every video record.
- **YouTube's choice**: Denormalized in the read path (Bigtable stores channel name with video). Normalized in write path (Spanner). Channel name updates propagate asynchronously. Acceptable inconsistency: if a channel renames itself, old video cards may show old name for a few seconds.

### Trade-off 5: Fan-out on Write vs. Fan-out on Read for Subscription Feed
- **Fan-out on Write**: When a creator uploads, immediately write to all subscriber feeds. Channel with 100M subscribers → 100M writes per upload.
- **Fan-out on Read**: When a subscriber opens the app, query: "what have my subscribed channels posted recently?" Much higher read load.
- **YouTube's choice**: Fan-out on Read with caching. When you open YouTube, the feed service queries your subscriptions list, then fetches recent videos from each channel. Cached in Redis for 5 minutes. Fan-out on write only for channels with < 1M subscribers. For MrBeast (200M+ subscribers), his new video is surfaced to subscribers via the recommendation engine, not fan-out.

### Trade-off 6: Self-hosted CDN vs. Third-party CDN
- **Third-party CDN (Cloudflare, Akamai)**: Fast to deploy, per-GB pricing gets expensive at YouTube's scale (at $0.01/GB, 60 Tbps = $2.6B/day).
- **Self-hosted (Google Global Cache)**: Massive upfront investment, but marginal cost per GB is close to $0 (own fiber, own servers in ISPs).
- **YouTube's choice**: Own CDN at scale. Makes economic sense above ~1 Pbps of traffic.

---

## 11. Agent Discussion: Junior vs. Senior Engineer

**Q1: Junior**: How does YouTube process 500 hours of video per minute? Isn't that a huge computation bottleneck?

**A1: Senior**: The key insight is **parallelization at the segment level**, not the video level. A 1-hour video gets split into 1,800 two-second segments. If we have 1,800 worker machines, each transcoding one segment in parallel, the whole video is done in the time it takes to transcode one segment — about 2-3 minutes of wall clock time even for 4K content. YouTube uses Borg (Google's job scheduler) to dynamically allocate thousands of preemptible VMs for transcoding. These are cheap because they run on Google's spare capacity. At 500 hours/minute upload, with 8 output resolutions each, that's 4,000 hours/minute of transcoding work. With 100,000 parallel workers, each doing 1 minute of transcoding per minute, they keep up.

---

**Q2: Junior**: Why does YouTube use HLS instead of just serving the MP4 file directly?

**A2: Senior**: Two problems with direct MP4 serving: First, **seeking**. If a video is 2 GB and you want to jump to the 50-minute mark, HTTP range requests let you seek to the byte offset, but the browser needs to know the byte offset for time T, which is encoded in the MP4 container structure at the start of the file. Some players have to download the moov atom (file metadata) before they can seek, which can be megabytes into a large file. Second, **adaptive quality**. With a single MP4 at one quality, if your internet slows down, you either buffer or get nothing. HLS with 2-second segments lets the player switch quality after every segment, so quality degrades gracefully instead of buffering. The tradeoff is that HLS requires more files (1 video → hundreds of segment files + manifests), but this is a solved storage problem.

---

**Q3: Junior**: Why doesn't YouTube just store one copy of each video and transcode on the fly when someone watches?

**A3: Senior**: At-watch-time transcoding is theoretically possible but economically catastrophic. YouTube serves 1 billion hours of video per day. Real-time transcoding requires roughly the same compute as creating the file — so we'd need the equivalent of 1 billion hours of CPU time per day, running simultaneously. Even at Google's scale, that's 40+ million CPU cores dedicated to real-time transcoding. Compare that to storing 15 pre-computed versions: storage is cheap and getting cheaper, while compute per hour is expensive. Pre-computation also allows us to use slow, high-quality encoders (AV1 takes 50x longer to encode than H.264 but produces 50% smaller files). At-request transcoding would need to use fast, lower-quality encoders. The math strongly favors pre-computation.

---

**Q4: Junior**: How does YouTube know which video to recommend to me next?

**A4: Senior**: It's a two-stage pipeline. Stage 1 (candidate generation): From 800 million videos, narrow down to ~1,000 candidates for you. This uses collaborative filtering (users who watched what you watched also watched these) and content similarity. These candidates are pre-computed and cached in Bigtable, updated every few hours. Stage 2 (ranking): Score those 1,000 candidates with a deep neural network. Features include: how long you've watched similar videos before (predicted watch time), whether you've watched this creator recently, time of day (people watch longer videos on weekends), device type. The crucial design choice YouTube made is optimizing for **watch time** not **clicks**. If they optimized for clicks, you'd see pure clickbait — sensational thumbnails with empty content. Watch time penalizes videos people click but immediately abandon.

---

**Q5: Junior**: I've seen that YouTube shows "1.2M views" but it's actually not updating in real-time. Why can't they just show the live count?

**A5: Senior**: This is the famous "301 problem." At 57,000 views per second globally, updating the DB on every view is impossible. But more importantly — what IS a view? If the same user reloads the page 100 times, is that 100 views? If a bot watches the video 10,000 times? YouTube's policy is: one unique view per user per 24 hours, bot views excluded. Determining this requires checking user history, IP analysis, browser fingerprinting, and ML fraud scoring. This takes minutes, not milliseconds. So the fast-path counter (Redis INCR) gives you an approximate number quickly, but the "real" count (verified, deduplicated, bot-filtered) is computed asynchronously in a batch pipeline. The display count is a smoothed approximation that gets corrected periodically. The exact count matters for ad revenue accounting, which uses the slow authoritative path.

---

**Q6: Junior**: What happens to all those old videos that nobody watches? Does YouTube delete them?

**A6: Senior**: YouTube almost never deletes content (unless it violates policy). Instead, they use **tiered storage**. The long tail of rarely-watched videos is the key challenge: 99% of YouTube's video library gets < 100 views per month. If they stored it all on hot SSDs it would cost billions. Instead: recently popular content stays on Colossus (hot SSD-backed storage, fast). Older content with declining views migrates to nearline storage (HDD-backed, 3-second retrieval latency, cheaper). The long tail (videos with < 100 views, > 1 year old) goes to cold/archive storage — essentially tape or cold disk, $0.004/GB/month but 5+ hour retrieval. Most users never notice because by the time a long-tail video goes cold, it's being accessed less than once a day, and a 5-hour delay from cold storage only affects the first viewer — after that, it's cached at CDN again.

---

**Q7: Junior**: How does YouTube handle a creator with 100 million subscribers? When they post a video, do they send 100M notifications?

**A7: Senior**: This is the "celebrity problem" or "hot spot" problem in fan-out systems. Sending 100M push notifications simultaneously would: (a) overload the notification service, (b) overwhelm FCM/APNs with a burst, (c) potentially cause a thundering herd if 100M people all click the notification at the same second. YouTube's approach: First, they send notifications to "All notifications" subscribers first (maybe 5% of subscribers = 5M), staggered over 5-10 minutes. "Personalized notifications" subscribers (the majority) don't get push notifications — instead, the video appears in their "Subscriptions" feed when they next open the app. Second, they use Pub/Sub with backpressure: the notification publisher sends 100M events, but the FCM sender consumes them at a controlled rate. Third, they explicitly do NOT fan-out on write for channels over ~1M subscribers. The recommendation algorithm picks it up instead.

---

**Q8: Junior**: How does YouTube search work? Is it just Elasticsearch with the video titles?

**A8: Senior**: It's much more sophisticated. Yes, Elasticsearch handles the text indexing of title, description, tags, and auto-generated captions. But the ranking has multiple layers: (1) Traditional text relevance: TF-IDF / BM25 scores for keyword match quality. (2) Video quality signals: What percentage of people who clicked this result watched more than 50%? What's the average watch time? These are pre-computed and stored as per-video quality scores. (3) Personalization: Your past search behavior and watch history boosts videos you're more likely to enjoy. (4) Freshness: For "breaking news" queries, recent videos get a time-decay boost. (5) Channel authority: Videos from authoritative channels (high subscriber counts, good historical quality) get a small boost. The hardest part is query understanding: "how to make bread" vs "how to make bread WITHOUT yeast" need very different results. YouTube uses its own natural language models for intent classification.

---

**Q9: Junior**: The comment section on popular videos has millions of comments. How do you load the "Top Comments" fast?

**A9: Senior**: Several layers of optimization. First, you're not loading millions of comments — you're loading the top 20. The ranking computation is pre-done: a background job periodically re-ranks all comments for videos with > 1000 comments and stores the top-200 comment IDs in Bigtable (key: video_id, value: ordered list of comment IDs). On page load, you fetch the top-20 comment IDs (one Bigtable row read), then bulk-fetch those 20 comments by ID (one batch Bigtable multi-read). Total: ~2 Bigtable reads and the result is in your browser. For the long tail of older comments (user scrolls to page 2, 3, etc.), those come from Spanner with cursor-based pagination. The ranking update isn't real-time — a comment posted 5 minutes ago might not appear in "top comments" for up to an hour. That's acceptable because the "top comments" view is for discovery, and very new comments haven't accumulated likes yet anyway.

---

**Q10: Junior**: How does the adaptive bitrate actually know when to switch quality?

**A10: Senior**: The ABR algorithm runs entirely in the player (client-side). It continuously monitors two signals: **bandwidth estimate** and **buffer health**. Bandwidth is estimated by measuring how long each segment download took: "I downloaded 2 MB in 400ms → 40 Mbps current bandwidth." Buffer health is how many seconds of video are already downloaded ahead of the current playhead. The algorithm has two modes: (1) Ramp-up mode (video just started): start at low quality, aggressively increase quality each segment to find the highest sustainable bitrate. (2) Steady-state: maintain quality unless bandwidth drops. When bandwidth drops: don't immediately downgrade — buffer can cover 10-15 seconds. Only downgrade if buffer drops below a threshold (5 seconds). Upgrading quality: smooth, one step at a time. This asymmetry (slow to downgrade, cautious to upgrade) prevents the quality "ping-pong" that would be visually jarring. YouTube's player also learns from the session: if you've been watching for 5 minutes at 1080p, it has high confidence your connection is stable.

---

**Q11: Junior**: What does YouTube do with the original uploaded file? Can I get it back if I delete my account?

**A11: Senior**: YouTube keeps the original uploaded file permanently in cold storage, even after a creator deletes a video. Reasons: (1) Legal compliance — copyright disputes, DMCA, government requests may require the original. (2) Content ID — the original fingerprint is needed for accurate matching. (3) Re-encoding — when YouTube adopts a new codec (like AV1), they can re-transcode from the original for best quality. (4) Creator recovery — if a creator accidentally deletes content, there's a window to recover. From a privacy perspective: when a creator deletes their account, their videos are deleted from public access, but the raw file is retained in cold storage with a policy hold. This is disclosed in YouTube's Terms of Service. The data is not accessible to anyone without a legal process. After all legal retention periods expire (typically 7 years), it's queued for actual deletion.

---

**Q12: Junior**: How does YouTube make sure videos don't start buffering? What if 100M people all try to watch the same video at once?

**A12: Senior**: This is exactly the CDN cache warm-up problem. When a video starts trending, the first viewers hit the origin (Colossus) on a CDN cache miss. Once a PoP caches the segments, subsequent viewers in that geographic area get sub-5ms CDN responses. The challenge is the period between "uploaded" and "cached globally." YouTube's solution: (1) For processing completion — all segments are pushed to Super PoPs immediately after transcoding. (2) For trending detection — the system monitors view velocity. If a video reaches 10,000 views/minute, it triggers a CDN pre-warm task: proactively push all segments to the top-100 edge PoPs. (3) For known events (movie trailer drops, product launches) — YouTube pre-warms the CDN before the video goes public, based on creator's historical audience size. (4) The first 30 seconds of any video are treated specially — those segments get highest-priority caching because most buffering happens at the start.

---

**Q13: Junior**: How do you handle YouTube's recommendation being blamed for radicalization? Is there a technical solution?

**A13: Senior**: This is a product and ethics question with technical components. Technically, the problem is: optimizing purely for watch time can lead to increasingly extreme content being recommended (more extreme = more outrage = more engagement). YouTube's technical mitigations: (1) Adding a "responsibility score" to the ranking model that penalizes videos flagged for misinformation, even if they'd have high predicted watch time. (2) "Information panels" shown alongside videos on certain topics (news, health, elections). (3) Breaking "recommendation loops" by injecting diversity: not just serving the next extreme video in the engagement-maximizing direction. (4) The "raising the bar" policy: reducing recommendation of borderline content even if not violating policy. None of these are perfect. The fundamental tension is between engagement metrics (business goal) and user wellbeing (ethical goal). Modern recommendation systems increasingly use multi-objective optimization: maximize watch time subject to constraints on borderline content fraction shown.

---

**Q14: Junior**: Should I use microservices or a monolith for a YouTube clone?

**A14: Senior**: For a YouTube CLONE (interview or startup scale), start with a modular monolith. Here's the pragmatic breakdown: First version: one web server, one database, S3-compatible storage, FFmpeg for transcoding called as a subprocess. This handles 10,000 videos and 100,000 users easily. Scale up: when transcoding starts blocking web requests, extract it to a separate worker service reading from a queue. When the database becomes the bottleneck, add read replicas and query caching. Microservices make sense when: (a) different components need to scale independently (transcoding vs. metadata reads), (b) different teams own different services and need independent deploys, (c) you're at millions of videos. YouTube today has dozens of microservices: upload service, transcoding service, metadata service, search service, recommendation service, comment service, analytics service, notification service, CDN edge service. But they started as a PHP monolith. Follow their path, not just their current state.

---

**Q15: Junior**: What's the single most important system design insight for YouTube?

**A15: Senior**: **The access pattern is wildly non-uniform, and your architecture must exploit this.** 1% of videos get 99% of views. A brand-new video gets 0 views; a viral video gets 100M views in 24 hours. This means: (a) Tiered storage is essential — not all videos deserve hot storage. (b) CDN is the core serving infrastructure, not your servers. (c) Your write path (upload, transcode) is at steady state; your read path (viewing) must handle 10,000x spikes. Design the read path for viral scale; let the write path be simpler. (d) Approximate is fine for anything user-facing (view counts, recommendation scores); exact is only needed for billing. (e) The recommendation algorithm is the product — it determines what gets watched, which determines ad revenue, which is 90%+ of YouTube's business. Get the data model right (capture watch time, not just clicks) and you've solved the most important engineering challenge in the system.

---

## 12. Top 10 Interview Questions with Detailed Answers

### Q1: "Walk me through video upload end-to-end."

**Answer:**
1. Creator selects video file in the YouTube Studio app or browser.
2. Client initiates a **resumable upload session**: POST to Upload Service with video metadata (title, description, tags). Receives a unique `upload_id` and upload URL.
3. Client uploads video in **5-10 MB chunks** via PUT requests to the upload URL. Each chunk is acknowledged. If connection drops, client resumes from last acknowledged byte using Content-Range headers.
4. Upload Service writes each chunk to **Google Cloud Storage** (raw-uploads bucket). Tracks progress in Redis: `upload:{upload_id}` → `{bytes_received, total_bytes}`.
5. On final chunk: Upload Service **validates** the file (container format, codec compatibility, duration, malware scan).
6. Upload Service publishes `video.upload.complete` event to **Pub/Sub** with `{video_id, raw_gcs_path, metadata}`.
7. **Transcoding Coordinator** consumes the event. Splits video into 2-second segments. Creates a transcoding job per (segment × resolution): `8 resolutions × N segments = 8N parallel jobs`.
8. **Transcoding Workers** (Borg jobs on preemptible VMs) run FFmpeg, producing `.ts` segments per resolution. Upload to `processed/<video_id>/720p/seg_001.ts` etc.
9. Coordinator tracks progress. When all jobs complete: **Manifest Generator** creates HLS/DASH manifests. Updates video metadata in Bigtable: `status=published, processed=true, available_resolutions=[144,240,360,480,720,1080]`.
10. Pub/Sub publishes `video.processing.complete`. Creator receives push notification: "Your video is live!" Video appears in channel and search index (after background indexing in Elasticsearch).

**Total time from upload completion to published: 1-5 minutes for a typical 10-minute 1080p video.**

---

### Q2: "How does YouTube serve 1 billion hours of video per day?"

**Answer:**
Key insight: **The CDN does 95%+ of the work; origin servers handle only cold-start cache misses.**

Architecture:
1. **Video segments** are stored in Colossus (Google's distributed file system) at origin.
2. **Google Global Cache (GGC)** — Servers placed inside major ISPs worldwide. A YouTube segment requested by a user at Comcast (US) is served from a Comcast-collocated Google cache box, not from a data center 1000 miles away.
3. **Adaptive Bitrate**: Player downloads 2-second segments, switches quality based on available bandwidth. At 720p (2.5 Mbps), each 2-second segment is ~625 KB. Player buffers 10-30 seconds ahead. Stall only occurs if bandwidth drops below segment bitrate AND buffer is empty.
4. **Long-tail content** that's not cached: served from Nearline storage with 3-second retrieval latency. This only affects the first viewer in a region; CDN then caches it for subsequent viewers.
5. **Peak bandwidth**: 15M concurrent viewers × 4 Mbps avg = 60 Tbps globally. Google's network backbone handles 100+ Tbps.

The serving architecture is pull-through cache: segments are fetched from origin on first request per PoP and cached for hours/days. Popular segments may be cached indefinitely (LRU with popularity-based pinning).

---

### Q3: "How do you design the video transcoding pipeline?"

**Answer:**
Three key design decisions:
1. **Segment, don't transcode the whole file**: Split the uploaded video into 2-second segments using scene-change-aware splitting (GoP boundaries). Each segment can be transcoded independently. This enables massive parallelism: a 60-minute video = 1,800 segments × 8 resolutions = 14,400 parallel jobs.
2. **Worker pool on preemptible machines**: Transcoding is CPU-intensive but not time-critical (a 5-minute upload-to-publish delay is acceptable). Use preemptible/spot VMs at 80% discount vs. on-demand. Each worker pulls jobs from a priority queue (Pub/Sub). Job: `{input_gcs_path, output_gcs_path, resolution, codec, segment_id}`. Worker runs FFmpeg, uploads output, marks job complete.
3. **Multi-codec strategy**: Encode H.264 first (fastest, widest compatibility), make video available at this quality. Continue encoding VP9 (30% better compression) in background. For popular videos, encode AV1 (50% better, but 50x slower) on slower preemptible workers over hours/days. This way, the video is available quickly in H.264 and progressively improves in quality/efficiency over time.

Output: per-segment .ts files + HLS/DASH manifests uploaded to Colossus, metadata updated in Bigtable.

---

### Q4: "How would you design the view count system to handle YouTube's scale?"

**Answer:**
This is a distributed counting problem with two conflicting requirements: speed (show count in real-time) and accuracy (count must be defensible for ad revenue).

**Fast Path (approximate display count):**
- Per view event: `INCR views:<video_id>` in Redis. Redis INCR is atomic and handles 100K+ ops/second per instance.
- For videos with millions of views, shard: `INCR views:<video_id>:<shard_id>` where `shard_id = random(0,10)`. Read count: `SUM(GET views:<video_id>:0 ... views:<video_id>:9)`. This avoids Redis hot-key problem.
- Display count is updated in the UI every 30 seconds by reading from Redis.

**Slow Path (accurate, authoritative count):**
- Every view event published to Pub/Sub → Dataflow pipeline
- Dataflow deduplicates: same user + same video + within 24h = 1 unique view
- Bot detection ML model scores each event; scores below threshold are excluded
- Authoritative count stored in BigQuery + written back to Spanner/Bigtable every 5 minutes
- Ad revenue calculated from authoritative count only

**HyperLogLog for unique viewers:**
- `PFADD unique_viewers:<video_id> <user_id>` — tracks unique viewers with ~1% error
- Uses ~12 KB of RAM regardless of cardinality (vs. gigabytes for exact HashSet)
- `PFCOUNT unique_viewers:<video_id>` returns estimated unique viewer count

**The "301 problem" solution**: Display the fast-path count with a note that it's approximate. The UI shows "1.2M views" not "1,234,567 views" — the imprecision is hidden by rounding.

---

### Q5: "How does YouTube's CDN work and how do you ensure fast video start?"

**Answer:**

**CDN Architecture:**
Three-tier hierarchy:
1. **Colossus/GFS (Origin)**: All video segments stored here. Expensive but authoritative.
2. **Super PoPs** (~25 globally, at Google's data centers): Cache popular content, serve regional edge PoPs.
3. **Edge PoPs** (200+ globally, in ISP facilities): Serve end users, highest cache hit rate.

**Cache Hit Hierarchy:**
- User requests segment → Edge PoP (cache hit ~95%) → 5ms response
- Edge PoP cache miss → Super PoP (cache hit ~80%) → ~15ms response
- Super PoP cache miss → Origin (Colossus) → ~100ms + transfer time

**Fast Video Start (< 2 seconds):**
1. **Pre-warmed cache**: When video starts trending (>10K views/minute), proactively push first 30 seconds of segments to all major edge PoPs.
2. **Anycast routing**: User's DNS lookup routes to nearest healthy edge PoP (Google's global Anycast network ensures geographic proximity).
3. **Low-resolution first**: ABR player starts at 360p on the very first segment (guaranteed to load in < 1 second on most connections), then ramps up quality. User sees video start immediately, quality improves within 10 seconds.
4. **HTTP/2 multiplexing**: The manifest + first 3 segment requests are multiplexed in a single connection, eliminating 3 RTTs of connection setup.
5. **QUIC protocol**: YouTube has switched to QUIC (built on UDP) for segment delivery. 0-RTT connection resumption means returning viewers skip the TLS handshake.

---

### Q6: "How do you design YouTube search?"

**Answer:**
YouTube search has two stages: **indexing** (async, at upload time) and **serving** (sync, at query time).

**Indexing Pipeline:**
1. Video published → Pub/Sub event → Search Indexer consumer
2. Indexer fetches video metadata from Bigtable + transcribed captions from captioning service
3. Creates Elasticsearch document: `{ title (weighted 3x), description (1x), tags (2x), captions (0.5x), channel_name (2x) }`
4. Indexed within ~10 minutes of publication (can be slower for long caption transcription)
5. Periodic re-index for quality score updates (view count, click-through rate, watch time)

**Query Serving:**
1. User query → Query Understanding Service: spelling correction, entity recognition, intent classification, language detection
2. Elasticsearch BM25 full-text query across indexed fields
3. Re-ranking with additional features:
   - Video quality score (historical CTR × watch time ratio)
   - Personalization boost from user's watch history
   - Freshness boost for time-sensitive queries ("news", "breaking", "today")
   - Channel authority score
4. Policy filter: remove explicitly demonetized, age-restricted (for logged-out users), or geo-blocked content
5. Return top 20 results with pagination token

**Key metrics for search quality:**
- Did user click a result? (Click-through rate)
- Did user watch > 50% after clicking? (Watch satisfaction)
- Did user come back to search after clicking? (Bad signal — result wasn't satisfying)

---

### Q7: "How would you design a scalable comment system for YouTube?"

**Answer:**
Comments have two very different access patterns: write (rare per-video, aggregate high) and read (very common, every video view loads comments).

**Write Path:**
1. User posts comment → HTTP POST to Comment Service
2. **Spam filter** (ML model, < 50ms): Score comment for spam probability. If score > threshold, soft-delete before inserting.
3. Write to **Spanner** (globally consistent, handles relational structure of threads): `INSERT INTO comments (video_id, author_id, text, parent_comment_id, created_at)`
4. Publish `comment.created` event to Pub/Sub → Notification Service (notify video creator, notify parent comment author)
5. Background job: Update `comment_count` in video metadata (approximate, eventually consistent)

**Read Path (optimized):**
1. Top comments for a video are pre-ranked by a background job every 30 minutes
2. Top-200 comment IDs stored in Bigtable: `Key: video_id → Value: [comment_id_1, comment_id_2, ...]`
3. On video page load: Fetch top 20 comment IDs (1 Bigtable read) → Batch fetch 20 comment documents (1 Spanner batch read)
4. Subsequent pages (scroll down): Cursor-based pagination from Spanner, `WHERE created_at < cursor ORDER BY created_at DESC`
5. Reply count per comment: stored in Bigtable, updated asynchronously

**Comment Ranking ("Top Comments"):**
- Wilson score: confidence-adjusted like rate. A comment with 1000 likes and 100 dislikes ranks lower than one with 200 likes and 2 dislikes.
- Reply count: high reply count = discussion happening = more interesting
- Creator heart: manually hearted comments by the creator get permanent boost
- Recency: small time-decay factor prevents stale comments from dominating forever

---

### Q8: "How do you handle YouTube's storage costs?"

**Answer:**
YouTube is one of the world's most storage-intensive platforms. Cost management requires intelligent tiering.

**The Pareto Problem:**
~1% of videos receive ~99% of views. The other 99% of videos (long-tail) are rarely accessed but still must be stored forever (legal reasons, creator rights).

**Tiered Storage Strategy:**
- **Hot (Colossus SSD)**: Videos uploaded in last 30 days OR trending in last 7 days OR > 10K monthly views. ~1% of video library. Cost: $0.02/GB/month.
- **Warm (Colossus HDD)**: 100-10K monthly views, 1 month - 1 year old. ~9% of library. Cost: $0.005/GB/month.
- **Cold (Nearline)**: < 100 monthly views, > 1 year old. ~40% of library. 3-second retrieval. Cost: $0.001/GB/month.
- **Archive (Coldline)**: < 10 views/year. ~50% of library. 5-hour retrieval. Cost: $0.0004/GB/month. Only raw originals here; transcoded versions deleted and re-transcoded on demand.

**Codec efficiency:** By re-encoding popular videos from H.264 to AV1, YouTube reduces storage AND bandwidth by ~50%. For 1 EB of video at AV1 efficiency: saves 500 PB of storage = ~$500M/year at $1/GB/year. Worth the encoding cost.

**Deduplication:** User uploads of the same movie 10,000 times. Content-addressed hashing: if SHA-256 of video matches existing file, store only once. Content ID matches at frame-hash level. This saves significant storage for duplicate content.

---

### Q9: "How do you scale YouTube's recommendation system?"

**Answer:**
Recommendation is a two-phase pipeline: offline training + online serving.

**Offline Training Pipeline (runs daily):**
1. Raw data: watch events from BigQuery (user_id, video_id, watch_duration, timestamp)
2. Feature engineering (Dataflow/Apache Beam): compute per-user embedding (256-dim) and per-video embedding (256-dim) from watch history using matrix factorization
3. Train DNN (TensorFlow on Google TPUs): input = user_embedding + video_embedding + context features, output = predicted watch time
4. Evaluate on holdout set, compare to current production model
5. Shadow deploy: serve both old and new models, A/B test for 1 week
6. If new model wins (higher actual watch time in A/B test): promote to production

**Online Serving (< 100ms budget):**
1. User opens YouTube homepage → Recommendation Service called
2. **Candidate generation** (< 20ms): Fetch user's embedding vector from Bigtable. ANN (Approximate Nearest Neighbor) search using ScaNN against video embedding index. Returns ~1,000 candidate video IDs.
3. **Ranking** (< 50ms): Load 1,000 candidate feature vectors. Run through DNN (batch inference on GPU). Score each candidate.
4. **Post-processing** (< 10ms): Diversity filter (no more than 3 videos from same channel), policy filter, freshness injection.
5. Return top 20 recommendations with confidence scores.

**Key scale numbers:**
- Candidate generation: pre-computed per user every 4 hours, stored in Bigtable (no real-time computation)
- Ranking DNN: runs real-time, ~50ms per 1000 candidates on TPU hardware
- Throughput: 30,000 homepage loads/second × 1 DNN inference = 30K inferences/second → handled by fleet of TPU inference servers

---

### Q10: "What are the biggest technical challenges specific to YouTube at scale?"

**Answer:**
Five challenges that are unique to YouTube's scale:

**1. The Viral Video Problem:**
A video can go from 0 to 100M views in 24 hours (a Justin Bieber music video, a major news event). The system must handle 100,000x traffic for a single video_id in minutes. Solution: CDN caching means the first few hundred requests hit origin; after that, CDN absorbs all load. The danger is the "thundering herd" — 100M people all try to watch at the same second (e.g., Taylor Swift video drops at midnight). Mitigation: CDN pre-warming, traffic shaping at the edge, staggered release.

**2. Storage at Exabyte Scale:**
YouTube generates ~10 PB of new processed video data per day. Colossus handles this by treating storage as a cluster-level resource (not per-machine), automatically rebalancing when nodes fail. The challenge is tail latency: at 10M files read per second, 0.001% experiencing >1 second latency = 10,000 slow reads/second. Solution: hedged requests — send request to two replicas simultaneously, use whichever responds first.

**3. Content Moderation at 500 hours/minute:**
YouTube cannot humanly review every upload before publication. Solution: (a) Automated pre-publication scan: known CSAM hashes blocked before storage. (b) ML classifiers score every video for violence, nudity, hate speech in near-real-time. Low-confidence cases → human review queue. (c) Content ID: fingerprint matching against rights-holder database in minutes. (d) Community flagging: users can flag content, elevates to review queue.

**4. Global Latency with Video Continuity:**
A viewer in Vietnam must have < 2 second video start time AND seamless quality transitions. Solution: Anycast DNS routes to nearest PoP. QUIC protocol eliminates TCP slow-start. ABR algorithm handles variable bandwidth. Google's private fiber network between data centers eliminates public internet variability for cache-miss path.

**5. Creator Analytics at Scale:**
30 million+ active creators want to know: how many people watched my video in the last hour, from which countries, watched for how long, which traffic source sent them. This is a OLAP query over billions of events. Solution: Streaming pipeline (Pub/Sub → Dataflow) feeds real-time aggregates into Bigtable for "last 48 hours" queries (sub-second response). Historical queries go to BigQuery (petabyte-scale OLAP, seconds per query). Creator Studio shows real-time data from Bigtable overlaid with historical context from BigQuery.

---

*End of Case Study: Design YouTube*
*Lines: ~900+*
