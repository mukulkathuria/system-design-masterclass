# Chapter 41: Containers and Kubernetes

> "Containers are the shipping containers of software. Kubernetes is the global port authority that routes them everywhere." — Senior Engineer wisdom

---

## Table of Contents

1. What Is a Container? The Shipping Container Analogy
2. Containers vs Virtual Machines — Why Containers Are Lighter
3. Docker Fundamentals
4. Dockerfile Best Practices
5. Container Networking
6. Docker Compose for Local Development
7. Why Kubernetes? The Container Orchestration Problem
8. Kubernetes Architecture — Deep Dive
9. Core Kubernetes Objects
10. Kubernetes Networking and CNI Plugins
11. Ingress — HTTP Routing into the Cluster
12. Kubernetes Autoscaling
13. Helm — The Package Manager for Kubernetes
14. How etcd Powers Kubernetes (Raft Consensus)
15. How Google Runs at Scale — Borg to Kubernetes
16. Common Kubernetes Problems and How to Fix Them
17. Agent Discussion (20+ Q&A)
18. Top 10 Interview Questions

---

## 1. What Is a Container? The Shipping Container Analogy

### The Problem Before Containers

Imagine you build an app on your laptop. It works perfectly. You ship it to production. It crashes. The classic "works on my machine" problem.

Why? Because your laptop has:
- Python 3.11
- Library version X
- Environment variable Y set
- A specific OS config

Production has Python 3.8, different library versions, no environment variable Y. Everything breaks.

Before containers, the solutions were terrible:
- **"Just document everything"** — nobody reads docs, configs drift, humans make mistakes
- **"Ship the whole virtual machine"** — works, but a VM is 20 GB and takes 5 minutes to boot
- **"Manually configure every server"** — doesn't scale, breaks constantly

### The Shipping Container Revolution (Real World)

Before 1956, shipping goods internationally was a nightmare. Every port had different loading equipment. Dockers had to manually transfer cargo between ships, trucks, and trains. A single shipment might be handled 20 times by human hands. It was slow, expensive, and goods were constantly damaged or stolen.

In 1956, Malcolm McLean invented the standardized shipping container. One metal box. Standard dimensions. Every ship, truck, crane, and port in the world works with the same box. You load your goods into the box in New York. The box goes on a ship. The ship docks in Shanghai. A crane lifts the box. A truck picks it up. Nobody needs to touch the goods inside.

**Software containers are exactly this.** You package your app and everything it needs (runtime, libraries, config) into a standard box. That box runs identically on:
- Your MacBook laptop
- A Linux server in AWS
- A Windows machine in Azure
- A bare metal server in your office

### What Is a Container, Technically?

A container is a **lightweight, isolated process** running on a Linux host. It uses two Linux kernel features:

**namespaces** — isolation of resources:
- `pid` namespace: the container has its own process tree (process ID 1 inside the container is isolated from the host's PID 1)
- `net` namespace: the container has its own network interfaces, IP addresses, routing tables
- `mnt` namespace: the container has its own filesystem view
- `uts` namespace: the container has its own hostname
- `user` namespace: the container can have its own user/group IDs

**cgroups** (control groups) — limits on resources:
- How much CPU the container can use (e.g., max 0.5 CPU cores)
- How much memory it can use (e.g., max 512 MB)
- How much disk I/O it gets

So a container is NOT a full operating system. It IS a process (or group of processes) that THINKS it has its own OS but actually shares the host kernel. This is why containers boot in milliseconds — there's no OS to start.

```
Host Linux Kernel
├── Container A (Python app)
│   ├── Own PID namespace (sees only its own processes)
│   ├── Own network namespace (has IP 172.17.0.2)
│   └── Own filesystem view (overlaid on host)
├── Container B (Node.js app)
│   ├── Own PID namespace
│   ├── Own network namespace (has IP 172.17.0.3)
│   └── Own filesystem view
└── Container C (PostgreSQL)
    ├── Own PID namespace
    ├── Own network namespace (has IP 172.17.0.4)
    └── Own filesystem view
```

All three containers share ONE Linux kernel. None of them run a separate OS.

---

## 2. Containers vs Virtual Machines — Why Containers Are Lighter

### Virtual Machines: Full Hotels

A Virtual Machine (VM) is like building a complete hotel inside a hotel room. It has its own plumbing, electricity, HVAC, and staff. The hypervisor (VMware, VirtualBox, KVM) virtualizes hardware. Each VM runs a complete OS — kernel, system libraries, everything.

```
┌────────────────────────────────────────────────────────────┐
│                     Physical Server                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    Hypervisor                        │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────┐  │   │
│  │  │     VM 1     │  │     VM 2     │  │   VM 3   │  │   │
│  │  │ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────┐ │  │   │
│  │  │ │  App A   │ │  │ │  App B   │ │  │ │App C │ │  │   │
│  │  │ ├──────────┤ │  │ ├──────────┤ │  │ ├──────┤ │  │   │
│  │  │ │  Libs    │ │  │ │  Libs    │ │  │ │ Libs │ │  │   │
│  │  │ ├──────────┤ │  │ ├──────────┤ │  │ ├──────┤ │  │   │
│  │  │ │ Guest OS │ │  │ │ Guest OS │ │  │ │Guest │ │  │   │
│  │  │ │ (Linux)  │ │  │ │(Windows) │ │  │ │  OS  │ │  │   │
│  │  │ └──────────┘ │  │ └──────────┘ │  │ └──────┘ │  │   │
│  │  └──────────────┘  └──────────────┘  └──────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

Each VM: 2-10 GB in size, 30-60 seconds to boot, full OS overhead.

### Containers: Shared Apartments

Containers are like apartments in a building. The building (host OS) has shared plumbing, electricity, and structure. Each apartment (container) has its own front door and feels private, but shares the building's infrastructure.

```
┌────────────────────────────────────────────────────────────┐
│                     Physical Server                         │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                Host Operating System                  │  │
│  │  ┌─────────────────────────────────────────────────┐ │  │
│  │  │              Container Runtime (Docker)          │ │  │
│  │  │  ┌───────────┐  ┌───────────┐  ┌────────────┐  │ │  │
│  │  │  │Container A│  │Container B│  │ Container C│  │ │  │
│  │  │  │ ┌───────┐ │  │ ┌───────┐ │  │ ┌────────┐ │  │ │  │
│  │  │  │ │ App A │ │  │ │ App B │ │  │ │  App C │ │  │ │  │
│  │  │  │ ├───────┤ │  │ ├───────┤ │  │ ├────────┤ │  │ │  │
│  │  │  │ │ Libs  │ │  │ │ Libs  │ │  │ │  Libs  │ │  │ │  │
│  │  │  └───────────┘  └───────────┘  └────────────┘  │ │  │
│  │  └─────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                  Host OS Kernel                       │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────┘
```

### Side-by-Side Comparison

| Property | Virtual Machine | Container |
|---|---|---|
| Size | 2–20 GB | 10–500 MB |
| Boot time | 30–120 seconds | <1 second (milliseconds) |
| OS overhead | Full guest OS per VM | Shares host kernel |
| Isolation | Strong (hardware-level via hypervisor) | Good (kernel-level via namespaces) |
| Resource overhead | High (each VM needs CPU/RAM for OS) | Low (only app + libs) |
| Security boundary | Very strong | Strong (but weaker than VMs) |
| Portability | Good (but large images) | Excellent (small images) |
| Use case | Running different OSes, strong isolation | Microservices, scaling apps |

**When to use VMs:** When you need to run different operating systems (Windows app on Linux host), when security isolation is paramount (untrusted multi-tenant workloads), or when you need the guarantees of hardware-level isolation.

**When to use Containers:** Microservices, rapid deployment, high-density workloads, CI/CD pipelines, anything that needs to start fast and scale horizontally.

**Modern reality:** Most production environments use BOTH. Kubernetes clusters run on VMs (for OS-level isolation between customers), but each VM runs many containers (for high-density app packaging).

---

## 3. Docker Fundamentals

Docker is the most popular container runtime. It made containers accessible to everyday developers by providing a simple CLI and a registry (Docker Hub) to share images.

### The Three Core Concepts

**Image** — the blueprint. A read-only template with your app and its dependencies. Like a cookie cutter or a class definition in OOP. An image is static — it never changes.

**Container** — a running instance of an image. Like a cookie made from the cutter, or an object instantiated from a class. You can run 100 containers from the same image.

**Registry** — a storage and distribution system for images. Docker Hub is the public one. AWS ECR, Google Artifact Registry, and GitHub Container Registry are private ones.

```
Dockerfile  ──► docker build ──► Image ──► docker push ──► Registry
                                   │
                                   └──► docker run ──► Container (running process)
                                   └──► docker run ──► Container (another instance)
                                   └──► docker run ──► Container (another instance)
```

### Union Filesystem — Why Image Layers Are Brilliant

Docker images are made of **layers**. Think of it like a transparent plastic sheet art project. Each sheet adds something new. When you look through all the sheets together, you see the final picture. But each sheet is stored separately.

A typical Python app image might have these layers:

```
Layer 5 (Top): COPY app.py /app/          [2 MB]  ← your actual code
Layer 4:        RUN pip install flask      [15 MB] ← your dependencies
Layer 3:        COPY requirements.txt .   [1 KB]
Layer 2:        RUN apt-get install curl  [8 MB]  ← system utilities
Layer 1 (Base): python:3.11-slim          [45 MB] ← base OS + Python
```

**Why layers are brilliant:**

1. **Caching:** If you change only `app.py`, Docker only rebuilds Layer 5. Layers 1-4 are cached and reused. A rebuild takes seconds instead of minutes.

2. **Sharing:** If you run 50 containers from the same base image, the base layers are stored ONCE on disk, shared across all containers. Each container adds a tiny writable layer on top.

3. **Distribution:** When you pull an updated image, only changed layers are downloaded. Not the entire multi-GB image.

```
Container 1  Container 2  Container 3
    │              │             │
    ▼              ▼             ▼
[Writable    [Writable    [Writable
 Layer]       Layer]       Layer]
    │              │             │
    └──────────────┴─────────────┘
                   │
                   ▼
         [Shared Read-Only Layers]
         Layer 5: app.py
         Layer 4: pip install
         Layer 3: requirements.txt
         Layer 2: apt-get
         Layer 1: python:3.11-slim
```

### A Simple Dockerfile Explained Line by Line

```dockerfile
# Start from the official Python 3.11 slim image
# "slim" means a minimal Debian with just Python, no extras
FROM python:3.11-slim

# Set working directory inside the container
# All subsequent commands run from /app
WORKDIR /app

# Copy ONLY requirements.txt first (clever caching trick)
# If requirements don't change, Docker reuses the cached pip install layer
COPY requirements.txt .

# Install Python dependencies
# --no-cache-dir prevents pip from caching packages (keeps image small)
RUN pip install --no-cache-dir -r requirements.txt

# NOW copy the rest of the code
# This layer changes frequently, but sits above the cached pip layer
COPY . .

# Tell Docker this container listens on port 8000
# This is documentation — it doesn't actually publish the port
EXPOSE 8000

# The command to run when the container starts
CMD ["python", "app.py"]
```

---

## 4. Dockerfile Best Practices

### Multi-Stage Builds — The Biggest Win

Imagine building a piece of furniture. You need saws, drills, sandpaper, stain, and all kinds of tools to build it. But when you deliver the furniture to the customer, you don't include all the tools in the delivery box. You just send the finished product.

Multi-stage builds work the same way. Stage 1 is the "build environment" with all tools (compilers, build deps). Stage 2 is the "runtime environment" with only the finished artifact.

```dockerfile
# ─── Stage 1: Build ──────────────────────────────────────────
# Use a full Go build environment
FROM golang:1.21 AS builder

WORKDIR /build

# Download dependencies first (cached unless go.mod changes)
COPY go.mod go.sum ./
RUN go mod download

# Copy source and compile
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o myapp ./cmd/server

# ─── Stage 2: Runtime ────────────────────────────────────────
# Use the TINIEST possible base image
# "scratch" is literally empty — just your binary
FROM scratch

# Or use distroless for a bit more functionality:
# FROM gcr.io/distroless/static-debian12

# Copy ONLY the compiled binary from Stage 1
COPY --from=builder /build/myapp /myapp

EXPOSE 8080
ENTRYPOINT ["/myapp"]
```

**Result:** Your Go app binary might be 15 MB. The build environment (golang:1.21) is 800 MB. With multi-stage builds, your final image is ~15 MB. Without it, 800 MB.

| Approach | Image Size | Attack Surface | Build Time |
|---|---|---|---|
| Single stage (with build tools) | 800 MB | Large | Fast first time |
| Multi-stage build | 15–50 MB | Minimal | Same after cache |
| Distroless base | 5–20 MB | Minimal | Same |

### Best Practice: Non-Root User

By default, containers run as root. This is dangerous — if an attacker breaks out of the app into the container, they have root. Always add a non-root user:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Create a non-root user
RUN groupadd --gid 1000 appuser && \
    useradd --uid 1000 --gid 1000 --no-create-home appuser

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY --chown=appuser:appuser . .

# Switch to non-root user BEFORE CMD
USER appuser

EXPOSE 8000
CMD ["python", "app.py"]
```

### Best Practice: .dockerignore

Like `.gitignore`, `.dockerignore` prevents junk from going into your image:

```
# .dockerignore
.git
.gitignore
node_modules
__pycache__
*.pyc
*.egg-info
.env
.env.*
tests/
docs/
*.md
Dockerfile*
docker-compose*
.DS_Store
```

Without `.dockerignore`, your 500 MB `node_modules` folder gets copied into the image unnecessarily.

### Best Practice: Layer Ordering for Cache Efficiency

Put things that change RARELY at the top. Things that change OFTEN at the bottom. Docker invalidates cache from the first changed layer downward.

```dockerfile
# WRONG — code changes invalidate the expensive npm install
FROM node:20-slim
COPY . .               # ← changes every commit
RUN npm install        # ← cache busted every commit!

# RIGHT — code changes don't affect npm install cache
FROM node:20-slim
COPY package*.json ./  # ← only changes when deps change
RUN npm install        # ← cached unless package.json changes
COPY . .               # ← changes every commit, but who cares
```

### Complete Best Practices Checklist

| Practice | Why |
|---|---|
| Use specific image tags (not `latest`) | `latest` changes unexpectedly, breaking reproducibility |
| Multi-stage builds | Smaller images, smaller attack surface |
| Non-root user | Security — limits blast radius of app compromise |
| `.dockerignore` | Faster builds, smaller images, no secrets in image |
| Combine RUN commands with `&&` | Fewer layers, smaller image (each RUN is a layer) |
| `--no-install-recommends` for apt | Avoids installing unnecessary packages |
| Pin dependency versions | Reproducible builds |
| Copy deps before code | Better layer caching |

---

## 5. Container Networking

### Bridge Network (Default)

When you run Docker on a single host, by default containers get a private virtual network called `docker0` (bridge mode). It's like a virtual switch inside your laptop. Each container gets an IP on the `172.17.0.0/16` subnet. They can talk to each other. The host can reach them. The outside world can't reach them directly unless you publish ports.

```
Host Machine (192.168.1.10)
│
├── docker0 bridge (172.17.0.1)
│   ├── Container A: 172.17.0.2:8000  ← only reachable inside host
│   ├── Container B: 172.17.0.3:5432  ← only reachable inside host
│   └── Container C: 172.17.0.4:6379  ← only reachable inside host
│
└── Published ports (accessible from outside):
    └── host:80 → Container A:8000    ← -p 80:8000 flag
```

### Host Network

Container uses the host's network namespace directly. No isolation. The container's port 8000 IS the host's port 8000. Faster (no network translation overhead), but containers can conflict on ports, and there's no network isolation.

Use case: Performance-sensitive apps where network overhead matters.

### Overlay Network (Multi-Host)

When you have containers on multiple machines (which is the real-world case), you need an overlay network. It creates a virtual network that spans multiple hosts. Containers on Machine A and Machine B can talk as if they're on the same LAN, even though they're on different physical machines.

```
Machine 1 (10.0.1.10)          Machine 2 (10.0.1.11)
┌─────────────────────┐        ┌─────────────────────┐
│ Container A         │        │ Container B         │
│ 10.244.1.2          │◄──────►│ 10.244.2.3          │
│                     │  VXLAN │                     │
│   Overlay Network   │ Tunnel │   Overlay Network   │
│   10.244.0.0/16     │        │   10.244.0.0/16     │
└─────────────────────┘        └─────────────────────┘
```

VXLAN (Virtual eXtensible LAN) is the common tunnel technology. Packets are wrapped in UDP and sent between hosts. Containers think they're talking directly; in reality, traffic goes host-to-host over real IP, then unwrapped at the destination.

---

## 6. Docker Compose for Local Development

Docker Compose lets you define and run multi-container apps with a single file. Think of it as a recipe for your whole local development environment. Instead of running 5 `docker run` commands with 10 flags each, you write one `docker-compose.yml` and type `docker compose up`.

```yaml
# docker-compose.yml for a typical web app
version: '3.9'

services:
  # Your Python/Flask API
  api:
    build: .                          # Build from local Dockerfile
    ports:
      - "8000:8000"                   # host:container
    environment:
      DATABASE_URL: postgres://user:pass@db:5432/mydb
      REDIS_URL: redis://cache:6379
    depends_on:
      db:
        condition: service_healthy    # Wait for DB to be ready
      cache:
        condition: service_started
    volumes:
      - .:/app                        # Mount code for hot-reload
    command: ["python", "-m", "flask", "run", "--reload"]

  # PostgreSQL database
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    volumes:
      - db_data:/var/lib/postgresql/data  # Persistent volume
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
      interval: 5s
      retries: 5

  # Redis cache
  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  # Background worker
  worker:
    build: .
    command: ["celery", "-A", "myapp", "worker"]
    environment:
      REDIS_URL: redis://cache:6379
    depends_on:
      - cache

volumes:
  db_data:       # Named volume — persists between `docker compose down` runs
```

With this file: `docker compose up` starts everything. `docker compose down` stops everything. `docker compose logs api` shows API logs. `docker compose exec db psql -U user mydb` opens a database shell.

**Docker Compose is for local development.** For production, you use Kubernetes.

---

## 7. Why Kubernetes? The Container Orchestration Problem

You've containerized your app. You have 10 containers running in production on a single server. Life is good. Then your app becomes popular.

You need 100 containers. Then 1000. Spread across 50 servers. Suddenly you have problems:

- **Which server should each container run on?** (scheduling)
- **What if a server crashes?** (self-healing)
- **How do I update all 1000 containers without downtime?** (rolling updates)
- **How do I scale from 10 to 1000 containers when traffic spikes?** (autoscaling)
- **How do services find each other across 50 servers?** (service discovery)
- **How do I manage secrets and configuration?** (config management)
- **How do I load balance traffic across containers?** (load balancing)

Managing this manually is like trying to air-traffic-control a major airport on paper. It doesn't work.

**Kubernetes** (Greek for "helmsman" or "ship pilot") is the software that solves all these problems. It's a container orchestration platform — it manages fleets of containers across fleets of servers.

Google invented the predecessor (Borg) in 2003. They open-sourced a redesigned version as Kubernetes in 2014. It is now the industry standard, managed by the CNCF (Cloud Native Computing Foundation).

The analogy: **Kubernetes is an operating system for your data center.** Just as Linux manages CPU, memory, and processes on one machine, Kubernetes manages containers, networking, and storage across thousands of machines.

---

## 8. Kubernetes Architecture — Deep Dive

A Kubernetes cluster has two types of machines:

- **Control Plane** — the brain. Makes decisions, stores state, manages the cluster.
- **Worker Nodes** — the muscle. Actually runs your containers.

```
┌──────────────────────────────────────────────────────────────────────┐
│                          CONTROL PLANE                               │
│                                                                      │
│  ┌────────────────┐  ┌────────────┐  ┌──────────────────────────┐  │
│  │   API Server   │  │    etcd    │  │   Controller Manager     │  │
│  │  (The Brain)   │  │(The Memory)│  │     (The Watchdog)       │  │
│  │                │  │            │  │                          │  │
│  │ All traffic    │  │ Cluster    │  │ Deployment Controller    │  │
│  │ goes through   │  │ state      │  │ Node Controller          │  │
│  │ here. REST API │  │ stored as  │  │ ReplicaSet Controller    │  │
│  │ that kubectl   │  │ key-value  │  │ Always reconciling       │  │
│  │ talks to       │  │ pairs      │  │ desired vs actual state  │  │
│  └────────────────┘  └────────────┘  └──────────────────────────┘  │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                      Scheduler (The Planner)                   │  │
│  │  Watches for unscheduled Pods. Picks the best node.           │  │
│  │  Considers: resource requests, node capacity, affinity rules  │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
          │                    │                    │
          ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   Worker Node 1 │  │   Worker Node 2 │  │   Worker Node 3 │
│                 │  │                 │  │                 │
│  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │
│  │  kubelet  │  │  │  │  kubelet  │  │  │  │  kubelet  │  │
│  │(Node Agent│  │  │  │(Node Agent│  │  │  │(Node Agent│  │
│  └───────────┘  │  │  └───────────┘  │  │  └───────────┘  │
│  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │
│  │kube-proxy │  │  │  │kube-proxy │  │  │  │kube-proxy │  │
│  │(iptables) │  │  │  │(iptables) │  │  │  │(iptables) │  │
│  └───────────┘  │  │  └───────────┘  │  │  └───────────┘  │
│  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │
│  │Container  │  │  │  │Container  │  │  │  │Container  │  │
│  │ Runtime   │  │  │  │ Runtime   │  │  │  │ Runtime   │  │
│  │(containerd│  │  │  │(containerd│  │  │  │(containerd│  │
│  └───────────┘  │  │  └───────────┘  │  │  └───────────┘  │
│                 │  │                 │  │                 │
│  [Pod] [Pod]   │  │  [Pod] [Pod]   │  │  [Pod] [Pod]   │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

### Control Plane Components

**API Server — The Brain and Front Door**

Every interaction with Kubernetes goes through the API Server. `kubectl` commands, internal component communication, external monitoring tools — all REST API calls to the API Server. It validates requests, authenticates/authorizes them, and stores state in etcd.

Think of it as the receptionist at a large company. Nobody talks to the CEO (etcd) directly. Everyone talks to the receptionist, who checks your credentials, validates your request, and passes it on.

**etcd — The Memory**

etcd is a distributed key-value store. It holds the entire cluster state: what Pods exist, which nodes are registered, what ConfigMaps contain, what secrets exist. Everything.

It uses the **Raft consensus algorithm** to stay consistent across multiple copies (typically 3 or 5 etcd instances). If the leader dies, Raft elects a new leader within seconds.

Analogy: etcd is the company's database of record. Everything official is stored there. If it's not in etcd, it doesn't exist to Kubernetes.

**Scheduler — The Planner**

The Scheduler watches for new Pods that haven't been assigned to a node yet. For each unscheduled Pod, it:
1. Filters nodes that can't run it (not enough CPU, wrong OS, wrong labels)
2. Ranks remaining nodes by preference (most available resources, affinity rules, spread across zones)
3. Assigns the Pod to the best node by writing to the API Server

The Scheduler is stateless. It doesn't remember decisions. It constantly watches etcd for new Pods and schedules them.

**Controller Manager — The Watchdog**

The Controller Manager runs dozens of control loops called "controllers." Each controller watches the actual state of the cluster and reconciles it with the desired state.

The Deployment Controller, for example, constantly asks: "The user wants 3 replicas of this app. How many are actually running? If it's less than 3, create more Pods. If it's more, delete some."

This is the **reconciliation loop** — the fundamental design pattern of Kubernetes. Desired state (what you declared) vs actual state (what's running). Controllers constantly drive actual toward desired.

### Worker Node Components

**kubelet — The Node Agent**

The kubelet runs on every worker node. It talks to the API Server and makes sure the Pods assigned to its node are actually running. It:
- Registers the node with the API Server
- Watches for Pod assignments
- Pulls container images and starts containers via the container runtime
- Reports node/pod health back to the API Server

If a container crashes, the kubelet restarts it. If the API Server says "run this Pod," the kubelet makes it happen.

**kube-proxy — Networking**

kube-proxy maintains networking rules on each node. When you create a Kubernetes Service, kube-proxy programs `iptables` (or IPVS) rules on every node so that traffic to the Service's virtual IP gets forwarded to the right Pod endpoints.

Think of it as a constantly-updated routing table that knows "traffic to this virtual IP should go to these actual Pod IPs."

**Container Runtime**

The actual software that runs containers. Originally Docker, but modern Kubernetes uses `containerd` (which Docker itself uses under the hood) or `CRI-O`. Kubernetes defines a standard interface (CRI — Container Runtime Interface) so it can work with any conforming runtime.

---

## 9. Core Kubernetes Objects

Everything in Kubernetes is an "object" — a resource with a desired state you declare in YAML. You apply YAML, and Kubernetes makes it happen.

### Pod — The Smallest Deployable Unit

A Pod is one or more containers that:
- Share a network namespace (same IP, can talk via localhost)
- Share storage volumes
- Are scheduled together on the same node
- Live and die together

Why would you put multiple containers in one Pod? The "sidecar pattern." Your main app container runs your code. A sidecar container handles logging, metrics, or certificate rotation. They need to share files or communicate via localhost.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  containers:
  - name: main-app
    image: myrepo/myapp:v1.2
    ports:
    - containerPort: 8080
    resources:
      requests:          # Minimum guaranteed resources
        memory: "64Mi"
        cpu: "250m"      # 250 millicores = 0.25 CPU cores
      limits:            # Maximum allowed resources
        memory: "128Mi"
        cpu: "500m"
  - name: log-shipper   # Sidecar container
    image: fluent/fluent-bit:latest
    volumeMounts:
    - name: log-volume
      mountPath: /var/log
  volumes:
  - name: log-volume
    emptyDir: {}
```

**You almost never create Pods directly.** You use a Deployment, which manages Pods for you.

### Deployment — The Pod Manager

A Deployment says: "I want N copies of this Pod running at all times. If one dies, replace it. When I update the image, do a rolling update." 

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3            # Keep 3 Pods running
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Allow 1 extra Pod during update
      maxUnavailable: 0  # Never have fewer than desired count
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: myrepo/myapp:v1.2
        ports:
        - containerPort: 8080
```

**Rolling update:** When you change the image tag, Kubernetes creates one new Pod (v2), waits for it to be healthy, then deletes one old Pod (v1), repeat. Zero downtime.

**Rollback:** `kubectl rollout undo deployment/my-app` — Kubernetes remembers previous ReplicaSets and rolls back in seconds.

### Service — Stable Network Endpoint

Pods are ephemeral. They die and get new IP addresses. You can't hardcode Pod IPs. A Service provides a stable virtual IP (ClusterIP) and DNS name that always points to healthy pods behind it.

**Three Service types:**

```
ClusterIP (default — internal only):
  ┌──────────────────────────────────────────────────────┐
  │ Cluster                                              │
  │  Service: my-app (ClusterIP: 10.96.0.1:80)          │
  │     │                                               │
  │     ├──► Pod 1 (172.16.0.2:8080) [healthy]         │
  │     ├──► Pod 2 (172.16.0.3:8080) [healthy]         │
  │     └──► Pod 3 (172.16.0.4:8080) [healthy]         │
  └──────────────────────────────────────────────────────┘
  External traffic: CANNOT reach this. Internal only.

NodePort:
  External traffic → ANY node's IP:30080 → Service → Pod
  (Ports 30000–32767 opened on every node)

LoadBalancer:
  External traffic → Cloud LB (AWS ELB, GCP LB) → NodePort → Pod
  Cloud provider automatically provisions a load balancer.
  This is how you expose public services.
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  selector:
    app: my-app          # Routes to Pods with this label
  ports:
  - port: 80             # Service port (what callers use)
    targetPort: 8080     # Pod port (where the app actually listens)
  type: ClusterIP        # Internal-only (default)
```

### ConfigMap and Secret — Externalizing Configuration

**ConfigMap** holds non-sensitive configuration as key-value pairs. Your app reads config from environment variables or files rather than hardcoding it.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: "info"
  FEATURE_FLAG_NEW_UI: "true"
  config.yaml: |
    database:
      pool_size: 10
      timeout: 30
```

**Secret** holds sensitive data (passwords, tokens, certificates) encoded in base64. It's stored in etcd (ideally encrypted at rest). In practice, use external secret managers (AWS Secrets Manager, HashiCorp Vault) with the External Secrets Operator, since base64 is NOT encryption.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  username: dXNlcg==      # base64("user")
  password: c2VjcmV0cGFzcw==  # base64("secretpass")
```

Consuming in a Pod:
```yaml
spec:
  containers:
  - name: my-app
    envFrom:
    - configMapRef:
        name: app-config
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
```

### Persistent Volume and PVC — Storage for Stateful Apps

Containers are ephemeral — when they die, their filesystem goes with them. For databases, you need storage that outlives containers.

**PersistentVolume (PV):** An actual storage resource (AWS EBS disk, NFS share, local disk). Provisioned by a sysadmin or dynamically by a StorageClass.

**PersistentVolumeClaim (PVC):** A request for storage from a Pod. "I need 10 GB of SSD-backed storage." Kubernetes finds/creates a matching PV and binds them.

```yaml
# PVC — Pod asks for storage
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-storage
spec:
  accessModes:
  - ReadWriteOnce          # One node can mount as read-write
  storageClassName: fast   # Request SSD-backed storage
  resources:
    requests:
      storage: 20Gi

# Use in a Pod
spec:
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: db-storage
  containers:
  - name: postgres
    image: postgres:15
    volumeMounts:
    - name: data
      mountPath: /var/lib/postgresql/data
```

### StatefulSet — For Databases and Stateful Apps

Deployments treat all Pods as identical and interchangeable. Databases are NOT interchangeable — each replica has a specific role (primary/replica), a stable identity, and persistent storage.

StatefulSet gives Pods:
- **Stable, unique network identity:** `pod-0`, `pod-1`, `pod-2` (not random hashes)
- **Stable storage:** Each Pod gets its own PVC that follows it even if rescheduled
- **Ordered, graceful deployment and scaling:** pod-0 starts before pod-1, pod-1 before pod-2

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: "postgres"
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:   # Each Pod gets its own PVC!
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 20Gi
```

Pods in this StatefulSet are named `postgres-0`, `postgres-1`, `postgres-2`. They have DNS names `postgres-0.postgres.default.svc.cluster.local`. Stable and predictable.

### DaemonSet — One Pod Per Node

A DaemonSet ensures that exactly ONE Pod runs on EVERY node. As nodes are added to the cluster, Pods are automatically added to them.

Use cases:
- Log collection agents (Fluentd, Fluent Bit, Logstash)
- Node monitoring agents (Prometheus node_exporter, Datadog agent)
- Network plugins (Calico, Flannel — actually run as DaemonSets)
- Security scanning agents

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
spec:
  selector:
    matchLabels:
      app: fluent-bit
  template:
    metadata:
      labels:
        app: fluent-bit
    spec:
      containers:
      - name: fluent-bit
        image: fluent/fluent-bit:2.1
        volumeMounts:
        - name: varlog
          mountPath: /var/log
          readOnly: true
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
```

### Job and CronJob — Batch and Scheduled Tasks

A **Job** runs a Pod to completion. When the Pod finishes successfully, the Job is done. If it fails, the Job retries (up to a configured limit). Used for database migrations, data processing, sending batch emails.

A **CronJob** runs Jobs on a schedule (standard cron syntax).

```yaml
# CronJob: run a backup every day at 2 AM
apiVersion: batch/v1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "0 2 * * *"    # Cron syntax: minute hour day month weekday
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: myrepo/db-backup:latest
            env:
            - name: DB_URL
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: url
          restartPolicy: OnFailure
```

---

## 10. Kubernetes Networking and CNI Plugins

### The Kubernetes Networking Model

Kubernetes has a flat networking model with three rules:
1. Every Pod has a unique IP address
2. Every Pod can reach every other Pod without NAT (Network Address Translation)
3. Nodes can reach Pods without NAT

Kubernetes doesn't implement networking itself. It defines a standard interface called **CNI (Container Network Interface)** and lets plugins implement it.

```
Pod on Node 1           Pod on Node 2
172.16.1.5              172.16.2.8
    │                       │
    ▼                       ▼
  veth pair              veth pair
(virtual ethernet)    (virtual ethernet)
    │                       │
    ▼                       ▼
  cbr0/cni0               cbr0/cni0
(bridge interface)    (bridge interface)
    │                       │
    └──────────┬────────────┘
               │
        CNI Plugin Layer
        (Calico / Flannel)
               │
        Physical Network
```

### Popular CNI Plugins

**Flannel** — the simplest. Uses VXLAN (UDP tunneling) to create an overlay network. Easy to configure but limited policy features. Good for learning and small clusters.

**Calico** — the most popular production choice. Uses BGP (Border Gateway Protocol, the same protocol that routes the internet) for routing instead of overlays. Performance is excellent because there's no packet encapsulation overhead. Also provides **NetworkPolicy** (firewall rules between Pods).

**Cilium** — the modern choice. Uses eBPF (extended Berkeley Packet Filter), a technology that runs mini-programs inside the Linux kernel. Much higher performance than iptables-based solutions. Also provides advanced observability and security.

### NetworkPolicy — Kubernetes Firewalls

By default, all Pods can talk to all other Pods. For security, you want to restrict this. NetworkPolicies define which Pods can talk to which other Pods.

```yaml
# Only allow ingress to database Pods from app Pods
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-allow-from-app
spec:
  podSelector:
    matchLabels:
      role: database
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: app    # Only Pods labeled role=app can reach db
    ports:
    - protocol: TCP
      port: 5432
```

---

## 11. Ingress — HTTP Routing into the Cluster

Services expose apps within the cluster or via raw TCP/UDP (NodePort, LoadBalancer). But for HTTP/HTTPS traffic, you want more control:
- Route `api.myapp.com` to the API service
- Route `myapp.com/admin` to the admin service
- Terminate TLS (HTTPS) at the edge
- Rate limiting and authentication

An **Ingress** resource defines these HTTP routing rules. An **Ingress Controller** (a reverse proxy running in the cluster) implements them.

```
Internet
   │
   ▼
Cloud Load Balancer
   │
   ▼
Ingress Controller (Nginx / Traefik)
   │
   ├── Host: api.myapp.com ──► API Service ──► [Pod] [Pod]
   ├── Host: myapp.com, Path: /admin ──► Admin Service ──► [Pod]
   └── Host: myapp.com ──► Frontend Service ──► [Pod] [Pod] [Pod]
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
  - hosts:
    - api.myapp.com
    secretName: api-tls-cert
  rules:
  - host: api.myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
  - host: myapp.com
    http:
      paths:
      - path: /admin
        pathType: Prefix
        backend:
          service:
            name: admin-service
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
```

Popular Ingress Controllers:
- **Nginx Ingress Controller:** Most widely used. Mature, well-documented, handles nearly every use case.
- **Traefik:** Modern, auto-discovers services, excellent dashboard, native Let's Encrypt support.
- **AWS ALB Ingress Controller:** For AWS, provisions Application Load Balancers natively.
- **Istio Gateway:** If you're using a service mesh, Istio handles ingress too.

---

## 12. Kubernetes Autoscaling

### Horizontal Pod Autoscaler (HPA) — Scale Pods Out/In

HPA adds or removes Pod replicas based on metrics. The most common trigger is CPU utilization.

```
             Traffic spike!
CPU: 30% → 70% → 90% → 95%
             │
             ▼
          HPA triggers
             │
   ┌─────────┴──────────┐
   │ Scale from 3 → 8   │
   │ pods to handle load│
   └─────────┬──────────┘
             │
             ▼
CPU: 95% → 80% → 50% → 40%
             │
             ▼
          Traffic drops
             │
   ┌─────────┴──────────┐
   │ Scale from 8 → 3   │
   │ pods to save money │
   └────────────────────┘
```

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2          # Never go below 2
  maxReplicas: 20         # Never go above 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60   # Target 60% average CPU
  - type: Resource
    resource:
      name: memory
      target:
        type: AverageValue
        averageValue: 400Mi
```

HPA checks metrics every 15 seconds. It scales up aggressively (as soon as threshold is exceeded) and scales down conservatively (waits 5 minutes of stability to avoid flapping).

### Vertical Pod Autoscaler (VPA) — Right-Size Resources

VPA adjusts the CPU and memory requests/limits of Pods based on actual usage. If you set `requests: cpu: 1000m` but the app only ever uses `200m`, VPA detects this and recommends (or automatically sets) lower requests, freeing resources for other Pods.

VPA cannot be used with HPA on the same metric. Typically used in "Recommendation" mode — you read its suggestions and apply them manually.

### Cluster Autoscaler — Add/Remove Nodes

HPA adds Pods. But if all nodes are full, new Pods will sit in `Pending` state waiting for capacity. Cluster Autoscaler watches for Pending Pods and asks the cloud provider to add more nodes.

```
Pods Pending → Cluster Autoscaler → Asks AWS/GCP/Azure → New node added
                                                           │
                                                           ▼
                                              Pending Pods scheduled
                                              
Traffic drops → Pods scaled down → Nodes underutilized
             → Cluster Autoscaler → Cordon and drain node → Remove node
```

Cluster Autoscaler also detects underutilized nodes and removes them to save costs.

### KEDA — Event-Driven Autoscaling

KEDA (Kubernetes Event-Driven Autoscaling) extends HPA to scale on custom event sources — not just CPU/memory. It can scale to zero (no Pods when idle) and scale up when events arrive.

Common KEDA scalers:
- **Kafka:** Scale based on consumer group lag. More unprocessed messages = more Pods.
- **RabbitMQ/SQS:** Scale based on queue depth.
- **Cron:** Scale up at 8 AM, scale down at 8 PM.
- **Prometheus:** Scale on any custom Prometheus metric.
- **Azure Service Bus, Google Cloud Pub/Sub, etc.**

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: kafka-consumer-scaler
spec:
  scaleTargetRef:
    name: order-processor
  minReplicaCount: 0          # Scale to ZERO when idle
  maxReplicaCount: 50
  triggers:
  - type: kafka
    metadata:
      bootstrapServers: kafka:9092
      consumerGroup: order-processors
      topic: orders
      lagThreshold: "100"     # 1 Pod per 100 messages of lag
```

With KEDA, your order processor has 0 Pods at 3 AM (zero cost). When orders start coming in at 9 AM, KEDA detects queue depth growing and scales to 50 Pods in seconds.

---

## 13. Helm — The Package Manager for Kubernetes

Kubernetes resources are defined in YAML files. A single microservice might need: a Deployment, a Service, a ConfigMap, a Secret, an Ingress, an HPA — that's 6+ YAML files. A production cluster might have 50 microservices.

Managing 300 YAML files manually is painful. What if you want to deploy the same app to dev, staging, and production with different config? You'd need 900 files with mostly identical content.

**Helm** is the package manager for Kubernetes. It's like npm for Kubernetes. A Helm **Chart** is a package of templated Kubernetes resources. You install a Chart with values specific to your environment.

```
helm install my-release ./my-chart \
  --namespace production \
  --set image.tag=v2.1.0 \
  --set replicaCount=10 \
  --set ingress.host=api.myapp.com
```

This takes your chart templates and renders them with your values, then applies the resulting YAML to Kubernetes. The same chart works for dev (1 replica, `dev.myapp.com`) and production (10 replicas, `api.myapp.com`).

Chart structure:
```
my-chart/
├── Chart.yaml         # Metadata: name, version, description
├── values.yaml        # Default values
├── templates/
│   ├── deployment.yaml  # Templated Deployment
│   ├── service.yaml     # Templated Service
│   ├── ingress.yaml     # Templated Ingress
│   ├── configmap.yaml
│   └── hpa.yaml
└── charts/            # Sub-charts (dependencies)
```

Public charts for popular software (PostgreSQL, Redis, Prometheus, Grafana, etc.) are available on **Artifact Hub** — you install production-ready software in one command.

---

## 14. How etcd Powers Kubernetes (Raft Consensus)

etcd stores ALL cluster state. It must be:
- **Consistent:** Every read returns the latest committed write
- **Available:** Can keep serving despite node failures
- **Fault-tolerant:** Survives minority of nodes dying

etcd uses the **Raft consensus algorithm** to achieve this across a cluster of (typically) 3 or 5 etcd instances.

### Raft in Plain English

Imagine a committee of 5 people that must always agree on decisions. Here's how Raft works:

1. **One leader** is elected. All writes go to the leader.
2. The leader logs the change and sends it to all followers.
3. When a **majority** (3 of 5) acknowledge the change, it's "committed."
4. The leader tells everyone "it's committed," and they all apply it.
5. If the leader dies, followers detect the timeout and **elect a new leader.**

Key property: as long as a majority (quorum) of nodes are alive and can communicate, Raft works. For 5 nodes, 2 can fail. For 3 nodes, 1 can fail.

```
etcd Cluster (3 nodes):

Leader: etcd-0          Follower: etcd-1    Follower: etcd-2
   │                        │                    │
   │ 1. Client writes       │                    │
   │    key=value           │                    │
   │──── AppendEntries ────►│                    │
   │──── AppendEntries ─────────────────────────►│
   │                        │                    │
   │◄─── ACK ───────────────│                    │
   │◄─── ACK ───────────────────────────────────│
   │                        │                    │
   │ 2. Majority ACK        │                    │
   │    → COMMIT            │                    │
   │──── Committed ─────────────────────────────►│
   │──── Committed ─────────►│                   │
   │                         │                   │
   │ 3. Reply OK to client   │                   │
```

This is why etcd clusters have odd numbers (3, 5, 7). You need a clear majority.

---

## 15. How Google Runs at Scale — Borg to Kubernetes

Google runs billions of containers. Their internal system is called **Borg**, developed in 2003. Kubernetes is the open-source, redesigned version of Borg's lessons learned.

Key lessons from Google:

**1. The API should be declarative, not imperative.** Don't say "create 5 containers." Say "I want 5 replicas." The system figures out how to get there and how to stay there.

**2. Labels and selectors are more flexible than hierarchies.** Instead of rigid tree structures, use flat labels (`app=web, env=prod, version=v2`) and selectors to group things. This allows any grouping without changing the object structure.

**3. The reconciliation loop is the right model.** Desired state vs actual state. Controllers constantly reconcile them. This makes the system self-healing by design.

**4. Treat the cluster as a whole, not individual machines.** Don't SSH into servers. Don't patch individual nodes. Drain and replace nodes. Update the cluster version through automation. The cluster is a single logical resource.

**5. Everything is a resource with quota.** CPU, memory, storage, number of Pods — all are tracked and quotaed per namespace (team). This prevents any one team from starving others.

At Google's scale: millions of containers, tens of thousands of machines, multiple Borg clusters per datacenter, multiple datacenters per region. The Borg scheduler makes 10,000+ scheduling decisions per second.

---

## 16. Common Kubernetes Problems and How to Fix Them

### OOMKilled — Out of Memory Killed

The Pod's container used more memory than its `limits.memory`. The Linux kernel's OOM (Out Of Memory) Killer terminated the process. The exit code is `137`.

```bash
kubectl describe pod my-app-xxx
# You'll see:
#   Reason: OOMKilled
#   Exit Code: 137
```

**Fixes:**
1. Increase `limits.memory` — if the app legitimately needs more
2. Find and fix memory leak in the application
3. Enable Java `-XX:MaxRAMPercentage` or Node `--max-old-space-size` to make them respect container limits
4. Use VPA to right-size requests automatically

### CrashLoopBackOff — App Keeps Crashing

The container starts, crashes, Kubernetes restarts it, it crashes again. Kubernetes adds exponential backoff delay (10s, 20s, 40s, 80s...) to avoid thrashing. The status shows `CrashLoopBackOff`.

**Diagnosis:**
```bash
kubectl logs my-app-xxx --previous   # See logs from BEFORE the crash
kubectl describe pod my-app-xxx       # See events and last exit reason
```

**Common causes:**
- Missing environment variable (app fails to read config)
- Can't connect to database on startup (race condition — DB not ready)
- Application bug that causes immediate panic
- Wrong entrypoint command in Dockerfile/Pod spec
- Missing Secret or ConfigMap the app references

**Fix dependency ordering:** Use `initContainers` to wait for dependencies before starting the main container:

```yaml
initContainers:
- name: wait-for-db
  image: busybox
  command: ['sh', '-c', 'until nc -z postgres 5432; do sleep 2; done']
```

### ImagePullBackOff — Can't Pull the Container Image

Kubernetes can't download the container image. Status shows `ImagePullBackOff` or `ErrImagePull`.

```bash
kubectl describe pod my-app-xxx
# Events will show:
#   Failed to pull image "myrepo/myapp:v1.2": 
#   rpc error: code = Unknown desc = failed to pull and unpack image:
#   unexpected status code 401 Unauthorized
```

**Common causes:**
- Image doesn't exist (typo in tag, wrong repo name)
- Image tag doesn't exist (`latest` sometimes drifts)
- Private registry requires authentication (ImagePullSecrets not set)
- Registry is down or unreachable

**Fix for private registry:**
```yaml
spec:
  imagePullSecrets:
  - name: registry-credentials   # Reference to a Secret with Docker auth
  containers:
  - name: my-app
    image: private-registry.example.com/myapp:v1.2
```

### Pending Pods — Not Getting Scheduled

A Pod stays in `Pending` state indefinitely. The Scheduler can't find a suitable node.

**Diagnosis:**
```bash
kubectl describe pod my-app-xxx
# Events section will say WHY it can't schedule
```

**Common reasons:**
- `Insufficient cpu` or `Insufficient memory` — no node has enough free resources
- `node(s) didn't match Pod's node affinity/selector` — nodes don't have required labels
- `node(s) had untolerated taint` — nodes are tainted (e.g., only for GPU workloads)
- Cluster Autoscaler is adding a node (just wait)
- PVC can't be provisioned (storage class issues)

---

## 17. 🤖 AGENT DISCUSSION

**Agent-A (Junior):** I keep seeing people say "containers are not VMs." But they both isolate processes and have their own filesystems. What's actually the fundamental difference?

**Agent-B (Senior):** The fundamental difference is the kernel. A VM runs a COMPLETE operating system — its own kernel, device drivers, system services. The hypervisor virtualizes hardware so each VM thinks it has real hardware. A container shares the HOST kernel. It uses Linux namespaces to create the ILLUSION of isolation, but it's just a process. If I run a container on Linux and exec into it, I'm running code on the host kernel. This is why containers are tiny and fast — no OS to boot. But it also means ALL containers on a host share one kernel version, and a kernel exploit can potentially affect all containers.

**Agent-A:** So if containers share the host kernel, how do Windows containers work? Windows doesn't have Linux namespaces.

**Agent-B:** Great observation. Docker on Windows runs a lightweight Linux VM (using Hyper-V) and runs Linux containers inside that VM. Windows containers (native) exist but are far less common. For production Linux workloads on Windows dev machines, Docker Desktop spins up a tiny Linux VM transparently.

**Agent-A:** What's the practical difference between `CMD` and `ENTRYPOINT` in a Dockerfile? I see both used in examples.

**Agent-B:** Think of `ENTRYPOINT` as "the executable" and `CMD` as "the default arguments." If you set `ENTRYPOINT ["python"]` and `CMD ["app.py"]`, it runs `python app.py`. But if someone runs `docker run myimage another_script.py`, the CMD is OVERRIDDEN and it runs `python another_script.py`. The ENTRYPOINT stays fixed. For simple apps, use `CMD ["python", "app.py"]` — all of it can be overridden. For tools (like `kubectl`), use `ENTRYPOINT ["kubectl"]` so the binary is always the entrypoint and users just pass subcommands.

**Agent-A:** Why does Kubernetes have both Deployments AND ReplicaSets? What's a ReplicaSet?

**Agent-B:** A ReplicaSet ensures N copies of a Pod are running. That's it. A Deployment is a higher-level abstraction that manages ReplicaSets. When you do a rolling update, the Deployment creates a NEW ReplicaSet (with the new image) and scales it up while scaling down the OLD ReplicaSet. Rollback means pointing back to the old ReplicaSet. So Deployments give you history and update strategies ON TOP OF ReplicaSets. You almost never create a ReplicaSet directly — always use a Deployment.

**Agent-A:** I hear people say "stateless apps are easy in Kubernetes, stateful apps are hard." Why?

**Agent-B:** Stateless apps don't care which Pod handles a request. Any Pod is identical. If Pod-3 dies, a new Pod-7 takes over and nobody cares. Load balancers can spray requests across any replica. Stateful apps (databases) have state that lives somewhere specific. A PostgreSQL primary has data. A Redis cluster has different data on different nodes. You can't just kill node-1 and replace it with a fresh pod — you need the same Pod identity, the same persistent disk, the same network name. StatefulSets handle this, but it's much more complex than Deployments.

**Agent-A:** What's the difference between `kubectl apply` and `kubectl create`?

**Agent-B:** `kubectl create` is imperative — "create this thing RIGHT NOW." It fails if the resource already exists. `kubectl apply` is declarative — "make the cluster match this spec." If the resource doesn't exist, it creates it. If it exists, it updates it to match the new spec. `apply` is what you use in production and CI/CD, because you can run it repeatedly and it's idempotent. Think of `create` as a one-time action and `apply` as "make it so."

**Agent-A:** How does a Pod know if it's healthy? What are liveness and readiness probes?

**Agent-B:** Two different questions: "Is the app alive?" and "Is the app ready to receive traffic?"

**Liveness Probe** answers "Is the app alive?" If it fails, Kubernetes RESTARTS the container. Use this for apps that can get into a dead state (deadlock, infinite loop) but don't crash — without a liveness probe, the container would just hang forever.

**Readiness Probe** answers "Is this app ready to receive traffic?" If it fails, the Pod is REMOVED from the Service's endpoint list (no traffic sent to it), but NOT restarted. Use this for startup time (app takes 30s to warm up) or temporary unavailability (circuit breaker open, don't send more requests).

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 15

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

**Agent-A:** What exactly happens when I run `kubectl apply -f deployment.yaml`? Walk me through the full flow.

**Agent-B:** Here's the complete journey:

1. `kubectl` reads the YAML, converts it to JSON, sends HTTP PUT to the API Server
2. API Server authenticates (is this user who they say they are?) and authorizes (are they allowed to create Deployments in this namespace?)
3. API Server validates the schema (are all required fields present? are values valid?)
4. API Server persists the desired state to etcd
5. API Server responds to kubectl with 201 Created
6. The Deployment Controller (in Controller Manager) is watching for Deployment events. It sees the new Deployment.
7. Deployment Controller creates a ReplicaSet object, writes it to API Server (etcd)
8. ReplicaSet Controller sees the new ReplicaSet, creates N Pod objects (just the desired spec), writes them to etcd
9. Scheduler sees unscheduled Pods (no `spec.nodeName`). Evaluates nodes. Picks the best. Updates the Pod object with `spec.nodeName=worker-1`, writes to etcd.
10. kubelet on worker-1 is watching for Pods assigned to its node. Sees the new Pod.
11. kubelet tells containerd to pull the image and start the container.
12. containerd pulls image from registry, starts the container.
13. kubelet reports Pod status back to API Server → etcd. Pod is now Running.

Every step is event-driven. Every component watches etcd for changes. Nobody calls anyone directly.

**Agent-A:** What's a namespace in Kubernetes? Is it the same as a Linux namespace?

**Agent-B:** No, completely different thing despite the same word. Linux namespaces are the kernel isolation mechanism for containers (PID, network, mount namespaces). Kubernetes namespaces are a way to logically partition a cluster into multiple "virtual clusters." Think of them as folders. Team A's resources go in the `team-a` namespace. Team B's resources in `team-b`. They can have the same names (both have a Service called `api`) without conflicting. Access control (RBAC), resource quotas, and NetworkPolicies can be applied per namespace. By default, everything goes in the `default` namespace, which is fine for learning but messy for production.

**Agent-A:** What's RBAC and why do I care about it in Kubernetes?

**Agent-B:** RBAC = Role-Based Access Control. Without it, anyone who can `kubectl` to your cluster can do ANYTHING. With RBAC, you define WHO can do WHAT. A "Role" defines permissions (can read Pods, can create Deployments). A "RoleBinding" grants that Role to a user or service account. You'd have a `developer` role that can deploy to the `staging` namespace but not touch secrets. You'd have a `monitoring` service account that can read Pod metrics but not create or delete anything. In production, following least-privilege is critical — your CI/CD pipeline should only have permissions to update Deployments in specific namespaces, not god-mode access to the entire cluster.

**Agent-A:** When should I use Helm vs just raw YAML files?

**Agent-B:** Raw YAML is fine for small, simple setups — learning, personal projects, one microservice. Use Helm when you have templating needs (different values for dev/staging/prod), when you want to package your app for others to install, or when installing third-party software (postgres, redis, prometheus) where community charts save enormous time. Helm also gives you release history (helm rollback), dependency management, and hooks (run a migration before upgrade). The downside of Helm is added complexity — Helmfile, values hierarchy, chart dependencies. For large orgs, GitOps tools like ArgoCD or Flux pair well with Helm for managing many environments.

**Agent-A:** What's a service mesh like Istio? When do I need one?

**Agent-B:** A service mesh injects a small proxy container (Envoy) into every Pod as a sidecar. All traffic goes through these proxies, giving you: mutual TLS between all services (automatic encryption), detailed telemetry (latency, error rate, request volume between every service pair), traffic control (canary releases at the network level — send 10% of traffic to v2), circuit breaking, and retries. 

You need a service mesh when: you have many microservices and care about security between them, you want fine-grained traffic control, or you need detailed observability. You do NOT need one for simple setups — Istio adds significant complexity and resource overhead. A typical rule: under 10 services, probably don't need it. Over 50 services with security and observability requirements, consider it.

**Agent-A:** How do multi-zone or multi-region Kubernetes deployments work?

**Agent-B:** For multi-zone (different availability zones in one region), a single Kubernetes cluster can span multiple zones. The Cluster Autoscaler adds nodes in multiple zones. Pod topology spread constraints let you say "spread my Pods evenly across all zones." Storage is trickier — EBS volumes are zone-specific, so a StatefulSet Pod must be in the same zone as its volume.

For multi-region (truly separate clusters), you need a multi-cluster strategy. You can't easily span one Kubernetes cluster across regions due to etcd latency (Raft requires fast consensus). Instead, you run separate clusters per region and use tools like KubeFed (Kubernetes Federation), Argo CD (deploy the same app to multiple clusters), or a service mesh like Istio with multi-cluster mode. Your DNS (Route 53, Cloud DNS) does geo-routing to the nearest healthy cluster. This is complex to operate but necessary for global, high-availability services.

**Agent-A:** What's the difference between `requests` and `limits` for CPU and memory?

**Agent-B:** `requests` is what the Scheduler uses. The Scheduler picks a node that has at least this much free. It's the GUARANTEED amount. `limits` is the cap. The container cannot exceed this.

For CPU: if you exceed the limit, the container is **throttled** (slowed down). No crash.
For Memory: if you exceed the limit, the container is **killed** with OOMKilled. This is because memory is not compressible — you can't easily take it back once given.

Best practice: set requests based on average usage (from profiling). Set limits to 2x-3x requests for CPU (allow bursting), but be careful with memory limits — set them high enough that normal operation never hits them. Many orgs set CPU limits = CPU requests to make resource accounting simpler, accepting that burst performance is limited.

**Agent-A:** What's the "Twelve-Factor App" and how does it relate to containers?

**Agent-B:** The Twelve-Factor App is a methodology for building software-as-a-service apps. The most relevant factors for containers are:

- **III. Config — Store config in the environment:** Never hardcode config. Read from environment variables. Kubernetes ConfigMaps and Secrets provide those env vars.
- **IV. Backing services — Treat as attached resources:** Your database, cache, message queue should be connected via URL in config, not hardcoded. Swap them by changing an env var.
- **VI. Processes — Execute the app as stateless processes:** No local disk state. Stateful data goes to backing services. Containers are naturally stateless — their filesystem is ephemeral.
- **VII. Port binding — Export services via port binding:** The app is self-contained and listens on a port. Matches container port model exactly.
- **IX. Disposability — Fast startup and graceful shutdown:** Containers must start fast (Kubernetes needs them ready quickly) and handle SIGTERM gracefully (Kubernetes sends SIGTERM before killing on scale-down).

If your app follows these factors, it's a good citizen in Kubernetes. Legacy apps that write to local disk or require complex initialization are harder to containerize.

**Agent-A:** What does "graceful shutdown" mean in a Kubernetes context?

**Agent-B:** When Kubernetes wants to stop a Pod (scale down, rolling update, node drain), it sends SIGTERM to the container. The app should catch this signal, stop accepting new requests, finish processing in-flight requests, close database connections, and then exit. Kubernetes waits `terminationGracePeriodSeconds` (default 30s) for the process to exit. If it doesn't exit, Kubernetes sends SIGKILL (force kill).

If your app ignores SIGTERM and just keeps running until killed, you get:
- Active requests being dropped (connection reset errors for users)
- Database connections not closed gracefully (connection pool exhaustion)
- Messages being acknowledged but not fully processed

In Python with Flask, you'd use signal handlers. In Node.js, you'd hook into `process.on('SIGTERM', ...)`. In Java Spring Boot, it handles this automatically if you add `server.shutdown=graceful`. This matters enormously at scale — if you're doing 10 rolling updates per day, bad graceful shutdown means dozens of daily errors for users.

**Agent-A:** What's etcd's role if the Kubernetes API Server goes down? Does the cluster stop working?

**Agent-B:** If the API Server goes down, the CLUSTER KEEPS RUNNING. Pods that are already scheduled and running continue to run. kube-proxy keeps routing traffic. The kubelet keeps restarting crashed containers. The applications stay up.

What STOPS working:
- `kubectl` commands (can't reach the API)
- Scheduling new Pods (Scheduler can't write to API Server)
- Self-healing new failures (Controller Manager can't create replacement Pods)
- Scaling and deployments

This is why control plane high availability matters for production. Most managed Kubernetes services (EKS, GKE, AKS) run the control plane in HA mode (multiple API Server instances, 3+ etcd nodes) automatically. But even in HA mode, you design your apps to be resilient to control plane issues.

**Agent-A:** How does Kubernetes handle rolling updates without downtime? What if the new version is broken?

**Agent-B:** Rolling update process:
1. Deployment Controller creates a new ReplicaSet with the new image (initially 0 replicas)
2. It scales up new ReplicaSet by 1 (now 1 new Pod)
3. kubelet starts the new Pod, runs readiness probe
4. Once new Pod is ready (readiness probe passes), it gets added to Service endpoints
5. Scale down old ReplicaSet by 1
6. Repeat until all Pods are new

If the new version's readiness probe keeps failing, the rollout STALLS. Kubernetes won't delete old Pods (which are still serving traffic) because the new ones aren't ready. Your old version keeps running. Traffic keeps flowing. You investigate the new version without an outage.

`kubectl rollout status deployment/my-app` shows progress.
`kubectl rollout undo deployment/my-app` rolls back to the previous version instantly — it just flips which ReplicaSet is the target.

The key insight: readiness probes are your safety valve. If you don't have them, Kubernetes assumes the new Pod is ready the moment the container starts — even if the app needs 30 seconds to warm up or has a bug that takes 5 seconds to manifest. Always implement readiness probes.

---

## 18. 🎯 TOP 10 INTERVIEW QUESTIONS

### Q1: "What is a container and how is it different from a virtual machine?"

**Answer:** A container is a lightweight, isolated process running on a Linux host, using kernel features called namespaces (for isolation) and cgroups (for resource limits). The critical difference from VMs: containers share the host's Linux kernel — they don't run a separate OS. A VM has its own kernel and runs a complete OS via a hypervisor that virtualizes hardware. Practically, this means containers start in milliseconds (no OS boot) and are 10x-100x smaller (MBs vs GBs). VMs provide stronger isolation (hardware-level) and can run different OSes. Modern production environments use BOTH — Kubernetes runs on VMs (for tenant isolation), but packs many containers on each VM (for density).

### Q2: "Explain Kubernetes architecture. What does each component do?"

**Answer:** Kubernetes has a Control Plane and Worker Nodes. Control Plane: (1) API Server — the front door for all cluster operations, REST API that kubectl and other components talk to; (2) etcd — distributed key-value store holding ALL cluster state, uses Raft consensus for consistency across replicas; (3) Scheduler — watches for unscheduled Pods, selects the best node based on resource availability and constraints; (4) Controller Manager — runs control loops that reconcile desired state (from etcd) with actual cluster state. Worker Nodes: (1) kubelet — agent on each node, talks to API Server, ensures assigned Pods are running; (2) kube-proxy — maintains iptables rules for Service networking; (3) Container Runtime — actually runs containers (containerd, CRI-O).

### Q3: "What's the difference between a Deployment, StatefulSet, and DaemonSet?"

**Answer:** Deployment: manages stateless Pods as interchangeable replicas. Any Pod can be created or deleted. Used for web servers, APIs, workers. Gives you rolling updates and rollbacks. StatefulSet: for stateful apps (databases). Gives Pods stable, unique identities (pod-0, pod-1), stable network names, and each Pod gets its own PersistentVolumeClaim. Ordered deployment/scaling. Use for PostgreSQL, Kafka, Elasticsearch. DaemonSet: runs exactly one Pod on every node. Used for infrastructure workloads that need to run on all nodes — log shippers, monitoring agents, network plugins.

### Q4: "How does a Kubernetes Service work? What are the different types?"

**Answer:** A Service provides a stable virtual IP (ClusterIP) and DNS name for a set of Pods. Since Pod IPs change when Pods die and restart, Services give clients a stable endpoint. kube-proxy on each node maintains iptables rules that NAT Service IP → Pod IPs, load balancing across healthy Pods. Types: ClusterIP (default) — only accessible within the cluster; NodePort — opens a port (30000-32767) on every node's real IP, accessible externally but clunky; LoadBalancer — asks cloud provider to provision a real external LB (AWS ELB, etc.) pointing to the NodePort — this is how you expose production services publicly; ExternalName — DNS alias to an external hostname.

### Q5: "Explain the Kubernetes reconciliation loop and why it matters."

**Answer:** The reconciliation loop is the fundamental design pattern of Kubernetes. Every controller constantly compares desired state (what's declared in etcd) against actual state (what's actually running). If they differ, the controller takes action to reconcile them. Example: Deployment Controller wants 3 replicas, sees only 2 running — creates a new Pod. Sees 4 running (somehow) — deletes one. This makes Kubernetes self-healing by design. You declare intent ("I want 3 replicas"), and the system continuously enforces it. If a node dies taking a Pod with it, the controller detects the discrepancy and schedules a replacement — automatically, without human intervention. It also means Kubernetes is eventually consistent — desired and actual state converge over time.

### Q6: "How would you scale a Kubernetes application? What types of autoscaling exist?"

**Answer:** Three levels: (1) HPA (Horizontal Pod Autoscaler) — adds/removes Pod replicas based on CPU, memory, or custom metrics. Checks every 15s, scales up fast, scales down slowly (5 min wait). Use for stateless services. (2) VPA (Vertical Pod Autoscaler) — right-sizes resource requests/limits based on actual usage. Mostly used in recommendation mode. Can't be combined with HPA on same metric. (3) Cluster Autoscaler — adds/removes nodes when Pods are Pending (no capacity) or nodes are underutilized. Works with cloud provider APIs. KEDA extends HPA for event-driven scaling (queue depth, Kafka lag, cron) and supports scaling to zero.

### Q7: "What happens when a pod is OOMKilled? How would you troubleshoot it?"

**Answer:** OOMKilled means the container exceeded its `limits.memory`. The Linux kernel OOM Killer terminated it. Exit code 137. Steps to troubleshoot: (1) `kubectl describe pod <name>` — see OOMKilled in Last State reason and the exit code; (2) `kubectl top pod <name>` — see current memory usage; (3) Check application metrics/logs for memory growth pattern (leak vs legitimate load); (4) Solutions: increase `limits.memory` if the app legitimately needs more, fix memory leak in code, configure JVM or Node.js to respect container memory limits (-XX:MaxRAMPercentage=75 for Java), use VPA recommendations to right-size, implement memory profiling to find leak.

### Q8: "What is Helm and why is it used?"

**Answer:** Helm is the package manager for Kubernetes. A Helm Chart is a collection of templated Kubernetes YAML files with configurable values. It solves three problems: (1) Templating — same chart deploys to dev (1 replica, test.myapp.com) and prod (20 replicas, myapp.com) with different values files; (2) Release management — `helm list` shows installed releases, `helm rollback` reverts to a previous version, `helm diff` shows what will change; (3) Dependency management — your app chart can depend on a PostgreSQL chart, installed automatically. Artifact Hub provides community charts for common software. Helm is especially valuable in GitOps workflows where ArgoCD or Flux apply Helm charts to environments.

### Q9: "How does Kubernetes networking work? How do two pods communicate?"

**Answer:** Kubernetes mandates a flat network model: every Pod gets a unique IP, every Pod can reach every other Pod without NAT. This is implemented by CNI plugins (Calico, Flannel, Cilium). When Pod A (172.16.1.5) on Node 1 sends a packet to Pod B (172.16.2.8) on Node 2: (1) packet leaves Pod A via virtual ethernet (veth) pair; (2) hits the node's bridge interface; (3) CNI plugin's routing decides it needs to go to Node 2 (Calico uses BGP, Flannel uses VXLAN tunneling); (4) packet arrives at Node 2's network stack; (5) node's bridge routes to Pod B's veth; (6) Pod B receives it. DNS in Kubernetes (CoreDNS) lets services find each other by name: `postgres.default.svc.cluster.local` resolves to the Service's ClusterIP.

### Q10: "What is the difference between liveness and readiness probes? Why do they matter for zero-downtime deployments?"

**Answer:** Liveness probe asks "Is the app alive?" — failure triggers a container restart. Use for detecting hung/deadlocked processes that don't crash but stop working. Readiness probe asks "Is this app ready for traffic?" — failure removes the Pod from Service endpoints but does NOT restart it. During rolling updates, readiness probes are critical for zero downtime. When Kubernetes deploys a new Pod, it waits for the readiness probe to pass before adding it to the Service and before removing an old Pod. If your new version has a bug that makes the readiness probe fail, the rollout stalls — old Pods keep serving traffic, new broken Pods never receive real traffic. Without readiness probes, Kubernetes would route traffic to new Pods immediately at startup, before the app is actually ready, causing errors. They're the safety mechanism that makes zero-downtime deployments reliable rather than just theoretically possible.

---

*Chapter 41 complete. Next: Chapter 42 — Service Meshes and Observability*
