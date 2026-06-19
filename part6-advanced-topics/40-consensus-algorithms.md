# Chapter 40: Consensus Algorithms

> "Consensus is the process of getting a group of nodes to agree on a single value — even when some of them are broken, slow, or lying."

---

## Table of Contents

1. The Fundamental Problem
2. Why It's Hard
3. Two Generals Problem — The Unsolvable Case
4. Byzantine Generals Problem — When Nodes Lie
5. Paxos Algorithm
6. Raft Algorithm
7. ZooKeeper and ZAB
8. etcd — Kubernetes' Brain
9. Byzantine Fault Tolerance (BFT) and PBFT
10. Unresolved Problems
11. Google Spanner — Paxos at Global Scale
12. Quick Reference Tables
13. Agent Discussion
14. Top 10 Interview Questions

---

## 1. The Fundamental Problem

Imagine you are running a bank. You have five servers, all storing your account balances. A customer walks in and transfers $500. Which server records this? All of them? What if two servers get the request at the same time, in different orders? What if one server crashes mid-write?

This is the consensus problem: **how do multiple nodes agree on a single value (or sequence of values) in the presence of failures?**

In a single-machine world, this is trivial. You write to memory. Done. But in a distributed system, you have:

- Multiple machines that can fail independently
- A network that can drop, reorder, or delay messages
- No shared clock — you cannot tell whose event came first
- Potentially thousands of concurrent operations

Consensus algorithms solve this by establishing a protocol that guarantees all non-faulty nodes eventually agree on the same value, and that value was actually proposed by someone legitimate.

### What "Agreeing on a Value" Really Means in Practice

When we say "agree on a value," we usually mean agreeing on the *order* of operations — specifically, a totally ordered log of commands. If every node agrees that "write X=5" happened before "write X=7," then every node ends up with X=7. Order is everything.

This is why consensus is the backbone of:

- **Distributed databases** (CockroachDB, YugabyteDB, TiDB)
- **Distributed lock managers** (etcd, ZooKeeper)
- **Replicated state machines** (any system where all nodes must execute the same commands in the same order)
- **Blockchain** (a specific flavor of BFT consensus)

---

## 2. Why It's Hard

### Failures Come in Many Flavors

**Crash failures**: A node simply stops. It sends no more messages. It might come back later or might not. This is the "nice" kind of failure because at least the node is not doing anything wrong — it is just gone.

**Network partitions**: The network splits. Nodes on one side cannot reach nodes on the other. Both sides are still running and think the other side is dead. Both might try to elect a new leader. This is where things get nasty.

**Message delays**: A message you sent might arrive 0.001ms later, or 30 seconds later, or never. You cannot tell the difference between a slow message and a dead node without waiting forever.

**FLP Impossibility (Fischer, Lynch, Paterson 1985)**: This famous theorem proves that in a purely asynchronous system (where messages can be delayed arbitrarily), it is *impossible* to guarantee consensus if even a single node can fail. This is not an engineering limitation — it is mathematical.

In practice, we get around FLP by using timeouts and partial synchrony assumptions. We say "if a message doesn't arrive in 150ms, treat it as lost." This is not theoretically safe, but it works in practice.

### The CAP Theorem in Consensus Terms

CAP theorem says you can have at most two of: Consistency, Availability, Partition Tolerance. Consensus algorithms choose **CP**: when there is a network partition, they stop accepting writes (sacrifice availability) rather than risk two sides making conflicting decisions. This is the right tradeoff for databases and coordinators. A bank that gives different balances to different people is worse than a bank that is temporarily closed.

---

## 3. Two Generals Problem — Why Some Problems Are Unsolvable

### The Analogy

Two armies (Blue and Red) are camped on opposite sides of a city they want to attack. They can only communicate by sending messengers through the city — but messengers can be captured (messages can be lost). They need to agree on a time to attack simultaneously. If only one attacks, they lose.

General A sends a message: "Attack at dawn."
But did General B receive it? General A does not know.
So General B sends back an acknowledgment: "Got it, will attack at dawn."
But did General A receive the acknowledgment? General B does not know.
So General A sends an acknowledgment of the acknowledgment... and this goes on forever.

**No finite exchange of messages can guarantee both generals are confident enough to attack.**

### What This Means for Distributed Systems

The Two Generals Problem shows that over an unreliable network, it is impossible to achieve *perfect* certainty about shared state with finite messages. There will always be a last message that might not be received.

TCP's three-way handshake (SYN, SYN-ACK, ACK) is essentially an engineering compromise for this problem — it works well enough in practice but is not theoretically perfect.

**The lesson**: stop searching for perfect certainty. Instead, design for "good enough" confidence — majority agreements, timeouts, and retries. Practical consensus algorithms do exactly this.

---

## 4. Byzantine Generals Problem — When Nodes Can Lie

### The Analogy

Now imagine the Two Generals problem, but some generals inside the city might be traitors. They send different messages to different generals. General A says "attack," the traitor tells General B "retreat." The loyal generals must still coordinate correctly despite traitors sending conflicting information.

This is the **Byzantine Generals Problem** (Lamport, Shostak, Pease, 1982). "Byzantine" refers to the Byzantine Empire's reputation for treachery and deception. A Byzantine fault is when a node behaves *arbitrarily* — it can send conflicting messages to different nodes, lie about its state, or selectively drop messages to cause maximum damage.

### Crash Failures vs. Byzantine Failures

```
CRASH FAILURE (friendly):
  Node: [crash]  <- just stops, sends nothing
  Other nodes: "Node X is not responding, skip it"

BYZANTINE FAILURE (malicious or buggy):
  Node A: "Value is 5"  -> sends to Node B
  Node A: "Value is 7"  -> sends to Node C
  Node A: "Value is 3"  -> sends to Node D
  Other nodes: "What is the actual value?!"
```

### The Math

To tolerate `f` Byzantine faulty nodes, you need at least `3f + 1` total nodes. This is because:

- `f` nodes might lie
- `f` nodes might be crashed (unavailable)
- You need `f + 1` honest nodes to outvote the liars
- Total: `f (liars) + f (crashed) + f + 1 (honest) = 3f + 1`

For crash-only failures (no lying), you only need `2f + 1` nodes. This is why most non-blockchain distributed systems assume crash failures only — Byzantine tolerance is expensive in terms of node count and message complexity.

---

## 5. Paxos Algorithm

Paxos was invented by Leslie Lamport in 1989, but his paper "The Part-Time Parliament" was so whimsically written (framed as an ancient Greek parliament) that it was rejected and sat unpublished until 1998. He then wrote "Paxos Made Simple" in 2001, which was more readable but still notoriously difficult to implement correctly.

### The Roles

Paxos defines three roles (a single node can play multiple roles):

- **Proposer**: Initiates a proposal for a value
- **Acceptor**: Votes on proposals. The majority of acceptors must agree for a value to be chosen
- **Learner**: Learns what value was chosen (and applies it)

### Basic Paxos: The Four Phases

```
PHASE 1A -- PREPARE
  Proposer picks a proposal number N (must be globally unique and increasing)
  Sends PREPARE(N) to majority of acceptors

  Proposer          Acceptor 1    Acceptor 2    Acceptor 3
     |                  |             |             |
     |--- PREPARE(5) -->|             |             |
     |--- PREPARE(5) ---|------------>|             |
     |--- PREPARE(5) ---|-------------|------------>|
     |                  |             |             |


PHASE 1B -- PROMISE
  Each acceptor that receives PREPARE(N):
    If N > any proposal number it has seen:
      Promise not to accept any proposal with number < N
      Return the highest-numbered proposal it has already accepted (if any)
    Else: reject or ignore

  Proposer          Acceptor 1    Acceptor 2    Acceptor 3
     |                  |             |             |
     |<-- PROMISE(5) ---|             |             |
     |<-- PROMISE(5) ---|-------------|             |
     |<-- PROMISE(5) ---|-------------|-------------|
     |                  |             |             |
  [Proposer now has majority promises -- safe to proceed]


PHASE 2A -- ACCEPT
  Proposer sends ACCEPT(N, V) where V is:
    - The value from the highest-numbered promise it received, OR
    - Its own proposed value if no acceptor had accepted anything yet

  Proposer          Acceptor 1    Acceptor 2    Acceptor 3
     |                  |             |             |
     |--- ACCEPT(5,X) ->|             |             |
     |--- ACCEPT(5,X) --|------------>|             |
     |--- ACCEPT(5,X) --|-------------|------------>|
     |                  |             |             |


PHASE 2B -- COMMIT (Accepted)
  Each acceptor that receives ACCEPT(N, V):
    If it has not promised to ignore proposals with number < N: accept it
    Notify learners

  When a majority of acceptors accept the same (N, V): VALUE IS CHOSEN

  Acceptors          Learners
     |                  |
     |--- ACCEPTED(5,X)>|
     |--- ACCEPTED(5,X)>|
  [Learners see majority accepted X -- consensus reached!]
```

### Why Paxos Is Correct (Intuition)

The clever part is Phase 1B: by requiring acceptors to report what they have already accepted, the proposer ensures it does not accidentally override a value that was already chosen by a different proposer in a previous round. If value V was chosen in a previous round, at least one acceptor in any majority will have it, so the new proposer will discover V and propose it again (instead of something new).

### The Dueling Proposers Problem

A nasty liveness issue: Two proposers can keep outbidding each other's proposal numbers forever, and nothing ever gets committed. Proposer A sends PREPARE(1), Proposer B sends PREPARE(2) before A's ACCEPT goes out, A sends PREPARE(3), B sends PREPARE(4)... ad infinitum.

```
Proposer A: PREPARE(1) -> majority promises...
Proposer B: PREPARE(2) -> majority promises... (overrides A)
Proposer A: PREPARE(3) -> majority promises... (overrides B)
Proposer B: PREPARE(4) -> ... this never ends
```

Solution: **elect a distinguished leader** (only one proposer at a time). This leads to Multi-Paxos.

### Multi-Paxos: The Stable Leader Optimization

In Multi-Paxos, once a leader is elected, it skips Phase 1 for subsequent log entries. It already has promises from a majority, so it goes straight to Phase 2 (ACCEPT -> COMMIT) for each new command. This reduces message complexity from 4 round trips to 2 round trips per command.

```
Multi-Paxos Timeline:

Round 1 (leader election):
  Leader: PREPARE(1) -> majority promises

Round 2+ (normal operation, Phase 1 skipped):
  Leader: ACCEPT(1, cmd_1) -> majority accepts -> committed
  Leader: ACCEPT(1, cmd_2) -> majority accepts -> committed
  Leader: ACCEPT(1, cmd_3) -> majority accepts -> committed
  [No more PREPARE needed until leader changes]
```

### Why Paxos Is Hard to Implement

1. **The paper does not specify leader election** — you need a separate mechanism
2. **Reading committed values is non-trivial** — a new leader must run Phase 1 to discover what was committed before it took over
3. **Multi-decree Paxos** (for a log of commands) requires careful handling of gaps in the log
4. **Membership changes** (adding/removing nodes) are a minefield
5. **Disk persistence** requirements are subtle — you must persist promises to disk before returning them, or crash recovery breaks safety

Google's Chubby and many other systems implement Paxos but all paper authors admit their implementations diverge significantly from the theoretical algorithm.

---

## 6. Raft Algorithm

Raft was designed by Diego Ongaro and John Ousterhout in 2014 with the explicit goal of being understandable. Their paper is literally titled "In Search of an Understandable Consensus Algorithm." They decomposed consensus into three relatively independent subproblems:

1. **Leader election**: Which node is in charge?
2. **Log replication**: How does the leader send commands to followers?
3. **Safety**: What invariants ensure we never lose committed data?

### Raft Roles

Every node is in one of three states:

- **Follower**: Passive. Accepts log entries from the leader. If it hears nothing from the leader for a timeout period, it becomes a candidate.
- **Candidate**: Trying to become leader. Solicits votes from other nodes.
- **Leader**: Receives client requests, replicates log entries to followers, commits entries once a majority acknowledges.

### Terms

Raft divides time into **terms** — numbered epochs. Each term begins with an election. If a candidate wins, it serves as leader for the rest of the term. Terms act as a logical clock — stale messages from old leaders are rejected by their term number.

```
     Term 1          Term 2      Term 3
  |-------------|  |--------|  |---------|
  [Election][Leader] [Elec] [Leader......]
              [split vote: no winner]
```

### Leader Election

```
LEADER ELECTION PROCESS:

1. All nodes start as followers with a random election timeout (150ms - 300ms)

2. If a follower receives no heartbeat from a leader before its timeout fires:
   -> It increments its term number
   -> Transitions to CANDIDATE
   -> Votes for itself
   -> Sends RequestVote RPC to all other nodes

3. A node grants a vote if:
   (a) It has not already voted in this term
   (b) The candidate's log is at least as up-to-date as the voter's log

4. If a candidate receives votes from a majority -> becomes LEADER
   If it hears from a valid leader -> reverts to FOLLOWER
   If the election times out (split vote) -> starts a new election

STATE MACHINE:

  +----------+   timeout    +----------+   majority   +--------+
  | Follower |-----------> | Candidate|-------------> | Leader |
  +----------+              +----------+               +--------+
       ^                         |                         |
       |    discovers leader     |                         |
       |<------------------------+                         |
       |                                                   |
       |<--------------------------------------------------+
              discovers higher term / steps down
```

### Why Randomized Timeouts Work

If all nodes had the same timeout, they would all become candidates at the same time and split votes forever. By randomizing timeouts (each node picks a random number between 150ms and 300ms), one node almost always fires first, wins the election before others even start, and sends heartbeats to reset their timers. Elegant and simple.

### Log Replication

```
LOG REPLICATION FLOW:

Client sends command to Leader:

  Client          Leader        Follower A    Follower B
    |                |               |             |
    |--- write X=5 ->|               |             |
    |                |               |             |
    |        [append to local log]   |             |
    |                |               |             |
    |                |--- AppendEntries(X=5) ------>|
    |                |--- AppendEntries(X=5) ------->|
    |                |               |             |
    |                |<-- ACK --------|             |
    |                |<-- ACK ---------|------------|
    |                |               |             |
    |         [majority ACK received -- COMMIT]
    |                |               |             |
    |                |--- notify commit ----------->|
    |                |--- notify commit ------------>|
    |<--- success ---|               |             |


LOG STRUCTURE (each node maintains this):

Index:  | 1     | 2     | 3     | 4     | 5     |
Term:   | 1     | 1     | 2     | 2     | 3     |
Cmd:    | X=1   | Y=2   | X=5   | Z=3   | Y=7   |
                                          ^
                                    commitIndex
```

### The AppendEntries RPC

This is the workhorse of Raft. The leader sends this both to replicate log entries AND as a heartbeat (empty AppendEntries) to prevent followers from timing out. Each AppendEntries includes:

- `term`: Leader's current term
- `leaderId`: So followers can redirect clients
- `prevLogIndex`: Index of log entry immediately before the new ones
- `prevLogTerm`: Term of the prevLogIndex entry
- `entries[]`: New log entries (empty for heartbeat)
- `leaderCommit`: Leader's current commitIndex

A follower accepts AppendEntries only if its log contains an entry at prevLogIndex with prevLogTerm. This consistency check ensures logs never diverge.

### Safety Guarantees

Raft's key safety property: **if a log entry is committed, it will be present in all future leaders' logs.**

This is enforced by the voting restriction: a candidate cannot win an election unless its log is at least as up-to-date as a majority of nodes. "Up-to-date" means: higher term number of last entry, or same term but longer log.

Since a majority of nodes accepted the committed entry, and a new leader needs votes from a majority, at least one voter must have the committed entry. The voting restriction ensures the winner has it too.

### Leader Change (Log Reconciliation)

When a new leader is elected, followers might have stale entries (from old terms that were never committed). The new leader handles this by:

1. Starting with nextIndex[] for each follower set to its own log length
2. Sending AppendEntries — if follower rejects (prevLogIndex/Term mismatch), decrement nextIndex and retry
3. Eventually finding the point of agreement and sending all missing entries
4. New leader *never deletes its own entries* — only overwrites followers' uncommitted entries

### Raft Leader Election Pseudocode

```
# Follower logic
def on_timeout():
    current_term += 1
    state = CANDIDATE
    voted_for = self.id
    votes_received = {self.id}

    for peer in all_peers:
        send RequestVote(
            term=current_term,
            candidateId=self.id,
            lastLogIndex=len(log) - 1,
            lastLogTerm=log[-1].term if log else 0
        ) to peer

# Candidate logic on receiving vote response
def on_vote_response(term, voteGranted):
    if term > current_term:
        current_term = term
        state = FOLLOWER
        return

    if state != CANDIDATE:
        return

    if voteGranted:
        votes_received.add(sender)

    if len(votes_received) > len(all_nodes) / 2:
        state = LEADER
        become_leader()

# Voter logic on receiving RequestVote
def on_request_vote(term, candidateId, lastLogIndex, lastLogTerm):
    if term > current_term:
        current_term = term
        state = FOLLOWER
        voted_for = None

    log_ok = (lastLogTerm > log[-1].term) or \
              (lastLogTerm == log[-1].term and lastLogIndex >= len(log) - 1)

    if term >= current_term and \
       (voted_for is None or voted_for == candidateId) and \
       log_ok:
        voted_for = candidateId
        reset_election_timer()
        return VoteResponse(term=current_term, voteGranted=True)
    else:
        return VoteResponse(term=current_term, voteGranted=False)

# Leader logic
def become_leader():
    next_index = {peer: len(log) for peer in all_peers}
    match_index = {peer: 0 for peer in all_peers}
    send_heartbeats()  # immediately assert leadership

def send_heartbeats():
    for peer in all_peers:
        send AppendEntries(
            term=current_term,
            leaderId=self.id,
            prevLogIndex=next_index[peer] - 1,
            prevLogTerm=log[next_index[peer]-1].term,
            entries=log[next_index[peer]:],
            leaderCommit=commit_index
        ) to peer
```

---

## 7. ZooKeeper and ZAB (ZooKeeper Atomic Broadcast)

ZooKeeper is a coordination service used by Hadoop, Kafka, HBase, and many other distributed systems. It provides a hierarchical key-value store (like a filesystem tree) with watches (get notified when a value changes), ephemeral nodes (deleted when the client disconnects), and sequential nodes (auto-numbered).

Under the hood, ZooKeeper uses **ZAB (ZooKeeper Atomic Broadcast)**, which is similar to Raft but predates it. ZAB also has a leader/follower model with two phases:

- **Recovery/Leader Election**: Like Raft's leader election with log reconciliation
- **Broadcast**: Like Raft's log replication — leader broadcasts transactions, commits when a majority acknowledge

Key difference from Raft: ZAB separates the "epoch" number (term) from the transaction counter. A transaction ID is `(epoch, counter)`, and the counter resets when a new leader takes over. This makes ZAB's log slightly more complex to reason about than Raft's.

### ZooKeeper Use Cases in Practice

```
Distributed Lock Using ZooKeeper:

1. Client A creates ephemeral sequential node: /locks/resource-0001
2. Client B creates ephemeral sequential node: /locks/resource-0002
3. Client C creates ephemeral sequential node: /locks/resource-0003

4. Each client checks: am I the lowest-numbered node?
   Client A: yes -> I have the lock
   Client B: no  -> watch /locks/resource-0001 (the one before me)
   Client C: no  -> watch /locks/resource-0002

5. Client A finishes and deletes /locks/resource-0001
6. ZooKeeper notifies Client B (it was watching 0001)
7. Client B checks: am I now the lowest? yes -> I have the lock

If Client A crashes: ephemeral node deleted automatically -> no deadlock!
```

---

## 8. etcd — Raft-Based, Kubernetes' Brain

etcd is a distributed key-value store built on Raft. It is the sole source of truth for all Kubernetes cluster state: pods, services, deployments, secrets, config maps, namespaces — everything lives in etcd.

### How etcd Stores Kubernetes State

```
etcd KEY-VALUE STRUCTURE (simplified):

/registry/pods/default/nginx-pod-1          -> {spec: ..., status: running}
/registry/pods/default/redis-pod-2          -> {spec: ..., status: pending}
/registry/services/default/my-service       -> {spec: ..., clusterIP: 10.0.0.5}
/registry/deployments/default/my-deploy     -> {spec: replicas: 3, ...}
/registry/nodes/worker-1                    -> {status: Ready, capacity: ...}
/registry/secrets/default/db-password       -> {data: <encrypted>}
```

Every change to cluster state goes through etcd's Raft consensus. When you run `kubectl apply`, the API server writes to etcd. Every other control plane component (scheduler, controller manager) watches etcd for changes and reacts.

### etcd Cluster Size Recommendations

| Cluster Size | Fault Tolerance | Notes                              |
|:-------------|:----------------|:-----------------------------------|
| 1 node       | 0 failures      | Dev only, no HA                    |
| 3 nodes      | 1 failure       | Minimum production setup           |
| 5 nodes      | 2 failures      | Standard production                |
| 7 nodes      | 3 failures      | Large/critical clusters            |
| 9+ nodes     | Not recommended | Write latency increases too much   |

More nodes = more Raft overhead. Beyond 7 nodes, the cost of majority agreement on writes outweighs the fault tolerance benefit.

### etcd Performance Characteristics

- Typical write latency: 1-10ms on local network
- Typical throughput: 1,000-10,000 writes/second
- Critical bottleneck: disk fsync. etcd calls fsync on every log entry before acknowledging. SSDs are mandatory in production.
- etcd has a default storage quota of 2GB. Kubernetes operators must monitor this.

---

## 9. Byzantine Fault Tolerance (BFT) and PBFT

### When Do You Need BFT?

For internal systems (databases, Kubernetes, Kafka), you assume nodes are broken but not malicious. Operators control all nodes. Crash-fault tolerance is sufficient.

For blockchain and open systems where participants are untrusted strangers, any node could be an attacker. You need Byzantine Fault Tolerance.

### PBFT (Practical Byzantine Fault Tolerance)

PBFT (Castro and Liskov, 1999) was the first practical BFT algorithm. It requires `3f + 1` nodes to tolerate `f` Byzantine nodes. Its protocol has three phases:

```
PBFT PHASES (for f=1, need 4 nodes):

CLIENT          PRIMARY        REPLICA 1     REPLICA 2     REPLICA 3
   |                |               |             |             |
   |--- REQUEST --->|               |             |             |
   |                |               |             |             |
   |         [PRE-PREPARE]          |             |             |
   |                |--- PRE-PREPARE(m) --------->|             |
   |                |--- PRE-PREPARE(m) -----------|----------->|
   |                |               |             |             |
   |    [PREPARE -- all replicas broadcast to each other]
   |                |<-- PREPARE ---|             |             |
   |                |<-- PREPARE ---|-------------|             |
   |                |--- PREPARE -->|             |             |
   |                |--- PREPARE ---|-------------|------------>|
   |         (2f+1 matching PREPARE messages = prepared)
   |                |               |             |             |
   |    [COMMIT -- all replicas broadcast to each other]
   |                |--- COMMIT --->|             |             |
   |                |--- COMMIT ----|------------>|             |
   |                |--- COMMIT ----|-------------|------------>|
   |         (2f+1 matching COMMIT messages = committed)
   |                |               |             |             |
   |<-- REPLY ------|               |             |             |
   |<-- REPLY ------|-----------REPLY             |             |
   (client accepts when it sees f+1 matching replies)
```

### PBFT Message Complexity

PBFT requires `O(n^2)` messages per consensus round (every replica broadcasts to every other replica). With 100 nodes tolerating 33 Byzantine nodes: 100 x 100 = 10,000 messages per operation. This limits PBFT to small networks of tens of nodes.

### Blockchain Consensus

Blockchain systems use different BFT-derived algorithms:

| System      | Algorithm               | Notes                                      |
|:------------|:------------------------|:-------------------------------------------|
| Bitcoin     | Proof of Work           | Probabilistic finality, energy intensive   |
| Ethereum    | Proof of Stake (Casper) | Validators stake ETH as economic guarantee |
| Hyperledger | PBFT variant            | Permissioned, fast finality                |
| Tendermint  | BFT + PoS               | Used in Cosmos, deterministic finality     |
| Solana      | Proof of History + PoS  | High throughput, centralized validators    |

---

## 10. Unresolved Problems

### Performance Under High Churn

Raft and Paxos assume a relatively stable leader. When nodes fail frequently (high churn), elections happen constantly, and during elections no new writes are accepted. Cloud environments with aggressive autoscaling, spot instances, or hardware that fails regularly can trigger this.

Mitigation strategies: Use large majority quorums, careful timeout tuning, avoid placing coordination services on preemptible nodes.

### Geo-Distributed Consensus Latency

If you run a 3-node Raft cluster across three continents (US, Europe, Asia), every write requires a round trip to at least 2 nodes. US-to-Europe latency is ~80ms. So every write waits 80ms minimum. For transactional databases, this is brutal.

```
SINGLE REGION (3 nodes):
  Write -> Local ACK -> Commit
  Latency: 1-5ms

MULTI-REGION (3 nodes, US/EU/ASIA):
  Write -> EU ACK (80ms) -> Commit
  Latency: 80ms+ per write

SOLUTION -- LEADERLESS (Flexible Paxos):
  Instead of requiring ALL quorums to have majority of the SAME nodes,
  allow read and write quorums that together overlap by at least 1 node.
  Place read quorums near users, write quorums where latency is tolerable.
```

### Membership Changes

Adding or removing nodes from a consensus group without downtime is hard. Naive approach: bring cluster to a halt, change config, restart. Raft's "joint consensus" approach allows membership changes while the cluster is running, but the implementation is tricky. etcd currently uses single-server membership changes (one node at a time) to avoid the joint consensus complexity.

---

## 11. Google Spanner — Paxos at Global Scale with TrueTime

Spanner is Google's globally-distributed relational database. It runs Paxos across geographic regions to achieve global consistency. Two key innovations make it work:

### Paxos Groups

Each shard (subset of data) has its own Paxos group. A Paxos group typically has 5 replicas spread across 5 data centers in 2-3 regions. Writes go through that shard's Paxos leader. Reads can be served locally if the replica is up to date.

### TrueTime API

The fundamental challenge of global consensus is that you cannot order events across nodes without a shared clock, and network time sync (NTP) is only accurate to milliseconds. Spanner solves this with **TrueTime** — Google's GPS- and atomic-clock-based time service that gives every machine a time interval `[earliest, latest]` with a maximum uncertainty of ~7ms (usually ~1-4ms).

```
TrueTime API:
  TT.now()    -> TimeInterval{earliest, latest}
  TT.after(t) -> true if t has definitely passed
  TT.before(t)-> true if t has definitely not arrived

Spanner uses TrueTime to assign globally meaningful timestamps:
  - When committing a transaction, wait until TT.after(commit_timestamp)
    This ensures the commit timestamp is in the past for everyone
  - Read at timestamp T -> consistent snapshot of all committed data before T
  - External consistency: if transaction T1 commits before T2 starts,
    then timestamp(T1) < timestamp(T2) -- always

TIMESTAMP WAIT:
  After getting commit timestamp s:
    wait until TT.after(s)  <- ensure no future transaction gets a lower timestamp
    then commit
  This wait is usually 7-14ms (2 * max clock uncertainty)
```

### Spanner Performance

- Write latency within a region: ~5ms (Paxos within single data center)
- Write latency across regions: 50-150ms (Paxos across continents)
- Read latency with stale reads: near zero (local replica)
- Read latency for strong reads: same as write (must ensure up-to-date)

---

## 12. Quick Reference Tables

### Algorithm Comparison

| Algorithm   | Failure Model | Min Nodes (f failures) | Message Complexity | Understandability | Used In                  |
|:------------|:--------------|:----------------------:|:------------------:|:-----------------:|:-------------------------|
| Basic Paxos | Crash         | 2f+1                   | O(n)               | Low               | Chubby (Google)          |
| Multi-Paxos | Crash         | 2f+1                   | O(n)               | Medium            | Megastore (Google)       |
| Raft        | Crash         | 2f+1                   | O(n)               | High              | etcd, CockroachDB, TiKV  |
| ZAB         | Crash         | 2f+1                   | O(n)               | Medium            | ZooKeeper                |
| PBFT        | Byzantine     | 3f+1                   | O(n^2)             | Low               | Hyperledger              |
| Tendermint  | Byzantine     | 3f+1                   | O(n^2)             | Medium            | Cosmos, Celestia         |

### When to Use What

| Situation                              | Recommendation                        |
|:---------------------------------------|:--------------------------------------|
| Internal distributed database          | Raft (etcd, CockroachDB)              |
| Coordination service                   | ZooKeeper or etcd                     |
| Simple replicated log, Kubernetes      | etcd                                  |
| Multi-region global database           | Spanner or CockroachDB (Raft + MVCC)  |
| Blockchain / untrusted participants    | PBFT, Tendermint, or PoS              |
| Need simplest implementation           | Raft                                  |
| Need to understand existing system     | Learn Paxos after Raft                |

### Latency Impact by Deployment

| Deployment                  | Typical Consensus Latency | Notes                             |
|:----------------------------|:--------------------------|:----------------------------------|
| Single data center          | 1-5ms                     | Network round trip ~0.5ms         |
| Single region, multi-AZ     | 2-10ms                    | ~2ms between AZs                  |
| Multi-region (US only)      | 30-80ms                   | Cross-country RTT ~40ms           |
| Multi-region (US + Europe)  | 80-180ms                  | Transatlantic RTT ~80ms           |
| Global (3 continents)       | 150-250ms                 | Only acceptable with async paths  |

---

## Agent Discussion

*A series of conversations between Junior Engineer (JE) and Senior Engineer (SE)*

---

**JE**: I keep hearing "consensus" and "distributed consensus" used interchangeably. Are they the same thing?

**SE**: Mostly yes, but with a distinction. Consensus in general is any process where a group reaches agreement. Distributed consensus is specifically about machines agreeing over an unreliable network. The hard part is the network — if it were reliable, you could just pick one node as the "truth" and be done. But networks drop packets, servers crash, and you cannot distinguish a slow network from a dead server, so you need an algorithm that handles all of that gracefully.

---

**JE**: Why do we need a majority? Why not just require ALL nodes to agree?

**SE**: Because if you require unanimous agreement, a single unavailable node stops all progress. Imagine a 5-node cluster where node 5 is slow due to a garbage collection pause. With unanimous requirement, nothing commits for 10 seconds. With majority (3-of-5), you just proceed without node 5 and catch it up when it returns. The tradeoff is that majority means up to `f` nodes can be behind, but since the majority that agreed on entry N will overlap with any future majority, committed entries are never lost. It is a beautiful property — availability without sacrificing safety.

---

**JE**: What happens if two nodes simultaneously think they are the leader in Raft? Is that a split-brain scenario?

**SE**: Great question — this is a common concern. In Raft, two leaders from different terms can exist briefly. But the old leader will quickly discover it is stale because its AppendEntries will be rejected by nodes that already voted for the new leader (who has a higher term). When the old leader sees a rejection with a higher term, it immediately steps down to follower. The important safety guarantee is that only ONE leader can commit entries in a given term, because committing requires a majority of nodes, and two leaders from the same term cannot both reach a majority. So split-brain is self-healing in Raft — you might have a brief period of two leaders, but they cannot BOTH make progress.

---

**JE**: So etcd is Raft. Does that mean every kubectl command goes through Raft consensus?

**SE**: Yes, every write does. When you `kubectl apply -f deployment.yaml`, the API server translates that into a write to etcd, which goes through Raft. The etcd leader appends the entry to its log, sends AppendEntries to followers, waits for a majority to acknowledge, commits, and then responds to the API server. Only after that does kubectl return success. Reads in Kubernetes are more nuanced — most are served from the API server's watch cache (an in-memory cache of etcd state), not directly from etcd, to avoid overloading the consensus system with read traffic.

---

**JE**: Why do people say Paxos is so hard to implement? Raft seems equally complex from the pseudocode.

**SE**: Raft is intentionally complete. The paper specifies leader election, log replication, membership changes, log compaction (snapshots), and client interaction. Paxos papers historically specified only the core consensus mechanism and left everything else as an "exercise for the reader." Multi-Paxos, leader election, log gaps (Paxos can have holes in the log — Raft cannot), handling disk failures, reading committed values as a new leader... none of this was fully specified. Every implementation team had to figure it out independently. The Google Chubby paper explicitly says their Paxos implementation diverges significantly from the paper. Raft made all of those design decisions explicit, which is why it became dominant for new implementations.

---

**JE**: If Raft requires 150ms-300ms election timeouts, does that mean writes are blocked for up to 300ms after a leader failure?

**SE**: Actually longer than that. After a leader dies: followers wait up to their timeout (up to 300ms) before becoming candidates, then there is a round trip for vote solicitation (~1ms in the same data center), then the winner needs to establish itself. So you might see 300-500ms of unavailability after a leader failure. In etcd documentation, they recommend setting election timeout to 10x the heartbeat interval (typically 1 second election timeout, 100ms heartbeat) for production. After a leader dies, you realistically see 1-2 seconds of write unavailability. This is usually fine for infrastructure coordination (Kubernetes can tolerate a few seconds without updates), but would be unacceptable for a high-frequency trading system.

---

**JE**: When should I use ZooKeeper instead of etcd?

**SE**: These days, etcd is preferred for new systems. ZooKeeper was the standard for about 2010-2018, and a lot of big data ecosystem tools (Kafka, HBase, old Hadoop) are tightly coupled to it. etcd has a cleaner API (gRPC instead of a custom binary protocol), better Kubernetes integration, and Raft is arguably easier to reason about than ZAB. If you are building a new system that needs coordination and you are not in the Hadoop/Kafka ecosystem, use etcd. If you are operating Kafka, you are already using ZooKeeper — though Kafka has been moving away from ZooKeeper dependency with KRaft (Kafka Raft Metadata) since Kafka 3.x.

---

**JE**: You mentioned Google Spanner uses TrueTime to wait out clock uncertainty. Isn't 7ms of waiting on every commit really expensive?

**SE**: It is a non-trivial cost, yes. But consider what it buys you: external consistency at planetary scale, meaning transactions are globally ordered in a way that is consistent with real-world causality. No other system offers this without TrueTime or similar hardware. Google's own measurements show this adds 7-14ms to commit latency, which for most applications (analytics, CRM, inventory) is invisible. If you need microsecond-level global consistency — high-frequency trading on a global exchange — Spanner is not the right tool. For everything else, 7ms extra latency for cross-continent strong consistency is an incredible engineering achievement. The alternative is a coordination overhead orders of magnitude worse.

---

**JE**: Can Raft handle read requests from followers, or do all reads have to go to the leader?

**SE**: By default, all reads should go to the leader to ensure linearizability (you always read the latest committed value). But this is expensive — all traffic goes to one node. There are two common optimizations: First, **lease reads** — the leader grants itself a lease (typically shorter than the minimum election timeout) during which it is guaranteed to still be the leader. It can serve reads locally without a round trip during the lease. Second, **stale reads** — allow followers to serve reads that might be slightly behind the leader (acceptable for many read-heavy workloads). CockroachDB and TiKV both implement lease-based reads for performance. For consistency-critical reads (checking balance before debit), you always read from the leader or use a read quorum.

---

**JE**: What is "log compaction" in Raft? The log would grow forever otherwise?

**SE**: Exactly — you cannot keep every log entry since the beginning of time. Log compaction means periodically taking a **snapshot** of the state machine's current state, saving it to disk, and discarding all log entries before that snapshot. When a new node joins or a crashed node restarts, instead of replaying the entire log from the beginning, it loads the latest snapshot and then replays only the recent log entries after the snapshot point. In etcd, compaction is configurable and happens automatically. In a Kubernetes cluster, etcd might accumulate tens of thousands of log entries per hour — without compaction, startup time after a crash would be hours. With compaction, it is seconds.

---

**JE**: Byzantine fault tolerance sounds important. Why don't databases like PostgreSQL or MySQL use it?

**SE**: Because they do not need it. BFT assumes that nodes might be actively malicious — sending fake data, lying about their state. In a database cluster, all nodes are operated by the same organization, configured by the same team, running the same software. If a node sends fake data, something is terribly wrong beyond what an algorithm can fix — you have a compromised machine or a catastrophic bug. The response to that is incident response and system isolation, not BFT. BFT is for scenarios where you cannot trust all participants: blockchain networks where anyone can join, multi-party computation where each party has conflicting interests, or systems that need to function correctly even if some servers are compromised by attackers. BFT's n-squared message complexity makes it impractical for large clusters anyway — it is typically limited to tens of nodes, not hundreds.

---

**JE**: I have been reading about Flexible Paxos. What is that?

**SE**: Flexible Paxos (Heidi Howard, 2016) is a generalization that relaxes the requirement that all quorums must be majority quorums. Standard Paxos and Raft require majority for both reads and writes — you need floor(n/2) + 1 nodes in every quorum. Flexible Paxos observes that you only need read and write quorums to *overlap* — they do not both need to be majorities. For example, in a 5-node system you could have: write quorum = 4 nodes (high durability), read quorum = 2 nodes (low latency reads). Or: write quorum = 2 nodes (fast writes), read quorum = 4 nodes (expensive but safe reads). This is useful for geo-distribution: put your write quorum in one region (low write latency), allow reads from nearby replicas (low read latency). It trades off durability against latency in a more flexible way than standard Paxos allows.

---

**JE**: What actually happens during a network partition in a Raft cluster?

**SE**: Classic scenario: 5-node cluster, network splits into a group of 2 and a group of 3. Let's say the old leader is in the group of 2. The group of 3 will time out waiting for the leader's heartbeats, elect a new leader from among their 3 nodes (they have a majority), and begin accepting writes. The old leader in the group of 2 is still sending heartbeats to its 2 followers, still thinks it is leader — but it cannot commit any writes because it cannot reach a majority. So writes to the "old" leader hang (or timeout on the client). After the partition heals, the old leader discovers the new leader has a higher term, steps down, and its uncommitted entries (if any) are overwritten by the new leader's log. Clients connected to the old leader experience timeouts during the partition. This is the CP tradeoff: during a partition, the minority partition is unavailable for writes.

---

**JE**: How does adding a new node to an etcd cluster work without downtime?

**SE**: Carefully. You use the etcd API to tell the cluster "I am adding a new member." The cluster adds this to its configuration (which itself goes through Raft consensus — the config change is a log entry). The new member starts and is initially a non-voting learner, meaning it receives all log entries but does not participate in quorums yet. Once it has caught up to within a configurable lag of the leader, it is promoted to a full voting member. The key constraint: only add or remove one node at a time. If you try to add two nodes at once, you might accidentally change the majority size in a way that makes the cluster unable to commit anything. etcd enforces single-member changes to prevent this.

---

**JE**: What is the CRDT approach and is it related to consensus?

**SE**: CRDTs (Conflict-free Replicated Data Types) are a completely different approach to distributed agreement. Instead of running a consensus protocol (which blocks writes during elections), CRDTs use mathematical data structures that are guaranteed to converge to the same value when merged, regardless of order. Think of a counter that only ever increments — every node keeps its own count, and the "true" value is the sum. No consensus needed. CRDTs work great for shopping carts, counters, collaborative text editing (like in Google Docs), and eventually-consistent social feeds. They do NOT work for scenarios requiring strict ordering (bank balances, inventory counts below zero). So CRDTs trade consistency guarantees for availability — the opposite of Raft. Systems like Riak and many collaborative editing tools use CRDTs; systems like CockroachDB and etcd use Raft. Choose based on your consistency requirements.

---

**JE**: One last question — if I am designing a new distributed database from scratch, should I implement Raft myself or use an existing library?

**SE**: Use an existing library, almost certainly. TiKV (the storage engine behind TiDB and CockroachDB) open-sourced their battle-hardened Raft implementation. The Raft paper lists 43 subtle implementation details that must be correct for safety. Getting leader election right, handling log compaction, implementing membership changes, and dealing with disk failures under all interleavings takes years of engineering and testing. Unless consensus is literally your company's core product, you should use etcd, CockroachDB, or an existing Raft library. The companies that build these things — Cockroach Labs, PingCAP, HashiCorp — run Jepsen tests (a distributed systems fault injection framework) against their implementations and still find bugs. Implementing Raft from a pseudocode sketch for a production system is how you get data corruption incidents at 3am.

---

## Top 10 Interview Questions

### Q1: What is the difference between Paxos and Raft?

**Answer**: Both solve the same problem — crash-fault-tolerant consensus for a replicated log — and are provably equivalent in power. The key difference is design philosophy and understandability.

Paxos (Lamport, 1989/1998) specifies the core consensus mechanism but leaves many implementation details unspecified: how to elect a leader, how to handle log gaps, how membership changes work. Every real Paxos implementation diverges from the theory. Multi-Paxos (the practical version with a stable leader) is barely documented.

Raft (Ongaro, 2014) was specifically designed to be understandable. It decomposes the problem into leader election (randomized timeouts), log replication (leader-only writes, consistency check), and safety (voting restriction ensures new leaders have all committed entries). The Raft paper specifies all these components, including log compaction, membership changes, and client interaction. Consequently, Raft has become the dominant choice for new implementations (etcd, CockroachDB, TiKV, Consul, Vault).

Performance characteristics are roughly equivalent with proper implementation. The meaningful choice is: use Raft for new systems, understand Paxos to work with existing systems like Google's Chubby or Megastore.

---

### Q2: How does leader election work in Raft, and what prevents split votes?

**Answer**: Raft uses randomized election timeouts to prevent split votes. Each follower waits a random duration (typically 150ms to 300ms) for a heartbeat from the leader. If no heartbeat arrives before the timeout, the follower becomes a candidate, increments its term, votes for itself, and sends RequestVote RPCs to all peers.

A node grants a vote if: (1) it has not voted in this term yet, and (2) the candidate's log is at least as up-to-date as its own (comparing the term and index of the last log entry). If a candidate receives votes from a majority, it becomes the leader and immediately sends heartbeats.

Split votes happen when multiple candidates start elections simultaneously. The randomized timeout makes this unlikely — one node almost always fires first, wins the election, and resets other nodes' timers via heartbeats before they time out. If a split vote does occur, all candidates time out after their election timeout, increment the term, and start fresh elections with new random timeouts. The probability of repeated split votes decreases exponentially.

---

### Q3: What is the CAP theorem and how does it apply to consensus algorithms like Raft?

**Answer**: CAP theorem (Brewer, 2000; proven by Gilbert and Lynch, 2002) states that a distributed system can guarantee at most two of: Consistency (every read sees the most recent write), Availability (every request receives a response, not an error), and Partition Tolerance (the system continues to function despite network partitions).

Since network partitions are a reality of any distributed system, the practical choice is between CP (consistency + partition tolerance) and AP (availability + partition tolerance).

Consensus algorithms like Raft choose CP. During a network partition, the minority partition stops accepting writes (sacrifices availability) rather than risk returning stale data or making conflicting decisions on both sides. A 5-node Raft cluster that splits 2-3 will have the 3-node side continue normally and the 2-node side become unavailable for writes.

This is the correct tradeoff for databases, coordination services, and any system where inconsistency would cause data corruption (e.g., overselling inventory, double-spending). Systems that choose AP (like Cassandra in certain configurations, DynamoDB with eventual consistency) allow writes during partitions and reconcile conflicts later — appropriate for shopping carts, DNS, social media likes, but not bank balances.

---

### Q4: Explain how etcd is used in Kubernetes and what happens if etcd goes down.

**Answer**: etcd is Kubernetes' sole persistent data store. All cluster state — pod definitions, service specs, deployments, secrets, config maps, node registration, and the API server's watch notifications — is stored in etcd. The API server is the only component that reads and writes to etcd directly; other components (scheduler, controller manager, kubelet) interact with the API server.

When a change is made (via kubectl apply, an autoscaler, a controller reconciling state), the API server translates it to etcd key-value operations. etcd runs Raft consensus across typically 3 or 5 replicas, requiring a majority to be available for writes.

If etcd goes down: the Kubernetes API server becomes read-only (or fully unavailable, depending on the implementation). Existing pods continue running — kubelet on each node keeps them alive. But no new pods can be scheduled, no existing pods can be rescheduled if they fail, and no deployments, services, or config changes take effect. The cluster essentially freezes in its current state. Recovery requires restoring etcd from a snapshot backup (etcd snapshots should be taken regularly and stored in durable storage like S3). This is why production Kubernetes setups run 5-node etcd clusters with automated backups every 30 minutes and monitoring for etcd storage quota (default 2GB).

---

### Q5: What is the Two Generals Problem and why is it relevant to distributed systems?

**Answer**: The Two Generals Problem demonstrates that it is impossible to achieve certainty about shared state over an unreliable communication channel in finite message exchanges. Two armies need to coordinate an attack, but their messengers can be captured. No finite sequence of confirmations gives both generals certainty the other received the last message.

The practical implication: distributed systems cannot achieve perfect consistency guarantees over unreliable networks with finite operations. This is related to (but distinct from) the FLP impossibility theorem, which proves that in a fully asynchronous system, no consensus algorithm can guarantee both safety and liveness in the presence of even one crash failure.

Engineers work around this by: (1) assuming partial synchrony — messages will arrive within some unknown but finite time bound — allowing timeouts; (2) accepting probabilistic guarantees rather than absolute certainty; (3) designing for eventual consistency where acceptable; and (4) using majority quorums which provide strong guarantees without requiring unanimity. TCP's three-way handshake is the canonical practical approximation — not theoretically perfect, but sufficient for reliable data transfer in practice.

---

### Q6: What is Byzantine Fault Tolerance and when should you use it?

**Answer**: Byzantine Fault Tolerance (BFT) handles scenarios where nodes may behave arbitrarily — sending conflicting messages to different peers, lying about their state, or selectively dropping messages to cause harm. This contrasts with crash fault tolerance, which only handles nodes that stop responding.

To tolerate `f` Byzantine nodes, you need `3f + 1` total nodes (versus `2f + 1` for crash faults). The extra `f` nodes account for Byzantine nodes that actively try to mislead honest nodes. The most well-known BFT algorithm is PBFT (Practical Byzantine Fault Tolerance), but it requires O(n^2) messages per round, limiting it to small networks of tens of nodes.

Use BFT when: Participants are mutually untrusted strangers (blockchain, multi-party computation), the system must function correctly even if some servers are compromised by attackers, or there are regulatory or security requirements for Byzantine resilience.

Do NOT use BFT when: All nodes are operated by the same organization (databases, Kubernetes, microservices), nodes are trusted but hardware or software may be buggy (use crash fault tolerance instead), or you need high throughput with many nodes (BFT's message complexity kills performance at scale). Standard databases and coordination services (etcd, ZooKeeper) correctly use crash fault tolerance.

---

### Q7: How does Google Spanner achieve global consistency with TrueTime?

**Answer**: Spanner (2012) is Google's globally-distributed relational database that provides external consistency — a stronger guarantee than linearizability, ensuring that if transaction T1 commits before T2 starts (in real-world time), then T1's timestamp is lower than T2's.

The challenge: distributed systems cannot assume a global clock. NTP synchronization has millisecond-level uncertainty. If two transactions get timestamps from different servers and the clocks disagree by 5ms, the ordering might be wrong.

Spanner's solution is **TrueTime** — a Google-built API backed by GPS receivers and atomic clocks in every data center. TrueTime returns a time interval `[earliest, latest]` with a bounded uncertainty (typically 1-7ms). The API guarantees the true current time falls within this interval.

The commit protocol: when a transaction wants to commit with timestamp `s`, Spanner waits until `TrueTime.after(s)` returns true (meaning `s` is definitely in the past for all clocks globally), then commits. This "commit wait" costs 7-14ms on average but guarantees that any future transaction starting after this commit will see a TrueTime interval entirely after `s` — making the ordering unambiguous.

Without TrueTime (e.g., in CockroachDB), engineers use Hybrid Logical Clocks (HLC) which achieve similar ordering guarantees via causality tracking rather than physical time, at the cost of slightly weaker "real-time" ordering properties.

---

### Q8: What is a quorum, and how does changing quorum size affect availability vs. consistency?

**Answer**: A quorum is the minimum number of nodes that must agree for an operation to proceed. In standard Raft/Paxos with `n` nodes, the quorum is `floor(n/2) + 1` (a majority). The mathematics ensure any two quorums overlap in at least one node, which means you cannot have two conflicting committed values.

Changing quorum size is a direct tradeoff:

**Larger quorum (e.g., 4 of 5 nodes)**: Higher durability — the committed value survives even if 4 of 5 replicas fail before syncing. Higher consistency — fewer nodes can have a stale value. Lower availability — if 2 nodes are down, you cannot commit. Higher latency — must wait for 4 nodes to acknowledge.

**Smaller quorum (e.g., 2 of 5 nodes)**: Lower durability — if both acknowledging nodes fail before others sync, data is lost. Lower consistency — 3 nodes might be unaware of recent writes. Higher availability — can tolerate 3 node failures. Lower latency — need only 2 quick responses.

Flexible Paxos generalizes this by allowing separate read and write quorums that need not both be majorities, only requiring that read and write quorums always overlap. This enables interesting designs: fast writes (small write quorum) with safe reads (large read quorum), or the reverse.

For etcd/Kubernetes: standard majority quorum is used. For analytics systems that can tolerate slight staleness: smaller read quorums with larger write quorums can dramatically reduce read latency.

---

### Q9: Walk me through what happens step-by-step when a Raft leader crashes and a new leader is elected.

**Answer**: Timeline of events after leader crash in a 5-node cluster (A=leader, B, C, D, E=followers):

1. **Leader A crashes** (say at T=0ms). B, C, D, E stop receiving heartbeats.

2. **Election timeout fires** (T=150-300ms, depending on each node's random timeout). Say node C's timeout fires first at T=200ms. C increments its term from 3 to 4, transitions to CANDIDATE, votes for itself, sends RequestVote(term=4, lastLogIndex=50, lastLogTerm=3) to B, D, E.

3. **Vote solicitation** (T=201-202ms). B, D, E receive RequestVote. Each checks: have I voted in term 4? No. Is C's log at least as up-to-date as mine? C has lastLogIndex=50, lastLogTerm=3 — same as theirs. They grant votes and reset their election timers.

4. **C becomes leader** (T=202ms). C has 4 votes (itself + B, D, E) — a majority. C transitions to LEADER, initializes nextIndex for all peers, and immediately sends AppendEntries heartbeats with term=4.

5. **Log reconciliation** (T=202-210ms). C sends heartbeats. If any follower has uncommitted entries from term 3 that C does not have (because A may have sent them but crashed before C ack'd), C will overwrite those entries with its own log (which is authoritative as the new leader).

6. **Normal operation resumes** (T=210ms+). C begins accepting client writes, replicating log entries, committing with majority acknowledgments.

7. **Node A comes back** (whenever). A sends a message with term 3, which is rejected by other nodes (they are on term 4). A sees a response with term 4, updates its term, steps down to FOLLOWER, and begins syncing from C.

Total client-visible downtime: roughly 200-400ms in this example (time to election timeout + vote round trip + initial heartbeat).

---

### Q10: How would you design a system that requires global distributed consensus with low latency?

**Answer**: This is fundamentally hard because physics limits you — light takes 67ms to cross the continental US, so global round trips cannot be faster than ~130ms. The approach depends on what "global" and "low latency" mean:

**Strategy 1: Hierarchy of consensus groups**. Use a local Raft cluster per region (5ms latency) for most writes. Cross-region coordination only for transactions that span regions (rare, and can tolerate 80-150ms). This is what large-scale systems like global payment networks do — local transactions are fast, cross-border transactions are expensive.

**Strategy 2: Geo-aware quorums (Flexible Paxos)**. Place write quorums in one low-latency region. Place read replicas globally. Reads are local and fast. Writes are fast within the write region. Acceptable if you have a "home region" for write-heavy workloads.

**Strategy 3: Spanner-style with custom hardware**. Use GPS/atomic clock-based time (TrueTime) to assign globally consistent timestamps. Accept the 7-14ms commit wait. Serve reads from local replicas at near-zero latency. This is Google's approach and requires significant infrastructure investment.

**Strategy 4: CRDT-based eventual consistency**. If your data types support it (counters, sets, text), use CRDTs that converge without consensus. Zero coordination overhead, globally available, but no strong consistency. Correct for collaborative editing, social features, analytics.

**Key tradeoff statement for interviewers**: You cannot have global strong consistency AND low latency simultaneously — it is a physical impossibility. The best you can do is: strong consistency within a region (5-10ms), eventual consistency across regions, or Spanner's middle ground (strong consistency globally at 80-150ms write latency).

---

*End of Chapter 40: Consensus Algorithms*

*Next: Chapter 41 — Distributed Transactions and Two-Phase Commit*
