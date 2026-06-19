# System Design Case Study: Design Uber

## Table of Contents
1. Introduction & Scale Numbers
2. Requirements Gathering
3. Back-of-Envelope Estimation
4. High-Level Design
5. Deep Dive: Core Components
6. Data Model
7. API Design
8. Scale Deep Dive
9. Real-World Architecture (How Uber Actually Does It)
10. Trade-offs
11. Agent Discussion (Junior vs Senior Engineer)
12. Top 10 Interview Questions & Answers

---

## 1. Introduction & Scale Numbers

Uber is a ride-hailing platform that connects passengers (riders) with drivers in real time. It operates at a scale that makes almost every design decision non-trivial.

### Current Scale (as of 2024)
- **5 million+ trips per day** globally
- **130+ countries**, 10,000+ cities
- **6 million+ active drivers** on the platform
- **150 million+ monthly active users**
- **~28 million trips per day** at peak (pre-COVID peak)
- Driver location updates: **every 4 seconds** per active driver
- At 1M active drivers simultaneously → **250,000 GPS writes/second**
- Trip matching latency target: **< 5 seconds** for driver match
- Surge pricing recalculates: **every 1 minute** per geofence cell

### Why This Is Hard
1. **Real-time location tracking** of millions of moving objects
2. **Matching** supply (drivers) to demand (riders) in milliseconds
3. **Geo-spatial queries** ("find me the nearest 10 drivers within 3km")
4. **Surge pricing** computed on live supply/demand signal per micro-region
5. **Global scale** with regional data sovereignty requirements
6. **Payment processing** across 130+ countries with different currencies/methods

---

## 2. Requirements Gathering

### Functional Requirements

#### Rider Side
- Rider can open the app and see available drivers nearby on a map
- Rider can request a ride specifying pickup and dropoff location
- Rider receives real-time ETA for driver arrival
- Rider can track driver's live location on map during pickup and trip
- Rider receives push notification when driver is assigned, arrives, and trip ends
- Rider can rate the driver and view trip history
- Rider is charged automatically via saved payment method

#### Driver Side
- Driver can toggle availability (go online/offline)
- Driver app sends GPS location every 4 seconds when online
- Driver receives ride requests with rider's pickup location and ETA
- Driver can accept or decline requests (decline = penalty in some markets)
- Driver navigates using in-app maps (Uber Maps or Google Maps)
- Driver sees earnings in real time
- Driver can cash out daily

#### Platform Side
- Match the nearest available driver to a rider request
- Compute real-time surge pricing per geo zone
- Support ETA computation for pickup and dropoff
- Fraud detection on payments and trip anomalies
- Support cancellation (rider or driver) with cancellation fee logic
- Support scheduled rides (book up to 30 days in advance)

### Non-Functional Requirements
- **High availability**: 99.99% uptime (< 52 minutes downtime/year)
- **Low latency**: Driver match in < 5 seconds, location update latency < 1 second
- **Consistency**: Trip state machine must be consistent (no double-booking a driver)
- **Durability**: Trip and payment records must never be lost
- **Global scale**: Must work across every timezone, currency, regulatory environment
- **Partition tolerance**: Network partitions between regions must degrade gracefully

### Out of Scope
- UberEats (food delivery — separate system)
- Uber Freight
- Driver background check system
- Detailed fraud detection internals

---

## 3. Back-of-Envelope Estimation

### Active Drivers & Location Updates
```
Active drivers (global peak):        ~2,000,000
GPS update frequency:                every 4 seconds
Location writes/second:              2,000,000 / 4 = 500,000 writes/sec
Each location record size:           ~100 bytes (lat, lng, timestamp, driver_id, heading, speed)
Location write throughput:           500,000 * 100 bytes = 50 MB/sec
Location data per day (if stored):   50 MB/sec * 86,400 sec = ~4.3 TB/day
```

> We do NOT need to store all historical location points forever. We only need:
> - The CURRENT location of each driver (for matching) → in-memory store
> - Recent path during a trip (for fare calculation) → stored per trip
> - Historical analytics → sampled and sent to data warehouse

### Trip Volume
```
Trips per day:                       5,000,000
Average trip duration:               15 minutes
Peak hour factor:                    3x average
Peak trips/second:                   5,000,000 / 86,400 * 3 ≈ 174 trips/sec
Trip request QPS (with retries):     ~500 QPS
Trip record size:                    ~2 KB (metadata + waypoints)
Trip storage per year:               5M * 365 * 2 KB ≈ 3.65 TB/year
```

### Matching Queries (Geo Lookups)
```
Every trip request triggers a geo lookup:
QPS for geo queries:                 ~500/sec
Each geo query: "find drivers within 3km of lat/lng"
We need this answered in < 100ms
```

### Surge Pricing
```
Number of geo cells (H3 resolution 7):  ~100,000 active cells globally
Surge recalculation interval:           every 60 seconds
Surge calculations/second:              100,000 / 60 ≈ 1,667 calculations/sec
Each calculation: count supply (drivers) and demand (requests) in cell
```

### Storage Summary
```
Driver current location (in-memory): 6M drivers * 200 bytes = 1.2 GB RAM (fits in Redis cluster)
Trip records (per year):              ~3.65 TB (PostgreSQL + archive to cold storage)
Location history during trips:        ~10 TB/year (Cassandra)
Payment records:                      ~500 GB/year
Total persistent storage:             ~15 TB/year
```

---

## 4. High-Level Design

### System Components Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           UBER SYSTEM ARCHITECTURE                      │
└─────────────────────────────────────────────────────────────────────────┘

  ┌──────────────┐          ┌──────────────┐
  │  Rider App   │          │  Driver App  │
  │  (iOS/Android│          │  (iOS/Android│
  └──────┬───────┘          └──────┬───────┘
         │                         │
         │ HTTPS/WebSocket          │ HTTPS + GPS stream
         ▼                         ▼
  ┌────────────────────────────────────────────────────┐
  │                  API Gateway / Load Balancer        │
  │         (Rate limiting, Auth, SSL termination)      │
  └──────────────────────────┬─────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
  ┌──────────┐        ┌─────────────┐      ┌──────────────┐
  │  Location │        │   Trip      │      │  Matching    │
  │  Service  │        │  Service    │      │  Service     │
  │           │        │             │      │              │
  │ Receives  │        │ Manages     │      │ Finds best   │
  │ GPS every │        │ trip state  │      │ driver for   │
  │ 4 seconds │        │ machine     │      │ rider        │
  └─────┬─────┘        └──────┬──────┘      └──────┬───────┘
        │                     │                    │
        ▼                     │                    │
  ┌──────────┐                │                    │
  │  Redis   │◄───────────────┘                    │
  │ Cluster  │◄────────────────────────────────────┘
  │          │
  │ Driver   │    ┌─────────────────────────────────────────┐
  │ Location │    │           Message Queue (Kafka)          │
  │ (Current)│    │                                          │
  │          │    │  Topics:                                 │
  │ Trip     │    │  - location-updates                      │
  │ State    │    │  - trip-events                           │
  └──────────┘    │  - payment-events                        │
                  │  - notifications                          │
                  └──────────────┬──────────────────────────┘
                                 │
        ┌────────────────────────┼────────────────────┐
        │                        │                    │
        ▼                        ▼                    ▼
  ┌──────────────┐      ┌──────────────┐      ┌─────────────┐
  │  Surge       │      │  Payment     │      │ Notification│
  │  Pricing     │      │  Service     │      │ Service     │
  │  Service     │      │              │      │             │
  │              │      │ Stripe/Braintree    │ Push / SMS  │
  │  H3 hexagons │      │ Fraud detect │      │ (FCM/APNs)  │
  └──────┬───────┘      └──────┬───────┘      └─────────────┘
         │                     │
         ▼                     ▼
  ┌──────────────┐      ┌──────────────┐
  │  PostgreSQL  │      │  PostgreSQL  │
  │  (Trip/User  │      │  (Payment    │
  │   Records)   │      │   Records)   │
  └──────────────┘      └──────────────┘

  ┌───────────────────────────────────────────────────────────┐
  │                    Maps & Routing Layer                    │
  │                                                           │
  │   ┌────────────┐  ┌────────────┐  ┌──────────────────┐   │
  │   │  ETA       │  │  Route     │  │  Geo-coding      │   │
  │   │  Service   │  │  Engine    │  │  Service         │   │
  │   └────────────┘  └────────────┘  └──────────────────┘   │
  │   (Uses HERE Maps / Google Maps API or Uber's own maps)   │
  └───────────────────────────────────────────────────────────┘
```

---

## 5. Deep Dive: Core Components

### 5.1 Driver Location Service

The location service is the most write-heavy component in the system.

**Flow:**
1. Driver app sends GPS coordinates every 4 seconds via WebSocket
2. Location Service receives the update
3. Writes current location to **Redis** (fast, in-memory, per-driver key)
4. Publishes event to **Kafka** `location-updates` topic
5. Location history consumer writes to **Cassandra** (for trip replay/dispute)

**Why Redis for current location?**
- O(1) lookup by driver_id
- Supports **Geo commands**: `GEOADD`, `GEORADIUS` (finds drivers within radius)
- Data fits in RAM: 6M drivers × 200 bytes = ~1.2 GB
- Sub-millisecond reads for the matching service

**Redis Geo Commands:**
```
GEOADD drivers:online <longitude> <latitude> <driver_id>
GEORADIUS drivers:online <longitude> <latitude> 3 km ASC COUNT 10
GEORADIUSBYMEMBER drivers:online <driver_id> 3 km ASC
```

**Location Expiry:**
- If a driver goes offline, we set TTL on their Redis key: `EXPIRE driver:<id> 30`
- This auto-removes stale drivers from the active set

**Cassandra for Location History:**
- Partition key: `driver_id`
- Clustering key: `timestamp`
- Allows efficient "get all locations for driver X during trip Y" queries
- Time-series data fits Cassandra's model perfectly

### 5.2 Geo-Spatial Indexing

Finding the nearest driver is a **geo-spatial problem**. There are three main approaches:

#### Option A: Geohashing
- Divide Earth into a grid of cells, each with a string key (e.g., "dr5ru73")
- Nearby cells share a common prefix ("dr5ru7" covers a larger area)
- **Pro**: Simple prefix lookup, easy to implement
- **Con**: Edge effects — two locations on opposite sides of a cell boundary appear far apart even if physically close. Must always check neighboring cells too.

```
Geohash precision:
- 1 char  → ±2500 km
- 4 chars → ±20 km
- 6 chars → ±0.6 km  ← good for city block level
- 8 chars → ±0.019 km (19 meters)
```

#### Option B: QuadTree
- Recursively subdivide 2D space into four quadrants
- Each leaf node stores a list of drivers
- Dynamically splits cells when driver density is too high
- **Pro**: Adapts to driver density (more cells in NYC, fewer in rural areas)
- **Con**: Complex to implement and keep balanced in real-time

```
QuadTree Example:
                Root
              /  |  \  \
           NW   NE   SW  SE
           |    |
        (split if >k drivers)
        /  |  \  \
      NW  NE  SW  SE
```

#### Option C: H3 (Uber's Actual Choice)
- Hierarchical hexagonal grid system open-sourced by Uber
- Hexagons are **superior to squares** because all 6 neighbors are equidistant
- 16 resolution levels (0 = globe, 15 = ~1m² cell)
- Resolution 7 → ~5.16 km² per cell (used for city-level surge pricing)
- Resolution 9 → ~0.105 km² per cell (used for precise driver lookup)

```
H3 Hexagonal Grid:

    /‾\   /‾\   /‾\
   | A | | B | | C |
    \_/   \_/   \_/
   /‾\   /‾\   /‾\
  | D | | E | | F |
   \_/   \_/   \_/

Each hex's center is equidistant from all 6 neighbors.
Cell E's neighbors: A, B, C, D, F + one more.

For square grids, diagonal neighbors are √2 farther than cardinal ones.
```

**Why Uber chose H3:**
1. Hexagons tile without gaps or overlaps
2. Consistent neighbor distance simplifies radius lookups
3. Multi-resolution — you can instantly get the parent cell (zoom out) or child cells (zoom in)
4. Compact string representation (`8928308280fffff`)

### 5.3 Matching Service (Dispatch System)

The matching service pairs incoming ride requests with available drivers.

**Algorithm Overview:**
1. Rider requests a ride with pickup location
2. Matching Service asks Location Service: "Give me all available drivers within 3km"
3. For each candidate driver, compute: **score = f(ETA, rating, car_type, acceptance_rate)**
4. Select the highest-scoring driver
5. Send offer to that driver via push notification
6. If driver doesn't respond in 10 seconds → try next best driver
7. Repeat until match is found or timeout (→ "no drivers available")

**Matching Score Formula:**
```
score = w1 * (1/ETA) + w2 * driver_rating + w3 * acceptance_rate + w4 * trip_count_today
```

Where weights can be tuned based on market conditions.

**State Machine for Matching:**
```
RIDER_REQUEST_RECEIVED
       │
       ▼
FINDING_DRIVER (searching geo index)
       │
       ▼
DRIVER_OFFER_SENT ──── timeout ──► NEXT_DRIVER
       │
  driver accepts
       │
       ▼
DRIVER_ASSIGNED
       │
       ▼
DRIVER_EN_ROUTE
       │
  driver arrives
       │
       ▼
DRIVER_ARRIVED
       │
  rider boards
       │
       ▼
TRIP_IN_PROGRESS
       │
  dropoff reached
       │
       ▼
TRIP_COMPLETED ──► PAYMENT_PROCESSING ──► TRIP_PAID
```

**Why not use a simple "nearest driver" algorithm?**
- Nearest by straight-line distance ≠ nearest by road ETA
- A driver 500m away in traffic may be slower than one 2km away on a highway
- Acceptance rate matters — don't keep offering to drivers who always decline
- Load balancing — a driver who has done 20 trips today may need a break

### 5.4 Surge Pricing Engine

Surge pricing is Uber's dynamic pricing mechanism. When demand > supply, price multiplier increases.

**Inputs:**
- Active rider requests in a geo cell (demand)
- Available drivers in a geo cell (supply)
- Historical baseline demand for this cell at this time

**Algorithm:**
```
supply_demand_ratio = available_drivers / open_ride_requests

if supply_demand_ratio < 0.5:   surge = 2.5x
elif supply_demand_ratio < 0.8: surge = 2.0x
elif supply_demand_ratio < 1.0: surge = 1.5x
elif supply_demand_ratio < 1.5: surge = 1.2x
else:                           surge = 1.0x
```

**Implementation:**
1. Every 60 seconds, a **surge calculator** runs for each H3 cell
2. It reads driver count and request count from Redis
3. Applies the formula above (actually more complex with ML)
4. Writes surge multipliers back to Redis with 90-second TTL
5. Rider app reads surge multiplier when showing price estimate

**Rate limiting on surge changes:**
- Surge can only increase by 0.5x per 60-second interval (prevents spikes)
- Must show rider the surge price and get explicit confirmation before booking

### 5.5 Trip Lifecycle & State Machine

Trips go through well-defined states. State transitions must be **atomic and consistent**.

```
REQUEST ──► SEARCHING ──► DRIVER_ASSIGNED ──► PICKUP ──► IN_TRIP ──► COMPLETED
                │                                                          │
                └── NO_DRIVERS_FOUND                            PAYMENT_FAILED
                                                                     │
                                                              RETRY_PAYMENT(3x)
                                                                     │
                                                              PAYMENT_COLLECTED
```

**Why PostgreSQL for trip state?**
- ACID transactions prevent double-booking
- `SELECT FOR UPDATE` locks the driver record during assignment
- Referential integrity: trip_id → rider_id → driver_id all constrained

**Preventing double assignment:**
```sql
BEGIN;
SELECT * FROM drivers WHERE id = :driver_id AND status = 'available' FOR UPDATE;
-- If row returned, proceed; if no row, driver already taken
UPDATE drivers SET status = 'assigned', current_trip_id = :trip_id WHERE id = :driver_id;
INSERT INTO trips (id, rider_id, driver_id, status, ...) VALUES (...);
COMMIT;
```

### 5.6 Payment Processing

**Components:**
1. **Fare Calculation Service**: Computes fare = base_fare + time_rate × minutes + distance_rate × km + surge_multiplier
2. **Payment Gateway**: Integrates with Stripe / Braintree / local payment providers
3. **Wallet Service**: Manages Uber Cash, promo credits, Uber rewards
4. **Fraud Detection**: ML model flags suspicious payments in real-time

**Payment Flow:**
```
Trip Ends
    │
    ▼
Fare Calculation (route + time + surge)
    │
    ▼
Apply Promotions/Credits (if any)
    │
    ▼
Attempt Charge (primary payment method)
    │
    ├── Success ──► Send receipt email/push
    │
    └── Failure ──► Retry with exponential backoff
                        │
                        └── Still fails ──► Mark as "outstanding balance"
                                             Block app until paid
```

**Currency & International Payments:**
- Uber maintains local payment processor integrations for each country
- Some countries: cash payments (driver collects, Uber takes cut from weekly payout)
- Payout to drivers: weekly ACH / local bank transfer

### 5.7 Notification System

Notifications must be **fast and reliable**. A missed "driver arriving" notification is a bad UX.

**Channels:**
- **Push (FCM/APNs)**: Primary for both iOS and Android
- **SMS (Twilio)**: Fallback when push fails (user has push disabled)
- **In-app WebSocket**: Real-time connection for driver location updates on map

**Architecture:**
```
Kafka Topic: notifications
    │
    ▼
Notification Worker (consumer group)
    │
    ├──► FCM (Android) ──► Driver/Rider Android app
    │
    ├──► APNs (iOS) ──► Driver/Rider iOS app
    │
    └──► Twilio (SMS) ──► Phone number (fallback)
```

**Notification types and priorities:**
- CRITICAL (driver matched, driver arriving): send push + SMS simultaneously
- HIGH (trip completed, payment confirmed): push only
- MEDIUM (promotions, ratings requests): push, batched
- LOW (newsletters): email only

### 5.8 Maps & Routing

Uber has invested heavily in its own mapping infrastructure.

**Components:**
1. **Routing Engine**: Given A → B, returns turn-by-turn directions
2. **ETA Engine**: Predicts arrival time accounting for real-time traffic
3. **Map Tiles Service**: Serves map imagery to apps (vector tiles)
4. **Address Geocoding**: Converts "1600 Pennsylvania Ave" → (38.8977, -77.0366)
5. **Reverse Geocoding**: Converts GPS coordinates → human-readable address

**ETA Calculation Factors:**
- Road network graph (OpenStreetMap + Uber's edits)
- Real-time traffic from Uber's own fleet (anonymized GPS traces)
- Historical traffic patterns by hour/day
- Weather conditions
- Special events (concert ending → surge in traffic)

**Why not just use Google Maps API?**
- Cost: at 5M trips/day, Maps API calls would cost tens of millions/year
- Control: Uber can tune the routing for driver earnings optimization
- Data: Uber's own driver GPS traces are a goldmine for traffic data
- Uber Maps is now used in 70% of Uber trips

---

## 6. Data Model

### Core Tables (PostgreSQL)

```sql
-- Users (riders and drivers share this table)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    phone           VARCHAR(20) UNIQUE NOT NULL,
    email           VARCHAR(255) UNIQUE,
    name            VARCHAR(255) NOT NULL,
    user_type       ENUM('rider', 'driver', 'both'),
    rating          DECIMAL(3,2) DEFAULT 5.00,
    rating_count    INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Vehicles (drivers can have multiple vehicles)
CREATE TABLE vehicles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    driver_id       UUID NOT NULL REFERENCES users(id),
    make            VARCHAR(100),
    model           VARCHAR(100),
    year            INTEGER,
    license_plate   VARCHAR(20) NOT NULL,
    color           VARCHAR(50),
    vehicle_type    ENUM('sedan', 'suv', 'xl', 'lux', 'moto'),
    active          BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Trips (the core entity)
CREATE TABLE trips (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rider_id            UUID NOT NULL REFERENCES users(id),
    driver_id           UUID REFERENCES users(id),
    vehicle_id          UUID REFERENCES vehicles(id),
    status              ENUM('requested', 'searching', 'driver_assigned',
                             'driver_en_route', 'driver_arrived',
                             'in_progress', 'completed', 'cancelled'),
    pickup_lat          DECIMAL(10,8) NOT NULL,
    pickup_lng          DECIMAL(11,8) NOT NULL,
    pickup_address      TEXT,
    dropoff_lat         DECIMAL(10,8),
    dropoff_lng         DECIMAL(11,8),
    dropoff_address     TEXT,
    actual_start_lat    DECIMAL(10,8),
    actual_start_lng    DECIMAL(11,8),
    actual_end_lat      DECIMAL(10,8),
    actual_end_lng      DECIMAL(11,8),
    requested_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    matched_at          TIMESTAMPTZ,
    pickup_at           TIMESTAMPTZ,
    dropoff_at          TIMESTAMPTZ,
    estimated_distance  DECIMAL(10,3),  -- km
    actual_distance     DECIMAL(10,3),  -- km
    estimated_duration  INTEGER,        -- seconds
    actual_duration     INTEGER,        -- seconds
    surge_multiplier    DECIMAL(4,2) DEFAULT 1.00,
    base_fare           DECIMAL(10,2),
    fare_distance       DECIMAL(10,2),
    fare_time           DECIMAL(10,2),
    total_fare          DECIMAL(10,2),
    currency            VARCHAR(3),
    trip_type           ENUM('standard', 'xl', 'lux', 'pool', 'moto'),
    cancellation_reason TEXT,
    city_id             INTEGER NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Indexes for trips
CREATE INDEX idx_trips_rider_id    ON trips(rider_id);
CREATE INDEX idx_trips_driver_id   ON trips(driver_id);
CREATE INDEX idx_trips_status      ON trips(status);
CREATE INDEX idx_trips_requested_at ON trips(requested_at);

-- Payments
CREATE TABLE payments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id             UUID NOT NULL REFERENCES trips(id),
    rider_id            UUID NOT NULL REFERENCES users(id),
    amount              DECIMAL(10,2) NOT NULL,
    currency            VARCHAR(3) NOT NULL,
    status              ENUM('pending', 'processing', 'success', 'failed', 'refunded'),
    payment_method_type ENUM('card', 'cash', 'wallet', 'paypal'),
    payment_method_id   VARCHAR(255),   -- Stripe payment method ID
    processor_charge_id VARCHAR(255),   -- Stripe charge ID
    attempted_at        TIMESTAMPTZ,
    succeeded_at        TIMESTAMPTZ,
    failed_reason       TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Driver earnings
CREATE TABLE driver_earnings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    driver_id       UUID NOT NULL REFERENCES users(id),
    trip_id         UUID NOT NULL REFERENCES trips(id),
    gross_amount    DECIMAL(10,2) NOT NULL,
    uber_commission DECIMAL(10,2) NOT NULL,
    net_amount      DECIMAL(10,2) NOT NULL,
    currency        VARCHAR(3) NOT NULL,
    week_start_date DATE NOT NULL,
    paid_out        BOOLEAN DEFAULT FALSE,
    paid_out_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Redis Data Structures

```
# Current driver location (Geo index)
Key: "geo:drivers:online"
Type: Sorted Set (Redis Geo)
Data: GEOADD geo:drivers:online -73.9857 40.7484 "driver_uuid_123"

# Driver metadata (fast lookup)
Key: "driver:<driver_id>"
Type: Hash
Fields: status, vehicle_type, rating, lat, lng, last_seen_at

# Trip state cache (reduce DB hits)
Key: "trip:<trip_id>"
Type: Hash
Fields: status, rider_id, driver_id, pickup_lat, pickup_lng, surge_multiplier

# Surge multipliers by H3 cell
Key: "surge:<h3_cell_id>"
Type: String
Value: "1.8"
TTL: 90 seconds

# Rate limiting per user
Key: "ratelimit:rider:<rider_id>:requests"
Type: String (counter)
TTL: 60 seconds
```

### Cassandra Schema (Location History)

```
-- Location history during trips (for dispute resolution, fare audit)
CREATE TABLE location_history (
    driver_id   UUID,
    trip_id     UUID,
    recorded_at TIMESTAMP,
    lat         DOUBLE,
    lng         DOUBLE,
    speed       FLOAT,
    heading     SMALLINT,
    accuracy    FLOAT,
    PRIMARY KEY ((driver_id, trip_id), recorded_at)
) WITH CLUSTERING ORDER BY (recorded_at ASC)
  AND default_time_to_live = 7776000;  -- 90 days TTL
```

---

## 7. API Design

### Rider APIs

```
# Request a ride
POST /v2/trips/request
Body: {
    "pickup": { "lat": 40.7484, "lng": -73.9857, "address": "Empire State Building" },
    "dropoff": { "lat": 40.7128, "lng": -74.0060, "address": "Wall Street" },
    "trip_type": "standard",
    "payment_method_id": "pm_abc123"
}
Response: {
    "trip_id": "trip_xyz789",
    "status": "searching",
    "estimated_wait_seconds": 4,
    "surge_multiplier": 1.5,
    "estimated_fare": { "min": 18.50, "max": 24.00, "currency": "USD" }
}

# Get trip status (poll or WebSocket)
GET /v2/trips/{trip_id}
Response: {
    "trip_id": "trip_xyz789",
    "status": "driver_en_route",
    "driver": {
        "id": "driver_abc",
        "name": "John D.",
        "rating": 4.92,
        "vehicle": { "make": "Toyota", "model": "Camry", "color": "Silver", "plate": "ABC-123" },
        "current_location": { "lat": 40.7520, "lng": -73.9876 }
    },
    "eta_pickup_seconds": 180
}

# Cancel trip
DELETE /v2/trips/{trip_id}
Body: { "reason": "plans_changed" }
Response: { "cancelled": true, "cancellation_fee": 5.00 }
```

### Driver APIs

```
# Update driver location (high frequency)
PUT /v1/driver/location
Body: { "lat": 40.7520, "lng": -73.9876, "heading": 90, "speed": 25.5, "accuracy": 5.2 }
Response: 204 No Content

# Toggle online/offline
PUT /v1/driver/status
Body: { "status": "online" }  -- or "offline"
Response: { "status": "online", "active_surge_areas_nearby": [{ "h3": "8928...", "multiplier": 1.8 }] }

# Accept/decline ride offer
POST /v1/driver/trips/{trip_id}/respond
Body: { "action": "accept" }  -- or "decline"
Response: { "accepted": true, "rider": { "name": "Alice", "rating": 4.7 },
            "pickup": { "lat": 40.7484, "lng": -73.9857, "address": "...", "eta_seconds": 240 } }

# Arrive at pickup
POST /v1/driver/trips/{trip_id}/arrive

# Start trip (rider has boarded)
POST /v1/driver/trips/{trip_id}/start

# End trip (arrived at dropoff)
POST /v1/driver/trips/{trip_id}/end
Body: { "final_lat": 40.7128, "final_lng": -74.0060 }
```

### Internal APIs

```
# Geo: Find nearest available drivers
GET /internal/v1/geo/drivers/nearby?lat=40.7484&lng=-73.9857&radius_km=3&limit=10&vehicle_type=standard
Response: [
    { "driver_id": "d1", "lat": 40.7520, "lng": -73.9876, "distance_m": 420, "eta_seconds": 90, "rating": 4.9 },
    { "driver_id": "d2", "lat": 40.7460, "lng": -73.9830, "distance_m": 630, "eta_seconds": 135, "rating": 4.7 }
]

# Surge: Get multiplier for location
GET /internal/v1/surge?lat=40.7484&lng=-73.9857
Response: { "multiplier": 1.5, "h3_cell": "8928308280fffff", "expires_at": "2024-01-15T20:01:00Z" }
```

---

## 8. Scale Deep Dive

### Current Scale (5M trips/day)
The architecture described above handles this. Key numbers:
- Location writes: ~500K/sec → Redis Cluster (10 shards, 5K writes/sec each)
- Matching QPS: ~500/sec → Matching Service (10 pods, auto-scaled)
- Trip DB writes: ~500 QPS → PostgreSQL with connection pooling (PgBouncer)

### 10x Scale (50M trips/day)
```
Changes needed:
1. Location Service: Redis Cluster → 100 shards, or switch to custom in-memory store
2. Trip DB: PostgreSQL → Sharded by city_id or rider_id hash
   - 10 shards × PostgreSQL primary = distribute load
   - Read replicas for each shard (3 replicas for HA)
3. Matching Service: Geo partitioned
   - Each city/region has its own matching service instance
   - No cross-region matching needed anyway
4. Kafka: Increase partitions 10x, add more consumer groups
5. Location history: Cassandra auto-scales horizontally (just add nodes)
```

### 100x Scale (500M trips/day)
```
This is the "global at full capacity" scenario.

1. Location Service:
   - Move from Redis Geo to custom in-memory C++ service (lower overhead)
   - Partition by H3 parent cell (region-based sharding)
   - Separate location write path from read path

2. Matching:
   - Use HELM (Uber's internal event-driven matching system)
   - Move from request-response to event-driven matching
   - Publish "ride_request" event → matching consumers claim and match

3. Trip Storage:
   - Migrate from PostgreSQL to Schemaless (Uber's Cassandra-based system)
   - Trip writes distributed across 1000s of nodes
   - Secondary indexes via ElasticSearch for analytics queries

4. Global Distribution:
   - Active-active data centers (3 regions: Americas, EMEA, APAC)
   - Trip data lives in the region where the trip occurs
   - Global user profile replicated to all regions

5. Geo Index:
   - Hierarchical: Global → Country → City → H3 Cell
   - Each level served by different infrastructure tier
```

### 1000x Scale — Theoretical
At this scale, Uber would need:
- Dedicated hardware for location tracking (custom ASICs or FPGAs for UDP processing)
- Pre-computed matching grids (no real-time search, just look up precomputed best driver per cell)
- Prediction-based positioning (move drivers to predicted hotspots before demand spikes)
- Quantum-resistant encryption for payment data

---

## 9. Real-World Architecture (How Uber Actually Does It)

### DOSA — Domain-Oriented Microservice Architecture
Uber migrated from monolith → microservices → domain-oriented services:
- Grouped services into domains (Rider domain, Driver domain, Marketplace domain, Payments domain)
- Each domain owns its data and exposes well-defined APIs
- No direct DB access across domain boundaries

### HELM — High-throughput Event-driven Location Matching
Uber's internal system for driver-rider matching:
- Fully event-driven: driver location updates → Kafka → matching pipeline
- Uses Apache Flink for stream processing
- Geospatial partitioning: each Kafka partition handles a geographic region

### Schemaless (Uber's Cassandra Wrapper)
- Built on top of MySQL + Cassandra hybrid
- Cell-based data model: every entity is a "cell" (like a JSON document with indexing)
- Supports secondary indexes via separate index tables
- Handles Uber's 10+ trillion cells of data
- Similar to what people call "wide-column store with flexible schema"

### H3 in Production
- Uber processes location updates using H3 resolution 9 for precise matching
- Surge pricing computed at H3 resolution 7 (city block level)
- City-level analytics at H3 resolution 5

### Uber's Data Platform (HELM + Pinot + Presto)
```
Raw Events (Kafka)
       │
       ▼
Apache Flink (stream processing)
       │
       ├──► Apache Pinot (real-time OLAP, for dashboards)
       │
       └──► Hadoop HDFS (batch storage)
                   │
                   ▼
            Apache Hive + Presto (SQL analytics)
```

### Uber's Service Mesh: Ringpop + TChannel
- Ringpop: Consistent hashing ring for service discovery
- TChannel: RPC protocol (now migrated to gRPC)
- YARPC: Uber's own RPC wrapper with middleware

### Uber Eats vs Rides Architecture
- Separate matching algorithms (restaurant ETA vs. driver ETA)
- Shared infrastructure: Location Service, Payment Service, Notification Service
- Different surge pricing models

---

## 10. Trade-offs

### Trade-off 1: Consistency vs. Availability for Trip State
- **Strong consistency** (PostgreSQL): Prevents double-booking. If DB is down, riders can't book.
- **Eventual consistency** (Cassandra): Higher availability, but risk of double-booking.
- **Uber's choice**: Strong consistency for trip assignment (PostgreSQL with row-level locking), eventual consistency for analytics.

### Trade-off 2: Poll vs. WebSocket for Driver Location
- **Polling** (rider polls `/trips/{id}` every 2 seconds): Simple, stateless servers, but 2-second lag.
- **WebSocket**: Real-time updates, server maintains connection state, harder to scale.
- **Server-Sent Events (SSE)**: Unidirectional WebSocket, simpler but still stateful.
- **Uber's choice**: WebSocket for driver location on active trips (smooth map experience), polling acceptable for pre-match status.

### Trade-off 3: Geohash vs. H3 vs. QuadTree
- **Geohash**: Simple, but edge cases at cell boundaries. Good for basic use.
- **QuadTree**: Adapts to density, but complex dynamic rebalancing.
- **H3**: Best neighbor properties, hierarchical, open source — Uber's own creation.
- **Recommendation**: Use H3 for new systems; it's becoming the industry standard.

### Trade-off 4: Real-time Matching vs. Batch Matching (Pool Rides)
- Real-time: Match immediately, but miss potential pool partners nearby.
- Batch (wait 30 seconds): Find better pool matches, but adds latency.
- Uber Pool uses a 30-second window to batch pool requests.

### Trade-off 5: Driver ETA from Maps API vs. ML Model
- Maps API ETA: Accurate for routing, but expensive at scale.
- ML model: Trained on historical Uber trips, accounts for driver behavior, cheaper at scale.
- Uber uses its own ETA model which outperforms 3rd-party Maps APIs for ride-hailing.

---

## 11. Agent Discussion: Junior vs. Senior Engineer

**Q1: Junior**: How do we store the current location of 6 million drivers? Can we just use a database?

**A1: Senior**: Technically yes, but it won't scale. At 500,000 writes/second, a relational DB would be crushed. We use Redis with its native Geo commands. Redis Geo uses a sorted set under the hood, storing positions as encoded geohash scores. With a Redis cluster of 10 shards, each shard handles ~50,000 writes/second — well within Redis's capability (~100K-500K ops/sec per instance with pipelining.

---

**Q2: Junior**: Why do we need geohashing or H3? Why not just query `WHERE lat BETWEEN x1 AND x2 AND lng BETWEEN y1 AND y2`?

**A2: Senior**: Great question! That would work at tiny scale with a spatial index like PostGIS. But think about what happens at 2M drivers: `WHERE lat BETWEEN 40.7 AND 40.8 AND lng BETWEEN -74.0 AND -73.9` would scan a massive btree index across millions of rows on every request. H3 lets us pre-bucket drivers into hex cells. The matching query becomes: "give me drivers in cell X and its 6 neighbors" — a simple hash lookup instead of a range scan.

---

**Q3: Junior**: When matching a driver to a rider, what if two riders request simultaneously and we match them to the same driver?

**A3: Senior**: Classic race condition! We solve this with optimistic locking in PostgreSQL. When we decide to assign driver D to rider R, we do `UPDATE drivers SET status='assigned', current_trip_id=:trip_id WHERE id=:driver_id AND status='available'`. If another request already claimed that driver, the WHERE clause matches 0 rows and we get `rowsAffected = 0`. We then move on to the next best candidate. This is non-blocking and doesn't require distributed locks.

---

**Q4: Junior**: Should we use microservices or a monolith for Uber?

**A4: Senior**: At Uber's scale, microservices are the right choice — but the journey matters. Uber started as a monolith (in Python!), hit scaling issues, and migrated to microservices around 2014. The key insight is that different components have wildly different scaling needs: Location Service needs 500K writes/sec, Payment Service needs millisecond-accurate idempotency, Surge Pricing needs to run calculations every minute. Coupling these in a monolith means you can't scale them independently. Microservices let you scale each independently.

---

**Q5: Junior**: How does surge pricing work technically? Is it just a if-else statement?

**A5: Senior**: The basic logic is a ratio-based formula, but in production it's a trained ML model. Uber feeds in: supply count, demand count, historical patterns for this cell at this hour on this day-of-week, weather, nearby events, and cancellation rate. The model outputs a multiplier. The result is written to Redis with a 90-second TTL. Every rider app shows this multiplier when building a fare estimate. The key engineering challenge is computing this for 100,000+ geo cells every 60 seconds — that's 1,667 calculations/second, each reading from Redis. It's fast but needs careful partitioning.

---

**Q6: Junior**: What happens if the matching service goes down? Can riders still book?

**A6: Senior**: This is the "failure mode" question every interviewer wants you to address. If Matching Service goes down: 1) Load balancer health checks detect failure and stops sending traffic to that pod. 2) Kubernetes auto-restarts the pod. 3) During the 10-30 seconds of downtime, ride requests queue in Kafka — they don't get lost. 4) When matching service comes back, it processes the queued requests. Riders see "searching for driver" for slightly longer. For the payment and trip services, we use circuit breakers: if Payment Service is degraded, we complete the trip and retry payment asynchronously.

---

**Q7: Junior**: How do we handle the notification to the rider when the driver is 2 minutes away? What if the push notification fails?

**A7: Senior**: We use a tiered notification strategy. First, WebSocket: if the rider has the app open, the location update itself (which the app already receives every 4 seconds) triggers the "driver arriving" UI. If the app is backgrounded, we send FCM/APNs push with high priority. If push fails (user has notifications disabled, or device is offline), we send SMS via Twilio. The key is that these are triggered by the trip state machine: when the driver's ETA to pickup drops below 2 minutes (calculated from the location stream), the notification service fires.

---

**Q8: Junior**: How is Uber fare calculated? Is it just distance × price_per_km?

**A8: Senior**: It's more complex. The formula is: `Fare = base_fare + (per_minute_rate × trip_duration_minutes) + (per_km_rate × trip_distance_km)`. Then multiply by surge multiplier. There's also a minimum fare. Trip duration is tracked by timestamps (start_trip event to end_trip event). Trip distance is calculated from the GPS trace recorded in Cassandra — we sum the Haversine distances between consecutive GPS points. This is why GPS recording during trips is important: if a driver takes a detour, that shows up in the fare. There are also tolls (added separately) and fees (booking fee, airport surcharge, etc.).

---

**Q9: Junior**: What database should we use for storing trips? And why not MongoDB?

**A9: Senior**: PostgreSQL for trips, and here's why: Trips have strict ACID requirements. You cannot have a trip that charges a rider without a corresponding driver payout. Referential integrity enforced by foreign keys prevents orphaned records. Transactions ensure the trip is only in one consistent state at all times. MongoDB could work with careful application-level code, but it's easier to let the database enforce these constraints. That said, Uber actually uses a custom system called Schemaless (built on MySQL + Cassandra) which gives them the flexibility of a document store with indexing performance. At Uber's scale, "use PostgreSQL" becomes "use a sharded PostgreSQL-compatible system."

---

**Q10: Junior**: How does the app show the driver moving smoothly on the map? The GPS updates are only every 4 seconds.

**A10: Senior**: Client-side interpolation! Between GPS updates, the rider app uses the driver's last known position, heading, and speed to animate the marker smoothly. If the driver was at position A heading north at 30 km/h, the app estimates that in 1 second, the driver is ~8.3m further north and animates to that predicted position. When the next real GPS update arrives, the app smoothly corrects to the actual position. This technique (dead reckoning) is borrowed from navigation systems and makes the experience feel real-time even with 4-second actual updates.

---

**Q11: Junior**: What if Uber needs to be compliant with GDPR in Europe? Does that change the architecture?

**A11: Senior**: Yes, significantly. GDPR requires: (1) Data residency — European user data must stay in EU data centers. This means separate clusters per region. (2) Right to erasure — we must be able to delete a user's personal data. This is hard with append-only systems like Kafka and Cassandra. We use a "tombstoning" pattern: instead of deleting Cassandra rows, we write a null/redacted record and update the trip table. (3) Data minimization — we anonymize location data after 90 days. (4) Consent management — riders must opt in to sharing data with 3rd parties. Architecture change: regional deployments with data sovereignty boundaries between EU, US, and APAC.

---

**Q12: Junior**: I heard Uber had a big outage in 2016. What happened and how did they fix it?

**A12: Senior**: Uber has had several notable incidents. One common failure pattern is "cascading failure": Service A is slow → Service B times out waiting for A → Service B's thread pool fills up → Service B appears down to Service C → everything falls over. The fix is **circuit breakers**: if calls to Service A fail more than 50% in the last 10 seconds, stop calling A and return a cached/fallback response. Uber uses Hystrix-style circuit breakers. Another fix: **bulkheads** — separate thread pools for critical vs. non-critical operations so a surge in low-priority tasks doesn't block high-priority ones.

---

**Q13: Junior**: How would I explain Uber's architecture in a 45-minute interview?

**A13: Senior**: Follow the framework: (1) Requirements 5 min, (2) Estimation 5 min, (3) High-level diagram 10 min, (4) Deep dive on 2-3 components 20 min, (5) Trade-offs 5 min. For Uber, the "wow" moments interviewers look for: (a) Knowing that geo-indexing is the core technical challenge, (b) Being specific about Redis Geo commands or H3 hexagons — not just saying "use a cache," (c) Addressing the race condition in driver assignment with database-level locking, (d) Knowing Kafka is used as the backbone to decouple services, (e) Mentioning that location data is in-memory (Redis) but trip history is in a persistent store (Cassandra). Show you understand WHY each choice was made, not just what.

---

**Q14: Junior**: Why does Uber use WebSockets for location updates instead of polling?

**A14: Senior**: Both work, but WebSocket is more efficient at scale. With polling, if you have 5M active trips and the rider app polls every 2 seconds: `5M / 2 = 2.5M HTTP requests/second` just for location polling. Each request has TCP handshake overhead (unless HTTP/2 or keep-alive). With WebSocket, each active trip maintains one persistent connection. Server pushes updates when the driver's location changes. The connection overhead is paid once. The tradeoff is that WebSocket connections are stateful — your load balancer can't just route to any server; it must route to the server that owns that connection. Uber uses sticky sessions (consistent hashing on trip_id) to handle this.

---

**Q15: Junior**: What's the hardest part of designing Uber?

**A15: Senior**: The hardest part is the **geo-spatial matching at real-time scale**. Everything else (payments, notifications, user management) is solved by existing patterns. But handling 500,000 location updates per second, indexing them for sub-100ms spatial queries, and doing this globally with partition tolerance — that's where the real engineering lives. H3 is the key insight: by pre-partitioning the world into hexagonal cells, you turn an O(n) "find nearest neighbor in 6M points" problem into an O(1) "look up drivers in this cell and its 6 neighbors" problem. The second hardest part is the trip state machine: ensuring exactly-once semantics when transitioning states across a distributed system, preventing race conditions in driver assignment, and handling network failures at every step.

---

## 12. Top 10 Interview Questions with Detailed Answers

### Q1: "Walk me through how a rider requests a ride end-to-end."

**Answer:**
1. Rider taps "Request Uber" in the app.
2. App sends POST `/trips/request` with pickup/dropoff coords.
3. API Gateway authenticates, rate-limits, routes to Trip Service.
4. Trip Service creates a trip record in PostgreSQL (status: 'searching').
5. Trip Service publishes `trip.requested` event to Kafka.
6. Matching Service (Kafka consumer) picks up the event.
7. Matching Service queries Redis Geo for available drivers within 3km.
8. Matching Service scores candidates (ETA, rating) and selects best driver.
9. Matching Service sends push notification to driver's app via Notification Service.
10. Driver accepts → trip record updated (driver_id, status: 'driver_assigned').
11. Kafka event `trip.driver_assigned` triggers Notification Service → rider gets push notification.
12. Rider's app WebSocket connection receives driver details + live location.
13. Trip state machine progresses: driver_en_route → driver_arrived → in_progress → completed.
14. On trip completion: Fare Calculation Service computes fare from GPS trace + time.
15. Payment Service charges rider's saved card.
16. Both rider and driver receive receipts via push notification.

**Total time from request to match: target < 5 seconds.**

---

### Q2: "How do you handle 500,000 location writes per second?"

**Answer:**
Use a multi-tiered approach:
- **Redis Cluster** with 20 shards. Each shard handles ~25,000 writes/sec (well within Redis's 100K+ ops/sec capability).
- Driver location key: `GEOADD geo:drivers:online <lng> <lat> <driver_id>`. This updates if driver_id exists, inserts if new.
- Additionally maintain `HSET driver:<id> lat <lat> lng <lng> updated_at <ts>` for fast per-driver metadata.
- Shard by consistent hash of driver_id so a given driver always goes to the same shard (avoids cross-shard GEO queries).
- **Kafka** receives all location events (async, non-blocking): Driver App → Location Service → (sync Redis write) + (async Kafka publish) → Cassandra for history.
- The Kafka write is fire-and-forget from the Location Service's perspective. It doesn't wait for Cassandra.
- **Connection pooling**: Driver apps maintain persistent WebSocket/gRPC connections to the Location Service. Avoids TCP handshake overhead on every 4-second update.

---

### Q3: "How does surge pricing work and how do you compute it at scale?"

**Answer:**
Surge pricing is a supply/demand ratio per geo cell, recomputed every 60 seconds.

**Implementation:**
1. Redis maintains two counters per H3 cell (resolution 7):
   - `supply:<cell_id>` = count of available drivers in that cell
   - `demand:<cell_id>` = count of open ride requests in that cell
2. When a driver enters/leaves a cell, increment/decrement the supply counter.
3. When a rider requests/cancels a ride, increment/decrement the demand counter.
4. A **Surge Calculator** service runs every 60 seconds:
   - For each active H3 cell, read supply and demand from Redis.
   - Compute ratio and apply the surge table (or ML model).
   - Write `SETEX surge:<cell_id> 90 <multiplier>` (90-second TTL ensures stale data expires).
5. Rider app reads the surge multiplier for its H3 cell before displaying the price estimate.

**Scale**: 100,000 active cells × 60-second interval = 1,667 Surge calculations/sec. Each calculation is two Redis reads + one write. At 50µs per Redis operation: 1,667 × 3 × 50µs = 250ms of Redis time, distributed across the Surge Calculator cluster. Trivially parallelizable.

---

### Q4: "How do you prevent a driver from being matched to two riders simultaneously?"

**Answer:**
Database-level optimistic locking:

```sql
-- Step 1: Attempt to claim the driver atomically
UPDATE drivers
SET status = 'assigned',
    current_trip_id = :new_trip_id,
    updated_at = NOW()
WHERE id = :driver_id
  AND status = 'available'
  AND current_trip_id IS NULL;

-- Step 2: Check if we won the race
-- If rows_affected = 1, we got the driver. Proceed with assignment.
-- If rows_affected = 0, another request beat us. Try the next driver.
```

Additionally, in Redis: `SET driver:<id>:lock <trip_id> NX EX 30` (set if not exists, 30-second TTL). If NX returns nil, someone else has this driver. The DB transaction is the source of truth; Redis is a fast pre-check that reduces DB contention.

For the race condition where Matching Service 1 and Matching Service 2 both pick driver D:
- Both send the UPDATE query simultaneously.
- PostgreSQL's row-level lock ensures only one succeeds.
- The loser gets 0 rows affected and picks the next driver.

---

### Q5: "How would you design the ETA system?"

**Answer:**
ETA = f(route, traffic, driver behavior)

**Components:**
1. **Road Network Graph**: Directed weighted graph where nodes = road intersections, edges = road segments. Edge weight = travel time (not distance). Stored in a graph database or adjacency list in memory.
2. **Routing Algorithm**: Dijkstra's or A* for shortest time path. Uber uses a bidirectional Dijkstra (from both source and destination simultaneously) for speed.
3. **Traffic Layer**: Overlay real-time traffic weights on the road graph. Sources: Uber's own GPS fleet (anonymized), HERE Maps traffic API, historical patterns.
4. **ML ETA Model**: Final ETA = routing_estimate × correction_factor. The correction factor is learned from: driver's acceptance/speed patterns, time of day, day of week, weather, local events.
5. **Pre-computation**: For popular routes (airport → downtown), pre-compute ETAs every 5 minutes and cache in Redis. On-demand computation only for novel routes.

**Serving latency**: Must return ETA in < 200ms. Achieved via: pre-computed popular route cache, A* bidirectional search with spatial pruning, in-memory road graph (loaded at service startup).

---

### Q6: "How does Uber's global architecture handle different regions?"

**Answer:**
Uber uses a **federated regional architecture**:

- 3 primary regions: Americas (US-East), EMEA (Frankfurt), APAC (Singapore)
- Each region is **operationally independent**: has its own Location Service, Matching Service, Payment Service
- User and vehicle profiles are **globally replicated** (read from any region)
- Trip records **stay in the region** where the trip occurs (data sovereignty)
- Cross-region traffic: only for user auth, profile reads, and analytics

**Inter-region replication:**
- User profiles: CDC (Change Data Capture) with async replication to all regions. ~1-2 second lag acceptable.
- Payments: Single global Payment Service with regional payment processor integrations. Trip payment record stays in trip's region.
- Surge pricing: Computed per-region independently. No cross-region coordination needed.

**Failure isolation:**
- If EMEA region loses connectivity to US-East: European users unaffected (everything runs locally).
- Only cross-region flows (user profile creates) would be degraded.

---

### Q7: "How would you scale the notification system?"

**Answer:**
Key insight: **notifications are a fire-and-forget system** — we don't wait for delivery confirmation before proceeding.

**Architecture:**
- All notification events flow through **Kafka** (buffering, replay, guaranteed at-least-once delivery)
- Notification Worker pool: consumes from Kafka, routes to appropriate channel
- Channel routing logic: `if user.push_enabled → FCM/APNs; else → SMS`
- **FCM/APNs batching**: Group notifications for same device type, send in batches of 1000
- **SMS**: Twilio API with regional phone number pools (important: local numbers have higher delivery rates)

**Failure handling:**
- If FCM returns "not registered" → delete the push token, mark device as push-disabled, retry via SMS
- If SMS fails → log for manual review (very rare)
- DLQ (Dead Letter Queue) in Kafka for notifications that fail after 3 retries

**Scale**: At 5M trips/day × 8 notifications/trip = 40M notifications/day = 463/second. FCM handles 500K+ messages/second globally. Our 463/sec is trivial. The only scale concern is SMS cost ($0.0075/SMS × 40M = $300K/day if all SMS — use SMS only as fallback).

---

### Q8: "What happens when the Payment Service is down during a trip completion?"

**Answer:**
This is the **reliability** design question. Key principle: **never block the user experience on payment**.

**Flow when payment fails:**
1. Trip completes → Fare calculated → Payment attempt initiated.
2. Payment Service times out or returns error.
3. Trip status set to `completed` (trip is done regardless).
4. Payment status set to `pending_retry`.
5. Rider's app shows "Your trip is complete. We'll charge you shortly."
6. Async payment retry job: retry with exponential backoff (5s, 30s, 5m, 30m, 2h).
7. If payment fails after 24 hours: flag account as "outstanding balance." Block future bookings until resolved.
8. User can resolve via app: update payment method, then retry.

**Idempotency**: Each payment attempt has a unique `idempotency_key = SHA256(trip_id + attempt_number)`. Even if we retry the Stripe API call, Stripe deduplicates on this key so the rider is never double-charged.

**Kafka-based retry**: The payment event stays in Kafka with increasing delay. Kafka's consumer group offset isn't committed until payment succeeds, ensuring at-least-once processing.

---

### Q9: "How would you design the driver supply forecasting system?"

**Answer:**
This is an **analytics and ML** system that predicts where driver shortage will occur before it happens.

**Inputs:**
- Historical trip demand by H3 cell, hour, day-of-week
- Current driver positions
- Scheduled events (concerts, sports games, conferences)
- Weather forecasts
- Historical driver behavior (which cells drivers prefer at what times)

**Pipeline:**
```
Historical Data (Hive/HDFS) + Real-time stream (Kafka/Flink)
                        │
                        ▼
            Feature Engineering (Spark)
                        │
                        ▼
              ML Model Training (PyTorch/XGBoost)
                        │
                        ▼
                Demand Forecasts by Cell
                        │
                        ▼
             Supply Incentives Engine:
             - Surge pricing (pull drivers via earnings)
             - "Busy area" notification to idle drivers
             - Guaranteed earnings bonuses in target cells
```

**Output**: "At 5 PM at [H3 cell], we predict 200 ride requests and only 50 drivers. Send incentive notification to 100 idle drivers within 5km at 4:30 PM."

---

### Q10: "Walk me through the data architecture for trip analytics."

**Answer:**
Uber needs both **real-time analytics** (live dashboard: trips/second, surge areas, driver availability) and **batch analytics** (weekly driver earnings reports, city performance metrics, fraud analysis).

**Real-time Analytics Stack:**
- Kafka → Flink (streaming) → Apache Pinot
- Pinot supports OLAP queries on streaming data with < 1 second latency
- Powers: operations dashboard, live city-level KPIs, surge pricing input

**Batch Analytics Stack:**
- Kafka → HDFS (raw event store) → Apache Hive (SQL on top of HDFS)
- Daily batch jobs: driver earnings calculation, city-level summaries, fraud detection
- Powers: weekly driver payout reports, business intelligence, ML model training data

**Data Warehouse:**
- Presto/Trino on top of HDFS for ad-hoc SQL queries by analysts
- dbt for data transformation and modeling
- Apache Superset / Tableau for visualization

**Key design decision**: Raw events are **never deleted** from HDFS. They're the source of truth. Derived tables (earnings, summaries) are recomputed from raw events. This allows reprocessing if there's a bug in the calculation logic.

---

*End of Case Study: Design Uber*
*Lines: ~700+*
