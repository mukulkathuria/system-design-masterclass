# Chapter 44: Processes, Threads, and Concurrency

> "Concurrency is about dealing with lots of things at once. Parallelism is about doing lots of things at once."
> — Rob Pike, co-creator of Go

---

## Why This Chapter Matters

Every web server you build, every database you query, every microservice you deploy — all of them live inside processes and threads. Understanding how the operating system manages execution is not academic trivia. It is the foundation for answering:

- Why does my Node.js server handle 10,000 connections but a naive Java server falls over at 1,000?
- Why does adding more threads sometimes make things *slower*?
- Why do race conditions only appear in production under load?
- How does Go handle millions of goroutines on just 8 CPU cores?
- Why does my database query time out under heavy load even though there are available CPU cycles?

This chapter builds a complete mental model from first principles.

---

## 1. What Is a Process?

A **process** is a running instance of a program. When you double-click Chrome, the operating system creates a process. When your Java application starts, it becomes a process. Each process is a self-contained execution environment.

### The Restaurant Analogy

Think of a process like a **complete restaurant**:

- It has its own kitchen (CPU registers, program counter)
- Its own pantry stocked with food (heap memory, stack memory)
- Its own address — customers come to *this* building (virtual address space)
- Its own staff rulebook (open file descriptors, signal handlers)
- Its own electricity meter (resource limits)

Two restaurants on the same street do not share their kitchens. If Restaurant A runs out of olive oil, it cannot just grab some from Restaurant B's pantry. They are completely isolated.

This isolation is both a strength and a weakness:

```
PROCESS A                          PROCESS B
+---------------------------+      +---------------------------+
| Virtual Address Space     |      | Virtual Address Space     |
|                           |      |                           |
|  Code (text segment)      |      |  Code (text segment)      |
|  Global data              |      |  Global data              |
|  Heap (malloc'd memory)   |      |  Heap (malloc'd memory)   |
|  Stack                    |      |  Stack                    |
|  Open file descriptors    |      |  Open file descriptors    |
|  Environment variables    |      |  Environment variables    |
+---------------------------+      +---------------------------+
         |                                    |
         |                                    |
         +------------ OS Kernel -------------+
                    (shared hardware)
```

To communicate, processes must use **Inter-Process Communication (IPC)**: pipes, sockets, shared memory segments, message queues. This is expensive. Creating a process is also expensive — the OS must allocate a new address space, copy the parent process's memory (on fork), and set up accounting structures.

---

## 2. What Is a Thread?

A **thread** is a unit of execution *within* a process. A process can have one thread (single-threaded) or many threads (multi-threaded). All threads within a process share the same memory space.

### Back to the Restaurant Analogy

Threads are **waiters** working inside the same restaurant:

- All waiters share the same kitchen, the same pantry, the same menu
- Each waiter has their own notepad (stack — local variables, return addresses)
- Each waiter has their own current task (program counter — where in the code they are)
- But if Waiter A puts salt in the soup pot, Waiter B will also find salty soup

```
PROCESS (One Restaurant)
+-----------------------------------------------+
| Shared Memory Space                           |
|  Code (all threads run the same program)      |
|  Heap (shared — any thread can read/write)    |
|  Global variables (shared)                   |
|  Open file descriptors (shared)              |
|                                               |
|  +----------+  +----------+  +----------+    |
|  | Thread 1 |  | Thread 2 |  | Thread 3 |    |
|  |----------|  |----------|  |----------|    |
|  | Stack    |  | Stack    |  | Stack    |    |
|  | Regs     |  | Regs     |  | Regs     |    |
|  | PC       |  | PC       |  | PC       |    |
|  +----------+  +----------+  +----------+    |
+-----------------------------------------------+
```

### Thread vs Process: Side-by-Side

| Aspect | Process | Thread |
|---|---|---|
| Memory | Separate address space | Shared address space |
| Creation cost | High (fork, copy address space) | Low (just a new stack + registers) |
| Communication | IPC (expensive) | Direct memory access (fast but dangerous) |
| Crash isolation | Process crash does not affect others | Thread crash can kill entire process |
| Context switch cost | High | Lower (no address space switch) |
| Typical overhead | ~2–8 MB minimum | ~8 KB minimum |

---

## 3. Context Switching — The Hidden Tax

Your computer has 8 CPU cores. If you have 200 threads, the OS must time-share. It gives each thread a small slice of time (typically 1–10ms), then switches to another thread. This is a **context switch**.

### What Actually Happens During a Context Switch

When the OS switches from Thread A to Thread B:

1. **Save Thread A's state**: All CPU registers (program counter, stack pointer, general-purpose registers, floating-point registers) are saved to Thread A's **process control block (PCB)** in kernel memory.

2. **Choose Thread B** (scheduler runs): The OS scheduler picks the next thread based on priority, time-slice fairness, etc.

3. **Restore Thread B's state**: Load all of Thread B's saved registers from its PCB.

4. **Flush TLB (for process switches)**: If switching between *processes*, the Translation Lookaside Buffer (a cache for virtual-to-physical memory address mappings) must be flushed. This is why process switches are more expensive than thread switches.

5. **Resume Thread B**: Continue executing from where Thread B left off.

```
CPU Timeline (Single Core)

Time ------>

Thread A: [==execute==][switch][           ][switch][==execute==]
Thread B:             [switch][==execute==][switch][           ]
                         ^
                         |
                    Context Switch:
                    - Save A's registers
                    - Scheduler picks B  
                    - Load B's registers
                    (costs ~1-10 microseconds)
```

### Why Context Switching Is Expensive

**Direct cost**: Saving and restoring registers takes CPU cycles. A context switch costs roughly 1–10 microseconds.

**Indirect cost (cache thrashing)**: This is the bigger problem. When Thread A was running, the CPU's L1/L2 cache was filled with Thread A's data — the memory it was actively accessing. When Thread B takes over, it needs *different* data. The cache is now useless to Thread B. Thread B has to fetch everything from RAM (100+ nanoseconds per fetch vs 1 nanosecond from L1 cache). This is called a **cache miss storm** and it can cost 100x more than the direct switch cost.

The practical implication: having 10,000 threads on an 8-core machine does not give you 10,000x concurrency. You get 10,000x context switching overhead and 10,000x cache thrashing. Performance collapses.

---

## 4. Concurrency vs. Parallelism

These two words are used interchangeably in casual conversation but they mean different things.

### Concurrency: Dealing With Many Things at Once

Concurrency is about **structure**. A system is concurrent if it can make progress on multiple tasks, even on a single CPU core, by interleaving their execution.

Real-world analogy: A **chef** working alone in a kitchen can be concurrent. They start the pasta water boiling, while it heats they chop vegetables, while vegetables roast they make the sauce. They are "dealing with" multiple dishes at once, but at any single instant, they are doing only one action.

### Parallelism: Doing Many Things at the Same Time

Parallelism is about **execution**. A system is parallel if multiple tasks are *literally* executing simultaneously, requiring multiple CPU cores.

Real-world analogy: **Three chefs** in a kitchen, each working on a different dish simultaneously. That is parallelism.

```
CONCURRENCY (1 CPU core, multiple tasks interleaved)

Core 0: [Task A][Task B][Task A][Task C][Task B][Task A]

All tasks make progress, but never simultaneously.


PARALLELISM (4 CPU cores, tasks run simultaneously)

Core 0: [Task A][Task A][Task A][Task A]
Core 1: [Task B][Task B][Task B][Task B]
Core 2: [Task C][Task C][Task C][Task C]
Core 3: [Task D][Task D][Task D][Task D]

Tasks run at exactly the same time.


CONCURRENT AND PARALLEL (4 cores, many more tasks)

Core 0: [Task A][Task B][Task A][Task C]
Core 1: [Task D][Task E][Task D][Task F]
Core 2: [Task G][Task G][Task H][Task G]
Core 3: [Task I][Task J][Task I][Task J]
```

**The key insight**: You can have concurrency without parallelism (Node.js — single thread, concurrent I/O). You can have parallelism without concurrency (SIMD vector operations — multiple data processed in lockstep). Most real systems have both.

---

## 5. Thread Pools — Solving the "New Thread Per Request" Problem

### The Naive Approach (And Why It Fails)

Imagine a web server that spawns a new thread for every incoming HTTP request:

```
Request 1 arrives → spawn Thread 1
Request 2 arrives → spawn Thread 2
...
Request 10,000 arrives → spawn Thread 10,000

Memory used: 10,000 threads × 1MB stack each = 10 GB RAM
Context switches: constant, system spends more time switching than working
```

Thread creation is not free. On Linux, creating a thread takes ~10,000 CPU cycles (~3 microseconds on a 3GHz CPU). If you are getting 10,000 requests per second, you spend 30ms *just creating threads*, before doing any actual work. And threads waiting for I/O still occupy memory.

### Thread Pools: Pre-warm and Reuse

A **thread pool** creates a fixed number of threads at startup and keeps them alive. Incoming work is placed in a queue. Idle threads pick up work items from the queue.

```
THREAD POOL ARCHITECTURE

Incoming       Work Queue          Thread Pool
Requests       (bounded)           (fixed size)
   |           +-------+          +-----------+
   v           |       |  ------> | Worker T1 |
[Req 1] -----> | Job 1 |          +-----------+
[Req 2] -----> | Job 2 |  ------> | Worker T2 |
[Req 3] -----> | Job 3 |          +-----------+
[Req 4] -----> | Job 4 |  ------> | Worker T3 |
               | Job 5 |          +-----------+
               | ...   |  ------> | Worker T4 |
               +-------+          +-----------+
               (backpressure:              |
               reject if full)      Process job,
                                   return to pool,
                                   pick up next job
```

### Thread Pool Sizing

Getting thread pool size right matters enormously. The formula depends on what the threads do:

**CPU-bound tasks** (e.g., image encoding, cryptography, number crunching):
```
Thread count = Number of CPU cores
(or cores + 1 as a common heuristic)
```
Adding more threads than cores just adds context switching overhead. The CPU is the bottleneck.

**I/O-bound tasks** (e.g., database queries, HTTP calls, disk reads):
```
Thread count = CPU cores × (1 + Wait time / Compute time)

Example: 4 cores, each thread spends 90% time waiting for DB, 10% computing
= 4 × (1 + 0.9/0.1) = 4 × 11 = 44 threads
```
While one thread waits for a database response, another can use the CPU.

**Java's HikariCP** (the gold standard connection pool) uses a formula similar to this and defaults are tuned accordingly.

---

## 6. The Dangers of Shared State

Threads sharing memory is fast and convenient. It is also a minefield. The following problems are real, common, and sometimes catastrophic.

### 6.1 Race Conditions

A **race condition** occurs when the correctness of a program depends on the relative timing of two threads' execution, and that timing is not guaranteed.

**Example**: Two threads incrementing a counter.

```
// Shared counter: value = 0

Thread A reads counter  → gets 0
Thread B reads counter  → gets 0
Thread A adds 1         → calculates 1
Thread B adds 1         → calculates 1
Thread A writes 1       → counter is now 1
Thread B writes 1       → counter is now 1   ← WRONG! Should be 2

In 10,000 increments by 2 threads, you might end up with 7,843 instead of 10,000.
And it only happens under load. On your laptop it works fine. In production it fails.
```

The increment operation (x = x + 1) looks atomic in code but compiles to three CPU instructions: load, add, store. Another thread can interleave between any of these.

### 6.2 Deadlocks

A **deadlock** is when two or more threads are each waiting for a resource held by the other, and none can proceed. Everyone is stuck forever.

```
Thread A holds: Lock on Resource 1
Thread A wants: Lock on Resource 2 (held by Thread B)

Thread B holds: Lock on Resource 2
Thread B wants: Lock on Resource 1 (held by Thread A)

      Thread A
     /        \
    holds      wants
     |          |
Resource 1   Resource 2
     |          |
    wants      holds
     \        /
      Thread B

Neither can proceed. Deadlock.
```

**The CMAT conditions** — all four must be present for a deadlock to occur:

| Letter | Condition | Meaning |
|---|---|---|
| C | **Circular Wait** | Thread A waits for B, B waits for A (a cycle) |
| M | **Mutual Exclusion** | A resource can only be held by one thread at a time |
| A | **No Preemption** | The OS cannot forcibly take a resource from a thread |
| T | **Hold and Wait** | A thread holds a resource while waiting for another |

**Preventing deadlocks** requires breaking at least one condition:
- **Lock ordering**: Always acquire locks in the same global order (eliminates circular wait)
- **Lock timeouts**: If you cannot get a lock in N milliseconds, release what you hold and retry (allows preemption)
- **Try-lock**: Attempt to acquire, fail immediately if unavailable, then back off

### 6.3 Livelocks

A **livelock** is like a deadlock, but threads *are* executing — just not making progress. 

Real-world analogy: Two people in a hallway step to the right to let each other pass. Then they both step left. Then right again. They are both moving, but neither gets past.

```
Thread A tries to acquire Lock 1, fails (B has it), releases its locks
Thread B tries to acquire Lock 2, fails (A has it), releases its locks
Thread A tries again... same result
Thread B tries again... same result

Both threads are running (no deadlock) but doing no useful work.
```

### 6.4 Starvation

**Starvation** is when a thread is perpetually denied access to a resource it needs because other threads always get priority.

Example: A thread with low priority trying to acquire a lock that is always held by high-priority threads. The low-priority thread never gets the CPU. It starves.

---

## 7. Synchronization Primitives

To tame shared state, operating systems and languages provide synchronization tools.

### 7.1 Mutex (Mutual Exclusion Lock)

A mutex is a lock that only one thread can hold at a time. It's binary: locked or unlocked.

```
Thread A: mutex.lock()    → acquires lock
Thread B: mutex.lock()    → BLOCKS (waits) until Thread A releases
Thread A: // do work
Thread A: mutex.unlock()  → releases lock
Thread B:                 → wakes up, acquires lock
Thread B: // do work
Thread B: mutex.unlock()
```

**Analogy**: A bathroom with one key. You grab the key (lock), use the bathroom, return the key (unlock). The next person waits outside.

### 7.2 Semaphore

A semaphore is a counter (not binary like mutex). It allows up to N threads through simultaneously.

- `semaphore.acquire()` (or `wait()`, or `P()`): Decrements counter. If counter is 0, block.
- `semaphore.release()` (or `signal()`, or `V()`): Increments counter. Wakes a blocked thread.

**Analogy**: A parking garage with 50 spaces. A semaphore initialized to 50. Each car entering decrements it. Each car leaving increments it. When the counter hits 0, the barrier stays down.

Use semaphores to **limit concurrency**: only allow 10 threads to hit the database simultaneously, even if 100 are waiting.

### 7.3 Monitor (Synchronized Block in Java)

A **monitor** is a high-level construct that combines a mutex with a condition variable. Java's `synchronized` keyword creates a monitor.

```java
synchronized(this) {
    // Only one thread at a time in here
    while (queue.isEmpty()) {
        this.wait(); // Release lock and sleep until notified
    }
    return queue.poll();
}
```

The `wait()` atomically releases the lock and suspends the thread. `notifyAll()` wakes sleeping threads to re-check the condition.

### 7.4 Read-Write Lock (RWLock)

Many workloads have far more reads than writes. A standard mutex forces all readers to queue up, even though simultaneous reads are safe.

A **read-write lock** allows:
- **Multiple readers simultaneously** (safe — they don't modify data)
- **Only one writer at a time** (exclusive — prevents data corruption)
- **No readers while a writer holds the lock** (prevents reading partially updated data)

```
Thread A: rwlock.read_lock()   → granted
Thread B: rwlock.read_lock()   → granted (reads share the lock)
Thread C: rwlock.write_lock()  → BLOCKS (waits for readers to finish)
Thread D: rwlock.read_lock()   → may block too (writer waiting, fairness)

Thread A finishes, releases read lock
Thread B finishes, releases read lock

Thread C: → wakes up, acquires write lock
Thread C: // modifies data
Thread C: rwlock.write_unlock()

Thread D: → acquires read lock
```

| Lock Type | Multiple Readers | Multiple Writers | Mixed |
|---|---|---|---|
| Mutex | No | No | No |
| RWLock | Yes | No | No (writer excludes all) |

---

## 8. Async I/O and the Event Loop

### The I/O Problem

A typical web server request does something like:
1. Parse HTTP request (CPU — fast, microseconds)
2. Query database (I/O — slow, 1–50 milliseconds)
3. Format response (CPU — fast, microseconds)
4. Write response to socket (I/O — fast but still involves kernel)

Step 2 takes 99% of the time. With blocking I/O, the thread literally does nothing — it sleeps inside a kernel system call waiting for the database. This sleeping thread is still consuming its 1 MB of stack memory. Scale to 10,000 concurrent requests and you have 10,000 sleeping threads consuming 10 GB of RAM, doing nothing.

### Non-blocking I/O: Asking Instead of Waiting

With **non-blocking I/O**, instead of blocking until the database responds, you:
1. Register your interest: "Hey kernel, let me know when data arrives on this socket"
2. Go do other things
3. The kernel notifies you (via a file descriptor becoming readable) when the data is ready

The OS syscalls for this are `select`, `poll`, `epoll` (Linux), `kqueue` (BSD/macOS), and `IOCP` (Windows).

### The Event Loop

An **event loop** is a programming pattern that uses non-blocking I/O to handle many connections with a single thread.

```
EVENT LOOP (Single Thread)

        +------------------+
        |   Event Queue    |
        |  [callback 1]    |
        |  [callback 2]    |
        |  [callback 3]    |
        +------------------+
                |
                v
        +------------------+
        |   Event Loop     |
        | (infinite loop)  |
        |                  |
        | 1. Pick callback |
        | 2. Execute it    |
        | 3. Handle I/O    |
        | 4. Go to 1       |
        +------------------+
                |
      +---------+----------+
      |                    |
      v                    v
[Non-blocking           [Kernel I/O
 JavaScript              event polling
 execution]              (epoll/kqueue)]
```

### How Node.js Handles 10,000 Connections

Node.js is single-threaded but handles massive concurrency because:

1. HTTP request arrives from Client 1
2. Node parses the request (fast, CPU)
3. Node fires a database query using **non-blocking I/O** — it says "go fetch this, call me back"
4. Immediately moves on to Client 2's request
5. Parses Client 2's request, fires another non-blocking DB query
6. Moves on to Client 3... Client 4... Client 10,000
7. Eventually the OS signals: "Client 1's DB data is ready"
8. Node executes Client 1's callback, sends response
9. OS signals: "Client 2's data is ready"
10. Repeat

At no point does Node's thread sleep waiting for I/O. The single thread is always doing CPU work. The kernel handles all the I/O waiting in the background.

```
TIME ------>

Node Thread:  [Parse C1][Query C1 start][Parse C2][Parse C3][Handle C1 response][Handle C2 response]
                               |                                      |
Kernel:        [......waiting for C1 DB response..................][notify!]
```

**What Node is bad at**: CPU-intensive work. If you do a 500ms computation, the event loop is blocked for 500ms, and *every other connection* waits. Node is ideal for I/O-bound services (APIs, proxies, real-time chat) and poor for CPU-bound work (video encoding, machine learning inference).

### libuv: Node's I/O Engine

Node uses a C library called **libuv** under the hood. libuv actually maintains a **thread pool** (default 4 threads) for file system operations and DNS lookups, because those cannot be made truly non-blocking on all platforms. Network I/O is handled by the OS event notification system (epoll/kqueue) and is genuinely single-threaded.

---

## 9. Reactor vs. Proactor Pattern

These are the two fundamental async I/O design patterns.

### Reactor Pattern (Node.js, Nginx, Redis)

```
Application: "Tell me when the socket is READY to be read"
Kernel: [waits...] "Socket X is ready!"
Application: Reads the data itself (synchronously)
```

The application reacts to readiness notifications. The actual I/O is still done by the application. Used by: `select`, `poll`, `epoll`, `kqueue`.

```
REACTOR PATTERN

Client ---> Kernel ---> Event Demultiplexer (epoll)
                              |
                         [ready events]
                              |
                         Event Loop
                              |
                     [dispatch to handlers]
                              |
                    Handler reads data itself
```

### Proactor Pattern (Windows IOCP, Boost.Asio on Windows)

```
Application: "Go READ this data and call me when you're DONE"
Kernel: [does the actual read in the background]
Kernel: "Here is the data I already read for you"
Application: Processes data (never touches the I/O itself)
```

The kernel does the I/O and notifies on *completion*. The application never does the actual read — it just processes results.

| | Reactor | Proactor |
|---|---|---|
| Notification | Readiness (socket is ready) | Completion (data is here) |
| Who does I/O | Application | Kernel |
| Examples | epoll, kqueue, select | Windows IOCP |
| Complexity | Simpler to implement | More complex, higher throughput |

---

## 10. Goroutines — Go's Lightweight Threads

Go's answer to concurrency is **goroutines**: extremely lightweight, language-level "threads" that are multiplexed onto OS threads by the Go runtime.

### M:N Threading Model

Traditional languages use **1:1 threading**: one language thread = one OS thread. This limits you to a few thousand threads (OS overhead).

Go uses **M:N threading**: M goroutines multiplexed onto N OS threads, where M >> N.

```
GO RUNTIME (M:N Threading)

Goroutines (M = millions possible)
[G1][G2][G3][G4][G5][G6][G7][G8][G9]...[G1000000]
         |          |          |
         v          v          v
   +---------++---------++---------+
   | OS      || OS      || OS      |  (N = 4 threads = num CPUs)
   | Thread 1|| Thread 2|| Thread 3||
   +---------++---------++---------+
         |          |          |
         +----------+----------+
                    |
               CPU Cores
            [Core0][Core1][Core2][Core3]
```

### What Makes Goroutines Cheap

- **Stack size**: Goroutines start with a 2–8 KB stack (OS threads start at 1–8 MB). The Go runtime grows the stack dynamically if needed.
- **Scheduling**: The Go runtime scheduler (not the OS) handles goroutine scheduling. It uses cooperative + preemptive scheduling and is aware of goroutine states (running, blocked on I/O, blocked on channel).
- **I/O**: When a goroutine blocks on a network call, the Go runtime parks it and moves the OS thread to another runnable goroutine. The OS thread never actually blocks.

You can run **millions of goroutines** without crashing. A web server in Go often creates one goroutine per request and this is idiomatic and efficient.

### Channels: Communication Without Shared State

Go's design philosophy: "Do not communicate by sharing memory; instead, share memory by communicating."

Channels are typed pipes through which goroutines send and receive values.

```go
ch := make(chan int, 10) // buffered channel, capacity 10

// Goroutine 1 (sender)
go func() {
    for i := 0; i < 100; i++ {
        ch <- i  // send to channel; blocks if channel is full
    }
    close(ch)
}()

// Goroutine 2 (receiver)
go func() {
    for value := range ch {  // receive from channel; blocks if empty
        fmt.Println(value)
    }
}()
```

**Unbuffered channel** (capacity 0): Send blocks until a receiver is ready. Guarantees synchronization.
**Buffered channel**: Send blocks only when the buffer is full. Acts like a thread-safe queue.

---

## 11. The Actor Model — Erlang and Akka

The Actor model is a completely different approach to concurrency: **no shared state at all**.

### Actors: Self-Contained Units of Computation

An **actor** is an object that:
- Has its own private state (no other actor can read or write it)
- Has a mailbox (message queue)
- Processes one message at a time (no internal concurrency)
- Responds to messages by: changing its own state, sending messages to other actors, creating new actors

```
ACTOR MODEL

Actor A                 Actor B                 Actor C
+----------+           +----------+           +----------+
| State: 5 |           | State: X |           | State: Y |
| Mailbox: |   msg     | Mailbox: |   msg     | Mailbox: |
| [msg1]   | --------> | [msg2]   | --------> | [msg3]   |
| [msg2]   |           | [msg3]   |           | [msg4]   |
+----------+           +----------+           +----------+
     |                      |                      |
  Processes             Processes             Processes
  one at a time         one at a time         one at a time
  (no locking needed)   (no locking needed)   (no locking needed)
```

Since each actor has private state and processes messages sequentially, there are **no race conditions** and **no need for locks**. Concurrency comes from many actors running in parallel.

**Erlang** pioneered this model. WhatsApp used Erlang to handle 2 million connections per server. Erlang's actors are called **processes** (confusingly), and they are extremely lightweight — you can run millions of them.

**Akka** (Scala/Java) brings the actor model to the JVM. Used by LinkedIn, Twitter, and many financial systems.

### Actor Model vs Shared Memory Threading

| Aspect | Shared Memory (Threads) | Actor Model |
|---|---|---|
| State sharing | Shared, requires locks | No sharing, messages only |
| Race conditions | Possible (and common) | Impossible by design |
| Deadlocks | Possible | Possible (actors can wait for each other) |
| Performance | Lower latency for in-process | Higher throughput at scale |
| Fault tolerance | Thread crash = process death | Actors can be supervised and restarted |
| Mental model | Harder (locks, synchronization) | Cleaner (just handle messages) |

---

## 12. Connection Pools in System Design

Connection pools apply the thread pool concept to expensive connections: database connections, HTTP connections, Redis connections.

### Why Database Connections Are Expensive

Establishing a PostgreSQL connection involves:
1. TCP handshake (3-way)
2. SSL handshake (if encrypted)
3. PostgreSQL authentication (username/password)
4. PostgreSQL allocates a backend process (yes, Postgres forks a process per connection)

This takes 20–100ms. If every query creates a new connection, your latency doubles or triples.

### HikariCP (Java Connection Pool)

HikariCP is widely regarded as the fastest JDBC connection pool. It maintains a pool of pre-established database connections.

```
APPLICATION LAYER

Java App           HikariCP Pool
  |                +------------------+
  | getConnection()| Conn 1 [active]  |
  |--------------> | Conn 2 [idle]    |
  |                | Conn 3 [idle]    |
  |  returns Conn 2| Conn 4 [active]  |
  |<-------------- | Conn 5 [idle]    |
  |                +------------------+
  | // use connection                        Database
  | query("SELECT...")  -------------------> PostgreSQL
  |                  <-------------------    (one backend
  | closeConnection()   [results]            process per
  |--------------> (returns to pool,         connection)
                   not actually closed)
```

Key HikariCP settings:
- `maximumPoolSize`: Maximum connections (do not set this above what your DB can handle — PostgreSQL defaults to 100 max connections)
- `minimumIdle`: Minimum idle connections kept alive
- `connectionTimeout`: How long to wait for a connection from the pool before throwing an exception
- `idleTimeout`: How long idle connections stay alive before being closed

### PgBouncer (PostgreSQL Connection Pooler)

The problem with HikariCP is that it solves pooling per application instance. If you have 20 Java app instances each with a pool of 10, you have 200 connections to PostgreSQL. With 50 instances, you have 500 — approaching PostgreSQL's 100-connection limit.

**PgBouncer** is a proxy that sits between your app and PostgreSQL, providing a shared connection pool at the infrastructure level.

```
WITHOUT PgBouncer:

App Instance 1 (pool: 10) ----+
App Instance 2 (pool: 10) ----|
App Instance 3 (pool: 10) ----|---> PostgreSQL (max: 100 connections)
... 10 instances total --------+    (100 connections used up)
(100 connections)

WITH PgBouncer:

App Instance 1 (pool: 10) --+
App Instance 2 (pool: 10) --|
App Instance 3 (pool: 10) --|---> PgBouncer ---> PostgreSQL
... 100 instances total -----+    (pool: 20)     (20 connections)
(1000 "connections"              
from app's perspective,          
actually 20 real ones)
```

PgBouncer modes:
- **Session mode**: One backend connection per client session (light multiplexing)
- **Transaction mode**: Backend connection only held for duration of a transaction (most efficient)
- **Statement mode**: Backend connection only held per statement (breaks transactions, rarely used)

---

## 13. Web Server Concurrency Models

Three major models for handling concurrent web requests:

### 13.1 Thread-per-Request (Apache httpd, traditional Java EE)

Each incoming request gets its own thread. Blocking I/O is fine because only this thread blocks.

```
Model:  [Request 1] → Thread 1 → [query DB] → [wait] → [respond]
        [Request 2] → Thread 2 → [query DB] → [wait] → [respond]
        [Request N] → Thread N → (if N > pool size, queue or reject)
```

**Pros**: Simple to code (sequential, no callbacks), good for CPU-bound work
**Cons**: Memory-intensive (1 MB per thread), limited scalability, threads idle during I/O

### 13.2 Event Loop (Node.js, Nginx for static content)

Single thread handles all I/O using async callbacks.

```
Model:  [Event Loop] → [Req 1 arrives] → [fire DB query async]
                    → [Req 2 arrives] → [fire DB query async]
                    → [DB response for Req 1] → [send response 1]
                    → [DB response for Req 2] → [send response 2]
```

**Pros**: Handles 10,000+ concurrent connections, low memory
**Cons**: CPU-bound tasks block the loop, callback hell (mitigated by async/await), harder to debug

### 13.3 Coroutines / Async-Await (Python asyncio, Go, Java Loom)

Language-level constructs that look like synchronous code but are actually async under the hood.

```python
async def handle_request(request):
    # Looks synchronous, but actually non-blocking
    result = await database.query("SELECT ...")  # yields control while waiting
    return Response(result)
```

**Pros**: Readable code (no callback hell), non-blocking I/O, much lighter than threads
**Cons**: Requires async-compatible libraries throughout the stack ("colored functions" problem)

### Comparison Table

| Model | Concurrency Style | Memory per connection | CPU-bound? | I/O-bound? |
|---|---|---|---|---|
| Thread-per-request | OS threads | ~1 MB | Good | Wasteful |
| Event loop | Single thread + callbacks | ~few KB | Poor (blocks all) | Excellent |
| Coroutines | Language green threads | ~few KB | Good (multiple cores) | Excellent |
| Goroutines (Go) | M:N green threads | 2–8 KB | Excellent | Excellent |

---

## 14. The C10K Problem and Nginx

In 1999, Dan Kegel wrote the famous "C10K problem" paper: how do you serve 10,000 concurrent connections on a single server?

At the time, Apache used one thread/process per connection. 10,000 connections = 10,000 threads = system collapse.

**Nginx** solved this with a pure event-loop, async I/O architecture:

```
NGINX ARCHITECTURE

                    +------------------+
                    |   Master Process |
                    | (manages workers)|
                    +------------------+
                           |
          +----------------+----------------+
          |                |                |
   +-----------+    +-----------+    +-----------+
   | Worker 1  |    | Worker 2  |    | Worker 3  |
   | (1 thread)|    | (1 thread)|    | (1 thread)|
   |           |    |           |    |           |
   | epoll:    |    | epoll:    |    | epoll:    |
   | 3333 conns|    | 3333 conns|    | 3334 conns|
   +-----------+    +-----------+    +-----------+

Total: 1 worker per CPU core, each handling thousands of connections
       via epoll (Linux's event notification system)
```

Each Nginx worker thread uses `epoll` to monitor thousands of file descriptors simultaneously. When any connection has data ready, epoll returns it and the worker processes it. No sleeping, no blocking.

In 2013, Nginx demonstrated serving **1 million concurrent connections** on a single machine with 4 CPU cores.

---

## 15. Java Virtual Threads (Project Loom)

Traditional Java threads are OS threads. Java had the C10K problem baked in.

**Project Loom** (released in Java 21) introduced **virtual threads**: lightweight threads managed by the JVM, similar to goroutines.

```
TRADITIONAL JAVA:
Virtual threads: 0
OS Threads:      1 per request → expensive

PROJECT LOOM:
Virtual Threads (JVM managed): 1 per request (millions possible)
OS Threads (carrier threads):  handful (≈ CPU cores)
```

```java
// Before Loom: pool threads are precious
ExecutorService pool = Executors.newFixedThreadPool(200);
pool.submit(() -> handleRequest(req));

// With Loom: create one virtual thread per request, freely
Thread.ofVirtual().start(() -> handleRequest(req));
// or
ExecutorService vThreadPool = Executors.newVirtualThreadPerTaskExecutor();
vThreadPool.submit(() -> handleRequest(req));
```

When a virtual thread blocks on I/O (e.g., `socket.read()`), the JVM parks it and moves the carrier OS thread to another virtual thread. The OS thread never blocks.

**Impact**: Existing synchronous Java code works without modification, gains async performance characteristics. You can write `result = database.query(...)` (blocking syntax) at the price of `await` complexity.

---

## 16. Optimistic vs. Pessimistic Concurrency Control in Databases

### Pessimistic Concurrency Control

**Philosophy**: "Conflicts will happen. Lock everything upfront."

When you want to read-then-update a row, lock it immediately so no one else can touch it.

```sql
BEGIN;
SELECT * FROM accounts WHERE id = 42 FOR UPDATE;  -- locks the row
-- now do your calculation
UPDATE accounts SET balance = balance - 100 WHERE id = 42;
COMMIT;
```

`FOR UPDATE` places an exclusive row lock. Other transactions trying to touch row 42 will block until you commit or roll back.

**Good for**: High-conflict workloads (many writes to the same rows), situations where conflict cost is high (financial transfers)
**Bad for**: Read-heavy workloads (readers block each other unnecessarily)

### Optimistic Concurrency Control

**Philosophy**: "Conflicts are rare. Don't lock. Check at commit time."

Use a version number or timestamp. Read freely, but before writing, verify the row hasn't changed since you read it.

```sql
-- Read the row with its version
SELECT id, balance, version FROM accounts WHERE id = 42;
-- version = 5, balance = 1000

-- Later, try to update — but only if version hasn't changed
UPDATE accounts
SET balance = 900, version = version + 1
WHERE id = 42 AND version = 5;

-- If 0 rows affected: someone else updated first (conflict!)
-- Application must retry the whole operation
```

**Good for**: Read-heavy workloads with infrequent conflicts, distributed systems (pessimistic locking across services is nearly impossible)
**Bad for**: High-conflict workloads (many retries, thundering herd problem)

### Comparison

| Aspect | Pessimistic | Optimistic |
|---|---|---|
| Lock acquired | At read time | At write time (version check) |
| Throughput | Lower (contention) | Higher (no blocking reads) |
| Conflict handling | Prevented | Detected and retried |
| Deadlock risk | Yes (multiple locks) | Low |
| Best for | Write-heavy, high conflict | Read-heavy, low conflict |
| Example systems | SQL with `FOR UPDATE` | CAS operations, HTTP ETags, DynamoDB conditions |

---

## Architecture Diagram: Full Concurrency Stack

```
USER REQUEST
     |
     v
+------------------+
|   Load Balancer  |
+------------------+
     |
     v
+------------------------------------------+
|         Web Server (Nginx)               |
|  [Worker 1]  [Worker 2]  [Worker 3]      |
|  (epoll)     (epoll)     (epoll)         |
|  ~3K conns   ~3K conns   ~3K conns       |
+------------------------------------------+
     |
     v
+------------------------------------------+
|        Application Server (Java/Go)      |
|                                          |
|  Thread Pool / Virtual Threads           |
|  [T1][T2][T3]...[TN]                     |
|                                          |
|  Shared State:                           |
|  - Caches (thread-safe, RWLock)         |
|  - Queues (ConcurrentLinkedQueue)        |
|  - Connection pools (HikariCP)          |
+------------------------------------------+
     |           |           |
     v           v           v
+--------+  +--------+  +--------+
|Database|  | Redis  |  |Message |
|Pool    |  | Pool   |  |Queue   |
|(PgBncr)|  |        |  |        |
+--------+  +--------+  +--------+
     |
     v
+------------------+
|   PostgreSQL     |
|  [Backend 1]     |   <- OS process per connection
|  [Backend 2]     |
|  [Backend 3]     |
|  ...             |
+------------------+
```

---

## Summary: Key Trade-offs Reference

| Concept | Use When | Avoid When |
|---|---|---|
| Thread-per-request | CPU-bound, blocking I/O libraries | 10K+ connections needed |
| Event loop (Node.js) | I/O-bound, many connections | Heavy CPU work per request |
| Goroutines (Go) | Both I/O and CPU, high concurrency | Rarely — Go is generally excellent |
| Actor model | Distributed, fault-tolerant systems | Low-latency, tight coordination |
| Pessimistic locking | High contention, financial data | Read-mostly workloads |
| Optimistic locking | Read-mostly, distributed | High write contention |
| Connection pool | Always (for any external resource) | Local in-memory operations |
| Read-write lock | Many readers, few writers | Balanced reads and writes |

---

## 🤖 AGENT DISCUSSION

**Agent-A (Junior)**: I hear "concurrency" and "parallelism" used interchangeably all the time. Are they really that different in practice?

**Agent-B (Senior)**: They are deeply different and conflating them leads to real architecture mistakes. Here's the clearest way to think about it: concurrency is a design property of your program — it can make progress on multiple things. Parallelism is a runtime property — multiple things are actually executing at the same time on hardware. Node.js is concurrent but not parallel (single thread). Go is both concurrent (goroutines) and parallel (they run on multiple cores).

**Agent-A**: So when I hear "Node.js handles 10,000 connections," it's doing that on one thread?

**Agent-B**: One JavaScript thread, yes. But be careful — libuv (Node's I/O engine) has a thread pool with typically 4 threads for operations that can't be made truly async, like file system calls and DNS lookups. Network I/O, though, is genuinely single-threaded via epoll/kqueue. The event loop is doing fast async I/O dispatching, not parallel execution.

**Agent-A**: That's surprising. So how does a Node.js server use multiple CPU cores at all?

**Agent-B**: The `cluster` module or a process manager like PM2. You run N worker processes (one per core), each with its own event loop. A master process distributes incoming connections to workers. It's multi-process concurrency (M processes × 1 thread each) rather than multi-threading.

**Agent-A**: In interview questions, they often ask about the C10K problem. What's the right answer?

**Agent-B**: State the problem precisely: traditional thread-per-connection servers create one OS thread per connection. OS threads are expensive — 1–8 MB of stack, expensive context switches. At 10,000 connections you need 10 GB of RAM just for thread stacks, and the context switching overhead buries your CPU. The solution is to use event-driven, async I/O — epoll on Linux lets one thread monitor thousands of file descriptors and only act when one is ready. Nginx and Node.js both use this approach.

**Agent-A**: I've been scared of race conditions. How do I think about when they can actually happen?

**Agent-B**: Any time you have "read-modify-write" on shared state across threads, you have a potential race condition. The classic example is a counter. You read the value, add 1, and write back. That's three operations. Another thread can slip in between any two of them. The fix is to make the operation atomic — either with a hardware atomic instruction (compare-and-swap), a mutex, or by using a lock-free data structure. Modern languages have atomic primitives: `java.util.concurrent.atomic.AtomicInteger`, Go's `sync/atomic`, Rust's `AtomicUsize`.

**Agent-A**: What about deadlocks? How do I actually prevent them in real code?

**Agent-B**: The most practical rule: always acquire locks in a consistent, globally defined order. If any code that needs both Lock A and Lock B always takes Lock A first, you cannot have a cycle. Document your lock ordering. Another technique is timeout: try to acquire a lock with a timeout, and if you fail, release everything you hold and retry after a random backoff (like Ethernet's collision avoidance). Most production databases use timeout-based deadlock detection.

**Agent-A**: I keep seeing "optimistic locking" in Rails and Django ORM docs. Is that about locks on the database?

**Agent-B**: No locks at all — that's the key insight. Optimistic "locking" is a misnomer. It's really "optimistic concurrency control." You add a `version` or `updated_at` column. When you update, you include `WHERE version = $old_version` in your SQL. If the row changed between your read and write (version changed), you get 0 rows affected and know there was a conflict. You retry. No actual database lock is held. This is fantastic for read-heavy workloads because readers never block each other.

**Agent-A**: When would you choose pessimistic locking then?

**Agent-B**: When the cost of a conflict is high and retrying is expensive or dangerous. Financial transactions are the textbook case. If you're transferring money between accounts, you really don't want to read both accounts, do arithmetic, and then discover someone else changed one of them. You lock both rows upfront with `SELECT FOR UPDATE`, do your math knowing nothing changes, then commit. The downside is that if anything goes wrong in your application between the lock and the commit, you hold the lock for the duration. Keep pessimistic-locking transactions as short as possible.

**Agent-A**: Why would someone choose Go goroutines over something like Java threads? They seem similar.

**Agent-B**: The difference is scale and cost. Java OS threads start at 1 MB of stack. A Go goroutine starts at 2–8 KB. You can run millions of goroutines; you cannot run millions of Java OS threads. Go's runtime scheduler is also smarter about goroutines blocked on I/O — it parks them and moves the OS thread to another goroutine, so OS threads never block. Java's Project Loom (virtual threads) gives you similar characteristics in Java 21+, which is why it's a huge deal for the Java ecosystem.

**Agent-A**: The actor model sounds elegant. Why doesn't everyone use it?

**Agent-B**: Three reasons. First, it's a programming model shift — you have to think in terms of message passing rather than procedure calls. It's a different brain mode. Second, request-response patterns are awkward: to ask an actor a question, you send a message and it sends back a message, which requires either blocking or adding callback complexity. Third, performance: for low-latency in-process communication, shared-memory threading is faster than message passing. The actor model shines at scale (millions of actors, distributed systems, fault tolerance) but is overkill for a simple microservice.

**Agent-A**: If I'm designing a new system that needs to handle 50,000 concurrent users, what concurrency model should I pick?

**Agent-B**: It depends on what those users are doing. If they're mostly waiting on I/O (API calls, database queries, reading data), an event-loop-based system (Node.js, async Python) or a goroutine-based system (Go) can handle this easily with modest hardware. If they're doing CPU-intensive work (video processing, ML inference), you need multiple OS threads or processes that can run truly in parallel. For most web services, Go is the best default choice today — you get goroutines (lightweight, millions possible), channels (safe communication), and the runtime handles everything. Java with Project Loom is catching up.

**Agent-A**: What about thread pool size for a database-heavy Java service? I see wildly different recommendations.

**Agent-B**: The key formula: `thread count = cores × (1 + wait_time / service_time)`. If your average DB query takes 10ms and you process the result in 1ms, your wait_time/service_time = 10. On 4 cores: 4 × 11 = 44 threads. But there is a ceiling: your thread count cannot be more than your database can serve simultaneously. If PostgreSQL has max 100 connections and you have a PgBouncer pool of 20, having 200 Java threads competing for 20 DB connections means 180 threads are always waiting. In practice: instrument your service under load, look at thread pool queue depth and CPU utilization, and tune empirically.

**Agent-A**: Why do people say "shared nothing" architectures scale better?

**Agent-B**: Because eliminating shared state eliminates the coordination overhead. When threads share state, they need locks, atomic operations, cache coherence protocols. All of this requires communication between CPU cores — which involves cache invalidation messages on the CPU bus. At high core counts (32, 64 cores), this coordination becomes the bottleneck. Shared-nothing architectures partition data so each thread/process exclusively owns its data: no locks needed, cache lines stay warm, linear scalability. Redis (single-threaded, everything in one process) and actors (private state per actor) are both forms of this principle at different levels.

**Agent-A**: I've seen talks about "false sharing" in performance tuning. What is that?

**Agent-B**: This is a subtle CPU cache effect. Modern CPUs transfer data in cache lines — typically 64 bytes. If two threads modify different variables that happen to live in the same 64-byte cache line, the CPUs fight over that cache line even though the threads aren't sharing any logical data. Each write by one CPU invalidates the other CPU's cached copy, forcing a reload. Fix it by padding your data structures so hot variables sit in separate cache lines. Java's `@Contended` annotation does this automatically. High-performance systems like LMAX Disruptor are designed entirely around cache line awareness.

**Agent-A**: How does a semaphore actually work in the OS? Like mechanically?

**Agent-B**: A semaphore is backed by a kernel object with an integer counter and a wait queue. When you call `acquire()` (or `P()`), the kernel atomically decrements the counter. If the result is negative, your thread is added to the wait queue and put to sleep — the scheduler moves it off the CPU. When someone calls `release()` (or `V()`), the kernel atomically increments the counter and, if there are sleeping threads in the queue, wakes one up and puts it back in the scheduler's ready queue. The atomicity of the counter operation is guaranteed at the hardware level (hardware test-and-set instructions). You cannot implement a semaphore correctly in pure user space without some hardware support.

**Agent-A**: What is the difference between a semaphore with max value 1 and a mutex?

**Agent-B**: Functionally they overlap but there is one critical semantic difference: **ownership**. A mutex has an owner — only the thread that locked it can unlock it. This lets the OS do priority inheritance (temporarily boost a low-priority thread's priority if a high-priority thread is waiting for its mutex, preventing priority inversion). A binary semaphore has no owner — any thread can signal it. This makes semaphores better for signaling between threads (producer-consumer), while mutexes are better for protecting critical sections. In practice, always prefer a mutex for mutual exclusion; use a semaphore for "N permits" or producer-consumer signaling.

**Agent-A**: Last one: how does context switching cost actually show up in my application metrics?

**Agent-B**: You will see it in a few ways. CPU utilization will be high even though throughput is low — the CPU is busy switching rather than doing work. Your latency will be high and variable — a request might sit on a sleeping thread for its full time slice (1–10ms) before getting scheduled back. `vmstat 1` on Linux shows context switches per second in the `cs` column — if you see millions per second, you have a problem. `perf stat` shows CPU cycles wasted in context switches. The fix is usually to reduce thread count to match actual CPU availability, or switch to an async/event-loop model where a small number of threads handles everything without blocking.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

### Q1. What is the difference between a process and a thread?

**Answer**: A process is an independent execution environment with its own virtual address space, memory, file descriptors, and resources. Threads are execution units within a process that share the process's memory space. Creating a process is expensive (OS must allocate a new address space); creating a thread is cheap (just a stack and register set). Processes are isolated (crash in one cannot affect another), while threads share memory (a bug in one can corrupt data for all). Communication between processes requires IPC (pipes, sockets), while threads communicate via shared memory directly — which is fast but requires synchronization. Process creation costs ~2–8 MB minimum per process, thread creation costs ~8 KB minimum per thread.

---

### Q2. Explain the C10K problem and how modern servers solve it.

**Answer**: The C10K problem (1999) was: how do you serve 10,000 concurrent connections on a single server? The traditional Apache model used one OS thread per connection. At 10,000 connections, that means 10,000 threads, each consuming ~1 MB of stack = 10 GB RAM just for thread stacks, plus catastrophic context-switching overhead. The CPU spends more time switching between threads than executing code. Modern servers solve this with async, event-driven I/O. Linux's `epoll` allows one thread to register interest in thousands of file descriptors and receive notifications when any become ready — no blocking, no sleeping threads. Nginx runs one worker thread per CPU core; each worker monitors thousands of connections via epoll. Node.js uses the same approach via libuv. The result: millions of connections on modest hardware.

---

### Q3. What are the four conditions required for a deadlock, and how do you prevent it?

**Answer**: The CMAT conditions — all four must hold simultaneously for deadlock to occur:
1. **Circular Wait**: Thread A waits for Thread B, which waits for Thread A (a cycle)
2. **Mutual Exclusion**: Resources can only be held by one thread at a time
3. **No Preemption**: Resources cannot be forcibly taken from a thread
4. **Hold and Wait**: A thread holds one resource while waiting for another

Prevention breaks at least one condition:
- Break Circular Wait: Enforce a **global lock ordering** — all code that needs multiple locks must acquire them in the same fixed order. No cycle can form.
- Allow Preemption: Use **timed lock attempts** — if you can't acquire a lock within N milliseconds, release everything you hold and retry with backoff.
- Break Hold and Wait: **Acquire all locks at once** or use a two-phase protocol.

---

### Q4. What is the difference between concurrency and parallelism?

**Answer**: Concurrency is a **structural property** of a program — it can make progress on multiple tasks by interleaving their execution. Parallelism is a **runtime property** — multiple tasks execute *simultaneously* on multiple hardware units. You can have concurrency without parallelism: Node.js runs one JavaScript thread but handles thousands of connections concurrently by interleaving I/O callbacks. You can have parallelism without traditional concurrency: SIMD instructions process multiple data items in lockstep. Most real systems have both. The classic Rob Pike quote: "Concurrency is about *dealing* with lots of things at once; parallelism is about *doing* lots of things at once." The distinction matters because concurrency is a design choice you control, while parallelism depends on available hardware.

---

### Q5. What is a race condition? Give a concrete example and explain how to fix it.

**Answer**: A race condition is when program correctness depends on the relative timing of thread execution, and that timing is non-deterministic. Example: two threads incrementing a shared counter. The increment `x = x + 1` compiles to: (1) load x from memory, (2) add 1, (3) store result. Thread A loads x=0, Thread B loads x=0, Thread A stores 1, Thread B stores 1 — result is 1 instead of 2. Fix options: (a) use an atomic operation (hardware test-and-set, Java's `AtomicInteger.incrementAndGet()`), (b) protect the section with a mutex so only one thread can read-modify-write at a time, (c) use a thread-safe data structure. The insidious nature: race conditions often don't appear in development (low load, same CPU, operations complete quickly) but appear in production under load when thread scheduling becomes non-deterministic.

---

### Q6. Explain optimistic vs. pessimistic concurrency control in databases, and when to use each.

**Answer**: Pessimistic concurrency control assumes conflicts are likely and locks data upfront. Using `SELECT FOR UPDATE`, you acquire an exclusive row lock before reading. No one else can modify the row until you commit. Guarantees consistency but reduces throughput (readers may block writers and vice versa). Use for high-conflict workloads, financial transactions where correctness is critical. Optimistic concurrency control assumes conflicts are rare and locks nothing. Add a `version` column. Read freely, then when updating: `UPDATE ... WHERE id=X AND version=5`. If 0 rows affected, someone else changed it — retry. No locks held, maximum throughput for read-heavy workloads. Use for systems where reads dominate and conflicts are infrequent. The failure mode is different: pessimistic prevents conflicts (may deadlock), optimistic detects conflicts (may cause retry storms under high write contention).

---

### Q7. How does Node.js handle thousands of simultaneous connections with a single thread?

**Answer**: Node.js uses an event loop backed by libuv, which uses the OS's async I/O notification system (epoll on Linux, kqueue on macOS). When a request arrives requiring I/O (database query, HTTP call), Node does not block and wait. Instead, it registers a callback with the kernel: "notify me when this socket has data." The single thread immediately moves to the next request. When the OS has I/O results ready, it places the callback on the event queue. The event loop runs callbacks one at a time. No thread ever sleeps waiting for I/O — the thread is always executing a callback or waiting for the next event. This handles thousands of concurrent connections with one thread because "concurrent" here means "many outstanding I/O operations," not "many threads." The trade-off: CPU-intensive work blocks the event loop and freezes all other connections. Node.js is ideal for I/O-bound services and poor for CPU-bound work.

---

### Q8. What are goroutines, and how do they differ from OS threads?

**Answer**: Goroutines are Go's lightweight, language-level concurrency primitives. Key differences from OS threads: (1) **Cost**: OS threads start with 1–8 MB of stack; goroutines start with 2–8 KB (dynamically growable). (2) **Scale**: You're limited to a few thousand OS threads on typical hardware; you can run millions of goroutines. (3) **Scheduling**: OS threads are scheduled by the OS kernel; goroutines are scheduled by the Go runtime (M:N model — M goroutines multiplexed onto N OS threads, where N ≈ CPU cores). (4) **I/O behavior**: When a goroutine blocks on I/O, the Go runtime parks it and moves the OS thread to another runnable goroutine — the OS thread never blocks. This gives goroutine-based servers the memory efficiency of async I/O with the code simplicity of synchronous code. Communication between goroutines uses channels rather than shared memory, avoiding many synchronization bugs.

---

### Q9. What is a thread pool, and how do you choose its size?

**Answer**: A thread pool is a pre-allocated set of threads that are kept alive to process work items from a queue, avoiding the overhead of creating and destroying threads per request. The appropriate size depends on the work being done. For **CPU-bound tasks** (computation, no I/O): size = number of CPU cores (adding more threads adds context switching without more CPU work). For **I/O-bound tasks** (database queries, HTTP calls): use Little's Law / the threading formula: `threads = cores × (1 + wait_time / service_time)`. If threads spend 90% of time waiting for DB and 10% computing, with 4 cores: 4 × (1 + 9) = 40 threads. Important constraint: thread count cannot profitably exceed the capacity of downstream resources. If your DB serves 20 concurrent queries, having 200 threads all queued waiting for DB connections just wastes memory. Monitor pool queue depth and thread utilization, then tune empirically.

---

### Q10. Explain the actor model and when you'd choose it over traditional threading.

**Answer**: The actor model is a concurrency paradigm where the unit of concurrency is an "actor" — an entity with private state, a message mailbox, and the ability to send messages to other actors. Actors process messages one at a time (no internal concurrency), so their private state needs no locking. Concurrency comes from many actors running in parallel. Famously used by Erlang (WhatsApp scaled to 2 million connections per server) and Akka (JVM). Choose actor model when: (1) you need massive concurrency with millions of lightweight entities (e.g., one actor per user session), (2) you need strong fault isolation and supervision (actors can be monitored and restarted by supervisor actors — Erlang's "let it crash" philosophy), (3) you're building distributed systems where message passing between nodes mirrors in-process actor communication. Choose traditional threading when: (1) you need low-latency in-process communication (shared memory is faster than message queues), (2) your team is more familiar with traditional concurrency primitives, (3) your concurrency requirements are modest. The actor model eliminates entire categories of bugs (race conditions on shared state) but introduces different complexity (message protocol design, mailbox overflow, request-response patterns).

---

*End of Chapter 44: Processes, Threads, and Concurrency*

*Next: Chapter 45 — Memory Management and Caching Strategies*
