# Case Study 27: Design WhatsApp

> "Two billion users. One hundred billion messages per day. Fifty engineers. This is the most efficient large-scale system ever built." — Engineering folklore

---

## 1. Introduction & Scale

WhatsApp is the world's most widely used messaging application. Before diving into the design, let's understand the scale we are building for:

### Key Scale Numbers (2024)
| Metric | Value |
|--------|-------|
| Registered users | 2 billion |
| Daily Active Users (DAU) | 1.5 billion |
| Messages sent per day | 100 billion |
| Voice/video call minutes per day | 2 billion minutes |
| Media files shared per day | 4.5 billion |
| Countries with active users | 180+ |
| Engineers (at acquisition in 2014) | 50 |
| Servers (at acquisition in 2014) | ~10,000 |

### The "50 Engineers" Legend
When Facebook acquired WhatsApp for $19 billion in 2014, WhatsApp had just 55 employees total (including 32 engineers) serving 450 million users. This is a testament to extraordinary system design choices — Erlang, FreeBSD, and a relentless focus on doing one thing well.

### What Makes WhatsApp Hard?
1. **Real-time delivery**: Messages must arrive in milliseconds, not seconds
2. **Global scale**: Users across 180 countries with wildly different network conditions
3. **End-to-end encryption**: Every message encrypted with no server-side decryption
4. **Ordering guarantees**: Messages must arrive in order within a conversation
5. **Offline handling**: Users go offline constantly — messages must be queued and delivered reliably
6. **Group messaging**: Up to 1024 members, all needing the same message
7. **Media handling**: Images, videos, audio files at petabyte scale
8. **Presence**: "Online," "Last seen" status for billions of users

---

## 2. Requirements Gathering

### Functional Requirements (Core Features)
1. **1:1 Messaging**: Send and receive text messages between two users
2. **Group Messaging**: Create groups with up to 1024 members; send messages to the group
3. **Message Status**: Single tick (sent), double tick (delivered), blue tick (read)
4. **Media Sharing**: Send images, videos, audio, documents (up to 2GB for videos)
5. **Voice/Video Calls**: 1:1 and group calls (up to 32 participants)
6. **Online Presence**: Show when a user was "last seen"
7. **Push Notifications**: Notify offline users of new messages
8. **End-to-End Encryption**: Messages unreadable by WhatsApp/Meta servers
9. **Message History**: Store and retrieve chat history
10. **Status/Stories**: 24-hour ephemeral content sharing

### Non-Functional Requirements
1. **High Availability**: 99.99% uptime (52 minutes downtime/year max)
2. **Low Latency**: Message delivery < 100ms for online users on good networks
3. **Eventual Consistency**: Read receipts and presence can lag slightly (acceptable)
4. **Strong Consistency**: Message ordering within a conversation must be maintained
5. **Durability**: Messages stored until delivered; no data loss
6. **Security**: End-to-end encryption; zero-knowledge architecture
7. **Scalability**: Handle 10x growth without architectural overhaul
8. **Offline Support**: Queue messages for offline users indefinitely (or until 30 days)

### Out of Scope (for this design)
- WhatsApp Business API
- WhatsApp Pay
- Desktop/Web clients (same protocol, different client)
- Backup to iCloud/Google Drive

---

## 3. Back-of-Envelope Estimation

### Users and Messages
```
Daily Active Users (DAU)      = 1.5 billion
Messages per user per day     = 100B / 1.5B ≈ 67 messages/user/day
Peak hours multiplier         = 3x average
Peak messages per second      = (100B / 86400) * 3 ≈ 3.5 million msg/sec
Average messages per second   = 100B / 86400 ≈ 1.16 million msg/sec
```

### Storage Estimation
```
Text message size (average)    = 100 bytes (UTF-8 text)
Media messages (% of total)   = 20% (20B/day)
Average media file size        = 500KB (mix of images/videos/audio)

Text storage per day           = 80B × 100B = 8TB/day
Media storage per day          = 20B × 500KB = 10PB/day (!)

BUT: WhatsApp doesn't store messages long-term on servers.
     Messages deleted after delivery (or 30 days if undelivered).

Active (undelivered) message storage:
  Avg offline time = 8 hours → 33% of daily messages in queue
  = 33B messages × 100B = 3.3TB of text
  + media (referenced by URL, stored in object store) = variable

Media object store (permanent, for re-download) = ~10PB/day → 3.6EB/year
(WhatsApp uses client-side storage; servers just relay media)
```

### Bandwidth Estimation
```
Inbound bandwidth (uploads):
  Text: 1.16M msg/sec × 100B = 116 MB/s
  Media: (20B/86400) × 500KB avg = 116 GB/s (!)

Outbound bandwidth (downloads):
  Each message delivered to ~2.5 recipients on average (groups)
  Text: 116 MB/s × 2.5 = 290 MB/s
  Media: 116 GB/s × 2.5 = 290 GB/s

Total bandwidth requirement: ~600 GB/s or ~4.8 Tbps
```

### Connection Estimation
```
Concurrent open connections (always-on WebSocket):
  DAU = 1.5B
  Mobile users connected ~60% of time = 900M concurrent connections
  Each connection = ~10KB memory overhead
  Total memory for connections = 900M × 10KB = 9TB RAM
  
  This requires ~90,000 servers at 100GB RAM each, OR
  Highly optimized servers (Erlang processes are ~300 bytes each)
  Erlang: 900M × 300B = 270GB RAM → feasible on a few thousand servers!
```

---

## 4. High Level Design

### ASCII Architecture Diagram

```
                           ┌─────────────────────────────────────────────────────┐
                           │                   CLIENTS                           │
                           │   iOS    Android    Windows    Web    Mac           │
                           └──────────────────┬──────────────────────────────────┘
                                              │ HTTPS/WebSocket (TLS 1.3)
                                              │
                           ┌──────────────────▼──────────────────────────────────┐
                           │              LOAD BALANCER LAYER                    │
                           │         (L4 + L7, GeoDNS routing)                  │
                           │    ┌──────────┐  ┌──────────┐  ┌──────────┐       │
                           │    │  LB-US   │  │  LB-EU   │  │  LB-ASIA │       │
                           └────┴──────────┴──┴──────────┴──┴──────────┴───────┘
                                      │               │              │
               ┌──────────────────────┼───────────────┼──────────────┼──────────────┐
               │                      │               │              │              │
   ┌───────────▼──────────┐ ┌────────▼──────┐ ┌─────▼────────┐ ┌──▼────────────┐ │
   │   CHAT/MSG SERVERS   │ │  MEDIA SERVER │ │  AUTH SERVER │ │  PUSH NOTIF   │ │
   │  (Erlang/XMPP nodes) │ │  (Upload/DL)  │ │  (JWT/OAuth) │ │   SERVICE     │ │
   │   10,000+ nodes      │ │               │ │              │ │  (APNs/FCM)   │ │
   └──────────┬───────────┘ └───────┬───────┘ └──────────────┘ └───────────────┘ │
              │                     │                                              │
              │        ┌────────────┘                                              │
              │        │                                                           │
   ┌──────────▼────────▼──────────────────────────────────────────────────────┐   │
   │                        MESSAGE QUEUE / BROKER                            │   │
   │                     (Kafka / Custom Message Store)                       │   │
   └──────────┬───────────────────────────────────────────────────────────────┘   │
              │                                                                    │
     ┌────────┴──────────────────────────────┐                                    │
     │                                       │                                    │
┌────▼──────────────┐              ┌─────────▼──────────┐                        │
│  MESSAGE STORE    │              │   MEDIA OBJECT     │                        │
│  (Offline Queue)  │              │   STORE (S3-like)  │                        │
│  Cassandra / HBase│              │   Distributed FS   │                        │
└───────────────────┘              └────────────────────┘                        │
                                                                                  │
┌─────────────────────────────────────────────────────────────────────────────┐  │
│                          SUPPORTING SERVICES                                │  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │  │
│  │  USER SERVICE│  │GROUP SERVICE │  │PRESENCE SRVCE│  │ KEY SERVICE  │   │  │
│  │  (profiles,  │  │(membership,  │  │(online/offline│  │(E2E encrypt  │   │  │
│  │  contacts)   │  │ admin roles) │  │  last seen)  │  │  key mgmt)   │   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘   │  │
└─────────────────────────────────────────────────────────────────────────────┘  │
                                                                                  │
┌─────────────────────────────────────────────────────────────────────────────┐  │
│                          DATA LAYER                                         │  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │  │
│  │   MySQL/     │  │  Cassandra   │  │    Redis     │  │   Zookeeper  │   │  │
│  │  PostgreSQL  │  │  (messages,  │  │  (sessions,  │  │(service coord│   │  │
│  │  (users,     │  │   groups)    │  │  presence,   │  │   & config)  │   │  │
│  │   contacts)  │  │              │  │   rate limit)│  │              │   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘   │  │
└─────────────────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────────────┘
```

### Core Message Flow (Happy Path — Both Users Online)
```
Alice sends "Hello" to Bob:

Alice App                Chat Server A          Chat Server B           Bob App
    │                         │                      │                     │
    │──── WebSocket MSG ──────▶│                      │                     │
    │                         │── Store in DB ──────▶│                     │
    │◀─── ACK (single tick) ──│                      │                     │
    │                         │── Route to Bob's ───▶│                     │
    │                         │   server             │──── Push MSG ──────▶│
    │                         │                      │◀─── ACK (delivered)─│
    │◀─── Double tick ────────│◀─────────────────────│                     │
    │                         │                      │                     │
    │                         │              Bob opens message              │
    │                         │                      │◀─── Read receipt ───│
    │◀─── Blue tick ──────────│◀─────────────────────│                     │
```

---

## 5. Deep Dive — Component by Component

### 5.1 Real-Time Messaging with WebSockets

**Why WebSockets over HTTP polling?**

| Approach | Latency | Server Load | Bandwidth |
|----------|---------|-------------|-----------|
| Short polling (every 5s) | 0-5s | Very High | Very High |
| Long polling | ~1s | High | Moderate |
| Server-Sent Events | <100ms | Moderate | Low |
| WebSockets | <100ms | Low | Very Low |
| XMPP (WhatsApp's choice) | <100ms | Very Low | Very Low |

WhatsApp uses a modified XMPP protocol over WebSockets (or raw TCP for older clients). XMPP provides:
- Persistent bidirectional connection
- Built-in presence (online/offline) notifications
- Roster (contact list) management
- Extensibility via XML namespaces (WhatsApp extended XMPP heavily)

**Connection Management:**
Each chat server maintains a mapping: `user_id → WebSocket connection`. When a message arrives for a user, the system must find which server holds that user's connection.

```
Connection Registry (Redis):
  user:alice → server-127.0.0.1:5222
  user:bob   → server-10.0.0.45:5222
```

This registry is updated on connect/disconnect events.

**Heartbeat mechanism:**
WhatsApp sends a ping every 30 seconds. If no pong is received within 5 seconds, the connection is considered dead. This detects silent TCP failures (common on mobile networks).

### 5.2 End-to-End Encryption (Signal Protocol)

WhatsApp uses the Signal Protocol (designed by Open Whisper Systems) for E2E encryption. This is one of the most sophisticated cryptographic protocols in widespread use.

**Key Components:**

**1. Identity Keys (Long-term)**
- Each device generates an Ed25519 key pair at registration
- The public key is uploaded to WhatsApp's key server
- Used to verify the identity of the other party

**2. Signed Pre-Keys (Medium-term, rotated monthly)**
- Batch of pre-generated Diffie-Hellman key pairs
- Signed with the identity key to prove authenticity
- Uploaded to the key server in batches of 100

**3. One-Time Pre-Keys (Short-term, used once)**
- Single-use DH keys for perfect forward secrecy
- Once used, a new batch is requested from the server
- If exhausted, the signed pre-key is used as fallback

**The X3DH (Extended Triple Diffie-Hellman) Handshake:**
```
Alice wants to message Bob for the first time:

1. Alice fetches Bob's key bundle from WhatsApp server:
   - Bob's identity key (IK_B)
   - Bob's signed pre-key (SPK_B)
   - Bob's one-time pre-key (OPK_B)

2. Alice computes 4 DH agreements:
   DH1 = DH(IK_A, SPK_B)   ← Alice's identity with Bob's signed pre-key
   DH2 = DH(EK_A, IK_B)    ← Alice's ephemeral with Bob's identity
   DH3 = DH(EK_A, SPK_B)   ← Alice's ephemeral with Bob's signed pre-key
   DH4 = DH(EK_A, OPK_B)   ← Alice's ephemeral with Bob's one-time pre-key

3. Master secret = KDF(DH1 || DH2 || DH3 || DH4)

4. This master secret seeds the Double Ratchet algorithm for ongoing
   encryption, providing forward secrecy for every message.
```

**Why this matters for system design:**
- WhatsApp servers NEVER have the plaintext of messages
- Even if servers are compromised, messages remain private
- Keys are stored only on devices, not servers
- This forces all message routing to be opaque from the server's perspective

**The tradeoff:** You cannot search message history on a new device. Backup encryption uses a different (weaker) key stored with the backup provider.

### 5.3 Group Messaging — The 1024-Member Challenge

Group messaging is exponentially harder than 1:1 messaging.

**The Fanout Problem:**
```
Message from Alice in a 1024-member group:
  → 1023 individual delivery operations
  → Each delivery requires: encryption, delivery tracking, read receipts
  → At peak, 1.16M msg/sec × 1023 = 1.19 BILLION delivery operations/second
```

**WhatsApp's Approach: Sender-Key Protocol**

For groups, WhatsApp does NOT encrypt the message 1023 times. Instead:

1. **First message to group**: Alice generates a unique "Sender Key" for this group
2. Alice sends this Sender Key (encrypted individually) to each of the 1023 members
3. **All subsequent messages**: Alice encrypts ONCE with her Sender Key
4. Each member uses Alice's Sender Key to decrypt

```
Initial Setup Cost: 1023 individual encrypted key distributions
Ongoing Cost per message: 1 encryption (not 1023!)

Trade-off: If Alice's device is compromised, ALL past group messages
           from Alice are compromised (no forward secrecy per-message)
```

**Server-side Group Message Delivery:**
```
┌─────────────────────────────────────────────────────────────┐
│                    GROUP FANOUT SERVICE                     │
│                                                             │
│  Incoming message for group G (1024 members)               │
│           │                                                 │
│           ▼                                                 │
│  1. Store message once in group message store              │
│  2. Load group member list from Group Service              │
│  3. Fan out to member delivery queues                      │
│           │                                                 │
│    ┌──────┴──────┐                                         │
│    │ ONLINE (734)│  OFFLINE (290) │                        │
│    │ members     │  members       │                        │
│    │             │                │                        │
│    ▼             │                ▼                        │
│  Direct WebSocket│         Offline Queue                   │
│  delivery        │         (deliver on reconnect)          │
│                  │                                         │
│                  ▼                                         │
│           Push Notification                                │
│           (FCM/APNs)                                       │
└─────────────────────────────────────────────────────────────┘
```

**Read Receipts in Groups:**
- Each member sends a read receipt to the server
- Server aggregates receipts (stores who has read)
- Server sends "N members have read" back to sender
- Full individual receipt list available on-demand

### 5.4 Message Storage and Retrieval

**Key Design Decision: Where do messages live?**

WhatsApp made a radical choice: **messages are ephemeral on servers**. They are stored just long enough to ensure delivery.

```
Message Lifecycle:
  1. Sender → Server: Message stored in delivery queue
  2. Server → Recipient (online): Message deleted from queue immediately after ACK
  3. Recipient offline: Message stays in queue (max 30 days)
  4. After 30 days: Message deleted, sender notified

Message History:
  - Stored ONLY on devices (local SQLite database)
  - iCloud/Google Drive backups are separate (optional, encrypted)
  - WhatsApp cannot restore your chat history if you lose your phone
```

**Why this design?**
- Dramatically reduces storage costs (no petabytes of historical messages on servers)
- Forces end-to-end security (can't subpoena what doesn't exist)
- Puts storage responsibility on clients (phones have GBs of storage)
- Simplifies compliance (no data to hand over to governments)

**Server-side Message Store (for undelivered messages):**

Schema in Cassandra:
```sql
CREATE TABLE offline_messages (
    recipient_id    UUID,
    message_id      TIMEUUID,   -- TimeUUID provides ordering
    sender_id       UUID,
    encrypted_blob  BLOB,       -- E2E encrypted, server cannot read
    message_type    TINYINT,    -- 1=text, 2=image, 3=video, etc.
    created_at      TIMESTAMP,
    expires_at      TIMESTAMP,  -- created_at + 30 days
    PRIMARY KEY (recipient_id, message_id)
) WITH CLUSTERING ORDER BY (message_id ASC)
  AND default_time_to_live = 2592000;  -- 30 days TTL
```

Why Cassandra?
- Write-heavy workload (ideal for Cassandra's LSM-tree storage)
- Simple access pattern: fetch all messages for a user
- TTL built-in (messages auto-expire)
- Horizontal scalability across commodity hardware

### 5.5 Media Upload and Download

**The Challenge:**
- Videos up to 2GB
- 4.5 billion media files per day
- Must work on 2G/3G networks
- Must resume interrupted uploads

**Architecture:**
```
Upload Flow:
  Client                     Media Server              Object Store (S3)
    │                             │                          │
    │── 1. Request upload URL ───▶│                          │
    │◀── 2. Pre-signed URL ───────│                          │
    │                             │                          │
    │── 3. Chunked upload ────────────────────────────────▶ │
    │   (resume if interrupted)   │                          │
    │                             │                          │
    │── 4. Confirm upload ────────▶│                         │
    │   (send message with URL)   │                          │
    │◀── 5. ACK ─────────────────│                          │

Download Flow:
  Recipient App              Media Server              Object Store (S3)
    │                             │                          │
    │── 1. Request media URL ────▶│                          │
    │◀── 2. Pre-signed DL URL ───│                          │
    │── 3. Download chunks ──────────────────────────────▶  │
    │◀── 4. Encrypted file ──────────────────────────────── │
    │── 5. Decrypt on device (E2E key)                      │
```

**Chunking Strategy:**
- Chunk size: 512KB (optimal for mobile)
- Each chunk uploaded independently (resumable)
- Server reassembles chunks into final file
- CDN caches frequently accessed media (profile photos, stickers)

**Deduplication:**
WhatsApp hashes media files before upload:
```
hash = SHA-256(plaintext_media)
If hash exists on server → skip upload, just send reference
Saves enormous storage (viral content shared millions of times)
```

Note: This works WITH E2E encryption because WhatsApp checks the hash BEFORE encrypting. The server stores the hash of the plaintext but only the encrypted blob. This is a subtle but important design detail.

### 5.6 Online/Offline Presence

**The Scale Problem:**
```
1.5B DAU × average 5 presence updates/day = 7.5B presence events/day
= 86,805 presence events/second
Each event must be fanned out to ~50 contacts on average
= 4.3 MILLION presence fan-out events/second
```

**WhatsApp's Presence System:**

```
Presence Update Flow:
  User goes online →
    Client sends "AVAILABLE" to chat server →
      Chat server updates Redis (TTL = 65 seconds) →
        Presence service fans out to interested parties →
          Each subscriber's chat server pushes update →
            Connected contacts receive "Alice is online"

Heartbeat:
  Every 30 seconds: client sends heartbeat
  Server refreshes TTL in Redis
  If 65 seconds pass with no heartbeat → user marked offline
```

**Subscription Model:**
```
When Alice opens chat with Bob:
  Alice's client subscribes to Bob's presence
  Alice receives real-time updates while chat is open
  Subscription expires when Alice closes the chat

Redis Pub/Sub for presence:
  Channel: presence:{user_id}
  Subscribers: all users who have this person's chat open
```

**Privacy Controls:**
- "Show last seen to: Everyone / My Contacts / Nobody"
- If set to Nobody, presence events still flow internally but not delivered to clients
- "Online" status only shown if user has NOT disabled last seen

### 5.7 Push Notifications (Offline Users)

When a user is offline:
```
Message arrives for offline user Bob:
  1. Chat server checks Bob's connection → not found in registry
  2. Message stored in offline_messages table
  3. Push notification service invoked
  4. Platform-specific notification sent:
     - iOS: Apple Push Notification Service (APNs)
     - Android: Firebase Cloud Messaging (FCM)
     - Windows: WNS (Windows Notification Service)

Notification payload (minimal, for privacy):
  {
    "notification": "New message",
    "badge": 3  // unread count
    // NO message content in push notification
    // Content only revealed after app opens and fetches
  }
```

**Why minimal notification payload?**
- E2E encryption: server doesn't know message content
- Privacy: push notification providers (Apple, Google) see notification payloads
- WhatsApp shows "New Message" not the actual text in lock screen (configurable)

**Delivery guarantees:**
- APNs/FCM are "best effort" — may be dropped
- WhatsApp uses its own offline queue as the source of truth
- When user reconnects via WebSocket, ALL offline messages are delivered in order

### 5.8 Read Receipts — Single/Double/Blue Tick

```
Single grey tick (✓):   Message sent to WhatsApp server
Double grey tick (✓✓):  Message delivered to recipient's device
Blue tick (✓✓ blue):    Message read by recipient

Implementation:

Sent (✓):
  Sender's client receives ACK from server
  Server stores message in recipient's offline queue
  Sender's DB: message_status = SENT

Delivered (✓✓):
  When recipient's device receives message (WebSocket or after reconnect)
  Recipient's client sends DELIVERY_RECEIPT to server
  Server relays DELIVERY_RECEIPT to sender's connection
  Sender's DB: message_status = DELIVERED

Read (✓✓ blue):
  When recipient opens the conversation and message appears on screen
  Recipient's client sends READ_RECEIPT to server
  Server relays READ_RECEIPT to sender
  Sender's DB: message_status = READ

Privacy Option "Read Receipts Off":
  User can disable sending read receipts
  But then they also won't see when others read their messages
  Prevents abuse ("why did you read my message but not reply?")
```

---

## 6. Data Model

### User Table (MySQL — relational, ACID)
```sql
CREATE TABLE users (
    user_id         BINARY(16) PRIMARY KEY,  -- UUID
    phone_number    VARCHAR(20) UNIQUE NOT NULL,
    display_name    VARCHAR(100),
    about           VARCHAR(139),
    profile_photo_url VARCHAR(512),
    last_seen       DATETIME,
    last_seen_privacy TINYINT DEFAULT 0, -- 0=everyone,1=contacts,2=nobody
    created_at      DATETIME DEFAULT NOW(),
    INDEX idx_phone (phone_number)
);
```

### Contacts Table (MySQL)
```sql
CREATE TABLE contacts (
    user_id         BINARY(16),
    contact_user_id BINARY(16),
    display_name    VARCHAR(100),  -- local name override
    blocked         BOOLEAN DEFAULT FALSE,
    created_at      DATETIME DEFAULT NOW(),
    PRIMARY KEY (user_id, contact_user_id)
);
```

### Groups Table (MySQL)
```sql
CREATE TABLE groups (
    group_id        BINARY(16) PRIMARY KEY,
    name            VARCHAR(100) NOT NULL,
    description     VARCHAR(512),
    icon_url        VARCHAR(512),
    created_by      BINARY(16),
    created_at      DATETIME DEFAULT NOW(),
    max_members     INT DEFAULT 1024,
    is_archived     BOOLEAN DEFAULT FALSE
);

CREATE TABLE group_members (
    group_id        BINARY(16),
    user_id         BINARY(16),
    role            ENUM('admin', 'member') DEFAULT 'member',
    joined_at       DATETIME DEFAULT NOW(),
    sender_key      BLOB,  -- encrypted sender key for this member
    PRIMARY KEY (group_id, user_id),
    INDEX idx_user_groups (user_id, group_id)
);
```

### Message Store (Cassandra — undelivered messages only)
```sql
CREATE TABLE offline_messages (
    recipient_id    UUID,
    message_id      TIMEUUID,
    sender_id       UUID,
    conversation_id UUID,       -- for 1:1 this is the other user; for group it's group_id
    message_type    TINYINT,    -- 1=text, 2=image, 3=video, 4=audio, 5=doc, 6=sticker
    encrypted_blob  BLOB,       -- E2E encrypted payload (max 64KB for text)
    media_url       TEXT,       -- for media messages, URL to object store
    media_key       BLOB,       -- encrypted media decryption key
    created_at      TIMESTAMP,
    PRIMARY KEY (recipient_id, message_id)
) WITH CLUSTERING ORDER BY (message_id ASC)
  AND default_time_to_live = 2592000;

-- For groups: one row per recipient (fan-out on write, but just a reference)
CREATE TABLE group_offline_messages (
    group_id        UUID,
    message_id      TIMEUUID,
    sender_id       UUID,
    encrypted_blob  BLOB,       -- encrypted with group sender key
    created_at      TIMESTAMP,
    PRIMARY KEY (group_id, message_id)
) WITH CLUSTERING ORDER BY (message_id ASC)
  AND default_time_to_live = 2592000;

-- Track which members have received group messages
CREATE TABLE group_message_receipts (
    group_id        UUID,
    message_id      TIMEUUID,
    member_id       UUID,
    status          TINYINT,    -- 1=delivered, 2=read
    updated_at      TIMESTAMP,
    PRIMARY KEY ((group_id, message_id), member_id)
);
```

### Encryption Keys (Key Server)
```sql
CREATE TABLE identity_keys (
    user_id         UUID,
    device_id       INT,
    identity_key    BLOB,       -- Ed25519 public key (32 bytes)
    signed_pre_key  BLOB,       -- Signed pre-key bundle
    created_at      TIMESTAMP,
    PRIMARY KEY (user_id, device_id)
);

CREATE TABLE one_time_pre_keys (
    user_id         UUID,
    device_id       INT,
    key_id          INT,
    pre_key         BLOB,       -- DH pre-key (32 bytes)
    used            BOOLEAN DEFAULT FALSE,
    PRIMARY KEY (user_id, device_id, key_id)
);
```

### Presence (Redis — in-memory, ephemeral)
```
Key: presence:{user_id}
Value: {status: "online", server: "chat-server-47", timestamp: 1719820800}
TTL: 65 seconds (refreshed by heartbeat every 30s)

Key: last_seen:{user_id}
Value: "2024-06-19T12:34:56Z"
TTL: None (permanent record, only updated when user goes offline)
```

---

## 7. API Design

### Authentication
```
POST /v1/auth/register
Request:
  {
    "phone": "+14155552671",
    "country_code": "1",
    "method": "sms"  // or "voice", "whatsapp"
  }
Response:
  { "request_id": "abc123", "expires_in": 300 }

POST /v1/auth/verify
Request:
  { "request_id": "abc123", "code": "123456" }
Response:
  { "token": "JWT...", "user_id": "uuid...", "registration_id": 12345 }
```

### Messaging
```
WebSocket endpoint: wss://chat.whatsapp.net/ws
Protocol: Modified XMPP over WebSocket

Send Message (client → server):
  <message to="recipient@s.whatsapp.net" id="msg_123" type="text">
    <body>ENCRYPTED_BASE64_BLOB</body>
    <enc v="2" type="pkmsg" key="base64_key"/>
  </message>

Receive Message ACK (server → client):
  <ack id="msg_123" t="1719820800" class="receipt" type="server"/>

Delivery Receipt (client → server, for received messages):
  <receipt to="sender@s.whatsapp.net" id="msg_123" type="delivered"/>

Read Receipt (client → server):
  <receipt to="sender@s.whatsapp.net" id="msg_123" type="read"/>
```

### Media
```
POST /v1/media/upload-url
Headers: Authorization: Bearer {jwt_token}
Request: { "media_type": "image", "file_size_bytes": 2048576, "sha256": "abc..." }
Response: {
  "upload_url": "https://media.whatsapp.net/upload/v2/...",
  "media_id": "WA_MEDIA_ID_123",
  "chunk_size": 524288,
  "expires_at": "2024-06-19T13:00:00Z"
}

PUT /v1/media/upload/{upload_url} (chunked)
Headers:
  Content-Range: bytes 0-524287/2048576
  X-Upload-Content-Length: 2048576
Body: [encrypted chunk data]

GET /v1/media/{media_id}
Response: Redirect to CDN URL (pre-signed, expires in 1 hour)
```

### Groups
```
POST /v1/groups
Request: { "name": "Team Chat", "members": ["uuid1", "uuid2", ...] }
Response: { "group_id": "grp_uuid", "invite_link": "https://chat.whatsapp.com/..." }

POST /v1/groups/{group_id}/members
Request: { "user_ids": ["uuid3", "uuid4"] }
Response: { "added": [...], "failed": [...] }

DELETE /v1/groups/{group_id}/members/{user_id}

GET /v1/groups/{group_id}
Response: { "group_id": "...", "name": "...", "members": [...], "admin_ids": [...] }
```

### Presence
```
WebSocket events (bidirectional):

Subscribe to presence:
  { "type": "presence_subscribe", "user_ids": ["uuid1", "uuid2"] }

Receive presence update:
  { "type": "presence_update", "user_id": "uuid1", "status": "available",
    "last_seen": null }  // null means currently online

Publish own presence:
  { "type": "presence_publish", "status": "available" }  // sent automatically on connect
```

---

## 8. Scale Deep Dive

### 10x Scale (15B messages/day, 150M DAU)
```
Changes needed:
  - Add more chat server nodes (horizontal scaling, stateless routing)
  - Cassandra nodes: scale from 20 to 200 (linear with data)
  - Redis cluster: shard by user_id range
  - Presence fanout: add dedicated presence servers
  - Media CDN: add more PoPs (Points of Presence)

Key bottleneck: Connection registry in Redis
  Solution: Consistent hashing across Redis cluster nodes
  Each user's connection → deterministic Redis node
```

### 100x Scale (1T messages/day — hypothetical)
```
Changes needed:
  - Geographic sharding: users partitioned by region
    - US users → US datacenter
    - EU users → EU datacenter (also GDPR compliance!)
    - Asia users → Asia datacenter
  - Cross-region message routing:
    When Alice (US) messages Bob (EU):
    US chat server → global message router → EU chat server
  
  - Cassandra: 2000+ nodes globally
  - Media: Multi-region object store with replication
  - Database sharding by user_id hash for User/Contact tables
  
  Key challenge: Cross-region latency (~150ms US↔EU)
  Solution: Accept slightly higher latency for cross-region messages
            vs. same-region messages
```

### 1000x Scale (100T messages/day — far future)
```
At this scale, the architecture fundamentally changes:
  - Each country/major-city has its own independent cluster
  - Messages routed through global mesh network
  - Specialized hardware (network ASICs for message routing)
  - Custom transport protocols (not WebSocket, too much overhead)
  
  WhatsApp won't hit this for decades. Facebook Messenger might
  someday be the model — they handle ~100B messages/day across a
  much more complex multi-product infrastructure.
```

### Handling Traffic Spikes (New Year's Eve, Eid, Diwali)
```
WhatsApp traffic spikes 2-3x on major holidays:
  
  Pre-scaling:
  - Monitor traffic 24h before predicted spikes
  - Pre-provision additional chat server capacity
  - Warm up new nodes (not cold-start them on the spike)
  
  During spike:
  - Circuit breakers for non-critical features (read receipts can lag)
  - Shed load gracefully: queue management, push notification throttling
  - Priority queues: 1:1 messages prioritized over group messages
  
  Post-spike:
  - Auto-scale down to save costs
  - Post-mortem: Did we handle the spike? Where did we struggle?
```

---

## 9. Real-World Architecture: How WhatsApp Actually Does It

### The Erlang Decision

WhatsApp bet everything on **Erlang/OTP** — a language designed in the 1980s for telecom switches. This decision is why 50 engineers could serve 2 billion users.

**Why Erlang?**
```
Erlang was built for:
  ✓ Massive concurrency (millions of lightweight processes)
  ✓ Soft real-time requirements (sub-second responses)
  ✓ High availability (hot code swapping — upgrade without downtime)
  ✓ Fault tolerance (supervisor trees — if a process crashes, it's restarted)
  ✓ Distributed systems (built-in clustering)

A single Erlang node on a modern server can handle:
  - 2 million WebSocket connections
  - With ~300 bytes overhead per connection
  - vs. 50,000-100,000 for Node.js/Java (10,000 bytes per connection)

This means: same message load requires ~20x fewer servers with Erlang
```

**Erlang's Actor Model:**
```
Each WhatsApp connection is an Erlang "process" (green thread):
  - Isolated: crash of one process doesn't affect others
  - Lightweight: spawning a new process takes microseconds
  - Message passing: processes communicate via immutable messages
  - No shared memory: no mutex locks, no deadlocks

When 1 million users connect:
  → Erlang spawns 1 million processes
  → Each process handles exactly one user's messages
  → Supervisor processes monitor and restart crashed workers
```

### FreeBSD Choice
WhatsApp runs on FreeBSD (not Linux). Reasons:
1. Better network stack tuning for high connection counts
2. `kqueue` event system (superior to `epoll` for WhatsApp's workload)
3. Stability and predictability in production

They heavily tune the OS:
```
/etc/sysctl.conf tweaks:
  kern.maxfiles=16777216        # Max open files
  net.inet.ip.portrange.last=65535  # More ephemeral ports
  kern.ipc.somaxconn=8192       # Larger listen queue
  net.inet.tcp.sendbuf_max=16777216  # Larger TCP buffers
```

### XMPP Customization
WhatsApp uses XMPP as a base but added proprietary extensions:
- **Media**: XMPP has no built-in media support; WhatsApp added it
- **E2E encryption**: Standard XMPP has no E2E; WhatsApp layered Signal on top
- **Group messaging**: XMPP's native MUC (Multi-User Chat) wasn't scalable enough
- **Receipts**: WhatsApp's tick system is a custom extension

### Current (Post-Acquisition) Architecture
Meta has partially integrated WhatsApp infrastructure:
- **Edge nodes**: WhatsApp traffic enters through Meta's global PoP network
- **Backbone**: Messages travel Meta's private fiber backbone between regions
- **Storage**: Migrated from custom storage to Meta's data infrastructure
- **Media**: Migrated to Meta's CDN (but still functionally separate)

The core message delivery system (Ejabberd/custom Erlang) remains largely intact — "if it ain't broke, don't fix it."

---

## 10. Trade-offs Discussed

### Trade-off 1: Server Storage vs. Client Storage
```
Option A: Store all messages on server (iMessage, Gmail approach)
  Pros: Easy backup, multi-device sync, search
  Cons: Massive storage cost, privacy concerns, subpoena risk

Option B: Store only on device (WhatsApp approach)
  Pros: Low server cost, better privacy, no subpoena problem
  Cons: Lose messages if phone lost, no cross-device sync (historically)
  
WhatsApp chose B. Trade privacy/cost for user experience complexity.
```

### Trade-off 2: Sender-Key vs. Per-Message Encryption in Groups
```
Option A: Encrypt message N times (once per member)
  Pros: Perfect forward secrecy per message
  Cons: O(N) server CPU, O(N) bandwidth for sender

Option B: Sender Key (encrypt once, share key with members)
  Pros: O(1) encryption, same as 1:1 performance
  Cons: If sender's device compromised, all past messages at risk
  
WhatsApp chose B for groups. Forward secrecy sacrificed for scalability.
```

### Trade-off 3: Real-time Presence vs. Battery Life
```
Option A: True real-time presence (10-second heartbeats)
  Pros: Accurate "online" status
  Cons: Kills mobile battery, massive server load

Option B: Relaxed presence (30-60 second heartbeats)
  Pros: Good battery life, manageable server load
  Cons: "Online" status 30-60 seconds stale
  
WhatsApp chose B. Users rarely notice 30-60s stale presence.
```

### Trade-off 4: Push Notification Content
```
Option A: Include message preview in push notification
  Pros: Better UX (see message without opening app)
  Cons: Message content visible to APNs/FCM, violates E2E privacy

Option B: Content-free push notification
  Pros: True E2E privacy
  Cons: Users must open app to see message
  
WhatsApp chose B with optional workaround (iOS Notification Service Extension
can decrypt locally on-device for preview, keeping E2E intact).
```

---

## 11. Agent Discussion — Junior vs. Senior Engineer

**Q1: Why does WhatsApp use WebSockets instead of just HTTP?**

Junior: HTTP requires the client to request new messages. If I have to check every second, that's 1 request/second per user × 1.5B users = 1.5B requests/second just to check for messages. That's unsustainable.

Senior: Exactly. HTTP polling is a request-response model — the server can only send data when the client asks. WebSockets establish a persistent bidirectional connection. The server can PUSH messages to the client the moment they arrive, with no client polling needed. The connection stays open, maintained by a periodic heartbeat. This reduces the message delivery latency from "up to polling_interval" to "near-zero." For a messaging app, sub-100ms delivery is a product requirement, not just a nice-to-have.

---

**Q2: What happens when a user switches from WiFi to 4G mid-conversation?**

Junior: I guess the WebSocket connection breaks and needs to reconnect?

Senior: Yes, TCP connections are tied to IP addresses. When the network changes, the IP changes, the TCP connection is broken. WhatsApp handles this with:
1. Client detects connection loss (either via error or heartbeat timeout)
2. Client immediately attempts reconnection (with exponential backoff)
3. On reconnect, client sends its last message ID
4. Server delivers all offline messages since that ID
5. The gap in connectivity is seamless to the user (messages queue up)

There's also a subtle issue: if Alice sent messages during Bob's network switch, those messages are in the server's offline queue and will flush the moment Bob reconnects. WhatsApp ensures ordering because messages are stored with TIMEUUID (time-based unique IDs that sort chronologically).

---

**Q3: How do you scale to 1 million concurrent WebSocket connections on a single server?**

Junior: I'd use Node.js since it's async and non-blocking?

Senior: Node.js is good but the key insight is at the OS level. A WebSocket connection is a file descriptor. By default, Linux limits open files to ~1024. You raise this to millions via `/etc/sysctl.conf`. Then you need a non-blocking I/O model — `epoll` on Linux or `kqueue` on FreeBSD. Each connection registers with epoll; when data arrives, the kernel notifies your process. The process serves all connections from a small thread pool. Erlang's BEAM VM does this natively — each WebSocket connection is a lightweight Erlang "process" (not an OS thread), using only ~300 bytes. Compare to Java threads at ~1MB each — you'd need 1000x more RAM. This is why WhatsApp chose Erlang.

---

**Q4: How does end-to-end encryption work if both Alice and Bob have multiple devices?**

Junior: Do they share the same key across devices?

Senior: No — each device has its OWN identity key pair. This is the "multi-device" problem. If Bob has an iPhone and an iPad:
- Bob's iPhone has identity key IK_Bob_iPhone
- Bob's iPad has identity key IK_Bob_iPad

When Alice wants to send a message to Bob, she must encrypt it twice — once for each device. The key server returns all of Bob's device keys when Alice requests them. Alice's app encrypts the message for each device separately. The server delivers different encrypted copies to each device. This is transparent to the user but means the sender does more work for multi-device recipients.

---

**Q5: What's the bottleneck in the group messaging system?**

Junior: Must be the fanout — writing one message to 1024 member queues?

Senior: Yes, but it's more nuanced. With 1024 members per group and millions of groups, the write fanout is enormous. WhatsApp mitigates this with the Sender Key protocol — they only write the message ONCE to the group store; each member fetches it. But the fanout for DELIVERY still happens — you need to notify 1024 members. For online members, this means finding which server they're connected to (1024 Redis lookups) and pushing the message. For offline members, you queue push notifications. The real bottleneck emerges with "celebrity groups" — popular channels where many members are simultaneously active and sending messages, creating thundering herd scenarios.

---

**Q6: Why does WhatsApp say "last seen 12:34 PM" instead of exact dates?**

Junior: Maybe they don't store the exact timestamp?

Senior: They do store it, but this is a product decision with technical implications. "Last seen" is stored as an exact timestamp but displayed in a human-friendly format. More importantly, there are PRIVACY IMPLICATIONS. If you can see that someone was "online 2 minutes ago" but hasn't replied to your message, that creates social pressure. WhatsApp allows users to hide their last seen entirely. When hidden, the system still records the timestamp internally (for abuse detection) but doesn't expose it to contacts. The 24-hour granularity for older timestamps ("Yesterday," "Monday") is both a UX choice and a slight privacy protection.

---

**Q7: How do you handle the case where a user sends a message but then deletes it before the recipient reads it?**

Junior: Just delete it from the server?

Senior: Deleting from the server is necessary but not sufficient. The message may already have been delivered to the recipient's device. WhatsApp's "Delete for Everyone" feature works like this:
1. Sender sends a DELETE_MESSAGE control message with the original message_id
2. If the message is still in the server queue (undelivered) → delete from queue, never deliver
3. If already delivered → server sends DELETE_RECEIPT to all recipients
4. Recipients' apps delete the local copy and show "This message was deleted"

The window is 60 hours — after that, WhatsApp won't process the delete (but you can still delete for yourself locally). This is why there's a warning "You can delete this message for everyone for 60 hours." After 60 hours, messages are considered "part of the conversation record" on both sides.

---

**Q8: What's the latency profile for message delivery?**

Junior: I assume sub-second for most cases?

Senior: Let's break it down:
- Sender device → WhatsApp PoP (nearest edge): 10-50ms (network latency)
- PoP → Message server (internal network): 1-5ms
- Server processing (parse, route, store): 1-2ms
- Server → Recipient's connected server: 1-50ms (same or different region)
- Delivery from server to recipient device: 10-50ms

Total: ~50-150ms for online users on good networks in the same region.
Cross-region (US sender, EU recipient): add ~100-150ms backbone latency = 200-300ms total.
On 2G networks: 300-2000ms per hop (each network leg is slower).

The "perceived instant" delivery we experience is typically from same-region, good-network conditions. WhatsApp has invested heavily in edge PoPs in Africa, Southeast Asia, and India to reduce latency for users on slower networks.

---

**Q9: How does WhatsApp handle the CAP theorem trade-offs?**

Junior: They probably choose CP — consistency over availability?

Senior: Actually it depends on the component. Message delivery is AP (Availability + Partition Tolerance) — WhatsApp prefers to deliver messages even if the system is partially partitioned, accepting that some receipts might be delayed (eventual consistency for receipts). But message ORDERING within a conversation is a form of consistency — they use sequence IDs per conversation to ensure ordering. The key insight is that different components have different CAP requirements:

- Message delivery queue: AP (must be available, eventual consistency OK)
- Message ordering: Partial consistency (per-conversation ordering needed)
- Presence: AP (stale presence is fine; miss a second of "online" doesn't matter)
- User/group data: CP (must be consistent — can't have a user in and out of a group simultaneously)

Real systems don't choose one CAP option globally; they choose per-subsystem based on business requirements.

---

**Q10: What would you change if you were rebuilding WhatsApp today?**

Junior: Maybe use gRPC instead of XMPP? Or a different language?

Senior: The fundamental architectural decisions were excellent for their time and remain good. If rebuilding today:
1. **QUIC instead of TCP**: QUIC (HTTP/3's underlying protocol) is connection-migration aware — no reconnection needed when switching networks. This is huge for mobile.
2. **MLS (Messaging Layer Security)**: The new IETF standard for group E2E encryption. More efficient than Sender Key, designed for large groups.
3. **Rust instead of Erlang**: Similar concurrency benefits but with better performance and a growing ecosystem. Erlang's syntax is famously peculiar.
4. **Edge computing for presence**: Run presence servers at the CDN edge (Cloudflare Workers style) to reduce presence latency to single-digit milliseconds.
5. **Keep the ephemeral message storage**: That decision was and remains brilliant.

But here's the real lesson: WhatsApp's success came from architectural SIMPLICITY and knowing what NOT to build. They resisted feature bloat. The architecture we'd build today might be more "modern" but could easily be over-engineered.

---

**Q11: How do you prevent spam and abuse at this scale?**

Junior: I guess filter messages by content?

Senior: WhatsApp can't filter message CONTENT (E2E encrypted!). So they rely on:
1. **Metadata analysis**: Who is sending to whom? New account sending 1000 messages/day? Flagged.
2. **Phone number verification**: Every account requires a phone number (SIM = real identity cost)
3. **User reports**: Users can report spam; these are visible to WhatsApp
4. **Forwarding limits**: "Forwarded" messages limited to 5 chats at once (reduced viral spread)
5. **Rate limiting**: Accounts limited in how fast they can send (throttled in Redis)
6. **ML on metadata**: Graph analysis of message forwarding patterns detects coordinated inauthentic behavior

The tension is real: E2E encryption makes WhatsApp a poor platform for surveillance but a powerful one for misinformation. WhatsApp has had serious problems with misinformation-driven violence in countries like India, Brazil, and Myanmar. The forwarding limits were a direct response to this.

---

**Q12: Walk me through what happens when you first install WhatsApp.**

Junior: Registration → verify phone → set profile?

Senior: Here's the full technical sequence:
1. **Device key generation**: App generates an Ed25519 identity key pair. Private key stored in device secure enclave (iOS Keychain, Android Keystore). Public key held in memory for upload.
2. **Phone verification**: App sends phone number → server sends SMS OTP → user enters OTP → server returns JWT.
3. **Key upload**: App uploads public identity key + batch of 100 signed pre-keys + 100 one-time pre-keys to key server.
4. **Contact sync**: App uploads hashed phone numbers of all contacts (privacy-preserving) → server returns which numbers are WhatsApp users → app downloads their public keys.
5. **Initial key exchange**: For each contact, app fetches their key bundle, performs X3DH, establishes shared secret, initializes Double Ratchet.
6. **Profile setup**: Name, photo uploaded to profile server.

All of this happens in the first 10-30 seconds of "account creation." The key generation and upload is why first startup takes a few seconds.

---

**Q13: What is the "thundering herd" problem in the context of WhatsApp?**

Junior: Is it when many users reconnect at the same time?

Senior: Yes, exactly. Thundering herd scenarios in WhatsApp:
1. **Cell tower outage recovery**: A cell tower serving 10,000 users goes down and comes back. All 10,000 try to reconnect simultaneously. Each reconnection: authenticate, sync offline messages, refresh presence. This can overwhelm the server.
Solution: Exponential backoff with jitter. Instead of all reconnecting in exactly 5 seconds, add random jitter (reconnect between 3-8 seconds). The herd is spread out.

2. **Server restart**: A chat server serving 500,000 connections restarts. All connections are dropped. Half a million reconnection attempts hit the load balancer simultaneously.
Solution: Draining connections before restart (graceful shutdown), sticky load balancing so reconnections spread across remaining servers.

3. **Popular group message**: 1024-member group with everyone online. Alice sends a message. Server must simultaneously push to 1024 connections. If those connections are spread across 100 servers, each server gets ~10 push events — manageable. But if they're all on the same server (unlikely but possible with bad sharding), one server gets 1024 simultaneous events.

---

**Q14: How does WhatsApp ensure messages are delivered in order?**

Junior: Timestamps? The message with an earlier timestamp comes first?

Senior: Timestamps are unreliable — client clocks can be wrong (off by minutes or hours). WhatsApp uses a combination:
1. **Server-assigned sequence numbers**: Each message gets a server-assigned sequence number per conversation. This is the authoritative order.
2. **Client-side ordering**: When the client receives messages out of order (network reorder), it buffers and re-orders by sequence number before displaying.
3. **TIMEUUID in Cassandra**: Time-based UUIDs are monotonically increasing (on the same node), providing natural time ordering in the database.

The tricky case: Alice sends message 1, then message 2. Message 2 arrives at the server first (network weirdness). The server assigns sequence 1 to the first-arriving message. But from Alice's perspective, message 1 should come first.

Solution: Server orders by ARRIVAL TIME at server, not client send time. Clients display in server order. Minor reordering between closely sent messages is rare and generally not noticeable to users.

---

**Q15: How do you design the system to be compliant with GDPR and data deletion requests?**

Junior: Have a delete endpoint that removes all their data?

Senior: GDPR "Right to Erasure" (Right to be Forgotten) requires deleting all personal data within 30 days of request. For WhatsApp, this means:
1. **Account data**: Name, phone, profile photo → delete from MySQL
2. **Contacts**: Remove user from all contact lists → complex graph delete
3. **Group membership**: Remove from all groups → Cassandra and MySQL deletes
4. **Messages**: Here's the good news — WhatsApp ALREADY deletes messages after delivery (or 30 days). There's rarely anything to delete.
5. **Backups**: User's backup is with Apple/Google, not WhatsApp. WhatsApp can't delete it.
6. **Metadata**: Even though message content is E2E encrypted, metadata (who messaged whom, when) may be retained longer for legal/safety reasons.
7. **Propagation delay**: Deletes must cascade through CDNs (edge caches) — CDN TTLs set to ≤24 hours for profile photos.

The WhatsApp architecture's ephemeral message storage makes GDPR compliance MUCH simpler than for competitors who store all messages server-side (Telegram server mode, iMessage, etc.).

---

**Q16: What's the difference between push and pull model for message delivery?**

Junior: Push is when the server sends, pull is when the client requests?

Senior: Yes. WhatsApp uses a hybrid:
- **Online users**: Pure PUSH via WebSocket. Server pushes message immediately; zero latency.
- **Offline users**: Hybrid. Server stores message (offline queue). When user reconnects, server PUSHES all queued messages. Meanwhile, push notification (APNs/FCM) nudges the user to reconnect the app.

The push notification is NOT the message delivery — it's a nudge to open the app and establish a WebSocket connection. Actual message delivery always happens over WebSocket, never via push notification payload (for E2E reasons and reliability reasons — FCM/APNs can drop notifications).

This is a crucial design insight: push notifications in WhatsApp are "wake-up calls," not message carriers.

---

**Q17: How would you detect if someone's account has been compromised?**

Junior: Look for unusual login locations?

Senior: WhatsApp uses several signals:
1. **New device registration**: Registration on a new device sends a "security code changed" notification to existing devices
2. **Security code verification**: Users can verify E2E fingerprint (60-digit code) out-of-band to detect MITM
3. **Unusual message volume**: Account sending 1000 messages/hour when typical is 20/hour → rate limit, flag for review
4. **Forwarding patterns**: Forwarding the same message to 100+ chats → suspicious bot behavior
5. **Phone number transfer**: If SIM swapped, the new SIM holder can register → original user gets email warning
6. **Two-step verification (2SV)**: User sets a 6-digit PIN as second factor → even if SIM is swapped, attacker needs the PIN

The deeper issue: Because messages are E2E encrypted, WhatsApp CANNOT see message content to detect phishing content. They rely entirely on behavioral signals, not content signals.

---

**Q18: How does WhatsApp handle 2 billion minutes of voice calls per day?**

Junior: They must route audio through their servers?

Senior: WhatsApp uses WebRTC for voice and video calls. The key architectural choice:
- **Peer-to-peer (P2P) when possible**: If both parties can establish a direct connection (both have public IPs or compatible NATs), audio/video flows directly between phones. WhatsApp servers never see the content.
- **TURN servers when needed**: When NAT traversal fails (both behind symmetric NAT), traffic is relayed through WhatsApp's TURN servers.

Roughly 30-40% of calls need TURN relay. The rest are P2P.

TURN server requirements:
2B minutes/day × 0.35 (needing TURN) × 40KB/s (voice codec) = 
= 700M minutes × 40KB/s = 28,000 TB/day of TURN relay bandwidth

WebRTC negotiation flow:
1. Both clients exchange SDP (Session Description Protocol) via WhatsApp signaling server
2. ICE (Interactive Connectivity Establishment) candidates exchanged
3. STUN servers used to discover public IP/port
4. If P2P works → connect directly; else → connect via TURN
5. SRTP (Secure Real-time Transport Protocol) encrypts the call (separate from Signal Protocol)

---

**Q19: How would you implement the "WhatsApp Status" (24-hour stories) feature?**

Junior: Post content, set expiry to 24 hours?

Senior: Status/Stories are more complex:
1. **Upload**: User uploads photo/video → stored in media object store → metadata stored in Status table
2. **Viewing list**: Who can see this status? (Privacy settings: Everyone / Contacts / Custom)
3. **Delivery**: When Bob opens WhatsApp → fetch statuses from contacts → download and display
4. **View tracking**: When Bob views Alice's status → send view receipt → Alice sees "Bob viewed your status"
5. **Expiry**: TTL on media (24 hours) → media deleted → status entry marked expired → clients don't display
6. **Ordering**: Statuses from close contacts (you message often) shown first (ML-ranked)

Key difference from messages: Statuses are PULL-based (you fetch when you open the app), not push-based. This is because you might have 200 contacts posting statuses; you don't need a push notification for each one.

---

**Q20: What's the most important thing you've learned about designing messaging systems?**

Junior: I think it's the real-time delivery piece — WebSockets and keeping connections alive?

Senior: That's important, but I'd say the most profound lesson is: **understand which guarantees actually matter**. WhatsApp violates many computer science purity principles:
- Not fully ACID (eventual consistency for many operations)
- Not always linearizable (ordering is per-conversation, not global)
- Not fully synchronized (presence can be stale)
- Not server-authoritative (message history lives on devices)

Yet users perceive it as reliable, fast, and trustworthy. Why? Because WhatsApp carefully chose WHICH correctness properties matter to users:
- Messages must eventually arrive (yes, always)
- Messages must arrive in order (yes, per conversation)
- The "delivered" tick must be accurate (yes, always)
- The "read" tick must be accurate (yes, if privacy settings allow)
- Presence must be real-time to the millisecond (NO — 30 second staleness is fine)
- Message history must be server-maintained (NO — device storage is fine)

System design is about understanding the user experience first, then working backward to the technical requirements. Not the other way around.

---

## 12. TOP 10 Interview Questions with Detailed Answers

### Question 1: Design the core message delivery system for WhatsApp

**Answer:**
The core message delivery system has three states to handle:

**State 1 — Recipient Online:**
```
Sender → WebSocket → Chat Server A
Chat Server A: lookup recipient's server in Redis connection registry
Chat Server A → (internal network) → Chat Server B (holds recipient's connection)
Chat Server B → WebSocket → Recipient
Receipt flows back: Recipient → B → A → Sender
```

**State 2 — Recipient Offline:**
```
Sender → WebSocket → Chat Server A
Chat Server A: lookup recipient's server → NOT FOUND (offline)
Chat Server A: write message to Cassandra offline_messages table
Chat Server A: invoke Push Notification Service → APNs/FCM
APNs/FCM → Device (background notification) → App wakes up
App → reconnect WebSocket → Server detects reconnection
Server: read all offline_messages for user → push via WebSocket
Server: delete delivered messages from offline_messages
```

**State 3 — Message Order Guarantee:**
Use TIMEUUID as message_id in Cassandra — time-based UUIDs sort chronologically. Client-side also maintains a local sequence number per conversation and re-orders if needed.

**Key components:** WebSocket servers (Erlang), Redis (connection registry + session), Cassandra (offline queue), Push Notification Service.

---

### Question 2: How does WhatsApp achieve end-to-end encryption? What are the trade-offs?

**Answer:**
WhatsApp uses the **Signal Protocol**, specifically:
1. **X3DH** (Extended Triple Diffie-Hellman) for initial key establishment
2. **Double Ratchet Algorithm** for ongoing message encryption (forward secrecy per message)
3. **Sender Key Protocol** for group messages (encrypt once, share key with members)

**How keys are stored:**
- Private keys: Device secure enclave only (iOS Keychain, Android Keystore)
- Public keys: WhatsApp key server (anyone can fetch to initiate communication)

**Trade-offs:**
| Benefit | Cost |
|---------|------|
| Server cannot read messages | No server-side content moderation |
| Government subpoenas useless | Cannot recover lost messages |
| Compromise of server ≠ compromise of messages | Multi-device requires extra encryption work |
| Users trust the system | Key verification is complex (60-digit safety number) |

The fundamental trade-off: security vs. features. Slack, Gmail, Teams can search your messages server-side — convenience at the cost of privacy. WhatsApp cannot search messages at all (without client-side search).

---

### Question 3: How would you design group messaging for 1024 members?

**Answer:**
The naive approach (encrypt and send message 1023 times) is O(N) per message — unacceptable at scale.

**WhatsApp's Sender Key approach:**
1. When Alice first sends to a group, she generates a random **Sender Key** for that group
2. She distributes this key to all 1023 members (encrypted individually with each member's identity key) — this is the ONE-TIME O(N) operation
3. All subsequent messages are encrypted ONCE with Alice's Sender Key → O(1)
4. Each group member, having received Alice's Sender Key, can decrypt her messages

**Server-side fanout:**
```
Message arrives at server (1 write):
  1. Write message to group_messages table (1 write)
  2. Look up 1024 member delivery status (1024 Redis checks)
  3. For online members: push via WebSocket to their servers
  4. For offline members: write delivery pointer to their offline queue
     (pointer only — don't copy the message 1024 times!)
  5. Trigger push notifications for offline members
```

**Read receipts in groups:**
- Each member sends receipt individually
- Server aggregates: "734 of 1024 members have read"
- Full per-member list available if sender requests it

---

### Question 4: Design the read receipt system (single/double/blue tick)

**Answer:**
Read receipts require tracking three distinct events:

```
Single grey tick (server received):
  Client sends message → Server ACKs immediately with server-side receipt
  Implementation: Server sends <ack type="server" id="msg_id"/> back on same WebSocket

Double grey tick (recipient device received):
  Recipient's device receives message → sends DELIVERY_RECEIPT to server
  Server relays DELIVERY_RECEIPT to sender
  Implementation: Cassandra write (status = DELIVERED), then push to sender via WebSocket

Blue tick (recipient has read):
  Recipient opens conversation → client sends READ_RECEIPT to server
  Server relays READ_RECEIPT to sender
  Implementation: Cassandra write (status = READ), push to sender

Storage: receipt_status per message per recipient
  For 1:1: trivial (one status per message)
  For groups: matrix of (message_id, member_id) → status
              Cassandra: group_message_receipts table
              Can be large: 100M groups × 1024 members × receipts = petabytes
              Solution: Only store "not-yet-read" receipts; assume read after 30 days
```

**Edge cases:**
- User disabled read receipts: Receipt events don't flow out to sender. But system still records internally for abuse detection.
- Multi-device: Blue tick requires ALL devices to have read (or just primary device — WhatsApp chose primary device)

---

### Question 5: How does WhatsApp handle the "online presence" system at scale?

**Answer:**
Presence is the classic "fan-out" problem — when Alice goes online, all her contacts who currently have WhatsApp open need to know.

**Scale calculation:**
```
1.5B users, average 150 contacts, 60% have app open = 135 contacts per online event
1M users come online per hour peak = 1,000,000 × 135 = 135M presence updates/hour
= 37,500 presence fan-outs/second
```

**Architecture:**
```
User connects → Chat Server detects connection:
  1. Write to Redis: SET presence:{user_id} "online" EX 65
  2. Write to MySQL: UPDATE users SET last_seen = NULL WHERE user_id = ?
  3. Fetch user's contact list from MySQL/cache
  4. For each contact: lookup if contact is online (Redis check)
  5. For online contacts: publish presence event via Redis Pub/Sub
  6. Online contacts' chat servers receive event → push to connected clients

User disconnects or heartbeat timeout:
  1. Redis TTL expires (65s after last heartbeat)
  2. Record last_seen timestamp in MySQL
  3. Publish "offline" event to subscribers
```

**Privacy implementation:**
- If "Last seen" is set to "Nobody" → presence events generated but FILTERED before delivery
- Server still records presence for abuse detection (unusually long "online" times could indicate a bot)

**Optimization for large contact lists (500+ contacts):**
- Only fan out to contacts who have the user's chat currently OPEN (subscription model)
- Reduces fan-out from 150 contacts to average ~3 contacts (who actually have the chat open)

---

### Question 6: How would you handle media file uploads and downloads at scale?

**Answer:**
Media is the largest bandwidth consumer. Key design principles:

**Upload (Resumable Chunked Upload):**
```
1. Client requests upload URL: POST /media/upload-url
   → Server checks if file (by SHA-256 hash) already exists (deduplication)
   → If exists: return existing URL immediately (zero upload!)
   → If not: return pre-signed upload URL from object store

2. Client uploads in 512KB chunks (mobile-optimal)
   → Progress tracked server-side (Cassandra: upload_sessions table)
   → If connection drops: resume from last confirmed chunk

3. Client confirms upload complete: POST /media/confirm
   → Server triggers CDN invalidation/warmup
   → Returns media_url to include in chat message
```

**Download (CDN-accelerated):**
```
Media URL structure: https://mmg.whatsapp.net/{hash}/{media_id}
CDN (Akamai/CloudFlare) serves cached copies at 100+ edge locations
Cache TTL: 30 days for user media, unlimited for stickers/GIFs

If not in CDN cache:
  CDN fetches from origin (S3/distributed object store)
  Stores in edge cache
  Returns to user
```

**Encryption for media:**
- Media encrypted with a random AES-256 key on the client
- Encrypted blob uploaded to server
- AES key included in the chat message (encrypted with Signal Protocol)
- Receiver: decrypts message → gets media AES key → downloads encrypted blob → decrypts

Server stores only the encrypted blob. Cannot see media content.

---

### Question 7: How would you design WhatsApp to be horizontally scalable?

**Answer:**
Every layer must scale independently:

**Chat Server Layer (stateful but partitioned):**
```
Problem: WebSocket connections are stateful — user A's connection is on server S.
         Can't move A to another server without dropping and reconnecting.

Solution: Consistent hashing of user_id → server assignment.
         When scaling from 100 to 200 servers, only ~50% of users need reconnection.
         Connection registry in Redis: user_id → server_ip
         
Scaling: Add more Erlang nodes. Each node handles 1-2M connections.
         At 1B concurrent: 500-1000 nodes needed.
```

**Message Queue (Cassandra):**
```
Scale: Add more nodes. Cassandra is linearly scalable.
       Partition key = recipient_id → even distribution.
       More nodes → more throughput and storage.
       No downtime for scale-up (rolling addition).
```

**User/Group Data (MySQL with sharding):**
```
Read replicas: 1 primary + 5 replicas per shard (reads distributed)
Sharding: user_id % N_shards → shard number
Cross-shard queries: avoid (denormalize; accept eventual consistency)

MySQL → moved to more scalable store (HBase or Vitess) at very large scale
```

**CDN (Horizontal by nature):**
```
CDN inherently distributed.
More users → CDN automatically serves from nearest PoP.
Zero configuration scaling.
```

**Key scaling insight:** WhatsApp scaled from 50M to 2B users without architectural redesign, just more nodes. This is the payoff of designing for horizontal scalability from day one.

---

### Question 8: What would you do differently to handle the "WhatsApp Outage" scenario? (October 2021 outage — 6 hours of downtime)

**Answer:**
The October 2021 outage was actually a Facebook/Meta infrastructure issue (BGP routing tables removed), not WhatsApp-specific. But it's instructive.

**What happened:**
- Meta's backbone routers lost BGP routes to the internet
- DNS servers became unreachable (they were on Meta's network)
- WhatsApp's servers still ran but were unreachable from the internet for 6 hours

**How to design against this:**

**1. Multi-CDN / Multi-DNS strategy:**
```
Use 2+ DNS providers (e.g., Route53 + Cloudflare)
If Meta's DNS fails, Cloudflare's DNS still resolves whatsapp.com
Automatic failover with 30-second TTLs
```

**2. Anycast routing:**
```
Multiple BGP peers at each PoP
If one upstream provider drops routes, others continue
WhatsApp's PoPs should peer with 3+ transit providers
```

**3. Health check cascade:**
```
External monitoring (Pingdom, etc.) detects outage within 1 minute
Runbook: switch DNS to backup provider
Runbook: activate standby BGP announcements via alternate providers
```

**4. Graceful degradation:**
```
If servers unreachable: messages queue on client (try to send every 30 seconds)
When service restored: client drains queue immediately
Users see "Connecting..." for 6 hours but messages buffered locally
```

The lesson: Infrastructure failures are inevitable. Design for survivability, not just performance.

---

### Question 9: How does WhatsApp's key server prevent man-in-the-middle attacks?

**Answer:**
This is the fundamental security question for any E2E encrypted system. If you fetch Bob's public key from WhatsApp's server, how do you know WhatsApp didn't substitute its own key?

**WhatsApp's approach: Key Pinning + Safety Numbers**

**1. Key transparency (since 2023):**
WhatsApp publishes key-to-user mappings to an append-only log (similar to Certificate Transparency for SSL). Third-party auditors can verify that keys haven't been silently changed.

**2. Safety Numbers (Security Codes):**
Alice and Bob each compute: SHA-256(Alice_key || Bob_key) → 60-digit number.
They compare this number out-of-band (in person, phone call, or QR code scan).
If the numbers match → no MITM. If they differ → MITM detected.

In practice, less than 1% of users ever verify safety numbers. But the OPTION exists.

**3. Key change notifications:**
When Bob installs WhatsApp on a new device, his key changes.
Alice's client automatically downloads the new key.
Alice sees a security warning: "Bob's security code changed. Tap to verify."
This alerts Alice that something changed — could be a new device (legitimate) or MITM.

**4. The remaining vulnerability:**
WhatsApp as the key server can still theoretically:
- Substitute keys for specific users when ordered by government
- Silently add a device to a conversation
But they cannot do this silently (key transparency audit log) and cannot deny it if users verify safety numbers.

---

### Question 10: Design the WhatsApp architecture to handle 100x current load (20 billion users)

**Answer:**
100x scale requires rethinking geographic distribution fundamentally.

**Current state (2B users):** Multi-datacenter but relatively centralized.
**Target state (20B users):** Fully geo-distributed, regional autonomy.

**Changes required:**

**1. Full geographic sharding:**
```
Partition users by home region (assigned at registration, can migrate):
  Americas region: 5B users
  Europe/Africa region: 8B users  
  Asia-Pacific region: 7B users

Each region is fully self-sufficient:
  Own chat servers, own Cassandra cluster, own media store
  Own MySQL shards for user/group data

Cross-region messaging (US user → EU user):
  US chat server → Global message router → EU chat server
  Adds ~150ms latency (acceptable for async messaging)
```

**2. Database horizontal scaling:**
```
MySQL sharding insufficient at 20B users:
  Move to distributed SQL (CockroachDB, Spanner)
  Or: denormalize everything, use Cassandra for all user data
  Key-value lookup: user_id → user profile (Cassandra handles this well)
```

**3. Push notification at scale:**
```
20B users → can't rely solely on APNs/FCM (they have scale limits per app)
WhatsApp would need to work with Apple/Google for priority queuing
Or: develop own always-on background notification channel
     (Android allows persistent background services)
```

**4. Presence system redesign:**
```
At 20B users with presence:
  Fan-out problem: 10B users × 150 contacts × 60% online ratio
  = impossible to fan out synchronously
  
  Solution: Hierarchical presence
  - Gossip protocol between presence servers
  - Presence "regions" — only fans out within region
  - Cross-region presence with 60-second delay (trade-off accepted)
```

**5. Media storage:**
```
20B users sharing media: 50PB/day new media
Lifecycle management:
  - CDN hot storage: last 30 days (expensive, fast)
  - Warm storage: 30-365 days (cheaper, slightly slower)
  - Cold archive: >1 year (very cheap, slow — user rarely needs)
  - Auto-tiering based on access patterns
```

This is why Facebook acquired WhatsApp — access to Meta's global infrastructure, backbone fiber network, and CDN made scaling beyond 1B users tractable without building everything from scratch.

---

*End of Case Study 27: Design WhatsApp*

---

**Key Takeaways:**
1. Erlang's actor model enables millions of concurrent WebSocket connections per server
2. Ephemeral server-side message storage reduces costs and improves privacy simultaneously
3. Signal Protocol provides world-class E2E encryption through X3DH + Double Ratchet
4. Sender Key protocol solves the group message encryption fan-out problem elegantly
5. The "50 engineers for 2 billion users" achievement came from: Erlang, FreeBSD, XMPP, and relentless simplicity
6. Every architectural decision involved explicit trade-offs — understand what you're giving up
7. Horizontal scalability must be designed in from day one; it cannot be bolted on later
