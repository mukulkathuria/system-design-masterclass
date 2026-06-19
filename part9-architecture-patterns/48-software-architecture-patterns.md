# Chapter 48: Software Architecture Patterns
## The Blueprint of How Systems Are Built

---

> "Architecture is the decisions that are hard to change later." — Ralph Johnson

---

## What Is Software Architecture?

Imagine you are building a house. Before you pour a single drop of concrete or hammer a single nail, an architect draws blueprints. These blueprints decide where the walls go, where the pipes run, how electricity flows from room to room. You cannot move a load-bearing wall cheaply after the house is built.

Software architecture is the same idea. It is the set of high-level decisions about how your code is organized — how the pieces relate to each other, which pieces can talk to which other pieces, and what the rules of communication are.

Get the architecture right and your codebase stays manageable for years. Get it wrong and you end up with what engineers call a "big ball of mud" — a system where everything is connected to everything else, and touching any part risks breaking all other parts.

This chapter covers five major architectural patterns that shape how modern software systems are built:

1. Layered (N-Tier) Architecture
2. Hexagonal Architecture (Ports and Adapters)
3. Clean Architecture (Uncle Bob's vision)
4. Domain-Driven Design (DDD)
5. Architecture Decision Records (ADRs)

---

## PART 1: Layered (N-Tier) Architecture

### The Analogy: A Restaurant Kitchen

Think of a restaurant. When you sit at a table and order food, a very specific chain of events happens:

1. A **waiter** (Presentation Layer) takes your order and brings it to the kitchen
2. A **chef** (Business Logic Layer) prepares the food according to recipes
3. A **pantry worker** (Data Access Layer) retrieves ingredients from storage

The waiter does not go into the pantry. The chef does not speak directly to customers. Each role has a specific responsibility and communicates only with the role adjacent to it.

Layered architecture works the same way.

### The Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT (Browser / Mobile)                 │
└─────────────────────────────┬───────────────────────────────┘
                              │ HTTP Request
                              ▼
┌─────────────────────────────────────────────────────────────┐
│               PRESENTATION LAYER (Layer 1)                   │
│                                                              │
│   Controllers   │   Views/Templates   │   API Endpoints      │
│                                                              │
│  "Handles HTTP, validates input, formats response"           │
│  "Knows nothing about databases or business rules"           │
└─────────────────────────────┬───────────────────────────────┘
                              │ Calls service methods
                              ▼
┌─────────────────────────────────────────────────────────────┐
│             BUSINESS LOGIC LAYER (Layer 2)                   │
│                                                              │
│   Services   │   Domain Logic   │   Workflow Orchestration   │
│                                                              │
│  "Applies business rules: 'can't order more than 10 items'"  │
│  "Knows nothing about HTTP or SQL"                           │
└─────────────────────────────┬───────────────────────────────┘
                              │ Calls repository methods
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              DATA ACCESS LAYER (Layer 3)                     │
│                                                              │
│   Repositories   │   DAOs   │   ORM Models                   │
│                                                              │
│  "Talks to the database, translates SQL to objects"          │
│  "Knows nothing about HTTP or business rules"                │
└─────────────────────────────┬───────────────────────────────┘
                              │ SQL / NoSQL queries
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    DATABASE (Layer 4)                        │
│                                                              │
│         PostgreSQL │ MySQL │ MongoDB │ Redis                 │
└─────────────────────────────────────────────────────────────┘
```

### How a Request Flows Through Layers

Let's trace a real request: "User wants to view their order history"

```
Step 1: Browser sends GET /api/orders?userId=42

Step 2: OrderController (Presentation Layer)
        - Extracts userId=42 from query params
        - Validates the user is authenticated
        - Calls orderService.getOrderHistory(42)

Step 3: OrderService (Business Logic Layer)
        - Checks if user has permission to view orders
        - Applies pagination rules (max 50 orders per page)
        - Calls orderRepository.findByUserId(42)

Step 4: OrderRepository (Data Access Layer)
        - Builds SQL: SELECT * FROM orders WHERE user_id = 42
        - Executes query against database
        - Maps rows to Order objects
        - Returns List<Order> to service

Step 5: Response bubbles back up:
        Repository → Service → Controller → HTTP Response → Browser
```

### Code Structure Example

```
src/
├── presentation/
│   ├── controllers/
│   │   └── OrderController.java
│   └── dtos/
│       └── OrderResponseDto.java
├── business/
│   ├── services/
│   │   └── OrderService.java
│   └── models/
│       └── Order.java
├── dataaccess/
│   ├── repositories/
│   │   └── OrderRepository.java
│   └── entities/
│       └── OrderEntity.java
└── database/
    └── DatabaseConfig.java
```

### Pros and Cons

```
┌────────────────────────────────┬────────────────────────────────────┐
│             PROS               │               CONS                 │
├────────────────────────────────┼────────────────────────────────────┤
│ Easy to understand             │ Every request traverses all layers │
│ Clear separation of concerns   │ Performance overhead (extra calls) │
│ Well-known, all devs know it   │ "Lasagna architecture" — changes   │
│ Easy to onboard new devs       │ require touching every layer       │
│ Works well for CRUD apps       │ Business logic can leak into       │
│ Easy to test each layer        │ controllers or repositories        │
│ Strong tooling support         │ Layers become "pass-through"       │
│ Works with most frameworks     │ — no real logic, just delegation   │
└────────────────────────────────┴────────────────────────────────────┘
```

### The "Lasagna Architecture" Problem

Here is the most common failure mode. You add a new field `deliveryDate` to an order:

1. Add column to database
2. Update `OrderEntity` (Data Access Layer)
3. Update `OrderRepository` query (Data Access Layer)
4. Update `Order` domain model (Business Layer)
5. Update `OrderService` to handle it (Business Layer)
6. Update `OrderResponseDto` (Presentation Layer)
7. Update `OrderController` to return it (Presentation Layer)

Seven files changed for one new field. Now multiply this by hundreds of features. That's lasagna — so many layers that a simple change touches everything.

### When to Use Layered Architecture

- **Most CRUD web applications** — blogs, admin dashboards, internal tools
- **Teams new to software design** — the pattern is universally understood
- **Small to medium applications** — where the overhead of complex patterns isn't justified
- **Enterprise applications** following well-established Java/Spring or .NET conventions

---

## PART 2: Hexagonal Architecture (Ports and Adapters)

### The Analogy: A USB Hub

Think of your laptop. It has a core (the CPU, memory, operating system). Around the core are USB ports. You can plug in a keyboard, a mouse, a hard drive, a phone — the core doesn't care. Each device uses the same port interface. 

Now imagine you want to switch from a USB keyboard to a Bluetooth keyboard. You just unplug one and connect the other. The core of the laptop doesn't change at all.

Hexagonal Architecture does exactly this for software. Your business logic is the core (the CPU). Ports are the interfaces defining what the core needs. Adapters are the pluggable implementations (REST controller, database, email service).

### The Architecture Diagram

```
                    OUTSIDE WORLD
                         │
          ┌──────────────┼──────────────┐
          │              │              │
    REST API        CLI Tool        Test Suite
   (Adapter)       (Adapter)        (Adapter)
          │              │              │
          └──────────────┼──────────────┘
                         │
                  [Inbound Port]
                  (Use Case Interface)
                         │
          ┌──────────────────────────────────────────┐
          │                                          │
          │         DOMAIN / HEXAGON CORE            │
          │                                          │
          │    Business Logic lives here.             │
          │    NO imports from Spring/Django.         │
          │    NO imports from JDBC/SQLAlchemy.       │
          │    NO imports from HTTP libraries.        │
          │                                          │
          │    Pure Java/Python/Go — nothing else.   │
          │                                          │
          └──────────────────────────────────────────┘
                         │
                 [Outbound Port]
                 (Repository Interface)
                         │
          ┌──────────────┼──────────────┐
          │              │              │
     PostgreSQL      MongoDB         In-Memory
      Adapter         Adapter        Adapter
     (for prod)     (optional)      (for tests)
          │              │              │
          └──────────────┼──────────────┘
                         │
                    DATABASE WORLD
```

### The Hexagonal Shape Explained

The "hexagon" is just a shape that emphasizes "this thing has many sides where different adapters can plug in." You could draw it as a circle. The hexagonal shape is just visual convention. Each side of the hexagon is a port.

```
                        [Test Runner]
                             │
            [REST API] ─────┤├──── [CLI]
                        ╔═══╧═╗
                        ║     ║
          [Kafka] ──────╢ APP ╟──── [gRPC]
                        ║CORE ║
          [Database] ───╢     ╟──── [Email]
                        ╚═══╤═╝
            [Cache] ────────┤├──── [S3]
                             │
                        [Message Queue]
```

### Ports: What Are They Exactly?

A port is an **interface** (a contract, a specification of what methods exist). There are two kinds:

**Inbound Ports (Primary Ports)** — How the outside world drives your application
```java
// This is an inbound port — a use case interface
// The outside world (REST, CLI, tests) calls these methods
public interface PlaceOrderUseCase {
    OrderId placeOrder(PlaceOrderCommand command);
}

public interface CancelOrderUseCase {
    void cancelOrder(OrderId orderId, String reason);
}
```

**Outbound Ports (Secondary Ports)** — What your application needs from the outside world
```java
// This is an outbound port — what the domain needs from persistence
// The domain calls these, database adapters implement them
public interface OrderRepository {
    void save(Order order);
    Optional<Order> findById(OrderId id);
    List<Order> findByCustomerId(CustomerId customerId);
}

// Another outbound port — what the domain needs from email
public interface NotificationService {
    void notifyOrderPlaced(Order order, Customer customer);
}
```

### Adapters: The Implementations

**Primary (Inbound) Adapter — REST Controller:**
```java
// This adapter "drives" the application — it calls inbound ports
@RestController
public class OrderController {
    
    private final PlaceOrderUseCase placeOrderUseCase;
    
    @PostMapping("/orders")
    public ResponseEntity<OrderResponse> placeOrder(@RequestBody OrderRequest request) {
        // Transform HTTP request into a domain command
        PlaceOrderCommand command = new PlaceOrderCommand(
            CustomerId.of(request.getCustomerId()),
            request.getItems().stream()
                .map(item -> new OrderItem(ProductId.of(item.getProductId()), item.getQuantity()))
                .collect(toList())
        );
        
        // Call the inbound port (business logic)
        OrderId orderId = placeOrderUseCase.placeOrder(command);
        
        // Transform domain response into HTTP response
        return ResponseEntity.created(URI.create("/orders/" + orderId.getValue()))
                             .body(new OrderResponse(orderId.getValue()));
    }
}
```

**Secondary (Outbound) Adapter — PostgreSQL Repository:**
```java
// This adapter "is driven by" the application — it implements outbound ports
@Repository
public class PostgresOrderRepository implements OrderRepository {
    
    private final JdbcTemplate jdbc;
    
    @Override
    public void save(Order order) {
        jdbc.update(
            "INSERT INTO orders (id, customer_id, total_amount, status) VALUES (?, ?, ?, ?)",
            order.getId().getValue(),
            order.getCustomerId().getValue(),
            order.getTotalAmount().getAmount(),
            order.getStatus().name()
        );
    }
    
    @Override
    public Optional<Order> findById(OrderId id) {
        List<Order> results = jdbc.query(
            "SELECT * FROM orders WHERE id = ?",
            new OrderRowMapper(),
            id.getValue()
        );
        return results.isEmpty() ? Optional.empty() : Optional.of(results.get(0));
    }
}
```

**Secondary (Outbound) Adapter — In-Memory (for tests!):**
```java
// THIS IS THE MAGIC OF HEXAGONAL ARCHITECTURE
// You can test ALL business logic without a real database
public class InMemoryOrderRepository implements OrderRepository {
    
    private final Map<OrderId, Order> store = new HashMap<>();
    
    @Override
    public void save(Order order) {
        store.put(order.getId(), order);
    }
    
    @Override
    public Optional<Order> findById(OrderId id) {
        return Optional.ofNullable(store.get(id));
    }
}

// Your test — no database, no Spring context, runs in milliseconds
class PlaceOrderTest {
    @Test
    void customerCannotOrderMoreThan10Items() {
        // Use in-memory adapters — instant, no setup
        OrderRepository repo = new InMemoryOrderRepository();
        NotificationService notifications = new InMemoryNotificationService();
        PlaceOrderUseCase useCase = new PlaceOrderService(repo, notifications);
        
        PlaceOrderCommand tooManyItems = PlaceOrderCommand.with(11_items);
        
        assertThrows(MaxItemsExceededException.class, 
            () -> useCase.placeOrder(tooManyItems));
    }
}
```

### The Revolutionary Benefit: Database Swaps

Imagine you built an app with MongoDB. Two years later, the business decides to switch to PostgreSQL for reporting needs. In layered architecture, this is catastrophic — MongoDB-specific queries and data models bleed through layers.

In hexagonal architecture:
1. Your domain (core business logic) never imported MongoDB
2. You just wrote a new `PostgresOrderRepository` that implements `OrderRepository`
3. You updated your dependency injection configuration
4. Done. Zero changes to business logic.

### Primary vs Secondary Adapters

```
┌─────────────────────────────────────────────────────────────────┐
│  PRIMARY ADAPTERS (Inbound)     │  SECONDARY ADAPTERS (Outbound)│
│  "Driving the application"      │  "Driven by the application"  │
├─────────────────────────────────┼───────────────────────────────┤
│  REST API Controller            │  PostgreSQL Repository         │
│  GraphQL Resolver               │  MongoDB Repository            │
│  CLI Command Handler            │  Redis Cache Adapter           │
│  gRPC Service Endpoint          │  SendGrid Email Adapter        │
│  Message Consumer (Kafka)       │  Stripe Payment Adapter        │
│  Scheduled Job Runner           │  S3 File Storage Adapter       │
│  WebSocket Handler              │  Twilio SMS Adapter            │
└─────────────────────────────────┴───────────────────────────────┘
```

### Famous Advocates

**Alistair Cockburn** invented this pattern in 2005. His key insight: "Allow an application to equally be driven by users, programs, automated tests or batch scripts, and to be developed and tested in isolation from its eventual run-time devices and databases."

**Tom Hombergs** wrote the book "Get Your Hands Dirty on Clean Architecture" which provides the most practical guide to implementing this in Java/Spring Boot. His main contribution: making Cockburn's abstract ideas concrete for working developers.

### Pros and Cons

```
┌──────────────────────────────────┬──────────────────────────────────┐
│             PROS                 │               CONS               │
├──────────────────────────────────┼──────────────────────────────────┤
│ Business logic has zero deps     │ More code (interfaces everywhere) │
│ Can test without database        │ Steeper learning curve           │
│ Swap infrastructure easily       │ Can feel over-engineered for     │
│ Framework-independent core       │ small CRUD apps                  │
│ Domain logic is pure & clean     │ Team must understand the pattern │
│ Fast unit tests (no DB needed)   │ More files, more indirection     │
│ Easy to add new adapters         │ Harder to trace request flow     │
└──────────────────────────────────┴──────────────────────────────────┘
```

---

## PART 3: Clean Architecture (Uncle Bob)

### The Analogy: Onion Rings

Uncle Bob (Robert C. Martin) published Clean Architecture in 2017. Imagine an onion. The inner rings contain the most stable, most valuable code. The outer rings contain the most volatile, most infrastructure-specific code. Dependencies always point inward — outer rings depend on inner rings, never the reverse.

### The Dependency Rule (The Most Important Rule)

> "Source code dependencies can only point inward."

This means: code in an inner circle cannot know anything about code in an outer circle. This is the one rule that, if followed, gives you all the benefits of clean architecture.

### The Four Rings Diagram

```
                ┌──────────────────────────────────────────────────┐
                │          FRAMEWORKS & DRIVERS (Ring 4)           │
                │                                                  │
                │  Web Framework │ Database │ UI │ External APIs   │
                │                                                  │
                │   ┌──────────────────────────────────────────┐   │
                │   │     INTERFACE ADAPTERS (Ring 3)          │   │
                │   │                                          │   │
                │   │  Controllers │ Presenters │ Gateways     │   │
                │   │                                          │   │
                │   │   ┌──────────────────────────────────┐   │   │
                │   │   │       USE CASES (Ring 2)         │   │   │
                │   │   │                                  │   │   │
                │   │   │  Application Business Rules      │   │   │
                │   │   │  "PlaceOrder", "CancelOrder"     │   │   │
                │   │   │                                  │   │   │
                │   │   │   ┌──────────────────────────┐   │   │   │
                │   │   │   │    ENTITIES (Ring 1)     │   │   │   │
                │   │   │   │                          │   │   │   │
                │   │   │   │  Enterprise Business     │   │   │   │
                │   │   │   │  Rules & Objects         │   │   │   │
                │   │   │   │  Order, Customer,        │   │   │   │
                │   │   │   │  Product, Money          │   │   │   │
                │   │   │   └──────────────────────────┘   │   │   │
                │   │   └──────────────────────────────────┘   │   │
                │   └──────────────────────────────────────────┘   │
                └──────────────────────────────────────────────────┘

                        Dependencies →→→→ inward only
```

### Each Ring Explained

**Ring 1 — Entities (Enterprise Business Rules)**

These are the most stable things in your system. They encode the core business rules that would exist even if you had no software at all. They change only when the fundamental business rules change.

```java
// Entity — pure business object, no framework dependencies
public class Order {
    private final OrderId id;
    private final CustomerId customerId;
    private final List<OrderItem> items;
    private OrderStatus status;
    
    // Business rule: order total is calculated, not stored
    public Money calculateTotal() {
        return items.stream()
            .map(item -> item.getPrice().multiply(item.getQuantity()))
            .reduce(Money.ZERO, Money::add);
    }
    
    // Business rule: can only cancel pending orders
    public void cancel(String reason) {
        if (this.status != OrderStatus.PENDING) {
            throw new IllegalStateException("Cannot cancel a " + status + " order");
        }
        this.status = OrderStatus.CANCELLED;
        // Register domain event
        this.events.add(new OrderCancelledEvent(id, reason));
    }
}
```

**Ring 2 — Use Cases (Application Business Rules)**

Use cases contain application-specific business rules. They orchestrate the flow of data to and from entities.

```java
// Use case — orchestrates entities, calls repositories
public class PlaceOrderUseCase {
    
    private final OrderRepository orderRepository;
    private final CustomerRepository customerRepository;
    private final InventoryService inventoryService;
    
    public OrderId execute(PlaceOrderCommand command) {
        // 1. Load entities
        Customer customer = customerRepository.findById(command.getCustomerId())
            .orElseThrow(() -> new CustomerNotFoundException(command.getCustomerId()));
        
        // 2. Apply business rules
        if (!customer.isEligibleToOrder()) {
            throw new CustomerNotEligibleException(customer.getId());
        }
        
        // 3. Check inventory (calls outbound port)
        inventoryService.checkAvailability(command.getItems());
        
        // 4. Create the aggregate
        Order order = Order.create(customer.getId(), command.getItems());
        
        // 5. Persist
        orderRepository.save(order);
        
        return order.getId();
    }
}
```

**Ring 3 — Interface Adapters**

These adapt data from the format most convenient for use cases and entities, to the format most convenient for external agencies (databases, web, etc.).

```java
// Controller — in ring 3, adapts HTTP to use case input
public class OrderController {
    
    private final PlaceOrderUseCase placeOrderUseCase;
    
    public ResponseEntity<OrderResponse> placeOrder(OrderRequest httpRequest) {
        // Adapt: HTTP request → use case command
        PlaceOrderCommand command = OrderRequestMapper.toCommand(httpRequest);
        
        // Call use case (inner ring)
        OrderId orderId = placeOrderUseCase.execute(command);
        
        // Adapt: use case result → HTTP response
        return ResponseEntity.ok(new OrderResponse(orderId.getValue()));
    }
}
```

**Ring 4 — Frameworks and Drivers**

This is where all the details live. The web framework, the database, external tools. This ring is where you write the least important code — even though frameworks feel essential, Uncle Bob argues they are a detail.

### Screaming Architecture

Uncle Bob coined the term "screaming architecture." He argues: when you look at the top-level directory of a project, it should scream what the system does, not what framework it uses.

**Bad (Framework-Screaming) — you cannot tell what the app does:**
```
src/
├── controllers/
├── models/
├── views/
├── migrations/
└── config/
```

**Good (Use-Case-Screaming) — immediately obvious what the app does:**
```
src/
├── orders/
│   ├── PlaceOrderUseCase.java
│   ├── CancelOrderUseCase.java
│   └── GetOrderHistoryUseCase.java
├── payments/
│   ├── ProcessPaymentUseCase.java
│   └── RefundPaymentUseCase.java
├── inventory/
│   ├── ReserveInventoryUseCase.java
│   └── ReleaseInventoryUseCase.java
└── customers/
    ├── RegisterCustomerUseCase.java
    └── UpdateCustomerProfileUseCase.java
```

### Clean Architecture vs Hexagonal Architecture

These are very similar patterns that arrived at the same destination from different directions:

```
┌─────────────────────────────────────┬──────────────────────────────────────┐
│       HEXAGONAL ARCHITECTURE        │         CLEAN ARCHITECTURE           │
├─────────────────────────────────────┼──────────────────────────────────────┤
│ Ports and Adapters metaphor         │ Concentric rings metaphor            │
│ Invented by Cockburn (2005)         │ Invented by Uncle Bob (2012)         │
│ Focus on testability                │ Focus on dependency direction        │
│ Explicit port/adapter vocabulary    │ Explicit entity/use-case vocabulary  │
│ "Primary" and "secondary" adapters  │ "Interface adapters" ring            │
│ Less prescriptive about ring count  │ Prescribes exactly 4 rings           │
│ Popular in DDD communities          │ Popular in Java enterprise world     │
│ Tom Hombergs (practical guide)      │ "Clean Architecture" book (Uncle Bob)│
└─────────────────────────────────────┴──────────────────────────────────────┘
```

The key difference: Hexagonal is more about the mechanism (ports/adapters), Clean Architecture is more about the rule (dependencies point inward). In practice, a well-implemented hexagonal system IS a clean architecture system.

### Common Criticism of Clean Architecture

- **Over-engineering for CRUD**: If your app is mostly "read from DB, return JSON," the ceremony of entities → use cases → adapters → controllers adds four files where one would do
- **Too many layers of indirection**: Junior developers find it hard to trace where things happen
- **Mapping overhead**: You must write mapper code between every ring boundary (HTTP DTO → Command → Domain → Entity → DB Row), which is tedious
- **Framework fights it**: Spring, Django, Rails — these frameworks push you toward a layered architecture. Going hexagonal/clean requires fighting the framework's natural tendencies

---

## PART 4: Domain-Driven Design (DDD)

### The Analogy: Speaking the Same Language as Your Client

Imagine you are building a hospital system. The doctors say "patient admission." The billing team says "account registration." The insurance team says "beneficiary enrollment." They are all talking about the same human being arriving at the hospital, but using completely different words.

Now imagine your code. You have a `User` table. But in the doctor's module, it's a `Patient`. In billing, it's an `Account`. In insurance, it's a `Beneficiary`. If you use one generic `User` class everywhere, it becomes bloated with fields that matter in some contexts and not others.

Domain-Driven Design (DDD) says: the solution is to carve up your system into **Bounded Contexts**, where each context has its own model, its own vocabulary, its own `User`.

### 4.1 Ubiquitous Language

DDD's first and most important idea: every person who touches a project — developers, business analysts, product managers, domain experts — must use the **exact same words** when discussing the system.

If business people say "Reservation" and developers say "Booking," that mismatch creates cognitive overhead and bugs. When a business person says "cancel the reservation," a developer who uses "Booking" in code has to mentally translate.

```
Business says:    "When an Order is shipped, notify the Customer"
Code should say:  orderService.shipOrder(orderId)  →  notifyCustomer(order.getCustomer())
NOT:              orderService.updateStatus(id, "SENT")  →  sendEmail(row.getUserId())
```

### 4.2 Strategic DDD: The Big Picture

Strategic DDD is about drawing the map of your entire business. It answers: where are the boundaries? How do the pieces relate?

### Bounded Contexts

A Bounded Context is a boundary within which a particular model is defined and applicable. Outside this boundary, the same term can mean something completely different.

```
E-COMMERCE SYSTEM — Multiple Bounded Contexts

┌───────────────────────────────────────────────────────────────────────┐
│                        E-COMMERCE PLATFORM                            │
│                                                                       │
│   ┌──────────────────┐    ┌──────────────────┐    ┌────────────────┐ │
│   │  ORDER MANAGEMENT│    │    SHIPPING      │    │    BILLING     │ │
│   │     CONTEXT      │    │    CONTEXT       │    │    CONTEXT     │ │
│   │                  │    │                  │    │                │ │
│   │ "Order" means:   │    │ "Order" means:   │    │ "Order" means: │ │
│   │ - Customer info  │    │ - Delivery addr  │    │ - Invoice data │ │
│   │ - Items selected │    │ - Package weight │    │ - Tax amounts  │ │
│   │ - Payment method │    │ - Carrier choice │    │ - Payment ref  │ │
│   │ - Discount codes │    │ - Tracking num   │    │ - Due dates    │ │
│   │                  │    │                  │    │                │ │
│   │ Customer = buyer │    │ Customer = recip │    │ Customer = acct│ │
│   └──────────────────┘    └──────────────────┘    └────────────────┘ │
│                                                                       │
│   ┌──────────────────┐    ┌──────────────────┐                       │
│   │   INVENTORY      │    │    CATALOG       │                       │
│   │    CONTEXT       │    │    CONTEXT       │                       │
│   │                  │    │                  │                       │
│   │ "Product" means: │    │ "Product" means: │                       │
│   │ - SKU            │    │ - Name, photos   │                       │
│   │ - Quantity       │    │ - Description    │                       │
│   │ - Location       │    │ - Categories     │                       │
│   │ - Reorder point  │    │ - SEO metadata   │                       │
│   └──────────────────┘    └──────────────────┘                       │
└───────────────────────────────────────────────────────────────────────┘
```

### Context Map: How Bounded Contexts Relate

A Context Map shows the relationships between bounded contexts. It is one of the most valuable diagrams you can draw for a large system.

```
Context Map — E-Commerce Platform

  [CATALOG] ──────── Open Host Service ────────────► [ORDER MANAGEMENT]
                     (published product API)

  [ORDER MANAGEMENT] ── Customer/Supplier ──────────► [SHIPPING]
                        (orders produces events,
                         shipping consumes them)

  [ORDER MANAGEMENT] ── Anti-Corruption Layer ──────► [PAYMENT GATEWAY]
                        (ACL translates Stripe's
                         model to our domain model)

  [ORDER MANAGEMENT] ── Conformist ────────────────► [BILLING]
                        (billing conforms to
                         order's model)

  [INVENTORY] ────── Shared Kernel ────────────────── [CATALOG]
                     (ProductId is shared between
                      both contexts)
```

### Context Mapping Patterns in Detail

**1. Shared Kernel — Two teams share a small subset of the model**

Both teams must agree on changes to the shared code. Use sparingly — it creates coupling.

```
Use case: Inventory and Catalog both need ProductId.
They agree to share a tiny library: product-ids.jar
Any change to ProductId requires both teams to agree.
```

**2. Customer-Supplier — Upstream produces, downstream consumes**

The upstream team (supplier) produces data/APIs. The downstream team (customer) uses them. The supplier considers the customer's needs.

```
Order Management (upstream/supplier)
    Publishes: OrderPlacedEvent, OrderShippedEvent
    
Shipping (downstream/customer)  
    Consumes: OrderPlacedEvent to start shipment preparation
    Has influence over what Order Management publishes
```

**3. Conformist — Downstream just copies the upstream model**

The upstream team doesn't care about the downstream's needs. Downstream just accepts the upstream model as-is, even if it's not ideal.

```
A legacy ERP system publishes data in its own format.
Your new microservice just uses that format directly.
You don't have power to change the ERP's model.
```

**4. Anti-Corruption Layer (ACL) — The most important pattern**

When you must integrate with an external system whose model is very different from yours, you build a translation layer. This prevents the external system's model from "corrupting" your domain model.

```
Your domain: Order, Customer, Money, ProductId
Stripe's model: Charge, PaymentIntent, Amount (in cents), StripeProductId

Without ACL:
    Your domain code uses Stripe objects directly
    → Stripe concepts leak into your business logic
    → Switching payment providers requires changing business logic

With ACL:
    StripePaymentAdapter.charge(order) {
        // Translate YOUR domain to Stripe's model
        PaymentIntent intent = stripe.paymentIntents.create({
            amount: order.getTotal().toCents(),     // translate Money → cents
            currency: order.getTotal().getCurrency().toLowerCase(),
            customer: stripeCustomerMap.get(order.getCustomerId())
        });
        // Translate Stripe's result back to YOUR domain
        return new PaymentResult(intent.getId(), PaymentStatus.SUCCESS);
    }
```

**5. Open Host Service — Upstream provides a well-documented API**

The upstream team publishes a stable, well-documented API that multiple downstream teams use.

```
Identity & Authentication Context publishes:
    POST /auth/validate-token
    GET /users/{id}/permissions
    
Used by: Order, Billing, Shipping contexts (they just call the API)
```

**6. Published Language — A shared formal language everyone understands**

Like Open Host Service but goes further — defines a formal language (like a JSON schema, Protobuf definition, or event schema) that anyone can understand.

```
OrderPlacedEvent schema (published language):
{
  "eventType": "ORDER_PLACED",
  "version": "1.0",
  "orderId": "string",
  "customerId": "string",
  "items": [
    {"productId": "string", "quantity": "integer", "unitPrice": "decimal"}
  ],
  "totalAmount": "decimal",
  "currency": "string",
  "placedAt": "ISO-8601 timestamp"
}
```

### 4.3 Tactical DDD: Building Blocks

Strategic DDD draws the map. Tactical DDD gives you the construction tools to build within each bounded context.

### Aggregates

An Aggregate is a cluster of related objects treated as a single unit for data changes. It is the most important tactical DDD concept.

The key rules:
1. Aggregates have a **root** — the only object accessible from outside
2. Everything inside the aggregate lives and dies together
3. Outside objects can only hold references to the root, never to internal objects
4. All changes to the aggregate go through the root

```
ORDER AGGREGATE

    ┌─────────────────────────────────────────────┐
    │              Order (AGGREGATE ROOT)          │
    │                                             │
    │  orderId: OrderId                           │
    │  customerId: CustomerId                     │
    │  status: OrderStatus                        │
    │  shippingAddress: Address (Value Object)    │
    │                                             │
    │  ┌─────────────────────────────────────┐   │
    │  │      OrderItem (Entity)              │   │
    │  │  orderItemId: OrderItemId            │   │
    │  │  productId: ProductId                │   │
    │  │  quantity: int                       │   │
    │  │  unitPrice: Money (Value Object)     │   │
    │  └─────────────────────────────────────┘   │
    │  ┌─────────────────────────────────────┐   │
    │  │      OrderItem (Entity)              │   │
    │  │  (another item)                      │   │
    │  └─────────────────────────────────────┘   │
    └─────────────────────────────────────────────┘

RULES:
- To add an item: order.addItem(productId, quantity, price)  ← through root
- To remove an item: order.removeItem(orderItemId)  ← through root
- Cannot call: orderItem.setQuantity(5) directly from outside  ← VIOLATION
```

### Entities

An Entity is an object defined by its **identity** (a unique ID), not by its attributes. Two entities with the same ID are the same entity, even if all other attributes differ.

```java
// Entity — identity matters
public class Order {
    private final OrderId id;   // THE identity
    private OrderStatus status; // this can change, order is still same order
    
    // Two orders are equal if they have the same ID
    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Order)) return false;
        return this.id.equals(((Order) obj).id);
    }
}

// Even though status changed from PENDING to SHIPPED,
// it is still the same Order entity (same orderId)
```

### Value Objects

A Value Object is an object defined by its **attributes**, not by an identity. Two value objects with the same attributes are identical. They are **immutable** — to "change" one, you create a new one.

```java
// Value Object — no ID, defined by value, immutable
public final class Money {
    private final BigDecimal amount;
    private final Currency currency;
    
    public Money(BigDecimal amount, Currency currency) {
        this.amount = amount;
        this.currency = currency;
    }
    
    // No setters — immutable
    // To "add" money, create a new Money object
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new CurrencyMismatchException();
        }
        return new Money(this.amount.add(other.amount), this.currency);
    }
    
    // Two Money objects are equal if same amount AND same currency
    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Money)) return false;
        Money other = (Money) obj;
        return this.amount.equals(other.amount) && this.currency.equals(other.currency);
    }
}

// Examples of Value Objects: Money, Address, DateRange, Coordinates, PhoneNumber, Email
// Examples of Entities: Order, Customer, Product, User
```

### Domain Events

A Domain Event represents something that happened in the domain. It is always named in past tense. It is immutable (it happened — you can't change the past).

```java
// Domain Events — something happened
public class OrderPlacedEvent {
    private final OrderId orderId;
    private final CustomerId customerId;
    private final Money totalAmount;
    private final Instant occurredAt;
    
    // Immutable — all fields set in constructor, no setters
}

public class PaymentFailedEvent {
    private final OrderId orderId;
    private final String failureReason;
    private final Instant occurredAt;
}

// The Order aggregate raises events as things happen
public class Order {
    private final List<DomainEvent> events = new ArrayList<>();
    
    public void place() {
        // ... business logic ...
        this.events.add(new OrderPlacedEvent(this.id, this.customerId, this.calculateTotal()));
    }
}

// After saving the aggregate, publish the events
orderRepository.save(order);
eventPublisher.publish(order.getDomainEvents());
```

### Repositories

A Repository is an abstraction for retrieving and storing aggregates. It looks like a collection — you `add`, `find`, `remove`. All persistence details are hidden.

```java
// Repository interface — in the domain
public interface OrderRepository {
    void save(Order order);              // add or update
    Optional<Order> findById(OrderId id);
    List<Order> findPendingOrders();    // domain-meaningful query
}

// Repository implementation — in infrastructure (outside domain)
public class JpaOrderRepository implements OrderRepository {
    // JPA-specific implementation details hidden here
}
```

### Domain Services

Operations that don't naturally belong to any single entity or value object go into a Domain Service.

```java
// Domain Service — an operation that spans multiple aggregates
public class TransferFundsService {
    
    // transferring funds involves TWO accounts — doesn't belong to either
    public void transfer(AccountId from, AccountId to, Money amount) {
        Account source = accountRepository.findById(from).orElseThrow();
        Account destination = accountRepository.findById(to).orElseThrow();
        
        source.debit(amount);
        destination.credit(amount);
        
        accountRepository.save(source);
        accountRepository.save(destination);
    }
}
```

### Event Storming: Finding Bounded Contexts

Event Storming is a workshop technique invented by Alberto Brandolini. You put all stakeholders in a room with sticky notes on a long wall and:

1. **Orange stickies**: Domain Events ("OrderPlaced", "PaymentFailed", "OrderShipped")
2. **Blue stickies**: Commands that trigger events ("PlaceOrder", "ProcessPayment")
3. **Yellow stickies**: Actors/people who issue commands ("Customer", "Warehouse Worker")
4. **Green stickies**: Read models/views needed ("Order History Page", "Inventory Dashboard")
5. **Purple stickies**: External systems ("Stripe", "FedEx")

After mapping the entire flow, patterns emerge — clusters of tightly related events reveal bounded contexts.

```
Event Storming Output Example:

[Customer] → PlaceOrder → [OrderPlaced] → StartInventoryCheck → [InventoryReserved]
                                                               → [InsufficientStock]
[OrderPlaced] → ProcessPayment → [PaymentAuthorized]
                               → [PaymentDeclined]
[PaymentAuthorized] + [InventoryReserved] → ShipOrder → [OrderShipped]

PATTERN: OrderPlaced, PaymentAuthorized, PaymentDeclined cluster together
         → This is the "Payment" bounded context

PATTERN: InventoryReserved, InsufficientStock, StockReplenished cluster together
         → This is the "Inventory" bounded context
```

### DDD in Microservices

The ideal alignment: **one microservice = one bounded context**. Each microservice owns its domain model, its database, its vocabulary.

In practice, this gets messy:
- Bounded contexts can be larger than a single service wants to be
- Teams disagree on where context boundaries lie
- Shared data (like CustomerID) bleeds across contexts
- Legacy systems don't fit neatly into bounded contexts

Shopify's approach: they decomposed their Rails monolith into "domain-oriented modules" (not separate services, but separate Ruby modules with strict boundaries). Each module has its own database tables, its own models, and teams cannot reach into another module's database.

### DDD Full Picture Diagram

```
STRATEGIC DDD
│
├── Ubiquitous Language ──────── Common vocabulary per context
│
├── Bounded Contexts ──────────── Explicit model boundaries
│   ├── Order Management Context
│   ├── Inventory Context
│   ├── Billing Context
│   └── Shipping Context
│
└── Context Map ───────────────── How contexts relate
    ├── Shared Kernel
    ├── Customer/Supplier
    ├── Conformist
    ├── Anti-Corruption Layer
    ├── Open Host Service
    └── Published Language

TACTICAL DDD (within each Bounded Context)
│
├── Aggregates ─────────────────── Units of consistency
│   └── Aggregate Root ─────────── External reference point
│
├── Entities ───────────────────── Identity-based objects
│
├── Value Objects ──────────────── Attribute-based, immutable
│
├── Domain Events ──────────────── Past-tense happenings
│
├── Repositories ───────────────── Collection-like persistence
│
└── Domain Services ────────────── Cross-entity operations
```

---

## PART 5: Architecture Decision Records (ADRs)

### The Analogy: The Archaeology Problem

Imagine joining a project six months after the main architecture decisions were made. The codebase uses Kafka for messaging. You ask a teammate: "Why Kafka and not RabbitMQ?" They shrug. The original developers left. You find a Slack message from months ago that says "we decided to use Kafka" — but no context, no alternatives considered, no reasoning.

Six months later, you need to add a simple queue for sending emails. Should you use Kafka (already running) or add RabbitMQ (simpler for this use case)? You have no idea why Kafka was chosen in the first place. Maybe it was necessary. Maybe it was just the tech lead's preference.

Architecture Decision Records solve this. They capture the **why** behind decisions, not just the **what**.

### What Is an ADR?

An Architecture Decision Record is a short document — typically one page — that captures one important architectural decision. It includes:

- **The context**: What situation prompted this decision?
- **The alternatives considered**: What other options were evaluated?
- **The decision made**: What was chosen?
- **The consequences**: What are the trade-offs and implications?

### Standard ADR Template

```markdown
# ADR-0042: Use PostgreSQL Over MongoDB for User Data

Date: 2024-01-15
Status: Accepted
Deciders: Sarah Chen (Tech Lead), Marcus Webb (Architect), Team

## Context

We need to choose a database for storing user profiles and authentication data.
Our user data has:
- Highly relational structure (users → roles → permissions → resources)
- Strong consistency requirements (permissions must never be stale)
- Complex queries across relationships
- ~500K users at launch, expected 5M in 3 years

Two options were seriously considered: PostgreSQL and MongoDB.

## Decision

We will use **PostgreSQL** for user data.

## Alternatives Considered

### Option A: MongoDB (Rejected)
- Pro: Flexible schema (easy to add user attributes later)
- Pro: Team has recent experience with MongoDB
- Pro: Natural fit if user data is denormalized documents
- Con: No ACID transactions across collections
- Con: Joins are expensive and awkward in MongoDB
- Con: Our data is inherently relational (roles, permissions)
- Con: Consistency guarantees are weaker

### Option B: PostgreSQL (Chosen)
- Pro: Full ACID transactions (critical for permissions data)
- Pro: Excellent support for complex joins across relationships
- Pro: JSONB columns give us document-like flexibility where needed
- Pro: Battle-tested at scale (used by Shopify, Instagram)
- Con: Schema migrations require more discipline
- Con: Less flexible for unstructured user preferences data
  (Mitigated: we will use JSONB columns for the preferences blob)

## Consequences

**Positive:**
- Strong consistency for all permission checks
- Efficient queries across user-role-permission relationships
- Industry-standard tooling (pgAdmin, pg_dump, read replicas)

**Negative:**
- Schema changes require planned migrations (more overhead)
- We need to define schema upfront rather than evolving freely

**Neutral:**
- Team will need a short learning period for PostgreSQL-specific features
- We will use JSONB for the user preferences field to maintain flexibility

## References
- [Why PostgreSQL for Relational Data](https://www.postgresql.org/about/)
- [Shopify's database architecture](https://engineering.shopify.com)
```

### ADR Status Lifecycle

```
                              ┌─────────┐
                              │PROPOSED │  (someone wrote it, awaiting review)
                              └────┬────┘
                                   │  Team reviews and agrees
                                   ▼
                              ┌─────────┐
                              │ACCEPTED │  (the decision is in effect)
                              └────┬────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
                    ▼              ▼              ▼
             ┌──────────┐  ┌───────────┐  ┌───────────┐
             │DEPRECATED│  │SUPERSEDED │  │  REJECTED  │
             │(no longer│  │(replaced  │  │(proposed   │
             │ applies) │  │ by newer  │  │ but voted  │
             └──────────┘  │   ADR)    │  │  against)  │
                           └───────────┘  └───────────┘
                                │
                          References the
                          new ADR number
```

### When to Write an ADR

Not every decision needs an ADR. Write one when:

```
Write an ADR when:
├── The decision is HARD TO REVERSE
│   (choosing a database, picking a messaging system)
│
├── The decision affects MULTIPLE TEAMS
│   (API contract, shared event schema, auth mechanism)
│
├── There are SIGNIFICANT TRADE-OFFS
│   (performance vs consistency, simplicity vs flexibility)
│
├── You expect FUTURE DISAGREEMENT
│   ("Why do we do it this way?" questions you'll get later)
│
└── The decision involves COST or RISK
    (vendor lock-in, security implications, expensive migrations)

Do NOT write an ADR for:
├── Implementation details (which class to name what)
├── Easily reversible decisions (library version upgrade)
└── Obvious choices with no real alternatives
```

### Where to Store ADRs

```
Best practice: in the repository, near the code it affects

your-project/
├── src/
├── tests/
└── docs/
    └── adr/
        ├── 0001-use-postgresql-for-user-data.md
        ├── 0002-use-kafka-for-event-streaming.md
        ├── 0003-adopt-hexagonal-architecture.md
        ├── 0004-use-jwt-for-authentication.md
        └── 0005-replace-kafka-with-sqs-for-email-queue.md  (supersedes 0002 partially)
```

Keeping ADRs in the repo means:
- They are version-controlled alongside the code they document
- They show up in code review (PRs can include ADRs for new decisions)
- Developers see them while working in the codebase
- They are automatically included in disaster recovery

### ADR Tooling

**adr-tools** (command-line tool):
```bash
# Install
brew install adr-tools

# Initialize in your project
adr init docs/adr

# Create a new ADR
adr new "Use PostgreSQL over MongoDB for user data"
# Creates: docs/adr/0001-use-postgresql-over-mongodb-for-user-data.md

# Supersede an old ADR
adr new -s 2 "Use SQS for simple email queues instead of Kafka"
# Marks ADR-0002 as Superseded, creates ADR-0006

# List all ADRs
adr list
```

### Building an ADR Culture

The hardest part of ADRs is getting a team to actually write them. Strategies that work:

1. **Make the first few yourself** — lead by example, don't wait for a team vote
2. **Include ADR review in PR template** — "Does this PR introduce an architecture decision? If yes, add an ADR"
3. **Reference ADRs in code comments** — `// See ADR-0023: why we use optimistic locking here`
4. **Review ADRs in architecture meetings** — make decisions visible
5. **Never punish revisited decisions** — ADRs are for learning, not blame
6. **Keep ADRs short** — one page is ideal, three pages is max

### Technical Debt Documentation Using ADRs

ADRs can also document intentional technical debt:

```markdown
# ADR-0031: Temporary Direct Database Access in Reporting Module

Date: 2024-03-20
Status: Accepted (Technical Debt)
Review Date: 2024-09-20

## Context

The reporting module needs complex cross-aggregate queries that would require
multiple API calls if done through proper service boundaries. With the current
delivery deadline (2024-04-01), we cannot implement the proper event-sourced
reporting store.

## Decision

Temporarily allow the reporting module to read directly from the orders database
(read-only, using a separate read replica).

## Consequences

**Technical Debt Created:**
- Reporting is now coupled to order's database schema
- Schema changes in orders must be coordinated with reporting team
- This violates our microservices boundary principles

**Mitigation Plan:**
- By 2024-09-20: Build a proper read model fed by domain events
- Create tracking ticket: TECH-4521

## Why Not the Proper Solution Now?

Proper solution requires 3 sprints. We have 1 sprint before launch.
This debt is documented, bounded, and has a specific review date.
```

---

## Pattern Comparison: When to Use Which

```
┌───────────────────┬──────────────────────┬────────────────────────────────┐
│     PATTERN       │    BEST FOR          │         AVOID WHEN             │
├───────────────────┼──────────────────────┼────────────────────────────────┤
│ Layered (N-Tier)  │ CRUD web apps        │ Complex domain logic           │
│                   │ Small teams          │ Frequent infra changes         │
│                   │ Standard enterprise  │ Need for high testability      │
├───────────────────┼──────────────────────┼────────────────────────────────┤
│ Hexagonal         │ Complex business     │ Simple CRUD apps               │
│ (Ports/Adapters)  │ Multiple data stores │ Small/junior teams             │
│                   │ High testability     │ Short-lived projects           │
│                   │ Long-lived systems   │                                │
├───────────────────┼──────────────────────┼────────────────────────────────┤
│ Clean             │ Enterprise systems   │ Prototypes/MVPs                │
│ Architecture      │ Large teams          │ Simple services                │
│                   │ Long maintenance     │ Tight deadlines                │
│                   │ horizon              │                                │
├───────────────────┼──────────────────────┼────────────────────────────────┤
│ DDD               │ Complex domains      │ Simple CRUD domains            │
│                   │ Large teams/orgs     │ Teams without domain experts   │
│                   │ Microservices        │ Early-stage startups           │
│                   │ decomposition        │ (domain not understood yet)    │
├───────────────────┼──────────────────────┼────────────────────────────────┤
│ ADRs              │ ALWAYS useful        │ Never skip when decision is    │
│                   │ Every project        │ hard to reverse                │
└───────────────────┴──────────────────────┴────────────────────────────────┘
```

---

## 🤖 AGENT DISCUSSION

*Agent-A is a junior developer who just joined the team. Agent-B is a senior engineer with 15 years of experience. They are having a real conversation about these patterns.*

---

**Agent-A:** I keep seeing "hexagonal architecture" and "clean architecture" mentioned in job descriptions. Are they the same thing?

**Agent-B:** Almost the same thing, different packaging. Alistair Cockburn invented hexagonal around 2005 and called it "ports and adapters." Uncle Bob published Clean Architecture in 2012 and called the same idea "concentric dependency rings." Both have the same core principle: your business logic should not know anything about databases, frameworks, or HTTP.

**Agent-A:** But if they're the same, why do people care which one you call it?

**Agent-B:** Vocabulary. In hexagonal, you talk about "ports" and "adapters." In clean architecture, you talk about "entities," "use cases," and "interface adapters." These vocabularies attract different communities. Hexagonal is popular in DDD circles and functional programming communities. Clean architecture is very popular in Java and .NET enterprise world.

**Agent-A:** When I look at a layered architecture codebase — controllers, services, repositories — it seems pretty clean. Why do people criticize it?

**Agent-B:** Look carefully. In a typical Spring Boot layered app, what does `OrderService` import? It imports `OrderRepository` (a Spring Data interface), probably uses `@Transactional` (a Spring annotation), maybe uses JPA entity classes directly. Your "business logic" layer now depends on Spring, JPA, and database-specific code. Try writing a test for `OrderService` without starting a Spring context. You can't — it's glued to the framework.

**Agent-A:** Okay that makes sense. But for a simple blog — posts, comments, authors — do I really need hexagonal architecture?

**Agent-B:** Absolutely not. For a simple blog, layered architecture is the correct choice. A pattern is a tool, not a religion. Over-engineering is as bad as under-engineering. Apply hexagonal/clean when you have complex domain logic that you want to protect from infrastructure changes. For a blog, your "domain" is essentially CRUD — use the simple tool.

**Agent-A:** I've heard people say DDD is overkill. Is it?

**Agent-B:** DDD's strategic patterns — bounded contexts, context maps — are never overkill for a system of any real complexity. They help you draw the right boundaries. But DDD's tactical patterns — aggregates, value objects, domain events — can be overkill if your domain is actually simple. You don't need a `Money` value object if your entire system deals with only one currency and no currency math.

**Agent-A:** What's a "bounded context" in plain English?

**Agent-B:** It's a box around a part of your system where a specific vocabulary and model applies. Think of it like countries. "Money" in the US means dollars. "Money" in Japan means yen. Each country has its own meaning. You need a "currency exchange" when crossing the border. A bounded context is your "country" — inside it, all words have specific, agreed-upon meanings. "Order" in the shipping context means something different than "Order" in the billing context, even though they refer to the same business transaction.

**Agent-A:** How does DDD relate to microservices? People say "one microservice per bounded context" — is that a rule?

**Agent-B:** It's an ideal, not a rule. The ideal is that each microservice owns one bounded context, has its own database, and communicates via published events or APIs. In practice, bounded contexts can be too large for one service, or teams split contexts for operational reasons. The real value is using DDD to find where to draw the microservice boundaries — look for where the vocabulary changes, where teams have different meanings for the same word. That's your context boundary, and probably a good service boundary too.

**Agent-A:** What's an Anti-Corruption Layer and when do I actually need one?

**Agent-B:** You need one every time you integrate with a system whose model is alien to yours. The classic example is a legacy system. Imagine you're building a new e-commerce platform but must integrate with a 20-year-old ERP system that has concepts like "ACCT_REF_NO" and "INV_HDR_ID." Without an ACL, those concepts bleed into your beautiful domain model. With an ACL, you write a translation layer: "when we need a CustomerAccount, call the ERP with ACCT_REF_NO, get back the response, and translate it to our Customer domain object." Now your domain is protected.

**Agent-A:** I've seen projects where nobody writes ADRs and the codebase has lots of confusing decisions. How do I convince my team to start?

**Agent-B:** Don't try to change the whole team at once. Write the first three yourself. Pick three decisions that were already made and document them retroactively. After two weeks, when a new junior joins and asks "why are we using Kafka?" — point them to ADR-0002. When they see the value instantly, the team buys in. Then add it to the PR template: "Does this change require an ADR?" It becomes a habit within a month.

**Agent-A:** What should be the first thing I document in an ADR? The decision itself?

**Agent-B:** No — the context. The context is the most important part and the most commonly skipped. Without context, a future developer reading "use PostgreSQL" doesn't know if the decision was forced by existing infrastructure, by the team's skill set, by query complexity requirements, or by the architect's personal preference. Context tells them whether the decision might need revisiting when circumstances change.

**Agent-A:** How big should aggregates be in DDD?

**Agent-B:** As small as possible while still maintaining consistency. This is the hardest tactical DDD question. The rule of thumb is: an aggregate represents the boundary of a business transaction. Whatever needs to be consistent in a single database transaction belongs in one aggregate. Order and its OrderItems must be consistent together — you can't have an Order with no items — so they're in one aggregate. But an Order and a Customer are separate aggregates — their consistency is independent.

**Agent-A:** What are Domain Events and why do people keep talking about them?

**Agent-B:** A Domain Event is a record of something that happened in your domain. "OrderPlaced," "PaymentFailed," "CustomerRegistered." They are past-tense, immutable facts. Why do people love them? Because they decouple things beautifully. When an order is placed, the Order aggregate publishes an `OrderPlacedEvent`. The Shipping context listens for that event and starts preparing the shipment. The Billing context listens and creates an invoice. Neither the Order aggregate nor the Shipping service knows about each other. You can add a new reaction to `OrderPlacedEvent` — say, send a confirmation email — without touching any existing code.

**Agent-A:** What's the difference between an Entity and a Value Object? I keep confusing them.

**Agent-B:** Ask yourself: does this thing have an identity separate from its attributes? A customer has an ID — Customer #42 is the same person whether they change their name, address, or email. That's an Entity. But a money amount — $10 USD — is defined entirely by its value. There's no "Money #42." Two $10 USD objects are completely interchangeable. That's a Value Object. Practical test: would two instances with identical attributes be the same thing? If yes, Value Object. If no (because of ID), Entity.

**Agent-A:** When does "screaming architecture" apply? Is it just about folder structure?

**Agent-B:** Mostly folder structure, but it has a deeper philosophical point. When your top-level folders say `controllers/`, `models/`, `views/`, you are shouting "we use MVC!" — not "we are an order management system." The architecture tells you about the framework, not the business problem. Uncle Bob's point: frameworks should be plugins, not the center of your universe. When the architecture screams "OrderPlacement," "PaymentProcessing," "InventoryManagement" — now a new team member understands the business in five seconds.

**Agent-A:** Is there a pattern that combines DDD with hexagonal architecture?

**Agent-B:** Yes, and it's the most common production-ready pattern in serious Java/Kotlin/Scala shops. Use DDD for strategic design (where are your bounded contexts?) and for tactical design within each context (aggregates, entities, value objects, domain events). Then use hexagonal architecture to protect that domain model from infrastructure (REST adapters, database adapters, message queue adapters). Your domain is the hexagon's core. Your ports are the repository and use-case interfaces. Your adapters are Spring MVC controllers and JPA implementations. It's a beautiful combination.

**Agent-A:** What's the difference between a Domain Service and an Application Service?

**Agent-B:** Great question that trips up a lot of people. A Domain Service contains domain logic — it enforces business rules, it operates on domain objects, it lives in the domain layer. Example: `MoneyTransferService` that enforces "you can't transfer more than your balance" — that's a business rule. An Application Service (or Use Case in clean architecture) orchestrates — it loads aggregates from repositories, calls domain services, publishes domain events, and handles transactions. Example: `TransferFundsUseCase` that loads accounts, calls `MoneyTransferService`, saves accounts, publishes `FundsTransferredEvent`. The application service is the conductor; the domain service is a musician playing a specific instrument.

**Agent-A:** How do you handle shared data between bounded contexts? Like every context needs customer information.

**Agent-B:** This is one of the most practically painful aspects of DDD. There are several approaches. First, don't share — each context has its own copy of the customer data it needs. The Order context has "CustomerId + email for notifications." The Billing context has "CustomerId + billing address + payment method." When the customer updates their address, a `CustomerAddressUpdatedEvent` propagates to all contexts. Second option: a shared kernel — but be careful, this couples the teams. Third: accept eventual consistency. The Billing context's customer address might be slightly stale until the event propagates. For most business data, that's fine. For critical financial data, it's not.

**Agent-A:** I've read that Shopify uses DDD — can you explain how?

**Agent-B:** Shopify spent years decomposing their massive Rails monolith. Rather than break it into separate microservices immediately, they introduced "Domain Modules" within the monolith — what Martin Fowler calls a "Modular Monolith." Each module maps to a bounded context: `Orders`, `Products`, `Payments`, `Fulfillment`, `Billing`. Each module has its own directory, its own ActiveRecord models, and strict rules: module A cannot call module B's internal code. They must use published interfaces. Each module eventually got its own database tables. This gave them DDD's boundary benefits without the operational complexity of microservices. Only after modules proved stable did they extract some as separate services.

**Agent-A:** What if I write an ADR and then later the decision turns out to be wrong?

**Agent-B:** Perfect — that's exactly what ADRs are designed for. You write a new ADR documenting the new decision, mark it as superseding the old one, and in the context section you explain what changed — what new information you have, what constraint changed, what you learned. The old ADR stays in the repo, marked "Superseded by ADR-0031." Now you have a history of your decision-making process and why things changed. This is invaluable when auditors, new team members, or future architects ask "why did you switch from X to Y?"

**Agent-A:** Last question — if I could only implement ONE thing from this entire chapter starting tomorrow, what would it be?

**Agent-B:** ADRs. No contest. You can adopt any architecture pattern gradually over months. But decisions are being made right now — today — in your project, and unless you capture them, their context is lost forever. Start writing ADRs for the decisions your team makes this week. Within a month, you'll have a living document that explains why your system is the way it is. That single habit will prevent more pain than any architectural pattern.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

### Q1: What is the Dependency Rule in Clean Architecture and why does it matter?

**Answer:** The Dependency Rule states that source code dependencies can only point inward — toward higher-level policies and away from infrastructure details. Outer rings (frameworks, databases, UI) can depend on inner rings (use cases, entities), but never the reverse. This matters because it means your most important code — the business logic — has zero dependencies on infrastructure. You can swap your database, change your web framework, or add a new interface (CLI, gRPC, message queue) without touching business logic. Without this rule, business logic becomes entangled with framework code, making testing painful (you need a full Spring context to test a simple business rule) and infrastructure changes costly.

---

### Q2: What is the difference between a Port and an Adapter in Hexagonal Architecture?

**Answer:** A Port is an interface — a contract that defines what the application needs or what it offers. An inbound port is a use-case interface that defines what operations the application supports (e.g., `PlaceOrderUseCase`). An outbound port defines what the application needs from the outside world (e.g., `OrderRepository`). An Adapter is an implementation of a port that connects to a specific technology. A REST controller is an inbound adapter that translates HTTP into use-case calls. A JPA repository implementation is an outbound adapter that translates repository calls into SQL. The key insight: you can have multiple adapters for the same port — a PostgreSQL adapter and an in-memory adapter both implementing `OrderRepository`, letting you test business logic without a database.

---

### Q3: What is a Bounded Context in DDD and how do you find the boundaries?

**Answer:** A Bounded Context is an explicit boundary within which a particular domain model is defined and applicable. Within the boundary, all terms have precise meanings. Outside the boundary, the same words may mean different things. For example, "Customer" in an Order Management context is a buyer with payment preferences. In a Shipping context, "Customer" is a recipient with a delivery address. Finding boundaries requires domain expertise and collaborative workshops. The most effective technique is Event Storming: gather all stakeholders, map all domain events on a timeline, then look for where the vocabulary changes, where different teams have different understandings of the same concept, or where the team structure naturally divides. Those inflection points are your context boundaries. Conway's Law applies here: your context boundaries often mirror your organizational structure.

---

### Q4: What is an Aggregate in DDD, and what makes a good Aggregate Root?

**Answer:** An Aggregate is a cluster of related domain objects (entities and value objects) that form a consistency boundary. All changes to the cluster go through a single entry point: the Aggregate Root. A good Aggregate Root is the object that makes the most sense as the external identity — the thing other contexts reference. For an Order system, `Order` is the root because external systems reference orders by OrderId. They never reference individual `OrderItem` objects directly. The Aggregate Root enforces invariants (business rules) for the entire cluster. A good aggregate should be as small as possible while maintaining consistency: if two objects must always be consistent with each other in a single transaction, they belong in the same aggregate. If their consistency can be eventual (updated asynchronously), they belong in separate aggregates. Common mistake: making aggregates too large, causing lock contention and performance problems.

---

### Q5: What is the Anti-Corruption Layer (ACL) pattern and when should you use it?

**Answer:** The Anti-Corruption Layer is a translation layer between two bounded contexts (or between your system and an external system) that prevents one context's model from corrupting the other's. Without an ACL, when you integrate with an external payment system, its concepts (PaymentIntent, Charge, StripeCustomerId) bleed into your domain model. Your business logic starts using Stripe-specific types. When you switch payment providers, you must change your business logic. With an ACL, you write translation code that converts your domain objects to Stripe's format for calls, and converts Stripe's response back to your domain objects. Your business logic stays clean. Use an ACL whenever you integrate with a legacy system whose model is structurally different from yours, or whenever you integrate with an external vendor system that you don't control and might change.

---

### Q6: What is the difference between a Domain Event and an Application Event?

**Answer:** A Domain Event represents something meaningful that happened in the business domain — it captures a business fact. "OrderPlaced," "PaymentFailed," "CustomerRegistered" are domain events. They are named in past tense, immutable, and are part of the domain layer (the business logic's vocabulary). An Application Event (sometimes called an Integration Event) is used for cross-context or cross-service communication. It's a technical concern for propagating information between systems. A Domain Event might be raised within an aggregate, then translated into an Application Event (often a different structure, often including more data) to be published over a message broker like Kafka. The distinction matters because Domain Events carry the business vocabulary and belong to the domain model, while Application Events carry the integration vocabulary and belong to the infrastructure layer.

---

### Q7: How would you explain the difference between Entities and Value Objects to someone new?

**Answer:** Ask a simple question: does this concept have a meaningful life story independent of its current attribute values? An Order does — Order #42 starts as Pending, becomes Processing, then Shipped, then Delivered. At each stage, it's still Order #42. Identity persists through attribute changes. That's an Entity. Now consider Money: $10 USD. There is no "Money #42." One $10 USD bill is identical to any other $10 USD bill. Money is defined entirely by its value (amount + currency). Two Money objects with the same amount and currency are interchangeable. There's no meaningful identity. That's a Value Object. Value Objects should be immutable — "adding" money means creating a new Money object, not modifying the existing one. This makes them safe to share and easy to reason about.

---

### Q8: What is Event Storming and what problems does it solve?

**Answer:** Event Storming is a collaborative workshop technique invented by Alberto Brandolini for rapidly exploring complex business domains. It gathers developers, domain experts, product managers, and other stakeholders around a wall covered with sticky notes. Orange sticky notes represent domain events (past-tense business facts). Blue stickies represent commands. Yellow stickies represent actors. The team collaboratively maps the entire business process in a few hours — something that would take months of traditional requirements gathering. It solves several problems: it surfaces hidden domain complexity that developers don't know about, it reveals inconsistencies in how different stakeholders understand the business, it exposes pain points and bottlenecks, and — most importantly for architecture — it reveals natural clustering of events that maps to Bounded Context boundaries. After an Event Storming session, you have a shared understanding of the domain AND a draft context map that shows where your service boundaries should be.

---

### Q9: You're joining a team that has no ADRs and 3 years of accumulated "mystery decisions." How do you improve the situation without rewriting history?

**Answer:** Start by accepting that retroactive ADRs are better than nothing. Pick five to ten of the most confusing decisions in the codebase — the ones that every new person asks about — and write ADRs for them retroactively. Use git blame, old Slack messages, commit messages, and conversations with long-tenured team members to reconstruct the context. These become your "foundational ADRs" and immediately reduce onboarding time. For new decisions, add an ADR checkbox to your PR template: "Does this change introduce an architectural decision that is hard to reverse? If yes, create an ADR before merging." Enforce it gently — not as a blocker but as a team norm. Within three months, you'll have a small but growing library of documented decisions. Reference ADRs in code comments when you use something non-obvious: `// See ADR-0023 for why we use optimistic locking here.` This creates discoverability — developers encounter the reference while reading code and can find the full rationale.

---

### Q10: If you had to choose between Layered Architecture, Hexagonal Architecture, and Clean Architecture for a new project, how would you decide?

**Answer:** The decision framework: First, assess domain complexity. Is the business logic genuinely complex, with many rules that evolve independently of infrastructure? If yes, lean toward hexagonal or clean architecture. If it's mostly CRUD with thin business logic, layered architecture is perfectly appropriate. Second, assess team size and experience. A team of three experienced engineers can adopt hexagonal cleanly. A team of fifteen with varied experience might produce inconsistent hexagonal code and be better served by the more universally-known layered approach. Third, assess longevity. A five-year core system with multiple integrations benefits enormously from hexagonal's ability to swap adapters. A one-year internal tool probably doesn't. Fourth, consider testability requirements. If you need fast, comprehensive unit tests without a database, hexagonal architecture's in-memory adapters are invaluable. For my own projects: I use layered architecture for simple services with under five use cases. I use hexagonal architecture for services with complex business logic or multiple integration points. I apply DDD strategic patterns to any system involving more than one team — regardless of which internal architecture pattern I choose.

---

*End of Chapter 48: Software Architecture Patterns*

---

**Key Takeaways:**

1. Layered architecture is well-understood, works for CRUD apps, but couples business logic to infrastructure
2. Hexagonal architecture puts domain at the center, making it testable and infrastructure-independent
3. Clean Architecture formalizes the dependency rule: dependencies always point inward
4. DDD provides strategic tools (bounded contexts, context maps) for large systems and tactical tools (aggregates, entities, value objects) for building within those contexts
5. ADRs are the simplest, highest-leverage practice you can adopt — start writing them today

**Further Reading:**
- "Domain-Driven Design" by Eric Evans (the "Blue Book")
- "Implementing Domain-Driven Design" by Vaughn Vernon (the "Red Book")
- "Get Your Hands Dirty on Clean Architecture" by Tom Hombergs
- "Clean Architecture" by Robert C. Martin
- Alistair Cockburn's original Hexagonal Architecture article (alistair.cockburn.us)
- Alberto Brandolini's Event Storming book (eventstorming.com)
