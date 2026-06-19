# Design a Payment System (Stripe / PayPal)

> **Difficulty**: Senior / Staff Engineer
> **Interview Frequency**: Very High (FinTech, FAANG, any company with commerce)
> **Core Themes**: Idempotency, distributed transactions, consistency, compliance, fault tolerance

---

## 📋 Introduction

A payment system is the financial backbone of the modern internet. Stripe processes over **$817 billion** in transactions per year (2022). PayPal handles **~41 million** transactions per day. Adyen processes payments for Netflix, Spotify, Uber, and eBay.

These systems sit at the intersection of **financial correctness** (you cannot be wrong by even one cent), **extreme reliability** (downtime = revenue loss for every connected merchant), and **global compliance** (every country has different banking laws).

### What Makes Payments Uniquely Hard

| Problem | Why It Is Hard |
|---------|----------------|
| **Exactly-once delivery** | Networks fail mid-request — did the charge go through? |
| **Double-charge prevention** | Retries must be idempotent |
| **Consistency across systems** | Your DB, the card network, and the bank must all agree |
| **Regulatory compliance** | PCI-DSS, GDPR, SCA, AML, KYC — each with legal teeth |
| **Fraud** | Real-time decisions on millions of transactions/day |
| **Currency conversion** | Exchange rates change by the millisecond |

### Real-World Scale (Stripe-Like System)

- **Transaction volume**: ~15,000 payment attempts per second (peak)
- **Success rate**: 99.99%+ uptime
- **Fraud rate target**: < 0.1% of transaction volume
- **Currencies supported**: 135+
- **Countries**: 46+
- **Webhook events**: billions per day to millions of merchant endpoints

---

## 📝 Requirements Gathering

### Functional Requirements

**Core Payment Operations**

1. Accept payment from a customer using:
   - Credit/debit cards (Visa, Mastercard, Amex)
   - Bank transfers (ACH, SEPA, wire)
   - Digital wallets (Apple Pay, Google Pay, PayPal)
2. Authorize, capture, and settle payments
3. Process full and partial refunds
4. Support multi-currency payments with FX conversion
5. Handle payment disputes and chargebacks

**Merchant Services**

6. Deliver webhook events for every payment state change
7. Provide a merchant dashboard with transaction history
8. Generate payout reports and settlement files
9. Support recurring/subscription payments

**Compliance and Security**

10. Never store raw CVV (PCI-DSS requirement)
11. Tokenize card numbers — store tokens, not PANs
12. Support 3D Secure (SCA) for European transactions
13. Log every action for audit trail (GDPR-compliant)

### Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Availability | 99.99% (< 53 min downtime/year) |
| Payment API latency (p99) | < 3 seconds end-to-end |
| Idempotency | Every payment endpoint must be idempotent |
| Data durability | Zero data loss (financial records forever) |
| Consistency | Strong consistency for payment state transitions |
| Fraud detection | < 500ms add to payment latency |
| Webhook delivery | At-least-once, within 30 seconds |
| Audit log | Immutable, 7-year retention |

### Out of Scope

- Cryptocurrency payments
- Merchant onboarding / KYC verification
- Tax calculation
- Accounting / ERP integration

---

## 📊 Back-of-Envelope Estimation

### Traffic Estimation

```
Global e-commerce transactions: ~15M/day on Stripe
Peak multiplier: 3x (Black Friday, etc.)
Peak TPS: 15,000,000 / 86,400 * 3 = ~520 TPS (payment attempts)

Webhook events: ~10x payment attempts (state changes per payment)
Webhook TPS: 5,200 events/second to deliver
```

### Storage Estimation

```
Per payment record:
  - Payment intent:              ~2 KB
  - Audit log entries (5 avg):   5 * 500 B = 2.5 KB
  - Webhook event records:       3 * 500 B = 1.5 KB
  Total per payment:             ~6 KB

Daily storage:
  15M payments * 6 KB = 90 GB / day

Annual storage:
  90 GB * 365 = ~33 TB / year

With 3x replication:            ~100 TB / year
With 7-year audit retention:    ~700 TB total
```

### Bandwidth Estimation

```
Payment API requests:
  520 TPS * 2 KB payload = ~1 MB/s inbound

Webhook delivery:
  5,200 TPS * 1 KB payload = ~5 MB/s outbound
  (to millions of merchant endpoints)

Card network calls (external):
  520 TPS * round-trip ~1-3 seconds
  = need connection pool of ~1,500 concurrent connections to gateway
```

### Database Sizing

```
Hot data (last 90 days):    90 days * 90 GB    = ~8 TB
Cold data (> 90 days):      archive to S3/GCS
Redis cache (idempotency):  520 TPS * 24 hr window * 1 KB = ~45 GB
```

---

## 🏗️ High Level Design (HLD)

### System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                         MERCHANT / CLIENT                           │
│                  (Web SDK, Mobile SDK, API Key)                     │
└──────────────────────────────┬──────────────────────────────────────┘
                               │ HTTPS + Idempotency-Key header
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        API GATEWAY / LB                             │
│              (Rate limiting, TLS termination, Auth)                 │
└────────────┬─────────────────┬──────────────────┬───────────────────┘
             │                 │                  │
             ▼                 ▼                  ▼
    ┌────────────────┐ ┌──────────────┐  ┌────────────────┐
    │  Payment API   │ │  Merchant    │  │  Webhook API   │
    │  Service       │ │  Dashboard   │  │  Service       │
    └───────┬────────┘ └──────────────┘  └────────┬───────┘
            │                                      │
            ▼                                      ▼
┌───────────────────────────────────────────────────────────────────┐
│                        MESSAGE BUS (Kafka)                        │
│  Topics: payment.created  payment.authorized  payment.captured    │
│          payment.settled  payment.failed      refund.created      │
└──────┬────────────────┬────────────────┬─────────────────┬────────┘
       │                │                │                 │
       ▼                ▼                ▼                 ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────────┐
│  Fraud       │ │  Ledger /    │ │  Webhook     │ │  Notify     │
│  Detection   │ │  Accounting  │ │  Dispatcher  │ │  Service    │
│  Service     │ │  Service     │ │  Service     │ │             │
└──────────────┘ └──────────────┘ └──────────────┘ └─────────────┘
       │                │
       ▼                ▼
┌──────────────┐ ┌─────────────────────────────────────────────────┐
│  ML Fraud    │ │              Payment Databases                   │
│  Model       │ │  PostgreSQL (payments) | Redis (idempotency)    │
│              │ │  Cassandra (audit log) | S3 (cold archive)      │
└──────────────┘ └─────────────────────────────────────────────────┘
                          │
                          ▼
             ┌────────────────────────────┐
             │    PAYMENT PROCESSOR       │
             │  (Card Network Gateway)    │
             └────────────┬───────────────┘
                          │
          ┌───────────────┼───────────────────┐
          ▼               ▼                   ▼
   ┌─────────────┐ ┌─────────────┐   ┌──────────────┐
   │  Visa Net   │ │ Mastercard  │   │  Amex Net    │
   └──────┬──────┘ └──────┬──────┘   └──────┬───────┘
          └───────────────┼──────────────────┘
                          ▼
                  ┌───────────────┐
                  │  Issuing Bank │
                  │  (Customer's  │
                  │   Bank)       │
                  └───────────────┘
```

### Payment Lifecycle State Machine

```
                    ┌──────────────┐
                    │   INITIATED  │ <-- Customer starts checkout
                    └──────┬───────┘
                           │ Fraud check passes
                           ▼
                    ┌──────────────┐
                    │  PROCESSING  │ <-- Sent to card network
                    └──────┬───────┘
                           │
              ┌────────────┼─────────────┐
              ▼            ▼             ▼
       ┌───────────┐ ┌──────────┐ ┌──────────────┐
       │AUTHORIZED │ │  FAILED  │ │  3DS_PENDING │
       │ (pre-auth)│ │          │ │ (SCA needed) │
       └─────┬─────┘ └──────────┘ └──────┬───────┘
             │                            │ Customer completes
             │ Merchant captures          │ 3DS challenge
             ▼                            ▼
       ┌───────────┐              ┌───────────────┐
       │ CAPTURED  │ <------------│  AUTHORIZED   │
       └─────┬─────┘              └───────────────┘
             │
             │ (T+1 to T+2 days, bank settlement)
             ▼
       ┌───────────┐
       │ SETTLED   │ <-- Money moves to merchant account
       └─────┬─────┘
             │
             │ (daily reconciliation)
             ▼
       ┌─────────────┐
       │ RECONCILED  │ <-- Confirmed, books balanced
       └─────────────┘
```

---

## 🔍 Deep Dive

### 1. Idempotency Service — The Most Critical Component

Every payment endpoint MUST be idempotent. Here is why: if a merchant's server sends a `POST /charges` request and the network drops before they get a response, they do not know if the charge succeeded. Without idempotency, retrying would double-charge the customer.

**Stripe's approach**: Every request carries an `Idempotency-Key` header (UUID). The key is stored with the response. If the same key is seen again within 24 hours, return the stored response immediately — never re-execute.

```
┌─────────────────────────────────────────────────────────────┐
│                    IDEMPOTENCY FLOW                         │
│                                                             │
│  Request arrives with Idempotency-Key: "pay_xyz_abc123"    │
│                          │                                  │
│                          ▼                                  │
│              ┌───────────────────────┐                      │
│              │   Check Redis Cache   │                      │
│              │  Key: "idem:pay_xyz   │                      │
│              │        abc123"        │                      │
│              └──────────┬────────────┘                      │
│                         │                                   │
│              ┌──────────┴────────────┐                      │
│              │                       │                      │
│         HIT  ▼                 MISS  ▼                      │
│    ┌──────────────────┐  ┌──────────────────────────┐      │
│    │ Return cached    │  │ Acquire distributed lock  │      │
│    │ response (200)   │  │ (SETNX + TTL in Redis)   │      │
│    │ No DB write      │  └───────────┬──────────────┘      │
│    └──────────────────┘              │                      │
│                                      ▼                      │
│                             ┌──────────────────┐            │
│                             │ Execute payment  │            │
│                             │ Store result     │            │
│                             │ in Redis + DB    │            │
│                             └──────────────────┘            │
└─────────────────────────────────────────────────────────────┘
```

**Redis Data Structure for Idempotency**:

```
Key:   "idem:{api_key}:{idempotency_key}"
Value: {
  "status": "completed",
  "response_code": 200,
  "response_body": "{\"id\":\"ch_123\",\"status\":\"succeeded\",...}",
  "created_at": 1701234567,
  "request_checksum": "sha256_of_request_body"
}
TTL:   86400 seconds (24 hours)
```

**Critical edge case**: What if two identical requests arrive simultaneously before either is stored? Use `SETNX` as a distributed lock:

```
SETNX idem:lock:{key} "processing" EX 30
```

If the lock is held, the second request waits and then gets the cached result.

### 2. Card Network Flow — Authorization vs Capture vs Settlement

This is the most misunderstood part of payments. There are THREE distinct steps:

```
┌──────────────────────────────────────────────────────────────────┐
│  AUTHORIZATION (instant, ~1-3 seconds)                           │
│                                                                  │
│  Merchant --> Acquirer --> Card Network --> Issuer Bank          │
│                                                                  │
│  "Can this card pay $100?" — Issuer checks balance, fraud rules  │
│  Response: YES (hold $100 on the card) or NO                    │
│  Result: Authorization code (6-digit), no money moves yet       │
└──────────────────────────────────────────────────────────────────┘

               TIME PASSES (minutes to days)

┌──────────────────────────────────────────────────────────────────┐
│  CAPTURE (merchant initiates, same day or later)                 │
│                                                                  │
│  Merchant --> Acquirer: "We want to collect the $100"           │
│  Real-world: hotel charges final bill after checkout            │
│  Real-world: Uber charges after ride is complete                │
│  Result: Transaction added to merchant's batch for settlement   │
└──────────────────────────────────────────────────────────────────┘

               T + 1 or 2 BUSINESS DAYS

┌──────────────────────────────────────────────────────────────────┐
│  SETTLEMENT (bank-to-bank wire transfer)                         │
│                                                                  │
│  Issuer Bank --> Card Network clearing --> Acquirer Bank         │
│  --> Merchant Bank Account                                       │
│  Result: Actual money arrives in merchant account               │
│  Fees deducted: interchange (to issuing bank) + scheme fees     │
└──────────────────────────────────────────────────────────────────┘
```

**Why separate auth and capture?**

- **Hotel scenario**: Auth $500 at check-in, capture $432 at checkout
- **Restaurant scenario**: Auth $80, customer adds $20 tip — capture $100
- **E-commerce**: Auth at order, capture when item ships

### 3. 3D Secure (3DS) — Strong Customer Authentication

Required in Europe (SCA directive) for card-not-present transactions over 30 EUR:

```
┌─────────────────────────────────────────────────────────────────┐
│                    3DS FLOW                                      │
│                                                                  │
│  1. Customer enters card details on merchant checkout           │
│                          │                                      │
│  2. Merchant SDK sends -->┼--> Payment Processor --> Card Net   │
│                          │                                      │
│  3. Card Network checks: Is this card enrolled in 3DS?         │
│      YES --> Return ACS URL (bank auth page)                   │
│      NO  --> Proceed without challenge (liability shifts)       │
│                          │                                      │
│  4. Merchant redirects customer to ACS (bank page)             │
│     OR uses in-browser iframe / SDK                             │
│                          │                                      │
│  5. Customer authenticates with bank:                           │
│     - SMS OTP                                                   │
│     - Banking app push notification                             │
│     - Biometric (fingerprint/face) via app                      │
│                          │                                      │
│  6. Bank returns PARes (Payment Authentication Response)        │
│     Contains: ECI (Electronic Commerce Indicator) + CAVV        │
│                          │                                      │
│  7. Merchant submits payment with ECI + CAVV                   │
│     Issuer validates CAVV cryptographic signature               │
│     Payment authorized                                          │
│                                                                  │
│  LIABILITY SHIFT: If 3DS passes but card is fraudulent,         │
│  liability shifts from MERCHANT to ISSUER BANK.                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4. Fraud Detection Service

```
┌────────────────────────────────────────────────────────────────────┐
│                    FRAUD DETECTION PIPELINE                        │
│                                                                    │
│  Payment Request                                                   │
│       │                                                            │
│       ▼                                                            │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │  LAYER 1: Rule Engine (< 5ms)                               │  │
│  │                                                             │  │
│  │  Velocity checks:                                           │  │
│  │  - Same card, > 3 attempts in 10 min --> BLOCK             │  │
│  │  - Same IP, > 10 cards in 1 hour --> BLOCK                 │  │
│  │  - Amount > $10,000 --> REVIEW queue                       │  │
│  │  - Card from US, billing address in Russia --> FLAG        │  │
│  │  - New account + high value + first purchase --> FLAG      │  │
│  └─────────────────────────────────────────────────────────────┘  │
│       │                                                            │
│       ▼ (if rules pass)                                            │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │  LAYER 2: ML Model Scoring (< 100ms)                        │  │
│  │  Features:                                                   │  │
│  │  - Transaction amount vs historical average                 │  │
│  │  - Time since last transaction                              │  │
│  │  - Device fingerprint match                                 │  │
│  │  - Geolocation vs normal pattern                           │  │
│  │  - Merchant category risk                                   │  │
│  │  Output: Risk score 0.0 - 1.0                              │  │
│  │    < 0.3  : ALLOW                                           │  │
│  │    0.3-0.7: CHALLENGE (require 3DS)                        │  │
│  │    > 0.7  : BLOCK                                           │  │
│  └─────────────────────────────────────────────────────────────┘  │
│       │                                                            │
│       ▼ (score 0.3-0.7)                                            │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │  LAYER 3: Manual Review Queue                               │  │
│  │  - Human analysts review flagged transactions               │  │
│  │  - Decisions feed back to retrain ML model                  │  │
│  └─────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
```

### 5. Ledger / Accounting Service — Double-Entry Bookkeeping

Every financial system uses double-entry bookkeeping: every debit has a corresponding credit. This ensures the books always balance.

```
Example: Customer pays $100 to Merchant, Stripe takes 2.9% + $0.30 fee

DEBIT side                         CREDIT side
─────────────────────────────────────────────────────────────────
Customer's account:  -$100.00      Merchant's account:  +$96.80
                                   Stripe's revenue:    +$3.20
                                   ──────────────────────────────
                                   Total credits:       $100.00
```

**Ledger Entry Schema**:

```sql
CREATE TABLE ledger_entries (
  id              UUID PRIMARY KEY,
  payment_id      UUID NOT NULL,
  entry_type      VARCHAR(10) CHECK (entry_type IN ('debit','credit')),
  account_id      UUID NOT NULL,
  amount          BIGINT NOT NULL,   -- always in smallest currency unit (cents)
  currency        CHAR(3) NOT NULL,
  description     TEXT,
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  idempotency_key VARCHAR(255) UNIQUE
);
-- Every payment creates exactly 2 entries (debit + credit)
-- Sum of all entries for a payment must = 0
```

### 6. Webhook Delivery Service

```
┌──────────────────────────────────────────────────────────────────────┐
│                    WEBHOOK DELIVERY ARCHITECTURE                     │
│                                                                      │
│  Payment Event --> Kafka Topic (payment.events)                     │
│                              │                                       │
│                              ▼                                       │
│                    ┌─────────────────────┐                          │
│                    │  Webhook Consumer   │                          │
│                    │  (reads from Kafka) │                          │
│                    └──────────┬──────────┘                          │
│                               │                                      │
│                               ▼                                      │
│                    ┌─────────────────────┐                          │
│                    │  Webhook Queue      │ <-- Retry queue with     │
│                    │  (per merchant)     │     exponential backoff  │
│                    └──────────┬──────────┘                          │
│                               │                                      │
│                               ▼                                      │
│                    ┌─────────────────────┐                          │
│                    │  Delivery Worker    │                          │
│                    │  POST to merchant   │                          │
│                    │  endpoint with sig  │                          │
│                    └──────────┬──────────┘                          │
│                               │                                      │
│               ┌───────────────┼───────────────┐                    │
│               │               │               │                    │
│          200  ▼          4xx  ▼          5xx/timeout               │
│     ┌─────────────┐ ┌──────────────┐        ▼                     │
│     │  Mark       │ │  Mark DEAD   │ ┌──────────────┐             │
│     │  DELIVERED  │ │  (client bug)│ │  Retry with  │             │
│     └─────────────┘ └──────────────┘ │  backoff:    │             │
│                                       │  5s, 30s, 5m │             │
│                                       │  30m, 2h, 5h │             │
│                                       │  10h... up   │             │
│                                       │  to 3 days   │             │
│                                       └──────────────┘             │
└──────────────────────────────────────────────────────────────────────┘
```

**Webhook Signature Verification** (HMAC-SHA256):

```javascript
// Merchant verifies Stripe webhooks:
const signature = req.headers['stripe-signature'];
const payload = req.rawBody;
const secret = "whsec_your_secret";

const expectedSig = crypto
  .createHmac('sha256', secret)
  .update(timestamp + '.' + payload)
  .digest('hex');

// Verify sig AND that timestamp is within 5 minutes
// Prevents replay attacks
```

### 7. PCI-DSS Compliance — What You Can and Cannot Store

```
┌───────────────────────────────────────────────────────────────────┐
│                    PCI-DSS DATA STORAGE RULES                     │
│                                                                   │
│  Card Data          | Can Store? | How                           │
│  ─────────────────────────────────────────────                   │
│  PAN (card number)  |    YES*    | Encrypted + truncated display │
│  Cardholder name    |    YES     | Encrypted                     │
│  Expiry date        |    YES*    | Encrypted                     │
│  CVV / CVC          |   NEVER    | Even encrypted -- NEVER store │
│  PIN                |   NEVER    | Even encrypted -- NEVER store │
│  Full magnetic      |   NEVER    | Even encrypted -- NEVER store │
│  stripe data        |            |                               │
│                                                                   │
│  * Only if you are PCI-DSS certified (Level 1 = annual audit)   │
│                                                                   │
│  STRIPE'S SOLUTION: Tokenization                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 1. Customer enters card in Stripe.js (never touches      │   │
│  │    merchant server -- goes directly to Stripe)           │   │
│  │ 2. Stripe stores card in their PCI-DSS vault             │   │
│  │ 3. Returns a token: "pm_1MqLiJLkdIwHu7ixUEgbFdYF"       │   │
│  │ 4. Merchant stores ONLY the token                        │   │
│  │ 5. Merchant uses token for future charges                │   │
│  │ 6. Merchant is OUT of PCI scope (never saw card data)    │   │
│  └──────────────────────────────────────────────────────────┘   │
└───────────────────────────────────────────────────────────────────┘
```

### 8. Reconciliation Service

```
┌────────────────────────────────────────────────────────────────────┐
│                    DAILY RECONCILIATION FLOW                       │
│                                                                    │
│  OUR RECORDS                    BANK RECORDS                      │
│  (Internal DB)                  (Settlement file from bank)       │
│  ┌────────────────┐             ┌────────────────────┐            │
│  │ tx_001: $100   │             │ tx_001: $100  OK   │            │
│  │ tx_002: $50    │             │ tx_002: $50   OK   │            │
│  │ tx_003: $200   │    MATCH    │ tx_003: $200  OK   │            │
│  │ tx_004: $75    │ <---------► │ tx_004: MISSING    │            │
│  │ tx_005: $120   │             │ tx_005: $120  OK   │            │
│  └────────────────┘             └────────────────────┘            │
│                                                                    │
│  Discrepancy found: tx_004 in our records but not in bank file   │
│                                                                    │
│  Actions:                                                          │
│  1. Create discrepancy record in reconciliation DB                │
│  2. Page on-call engineer if amount > $10,000                    │
│  3. Initiate investigation (was it a network timeout?)            │
│  4. If payment truly lost: initiate re-payout                    │
│                                                                    │
│  Sources to reconcile:                                             │
│  - Our payment DB  <--> Acquiring bank settlement file            │
│  - Our ledger      <--> Card network clearing files              │
│  - Our FX rates    <--> Central bank published rates             │
└────────────────────────────────────────────────────────────────────┘
```

---

## 🗄️ Data Model

### Core Tables

```sql
-- Payment Intents (top-level payment object)
CREATE TABLE payment_intents (
  id                  VARCHAR(36) PRIMARY KEY,   -- "pi_1MqLiJ..."
  merchant_id         UUID NOT NULL,
  amount              BIGINT NOT NULL,            -- in cents
  currency            CHAR(3) NOT NULL,           -- ISO 4217: "USD", "EUR"
  status              VARCHAR(30) NOT NULL,
  payment_method_id   VARCHAR(36),
  customer_id         UUID,
  description         TEXT,
  metadata            JSONB,
  idempotency_key     VARCHAR(255) UNIQUE,
  capture_method      VARCHAR(20) DEFAULT 'automatic',
  confirmation_method VARCHAR(20) DEFAULT 'automatic',
  client_secret       VARCHAR(100),
  last_payment_error  JSONB,
  fraud_score         DECIMAL(4,3),
  created_at          TIMESTAMPTZ DEFAULT NOW(),
  updated_at          TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_pi_merchant ON payment_intents(merchant_id, created_at DESC);
CREATE INDEX idx_pi_status ON payment_intents(status) WHERE status != 'succeeded';

-- Payment Methods (tokenized card info)
CREATE TABLE payment_methods (
  id               VARCHAR(36) PRIMARY KEY,   -- "pm_1MqLiJ..."
  customer_id      UUID,
  type             VARCHAR(30) NOT NULL,       -- 'card', 'bank_account', 'wallet'
  card_brand       VARCHAR(20),                -- 'visa', 'mastercard', 'amex'
  card_last4       CHAR(4),
  card_exp_month   SMALLINT,
  card_exp_year    SMALLINT,
  card_fingerprint VARCHAR(255),
  vault_token      VARCHAR(255) NOT NULL,      -- reference to PCI-DSS vault
  billing_details  JSONB,
  created_at       TIMESTAMPTZ DEFAULT NOW()
);

-- Charges (individual charge attempts within a payment intent)
CREATE TABLE charges (
  id                VARCHAR(36) PRIMARY KEY,
  payment_intent_id VARCHAR(36) REFERENCES payment_intents(id),
  amount            BIGINT NOT NULL,
  amount_captured   BIGINT DEFAULT 0,
  amount_refunded   BIGINT DEFAULT 0,
  currency          CHAR(3) NOT NULL,
  status            VARCHAR(30) NOT NULL,
  auth_code         VARCHAR(10),               -- 6-digit auth code from issuer
  network_tx_id     VARCHAR(100),
  acquirer_ref      VARCHAR(100),
  failure_code      VARCHAR(50),
  failure_message   TEXT,
  three_d_secure    JSONB,
  created_at        TIMESTAMPTZ DEFAULT NOW()
);

-- Refunds
CREATE TABLE refunds (
  id          VARCHAR(36) PRIMARY KEY,
  charge_id   VARCHAR(36) REFERENCES charges(id),
  amount      BIGINT NOT NULL,
  currency    CHAR(3) NOT NULL,
  status      VARCHAR(20) NOT NULL,
  reason      VARCHAR(50),
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Ledger Entries (double-entry bookkeeping -- append only)
CREATE TABLE ledger_entries (
  id             BIGSERIAL PRIMARY KEY,
  journal_id     UUID NOT NULL,
  account_id     UUID NOT NULL,
  account_type   VARCHAR(30) NOT NULL,
  entry_type     VARCHAR(10) NOT NULL CHECK (entry_type IN ('debit','credit')),
  amount         BIGINT NOT NULL,
  currency       CHAR(3) NOT NULL,
  reference_type VARCHAR(30),
  reference_id   VARCHAR(36),
  description    TEXT,
  created_at     TIMESTAMPTZ DEFAULT NOW()
  -- NEVER UPDATE OR DELETE rows in this table
);

-- Webhook Endpoints (merchant registered)
CREATE TABLE webhook_endpoints (
  id             UUID PRIMARY KEY,
  merchant_id    UUID NOT NULL,
  url            TEXT NOT NULL,
  enabled_events TEXT[] NOT NULL,
  secret         VARCHAR(100) NOT NULL,
  status         VARCHAR(20) DEFAULT 'enabled',
  created_at     TIMESTAMPTZ DEFAULT NOW()
);

-- Webhook Events (delivery tracking)
CREATE TABLE webhook_events (
  id            UUID PRIMARY KEY,
  endpoint_id   UUID REFERENCES webhook_endpoints(id),
  event_type    VARCHAR(100) NOT NULL,
  payload       JSONB NOT NULL,
  status        VARCHAR(20) NOT NULL,
  attempts      SMALLINT DEFAULT 0,
  next_retry_at TIMESTAMPTZ,
  last_error    TEXT,
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  delivered_at  TIMESTAMPTZ
);
```

---

## 🌐 API Design

### Create Payment Intent

```
POST /v1/payment_intents
Authorization: Bearer sk_live_...
Idempotency-Key: <unique UUID per attempt>

Request Body:
{
  "amount": 2000,
  "currency": "usd",
  "payment_method": "pm_1MqLiJLkdIwHu7ix...",
  "confirm": true,
  "capture_method": "automatic",
  "description": "Order #1234",
  "metadata": {
    "order_id": "order_1234",
    "customer_email": "user@example.com"
  },
  "return_url": "https://yoursite.com/return",
  "customer": "cus_abc123"
}

Response 200 OK:
{
  "id": "pi_3MqLiJLkdIwHu7ix0vhFOC21",
  "object": "payment_intent",
  "amount": 2000,
  "currency": "usd",
  "status": "succeeded",
  "client_secret": "pi_3Mq_secret_abc",
  "charges": {
    "data": [{
      "id": "ch_3MqLiJLk...",
      "amount": 2000,
      "status": "succeeded",
      "auth_code": "123456"
    }]
  },
  "created": 1679608069
}

Response 402 Payment Required (card declined):
{
  "error": {
    "type": "card_error",
    "code": "insufficient_funds",
    "message": "Your card has insufficient funds.",
    "decline_code": "insufficient_funds",
    "charge": "ch_3MqLiJLk..."
  }
}
```

### Capture Payment (Manual Capture)

```
POST /v1/payment_intents/{id}/capture
Authorization: Bearer sk_live_...

Request Body:
{
  "amount_to_capture": 1800
}

Response 200 OK:
{
  "id": "pi_3MqLiJLkdIwHu7ix...",
  "status": "succeeded",
  "amount_capturable": 0,
  "amount_received": 1800
}
```

### Create Refund

```
POST /v1/refunds
Authorization: Bearer sk_live_...
Idempotency-Key: unique-key-for-this-refund

Request Body:
{
  "charge": "ch_3MqLiJLk...",
  "amount": 1000,
  "reason": "requested_by_customer",
  "metadata": {
    "agent_id": "support_agent_456"
  }
}

Response 200 OK:
{
  "id": "re_3MqLiJLk...",
  "amount": 1000,
  "currency": "usd",
  "charge": "ch_3MqLiJLk...",
  "status": "succeeded",
  "reason": "requested_by_customer",
  "created": 1679608100
}
```

### Register Webhook

```
POST /v1/webhook_endpoints
Authorization: Bearer sk_live_...

Request Body:
{
  "url": "https://merchant.com/stripe-webhooks",
  "enabled_events": [
    "payment_intent.succeeded",
    "payment_intent.payment_failed",
    "refund.created",
    "charge.dispute.created"
  ]
}

Response 200 OK:
{
  "id": "we_1MqLiJLk...",
  "url": "https://merchant.com/stripe-webhooks",
  "enabled_events": ["payment_intent.succeeded", "..."],
  "secret": "whsec_abc123...",
  "status": "enabled"
}
```

---

## 📈 Scale Deep Dive

### Current Load to 10x Load

```
Current: 520 TPS  -->  10x: 5,200 TPS

Payment API Service (stateless -- horizontal scaling):
  Current:  5 instances, each handling 104 TPS
  10x:     50 instances with load balancer
  Strategy: Auto-scale on CPU > 60% or queue depth

Database scaling:
  - Primary bottleneck at 10x
  - Add read replicas for dashboard/reporting queries
  - Shard by merchant_id for write scaling
  - Hot merchants get dedicated shard

Redis (Idempotency):
  - Redis Cluster with 6 shards
  - Idempotency key naturally shardable by key hash

Card Network:
  - Not scalable by us -- they handle it
  - Connection pool management: PgBouncer-like pattern
  - Pool of ~1,500 persistent connections to gateway
```

### 10x to 100x Load

```
100x: 52,000 TPS -- requires fundamental architectural changes

1. CQRS (Command Query Responsibility Segregation):

   Write Path (payments, captures, refunds)
   ┌──────────────────────────────────────┐
   │ --> Optimized write DB (DynamoDB)    │
   │ --> Async event sourcing via Kafka   │
   └──────────────────────────────────────┘

   Read Path (merchant dashboard, reporting)
   ┌──────────────────────────────────────┐
   │ --> Read-optimized store (OpenSearch)│
   │ --> CDN-cached API responses         │
   └──────────────────────────────────────┘

2. Geographic Distribution:

   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
   │   US-EAST    │  │   EU-WEST    │  │   AP-SOUTH   │
   │  (primary)   │  │  (primary)   │  │  (primary)   │
   └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
          └──────────────────┼──────────────────┘
                   Global reconciliation
                   (eventual consistency across regions
                    acceptable for most; strong for
                    financial state transitions)

3. Event Sourcing:
   - Store payment events (not current state)
   - Current state derived by replaying events
   - Audit log for free
   - Event: { type, aggregate_id, data, timestamp, version }

4. Kafka partitioning strategy:
   - Partition by payment_intent_id for ordering
   - Separate topics by priority
     HIGH: fraud, auth, capture
     LOW:  analytics, reporting
   - Cross-DC Kafka replication (Confluent MirrorMaker)
```

### Database Sharding Strategy

```
┌──────────────────────────────────────────────────────────────────┐
│                  SHARDING BY MERCHANT ID                         │
│                                                                  │
│  merchant_id hash  -->  shard assignment                        │
│                                                                  │
│  Shard 0: merchant_ids where hash % 4 == 0   (25% of volume)   │
│  Shard 1: merchant_ids where hash % 4 == 1   (25% of volume)   │
│  Shard 2: merchant_ids where hash % 4 == 2   (25% of volume)   │
│  Shard 3: merchant_ids where hash % 4 == 3   (25% of volume)   │
│                                                                  │
│  Problem: Hot merchant (Amazon, Netflix) overloads one shard    │
│  Solution: Dedicated shard for top 100 merchants by volume      │
│                                                                  │
│  Cross-shard queries (aggregate reporting):                     │
│  --> Scatter-gather to all shards + aggregate                   │
│  --> Or: maintain pre-aggregated summary table per merchant     │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🌍 Real-World Architecture

### Stripe's Architecture

Stripe is famously event-driven and uses:

- **Idempotency everywhere**: Every mutation has an idempotency key stored in MySQL
- **Single-master MySQL** with read replicas, eventually sharded by merchant
- **Kafka** for async event delivery (webhooks, ledger updates, fraud signals)
- **Ruby/Go microservices**: Core API in Ruby, high-performance paths in Go
- **Stripe.js**: Client-side tokenization keeps merchants out of PCI scope
- **Radar**: ML fraud detection product, runs in < 100ms for every payment
- **Connect**: Platform payments with split settlements (marketplace model)

```
                    STRIPE ARCHITECTURE (SIMPLIFIED)
┌──────────────────────────────────────────────────────────────────┐
│  stripe.js           │  Stripe API (Ruby + Go)                  │
│  (browser)           │  ┌──────────────────────────────────┐   │
│  Tokenization ──────►│  │  API Servers (Kubernetes)        │   │
│                      │  │  Idempotency (MySQL + Redis)     │   │
│                      │  │  Payment State Machine           │   │
│                      │  └──────────┬───────────────────────┘   │
│                      │             │                            │
│                      │             ▼                            │
│                      │  ┌──────────────────────────────────┐   │
│                      │  │  Kafka Message Bus               │   │
│                      │  │  Partitioned by payment_intent   │   │
│                      │  └──────┬──────────┬────────────────┘   │
│                      │         │           │                    │
│                      │         ▼           ▼                    │
│                      │  ┌──────────┐ ┌──────────┐              │
│                      │  │  Radar   │ │ Webhooks │              │
│                      │  │(ML fraud)│ │ (Golang) │              │
│                      │  └──────────┘ └──────────┘              │
└──────────────────────────────────────────────────────────────────┘
```

### PayPal's Journey to Microservices

PayPal originally had a monolithic Java application:

- **2011**: ~100M active users, monolith becoming unmanageable
- **2014**: Began migrating to Node.js microservices
- **Today**: ~500+ microservices, Kafka for async messaging
- **FraudNet**: Device fingerprinting + ML fraud system
- **Braintree** (acquired 2013): Developer-friendly payments, Vault for card storage

### Adyen's Architecture

Adyen (processes for Uber, Spotify, eBay):

- **In-house acquiring**: They are both processor and acquirer — removes intermediaries
- **Balance Platform**: Multi-entity financial management
- **Built on Java**, heavy use of Oracle databases for ACID compliance
- **Direct connections to card networks**: Faster auth, better decline recovery

---

## ⚖️ Trade-offs Discussed

| Decision | Option A | Option B | Chosen | Why |
|----------|----------|----------|--------|-----|
| Payment DB | PostgreSQL | Cassandra | **PostgreSQL** | ACID transactions critical; Cassandra lacks multi-row transactions |
| Idempotency store | PostgreSQL | Redis | **Redis** | Sub-millisecond lookups; Redis SETNX is atomic |
| Webhook delivery | Push (HTTP) | Pull (polling) | **Push** | Real-time; polling adds latency |
| Fraud detection | Sync | Async | **Sync** | Must block fraud before charging |
| Settlement | Real-time | Batch (T+1) | **Batch (T+1)** | Card networks operate on batch cycles |
| Card data storage | Self-store | Third-party vault | **Vault** | PCI-DSS scope is enormous; outsource |
| Currency conversion | Lock rate at checkout | Rate at settlement | **At checkout** | Predictable for customer |
| Event ordering | Kafka (partitioned) | SQS FIFO | **Kafka** | Better throughput, consumer groups, replay |

---

## 🤖 AGENT DISCUSSION

**Junior Engineer (J) and Senior Engineer (S) — deep technical Q&A**

---

**J: Why does every payment API need an idempotency key? Can't we just check for duplicate requests?**

**S**: Think about what "duplicate" means at the network level. When a merchant's server sends `POST /charge`, the TCP connection might drop after we receive and process the request, but before we send the 200 response. The merchant's client library gets a `ConnectionError` — it has no idea if the charge happened. If you retry without idempotency, you charge the customer twice. The idempotency key is a client-generated UUID that says "I promise this UUID represents this exact payment attempt." Our server stores the UUID to response mapping in Redis. On retry, we return the same response without re-executing. The key expires after 24 hours — after that, a new key means a new payment. This is how Stripe handles it and it is the only safe pattern.

---

**J: Why store the idempotency key in Redis instead of the payment database?**

**S**: Two reasons: speed and atomicity. The idempotency check needs to happen BEFORE any payment processing begins — it is our first line of defense against double-charges. Redis can respond in under 1ms. A database query would add 5-20ms, which matters at high throughput. Second, Redis has atomic `SETNX` (Set if Not eXists), which is perfect for implementing the check-and-lock pattern. We do `SETNX idem_key "processing" EX 30` — this atomically sets the key ONLY if it does not exist, with a 30-second expiry in case the processing thread crashes. No separate lock mechanism needed.

---

**J: What is the difference between authorization and settlement? I thought paying was paying?**

**S**: From the customer's perspective it looks instant, but there are three distinct phases. Authorization is a promise from the customer's bank: "We will hold $X for you — it cannot be spent elsewhere." No money has moved. Capture is the merchant saying "OK, collect that money now." Settlement is when actual bank wires move money from the customer's bank through Visa/Mastercard's network to the merchant's bank — takes 1-2 business days. The separation exists because the merchant might not always capture the full authorized amount. A hotel pre-authorizes $200, the guest only spends $150 — they capture $150 and release the $50 hold. A restaurant authorizes $80, the customer adds a $20 tip — they capture $100. If authorization and settlement were simultaneous, these business models would not work.

---

**J: How does 3DS actually prevent fraud? A fraudster could still enter the OTP if they have access to the victim's phone.**

**S**: You are right that 3DS does not stop all fraud. It is primarily a LIABILITY SHIFT mechanism, not perfect fraud prevention. Before 3DS: if a fraudulent card-not-present transaction goes through, the merchant bears the chargeback cost. After 3DS: liability shifts to the ISSUING BANK. So even if fraud occurs, it is the bank's problem now, not the merchant's. This incentivizes merchants to implement 3DS. The actual security comes from the bank's real-time risk assessment — the bank might ask for biometric on high-risk transactions and silently approve low-risk ones (frictionless flow). Modern 3DS 2.0 passes 100+ data points (device fingerprint, behavior, transaction history) to the bank's risk engine, which approves ~95% of legitimate transactions without customer friction.

---

**J: Why do we use double-entry bookkeeping? Can we not just have a payments table?**

**S**: A payments table tells you what happened. A ledger tells you what SHOULD be true about every account balance. With double-entry, every debit must have a corresponding credit, and the sum of all entries must always be zero. This is mathematically self-auditing — if the books do not balance, you immediately know there is a bug. It lets you reconstruct any account balance at any point in history by replaying the ledger. It correctly handles complex money flows: when Stripe takes its fee, there are three parties (customer, merchant, Stripe) and you need a system that correctly attributes money to each. If you try to do this with a single payments table, you will end up with inconsistencies. Every fintech uses double-entry.

---

**J: What happens if a payment is stuck in "processing" state because our server crashed?**

**S**: This is the payment in-flight problem and it is one of the most dangerous scenarios. We never mark a payment as "processing" without also persisting the idempotency key with status "processing" to Redis. If the server crashes, the next request with the same idempotency key sees "processing" and can check the actual payment state in the DB. We also have a background recovery job that scans for payment intents stuck in "processing" for over 60 seconds. For each one, we query the card network gateway: "Did transaction X go through?" If yes, update to "succeeded". If no, mark as "failed". This is called status reconciliation and runs every minute. The key insight is: the card network is the source of truth, not your database.

---

**J: How do you handle refunds when the original charge has already been settled?**

**S**: Once a charge is settled, you cannot un-settle it. What actually happens with a refund is the acquiring bank sends a separate reversal transaction through the card network back to the issuing bank. The issuing bank then credits the customer's account. This typically takes 5-10 business days because it goes through the same settlement cycle in reverse. On our ledger, a refund creates new entries: credit the customer account, debit the merchant account. If we have already paid out the settlement to the merchant, we deduct the refund amount from their NEXT payout. For fraud-related refunds (chargebacks), the issuing bank can force the refund. This is why merchants fight chargebacks aggressively — chargebacks are the financial consequence of not catching fraud.

---

**J: Why can we not just retry failed payments automatically?**

**S**: Because some failures mean stop trying forever and others mean try again later. `insufficient_funds` — the customer genuinely does not have money — retrying in 5 minutes is pointless and annoying. `do_not_honor` — the bank is refusing this card categorically — do not retry. `card_velocity_exceeded` — too many attempts today — wait 24 hours. `processing_error` — temporary network issue — retry in 5-30 seconds. `authentication_required` — customer needs 3DS — notify them. Our retry logic uses the failure code to decide the action. For smart retry, we also track: if the same card failed 3 times this month, do not retry even on "network errors" — it might be a stolen card that keeps getting blocked.

---

**J: How does webhook delivery guarantee at-least-once but avoid infinite loops if a merchant's server is down for a week?**

**S**: We use exponential backoff with a maximum retry window. Stripe retries over 3 days: immediately, 5 seconds, 30 seconds, 5 minutes, 30 minutes, 2 hours, 5 hours, 10 hours, 12 hours, then daily until day 3. After 3 days of failure, we mark the webhook as dead and notify the merchant via email. The merchant can replay individual events from the dashboard. We also implement circuit breakers: if an endpoint fails 100 consecutive deliveries, we mark it as disabled and stop attempting. For event ordering, Kafka partitions events by payment_intent_id so events for the same payment always go to the same partition and arrive in order. Merchants should handle out-of-order delivery anyway and we stamp each event with a timestamp and version number.

---

**J: What is a chargeback and why are merchants so afraid of them?**

**S**: A chargeback happens when a customer disputes a charge with their bank ("I never authorized this!"). The bank immediately reverses the funds from the merchant before any investigation. The merchant then has to PROVE the charge was legitimate by providing order details, delivery confirmation, IP logs, 3DS completion records. This takes 30-90 days. The real problem is the CHARGEBACK RATE. If a merchant's chargeback rate exceeds 1% (Visa's threshold), the merchant gets placed on a "monitoring program" with extra fees. If it exceeds 2%, they can lose the ability to accept cards entirely. This is called being terminated from the card network and it is existential for e-commerce businesses. This is why merchants invest heavily in fraud prevention.

---

**J: Why do we tokenize cards instead of just encrypting them?**

**S**: Encryption is reversible — if you have the key, you can get the plaintext back. Tokenization replaces the PAN with an unrelated token like "tok_abc123" — there is no mathematical relationship between the token and the card number. Even if someone steals your entire token database, they cannot derive any card numbers from it. The token is only useful with access to the tokenization vault, a separate heavily secured system. Merchants store tokens in their main database (normal web application security), and card numbers stay in the PCI vault (strictest security controls). If the merchant's database is breached, attackers get tokens — useless without vault access.

---

**J: How do you handle fraud detection in real time without slowing down checkout?**

**S**: Fraud detection runs asynchronously within the payment request, with a strict 200ms SLA budget. We pre-compute features offline: customer's average transaction amount, typical merchant categories, device fingerprint history — stored in a Redis feature store, updated by a background job after each transaction. The rule engine checks velocity rules in under 5ms from Redis counters. The ML model retrieves the pre-computed feature vector from Redis and runs fast gradient boosted inference (XGBoost) in under 100ms from an in-memory model server. If fraud detection times out (network issue), we fall back to rule-only decisions. The most expensive computation — device fingerprinting across many historical transactions — happens offline, with scores cached. Real-time fraud detection is really about retrieving a pre-computed feature vector and running fast inference.

---

**J: How does multi-currency work? When does the FX conversion happen?**

**S**: There are three models. First, static pricing: merchant sets prices in multiple currencies, customer pays in their currency, FX happens during settlement. Second, dynamic conversion at checkout: calculate the rate at payment moment, lock it, display to customer in their currency, convert immediately. Third, customer pays in merchant's currency: merchant charges in USD, customer's bank converts at their rate. We use a combination: pricing is set in the merchant's currency, Stripe converts using Stripe's rate (which includes a margin) and pays the merchant in their payout currency. FX rates are refreshed every minute, cached in Redis. Every payment stores the exact rate used so reconciliation can verify amounts.

---

**J: Why do we need a separate reconciliation service if we have a ledger?**

**S**: The ledger tracks what WE BELIEVE happened. Reconciliation verifies that the external world agrees. Three things need to match: our charge DB versus acquirer's records (did every charge we marked captured actually appear in the acquirer's settlement batch?), our ledger versus acquirer settlement file (do the dollar amounts match?), and our payout records versus merchant bank statements (did the merchant actually receive what we said we sent?). Discrepancies happen because of network timeouts causing charges to succeed but our DB to show failure, FX rate differences, fees applied differently than expected, and yes, bank errors do happen. In financial services this is a regulatory requirement — banks must be able to explain every cent.

---

**J: What is the biggest technical challenge you have not mentioned yet?**

**S**: Race conditions in payment state transitions. Imagine a merchant's server sends both a capture and a refund for the same payment at almost the same millisecond — maybe a bug in their code, or two instances of their app processing the same order. Both arrive at our API simultaneously. Capture reads "authorized" status and proceeds. Refund also reads "authorized" status (before it sees the capture) and tries to refund an uncaptured payment, which is impossible. We need pessimistic locking at the payment intent level. In PostgreSQL: `SELECT ... FOR UPDATE` acquires a row-level lock, so the second request waits until the first commits. In a distributed system with multiple API servers, this requires the lock in a shared store (Redis SETNX with the payment_intent_id as the key). We must always re-read the state AFTER acquiring the lock, not before. Most payment bugs in production are race conditions.

---

**J: How does Stripe handle the case where a merchant goes bankrupt but holds pre-authorized funds?**

**S**: This is merchant insolvency risk. Stripe holds back a "reserve" from every merchant payout — typically 5-10% of rolling monthly volume, held for 90 days. If a merchant goes bankrupt with unfulfilled orders, Stripe uses these reserves to process refunds to customers. Beyond reserves, for high-risk merchants (travel, events, subscription boxes), Stripe may require a dedicated reserve account or a letter of credit. Stripe also continuously monitors merchant health signals — sudden spikes in refund rates, chargeback rates, or negative reviews are early warning signs. They may pause payouts while investigating. This is why merchants must agree to Stripe's Connected Account Agreement, which gives Stripe the right to hold reserves.

---

**J: What is PCI-DSS Level 1 compliance and what does it actually require?**

**S**: PCI-DSS (Payment Card Industry Data Security Standard) is a set of 12 requirements created by the card networks. Level 1 is the highest — required for companies processing over 6 million card transactions per year. The 12 requirements include: install and maintain a firewall, do not use vendor-supplied default passwords, protect stored cardholder data, encrypt card data in transit, use updated anti-virus, develop secure systems, restrict access to cardholder data by need-to-know, assign unique IDs to each person with computer access, restrict physical access to cardholder data, track and monitor all access, regularly test security systems, maintain an information security policy. Level 1 certification requires annual on-site audit by a Qualified Security Assessor, quarterly network scans, and annual penetration testing. The audit costs $100K-$500K — which is exactly why merchants want to outsource card storage to Stripe and stay out of PCI scope.

---

**J: Why can we not use a NoSQL database like MongoDB for payments?**

**S**: The core issue is ACID transactions. When processing a payment, you need to atomically: create the charge record, create the ledger debit entry, create the ledger credit entry, and update the payment intent status. If any step fails, all must rollback — you cannot have a charge created without ledger entries. MongoDB added multi-document transactions in version 4.0, but ACID semantics on distributed sharded MongoDB are still more limited than PostgreSQL. More importantly, PostgreSQL's row-level locking and serializable isolation is exactly what you need when multiple concurrent processes might be updating the same payment record. NoSQL databases are optimized for high-speed reads and writes at scale — payments prioritize correctness over raw throughput.

---

**J: How do you prevent fraud without blocking legitimate transactions?**

**S**: This is the core tension in fraud: false positives (blocking legitimate transactions) cost merchant revenue and damage user experience. False negatives (allowing fraud) cost chargebacks and reputation. The goal is to minimize BOTH simultaneously, which requires machine learning. Key signals: transaction history (is this amount typical for this card?), behavioral biometrics (how did the user interact with checkout — mouse movements, typing speed, time on page?), device signals (known device? consistent fingerprint?), network signals (VPN or proxy? IP geolocation consistent with billing address?), and card signals (card on fraud blacklists? high chargeback history?). Borderline scores trigger a 3DS challenge — if the legitimate customer completes 3DS, they proceed. Only the highest-risk transactions are hard blocked. The blocking should use the card network's decline so the fraudster does not know WHY it was declined and cannot tune their attack.

---

**J: How do you handle reconciliation at scale — 15 million transactions a day?**

**S**: Batch processing is key. The reconciliation job runs at 2am (low traffic window). It loads the day's settlement file from the acquirer (CSV or ISO 8583 format), loads our corresponding records from the DB, and does a sorted merge join by transaction reference number — O(n log n). Discrepancies go into a reconciliation_exceptions table for human review. For performance, we use a read replica of the payment DB so reconciliation queries do not impact production. We also maintain running balance tables that are updated with each settlement, so end-of-day reconciliation is a diff (not a full recalculation). At 15M transactions per day, the settlement file is about 1-2 GB — easily processable in under an hour with a decent batch job. The hard part is not the compute; it is deciding what to do with each discrepancy type, which requires domain knowledge and well-documented procedures.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

---

**Q1: How do you prevent double-charging in a payment system?**

**Answer**: Double-charging is prevented through idempotency. Every payment creation request must include a client-generated idempotency key (UUID). Before executing a payment, the server checks if this key exists in Redis. If it does, return the cached response immediately without re-executing. If not, atomically set the key with a "processing" status using SETNX, execute the payment, then update the key with the result. The key expires after 24 hours. This ensures that even if a network failure causes the client to retry, they get the same result without a second charge. Additionally, use database unique constraints on the idempotency key plus merchant combination to prevent database-level duplicates. At the card network level, include the original authorization code when capturing to ensure we capture the same authorization and not create a new charge.

---

**Q2: Walk me through what happens when a customer clicks "Buy Now" with a credit card.**

**Answer**: (1) Customer's browser sends card details to Stripe.js (not the merchant's server), which tokenizes the card in Stripe's PCI-DSS vault and returns a payment method token. (2) Merchant frontend sends the token plus order details to merchant backend. (3) Merchant backend calls POST /payment_intents with the token and amount, including a unique idempotency key. (4) Stripe API checks idempotency key in Redis. (5) Stripe runs fraud detection (velocity checks and ML model) in parallel with preparing the authorization. (6) If fraud score is high, may require 3DS — redirect customer to bank's authentication page. (7) Stripe sends authorization request through acquirer to Visa/Mastercard network to issuing bank (1-2 seconds). (8) Issuing bank responds: approved with auth code or declined with reason code. (9) Stripe creates charge record, publishes payment_intent.succeeded event to Kafka. (10) Kafka consumer triggers webhook delivery to merchant. (11) Stripe responds to merchant API call with success. (12) Merchant shows success page to customer. (13) End of day: acquirer batches settlement, money moves T+1.

---

**Q3: How would you design the webhook delivery system to guarantee at-least-once delivery?**

**Answer**: Webhook events are published to Kafka (durable, replicated). A consumer reads events and writes pending webhook records to the database. A delivery worker pool reads pending webhooks and attempts HTTP POST to merchant endpoints. On 2xx response, mark delivered. On 5xx or timeout, update retry_at with exponential backoff (5s, 30s, 5min, 30min, 2hr, 5hr, 10hr, then daily). After 3 days, mark dead and notify merchant. For at-least-once guarantee, commit the Kafka offset only AFTER successfully writing the webhook to our DB. The worker is idempotent — each webhook has a unique ID included in the payload, merchants should deduplicate. Signature verification (HMAC-SHA256 of timestamp plus payload with merchant's signing secret) prevents replay attacks. Include timestamp in signature and reject events older than 5 minutes to prevent replay. Merchants can replay individual events from the dashboard for missed deliveries.

---

**Q4: What is the difference between a payment processor, a payment gateway, and an acquiring bank?**

**Answer**: A payment gateway is the interface between the merchant and the payment network — it accepts payment details and routes them to the processor. A payment processor handles the actual transaction: it communicates with card networks (Visa/Mastercard) and coordinates the settlement. An acquiring bank (or acquirer) is the merchant's bank — it holds the merchant's account and has a direct contractual relationship with the card networks. Traditional setup: Merchant to Gateway (e.g., Authorize.net) to Processor (e.g., First Data) to Acquirer (e.g., Chase) to Card Network to Issuing Bank. Modern payment platforms like Stripe collapse these layers: Stripe is simultaneously the gateway, processor, and has direct acquiring relationships in many countries. This allows Stripe to offer competitive pricing and faster settlement. Adyen similarly has direct acquiring licenses in most countries, removing intermediaries and improving margins.

---

**Q5: How do you design for PCI-DSS compliance in your architecture?**

**Answer**: The primary strategy is scope minimization — keep as few systems as possible in contact with card data. (1) Use client-side tokenization (Stripe.js or custom iframe): card data goes directly from browser to the secure vault, never touching the merchant's servers. (2) Use payment method tokens everywhere else — tokens are useless without vault access. (3) The vault itself is a hardened subsystem: network-isolated, full audit logging, HSMs (Hardware Security Modules) for encryption key management, multi-factor auth for all access, separate CI/CD pipeline with additional security gates. (4) Never log card numbers — scrub logs at the point of entry. (5) Use field-level encryption in transit and at rest (AES-256). (6) For Level 1: quarterly network scans by Approved Scanning Vendor, annual penetration test, annual on-site audit by QSA. The philosophy: if you do not have it, you cannot leak it.

---

**Q6: How would you handle a scenario where a payment is stuck in processing state due to a crashed server?**

**Answer**: This requires a background recovery process. Any payment stuck in "processing" state for more than 60 seconds is considered suspect. A recovery job runs every 30 seconds and queries for these payments. For each one: (1) Query the card network gateway with the original transaction reference: "Did this transaction complete?" (2) If the network says yes, authorized — update our DB to "authorized", publish event, continue flow. (3) If the network says no record — mark as "failed", update DB, notify merchant. (4) If the network is unreachable — leave in "processing", retry next cycle. The idempotency key prevents re-creating a new payment on retry — the recovery path uses the existing payment reference. The key principle: the card network and issuing bank authorization is the source of truth about whether money was held.

---

**Q7: Walk me through double-entry bookkeeping in a payment system.**

**Answer**: Double-entry bookkeeping records every financial transaction as two entries — a debit and a credit of equal amount — ensuring books always balance (sum = 0). Example: Customer pays merchant $100, Stripe takes $3 fee. Entries: (1) Debit customer account: -$100, (2) Credit Stripe funds held: +$100. When merchant is paid out: (3) Debit Stripe funds held: -$97, (4) Credit merchant settlement account: +$97, (5) Debit Stripe funds held fee portion: -$3, (6) Credit Stripe revenue: +$3. Invariant: sum of all ledger entries = 0 always. This allows balance calculation for any account at any time (sum all credits minus sum all debits), detection of bugs (if sum is not 0, something went wrong), and a complete audit trail. Ledger entries are APPEND-ONLY — never updated or deleted. To "undo" a transaction, you add REVERSE entries (same amounts, debit/credit swapped).

---

**Q8: How would you design fraud detection that operates in real time without adding significant latency?**

**Answer**: Architecture: Fraud detection runs synchronously within a strict 200ms SLA. (1) Pre-compute features offline: customer's average transaction amount, typical merchant categories, device fingerprint history — stored in Redis feature store, updated by background job after each transaction. (2) Real-time rule engine (under 5ms): check velocity rules from Redis counters — for example, `INCR card:{hash}:attempts:1min` and check against threshold. (3) ML inference (under 100ms): load pre-computed feature vector from Redis, run gradient boosted model (XGBoost) from in-memory model server. Fast models win over accurate-but-slow models in real-time fraud. (4) If fraud service does not respond in 200ms, fall back to rule-only decision. (5) Async enrichment: after payment completes, enrich with additional signals and feed back to re-evaluate. High-confidence fraud detected post-payment triggers refund plus merchant flag. The Stripe Radar product uses this tiered approach.

---

**Q9: How do you handle currency conversion and foreign exchange in a payment system?**

**Answer**: There are two FX conversion points: at payment time and at settlement time. Our system supports presentment currency (what customer sees and pays) versus settlement currency (what merchant receives). The approach: (1) At payment initiation, capture the mid-market FX rate from a provider (ECB, Bloomberg). (2) Apply a markup — Stripe charges 1% FX fee. (3) Lock this rate for the payment — the customer knows exactly what they will pay. (4) Convert at settlement using the locked rate (merchant receives expected amount). FX risk management: we accumulate FX positions (promised merchants EUR but collected USD). These positions are hedged using FX forward contracts — lock today's rate for delivery in 1-2 days. FX rates are refreshed every minute, cached in Redis. Every payment stores the exact rate used so reconciliation can verify amounts.

---

**Q10: What are the consistency guarantees you need in a payment system and how do you achieve them?**

**Answer**: Payment systems need STRONG consistency for state transitions (payment cannot be in two states simultaneously), EXACTLY-ONCE semantics for money movement (never charge twice, never miss a charge), and eventual consistency is acceptable for non-critical paths (reporting, analytics). How we achieve this: (1) Single PostgreSQL master for writes — serializable isolation prevents two simultaneous updates to the same payment row. (2) Pessimistic locking (SELECT FOR UPDATE) on payment intent before any state transition. (3) State machine enforcement in code AND in DB (CHECK constraints). (4) Distributed locks (Redis) for cross-service coordination. (5) Outbox pattern for Kafka events: write the event to DB in the same transaction as the state change, then a background job publishes to Kafka — ensures event is published if and only if the DB state changed. (6) Idempotent consumers: Kafka consumers use the event ID to deduplicate. (7) Saga pattern for distributed transactions: each step has a compensating action (charge fails means reverse ledger entry). The overall system achieves financial correctness through a combination of database transactions, distributed locking, and saga-based compensation.

---

*End of Case Study 33: Design a Payment System*
