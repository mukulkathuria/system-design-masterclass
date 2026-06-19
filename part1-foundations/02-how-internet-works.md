# How the Internet Works — A Deep Dive for System Designers

> **Who this is for:** Engineers who want to truly understand what happens beneath the surface when your browser loads a page, your app makes an API call, or your microservice talks to another microservice. We'll build intuition from first principles, then zoom into every protocol and mechanism that matters in real production systems.

---

## Table of Contents

1. [The Full Journey: What Happens When You Type "google.com"](#1-the-full-journey)
2. [DNS Explained Like You're 5](#2-dns-explained-like-youre-5)
3. [IP Addresses — IPv4, IPv6, Public, Private, Subnets](#3-ip-addresses)
4. [TCP vs UDP — The Fundamental Difference](#4-tcp-vs-udp)
5. [HTTP vs HTTPS — What's Actually Different](#5-http-vs-https)
6. [HTTP/1.1 vs HTTP/2 vs HTTP/3 — The Evolution](#6-http-versions)
7. [Packets, Routers, and Routing — How Data Physically Travels](#7-packets-routers-routing)
8. [Ports — The Building Numbers of the Internet](#8-ports)
9. [Firewalls and NAT — Protecting the Network](#9-firewalls-and-nat)
10. [WebSockets vs HTTP — When You Need Persistent Connections](#10-websockets-vs-http)
11. [Agent Discussion — Deep Q&A](#11-agent-discussion)
12. [Top 10 Interview Questions](#12-top-10-interview-questions)

---

## 1. The Full Journey

### What Happens When You Type "google.com" and Press Enter

This is the most important question in networking. Every system design interview eventually circles back to this. Let's go through it step by step — not at a surface level, but at the level a senior engineer at Google would explain it.

---

### Step 0: You Press Enter

Your browser has the string "google.com" in the address bar. Before anything goes over the wire, your browser does some local checks.

**Browser cache check:** Your browser keeps a DNS cache. It already looked up google.com 2 minutes ago? It might reuse that result. Chrome's DNS cache can be inspected at `chrome://net-internals/#dns`.

**Operating system cache check:** Your OS also caches DNS results. On Linux/Mac this is `/etc/hosts` first (a static file), then the OS resolver cache.

**The hosts file:** Before DNS was invented, computers kept a flat text file with hostname-to-IP mappings. `/etc/hosts` on Linux/Mac, `C:\Windows\System32\drivers\etc\hosts` on Windows. This file is checked FIRST, before any DNS query. That's why developers can add `127.0.0.1 myapp.local` to test locally.

```
# /etc/hosts
127.0.0.1    localhost
::1          localhost
192.168.1.10 myapp.local
```

---

### Step 1: DNS Resolution

If the cache misses, your OS asks a DNS resolver — usually your router's IP (like 192.168.1.1) or a configured DNS server like Google's 8.8.8.8 or Cloudflare's 1.1.1.1.

We'll cover DNS in exhaustive detail in section 2. For now, the result of this step is: **you get an IP address for google.com**, something like `142.250.80.46`.

---

### Step 2: TCP Connection (3-Way Handshake)

Your browser now knows the IP. But before it can send an HTTP request, it needs to establish a TCP connection. TCP is a "connection-oriented" protocol — you can't just start sending data; you have to shake hands first.

```
Your Computer          Google's Server
     |                       |
     |------- SYN ---------->|   "Hey, I want to connect"
     |                       |
     |<------ SYN-ACK -------|   "Ok, I'm ready"
     |                       |
     |------- ACK ---------->|   "Great, let's go"
     |                       |
     |  [Connection Open]    |
```

This takes one full round trip before any data moves. On a connection with 100ms latency, that's 100ms just for the handshake, before you even send your request.

---

### Step 3: TLS Handshake (for HTTPS)

Since google.com uses HTTPS, after the TCP handshake, there's ANOTHER handshake — the TLS handshake — to establish an encrypted channel. We cover this in section 5.

---

### Step 4: HTTP Request

Now your browser sends an HTTP GET request:

```
GET / HTTP/2
Host: www.google.com
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)
Accept: text/html,application/xhtml+xml
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Cookie: CONSENT=YES+; NID=511=...
```

---

### Step 5: The Request Travels Through the Internet

Your request doesn't teleport to Google. It breaks into small chunks called **packets** (we cover this in section 7), each of which travels through your home router, your ISP's network, possibly undersea fiber optic cables, multiple backbone routers, and eventually arrives at Google's data center.

Google has data centers all over the world and uses **Anycast routing** so that your request goes to the nearest Google server — you're not hitting a single server in Mountain View, California.

---

### Step 6: Google's Infrastructure Handles It

When your request hits Google's network edge, here's what actually happens:

```
Your Request
     |
     v
[Google's Load Balancer]  <-- Maglev (Google's custom load balancer)
     |
     v
[Google Front End (GFE)] <-- SSL termination, protocol handling
     |
     v
[Web Server Cluster]     <-- Handles request routing
     |
     v
[Search Backend]         <-- Hundreds of microservices
     |
     +--> [Indexing Service]
     +--> [Ranking Service]
     +--> [Ads Service]
     +--> [Personalization Service]
     |
     v
[Response assembled]
```

Google's homepage involves calls to hundreds of internal microservices. Each one has its own response time budget. Google's internal SLA for serving search results is under 500ms total — and they usually beat that.

---

### Step 7: HTTP Response

Google's servers send back an HTTP response:

```
HTTP/2 200 OK
Content-Type: text/html; charset=UTF-8
Content-Encoding: br
Cache-Control: private, max-age=0
Date: Thu, 19 Jun 2026 10:00:00 GMT
Server: gws
X-Frame-Options: SAMEORIGIN
Transfer-Encoding: chunked

<!doctype html>
<html>
...
</html>
```

---

### Step 8: Browser Renders the Page

The browser receives the HTML. But that HTML references dozens of other resources: CSS files, JavaScript files, images, fonts. For each of those, the browser makes additional requests (leveraging HTTP/2 multiplexing to do them in parallel over the same TCP connection).

The browser parses HTML → builds DOM → parses CSS → builds CSSOM → combines them into a Render Tree → calculates layout → paints to screen. This is the "critical rendering path" — a topic for the frontend performance world, but important to know it's happening.

---

### Full Timeline Visualization

```
Time (ms) →
0ms    ├── DNS Lookup (if cache miss: ~20-200ms)
       │
50ms   ├── TCP SYN sent
100ms  ├── TCP SYN-ACK received
100ms  ├── TCP ACK sent (connection established)
       │
110ms  ├── TLS ClientHello sent
160ms  ├── TLS ServerHello + Certificate received
170ms  ├── TLS Finished (keys exchanged)
       │
180ms  ├── HTTP GET / sent
230ms  ├── HTTP 200 OK received (first byte)
280ms  ├── Full HTML response received
       │
280ms  ├── Browser starts parsing HTML
290ms  ├── Discovers CSS/JS/Image URLs
290ms  ├── Fires parallel requests for sub-resources
       │
400ms  └── Page is rendered (first meaningful paint)
```

Real Google loads in about 200-400ms. Your app probably takes longer. Now you know why.

---

## 2. DNS Explained Like You're 5

### The Analogy: A Phone Book That Everyone Shares

Imagine you want to call your friend "Alex." You don't remember their phone number, but you remember their name. So you look them up in the phone book. The phone book maps **names** → **phone numbers**.

DNS (Domain Name System) does exactly this for the internet: it maps **human-readable names** (like google.com) → **machine-readable IP addresses** (like 142.250.80.46).

Why does this exist? Because humans are terrible at remembering numbers. `google.com` is easy. `142.250.80.46` is not. And IP addresses can change — Google might move servers — but as long as DNS is updated, you still type the same name.

---

### DNS Is a Distributed Hierarchy, Not a Single Phone Book

Here's where it gets interesting. There's no single DNS server that knows every domain in the world. There are billions of domain names. A single server can't hold all of them, can't handle all the queries, and would be a catastrophic single point of failure.

Instead, DNS is structured as a **hierarchy of servers**, like a chain of librarians. When one librarian doesn't know the answer, they refer you to another librarian who does.

```
                    ┌─────────────────┐
                    │   Root DNS      │  ← 13 root server clusters
                    │   Servers (.)   │    worldwide (A through M)
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
       ┌──────┴──────┐ ┌────┴────┐  ┌──────┴──────┐
       │  .com TLD   │ │ .org TLD│  │  .io TLD    │
       │  Servers    │ │ Servers │  │  Servers    │
       └──────┬──────┘ └─────────┘  └─────────────┘
              │
    ┌─────────┼─────────┐
    │         │         │
┌───┴───┐ ┌──┴──┐  ┌───┴───┐
│google │ │amazon│  │netflix│
│  DNS  │ │ DNS  │  │  DNS  │
└───────┘ └─────┘  └───────┘
```

**The three tiers:**

1. **Root DNS Servers** — Know where the TLD servers are
2. **TLD (Top-Level Domain) Servers** — Know where authoritative servers for each domain are. Examples: `.com`, `.org`, `.net`, `.io`, `.uk`
3. **Authoritative DNS Servers** — The actual answer. Owned by the domain owner (Google, Netflix, your company)

---

### DNS Resolution Step by Step

Let's trace what happens when you look up `mail.google.com` for the first time.

```
Your Computer                              DNS Hierarchy
     │
     │ 1. "What's the IP for mail.google.com?"
     ├─────────────────────────────────────────► Recursive Resolver
     │                                           (your ISP's or 8.8.8.8)
     │
     │              2. "I don't know, ask root"
     │         ◄────────────────────────────────
     │
     │         3. "Who handles .com?"
     │                    ────────────────────► Root Server
     │         ◄──────────────────────────────
     │                    "Try these .com TLD servers: 192.5.6.30"
     │
     │         4. "Who handles google.com?"
     │                    ────────────────────► .com TLD Server
     │         ◄──────────────────────────────
     │                    "Try Google's DNS: 216.239.32.10"
     │
     │         5. "What's the IP for mail.google.com?"
     │                    ────────────────────► Google's Authoritative DNS
     │         ◄──────────────────────────────
     │                    "It's 142.250.72.69"
     │
     │ 6. "Here's the IP: 142.250.72.69" (and I'll cache it for TTL seconds)
     ◄─────────────────────────────────────────
```

**Key insight:** The recursive resolver does all the heavy lifting on your behalf. It visits multiple DNS servers and assembles the answer. Your computer just waits.

---

### DNS Record Types

DNS isn't just about IP addresses. A domain can have many types of records:

| Record Type | What It Does | Example |
|-------------|--------------|---------|
| **A** | Maps domain → IPv4 address | `google.com → 142.250.80.46` |
| **AAAA** | Maps domain → IPv6 address | `google.com → 2607:f8b0:4004:c08::8a` |
| **CNAME** | Maps domain → another domain name | `www.google.com → google.com` |
| **MX** | Mail server for the domain | `google.com → aspmx.l.google.com` |
| **TXT** | Text data (used for verification, SPF) | `"v=spf1 include:_spf.google.com ~all"` |
| **NS** | Name servers for the domain | `google.com → ns1.google.com` |
| **SOA** | Start of Authority (metadata) | Serial number, refresh interval |
| **PTR** | Reverse DNS (IP → domain) | `142.250.80.46 → google.com` |
| **SRV** | Service records (port + protocol) | `_http._tcp.example.com → port 80` |

---

### TTL — Time to Live

Every DNS record has a TTL (Time to Live) — measured in seconds. It tells resolvers how long to cache the answer before asking again.

- **Short TTL (60 seconds):** Changes propagate fast. Use when you're doing a migration and might need to change IP quickly. Downside: more DNS queries, more load on your servers.
- **Long TTL (86400 seconds = 1 day):** Fewer queries, better performance. Downside: if you need to change the IP, it takes up to a day for everyone to see the change.

**Real-world example:** When Netflix moves traffic between regions during a failover, they pre-emptively lower their TTL to 60 seconds hours before the planned change. After the change, they raise it back to 3600.

---

### DNS Caching and Propagation

"DNS propagation" is the time it takes for changes to spread across the internet. People say "it takes 24-48 hours for DNS to propagate" — that's because of TTL. If you had a TTL of 86400, every recursive resolver that cached your old IP will hold onto it for up to 24 hours.

**The hierarchy of caches:**
```
Browser DNS Cache (Chrome: 1 min)
    ↓ (if miss)
OS DNS Cache (varies)
    ↓ (if miss)
Router DNS Cache
    ↓ (if miss)
ISP Recursive Resolver Cache (large cache)
    ↓ (if miss)
Root/TLD/Authoritative DNS
```

---

### DNS Security: DNSSEC

Regular DNS has a major problem: it's unauthenticated. A malicious actor on the network can intercept a DNS response and replace it with a fake IP (DNS spoofing / cache poisoning). You'd type "mybank.com" and get sent to a fake site.

**DNSSEC** (DNS Security Extensions) adds digital signatures to DNS records. Each response is signed, and resolvers can verify the signature using public keys. It creates a chain of trust from the root servers down to your domain.

Not all ISPs support DNSSEC validation. Cloudflare's 1.1.1.1 and Google's 8.8.8.8 both support it.

---

## 3. IP Addresses

### What Is an IP Address?

An IP address is like a postal address for a device on a network. Just like a house needs a street address to receive mail, a device needs an IP address to receive data.

**IPv4** looks like this: `192.168.1.1` — four numbers from 0-255, separated by dots. Each number is 8 bits. Total: 32 bits.

**IPv6** looks like this: `2001:0db8:85a3:0000:0000:8a2e:0370:7334` — eight groups of four hex digits, separated by colons. Total: 128 bits.

---

### IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---------|------|------|
| Address size | 32 bits | 128 bits |
| Total addresses | ~4.3 billion | 340 undecillion (3.4 × 10^38) |
| Notation | Decimal: `192.168.1.1` | Hex: `2001:db8::1` |
| Header size | 20 bytes | 40 bytes (fixed, simpler) |
| NAT required? | Yes (addresses ran out) | No (enough for every device) |
| Configured how | DHCP or manual | SLAAC or DHCPv6 |
| Security | IPSec optional | IPSec built-in |
| Broadcast | Has broadcast | No broadcast (uses multicast) |
| Adoption | ~99% of current traffic | Growing (~40% of Google traffic) |

**Why we ran out of IPv4:** The internet was designed in the early 1980s. Nobody imagined billions of smartphones, IoT devices, and servers. 4.3 billion addresses sounds like a lot — it's not enough when you have 8 billion people plus billions of devices.

**IPv6 shorthand:** `2001:0db8:0000:0000:0000:0000:0000:0001` can be shortened to `2001:db8::1` — leading zeros are dropped, and consecutive groups of zeros are replaced with `::` (but only once).

---

### Public vs Private IP Addresses

**Public IP:** An address that's reachable from anywhere on the internet. Your home has one public IP assigned by your ISP. Google's servers have public IPs.

**Private IP:** An address only valid inside a private network. Not routable on the internet. Three ranges are reserved for private use:

```
Class A: 10.0.0.0     – 10.255.255.255    (10.x.x.x)
Class B: 172.16.0.0   – 172.31.255.255    (172.16-31.x.x)
Class C: 192.168.0.0  – 192.168.255.255   (192.168.x.x)
```

**The analogy:** Public IPs are like street addresses — unique and visible to the outside world. Private IPs are like apartment numbers — only meaningful within the building. Multiple buildings (ISPs, companies) can all have apartment #101.

**Why this matters for system design:** When you deploy on AWS, your EC2 instances get private IPs (10.x.x.x). They talk to each other using those. Public traffic goes through a Load Balancer or NAT Gateway with a public IP. This is exactly how Netflix, Instagram, and every modern web company is structured.

---

### Subnets — Dividing a Network

A **subnet** (sub-network) is a logical division of a larger network. Think of a city (large network) divided into neighborhoods (subnets).

**CIDR Notation:** `192.168.1.0/24`
- `192.168.1.0` is the network address
- `/24` means the first 24 bits are the network part, the last 8 bits are for hosts
- That gives 2^8 = 256 addresses (254 usable — 1 for network, 1 for broadcast)

```
Network:   192.168.1.0/24
           |  Network   | Host |
Binary:    11000000.10101000.00000001.xxxxxxxx
                                      ↑
                                 8 bits for hosts = 256 addresses
```

**Common subnet sizes:**
| CIDR | Hosts | Use Case |
|------|-------|----------|
| /32 | 1 | Single host |
| /30 | 2 | Point-to-point links |
| /28 | 14 | Small team |
| /24 | 254 | Small office |
| /16 | 65,534 | Large enterprise |
| /8 | 16,777,214 | Huge networks |

**Real-world example (AWS VPC):** When you create a VPC on AWS, you pick a CIDR block like `10.0.0.0/16`. Then you create subnets within it: `10.0.1.0/24` for web servers, `10.0.2.0/24` for application servers, `10.0.3.0/24` for databases. Public subnets get routes to an Internet Gateway; private subnets don't.

```
AWS VPC: 10.0.0.0/16
│
├── Public Subnet: 10.0.1.0/24
│   ├── Load Balancer (public IP)
│   └── NAT Gateway
│
├── App Subnet: 10.0.2.0/24
│   ├── Web Server (10.0.2.10)
│   └── Web Server (10.0.2.11)
│
└── DB Subnet: 10.0.3.0/24
    ├── Primary DB (10.0.3.10)
    └── Replica DB  (10.0.3.11)
```

---

### Loopback Address

`127.0.0.1` is the **loopback address** — it always refers to the current machine. `localhost` in your `/etc/hosts` file points to `127.0.0.1`. When you run a server on your laptop and connect to it, you use `localhost`. The traffic never actually goes out to the network.

IPv6 equivalent: `::1`

---

## 4. TCP vs UDP

### The Core Difference: Reliability vs Speed

**TCP (Transmission Control Protocol)** is like sending a package via registered mail. You get confirmation it was delivered. If it gets lost, it's resent. Packages arrive in order. Slow but reliable.

**UDP (User Datagram Protocol)** is like dropping a postcard in a mailbox. You have no idea if it arrived. No order guaranteed. No resend if lost. Fast but fire-and-forget.

---

### TCP — Deep Dive

TCP guarantees:
1. **Delivery** — packets that are lost get retransmitted
2. **Order** — packets arrive in the order they were sent
3. **No duplicates** — duplicate packets are detected and dropped
4. **Flow control** — sender slows down if receiver is overwhelmed
5. **Congestion control** — sender slows down if the network is congested

**The 3-Way Handshake — In Detail**

```
Client                         Server
  │                              │
  │  SYN (seq=100)               │
  │ ────────────────────────────►│
  │                              │  Server: "Got it, my seq starts at 200"
  │  SYN-ACK (seq=200, ack=101) │
  │ ◄────────────────────────────│
  │                              │
  │  ACK (seq=101, ack=201)      │
  │ ────────────────────────────►│
  │                              │
  │  [Data can now flow]         │
```

**What those numbers mean:**
- `seq=100`: "My sequence number starts at 100" (randomly chosen for security)
- `SYN-ACK`: "I acknowledge your seq 100 (so ack=101, meaning I expect your next byte to be 101), and my seq starts at 200"
- `ACK`: "I acknowledge your seq 200 (so ack=201)"

**TCP Termination (4-way handshake):**

```
Client                         Server
  │  FIN (seq=300)               │
  │ ────────────────────────────►│   Client: "I'm done sending"
  │                              │
  │  ACK (ack=301)               │
  │ ◄────────────────────────────│   Server: "Got it"
  │                              │
  │  FIN (seq=500)               │
  │ ◄────────────────────────────│   Server: "I'm done too"
  │                              │
  │  ACK (ack=501)               │
  │ ────────────────────────────►│
  │                              │
  │  [Connection closed]         │
```

**TCP Flow Control — Sliding Window**

TCP doesn't wait for an ACK after every single packet — that would be incredibly slow. Instead, it uses a "window" — it sends multiple packets before waiting for acknowledgment. The window size adapts based on how fast the receiver processes data.

**TCP Congestion Control** — TCP detects network congestion by noticing packet loss (dropped packets mean the network is overwhelmed). It uses algorithms like CUBIC, BBR (used by Google) to reduce sending rate when congestion is detected, then slowly ramp back up.

---

### UDP — Deep Dive

UDP just sends packets. No connection setup, no acknowledgment, no ordering.

**UDP Header (only 8 bytes vs TCP's 20 bytes):**
```
┌─────────────┬─────────────┐
│ Source Port │  Dest Port  │
├─────────────┴─────────────┤
│   Length    │  Checksum   │
└───────────────────────────┘
         ↓
       Data
```

**Why is UDP faster?**
1. No handshake (saves one round trip)
2. No waiting for ACKs
3. No retransmission overhead
4. Smaller header
5. No flow/congestion control overhead

---

### When to Use TCP vs UDP

| Scenario | Protocol | Why |
|----------|----------|-----|
| Web browsing (HTTP/HTTPS) | TCP | You need all the data, in order |
| Email (SMTP, IMAP) | TCP | Every email must be delivered |
| File transfer (FTP, SFTP) | TCP | Files must be complete and correct |
| SSH | TCP | Commands must arrive in order |
| Database connections | TCP | Data integrity is critical |
| Live video streaming (YouTube, Netflix DASH) | TCP or QUIC | Adaptive bitrate works with ordering |
| Real-time gaming | UDP | Low latency > perfect delivery |
| Video calls (Zoom, WebRTC) | UDP | A dropped frame is better than waiting |
| DNS queries | UDP | Small request/response, fast |
| Live sports scores | UDP | Old data is useless anyway |
| IoT telemetry | UDP | High volume, some loss acceptable |

**Real-world example:** When you're on a Zoom call and you freeze briefly, then the image jumps — that's UDP doing its job. Zoom doesn't ask for those lost packets to be resent. By the time they'd arrive, they'd be too old to use. Compare to a file download: if a packet is lost, TCP retransmits it and you eventually get the complete file.

**WhatsApp** uses UDP for voice calls (through WebRTC) but TCP for text messages. Voice calls can drop a packet. Text messages must be delivered in order.

---

### The Head-of-Line Blocking Problem

TCP has a famous problem: **head-of-line blocking**. If one packet is lost, TCP stops delivering all subsequent packets to the application until that one missing packet is retransmitted and received. Even if the subsequent packets have already arrived.

This is fine for a single HTTP request. But it's painful when you're multiplexing many requests over one TCP connection (HTTP/2). One lost packet blocks ALL the streams. This is why HTTP/3 switched to QUIC (UDP-based).

---

## 5. HTTP vs HTTPS

### HTTP — HyperText Transfer Protocol

HTTP is the protocol your browser uses to request web pages and your APIs use to communicate. It's a simple request-response protocol: client sends a request, server sends a response.

**HTTP is plaintext.** Every byte you send and receive is readable by anyone in the middle — your router, your ISP, the coffee shop WiFi operator, anyone who can intercept the traffic.

```
What you see:                   What anyone on the network sees:
https://mybank.com/login        GET /login HTTP/1.1
                               Host: mybank.com
Your typed password: secret123  password=secret123
```

This is why HTTP-only sites are dangerous. Chrome now shows a "Not Secure" warning for HTTP sites.

---

### HTTPS — HTTP Secure

HTTPS = HTTP + TLS (Transport Layer Security). TLS is a cryptographic protocol that provides:

1. **Encryption** — data is scrambled, unreadable to eavesdroppers
2. **Authentication** — proves the server is who it claims to be (via certificates)
3. **Integrity** — detects if data was tampered with in transit

**The crucial distinction:** HTTPS doesn't change how HTTP works. It wraps HTTP inside TLS. The HTTP request/response format is identical — it just travels through an encrypted tunnel.

---

### The TLS Handshake (TLS 1.3)

TLS 1.3 (the current standard) simplified the handshake significantly compared to TLS 1.2.

```
Client                              Server
  │                                   │
  │  ClientHello                      │
  │  - TLS version: 1.3               │
  │  - Supported cipher suites        │
  │  - Key share (Diffie-Hellman pub) │
  │  - Server Name Indication (SNI)   │
  │ ─────────────────────────────────►│
  │                                   │
  │  ServerHello                      │
  │  - Chosen cipher suite            │
  │  - Key share (DH public key)      │
  │  - Certificate                    │
  │  - Finished (encrypted!)          │
  │ ◄─────────────────────────────────│
  │                                   │
  │  [Both sides compute shared key]  │
  │  [Using Diffie-Hellman math]      │
  │                                   │
  │  Finished (encrypted)             │
  │ ─────────────────────────────────►│
  │                                   │
  │  [Encrypted HTTP now flows]       │
```

**TLS 1.3 is 1-RTT** (one round trip). TLS 1.2 was 2-RTT. TLS 1.3 also has **0-RTT** mode for resuming sessions — if you visited the site before, you can send data immediately (with some security caveats around replay attacks).

---

### TLS Certificates — How Trust Works

When the server sends its certificate, how does your browser know it's legitimate and not a fake?

**The chain of trust:**

```
Root CA (e.g., DigiCert)
    ↓ signs
Intermediate CA
    ↓ signs
Your Website's Certificate (google.com)
```

Your browser and OS come pre-installed with a list of trusted **Root Certificate Authorities (CAs)** — companies like DigiCert, Comodo, Let's Encrypt, GlobalSign. These are the "trust anchors."

When you visit google.com, Google presents its certificate. The certificate says "I am google.com, signed by Google's intermediate CA." That intermediate CA was signed by a root CA your browser trusts. The browser verifies this chain.

**Certificate contains:**
- Domain name(s) it's valid for
- Public key
- Expiry date
- Issuer (CA)
- Digital signature from the CA

**What makes a certificate fake/dangerous:**
- Not signed by a trusted CA (browser shows scary warning)
- Expired
- Domain doesn't match (certificate is for `goog1e.com` not `google.com`)
- Certificate Revocation (the CA has declared it compromised)

**Let's Encrypt** changed everything in 2015 by offering free TLS certificates via an automated protocol called ACME. Before that, certificates cost hundreds of dollars per year. Now, `certbot` can get you a free certificate in minutes.

---

### Diffie-Hellman Key Exchange (How Encryption Keys Are Shared)

Here's the magic trick: How do you agree on an encryption key over a public network, without a spy intercepting it?

**The paint analogy:**
```
Alice           Public Channel         Bob
  │                                    │
  │  Both agree on a public color:     │
  │  Yellow                            │
  │                                    │
  │  Alice picks secret: Red           │  Bob picks secret: Blue
  │  Alice mixes: Yellow+Red=Orange    │  Bob mixes: Yellow+Blue=Green
  │                                    │
  │  Alice sends Orange ──────────────►│
  │◄────────────────────── Bob sends Green
  │                                    │
  │  Alice mixes: Green+Red = Brown    │  Bob mixes: Orange+Blue = Brown
  │                                    │
  │  Both have Brown! Same secret key! │
  │  A spy only saw Yellow,Orange,Green│
  │  They can't derive Red or Blue     │
```

Mathematically, Diffie-Hellman uses modular exponentiation instead of colors. The "mixing" operation is easy to do but almost impossible to reverse — the discrete logarithm problem.

**Forward Secrecy:** TLS 1.3 requires ephemeral Diffie-Hellman keys. That means even if the server's private key is compromised in the future, past sessions can't be decrypted. Each session uses a fresh key pair.

---

### Why HTTP is Still Dangerous Even With HTTPS Redirect

If your server listens on HTTP port 80 and redirects to HTTPS port 443, that first HTTP request is still unencrypted. An attacker can intercept that redirect.

**HSTS (HTTP Strict Transport Security)** solves this. The server sends a header:
```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

This tells the browser: "For the next year, always use HTTPS for this domain — don't even try HTTP." The browser enforces this even before making a request.

**HSTS Preloading:** Browsers ship with a list of domains that are HTTPS-only (baked into the browser source code). Even the very first visit is forced to HTTPS.

---

## 6. HTTP Versions

### HTTP/1.0 — One Request Per Connection

The original HTTP. Every request required its own TCP connection: connect, request, response, close. Extremely wasteful. Loading a page with 30 resources required 30 TCP handshakes.

---

### HTTP/1.1 — Persistent Connections and Pipelining

Released in 1997. Major improvements:

**Keep-Alive:** Connection stays open for multiple requests. The TCP handshake cost is amortized across many requests.

**Pipelining:** Send multiple requests without waiting for responses. But responses must come back IN ORDER. If request #3 is slow, requests #4 and #5 have to wait — **head-of-line blocking**.

**Chunked Transfer Encoding:** Server can send response in chunks without knowing total size upfront. Useful for streaming.

**Host header:** Required now, allowing multiple websites on the same IP (virtual hosting).

```
[HTTP/1.1 - One Connection, Sequential]

TCP Connection
│
├── GET /index.html ──► Response
│
├── GET /style.css  ──► Response
│
├── GET /script.js  ──► Response
│
└── GET /logo.png   ──► Response
```

**Browsers workaround:** Since HTTP/1.1 has head-of-line blocking, browsers open 6 TCP connections per domain simultaneously. You see this in browser DevTools — resources loading in parallel batches.

---

### HTTP/2 — Multiplexing and Binary Protocol

Developed from Google's SPDY protocol. Released 2015. Major changes:

**Binary framing:** HTTP/1.x is text-based. HTTP/2 is binary. More efficient to parse, less prone to errors.

**Multiplexing:** Multiple requests over ONE TCP connection, fully interleaved. No head-of-line blocking at the HTTP layer (though TCP still has it).

```
[HTTP/2 - One Connection, Multiplexed Streams]

TCP Connection
│
├── Stream 1: GET /index.html ────────► Response
├── Stream 2: GET /style.css  ────────► Response
├── Stream 3: GET /script.js  ──────────────────────► Response (slow)
├── Stream 4: GET /logo.png   ────────────────────► Response
│
All happen simultaneously!
Stream 3 being slow doesn't block Stream 4.
```

**Header Compression (HPACK):** HTTP/1.1 headers are sent as plain text with EVERY request. Many headers repeat (User-Agent, Accept, Cookie). HTTP/2 compresses headers using a shared table.

Real savings: a typical page load sends headers ~50KB in HTTP/1.1. HTTP/2 compresses that to ~1KB.

**Server Push:** The server can proactively send resources before the client asks. When it sends `index.html`, it can also push `style.css` and `script.js` because it knows you'll need them.

**Stream Prioritization:** Client can tell the server which streams are more important.

| Feature | HTTP/1.1 | HTTP/2 |
|---------|----------|--------|
| Protocol format | Text | Binary |
| Connections per domain | 6 | 1 |
| Multiplexing | No | Yes |
| Header compression | No | Yes (HPACK) |
| Server push | No | Yes |
| Required HTTPS? | No | De facto yes |

**Limitation:** Still runs over TCP. TCP head-of-line blocking still affects all HTTP/2 streams when a packet is lost.

---

### HTTP/3 — QUIC-Based, Fixes TCP's Problems

HTTP/3 replaces TCP with **QUIC** (Quick UDP Internet Connections), developed by Google, standardized in 2021.

**Why QUIC?**

Problem: HTTP/2 runs over one TCP connection. If one TCP packet is lost, ALL streams stall while TCP retransmits it. QUIC runs over UDP and implements its own reliability — per-stream, not per-connection. A lost packet only stalls the stream it belongs to.

```
HTTP/2 over TCP:
Stream 1: ██████ (waiting for retransmit)
Stream 2: ██████ (BLOCKED - TCP head-of-line)
Stream 3: ██████ (BLOCKED - TCP head-of-line)

HTTP/3 over QUIC:
Stream 1: ██████ (waiting for retransmit)
Stream 2: ▓▓▓▓▓▓▓▓▓▓▓ (continues fine!)
Stream 3: ▓▓▓▓▓▓▓▓▓▓▓ (continues fine!)
```

**Connection ID:** TCP identifies connections by IP+port. If your IP changes (you switch from WiFi to 4G), the TCP connection dies. QUIC uses connection IDs — the connection survives IP changes. Your video call doesn't drop when you walk out of WiFi range.

**0-RTT Connection:** QUIC can combine the TLS handshake with the connection setup. Resuming a connection can be truly 0-RTT — data flows before any round trip completes.

| Feature | HTTP/2 (TCP) | HTTP/3 (QUIC) |
|---------|-------------|----------------|
| Transport | TCP | UDP (QUIC) |
| HoL blocking | TCP level | No |
| Connection migration | No | Yes |
| Handshake RTTs | 2 (TCP+TLS) | 1 or 0 |
| Deployment | Easy (TCP is universal) | Harder (UDP often blocked) |
| Encryption | Optional | Always (TLS 1.3 built-in) |

**Who uses HTTP/3 today:** Google (since 2020), Facebook, Cloudflare, Netflix. ~30% of the web supports HTTP/3 as of 2025. Your browser negotiates the best available version.

---

## 7. Packets, Routers, and Routing

### What Is a Packet?

When you send data over the internet — a photo, an email, a video stream — it's not sent as one giant blob. It's broken into small chunks called **packets**, typically 1,500 bytes each (the Ethernet Maximum Transmission Unit, or MTU).

**Analogy:** Imagine shipping a large book overseas. Instead of one enormous box, you split it into 100 smaller packages. Each package travels independently and may take different routes. At the destination, you reassemble them.

**Why packets?**
- If one packet fails, only that small piece is resent
- Multiple users can share a network simultaneously (statistical multiplexing)
- Routing can be flexible — packets can take different paths around failures

---

### Packet Structure

```
┌──────────────────────────────────────────────────────┐
│                    Ethernet Frame                    │
│  ┌────────────────────────────────────────────────┐  │
│  │                  IP Packet                     │  │
│  │  ┌──────────────────────────────────────────┐  │  │
│  │  │              TCP Segment                 │  │  │
│  │  │  ┌────────────────────────────────────┐  │  │  │
│  │  │  │          HTTP Request              │  │  │  │
│  │  │  │  GET /api/user HTTP/1.1            │  │  │  │
│  │  │  └────────────────────────────────────┘  │  │  │
│  │  │  TCP Header: src_port=54321, dst=80       │  │  │
│  │  └──────────────────────────────────────────┘  │  │
│  │  IP Header: src=203.0.113.1, dst=142.250.80.46 │  │
│  └────────────────────────────────────────────────┘  │
│  Ethernet Header: src MAC, dst MAC                   │
└──────────────────────────────────────────────────────┘
```

This is the **layered model** (OSI or TCP/IP model). Each layer wraps the layer above it. Each router at each hop looks at just the IP header to decide where to forward the packet.

---

### Routers — The Post Offices of the Internet

A router is a device that examines each packet's destination IP address and decides where to forward it next.

**Your home router** is the simplest case: it looks at whether the destination is local (192.168.x.x) or external. If external, it sends it to your ISP.

**The routing table:** Every router has a routing table — a list of destination IP ranges and which interface/next-hop to send them to.

```
Routing Table Example:
Destination     Next Hop        Interface
10.0.0.0/8     192.168.1.1     eth0
192.168.1.0/24  (local)        eth1
0.0.0.0/0      203.0.113.1    eth2  ← default route (internet)
```

**Longest Prefix Match:** When multiple routing table entries match a destination, the router picks the most specific one (longest prefix). `10.0.1.0/24` beats `10.0.0.0/8` for destination `10.0.1.5`.

---

### BGP — How the Internet Routes Between ISPs

The internet is a collection of autonomous systems (AS) — large networks run by ISPs, cloud providers, universities. **BGP (Border Gateway Protocol)** is the protocol they use to share routing information with each other.

BGP is called the "glue of the internet." When AWS announces `3.0.0.0/8` via BGP, every major ISP learns that traffic for those IPs should go to AWS.

**BGP hijacking** is a real attack: a malicious AS announces that it owns an IP range it doesn't. Traffic gets routed to the attacker. This has happened accidentally (Pakistan Telecom taking down YouTube in 2008) and maliciously.

---

### Traceroute — Seeing the Path

`traceroute google.com` shows you every hop a packet takes:

```
traceroute to google.com (142.250.80.46)
 1  192.168.1.1      1ms   ← Your home router
 2  10.0.0.1         8ms   ← ISP first hop
 3  72.14.201.45    15ms   ← ISP backbone
 4  209.85.254.94   18ms   ← Google's peering point
 5  142.251.51.111  20ms   ← Google's network
 6  142.250.80.46   22ms   ← Google's server
```

Each line is a router. The ms is the round-trip time. You can literally see your traffic going through ISP infrastructure and into Google's network.

---

### Anycast Routing — Google and Cloudflare's Secret

**Anycast** means multiple servers worldwide share the SAME IP address. Routers automatically send your traffic to the nearest one.

When you query `8.8.8.8` (Google's DNS), there's no single server at that IP. There are hundreds of servers in dozens of cities, all advertising `8.8.8.8` via BGP. BGP routing naturally selects the nearest Google server.

```
           You (Tokyo)
                │
                ▼
       [Tokyo Google DNS]   ← Gets your query (nearest)
          8.8.8.8

           You (London)
                │
                ▼
       [London Google DNS]  ← Gets your query (nearest)
          8.8.8.8
```

Cloudflare uses Anycast for their entire CDN. Netflix's Open Connect CDN also uses this to place content near users globally.

---

## 8. Ports

### What Is a Port?

An IP address identifies a machine. A port identifies a specific service running on that machine.

**Analogy:** An IP address is like a building address. A port is like an apartment number. You deliver the letter to the building (IP), then to apartment 443 (HTTPS).

Port range: 0 to 65,535 (16 bits)

---

### Three Ranges of Ports

**Well-Known Ports (0-1023):** Reserved for standard services, require root/admin to bind.

| Port | Protocol | Service |
|------|----------|---------|
| 20, 21 | TCP | FTP (data, control) |
| 22 | TCP | SSH (Secure Shell) |
| 25 | TCP | SMTP (email sending) |
| 53 | TCP/UDP | DNS |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 (email retrieval) |
| 143 | TCP | IMAP (email retrieval) |
| 443 | TCP | HTTPS |
| 465 | TCP | SMTPS (email over TLS) |
| 587 | TCP | SMTP Submission (modern email) |
| 993 | TCP | IMAPS (IMAP over TLS) |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 27017 | TCP | MongoDB |

**Registered Ports (1024-49151):** For applications, not reserved but conventionally used.

**Ephemeral/Dynamic Ports (49152-65535):** Your OS uses these for outbound connections. When your browser connects to port 443 on Google, your OS picks a random ephemeral port (say 54321) as the source port.

---

### Why Port Numbers Matter for System Design

**Security:** Your firewall should only allow traffic on ports you need. If you're running a web server, allow 80 and 443. Block 22 from the internet (or restrict to your IP). Block 3306 (MySQL) from everything except your app servers.

**Port forwarding:** On your home router, you can forward external port 80 to your internal server at 192.168.1.50:8080.

**Service discovery:** In microservices, services need to find each other. They register their IP:port with a service registry (Consul, Kubernetes DNS). Other services look up the registry to find where to connect.

**Docker:** When you run `docker run -p 8080:80 nginx`, you're mapping host port 8080 to container port 80. External traffic hits port 8080, Docker forwards it to the container's port 80.

**Real-world example:** When Netflix's microservices call each other, they use internal DNS and port numbers. The `metadata-service` might run on port 7001 on each instance. The `playback-service` looks up `metadata-service` in Eureka (Netflix's service registry), gets back `10.0.2.15:7001`, and connects.

---

## 9. Firewalls and NAT

### Firewalls — The Security Guards

A firewall is a system that controls incoming and outgoing network traffic based on rules. Think of a bouncer at a nightclub: everyone wants to get in, but only people on the list (matching rules) get through.

**Types of firewalls:**

**Packet Filter Firewall:** Looks at individual packets and applies rules based on:
- Source IP / destination IP
- Source port / destination port
- Protocol (TCP/UDP/ICMP)

```
Rule: ALLOW TCP from ANY to 0.0.0.0:443
Rule: ALLOW TCP from ANY to 0.0.0.0:80
Rule: ALLOW TCP from 10.0.0.0/8 to 0.0.0.0:22
Rule: DENY ALL
```

This is stateless — it doesn't know if a packet is part of an established connection.

**Stateful Firewall:** Tracks connection state. If an outgoing connection is established from inside, response packets are automatically allowed back in without explicit rules. Much smarter and more secure.

**Application Layer Firewall (WAF — Web Application Firewall):** Understands HTTP. Can block SQL injection, XSS, malformed requests. AWS WAF, Cloudflare WAF are popular examples. Instagram, Twitter, and every large web company runs a WAF in front of their APIs.

---

### AWS Security Groups — Practical Firewalls

AWS Security Groups are stateful firewalls that control traffic to EC2 instances. You define inbound rules and outbound rules.

```
Web Server Security Group:
Inbound:  Allow TCP port 80  from 0.0.0.0/0    (HTTP from internet)
Inbound:  Allow TCP port 443 from 0.0.0.0/0    (HTTPS from internet)
Inbound:  Allow TCP port 22  from 10.0.0.0/8   (SSH from internal)
Outbound: Allow ALL to 0.0.0.0/0               (any outgoing)

Database Security Group:
Inbound:  Allow TCP port 5432 from WebServerSG  (Postgres from web tier)
Inbound:  Allow TCP port 5432 from 10.0.0.0/8   (internal)
Outbound: Allow ALL
```

The database security group only allows connections from the web server security group. Nobody on the internet can reach your database directly.

---

### NAT — Network Address Translation

**The problem:** Your home has one public IP address but many devices (phone, laptop, smart TV, tablet). How can they all access the internet?

**NAT** (Network Address Translation) is the solution. Your router maintains a translation table mapping internal IP:port pairs to its public IP:port.

```
Inside your home:
192.168.1.2:54321  →  requests google.com:443
192.168.1.3:54400  →  requests netflix.com:443
192.168.1.4:54500  →  requests youtube.com:443

Router NAT table:
Internal              External             Destination
192.168.1.2:54321 ↔ 203.0.113.50:10001 ↔ google.com:443
192.168.1.3:54400 ↔ 203.0.113.50:10002 ↔ netflix.com:443
192.168.1.4:54500 ↔ 203.0.113.50:10003 ↔ youtube.com:443

When Google responds to 203.0.113.50:10001,
router knows to forward it to 192.168.1.2:54321
```

**Implications of NAT:**
- Devices behind NAT can initiate connections to the outside
- Outside world can't initiate connections to devices behind NAT (there's no "apartment number" in the public IP)
- This is actually great for security (your laptop isn't directly exposed to the internet)
- This is annoying for peer-to-peer applications (Skype, BitTorrent, WebRTC) — they need tricks like STUN/TURN to work through NAT

**NAT Gateway in AWS:** When private subnet instances need to reach the internet (for software updates, external APIs), they use a NAT Gateway. The NAT Gateway has a public IP and translates private→public addresses.

```
Private EC2 (10.0.2.10) → NAT Gateway (public IP: 52.1.2.3) → Internet
Internet response → NAT Gateway → 10.0.2.10
```

---

## 10. WebSockets vs HTTP

### The Fundamental Difference

**HTTP** is a request-response protocol. The client always initiates. Server can only respond when asked. If you want new data from the server, you have to ask again.

**WebSocket** is a bidirectional, persistent connection. Once established, either side can send data anytime. The server can push data to the client without the client asking.

---

### Why HTTP Falls Short for Real-Time

Imagine building a chat app (WhatsApp, Slack). Your friend sends you a message. How do you receive it?

**Option 1: Polling**
Your browser asks the server every second: "Any new messages?" The server says "No" 59 times per minute and "Yes, here's a message" once. Hugely wasteful — you're making thousands of requests just to receive one message.

```
Client                Server
  │── GET /messages? ──►│ "No new messages"
  │── GET /messages? ──►│ "No new messages"
  │── GET /messages? ──►│ "No new messages"
  │── GET /messages? ──►│ "You have 1 new message"
  │── GET /messages? ──►│ "No new messages"
```

**Option 2: Long Polling**
Client asks, server holds the connection open until there's a message (or timeout). Better, but each "push" still requires a new HTTP request.

```
Client                Server
  │── GET /messages? ──►│ (holds connection open...)
  │                     │ (message arrives at server)
  │◄── Here's message ──│
  │── GET /messages? ──►│ (holds connection open again...)
```

**Option 3: Server-Sent Events (SSE)**
Server keeps one connection open and streams events to the client. Client can't send data back on the same connection. Good for one-way pushes (notifications, live feeds).

**Option 4: WebSocket**
Full-duplex persistent connection. Best for true bidirectional real-time communication.

---

### How WebSockets Work

WebSocket starts as an HTTP connection and then upgrades:

```
Client                              Server
  │                                   │
  │  HTTP Upgrade Request:            │
  │  GET /chat HTTP/1.1               │
  │  Upgrade: websocket               │
  │  Connection: Upgrade              │
  │  Sec-WebSocket-Key: abc123==      │
  │ ─────────────────────────────────►│
  │                                   │
  │  HTTP 101 Switching Protocols     │
  │  Upgrade: websocket               │
  │  Connection: Upgrade              │
  │  Sec-WebSocket-Accept: xyz789==   │
  │ ◄─────────────────────────────────│
  │                                   │
  │  [Now it's a WebSocket!]          │
  │                                   │
  │ ◄──── "Hello!" ───────────────────│ Server pushes message
  │ ─────────────────────────────────►│ Client sends message
  │ ◄──── "World!" ───────────────────│ Server pushes again
  │                                   │
  │  [Connection stays open]          │
```

The `Sec-WebSocket-Key` / `Sec-WebSocket-Accept` is a challenge-response to prevent cache poisoning attacks — a browser page shouldn't be able to trick a proxy into thinking it's a WebSocket connection.

---

### WebSocket vs HTTP: When to Use Which

| Use Case | HTTP | WebSocket |
|----------|------|-----------|
| REST API calls | ✓ Best | ✗ Overkill |
| File upload/download | ✓ | ✗ |
| Live chat (Slack, WhatsApp) | ✗ Too slow | ✓ |
| Live stock prices | ✗ | ✓ |
| Online multiplayer games | ✗ | ✓ |
| Collaborative editing (Google Docs) | ✗ | ✓ |
| Push notifications | ✗ | ✓ (or SSE) |
| Dashboards with live data | ✗ | ✓ |
| Single fetch with no updates | ✓ | ✗ |

**Real-world examples:**
- **Slack** uses WebSockets to push messages instantly to all connected clients
- **Google Docs** uses WebSockets for real-time collaborative editing — your cursor position and keystrokes are sent in real-time
- **Robinhood** uses WebSockets for live stock price updates
- **Uber** uses WebSockets to push driver location updates to riders every few seconds
- **Twitter** (now X) uses SSE for their live tweet streaming on timelines

---

### WebSocket at Scale — The Challenges

A standard HTTP server can handle tens of thousands of requests per second. But a WebSocket server holds a persistent connection to each client. If you have 1 million active Slack users, you need 1 million open file descriptors and TCP connections.

**Solutions:**
1. Use event-driven, non-blocking servers (Node.js, Go, Nginx) that handle many concurrent connections with fewer threads
2. Horizontal scaling with sticky sessions (a user's WebSocket connection always goes to the same server)
3. Pub/Sub systems (Redis Pub/Sub, Kafka) to route messages between WebSocket servers

```
[Slack Architecture Simplified]

User A (connected to WS Server 1)    User B (connected to WS Server 2)
        │                                      │
        ▼                                      ▼
  ┌──────────────┐                    ┌──────────────┐
  │ WS Server 1  │                    │ WS Server 2  │
  └──────┬───────┘                    └──────┬───────┘
         │                                   │
         └──────────┬────────────────────────┘
                    │
              ┌─────▼──────┐
              │ Redis       │  ← Pub/Sub broker
              │ Pub/Sub     │  When User A sends a message,
              └────────────┘    Server 1 publishes to channel
                                Server 2 receives it and pushes to User B
```

---

## 11. Agent Discussion

**Agent-A (Junior):** Alright, I think I understand the basics now. But I have a question — when you type "google.com" without "www", how does the browser know to go to `www.google.com`? Is that DNS?

**Agent-B (Senior):** Great question. When you type just `google.com`, the browser first checks if that bare domain (called the "apex" or "naked" domain) resolves directly. Google has an A record for `google.com` that points to Google's servers. Many companies also have a CNAME or redirect from `google.com` to `www.google.com`. But it's not magic — the DNS has explicit records for both. What Google actually does is return an HTTP 301 redirect from `google.com` to `www.google.com`, and browsers cache that redirect. Try clearing your browser cache and hitting `google.com` — you'll see a redirect.

**Agent-A:** Got it. So the browser gets an HTTP 301 and follows it. But wait — that's a second DNS lookup and a second TCP+TLS handshake, right? That sounds slow.

**Agent-B:** Exactly right, and that's why Google caches that redirect aggressively — the 301 response includes a long `Cache-Control` header. After the first visit, your browser remembers "google.com → redirect to www.google.com" and skips the extra round trip. But you've identified a real performance issue. Many sites use HSTS to handle this better. If `google.com` is in the HSTS preload list, the browser automatically uses HTTPS for `google.com` and many browsers have logic to handle the www redirect internally without hitting the network again.

**Agent-A:** Speaking of HTTPS — I keep hearing about "certificate pinning." What is that?

**Agent-B:** Certificate pinning is where an app says "I only trust this specific certificate — not just any certificate signed by a trusted CA." A mobile app might pin to Google's specific certificate or public key. This protects against CA compromises — if a rogue CA issues a fake certificate for google.com, a normal browser would trust it (the chain of trust is intact), but a pinned app would reject it. The downside is that when you rotate your certificate (which you should every 90 days with Let's Encrypt), you have to update the app. Google Chrome itself removed certificate pinning for most sites — too operationally painful.

**Agent-A:** Makes sense. I'm also confused about something — if TCP guarantees delivery, why do we sometimes get "connection timeout" or data never arrives?

**Agent-B:** TCP guarantees delivery assuming the connection stays alive. But if the network goes down completely, or the server crashes, TCP can't retransmit packets because there's nothing to retransmit to. What TCP does is keep retrying with exponential backoff — but there's a limit. After enough retries with no response, TCP gives up and reports an error. Also, TCP has no application-level timeout — you could wait forever for a response if the server received your request but is very slow. That's why application code sets timeouts: "if no response in 5 seconds, fail the request."

**Agent-A:** Ah interesting! And what about UDP and "unreliable delivery" — if DNS uses UDP, doesn't that mean DNS queries could just be lost?

**Agent-B:** Yes, DNS queries can be lost, and the DNS resolver client handles retries at the application layer. If it doesn't get a response in a few hundred milliseconds, it retries the query, possibly to a different DNS server. DNS is also typically a tiny packet (fits in a single UDP datagram, usually under 512 bytes) so loss is rare on a good network. But for large DNS responses (DNSSEC adds signatures, making responses bigger), DNS falls back to TCP. There's a mechanism called EDNS0 that extends the UDP payload limit to 4096 bytes, but even that can fail with DNSSEC, hence the TCP fallback.

**Agent-A:** I didn't know DNS used TCP at all! Okay, let me ask about something I see in our codebase — we have health checks hitting our HTTP endpoints every 5 seconds. How does this work at the TCP level?

**Agent-B:** Good question. Every health check that goes through HTTP creates (or reuses, with keep-alive) a TCP connection. But here's a subtlety: if your load balancer's health check hits a server that's overloaded, the server might accept the TCP connection (kernel handles that) but be too busy to send an HTTP response. The TCP connection succeeds but the HTTP response times out. So a health check that just checks TCP connectivity (layer 4) can pass even when the application is broken. Always use HTTP health checks that test actual application logic — like querying a database or cache — to verify the app is truly healthy.

**Agent-A:** That makes sense. I've been reading about CDNs (Content Delivery Networks) like Cloudflare and Akamai. How do they intercept traffic? Are they doing DNS tricks?

**Agent-B:** Clever question! CDNs typically work by having you change your DNS records. Instead of `www.example.com → 1.2.3.4` (your origin server), you set `www.example.com → example.cdn.cloudflare.net`. That Cloudflare domain resolves to an Anycast IP that routes to the nearest Cloudflare edge. Cloudflare's edge caches your content, handles TLS termination (so the full TLS handshake happens nearby, not across the ocean), and proxies only cache-miss traffic to your origin. The user thinks they're talking to your servers but they're talking to Cloudflare's edge 20ms away. For static assets on Instagram — images, videos — this is exactly how it works: Akamai or Cloudflare serves from edge, your backend is rarely hit.

**Agent-A:** What happens if Cloudflare has an outage? Didn't that happen once?

**Agent-B:** Yes, in June 2019, a Cloudflare BGP routing leak caused roughly 15% of the internet to be unreachable for about 27 minutes. A routing table change accidentally caused traffic destined for Cloudflare's network to be rerouted through a small Pennsylvania ISP that couldn't handle the load. This cascaded into dropping packets for millions of sites. This illustrates why BGP is fragile — it's built on trust, not verification. RPKI (Resource Public Key Infrastructure) is a newer system that cryptographically validates BGP announcements, preventing route leaks. Adoption is growing but slow because it requires every ISP to upgrade.

**Agent-A:** Wow. Okay, different topic — I've been told to "avoid long-polling and use WebSockets." But I've heard that at very high scale, even WebSockets become problematic. Why?

**Agent-B:** The challenge is stateful connections. With HTTP, your load balancer can send any request to any server — they're stateless. With WebSockets, the connection is persistent and tied to a specific server. So you need "sticky sessions" — the load balancer pins user X to server Y for the duration of the connection. If server Y fails, all its connections die and clients must reconnect to another server. Managing millions of persistent connections across a fleet of servers is operationally complex. Facebook/Meta uses a system where WebSocket connections are handled by "gateway" servers that are just connection managers — they don't do business logic. All actual message processing goes through stateless backend services. The gateways use pub/sub to route messages. This separates connection management from business logic.

**Agent-A:** I see — the connection management is a separate concern from business logic. Smart. What about WebSockets and HTTP/2? Can you have WebSockets over HTTP/2?

**Agent-B:** Originally no — WebSockets were designed for HTTP/1.1. HTTP/2 multiplexes frames, which is incompatible with WebSocket's framing. There's now RFC 8441, "Bootstrapping WebSockets with HTTP/2," which extends the HTTP/2 CONNECT method to establish WebSocket streams over HTTP/2 streams. But browser support is still limited. In practice, most WebSocket connections still use HTTP/1.1 underneath. However, HTTP/3 (QUIC) is designed with WebTransport — a new protocol that provides WebSocket-like bidirectional streaming with the benefits of QUIC (no HoL blocking, connection migration). WebTransport is the future for real-time applications.

**Agent-A:** One thing I still don't quite get — what's the difference between HTTP/2 "server push" and WebSockets?

**Agent-B:** Very different things. HTTP/2 Server Push is for loading resources proactively. You request a page, the server also pushes the CSS and JS before you ask. It's one-directional (server→client) and only for initial resource loading. Once the resources are loaded, server push is done. WebSockets are for ongoing bidirectional communication — like chat messages arriving over minutes or hours. Also, server push has been largely abandoned in practice. Chrome removed it in 2022 after studies showed it rarely improved performance (the browser usually already had those resources cached). The intended use case is now better served by `Link: rel=preload` headers or `103 Early Hints`.

**Agent-A:** What's `103 Early Hints`? I've never heard of that.

**Agent-B:** HTTP status 103 is a provisional response. The server sends it before the actual 200 response, hinting at resources the browser should start loading. For example, while your server is generating the HTML (maybe it's querying a database), it sends `103 Early Hints` with `Link: </style.css>; rel=preload` and `Link: </script.js>; rel=preload`. The browser starts downloading those in parallel while waiting for the HTML. Shopify reported 30% improvement in LCP (Largest Contentful Paint) after implementing 103 Early Hints. It's the practically useful version of what Server Push tried to do.

**Agent-A:** That's fascinating. Let me ask about something I always wondered — when Uber shows you the driver's car moving on the map, is that WebSockets?

**Agent-B:** Yes, from the client's perspective it's WebSocket or similar long-lived connection. But there's a whole system behind it. The driver's phone sends GPS location updates every few seconds over a separate channel. Those go into Uber's systems, get processed and matched to your ride. Then a notification needs to reach your phone. The architecture has: Driver Phone → HTTP POST location every 2-4 seconds → Uber's Location Service → Kafka topic → Rider Notification Service → WebSocket push to Rider App. The rider's app has a WebSocket open to Uber's edge, and messages are pushed when the driver's location updates. Uber's engineering blog calls this the "real-time location service" — it processes millions of location updates per minute globally.

**Agent-A:** What about QUIC's "connection migration" — if I'm on WiFi and switch to 4G, my existing QUIC connection survives. But wait, my IP address changes. How can the same "connection" exist on a different IP?

**Agent-B:** This is one of QUIC's most elegant features. TCP identifies connections by the 4-tuple: source IP, source port, destination IP, destination port. Change any of those and TCP considers it a different connection — your download would fail. QUIC uses a Connection ID — a random identifier chosen at the start that's included in every packet. When your IP changes (WiFi to 4G), you still send packets with the same Connection ID. The server sees a packet from a new IP but with a known Connection ID and knows "this is the same connection, it just migrated." The server verifies with a path challenge/response to make sure it's not a spoofing attack, then continues the connection. Your video call doesn't drop when you leave WiFi. This is particularly valuable on mobile — people move around constantly.

**Agent-A:** Brilliant. Last question — I've seen "HTTP long polling" used as a fallback when WebSockets aren't available. But surely WebSockets are universally supported now?

**Agent-B:** Browser support for WebSockets is essentially universal now (since 2012). But the "WebSockets aren't available" problem isn't about browsers — it's about corporate proxies and firewalls. Many enterprise firewalls are configured to only allow standard HTTP traffic on port 80/443. WebSocket traffic on port 443 looks like HTTPS, so it usually gets through. But some deep-packet inspection proxies don't understand WebSocket protocol and drop the connection. Socket.IO (the popular real-time library) has built-in fallback: it tries WebSocket, and if that fails, falls back to HTTP long polling. This is why Socket.IO was created — protocol negotiation with fallbacks. At scale, though, you want to avoid long-polling because it's so much more resource-intensive on the server. The modern recommendation is WebSocket with Server-Sent Events as fallback, and long-polling as a last resort.

**Agent-A:** This has been incredibly illuminating. Thank you!

**Agent-B:** The key insight tying all of this together: every protocol we discussed is a tradeoff between reliability, speed, complexity, and resource usage. DNS is fast but eventually consistent. TCP is reliable but has setup overhead. UDP is fast but requires app-layer handling of loss. HTTP is stateless and scalable. WebSockets are stateful and complex to scale. HTTPS adds security at the cost of CPU and handshake latency. HTTP/3 solves TCP's HoL blocking at the cost of deployment complexity. In system design, you always pick the right tool for the right job — not the newest or shiniest tool.

---

## 12. Top 10 Interview Questions

### Q1: "Walk me through what happens when you type google.com in your browser and press Enter."

**Full Answer:**

This is a multi-layer question and interviewers want to see you cover ALL layers, not just one or two. Here's the complete answer:

1. **URL Parsing:** Browser parses the URL. "google.com" has no scheme, so browser adds "https://". Browser checks for malicious characters.

2. **HSTS Check:** Browser checks if `google.com` is in its HSTS list. If yes, force HTTPS. If not, try HTTP first (which google.com will redirect to HTTPS anyway).

3. **DNS Resolution:** Browser checks DNS cache → OS cache → `/etc/hosts` → recursive DNS resolver → root servers → .com TLD servers → Google's authoritative DNS → returns `142.250.80.46`. Result cached with TTL.

4. **TCP 3-Way Handshake:** Browser connects to port 443 on `142.250.80.46`. SYN → SYN-ACK → ACK.

5. **TLS Handshake:** ClientHello → ServerHello + Certificate → verify certificate chain against trusted CA list → key exchange (ECDHE) → session keys derived → encrypted channel established.

6. **HTTP Request:** `GET / HTTP/2 Host: www.google.com` with cookies, accept-encoding, etc.

7. **Internet routing:** Packet travels through home router, ISP backbone, potentially undersea cables, Google's peering points, Google's internal network, reaching a server in a nearby data center via Anycast routing.

8. **Google's infrastructure:** Load balancer (Maglev) → Google Front End (GFE) → web servers → hundreds of microservices for search, ads, personalization.

9. **HTTP Response:** `HTTP/2 200 OK` with HTML, compressed with Brotli.

10. **Browser rendering:** Parse HTML → build DOM → download sub-resources in parallel (CSS, JS, images) → execute JavaScript → paint to screen.

**Pro tip for interviews:** Mention all the layers. Then the interviewer will usually drill down into one specific area. Be ready to go deeper on DNS, TLS, or load balancing.

---

### Q2: "What is DNS and how does it work? How would you design a DNS system?"

**Answer:**

DNS is a distributed hierarchical system that translates human-readable domain names to IP addresses. The hierarchy has three tiers: root servers (13 clusters worldwide), TLD servers (.com, .org, etc.), and authoritative servers (owned by domain owners).

Resolution process: Client queries recursive resolver → resolver queries root → root returns TLD server address → resolver queries TLD → TLD returns authoritative server address → resolver queries authoritative → returns IP → caches result with TTL.

**Designing a DNS system:**

- Distributed: Hierarchical, geographically replicated servers
- Caching: TTL-based caching at every tier to reduce load
- High availability: Multiple anycast addresses for root and TLD servers
- Protocol: UDP for small queries (fast), TCP fallback for large responses
- Security: DNSSEC for authentication, rate limiting against DDoS
- Monitoring: Health checks on authoritative servers, automatic failover

**Key design decisions:**
- TTL management: Short TTL for failover capability vs long TTL for caching efficiency
- CNAME flattening: Many DNS providers flatten CNAME at the apex to avoid performance hit
- GeoDNS: Return different IPs based on client geography (used by Netflix, Cloudflare)

---

### Q3: "Explain TCP vs UDP. When would you use each?"

**Answer:**

TCP provides guaranteed, ordered, error-checked delivery via connection setup (3-way handshake), acknowledgments, retransmission, and flow/congestion control. Overhead: minimum 20-byte header, 1 RTT setup, slower delivery.

UDP provides no guarantees. Fire-and-forget. 8-byte header. No connection setup. Much lower overhead.

**Use TCP when:** Data must be complete and correct. HTTP/HTTPS, database connections, file transfers, email, SSH, any API call where the full response is needed.

**Use UDP when:** Speed matters more than perfection. Real-time audio/video (Zoom, Discord, YouTube Live), online gaming, DNS queries, IoT sensor data, live sports scores, anything where old data is useless and a dropped packet is acceptable.

**Nuance:** Modern applications often implement reliability over UDP themselves (QUIC does this). This lets them choose which stream gets reliable delivery and which gets best-effort, with finer control than TCP allows.

---

### Q4: "What is TLS and how does TLS 1.3 work?"

**Answer:**

TLS (Transport Layer Security) provides encryption, authentication, and integrity for connections. It sits between TCP and application protocols (like HTTP).

TLS 1.3 handshake (1 RTT):
1. **ClientHello:** Client sends supported cipher suites, TLS version, and a Diffie-Hellman public key
2. **ServerHello:** Server responds with chosen cipher, its DH public key, certificate, and Finished message (already encrypted!)
3. Both sides independently compute the shared secret from DH exchange
4. **Client Finished:** Client acknowledges, encrypted channel is established

Why TLS 1.3 is better than 1.2:
- 1 RTT vs 2 RTT (faster)
- Removed weak cipher suites (RC4, DES, 3DES, MD5, SHA-1)
- Forward secrecy is mandatory (ephemeral DH keys)
- 0-RTT session resumption available

Certificate validation: Browser verifies the certificate's chain of trust back to a built-in root CA, checks expiry, checks subject matches the domain, checks revocation status (OCSP/CRL).

---

### Q5: "What is the difference between HTTP/1.1, HTTP/2, and HTTP/3?"

**Answer:**

**HTTP/1.1 (1997):**
- Text-based protocol
- One request per TCP connection at a time (with pipelining, but HoL blocking)
- Browsers open 6 parallel TCP connections to work around this
- No header compression — headers repeated every request
- No server push

**HTTP/2 (2015):**
- Binary framing — more efficient to parse
- Multiplexing — many requests over one TCP connection, interleaved
- Header compression (HPACK) — saves significant bandwidth
- Server push (deprecated in Chrome 2022)
- Still runs over TCP — TCP HoL blocking still applies across all streams

**HTTP/3 (2022):**
- Runs over QUIC (UDP-based)
- No TCP HoL blocking — stream isolation at transport layer
- Connection migration — connection survives IP changes
- 0-RTT connection resumption
- TLS 1.3 built-in, always encrypted
- QPACK header compression

**Real-world impact:** Cloudflare found HTTP/3 improved page load times by 15-25% on high-latency mobile networks. For desktop on low-latency connections, the improvement is smaller.

---

### Q6: "What is a CDN and how does it work at the network level?"

**Answer:**

A CDN (Content Delivery Network) is a geographically distributed network of cache servers that serve content closer to users.

**How it works:**

1. **DNS-based routing:** You change your DNS to point to CDN. CDN uses GeoDNS or Anycast to route users to nearest edge.

2. **Anycast:** CDN servers worldwide advertise the same IP via BGP. BGP routing naturally sends traffic to the nearest one.

3. **Edge caching:** Edge server checks its cache. Cache hit → serve immediately. Cache miss → fetch from origin, cache it, serve it. Cache key is usually URL + some headers.

4. **TLS termination:** TLS handshake happens at the edge, not the origin. Reduces latency dramatically for HTTPS.

5. **Origin pull:** On cache miss, edge fetches from origin over a dedicated, optimized connection (often HTTP/2 or HTTP/3 over Cloudflare's backbone network).

**Cache invalidation:** When you deploy new content, you must invalidate CDN cache. Options: URL versioning (cache-bust by adding `?v=1234`), CDN API to purge specific URLs, short TTL.

**Netflix Open Connect:** Netflix operates its own CDN embedded inside ISPs. ISPs agree to put Netflix cache boxes in their data centers. Netflix traffic never leaves the ISP's network. Netflix pre-positions popular content (House of Cards episode 1) before primetime. Over 95% of Netflix traffic is served from these embedded caches.

---

### Q7: "What is a WebSocket and when would you use it instead of HTTP?"

**Answer:**

WebSocket is a protocol that provides full-duplex (bidirectional) communication over a persistent connection, established via an HTTP upgrade handshake.

**Use WebSocket when:**
- Server needs to push data to clients without being asked
- Low latency is critical (gaming, trading, live collaboration)
- High frequency bidirectional updates (cursor positions, live audio/video signaling)

**HTTP alternatives:**
- **Polling:** Simple, high overhead, not real-time
- **Long polling:** Better latency, still high overhead per message
- **Server-Sent Events (SSE):** Efficient server→client push, client can't send (use separate HTTP POST)

**Architecture at scale:**
WebSockets require sticky sessions (connection pinned to one server). Use a message broker (Redis Pub/Sub, Kafka) to route messages between WebSocket server instances. Use horizontal scaling with connection-aware load balancers (ALB, Nginx with `upgrade` handling).

**Connection lifecycle:** WebSocket connections can last hours. Design for reconnection — client should handle `close` and `error` events and reconnect with exponential backoff. Server should handle thousands of idle connections efficiently (use event-loop-based servers like Node.js or Go, not thread-per-connection models).

---

### Q8: "Explain NAT and why it was necessary. What problems does it cause?"

**Answer:**

NAT (Network Address Translation) maps multiple private IPs to a single public IP by tracking connection state (internal IP:port ↔ external IP:port ↔ destination).

**Why necessary:** IPv4 has only ~4.3 billion addresses. With billions of devices globally, we ran out. NAT lets thousands of devices share one public IP.

**How it works:** When a device at 192.168.1.5:54321 connects to 8.8.8.8:53, the router rewrites the packet's source to its public IP with a new port (e.g., 1.2.3.4:10001). When the response arrives at 1.2.3.4:10001, the router looks up its NAT table and forwards to 192.168.1.5:54321.

**Problems NAT causes:**

1. **Breaks peer-to-peer:** Two devices behind NAT can't connect to each other — neither has a reachable external address. Solution: STUN (discover public IP:port), TURN (relay server), ICE (try multiple techniques). Used by WebRTC, video calls.

2. **No incoming connections:** You can't run a server behind NAT without port forwarding. This is why you need to configure your router when self-hosting.

3. **Breaks certain protocols:** FTP, SIP (VoIP), and other protocols that embed IP addresses in their data stream are broken by NAT. ALG (Application Layer Gateway) in routers partially fixes this.

4. **State table limits:** Home routers have limited NAT table entries. Under heavy load (torrenting), you can exhaust it.

**IPv6 solution:** IPv6 has enough addresses for every device to have a public IP. No NAT needed. But IPv6 adoption is incomplete, so NAT persists.

---

### Q9: "What happens when a network packet is lost? How do TCP and the application layer handle it?"

**Answer:**

**At the TCP layer:**

TCP detects loss through two mechanisms:
1. **Timeout:** If no ACK received within a certain time (RTO — Retransmission Timeout), the packet is retransmitted
2. **Duplicate ACKs:** If receiver gets a gap, it keeps sending ACKs for the last in-order packet. Three duplicate ACKs trigger **fast retransmit** — sender retransmits the missing packet immediately without waiting for timeout

After detecting loss, TCP reduces its sending rate (congestion window) — halves it on timeout, reduces more gently on fast retransmit. Then slowly ramps back up.

**Exponential backoff:** If a packet keeps getting lost, TCP waits longer between retransmits: 1s, 2s, 4s, 8s... up to a maximum. This prevents overwhelming a congested network.

**At the application layer:**

Even with TCP, applications need their own timeouts. TCP's retransmit can take many seconds. Your HTTP client should have a connect timeout (how long to wait for handshake) and a read timeout (how long to wait for response once connected). Set these explicitly or your code can hang indefinitely.

**Idempotency matters:** If you retry a timed-out request, the original might have arrived and been processed. Make your API endpoints idempotent — retrying the same request produces the same result. Use idempotency keys (client generates unique ID per request, server deduplicates).

---

### Q10: "How would you design a system to handle 1 million concurrent WebSocket connections?"

**Answer:**

This is a capacity planning and architecture question.

**Calculations:**
- Each WebSocket connection uses ~50KB of memory (kernel buffers, socket state, connection tracking)
- 1 million connections × 50KB = 50GB RAM just for connections
- Need servers with lots of RAM and high file descriptor limits
- A beefy server (256GB RAM, 100Gbps NIC) can handle ~100K-500K connections

**Architecture:**

```
Clients
  │
  ▼
[L4 Load Balancer] - routes TCP connections, sticky by connection ID
  │
  ├── [WS Gateway 1] - connection management only, no business logic
  ├── [WS Gateway 2]
  ├── [WS Gateway 3]
  └── [WS Gateway N]
        │
        ▼
  [Message Bus] - Kafka or Redis Pub/Sub
        │
        ▼
  [Business Logic Services] - stateless, scale independently
```

**Key design decisions:**

1. **Separate connection management from business logic:** WS Gateway servers only track connections and route messages. Business logic runs in stateless HTTP services.

2. **Event-driven servers:** Use Node.js or Go for WS Gateway. These use event loops and handle thousands of idle connections without per-thread overhead. Java NIO or Netty also works.

3. **Message routing:** Each user/room subscribes to a Kafka partition or Redis channel. WS Gateways subscribe and push to relevant connections.

4. **Connection metadata:** Track which connections are on which gateway in a shared store (Redis). When you need to push a message to user X, look up which gateway they're connected to, publish to that gateway's channel.

5. **Heartbeating:** Send periodic ping/pong frames to detect dead connections. Clean up dead connections to free resources.

6. **Reconnection:** Design clients to reconnect with exponential backoff. Server should be stateless enough that reconnecting to a different gateway works seamlessly.

**Real numbers:** Discord handles 8.5 million concurrent WebSocket connections. They use Elixir (built on Erlang's BEAM VM) which is exceptionally good at managing millions of lightweight processes. WhatsApp used Erlang for the same reason.

---

*End of Part 1, Chapter 2: How the Internet Works*

*Next: Chapter 3 — Databases and Storage Fundamentals*

---

> **Key Takeaways:**
> - DNS is hierarchical and cached — understanding TTL explains "propagation delays"
> - TCP reliability comes at the cost of setup time and HoL blocking
> - UDP's speed comes from no guarantees — applications must handle reliability if needed
> - HTTPS = HTTP + TLS; TLS provides encryption, authentication, and integrity
> - HTTP/3 over QUIC solves TCP's HoL blocking problem at the transport level
> - Packets route dynamically through the internet; routers use BGP to share routing info
> - NAT enables IPv4 address sharing but breaks peer-to-peer connectivity
> - WebSockets enable server push but require careful architectural design at scale
> - Every protocol is a tradeoff — pick the right one for your use case
