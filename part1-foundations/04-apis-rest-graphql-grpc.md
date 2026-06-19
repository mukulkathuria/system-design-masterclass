# Chapter 4: APIs — REST, GraphQL, and gRPC

> **The glue that holds the internet together.**
> Every time you open Instagram, tap "Pay" on Uber, or ask Alexa a question — an API is working behind the scenes. This chapter explains what APIs are, why they matter, and how the three dominant styles (REST, GraphQL, gRPC) differ. We go deep enough that you can design, defend, and critique API choices in a senior engineering interview or a real architecture meeting.

---

## Table of Contents

1. [What Is an API? The Restaurant Analogy](#what-is-an-api)
2. [REST APIs — The Six Constraints](#rest-apis)
3. [HTTP Methods and Status Codes](#http-methods-and-status-codes)
4. [RESTful API Design — URLs, Versioning, Pagination](#restful-api-design)
5. [GraphQL — Asking for Exactly What You Need](#graphql)
6. [gRPC — Speed, Contracts, and Protocol Buffers](#grpc)
7. [WebSockets — Real-Time APIs](#websockets)
8. [API Versioning Strategies](#api-versioning-strategies)
9. [API Authentication — Keys, OAuth2, JWT](#api-authentication)
10. [Rate Limiting — Token Bucket and Leaky Bucket](#rate-limiting)
11. [API Anti-Patterns — What NOT to Do](#api-anti-patterns)
12. [OpenAPI / Swagger Documentation](#openapi-swagger)
13. [REST vs GraphQL vs gRPC — The Comparison Table](#comparison-table)
14. [Agent Discussion](#agent-discussion)
15. [Top 10 Interview Questions](#top-10-interview-questions)

---

## What Is an API?

### The Plain-English Explanation

**API** stands for **Application Programming Interface**. Let's ignore the jargon and use a story.

Imagine you walk into a restaurant. You sit down. You don't go into the kitchen, grab a pan, and cook your own food. Instead, you look at the **menu**, tell the **waiter** what you want, the waiter goes into the kitchen, the chefs cook it, and the waiter brings it back to your table.

In this analogy:
- **You** = the client (a mobile app, a web browser, another service)
- **The waiter** = the API
- **The kitchen** = the server / backend system (databases, business logic)
- **The menu** = the API documentation (what you're allowed to ask for)
- **Your food** = the response (data)

You never need to know *how* the kitchen works. You don't need to know if they use a gas stove or electric. You just need to know how to talk to the waiter (the API).

**That's it. An API is a contract — a defined way for one piece of software to talk to another.**

### A Real-World Example: Instagram

When you open Instagram on your phone and scroll your feed:

```
Your Phone (Client)
      |
      |  "Hey, give me the 20 most recent posts for user #12345"
      |  (HTTP GET request to Instagram's API)
      v
Instagram's API Servers
      |
      |  Queries databases, checks your follow list,
      |  ranks posts, loads image URLs
      v
Response comes back (JSON data with post info)
      |
      v
Your Phone App renders the posts on screen
```

Instagram engineers maintain a strict contract: "If you send us a request in this format, we will send back a response in this format." This contract is the API.

### Why Do APIs Exist?

**Problem without APIs:** Every app would need direct access to every database. A mobile app would need to know the database password. Every company would expose their entire internal structure to the world. Security nightmare.

**Solution with APIs:** APIs create a clean boundary:
1. **Security** — Only the API is exposed publicly. The database stays hidden.
2. **Abstraction** — You can change the database from MySQL to PostgreSQL and nobody using your API notices.
3. **Reusability** — Twitter's same API serves the iOS app, Android app, web app, and third-party clients.
4. **Rate control** — APIs let you control who calls you, how often, and what they can access.

### Types of APIs (A Quick Map)

| Type | What It Is | Real Example |
|------|-----------|--------------|
| REST | Stateless HTTP calls returning JSON | Twitter API, Stripe |
| GraphQL | Query language for APIs | GitHub API v4, Shopify |
| gRPC | Binary protocol using Protobuf | Google internal services, Netflix |
| WebSocket | Persistent bidirectional connection | WhatsApp, Slack, Robinhood |
| SOAP | Old XML-based protocol | Banks, government systems (legacy) |
| Webhooks | API calls *you* receive (event-driven) | Stripe payment notifications |

---

## REST APIs

### What REST Actually Means

**REST** stands for **Representational State Transfer**. It was defined in 2000 by Roy Fielding in his doctoral dissertation at UC Irvine. Fielding was one of the authors of HTTP itself, so REST is essentially "the right way to use HTTP."

REST is **not a protocol or a library** — it's an **architectural style**. A set of six rules (constraints) that, if followed, make your API predictable, scalable, and maintainable.

### The Six Constraints of REST

Think of REST constraints like the rules of chess. If you follow them, the game is coherent and everyone understands what's happening. Break the rules and you have chaos.

---

#### Constraint 1: Client-Server Separation

**Plain English:** The client (your app) and the server (backend) are completely separate systems. They only talk through the API. Neither knows how the other works internally.

**Why it matters:** Instagram can rewrite their entire backend from Python to Go, and your Instagram app works fine because the API contract didn't change.

**Analogy:** You don't care what brand of oven the restaurant kitchen uses. As long as the waiter brings you a burger when you order one, you're happy.

---

#### Constraint 2: Statelessness

**Plain English:** Every API request must contain ALL the information the server needs to understand it. The server does not remember previous requests. Each call is completely independent.

**Why it matters:** If the server remembers nothing about you, you can send requests to ANY server in a load-balanced cluster. This is what allows Google to scale to billions of requests — any server can handle any request.

**Real Example:** When you make a call to Stripe's API to charge a credit card, you send your API key with EVERY request. Stripe doesn't say "oh I remember you from last time." Every request is treated fresh.

```
BAD (Stateful - server remembers):
Request 1: "I am user Alice"
Request 2: "Charge my card $10"   <-- Server must remember Alice from Request 1
                                       What if a different server handles this?
                                       BROKEN.

GOOD (Stateless - self-contained):
Request 1: "I am Alice (here's my auth token). Give me my profile."
Request 2: "I am Alice (here's my auth token). Charge my card $10."
           Each request is complete on its own. Any server can handle it.
```

**The trade-off:** Statelessness means you send more data with each request (like your auth token every time). That's a small cost for massive scalability gains.

---

#### Constraint 3: Cacheability

**Plain English:** API responses should tell the client (or intermediate proxies) whether the response can be cached, and for how long.

**Why it matters:** If Netflix marks a movie metadata response as cacheable for 1 hour, millions of clients don't hammer Netflix's servers asking "what's the runtime of Inception?" every second. They ask once, cache it, and reuse.

**How it works:** HTTP has built-in cache headers:

```http
HTTP/1.1 200 OK
Cache-Control: max-age=3600    <-- Cache this for 1 hour
ETag: "abc123"                  <-- Fingerprint for conditional requests
Last-Modified: Thu, 19 Jun 2025 10:00:00 GMT
```

---

#### Constraint 4: Uniform Interface

**Plain English:** All APIs should follow the same conventions. If you know how one REST API works, you can figure out any other REST API.

This constraint has four sub-rules:
1. **Resources are identified by URIs** (web addresses). `/users/123` means "user with ID 123."
2. **Manipulation through representations** — You interact with resources by sending representations (like JSON), not by calling functions.
3. **Self-descriptive messages** — Every request/response has enough info to understand it (Content-Type header, status codes, etc.)
4. **HATEOAS** (Hypermedia As The Engine Of Application State) — Responses include links to related actions. (Rarely fully implemented in practice, but the ideal.)

---

#### Constraint 5: Layered System

**Plain English:** The client doesn't know whether it's talking directly to the server or through 10 layers of load balancers, caches, and security gateways in between.

```
Client
  |
  v
[CDN / Cache Layer]  <-- Client doesn't know this exists
  |
  v
[Load Balancer]      <-- Client doesn't know this exists
  |
  v
[API Gateway]        <-- Client doesn't know this exists
  |
  v
[Actual Server]
```

This is how companies like Cloudflare, Akamai, and AWS work. Your requests go through many layers of infrastructure before hitting the actual application.

---

#### Constraint 6: Code on Demand (Optional)

**Plain English:** Servers can optionally send executable code to clients (like JavaScript). This is the least used constraint and the only optional one.

**Example:** A webpage loading JavaScript from a server. The server sends code, the browser runs it.

---

### How RESTful Are Most "REST" APIs?

Honest answer: Most APIs called "REST" don't fully satisfy all six constraints, especially HATEOAS. In practice, "REST API" means "HTTP-based API returning JSON." That's fine — the industry has settled on a pragmatic definition.

---

## HTTP Methods and Status Codes

### HTTP Methods: The Verbs

REST uses HTTP methods (also called "verbs") to express what you want to do with a resource.

Think of a resource like a file in Google Drive. You can:
- **Look at it** (GET)
- **Create a new one** (POST)
- **Replace it entirely** (PUT)
- **Edit just parts of it** (PATCH)
- **Trash it** (DELETE)

```
HTTP Method →  Action         → SQL Equivalent → Idempotent?
───────────────────────────────────────────────────────────────
GET            Read            SELECT            YES
POST           Create          INSERT            NO
PUT            Replace (full)  UPDATE (all)      YES
PATCH          Update (partial) UPDATE (some)    Sometimes
DELETE         Delete          DELETE            YES
HEAD           Get headers only  -               YES
OPTIONS        What methods OK?  -               YES
```

**What is "Idempotent"?** Making the same request multiple times produces the same result. DELETE /users/123 ten times in a row = user 123 is deleted (same outcome as once). But POST /orders ten times = 10 orders created. POST is NOT idempotent.

**Why does idempotency matter?** Networks are unreliable. If you don't know if your request succeeded (network timeout), you need to know whether it's safe to retry. GET, PUT, DELETE are safe to retry. POST is not (be careful about double-charging customers!).

### Practical Examples: A Bookstore API

```
GET    /books             → List all books
GET    /books/42          → Get book with ID 42
POST   /books             → Create a new book (body has book details)
PUT    /books/42          → Replace book 42 entirely (send complete book)
PATCH  /books/42          → Update just the price of book 42
DELETE /books/42          → Delete book 42
GET    /books/42/reviews  → Get reviews for book 42
POST   /books/42/reviews  → Add a review to book 42
```

---

### HTTP Status Codes: What They Mean

Status codes are the server's way of saying "here's what happened." They follow a simple pattern:

```
1xx — Informational (100 Continue, 101 Switching Protocols)
2xx — Success        (200 OK, 201 Created, 204 No Content)
3xx — Redirect       (301 Moved, 302 Found, 304 Not Modified)
4xx — Client Error   (400 Bad Request, 401 Unauthorized, 404 Not Found)
5xx — Server Error   (500 Internal Error, 502 Bad Gateway, 503 Unavailable)
```

**The Most Important Ones:**

| Code | Name | When to Use | Real Example |
|------|------|-------------|--------------|
| 200 | OK | Request succeeded | GET /users/1 returns user data |
| 201 | Created | Resource was created | POST /users created new user |
| 204 | No Content | Success but nothing to return | DELETE /users/1 |
| 400 | Bad Request | Client sent garbage | Missing required field |
| 401 | Unauthorized | Not authenticated | No/invalid auth token |
| 403 | Forbidden | Authenticated but not allowed | Free user hitting paid feature |
| 404 | Not Found | Resource doesn't exist | GET /users/99999 |
| 409 | Conflict | State conflict | Creating user with existing email |
| 422 | Unprocessable Entity | Validation failed | Email format invalid |
| 429 | Too Many Requests | Rate limit hit | Twitter API limit |
| 500 | Internal Server Error | Server bug | Unhandled exception |
| 502 | Bad Gateway | Upstream service failed | Load balancer can't reach app |
| 503 | Service Unavailable | Server overloaded/down | Deployment in progress |

**Common Mistakes:**

```
WRONG:
GET /users/1 → 200 OK { "error": "User not found" }
             ↑ Returning 200 with an error inside is EVIL.
               Clients check the status code, not the body.

RIGHT:
GET /users/1 → 404 Not Found { "error": "User not found" }

WRONG:
DELETE /users/1 → 200 OK { "message": "Deleted" }
                ↑ If there's nothing to return, use 204.

RIGHT:
DELETE /users/1 → 204 No Content
```

---

## RESTful API Design

### URL Design: The Art of Naming Resources

URLs should represent **nouns** (things), not **verbs** (actions). The HTTP method is the verb.

```
BAD (RPC-style, verbs in URLs):
GET  /getUser?id=1
POST /createUser
POST /deleteUser?id=1
POST /updateUserEmail

GOOD (REST-style, nouns):
GET    /users/1
POST   /users
DELETE /users/1
PATCH  /users/1
```

**Hierarchy shows relationships:**

```
/users                        → All users
/users/42                     → User 42
/users/42/posts               → Posts by user 42
/users/42/posts/7             → Post 7 by user 42
/users/42/posts/7/comments    → Comments on post 7 by user 42
```

**Rules for Good URL Design:**

1. **Use plural nouns** — `/users` not `/user`
2. **Use lowercase** — `/blog-posts` not `/BlogPosts`
3. **Use hyphens, not underscores** — `/user-profiles` not `/user_profiles`
4. **Never include verbs** — `/users/42/activate` is borderline; `/activate-user?id=42` is wrong
5. **Keep it short** — Max 3 levels deep usually; beyond that it gets unwieldy
6. **Use IDs, not names** — `/users/42` not `/users/john-doe` (names change, IDs don't)

**The gray area — actions on resources:**

Sometimes you genuinely need a verb. What about "publish a post" or "send a password reset email"?

```
Option A: Map to state change (preferred)
POST /posts/7/publication     → Creates a "publication" resource (post is now published)
PATCH /posts/7 { "status": "published" }

Option B: Use sub-resources
POST /password-reset-emails   → Creates a reset email (an action as a resource)

Option C: Accept the impurity (common in practice)
POST /posts/7/publish         → Not pure REST, but everyone understands it
```

---

### API Versioning in URLs

When Instagram updates their API and changes how responses look, they can't break the 10 million apps already using the old format. The solution: versioning.

```
https://api.instagram.com/v1/users/me
https://api.instagram.com/v2/users/me
```

Both run simultaneously. Old apps use v1, new apps use v2. Instagram announces v1 deprecation 12 months in advance.

We'll cover versioning strategies in depth in the [API Versioning Strategies](#api-versioning-strategies) section.

---

### Pagination: Don't Return a Million Records

If you ask for "all Amazon products," there are 350 million items. Returning them all at once would:
- Kill the server (memory)
- Kill the network (bandwidth)
- Kill the client (can't render 350M items)

**Solution: Pagination** — return a page of results at a time.

#### Strategy 1: Offset Pagination

```
GET /products?limit=20&offset=0    → Items 1-20
GET /products?limit=20&offset=20   → Items 21-40
GET /products?limit=20&offset=40   → Items 41-60
```

**Response:**
```json
{
  "data": [...20 products...],
  "pagination": {
    "total": 350000000,
    "limit": 20,
    "offset": 0,
    "next": "/products?limit=20&offset=20",
    "prev": null
  }
}
```

**Pros:** Simple. Users can jump to any page ("go to page 500").

**Cons (Critical for interviews):**
- If someone inserts a new product between your page 1 and page 2 requests, you'll see a duplicate on page 2 (or miss one). This is called the "skip problem."
- `OFFSET 5000000` in a database means the DB scans and discards 5 million rows before returning results. Incredibly slow at scale.

#### Strategy 2: Cursor-Based Pagination (Used by Facebook, Twitter/X)

Instead of "start at row 5000," use a cursor — a pointer to your last position.

```
GET /posts?limit=20                            → First 20 posts
GET /posts?limit=20&after=cursor_abc123        → 20 posts after cursor
GET /posts?limit=20&after=cursor_def456        → Next 20 posts
```

**Response:**
```json
{
  "data": [...20 posts...],
  "pagination": {
    "next_cursor": "cursor_def456",
    "has_more": true
  }
}
```

The cursor is typically a Base64-encoded database ID or timestamp.

**Pros:** Consistent results even if data changes. Efficient — DB can use an index.

**Cons:** Can't jump to arbitrary pages. Only "next" and "prev."

**When Facebook loads your News Feed:** It uses cursor pagination. Your cursor points to the last post you saw. Next scroll loads from there. New posts added at the top don't disrupt your scroll position.

#### Strategy 3: Keyset Pagination

Similar to cursor-based but uses actual values:

```
GET /posts?limit=20&created_before=2025-06-19T10:00:00Z
```

Works great with time-series data. Highly efficient with proper DB indexing.

---

### Filtering, Sorting, and Searching

```
# Filtering
GET /products?category=electronics&brand=apple&min_price=500

# Sorting
GET /products?sort=price&order=asc
GET /products?sort=-price          (minus sign = descending, common convention)
GET /products?sort=price,name      (sort by price, then name)

# Searching
GET /products?q=wireless+headphones
GET /users?search=john

# Combined
GET /products?category=electronics&sort=-price&limit=20&offset=0
```

**Spotify's API follows this pattern exactly:**

```
GET /v1/search?q=Taylor+Swift&type=track&limit=20&offset=0&market=US
```

---

### Response Envelope Pattern

A consistent response structure makes APIs predictable:

```json
{
  "status": "success",
  "data": {
    "id": 42,
    "name": "John Doe",
    "email": "john@example.com"
  },
  "metadata": {
    "request_id": "req_abc123",
    "version": "1.2.3"
  }
}
```

For errors:

```json
{
  "status": "error",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email address is required",
    "field": "email",
    "docs": "https://api.example.com/docs/errors#VALIDATION_ERROR"
  },
  "metadata": {
    "request_id": "req_xyz789"
  }
}
```

**Stripe's error format is the gold standard — study it:**

```json
{
  "error": {
    "code": "card_declined",
    "decline_code": "insufficient_funds",
    "message": "Your card has insufficient funds.",
    "type": "card_error",
    "param": "card"
  }
}
```

---

## GraphQL

### The Problem REST Has That GraphQL Solves

Let's say you're building the Instagram mobile app profile page. You need:
- User's name and bio
- Their last 12 posts (just thumbnails)
- Their follower count

With REST, you might make 3 calls:

```
GET /users/42              → Returns 20 fields (you need 3)
GET /users/42/posts        → Returns full post data (you need just thumbnail URL)
GET /users/42/followers/count → Returns follower count
```

**Two problems:**

1. **Over-fetching** — You asked for `/users/42` and got 20 fields, but you only needed `name`, `bio`, and `avatar`. You downloaded data you don't need. On mobile with slow connections, this wastes bandwidth.

2. **Under-fetching (N+1 problem)** — You needed 3 API calls. On a slow mobile connection, each call is 100-300ms. That's 300-900ms just for API overhead. What if you needed data from 5 sources?

**GraphQL's answer: Ask for exactly what you need in one request.**

### How GraphQL Works

GraphQL is a **query language for your API** — you describe exactly what data you want, and the server returns exactly that. Nothing more, nothing less.

```
                     REST (3 requests)
  Client ──── GET /users/42 ──────────────────► Server
         ◄── 20 fields (you needed 3) ─────────
  Client ──── GET /users/42/posts ────────────► Server
         ◄── Full post objects (you needed URLs)
  Client ──── GET /users/42/followers/count ──► Server
         ◄── Count data ──────────────────────

                     GraphQL (1 request)
  Client ──── POST /graphql ──────────────────► Server
              { body: your precise query }
         ◄── Exactly what you asked for ───────
```

### GraphQL Queries

A GraphQL query looks like this:

```graphql
query GetUserProfile {
  user(id: "42") {
    name
    bio
    avatar_url
    follower_count
    posts(last: 12) {
      thumbnail_url
      likes_count
    }
  }
}
```

And the response matches the shape of the query exactly:

```json
{
  "data": {
    "user": {
      "name": "John Doe",
      "bio": "Software Engineer",
      "avatar_url": "https://cdn.example.com/avatars/42.jpg",
      "follower_count": 1847,
      "posts": [
        { "thumbnail_url": "https://cdn.example.com/posts/1_thumb.jpg", "likes_count": 234 },
        { "thumbnail_url": "https://cdn.example.com/posts/2_thumb.jpg", "likes_count": 891 }
      ]
    }
  }
}
```

Notice: Only `name`, `bio`, `avatar_url`, `follower_count` — not the 20 other user fields. Only `thumbnail_url` and `likes_count` from posts — not the full post.

**One request. Exactly what you need. Mind = blown.**

### GraphQL Schema

GraphQL APIs are strongly typed. You define a **schema** that describes all available types and operations:

```graphql
# Types
type User {
  id: ID!
  name: String!
  bio: String
  email: String!
  avatar_url: String
  follower_count: Int!
  posts(last: Int, first: Int): [Post!]!
  created_at: DateTime!
}

type Post {
  id: ID!
  caption: String
  thumbnail_url: String!
  full_image_url: String!
  likes_count: Int!
  author: User!
  comments: [Comment!]!
  created_at: DateTime!
}

# The root query type - what clients can ask for
type Query {
  user(id: ID!): User
  post(id: ID!): Post
  search(query: String!, type: SearchType!): [SearchResult!]!
}

# Mutations - how clients modify data
type Mutation {
  createPost(input: CreatePostInput!): Post!
  likePost(postId: ID!): Post!
  followUser(userId: ID!): User!
  updateProfile(input: UpdateProfileInput!): User!
}

# Subscriptions - real-time data
type Subscription {
  onNewComment(postId: ID!): Comment!
  onNewFollower: User!
}
```

The `!` means "non-null" — this field will always have a value.

### GraphQL Mutations

Mutations are how you change data (create, update, delete):

```graphql
mutation CreatePost {
  createPost(input: {
    caption: "Beautiful sunset 🌅"
    image_url: "https://cdn.example.com/uploads/sunset.jpg"
    location: "Big Sur, CA"
    hashtags: ["sunset", "california", "nature"]
  }) {
    id
    caption
    created_at
    author {
      name
    }
  }
}
```

The response includes only the fields you requested from the newly created post.

### GraphQL Subscriptions (Real-Time)

Subscriptions are for real-time updates. When a new comment is posted, all clients subscribed to that post get notified:

```graphql
subscription OnNewComment {
  onNewComment(postId: "post_789") {
    id
    text
    author {
      name
      avatar_url
    }
    created_at
  }
}
```

This keeps a WebSocket connection open. When the event fires server-side, all subscribers get the data pushed to them.

### GraphQL Fragments: Reusing Query Parts

If you're querying user data in multiple places and always need the same fields, define a fragment:

```graphql
fragment UserBasicInfo on User {
  id
  name
  avatar_url
  follower_count
}

query GetPost {
  post(id: "post_789") {
    caption
    author {
      ...UserBasicInfo       # Reuse the fragment
    }
    likes_count
  }
}

query GetComment {
  comment(id: "comment_456") {
    text
    author {
      ...UserBasicInfo       # Same fragment, consistent fields
    }
  }
}
```

### The N+1 Problem in GraphQL

This is a critical interview topic. GraphQL makes it dangerously easy to accidentally write queries that cause hundreds of database calls.

**The Problem:**

```graphql
query GetPosts {
  posts(first: 100) {     # 1 DB query for posts
    id
    caption
    author {              # This triggers 1 DB query PER post!
      name                # = 100 extra queries! Total: 101 queries
    }
  }
}
```

Sequence without a fix:
```
1. Query: SELECT * FROM posts LIMIT 100
2. For post 1: SELECT * FROM users WHERE id = ?
3. For post 2: SELECT * FROM users WHERE id = ?
... 100 more queries
```

That's 101 database queries for what looks like a simple request. At scale, this destroys performance.

**The Solution: DataLoader (Batch + Cache)**

Facebook (who invented GraphQL) also invented **DataLoader** to solve this:

```javascript
// DataLoader batches all user ID requests in a single "tick"
// Then fires ONE database query for ALL of them

const userLoader = new DataLoader(async (userIds) => {
  // Instead of 100 separate queries:
  const users = await db.query(
    'SELECT * FROM users WHERE id = ANY(?)', [userIds]
  );
  // Return users in the same order as userIds
  return userIds.map(id => users.find(u => u.id === id));
});
```

Result: Instead of 101 queries, you get:
1. `SELECT * FROM posts LIMIT 100`
2. `SELECT * FROM users WHERE id IN (1, 2, 3, ..., 100)` — ONE batched query

### When to Choose GraphQL Over REST

| Choose GraphQL When... | Choose REST When... |
|------------------------|---------------------|
| Multiple clients with different data needs (mobile vs web vs smartwatch) | Simple CRUD operations |
| Rapid frontend iteration (backend doesn't need to change) | Well-defined, stable data requirements |
| Complex, interconnected data (social graphs) | Public API for third-party developers |
| Reducing over-fetching is critical (mobile, slow networks) | Simple team without GraphQL expertise |
| Strong typing and self-documentation matters | You need HTTP caching |

**Real companies using GraphQL:**
- **GitHub API v4** — Replaced their REST API for complex queries
- **Shopify** — Their storefront API serves wildly different client needs
- **Twitter/X** — Internal services
- **Netflix** — Their "Falcor" system, then migrated to GraphQL Federation
- **Facebook** — Invented it; uses it everywhere internally

---

## gRPC

### What the Heck is gRPC?

**gRPC** stands for **Google Remote Procedure Call**. Open-sourced by Google in 2015. Used internally at Google since much earlier.

**Plain-English definition:** gRPC lets one service call a function on another service as if it were a local function call — but the other service might be running on a different server, in a different data center, on a different continent.

**Analogy:** Imagine you have a calculator on your desk. You type `5 + 3` and get `8`. Now imagine that calculator is actually running on a server in Tokyo, but it works exactly the same from your perspective. That's RPC. gRPC is Google's modern, high-performance version of this idea.

### Protocol Buffers: The Secret Weapon

REST uses JSON. JSON is human-readable, which is nice. But it's also:
- Verbose (keys are repeated as strings for every record)
- Slow to parse (text-based)
- Weakly typed (no enforcement of field types)

gRPC uses **Protocol Buffers** (Protobuf) — a binary serialization format also created by Google.

**Comparison:**

```
JSON (text-based):
{
  "user_id": 12345,
  "name": "Alice Smith",
  "email": "alice@example.com",
  "age": 28
}
→ 73 bytes as text

Protobuf (binary):
→ ~22 bytes binary (3x smaller)
→ 5-10x faster to serialize/deserialize
```

**Defining a Protobuf schema (.proto file):**

```protobuf
syntax = "proto3";

package user;

// The service definition (what functions are available)
service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc CreateUser (CreateUserRequest) returns (User);
  rpc UpdateUser (UpdateUserRequest) returns (User);
  rpc ListUsers (ListUsersRequest) returns (stream User);    // Server streaming
  rpc ImportUsers (stream User) returns (ImportResult);      // Client streaming
  rpc SyncUsers (stream User) returns (stream User);        // Bidirectional streaming
}

// Message definitions (like type/struct definitions)
message User {
  int32 id = 1;
  string name = 2;
  string email = 3;
  int32 age = 4;
  repeated string roles = 5;   // "repeated" = array/list
  UserStatus status = 6;
}

enum UserStatus {
  ACTIVE = 0;
  INACTIVE = 1;
  BANNED = 2;
}

message GetUserRequest {
  int32 user_id = 1;
}

message CreateUserRequest {
  string name = 1;
  string email = 2;
  int32 age = 3;
}

message ListUsersRequest {
  int32 page = 1;
  int32 page_size = 2;
}
```

From this `.proto` file, you run the protobuf compiler (`protoc`) and it **generates client and server code** in Go, Python, Java, C++, Node.js, Ruby, PHP, and more automatically.

**This is huge:** Define the interface once, get type-safe clients in every language automatically. No hand-writing JSON parsing. No version mismatch issues.

### Why gRPC Is Faster Than REST

Four reasons:

#### 1. Binary Protocol (Protobuf vs JSON)

```
REST with JSON:
Client → [Serialize to JSON string] → [Send over network] → [Parse JSON] → Server
                ↑ SLOW                                           ↑ SLOW

gRPC with Protobuf:
Client → [Serialize to binary] → [Send over network] → [Parse binary] → Server
              ↑ FAST                                        ↑ FAST
```

#### 2. HTTP/2 vs HTTP/1.1

REST typically uses HTTP/1.1. gRPC uses HTTP/2.

```
HTTP/1.1:
Connection 1: Request → Response → Request → Response (sequential)
Connection 2: Request → Response
Connection 3: Request → Response
(Browsers open multiple connections to get parallelism)

HTTP/2:
Single Connection:
Stream 1: Request → ████████████████ → Response
Stream 2:   Request → ████████ → Response
Stream 3:     Request → ████████████ → Response
(True multiplexing on one connection)
```

HTTP/2 means:
- **Multiplexing** — Multiple requests in flight on one connection simultaneously
- **Header compression** — HTTP headers (which are often large) are compressed
- **Server push** — Server can proactively send data the client will need

#### 3. Streaming

gRPC supports four types of communication:

```
1. Unary (like REST):
   Client ──── Request ────► Server
   Client ◄─── Response ─── Server

2. Server Streaming:
   Client ──── Request ────► Server
   Client ◄─── Response 1 ─ Server
   Client ◄─── Response 2 ─ Server
   Client ◄─── Response 3 ─ Server
   (Server sends a stream of responses)

3. Client Streaming:
   Client ──── Request 1 ──► Server
   Client ──── Request 2 ──► Server
   Client ──── Request 3 ──► Server
   Client ◄─── Response ─── Server
   (Client sends a stream, server replies once)

4. Bidirectional Streaming:
   Client ◄──── Request/Response ────► Server
   Client ◄──── Request/Response ────► Server
   (Both sides stream simultaneously)
```

**Real use case for bidirectional streaming:** Google Maps' turn-by-turn directions. Your phone streams your GPS coordinates to Google's servers. Google's servers stream updated route instructions back. Neither side waits for the other to finish.

#### 4. Code Generation = No Runtime Errors

With REST, if the server changes a field name from `user_name` to `username`, your client still compiles fine — but crashes at runtime when it tries to read `user_name`. With gRPC, the change to the `.proto` file causes client code generation to change too. **If it compiles, it's compatible.**

### How Google Uses gRPC Internally

Google has thousands of microservices. Google Search involves hundreds of sub-calls to different services (spell checking, indexing, ranking, ads, safety filtering, personalization). ALL of these internal calls use gRPC.

```
                     Google Search Request
                            |
                    [Search Frontend]
                    /     |    |    \
                   /      |    |     \
          [Spell    [Index  [Rank  [Ads
          Check]    Lookup] Service] Service]
             |       |      |        |
        All four called via gRPC simultaneously
        All results merged and returned
```

The sub-calls are so fast (gRPC + HTTP/2 + Protobuf) that hundreds of them can happen in the ~100ms Google Search response time.

### gRPC Limitations

| Limitation | Impact |
|-----------|--------|
| Not human-readable | Can't debug with curl or browser directly |
| Poor browser support | Browsers don't support HTTP/2 trailers; need gRPC-Web proxy |
| Steep learning curve | .proto files, code generation, new concepts |
| Less caching | Binary over HTTP/2 is hard to cache at CDN level |
| Not great for public APIs | Developers expect REST+JSON for public APIs |

### When to Use gRPC

Use gRPC for **internal microservice communication** where:
- **Performance is critical** (high-frequency service-to-service calls)
- **You control both client and server** (internal teams)
- **Polyglot services** (Go service calling Python service calling Java service)
- **Real-time streaming** is needed

Use REST for **public APIs**, external partners, and browser-facing APIs.

---

## WebSockets

### The Problem with HTTP for Real-Time Apps

HTTP is a request-response protocol. The client asks, the server answers. Done. Connection closed.

**What if you want real-time updates?** Like WhatsApp messages, or Robinhood stock prices, or Google Docs collaborative editing?

**Bad solution 1: Polling**

```
Client: "Any new messages?"
Server: "Nope."
(1 second later)
Client: "Any new messages?"
Server: "Nope."
(1 second later)
Client: "Any new messages?"
Server: "Yes! Here's a message."
```

This creates thousands of useless requests per second across millions of users. Absolutely hammers the server.

**Bad solution 2: Long Polling**

```
Client: "Any new messages? I'll wait..."
Server: (holds the connection open, waiting for a message)
Server: "Here's a message!" (finally responds when message arrives)
Client: "Any new messages? I'll wait..."
```

Better than polling, but still wastes resources with open connections that mostly sit idle.

**Good solution: WebSockets**

### How WebSockets Work

WebSockets start with a regular HTTP connection (called an "upgrade handshake"), then convert it to a persistent bidirectional connection:

```
Phase 1: HTTP Upgrade Handshake
Client → GET /chat HTTP/1.1
         Upgrade: websocket
         Connection: Upgrade
         Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw==

Server → HTTP/1.1 101 Switching Protocols
         Upgrade: websocket
         Connection: Upgrade
         Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=

Phase 2: Persistent Bidirectional Connection
Client ←──────────────────────────────► Server
       Both can send messages any time
       No request-response needed
       Connection stays open until explicitly closed
```

### How WhatsApp Uses WebSockets

```
Alice's Phone                WhatsApp Servers              Bob's Phone
     |                            |                             |
     |── WebSocket Connected ────►|                             |
     |                            |◄─── WebSocket Connected ───|
     |                            |                             |
     |── "Hey Bob!" ─────────────►|                             |
     |                            |──── "Hey Bob!" ────────────►|
     |                            |◄─── "✓✓" (delivered) ──────|
     |◄── "✓✓" (delivered) ───── |                             |
     |                            |                             |
     |                            |◄─── "Hey Alice!" ──────────|
     |◄──── "Hey Alice!" ────────|                             |
     |── "✓✓" (delivered) ───────►|                             |
```

Key points:
- Both phones maintain persistent WebSocket connections to WhatsApp servers
- When Alice sends a message, it goes to the server, server pushes it to Bob
- The "delivered" (double check) confirmation travels back the same way
- No polling. Sub-100ms message delivery at global scale

### WebSocket Use Cases

| Application | What WebSockets Enable |
|-------------|----------------------|
| WhatsApp / Telegram | Real-time messaging |
| Slack | Live chat, presence indicators |
| Google Docs | Collaborative editing |
| Robinhood / Binance | Live price feeds |
| Online gaming | Player position updates |
| Figma | Real-time collaborative design |
| GitHub Copilot | Streaming code suggestions |
| Live sports scores | Score updates without refresh |

### WebSocket vs Server-Sent Events (SSE)

| | WebSocket | Server-Sent Events (SSE) |
|--|-----------|--------------------------|
| Direction | Bidirectional | Server → Client only |
| Protocol | Custom (ws://) | HTTP |
| Reconnect | Manual | Automatic |
| Browser support | Excellent | Good (not IE) |
| Proxy/firewall friendly | Sometimes problematic | Yes (just HTTP) |
| Use case | Chat, gaming, collaboration | Live feeds, notifications |

**SSE is great for:** stock tickers, news feeds, live dashboards, GitHub Actions progress — anything where the server streams updates to the client but the client doesn't send data back.

---

## API Versioning Strategies

### Why You Need Versioning

Your API is a contract. Breaking that contract breaks all clients using it. But software must evolve. Versioning lets you evolve without breaking existing clients.

**The three main strategies:**

### Strategy 1: URL Versioning

Put the version in the URL path:

```
https://api.stripe.com/v1/charges
https://api.twitter.com/2/tweets
https://api.github.com/v3/repos
```

**Pros:**
- Extremely visible and obvious — developers immediately know what version they're on
- Easy to test in a browser or curl
- Easy to route at the load balancer level (different /v2 traffic to different servers)
- Bookmark-able — URLs are self-contained

**Cons:**
- "Unclean" — purists argue the URL should identify a resource, not a version of an API
- Creates duplicate URL spaces when versions multiply
- Need to maintain multiple codebases or routing rules

**Used by:** Stripe, Twitter/X, GitHub, Twilio — basically everyone in practice.

### Strategy 2: Header Versioning

Put the version in an HTTP header:

```http
GET /users/42
Accept: application/vnd.myapi.v2+json

# Or:
GET /users/42
API-Version: 2025-06-01
```

**Pros:**
- "Cleaner" URLs — `/users/42` works for all versions
- More aligned with HTTP standards (`Accept` header was designed for content negotiation)
- Dates as versions (like Stripe and Cloudflare do) communicate breaking-change timing

**Cons:**
- Invisible — just looking at a URL you can't tell what version it's requesting
- Harder to test in browser (need tools like Postman or curl)
- Easy to forget to set the header; might silently fall back to old version
- Caches may serve wrong-version responses

**Stripe's approach** (elegant): They use dates in headers and your account is pinned to the API version when you created it:

```http
Stripe-Version: 2023-10-16
```

### Strategy 3: Query Parameter Versioning

```
GET /users/42?api_version=2
GET /users/42?v=2
```

**Pros:** Simple to implement and test

**Cons:** Caching issues, messy URLs, easy to miss

**Verdict:** Almost no major API uses this. Avoid it.

### Strategy 4: API Evolution Without Versioning (GraphQL approach)

GraphQL takes a different stance: Instead of versioning, you evolve the schema:
- **Add** new fields freely (clients that don't request them aren't affected)
- **Deprecate** old fields (mark with `@deprecated` directive, keep them for 12 months)
- **Never remove** fields until all clients have migrated

```graphql
type User {
  id: ID!
  name: String!
  username: String! @deprecated(reason: "Use handle instead")
  handle: String!   # New field
}
```

This works great for GraphQL but is harder with REST.

### Versioning Best Practices

1. **Default to URL versioning** — it's what developers expect
2. **Maintain at least 2 versions simultaneously** — give clients 12+ months to migrate
3. **Announce deprecations clearly** with sunset dates in headers:
   ```http
   Sunset: Sat, 31 Dec 2025 23:59:59 GMT
   Deprecation: Mon, 01 Jun 2025 00:00:00 GMT
   Link: <https://api.example.com/v2>; rel="successor-version"
   ```
4. **Version on breaking changes only** — adding new fields is not a breaking change
5. **What counts as a breaking change:**
   - Removing a field
   - Renaming a field
   - Changing a field's type (string → integer)
   - Changing authentication method
   - Changing error codes
   - Requiring a new mandatory field

---

## API Authentication

### Why Authentication Matters

Without authentication, anyone on the internet can call your API. They could read all your users' data, delete records, run up enormous compute costs, or reverse-engineer your business logic.

**Authentication** = "Who are you?" (proving identity)
**Authorization** = "What are you allowed to do?" (checking permissions)

### Method 1: API Keys

The simplest approach. You get a secret string. Include it with every request.

```http
GET /v1/charges HTTP/1.1
Host: api.stripe.com
Authorization: Bearer api_key

# Or as a query parameter (less secure):
GET /data?api_key=your_key_here
```

**How it works:**
```
Developer requests API key from Stripe dashboard
Stripe generates: api_key
Developer stores this key in their app's environment variables
Every API call includes this key
Stripe looks up the key → finds the associated account → authorizes the request
```

**Pros:**
- Extremely simple to implement and use
- Easy to rotate (generate new key, update everywhere, revoke old key)
- Easy to audit (each key is tied to an account/app)

**Cons:**
- If key is leaked, attacker has full access until key is revoked
- Keys have no built-in expiry
- Not suitable for client-side use (anyone can see keys in browser code)
- One key often has too much power (no scoping by default)

**Best practices:**
- Never put API keys in client-side JavaScript or mobile app code
- Store in environment variables, never in code
- Rotate keys regularly
- Use separate keys for dev/staging/production
- Create keys with minimum required permissions (principle of least privilege)
- Monitor for unusual usage patterns

**Used for:** Server-to-server calls, CI/CD pipelines, internal tools. Stripe, SendGrid, Twilio, OpenAI all use API keys for server-side access.

### Method 2: OAuth 2.0

OAuth 2.0 is an authorization framework that lets users grant your app access to their data on another service — without sharing their password.

**The "Log in with Google" flow you see everywhere is OAuth 2.0.**

**Real example:** You use a third-party calendar app. You want it to access your Google Calendar. Do you give the calendar app your Google password? NO! You use OAuth:

```
Step 1: Calendar app redirects you to Google
        URL: accounts.google.com/o/oauth2/auth?
              client_id=calendar_app_id
              &redirect_uri=https://calapp.com/callback
              &scope=https://www.googleapis.com/auth/calendar.readonly
              &response_type=code

Step 2: You log in to Google directly (calendar app never sees your password)
        Google asks: "Calendar App wants to read your calendar. Allow?"
        You click: Allow

Step 3: Google redirects back to calendar app with an authorization code
        https://calapp.com/callback?code=4/P7q7W91

Step 4: Calendar app exchanges code for tokens (server-side, secret)
        POST https://oauth2.googleapis.com/token
        {
          "code": "4/P7q7W91",
          "client_id": "calendar_app_id",
          "client_secret": "calendar_app_secret"
        }
        Response: {
          "access_token": "ya29.a0AfH...",   // Short-lived (1 hour)
          "refresh_token": "1//0g..."        // Long-lived (use to get new access tokens)
        }

Step 5: Calendar app uses access token to call Google Calendar API
        GET /calendars/primary/events
        Authorization: Bearer ya29.a0AfH...
```

**The Access Token / Refresh Token pattern:**

```
Access Token:  Short-lived (1 hour). Used for API calls.
               If stolen, attacker has 1 hour of access.

Refresh Token: Long-lived (months). Stored securely.
               Used ONLY to get new access tokens.
               If access token expires, use refresh token to get new one.
               If refresh token is compromised, revoke it → user re-authenticates.
```

**OAuth 2.0 Grant Types:**

| Grant Type | When to Use | Example |
|-----------|-------------|---------|
| Authorization Code | Web/mobile apps where user logs in | "Log in with Google" |
| Authorization Code + PKCE | Single-page apps, mobile | Modern best practice |
| Client Credentials | Server-to-server (no user involved) | Background jobs, machine-to-machine |
| Device Flow | TV apps, IoT | Netflix on a Smart TV |

### Method 3: JWT (JSON Web Tokens)

JWT is a compact, self-contained token format. It's not an authentication protocol — it's a token format that can be used with OAuth or independently.

**A JWT looks like:**

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwicm9sZXMiOlsiYWRtaW4iLCJ1c2VyIl0sImlhdCI6MTUxNjIzOTAyMiwiZXhwIjoxNTE2MjQyNjIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

Three base64-encoded parts separated by dots:

```
HEADER.PAYLOAD.SIGNATURE

Header:
{
  "alg": "HS256",    // Signing algorithm
  "typ": "JWT"       // Token type
}

Payload (the actual data):
{
  "sub": "user_12345",          // Subject (user ID)
  "name": "John Doe",
  "roles": ["admin", "user"],
  "iat": 1516239022,            // Issued at (Unix timestamp)
  "exp": 1516242622             // Expires at (Unix timestamp)
}

Signature:
HMACSHA256(
  base64(Header) + "." + base64(Payload),
  secret_key
)
```

**Why JWT is powerful:**

The server doesn't need to look up the token in a database to validate it. It just:
1. Decodes the base64 parts
2. Checks the signature using the secret key
3. Checks the expiry time
4. If signature is valid → token is genuine → trust the claims

This is **stateless** — no database lookup needed. Scales massively.

**JWT trade-offs:**

```
PROS:
✓ Stateless — no DB lookup to validate
✓ Self-contained — carries user info (no extra DB call)
✓ Works across domains and services
✓ Signed — tamper-evident

CONS:
✗ Cannot be "revoked" once issued (until it expires)
  → If user logs out or is banned, their old JWT still works until it expires
  → Solution: Short expiry (15 min) + refresh tokens, or maintain a revocation list
✗ Token size — larger than session IDs
✗ Secret key management — if key is leaked, all tokens are compromised
```

### Choosing the Right Authentication Method

| Scenario | Recommended Method |
|----------|-------------------|
| Server-to-server API calls | API Keys or OAuth Client Credentials |
| User-facing web/mobile app (your own auth) | JWT in your own auth system |
| Third-party integrations ("Login with X") | OAuth 2.0 Authorization Code Flow |
| Mobile app accessing your API | OAuth 2.0 + PKCE |
| Internal microservices | Mutual TLS (mTLS) or service mesh tokens |
| Public read-only API | API Keys (or none, for public data) |

---

## Rate Limiting

### Why Rate Limiting Exists

Without rate limiting:
- A misbehaving client could send 100,000 requests per second, crashing your server
- A malicious attacker could enumerate all your users by brute-forcing IDs
- A single customer could use 99% of your capacity, affecting everyone else
- Your costs could spiral out of control

**Rate limiting** = capping how many requests a client can make in a time window.

**Twitter/X limits:** Standard API: 500,000 tweets/month per app. Free tier: 1,500 tweets/month. When you hit the limit: `429 Too Many Requests`.

### Algorithm 1: Token Bucket

Think of it as a bucket that fills with tokens at a steady rate. Each request consumes one token. If the bucket is empty, the request is denied.

```
Bucket capacity: 100 tokens
Refill rate: 10 tokens per second

Second 0:  Bucket = 100 tokens (full)
Second 0:  Client sends 50 requests → 50 tokens used → Bucket = 50 tokens
Second 0:  Client sends 60 more → Only 50 tokens → 50 allowed, 10 rejected
Second 1:  Bucket refills by 10 → Bucket = 60 tokens
Second 1:  Client sends 20 requests → Bucket = 40 tokens

Diagram:

                  [Token Bucket]
                  ┌──────────────┐
     Refill ──+──►│ ▓▓▓▓▓▓░░░░░ │ 60/100 tokens
    10/sec    │   └──────┬───────┘
              │          │
              │   Request consumes 1 token
              │          │
              │          ▼
              │   [Request Handler]
              │          │
              │   If token available: process
              │   If empty: reject (429)
```

**Pros:**
- Allows bursting — if you haven't made requests in a while, you can burst up to capacity
- Smooth average rate

**Cons:**
- Two parameters to tune (capacity + refill rate)
- If multiple servers need to share the same bucket, need distributed state (Redis)

**Token Bucket in Practice (Stripe's approach):**

Stripe uses token bucket per API key. You might have a capacity of 100 requests, refilling at 10/second. This lets you burst for legitimate spikes while preventing abuse.

### Algorithm 2: Leaky Bucket

Think of a bucket with a hole in the bottom. Requests drip in from the top. They leak out (are processed) at a constant rate. If the bucket is full (overflow), new requests are dropped.

```
                  Requests arrive (variable rate)
                         ↓ ↓ ↓↓↓ ↓  ↓↓↓
                  ┌──────────────────┐
                  │ Queue (bucket)   │
                  │ ████████░░░░░░░░ │ (fills up under burst)
                  └─────────┬────────┘
                             │ Leak: processes at constant rate
                             ↓ ↓ ↓ ↓ ↓ ↓ ↓
                         [Processing]
                        (constant rate)
```

**Difference from Token Bucket:**
- Token Bucket: Bursting is allowed (tokens accumulate when idle)
- Leaky Bucket: Output rate is **always constant** — smooths out bursts

**Use Leaky Bucket when:** You need consistent, predictable throughput. Good for payment processing where you want a steady stream, not spikes.

### Algorithm 3: Fixed Window Counter

Simplest algorithm. Count requests in fixed time windows.

```
Window: 1 minute, Limit: 100 requests

Minute 1:  Requests 1-100: ALLOWED
           Request 101: DENIED (429)

Minute 2 starts: Counter resets to 0
           Requests 1-100: ALLOWED again
```

**Critical flaw:** At the boundary between windows:

```
Minute 1 ends:    50 requests (50 slots remaining, wasted)
Minute 2 starts:  100 requests immediately
= 150 requests in 2 seconds around the boundary!
```

### Algorithm 4: Sliding Window Log

Keeps an exact log of all request timestamps. On each request, purge timestamps older than the window, count remaining, check against limit.

```
Limit: 100 per minute
Current time: 12:05:30

Request log timestamps in last minute:
[12:04:30, 12:04:45, 12:05:00, ..., 12:05:29]  (95 entries)

New request at 12:05:30:
Count entries from 12:04:30 to 12:05:30 = 95
95 < 100 → ALLOW, log 12:05:30
```

**Pros:** Precisely accurate. No boundary issues.
**Cons:** Storing all timestamps is memory-intensive for high-volume APIs.

### Rate Limiting in Practice

**Where to implement:**

```
Internet
   │
   ▼
[CDN / Edge] ←── Rate limit by IP (DDoS protection)
   │
   ▼
[API Gateway] ←── Rate limit by API Key / OAuth token
   │
   ▼
[Load Balancer]
   │
   ▼
[Application] ←── Business-logic rate limits (per user, per plan)
   │
   ▼
[Database] ←── Query rate limits (protect DB from runaway queries)
```

**Distributed Rate Limiting with Redis:**

When you have multiple API servers, the rate limit bucket must be shared:

```
Server 1 receives request → CHECK Redis counter for this API key
Server 2 receives request → CHECK Redis counter for this API key
Server 3 receives request → CHECK Redis counter for this API key
                               ↑
                         Single Redis holds the shared counter
```

Redis INCR is atomic, so concurrent requests from multiple servers are handled safely.

**Response headers clients should include:**

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 37
X-RateLimit-Reset: 1719835200
Retry-After: 60        (on 429 response)
```

---

## API Anti-Patterns

### Anti-Pattern 1: Verbs in URLs (RPC-over-HTTP)

```
BAD:
POST /createUser
POST /getUserById
POST /deleteUser
POST /updateUserPassword
POST /sendPasswordResetEmail

GOOD:
POST   /users
GET    /users/{id}
DELETE /users/{id}
PATCH  /users/{id}/password
POST   /password-reset-requests
```

**Why it's bad:** You've essentially invented your own protocol. New developers can't guess your URL structure. No consistency across endpoints.

### Anti-Pattern 2: Ignoring HTTP Status Codes

```
BAD:
GET /users/99999 → 200 OK
{
  "success": false,
  "error": "User not found"
}
                ↑ 200 means success! Client code checks status codes!
                  This breaks every HTTP client, monitoring tool, and load balancer.

GOOD:
GET /users/99999 → 404 Not Found
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "No user found with ID 99999"
  }
}
```

**Real consequence:** Monitoring tools that alert on 5xx errors miss your actual errors. CDNs cache your error responses as successes. Client libraries don't raise exceptions.

### Anti-Pattern 3: Chatty APIs (Too Many Round Trips)

```
BAD (12 separate API calls to load a profile page):
GET /users/42
GET /users/42/posts?limit=12
GET /users/42/followers/count
GET /users/42/following/count
GET /users/42/stories
GET /users/42/highlights
GET /users/42/saved
...

Each call = 1 network round trip = 50-200ms
12 sequential calls = 600ms - 2.4 seconds just for API calls!

GOOD (1 call with query parameters or GraphQL):
GET /users/42?include=posts,stories,counts
OR use GraphQL to fetch exactly what you need in one query
```

**Real Instagram consequence:** Instagram initially had this problem on mobile. Slow networks (2G in India) made the app painful. They redesigned APIs to return composite responses optimized for each screen.

### Anti-Pattern 4: Exposing Internal Implementation Details

```
BAD:
GET /mysql_users_table/42
GET /mongodb_documents/user_collection/42
POST /run_sql?query=SELECT * FROM users WHERE id=42

These expose:
- Your database technology (lock-in, security risk)
- Your internal data structure
- Potential for SQL injection
- No abstraction layer
```

Your API should expose **business concepts**, not database tables.

### Anti-Pattern 5: Breaking Changes Without Versioning

This happens constantly and breaks clients:

```
Version 1 response:
{
  "user_name": "john_doe",    // String
  "age": "28"                 // String (bad type, but it's what clients are using)
}

Version 1 response (after "fix"):
{
  "username": "john_doe",     // Renamed field → BREAKING
  "age": 28                   // Now integer → BREAKING for clients expecting string
}

All existing clients BREAK with no warning.
```

**Rule:** Never change or remove a field. Only add new fields. When you must remove, version.

### Anti-Pattern 6: Inconsistent Naming Conventions

```
BAD (mixing naming styles across the API):
{
  "userId": 42,           // camelCase
  "user_name": "alice",   // snake_case
  "UserEmail": "...",     // PascalCase
  "phone-number": "..."   // kebab-case
}

GOOD (pick one, use it everywhere):
{
  "user_id": 42,
  "user_name": "alice",
  "email": "alice@example.com",
  "phone_number": "555-1234"
}
```

**JSON convention:** `snake_case` (Python/Ruby/PostgreSQL style) or `camelCase` (JavaScript style). Pick one. Google APIs use `camelCase`. Stripe uses `snake_case`. Both are fine. Mixing is not.

### Anti-Pattern 7: Not Handling Partial Failures

```
BAD: All-or-nothing with no feedback
POST /batch-create-users
Body: [100 users]
Response: 500 Internal Server Error
         (User 47 had an invalid email. But what about the other 99?)

GOOD: Report partial success
POST /batch-create-users
Body: [100 users]
Response: 207 Multi-Status
{
  "succeeded": 99,
  "failed": 1,
  "errors": [
    { "index": 46, "user_id": null, "error": "Invalid email format" }
  ],
  "created_ids": [1001, 1002, ...]
}
```

### Anti-Pattern 8: Massive Response Payloads

```
BAD:
GET /users → Returns all 50 million users at once. Server dies.

BAD:
GET /users/42 → Returns all 500 fields in the user table including internal flags,
                 audit logs, and system metadata not relevant to any client.

GOOD:
GET /users?limit=100&cursor=xyz   → Paginated
GET /users/42?fields=name,email   → Field selection
GET /users/42                     → Sensible default set of fields
```

### Anti-Pattern 9: Poor Error Messages

```
BAD:
{ "error": "Error occurred" }
{ "error": "Invalid input" }
{ "error": "500" }

These tell the developer NOTHING. Hours of debugging wasted.

GOOD (Stripe's error format is exemplary):
{
  "error": {
    "type": "invalid_request_error",
    "code": "parameter_missing",
    "param": "amount",
    "message": "Missing required param: amount.",
    "doc_url": "https://stripe.com/docs/api/errors"
  }
}
```

Developers can immediately look up the error code in your docs and know exactly what to fix.

### Anti-Pattern 10: No Idempotency Keys for Non-Idempotent Operations

When charging a customer, network failures mean you might not know if the request succeeded. If you retry, you might double-charge.

```
BAD:
POST /charges
Body: { "amount": 100, "currency": "usd" }
→ Network timeout. Did it succeed? Retry and risk charging twice.

GOOD (Stripe's approach):
POST /charges
Idempotency-Key: charge_attempt_abc123    ← Client-generated unique key
Body: { "amount": 100, "currency": "usd" }
→ Network timeout. Retry with the SAME idempotency key.
→ If the first attempt succeeded, Stripe returns the original response.
→ If it failed, Stripe tries again.
→ Either way, customer is charged exactly once.
```

---

## OpenAPI / Swagger Documentation

### What Is OpenAPI?

**OpenAPI** (formerly Swagger) is a standard format for describing REST APIs in a machine-readable way (YAML or JSON). An OpenAPI spec is like a blueprint for your API.

Think of it as the menu from our restaurant analogy — but a menu that computers can also read, so they can automatically build tools from it.

### What You Get From an OpenAPI Spec

1. **Interactive documentation** (Swagger UI) — Developers can read docs AND try API calls in the browser
2. **Client SDK generation** — Generate a Python, Java, Go, TypeScript client library automatically
3. **Server stub generation** — Generate boilerplate server code
4. **Test generation** — Generate test cases from the spec
5. **Validation** — Validate requests/responses against the spec at runtime
6. **Contract testing** — Ensure server and client agree on the API shape

### OpenAPI Spec Example

```yaml
openapi: "3.0.3"
info:
  title: "Bookstore API"
  description: "API for managing books and orders"
  version: "1.0.0"
  contact:
    email: "api-support@bookstore.com"

servers:
  - url: "https://api.bookstore.com/v1"
    description: "Production"
  - url: "https://api-staging.bookstore.com/v1"
    description: "Staging"

paths:
  /books:
    get:
      summary: "List all books"
      description: "Returns a paginated list of books"
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
        - name: cursor
          in: query
          schema:
            type: string
        - name: category
          in: query
          schema:
            type: string
            enum: [fiction, non-fiction, science, history]
      responses:
        "200":
          description: "Success"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/BookList"
        "400":
          $ref: "#/components/responses/BadRequest"
        "429":
          $ref: "#/components/responses/RateLimitExceeded"

    post:
      summary: "Create a new book"
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateBookInput"
      responses:
        "201":
          description: "Book created successfully"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Book"
        "422":
          $ref: "#/components/responses/ValidationError"

  /books/{id}:
    parameters:
      - name: id
        in: path
        required: true
        schema:
          type: integer
    get:
      summary: "Get a book by ID"
      responses:
        "200":
          description: "Success"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Book"
        "404":
          $ref: "#/components/responses/NotFound"

components:
  schemas:
    Book:
      type: object
      properties:
        id:
          type: integer
          example: 42
        title:
          type: string
          example: "The Pragmatic Programmer"
        author:
          type: string
        isbn:
          type: string
          pattern: "^\\d{13}$"
        price:
          type: number
          format: float
          minimum: 0
        category:
          type: string
        created_at:
          type: string
          format: date-time
      required: [id, title, author, isbn, price]

    CreateBookInput:
      type: object
      properties:
        title:
          type: string
          minLength: 1
          maxLength: 255
        author:
          type: string
        isbn:
          type: string
        price:
          type: number
          minimum: 0
      required: [title, author, isbn, price]

    BookList:
      type: object
      properties:
        data:
          type: array
          items:
            $ref: "#/components/schemas/Book"
        pagination:
          $ref: "#/components/schemas/Pagination"

    Pagination:
      type: object
      properties:
        next_cursor:
          type: string
          nullable: true
        has_more:
          type: boolean

  responses:
    BadRequest:
      description: "Invalid request"
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/Error"
    NotFound:
      description: "Resource not found"
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/Error"
    ValidationError:
      description: "Validation failed"
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/Error"
    RateLimitExceeded:
      description: "Too many requests"
      headers:
        Retry-After:
          schema:
            type: integer

  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
    ApiKeyAuth:
      type: apiKey
      in: header
      name: X-API-Key
```

### API Documentation Best Practices

1. **Document every endpoint** — Even internal ones (internal developers are users too)
2. **Provide examples for every request and response** — Real data, not placeholder values
3. **Document error codes** — What does each 4xx error mean in your API's context?
4. **Include a "Getting Started" guide** — How to get credentials and make your first call
5. **Version your docs alongside your API**
6. **Provide Postman/Insomnia collections** — Let developers import and run immediately
7. **Keep docs in sync with code** — Consider generating docs from code annotations

---

## Comparison Table

### REST vs GraphQL vs gRPC

| Feature | REST | GraphQL | gRPC |
|---------|------|---------|------|
| **Protocol** | HTTP/1.1 or 2 | HTTP/1.1 or 2 | HTTP/2 |
| **Data format** | JSON (or XML) | JSON | Protocol Buffers (binary) |
| **Performance** | Good | Good | Excellent |
| **Type system** | None (optional OpenAPI) | Strong (schema required) | Strong (Protobuf) |
| **Learning curve** | Low | Medium | High |
| **Browser support** | Excellent | Good | Poor (needs gRPC-Web) |
| **Caching** | Excellent (HTTP caching) | Difficult | Difficult |
| **Streaming** | Limited (SSE) | Via subscriptions | Native (4 modes) |
| **Code generation** | Optional (OpenAPI) | Good tooling | Excellent (protoc) |
| **Over-fetching** | Common problem | Solved by design | N/A |
| **Under-fetching** | Common problem | Solved by design | N/A |
| **Versioning** | URL/header versioning | Schema evolution | Package versioning |
| **Error handling** | HTTP status codes | `errors` array in response | Status codes (different from HTTP) |
| **Documentation** | OpenAPI/Swagger | Schema is self-documenting | .proto files |
| **Third-party tools** | Huge ecosystem | Growing | Limited |
| **Best for** | Public APIs, CRUD apps | Complex data, mobile | Internal microservices |

### When to Use Each

```
                      PUBLIC API for
                    third-party developers?
                           |
                    YES ───┤─── NO
                    │              │
                   REST       Internal microservices?
                              YES ───┤─── NO
                               │         │
                              gRPC    Complex/nested
                                      data needs?
                                     YES ───┤─── NO
                                      │         │
                                  GraphQL      REST
                                 (if team      (default
                                  has skills)  choice)
```

### Real Company API Choices

| Company | API Type | Reasoning |
|---------|----------|-----------|
| Stripe | REST | Public API, simplicity, broad developer adoption |
| GitHub | REST (v3) + GraphQL (v4) | REST for simple ops, GraphQL for complex queries |
| Netflix | gRPC (internal) + REST (external) | gRPC for inter-service speed, REST for partners |
| Shopify | REST + GraphQL | GraphQL Storefront API for flexible frontend needs |
| Slack | REST | Webhook/event-based, public developer platform |
| Google (internal) | gRPC everywhere | Performance at Google scale |
| Twitter/X | REST | Public API, historical decision |
| Facebook | GraphQL | Invented it, uses it everywhere |
| Uber | gRPC (internal) | Real-time dispatch requires extreme performance |
| Amazon (AWS) | REST | SDK wraps REST, consistent across 200+ services |

---

## Agent Discussion

*A realistic Q&A between Agent-A (curious junior engineer, 1 year experience) and Agent-B (experienced senior engineer, 15 years experience). They're reviewing the chapter and discussing edge cases, gotchas, and real-world nuances.*

---

**A:** I get the restaurant analogy for APIs. But when someone says "build an API," how do I decide between REST, GraphQL, and gRPC on day one?

**B:** Start with REST. It's the default for a reason. You need a compelling reason to deviate. The question to ask is: "Who calls this API?" If it's external developers or a browser, REST. If it's internal microservices where you own both client and server, consider gRPC. If you have clients (mobile app, web app, smart TV) that all need slightly different data shapes from the same backend, that's GraphQL's sweet spot.

---

**A:** Why does statelessness matter so much? I keep hearing "REST is stateless" but I use session cookies all the time.

**B:** Sessions are a form of server-side state. They work, but they break horizontal scaling. If you have 10 API servers behind a load balancer, and Request 1 creates a session on Server 3, Request 2 needs to hit Server 3 again to access that session. You solve this with "sticky sessions" (routing same user to same server) — but now if Server 3 goes down, that user's session is gone. With stateless auth (JWT), any server can validate the token because the validation logic doesn't require shared state. Server 3 goes down? User's next request goes to Server 7 and works perfectly.

---

**A:** What's the difference between 401 and 403? I always mix them up.

**B:** Classic gotcha. 401 means "I don't know who you are — please authenticate." 403 means "I know who you are, but you're not allowed to do this." So 401 is "show me your ID," and 403 is "I've seen your ID and you're not on the guest list." If you're hitting an API with no token, you get 401. If you're a free-tier user trying to access a paid feature, you're authenticated (I know who you are) but not authorized (you don't have permission) — that's 403. Getting these wrong confuses clients about what they should do next.

---

**A:** I've seen APIs return errors inside a 200 response. My tech lead says never do this, but I've seen big companies do it.

**B:** Your tech lead is right for REST APIs. The pattern you've seen is often called "RPC over HTTP" or "tunneled protocol" — where you use HTTP as a transport but define your own error protocol in the body. Google's older APIs did this. It's not inherently wrong, but it breaks HTTP conventions: caching layers treat 200 as success, monitoring tools don't catch errors, client libraries built for REST throw for 4xx/5xx but not 200s. GraphQL actually always returns 200 with an `errors` array — but that's by design in GraphQL's model, and GraphQL clients know to check for it. For REST, honor the status code contract.

---

**A:** The JWT section says JWTs can't be revoked. But what if a user is banned or gets their account hacked? I need to invalidate their token immediately.

**B:** This is the number one JWT complaint and it has several solutions. The simplest: short access token TTL (15 minutes) + refresh tokens stored in a database. Banned user? Revoke their refresh token in the DB. They can't get a new access token after their current one expires in 15 minutes. For immediate revocation, maintain a "blocklist" in Redis — on each request, check if the token ID (the `jti` claim) is in the blocklist. It's a fast Redis GET, adds minimal latency. Big companies like GitHub do this. The downside: you've lost the stateless benefit because now you have a DB/Redis lookup. For most apps, the 15-minute TTL approach is good enough. For financial services or security-critical apps, you want the Redis blocklist.

---

**A:** Why does cursor pagination exist? Can't I just use `OFFSET`?

**B:** OFFSET has two killers at scale. First, it's slow. In a database, `OFFSET 1000000` means "scan and discard the first million rows before returning results." At Facebook/Twitter scale, that's a query that takes minutes. Cursor pagination uses an indexed WHERE clause instead: `WHERE id > last_seen_id` — lightning fast regardless of page depth. Second, consistency. If you're on page 5 of a result set and someone inserts a new record that fits on page 1, your page 6 will repeat a result from page 5. Cursor pagination anchors to a specific record, so inserts don't mess up your position. Instagram uses cursor pagination for Feed, Explore, and everything — you've never noticed because it's seamless.

---

**A:** I built an API that returns the full user object on every request, even when the caller only needs the username. My manager says this is "over-fetching" and bad. How bad is it really?

**B:** It depends on scale. At 100 users, it's fine. At 100 million requests per day, it matters. A user object might be 2KB. A minimal {id, username} might be 50 bytes. That's 40x more bandwidth per response. Over 100 million requests, that's terabytes of wasted bandwidth per day — real money in cloud egress costs. Then there's mobile: a WhatsApp user in rural India on a 2G connection downloads every byte you send. 2KB vs 50 bytes is the difference between "works fine" and "app feels sluggish." Netflix spends enormous effort reducing response payload sizes for exactly this reason. Add field selection (`?fields=id,username`) to your REST API or migrate to GraphQL if this becomes a real problem.

---

**A:** Is rate limiting always about preventing abuse? We don't have that problem yet.

**B:** Rate limiting isn't just for abuse. It's for operational safety. A legitimate client can have a bug that creates an infinite loop of API calls. Without rate limiting, they crash your server. Rate limiting is also a business tool — you charge more for higher rate limits (Stripe's pricing tiers are partly based on API rate limits). And it protects your downstream dependencies: your database can handle 1,000 queries/second. If you allow 10,000 API requests/second through, you've handed your database a death sentence. Rate limiting creates a ceiling that protects your entire stack. Implement it early, even if abuse isn't a concern yet.

---

**A:** How does Stripe implement idempotency keys? I need to implement something similar.

**B:** Stripe stores idempotency keys in their database alongside the response. When you send a request with `Idempotency-Key: key_abc123`, Stripe hashes the key and checks their database. If found and the original request completed: return the cached response. If found and in progress: wait for it to complete and return the result. If not found: process normally, store the key+response. They expire keys after 24 hours. To implement this yourself: before processing, do a `SELECT` or Redis `GET` on the idempotency key. If exists, return stored response. If not, process and store. Use a database transaction or Redis to handle race conditions (two simultaneous requests with the same key). This pattern prevents double-charges, double-emails, double-inserts — critical for any payment flow.

---

**A:** GraphQL's N+1 problem sounds scary. Does it make GraphQL not worth it?

**B:** It's scary if you don't know about it. With DataLoader, it's completely solved. The key is that DataLoader is almost always available in GraphQL implementations — it's essentially a built-in pattern. The N+1 problem also exists in REST APIs, it's just less visible. If your REST endpoint returns a list of posts and your code loops through them calling `getUserById()` for each one, you have the same N+1 problem. DataLoader's batch + cache pattern can be used with REST resolvers too. At GitHub (which runs the world's largest GraphQL API), they handle this with a combination of DataLoader, database query optimization, and query complexity limits to prevent pathologically deep queries.

---

**A:** What's query complexity limiting in GraphQL? I haven't heard of it.

**B:** GraphQL lets clients build arbitrarily complex queries. Someone could write:

```graphql
query Evil {
  users {                     # All users
    posts {                   # All posts by each user
      comments {              # All comments on each post
        author {              # Author of each comment
          posts {             # All posts by that author
            ...               # Goes on forever
          }
        }
      }
    }
  }
}
```

This is called a "query depth attack." It could make your API trigger billions of database queries with a single HTTP request. Solutions: **depth limiting** (refuse queries deeper than N levels), **complexity scoring** (each field has a cost, total cost above threshold is rejected), and **query timeout** (kill any query running longer than X seconds). GitHub's GraphQL API has a point system — each node and connection costs points, your rate limit is in points per hour, not just calls.

---

**A:** I've heard "HATEOAS" thrown around. Should I implement it?

**B:** HATEOAS stands for Hypermedia As The Engine Of Application State. In theory, your API responses include links to related actions, so clients can discover the API dynamically rather than hard-coding URLs. Like:

```json
{
  "order_id": 123,
  "status": "pending",
  "_links": {
    "self": { "href": "/orders/123" },
    "cancel": { "href": "/orders/123/cancel", "method": "POST" },
    "payment": { "href": "/orders/123/payment" }
  }
}
```

In practice: almost no one fully implements it, and almost no one needs it for standard APIs. The dream was that you could build generic clients that navigate any REST API without documentation — never happened in the real world. For internal APIs or developer-facing APIs, documented URLs work better. I've never seen HATEOAS requirements in an actual job description or design doc in 15 years. Know what it is for interviews, don't agonize over implementing it.

---

**A:** When would I use Server-Sent Events vs WebSockets?

**B:** Ask yourself: does the client ever need to send data back to the server after the connection is established? If yes, WebSocket. If no, SSE might be better. SSE is just HTTP — works through proxies, has auto-reconnect built into the browser, and is dead simple to implement (the server just streams text). WebSockets require a protocol upgrade and can have issues with certain corporate proxies and firewalls. GitHub's Action logs page uses SSE — logs stream from server to browser, browser never needs to send anything back. Slack uses WebSockets — you type messages (client to server) and receive messages (server to client), both directions needed. Robinhood stock prices? SSE. WhatsApp? WebSockets.

---

**A:** What's the difference between PUT and PATCH? I see APIs that use PUT for partial updates and it seems to work fine.

**B:** Technically, PUT means "replace the entire resource." If you PUT a user object, you send ALL fields and the server replaces the resource with what you sent. If you omit a field, it should be set to null or removed. PATCH means "update only the fields I send." Sending `{ "email": "new@email.com" }` with PATCH updates only the email. With PUT, everything else would be cleared. In practice, many APIs use PUT for partial updates anyway, and clients just always send the full object. It works but muddies the semantics. PATCH is the right tool for "I only want to update one field." If your admin dashboard is updating a user's profile one field at a time, PATCH is cleaner and avoids accidentally wiping other fields if the client doesn't have the full object.

---

**A:** Why do some APIs use query parameters for filtering and others use request bodies?

**B:** Rule of thumb: GET requests should not have a body (though HTTP technically allows it, many tools and proxies don't handle it). So filtering, sorting, and pagination parameters go in the URL for GET requests. POST/PUT/PATCH send their data in the request body because they're changing state and the payload can be arbitrarily complex. You'll sometimes see POST used for complex search/filter operations — like Elasticsearch's `POST /index/_search` with a complex query body. This breaks REST conventions (POST is supposed to be "create"), but it's pragmatic when your filter has 50 conditions that don't fit cleanly in a URL. ElasticSearch, Algolia, and similar systems do this explicitly.

---

**A:** I've seen APIs that return different shapes from the same endpoint depending on query parameters. Is that okay?

**B:** It's common but should be documented carefully. The safest version is field selection: `GET /users/42?fields=name,email` returns a subset of the same shape. That's fine. More dangerous: `GET /users/42?format=summary` vs `GET /users/42?format=detailed` returning structurally different objects. Clients have to know which format they asked for and parse accordingly. This violates the uniform interface principle a bit. The extreme case is returning completely different types from the same URL — definitely avoid that. The GraphQL way is superior here: you always get exactly what you asked for, nothing more, nothing less. If you find yourself needing radically different shapes from the same REST endpoint, it might be a sign you should either split it into separate endpoints or consider GraphQL.

---

**A:** One more thing — what's the right way to handle file uploads in a REST API?

**B:** Three approaches depending on file size and use case. For small files (profile pictures, documents < 5MB), use `multipart/form-data` POST directly to your API. For large files (videos, backups), use a two-step process: call your API to get a pre-signed S3 URL, then upload directly from the client's browser to S3. This keeps large file bytes off your API servers and puts them straight into storage. Amazon S3, Google Cloud Storage, and Azure Blob Storage all support pre-signed URLs for this. The third approach for huge files: chunked uploading (TUS protocol) where the file is split into chunks and each is uploaded separately, with resume support if the upload fails. YouTube, Dropbox, and Google Drive use variations of this. The pre-signed URL approach is the one you'll most commonly implement in modern cloud-native apps.

---

## Top 10 Interview Questions

### Q1: "What is a REST API and what makes it RESTful?"

**Full Answer:**

REST stands for Representational State Transfer. It's an architectural style (not a protocol) for designing networked applications. An API is RESTful if it follows six constraints:

**1. Client-Server Separation:** The client (app) and server (backend) are independently deployable and communicate only through the API. This allows them to evolve independently.

**2. Statelessness:** Every request from the client must contain ALL information needed to understand and process it. The server stores no client state between requests. This enables horizontal scaling because any server instance can handle any request.

**3. Cacheability:** Responses must define themselves as cacheable or non-cacheable, allowing clients and intermediaries (CDNs, proxies) to cache responses and reduce server load.

**4. Uniform Interface:** All REST APIs follow the same conventions — resources identified by URIs, manipulation through HTTP methods (GET/POST/PUT/PATCH/DELETE), standardized response formats (JSON), and self-descriptive messages.

**5. Layered System:** Clients don't need to know whether they're talking directly to the server or through load balancers, CDNs, or API gateways. This supports scalability and security.

**6. Code on Demand (Optional):** Servers can optionally send executable code to clients (like JavaScript).

In practice, most "REST APIs" are really HTTP+JSON APIs. True REST compliance (especially HATEOAS) is rarely achieved, but the statelessness, uniform interface, and client-server constraints are almost universally followed and provide the most value.

---

### Q2: "Explain the difference between REST, GraphQL, and gRPC. When would you use each?"

**Full Answer:**

**REST** is an HTTP-based architectural style using JSON. Simple, widely understood, great HTTP caching support, enormous tooling ecosystem. Best for public APIs, simple CRUD operations, and external developer-facing APIs. Stripe, Twilio, and most SaaS companies use REST for their public APIs.

**GraphQL** is a query language where clients specify exactly what data they need. Solves REST's over-fetching (getting too much data) and under-fetching (needing multiple requests). Best for complex, interconnected data (social graphs, content platforms) and when multiple different clients (mobile, web, IoT) need different data shapes. Facebook invented it; GitHub's API v4, Shopify's Storefront API use it.

**gRPC** is a high-performance RPC framework using Protocol Buffers (binary serialization) over HTTP/2. 5-10x faster than REST for serialization, native streaming support, strong typing with code generation. Best for internal microservice communication where performance is critical and you control both client and server. Google, Netflix, and Uber use gRPC internally.

**Decision framework:**
- External/public API → REST
- Complex data needs + multiple client types → GraphQL
- Internal high-performance service calls → gRPC
- Default choice when uncertain → REST

---

### Q3: "How would you design rate limiting for a public API?"

**Full Answer:**

Rate limiting has multiple layers:

**Algorithms:** I'd use a **token bucket** per API key stored in Redis. Token bucket allows controlled bursting (legitimate traffic spikes) while maintaining average rate limits. Redis `INCR` and `EXPIRE` operations provide atomic, distributed counters.

**Granularity:** Rate limit at multiple levels:
- Per IP (protect against DDoS, unauthenticated requests)
- Per API key (protect against abuse by specific customers)
- Per endpoint (some endpoints are expensive; rate limit them more aggressively)
- Per user (for user-specific operations)

**Tiers:** Different customers get different limits (free, basic, premium plans).

**Headers:** Always return rate limit info so clients can self-throttle:
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 847
X-RateLimit-Reset: 1719835200
```

**When exceeded:** Return 429 Too Many Requests with a `Retry-After` header.

**Distributed implementation:** With multiple API servers, use Redis as the shared counter store. Lua scripts in Redis ensure atomic check-and-increment operations.

**Edge considerations:** Rate limit at the edge (CDN, API Gateway) before requests reach application servers. Rate limiting after the request hits your app server means the server still does work even for rejected requests.

---

### Q4: "Explain JWT authentication. What are its pros and cons?"

**Full Answer:**

A JWT (JSON Web Token) is a compact, self-contained token with three base64-encoded parts: Header (algorithm), Payload (claims/data), and Signature (cryptographic proof).

**How it works:**
1. User logs in → Server validates credentials → Server creates JWT signed with secret key → Returns JWT to client
2. Client stores JWT (httpOnly cookie or localStorage) and sends with every request
3. Server validates JWT by checking signature with secret key (no database lookup needed)
4. If valid, extract user claims from payload and process request

**Pros:**
- Stateless: No database lookup to validate. Any server can validate any token.
- Self-contained: Token carries user info (ID, roles) so often no extra DB query needed
- Cross-domain: Works across different domains and services
- Scalable: Scales horizontally trivially — all servers share the same signing key

**Cons:**
- Cannot be revoked (until expiry): If a token is stolen or a user is banned, the token remains valid until its `exp` claim. Solution: short TTL (15 min) + refresh token pattern, or Redis blocklist.
- Secret key is critical: If the signing key is compromised, all tokens can be forged. Rotate keys carefully.
- Token size: JWTs are larger than session IDs; sent with every request
- Payload is visible: Base64 is encoding, not encryption. Don't put sensitive data in the payload (use JWE for encrypted tokens).

**Best practices:**
- Access tokens: 15-minute TTL
- Refresh tokens: 30-day TTL, stored in httpOnly cookie and database
- Use asymmetric signing (RS256) for service-to-service tokens
- Validate `exp`, `iss`, `aud` claims

---

### Q5: "What is the N+1 query problem in GraphQL? How do you fix it?"

**Full Answer:**

The N+1 problem occurs when a GraphQL query requests a list of items, and for each item, the resolver makes an additional database query to fetch related data.

**Example:** Query 100 posts and their authors:
1. One query to get 100 posts
2. 100 separate queries to get each post's author
= 101 database queries for what looks like a simple request

**Why it happens:** GraphQL resolvers are called independently for each field. The `author` resolver on a Post doesn't know it's going to be called 100 times in one request.

**Solution: DataLoader (batch + cache pattern)**

DataLoader works in two phases:
1. **Collection phase:** Batches all requests within a single JavaScript "tick" (event loop iteration). All 100 `author` resolver calls queue up their user IDs.
2. **Batch phase:** DataLoader fires ONE database query for all collected IDs: `SELECT * FROM users WHERE id IN (1, 2, 3, ..., 100)`.
3. **Cache:** If the same user appears multiple times (post 1 and post 5 have the same author), DataLoader returns the cached result without a second DB call.

Result: 101 queries → 2 queries. Massive performance win.

DataLoader is available in JavaScript, Python, Go, and most GraphQL-supporting languages. It should be used in virtually every GraphQL resolver that fetches related data.

Additionally: implement **query depth limiting** to prevent pathologically deep queries and **query complexity scoring** to limit total server work per request.

---

### Q6: "How would you handle API versioning? What are the trade-offs?"

**Full Answer:**

**URL Versioning:** `/v1/users`, `/v2/users`
- Pros: Highly visible, easy to test, easy to route traffic, bookmark-friendly
- Cons: "Impure" URLs, multiplication of URL spaces
- Best for: Public APIs with breaking changes

**Header Versioning:** `API-Version: 2` or `Accept: application/vnd.api.v2+json`
- Pros: Clean URLs, can use date-based versioning
- Cons: Invisible without looking at headers, harder to test in browser, cache issues
- Best for: Internal APIs where developer tooling is controlled

**Date-based versioning (Stripe's approach):** Version is a date (`2023-10-16`). Your account is pinned to the API version at account creation. Changes after your pin date don't affect you.
- Elegant for SaaS but requires careful accounting of when each change took effect

**My recommendation for most teams:** URL versioning. Developer experience matters more than URL purity. Developers can see it immediately. Easy to test. Easy to route and monitor.

**What counts as a breaking change requiring a new version:**
- Removing a field
- Renaming a field
- Changing a field's data type
- Changing required fields
- Changing authentication method
- Changing error codes/formats

**What doesn't require versioning:**
- Adding new optional fields (clients ignore unknown fields)
- Adding new endpoints
- Better error messages for same error codes
- Performance improvements

**Versioning lifecycle:** Maintain two versions minimum simultaneously. Announce deprecations 12+ months in advance. Send `Deprecation` and `Sunset` headers on deprecated versions.

---

### Q7: "How does OAuth 2.0 work? When would you use it over API keys?"

**Full Answer:**

OAuth 2.0 is an authorization framework that allows a user to grant a third-party application access to their data on another service — without sharing their password.

**The key flow (Authorization Code):**
1. User clicks "Login with Google" in your app
2. App redirects user to Google's auth server with: client_id, redirect_uri, requested scopes
3. User authenticates with Google directly (your app never sees their Google password)
4. Google asks user: "App X wants access to your email and profile. Allow?"
5. User approves → Google redirects to your `redirect_uri` with a short-lived `authorization_code`
6. Your app's server exchanges the code for tokens (using client_secret, never exposed to browser)
7. Google returns an `access_token` (short-lived) and `refresh_token` (long-lived)
8. Your app uses access_token to call Google APIs. When expired, uses refresh_token to get new access_token.

**Use OAuth 2.0 when:**
- Building a "Login with X" feature for your users
- Your app needs to access data from another service on behalf of users
- You need granular permission scopes
- You need tokens to expire and be refreshable

**Use API Keys when:**
- Server-to-server calls (your server calling Stripe's API)
- Simple internal integrations
- The "user" is a machine, not a human

**Use JWT when:**
- Building your own authentication system
- Stateless session management across your own services
- Service-to-service authentication within your system

---

### Q8: "Design the API for a Twitter-like system."

**Full Answer:**

Core resources and endpoints:

**Users:**
```
POST   /v1/users                    # Register
GET    /v1/users/{id}               # Get profile
PATCH  /v1/users/{id}               # Update profile
POST   /v1/users/{id}/follow        # Follow a user
DELETE /v1/users/{id}/follow        # Unfollow
GET    /v1/users/{id}/followers     # Paginated follower list
GET    /v1/users/{id}/following     # Paginated following list
```

**Tweets:**
```
POST   /v1/tweets                    # Post a tweet
GET    /v1/tweets/{id}               # Get a tweet
DELETE /v1/tweets/{id}               # Delete a tweet
POST   /v1/tweets/{id}/likes         # Like a tweet
DELETE /v1/tweets/{id}/likes         # Unlike
POST   /v1/tweets/{id}/retweets      # Retweet
GET    /v1/tweets/{id}/replies       # Get replies (paginated)
POST   /v1/tweets/{id}/replies       # Reply to tweet
```

**Feed:**
```
GET    /v1/feed                      # Home timeline (tweets from following)
GET    /v1/users/{id}/tweets         # User's tweet history
```

**Search:**
```
GET    /v1/search?q=term&type=tweets|users|hashtags
GET    /v1/trends                    # Trending hashtags
```

**Design decisions:**
- Cursor-based pagination on all list endpoints (`cursor` + `limit` params)
- Authentication: OAuth 2.0 for public apps, API keys for developer access
- Rate limiting: 300 tweets/day per user, 500 reads/15min per API key
- Real-time: WebSockets for live feed updates, mentions, DMs
- Streaming API: Server-Sent Events for the "firehose" (enterprise, high-volume)
- Field selection: `?fields=id,text,author_id,created_at` for lightweight clients
- Versioning: URL versioning (`/v1/`, `/v2/`)
- Error format: Consistent `{ "errors": [{ "code": "...", "message": "..." }] }`

---

### Q9: "What are WebSockets and how do they differ from HTTP?"

**Full Answer:**

HTTP is a request-response protocol: Client requests → Server responds → Connection closes (or is pooled for reuse). The server can NEVER proactively push data to the client.

WebSocket is a persistent, full-duplex (bidirectional) communication channel. After an initial HTTP handshake that "upgrades" the connection, both client and server can send messages at any time without waiting for a request.

**Technical flow:**
```
HTTP Upgrade:
Client: GET / HTTP/1.1
        Upgrade: websocket
        Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==

Server: 101 Switching Protocols
        Upgrade: websocket
        Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

After upgrade: messages flow freely in both directions
```

**Key differences:**
| | HTTP | WebSocket |
|--|------|-----------|
| Communication | One-way (client initiates) | Bidirectional |
| Connection | Short-lived per request | Persistent |
| Latency | Per-request overhead | Low after setup |
| Overhead | Headers with every message | Minimal per message |
| Caching | Yes (GET responses) | No |
| Load balancing | Easy (stateless) | Harder (sticky sessions needed) |

**Real-world usage:**
- WhatsApp/Telegram: Persistent WebSocket per user → instant message delivery
- Slack: Team messaging, presence (online/offline/typing) indicators
- Binance/Robinhood: Real-time price feeds to browser
- Figma: Collaborative cursor positions and edits
- Online games: Player position, game state updates

**Operational consideration:** WebSockets require sticky sessions or a pub/sub backend (Redis Pub/Sub) because the user is connected to ONE specific server. If you have 5 servers and Alice connects to Server 2, but Bob's message is processed by Server 4, Server 4 needs to notify Alice's connection on Server 2. Redis Pub/Sub handles this.

---

### Q10: "How would you document your API? What is OpenAPI/Swagger?"

**Full Answer:**

**OpenAPI** (formerly Swagger) is an industry-standard specification for describing REST APIs in a machine-readable YAML or JSON format. It's the de-facto standard for API documentation.

**What an OpenAPI spec describes:**
- All available endpoints and HTTP methods
- Request parameters (path, query, headers, body)
- Request/response schemas with data types and validation rules
- Authentication methods
- Example values
- Error responses

**Tools in the OpenAPI ecosystem:**
- **Swagger UI:** Generates interactive web documentation from your spec. Developers can read docs AND make real API calls directly in the browser.
- **ReDoc:** Beautiful, read-only documentation site
- **OpenAPI Generator / Swagger Codegen:** Generate client SDKs (Python, Java, Go, TypeScript, etc.) from your spec
- **Prism:** Mock server from your spec (before building the real server)
- **Spectral:** Linter for your OpenAPI spec
- **Postman:** Import OpenAPI spec to generate a Postman collection

**Approaches to maintaining an OpenAPI spec:**

1. **Spec-First (API Design-First):** Write the OpenAPI spec before writing code. Generate server stubs and client SDKs from spec. Ensures the contract is agreed upon before implementation. Used by large teams with multiple consumers.

2. **Code-First:** Annotate your code, generate the spec automatically. Example: FastAPI (Python) generates OpenAPI from Python type hints. NestJS generates from decorators. Easier for smaller teams, less overhead.

**Best practices:**
- Document every endpoint, including internal ones
- Include real examples, not placeholder values like `"string"`
- Document every error code your API returns
- Keep spec in version control alongside code
- Run spec validation in CI to catch drift between spec and implementation
- Provide "Getting Started" narrative alongside reference docs

**Stripe's documentation is the gold standard** — interactive examples, copy-pasteable code in 8 languages, every error documented with causes and solutions, changelog. Aim for that level of quality for public APIs.

---

*End of Chapter 4*

---

**Key Takeaways:**

1. REST is the default. It's simple, widely understood, and works for 90% of use cases.
2. GraphQL shines when you have multiple clients with different data needs and complex, nested data.
3. gRPC is the champion for internal microservice communication where performance is critical.
4. WebSockets are essential for real-time, bidirectional applications like chat and collaborative tools.
5. Always version your APIs. Breaking existing clients is a cardinal sin.
6. Authentication: API keys for server-to-server, OAuth 2.0 for user-facing third-party access, JWT for your own auth system.
7. Rate limiting is not just about preventing abuse — it's about operational safety and business model enforcement.
8. Bad API design multiplies misery across every developer who ever uses your API. Design thoughtfully.
9. Document your API as if the user has no idea what your system does — because they don't.
10. Status codes are a contract. Honor them.

---

*Next Chapter: Chapter 5 — Databases: SQL vs NoSQL, When to Use What*
