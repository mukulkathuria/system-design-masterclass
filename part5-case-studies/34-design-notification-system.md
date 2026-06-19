# Design a Notification System at Scale

> **Difficulty**: Senior Engineer
> **Interview Frequency**: Very High (Facebook, LinkedIn, Slack, Amazon, Uber)
> **Core Themes**: Multi-channel delivery, fan-out, reliability, user preferences, deduplication

---

## 📋 Introduction

A notification system is the nervous system of any consumer or enterprise product. It connects services to users across channels — push notifications, email, SMS, and in-app — delivering billions of messages daily with high reliability and minimal latency.

### Real-World Scale Numbers

| Company | Daily Notifications | Channels |
|---------|-------------------|----------|
| Facebook | 10 billion+ | Push, Email, SMS, In-app |
| LinkedIn | 2 billion+ | Push, Email, In-app |
| Amazon | 500M+ transactional emails/day | Email, Push, SMS |
| Slack | Real-time, ~10M workspace messages/min | Push, Email, Desktop, In-app |
| Uber | Millions of ride notifications/day | Push, SMS, Email |

### Why Notification Systems Are Deceptively Complex

At first glance it seems simple: "just send a message." But at scale:

- **Delivery is unreliable**: APNs (Apple Push) and FCM (Google Push) return complex status codes, tokens expire, apps uninstall
- **User preferences vary**: A user who opted out of marketing emails must NEVER receive them
- **Rate limiting is essential**: Spamming users causes app uninstalls
- **Batching is required**: "50 people liked your photo" is better than 50 separate notifications
- **Timezone sensitivity**: Never wake a user at 3am with a marketing notification
- **Deduplication**: Retries must not send the same notification twice
- **Delivery tracking**: Businesses need proof of delivery, open rates, click-through rates

---

## 📝 Requirements Gathering

### Functional Requirements

**Core Notification Sending**

1. Send notifications via multiple channels:
   - Push notifications: iOS (APNs), Android (FCM)
   - Email: transactional and marketing
   - SMS: OTP, alerts, marketing
   - In-app: banner, badge, feed
2. Support multiple notification categories:
   - **Critical**: OTP, fraud alert, security — always deliver, ignore opt-outs
   - **Transactional**: Order confirmation, shipping, password reset
   - **Social**: Likes, comments, follows — batchable
   - **Marketing**: Promotions, deals — user can fully opt out
3. User preference management: users control which channels and categories they receive
4. Delivery tracking: sent, delivered, opened, clicked

**Advanced Features**

5. Rate limiting: max N notifications per user per channel per time window
6. Deduplication: do not send the same notification twice on retries
7. Scheduling: send at a specified time or at user's optimal time (smart delivery)
8. Batching: aggregate similar notifications ("John and 4 others liked your photo")
9. Priority queuing: critical messages bypass all queues
10. Template management: multi-language, personalized content

### Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Scale | 100M users, 1B notifications/day |
| Throughput | ~11,500 notifications/second average |
| Push delivery latency | < 5 seconds end-to-end |
| Email delivery latency | < 60 seconds (usually < 10s) |
| SMS delivery latency | < 30 seconds |
| Availability | 99.9% (8.7 hours downtime/year acceptable for notifications) |
| Delivery rate | > 98% for critical notifications |
| Deduplication window | 24 hours |

### Out of Scope

- SMS two-way messaging (replies)
- Chat messaging systems (separate domain)
- Video or voice notifications
- Notification analytics dashboards (separate service)

---

## 📊 Back-of-Envelope Estimation

### Traffic Estimation

```
Total users: 100 million
Daily active users (DAU): 50 million
Notifications per user per day:
  - Push:   5 notifications/day/DAU  => 250M push/day
  - Email:  2 notifications/day/user => 200M emails/day
  - SMS:    0.5/day/user             =>  50M SMS/day
  - In-app: 5/day/DAU                => 250M in-app/day
  Total:                             => ~750M/day (~1B including retries)

Peak multiplier (events, sales, incidents): 10x
Peak throughput: 750M / 86,400 * 10 = ~87,000 notifications/second at peak
Average throughput:              ~8,700 notifications/second
```

### Storage Estimation

```
Notification event record: ~1 KB
Delivery status record:    ~200 bytes

Daily storage:
  750M * 1 KB (events)    = 750 GB/day
  750M * 200 B (statuses) = 150 GB/day
  Total:                  ~900 GB/day

Monthly:  ~27 TB
Annual:   ~320 TB (with hot/cold tiering: hot 90 days, cold = S3)

User preference table:
  100M users * 500 bytes = 50 GB (fits in Redis + Postgres)

Device tokens:
  100M users * 2 devices * 200 bytes = 40 GB (Redis cache + Postgres)
```

### Bandwidth Estimation

```
Inbound API requests:
  From internal services: 8,700 req/sec * 2 KB = ~17 MB/s

Outbound to third-party providers:
  APNs (Apple):     ~3,000 push/sec  * 4 KB = ~12 MB/s
  FCM (Google):     ~2,500 push/sec  * 4 KB = ~10 MB/s
  SendGrid/SES:     ~2,300 email/sec * 50 KB = ~115 MB/s (with HTML)
  Twilio (SMS):     ~600 SMS/sec     * 500 B = ~0.3 MB/s

Total outbound: ~140 MB/s peak
```

---

## 🏗️ High Level Design (HLD)

### System Overview

```
 Internal Services (Order, Social, Auth, Marketing)
 ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
 │  Order   │  │  Social  │  │   Auth   │  │Marketing │
 │ Service  │  │ Service  │  │ Service  │  │ Platform │
 └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
      └──────────────┴──────────────┴──────────────┘
                              │
                              │ POST /notifications
                              ▼
                 ┌────────────────────────┐
                 │   Notification API     │
                 │   (REST + gRPC)        │
                 │   Rate limiting        │
                 │   Auth validation      │
                 └────────────┬───────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │   Priority Router      │
                 │   CRITICAL? --> fast   │
                 │   NORMAL? --> standard │
                 │   MARKETING? --> slow  │
                 └────────────┬───────────┘
                              │
                 ┌────────────┴────────────┐
                 │         KAFKA           │
                 │  ┌───────────────────┐  │
                 │  │ critical.notify   │  │
                 │  │ standard.notify   │  │
                 │  │ marketing.notify  │  │
                 │  └───────────────────┘  │
                 └──────────┬──────────────┘
                            │
          ┌─────────────────┼───────────────────────┐
          ▼                 ▼                        ▼
  ┌──────────────┐ ┌──────────────┐        ┌──────────────┐
  │  Preference  │ │ Deduplication│        │  Scheduler   │
  │  Filter      │ │  Service     │        │  Service     │
  │  (Redis)     │ │  (Redis)     │        │  (cron jobs) │
  └──────┬───────┘ └──────┬───────┘        └──────┬───────┘
         └────────────────┼───────────────────────┘
                          │
          ┌───────────────┼───────────────────────┐
          ▼               ▼                       ▼
  ┌──────────────┐ ┌──────────────┐     ┌──────────────────┐
  │    Push      │ │    Email     │     │      SMS         │
  │  Dispatcher  │ │  Dispatcher  │     │    Dispatcher    │
  │  (Go)        │ │  (Go)        │     │    (Go)          │
  └──────┬───────┘ └──────┬───────┘     └──────┬───────────┘
         │                │                    │
         ▼                ▼                    ▼
  ┌──────────────┐ ┌──────────────┐     ┌──────────────┐
  │ APNs  + FCM  │ │  SendGrid /  │     │   Twilio /   │
  │              │ │     SES      │     │  Vonage /    │
  │              │ │              │     │   Sinch      │
  └──────────────┘ └──────────────┘     └──────────────┘
                          │
                          ▼
                 ┌──────────────────┐
                 │ Delivery Tracker │
                 │ (Kafka consumer) │
                 │ Updates status:  │
                 │ sent/delivered/  │
                 │ opened/clicked   │
                 └──────────────────┘
```

### Notification Flow Sequence

```
Internal Service                    Notification System
      │                                    │
      │──POST /notify {userId, type, data}─►│
      │                                    │ Check rate limit (Redis)
      │                                    │ Generate notification_id
      │                                    │ Publish to Kafka
      │◄────── 202 Accepted ───────────────│
      │                                    │
      │                          ┌──────────▼──────────┐
      │                          │ Preference Filter   │
      │                          │ Is user opted in?   │
      │                          │ Which channels?     │
      │                          └──────────┬──────────┘
      │                                     │
      │                          ┌──────────▼──────────┐
      │                          │ Dedup Check (Redis) │
      │                          │ Already sent in     │
      │                          │ last 24 hours?      │
      │                          └──────────┬──────────┘
      │                                     │
      │                          ┌──────────▼──────────┐
      │                          │ Channel Dispatcher  │
      │                          │ Push / Email / SMS  │
      │                          └──────────┬──────────┘
      │                                     │
      │                          ┌──────────▼──────────┐
      │                          │ Third-party Provider│
      │                          │ APNs/FCM/SendGrid   │
      │                          └──────────┬──────────┘
      │                                     │
      │                          ┌──────────▼──────────┐
      │                          │ Update Delivery      │
      │                          │ Status in DB         │
      │                          └─────────────────────┘
```

---

## 🔍 Deep Dive

### 1. Priority Queue System

Not all notifications are equal. A fraud alert must arrive in seconds. A marketing email can wait:

```
┌──────────────────────────────────────────────────────────────────┐
│                 KAFKA PRIORITY TOPIC DESIGN                      │
│                                                                  │
│  Topic: notifications.critical    (1 partition per shard)       │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  OTP codes, fraud alerts, security notifications           │ │
│  │  Consumer: 50 workers, no batching, immediate delivery     │ │
│  │  SLA: < 5 seconds                                          │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  Topic: notifications.standard    (50 partitions)               │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Order confirmations, shipping, password reset             │ │
│  │  Consumer: 200 workers, micro-batching (1 second window)   │ │
│  │  SLA: < 30 seconds                                         │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  Topic: notifications.marketing   (100 partitions)              │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Deals, promotions, newsletters                            │ │
│  │  Consumer: 100 workers, large batching (send in windows)   │ │
│  │  SLA: < 15 minutes (can be delayed for timezone)           │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  Note: critical topic consumers get higher CPU priority         │
│  on Kubernetes (higher resource requests + priority class)      │
└──────────────────────────────────────────────────────────────────┘
```

### 2. User Preference Service

User preferences must be checked for EVERY notification. It must be fast:

```
┌──────────────────────────────────────────────────────────────────┐
│                  USER PREFERENCE ARCHITECTURE                    │
│                                                                  │
│  STORAGE LAYERS:                                                 │
│                                                                  │
│  L1: Redis Cache (< 1ms lookup)                                 │
│  Key: "prefs:{user_id}"                                         │
│  Value: {                                                        │
│    "push": {                                                     │
│      "marketing": false,                                         │
│      "social": true,                                            │
│      "critical": true,     // cannot be turned off              │
│      "transactional": true                                       │
│    },                                                            │
│    "email": {                                                    │
│      "marketing": true,                                          │
│      "social": false,                                           │
│      "critical": true,                                           │
│      "daily_digest": true                                        │
│    },                                                            │
│    "sms": {                                                      │
│      "critical": true,                                           │
│      "marketing": false                                          │
│    },                                                            │
│    "quiet_hours": {                                              │
│      "enabled": true,                                            │
│      "start": "22:00",                                          │
│      "end": "08:00",                                            │
│      "timezone": "America/New_York"                              │
│    }                                                             │
│  }                                                               │
│  TTL: 1 hour (after which re-fetch from DB)                     │
│                                                                  │
│  L2: PostgreSQL (source of truth)                               │
│  Updated when user changes settings in app                      │
│  Cache invalidated on update                                     │
│                                                                  │
│  Cache miss rate target: < 5% (users check prefs infrequently)  │
└──────────────────────────────────────────────────────────────────┘
```

### 3. Deduplication Service

When workers retry failed deliveries, we must not send duplicate notifications:

```
┌──────────────────────────────────────────────────────────────────┐
│                  DEDUPLICATION DESIGN                            │
│                                                                  │
│  Every notification has a notification_id (UUID)                │
│  Every delivery attempt stores:                                  │
│  Key: "notif:sent:{user_id}:{notification_id}"                 │
│  Value: "1"                                                      │
│  TTL: 24 hours                                                   │
│                                                                  │
│  Before sending:                                                 │
│  1. SETNX notif:sent:{user_id}:{notification_id} "1" EX 86400  │
│  2. If returned 0 (key existed): SKIP, already sent            │
│  3. If returned 1 (key created): PROCEED with sending          │
│                                                                  │
│  For event-based dedup (e.g., "liked your photo"):              │
│  Key: "notif:dedup:{user_id}:{event_type}:{resource_id}"       │
│  Value: "1"                                                      │
│  TTL: 5 minutes (batch window)                                   │
│                                                                  │
│  This allows batching:                                           │
│  - Event 1: John liked photo_123 --> set dedup key, send later  │
│  - Event 2: Jane liked photo_123 --> key exists, add to batch   │
│  - Event 3: Mike liked photo_123 --> key exists, add to batch   │
│  - Timer fires: "John, Jane, Mike liked your photo" -- SEND     │
└──────────────────────────────────────────────────────────────────┘
```

### 4. Device Token Management

Push notifications require device tokens. These expire, rotate, and are invalidated when users reinstall apps:

```
┌──────────────────────────────────────────────────────────────────┐
│                   DEVICE TOKEN LIFECYCLE                         │
│                                                                  │
│  App Install / Refresh:                                          │
│  Device --> App --> Your Server: "My token is XYZ_NEW"         │
│  Server: INSERT or UPDATE device_tokens SET token = 'XYZ_NEW'   │
│          WHERE user_id = X AND platform = 'ios'                 │
│                                                                  │
│  Token Invalidation (when APNs/FCM rejects):                    │
│                                                                  │
│  APNs Error Response:                                            │
│  {                                                               │
│    "reason": "BadDeviceToken",  --> token is invalid, delete    │
│    "reason": "Unregistered",    --> user uninstalled app, delete │
│    "reason": "ExpiredToken",    --> refresh token               │
│  }                                                               │
│                                                                  │
│  FCM Error Response:                                             │
│  {                                                               │
│    "error": "NotRegistered",    --> delete token                │
│    "error": "InvalidRegistration" --> delete token              │
│  }                                                               │
│                                                                  │
│  Our flow:                                                       │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Send push to APNs/FCM                                    │   │
│  │            │                                             │   │
│  │   Success  │   Token Error                              │   │
│  │     │      │        │                                   │   │
│  │     │      ▼        ▼                                   │   │
│  │     │   Mark sent   Delete token from DB               │   │
│  │     ▼   in tracker  Publish token_invalidated event     │   │
│  │  Update delivery    (other services stop using it)      │   │
│  │  status to sent                                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  Token Storage:                                                  │
│  - PostgreSQL (primary): user_id, platform, token, created_at   │
│  - Redis (cache): user_id --> [list of tokens]                  │
│  - One user can have multiple devices (phone + tablet)          │
└──────────────────────────────────────────────────────────────────┘
```

### 5. The Batching Problem

Sending "John liked your photo" 50 times is terrible UX. We want "John and 49 others liked your photo":

```
┌──────────────────────────────────────────────────────────────────┐
│                  NOTIFICATION BATCHING SYSTEM                    │
│                                                                  │
│  APPROACH: Time-window batching with Redis sorted sets           │
│                                                                  │
│  When "like" event arrives for photo_123 owned by user_456:     │
│                                                                  │
│  1. Add to batch:                                                │
│     ZADD batch:like:user_456:photo_123                          │
│           {score=timestamp, member=liker_user_id}               │
│                                                                  │
│  2. Schedule aggregated notification (if not scheduled):         │
│     SETNX schedule:like:user_456:photo_123 "1" EX 30            │
│     If returned 1: schedule a job to run in 30 seconds          │
│                                                                  │
│  3. After 30 seconds, batch job fires:                          │
│     ZRANGE batch:like:user_456:photo_123 0 -1                   │
│     Returns: [john_id, jane_id, mike_id, ...]                   │
│                                                                  │
│  4. Build notification message:                                  │
│     1 liker:  "John liked your photo"                            │
│     2 likers: "John and Jane liked your photo"                  │
│     3 likers: "John, Jane and Mike liked your photo"            │
│     5+ likers: "John and 4 others liked your photo"             │
│                                                                  │
│  5. Send single push notification                                │
│                                                                  │
│  6. Clean up Redis keys                                          │
│                                                                  │
│  Result: 50 events --> 1 notification                            │
└──────────────────────────────────────────────────────────────────┘
```

### 6. Timezone and Smart Delivery

```
┌──────────────────────────────────────────────────────────────────┐
│                  TIMEZONE HANDLING                               │
│                                                                  │
│  User Profile has timezone (from device or self-declared)        │
│                                                                  │
│  QUIET HOURS enforcement:                                        │
│  - Marketing notification scheduled for 14:00 UTC               │
│  - User timezone: America/New_York (UTC-4)                      │
│  - Local time for user: 10:00 AM -- OK to send                  │
│                                                                  │
│  - User timezone: Asia/Tokyo (UTC+9)                            │
│  - Local time for user: 23:00 -- QUIET HOURS                    │
│  - Action: Delay delivery until 08:00 Tokyo time               │
│                                                                  │
│  IMPLEMENTATION:                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ When notification arrives:                               │   │
│  │ 1. Lookup user timezone from preference store           │   │
│  │ 2. Convert intended send time to local time             │   │
│  │ 3. If local time falls in quiet hours (22:00-08:00):    │   │
│  │    Compute next valid send time (next 08:00 local)      │   │
│  │    Schedule: INSERT INTO scheduled_notifications        │   │
│  │              (send_at = next_valid_utc_time)            │   │
│  │ 4. Otherwise: send immediately                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  SMART DELIVERY (optional):                                      │
│  ML model predicts when a specific user is most likely to        │
│  open an app (based on historical open times)                   │
│  Uses: historical engagement data, day of week, time of day     │
│  LinkedIn uses this for connection request notifications         │
└──────────────────────────────────────────────────────────────────┘
```

### 7. Email Deliverability

Email is not just "send and forget." Deliverability is complex:

```
┌──────────────────────────────────────────────────────────────────┐
│                  EMAIL DELIVERABILITY SYSTEM                     │
│                                                                  │
│  DNS RECORDS (mandatory for reputation):                         │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ SPF Record: "v=spf1 include:sendgrid.net ~all"           │   │
│  │   Tells receivers: only these servers can send our email  │   │
│  │                                                           │   │
│  │ DKIM: DomainKeys Identified Mail                         │   │
│  │   Cryptographic signature on outgoing emails             │   │
│  │   Private key signs email, public key in DNS TXT record  │   │
│  │   Receivers verify signature = not tampered in transit   │   │
│  │                                                           │   │
│  │ DMARC: "v=DMARC1; p=reject; rua=mailto:dmarc@co.com"    │   │
│  │   Policy: what to do if SPF/DKIM fail (quarantine/reject)│   │
│  │   Reporting: get reports on authentication failures      │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  BOUNCE HANDLING:                                                │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Hard Bounce: email address does not exist                │   │
│  │   Action: immediately mark email as invalid, NEVER retry │   │
│  │   Storage: suppress_list table                           │   │
│  │                                                           │   │
│  │ Soft Bounce: mailbox full, server temporarily down       │   │
│  │   Action: retry 3 times over 24 hours, then mark failed  │   │
│  │                                                           │   │
│  │ Spam Complaint: user marks as spam (JUNK)                │   │
│  │   Action: immediately unsubscribe from marketing         │   │
│  │   Never send marketing email to them again               │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  SENDING POOLS:                                                  │
│  Transactional pool: dedicated IPs for order/auth emails        │
│  Marketing pool: separate IPs for promotions                    │
│  Reason: spam complaints on marketing do not affect delivery    │
│  of critical transactional emails                               │
└──────────────────────────────────────────────────────────────────┘
```

### 8. Delivery Tracking

```
┌──────────────────────────────────────────────────────────────────┐
│                   DELIVERY STATUS TRACKING                       │
│                                                                  │
│  Push (FCM/APNs):                                               │
│  sent --> [no delivery receipt from APNs*]                      │
│  * APNs does not confirm delivery to device                     │
│  * Use silent push to get read receipt via API call             │
│                                                                  │
│  Email (SendGrid webhook):                                       │
│  sent --> delivered (SMTP accepted)                             │
│        --> opened (1x1 tracking pixel loaded)                   │
│        --> clicked (redirect link tracking)                     │
│        --> bounced / spam_reported                               │
│                                                                  │
│  SMS (Twilio callback):                                          │
│  sent --> delivered (carrier DLR)                               │
│        --> failed (invalid number, carrier block)               │
│                                                                  │
│  Status stored in: notification_events table                    │
│  Real-time updates via webhook from providers                   │
│                                                                  │
│  TRACKING PIXEL (email opens):                                  │
│  <img src="https://notify.co/track/open/{notification_id}/pixel.png" width="1" height="1">
│  When email client loads this image --> we log "opened"         │
│  Privacy modes (Apple MPP) may pre-fetch this: inflates rates  │
└──────────────────────────────────────────────────────────────────┘
```

### 9. Rate Limiting

```
┌──────────────────────────────────────────────────────────────────┐
│                  RATE LIMITING DESIGN                            │
│                                                                  │
│  Per-user, per-channel, per-category limits:                     │
│                                                                  │
│  Redis key: "rate:{user_id}:{channel}:{category}:{window}"      │
│  Value: count                                                    │
│  TTL: window duration                                            │
│                                                                  │
│  Example limits:                                                 │
│  - Marketing push:  max 3/day, max 10/week                      │
│  - Marketing email: max 1/day, max 3/week                       │
│  - Social push:     max 20/day                                  │
│  - Critical:        unlimited (but deduplicate)                 │
│  - SMS OTP:         max 5/10min (anti-abuse)                    │
│                                                                  │
│  Check before sending:                                           │
│  count = INCR rate:{user}:{channel}:{cat}:{today}               │
│  EXPIRE rate:{user}:{channel}:{cat}:{today} 86400               │
│  if count > limit: DROP notification, log to analytics           │
│                                                                  │
│  Per-service limits (prevent any service from flooding):        │
│  - Each internal service has a quota (token bucket)             │
│  - Marketing service: max 1M notifications/hour                 │
│  - Social service: max 5M notifications/hour                    │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🗄️ Data Model

```sql
-- Users and their notification preferences
CREATE TABLE notification_preferences (
  user_id       UUID PRIMARY KEY,
  push_enabled  BOOLEAN DEFAULT true,
  email_enabled BOOLEAN DEFAULT true,
  sms_enabled   BOOLEAN DEFAULT false,
  -- Category preferences (stored as JSONB for flexibility)
  push_prefs    JSONB DEFAULT '{"marketing":true,"social":true,"critical":true}',
  email_prefs   JSONB DEFAULT '{"marketing":true,"social":false,"critical":true}',
  sms_prefs     JSONB DEFAULT '{"critical":true,"marketing":false}',
  -- Quiet hours
  quiet_hours_enabled   BOOLEAN DEFAULT true,
  quiet_hours_start     TIME DEFAULT '22:00',
  quiet_hours_end       TIME DEFAULT '08:00',
  user_timezone         VARCHAR(50) DEFAULT 'UTC',
  updated_at            TIMESTAMPTZ DEFAULT NOW()
);

-- Device tokens for push notifications
CREATE TABLE device_tokens (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       UUID NOT NULL,
  platform      VARCHAR(10) NOT NULL CHECK (platform IN ('ios', 'android', 'web')),
  token         TEXT NOT NULL,
  device_name   VARCHAR(100),
  app_version   VARCHAR(20),
  is_active     BOOLEAN DEFAULT true,
  last_used_at  TIMESTAMPTZ DEFAULT NOW(),
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(platform, token)
);
CREATE INDEX idx_device_tokens_user ON device_tokens(user_id) WHERE is_active = true;

-- Notification records (what was sent)
CREATE TABLE notifications (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id          UUID NOT NULL,
  source_service   VARCHAR(50) NOT NULL,   -- 'order_service', 'social_service'
  category         VARCHAR(30) NOT NULL,   -- 'critical', 'transactional', 'social', 'marketing'
  channel          VARCHAR(20) NOT NULL,   -- 'push', 'email', 'sms', 'in_app'
  title            TEXT,
  body             TEXT NOT NULL,
  data             JSONB,                  -- custom payload for deep-linking
  template_id      UUID,
  idempotency_key  VARCHAR(255) UNIQUE,    -- prevent duplicate sends
  status           VARCHAR(20) NOT NULL DEFAULT 'pending',
  priority         VARCHAR(10) NOT NULL DEFAULT 'normal',
  scheduled_at     TIMESTAMPTZ,           -- NULL = send now
  created_at       TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_notifications_user ON notifications(user_id, created_at DESC);
CREATE INDEX idx_notifications_pending ON notifications(status, scheduled_at)
  WHERE status = 'pending';

-- Delivery events (tracking)
CREATE TABLE notification_events (
  id              BIGSERIAL PRIMARY KEY,
  notification_id UUID NOT NULL REFERENCES notifications(id),
  event_type      VARCHAR(30) NOT NULL,  -- 'sent', 'delivered', 'opened', 'clicked', 'bounced', 'failed'
  provider        VARCHAR(30),           -- 'apns', 'fcm', 'sendgrid', 'twilio'
  provider_msg_id VARCHAR(200),          -- external reference ID
  metadata        JSONB,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Email suppression list (bounced/unsubscribed emails)
CREATE TABLE email_suppressions (
  email           VARCHAR(255) PRIMARY KEY,
  reason          VARCHAR(30) NOT NULL,  -- 'hard_bounce', 'spam_complaint', 'unsubscribed'
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Templates (multi-language notification content)
CREATE TABLE notification_templates (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name        VARCHAR(100) NOT NULL UNIQUE,
  channel     VARCHAR(20) NOT NULL,
  language    CHAR(5) NOT NULL DEFAULT 'en',
  subject     TEXT,             -- for email
  body        TEXT NOT NULL,    -- with {{variable}} placeholders
  html_body   TEXT,             -- for email HTML version
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  updated_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Scheduled notifications
CREATE TABLE scheduled_notifications (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  notification_id UUID REFERENCES notifications(id),
  scheduled_at    TIMESTAMPTZ NOT NULL,
  status          VARCHAR(20) DEFAULT 'pending',
  processed_at    TIMESTAMPTZ
);
CREATE INDEX idx_scheduled_send_at ON scheduled_notifications(scheduled_at)
  WHERE status = 'pending';
```

---

## 🌐 API Design

### Send Notification (Internal API)

```
POST /v1/notifications
Authorization: Bearer internal-service-token
Idempotency-Key: <unique UUID>

Request Body:
{
  "user_id": "usr_abc123",
  "category": "transactional",
  "priority": "high",
  "channels": ["push", "email"],  // or "auto" to let system decide
  "template_id": "order_confirmed",
  "template_data": {
    "order_id": "ORD-789",
    "amount": "$45.99",
    "estimated_delivery": "Dec 15"
  },
  // OR send raw content:
  "title": "Your order is confirmed!",
  "body": "Order #789 is confirmed. Estimated delivery: Dec 15.",
  "data": {
    "deep_link": "myapp://orders/789",
    "order_id": "789"
  },
  "scheduled_at": null  // null = send now; ISO8601 for future
}

Response 202 Accepted:
{
  "notification_id": "notif_xyz789",
  "status": "queued",
  "estimated_delivery": {
    "push": "< 5 seconds",
    "email": "< 60 seconds"
  }
}
```

### Get Notification Status

```
GET /v1/notifications/{notification_id}
Authorization: Bearer internal-service-token

Response 200 OK:
{
  "id": "notif_xyz789",
  "user_id": "usr_abc123",
  "status": "delivered",
  "channels": {
    "push": {
      "status": "delivered",
      "sent_at": "2024-01-15T10:30:05Z",
      "delivered_at": "2024-01-15T10:30:07Z"
    },
    "email": {
      "status": "opened",
      "sent_at": "2024-01-15T10:30:10Z",
      "delivered_at": "2024-01-15T10:30:12Z",
      "opened_at": "2024-01-15T10:35:00Z"
    }
  }
}
```

### Update User Preferences (User-facing API)

```
PUT /v1/users/{user_id}/notification-preferences
Authorization: Bearer user-token

Request Body:
{
  "push": {
    "marketing": false,
    "social": true,
    "transactional": true
  },
  "email": {
    "marketing": true,
    "daily_digest": true,
    "social": false
  },
  "quiet_hours": {
    "enabled": true,
    "start": "22:00",
    "end": "08:00",
    "timezone": "America/Chicago"
  }
}

Response 200 OK:
{
  "updated": true,
  "preferences": { ... }
}
```

### Batch Send (Marketing Campaigns)

```
POST /v1/notifications/batch
Authorization: Bearer internal-service-token
Content-Type: application/json

Request Body:
{
  "segment": {
    "type": "sql",
    "query": "SELECT user_id FROM users WHERE last_purchase > '2024-01-01'"
  },
  // OR
  "segment": {
    "type": "user_ids",
    "ids": ["usr_1", "usr_2", "usr_3", "..."]
  },
  "category": "marketing",
  "channel": "email",
  "template_id": "black_friday_sale",
  "send_at": "2024-11-29T10:00:00-05:00",  // respect user timezones
  "respect_quiet_hours": true
}

Response 202 Accepted:
{
  "campaign_id": "campaign_bfriday_2024",
  "estimated_recipients": 2500000,
  "estimated_send_duration_minutes": 45,
  "status": "scheduled"
}
```

---

## 📈 Scale Deep Dive

### Current to 10x Load (10B notifications/day)

```
Current: 8,700/sec average, 87,000/sec peak
10x:     87,000/sec average, 870,000/sec peak

Kafka:
  Current: 150 partitions total
  10x: Scale to 1,500 partitions
  Partition by user_id hash for ordering guarantees
  Add more brokers (from 12 to 120 Kafka brokers)

Dispatchers (stateless, horizontally scalable):
  Push dispatcher: scale from 50 to 500 instances
  Email dispatcher: scale from 30 to 300 instances
  SMS dispatcher: scale from 10 to 100 instances

Third-party rate limits (the actual bottleneck):
  FCM: no published limit but best practice < 600,000/min
  APNs: ~600,000 connections, ~100M notifications/hour
  SendGrid: rate limit is configurable, purchase higher tier
  Twilio: rate limit by country, purchase higher throughput

Solution: Multiple provider accounts + load balance across them
  - Primary FCM account + backup Firebase project
  - Primary SendGrid + secondary AWS SES as fallback
  - Multiple Twilio accounts for different geographies
```

### 10x to 100x Load (100B notifications/day)

```
100B notifications/day = 1.15M notifications/second peak

Changes required:

1. Dedicated notification infrastructure:
   ┌──────────────────────────────────────────────────────────┐
   │ Region-specific Kafka clusters                           │
   │   US-EAST: notifications for US users                   │
   │   EU-WEST: notifications for EU users (GDPR)            │
   │   AP-SOUTH: notifications for Asia-Pacific users        │
   │                                                          │
   │ Each region has:                                         │
   │   - 500+ Kafka brokers                                   │
   │   - 10,000+ dispatcher instances (Kubernetes)           │
   │   - Regional provider accounts (local numbers for SMS)  │
   └──────────────────────────────────────────────────────────┘

2. Direct APNs/FCM connections (bypass aggregator overhead):
   - Maintain persistent HTTP/2 connections to APNs
     (APNs supports concurrent streams on single connection)
   - Connection pool: 1,000 concurrent APNs connections
   - Each connection handles 1,000 concurrent streams
   - Total capacity: 1M concurrent push requests

3. Email infrastructure (at Facebook scale):
   - Self-hosted SMTP infrastructure (postfix + haraka)
   - Own IP pool: 10,000+ sending IPs (rotate to protect reputation)
   - Direct peering with major ISPs (Gmail, Outlook, Yahoo)
   - Feedback loops registered with all major ISPs

4. Write-through cache for preferences:
   - Preferences cached in Redis Cluster (1,000 nodes)
   - Write-through: update Redis first, then async to DB
   - Cache hit rate: > 99.9% (preferences rarely change)

5. Smart batching at ingestion:
   - Batch similar events before even entering Kafka
   - Window: 100ms for social events
   - Reduces Kafka write volume 10x for social notifications
```

### Handling Third-Party Provider Failures

```
┌──────────────────────────────────────────────────────────────────┐
│              PROVIDER FAILURE HANDLING                           │
│                                                                  │
│  Primary: FCM (Google Firebase)                                 │
│  Fallback: Direct Android Push via WebPush Protocol             │
│                                                                  │
│  Circuit Breaker Pattern:                                        │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  CLOSED state (normal):                                  │   │
│  │    All requests go to primary provider                   │   │
│  │    Track failure rate in 60-second window                │   │
│  │                                                           │   │
│  │  OPEN state (> 20% failure rate):                       │   │
│  │    Route ALL requests to fallback provider               │   │
│  │    Set timer: try primary again in 30 seconds            │   │
│  │                                                           │   │
│  │  HALF-OPEN state (after timer):                          │   │
│  │    Send 10% of requests to primary                       │   │
│  │    If success rate > 90%, CLOSE circuit                 │   │
│  │    If still failing, OPEN again                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  For critical notifications:                                     │
│    Send via ALL available providers simultaneously               │
│    First success wins, dedup prevents multiple deliveries       │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🌍 Real-World Architecture

### How Facebook Sends 10B+ Notifications/Day

Facebook's notification system (circa 2021-2024):

- **Fan-out service**: When an action occurs (post, like, comment), a fan-out service determines which users should be notified and creates individual notification events
- **Notification Aggregator**: Aggregates similar notifications within time windows before sending — this is critical for reducing volume
- **Courier**: Facebook's internal notification delivery service, built on top of Push, Email, SMS channels with custom internal infrastructure
- **Push gateway**: Facebook maintains direct persistent connections to APNs and FCM at massive scale, with their own connection management layer
- **Mercury**: Facebook's internal protocol for real-time message delivery to mobile apps (used for in-app notifications)

```
Facebook Notification Architecture (Simplified):
┌────────────────────────────────────────────────────────────────┐
│  Social Graph Event (user A liked user B's post)              │
│           │                                                    │
│           ▼                                                    │
│  Fan-out Service                                               │
│  (who needs to know about this?)                               │
│  --> Notification Aggregator (batch likes, comments)           │
│           │                                                    │
│           ▼                                                    │
│  Notification Router                                           │
│  (which channel? what priority?)                               │
│           │                                                    │
│   ┌───────┼────────────────────────────┐                      │
│   ▼       ▼                            ▼                      │
│  Push   Email                      In-App                     │
│  GW     System                     (Mercury real-time)        │
└────────────────────────────────────────────────────────────────┘
```

### How Slack Handles Notification Preferences

Slack has extremely granular notification preferences:

- Per-channel preferences (mute specific channels)
- Keyword notifications (notify me any time "my-project" is mentioned)
- Do Not Disturb scheduling
- Mobile vs desktop notification splitting (notify mobile only if desktop is inactive)
- Notification schedule (work hours only)

Implementation: Slack stores preferences in a hierarchical structure. Workspace default → channel override → personal override. The notification decision tree evaluates each level before sending. Active presence detection: if you are active on desktop, Slack delays mobile push by 30 seconds to avoid redundant notifications.

### How Amazon Sends Transactional Emails

Amazon sends hundreds of millions of transactional emails per day using AWS SES:

- **SES (Simple Email Service)**: Their own email infrastructure, now offered as a product
- **Dedicated sending pools**: Order confirmations use different IPs from marketing
- **Configuration sets**: Track opens, clicks, bounces per email category
- **Suppression lists**: Global and account-level suppression for bounces and complaints
- **Sending rate**: Gradually increased (IP warming) from 1/sec to 1M/sec over months

---

## ⚖️ Trade-offs Discussed

| Decision | Option A | Option B | Chosen | Reason |
|----------|----------|----------|--------|--------|
| Preference storage | DB-only | Redis + DB | **Redis + DB** | Preferences checked on EVERY notification; DB too slow |
| Batching window | 30 seconds | 5 minutes | **30 seconds** | Balance freshness vs batching; users expect near-real-time |
| Push library | Self-built | SendGrid/Firebase SDK | **Self-built** for scale, **SDK** for start | SDKs add latency and cost at 10B/day scale |
| SMS provider | Single (Twilio) | Multi-provider | **Multi-provider** | Delivery rates vary by country; redundancy for reliability |
| Kafka vs SQS | Kafka | AWS SQS | **Kafka** | Replay, partitioning by user, dead letter queue features |
| Email open tracking | Tracking pixel | No tracking | **Tracking pixel** | Business requirement for marketing metrics |
| Critical notification opt-out | Allowed | Not allowed | **Not allowed** | Fraud alerts and OTPs must always reach users |
| Device token storage | Redis only | Redis + PostgreSQL | **Redis + PostgreSQL** | Redis is cache; PostgreSQL is source of truth for recovery |

---

## 🤖 AGENT DISCUSSION

**Junior Engineer (J) and Senior Engineer (S)**

---

**J: Why do we use Kafka instead of a simple database queue (polling the DB)?**

**S**: Database polling is an anti-pattern for high-throughput messaging. At 87,000 notifications/second, you would need thousands of workers all polling the same table — creating enormous read load, lock contention, and complexity around "who picks up which row." Kafka is purpose-built for this: producers write at high throughput, consumers pull in parallel with consumer groups, each partition is processed by exactly one consumer so there is no contention. Kafka also gives us replay: if the email dispatcher crashes and we want to re-process the last hour of notifications, we just reset the consumer offset. You cannot do that with a DELETE-based queue. Finally, Kafka's partitioning lets us guarantee that notifications for the same user always go to the same consumer, enabling user-level ordering guarantees.

---

**J: What happens if APNs is down? How do we handle provider outages?**

**S**: We implement the circuit breaker pattern at the provider level. When APNs starts returning errors at a rate above our threshold (say, 20% error rate in a 60-second window), we open the circuit — stop sending to APNs and either (a) queue notifications in a retry buffer or (b) fall back to a different delivery method. For iOS, the fallback options are limited (no APNs = no push), so we might fall back to sending an email or SMS for critical notifications. For Android, we can try FCM and also WebPush as a backup. For non-critical notifications during an outage, we just hold them in the retry queue and send when APNs recovers. The key is: track APNs errors at the token level AND at the aggregate level so we can distinguish "this user's token is bad" from "APNs is having an outage."

---

**J: Why do we need deduplication if Kafka guarantees at-least-once delivery? Can't we rely on idempotency at the API level?**

**S**: Kafka guarantees at-least-once delivery to our consumers — but OUR CONSUMERS then send to APNs/FCM/SendGrid, which have their own retry logic. The duplication can happen at multiple points: (1) Our dispatcher successfully sends to APNs but crashes before committing the Kafka offset — Kafka re-delivers, dispatcher tries to send again. (2) APNs accepts the push but returns a timeout error — our dispatcher retries, APNs might deliver twice. (3) Upstream services call our notification API twice with the same content (their bug). Idempotency keys at the API level prevent case 3. Our Redis deduplication key prevents cases 1 and 2. The combination gives us exactly-once semantics from end to end. The cost of a duplicate notification (annoyed user, support complaint) outweighs the cost of Redis storage for dedup keys.

---

**J: How do you handle a user who has 5 devices — will they get 5 push notifications?**

**S**: By default, yes — we send to all active device tokens for the user. This is actually desired behavior in many cases: if you have an iPhone and an iPad, you want the notification on both. However, we can apply smart delivery logic: (1) If we see an "active session" signal from one device (the app is open), do not send push to other devices for that notification. (2) If the user dismisses the notification on one device, use Apple's notification collapsing (APNs `apns-collapse-id` header) to remove it from other devices. (3) For notification deduplication across devices: we use the notification_id as the `apns-collapse-id`, so if APNs delivers to both devices, the second delivery replaces the first — user sees only one notification on each device but it does not show up twice on the same device. Slack does this elegantly: if you read a message on desktop, the mobile badge count clears within seconds.

---

**J: What is the difference between a hard bounce and a soft bounce for email?**

**S**: A hard bounce means the email address is permanently invalid — the domain does not exist, or the mailbox does not exist on that domain. Example: sending to "user@nonexistent-domain.com". Action: immediately add to suppression list, NEVER send to this address again. A soft bounce is temporary — the mailbox exists but is temporarily unable to receive: mailbox is full, the recipient's mail server is down, message too large. Action: retry 3-5 times over 24-48 hours, then give up. If the same address soft bounces 3 times in a month, treat it as a hard bounce. Why does this matter? Email service providers (ESPs) track your bounce rate. If your bounce rate exceeds 5%, your sending reputation drops, and Gmail and Outlook start routing your emails to spam — affecting ALL your emails, even legitimate transactional ones. So aggressively maintaining the suppression list is critical for email deliverability.

---

**J: Can you explain the batching algorithm in more detail? What data structures are used?**

**S**: The batching problem is interesting because it requires: (1) aggregating events within a time window, (2) knowing when to fire the batch, (3) doing it efficiently for millions of users. Here is the design using Redis sorted sets. When a "like" event arrives for user_456's photo_123: we do `ZADD batch:like:456:123 {timestamp} {liker_id}`. This adds the liker to a sorted set, ordered by time. Then we try `SET schedule:like:456:123 "1" EX 30 NX`. The NX flag means "only set if not exists." If it returns OK (key was created), this is the first like in this window — we schedule a batch job to fire in 30 seconds. If it returns nil (key exists), a job is already scheduled — we just added to the sorted set. When the job fires, we `ZRANGE batch:like:456:123 0 -1` to get all likers, build the message, send one notification, then `DEL batch:like:456:123`. The sorted set also lets us build "most recent 2 likers + count" (John and Jane and 3 others).

---

**J: How do SMS delivery rates vary by country and how do you handle this?**

**S**: SMS delivery is surprisingly complex internationally. In the US, A2P (Application-to-Person) SMS requires carrier registration since 2023 (10DLC campaign registration) — without it, carriers filter messages. In India, the DLT (Distributed Ledger Technology) system requires pre-registration of all SMS templates with TRAI. In China, SMS from international numbers is blocked — you need a local Chinese SMS provider. In many African countries, delivery rates can be below 80% due to network quality. Our strategy: (1) Use multiple SMS providers (Twilio for US/EU, Sinch for APAC, Vonage for Africa). Route based on destination country. (2) Implement delivery receipts (DLR) — most providers support callbacks when a message is delivered to the handset. (3) Track delivery rates by country by provider and automatically switch providers when rates drop below threshold. (4) For critical messages in low-delivery regions, send via multiple providers simultaneously. (5) For OTPs specifically: use voice call fallback if SMS delivery fails within 30 seconds.

---

**J: How do we handle the case where a user changes their email address?**

**S**: This is a common operational issue. When a user updates their email in the profile service, it publishes a `user.email_changed` event to Kafka. Our notification service consumes this event and updates the email in our notification preferences store. However, there is a window between the update and propagation where we might send to the old email. To handle this gracefully: (1) Always fetch the user's current email from a shared user cache (Redis) at send time, NOT from our local copy. (2) If we receive a bounce for an email, immediately check if the user has a newer email on file — if so, retry with the new email. (3) Use email as identifier in suppression lists carefully — if old_email is suppressed for bounces but user updates to new_email, the new email should start fresh. (4) For unsubscribe tokens in email links, use user_id + signature rather than email — this way unsubscribe still works even if email changes.

---

**J: What is the outbox pattern you mentioned, and why is it important here?**

**S**: The outbox pattern solves the dual-write problem: when a service needs to (a) save data to a database AND (b) publish an event to Kafka, how do you ensure both always happen? If you save to DB and then Kafka publish fails, your event is lost. If you publish to Kafka and then DB write fails, you published an event about something that did not happen. The outbox pattern: write the event to a separate `outbox` table in the SAME database transaction as your main data change. A background worker reads the outbox table and publishes to Kafka, then deletes (or marks) the row. Now your DB write and event publication are atomic. In the notification system context: when we mark a notification as "sent" in the DB, we also write a "delivery status updated" event to the outbox table — in the same transaction. This ensures the delivery tracking event is always published if and only if the status was truly updated.

---

**J: How do we handle timezone for a marketing campaign that needs to reach all 100M users?**

**S**: This is the "timezone fan-out" problem for campaigns. If you want to reach every user at 10am their local time, you cannot send all 100M at once — you need to spread sends across 24+ hours as local 10am rolls around the planet. Implementation: (1) When a campaign is created with "send at 10am local time," segment users by timezone. Redis sorted set: `ZADD campaign:abc {send_unix_timestamp} {user_id}`. The score is the UTC timestamp of 10am in each user's timezone. (2) A scheduler runs every minute, doing `ZRANGEBYSCORE campaign:abc {now} {now+60}` to get users whose local 10am is in the current minute. (3) Publish those users' notifications to Kafka. (4) Result: the campaign naturally spreads over 24 hours. For a 100M user campaign, this means sending ~4M per hour for 24 hours — very manageable. It also helps with deliverability: spreading email volume over time avoids triggering spam filters that flag sudden volume spikes.

---

**J: How does Apple's Mail Privacy Protection (MPP) break email open tracking?**

**S**: Apple Mail Privacy Protection (launched 2021) causes Apple Mail to pre-fetch all email images — including tracking pixels — immediately when an email arrives in the mailbox, regardless of whether the user actually opens it. This means: all Apple Mail users show "opened" in your analytics even if they never opened the email. Impact: email open rates jumped by 40-50% overnight for most companies — all fake. Solutions: (1) Stop using open rate as a primary success metric. Focus instead on click-through rate (CTR), conversion rate, and revenue per email — these metrics require actual user action and cannot be faked by prefetching. (2) Use Apple's device fingerprint to identify Apple Mail clients and flag their "opens" as potentially artificial. (3) Move to engagement-based segmentation using clicks and conversions instead of opens. (4) For A/B testing email subject lines (previously done by comparing open rates), shift to click rates as the primary metric. Companies like Klaviyo, Mailchimp, and Iterable have all updated their analytics to de-emphasize open rates post-MPP.

---

**J: What is the retry strategy for each notification channel?**

**S**: Retry strategies must be tailored to each channel's failure modes. For PUSH (FCM/APNs): most failures are permanent (bad token, user uninstalled) — only retry on server errors (500-level) or rate limits. Max 3 retries with 5-second intervals. If FCM returns `NotRegistered`, immediately delete the token — do not retry. For EMAIL: permanent failures (hard bounce) must never retry. Temporary failures (soft bounce, timeout) retry 3 times: at 5 minutes, 30 minutes, and 4 hours. If all fail, stop. For SMS: carrier delivery can be slow in some regions. Retry if we do not receive a delivery receipt within 2 minutes. Max 3 retries with 30-second intervals. For IN-APP: if the user is offline, just store the notification in the database — the app will fetch it on next open. No retry needed; the client polls or uses WebSockets. Critical notifications override: for fraud alerts and OTPs, retry more aggressively and fall back to alternative channels (SMS if email fails, voice call if SMS fails).

---

**J: How do you test a notification system? You cannot exactly test sending 1M SMS in staging.**

**S**: Testing notification systems requires a layered approach. Unit tests: test template rendering, preference filtering logic, rate limiting logic in isolation — no external calls. Integration tests: mock APNs/FCM/SendGrid with test servers (Apple provides a sandbox APNs environment, FCM has a dry_run mode that validates without delivering). Load tests: send to a pool of internal test user accounts using real provider credentials but with test app identifiers — this tests the actual throughput path without spamming real users. For SMS: use Twilio test credentials where specific phone numbers return specific error codes (for testing error handling). Shadow traffic: in production, clone a percentage of real notification requests and send to a shadow environment — validates behavior without affecting users. Chaos testing: periodically shut down one provider (FCM) and verify failover to backup works. Contract testing: define expected API contracts with APNs/FCM so if their API changes, your tests catch it before production.

---

**J: How does the in-app notification feed work (like Facebook's notification bell)?**

**S**: The in-app notification feed is a special channel that differs from push. It is a persistent list of notifications in the app, not a push alert. Architecture: when a notification is generated, we write it to an `in_app_notifications` table indexed by user_id. When the user opens the app or clicks the notification bell, the app calls `GET /v1/users/{id}/notifications?limit=20&after={cursor}` — a standard paginated list API. For real-time delivery (notification appears without refresh), the app maintains a WebSocket connection or uses Server-Sent Events (SSE). When a new notification arrives, we push a lightweight event over the WebSocket: "new notification available" — the client then fetches the notification via the REST API. Why not push the full notification over WebSocket? Because the user might have multiple app instances open (phone + tablet), and the REST API call ensures they both get the same data. Badge count (the red number): calculated server-side as count of unread notifications, sent in the WebSocket event, cached in Redis for fast retrieval.

---

**J: What happens when the user preference service is down?**

**S**: User preference failures are very dangerous: if we fail open (send anyway when we cannot check preferences), we might spam users who have opted out. If we fail closed (drop notifications when we cannot check preferences), we might miss critical alerts. The right answer depends on notification category. For CRITICAL notifications (OTP, fraud alert): fail open — always send, even if we cannot verify preferences. These must reach users. For MARKETING: fail closed — do not send if we cannot verify opt-in. Regulatory risk (GDPR, CAN-SPAM) is too high. For TRANSACTIONAL and SOCIAL: use stale cache. Our Redis cache has a TTL of 1 hour. If Redis is also down, use the last known preferences from an in-memory local cache (refreshed every 5 minutes) as a last resort. Log all cases where we sent with stale preferences, and run a reconciliation job later to identify any opt-out violations. The key principle: build defense-in-depth with multiple cache layers so a single preference service failure does not cause a complete outage.

---

**J: How do companies handle GDPR for notifications? European users have extra rights.**

**S**: GDPR introduces several requirements for notifications. First, CONSENT: for marketing communications, you need explicit opt-in (not opt-out). The system must record: when the user consented, what they consented to, and which version of the privacy policy was in effect. Store this in a consent audit table. Second, RIGHT TO ERASURE: when a user requests account deletion, we must delete all their notification preferences, device tokens, and notification history. However, some notification records may be needed for financial compliance — anonymize rather than delete. Third, DATA MINIMIZATION: do not store more data than needed. Notification logs can be aggregated after 30 days instead of keeping raw records. Fourth, DATA PORTABILITY: users can request an export of their notification preferences and history. Fifth, notification content must not contain sensitive personal data beyond what is necessary. For email, special care: the email address itself is personal data, so the suppression list must also be GDPR-compliant (we need to keep the suppressed email to prevent sending to it, but we must be able to justify this under legitimate interest).

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

---

**Q1: Design the data flow for sending a push notification from a social event (e.g., "someone liked your photo") to 100M users.**

**Answer**: The flow has two distinct phases: fan-out (determine who to notify) and delivery (actually send). Fan-out: when user A likes user B's photo, the Social service publishes a `photo.liked` event to Kafka. A fan-out service consumes this, identifies user B as the recipient, and publishes a notification event to the notification system's Kafka topic. Batching: a batching service uses Redis sorted sets to collect all likes on a photo within a 30-second window. After 30 seconds, it emits a single aggregated notification ("John and 4 others liked your photo") instead of 5 individual ones. Delivery: the aggregated notification is published to Kafka (standard priority topic). The push dispatcher consumes it, checks user preferences (Redis cache), checks deduplication (Redis SETNX), fetches device tokens (Redis cache), and dispatches to FCM/APNs. The dispatcher handles token errors (delete invalid tokens), rate limits (exponential backoff), and updates delivery status. For 100M users, this fan-out happens in parallel across thousands of Kafka partitions and dispatcher instances.

---

**Q2: How do you implement user notification preferences to ensure a user who opted out of marketing never receives marketing messages?**

**Answer**: User preferences are stored in PostgreSQL (source of truth) and cached in Redis (hot path). Every notification must pass through a preference filter before dispatch. The preference filter: (1) Look up user preferences in Redis (cache key: `prefs:{user_id}`, TTL: 1 hour). (2) Check: is the notification's channel enabled for this category? If not, DROP. (3) Check: is the user in a quiet hours window? If so, schedule for later. (4) Check: is the user's email in the suppression list? If so, DROP for email channel. Cache invalidation: when user updates preferences, invalidate the Redis key immediately (write-through). If Redis is down, fail conservatively: drop marketing notifications, pass through critical and transactional. Log all drops to analytics. GDPR compliance: for marketing, we check not just preference but consent record — was marketing consent given? Consent is separate from preference: preference is "I turned off marketing emails in settings," consent is "I agreed to receive marketing when I signed up." Both must be true to send marketing.

---

**Q3: How would you implement rate limiting to prevent notification spam?**

**Answer**: Rate limiting uses Redis counters with sliding window or fixed window approach. Implementation: for each user + channel + category combination, maintain a counter with TTL. Before sending, execute `INCR rate:{user_id}:{channel}:{category}:{window}` and `EXPIRE rate:{...} {window_duration}` atomically (using Lua script or Redis pipeline). If the counter exceeds the limit, drop the notification and log to analytics. Limits examples: marketing push — max 3 per day, max 10 per week; social push — max 20 per day. For the weekly window, use ISO week number in the key. The sliding window (more accurate but more complex) uses a Redis sorted set: `ZADD rate:{...} {timestamp} {notification_id}`, then `ZREMRANGEBYSCORE` to remove old entries, then `ZCARD` to get current count. Fixed window is simpler and good enough for most cases. Service-level limits: each calling service has its own bucket — prevents one misconfigured service from flooding users.

---

**Q4: How do you handle notification deduplication, especially across retries?**

**Answer**: Every notification has a globally unique notification_id generated at creation time (UUID v4). Deduplication uses Redis SETNX: before dispatching to any channel, execute `SET notif:sent:{user_id}:{notification_id}:{channel} "1" NX EX 86400`. If NX returns nil (key exists), the notification was already sent — skip. If it returns "OK", proceed. This key has a 24-hour TTL — any retry within 24 hours is deduped. For event-based deduplication (preventing "batch" from being sent twice): use the event fingerprint as the key — `notif:sent:{user_id}:{event_type}:{resource_id}:{date}`. For idempotency at the API level: calling services include an `Idempotency-Key` header. We store `idem:{service_id}:{idempotency_key}` → `notification_id` mapping. If we see the same idempotency key again, return the existing notification_id rather than creating a new one. This prevents API-level duplicates even if the calling service crashes and retries.

---

**Q5: Walk me through how you would implement the notification batching system ("3 people liked your post").**

**Answer**: Batching uses Redis sorted sets and scheduled jobs. Data structure: `ZADD batch:{event_type}:{owner_id}:{resource_id} {timestamp} {actor_id}`. When a "like" event arrives, add the liker to this sorted set. Scheduling: use `SET schedule:{event_type}:{owner_id}:{resource_id} "1" NX EX 30` to schedule one flush job per resource per window (30 seconds). If the key exists, another flush is already scheduled — just update the sorted set. When the flush job fires: `ZRANGE batch:{...} 0 -1 WITHSCORES` to get all actors with timestamps. Build the message: 1 actor = "John liked your photo," 2 actors = "John and Jane liked your photo," 3+ actors = "John, Jane and N others liked your photo." Send one notification via push. Delete the sorted set. For the notification content, include the top 2 actors' names (most recent) plus total count. This requires looking up user display names — cache these in Redis too since they are needed for many notifications.

---

**Q6: How does email deliverability work and what can go wrong?**

**Answer**: Email deliverability is the probability that your email reaches the inbox (not spam or blocking). Key factors: (1) Authentication: SPF record authorizes your sending servers; DKIM adds a cryptographic signature the receiver can verify; DMARC sets the policy for authentication failures. Without all three, major ISPs may reject or spam-filter your emails. (2) Sending reputation: ISPs track metrics for your sending IP addresses — bounce rate (should be < 2%), spam complaint rate (should be < 0.1%), engagement rate. New IPs must be "warmed up" gradually: start at 100 emails/day, double weekly, over 6-8 weeks to reach high volume. (3) Content: spammy words in subject lines, image-to-text ratio, broken links all reduce deliverability. (4) List hygiene: immediately remove hard bounces from your list; suppress spam complainers; remove unengaged subscribers after 6 months. (5) Separate IP pools for transactional vs marketing: spam complaints on marketing emails cannot affect your critical transactional email delivery. (6) Feedback loops: register with major ISPs (Gmail FBL, Microsoft SNDS) to receive complaint reports and remove complainers from your list.

---

**Q7: How would you design the system to handle timezone-aware notification delivery?**

**Answer**: Timezone-aware delivery requires three components. First, timezone storage: each user has a timezone in their profile (detected from device on app install, or self-declared in settings). Store in both PostgreSQL and the notification preference cache. Second, quiet hours enforcement: before sending any non-critical notification, convert the current UTC time to the user's local time. If the local time falls in quiet hours (default 22:00-08:00), calculate the next valid delivery time (next 08:00 in user's timezone converted to UTC) and schedule. Third, campaign scheduling: for marketing campaigns targeted at "10am local time," use a Redis sorted set where each user's entry has a score equal to their local 10am in UTC. A scheduler job runs every minute, pulling users whose send time is in the current window. Implementation detail: store user's timezone offset or IANA timezone identifier (e.g., "America/New_York" not "EST" since EST does not account for daylight saving). Use a timezone library (e.g., pytz, Joda-Time) to compute correct offsets including DST transitions.

---

**Q8: How would you design push notifications for iOS specifically?**

**Answer**: iOS push notifications require the Apple Push Notification service (APNs). Key details: (1) Authentication: use APNs token-based authentication (JWT with your private key) rather than certificate-based — tokens do not expire and work for all apps in your team. (2) Connection management: maintain persistent HTTP/2 connections to APNs (api.push.apple.com). Each connection supports 1,500 concurrent streams. At scale, maintain a pool of connections. (3) Payload: APNs payload is JSON, max 4KB. Required fields: `aps.alert` for display text, `aps.badge` for badge count, `aps.sound` for notification sound. Custom data goes in the root JSON. (4) Token management: store device tokens (64-byte hex string) returned during app registration. APNs HTTP/2 response includes `apns-id` and status codes. A 410 Gone response with `apns-id` means the token is invalid — delete it immediately. (5) Collapse identifier: use `apns-collapse-id` header to replace previous notifications with the same ID — useful for live score updates or message counts. (6) Priority: `apns-priority: 10` for immediate delivery, `apns-priority: 5` for delivery at system's convenience (battery-saving). (7) Sandbox vs production: use api.sandbox.push.apple.com for development, api.push.apple.com for production — sending to wrong environment is a common mistake.

---

**Q9: What happens when a third-party provider (like FCM) rate limits you?**

**Answer**: FCM and APNs rate limits manifest as HTTP 429 responses or specific error codes. Strategy: (1) Respect rate limits by implementing exponential backoff with jitter. On 429: wait `min(2^attempt * 100ms + random_jitter, 30s)` before retrying. (2) Maintain per-provider rate limit state in Redis: track tokens used per second and use a token bucket algorithm to self-throttle before hitting provider limits. (3) Distribute load across multiple time slots: instead of sending 1M notifications in a burst, spread them over 10 minutes using a leaky bucket pattern. (4) For sustained high volume: buy higher-tier plans or negotiate volume deals with providers. (5) Multiple provider accounts as horizontal scaling: split users across two FCM project IDs (not officially supported but practiced), or register multiple APNs certificates for different app bundle IDs (if serving multiple app variants). (6) Queue management during throttling: use a priority queue so critical notifications (OTP) drain first even when the system is backpressured. (7) Monitor provider capacity using provider dashboards and set up alerts before you approach limits.

---

**Q10: How would you design the delivery tracking system to handle 1 billion notification events per day?**

**Answer**: Delivery tracking generates 1B+ events per day across all status updates (sent, delivered, opened, clicked). Architecture: (1) Collection: third-party providers send webhooks (SendGrid, Twilio) or we query their APIs (APNs response codes). A webhook receiver service ingests these events and publishes to Kafka. (2) Processing: Kafka consumer updates the `notification_events` table (append-only log) and updates `notifications.status` (current state). At 1B events/day = ~12,000 events/second. (3) Storage tier: hot data (last 30 days) in PostgreSQL. Aggregate summaries in a warehouse (BigQuery/Redshift) for analytics. Archive raw events to S3 for compliance. (4) Write optimization: batch DB writes using PostgreSQL's COPY command for bulk inserts. Use table partitioning on `created_at` for efficient pruning of old data. (5) Read optimization: for merchant dashboards showing "how many of my notifications were opened," use pre-aggregated materialized views updated every 5 minutes — never query raw events table for analytics. (6) Email opens and clicks: webhooks arrive from SendGrid in near-real-time. For click tracking, use redirect URLs hosted on your domain — user clicks the link, you log the click, then redirect to the actual destination. This works even for email clients that do not support tracking pixels.

---

*End of Case Study 34: Design a Notification System*
