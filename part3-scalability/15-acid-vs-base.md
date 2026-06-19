# 15. ACID vs BASE: The Two Philosophies of Data Consistency

## The Fundamental Tension

Every database system makes a choice: how much consistency guarantee do you give, and what do you sacrifice to provide it?

**ACID** says: "Data integrity above all else. Transactions are rock-solid. Pay the price in performance and availability."

**BASE** says: "Availability and speed above all. Data will be consistent *eventually*. Accept temporary inconsistency."

Neither is universally better. The right choice depends on what your application does with its data.

---

## ACID: The Bank Transfer Example

The classic example that explains all four ACID properties: transferring $100 from Alice's account to Bob's account.

```
BANK TRANSFER: THE ACID TEST

Initial state:
  Alice: $500
  Bob:   $300

Transfer $100 from Alice to Bob:
  Step 1: Debit Alice:  $500 - $100 = $400
  Step 2: Credit Bob:   $300 + $100 = $400

Expected final state:
  Alice: $400
  Bob:   $400
  Total money: $800 (same as before)

What can go wrong without ACID?
  - System crashes between Step 1 and Step 2:
    Alice has $400, Bob still has $300. $100 vanished!
  - Step 2 fails due to a bug:
    Alice has $400, Bob still has $300. $100 gone!
  - Two transfers run simultaneously:
    Both read Alice=$500, both debit: Alice ends up $400 but $200 was transferred!
  
ACID prevents ALL of these.
```

---

## A: Atomicity

**"All or nothing."**

A transaction either completes entirely or has no effect at all. There is no partial completion. If Step 2 fails, Step 1 is automatically rolled back.

```
ATOMICITY IN ACTION

BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 100 WHERE id = 'alice';  -- Step 1
  UPDATE accounts SET balance = balance + 100 WHERE id = 'bob';    -- Step 2
COMMIT;

If Step 2 fails (network error, constraint violation, crash):
  Database automatically ROLLBACKS Step 1
  Alice's $100 is restored
  It's as if the transaction never happened

WITHOUT ATOMICITY:
  Step 1 succeeds, Step 2 fails, Step 1 NOT rolled back
  -> Alice loses $100, Bob gains nothing
  -> Money disappears from the system
```

**Implementation**: Databases use a transaction log (WAL). Every change is first written to the log. If the transaction commits, the log records "COMMITTED." If the database crashes, on restart it checks the log — uncommitted transactions are rolled back.

---

## C: Consistency

**"The database moves from one valid state to another valid state."**

Note: This is ACID consistency, NOT CAP consistency (different concepts, same word).

Consistency means the database enforces all defined rules — constraints, triggers, cascades — before and after a transaction. If a rule would be violated, the transaction fails.

```
CONSISTENCY RULES (CONSTRAINTS)

Example constraints:
  - Account balance cannot be negative (CHECK balance >= 0)
  - Foreign key: every order must reference a valid customer
  - Unique: no two users can have the same email

CONSISTENCY IN ACTION:

BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 1000 WHERE id = 'alice';
  -- Alice only has $500. After this: $500 - $1000 = -$500
  -- Violates CHECK constraint: balance >= 0!
ROLLBACK;  -- Transaction fails, Alice still has $500

State before: valid ($500)
State after attempt: invalid ($-500) -> REJECTED
State after rollback: valid ($500)

CONSISTENCY ensures no invalid state persists.
```

---

## I: Isolation

**"Concurrent transactions don't interfere with each other."**

This is the most complex ACID property. Isolation means multiple transactions running simultaneously appear to each other as if they ran serially (one after another). The database ensures each transaction sees a consistent view of the data.

### Isolation Levels: A Spectrum

SQL standard defines 4 isolation levels, each preventing different anomalies:

```
ISOLATION LEVELS (weakest to strongest)

READ UNCOMMITTED
     |
READ COMMITTED
     |
REPEATABLE READ
     |
SERIALIZABLE
```

#### Isolation Level 1: READ UNCOMMITTED

Transactions can read data that other transactions have written but not yet committed.

```
READ UNCOMMITTED (Dirty Read)

Transaction A:                    Transaction B:
BEGIN;
  UPDATE balance = 0              
  WHERE id='alice';               BEGIN;
                                    SELECT balance 
                                    FROM accounts
                                    WHERE id='alice';
                                    -- Returns 0! (A's uncommitted change)
                                  COMMIT;
ROLLBACK; -- A's change reverted

Result: B read $0, but Alice actually still has her original balance.
        B made a decision based on data that never actually committed.
        This is a DIRTY READ.
```

| Anomaly | Prevented? |
|---------|------------|
| Dirty Read | NO |
| Non-repeatable Read | NO |
| Phantom Read | NO |

Use case: Almost never. Only for very specific reporting where approximate data is acceptable and maximum speed is needed.

---

#### Isolation Level 2: READ COMMITTED

You can only read data that has been committed. No dirty reads.

```
READ COMMITTED

Transaction A:                    Transaction B:
BEGIN;
  UPDATE balance = 0
  WHERE id='alice';
                                  BEGIN;
                                    SELECT balance FROM accounts
                                    WHERE id='alice';
                                    -- Returns original value (A not committed yet)
                                  COMMIT;
COMMIT; -- A commits
                                  -- If B reads again NOW, it would see 0
                                  -- (non-repeatable read is possible!)
```

**Dirty reads**: Prevented. You only see committed data.
**Non-repeatable reads**: NOT prevented. If you read the same row twice in the same transaction, you might get different values if another transaction committed between your reads.

```
NON-REPEATABLE READ EXAMPLE

Transaction B:
BEGIN;
  SELECT balance WHERE id='alice';  -- Returns $500
  
  [Meanwhile, Transaction A commits: Alice's balance -> $0]
  
  SELECT balance WHERE id='alice';  -- Returns $0 (DIFFERENT!)
COMMIT;

Within one transaction, the same query returned different results.
This is a non-repeatable read.
```

| Anomaly | Prevented? |
|---------|------------|
| Dirty Read | YES |
| Non-repeatable Read | NO |
| Phantom Read | NO |

Use case: Default in PostgreSQL and Oracle. Good for most OLTP workloads.

---

#### Isolation Level 3: REPEATABLE READ

Within a transaction, if you read a row, you'll always see the same value — even if another transaction modifies and commits that row.

```
REPEATABLE READ

Transaction B:
BEGIN;
  SELECT balance WHERE id='alice';  -- Returns $500
  
  [Transaction A commits: Alice's balance -> $0]
  
  SELECT balance WHERE id='alice';  -- Still returns $500 (snapshot from start)
COMMIT;

B sees a consistent snapshot from when it started.
This prevents non-repeatable reads.
```

**Phantom reads** are still possible:

```
PHANTOM READ EXAMPLE

Transaction B:
BEGIN;
  SELECT COUNT(*) FROM orders WHERE user_id=1;  -- Returns 5
  
  [Transaction A commits: inserts new order for user_id=1]
  
  SELECT COUNT(*) FROM orders WHERE user_id=1;  -- Returns 6 (PHANTOM!)
COMMIT;

New rows that weren't there before "appeared" — phantom rows.
The issue is the WHERE clause, not a specific row.
```

| Anomaly | Prevented? |
|---------|------------|
| Dirty Read | YES |
| Non-repeatable Read | YES |
| Phantom Read | NO (usually; MySQL InnoDB's REPEATABLE READ does prevent it via gap locks) |

Use case: Default in MySQL InnoDB. Good for reports and summaries that run inside transactions.

---

#### Isolation Level 4: SERIALIZABLE

The strongest isolation. Transactions appear to execute serially. All anomalies prevented.

```
SERIALIZABLE ISOLATION

If Transaction A and Transaction B would conflict
(read+write or write+write on the same data):
One of them will be forced to WAIT or will be ABORTED and retried.

No dirty reads, no non-repeatable reads, no phantom reads.

COST: Significant performance overhead.
      Locks or MVCC snapshots must cover all data accessed.
      More conflicts detected -> more retries -> lower throughput.
```

| Anomaly | Prevented? |
|---------|------------|
| Dirty Read | YES |
| Non-repeatable Read | YES |
| Phantom Read | YES |

Use case: Financial reconciliation, anything where correctness is more important than performance. PostgreSQL's implementation uses "Serializable Snapshot Isolation" (SSI) which is much faster than traditional lock-based serializable.

---

### Isolation Level Summary

| Level | Dirty Read | Non-repeatable Read | Phantom Read | Performance |
|-------|-----------|---------------------|--------------|-------------|
| READ UNCOMMITTED | Possible | Possible | Possible | Fastest |
| READ COMMITTED | Prevented | Possible | Possible | Fast |
| REPEATABLE READ | Prevented | Prevented | Possible* | Medium |
| SERIALIZABLE | Prevented | Prevented | Prevented | Slowest |

*MySQL InnoDB's REPEATABLE READ also prevents phantoms via gap locks.

---

## D: Durability

**"Committed data survives crashes."**

Once a transaction is committed, the data is permanently saved even if the server crashes immediately after. The database guarantees this via persistent storage and write-ahead logs.

```
DURABILITY IN ACTION

1. Transaction commits:
   Database writes changes to WAL (write-ahead log) on disk
   Returns "COMMIT SUCCESSFUL" to client

2. Server crashes 1 millisecond later

3. Server restarts:
   Database reads WAL
   Sees committed transaction
   Applies changes if not already in data files
   
The committed data is NOT lost.

WITHOUT DURABILITY (writing to memory only):
  Commit in RAM
  Crash
  RAM cleared
  Data gone!
  
PostgreSQL's fsync=off disables durability for speed. 
NEVER do this in production!
```

---

## BASE: The Alternative Philosophy

BASE is not an acronym chosen for elegance — it's chosen to contrast with ACID. Where ACID is about rigid correctness, BASE accepts imperfection in exchange for scale.

### B: Basically Available

The system always appears to be working. It might return stale data, approximate data, or partial data — but it doesn't return errors. The system is designed to respond.

```
BASICALLY AVAILABLE EXAMPLE

Amazon.com "Add to Cart":
  Cart service is Basically Available.
  
  If the cart database has a partition:
    Instead of error: "Cart service is down"
    The cart stores your item locally on the server/cookie
    When the database recovers, it syncs
    
  You always get a response. Items appear in your cart.
  But maybe inventory isn't checked in real-time.
```

### S: Soft State

The system's state may change over time, even without new input, as it converges toward consistency.

```
SOFT STATE EXAMPLE

After a network partition heals:
  Node A had: user_preference = "dark_mode"
  Node B had: user_preference = "light_mode"
  
  Without any new user action, the system reconciles:
  -> Both nodes converge to one value based on timestamp/merge
  
The state changed without the user doing anything.
This is "soft" state — it's fluid, converging, not locked.
```

### E: Eventually Consistent

If no new updates are made, all replicas will eventually converge to the same value. No time bound is promised.

```
EVENTUAL CONSISTENCY TIMELINE

Time 0:   Alice posts a photo
          Write goes to data center A

Time 0ms: Alice sees her photo (reads from DC A)

Time 100ms: DC B receives the photo (replica lag)

Time 500ms: DC C receives the photo

Time 5000ms: CDN edge nodes worldwide have the photo

Time T: All nodes have the photo.
        "Eventually" consistent.

For 5 seconds, some nodes didn't have the photo.
That's acceptable for social media.
```

---

## When Eventual Consistency is Acceptable vs Not

```
CONSISTENCY REQUIREMENTS BY USE CASE

EVENTUAL CONSISTENCY IS FINE:
+------------------------------------------+
| Use Case           | Why it's fine        |
|--------------------|----------------------|
| Social media feeds | Stale post is ok     |
| Product catalog    | Slightly old price ok|
| User preferences   | Old theme setting ok |
| Activity tracking  | Approximate is fine  |
| Recommendation     | Stale recs ok        |
| View counts        | Approximate ok       |
| Search indexes     | Slight lag ok        |
+------------------------------------------+

EVENTUAL CONSISTENCY IS NOT ACCEPTABLE:
+------------------------------------------+
| Use Case           | Why it's dangerous   |
|--------------------|----------------------|
| Bank balances      | Overdrafts/loss      |
| Inventory (last 1) | Overselling          |
| Seat booking       | Double booking       |
| User authentication| Security bypass      |
| Medical records    | Wrong treatment      |
| Payment processing | Double charges       |
| Legal documents    | Tampering evidence   |
+------------------------------------------+
```

---

## Optimistic vs Pessimistic Locking

### Pessimistic Locking

"Something will go wrong, so I'll lock the resource before I use it."

```
PESSIMISTIC LOCKING

BEGIN TRANSACTION;
  SELECT balance FROM accounts WHERE id='alice' FOR UPDATE;
  -- This LOCKS the row. No other transaction can read it 
  -- (in some DBs) or write it until we commit.
  
  [Do business logic]
  
  UPDATE accounts SET balance = 400 WHERE id='alice';
COMMIT;  -- Lock released

Pros: Guaranteed no conflicts
Cons: Locks block other transactions. Low concurrency.
      Deadlock risk: T1 locks A then B; T2 locks B then A -> deadlock
```

### Optimistic Locking

"Conflicts are rare. I'll do the work and check for conflicts at commit time."

```
OPTIMISTIC LOCKING

1. Read the record with its version number:
   SELECT id, balance, version FROM accounts WHERE id='alice';
   -- Returns: id=alice, balance=500, version=7

2. Do business logic (no lock held)

3. Update with version check:
   UPDATE accounts 
   SET balance = 400, version = 8
   WHERE id = 'alice' AND version = 7;
   -- Only updates if version is still 7
   -- If another transaction changed it, version != 7, 0 rows updated
   
4. Check rows affected:
   If 0 rows updated -> conflict detected -> retry the transaction
   If 1 row updated -> success, commit

Pros: No locks held during processing. High concurrency.
Cons: Must detect and retry on conflict. Bad for high-contention rows.
```

```
OPTIMISTIC vs PESSIMISTIC COMPARISON

Situation            | Use Pessimistic | Use Optimistic
---------------------|-----------------|----------------
High contention      | YES             | No (many retries)
Low contention       | No (unnecessary | YES (fast path)
                     |   lock overhead)|
Long transactions    | No (holds locks | YES
                     |   too long)     |
Read-heavy workload  | No              | YES
Write-heavy, same row| YES             | No (retry storm)
```

---

## Two-Phase Commit (2PC): Distributed ACID

How do you get ACID across multiple databases or services? Two-Phase Commit.

```
TWO-PHASE COMMIT (2PC)

Participants: Order Service (DB1) + Payment Service (DB2)
Coordinator: Order Orchestrator

PHASE 1: PREPARE
Coordinator -> DB1: "Can you commit this order write?"
Coordinator -> DB2: "Can you commit this payment charge?"

DB1: "YES, I'm prepared (logged to disk)"
DB2: "YES, I'm prepared (logged to disk)"

PHASE 2: COMMIT
Coordinator -> DB1: "COMMIT"
Coordinator -> DB2: "COMMIT"

DB1 commits.
DB2 commits.
Coordinator: "Transaction complete!"

IF EITHER SAYS NO IN PHASE 1:
Coordinator -> DB1: "ROLLBACK"
Coordinator -> DB2: "ROLLBACK"
Both rollback. Transaction aborted.
```

### Why 2PC is Slow and Dangerous

```
2PC PROBLEMS

Problem 1: COORDINATOR FAILURE
  After phase 1 (both participants prepared):
  Coordinator crashes.
  
  Participants are now in a "blocking" state:
  They've reserved resources and are waiting.
  They can't commit or rollback without coordinator.
  This can block for a very long time!
  
Problem 2: LATENCY
  2 network round trips minimum.
  In microservices across data centers:
  2 x (US-EU latency) = 2 x 100ms = 200ms overhead per transaction!
  
Problem 3: LOCK HOLDING
  Resources are locked from Phase 1 to Phase 2 completion.
  During coordinator failure: locks held indefinitely -> deadlocks.

Problem 4: COORDINATOR BOTTLENECK
  Every distributed transaction goes through coordinator.
  Single point of failure and performance bottleneck.
```

---

## Saga Pattern: ACID Without 2PC

Instead of a distributed transaction, break the operation into local transactions with **compensating transactions** for rollback.

```
SAGA PATTERN

Order + Payment + Inventory: a saga

Step 1: Create Order (local transaction in Order DB)
         -> Succeeds -> emit "OrderCreated" event

Step 2: Charge Payment (local transaction in Payment DB)
         -> Succeeds -> emit "PaymentCharged" event
         -> FAILS -> emit "PaymentFailed" event
                  -> Execute compensating transaction: Cancel Order

Step 3: Reserve Inventory (local transaction in Inventory DB)
         -> Succeeds -> emit "InventoryReserved" event
         -> FAILS -> emit "InventoryFailed" event
                  -> Execute compensating transactions:
                     Refund Payment + Cancel Order

RESULT: No distributed lock. Each step is independent.
        Failures trigger reverse steps.
        Eventually consistent.
```

### Choreography vs Orchestration Sagas

**Choreography**: Each service listens for events and reacts. Decentralized. Good for simple flows.

**Orchestration**: A central coordinator tells each service what to do. Easier to monitor and debug. Better for complex flows.

```
CHOREOGRAPHY (event-driven):

OrderService --"OrderCreated"--> PaymentService
PaymentService --"PaymentDone"--> InventoryService
InventoryService --"Reserved"--> ShippingService

ORCHESTRATION (coordinator-driven):

OrderOrchestrator
  -> calls PaymentService.charge()
  -> calls InventoryService.reserve()
  -> calls ShippingService.schedule()
  -> On any failure, calls compensating operations
```

---

## How Amazon Uses BASE with Compensating Transactions

Amazon's shopping cart is a famous example of BASE thinking:

```
AMAZON CART: EVENTUAL CONSISTENCY IN PRACTICE

Amazon's shopping cart uses Dynamo (Leaderless, AP, BASE).

Add to cart:
  Write to any available Dynamo node (W=1 typically)
  "Added!" shown immediately
  Replication happens asynchronously

What if two clients add items simultaneously (rare conflict)?
  Both writes "win"
  On next read, Dynamo returns BOTH versions
  Application code MERGES them: the cart contains ALL added items
  (A union, not a replacement)

Why is this fine?
  The consequence of "wrong" behavior:
  -> You see an item you didn't add (minor inconvenience)
  -> You DON'T see an item you added (potentially bad, but rare)
  
  Amazon chose: "Always show items" (AP) over "block on conflict" (CP)
  Occasionally users might see a duplicate item or need to re-add.
  That's far less bad than the cart service being unavailable.

Compare to the payment system:
  Payment uses ACID-compliant database
  A failed payment transaction rolls back completely
  Double-charging would be catastrophic, unavailability is acceptable
```

---

## Decision Framework: ACID vs BASE

```
CHOOSE ACID WHEN:
+--------------------------------------------------+
| Money is involved (banking, payments, trading)   |
| Data integrity is non-negotiable                 |
| Compliance requirements (SOX, PCI-DSS, HIPAA)   |
| Correctness > performance                        |
| Concurrent modifications to same data are common |
| Business logic requires strict ordering          |
+--------------------------------------------------+

CHOOSE BASE WHEN:
+--------------------------------------------------+
| High write throughput needed (millions/sec)      |
| Data is replicated globally (high availability)  |
| Stale reads are tolerable                        |
| You can handle conflicts in application code     |
| 99.99% uptime is more important than 100%        |
|   data freshness                                 |
| Data is write-once or append-only                |
+--------------------------------------------------+

HYBRID APPROACH (most large systems):
+--------------------------------------------------+
| Use ACID for: payments, auth, critical records   |
| Use BASE for: feeds, analytics, preferences, CDN |
| Keep ACID and BASE systems separate              |
| Use event sourcing to sync between them          |
+--------------------------------------------------+
```

---

## ACID vs BASE Quick Comparison

| Property | ACID | BASE |
|----------|------|------|
| Consistency | Strong (immediate) | Weak (eventual) |
| Availability | Lower (trades for consistency) | Higher |
| Performance | Lower throughput | Higher throughput |
| Scaling | Harder (single leader) | Easier (multi-node) |
| Complexity | Simpler (DB handles it) | Higher (app handles conflicts) |
| Examples | PostgreSQL, MySQL, Oracle | Cassandra, DynamoDB, CouchDB |
| Best for | Financial, healthcare, legal | Social, analytics, caching |

---

## 🤖 AGENT DISCUSSION

**Junior**: If ACID is so important for data integrity, why would anyone choose BASE?

**Senior**: Scale and availability. Twitter handles 500,000 tweets per minute. If every tweet required ACID guarantees across a globally distributed system, the coordination overhead would be enormous. With BASE (Cassandra), a tweet is written to the local data center immediately, replication happens async, and users see it within seconds globally. Missing ACID here is fine — tweets don't need bank-level consistency. Also, maintaining ACID across distributed systems requires coordination (2PC, Paxos) that introduces latency and availability risks. For social media where "availability" matters more than "every user sees the same tweet count at the exact same millisecond," BASE wins.

**Junior**: What's the difference between atomicity and durability? Both seem to be about "the write succeeds or doesn't."

**Senior**: Different failure scenarios. Atomicity is about logical completeness within a transaction — all steps succeed or none do. If step 2 of a 3-step transaction fails, steps 1 and 3 are rolled back. This happens even without any crash. Durability is about persisting data across system failures — once committed, data survives a crash. Atomicity protects you from partial execution. Durability protects you from hardware failure after successful execution. A database can have atomicity without durability (in-memory database that rolls back incomplete transactions but loses data on crash) and vice versa.

**Junior**: Why is READ COMMITTED the default in PostgreSQL but REPEATABLE READ in MySQL?

**Senior**: Historical design philosophy and typical use cases. PostgreSQL was designed for analytical and complex queries where READ COMMITTED plus MVCC (Multi-Version Concurrency Control) provides a good balance — high concurrency without too many anomalies. PostgreSQL's MVCC is very mature. MySQL's InnoDB was originally designed for transactional OLTP workloads where repeatable reads matter more for things like payment processing — common in early MySQL use cases like e-commerce. Also, MySQL's REPEATABLE READ with gap locks prevents phantom reads too, so it's stronger than standard REPEATABLE READ. Neither choice is wrong — they reflect different trade-off philosophies.

**Junior**: What's a deadlock and how does it happen with pessimistic locking?

**Senior**: Classic example: Transaction A locks resource X, then waits for resource Y. Transaction B locks resource Y, then waits for resource X. Both are waiting forever — deadlock. Databases detect this by tracking the "wait-for graph" — if there's a cycle (A waits for B, B waits for A), deadlock is detected. One transaction is killed (the "victim") and retried. Prevention strategies: always acquire locks in a consistent order (always lock account with smaller ID first), use optimistic locking instead, or set lock timeouts. Deadlocks are a primary reason to prefer optimistic locking for most modern web applications.

**Junior**: How does MVCC (Multi-Version Concurrency Control) work?

**Senior**: Instead of locks, the database keeps multiple versions of each row. When you start a transaction, you get a snapshot of the database as it was at that moment. Other transactions can write new versions of rows simultaneously. You read your snapshot; they write new versions. No conflict, no waiting. At commit time, the database checks if your reads and writes are still valid. PostgreSQL stores multiple row versions in the heap, with visibility information (which transaction IDs can see which version). The garbage collector (autovacuum) cleans up old versions. Benefits: readers never block writers, writers never block readers. Cost: more storage, vacuum overhead.

**Junior**: What is "write skew" and which isolation level prevents it?

**Senior**: Write skew is a subtle anomaly where two transactions each read overlapping data, make decisions based on what they read, and write to non-overlapping data — but the combination violates an invariant. Classic example: a hospital requires at least 1 doctor on call. Two doctors, Alice and Bob, simultaneously check "is there another doctor on call?" Both see yes, both decide to go off call. Result: zero doctors on call. Neither modified the row the other read — so REPEATABLE READ and below won't catch it. Only SERIALIZABLE isolation prevents write skew. This is why truly concurrent OLTP systems for critical data should use SERIALIZABLE isolation.

**Junior**: The Saga pattern doesn't guarantee atomicity — what if a compensating transaction fails?

**Senior**: That's the fundamental limitation of sagas, and the honest answer is: you need to design compensating transactions to be idempotent and retriable. Keep retrying the compensating transaction until it succeeds. If it truly can't succeed (a rare edge case like a bug in the compensating logic), you have an inconsistency that requires manual intervention. In practice, you implement a "dead letter queue" — failed compensations go there and an operations team handles them. This is acceptable for many businesses: "we have a queue of N inconsistent orders per month that need manual fixing" is a known, manageable operational cost, versus the system complexity and performance cost of 2PC.

**Junior**: What is "idempotency" and why does it matter in distributed systems?

**Senior**: An operation is idempotent if performing it multiple times has the same effect as performing it once. `SET balance = 100` is idempotent — run it 10 times, balance is still 100. `ADD 100 TO balance` is NOT idempotent — run it 10 times, you get balance + 1000. In distributed systems (sagas, retries, at-least-once message delivery), operations are retried on failure. If they're not idempotent, retries cause bugs. Solution: use idempotency keys — each operation has a unique ID. If you've already processed that ID, ignore the duplicate. Stripe, PayPal, and all serious payment APIs support idempotency keys.

**Junior**: When would you use READ UNCOMMITTED in real life?

**Senior**: Almost never in application code. The only legitimate use: some batch reporting queries where approximate data is acceptable and you're on a database where READ UNCOMMITTED means no locks are taken on reads (in some databases). But even then, READ COMMITTED usually works fine. If you're seeing it in code that wasn't carefully designed, it's a code smell — someone probably added it to "fix" a deadlock or performance issue by reducing isolation, which usually just moves the problem elsewhere. In 20 years of working with databases, I've seen maybe 5 legitimate uses of READ UNCOMMITTED.

**Junior**: Can you use ACID transactions across microservices?

**Senior**: Not with 2PC at any kind of scale — the coordinator bottleneck and blocking issue make it impractical for more than a handful of services. The patterns for distributed consistency across microservices: (1) Saga (local transactions with compensating transactions — eventual consistency). (2) Outbox pattern (write to local DB and an "outbox" table in one ACID transaction, then process the outbox asynchronously to publish events). (3) Event sourcing (single event store is the source of truth, services derive state from events). All trade 2PC's strong consistency for better availability and performance.

**Junior**: What does "phantom read" actually look like in a real application?

**Senior**: Booking scenario: Your transaction reads "SELECT * FROM seats WHERE flight=123 AND status='available'" — 3 seats available. While you're processing, another transaction books one seat and commits. You read again — now 2 seats. The new state "appeared" (phantom). Real impact: in a ticketing system, you check seats available, display to user "3 seats left," user picks one, you check again to confirm before booking — now only 2 left (someone booked in between). This is usually fine — just don't show the sold seat. But in an accounting system, phantom rows in a report can mean your totals are wrong within a single transaction. That's when SERIALIZABLE isolation matters.

**Junior**: How does PostgreSQL's Serializable Snapshot Isolation (SSI) work?

**Senior**: Traditional serializable isolation used locks — a transaction reading data locked it to prevent others from modifying it. This caused terrible concurrency. SSI (introduced in PostgreSQL 9.1) uses snapshots like REPEATABLE READ, but adds tracking of which data each transaction has read. At commit time, PostgreSQL checks if allowing both transactions to commit would violate serializability — specifically, it looks for dangerous read-write anti-dependencies (the write skew pattern). If found, one transaction is aborted with a "serialization failure" error and must be retried. In practice, SSI has overhead similar to REPEATABLE READ for most workloads and much better than lock-based serializable.

**Junior**: Amazon uses eventual consistency for the shopping cart. What about the checkout?

**Senior**: Checkout switches to a different consistency model. When you actually pay, you're going through a payment service that uses ACID — a traditional database transaction ensures your credit card is charged exactly once, the order is created, and inventory is decremented atomically (or with sagas that compensate on failure). The cart being eventually consistent is fine during shopping — you're just browsing and adding items. The moment real money is involved, the system uses stronger guarantees. This is the hybrid approach: BASE for the casual shopping experience, ACID for the financial transaction. Many systems draw this line exactly at payment.

**Junior**: What's the difference between a transaction rollback and a compensating transaction?

**Senior**: A rollback is a database-level operation that undoes changes within a transaction as if they never happened. It works because the database's WAL has the "before image" of every changed row. Rollback is atomic and complete — no partial state. A compensating transaction is an application-level operation that creates a new transaction to undo the effects of a previous committed transaction. It's not truly undone — there's a record that something happened and then something else reversed it. "Debit $100 then credit $100" versus "never debited." Both result in the same balance, but compensating transactions leave an audit trail and can fail. Rollbacks can't be retried; compensating transactions can.

**Junior**: Is there a way to get the benefits of both ACID and BASE?

**Senior**: To a degree, yes. Some approaches: (1) NewSQL databases (CockroachDB, YugabyteDB) offer distributed ACID transactions with horizontal scaling — much better than traditional RDBMS at scale, though with trade-offs. (2) Google Spanner offers ACID with global distribution using TrueTime. (3) Amazon Aurora Distributed SQL runs ACID transactions with better read scalability than standard MySQL. (4) Hybrid architecture: ACID for writes and consistency-critical reads, caching layer (BASE-like) for read scaling. None of these are free — they're all harder to operate than a single-node SQL database. But they exist, and for the right use case, they're worth it.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

**Q1: What do the four ACID properties mean? Give a real example for each.**

**A**: Atomicity: a transaction is all-or-nothing. In a bank transfer, if debiting Alice succeeds but crediting Bob fails, Alice's debit is rolled back automatically. Consistency: the database moves from one valid state to another. After the transfer, total money in the system must be the same (enforced by constraints). Isolation: concurrent transactions don't interfere. If two people transfer from Alice simultaneously, they don't both read the same $500 balance and both debit $100, leaving Alice at $400 instead of $300. Durability: committed data persists after crashes. Once "transfer successful" is returned, a server crash doesn't lose the transfer.

---

**Q2: Explain the four SQL isolation levels and what anomalies each prevents.**

**A**: READ UNCOMMITTED: weakest — can read other transactions' uncommitted data (dirty reads). READ COMMITTED: prevents dirty reads — you only read committed data, but if you re-read the same row, it might have changed (non-repeatable read). REPEATABLE READ: prevents dirty reads and non-repeatable reads — a row you read won't change within your transaction, but new rows matching a query might appear (phantom reads). SERIALIZABLE: strongest — prevents all anomalies including phantom reads and write skew. Transactions appear to execute serially. Higher isolation = better data integrity but lower concurrency. Most systems default to READ COMMITTED or REPEATABLE READ.

---

**Q3: What is eventual consistency, and when is it acceptable?**

**A**: Eventual consistency means if no new updates occur, all replicas will eventually converge to the same value. There's no time bound — it could be milliseconds or minutes. Acceptable when: the consequence of stale data is minor (social feeds, recommendations, view counts, user preferences). Not acceptable when: stale data causes financial loss (bank balances), overselling (inventory), safety issues (medical records), or duplicate actions (payment processing). Most large-scale systems use eventual consistency for non-critical data and ACID for financial and integrity-critical data.

---

**Q4: What is the difference between optimistic and pessimistic locking?**

**A**: Pessimistic locking assumes conflicts will happen — lock the resource before using it. `SELECT ... FOR UPDATE` locks the row; no other transaction can write it until yours commits. Safe but reduces concurrency and risks deadlocks. Optimistic locking assumes conflicts are rare — proceed without locks and check for conflicts at commit time using a version number. If the version changed since you read it, abort and retry. Better concurrency but requires retry logic. Use pessimistic for high-contention scenarios (popular inventory items). Use optimistic for low-contention scenarios (most user profile updates).

---

**Q5: What is Two-Phase Commit (2PC), and what are its limitations?**

**A**: 2PC is a protocol for achieving distributed ACID transactions across multiple databases. Phase 1 (Prepare): coordinator asks all participants if they can commit. Each participant durably logs the transaction and says "yes" or "no." Phase 2 (Commit/Abort): if all said yes, coordinator sends commit; if any said no, coordinator sends abort. Limitations: coordinator is a single point of failure — if it crashes after phase 1, participants are blocked indefinitely waiting for phase 2. Adds significant latency (2 network round trips minimum). Holds locks during coordination. Doesn't scale well. For these reasons, modern distributed systems prefer eventual consistency with Sagas over 2PC.

---

**Q6: What is the Saga pattern and how does it achieve distributed consistency?**

**A**: Sagas break a distributed transaction into a sequence of local transactions, each publishing an event that triggers the next step. If any step fails, compensating transactions undo the previous steps. Example: Order (create order) → Payment (charge card) → Inventory (reserve stock). If inventory fails, compensating transactions refund the payment and cancel the order. Two implementations: Choreography (services react to events autonomously — decentralized) and Orchestration (a coordinator directs each step — easier to trace and debug). Trade-off: no atomicity guarantee — the system reaches eventual consistency, and compensating transactions must be idempotent and retriable.

---

**Q7: When should you choose a BASE database over an ACID database?**

**A**: Choose BASE (NoSQL: Cassandra, DynamoDB) when: you need massive write throughput (millions of writes/sec), global distribution with low latency, the data tolerates eventual consistency (social feeds, analytics, user activity), you need to scale writes horizontally across many nodes. Choose ACID (PostgreSQL, MySQL) when: data correctness is non-negotiable (finance, healthcare, legal), transactions span multiple tables or entities, business logic relies on strict ordering, compliance requirements mandate audit trails and transactional integrity. Most production systems at scale use both: ACID for critical transactional data, BASE for high-volume, tolerance-allowing data.

---

**Q8: What is a dirty read, and in what circumstances could it be dangerous?**

**A**: A dirty read occurs at READ UNCOMMITTED isolation — you read data that another transaction has modified but not yet committed. If that transaction rolls back, you've read data that never officially existed. Dangerous in: financial reporting (you see a large transfer that later rolls back, your report is wrong), decision-making (you see inventory reduced to 0, stop selling, transaction rolls back, you've lost sales), inventory management (you see stock decremented, think you're out, item is still available). In practice, always use at least READ COMMITTED for application code.

---

**Q9: How does Amazon handle the shopping cart with eventual consistency?**

**A**: Amazon's shopping cart uses a Dynamo-style leaderless AP database. Writes are accepted by any available node immediately. Cart data replicates asynchronously. When conflicts occur (two app servers both write to the cart simultaneously), Dynamo stores both versions. On read, the application receives all conflicting versions and merges them — in the cart's case, by taking the union (all items from all versions). This means you might briefly see an item removed reappear or an item appear that you didn't add (rare), but you'll never lose an item you added. This design choice accepts minor inconsistency for maximum availability and low latency — the cart must always work.

---

**Q10: What is write skew and why does it require SERIALIZABLE isolation?**

**A**: Write skew is a concurrency anomaly where two transactions each read overlapping data, make decisions based on that read, and write to different (non-overlapping) records — but the combination violates a constraint. Example: two doctors check if the other is on call (both see "yes"), both decide to go off call, both write to their own record. Now no doctor is on call. Neither transaction modified the row the other read, so REPEATABLE READ won't detect the conflict. SERIALIZABLE isolation (or application-level serialization using advisory locks) is required. Real-world occurrences: scheduling systems, "at least one of X must always be true" constraints, financial limit checks with multiple accounts.
