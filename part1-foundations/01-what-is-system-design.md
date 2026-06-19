# Part 1 — Foundations: What Is System Design?

> "System design is the art of making decisions under uncertainty, at scale, with incomplete information — and being right enough that millions of people can use what you built without it falling apart."
> — Every senior engineer who has been paged at 3am

---

## Table of Contents

1. [What IS System Design — The Real Definition](#1-what-is-system-design--the-real-definition)
2. [Why Every Engineer Must Learn This](#2-why-every-engineer-must-learn-this)
3. [The Vocabulary You Cannot Skip](#3-the-vocabulary-you-cannot-skip)
4. [Functional vs Non-Functional Requirements](#4-functional-vs-non-functional-requirements)
5. [The System Design Interview Framework](#5-the-system-design-interview-framework)
6. [Estimation Skills — Back-of-Envelope Calculations](#6-estimation-skills--back-of-envelope-calculations)
7. [High Level Design vs Low Level Design](#7-high-level-design-vs-low-level-design)
8. [SLAs, SLOs, and SLIs — Plain English](#8-slas-slos-and-slis--plain-english)
9. [10 Questions to Ask Before Designing Anything](#9-10-questions-to-ask-before-designing-anything)
10. [Common Beginner Mistakes in System Design Interviews](#10-common-beginner-mistakes-in-system-design-interviews)
11. [Agent Discussion — Deep Dive Q&A](#11-agent-discussion--deep-dive-qa)
12. [Top 10 Interview Questions with Full Answers](#12-top-10-interview-questions-with-full-answers)

---

## 1. What IS System Design — The Real Definition

### The Textbook Lie

Most textbooks will tell you system design is "the process of defining the architecture, components, modules, interfaces, and data for a system to satisfy specified requirements."

That is technically accurate, and almost completely useless.

Here is what system design actually is in practice:

**System design is the process of deciding HOW to build something so it works for real people, at real scale, without breaking, without losing data, and without costing a fortune to run.**

Let us make this concrete. Imagine you are a fresh engineer at Instagram in 2010. You have been asked to build the photo upload feature. A naive implementation might be:

1. User uploads photo
2. Save it to the server's local disk
3. Done

That works perfectly. For 100 users. Maybe even 10,000 users.

But Instagram hit 1 million users in 3 months. Then 10 million. Then 100 million. Suddenly that "save to local disk" decision is causing catastrophic failures. The single server's disk is full. If the server crashes, all photos are gone forever. If you need to show the photo on a different server, it is not there.

System design is the discipline of thinking through ALL of these problems BEFORE you start coding, and making intentional choices about how to handle them.

### The Real Analogy: Building a City vs Building a House

Think of building software like urban planning.

When you build a house, you care about: how many bedrooms, what color paint, where the kitchen goes. That is regular software engineering — making a thing that works.

When you design a city, you must think about:
- **Roads** — how do people move around? What happens when too many people try to use the same road? (Traffic = your API rate limits, load balancing)
- **Water pipes** — how does water get to every house? What if a pipe bursts? (Reliability, redundancy)
- **Power grid** — what if a power station goes down? Do people in other neighborhoods still have power? (Fault isolation, availability)
- **Emergency services** — how fast can an ambulance reach any house? (Latency)
- **Growth** — if the population doubles, can the city handle it? (Scalability)
- **Zoning** — where do factories go vs. homes? (Service separation, microservices)

System design is city planning for software. You are not building one house — you are building the infrastructure that millions of houses will depend on.

### What Makes System Design Different from Regular Coding

| Regular Coding | System Design |
|----------------|---------------|
| Makes ONE thing work | Makes ONE thing work for MILLIONS of people simultaneously |
| Correctness is the goal | Correctness + Speed + Reliability + Cost are all goals |
| You write the code | You decide WHAT gets written and WHY |
| Bugs affect one user at a time | Bugs can affect 100 million users simultaneously |
| You can fix it quickly | A bad design decision can take years to undo |
| Tests catch problems | You must anticipate problems that have never happened yet |

### The Real Skill System Design Teaches You

The actual skill is **decision-making under constraints**.

Every system design problem is really asking: given that you cannot have everything (you cannot have infinite speed, infinite storage, zero cost, perfect reliability, all at once — pick your trade-offs wisely), what will you sacrifice and what will you protect?

Netflix chose to cache content at the edges of the internet (near users) to reduce latency. This costs more money (more servers, more copies of data), but they decided low latency was worth the price.

WhatsApp chose to use a tiny engineering team (50 engineers for 450 million users in 2014) by picking extremely reliable, battle-tested technology instead of chasing new trends. They chose operational simplicity over cutting-edge features.

Google chose to build their own hardware, their own operating system, their own networking infrastructure — accepting massive upfront cost to gain control over every layer of their stack.

These are system design decisions. They are not about which algorithm to use. They are about which priorities matter most for your specific situation.

---

## 2. Why Every Engineer Must Learn This

### The Career Reality

Let us be blunt about what happens to engineers who do not understand system design:

**Junior engineers** who lack system design knowledge write code that works perfectly in testing but falls apart in production. They become the developer whose feature "works on my machine" but causes server crashes when real users try it. They get stuck at the junior level for years, unable to explain why their code needs to change.

**Mid-level engineers** who lack system design knowledge hit a wall. Promotions to senior require you to think beyond your individual feature. You need to own entire systems, design new ones, guide more junior engineers. Without system design fluency, you cannot do this.

**Senior engineers** who do not deeply understand system design become "CRUD developers" — very good at building the same type of thing over and over, but unable to architect new solutions. They are not who gets called when the system is struggling.

**The interview reality**: At every company above a certain size (FAANG, but also Stripe, Airbnb, Shopify, Databricks, and hundreds more), system design interviews are MANDATORY for senior+ roles. They are often weighted more than coding interviews at this level.

### What System Design Signals to an Interviewer

When you walk into a system design interview, the interviewer is not just testing whether you know about databases. They are evaluating:

1. **Do you think before you build?** (Or do you just start coding immediately with no plan?)
2. **Can you handle ambiguity?** (Real requirements are always vague)
3. **Do you understand trade-offs?** (There is no perfect solution — do you know what you are sacrificing?)
4. **Can you communicate technical ideas clearly?** (You will work with other engineers, PMs, executives)
5. **Do you have production experience in your thinking?** (Have you actually operated systems at scale, or only read about it?)
6. **Can you prioritize?** (With limited time and resources, what do you build first?)

### Real Impact: Why This Knowledge Matters Beyond Interviews

In 2012, Amazon's engineering team calculated that every 100ms of latency cost them 1% in sales. For a company doing hundreds of billions in revenue, that is a staggering amount of money. System design decisions directly impact business outcomes.

In 2016, GitLab accidentally deleted their production database. One engineer ran a database deletion command on the wrong server. Their backup system had not been tested in years and was not actually working. They lost 6 hours of production data and had 18 hours of downtime. Their CTO live-streamed the recovery on YouTube. This was a system design failure — specifically a failure to design proper backup and recovery systems.

In 2021, Facebook had a 6-hour outage that cost them approximately $100 million in lost revenue and impacted 3.5 billion users. The root cause was a misconfigured BGP (Border Gateway Protocol) update that disconnected their entire network from the internet — including the tools they would have used to fix the problem. This was a system design failure — they had not designed for the scenario where their own engineers could not reach their own systems.

These are not coding problems. They are system design problems. And understanding system design is what allows you to prevent, detect, and recover from them.

---

## 3. The Vocabulary You Cannot Skip

Before you can design systems, you need a shared language. Here are the most important terms, explained in plain English with real-world analogies.

### 3.1 Latency

**What it is:** The time it takes for one thing to happen. Specifically, the time between sending a request and receiving the first byte of the response.

**Real-world analogy:** Imagine ordering a pizza. Latency is the time from when you pick up the phone to when the pizza arrives at your door. You are waiting the entire time, doing nothing else.

**In tech:** When you click "Search" on Google, latency is the time from your click to when results start appearing on screen. Google's search latency is around 200-500ms. If it were 10 seconds, you would use a different search engine.

**Why it matters:** Humans perceive anything over 100ms as "slow." Studies show that 53% of mobile users abandon a site that takes more than 3 seconds to load. For financial trading systems, latency is measured in microseconds — a millisecond of extra latency can mean missing a trade.

**Common latency numbers every engineer should know:**

```
Action                          Approximate Latency
------------------------------------------------------
L1 cache reference              0.5 nanoseconds
L2 cache reference              7 nanoseconds
RAM reference                   100 nanoseconds
SSD read (random)               100 microseconds (0.1ms)
HDD read (random)               10 milliseconds
Network round trip (same DC)    0.5 milliseconds
Network round trip (US to EU)   150 milliseconds
Network round trip (US to AU)   300 milliseconds
```

These numbers matter when you are designing systems. Reading from SSD is 100x faster than reading from a traditional hard drive. Reading from RAM is 10,000x faster than reading from SSD. These gaps drive architectural decisions like caching.

### 3.2 Throughput

**What it is:** The number of operations a system can handle per unit of time. Usually measured as requests per second (RPS) or queries per second (QPS).

**Real-world analogy:** If latency is "how long does the pizza take to arrive," throughput is "how many pizzas can the restaurant deliver per hour." A restaurant might take 30 minutes per pizza (latency = 30 min) but have 20 delivery drivers, so they can deliver 40 pizzas per hour (throughput = 40/hour).

**In tech:** Twitter handles approximately 6,000 tweets per second on average, with peaks over 140,000 tweets per second during major events (like New Year's Eve or a World Cup final). This is their throughput requirement.

**The key insight:** Latency and throughput are related but separate. You can have low latency (fast individual requests) but low throughput (can only handle a few at a time). Or high throughput (handle thousands of requests) but high latency (each one takes a long time). Designing for both simultaneously is one of the central challenges of system design.

### 3.3 Bandwidth

**What it is:** The maximum amount of data that can be transferred through a connection per unit of time. Usually measured in bits per second (bps), megabits per second (Mbps), or gigabits per second (Gbps).

**Real-world analogy:** Bandwidth is the size of the pipe, not how fast the water moves. A fat pipe (high bandwidth) can carry more water simultaneously, but the speed of the water (latency) is a separate characteristic.

**In tech:** A data center might have a 10 Gbps network connection. If you need to transfer 1 TB of data, it will take at minimum: 1 TB / 10 Gbps = 8,000 seconds (about 2.2 hours), assuming you can use the full bandwidth. In practice you rarely get 100% utilization.

**Where it matters:** Netflix streams video. One HD stream requires about 5 Mbps. 4K requires 25 Mbps. If Netflix has 200 million simultaneous streamers, they need 200,000,000 × 5 Mbps = 1,000 Tbps of bandwidth just for HD. This is why Netflix builds infrastructure near internet exchange points and uses Content Delivery Networks (CDNs).

### 3.4 Availability

**What it is:** The percentage of time a system is operational and accessible. Usually expressed as a percentage like "99.9% availability."

**Real-world analogy:** Availability is like a store's open hours, but measured as a percentage of all time. A store open 24/7/365 has 100% availability. A store that is closed for 2 weeks a year for renovations has 96.2% availability.

**The "Nines" of Availability:**

```
Availability    Downtime per Year       Downtime per Month
------------------------------------------------------------
90%             36.5 days               72 hours
99%             3.65 days               7.2 hours
99.9%           8.77 hours              43.8 minutes
99.99%          52.6 minutes            4.4 minutes
99.999%         5.26 minutes            26.3 seconds
99.9999%        31.5 seconds            2.6 seconds
```

**Why this matters:** The difference between 99.9% ("three nines") and 99.99% ("four nines") availability sounds small — it is just 0.09%. But in terms of downtime, it is the difference between 8.77 hours of downtime per year and 52 minutes. For a payment processing system, 8 hours of downtime could mean millions in lost transactions and massive trust damage.

**Real examples:**
- AWS S3 guarantees 99.99% availability (four nines)
- Google Workspace guarantees 99.9% (three nines) for their standard tier
- AWS's major outage in December 2021 lasted about 5 hours — an availability of 99.94% for that month, below their SLA

### 3.5 Reliability

**What it is:** The probability that a system will perform its intended function correctly for a specified period of time.

**How it differs from availability:** A system can be "available" but not "reliable." Imagine a pizza tracker app that is always online (100% available) but shows completely wrong information about where your pizza is (0% reliable). Reliability is about doing the right thing, not just being online.

**Real-world analogy:** A calculator that is always on (available) but occasionally gives wrong answers (unreliable) is worse than useless — it is dangerous.

**In tech:** A banking transaction system might be available 99.99% of the time, but if 0.01% of transactions are processed incorrectly (money debited without being credited, or credited without being debited), the system is unreliable in a catastrophic way. Banks need both availability AND reliability.

**Common reliability patterns:**
- **Redundancy**: Have backup systems ready to take over
- **Replication**: Keep multiple copies of data
- **Checkpointing**: Save progress so you can resume from a known-good state
- **Circuit breakers**: Stop calling a failing service before it causes cascade failures

### 3.6 Scalability

**What it is:** A system's ability to handle growing amounts of work by adding resources.

**Real-world analogy:** Scalability is like a restaurant's ability to handle more customers. One approach: get a bigger kitchen and more tables in the same building (vertical scaling). Another approach: open more restaurant locations (horizontal scaling).

**Two types of scalability:**

**Vertical Scaling (Scale Up):** Make the single machine bigger/faster. Add more CPU, RAM, faster storage.

```
Before:                          After:
+------------------+             +------------------+
|  Server          |             |  BIGGER Server   |
|  4 CPU cores     |   =====>    |  32 CPU cores    |
|  16 GB RAM       |             |  256 GB RAM      |
|  1 TB SSD        |             |  8 TB SSD        |
+------------------+             +------------------+
```

Pros: Simple, no code changes needed, low operational complexity.
Cons: Has a hard limit (you cannot keep making one machine bigger forever), expensive, single point of failure, requires downtime to upgrade.

**Horizontal Scaling (Scale Out):** Add more machines.

```
Before:                           After:
                                  +--------+
+------------------+              | Server |
|  Server          |   =====>     +--------+
|  (handles all    |              | Server |    Load
|   traffic)       |              +--------+  Balancer
+------------------+              | Server |    <-->  Users
                                  +--------+
                                  | Server |
                                  +--------+
```

Pros: Theoretically unlimited scaling, no single point of failure, can scale down to save costs.
Cons: More complex, requires stateless design (harder), needs load balancing, distributed systems problems.

**Real examples:**
- YouTube started on a single server. As they grew, they moved to horizontal scaling with thousands of servers.
- Amazon's architecture is built around horizontal scaling — they can add servers in minutes using their own AWS infrastructure.
- WhatsApp achieved massive scale (450 million users) with relatively few servers by using Erlang, a language designed for highly concurrent, fault-tolerant systems, and by scaling VERTICALLY with very powerful servers before adding more machines.

### 3.7 Consistency

**What it is:** The guarantee that all users see the same data at the same time.

**Real-world analogy:** Imagine a bank with two branches. You deposit $100 at Branch A. Consistency is the question: if your friend goes to Branch B immediately after, does their balance inquiry show your $100? If yes, the system is consistent. If there is a delay before Branch B sees the update, the system has "eventual consistency."

**The CAP Theorem (simplified):** In a distributed system, you can only have two of three properties at the same time:
- **C**onsistency: All nodes see the same data at the same time
- **A**vailability: Every request gets a response (even if it might be stale)
- **P**artition tolerance: The system keeps working even if some nodes cannot communicate with others

Network partitions (nodes losing connection) are a reality in distributed systems — you cannot avoid P. So the real choice is between C and A.

**Strong Consistency:** Every read returns the most recent write. Used by: banking systems, inventory management (you cannot sell the same item twice).

**Eventual Consistency:** Reads might return stale data, but given enough time, all nodes will converge to the same value. Used by: social media likes/follower counts, DNS, shopping cart recommendations.

**Real example:** When you post something on Instagram, it might take a few seconds before all of Instagram's servers around the world have your post. During that window, some users might not see it. This is eventual consistency — Instagram chose availability over immediate consistency because most social media use cases do not require instant global consistency.

### 3.8 Durability

**What it is:** The guarantee that once data is successfully written, it stays written. It will not be lost even if the system crashes.

**Real-world analogy:** Durability is like the difference between writing something on a whiteboard (easily erased) vs. carving it into stone (permanent). When you make a bank transfer, you need stone-level durability — that transaction needs to survive a power outage, a server crash, anything.

**In databases:** The "D" in ACID (Atomicity, Consistency, Isolation, Durability) refers to this. A durable database commits writes to disk (and often to multiple disks across multiple machines) before telling you the write succeeded.

**Trade-off:** Durability has a cost. Writing to disk is slower than writing to RAM. Writing to multiple disks (for redundancy) is slower still. Systems that need high throughput sometimes accept reduced durability (writing to RAM first, syncing to disk later) — Redis has this option, called "append-only file" mode with various sync policies.

**Real example:** When you send a WhatsApp message and see the double check marks (delivered), WhatsApp has guaranteed that message is durably stored on their servers. Even if your phone and the recipient's phone both turn off, the message is not lost. That durability guarantee is what makes messaging apps trustworthy.

---

## 4. Functional vs Non-Functional Requirements

### The Fundamental Distinction

Before designing any system, you must understand what the system needs to DO (functional requirements) and how well it needs to do it (non-functional requirements).

**Functional requirements** define WHAT the system does. They describe features and behaviors.

**Non-functional requirements** define HOW WELL the system does it. They describe quality attributes.

### 4.1 Functional Requirements — Deep Dive

Functional requirements are the features. They answer the question: "What should the system do?"

Let us use Instagram as our example throughout this section.

**Instagram Functional Requirements:**
1. Users can create an account with email or phone number
2. Users can upload photos and videos
3. Users can apply filters to photos
4. Users can follow other users
5. Users can see a feed of posts from people they follow
6. Users can like and comment on posts
7. Users can search for other users and hashtags
8. Users can send direct messages to other users
9. Users can create Stories (ephemeral 24-hour posts)

These are concrete, testable features. Either the system lets you upload a photo or it does not. Either you see a feed or you do not.

**The Trap:** Many engineers, especially junior ones, stop here. They hear "build Instagram" and immediately start thinking about how to store photos. But functional requirements are only half the story.

### 4.2 Non-Functional Requirements — Deep Dive

Non-functional requirements define the quality attributes of the system. They answer: "How well should the system do what it does?"

**Instagram Non-Functional Requirements:**
1. **Availability**: 99.99% uptime (Instagram cannot be down)
2. **Latency**: Feed must load within 200ms for 95th percentile of users
3. **Scalability**: Must handle 100 million Daily Active Users (DAUs)
4. **Durability**: Photos must never be lost once uploaded
5. **Consistency**: Follower counts can be slightly stale (eventual consistency okay)
6. **Security**: Users must not be able to see private accounts they do not follow
7. **Storage**: Photos must be stored for the lifetime of the account (potentially decades)
8. **Throughput**: Must handle 1,000 photo uploads per second at peak

**Why Non-Functional Requirements Drive Architecture**

Here is the crucial insight that most beginners miss: **non-functional requirements determine your entire architecture, not functional requirements.**

The functional requirements for a "photo upload service" are simple. The hard part — the part that determines whether you use one database or ten, whether you use SQL or NoSQL, whether you use a CDN or not — comes entirely from non-functional requirements.

Consider two different "photo sharing" applications:
- Application A: Used by a company's 200 employees to share work photos. Max 50 uploads per day.
- Application B: Instagram — 100 million DAUs, 100 million photo uploads per day.

The FUNCTIONAL requirements are nearly identical. The SYSTEM DESIGN is completely different. Application A might run on a single server with a simple file system and SQLite database. Application B requires distributed storage across thousands of servers globally.

### 4.3 A Complete Requirements Example

Let us walk through gathering requirements for a URL shortener (like bit.ly):

**Clarifying Questions:**
- How many URLs will be shortened per day? (Let us say 100 million)
- How long should short URLs remain valid? (Assume forever / until deleted)
- Should the same long URL always get the same short URL? (No, different users can get different short URLs for the same long URL)
- Do we need analytics? (Yes, track how many times each short URL was clicked)
- Do we need custom short codes? (Yes, premium users can pick their own like bit.ly/myBrand)

**Functional Requirements for URL Shortener:**
1. Given a long URL, generate a unique short URL
2. When someone visits the short URL, redirect them to the long URL
3. Users can see how many times their short URL was clicked
4. Premium users can specify a custom short URL
5. Users can delete their short URLs

**Non-Functional Requirements for URL Shortener:**
1. **Latency**: Redirect must happen in under 10ms (latency sensitive — users do not want to wait)
2. **Availability**: 99.99% (if the short URL does not work, people think the website being linked to is down)
3. **Scalability**: 100 million new URLs per day, 10 billion redirects per day
4. **Durability**: Short URLs must work for years (data cannot be lost)
5. **Read/Write ratio**: Much more reads (redirects) than writes (creations) — perhaps 10,000:1

This read/write ratio is gold. It tells you that you should optimize heavily for read performance (probably using caching), and you can be more relaxed about write performance.

```
Non-Functional Requirement Table — URL Shortener
+----------------------+------------------+-----------------------------------------+
| Requirement          | Target           | Implication                             |
+----------------------+------------------+-----------------------------------------+
| Availability         | 99.99%           | Need redundancy, no single point of     |
|                      |                  | failure                                 |
+----------------------+------------------+-----------------------------------------+
| Read Latency         | < 10ms P99       | Heavy caching (Redis), CDN for          |
|                      |                  | geographic distribution                 |
+----------------------+------------------+-----------------------------------------+
| Write Latency        | < 500ms          | Less critical, can use async processing |
+----------------------+------------------+-----------------------------------------+
| Throughput           | 100M writes/day  | ~1,200 writes/second                    |
|                      | 10B reads/day    | ~115,000 reads/second                   |
+----------------------+------------------+-----------------------------------------+
| Storage              | 100M URLs/day,   | Each URL record ~500 bytes:             |
|                      | 5 years          | 100M × 365 × 5 × 500B = ~90 TB         |
+----------------------+------------------+-----------------------------------------+
| Consistency          | Eventual okay    | A new URL might take a second to        |
|                      |                  | propagate to all regions                |
+----------------------+------------------+-----------------------------------------+
```

---

## 5. The System Design Interview Framework

### Why You Need a Framework

System design interviews last 45-60 minutes and cover enormous scope. Without a framework, most candidates do one of these things:
- Jump straight into drawing boxes and arrows without understanding what they are building
- Get stuck trying to solve one sub-problem in detail while ignoring the whole picture
- Run out of time before covering critical areas
- Forget to discuss trade-offs and alternatives

A framework keeps you on track, demonstrates to the interviewer that you approach problems methodically, and ensures you cover all the important areas.

### The RESHADE Framework

I use the acronym RESHADE to remember the steps:

- **R**equirements (5-7 minutes)
- **E**stimations (3-5 minutes)
- **S**ystem Interface / API Design (5 minutes)
- **H**igh Level Design (10-15 minutes)
- **A**rchitecture Deep Dive (10-15 minutes)
- **D**ata Model (5-7 minutes)
- **E**dge Cases & Bottlenecks (5 minutes)

Let us go through each step in detail.

### Step 1: Requirements (5-7 minutes)

Never start drawing until you have asked clarifying questions. This is the single most important habit to develop.

**Why:** The question "design Twitter" could mean a thousand different things. The interviewer has a specific system in mind. If you guess wrong and design the wrong thing for 45 minutes, you fail the interview even if your design is technically excellent.

**What to ask:**

*Scope questions:*
- "What are the core features we need to support? And which should I deprioritize?"
- "Are we building this from scratch or improving an existing system?"
- "Is this B2C (business to consumer) or B2B?"

*Scale questions:*
- "How many users are we targeting? Daily active users?"
- "What's the expected read/write ratio?"
- "Are there geographic requirements? Global or specific regions?"

*Constraint questions:*
- "Are there budget constraints I should consider?"
- "Are there any technology constraints — do we have to use certain databases or languages?"
- "What's the acceptable downtime?"

**Example dialogue for "Design a Rate Limiter":**

You: "Before I start, I'd like to clarify the scope. Are we designing a rate limiter for a single server, or a distributed system that needs to work across multiple servers?"

Interviewer: "Distributed system."

You: "Got it. And what are we rate limiting — API calls per user, per IP address, or per API key?"

Interviewer: "Per API key."

You: "What are the typical limits we're enforcing? Like 1000 requests per minute, or something different?"

Interviewer: "Yes, that range. The limits should be configurable."

You: "Should the limiter be very precise — count exactly 1000 requests per minute — or is approximate counting acceptable?"

Interviewer: "Approximate is fine."

You: "And should rate limiting happen globally — so if a user hits the limit on one server, they're limited on all servers — or can each server have its own counter?"

Interviewer: "Global rate limiting."

You: "Perfect. So to summarize: we're building a distributed, global rate limiter that counts API requests per API key with configurable limits and approximate accuracy. Is that right?"

These questions completely change the design. A single-server rate limiter with exact counting is trivially simple. A distributed, globally consistent rate limiter is a serious engineering problem.

### Step 2: Estimations (3-5 minutes)

Once you know what you are building and at what scale, do some quick math to understand the magnitude of the problem.

We will cover this in detail in Section 6, but the key outputs are:
- Requests per second (reads and writes separately)
- Storage per day / per year
- Bandwidth requirements
- Memory requirements for caching

These numbers guide every subsequent decision. If you know you need 1 million requests per second, you immediately know you cannot have a single database server — you need sharding, caching, and likely a distributed database.

### Step 3: System Interface / API Design (5 minutes)

Define the APIs your system exposes. This forces clarity on the exact functionality you are building.

For a URL shortener:

```
POST /api/v1/shorten
Request Body:
{
  "long_url": "https://www.example.com/very/long/path?with=params",
  "custom_alias": "myBrand",  // optional
  "expiry_date": "2025-12-31"  // optional
}

Response:
{
  "short_url": "https://bit.ly/myBrand",
  "created_at": "2024-01-15T10:30:00Z",
  "expires_at": "2025-12-31T00:00:00Z"
}

---

GET /{short_code}
Response: HTTP 301/302 Redirect to long URL

---

GET /api/v1/stats/{short_code}
Response:
{
  "short_code": "myBrand",
  "long_url": "https://www.example.com/...",
  "click_count": 15234,
  "created_at": "2024-01-15T10:30:00Z"
}

---

DELETE /api/v1/urls/{short_code}
Response: HTTP 204 No Content
```

### Step 4: High Level Design (10-15 minutes)

Draw the overall architecture — the main components and how they connect. Do not go deep on any single component yet.

```
High Level Design — URL Shortener

                    ┌─────────────┐
                    │   Client    │
                    │  (Browser)  │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │    CDN /    │
                    │ Load Balancer│
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼─────┐ ┌────▼─────┐ ┌───▼──────┐
       │  Web API   │ │ Web API  │ │  Web API │
       │ Server #1  │ │ Server #2│ │ Server #3│
       └──────┬─────┘ └────┬─────┘ └───┬──────┘
              │            │            │
              └────────────┼────────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼─────┐ ┌────▼─────┐ ┌───▼──────┐
       │   Cache    │ │ Database │ │Analytics │
       │  (Redis)   │ │(Primary) │ │  Service │
       └────────────┘ └────┬─────┘ └──────────┘
                           │
                    ┌──────▼──────┐
                    │  Database   │
                    │  (Replica)  │
                    └─────────────┘
```

Walk through the happy path: "A user submits a long URL → it hits the load balancer → goes to one of our API servers → the server generates a short code → stores it in the database → returns the short URL to the user. When someone visits the short URL, it hits the load balancer → API server → we check the cache first → if cache miss, check database → redirect the user."

### Step 5: Architecture Deep Dive (10-15 minutes)

Now zoom into the components that matter most. The interviewer will often guide this, asking things like "How does your cache work?" or "How do you ensure uniqueness of short codes?"

Focus on the most technically interesting parts:

**For URL Shortener — How do you generate unique short codes?**

Option 1: Hash-based approach
```
MD5(long_url) → "d41d8cd98f00b204e9800998ecf8427e"
Take first 7 chars → "d41d8cd"
```
Problem: Collisions — two different long URLs might produce the same short code.

Option 2: Counter-based approach
```
Global counter: 1, 2, 3, 4, 5...
Convert to Base62: 1→"1", 62→"Z", 63→"10", etc.
```
Problem: Single point of failure for the counter. Race conditions if multiple servers increment simultaneously.

Option 3: Pre-generate and assign approach
```
Background job generates millions of random codes
Stores them in a "keys database" as "available"
When needed, API server claims a key, marks it "used"
```
This is actually what many URL shorteners use. No race conditions, no collisions, fast lookup.

### Step 6: Data Model (5-7 minutes)

Define your data schema. Justify your database choice.

```sql
-- URL Table
CREATE TABLE urls (
    id           BIGINT PRIMARY KEY,
    short_code   VARCHAR(10) UNIQUE NOT NULL,
    long_url     TEXT NOT NULL,
    user_id      BIGINT,
    created_at   TIMESTAMP DEFAULT NOW(),
    expires_at   TIMESTAMP,
    click_count  BIGINT DEFAULT 0,
    
    INDEX idx_short_code (short_code),
    INDEX idx_user_id (user_id)
);

-- Analytics Table (could be in separate DB)
CREATE TABLE url_clicks (
    id           BIGINT PRIMARY KEY,
    short_code   VARCHAR(10) NOT NULL,
    clicked_at   TIMESTAMP NOT NULL,
    ip_address   VARCHAR(45),
    user_agent   TEXT,
    referrer     TEXT,
    
    INDEX idx_short_code_time (short_code, clicked_at)
);
```

**Database choice justification:**

"I'd use a relational database (MySQL or PostgreSQL) for the URL table because:
- Data is structured and relational
- We need ACID transactions (especially to prevent duplicate short codes)
- Strong read performance with indexes
- Mature, well-understood technology

For analytics, I'd use a columnar database like Apache Cassandra or ClickHouse because:
- Analytics queries are write-heavy (every click is a write) and read patterns are analytical (aggregate queries)
- Cassandra handles very high write throughput
- We do not need ACID for analytics — if we miss one click, it is acceptable"

### Step 7: Edge Cases and Bottlenecks (5 minutes)

This is where senior engineers separate from mid-level. You anticipate problems before they happen.

**Common edge cases to consider:**
- What happens if the database goes down?
- What if the cache becomes too large for memory?
- What if a single short URL gets viral traffic (hotspot problem)?
- What about malicious URLs? Do we validate them?
- What if someone tries to enumerate all short codes by guessing?

**Answer each briefly:**

"If the database goes down, requests to the cache will still work for recently-accessed URLs. New redirects and creations will fail — we'd use a circuit breaker to fail fast and return an error rather than hanging. We'd have database read replicas to handle read traffic if the primary goes down, and automatic failover."

"If a URL goes viral — say a celebrity tweets it — we might get millions of requests per second for a single short code. This is the 'hot key' problem. We'd detect this through monitoring and use client-side caching headers (cache-control: max-age=3600) so browsers cache the redirect themselves."

---

## 6. Estimation Skills — Back-of-Envelope Calculations

### Why This Matters

Estimation is the skill of getting close enough to the right answer quickly, using simple math and reasonable assumptions. You are not trying to be exactly right — you are trying to determine the ORDER OF MAGNITUDE of the problem.

The difference between 1 million requests per day and 1 billion requests per day is not just 1000x — it means completely different architectures.

### The Estimation Toolkit

**Numbers to memorize:**

```
Powers of 2 (for data sizes):
2^10 = 1,024         ≈ 1 thousand     (1 KB)
2^20 = 1,048,576     ≈ 1 million      (1 MB)
2^30 = 1,073,741,824 ≈ 1 billion      (1 GB)
2^40                 ≈ 1 trillion     (1 TB)

Quick time conversions:
Seconds in a minute  = 60
Seconds in an hour   = 3,600
Seconds in a day     = 86,400 ≈ 100,000
Seconds in a month   ≈ 2.5 million
Seconds in a year    ≈ 31.5 million ≈ 32 million

Data sizes (approximate):
1 character          = 1 byte
1 integer (32-bit)   = 4 bytes
1 long (64-bit)      = 8 bytes
1 UUID               = 36 bytes (as string) or 16 bytes (binary)
1 tweet              ≈ 300 bytes
1 thumbnail image    ≈ 50 KB
1 web page           ≈ 100 KB
1 compressed photo   ≈ 2 MB
1 HD video (minute)  ≈ 100 MB
1 4K video (minute)  ≈ 400 MB
```

### Worked Example: Estimate Instagram Storage Per Day

This is a classic interview question. Let us work through it step by step.

**Step 1: Gather assumptions (always state your assumptions)**

- Instagram has 500 million Daily Active Users (DAU)
- Each user opens the app an average of 3 times per day
- About 1% of users post a photo per day (a reasonable assumption — most users consume, few create)
- Average photo size after compression: 3 MB
- Instagram stores 3 versions of each photo: original, compressed, thumbnail
- Original: 3 MB, Compressed (for feed): 500 KB, Thumbnail: 50 KB

**Step 2: Calculate number of photos uploaded per day**

```
Daily Active Users × Posting rate
= 500,000,000 × 1%
= 5,000,000 photos per day
= 5 million photos per day
```

**Step 3: Calculate storage per photo**

```
Original:    3 MB    = 3,000 KB
Compressed:  500 KB  =   500 KB
Thumbnail:   50 KB   =    50 KB
                     ----------
Total per photo:     = 3,550 KB ≈ 3.5 MB
```

**Step 4: Calculate total storage per day**

```
5,000,000 photos × 3.5 MB = 17,500,000 MB
                           = 17,500 GB
                           = 17.5 TB per day
```

So Instagram needs approximately **17-18 TB of new photo storage every day**.

**Step 5: Scale out (what does this mean for the system?)**

```
Per month: 17.5 TB × 30 = 525 TB
Per year:  17.5 TB × 365 = ~6.4 PB (petabytes)
5 years:   6.4 PB × 5   = ~32 PB

With 3x replication (for durability): 32 PB × 3 = ~96 PB
```

Over 5 years, Instagram needs roughly **100 petabytes** of storage just for photos. That is why they have partnerships with and eventually used Facebook's data center infrastructure.

**Step 6: Calculate read bandwidth requirements**

```
Each DAU views ≈ 50 photos per day (scrolling the feed)
= 500,000,000 × 50 = 25,000,000,000 photo views per day
= 25 billion photo views per day
= 25 billion / 86,400 seconds = ~290,000 photos per second

Each compressed photo = 500 KB
= 290,000 × 500 KB = 145,000,000 KB/second
= 145,000 MB/second
= 145 GB/second outgoing bandwidth
```

This means Instagram needs approximately **145 GB/second of outgoing bandwidth** just for serving photos. This is why CDNs are not optional for Instagram — they are essential to the architecture.

### Another Worked Example: Estimate Twitter's Storage for Tweets

**Assumptions:**
- Twitter has 300 million Monthly Active Users (MAU)
- About 200 million DAU
- Average user sends 3 tweets per day
- Average tweet: 280 characters + metadata ≈ 300 bytes
- Plus 30% of tweets have a photo (assume 300 KB per photo)
- Plus 10% of tweets have a video (assume 10 MB per video)

**Text storage:**
```
200,000,000 DAU × 3 tweets/day = 600,000,000 tweets/day
600,000,000 × 300 bytes = 180,000,000,000 bytes
= 180 GB/day of tweet text
```

**Media storage:**
```
Photos: 600,000,000 × 30% × 300 KB = 54,000,000,000 KB = 54 TB/day
Videos: 600,000,000 × 10% × 10 MB  = 600,000,000,000 MB = 600 TB/day
```

**Total:**
```
Text: 0.18 TB
Photos: 54 TB
Videos: 600 TB
TOTAL: ~654 TB/day ≈ 0.65 PB/day
```

Twitter stores roughly **600-700 TB of new media per day**. This is why video is so expensive for social media companies, and why quality compression is a major engineering priority.

### The Art of Estimation: Tips and Tricks

**1. Round aggressively.** The difference between 150 GB and 145 GB does not matter. Round to 150, 100, or even "about 1 TB" depending on the context.

**2. State your assumptions clearly.** "I'm assuming 1% of users post per day" is a signal that you understand the estimate depends on assumptions, and you are making reasonable ones.

**3. Sanity check your answers.** Does 17 TB/day of photo storage for Instagram seem reasonable? Instagram has been adding storage for 10+ years, and they are known to have hundreds of petabytes. 17 TB/day × 365 × 10 years = ~62 PB. That is in the right ballpark. Good.

**4. Know what the numbers imply.** If your calculation shows you need 1 million requests per second, you immediately know:
- You need many servers (not one)
- You probably need a load balancer
- You need a cache (no database can handle 1M QPS on its own)
- You need to think about database sharding

---

## 7. High Level Design vs Low Level Design

### The 30,000 Foot View vs The Street Level

High Level Design (HLD) and Low Level Design (LLD) are like the difference between a city map and an architect's blueprint for a single building.

The city map (HLD) shows you: where are the neighborhoods, where are the highways, where are the major buildings. It does not tell you how many rooms are in any given house.

The architect's blueprint (LLD) shows you: exactly how the building is constructed, where each wall goes, what the plumbing looks like, how the electrical wiring runs.

### 7.1 High Level Design (HLD)

**What it covers:**
- Major components (services, databases, caches, message queues)
- How components communicate with each other
- Technology choices at a high level (SQL vs NoSQL, sync vs async)
- Data flow for the main use cases
- Non-functional requirements mapping (how does the architecture achieve availability? scalability?)

**HLD is about WHAT, not HOW.**

**HLD for a ride-sharing app like Uber:**

```
┌─────────────────────────────────────────────────────────────┐
│                        Mobile Apps                          │
│              (Rider App)         (Driver App)               │
└──────────────────┬──────────────────────┬───────────────────┘
                   │                      │
            ┌──────▼──────────────────────▼──────┐
            │         API Gateway / Load Balancer │
            └──┬────────────────────────────────┬─┘
               │                                │
    ┌──────────▼───────┐             ┌──────────▼──────────┐
    │   Trip Service   │             │   Driver Service     │
    │  (create trip,   │             │  (driver location,   │
    │   match driver)  │             │   availability)      │
    └──────────┬───────┘             └──────────┬───────────┘
               │                                │
    ┌──────────▼───────┐             ┌──────────▼───────────┐
    │   Trip Database  │             │  Location Database    │
    │   (PostgreSQL)   │             │  (Cassandra/Redis)   │
    └──────────────────┘             └───────────────────────┘
               │                                │
    ┌──────────▼────────────────────────────────▼───────────┐
    │                  Message Queue (Kafka)                 │
    │  (trip events: created, driver matched, completed)    │
    └──────────┬────────────────────────────────────────────┘
               │
    ┌──────────▼──────────┐    ┌──────────────────────────┐
    │  Notification Service│    │     Analytics Service    │
    │  (SMS, push notifs) │    │   (pricing, reporting)   │
    └─────────────────────┘    └──────────────────────────┘
```

**What HLD answers:**
- We have separate services for trips and drivers (why? so they can scale independently)
- We use Cassandra for location data (why? it handles high write volume of driver GPS updates)
- We use Kafka for events (why? decouples services, enables real-time analytics)
- We have an API Gateway (why? single entry point, handles auth, rate limiting)

### 7.2 Low Level Design (LLD)

**What it covers:**
- Class diagrams and object relationships
- Database schema details (table structures, indexes, foreign keys)
- Algorithm choices (how exactly do you match a rider to the nearest driver?)
- API contracts (exact request/response format)
- Internal service architecture (design patterns, code organization)
- Error handling specifics
- Caching strategy details

**LLD is about HOW, not WHAT.**

**LLD for Uber's Driver-Rider Matching:**

```
MatchingService
├── findNearestDrivers(riderLocation: LatLng, radius: float) -> List<Driver>
│   ├── Query location database for drivers within radius
│   │   └── Uses geohash indexing for efficient spatial queries
│   ├── Filter by: availability = AVAILABLE
│   ├── Filter by: vehicle_type matches rider's request
│   └── Sort by: distance (Haversine formula)
│
├── sendTripOffer(driverId: String, tripDetails: Trip) -> OfferResponse
│   ├── Send push notification to driver app
│   ├── Set offer timeout: 15 seconds
│   └── Wait for driver acceptance or timeout
│
└── matchDriver(tripId: String, driverId: String) -> MatchResult
    ├── Verify driver is still available (check with lock)
    ├── Atomic update: driver.status = ON_TRIP
    ├── Atomic update: trip.status = MATCHED, trip.driver_id = driverId
    └── Notify rider of match


Geohash-based Location Storage:
+------------------+-----------------------------+-------------------+
| driver_id        | geohash (precision 6)        | last_updated      |
+------------------+-----------------------------+-------------------+
| driver_abc123    | 9q8yy                        | 2024-01-15 10:23  |
| driver_xyz789    | 9q8yu                        | 2024-01-15 10:23  |
+------------------+-----------------------------+-------------------+

Geohash "9q8yy" represents approximately a 1.2km × 0.6km area
Proximity search: find all geohashes adjacent to rider's geohash
```

### 7.3 When to Use Which in Interviews

In system design interviews at senior level, you typically focus on HLD with selected deep dives into LLD for the most interesting/critical components.

A common interview arc:
1. Requirements + Estimation (establish scope)
2. HLD — draw the full system (show you can see the big picture)
3. LLD deep dive on 1-2 components the interviewer picks (show technical depth)

Junior/mid interviews might be entirely LLD: "Design a parking lot system" is an OOP design question (LLD), not a distributed systems question.

---

## 8. SLAs, SLOs, and SLIs — Plain English

### The Alphabet Soup

These three terms are constantly used in production engineering, and they are often confused with each other. Let us fix that.

### 8.1 SLI — Service Level Indicator

**What it is:** A specific, measurable metric about your service's behavior.

**Plain English:** It is the actual measurement. A number you can look at right now.

**Real examples:**
- The percentage of requests that completed successfully in the last 5 minutes: 99.7%
- The 99th percentile (P99) latency of our search API over the last hour: 145ms
- The number of errors per minute in our payment processing service: 3
- The percentage of time our database was reachable: 99.98%

SLIs are just metrics. They are things you measure. By themselves, they do not tell you whether you are doing well or poorly.

### 8.2 SLO — Service Level Objective

**What it is:** A target value for an SLI. A goal you set for yourself internally.

**Plain English:** It is the line you draw in the sand internally and say "if we go below this, something is wrong."

**Real examples:**
- "Our search API P99 latency must be below 200ms, measured over a rolling 30-day window."
- "Our payment service must have a success rate above 99.9%, measured weekly."
- "Our home page must load within 3 seconds for 95% of users in the US."

SLOs are internal commitments. They drive engineering priorities. When you breach an SLO, the engineering team knows they have a problem to fix, even if no customer has complained yet.

**The concept of Error Budget:**

If your SLO is 99.9% availability, your "error budget" is the 0.1% you are allowed to be down. Over a 30-day month, 0.1% = 43.2 minutes of allowable downtime.

This is a powerful concept. When you have error budget remaining, you can take more risks — deploy more frequently, run experiments, migrate databases. When your error budget is nearly exhausted, you slow down, you are more careful, you focus on reliability over features.

Google pioneered this concept and wrote extensively about it in their Site Reliability Engineering (SRE) book, which is freely available online.

### 8.3 SLA — Service Level Agreement

**What it is:** A contract between a service provider and a customer that defines what the customer is promised, and what compensation they receive if that promise is broken.

**Plain English:** It is the legal commitment you make to customers. If you break it, you owe them something (usually service credits).

**Real examples:**
- AWS S3 SLA: "If monthly uptime percentage falls below 99.9%, AWS will provide a 10% service credit. Below 99%, a 25% service credit."
- Google Cloud SLA: "If monthly uptime is below 99.9%, customers receive a 10% credit. Below 99%, a 25% credit. Below 95%, a 50% credit."
- Stripe SLA: "The Stripe API will have 99.99% uptime. If we fail, we'll credit affected merchants."

**The key distinction:**

SLOs and SLAs are related but separate. Your SLO should be stricter than your SLA. If your SLA says 99.9%, your internal SLO should be 99.95% — so you catch problems and fix them before you breach your customer commitment.

```
The Relationship:

SLI < SLO < SLA

SLI = What you actually measure ("we were at 99.7% last month")
SLO = What you target internally ("we want to hit 99.95%")
SLA = What you promise customers ("we guarantee 99.9%")

The gap between SLO and SLA is your safety buffer.
If your SLO is 99.95% and your SLA is 99.9%:
- You need to be unusually bad for 3+ months to breach the SLA
- But you will fix problems when you breach your SLO
```

### 8.4 Real-World SLA Examples

**Spotify:**
- No public SLA (B2C apps rarely have formal SLAs)
- Internal SLO: Music playback latency under 100ms for 99% of users
- If it fails, users just experience buffering — no financial penalty

**Twilio (B2B communications API):**
- Public SLA: 99.95% uptime
- If uptime falls below 99.95% in a calendar month: 10% service credit
- If below 99%: 30% service credit
- This is a real SLA because Twilio's customers are businesses that depend on Twilio for their own products

**AWS RDS (database service):**
- SLA: 99.95% for Multi-AZ deployments
- Compensation: Service credits ranging from 10% to 100% based on downtime duration
- This SLA drives the design: Multi-AZ means data is replicated to a second availability zone, automatic failover takes ~1-2 minutes

---

## 9. Ten Questions to Ask Before Designing Anything

This framework ensures you never miss a critical design consideration. Print this out and tape it to your monitor.

### Question 1: Who are the users and what are they doing?

Before anything else, understand the human. A system for doctors entering patient data has completely different requirements from a system for teenagers sharing memes.

**Consider:**
- User count: 1,000 users? 100 million? 1 billion?
- User type: Internal employees? External consumers? Automated systems (bots, other services)?
- Usage pattern: Occasional (few times per year) or constant (every minute)?
- Technically sophisticated or general public?
- Geographic distribution: One country? Global?

**Why it matters:** Netflix's recommendation system cares about who you are and what you have watched. Their architecture stores user history, runs machine learning models to predict preferences, and must handle different content libraries by country. None of this is obvious unless you understand the user.

### Question 2: What is the read/write ratio?

This single number has enormous influence on your design choices.

**Write-heavy systems (more writes than reads):**
- Examples: IoT sensor data, logging, clickstream analytics
- Implications: Optimize for write throughput. Consider write-optimized databases (Cassandra, LSM-tree based). Consider batching writes.

**Read-heavy systems (much more reads than writes):**
- Examples: Wikipedia, news sites, product catalog
- Implications: Heavy caching. Read replicas. CDN for static content. The database write path can be slower (it happens less often).

**Balanced (similar reads and writes):**
- Examples: Social media feeds, messaging
- Implications: Need to optimize both paths. More complex architecture.

**Twitter's ratio:** On Twitter, approximately 300,000 QPS for reads vs 6,000 QPS for writes. That is a 50:1 read-to-write ratio. This is why Twitter invested heavily in precomputing feeds (the "celebrity problem" — when a celebrity tweets, instead of computing each follower's feed on demand, Twitter precomputes and pushes the tweet into each follower's feed cache). Reads should be instant lookups; the work is done at write time.

### Question 3: What data do we store, and for how long?

Data retention has enormous implications for storage costs and architecture.

**Consider:**
- Hot data: Accessed frequently, must be fast (past week of tweets)
- Warm data: Accessed sometimes, speed matters (past year of data)
- Cold data: Rarely accessed, cost matters more than speed (data from 5 years ago)

**Tiered storage strategy:**
```
Hot Storage (SSD, Redis):    Most recent data, fastest, most expensive
Warm Storage (HDD, S3):      Older data, slower, cheaper
Cold Storage (Glacier, tape): Archive data, very slow to retrieve, very cheap

Example for a social media platform:
- Last 30 days of posts: Hot storage (SSD)
- 30 days - 2 years: Warm storage (object storage like S3)
- 2+ years: Cold archive (Glacier, 10x cheaper than S3)
```

Facebook found that a large percentage of their uploaded photos were never viewed after a certain period. They built a system called "f4" to store cold photos on hardware optimized for cost over performance.

### Question 4: How consistent does the data need to be?

Not everything needs to be perfectly consistent. Choosing the right consistency model can dramatically simplify your architecture.

**Questions to ask:**
- If a user likes a post, does every other user need to see the updated count immediately? (No — eventual consistency is fine for like counts)
- If a user posts a message, do they need to see it in their own feed immediately? (Yes — you need read-after-write consistency for the author)
- If a financial transaction is processed, does it need to be immediately reflected in the balance? (Absolutely yes — strong consistency required)

**Instagram's approach:** Instagram uses eventual consistency for most social interactions (likes, follower counts). They use strong consistency for user credentials (you need to see your own login work immediately). They use strong consistency for payment data.

### Question 5: What happens when things go wrong?

Design for failure from day one. Ask:
- What happens if the database goes down?
- What happens if a downstream service (payment processor, email provider) is slow?
- What happens if we get 10x normal traffic unexpectedly?
- What happens if a data center loses power?
- What happens if a developer accidentally deletes data?

**The Circuit Breaker Pattern:**
Named after electrical circuit breakers. Just like your home's circuit breaker stops electricity flowing when there is an overload (preventing fires), a software circuit breaker stops calling a failing service when it keeps failing (preventing cascade failures).

```
Without circuit breaker:
Service A → calls Service B
Service B is slow (5 second timeout)
Service A waits 5 seconds × 1000 concurrent requests = 5000 seconds of wait
Service A runs out of connection pool threads → Service A also fails
Cascade failure! Two services are now down.

With circuit breaker:
Service A → calls Service B
Service B fails 5 times in a row
Circuit breaker OPENS: Service A stops calling Service B
Service A immediately returns fallback response (cached data, error message)
After 30 seconds, circuit breaker HALF-OPENS: tries one request
If Service B is still failing, circuit breaker stays OPEN
If Service B is working, circuit breaker CLOSES: normal operation resumes
```

### Question 6: How do we handle security?

Security is not something you add at the end. It must be designed in from the start.

**Authentication vs Authorization:**
- Authentication: Who are you? (Login, JWT tokens, OAuth)
- Authorization: What are you allowed to do? (Permissions, roles, ACLs)

**Key questions:**
- How do users authenticate? (Username/password? OAuth with Google/Apple? Magic links?)
- What data is sensitive and needs encryption at rest?
- What data must be encrypted in transit? (Everything, really — use HTTPS/TLS)
- How do we prevent brute-force attacks? (Rate limiting on login)
- How do we handle API keys? (Never log them, rotate them regularly)

**Instagram's privacy model:** Private accounts require authorization for each follower relationship. The system must check, for every photo request, whether the requesting user follows the account. This check must be fast (cached) because it happens billions of times per day.

### Question 7: How do we monitor and debug?

A system you cannot observe is a system you cannot operate.

The three pillars of observability:
1. **Metrics** — numerical measurements over time (requests per second, error rate, P99 latency)
2. **Logs** — text records of what happened (request logs, error logs, audit logs)
3. **Traces** — the path of a single request through your distributed system (request A went through service B, then database C, then returned in 240ms total)

**Before designing a system, ask:**
- How will we know if the system is slow?
- How will we know if the system is broken?
- When something goes wrong at 3am, how will we figure out what happened?
- Can we reproduce issues from production data (sanitized) in staging?

Netflix has a famous practice of "Chaos Engineering" — they intentionally break things in production (using a tool called Chaos Monkey) to find weaknesses before customers do. This is only possible because they have excellent observability.

### Question 8: What is the deployment and update strategy?

Your system needs to be updated without downtime. How?

**Blue-Green Deployment:**
```
Currently serving users → Blue Environment (old version)
Deploy to              → Green Environment (new version)
Test green
Switch traffic         → Green Environment
Blue is now standby (easy rollback)
```

**Canary Deployment:**
```
99% of traffic → Old version
1% of traffic  → New version (the "canary")
Monitor metrics (errors? latency?)
If good: gradually increase new version percentage
If bad: immediately route 0% to new version
```

**Database migrations during deployment** are a particularly tricky area. You cannot take the database offline to change its schema if you have 99.99% availability requirements. Techniques like "expand and contract" (add columns before removing old ones, deploy in multiple phases) are essential.

### Question 9: What are the cost implications?

Good engineering is not just technically correct — it is also economically sensible.

**Cost drivers to consider:**
- Compute (CPU): How many servers? How powerful?
- Memory (RAM): How much caching?
- Storage: How much data? What storage tier?
- Network: Data transfer is often charged per GB. A CDN costs money, but it might save on origin bandwidth costs.
- Managed services (AWS RDS, Elasticsearch Service): More expensive per unit than self-managed, but cheaper when you factor in operational costs

**A common optimization:** At Netflix's scale, switching from AWS S3 to their own object storage, or optimizing video encoding to reduce file sizes by 20%, can save tens of millions of dollars per year.

**For startup contexts:** "We're early stage with 1,000 users" means you should NOT over-engineer. Start simple, keep costs low, add complexity only when data shows you need it.

### Question 10: How does this system evolve over time?

The system you build today will need to change. Plan for it.

**Questions to ask:**
- Can we add new features without rewriting everything?
- Can we replace one component with a better one without affecting other components?
- Can we scale one part of the system independently of others?
- Are our APIs versioned so we can change them without breaking existing clients?

**The strangler fig pattern:** When replacing a legacy system, you do not rewrite it all at once. Like a strangler fig vine that gradually takes over a tree, you build the new system alongside the old one, gradually moving traffic from old to new, until the old system is dead.

Twitter famously migrated from a Ruby on Rails monolith to a service-oriented architecture over several years, incrementally moving functionality to new services rather than doing a "big bang" rewrite.

---

## 10. Common Mistakes Beginners Make in System Design Interviews

### Mistake 1: Jumping to Solutions Without Understanding the Problem

**What it looks like:** The interviewer says "Design a URL shortener" and immediately you start drawing boxes. "OK so we have a web server, and a database, and..."

**Why it is wrong:** You do not know what kind of URL shortener. Is it for 100 users or 100 million? Do you need analytics? Custom aliases? Link expiry? Without these answers, you might design the wrong system.

**The fix:** Spend 5-7 minutes asking clarifying questions before drawing anything. The interviewer may actually guide you — some will give you hints through their answers. At minimum, say "Let me just ask a few clarifying questions before I start."

### Mistake 2: Over-Engineering From the Start

**What it looks like:** "I'll use a distributed database with consistent hashing, 10-node Kafka cluster, Redis cluster with sentinel, service mesh with Istio, and Kubernetes with custom operators..."

**Why it is wrong:** This signals that you apply the same solution regardless of the problem. A URL shortener for 1,000 users does not need any of that. Knowing WHEN to use complex solutions is as important as knowing the solutions exist.

**The fix:** Start with the simplest possible design. Then explain the limitations. Then evolve it to handle scale. "For MVP, a single server with SQLite is fine. At 100K users, we'd need a proper database. At 10M users, we'd add caching and replicas. At 100M users, we'd need sharding."

### Mistake 3: Ignoring Non-Functional Requirements

**What it looks like:** Designing a system that has all the features but no discussion of availability, latency, scalability, or consistency.

**Why it is wrong:** System design is primarily about non-functional requirements. Anyone can design a system that has all the features. The hard part — the part that requires senior engineering skills — is designing a system that maintains those features reliably, at scale, with acceptable performance.

**The fix:** After establishing functional requirements, always explicitly list non-functional requirements. Then, as you design, constantly tie your decisions back to these requirements. "I'm using a read replica here because we established we need P99 read latency under 50ms, and a single database cannot handle 100K reads per second at that latency."

### Mistake 4: Not Discussing Trade-offs

**What it looks like:** "We'll use Cassandra for the database." Full stop.

**Why it is wrong:** Every decision has pros and cons. Choosing Cassandra means accepting eventual consistency, no join support, and a steep learning curve — in exchange for massive write throughput and horizontal scalability. Not acknowledging these trade-offs suggests you do not fully understand what you are choosing.

**The fix:** For every significant decision, briefly say: "I'm choosing X over Y because [reason], but the trade-off is [limitation]. In our case, [limitation] is acceptable because [context]."

### Mistake 5: Designing for 10x Scale When You Need 1x

**What it looks like:** Designing a complex multi-datacenter, globally distributed system for a feature that will have 10,000 users initially.

**Why it is wrong:** Over-engineering wastes time, adds complexity, and makes the system harder to maintain. The interviewer wants to see that you can identify WHAT scale you are designing for and match your architecture to that scale.

**The fix:** Match your design to the scale you established in requirements/estimations. If the system needs to handle 1M QPS, design for that. If it needs to handle 1K QPS, design for that — and note "if we need to scale beyond this, here's how the design would evolve."

### Mistake 6: Not Knowing Basic Numbers

**What it looks like:** "I'd put all the data in RAM to make it fast" — while discussing a system with 100 TB of data.

**Why it is wrong:** A server's RAM maxes out around 1-4 TB for very expensive enterprise hardware. Putting 100 TB in RAM is not possible on a single machine. Not knowing basic capacity numbers leads to architecturally impossible proposals.

**The fix:** Memorize the numbers in Section 6. Know the rough capacity of a single machine (CPU: ~32 cores typical, RAM: 64-256 GB typical, SSD: 2-16 TB typical). Know that network transfer within a data center is fast, cross-region is slower, and cross-continent is slow.

### Mistake 7: Forgetting About the Database

**What it looks like:** Drawing an elaborate architecture with microservices, caches, CDNs — but when asked "where does the data actually go?" you have just one box labeled "DB" with no discussion of how it handles the load.

**Why it is wrong:** The database is almost always the bottleneck in web applications. It is the single most important component to design carefully. If your database cannot handle the load, nothing else matters.

**The fix:** Spend meaningful time on the data model and database design. Consider: SQL vs NoSQL, indexing strategy, sharding, replication, caching layer. Be able to explain why you chose your database for your specific access patterns.

### Mistake 8: Not Asking for Feedback

**What it looks like:** Monologuing for 30 minutes, drawing everything, then stopping and waiting for a grade.

**Why it is wrong:** System design interviews are supposed to be collaborative discussions, not solo presentations. Interviewers want to see how you think, hear your reasoning in real time, and guide you toward the interesting parts of the problem. Silent designing is a missed opportunity.

**The fix:** Talk while you draw. Check in regularly: "Does this approach make sense? Would you like me to go deeper on any component?" When you make a decision, say it out loud with reasoning. When you identify a trade-off, state it.

### Mistake 9: Using Technology as a Magic Black Box

**What it looks like:** "We'll use Kafka and it will solve all our messaging problems." No further discussion.

**Why it is wrong:** Saying "use Kafka" without understanding what Kafka does, its limitations, and when NOT to use it is worse than not mentioning Kafka at all. It signals that you have heard the name but do not have real experience.

**The fix:** When you mention a technology, be ready to explain: what it does, why you chose it over alternatives, what its limitations are, and how you would configure or use it in your specific scenario.

### Mistake 10: Treating the System as Standalone

**What it looks like:** Designing a system that works perfectly in isolation but ignoring how it integrates with existing systems, security boundaries, team boundaries, and operational realities.

**Why it is wrong:** No system exists in isolation. It will be deployed into an existing infrastructure, maintained by an existing team, integrated with existing services. Ignoring this context leads to designs that are impractical to actually build.

**The fix:** Ask about the existing ecosystem. "What other systems will this integrate with?" "What does the current deployment look like?" "Is there an existing authentication system I should use?" These questions show architectural maturity.

---

## 11. Agent Discussion — Deep Dive Q&A

*The following is a realistic conversation between Agent-A (a curious junior engineer with 2 years of experience) and Agent-B (a seasoned senior engineer with 15 years of experience in distributed systems at scale).*

---

**Agent-A:** I've been reading about all these concepts, but I'm confused about something fundamental. When would I actually use eventual consistency versus strong consistency? It feels like banks always need strong consistency and everything else can use eventual. Is that too simple?

**Agent-B:** It is too simple, but it is a good starting point. The real question is not "what industry am I in" but rather "what is the consequence of a user seeing stale data?" For a bank balance, the consequence of reading a stale value is catastrophic — you might tell someone they have $500 when they have $0, and they overdraft. For a Twitter follower count, seeing 10,249,873 followers instead of the true 10,249,875 for a few seconds? Nobody cares. But here is where it gets interesting: even banks use eventual consistency for some things. Your bank's fraud detection system? Eventual consistency is fine — if the fraud detection sees yesterday's transactions, the world does not end. Your monthly statement aggregation? Eventual consistency is fine. Only the real-time balance and transaction processing need strong consistency.

---

**Agent-A:** That makes sense. So you are saying the consistency requirement is per use-case, not per company?

**Agent-B:** Exactly. And here is the deeper point: strong consistency is expensive in a distributed system. Every time you write data with strong consistency, you are waiting for multiple nodes to confirm the write before you tell the client it succeeded. This adds latency. If your users are spread across continents, getting confirmation from a replica in another continent before returning a response might add 200ms. So strong consistency has a performance cost. This is why the CAP theorem is so important — in practice, the trade-off is between consistency and latency (or availability during network partitions). Amazon's Dynamo paper famously chose availability over consistency for their shopping cart because they found customers were angrier about cart failures than about occasionally seeing stale cart data.

---

**Agent-A:** Speaking of latency — I keep seeing "P50", "P95", "P99" in engineering blogs. Can you explain what those mean and why P99 matters more than average?

**Agent-B:** These are percentile measurements. If your request latency P99 is 500ms, it means 99% of requests are faster than 500ms — and 1% are slower. P50 is the median — half of requests are faster, half are slower. The reason you care about P99 and not just average is because of something called the "long tail of latency." The average can look fine while your slowest users are having a terrible experience. Here is a concrete example: Imagine 1000 requests per second. 990 take 10ms. 10 take 5000ms (5 seconds). Average: (990 × 10 + 10 × 5000) / 1000 = 59.9ms. That sounds okay! But 1% of your users are waiting 5 full seconds. In practice, at large systems, a request often involves multiple service calls, and if each service call has 1% of requests taking 5 seconds, then a request that calls 10 services has a 10% chance of being slow. This is called "latency tail amplification."

---

**Agent-A:** Whoa, that is really counterintuitive. So optimizing P99 is more important than optimizing average?

**Agent-B:** For user-facing systems, yes. Optimizing average can actually be misleading. Some companies track P999 — the 99.9th percentile. At Google's scale, they have billions of requests, so even a 0.1% failure affects millions of users. But here is the practical advice: start by understanding your specific latency budget. If you are building a checkout flow, a 5-second request failing 1% of the time might cause 1% of your checkout attempts to fail — that is a measurable revenue impact. If you are building a background analytics job, P99 latency might not matter much. Know what number matters for your use case, and then track and alert on that specific number.

---

**Agent-A:** Let us talk about databases. I have heard that you should "always use SQL" and also "NoSQL is better for scale." Which one is right?

**Agent-B:** Neither is universally right. The real answer is: it depends on your access patterns. SQL databases like PostgreSQL are excellent for: structured data with known schemas, complex queries with joins, transactions (ACID compliance), and moderate read/write loads. They have been battle-tested for 50 years. NoSQL databases come in many varieties — document stores (MongoDB), key-value stores (Redis, DynamoDB), column-family stores (Cassandra, HBase), graph databases (Neo4j). Each is optimized for specific access patterns. Cassandra is phenomenal for time-series data with high write throughput — Netflix uses it to store viewer activity. MongoDB is great for flexible document storage where the schema varies per document. Redis is incredible as a cache or for data structures you need to operate on in memory. The mistake beginners make is choosing a database based on hype, not access patterns.

---

**Agent-A:** How do you figure out the right database from access patterns?

**Agent-B:** Ask these questions in order. First: Do you need ACID transactions? If yes, start with SQL. Second: What are your access patterns? If you always look up data by a single key (user ID, tweet ID), key-value or document stores work great. If you need to run complex analytical queries with grouping, filtering, and aggregation across many records, you need either SQL or a columnar database. Third: What is your write load? If you need millions of writes per second, Cassandra or HBase might be your answer — they are built for high write throughput with their LSM-tree storage. SQL databases using B-tree storage are generally slower for writes. Fourth: What is your read load? If you are reading the same data repeatedly, a cache like Redis might sit in front of any database. Fifth: Do you need to do full-text search? You probably need Elasticsearch regardless of your primary database.

---

**Agent-A:** I keep hearing about "sharding" but I do not fully understand it. What exactly is it and when do you shard?

**Agent-B:** Sharding is horizontal partitioning of your database — splitting your data across multiple database servers so no single server holds all the data. Think of it like a phone book: instead of one enormous phone book with everyone from A to Z, you have 26 phone books, one per letter. A-F goes to server 1, G-L goes to server 2, and so on. When someone looks up "Smith," they know to go to server 3 (S). When you shard, you need to decide: what is my shard key? This is the field used to determine which shard a record goes to. Common choices are user ID, geographic region, or a hash of the primary key. The problem with sharding is that it breaks certain features: you cannot easily do queries that span multiple shards (like "find all users in all shards who signed up this week" — that requires querying all shards and aggregating). Sharding also makes transactions across shards very difficult. You only shard when a single database server is genuinely insufficient.

---

**Agent-A:** When is a single database server insufficient? Like, what are the limits of a single PostgreSQL server?

**Agent-B:** A well-tuned PostgreSQL server on good hardware can handle roughly: 10,000-50,000 simple queries per second for reads, 1,000-5,000 writes per second, and up to a few terabytes of data before queries become slow without proper indexing. These numbers vary wildly based on hardware, query complexity, and indexing. With read replicas (copies of the database that handle reads), you can multiply your read capacity many times. With caching (Redis in front of your database), you can handle millions of reads per second while only having a few hundred thousand cache misses hitting the actual database. The typical evolution is: 1) Start with one database. 2) Add read replicas when reads become the bottleneck. 3) Add caching. 4) Consider vertical scaling (more RAM, faster SSD). 5) Shard only when none of the above is enough, because sharding adds significant operational complexity.

---

**Agent-A:** I want to ask about caching. I keep seeing Redis used everywhere. Is Redis always the right choice for caching?

**Agent-B:** Redis is the most popular in-memory data store for caching, and it is excellent, but caching is actually a spectrum. At one end, you have client-side caching — the browser caches static assets (images, CSS, JavaScript) locally. Then there is CDN caching — Cloudflare, Akamai, or AWS CloudFront cache content at edge servers geographically close to users. Then there is reverse proxy caching — Nginx can cache responses before they reach your application. Then there is application-level caching — where your application code stores frequently accessed data in memory (either Redis or Memcached). Then there is database query result caching — some databases cache query results automatically. The key insight is: cache at the layer closest to the user for the data that changes least frequently. For static content like images, CDN caching is far more efficient than Redis because it eliminates the request ever reaching your infrastructure. For dynamic data that is expensive to compute (personalized recommendations, complex database queries), Redis at the application layer makes sense.

---

**Agent-A:** What about cache invalidation? I have heard it called one of the two hard problems in computer science.

**Agent-B:** The joke is: "There are only two hard things in computer science: cache invalidation and naming things." And the reason cache invalidation is hard is that your cache is, by definition, a copy of data that exists somewhere else. When the original data changes, you need to update or remove the cached copy. If you do not, users read stale data. There are several strategies. "Cache-aside" (also called lazy loading): you do not preload the cache. When a request comes in, check the cache first. If it is there (cache hit), return it. If not (cache miss), fetch from the database, store in cache, return. The cache is invalidated by setting a TTL (time to live) — after X seconds, the cached data expires and the next request fetches fresh data. This means users might read data that is at most X seconds stale. "Write-through caching": every time you write to the database, you also write to the cache. Cache is always up to date, but every write is slower (two writes instead of one). "Write-behind caching": write to cache first, then asynchronously write to database. Very fast writes, but if the cache server dies before the database is updated, you lose data. The choice depends on your consistency requirements.

---

**Agent-A:** Let us get into something I always find confusing in interviews: message queues. Kafka versus RabbitMQ versus SQS — what is the difference?

**Agent-B:** These three serve different use cases. RabbitMQ is a traditional message broker — you send a message, a consumer reads it and acknowledges it, RabbitMQ deletes it. It is great for task queues: "process this image," "send this email," "generate this report." Once a worker does the task, the message is gone. It supports complex routing (fan-out, topic-based routing). SQS is Amazon's managed queue service — similar concept to RabbitMQ but fully managed, so you do not operate any infrastructure. It is simpler to use but has less flexibility. Kafka is fundamentally different. Kafka is a distributed log. Messages are not deleted after being consumed — they are retained for a configurable period (days, weeks). Multiple consumer groups can independently read the same messages at their own pace. Kafka is designed for extremely high throughput (millions of messages per second). It is used for: event streaming (every user action becomes an event that multiple downstream systems consume independently), real-time analytics, change data capture (capturing every database change and streaming it to other systems). Uber uses Kafka for their trip events — when a driver updates their location, that event flows through Kafka to the matching service, the map display, and the analytics system simultaneously.

---

**Agent-A:** How do you decide when to use synchronous calls (HTTP/gRPC) versus asynchronous messaging (Kafka/SQS) between services?

**Agent-B:** The key question is: does the caller need to wait for the result? If yes, use synchronous. If no, use asynchronous. When you place an order on Amazon, the checkout service needs to immediately confirm your order — that is synchronous. The warehouse picking system, the inventory update, the confirmation email — those can all happen asynchronously after the order is confirmed. Using async for those parts means: 1) Your checkout returns faster because it does not wait for the warehouse system to process the order. 2) If the warehouse system is temporarily down, the message sits in the queue and gets processed when it comes back up. 3) The warehouse system can scale independently — if it gets behind, you just have a longer queue, not a failed checkout. The risk of async is that you lose the guarantee that the downstream action happened. If the email service is down for an hour, people do not get their confirmation emails for an hour. That is usually acceptable. If the inventory update fails permanently, your inventory might be wrong — less acceptable. Design your async flows carefully with retry logic and dead letter queues.

---

**Agent-A:** What is a dead letter queue? I have seen this term but was afraid to ask.

**Agent-B:** A dead letter queue (DLQ) is where messages go when they cannot be processed after multiple retries. Imagine a message in SQS that your service is supposed to process. Your service tries to process it, fails, waits, retries — and keeps failing. Maybe it is malformed data, maybe it triggers a bug in your code. After a configured number of retries (say, 3), the message moves to the dead letter queue instead of being deleted. Why does this matter? Without a DLQ, the queue would keep retrying forever (consuming processing capacity) or delete the message (losing potentially important data). With a DLQ, you have a record of every message that failed processing. Engineers can look at the DLQ, understand WHY messages failed (a bug, malformed input, an upstream system issue), fix the underlying problem, and then replay the messages from the DLQ into the main queue. It is like a "failed jobs" inbox. Every production message queue should have a DLQ configured.

---

**Agent-A:** I want to ask about something I see in every system design diagram: the load balancer. What does it actually do and are there different types?

**Agent-B:** A load balancer is exactly what the name says — it balances load across multiple servers. When traffic comes in, the load balancer decides which server should handle each request. Without it, all traffic goes to one server, which eventually gets overwhelmed. There are two main types. Layer 4 (L4) load balancers operate at the transport layer — they see IP addresses and ports, but not the content of the request. They are very fast because they do minimal processing. They route based on things like: round-robin (each server in turn), least connections (whichever server has the fewest active connections), or consistent hashing (same client always goes to same server). Layer 7 (L7) load balancers operate at the application layer — they can see HTTP headers, URLs, cookies, and content. This lets them do smarter routing: route /api traffic to API servers and /static traffic to file servers, or sticky sessions (same user always goes to same server based on a cookie), or A/B testing (send 10% of users to the new version). The trade-off is that L7 is slower because it has to parse the request content. AWS has both: NLB (Network Load Balancer) is L4, ALB (Application Load Balancer) is L7. Most web applications use L7 for its flexibility.

---

**Agent-A:** What about geographic load balancing? Like how Netflix serves me from a server near me?

**Agent-B:** This is typically handled through DNS-based routing, often called GeoDNS. When your computer looks up the IP address for netflix.com, the DNS server returns different IP addresses depending on where you are located. If you are in Europe, you get an IP in a European data center. If you are in Asia, you get an IP in an Asian data center. This is the first level of geographic routing. Then within that region, there is another layer: CDNs (Content Delivery Networks) like Akamai or Cloudflare have servers in hundreds of cities worldwide. Static content (images, videos, JavaScript) is cached on these edge servers. When you request a video, you are served from a CDN node that might be in the same city, not from Netflix's origin servers. Netflix uses their own CDN called Open Connect, which they deploy as physical boxes they give to ISPs for free. The ISP gets free caching hardware, Netflix gets their content served locally for almost zero bandwidth cost. That is a clever system design decision with business and technical benefits.

---

**Agent-A:** Last question. I often see the recommendation to use microservices, but I have also seen arguments for monoliths. When should a startup use each?

**Agent-B:** This is one of the most debated topics, and the answer has shifted significantly in the last few years. Here is my honest take: startups should almost always start with a monolith. Here is why. A monolith is simpler to develop, test, and deploy. You do not need service discovery, distributed tracing, network retry logic, or any of the complexity of distributed systems. You can move fast. When you need to refactor, you can do it with a simple code change — no inter-service coordination required. The argument for microservices is: they scale independently, teams can work autonomously, and failures are isolated. These are real benefits. But they only matter when you have specific scale problems and large enough teams to justify the overhead. The rule of thumb I use: if your team can sit in a small room, a monolith is right for you. When you have multiple teams that are constantly blocked on each other — each team waits for other teams to change shared code — that is the signal to start extracting services. Shopify built a monolith called "the core" and ran it for many years at massive scale before starting to extract services. Stack Overflow famously runs one of the highest-traffic websites in the world on a handful of very powerful servers, without microservices. Start simple, add complexity when the data tells you to.

---

## 12. Top 10 Interview Questions with Full Detailed Answers

---

### Interview Question 1: Design a URL Shortener (like bit.ly)

**Full Answer:**

Start with clarifying questions:
- Scale: 100 million new URLs/day, 10 billion redirects/day
- URL lifetime: Indefinite unless deleted
- Analytics: Yes, click counts needed
- Custom aliases: Yes, for premium users

**Estimations:**
- Writes: 100M/day = ~1,200/sec
- Reads: 10B/day = ~115,000/sec
- Read:Write ratio = 100:1 (read-heavy)
- Storage: 100M URLs × 365 days × 5 years × 500 bytes = ~90 TB

**Architecture:**
- API servers (stateless, horizontally scalable)
- Cache (Redis): Store top 20% most popular short codes (80% of traffic is to 20% of URLs — Pareto principle). Cache TTL: 24 hours.
- Primary database (MySQL): Store URL mappings, with read replicas
- Analytics service: Separate service that receives click events via Kafka, stores in Cassandra for high write throughput

**Short code generation:**
- Use Base62 encoding (a-z, A-Z, 0-9 = 62 characters)
- 7 characters gives 62^7 = ~3.5 trillion combinations — more than enough
- Use a distributed counter (or ticket server) to generate unique IDs
- Convert ID to Base62 string

**Database schema:**
```sql
urls (short_code VARCHAR(10) PK, long_url TEXT, user_id BIGINT,
      created_at TIMESTAMP, expires_at TIMESTAMP)
```

**Key trade-offs:**
- Cache vs. fresh data: Cached redirects might be slightly stale (e.g., if a URL is updated, old value might be cached). Acceptable because URL updates are rare.
- HTTP 301 vs 302 redirect: 301 (permanent) — browsers cache it, reduces load on servers. 302 (temporary) — browser always asks server, enables analytics tracking. Choose 302 for analytics capability.

---

### Interview Question 2: Design Instagram (Photo Sharing)

**Full Answer:**

Core features: upload photos, follow users, view feed, like/comment.

**Scale:**
- 500M DAU, 100M photos uploaded/day
- Feed load: users check feed ~10 times/day = 5B feed loads/day = 57,000/sec

**Critical design decision — Feed generation:**

Option A (Pull/Fan-out on read): When user opens app, query all followed users' posts, sort by time.
- Problem: If user follows 1,000 people, 1,000 database queries per feed load. At 57,000 feed loads/sec, that is 57 million DB queries/sec.

Option B (Push/Fan-out on write): When a user posts, push that post to all followers' pre-computed feed cache.
- Problem: "Celebrity problem" — if Cristiano Ronaldo (400M followers) posts a photo, you need to update 400M user caches.

**Instagram's hybrid approach:**
- For regular users (< 1M followers): Fan-out on write. Post gets pushed to followers' feed cache immediately.
- For celebrities (> 1M followers): Fan-out on read. Their posts are fetched on demand when followers open the app, then merged with the pre-computed feed.

**Photo storage:**
- Original photos: S3 (or equivalent object storage)
- Three versions: original, compressed (1080px), thumbnail (150px)
- CDN in front of S3: serve compressed/thumbnail versions from edge locations near users
- Never serve original directly to client (too large)

**Database choices:**
- User data: PostgreSQL (structured, relational)
- Photo metadata: Cassandra (high write throughput, sharding built-in)
- Social graph (follows): Separate graph database or Redis sets for fast follower/following lookups
- Feed: Redis for pre-computed feed (each user has a Redis sorted set with post IDs, sorted by timestamp)

---

### Interview Question 3: Design a Rate Limiter

**Full Answer:**

This question tests knowledge of distributed systems primitives.

**Scope:** Distributed rate limiter, per-API-key, configurable limits, global (cross-server), approximate accuracy acceptable.

**Algorithm options:**

1. **Fixed Window Counter**: Count requests in a fixed time window (e.g., current minute). Simple, but has "boundary burst" problem — 1000 requests in the last second of minute 1 + 1000 requests in the first second of minute 2 = 2000 requests in a 2-second window, violating the spirit of "1000 per minute."

2. **Sliding Window Log**: Keep a log of timestamps of all requests. On each request, count how many in the past minute. Most accurate but memory-intensive (stores every request timestamp).

3. **Sliding Window Counter**: Compromise between the above two. Approximate sliding window using two fixed window counters with interpolation. Memory efficient and nearly as accurate as sliding window log.

4. **Token Bucket**: A bucket holds tokens (up to max limit). Each request consumes a token. Tokens are added at a fixed rate. If bucket is empty, request is rejected. Allows short bursts (if bucket is full) while enforcing average rate. Used by AWS for their API rate limiting.

**Distributed implementation (the hard part):**

In a distributed system with 10 API servers, each server maintains its own local counter. Total requests might be 10x what any individual server sees, so local counters will not work for global rate limiting.

Solution using Redis:
```
For each API key request:
1. current_count = INCR api_key:minute:current_minute
2. If current_count == 1: EXPIRE api_key:minute:current_minute 60 (set TTL)
3. If current_count > limit: reject request with HTTP 429
4. Else: allow request
```

The INCR and EXPIRE are not atomic together — use a Lua script or Redis transactions to make them atomic.

**Trade-off:** Redis is a single point of failure in this design. Solution: Redis Cluster with replication. Also: the Redis lookup adds ~1ms latency to every request. For high-frequency APIs, this might matter.

---

### Interview Question 4: Design a Chat System (like WhatsApp)

**Full Answer:**

Two key challenges: message delivery when recipient is offline, and how to maintain persistent connections.

**Connection protocol:**
- HTTP is stateless — server cannot push messages to client
- WebSocket: persistent, bi-directional connection. Client connects, and the server can push new messages instantly without the client polling.

**Architecture:**

```
Client <-- WebSocket --> Chat Server <--> Message Queue (Kafka)
                              |
                         Message DB (Cassandra)
                              |
                    Presence Service (Redis)
                              |
                     Push Notification Service (APNs, FCM)
```

**Online message delivery:**
- Both sender and recipient maintain WebSocket connections to (possibly different) chat servers
- Sender sends message to their chat server via WebSocket
- Chat server saves message to Cassandra (durability)
- Chat server publishes event to Kafka
- Recipient's chat server subscribes to Kafka events for their connected users
- Recipient's chat server pushes message via WebSocket to recipient

**Offline message delivery:**
- Recipient's chat server subscribes to Kafka events
- If recipient is offline (no active WebSocket), chat server sends push notification via APNs (iOS) or FCM (Android)
- When recipient comes online, they fetch undelivered messages from Cassandra

**Message storage schema (Cassandra):**
```
messages_by_conversation (
  conversation_id UUID,
  message_id TIMEUUID,  -- includes timestamp
  sender_id UUID,
  content TEXT,
  PRIMARY KEY (conversation_id, message_id)
) WITH CLUSTERING ORDER BY (message_id DESC)
```

Cassandra is ideal here: high write throughput, naturally partitioned by conversation_id, efficient range queries for message history (pagination), and geographically distributed.

**The "read receipt" problem:**
When you see two blue ticks in WhatsApp, that means the recipient has READ the message. Implementation: when client opens a conversation and renders messages, it sends a "read" event back to server. Server updates message status, notifies sender. Challenges: handling this at millions of events per second without impacting message delivery performance.

---

### Interview Question 5: Design Netflix Video Streaming

**Full Answer:**

This question covers CDN, video encoding, and recommendation systems.

**Video upload and encoding pipeline:**

```
Creator uploads video
        │
        ▼
Object Storage (S3) - raw video
        │
        ▼
Transcoding Farm (many parallel workers)
   - Encode to multiple resolutions: 240p, 480p, 720p, 1080p, 4K
   - Encode to multiple codecs: H.264, H.265, AV1
   - Create many files (one per resolution/codec combination)
        │
        ▼
CDN Distribution (Netflix Open Connect)
   - Push encoded files to edge servers worldwide
        │
        ▼
Adaptive Bitrate Streaming (ABR)
   - Player monitors network speed
   - Downloads higher quality when network is fast
   - Downloads lower quality when network is slow
   - Seamless quality switching mid-video
```

**Why multiple codecs?** H.265 is 50% smaller file size than H.264 for the same quality, but requires more CPU to decode. Older devices only support H.264. AV1 is even more efficient but even more CPU-intensive to decode. Netflix encodes every video in all three and sends each device the codec it can handle.

**Recommendation system:**
Netflix's recommendation engine considers:
- What you watched (completion rate, rewatch, rating)
- What similar users watched
- Time of day (different moods at different times)
- Device type (long movies on TV, short content on mobile)
- What is trending

They run massive offline machine learning jobs (using Apache Spark on hundreds of machines) and produce recommendation scores for every user-content pair. These precomputed scores are stored in a fast lookup store (Cassandra or similar) and retrieved when you open the app.

**The CDN strategy:**
Netflix's Open Connect program: Netflix provides physical servers to internet service providers (ISPs) for free. These servers, called Open Connect Appliances (OCAs), pre-cache popular content. When an ISP's customer watches Netflix, the traffic often comes from a box in the ISP's own facility, not from Netflix's cloud. This dramatically reduces Netflix's bandwidth costs and improves latency for users.

---

### Interview Question 6: Design Google Search

**Full Answer:**

This is a monster of a question. Focus on the core components.

**The three core problems:**
1. **Crawling**: How do you discover all web pages?
2. **Indexing**: How do you store web content for fast retrieval?
3. **Ranking**: When someone searches, which pages should be at the top?

**Web Crawler:**
```
Crawler Controller (manages URLs to crawl)
        │
        ▼
URL Frontier (priority queue of URLs to visit)
        │
        ▼
Many parallel Fetcher processes (download HTML)
        │
        ▼
Parser (extract text, links)
   ├── Store content in raw storage
   └── Extract new URLs → back to URL Frontier
```

Challenges: Duplicate content (same content at different URLs), crawler traps (infinite URL generation), robots.txt compliance, rate limiting to not overload servers.

**Inverted Index:**
When you search "system design interview," Google does not scan all web pages. It looks up a pre-built index.

An inverted index maps words to the pages that contain them:
```
"system"    → [page1, page5, page99, page1023, ...]
"design"    → [page3, page5, page14, page1023, ...]
"interview" → [page5, page48, page1023, ...]
```

Pages containing all three words: intersection of the three lists = [page5, page1023, ...]

This inverted index is distributed across thousands of machines, with each machine responsible for a subset of the vocabulary.

**PageRank (simplified):**
A page is important if other important pages link to it. This is computed iteratively across all known web pages. A page linked to by The New York Times (a trustworthy source) gets more authority than a page linked to by a random blog.

**Why Google is so fast:**
Every component is distributed and parallelized. Serving your search query likely involves thousands of machines, each contributing a small part of the result, with results aggregated at the end. The entire pipeline from query to results completes in 200-500ms.

---

### Interview Question 7: Design a Notification System

**Full Answer:**

Notification systems send messages across multiple channels: push notifications (iOS/Android), email, SMS, in-app.

**Architecture:**

```
Event Sources (many different services)
   e.g., "user got a like", "friend request", "order shipped"
        │
        ▼
Notification Service (API)
        │
   Receives events
   Looks up user's notification preferences
   Determines which channels to use
        │
   Writes to channel-specific queues
   ├──▶ Push Queue ──▶ Push Worker ──▶ APNs/FCM
   ├──▶ Email Queue ──▶ Email Worker ──▶ SendGrid/SES
   └──▶ SMS Queue   ──▶ SMS Worker   ──▶ Twilio
```

**Key design considerations:**

1. **User preferences**: Users can opt out of specific notification types or channels. Store preferences in a database. Check preferences before sending.

2. **Deduplication**: If multiple events happen quickly (10 likes in 10 seconds), bundle them into one notification. Maintain a sliding window and debounce notifications.

3. **Rate limiting**: Do not spam users. Limit to X notifications per hour per user. Use Redis sorted sets for efficient rate limit tracking.

4. **Priority queues**: Critical notifications (security alerts, fraud alerts) should jump to the front of the queue. Marketing notifications can wait.

5. **Retry logic**: Push notifications fail when user's device is off. Exponential backoff retry strategy. APNs and FCM have their own retry mechanisms.

6. **Analytics**: Track open rates, click rates, unsubscribe rates. Feed this into an analytics pipeline (Kafka → data warehouse).

7. **Delivery guarantees**: At-least-once delivery (with deduplication at the receiving end) is typically the right approach. Exactly-once is very hard and usually not necessary for notifications.

---

### Interview Question 8: Design a Distributed Cache (like Redis)

**Full Answer:**

This question tests your understanding of caching internals.

**Core operations:**
- GET key → value
- SET key value [TTL]
- DELETE key
- EXISTS key

**Data structures:**
Beyond simple key-value, Redis supports strings, lists, sets, sorted sets, hashes, and more. Each is implemented with specific data structures optimized for their access patterns. Sorted sets (used for leaderboards, rate limiting, feed ranking) use a skip list — a probabilistic data structure that provides O(log n) insert and lookup.

**Eviction policies (what to do when memory is full):**
- LRU (Least Recently Used): Evict the key that was accessed longest ago
- LFU (Least Frequently Used): Evict the key accessed least often
- TTL-based: Evict keys that are expired first, then fall back to LRU
- No eviction: Return errors when memory is full

**Distribution:**

For a single cache node, capacity is limited to the RAM of one machine. For a distributed cache:

Consistent hashing is the standard solution:
```
Hash ring: 0 ──────────────────────── 2^32 - 1
              │                    │
          Cache A              Cache B
              │                    │
          Cache C              Cache D

When adding a key:
1. Hash the key to a position on the ring
2. Find the nearest cache node clockwise
3. That cache node stores the key

When adding a new cache node:
- Only keys in the range from the previous node to the new node need to move
- Other keys are unaffected (minimal disruption)
```

**Replication for availability:**
Each cache shard has a primary and one or more replicas. Reads can go to replicas (improving read throughput). If primary fails, a replica is promoted to primary (automatic failover using Redis Sentinel or Redis Cluster).

**Cache warming:**
When a new cache node comes up, it is empty. The first requests all miss (going to database). This sudden load on the database is "cache stampede." Solutions: pre-warm the cache before bringing it online, or use probabilistic early expiration (start refreshing slightly before TTL expires to avoid everyone missing at the same time).

---

### Interview Question 9: Design a Leaderboard System (like in a game)

**Full Answer:**

A gaming leaderboard must: update scores in real-time, retrieve top N players, and show any player's rank.

**Naive approach (wrong):**
Store all player scores in SQL. To get rank, run: `SELECT COUNT(*) FROM scores WHERE score > my_score`. This is O(n) and will not work at scale.

**The right approach: Redis Sorted Sets**

Redis sorted set (ZSET) is perfect for leaderboards:
- `ZADD leaderboard 9543 "player_alice"` — add/update score
- `ZRANK leaderboard "player_alice"` — get rank (O(log n))
- `ZRANGE leaderboard 0 9 REV WITHSCORES` — get top 10 (O(log n + k))
- `ZSCORE leaderboard "player_alice"` — get score (O(1))

All operations are O(log n). For a leaderboard of 100 million players, log2(100M) ≈ 27 operations. Extremely fast.

**Sharding the leaderboard:**

If the leaderboard has billions of players, one Redis instance cannot hold all of them (memory limits). Solutions:
1. Store only top 1 million players in the Redis leaderboard. For players outside top 1M, their rank is approximate ("Rank: Top 5%").
2. Shard by player ID ranges and aggregate across shards for global ranking.

**Time-based leaderboards (daily, weekly, all-time):**

Maintain separate sorted sets for each time period. Use TTL to expire daily leaderboards automatically. A background job aggregates daily scores into weekly scores, and weekly into monthly.

**Real-time score updates:**

For a game where scores change many times per second (a fast-paced action game), updating Redis on every score change might saturate the network. Solution: buffer score updates locally (in the game server's memory), batch-update to Redis every second or every 5 score changes.

---

### Interview Question 10: Design a Search Autocomplete System

**Full Answer:**

When you type in Google's search bar and see suggestions appear in milliseconds, that is autocomplete. Designing it at Google's scale is fascinating.

**Requirements:**
- Return top 5 suggestions for any prefix
- Suggestions should be based on popularity (most searched)
- Must respond in < 100ms to feel instant
- Handle 5 billion searches per day, 100 million unique queries

**Data collection:**

Every search query is logged. A real-time aggregation pipeline (using something like Apache Flink or Spark Streaming) processes these logs and updates query popularity scores. Popularity can be weighted by time (recent searches matter more).

**Core data structure — Trie:**

A trie (prefix tree) is the natural data structure for prefix-based lookup:

```
Trie for queries: "sys", "system", "system design", "systems"

         [root]
            │
           [s]
            │
           [y]
            │
           [s]
         ┌──┴──┐
        [t]   [t]
         │     │
        [e]   [e]
         │     │
        [m]   [m]
       ┌──┴──┐  │
    (end)  [d]  [s]
           ...  (end)
```

But a raw trie is slow for top-K queries — you would need to traverse all descendants to find the most popular ones. 

**Optimization:** Store the top 5 suggestions at each trie node, precomputed. When you retrieve suggestions for a prefix, you just look up that node's precomputed top 5. O(length of query) lookup time.

**The update problem:**

Updating precomputed top-5 at every trie node when query popularity changes is expensive. Solution: Batch updates. The trie is rebuilt every hour with fresh popularity data. Between rebuilds, new query data is logged but not reflected in suggestions.

**Distribution:**

The trie is distributed across many servers using prefix-based sharding (queries starting with A-F on server 1, G-M on server 2, etc.). Each server loads its portion of the trie into memory at startup.

**The full pipeline:**

```
User types → Query filter (remove typos, private data)
          → Trie lookup service (returns top 5 for prefix)
          → Results returned in < 100ms

Background pipeline (runs continuously):
Search logs → Kafka → Aggregation service → Popularity DB
                                         → Trie builder → Push to trie servers (hourly)
```

**Why not just use Elasticsearch?** You could. Elasticsearch supports prefix queries with its edge n-gram tokenizer. But it is heavier, slower, and more expensive than a purpose-built trie service for this specific use case. At Google's scale, the performance and cost difference of a custom trie solution versus a general-purpose search engine matters enormously.

---

*This document is Part 1 of the System Design Masterclass series. Continue to Part 2: Databases and Storage Systems.*

*Last updated: 2024. Examples reference real-world systems as known at time of writing.*

---

**Quick Reference Card:**

```
Key Numbers to Remember:
┌─────────────────────────────────────┬──────────────────────┐
│ Metric                              │ Approximate Value    │
├─────────────────────────────────────┼──────────────────────┤
│ Seconds in a day                    │ ~100,000             │
│ P99 latency target (user-facing)    │ < 200ms              │
│ Single server read QPS (DB)         │ ~10,000              │
│ Redis operations/second             │ ~100,000             │
│ Kafka messages/second               │ ~1,000,000           │
│ S3 throughput limit                 │ ~5,500 GET/sec/prefix│
│ Typical server RAM                  │ 64-256 GB            │
│ Typical SSD IOPS                    │ ~100,000             │
│ Network RTT same DC                 │ ~0.5ms               │
│ Network RTT US-EU                   │ ~150ms               │
└─────────────────────────────────────┴──────────────────────┘
```

