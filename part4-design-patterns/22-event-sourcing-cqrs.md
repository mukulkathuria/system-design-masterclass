# 22. Event Sourcing & CQRS — The Complete Guide

> **Plain English Goal:** By the end of this file, you will understand why some systems store *what happened* instead of *what is*, how to build a separate read-optimised view of that data, and exactly when (and when not) to use these patterns.

---

## Table of Contents

1. [Traditional CRUD — The Default Starting Point](#1-traditional-crud)
2. [The Problems CRUD Runs Into](#2-crud-limitations)
3. [Event Sourcing — Storing History, Not Just State](#3-event-sourcing)
4. [Rebuilding State From Events](#4-rebuilding-state)
5. [Benefits of Event Sourcing](#5-benefits)
6. [Costs and Trade-offs](#6-costs)
7. [Snapshots — Taming Long Event Logs](#7-snapshots)
8. [CQRS — Separating Reads From Writes](#8-cqrs)
9. [Commands vs Queries Explained](#9-commands-vs-queries)
10. [CQRS With Different Databases](#10-cqrs-databases)
11. [Event Sourcing + CQRS Together](#11-es-plus-cqrs)
12. [The Event Store](#12-event-store)
13. [Projections — Building Read Models](#13-projections)
14. [Event Schema Evolution](#14-schema-evolution)
15. [Real-World: Banking Ledgers](#15-banking)
16. [Real-World: E-Commerce Order Lifecycle](#16-ecommerce)
17. [Greg Young — The Person Behind It All](#17-greg-young)
18. [When NOT To Use These Patterns](#18-when-not-to-use)
19. [Agent Discussion Q&A](#19-agent-discussion)
20. [Top 10 Interview Questions](#20-interview-questions)

---

## 1. Traditional CRUD

**CRUD = Create, Read, Update, Delete.** It is the approach almost every developer learns first, and it powers the vast majority of software in production today.

### The Mental Model

Imagine a whiteboard in your kitchen where you write your grocery list. When you buy milk, you *erase "milk"* and the list now shows what you still need. The board always shows **current state** — and only current state.

That is exactly what a traditional CRUD database does.

```
+-------------------+       +-----------------------------+
|   HTTP Request    |       |        SQL Database         |
|                   |       |                             |
|  PUT /users/42    | ----> |  UPDATE users               |
|  { balance: 950 } |       |  SET balance = 950          |
|                   |       |  WHERE id = 42              |
+-------------------+       +-----------------------------+
                                         |
                                         v
                            +-----------------------------+
                            |  users table                |
                            |  id | name  | balance       |
                            |  42 | Alice | 950           |  <-- only current value
                            +-----------------------------+
```

### What a Typical CRUD Stack Looks Like

```
Browser / Mobile App
        |
        v
   REST API Layer
  (Express / Django / Spring)
        |
        v
  Service / Business Logic
        |
        v
  ORM (Sequelize / Hibernate / SQLAlchemy)
        |
        v
  Relational Database (PostgreSQL / MySQL)
  [Single table holds current state]
```

### Why CRUD is Great (Most of the Time)

- Simple to understand and implement
- Every developer knows SQL
- Mature tooling: ORMs, migrations, backups
- Works perfectly for 90% of applications
- Easy to query: "What is Alice's balance right now?" → one SELECT

---

## 2. CRUD Limitations

### The Overwritten History Problem

Go back to the whiteboard. When you erased "milk," you lost the fact that milk was *ever on the list*. With CRUD, the same thing happens.

**Scenario:** Alice's bank account balance is $1,000. She makes three transactions:
- Receives $500 salary
- Pays $300 rent
- Buys $250 groceries (this fails — insufficient funds after rent)

With CRUD, the database just stores `balance = 1200` (1000 + 500 - 300). You can't answer:
- "What transactions led to this balance?"
- "Did anyone try a transaction that was rejected?"
- "What was Alice's balance last Tuesday at 3pm?"
- "Did a bug in our payment code create an incorrect deduction?"

### The Audit Trail Gap

Regulators in finance, healthcare, and legal industries require a complete audit trail. With CRUD, you must build a *separate* audit log table and remember to write to it on every update. If you forget once, the audit log is incomplete. Worse, if someone updates the database directly (bypassing your application), the audit log never sees it.

### The "What Happened?" Debugging Problem

A bug corrupts some records in your database. With CRUD, you see the corrupted state but have no way to replay the sequence of events that led to it. Debugging becomes archaeology — examining logs, metrics, and traces pieced together from many sources.

### The Notification / Integration Problem

When Alice's balance changes, you want to:
- Send her an SMS notification
- Update a fraud-detection system
- Refresh a real-time dashboard

With CRUD, the only way to know something changed is to poll the database or bolt on triggers/change-data-capture — all of which are afterthoughts.

```
CRUD Shortcomings Summary:
+----------------------+------------------------------------------+
| Problem              | Why It Hurts                             |
+----------------------+------------------------------------------+
| No history           | Can't answer "what happened?"            |
| No audit trail       | Compliance risk; bolted-on logs are weak |
| Hard debugging       | Can't replay events to find bug cause   |
| Poor integration     | Other systems can't react to changes    |
| No time travel       | Can't see state at a past point in time |
+----------------------+------------------------------------------+
```

---

## 3. Event Sourcing

### The Core Idea

**Instead of storing the current state of something, store every event that ever happened to it.**

The analogy here is an **accounting ledger** — and it is the perfect one.

### The Accounting Ledger Analogy

A professional accountant does not keep a single number that says "current bank balance = $1,200." Instead, they keep a ledger — a sequential, append-only list of every transaction:

```
LEDGER FOR ACCOUNT: ALICE-001
+------+------------+---------+------------+---------+
| Line | Date       | Memo    | Debit ($)  | Credit ($)|
+------+------------+---------+------------+---------+
|  1   | 2024-01-01 | Opening |            | 1000.00 |
|  2   | 2024-01-15 | Salary  |            |  500.00 |
|  3   | 2024-01-20 | Rent    |  300.00    |         |
|  4   | 2024-01-22 | Groceries| 250.00   |         (rejected)|
+------+------------+---------+------------+---------+
```

The **current balance** ($1,200) is *derived* by reading the ledger from top to bottom and applying each line. The ledger itself is the source of truth. Nobody erases lines from a ledger.

### Event Sourcing Architecture

```
User Action
    |
    v
+-------------------+
|  Command Handler  |  <-- validates the command
+-------------------+
    |
    | Appends event(s)
    v
+-------------------------------------------+
|           EVENT STORE (append-only)       |
|                                           |
|  Stream: account-alice-001                |
|  +---------+-----------+-----------+      |
|  | seq:1   | seq:2     | seq:3     |      |
|  | Account | Money     | Money     |      |
|  | Opened  | Deposited | Withdrawn |      |
|  | $1000   | $500      | $300      |      |
|  +---------+-----------+-----------+      |
+-------------------------------------------+
    |
    | Read and replay
    v
+-------------------+
|   Current State   |  balance = $1,200
+-------------------+
```

### What an Event Looks Like

Events are plain data structures that describe something that **already happened** (past tense, immutable):

```python
# Good event names (past tense)
class MoneyDeposited:
    account_id: str
    amount: Decimal
    currency: str
    timestamp: datetime
    transaction_id: str
    deposited_by: str

class OrderPlaced:
    order_id: str
    customer_id: str
    items: List[OrderItem]
    total_amount: Decimal
    placed_at: datetime

class UserEmailChanged:
    user_id: str
    old_email: str
    new_email: str
    changed_at: datetime
    changed_by: str  # who made the change (self or admin)
```

Notice: events capture **context** — who, what, when, why. You can never add this information later if you don't capture it now.

### Events Are Immutable

Once written, events are **never modified or deleted** (barring extraordinary circumstances like GDPR right-to-erasure, which we address separately). An event is a fact about the past. The past cannot be changed.

---

## 4. Rebuilding State From Events

### The Fold / Reduce Pattern

Given a stream of events, you rebuild the current state by "folding" or "reducing" them — applying each event to the previous state one at a time:

```
Initial State: {}
    |
    + Apply AccountOpened($1000)  --> { balance: 1000, status: "active" }
    |
    + Apply MoneyDeposited($500)  --> { balance: 1500, status: "active" }
    |
    + Apply MoneyWithdrawn($300)  --> { balance: 1200, status: "active" }
    |
    v
Current State: { balance: 1200, status: "active" }
```

### Code Example (Python)

```python
from dataclasses import dataclass, field
from decimal import Decimal
from typing import List, Any

@dataclass
class BankAccount:
    account_id: str = ""
    balance: Decimal = Decimal("0")
    status: str = "closed"
    owner_name: str = ""

def apply_event(state: BankAccount, event: dict) -> BankAccount:
    """Apply a single event to produce a new state."""
    event_type = event["type"]

    if event_type == "AccountOpened":
        return BankAccount(
            account_id=event["account_id"],
            balance=Decimal(event["opening_balance"]),
            status="active",
            owner_name=event["owner_name"]
        )
    elif event_type == "MoneyDeposited":
        return BankAccount(
            account_id=state.account_id,
            balance=state.balance + Decimal(event["amount"]),
            status=state.status,
            owner_name=state.owner_name
        )
    elif event_type == "MoneyWithdrawn":
        return BankAccount(
            account_id=state.account_id,
            balance=state.balance - Decimal(event["amount"]),
            status=state.status,
            owner_name=state.owner_name
        )
    elif event_type == "AccountFrozen":
        return BankAccount(
            account_id=state.account_id,
            balance=state.balance,
            status="frozen",
            owner_name=state.owner_name
        )
    else:
        return state  # Unknown event — ignore gracefully

def rebuild_state(events: List[dict]) -> BankAccount:
    """Replay all events to get current state."""
    state = BankAccount()
    for event in events:
        state = apply_event(state, event)
    return state

# Usage
events = [
    {"type": "AccountOpened", "account_id": "alice-001",
     "opening_balance": "1000", "owner_name": "Alice"},
    {"type": "MoneyDeposited", "amount": "500"},
    {"type": "MoneyWithdrawn", "amount": "300"},
]

current = rebuild_state(events)
print(current.balance)  # Decimal('1200')
```

### Time Travel

Because every state was produced by a sequence of events, you can reconstruct **any historical state** by replaying only events up to a given point in time:

```python
def state_at(events: List[dict], timestamp: str) -> BankAccount:
    """What was the state at a specific point in time?"""
    relevant_events = [
        e for e in events
        if e["timestamp"] <= timestamp
    ]
    return rebuild_state(relevant_events)
```

---

## 5. Benefits of Event Sourcing

```
+-------------------------+------------------------------------------------+
| Benefit                 | Explanation                                    |
+-------------------------+------------------------------------------------+
| Complete audit trail    | Every change is recorded with who/when/why    |
| Time travel             | Reconstruct state at any historical moment    |
| Debugging               | Replay exact sequence leading to a bug       |
| Event replay            | Re-run events through new business logic     |
| Integration             | Other services subscribe to event streams    |
| No data loss            | Nothing is ever deleted or overwritten       |
| Temporal queries        | "What did users do between 2pm and 3pm?"    |
| Compliance              | Meets GDPR, PCI-DSS, SOX audit requirements|
+-------------------------+------------------------------------------------+
```

### Deeper Dive: Event Replay

Suppose you discover a bug in your discount-calculation logic. In CRUD, you have no way to know which orders were affected. With event sourcing:

1. Fix the bug in your code
2. Replay all `OrderPlaced` events through the corrected code
3. Generate corrected `OrderTotal` read models
4. Done — no manual data migrations needed

### Deeper Dive: Integration

Events are a natural integration mechanism. When `OrderPlaced` happens, you can:
- Update inventory (subtract stock)
- Notify the warehouse
- Send a confirmation email
- Update a recommendation engine
- Trigger fraud detection

All of these consumers receive the same event. Adding a new consumer requires zero changes to the producer.

---

## 6. Costs of Event Sourcing

### The Hard Truths

Event sourcing is not free. It trades simplicity for power, and many teams underestimate the costs.

```
+---------------------------+----------------------------------------------+
| Cost                      | Why It Is Painful                            |
+---------------------------+----------------------------------------------+
| Increased complexity      | More moving parts; new concepts to learn    |
| Eventual consistency      | Read models may lag behind write side       |
| Event schema evolution    | Changing event structure is very hard      |
| Query difficulty          | Filtering events is not as easy as SQL     |
| Storage growth            | Events accumulate forever                  |
| Mental model shift        | Most developers think in CRUD terms        |
| Tooling immaturity        | Fewer ORMs/libraries support ES natively  |
| Debugging complexity      | More system components to reason about    |
+---------------------------+----------------------------------------------+
```

### Eventual Consistency Explained

When a command is processed, the event is written to the event store. Read models (projections) are updated *asynchronously*. There is a brief window where the write side has updated but the read side has not caught up.

```
Time 0: User places order
Time 0: OrderPlaced event written to event store
Time 0: User sees "Order placed!"
Time 0 + 50ms: Projection updates inventory read model
Time 0 + 100ms: Projection updates "my orders" read model

In that 100ms window, if the user checks "my orders," they may not see the new order yet.
```

For many business scenarios this is acceptable. For some (e.g., showing the user their own just-placed order), you need strategies like "read your own writes."

---

## 7. Snapshots — Taming Long Event Logs

### The Problem

An account with 10 years of daily transactions has ~3,650 events. Replaying 3,650 events every time someone checks their balance is slow.

### The Solution: Periodic Snapshots

A **snapshot** is a checkpoint that captures the full state of an aggregate at a given event sequence number. Instead of replaying from event #1, you replay from the most recent snapshot forward.

```
EVENT STREAM (10 years of account activity):
[E1][E2][E3]...[E1000]...[E2000]...[E3000]...[E3648]

                SNAPSHOT at E1000        SNAPSHOT at E2000
                (balance: $5,420)        (balance: $7,100)
                    |                        |
                    v                        v
[E1][E2]...[E1000][SNAP]...[E2000][SNAP]...[E3648]

To get current state:
  1. Load snapshot at E2000 (balance: $7,100)
  2. Replay only E2001 through E3648 (~1648 events instead of 3648)
```

### Snapshot Strategy

```
+-------------------+------------------------------------------+
| Strategy          | When to Use                              |
+-------------------+------------------------------------------+
| Every N events    | Simple; good for high-volume streams    |
| Time-based        | Every hour/day; good for time queries   |
| On aggregate load | Snapshot after loading if stale         |
| Manual            | Operator-triggered; full control        |
+-------------------+------------------------------------------+
```

### Key Insight

Snapshots are an **optimisation**, not part of the core event sourcing model. The event log remains the single source of truth. Snapshots can always be deleted and rebuilt from the raw events.

---

## 8. CQRS — Command Query Responsibility Segregation

### What It Solves

Imagine a busy restaurant kitchen. The head chef handles complex orders (commands), but a separate runner handles answering questions from customers ("Is my food ready? What is today's special?"). Mixing these responsibilities creates chaos.

CQRS applies the same logic to software: **commands** (write operations that change state) and **queries** (read operations that return data) have *fundamentally different* characteristics and should be handled by different code paths — and often, different data stores.

### Traditional Architecture (Mixed Read/Write)

```
+-------------+
|   API Layer |
+------+------+
       |
       | (both reads and writes go here)
       v
+------+------+
|  Service    |
+------+------+
       |
       v
+------+------+
|  Database   |  <-- same tables handle both reads and writes
+-------------+
```

### CQRS Architecture

```
+-------------------+         +-------------------+
|   Write Side      |         |   Read Side       |
|   (Commands)      |         |   (Queries)       |
+-------------------+         +-------------------+
         |                              |
         v                              v
+-------------------+         +-------------------+
|  Command Handler  |         |  Query Handler    |
+-------------------+         +-------------------+
         |                              |
         v                              v
+-------------------+         +-------------------+
|  Write Database   |         |  Read Database    |
|  (Event Store /  |         |  (Optimised for   |
|   Postgres)       | ------> |   fast queries)  |
+-------------------+         +-------------------+
         |
         | publishes events
         |
         +---> Projection Worker --> Read Database
```

---

## 9. Commands vs Queries Explained

### The Fundamental Difference

Bertrand Meyer's **Command Query Separation (CQS)** principle states:

> "A method should either *change state* (command) or *return a value* (query), but not both."

CQRS takes this principle and applies it at the *architectural level* — separate classes, handlers, and data stores.

### Commands

A command is an **intention to do something**. It may succeed or fail. It changes state but returns nothing (or just an acknowledgment).

```python
# Commands — imperative mood, may fail
class PlaceOrder:
    customer_id: str
    items: List[Item]
    shipping_address: Address

class CancelOrder:
    order_id: str
    reason: str
    cancelled_by: str

class UpdateShippingAddress:
    order_id: str
    new_address: Address

# Command handler
class OrderCommandHandler:
    def handle_place_order(self, cmd: PlaceOrder) -> None:
        # Validate: Is the customer allowed to order?
        # Validate: Are items in stock?
        # Emit: OrderPlaced event
        # Return: nothing (or an acknowledgment ID)
        pass
```

### Queries

A query is a **request for information**. It never changes state. It always returns data.

```python
# Queries — question-like, always return data
class GetOrderById:
    order_id: str

class GetOrdersForCustomer:
    customer_id: str
    status_filter: Optional[str]
    page: int
    page_size: int

class GetPopularProductsThisWeek:
    category: Optional[str]
    limit: int = 10

# Query handler
class OrderQueryHandler:
    def handle_get_order(self, query: GetOrderById) -> OrderView:
        # Read directly from read-optimised database
        # No business logic, no state changes
        return self.read_db.find_order(query.order_id)
```

### Why Separate Them?

```
+------------------+-------------------+----------------------------+
| Dimension        | Commands          | Queries                    |
+------------------+-------------------+----------------------------+
| Frequency        | Less frequent     | Very frequent (10-100x more)|
| Complexity       | Complex logic     | Simple data retrieval      |
| Consistency need | Strong (ACID)     | Eventual OK in many cases  |
| Scaling needs    | Moderate          | High (read traffic)        |
| Latency need     | Can be async      | Must be fast (< 100ms)    |
| Data shape       | Domain objects    | Denormalised view models  |
+------------------+-------------------+----------------------------+
```

---

## 10. CQRS With Different Databases

### The Power Move

Once you separate commands from queries, you can use *completely different databases* for each side, choosing the tool best suited for each job.

```
+-----------------------------------------------------------+
|                    CQRS WITH POLYGLOT PERSISTENCE         |
+-----------------------------------------------------------+

WRITE SIDE:                          READ SIDE:
                                     
PlaceOrder -----> Event Store        GetOrder -----> PostgreSQL
                  (EventStoreDB)     (fast lookup by ID)
                  |                  
CancelOrder ----> |                  SearchOrders -> Elasticsearch
                  |                  (full-text, filters, facets)
UpdateAddress --> |                  
                  |                  GetDashboard -> Redis
                  |                  (pre-computed, cached)
                  |                  
                  +---> Projection   GetOrderHistory -> Cassandra
                        Workers      (time-series, append-only reads)
                        |            
                        +--> Postgres (writes order views)
                        +--> Elasticsearch (indexes order data)
                        +--> Redis (updates dashboard counters)
```

### Real-World Database Pairings

```
+-------------------+------------------+-------------------------------+
| Write Store       | Read Store       | Best For                      |
+-------------------+------------------+-------------------------------+
| EventStoreDB      | PostgreSQL       | Standard app with history     |
| EventStoreDB      | Elasticsearch    | Search-heavy applications     |
| PostgreSQL (ES)   | Redis            | Real-time dashboards          |
| Kafka             | ClickHouse       | Analytics / BI queries        |
| EventStoreDB      | MongoDB          | Document-heavy read models    |
| PostgreSQL (ES)   | Neo4j            | Graph-based recommendations  |
+-------------------+------------------+-------------------------------+
```

---

## 11. Event Sourcing + CQRS Together

### They Are Separate Patterns!

This is the most common confusion. Greg Young himself has said:

> "CQRS does not require Event Sourcing. Event Sourcing does not require CQRS. They just happen to complement each other very well."

```
Possible Combinations:
+--------------------+-------------------+---------------------------+
| Pattern Combo      | Is It Valid?      | When to Use               |
+--------------------+-------------------+---------------------------+
| CRUD only          | Yes (most common) | Simple apps               |
| CRUD + CQRS        | Yes               | High read:write ratio     |
| Event Sourcing     | Yes               | Need full audit trail     |
|   only             |                   |                           |
| ES + CQRS          | Yes (power combo) | Complex domains, scale    |
+--------------------+-------------------+---------------------------+
```

### How They Work Together

Event sourcing gives you an append-only log of everything that happened. CQRS gives you a clean way to build multiple different read models from that log.

```
Full ES + CQRS Architecture:
                                                          
  HTTP Request                                           
       |                                                 
       v                                                 
  [Command: PlaceOrder]                                  
       |                                                 
       v                                                 
  [Command Handler]                                      
       | validates                                       
       v                                                 
  [Load Aggregate from Event Store]                      
       | replays events                                  
       v                                                 
  [Order Aggregate decides: valid!]                      
       |                                                 
       v                                                 
  [Append OrderPlaced event to Event Store]              
       |                                                 
       +--> [Projection A: Order List Read Model]        
       |         writes to PostgreSQL                    
       |                                                 
       +--> [Projection B: Search Index]                 
       |         writes to Elasticsearch                 
       |                                                 
       +--> [Projection C: Analytics]                    
       |         writes to ClickHouse                    
       |                                                 
       +--> [Notification Service]                       
                 sends email/SMS                         
                                                         
  HTTP Read Request                                      
       |                                                 
       v                                                 
  [Query: GetOrderById]                                  
       |                                                 
       v                                                 
  [Query Handler reads from PostgreSQL read model]       
       |                                                 
       v                                                 
  [Returns denormalised order view — fast!]              
```

---

## 12. The Event Store

### What Is an Event Store?

An event store is a database purpose-built for event sourcing. It must support:

1. **Append-only writes** — you can only add events, never modify or delete
2. **Ordered reads** — events must be returned in the exact order they were written
3. **Stream-based access** — events are grouped by aggregate (e.g., "all events for order-123")
4. **Optimistic concurrency control** — prevent two writers from corrupting the same stream

### EventStoreDB

The reference implementation, created by Greg Young. Key features:

```
EventStoreDB Key Features:
+---------------------------+---------------------------------------------+
| Feature                   | Description                                 |
+---------------------------+---------------------------------------------+
| Persistent subscriptions  | Consumers get every event, even if offline |
| Catch-up subscriptions    | New consumer can replay from beginning     |
| Projections               | Server-side event processing               |
| Clustering                | High availability and horizontal scale    |
| HTTP/gRPC API             | Language-agnostic access                  |
| Built-in concurrency      | Optimistic locking via expected version   |
+---------------------------+---------------------------------------------+
```

### Kafka as an Event Store

Apache Kafka can act as an event store with some caveats:

```
Kafka Used as Event Store:
+---------------------------+------------------+----------------------------+
| Capability                | Kafka            | EventStoreDB               |
+---------------------------+------------------+----------------------------+
| Append-only               | Yes              | Yes                        |
| Ordered within partition  | Yes              | Yes (per stream)           |
| Long-term retention       | Configurable     | Yes (default forever)     |
| Per-aggregate streams     | Workaround needed| Native (by design)        |
| Optimistic concurrency    | No (manual)      | Yes (built-in)            |
| Projections               | Kafka Streams    | Native server-side        |
| Read throughput           | Excellent        | Good                      |
| Best for                  | Inter-service    | Single service / domain   |
|                           | event streaming  | event sourcing            |
+---------------------------+------------------+----------------------------+
```

### Using PostgreSQL as an Event Store

Many teams use a plain PostgreSQL table as a simple event store:

```sql
CREATE TABLE events (
    id          BIGSERIAL PRIMARY KEY,
    stream_id   TEXT NOT NULL,           -- e.g., "order-123"
    event_type  TEXT NOT NULL,           -- e.g., "OrderPlaced"
    event_data  JSONB NOT NULL,          -- the event payload
    metadata    JSONB,                   -- correlation_id, user_id, etc.
    sequence    BIGINT NOT NULL,         -- position within stream
    timestamp   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    UNIQUE(stream_id, sequence)          -- optimistic concurrency
);

-- Read all events for an order
SELECT * FROM events
WHERE stream_id = 'order-123'
ORDER BY sequence ASC;

-- Append with optimistic concurrency (fail if sequence != expected)
INSERT INTO events (stream_id, event_type, event_data, sequence)
VALUES ('order-123', 'OrderShipped', '{"tracking": "1Z999"}', 5)
ON CONFLICT (stream_id, sequence) DO NOTHING
RETURNING id;
```

---

## 13. Projections — Building Read Models From Events

### What Is a Projection?

A projection is a function that transforms a stream of events into a **read-optimised view** of the data. Think of it like a SQL VIEW, but computed from events rather than tables.

```
Projection = f(events) --> read model
```

### Types of Projections

```
INLINE PROJECTIONS (synchronous, within same transaction):
  Command --> Event --> Projection update --> Read model updated immediately
  Pro: Strong consistency (no lag)
  Con: Slower writes; projection failure blocks command

ASYNC PROJECTIONS (background workers):
  Command --> Event --> [queue] --> Projection worker --> Read model
  Pro: Fast writes; projection failures don't block commands
  Con: Eventual consistency (brief lag)

CATCH-UP PROJECTIONS (for new consumers):
  New service starts --> Reads all events from beginning --> Builds its model
  Pro: Any service can build its own view any time
  Con: Takes time for large event histories
```

### A Concrete Projection Example

```python
class OrderListProjection:
    """
    Builds a flat list of orders optimised for listing pages.
    Maintained by a background worker subscribing to all order events.
    """

    def __init__(self, read_db):
        self.db = read_db

    def handle(self, event: dict):
        event_type = event["type"]

        if event_type == "OrderPlaced":
            self.db.execute("""
                INSERT INTO order_list_view
                  (order_id, customer_id, status, total, placed_at)
                VALUES (%s, %s, 'pending', %s, %s)
            """, [event["order_id"], event["customer_id"],
                  event["total"], event["placed_at"]])

        elif event_type == "OrderShipped":
            self.db.execute("""
                UPDATE order_list_view
                SET status = 'shipped', shipped_at = %s,
                    tracking_number = %s
                WHERE order_id = %s
            """, [event["shipped_at"], event["tracking"],
                  event["order_id"]])

        elif event_type == "OrderCancelled":
            self.db.execute("""
                UPDATE order_list_view
                SET status = 'cancelled', cancelled_at = %s
                WHERE order_id = %s
            """, [event["cancelled_at"], event["order_id"]])
```

### Multiple Projections From the Same Events

One of the great powers of event sourcing: you can build **many different** read models from the same event stream, each optimised for a different query pattern.

```
Same OrderPlaced event -->
  +-- OrderListProjection       (for listing orders: id, status, total)
  +-- OrderDetailProjection     (for order details page: full line items)
  +-- InventoryProjection       (for stock management: reduce stock counts)
  +-- AnalyticsProjection       (for dashboards: revenue, volume metrics)
  +-- SearchIndexProjection     (for search: customer name, product names)
  +-- FraudDetectionProjection  (for fraud: order patterns, velocity)
```

---

## 14. Event Schema Evolution

### The Hardest Problem in Event Sourcing

Events are immutable. Old events live in the store forever. But business requirements change — new fields are needed, old ones become irrelevant, event meanings shift.

This is the **hardest practical challenge** in event sourcing.

### Strategy 1: Weak Schema (Be Lenient)

Design events to be forwards and backwards compatible from the start:
- Add new fields as optional (never required)
- Never remove fields (mark as deprecated instead)
- Never change the meaning of a field

### Strategy 2: Event Versioning (Upcasting)

When an event's structure must change, create a new version and write "upcasters" — functions that transform old events into new ones during read:

```python
# Original event (v1)
class OrderPlaced_v1:
    order_id: str
    customer_id: str
    total: float  # oops, float is bad for money

# New event (v2) — total is now Decimal, and we add currency
class OrderPlaced_v2:
    order_id: str
    customer_id: str
    total: Decimal
    currency: str  # new required field

# Upcaster: converts v1 to v2 on the fly during replay
def upcast_order_placed(event: dict) -> dict:
    if event.get("schema_version", 1) == 1:
        return {
            **event,
            "total": str(Decimal(str(event["total"])).quantize(Decimal("0.01"))),
            "currency": "USD",  # assume USD for old events
            "schema_version": 2
        }
    return event
```

### Strategy 3: Copy-and-Replace

For major structural changes: write a migration that reads all old events and writes new events to a new stream. Old stream is archived.

### Schema Evolution Strategies Summary

```
+---------------------------+----------+----------+--------------------+
| Strategy                  | Effort   | Risk     | Best For           |
+---------------------------+----------+----------+--------------------+
| Weak schema (lenient)     | Low      | Low      | Greenfield systems |
| Upcasting on read         | Medium   | Medium   | Field additions    |
| Event versioning          | Medium   | Low      | Breaking changes   |
| Copy-and-replace          | High     | High     | Major rewrites     |
+---------------------------+----------+----------+--------------------+
```

---

## 15. Real-World: Banking Ledgers

### Banks Have Always Used Event Sourcing

Long before software existed, double-entry bookkeeping (invented in the 15th century) was event sourcing. Banks have always known that the ledger — the list of transactions — is the truth. The balance is a derived value.

### How a Modern Banking System Uses Event Sourcing

```
Banking Event Sourcing Architecture:

Customer Action (ATM, App, Teller)
       |
       v
[Transaction Service — Command Handler]
       |
       | Validates: sufficient funds? Account active? Daily limit OK?
       v
[Account Event Stream in Event Store]
    |-- AccountOpened { owner, initial_deposit }
    |-- MoneyDeposited { amount, source, reference }
    |-- MoneyWithdrawn { amount, destination, reference }
    |-- MoneyTransferred { to_account, amount, reference }
    |-- AccountFrozen { reason, frozen_by, at }
    |-- ChargebackReceived { original_tx_id, amount }
       |
       v (projections)
       |
       +---> [Balance Read Model] --> Customer sees current balance
       |
       +---> [Transaction History] --> Customer sees statement
       |
       +---> [Regulatory Report] --> Submitted to central bank
       |
       +---> [Fraud Detection] --> Checks velocity and patterns
       |
       +---> [Interest Calculation] --> Daily accrual engine
```

### Regulatory Requirements Met by Event Sourcing

- **SOX Compliance:** Every financial event has who, what, when, why
- **PCI-DSS:** Complete audit trail of all payment operations
- **Basel III:** Accurate historical data for risk calculations
- **GDPR Right to Erasure:** Crypto-shredding — encrypt PII in events with a key that can be deleted

### Time Travel for Reconciliation

Banks run nightly reconciliation. With event sourcing, they can reconstruct the exact state of every account at midnight — a critical capability for detecting discrepancies.

---

## 16. Real-World: E-Commerce Order Lifecycle

### The Order as an Event Stream

An e-commerce order is a perfect aggregate for event sourcing because it has a well-defined lifecycle with many state transitions:

```
ORDER LIFECYCLE AS EVENT STREAM:

[OrderPlaced]
    --> Customer submits order
    --> Items, address, payment method captured

[PaymentAuthorised]
    --> Payment gateway authorised the card
    --> Authorisation code captured

[InventoryReserved]
    --> Warehouse system reserved the items
    --> Pick location captured

[OrderConfirmed]
    --> All validations passed, order is confirmed

[OrderPicked]
    --> Warehouse worker picked the items

[OrderPacked]
    --> Items packed, weight and dimensions captured

[OrderShipped]
    --> Handed to carrier, tracking number assigned

[OrderDelivered]
    --> Carrier confirmed delivery
    --> Signature or photo proof captured

-- OR, at various stages, any of:

[PaymentDeclined]
[ItemOutOfStock]
[AddressUndeliverable]
[OrderCancelledByCustomer]
[OrderCancelledBySystem]
[ReturnRequested]
[ReturnReceived]
[RefundIssued]
```

### What Each Projection Builds

```
From the same order event stream:
+---------------------------+------------------------------------------+
| Projection                | Serves                                   |
+---------------------------+------------------------------------------+
| Customer order view       | Customer's "My Orders" page             |
| Warehouse pick list       | Warehouse management system              |
| Shipping label data       | Label printing system                    |
| Accounting entries        | Finance / ERP system                     |
| Customer service view     | CS agent order detail page               |
| Carrier integration       | Shipment tracking updates                |
| Analytics                 | Conversion funnel, revenue metrics       |
+---------------------------+------------------------------------------+
```

---

## 17. Greg Young — The Person Behind It All

### Who Is Greg Young?

Greg Young is a software architect who, in the mid-2000s, articulated and popularised the CQRS and Event Sourcing patterns. His work emerged from Domain-Driven Design (DDD) communities, building on Eric Evans' book "Domain-Driven Design" (2003).

### Key Contributions

**2010 — The CQRS documents**
Greg published "CQRS, Task Based UIs, Event Sourcing agh!" which became the foundational reference for these patterns in the DDD community.

**EventStoreDB**
Greg created EventStoreDB, the first purpose-built event store database, as the reference implementation of event sourcing infrastructure.

**Key Quotes from Greg Young:**

> "The biggest mistake people make is thinking they need Event Sourcing for everything. It is a pattern for specific problems, not a universal architecture."

> "CQRS is an exceptionally simple pattern. It just separates reads from writes. People add enormous complexity on top of it and then blame CQRS."

> "Stop trying to make every read model perfect. Build a simple projection that answers one question well."

### Core Concepts From Greg's Work

1. **Task-based UIs** — Instead of "Edit" forms (CRUD), design UIs around user *intentions* (commands): "Cancel Order," "Change Shipping Address," "Apply Coupon"

2. **Aggregates as consistency boundaries** — An aggregate is the smallest unit that must be consistent at any point. Load it, check business rules, emit events.

3. **Don't publish your domain events directly** — Internal domain events and public integration events are different. Keep them separate.

4. **Versioning from day one** — Always include a version number in your events, even if v1 seems fine. Retrofitting versioning later is painful.

---

## 18. When NOT To Use Event Sourcing

### Greg Young's Own Warning

Greg Young himself is emphatic: **most applications should NOT use event sourcing.** He has said in conference talks:

> "If you are not getting asked 'what was the state at time T?' or 'why did this change?' — you probably don't need Event Sourcing."

### Decision Framework

```
Should You Use Event Sourcing?

START
  |
  v
Do you need a complete audit trail for compliance or legal reasons?
  YES --> Consider Event Sourcing
  NO  --> Continue below
  |
  v
Do you need to debug by replaying exact sequences of operations?
  YES --> Consider Event Sourcing
  NO  --> Continue below
  |
  v
Do you need to rebuild state at arbitrary points in time?
  YES --> Consider Event Sourcing
  NO  --> Continue below
  |
  v
Do you have a complex business domain with many consumers of change events?
  YES --> Consider Event Sourcing + CQRS
  NO  --> Probably don't need Event Sourcing
  |
  v
Use traditional CRUD with change-data-capture if you need basic audit logs.
```

### Specific Cases to Avoid Event Sourcing

```
+-----------------------------+--------------------------------------------+
| Scenario                    | Reason to Avoid ES                         |
+-----------------------------+--------------------------------------------+
| Simple CRUD app             | Massive overkill; adds unneeded complexity |
| Small team / startup        | High learning curve slows delivery         |
| No compliance requirements  | Audit trail not needed                     |
| Simple reporting needs      | Plain SQL views are sufficient             |
| Team unfamiliar with DDD    | ES + CQRS require DDD understanding       |
| Frequent schema changes     | Event schema evolution is very painful    |
| Simple read-heavy apps      | CQRS alone (with CRUD write side) suffices|
| Short-lived data            | Events accumulate; storage cost mounts    |
+-----------------------------+--------------------------------------------+
```

### The Middle Ground: Hybrid Approaches

- **CRUD + Audit Log Table:** Simple, effective for most compliance needs
- **CRUD + Change Data Capture (CDC):** Use Debezium to stream changes without changing app code
- **CRUD + CQRS (no ES):** Separate read/write models without full event sourcing
- **ES for one aggregate only:** Apply ES to the one part of your system that genuinely needs it

---

## 19. Agent Discussion

### 🤖 AGENT DISCUSSION — Junior (Agent-A) vs Senior (Agent-B)

---

**Agent-A:** I've been reading about event sourcing and I'm confused. My database already has `created_at` and `updated_at` columns on every table. Isn't that basically the same thing?

**Agent-B:** Not quite. `created_at` and `updated_at` tell you *when* something changed, but not *what changed*, *why it changed*, *who changed it*, or *what the value was before*. Event sourcing stores the complete "diff" as a meaningful business event — not just timestamps. Think of the difference between "someone edited this document at 3pm" versus a full git commit history showing exactly what lines changed and why.

---

**Agent-A:** OK, so should I use event sourcing in my new side project — a simple todo list app?

**Agent-B:** Absolutely not. A todo app is a perfect CRUD use case. Event sourcing adds enormous complexity — you'd need an event store, projection workers, handle eventual consistency, version events... for what? To know that a todo item was created? Use PostgreSQL, a simple REST API, and move on. Greg Young himself says most apps should never use event sourcing.

---

**Agent-A:** You mentioned "aggregates" several times. What exactly is an aggregate in the context of event sourcing?

**Agent-B:** An aggregate is the unit of consistency in your domain. It's the thing that owns events. In a bank, the BankAccount aggregate owns all events about that specific account. In e-commerce, the Order aggregate owns all events about that specific order. An aggregate enforces business rules (can't withdraw more than the balance), emits events when state changes, and is the boundary within which you guarantee consistency. You load an entire aggregate's events to make a decision, then append new events atomically.

---

**Agent-A:** What happens if two users try to update the same aggregate at the same time?

**Agent-B:** This is handled by optimistic concurrency control. When you load an aggregate, you remember the last event's sequence number (let's say it's 5). When you try to append a new event, you tell the event store: "I expect the current version to still be 5." If another writer already appended event 6, your write fails with a conflict error. Your application then reloads the aggregate (now with event 6 included), re-applies the business logic, and tries again. This is exactly how git handles merge conflicts, conceptually.

---

**Agent-A:** How do I query all orders for a customer in event sourcing? I can't just do `SELECT * FROM orders WHERE customer_id = 123`...

**Agent-B:** Correct — that's where projections come in. You build a read model specifically for that query. A background worker listens to all order events and maintains a `customer_orders` table in your read database: `(order_id, customer_id, status, total, created_at)`. Your query then hits that table, which is optimised exactly for that access pattern. The read model is derived from events but stored in a query-friendly format. This is why event sourcing naturally leads to CQRS.

---

**Agent-A:** So if my read model goes down and the projection worker falls behind, my users might see stale data?

**Agent-B:** Exactly — that's the eventual consistency trade-off. The events are always in the event store (the truth), but the derived read models may lag. The lag is usually milliseconds to seconds, which is fine for most use cases. But for things like "show the user the order they just placed" — you have a few strategies: redirect the user to a "processing" page, use the write side to return the data directly (bypassing the read model), or use read-your-own-writes patterns. It's a real cost that you need to design around explicitly.

---

**Agent-A:** Can I use Kafka as my event store?

**Agent-B:** You can, but it's not ideal for pure event sourcing. Kafka is optimised for high-throughput event *streaming* — it's great at moving events between services. But it lacks native support for aggregate-specific streams, optimistic concurrency control, and efficient single-aggregate reads. EventStoreDB is purpose-built for event sourcing. Many teams use both: EventStoreDB as the write-side event store per domain, and Kafka as the messaging bus to distribute events to other services. But if you're already deep in Kafka, using it as an event store with careful partitioning by aggregate ID is workable.

---

**Agent-A:** What is event upcasting and when do I need it?

**Agent-B:** Upcasting is transforming an old event format into a new one on the fly when you read it. You need it when you change an event's schema after events are already in the store. Since you can't modify the stored events (immutability), you instead write an "upcaster" function that says: "When I read an `OrderPlaced` event with version 1, transform it to version 2 by adding the `currency` field with default 'USD'." This translation happens at read time, so your business logic always sees the latest event format. It's like a database migration that runs lazily when data is accessed.

---

**Agent-A:** How does GDPR work with event sourcing if events are immutable? Users have a right to be forgotten.

**Agent-B:** Great question. The most elegant solution is **crypto-shredding**: encrypt all personally identifiable information (PII) in events using a per-user encryption key. When a user exercises their right to erasure, you delete their encryption key. Now all their PII in the event store is still there, but it's encrypted with a key that no longer exists — effectively erased. The event structure remains intact (event IDs, timestamps, non-PII data) which satisfies the audit trail. Another approach: store PII in a separate, easily deletable "PII store" and reference it by an opaque ID in events.

---

**Agent-A:** Our team is debating: should we use event sourcing for our main e-commerce order system? What questions should we be asking?

**Agent-B:** Ask these: (1) Do you have regulatory audit requirements? (2) Do you have a complex order lifecycle with many state transitions and consumers? (3) Do your business stakeholders ever ask "why did this order end up in this state?" If yes to these, event sourcing fits. Also ask: (4) Does your team know DDD? (5) Are you ready to design around eventual consistency? (6) Do you have the engineering bandwidth to set up and maintain the infrastructure? If your team is small and shipping fast, start with CRUD + audit log tables. You can migrate to event sourcing later for specific aggregates that need it.

---

**Agent-A:** What's the difference between a domain event and an integration event?

**Agent-B:** A domain event is an internal event within your bounded context — it's part of your domain model and can be very granular and specific to your internal logic. An integration event is a public contract published to other services — it should be stable, versioned carefully, and not expose internal domain details. For example, your internal domain might emit `CustomerBillingAddressUpdated` with all internal fields. Your integration event might be `CustomerAddressChanged` with only the fields other services need. Keeping these separate protects you from having to change other services every time your internal model evolves.

---

**Agent-A:** How do snapshots affect the event replay process exactly?

**Agent-B:** Think of a snapshot as a save point in a video game. Without snapshots, replaying an aggregate with 10,000 events means applying all 10,000 one by one. With a snapshot at event 9,500, you load the snapshot (which gives you the state as of event 9,500) and then only replay events 9,501 through 10,000. Snapshots are stored alongside events but are never the source of truth — if a snapshot is corrupted or lost, you rebuild it from raw events. A common strategy: take a snapshot every 100 events, or whenever an aggregate is loaded and its event count exceeds a threshold.

---

**Agent-A:** Why does the pattern say commands return nothing? That feels weird — don't I need to know the new ID?

**Agent-B:** This is a common adjustment point. The strict interpretation says commands are fire-and-forget, but pragmatically, commands often return a command ID or the generated aggregate ID. What they should NOT return is the new state. Why? Because the read model might not be updated yet (eventual consistency), so returning the "current state" from the write side would be misleading. Return the order ID so the client can poll or the UI can navigate to the right page. Some systems use a "saga" pattern where the client subscribes to events matching their command ID to know when processing is complete.

---

**Agent-A:** How would I test an event-sourced system?

**Agent-B:** The beauty of event sourcing is that testing becomes very clean. Given-When-Then maps directly to: Given (a list of past events that put the aggregate in a state), When (a command is issued), Then (expect specific new events to be emitted). No database mocking needed — your aggregate is a pure function of events. Example: Given [AccountOpened($1000), MoneyDeposited($500)], When [Withdraw($2000)], Then [InsufficientFundsError — no event emitted]. Your business rules are testable with just in-memory lists. Integration tests then verify that events actually flow through the event store and projections.

---

**Agent-A:** I keep hearing about "sagas" and "process managers." How do they relate to event sourcing?

**Agent-B:** A saga (or process manager) handles long-running business processes that span multiple aggregates or services. In event sourcing, they listen to events and issue commands in response. Example: When `OrderPlaced` event arrives, the PaymentSaga issues a `ChargePayment` command to the payment service. When `PaymentSucceeded` event arrives, the saga issues `ReserveInventory`. When `InventoryReserved` arrives, it issues `ConfirmOrder`. If any step fails, the saga issues compensating commands (like `RefundPayment`). This is the event-driven equivalent of a distributed transaction. Sagas coordinate across aggregates without locking, using eventual consistency.

---

**Agent-A:** What monitoring do I need for an event-sourced system?

**Agent-B:** You need to monitor several things traditional systems don't worry about: (1) Event store lag — how far behind is each projection? Alert if a projection falls more than N seconds behind. (2) Projection replay health — is the worker processing events or stuck? (3) Dead-letter queue — events that failed projection processing; these need human review. (4) Event store disk growth — events never delete, so plan for storage growth. (5) Correlation IDs — trace a command through all its downstream events and projections. (6) Consumer group offsets if using Kafka. Observability is harder in async systems, so invest in good distributed tracing from day one.

---

**Agent-A:** If I want to add a new feature that needs historical data from before I started event sourcing, what do I do?

**Agent-B:** This is a genuine pain point. Option 1: Synthetic events — take your current CRUD data and generate "artificial" events for the past state: `AccountOpened` for every existing account with its current balance. You lose the true history (since you're making it up) but you get a consistent starting point. Option 2: Hybrid — keep old CRUD data as a "starting snapshot" and begin event sourcing from migration day. New aggregates use full event sourcing; old ones have an artificial genesis event. Option 3: Start fresh — only use event sourcing for new accounts/orders/etc. and let old ones live in the CRUD model. Whichever you choose, document the migration boundary clearly.

---

**Agent-A:** Last question — what's the one mistake you see teams make most often with event sourcing?

**Agent-B:** Using it everywhere, for everything, all at once. Teams read about event sourcing, get excited, and decide to re-architect their entire platform. This leads to enormous complexity, slow delivery, and eventually abandonment. The right approach: identify the one or two aggregates in your system where event sourcing genuinely adds value — typically the ones with complex lifecycle, compliance requirements, or integration needs. Apply it there. Leave everything else as CRUD. Prove the pattern works in your team and infrastructure before expanding. Event sourcing is a scalpel, not a sledgehammer.

---

## 20. Top 10 Interview Questions

### 🎯 TOP 10 INTERVIEW QUESTIONS

---

**Q1: What is Event Sourcing and how does it differ from traditional CRUD?**

**A:** Traditional CRUD stores only the current state of an entity — when you update a record, the previous value is overwritten and lost. Event Sourcing instead stores every event that caused state to change, as an immutable, append-only log. The current state is derived by replaying all events in order. The analogy is an accounting ledger: a bank doesn't store just your current balance; it stores every transaction, and your balance is calculated from the ledger. Key differences: CRUD stores state, ES stores transitions; CRUD allows updates/deletes, ES is append-only; CRUD loses history, ES retains complete history; CRUD answers "what is?" instantly, ES answers "how did we get here?" naturally.

---

**Q2: What is CQRS and why would you use it?**

**A:** CQRS stands for Command Query Responsibility Segregation. It separates the write side (commands — operations that change state) from the read side (queries — operations that return data). You use it when read and write workloads have different characteristics: reads are 10-100x more frequent than writes, reads need different data shapes than what's stored, or you want to scale reads and writes independently. In practice, you might write to a normalised PostgreSQL database (optimised for ACID writes) while reading from a denormalised Elasticsearch index (optimised for fast searches). CQRS does NOT require event sourcing — you can use it with plain CRUD databases. They are separate, complementary patterns.

---

**Q3: How do you rebuild current state from an event log?**

**A:** You use the fold/reduce pattern: start with an empty/initial state, then apply each event in sequence to produce a new state. In code: `current_state = reduce(apply_event, all_events, initial_state)`. The `apply_event` function is a pure function that takes the current state and one event and returns the next state. This is deterministic — given the same events in the same order, you always get the same state. To get state at a historical point in time, filter events to only those before that timestamp, then fold. This "time travel" capability is a core benefit of event sourcing.

---

**Q4: What are projections in event sourcing and why are they important?**

**A:** A projection is a process that reads events from the event store and builds a read-optimised view (read model) for a specific query pattern. Think of it as continuously updating a materialised view. For example: from a stream of order events, a projection might build a `customer_orders` table in PostgreSQL (for listing orders) AND an Elasticsearch index (for searching orders) AND a Redis hash (for dashboard counters) — all from the same events. Projections are important because event stores are not optimised for arbitrary queries; projections bridge this gap. They can be rebuilt from scratch by replaying all events, which means adding new query requirements later is just adding a new projection.

---

**Q5: What is optimistic concurrency control in event sourcing and why do you need it?**

**A:** When loading an aggregate, you record its last event sequence number (e.g., version 5). When appending new events, you assert: "Write this event only if the aggregate is still at version 5." If another process has already written version 6 (a concurrent update), your write fails with a conflict. This prevents two simultaneous commands from corrupting the aggregate's state — for example, two withdrawal requests both reading "balance = $500" and both approving a $400 withdrawal. On conflict, the application reloads the aggregate and retries the business logic. This is exactly analogous to optimistic locking in CRUD databases (version/etag columns) and is how event stores like EventStoreDB implement concurrency control.

---

**Q6: What is eventual consistency in CQRS systems, and how do you handle it?**

**A:** Eventual consistency means that after a command is processed (write side updated), the read side may briefly show stale data while projections catch up. This gap is typically milliseconds to seconds. Strategies to handle it: (1) "Read your own writes" — after a command, redirect the user to a loading state while the read model catches up, or return the minimum data from the write side. (2) Optimistic UI — update the client-side UI immediately assuming success, reconcile when the read model catches up. (3) Accept it — for many use cases (e.g., analytics dashboards), brief staleness is perfectly acceptable. (4) Command-generated IDs — generate the ID before issuing the command; the client can poll the read model for that ID.

---

**Q7: How do you handle event schema evolution when events are immutable?**

**A:** Three main strategies: (1) Weak schema — design events to be forwards-compatible from the start by always adding optional fields and never removing or changing existing ones. (2) Upcasting — write transformation functions that convert old event formats to new ones at read time. When reading a v1 event, an upcaster transforms it to v2 before your business logic sees it. The stored events are never modified. (3) Event versioning — suffix event types with version numbers (`OrderPlaced_v2`), deploy new handlers for new versions, keep old handlers for old events. Always include a version field in events from day one. The hardest case is changing the *meaning* of a field — try never to do this; instead add a new field.

---

**Q8: When should you NOT use event sourcing?**

**A:** Most applications should not use event sourcing. Avoid it when: (1) You have no audit trail or compliance requirements — basic CRUD with an audit log table is simpler. (2) Your team is small or unfamiliar with DDD/event-driven patterns — the learning curve slows delivery significantly. (3) Your domain is simple with few state transitions — the overhead is not justified. (4) You need simple reporting — SQL joins and views are far simpler than projections. (5) Your event schema changes frequently — schema evolution in event sourcing is genuinely painful. (6) You are building a startup MVP — optimise for speed of delivery, not scalability. (7) Your queries are mostly simple reads — CQRS without event sourcing may be sufficient.

---

**Q9: What is a snapshot in event sourcing and when would you use one?**

**A:** A snapshot is a checkpoint that captures the full state of an aggregate at a specific event sequence number. Instead of replaying all events from the beginning to get current state, you load the most recent snapshot (which gives you state up to event N) and then only replay events N+1 to current. You use snapshots when an aggregate has a very long event history (thousands of events) making full replay too slow for acceptable performance. Snapshots are a pure performance optimisation — they do not change the event sourcing model. Events remain the source of truth; snapshots can always be deleted and rebuilt. Common strategies: snapshot every 100 events, or on aggregate load if the event count exceeds a threshold.

---

**Q10: How do event sourcing and CQRS work together in a production system?**

**A:** They are separate patterns that complement each other. Event sourcing provides the append-only event log (write side) and naturally produces events that need to be consumed. CQRS provides the structure for consuming those events to build optimised read models. In a full ES+CQRS system: (1) A command is received and validated by a command handler. (2) The relevant aggregate is loaded by replaying its events from the event store. (3) The aggregate applies business rules and emits new events. (4) New events are appended to the event store. (5) Projection workers (the CQRS read side) subscribe to events and update read models in read-optimised databases (PostgreSQL, Elasticsearch, Redis). (6) Queries hit the read-optimised databases directly, never the event store. The event store is the single source of truth; read models are disposable derivatives that can be rebuilt by replaying events at any time.

---

*End of Document — Event Sourcing & CQRS Complete Guide*

*Key References:*
- *Greg Young: "CQRS, Task Based UIs, Event Sourcing agh!" (2010)*
- *Martin Fowler: "Event Sourcing" pattern at martinfowler.com*
- *EventStoreDB Documentation: eventstore.com*
- *Vernon, Vaughn: "Implementing Domain-Driven Design" (2013)*
- *Evans, Eric: "Domain-Driven Design" (2003)*
