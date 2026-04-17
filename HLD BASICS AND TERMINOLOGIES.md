
#### **CLIENT / NETWORK BASICS
- [ ] Client–Server Architecture (MUST DO)
- [ ] IP Address (MUST DO)
- [ ] DNS (MUST DO)
- [ ] Proxy / Reverse Proxy (MUST DO)
- [ ] Latency (MUST DO)
- [ ] HTTP / HTTPS (MUST DO)

#### **API LAYER
- [ ] APIs (MUST DO)
- [ ] REST API (MUST DO)
- [ ] GraphQL (LEARN)

#### **DATABASE BASICS
- [ ] Databases – fundamentals (MUST DO)
- [ ] SQL vs NoSQL (MUST DO)
- [ ] Database Indexing (MUST DO)
- [ ] Replication (MUST DO)
- [ ] Sharding (MUST DO)
- [ ] Vertical Partitioning (LEARN)
- [ ] Denormalization (LEARN)

#### **SCALING
- [ ] Vertical Scaling (MUST DO)
- [ ] Horizontal Scaling (MUST DO)
- [ ] Load Balancers (MUST DO)

#### **CACHING & PERFORMANCE
- [ ] Caching (MUST DO)
- [ ] CDN (MUST DO)
- [ ] Blob Storage (LEARN)

#### **CONSISTENCY & RELIABILITY
- [x] CAP Theorem (MUST DO)
- [x] Strong Consistency vs Eventual Consistency (MUST DO)
- [x] Read-After-Write Consistency (LEARN)

#### **REAL-TIME & ASYNC
- [ ] WebSockets (LEARN)
- [ ] Webhooks (LEARN)
- [ ] Message Queues (MUST DO)

#### **MICROSERVICES & INFRA
- [ ] Microservices (MUST DO)
- [ ] API Gateways (MUST DO)
- [ ] Rate Limiting (MUST DO)
- [ ] Idempotency (MUST DO)

#### **FAILURE HANDLING & RESILIENCE

- [ ]  Timeouts (MUST DO)
- [ ]  Retries & Exponential Backoff (MUST DO)
- [ ]  Circuit Breaker Pattern (LEARN)

#### **OBSERVABILITY & OPERATIONS

- [ ] Logging (MUST DO)
- [ ] Metrics & Monitoring (MUST DO)

#### **ASYNC & MESSAGE PROCESSING (EXTENSION)

- [ ] Consumer Failures & Retry Handling (LEARN)

#### **SECURITY BASICS

- [ ]  Authentication vs Authorization (MUST DO)
- [ ] HTTPS & TLS (MUST DO)


---

# 🧠 THE 5 CORE CATEGORIES (your entire world)

---

## 1️⃣ ⚙️ CONCURRENCY & CORRECTNESS (aka “things breaking silently”)

These are **VERY important** for backend roles.

### Core concepts:

- Race condition
- Idempotency
- Locks:
    - Mutex
    - Read-write locks
    - Distributed locks (Redis, Zookeeper)
- Atomic operations
- Thread safety
- Deadlocks
- Starvation
- Optimistic vs pessimistic locking
- Compare-and-swap (CAS)

---

## 2️⃣ 💾 DATA & DATABASE DESIGN (aka “truth of your system”)

### Core concepts:

- Indexing (B-tree, hash)
- Primary vs secondary index
- Transactions
- ACID properties
- Isolation levels
- Normalization vs denormalization
- Joins & query optimization
- Partitioning:
    - Vertical
    - Horizontal
- Sharding
- [x] Replication:
    - [x] Master-slave
    - [x] Multi-master
- [x]  Read replicas
- [x] CAP theorem
- [x] Consistency models:
    - [x] Strong
    - [x] Eventual
- Write amplification
- Hot partitions

---

## 3️⃣ 🚀 SCALING & PERFORMANCE (aka “system under pressure”)

### Core concepts:

- Vertical vs horizontal scaling
- Load balancing:
    - Round robin
    - Least connections
- Auto-scaling
- Caching:
    - Redis
    - CDN
- Cache strategies:
    - Cache aside
    - Write-through
    - Write-back
- Cache invalidation
- Rate limiting:
    - Token bucket
    - Leaky bucket
- Throttling
- Backpressure
- Latency vs throughput
- Tail latency
- Connection pooling
- Bulkheading

---

## 4️⃣ 📬 ASYNC & DISTRIBUTED SYSTEMS (aka “real-world systems”)

This is YOUR strength already.

### Core concepts:

- Message queues (Kafka, RabbitMQ)
- Producers / consumers
- Consumer groups
- Partitioning
- Offset management
- Event-driven architecture
- Pub-sub model
- Retry mechanisms
- Dead Letter Queue (DLQ)
- Exactly-once / at-least-once delivery
- Idempotent consumers
- Eventual consistency
- Saga pattern
- Distributed transactions
- Circuit breaker
- Service discovery

---

## 5️⃣ 🧱 SYSTEM DESIGN FUNDAMENTALS (aka “how to think in interviews”)

### Core concepts:

- Requirement gathering (functional + non-functional)
- API design
- High-level architecture
- Bottleneck analysis
- Trade-offs
- Fault tolerance
- Redundancy
- Monitoring & logging
- Observability
- Health checks
- Security basics:
    - Auth vs authz
    - JWT
- Data flow design
- Cost vs performance decisions

