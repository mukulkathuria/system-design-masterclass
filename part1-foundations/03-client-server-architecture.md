# Client-Server Architecture: The Foundation of Every App You Use

> **Part 1, Chapter 3** | System Design Masterclass  
> Estimated reading time: 45–60 minutes  
> Difficulty: Beginner → Intermediate

---

## Table of Contents

1. [What is a Client? What is a Server? (Beyond the Obvious)](#1-what-is-a-client-what-is-a-server)
2. [The Request-Response Cycle in Extreme Detail](#2-the-request-response-cycle-in-extreme-detail)
3. [Stateless vs Stateful Servers](#3-stateless-vs-stateful-servers)
4. [Session Management — Cookies, Sessions, JWT Tokens](#4-session-management)
5. [P2P vs Client-Server Architecture](#5-p2p-vs-client-server-architecture)
6. [3-Tier Architecture](#6-3-tier-architecture)
7. [N-Tier Architecture](#7-n-tier-architecture)
8. [Thin Client vs Thick Client](#8-thin-client-vs-thick-client)
9. [How Real Companies Structure This](#9-how-real-companies-structure-this)
10. [Scalability Limitations and How to Break Through Them](#10-scalability-limitations-and-how-to-break-through-them)
11. [Agent Discussion](#agent-discussion)
12. [Top 10 Interview Questions](#top-10-interview-questions)

---

## 1. What is a Client? What is a Server?

### The Common Answer (and Why It's Incomplete)

Most people say: "A client is your browser. A server is a computer in a data center."

That's not wrong. But it's like saying "a car is a metal box with wheels." Technically correct, practically useless for understanding what's really happening.

Let's go deeper.

### The Real Definition: It's About Roles, Not Hardware

A **client** is anything that *initiates a request* and *consumes a service*.  
A **server** is anything that *listens for requests* and *provides a service*.

This is a **relationship**, not a type of machine.

Think of it like a restaurant:
- You (the customer) walk in, look at the menu, and say "I'll have the pasta." You are the **client**.
- The kitchen receives your order, prepares it, and sends it back. The kitchen is the **server**.

The kitchen doesn't come to your table and spontaneously hand you food. It waits. It listens. It responds. That's the server role.

Now here's where it gets interesting: **the same machine can be both a client and a server at the same time.**

### Real Example: Instagram's Internal Services

When you open Instagram on your phone:

1. Your phone (client) asks Instagram's API server for your feed.
2. Instagram's API server (now acting as a **client**) asks the database server for your posts.
3. Instagram's API server (now acting as a **client** again) asks the recommendation service for ads to insert.
4. Instagram's API server (now back to being a **server**) assembles all of this and sends it back to your phone.

```
Your Phone          Instagram API        Database Server
(Client)  --------> (Server + Client) -> (Server)
          <--------                   <-
```

The API server wears two hats. This happens constantly in modern systems.

### Servers Are Not Special Computers

Here is a misconception worth killing early: **a server is not a special type of computer**.

Your laptop right now could be a server. Run `python -m http.server 8080` in your terminal and your laptop becomes a web server. Any machine that runs server software and listens for incoming connections becomes a server.

The reason companies use dedicated "server hardware" in data centers is for:
- **Reliability** (they run 24/7 without being turned off)
- **Network proximity** (fast internet connections)
- **Scalability** (you can add more of them)
- **Management** (easier to monitor and maintain)

But conceptually? Your phone and a $100,000 rack-mounted server from Dell are both equally capable of playing either role.

### Types of Servers (By What They Serve)

| Server Type | What It Does | Real Example |
|-------------|--------------|--------------|
| Web Server | Serves HTML, CSS, JS files | Nginx serving Netflix's homepage |
| Application Server | Runs business logic | Django/Node.js processing your Uber ride request |
| Database Server | Stores and retrieves data | PostgreSQL storing your tweets |
| File Server | Stores and serves files | Amazon S3 hosting your Instagram photos |
| Cache Server | Stores frequently-accessed data in memory | Redis caching Twitter's trending topics |
| Mail Server | Sends and receives emails | Gmail's SMTP servers |
| DNS Server | Translates domain names to IP addresses | Google's 8.8.8.8 DNS server |
| CDN Edge Server | Delivers content from nearby locations | Cloudflare serving Netflix video from a server near you |

### Types of Clients (By How They Work)

| Client Type | Example | How it works |
|-------------|---------|--------------|
| Web Browser | Chrome, Firefox, Safari | Downloads HTML/JS, renders UI locally |
| Mobile App | Instagram iOS app | Native code running on your device |
| Desktop App | Slack for Mac | Native app, heavier local processing |
| API Client | A Python script calling Twitter API | No UI, just raw HTTP requests |
| IoT Device | Nest thermostat | Tiny device sending sensor readings to a server |
| Another Server | Instagram's API calling its own database | Machine-to-machine communication |

---

## 2. The Request-Response Cycle in Extreme Detail

### The Big Picture First

Every time you do anything on the internet — click a link, send a message, search for something — the same fundamental pattern plays out:

1. Client sends a **request**
2. Request travels across a **network**
3. Server **receives** the request
4. Server **processes** it
5. Server sends back a **response**
6. Response travels back across the **network**
7. Client **receives** and **displays** the response

Simple to say. Wildly complex under the hood. Let's trace exactly what happens when you type `www.google.com` and press Enter.

### Step 1: DNS Resolution — "Where Does This Server Live?"

Before your browser can talk to Google, it needs to know Google's IP address. Domain names like `google.com` are human-friendly, but computers communicate using IP addresses like `142.250.80.46`.

This is the **Domain Name System (DNS)** — think of it as the internet's phone book.

```
You type: www.google.com
              |
              v
    [Browser checks its own cache]
    "Have I looked this up recently?"
              |
         If not cached:
              |
              v
    [Operating System checks its cache]
    "Has anyone on this computer asked recently?"
              |
         If not cached:
              |
              v
    [Ask your Router / ISP's DNS server]
    "Hey, what's the IP for google.com?"
              |
         If it doesn't know:
              |
              v
    [Ask Root DNS Servers]
    "Who handles .com domains?"
              |
              v
    [Ask .com TLD DNS Servers]
    "Who handles google.com?"
              |
              v
    [Ask Google's Authoritative DNS]
    "What's the IP for www.google.com?"
              |
              v
    Returns: 142.250.80.46
```

This entire process typically takes **less than 50 milliseconds**. Results are cached at each level so future requests are instant.

### Step 2: TCP Connection — "Establishing a Communication Channel"

Now your computer knows where Google is. But before you can exchange any data, you need to establish a reliable connection using TCP (Transmission Control Protocol).

TCP uses a **three-way handshake** — like both sides confirming they can hear each other before starting a conversation:

```
Your Computer                    Google's Server
      |                                |
      |------- SYN ------------------>|   "Hello, want to talk?"
      |                                |
      |<------ SYN-ACK ---------------|   "Yes! I hear you. Do you hear me?"
      |                                |
      |------- ACK ------------------>|   "Yes! Let's go."
      |                                |
   [Connection established — ready to send data]
```

- **SYN** = Synchronize (I want to start a connection)
- **ACK** = Acknowledge (I received your message)
- **SYN-ACK** = Both at once (I confirm + I want to talk too)

If the site uses HTTPS (which virtually all do now), there's an **additional TLS handshake** here to set up encryption. This adds one or two more round trips but ensures your data is encrypted in transit.

### Step 3: The HTTP Request — What You Actually Send

Once connected, your browser sends an HTTP request. Here's what that actually looks like, byte for byte:

```
GET /search?q=system+design HTTP/1.1
Host: www.google.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/120.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
Cookie: PREF=f6=40000000; NID=511=abc123...
Cache-Control: max-age=0
```

Let's break this down:

**Line 1 — The Request Line:**
- `GET` = the HTTP method (what kind of request this is)
- `/search?q=system+design` = the path and query parameters
- `HTTP/1.1` = the protocol version

**HTTP Methods (the verbs of the web):**

| Method | Purpose | Real Example |
|--------|---------|--------------|
| GET | Retrieve data | Loading your Twitter feed |
| POST | Send data to create something | Posting a new tweet |
| PUT | Replace an entire resource | Updating your entire profile |
| PATCH | Update part of a resource | Changing just your bio |
| DELETE | Remove something | Deleting a tweet |
| HEAD | Like GET but no body | Checking if a file exists |
| OPTIONS | Ask what methods are allowed | Used by browsers for CORS preflight |

**The Headers (metadata about the request):**
- `Host`: which website (one server can host many sites)
- `User-Agent`: identifies what kind of client is making the request
- `Accept`: what types of content the client can handle
- `Cookie`: any stored cookies being sent back to the server
- `Authorization`: credentials (if this is a protected endpoint)

**The Body (for POST/PUT/PATCH requests):**
```json
{
  "username": "johndoe",
  "tweet": "Just learned about client-server architecture!",
  "media_ids": []
}
```

### Step 4: The Journey Through the Network

Your request doesn't teleport directly to Google. It travels through many intermediate systems:

```
Your Computer
     |
     | (WiFi or Ethernet)
     v
Your Router (192.168.1.1)
     |
     | (Your ISP's network)
     v
ISP's Gateway Router
     |
     | (Backbone internet infrastructure)
     v
[Multiple routers passing packets along]
     |
     | (Google's network)
     v
Google's Load Balancer
     |
     | (Google's internal network)
     v
Google's Web Server
```

Each "hop" through a router takes microseconds. Crossing the Atlantic takes about 70ms just for the speed-of-light limitation in fiber optic cables.

### Step 5: Server Processing

When the request arrives at Google's servers, a huge amount of work happens:

```
Request Arrives at Load Balancer
           |
           v
[Load Balancer decides which server]
           |
           v
[Web Server receives request]
           |
           v
[Authentication middleware: Is this user logged in?]
           |
           v
[Rate limiting: Is this user making too many requests?]
           |
           v
[Routing: Which handler function processes /search?]
           |
           v
[Business Logic: Run the search algorithm]
           |
           v
[Database Query: Fetch relevant results]
           |
           v
[Cache Check: Are results cached? If so, skip DB query]
           |
           v
[Assemble Response: Format results as HTML or JSON]
           |
           v
[Send Response back to client]
```

For Google Search, this involves enormous complexity: crawling billions of pages, ranking by hundreds of signals, personalizing results for you specifically — all typically in under 200 milliseconds.

### Step 6: The HTTP Response

The server sends back a structured response:

```
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
Content-Length: 48321
Date: Thu, 19 Jun 2026 10:30:00 GMT
Cache-Control: private, max-age=0
Set-Cookie: HSID=AY....; Path=/; Expires=...
X-XSS-Protection: 0
Transfer-Encoding: chunked
Content-Encoding: gzip

[HTML content of the page follows here...]
```

**HTTP Status Codes — the server's emotional state:**

| Range | Meaning | Common Examples |
|-------|---------|-----------------|
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirect | 301 Moved Permanently, 302 Found |
| 4xx | Client Error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests |
| 5xx | Server Error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

### Step 7: Browser Rendering

When the HTML arrives, the browser doesn't just display it. It:

1. **Parses the HTML** — builds a DOM (Document Object Model) tree
2. **Fetches additional resources** — makes new requests for CSS files, JavaScript files, images
3. **Parses CSS** — builds a CSSOM (CSS Object Model)
4. **Runs JavaScript** — which might make even MORE HTTP requests to APIs
5. **Renders the page** — combines DOM + CSSOM into a visual layout
6. **Handles user interactions** — click a link? Start the whole process again

For a typical modern web page, this results in **50–200 separate HTTP requests** just to load one page.

---

## 3. Stateless vs Stateful Servers

### The Core Problem: Servers Have Bad Memory

Imagine calling a customer service line. The agent picks up, you explain your problem, they put you on hold — and when someone picks back up, it's a different agent who has no idea who you are or what you were just discussing. You have to start over.

Maddening, right?

That's what happens with a **stateless server**. Each request is treated as if it's the first time the server has ever seen you.

Now imagine a different company: the agent remembers everything about your account, your past calls, your preferences. You pick up exactly where you left off. That's a **stateful server**.

### Stateless Servers: Amnesia by Design

In a **stateless** architecture, the server stores **zero information** about past requests between interactions. Every request must carry everything the server needs to process it.

```
Request 1:
Client --> "Hello, I am User #1234, I want my feed"
Server --> "Here is your feed" [then forgets User #1234 exists]

Request 2 (1 second later, same client):
Client --> "Hello, I am User #1234, I want to like post #567"
Server --> "OK, post #567 liked" [then forgets again]
```

The client must re-identify itself on every single request. This is how REST APIs work. This is how HTTP was designed.

**Why would you WANT a server with amnesia?**

Because it makes scaling dramatically easier.

```
                         +----------+
                         | Server A |
                    /--> |          |
Client Request 1   /     +----------+
       ---------->
                   \     +----------+
                    \--> | Server B |
                         |          |
                         +----------+

Client Request 2 (same client)
       ---------->
                   \     +----------+
                    \--> | Server C |  <-- Different server! That's fine.
                         |          |
                         +----------+
```

Since no server holds state about the client, it doesn't matter which server handles each request. You can add or remove servers freely. The load balancer can send requests anywhere.

**HTTP is stateless by design.** This was a deliberate choice by Tim Berners-Lee and the early web architects. It made the web scale to billions of users.

### Stateful Servers: They Remember You

A **stateful server** keeps track of client state between requests. The classic example is a traditional bank's customer service system, or an old-school multiplayer game server.

```
Client connects to Server A:
  Request 1: "Login with username/password"
  Server A: "OK, I've logged you in. I'm keeping track of your session."
  
  Request 2: "Show me my account balance"
  Server A: "I remember you're logged in. Here's $1,234.56."
  
  Request 3: "Transfer $100 to account #789"
  Server A: "I remember you're authorized. Transferring..."
```

This feels natural. But what happens when Server A crashes?

```
Server A crashes mid-session
         |
         v
Client sends Request 4 to Server B
Server B: "Who are you? I have no record of you. Please log in again."
```

The client loses their entire session. This is called the **sticky session problem**.

### The Sticky Session Problem

Some companies solve stateful scaling by using **sticky sessions** (also called **session affinity**): the load balancer always routes a particular client to the same server.

```
Load Balancer
     |
     |-- Client A always goes to --> Server 1
     |-- Client B always goes to --> Server 2
     |-- Client C always goes to --> Server 3
```

This works but creates problems:
- If Server 1 goes down, all of Client A's session data is lost
- Server 1 might get overwhelmed while Server 2 is idle (uneven distribution)
- You can't easily add new servers mid-session

### The Modern Solution: Stateless Servers + External State Store

The industry standard today: **make the server stateless, but store state externally**.

```
                    +----------+
                    | Server A | \
                    +----------+  \
                                   \  +-----------+
Client -------> Load Balancer  ------> | Redis     |
                                   /  | (State    |
                    +----------+  /   | Store)    |
                    | Server B | /    +-----------+
                    +----------+
```

The server looks up state from Redis (or a database) on each request. This way:
- Any server can handle any request (because state is in Redis, not the server)
- Servers can be added/removed without losing anyone's session
- One server crashing doesn't lose any user's data

This is exactly what **Facebook, Instagram, Twitter, and Netflix** do. Their API servers are intentionally stateless. All session state lives in distributed caches.

### Comparison Table

| Aspect | Stateless | Stateful |
|--------|-----------|---------|
| Scaling | Easy — add any server | Hard — need sticky sessions or external state |
| Failure recovery | Easy — any server handles it | Hard — sessions lost on server crash |
| Server complexity | Lower | Higher |
| Network overhead | Higher (client sends full context each time) | Lower (server remembers) |
| Real-time capabilities | Harder (need workarounds like WebSockets) | Easier |
| Good for | REST APIs, web apps | Real-time games, trading platforms, live chat |

---

## 4. Session Management

### The Problem: HTTP is Stateless But Users Want to Stay Logged In

HTTP doesn't remember you. But when you log into Instagram, you don't want to re-enter your password every time you scroll down. How does this work?

Three main approaches: Cookies + Sessions, and JWT Tokens.

### Approach 1: Server-Side Sessions with Cookies

This is the classic approach used for decades.

**Step-by-Step:**

```
1. User submits login form:
   POST /login
   Body: { username: "alice", password: "secret123" }

2. Server verifies credentials:
   - Hash the password: sha256("secret123") = "abc..."
   - Look up user in database: SELECT * FROM users WHERE username = 'alice'
   - Compare hashed password: matches!

3. Server creates a session:
   - Generates random session ID: "sess_abc123xyz789"
   - Stores in Redis: { "sess_abc123xyz789": { userId: 42, loggedInAt: ..., role: "user" } }
   - Sets a cookie in the response:

   HTTP Response:
   Set-Cookie: sessionId=sess_abc123xyz789; HttpOnly; Secure; SameSite=Strict

4. Browser stores the cookie and sends it with every future request:

   GET /feed
   Cookie: sessionId=sess_abc123xyz789

5. Server looks up the session:
   - Reads sessionId from cookie
   - Looks up in Redis: { userId: 42, role: "user" }
   - Fetches Alice's feed
```

**The Cookie itself is just a key — like a coat check ticket.** The real data lives on the server (in Redis).

**Cookie Security Flags:**

| Flag | What It Does | Why It Matters |
|------|-------------|----------------|
| HttpOnly | JS cannot read this cookie | Prevents XSS attacks from stealing sessions |
| Secure | Only sent over HTTPS | Prevents interception over HTTP |
| SameSite=Strict | Only sent to same domain | Prevents CSRF attacks |
| Expires/Max-Age | When the cookie expires | Controls how long session lasts |

### Approach 2: JWT (JSON Web Tokens) — Stateless Sessions

JWT is a fundamentally different approach. Instead of storing session data on the server, **you store it in the token itself**, and the client carries it around.

**A JWT looks like this:**
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjQyLCJyb2xlIjoidXNlciIsImV4cCI6MTczNTY4OTYwMH0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

It's three base64-encoded parts separated by dots:

```
HEADER.PAYLOAD.SIGNATURE

Header:  {"alg": "HS256", "typ": "JWT"}
Payload: {"userId": 42, "role": "user", "exp": 1735689600}
Signature: HMACSHA256(base64(header) + "." + base64(payload), SECRET_KEY)
```

**How JWT authentication works:**

```
1. User logs in:
   POST /login { username: "alice", password: "secret" }

2. Server verifies credentials, then creates a JWT:
   - Encodes userId, role, expiry into payload
   - Signs with secret key (only the server knows this key)
   - Returns JWT to client

3. Client stores JWT (in localStorage or a cookie)

4. Client sends JWT with every request:
   GET /feed
   Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

5. Server verifies the JWT:
   - Checks the signature using the secret key
   - If signature is valid, the data inside can be trusted
   - Extracts userId: 42, role: "user" from payload
   - Serves the feed

NO DATABASE LOOKUP NEEDED TO VERIFY THE SESSION.
```

**Why is this powerful for scaling?**

Because ANY server can verify a JWT without talking to a central session store. The signature verification is pure math — just the secret key and the token itself.

```
        +----------+
        | Server A | -- Can verify JWT independently
        +----------+
             |
Load    +----------+
Balancer| Server B | -- Can verify JWT independently  
        +----------+
             |
        +----------+
        | Server C | -- Can verify JWT independently
        +----------+

No Redis needed for session lookup!
```

### JWT vs Server-Side Sessions: When to Use Which

| Consideration | Server-Side Sessions | JWT |
|--------------|---------------------|-----|
| Revoking a session (logout) | Easy — delete from Redis | Hard — token is valid until expiry |
| Scaling | Needs shared Redis | Easy — stateless verification |
| Token size | Tiny (just a random ID) | Larger (contains data) |
| Security on compromise | Just delete the session | Can't invalidate without blacklist |
| Microservices | Harder (need shared session store) | Easier (each service verifies independently) |
| Real-world user | Traditional web apps | Modern SPAs, mobile apps, microservices |

**Instagram** uses a combination: JWTs for API access tokens (short-lived, easy to verify), and server-side sessions with Redis for long-lived web sessions where revocation matters.

**The dirty secret about JWT revocation:** If a user's account gets hacked and you issue them a new JWT, the attacker's stolen JWT is still valid until it expires. You need a "token blacklist" — which is essentially just a Redis store again. Many companies end up with a hybrid approach.

---

## 5. P2P vs Client-Server Architecture

### Client-Server: The Monarchy Model

In client-server, all power is centralized:

```
                    [Server]
                   /  |  |  \
                  /   |  |   \
              Client Client Client Client
```

Every client connects to the server. The server is the single source of truth. The server does the heavy lifting.

**Real example: YouTube**

When you watch a YouTube video:
1. Your browser (client) requests the video from YouTube's servers
2. YouTube's servers stream the video to you
3. YouTube pays for ALL the bandwidth

This is enormously expensive. YouTube serves over 1 billion hours of video daily. At roughly 1-5 Mbps per stream, that's petabytes of bandwidth per day, all flowing out of Google's data centers.

### P2P: The Democracy Model

In Peer-to-Peer, every participant is both a client AND a server:

```
[Peer A] <---------> [Peer B]
    ^    \         /    ^
    |     \       /     |
    |      [Peer C]     |
    |     /       \     |
    v    /         \    v
[Peer D] <---------> [Peer E]
```

There's no central server. Every peer downloads data from other peers AND uploads data to other peers simultaneously.

**Real example: BitTorrent**

When you download a Linux ISO via BitTorrent:
1. You connect to a "tracker" (a small coordination server) that gives you a list of peers
2. You download pieces of the file from dozens of peers simultaneously
3. As soon as you have pieces, you start uploading them to other peers who need them
4. The file originates from "seeders" — people who have the complete file

```
[Seeder A]  [Seeder B]  [Seeder C]
    \           |           /
     \          |          /
      [You (downloading)]
     /          |          \
    /           |           \
[Peer X]   [Peer Y]   [Peer Z]
(also downloading from you)
```

**The bandwidth miracle:** You are now helping distribute the file. Your upload bandwidth serves other users. The original seeder only needs to upload the file once (or a few times), and then the swarm handles distribution.

This is why a new Ubuntu release can be downloaded by millions of people without Canonical (Ubuntu's company) needing million-server infrastructure. The users ARE the infrastructure.

### When P2P Beats Client-Server

| Scenario | Why P2P Wins |
|----------|--------------|
| Large file distribution | Bandwidth cost scales with number of peers, not just servers |
| Content that's popular in bursts (game releases, OS updates) | Swarm handles demand spikes naturally |
| Censorship-resistant systems | No central server to block or shut down |
| Decentralized systems (crypto) | No single point of control |
| Reducing infrastructure costs | Users contribute their upload bandwidth |

### When Client-Server Beats P2P

| Scenario | Why Client-Server Wins |
|----------|----------------------|
| Need to control content | P2P gives you no control over what peers share |
| Low-latency responses needed | P2P has discovery overhead |
| Need authentication and authorization | Hard to enforce in P2P |
| Need reliable availability | P2P depends on peers being online |
| Privacy is paramount | In P2P, your IP is exposed to other peers |
| Consistent user experience | Server-controlled quality vs peer-dependent quality |

### Hybrid P2P: How WhatsApp and Zoom Work

Modern apps often use a **hybrid approach**:

```
WhatsApp:
- Uses servers for: user discovery, message routing, encryption key exchange, storage
- Uses direct P2P for: actual media/file transfer between two parties (where possible)

Zoom:
- Uses servers for: meeting coordination, participant discovery, fallback relay
- Tries P2P for: direct video streams between participants
- Falls back to server relay if P2P fails (NAT traversal issues, firewalls)
```

### The Napster vs BitTorrent Lesson

**Napster** (the original music-sharing service) was P2P but with a centralized index server that tracked which files each peer had.

```
Napster:
Peer A, B, C, D --- all register their files ---> Central Index Server
Peer D wants a file:
  1. Ask Central Index Server "who has X?"
  2. Server says "Peer B has it"
  3. Connect to Peer B directly and download
```

The RIAA shut down Napster by suing them and forcing them to shut down the central index server. Without the index, nobody could find files.

**BitTorrent** learned from this: the `.torrent` file (or magnet link) already contains the information needed to find peers. There's still a "tracker" but it's optional — the DHT (Distributed Hash Table) protocol lets peers find each other without any central tracker at all.

This made BitTorrent legally much harder to kill. There's no single throat to choke.

---

## 6. 3-Tier Architecture

### The Standard Architecture for Every Web Application

Almost every web app you've ever used follows some version of 3-tier architecture. Understanding this is non-negotiable for any software engineer.

The three tiers are:

```
+------------------+
|  PRESENTATION    |  <-- What the user sees and interacts with
|  TIER            |
+------------------+
         |
         | (HTTP/HTTPS)
         |
+------------------+
|  BUSINESS LOGIC  |  <-- The rules of the application
|  TIER            |
|  (Application    |
|   Server)        |
+------------------+
         |
         | (Database protocol: SQL, MongoDB wire, etc.)
         |
+------------------+
|  DATA TIER       |  <-- Where data is stored persistently
|  (Database)      |
+------------------+
```

### Tier 1: Presentation Layer

This is everything the user directly sees and interacts with.

**In a web app:** The browser rendering HTML, CSS, and JavaScript.  
**In a mobile app:** The iOS or Android UI code.  
**In a desktop app:** The native UI components.

The presentation layer is responsible for:
- Displaying data to the user
- Capturing user inputs
- Basic input validation (did they fill in required fields?)
- Making API calls to the business logic tier
- Handling UI state (loading spinners, error messages)

**What the presentation layer does NOT do:**
- It does not enforce business rules ("Is this user allowed to delete this post?")
- It does not directly access the database
- It does not store sensitive data (passwords, payment info)

**Instagram's Presentation Layer:**

The Instagram iOS app is built in Objective-C and Swift. It handles:
- Rendering your feed (infinite scroll)
- Playing videos (using AVKit)
- Displaying Stories
- Handling touch events (like, comment, share)
- Making API calls to Instagram's servers

When you double-tap to like a photo, the app optimistically marks it as liked *immediately* (before hearing back from the server), then sends a POST request to the API. This is called **optimistic UI updating** and makes the app feel instant.

### Tier 2: Business Logic Layer (Application Server)

This is the brain of the application. All the rules that define what the application does live here.

**Examples of business logic:**
- "A user can only post 2,200 characters per tweet" (Twitter)
- "A ride can only be requested if the user has a valid payment method" (Uber)
- "Show ads that match the user's interests but not their exact location" (Instagram)
- "If a payment fails, retry 3 times before canceling the order" (Amazon)

The application server:
- Receives requests from the presentation tier
- Validates input thoroughly
- Enforces authorization ("Is this user allowed to do this?")
- Applies business rules
- Orchestrates calls to multiple data sources
- Assembles and returns responses

**What the application server does NOT do:**
- It does not directly expose a database connection to the client
- It does not handle pixel-level rendering
- It does not (in modern architecture) store persistent data itself

**Instagram's Business Logic Layer:**

Instagram runs their main application on a Python stack (originally Django), deployed on thousands of servers. When you post a photo, the application server:

1. Validates the image format and size
2. Checks you haven't violated posting limits
3. Runs the image through NSFW detection (ML model)
4. Stores the image in object storage (originally their own, now some on AWS S3)
5. Creates a database record with post metadata
6. Invalidates cached feed data for your followers
7. Triggers async jobs to resize the image to multiple resolutions
8. Returns success to your app

All of this happens before you see the "Posted!" confirmation.

### Tier 3: Data Layer

This is where data lives permanently. Everything that needs to persist beyond a single request lives here.

The data layer typically includes:
- **Primary Database** (PostgreSQL, MySQL, MongoDB) — the source of truth
- **Cache** (Redis, Memcached) — frequently accessed data in memory
- **Object Storage** (S3, GCS) — large files like images and videos
- **Search Index** (Elasticsearch) — for full-text search capabilities
- **Data Warehouse** (Snowflake, BigQuery) — analytics and reporting

**The separation principle:** The data layer should not know anything about business rules or presentation. It just stores and retrieves data as efficiently as possible.

### Full 3-Tier Architecture Diagram: Instagram Feed Load

```
+--------------------+
| iPhone App         |
| (Presentation)     |
|                    |
| User opens app --> |
| Show loading     . |
+--------------------+
         |
         | GET /feed?userId=42&cursor=latest
         | Authorization: Bearer eyJ...
         v
+--------------------+
| API Server         |
| (Business Logic)   |
|                    |
| 1. Verify JWT      |
| 2. Extract userId  |
| 3. Check rate limit|
| 4. Load feed logic |
| 5. Call data tier  |
+--------------------+
     /    |    \
    /     |     \
   v      v      v
+------+ +------+ +----------+
|Redis | | Main | |Instagram |
|Cache | |  DB  | | CDN      |
|      | |      | |(images)  |
|Feed  | |Posts,| |          |
|cache | |Users | |photo.jpg |
+------+ +------+ +----------+
   |         |         |
   \         |        /
    \        |       /
     v       v      v
+--------------------+
| API Server         |
| Assembles response |
| {posts: [...],     |
|  nextCursor: ...}  |
+--------------------+
         |
         v
+--------------------+
| iPhone App         |
| Renders feed       |
| Shows photos       |
+--------------------+
```

### Benefits of 3-Tier Architecture

| Benefit | Explanation |
|---------|-------------|
| Separation of concerns | Each tier has one job and does it well |
| Independent scaling | Scale only the tier that's overloaded |
| Independent development | Frontend and backend teams work in parallel |
| Security | Database is never directly accessible from the internet |
| Technology flexibility | Can change database without touching the UI |
| Testability | Each tier can be tested independently |

### Limitations of 3-Tier Architecture

| Limitation | Problem |
|------------|---------|
| Network latency | Extra hop between presentation and logic |
| Single business logic bottleneck | All requests go through the same tier |
| Monolithic business logic | Can become complex and hard to manage |
| Deployment coupling | Business logic changes require full redeploy |

---

## 7. N-Tier Architecture

### When Three Layers Aren't Enough

3-tier works great for small to medium applications. But as companies grow, the business logic tier becomes a massive, tangled monolith. Netflix, Amazon, and Google have evolved beyond 3-tier into N-tier (also called multi-tier or microservices) architectures.

### Adding More Tiers

**4-Tier: Separating Web from Application**

```
+------------------+
| Browser / App    |  Tier 1: Presentation
+------------------+
         |
+------------------+
| Web Server       |  Tier 2: Web Tier
| (Nginx)          |  Serves static files, handles SSL, routes requests
+------------------+
         |
+------------------+
| Application      |  Tier 3: Business Logic
| Server           |
+------------------+
         |
+------------------+
| Database         |  Tier 4: Data
+------------------+
```

The web server (Nginx or Apache) handles:
- Serving static files (CSS, JS, images) without hitting the app server
- SSL/TLS termination (decrypting HTTPS so the app server doesn't have to)
- Rate limiting and basic DDoS protection
- Routing to different application servers
- Load balancing

This reduces load on the application server significantly, since 60-80% of requests on a typical site are for static assets.

**N-Tier: Microservices**

When companies reach scale (hundreds of engineers, millions of users), the business logic tier gets split into many independent services:

```
+----------------------------------+
| Mobile App / Web Browser         |  Presentation
+----------------------------------+
                |
+----------------------------------+
| API Gateway                      |  Gateway Tier
| (Routes to appropriate service)  |
+----------------------------------+
       /    |    |    \    \
      /     |    |     \    \
     v      v    v      v    v
+------+ +----+ +----+ +---+ +------+
|Users | |Feed| |Post| |DM | |Notif.|
|Svc   | |Svc | |Svc | |Svc| |Svc   |
+------+ +----+ +----+ +---+ +------+
    |       |      |      |      |
    v       v      v      v      v
+-------+ +----+ +----+ +---+ +----+
|Users  | |Feed| |Post| |DM | |Notif|
|DB     | |DB  | |DB  | |DB | |DB   |
+-------+ +----+ +----+ +---+ +----+
```

**Netflix's Microservices:**

Netflix runs over 700 microservices. When you press Play on a movie, dozens of these services are involved:

1. **Auth Service** — Verifies your login
2. **Account Service** — Checks your subscription plan
3. **Catalog Service** — Retrieves movie metadata (title, description, rating)
4. **Recommendation Service** — Logs that you're watching this
5. **Streaming Service** — Determines which video servers have this content
6. **ABR Service** — Decides optimal bitrate based on your connection
7. **CDN Selection Service** — Picks the nearest edge server
8. **DRM Service** — Handles digital rights management
9. **Analytics Service** — Records what you watch (for recommendations)
10. **Billing Service** — Eventually updates usage records

All of this happens (mostly in parallel) within a few hundred milliseconds.

### The API Gateway Pattern

In N-tier architectures, clients don't talk directly to individual microservices. That would be chaos — clients would need to know about every service, handle service discovery, and manage authentication separately.

Instead, all client traffic goes through an **API Gateway**:

```
Client (Mobile App)
         |
         v
    +----------+
    |  API     |
    | Gateway  |
    +----------+
    | - Auth   |
    | - Rate   |
    |   Limit  |
    | - Route  |
    | - Log    |
    +----------+
    /    |    \
   /     |     \
  v      v      v
User    Post   Feed
Svc     Svc    Svc
```

The API Gateway handles:
- **Authentication**: One place to verify JWTs (not every service needs to do this)
- **Rate limiting**: Prevent API abuse at the edge
- **Routing**: Send `/users/...` to User Service, `/posts/...` to Post Service
- **Logging**: Every API call is logged in one place
- **Protocol translation**: Clients use REST, internal services might use gRPC
- **SSL termination**: One place to handle encryption

Companies using this pattern: Uber, Netflix, Amazon, Lyft.

### Pros and Cons of N-Tier/Microservices

**Pros:**

| Advantage | Explanation |
|-----------|-------------|
| Independent scaling | Scale only the overloaded service (Post Service, not Auth Service) |
| Independent deployment | Update Feed Service without deploying User Service |
| Technology flexibility | Each service can use the best language/DB for its job |
| Fault isolation | User Service crashing doesn't take down Post Service |
| Team autonomy | Different teams own different services |
| Smaller codebases | Each service is easier to understand |

**Cons:**

| Disadvantage | Explanation |
|-------------|-------------|
| Network complexity | Services talk over the network — latency and failures |
| Distributed transactions | Updating multiple services atomically is hard |
| Data consistency | Each service has its own DB — keeping them in sync is tricky |
| Operational overhead | 700 services need 700 deployment pipelines, monitoring setups |
| Debugging difficulty | A bug might span 10 services — hard to trace |
| Testing complexity | Integration testing is much harder |

**The honest truth:** Microservices are the right answer *at scale*. For a startup with 5 engineers and 1,000 users, they are massive overkill. Start with a monolith (single application), then split out services as pain points emerge.

---

## 8. Thin Client vs Thick Client

### The Spectrum of Where Logic Lives

The question "how much work does the client do?" has been debated since the 1970s. The answer has swung back and forth as network speeds and hardware capabilities have evolved.

```
THIN CLIENT                                          THICK CLIENT
(Dumb terminal)                                      (Full desktop app)
     |                                                     |
     v                                                     v
All logic on     Web app         Mobile app        Desktop app
   server       (SPA)         (iOS/Android)       (Photoshop,
(mainframe      React/Vue       React Native/       Figma desktop,
 terminals)     Angular         Swift/Kotlin        VS Code)
```

### Thin Clients: Let the Server Do Everything

In the traditional thin client model, the client is essentially a "dumb terminal" — it just displays what the server sends and passes user inputs back to the server.

**Historical example: Mainframe Terminals (1960s-1980s)**

```
[Mainframe Computer]           [Dumb Terminals]
 All processing happens         Just a screen and keyboard
 on the mainframe      <------> Connected by serial cable
                                No local computing
```

Banks, airlines, and governments ran this way for decades. The mainframe did everything. The terminal was just a display and input device.

**Modern thin client: Web applications (server-side rendering)**

```
Browser Request: "Show me the homepage"
        |
        v
Server: Runs the template engine, queries the DB,
        generates complete HTML, sends it to browser.
        Browser just displays it.
```

Old-school Rails apps, Django apps, PHP apps — they generated complete HTML on the server. The browser just rendered it. JavaScript was minimal.

**Ultra-thin: Citrix / Remote Desktop**

Some companies run apps entirely on a remote server. Your laptop just shows a video feed of the server's screen. Even mouse clicks are sent to the server; the server renders the screen; the updated screen image is sent back to you.

Used heavily in finance (trading terminals) and healthcare (HIPAA-compliant apps where no data can live locally).

### Modern Thin Clients: Browser-Based Web Apps

Modern web apps (SPAs — Single Page Applications) are somewhere in between:

- HTML/CSS/JS are sent to the browser once
- The app runs in the browser
- API calls fetch only data (not full HTML pages)
- The browser renders everything locally using JavaScript

```
Initial Load:
Server --> Browser: "Here's the React app (HTML + 2MB of JS)"

Subsequent Interactions:
Browser --> Server: "Give me data for User #42's feed"
Server --> Browser: JSON data
Browser --> renders the UI from the JSON data
```

This is how Gmail, Google Docs, Instagram Web, Twitter/X, and Facebook all work.

**Pros of thin clients (web apps):**
- Zero installation required — just open a browser
- Always up to date — server deploys update, everyone gets it instantly
- Works on any device with a browser
- No data stored locally (good for security/compliance)

**Cons of thin clients (web apps):**
- Requires internet connection
- Limited access to device capabilities (camera, GPS, file system — though improving)
- Performance limited by network and browser sandbox
- Large initial JavaScript bundle can be slow to load

### Thick Clients: Do the Work Locally

A thick client (also called "fat client" or "rich client") runs significant logic locally on the user's device.

**Desktop applications:**

Adobe Photoshop processes images entirely on your CPU/GPU. You can use it offline. The file is on your hard drive. The application is installed locally. Server interaction is optional (for cloud saves, AI features, license checks).

**The advantages are huge:**
- No network latency for operations
- Works offline
- Full access to hardware (GPU acceleration, multiple monitors, file system)
- Can process large files that would be impossible to upload

**Figma is an interesting hybrid:**

Figma runs in a browser (thin client) but uses WebAssembly to run rendering and constraint calculations locally at near-native speed. Files sync to their servers in real-time. It's the best of both worlds — but it took years of engineering to achieve.

### Mobile Apps: The Middle Ground

Modern mobile apps (iOS/Android) are thick-ish clients:

```
Instagram iOS App:
- 200MB+ installed app
- Significant local processing: image filters, face detection, AR features
- Local cache: recently viewed content doesn't need re-downloading
- Offline capability: can view cached content without internet
- But: core functionality requires server connection
```

Mobile apps have access to:
- Camera, microphone, GPS (via OS APIs)
- Local storage and file system
- Push notifications
- Background processing
- Hardware acceleration (GPU for video, neural engine for ML)

This is why Instagram's camera filters feel instant (local GPU processing) but your feed requires internet (content lives on servers).

### The Right Choice Depends on Your Use Case

| Use Case | Recommendation |
|----------|---------------|
| Internal enterprise tool, compliance-heavy | Thin client (no local data) |
| Consumer app with rich media (Instagram, TikTok) | Mobile thick client |
| Productivity app for power users (video editing, design) | Desktop thick client |
| Collaborative tool (Google Docs, Figma) | Web app (thin) with local caching |
| Gaming | Thick client (low latency essential) |
| IoT device | Ultra-thin (minimal local processing) |

---

## 9. How Real Companies Structure This

### Instagram: A Case Study in Evolution

Instagram is a perfect example of how client-server architecture evolves as a company grows.

**2010 — Launch Day Architecture:**

```
[iPhone App]
     |
     v
[Single Python/Django Server on EC2]
     |
     v
[PostgreSQL Database]
     |
     v
[Amazon S3 for Photos]
```

Literally one server. Everything on one machine. The famous story: Instagram launched with 13 weeks of work by 3 people. They got 25,000 users on day one. The server struggled.

**2012 — Before Facebook Acquisition (1 million users):**

```
[iPhone / Android App]
         |
         v
[HAProxy Load Balancer]
    /    |    \
   v     v     v
[App] [App] [App]  (Django servers, ~25)
   \   |   /
    \  |  /
     v v v
[PostgreSQL Master]  ---replication--> [PostgreSQL Replicas]
     |
     v
[Redis Cache Cluster]
     |
     v
[Amazon S3 + CloudFront CDN]
```

**2023 — Current Architecture (2+ billion users):**

Instagram now runs on Facebook's (Meta's) infrastructure. The architecture involves:
- Hundreds of microservices
- Custom load balancers (not off-the-shelf)
- Thousands of servers globally
- Custom CDN (not just CloudFront)
- Custom ML infrastructure for feed ranking
- Real-time notification infrastructure
- Geo-distributed databases

But the **fundamental pattern is the same**: phones talk to API servers, API servers talk to databases and caches, media is served from CDN.

### Uber: Real-Time Architecture Requirements

Uber's core use case — matching riders with drivers in real-time — has unique architectural requirements:

```
[Rider App]                              [Driver App]
     |                                        |
     | "Request ride"                         | "I'm available at [GPS]"
     |                                        |
     v                                        v
[API Gateway]                         [Location Service]
     |                                        |
     v                                        v
[Trip Service]  <-------------->  [Geospatial Index]
     |                            (H3 hexagonal grid)
     |
     v
[Dispatch Service]
"Which drivers are near this rider?"
     |
     v
[Match Algorithm]
Considers: distance, ETA, driver rating, surge pricing
     |
     v
"Driver #7743 is matched to Rider #1234"
     |
     |--------> Push notification to Driver App
     |--------> Push notification to Rider App
```

Key architectural decisions Uber made:
- **WebSockets** (not regular HTTP) for driver location updates (constant bidirectional streaming)
- **H3 Geospatial Index** (hexagonal grid) for efficient driver-location queries
- **Redis** for sub-second driver location storage (databases too slow)
- **CQRS pattern** for separating read/write paths

### Netflix: Global Content Delivery

Netflix's challenge: stream 4K video to 238 million subscribers globally with less than 1 second startup time.

```
[Your Netflix App]
       |
       | "Play Stranger Things S4E1"
       v
[Netflix API]
       |
       |--> [Auth Service]: Is this user subscribed?
       |--> [Catalog Service]: What's the video ID for S4E1?
       |--> [Device Service]: What quality can this device support?
       |--> [CDN Selection Service]: What's the nearest edge server?
       |
       v
Returns: "Stream from cdn3.nflxvideo.net"
       |
       v
[Netflix Open Connect CDN]
(Servers inside ISPs around the world)
       |
       | Video streams directly from nearby server
       v
[Your TV/Computer]
```

Netflix's key architectural insight: **pre-position content close to users.**

Netflix's Open Connect program places their servers *inside* ISPs (internet service providers) around the world. A Netflix server might be in your ISP's data center, a few miles from your home. Video streams from there — not from California.

This reduces latency, reduces cost (ISPs handle the "last mile"), and improves reliability.

### Google: Infrastructure at an Unimaginable Scale

Google processes over 8.5 billion searches per day. Their architecture:

```
[Your Browser]
      |
      v
[Google's DNS / Anycast Routing]
"Direct user to nearest data center"
      |
      v
[Google's Global Load Balancers]
(Custom-built, not off-the-shelf)
      |
      v
[Frontend Servers]
(Handle HTTP, SSL termination)
      |
      v
[Google Web Server (GWS)]
(Custom web server Google built)
      |
      v
[Multiple Backend Services]
- Index Server (which pages match your query?)
- DocServer (fetch the actual page content)
- AdServer (which ads to show?)
- Spell Service (did you mean "systam dasign"?)
- SafeSearch Service (filter inappropriate results)
      |
      v
[Assemble result page]
      |
      v
[Response to your browser]
```

Google's entire infrastructure is custom-built: custom servers, custom networking hardware, custom operating systems, custom data centers. They do this because off-the-shelf solutions can't meet their performance, efficiency, and scale requirements.

---

## 10. Scalability Limitations and How to Break Through Them

### The Fundamental Bottleneck: One Server Can't Handle Infinite Load

A single server has physical limits:
- CPU can handle N requests per second
- RAM can store M gigabytes of data
- Network can transfer K gigabytes per second
- Disk can perform P I/O operations per second

When your traffic grows beyond these limits, you have two choices.

### Vertical Scaling: Making One Server Bigger

"Scale up" — get a bigger machine.

```
Current: 4 CPU cores, 16GB RAM, 1Gbps network
Upgrade to: 64 CPU cores, 512GB RAM, 10Gbps network
```

**Pros:** Simple. No code changes needed. Works great up to a point.  
**Cons:** Expensive. Hardware has limits. Single point of failure. Downtime during upgrade.

Instagram originally tried this. When their PostgreSQL database couldn't handle the load, they bought bigger and bigger machines. Eventually you hit the limits of what hardware can do.

### Horizontal Scaling: Adding More Servers

"Scale out" — add more servers and distribute load among them.

```
                         +----------+
                         | Server 1 |
              /--------> |  (4 CPU) |
             /           +----------+
Client -----> Load Balancer
             \           +----------+
              \--------> | Server 2 |
                         |  (4 CPU) |
                         +----------+
```

This is how all major internet companies scale. Instead of one 64-core machine, use 16 four-core machines. Cost is similar but:
- If one fails, others continue (fault tolerance)
- Add/remove servers on demand (elasticity)
- Geographically distribute servers (low latency globally)

### The Database Becomes the Bottleneck

Horizontal scaling works great for stateless application servers. But when you add more servers, they all talk to the same database. The database becomes the new bottleneck.

```
Server 1  \
Server 2   +--> [DATABASE] <-- Only one. Everyone waits in line.
Server 3  /
Server 4 /
```

Solutions:

**Read Replicas (Master-Slave Replication):**

```
Application Servers
  (reads go here)  -------> [Replica 1]
  (reads go here)  -------> [Replica 2]  All replicas sync from Master
  (writes go here) -------> [MASTER DB]
                            |
                            +-> [Replica 1]
                            +-> [Replica 2]
```

Reads (which are ~80-90% of database traffic) are distributed across replicas. Writes still go to the master.

Instagram uses this extensively. Most requests are reads (loading feeds, profiles). Few are writes (posting, liking). Replicas handle the reads; master handles writes.

**Database Sharding (Horizontal Partitioning):**

Split data across multiple databases by some key:

```
User IDs 1-10M      ---> [Database Shard 1]
User IDs 10M-20M    ---> [Database Shard 2]
User IDs 20M-30M    ---> [Database Shard 3]
```

Now each database only handles a fraction of the data. Instagram shards their PostgreSQL database by user ID. A query for user #1 goes to Shard 1; user #25,000,000 goes to Shard 3.

**Challenges with sharding:**
- Queries that span multiple shards (get posts from users 1, 15M, and 28M) are complex
- Resharding (rebalancing when a shard gets full) is painful
- Consistency across shards is very hard

### Caching: Stop Hitting the Database So Much

The fastest database query is the one you never make.

```
Request for User #42's profile:

Without cache:
App Server -> Database -> "SELECT * FROM users WHERE id=42" -> Result
(5-50 milliseconds)

With cache:
App Server -> Redis Cache -> "GET user:42" -> Result
(0.1-1 millisecond)
50x faster!
```

**Cache hit rate** is critical. If 90% of requests are served from cache, your database sees only 10% of the traffic.

**What to cache:**
- User profile data (changes rarely)
- Feed content (expensive to compute, read frequently)
- Configuration data (feature flags, settings)
- Expensive computation results (ML model outputs, search results)

**Cache eviction strategies:**

| Strategy | How it works | Best for |
|----------|-------------|---------|
| LRU (Least Recently Used) | Evict items not accessed recently | General purpose |
| LFU (Least Frequently Used) | Evict items accessed least often | Items with long-term popularity |
| TTL (Time To Live) | Evict after N seconds regardless | Data that goes stale (weather, prices) |

### CDN: Move Content Closer to Users

For static content (images, videos, CSS, JS), every millisecond of latency matters for user experience.

Without CDN:
```
User in Tokyo  -----------------> Server in Virginia (150ms round trip)
```

With CDN:
```
User in Tokyo  -> CDN Edge in Tokyo (5ms) -> Cached content served locally
                  (Cache miss: fetches from Virginia origin, then caches it)
```

Netflix uses CDN extensively — most of their video is served from edge servers within the same ISP as the viewer.

### Asynchronous Processing: Don't Make Users Wait

Not every operation needs to happen synchronously (while the user waits).

**Example: Instagram posting a photo**

**Naive synchronous approach:**
```
User posts photo:
1. Upload photo (2 seconds)
2. Resize to 5 different resolutions (3 seconds)
3. Run NSFW detection ML model (1 second)
4. Store all versions in S3 (1 second)
5. Update database (0.1 seconds)
6. Invalidate feed caches for all followers (2 seconds)
7. Return "Posted!" to user

Total: 9.1 seconds of waiting. Terrible.
```

**Async approach with message queues:**
```
User posts photo:
1. Upload original photo to S3 (2 seconds)
2. Create pending post record in DB (0.1 seconds)
3. Put "process this photo" message in queue (0.01 seconds)
4. Return "Posted!" to user

Total: 2.11 seconds. 

Meanwhile, background workers process the message queue:
- Resize to multiple resolutions (async)
- Run NSFW detection (async)
- Invalidate caches (async)
- Update post status to "visible" (async, 3-5 seconds later)
```

This is exactly how Instagram works. The photo becomes visible a few seconds after you post it while background workers finish processing.

### Geographic Distribution: Serving the World

For a global company, a single data center in Virginia introduces 200-300ms latency for users in Asia. At this point, you deploy to multiple regions:

```
                     +------------------+
                     | Global DNS       |
                     | (GeoDNS / Anycast)|
                     +------------------+
                    /         |          \
                   /          |           \
                  v           v            v
        +----------+   +----------+   +----------+
        | US-East  |   | EU-West  |   | AP-South |
        | Data     |   | Data     |   | Data     |
        | Center   |   | Center   |   | Center   |
        +----------+   +----------+   +----------+
```

GeoDNS routes users to the nearest data center based on their IP address location.

**The challenge: data consistency across regions.**

If a user in New York follows someone in Tokyo, and both are writing data to their local region, how do you keep the data in sync? This is one of the hardest problems in distributed systems (more on this in Chapter 8 on CAP theorem and consistency models).

---

## Agent Discussion

*A realistic back-and-forth between Agent-A (a junior engineer, 2 years experience) and Agent-B (a senior engineer, 15 years experience, has built systems at scale). These are the questions you'd ask over coffee, not in a formal meeting.*

---

**Agent-A:** I keep hearing people say "REST is stateless" but I don't understand why it matters. The user is still "logged in," right? So there IS state somewhere.

**Agent-B:** Great observation. You're absolutely right that state exists — but the key is *where* it lives. In a REST system, the SERVER doesn't hold state between requests. The STATE lives in: (1) the database, (2) the client's cookie/token. The server is just a function — input comes in, it reads state from the DB, does work, writes state to DB, returns output. It forgets everything immediately. The client carries the proof of identity in every request.

**Agent-A:** OK, so if the server forgets everything, how does it know I'm allowed to see my private photos and not someone else's?

**Agent-B:** Your JWT or session cookie contains your user ID. The server reads that, then does an authorization check: "Is user 42 allowed to access the resource being requested?" It looks up in the database whether user 42 owns this content. The authorization logic is stateless too — the server doesn't *remember* that you passed a check last time. Every request is re-authorized.

**Agent-A:** That sounds expensive. Doesn't checking the database on every single request slow things down?

**Agent-B:** That's exactly the right concern. In practice, you cache aggressively. Permission checks often result in simple cached lookups: "Is this token valid?" (verified via JWT signature math, no DB needed), "Is this user blocked?" (cached in Redis). Real permission checks only hit the DB when necessary. And with JWT, you encode basic info like user role directly in the token, so the server knows you're an "admin" without any DB lookup at all.

**Agent-A:** What about WebSockets? I heard they're stateful. Doesn't that break the whole stateless thing?

**Agent-B:** WebSockets are a persistent connection — so yes, the server holds *connection* state. Once you open a WebSocket, the server has to remember that socket is associated with your user ID for the lifetime of the connection. This is why WebSocket-heavy applications are harder to scale. You have sticky sessions again. The common pattern: use a WebSocket gateway that handles connections, but passes actual work to stateless backend services. Slack does this. Your laptop holds a WebSocket to Slack's gateway servers. The gateway knows which socket belongs to which user. But when you send a message, the gateway calls stateless internal services to process it.

**Agent-A:** OK let me ask about something that confused me in an interview: the interviewer asked "why don't you just put everything in the client?" Like, why bother with a server at all?

**Agent-B:** Three reasons you can't trust the client. First: **security** — if your business logic runs on the client, the user can see and modify it. They could change the code to say "this item costs $0" before checking out. Second: **data privacy** — you can't send all users' data to one user's client. A user's feed is computed from thousands of other users' data; you can't send all of that to every client. Third: **consistency** — multiple clients need to see the same data. If Client A and Client B are both allowed to modify the same data locally, you get conflicts. The server is the arbiter of truth.

**Agent-A:** Makes sense. What about the P2P stuff? Could Instagram work as P2P?

**Agent-B:** Fundamentally no, and here's why: Instagram's core value proposition is content moderation, algorithmic feeds, and identity verification. In P2P, you can't enforce any of those. Anyone could impersonate anyone. You can't remove illegal content (no server to remove it from). You can't run a recommendation algorithm because you don't have all the data in one place. Bitcoin is P2P and works great because it doesn't need those things — the rules are enforced by cryptography, not by a company. But Instagram IS the company. The server IS Instagram. Without the server, there's no Instagram.

**Agent-A:** OK, what about when I use Instagram and quickly scroll away from a video before it loads — why does the app sometimes buffer things I never asked for?

**Agent-B:** Prefetching. Instagram predicts what you'll scroll to next based on your scrolling speed and direction. It speculatively fetches the next 3-5 posts before you reach them. This is a **thick client** behavior — the app has intelligence about your behavior, not just blind request-response. The client makes decisions about what to pre-request. This is why the Instagram app is 200+ MB — lots of smart client-side logic. A pure thin client would only request what you explicitly asked for.

**Agent-A:** I've heard about "serverless" architecture. Doesn't that mean there's no server?

**Agent-B:** It absolutely does not mean no server. "Serverless" means YOU don't manage the server. The server still exists. AWS Lambda, Google Cloud Functions — they run your code on servers that AWS/Google manage. You just write a function, deploy it, and they handle scaling, OS updates, and infrastructure. The name is misleading marketing. A better name would be "Function-as-a-Service." The advantage: you pay per execution, not per server-hour. Serverless scales to zero (no traffic = zero cost). But it has limitations: cold starts (first execution is slow), limited execution time, stateless by nature.

**Agent-A:** When do I pick 3-tier vs microservices? The interviews I've had seem to want me to immediately jump to microservices.

**Agent-B:** Interviewers don't actually want you to say "microservices" immediately. They want to see your judgment. The right answer is: start with a monolith (which IS a 3-tier system), then decompose into microservices when specific pain points arise. The pain points are: (1) deployment coupling — one team's change blocks another team's release; (2) scaling inefficiency — you need 100 servers for post service but only 5 for auth service, but they're the same app; (3) tech stack mismatch — ML team needs Python, main app is Java. If you're a startup with 5 engineers, microservices will kill you with operational overhead. Amazon started as a monolith. Netflix started as a monolith. They only split when they had no choice.

**Agent-A:** What's the hardest problem you've personally dealt with in client-server systems?

**Agent-B:** Cache invalidation. The saying goes: "There are only two hard problems in computer science: cache invalidation, naming things, and off-by-one errors." Instagram's feed is computed and cached. When you follow a new person, your cached feed is stale. When someone posts, 10 million followers' cached feeds are stale. You can't invalidate 10 million cache entries instantly. Twitter had the same problem — when a celebrity posts, they need to fan-out the tweet to millions of followers' feeds. Twitter eventually pre-computes feeds for most users and handles celebrity posts as a special case (they inject them on read). The intersection of caching and consistency is genuinely hard.

**Agent-A:** How do cookies work when you're on mobile? My phone doesn't have a "browser" in the same way.

**Agent-B:** Native mobile apps don't use cookies at all. Cookies are a browser concept. Mobile apps use **tokens** stored in secure storage on the device. On iOS, that's the Keychain. On Android, it's the Keystore. The app stores the JWT or access token there after login, and attaches it to every API request as an Authorization header. The token is encrypted and protected by the OS. It's more secure than browser cookies in many ways because the app's keychain is isolated from other apps.

**Agent-A:** You mentioned Instagram used PostgreSQL. Why not just use MySQL or MongoDB?

**Agent-B:** Instagram's choice of PostgreSQL was partly technical, partly familiarity. PostgreSQL has excellent geospatial support (PostGIS), strong ACID guarantees, and good performance. Instagram's data is highly relational — users follow users, users like posts, posts have comments, comments have replies. MongoDB (document store) makes this harder because you lose JOIN operations. For Instagram's use case, PostgreSQL was the right call. But database choice depends on your data model. If Instagram were primarily unstructured content (like a CMS), MongoDB would be more appropriate. There's no universally right answer.

**Agent-A:** What happens if the API Gateway goes down? Isn't that a single point of failure?

**Agent-B:** Excellent catch. In production, the API Gateway is not a single server — it's a cluster of many servers behind a load balancer. AWS API Gateway, Kong, Nginx — all of these can run as clusters. If one instance dies, traffic is routed to others automatically. The load balancer itself is also redundant (multiple instances). The "gateway" is a logical concept, not a single machine. That said, it IS a critical component. Its availability is paramount. Companies use multiple availability zones (physically separate data centers in the same region) to ensure the gateway stays up even if an entire data center has issues.

**Agent-A:** Last question: what's the most common mistake you see junior engineers make in client-server design?

**Agent-B:** Trusting the client. I've seen engineers write code like: "The frontend sends the user's role in the request, and we use that to decide what they can do." Or: "We check on the frontend if the user is an admin, so we don't need to check on the server." This is catastrophically wrong. Any user can open developer tools, modify the request, and claim to be an admin. Anything the client sends to you is untrusted input. Validate everything on the server. Re-check permissions on the server. Never trust what the client tells you about itself. The server is the source of truth. The client is an untrusted guest.

**Agent-A:** What about GraphQL? Is that a different architecture or just a different API style?

**Agent-B:** GraphQL is a query language for APIs — it replaces REST as the communication protocol between client and server. The architecture (client-server-database) stays the same. What changes is HOW the client specifies what data it wants. In REST, you might need 5 API calls to get user data + their posts + comments on each post. In GraphQL, you write one query that specifies exactly what you want. Facebook invented GraphQL for Instagram and the main feed exactly because mobile apps were making too many REST calls. GraphQL reduces over-fetching (getting too much data) and under-fetching (not enough data, requiring multiple calls). But it's not a different architecture — it's a better API design.

**Agent-A:** One more — I promise it's the last one. What does "eventual consistency" mean in the context of something like Instagram likes?

**Agent-B:** When you like a post on Instagram, the like count might show differently to different people for a few seconds. This is intentional and it's called eventual consistency. Updating like counts in real-time across all database replicas globally would require complex distributed transactions that would make the system slow. Instead, Instagram accepts that your like might take 1-5 seconds to propagate to all servers. During that window, some users see the old count, some see the new count. Eventually all servers agree. For Instagram likes, this trade-off is totally fine — nobody cares if a like count is 3 seconds behind. But for bank transfers, you'd never accept this — you need strong consistency. The system design choice depends on what consistency guarantees your use case actually requires.

---

## Top 10 Interview Questions

### Q1: "Design the client-server architecture for a URL shortener like bit.ly"

**Full Answer:**

A URL shortener has two main operations: **write** (create a short URL) and **read** (redirect to original URL). Reads massively outnumber writes (100:1 ratio typical).

```
[Client: Browser/App]
        |
        | POST /shorten { originalUrl: "https://..." }
        | OR
        | GET /abc123 (redirect)
        v
[API Gateway / Load Balancer]
        |
        v
[Application Servers (stateless, horizontally scalable)]
        |               |
        v               v
[Write Path]        [Read Path]
Create record       Check cache first
in database         Cache hit: redirect
Generate short ID   Cache miss: query DB
Cache the mapping   Cache the result
                    Redirect
        |               |
        v               v
[Database]         [Redis Cache]
(Source of truth)  (Hot URLs cached here)
```

**Key design decisions:**
- **Short ID generation:** Base62 encoding of an auto-incrementing ID (or MD5 hash of URL, truncated)
- **Read caching is critical:** Popular URLs (bit.ly in a viral tweet) might be accessed millions of times. Cache them aggressively (TTL of hours or days)
- **Database choice:** Relational (PostgreSQL) or key-value (DynamoDB) — simple key-value access pattern means DynamoDB works well
- **Redirection is a 301 (permanent)** or 302 (temporary) HTTP redirect
- **Analytics:** Track click counts asynchronously (message queue, don't slow down the redirect)

---

### Q2: "What is the difference between stateless and stateful architectures? When would you choose each?"

**Full Answer:**

**Stateless:** Server holds no memory of previous requests. Each request is self-contained with all context needed (auth token, request data). Example: REST APIs.

**Stateful:** Server maintains context about clients between requests. Example: traditional chat servers that maintain open connections per user.

**Choose stateless when:**
- Building web APIs (default choice)
- You need horizontal scaling (most important reason)
- You want fault tolerance (any server can handle any request)
- Building microservices (services need to be independently deployable)

**Choose stateful when:**
- Real-time applications where persistent connections are necessary (live games, trading platforms)
- Long-running processes where maintaining connection context is more efficient than re-establishing it
- Low-latency use cases where the overhead of sending context on every request is prohibitive

**The modern compromise:** Stateless servers + external state store (Redis). You get the scaling benefits of stateless AND the ability to maintain user state. This is what Instagram, Twitter, and Uber all do.

---

### Q3: "Explain how cookies, sessions, and JWTs work. Which would you use for a bank application?"

**Full Answer:**

**Cookies:** Small pieces of data stored in the browser, automatically sent with every HTTP request to the same domain. They're just a transport mechanism — you can store anything in them.

**Server-side sessions:** User authenticates → server creates a session record in Redis → gives client a random session ID in a cookie → client sends session ID on every request → server looks up session data from Redis.

**JWT:** User authenticates → server creates a signed token containing user data → gives to client → client sends JWT with every request → server verifies signature (math, no DB lookup) → trusts the data inside.

**For a bank application:** Server-side sessions with cookies.

Reasons:
1. **Revocation is critical.** If a bank account is compromised, you MUST be able to instantly invalidate all sessions. With JWTs, a stolen token is valid until expiry (could be hours). With server-side sessions, you delete the session from Redis and the user is immediately logged out.
2. **Audit trail.** Server-side sessions allow you to see all active sessions, their last activity, and terminate specific ones.
3. **Compliance.** Banking regulations (PCI-DSS, SOX) often require audit logs of all access. Server-side sessions make this easier.
4. **Short-lived tokens.** Banks often require re-authentication for sensitive operations regardless of session state.

Cookie security flags essential for banking: HttpOnly, Secure, SameSite=Strict.

---

### Q4: "How would you scale a client-server system from 1,000 to 10 million users?"

**Full Answer:**

This is an incremental scaling journey:

**1,000 users — Single server is fine:**
- One application server
- One PostgreSQL database
- Maybe a basic cache

**10,000 users — First bottlenecks appear:**
- Add a load balancer in front of 2-3 application servers
- Add a database read replica (80%+ of queries are reads)
- Add Redis cache for frequently accessed data (session data, hot content)
- Serve static assets from a CDN

**100,000 users — Database becomes the bottleneck:**
- Multiple read replicas (5-10)
- Master-slave database replication
- More aggressive caching (cache entire computed views, not just DB rows)
- Background job queues for async work (email, image processing)
- CDN for all media content

**1,000,000 users — Need architectural changes:**
- Database sharding (split data by user ID range or hash)
- Multiple data centers (geographic distribution)
- Separate databases for different data types (user data vs. post data vs. analytics)
- Async everything (message queues like Kafka for all events)
- Consider splitting the monolith (the hot paths become separate services)

**10,000,000 users — Full distributed system:**
- Microservices architecture (each hot feature is its own service)
- Polyglot persistence (different databases for different needs)
- Global CDN with edge computing
- Multi-region active-active deployment
- Sophisticated caching at multiple layers (application, CDN, DNS)

At each step, measure before you act. Premature optimization wastes engineering time.

---

### Q5: "What is the 3-tier architecture and why is it the standard?"

**Full Answer:**

Three-tier architecture separates an application into three distinct layers:

1. **Presentation tier** — What the user sees (browser, mobile app)
2. **Logic tier** — Business rules and application processing (API/application server)
3. **Data tier** — Persistent storage (database, cache, file storage)

It became the standard because it solves the critical problem of **separation of concerns**:

- **Security:** The database is never directly accessible from the internet. Clients talk to the app server; only the app server talks to the database. If the app server is compromised, the attacker still can't directly access the database.

- **Scalability:** Each tier scales independently. If API calls spike, add more app servers. If the database can't keep up, add read replicas. You don't have to scale everything together.

- **Maintainability:** Frontend teams work on tier 1. Backend teams work on tier 2. Database admins work on tier 3. Teams don't block each other.

- **Testability:** Each tier can be tested independently with mocks for the other tiers.

- **Flexibility:** You can swap a database (from MySQL to PostgreSQL) without changing the presentation or logic tiers. You can replace your web UI with a mobile app without changing the backend.

Almost every commercial web application (Instagram, Amazon, Gmail, Slack) follows this pattern, often extended to N-tier as they scale.

---

### Q6: "When would you use P2P architecture instead of client-server?"

**Full Answer:**

P2P wins when:

**1. Content distribution at massive scale where server costs would be prohibitive:**
BitTorrent serves millions of simultaneous downloads with minimal server infrastructure. A centralized server serving a 4GB game to 10 million simultaneous downloaders would require enormous bandwidth. With P2P, every downloader is also an uploader.

**2. Censorship resistance is required:**
No central server means no single point to block or shut down. Tor, I2P, and distributed social networks use P2P for this reason.

**3. Decentralization is a core value:**
Bitcoin, Ethereum, and other blockchains use P2P because no central authority should control them.

**4. Direct communication with no need for a third-party intermediary:**
WebRTC (used in video calls) often establishes P2P connections between browsers for video/audio. Lower latency, no server bandwidth cost.

**Client-server wins when:**
- You need content moderation (P2P: can't remove content from peers)
- You need user authentication and authorization (P2P: no identity verification)
- You need consistent, up-to-date data (P2P: eventual consistency only)
- Low latency for interactive apps (P2P: peer discovery takes time)

**The hybrid approach:** Most modern systems use hybrid P2P/client-server. WebRTC video calls use P2P for media streams but client-server for signaling (telling two peers how to find each other). WhatsApp uses servers for message routing and key exchange but P2P for media when possible.

---

### Q7: "What is an API Gateway and why do microservices need one?"

**Full Answer:**

An API Gateway is a single entry point that sits in front of all microservices. All client traffic goes through it.

**Without API Gateway:**
- Clients need to know the address of every microservice
- Authentication must be implemented in every service
- Rate limiting must be implemented in every service
- Clients must handle service discovery (finding where services are)
- Every service has its own SSL certificate
- CORS must be handled in every service

**With API Gateway:**
- Clients know one URL. The gateway routes internally.
- Authentication is handled once at the gateway
- Rate limiting is centralized
- The gateway handles service discovery (using a registry)
- One place for SSL termination
- CORS configured once

**What API Gateways typically do:**
1. **Authentication:** Verify JWT tokens or session cookies before routing requests
2. **Rate limiting:** Prevent abuse (100 requests/minute per user)
3. **Routing:** `/users/*` → User Service, `/posts/*` → Post Service
4. **Load balancing:** Distribute requests across service instances
5. **Request/response transformation:** Modify requests before forwarding
6. **Logging and monitoring:** Central visibility into all API traffic
7. **SSL termination:** Decrypt HTTPS once, communicate internally over HTTP
8. **Circuit breaking:** If Post Service is down, fail fast rather than hanging

**Real implementations:**
- **AWS API Gateway:** Fully managed, scales automatically
- **Kong:** Open-source, plugin-based
- **Nginx:** Often used as a basic API gateway
- **Envoy:** Modern, used as the gateway in Kubernetes service meshes

**The trade-off:** The gateway is now a critical dependency. If it fails, nothing works. It must be highly available (run as a cluster, multi-region).

---

### Q8: "Explain the problem of session management in a horizontally scaled system"

**Full Answer:**

When you have one server, session management is simple: store session data in memory on that server.

When you scale to multiple servers, you have the **sticky session problem**:

**Problem:** User logs in and hits Server 1. Their session is in Server 1's memory. Next request, the load balancer sends them to Server 2. Server 2 has no knowledge of their session. The user is logged out.

**Solution 1: Sticky Sessions (Session Affinity)**
Load balancer always routes a user to the same server.
- Pro: Simple to implement
- Con: Uneven load distribution, sessions lost on server failure, can't easily scale

**Solution 2: Shared Session Store**
Store sessions in Redis, which all servers can access.
```
Server 1 \
Server 2  > --> [Redis Session Store] <-- Session persists across servers
Server 3 /
```
- Pro: Any server handles any request, sessions survive server failure
- Con: Redis becomes a dependency (must be highly available itself)

**Solution 3: JWT (Stateless Sessions)**
Store session data in a signed token that the client carries.
- Pro: No session store needed, fully stateless
- Con: Can't invalidate individual sessions, token size overhead

**Real-world choice:**
- **Web apps:** Shared Redis session store (revocation is important)
- **Mobile/API clients:** JWT with short expiry + refresh tokens
- **Critical sessions (banking):** Server-side with Redis + ability to enumerate and kill sessions

---

### Q9: "How does Instagram serve content to billions of users? Walk me through the architecture."

**Full Answer:**

Instagram's serving architecture (simplified):

**Content Upload Path:**
1. User takes photo in app
2. App uploads original to Instagram's API servers
3. API server stores original in object storage (Amazon S3)
4. API server queues a background job: "Process photo #123456"
5. API returns "upload accepted" to user
6. Background workers pick up the job:
   - Resize to multiple resolutions (thumbnail, standard, high-res)
   - Store each resolution in S3
   - Run NSFW/quality detection
   - Update database record: post is now visible
7. CDN pulls the photos from S3 and caches them at edge locations worldwide

**Feed Generation Path:**
There are two main approaches. Instagram uses a hybrid:

*Push model (for users with few followers):*
When you post, Instagram immediately updates the cached feeds of all your followers. Fast read, expensive write.

*Pull model (for celebrities with millions of followers):*
Beyoncé's posts aren't pushed to 300 million feeds. Instead, when you load your feed, Instagram pulls her latest posts and injects them. This avoids the "thundering herd" problem.

**Content Serving Path:**
1. User opens app
2. App sends GET /feed request with JWT
3. Load balancer routes to any available API server
4. API server verifies JWT (stateless — no session store needed)
5. API server checks Redis: "Is user #42's feed cached?"
   - Cache hit: return cached feed
   - Cache miss: query multiple databases and recommendation services
6. API server returns JSON with post metadata (not images — just URLs)
7. App renders feed layout
8. App fetches images from CDN (nearest edge server, not Instagram's origin)
9. CDN serves cached images in milliseconds

**The CDN is critical:** Instagram photos are served from hundreds of CDN edge servers around the world. A user in Singapore gets photos from a Singapore CDN server, not from Facebook's data center in Oregon. This is what makes Instagram feel fast globally.

---

### Q10: "What are the main scalability bottlenecks in client-server architecture and how do you address each one?"

**Full Answer:**

**Bottleneck 1: Single Application Server**
*Symptom:* CPU/memory maxed out, response times increasing
*Solution:* Horizontal scaling — add more application servers behind a load balancer
*Key requirement:* Application must be stateless

**Bottleneck 2: Database Write Performance**
*Symptom:* Write queries are slow, database CPU high
*Solutions:*
- Database sharding (split data across multiple databases)
- Write-optimized storage engines
- Async writes (write to queue, batch update DB)
- CQRS pattern (separate read and write databases)

**Bottleneck 3: Database Read Performance**
*Symptom:* Read queries slow, many database connections
*Solutions:*
- Read replicas (route reads to replicas)
- Caching (Redis/Memcached for hot data)
- Denormalization (pre-compute joined data for common queries)
- Database connection pooling (PgBouncer for PostgreSQL)

**Bottleneck 4: Network Bandwidth (Serving Media)**
*Symptom:* High server bandwidth costs, slow media loading for distant users
*Solution:* CDN — serve static assets from edge servers near users. Instagram, Netflix, YouTube all spend enormous effort on CDN optimization.

**Bottleneck 5: Processing Intensive Operations**
*Symptom:* Certain requests take 5+ seconds (image processing, ML inference, report generation)
*Solution:* Async processing — accept the request, do the work in the background, notify when done (push notification, webhook, or polling).

**Bottleneck 6: Geographic Latency**
*Symptom:* Users in Asia have 300ms+ response times for US-based servers
*Solution:* Multi-region deployment with geo-DNS routing. Each region has its own servers and databases that stay in sync.

**The pattern:** Identify the bottleneck, measure it, fix it, repeat. You rarely face all bottlenecks at once. Each solution introduces new complexity, so only add it when you need it.

---

*End of Chapter 3 — Client-Server Architecture*

**Next:** Chapter 4 — APIs: REST, GraphQL, gRPC, and WebSockets  
**Previous:** Chapter 2 — Network Fundamentals (TCP/IP, DNS, HTTP)

---

*This document is part of the System Design Masterclass series. The target audience is software engineers preparing for system design interviews at top-tier technology companies.*
