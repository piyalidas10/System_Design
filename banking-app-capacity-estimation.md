# Banking Application: Capacity Estimation & Bottleneck Analysis

> *Estimate the infrastructure and find the bottlenecks **before** choosing AWS services or databases. Numbers first, technology second.*

---

## Table of Contents
1. [Given Inputs](#1-given-inputs)
2. [Assumptions](#2-assumptions)
3. [Traffic Estimation](#3-traffic-estimation)
4. [Concurrency & Sessions](#4-concurrency--sessions)
5. [Storage Estimation](#5-storage-estimation)
6. [Bandwidth Estimation](#6-bandwidth-estimation)
7. [Compute Estimation](#7-compute-estimation)
8. [Database Load Estimation](#8-database-load-estimation)
9. [Cache, Messaging & Notification Load](#9-cache-messaging--notification-load)
10. [Latency Budget](#10-latency-budget)
11. [Bottleneck Analysis](#11-bottleneck-analysis)
12. [What the Numbers Tell Us (Before Picking Tech)](#12-what-the-numbers-tell-us-before-picking-tech)
13. [Summary Cheat Sheet](#13-summary-cheat-sheet)

---

## 1. Given Inputs

| Metric | Value |
|---|---|
| Registered users | 10,000,000 |
| Daily active users (DAU) | 1,000,000 (10% of registered) |
| Average transactions | 100 TPS |
| Peak transactions | 1,000 TPS (**10x** average) |

---

## 2. Assumptions

Capacity planning always needs explicit assumptions. Change these and re-run the math.

| Assumption | Value | Reason |
|---|---|---|
| Read : write ratio | 10 : 1 | Balance checks, history and statements dominate in banking apps |
| Sessions per DAU per day | 3 | Typical for a mobile banking app |
| Average session length | 3 minutes | Login, check balance, maybe one transfer |
| Peak-to-average factor | 10x | Salary day, month-end, festive sales (matches given 100 -> 1,000 TPS) |
| Average request / response size | 2 KB / 5 KB | JSON over HTTPS |
| Data written per transaction | ~2.5 KB | See [section 5](#5-storage-estimation) |
| Data retention | 7 years | Typical regulatory requirement (varies by country) |
| Availability target | 99.95% (about 22 min downtime / month) | Retail banking expectation |
| RPO / RTO | RPO = 0 for ledger, RTO under 5 min | No money may be lost |
| CPU per API request | ~10 ms | TLS, JWT validation, business logic, serialization |

> **Note:** 100 TPS x 86,400 s = 8.64 M transactions/day, or about 8.6 per DAU. That is on the heavy side for retail users, so "transaction" here is read as a business operation that writes. The estimate is **conservative**: if reality is lower, we over-provision rather than under-provision.

---

## 3. Traffic Estimation

### Transactions (writes)

```
Average : 100 TPS x 86,400 s        = 8.64 million / day
Peak    : 1,000 TPS                 = 3.6 million per hour if sustained
```

### Total API requests (reads + writes)

```
Writes (avg)   = 100 / s
Reads  (avg)   = 100 x 10 = 1,000 / s
Total  (avg)   = 1,100 RPS      -> 95 million requests / day
Total  (peak)  = 11,000 RPS
```

| | Average | Peak |
|---|---|---|
| Write TPS | 100 | 1,000 |
| Read RPS | 1,000 | 10,000 |
| **Total RPS** | **1,100** | **11,000** |

### Login / authentication load

```
Logins/day  = 1M DAU x 2 logins   = 2 M/day  -> ~23 / s average
Peak logins = 10x                 -> ~230 / s
```

Password hashing (bcrypt/argon2) costs about 100 ms CPU each: 230 x 0.1 s = **about 23 cores busy** just for logins at peak. Use token refresh and biometric/device login to reduce this.

---

## 4. Concurrency & Sessions

**Little's Law:** `concurrent = arrival rate x time in system`.

### Concurrent sessions

```
Sessions/day          = 1M DAU x 3                  = 3 M
Average concurrent    = 3 M x 180 s / 86,400 s      = ~6,250
Peak concurrent (10x) = ~60,000 sessions
Session store size    = 60,000 x 2 KB               = ~120 MB   (trivial)
```

### In-flight requests

```
Peak in-flight = 11,000 RPS x 0.2 s (avg latency) = ~2,200 concurrent requests
```

This sizes thread pools, connection pools, and load balancer capacity.

---

## 5. Storage Estimation

### Per transaction (double-entry bookkeeping)

| Record | Size |
|---|---|
| Transaction row | 1.0 KB |
| 2 ledger entries (debit + credit) | 0.6 KB |
| Audit log | 0.5 KB |
| Outbox / event record | 0.4 KB |
| **Total** | **~2.5 KB** |

### Growth

```
Per day   = 8.64 M x 2.5 KB          = 21.6 GB / day
Per year  = 21.6 GB x 365            = ~7.9 TB / year
7 years   = ~55 TB   (raw, before indexes and replicas)
```

| Tier | Contents | Size |
|---|---|---|
| **Hot** (OLTP DB) | Last ~12 months, including indexes (about 2x raw) | ~16 TB |
| **Warm / cold** (archive) | Older than 12 months, compressed | ~48 TB raw, ~16 TB at 3x compression |

### Other data

| Data | Calculation | Size |
|---|---|---|
| User profiles | 10 M x 5 KB | 50 GB |
| Accounts (about 1.5 per user) | 15 M x 1 KB | 15 GB |
| Cards / beneficiaries / devices | 10 M x 3 KB | 30 GB |
| Statements (PDF, generated on demand) | cache for 30 days | a few TB at most |

**Takeaway:** the **ledger/transaction history** is the only large dataset. Users and accounts are small, so they fit comfortably in a single database and in cache.

---

## 6. Bandwidth Estimation

```
Per request  = 2 KB in + 5 KB out = 7 KB
Average      = 1,100 RPS x 7 KB   = ~7.7 MB/s  = ~62 Mbps
Peak         = 11,000 RPS x 7 KB  = ~77 MB/s   = ~616 Mbps  (~0.6 Gbps)
```

Add internal traffic (service-to-service calls, DB, cache, replication), which is typically **3-5x the edge traffic**, so plan for a few Gbps internally. Egress and cross-AZ transfer are cost drivers, not capacity problems.

| Stream | Rate |
|---|---|
| Edge (client <-> gateway), peak | ~0.6 Gbps |
| DB replication stream (WAL) | ~5-10 MB/s at peak |
| Event bus | ~3 MB/s (see section 9) |

---

## 7. Compute Estimation

### Application tier

```
CPU needed (peak) = 11,000 RPS x 10 ms        = 110 cores busy
At 50% target utilization (headroom for spikes) = 220 vCPU
At 4 vCPU per instance                          = ~55 instances
```

| Concern | Plan |
|---|---|
| Availability zones | Spread across 3 AZs (about 19 instances each) |
| AZ failure | Losing 1 AZ leaves ~37 instances = 148 vCPU, about 74% utilization. Acceptable for a short failover |
| Average load | 1,100 RPS needs only ~11 cores busy, so autoscale **down** to about 10-15 instances off-peak |
| Stateless | Required, so any instance can serve any request and scaling is trivial |

### Split by criticality

| Path | Peak RPS | Characteristics |
|---|---|---|
| Read path (balance, history) | ~10,000 | Cacheable, tolerant of slight staleness (except balance before debit) |
| Write path (transfer, payment) | ~1,000 | Must be strongly consistent, idempotent, audited |
| Auth path | ~230 | CPU heavy (hashing, MFA) |

Isolate these so a read storm cannot starve payments.

---

## 8. Database Load Estimation

### Write path

```
1,000 TPS peak, each transaction = 1 DB transaction with ~5 row writes
                                   (txn, debit, credit, audit, outbox)
Row writes/s       = ~5,000
Page writes incl.  = ~10 IOPS per txn (data + 2-3 indexes + WAL)
                     -> ~10,000 IOPS peak; provision ~20,000 for headroom
WAL fsync          = ~1,000 commits/s (group commit helps)
```

### Read path

```
Peak reads       = 10,000 RPS
Cache hit ratio  = 80-90%
DB reads at peak = 1,000-2,000 QPS  (served by read replicas)
```

### Connections

```
55 app instances x 20 connections = ~1,100 connections
```

Too many for a database primary to handle efficiently (each connection costs memory and context switching). A **connection pooler/proxy** is mandatory.

### Can one primary handle it?

A modern relational primary with 32-64 vCPU handles roughly 5,000-10,000 simple TPS. **1,000 ledger TPS is within reach of a single primary**, so there is no need to shard on throughput alone. The real limits are:

| Limit | Why it matters |
|---|---|
| **Hot-row contention** | A row lock held for ~5 ms caps one row at ~200 updates/s (see section 11) |
| **Storage growth** | ~16 TB of hot data makes backups, vacuum, schema changes and failover slow |
| **Blast radius** | One primary is a single point of failure for all money movement |

---

## 9. Cache, Messaging & Notification Load

| Component | Calculation | Peak load |
|---|---|---|
| **Cache (hot data)** | 1M DAU x (balance + 10 recent txns, ~5 KB) | ~5 GB working set, 10,000+ ops/s |
| **Idempotency keys** | 1,000/s x 24 h x 0.5 KB | ~43 GB/day, TTL 24 h (about 1,000 writes/s) |
| **Events** | 1,000 txns/s x ~3 events x 1 KB | ~3,000 msg/s = ~3 MB/s |
| **Notifications** (SMS / push / email) | 2 per transaction | ~200/s avg, ~2,000/s peak |
| **OTP / SMS** | Logins + high-value transfers | Bound by provider rate limits and cost |

Events and notifications are **small in volume** but should be asynchronous so that they never slow the money path.

```mermaid
flowchart LR
    C[Client] --> LB[Load balancer / Gateway]
    LB --> API[Stateless API tier]
    API --> CACHE[(Cache)]
    API --> POOL[Connection pooler]
    POOL --> PRIMARY[(Primary DB - ledger)]
    PRIMARY --> REPLICA[(Read replicas)]
    API -->|read| REPLICA
    PRIMARY -->|outbox| BUS[[Event stream]]
    BUS --> NOTIF[Notifications]
    BUS --> FRAUD[Fraud / analytics]
    BUS --> AUDIT[(Archive / audit store)]
```

---

## 10. Latency Budget

Target for a fund transfer: **p99 under 500 ms**.

| Step | Budget |
|---|---|
| TLS + gateway + rate limit | 20 ms |
| Auth / token validation | 10 ms |
| Idempotency check | 5 ms |
| Fraud / risk check (sync, lightweight) | 50 ms |
| Balance lock + ledger write (DB transaction, sync-replicated across AZs) | 30-50 ms |
| Outbox write (same transaction) | included above |
| External rail / switch call (if any) | 100-300 ms, **uncontrolled** |
| Response serialization | 5 ms |
| **Total (internal)** | **~120-150 ms** |

External dependencies (payment networks, KYC providers) dominate the tail. They need timeouts, retries with backoff, circuit breakers, and an async status flow.

---

## 11. Bottleneck Analysis

Ranked from most to least likely to hurt this system.

| # | Bottleneck | Why | Mitigation direction |
|---|---|---|---|
| 1 | **Primary DB write path** | All money movement is serialized through one strongly consistent store | Right-size primary, fast storage, short transactions, batch non-critical writes, plan partitioning by account ID |
| 2 | **Hot accounts / row locks** | Merchant, settlement, or fee accounts receive huge numbers of credits. At ~5 ms per lock, one row maxes out near 200 updates/s | Sub-accounts / sharded balances, append-only ledger with periodic balance rollups, queue credits to hot accounts |
| 3 | **DB connections** | ~1,100 connections from the app tier | Connection pooler/proxy, limit pool size per instance |
| 4 | **Peak spikes (10x)** | Salary day and month-end, with a cold-start risk for autoscaling | Pre-scale on schedule, load-test at 2x peak, queue-based load leveling, rate limiting |
| 5 | **External dependencies** | Payment rails, card networks, KYC, SMS have their own limits and latency | Timeouts, circuit breakers, bulkheads, async flows, idempotent retries |
| 6 | **Synchronous fraud / risk checks** | Add latency to every transfer | Keep sync checks lightweight; run heavy scoring asynchronously with hold/release |
| 7 | **Read storms on history / statements** | Large range scans on a 16 TB table slow the primary | Read replicas, cache, pagination, covering indexes, pre-computed statements, offload search to a separate index |
| 8 | **Data growth** | ~8 TB/year; vacuum, backup and failover times grow | Time-based partitioning, archive to cheap storage, tiered retention |
| 9 | **Cache stampede / invalidation** | Balance must never be stale before a debit | Read balance from the DB inside the debit transaction; use cache only for display; request coalescing |
| 10 | **Batch jobs** (interest, statements, reconciliation, EOD) | Compete with OLTP traffic | Run on replicas or off-peak, throttle, separate compute |
| 11 | **Auth CPU cost** | Hashing + MFA at login peaks | Token refresh, device binding, dedicated auth capacity |
| 12 | **Cross-AZ synchronous replication** | Adds a few ms to every commit but is needed for RPO = 0 | Accept the cost; keep transactions short |
| 13 | **Single-region failure** | Regional outage exceeds the 99.95% budget | Define DR strategy (warm standby / cross-region replica) with agreed RPO/RTO |
| 14 | **Observability overhead** | Logs and traces at 11,000 RPS are costly | Sampling, structured logs, retention tiers |

### Hot-row math

```
Lock hold time = 5 ms  ->  max updates on ONE row = 1 / 0.005 = 200 / s
Peak system TPS = 1,000
=> If more than 20% of transactions touch the same account, that row becomes the bottleneck.
```

### Correctness constraints (not scale, but they shape the design)
- **ACID** for debit + credit. Money must never be created or lost.
- **Idempotency** for every write, since clients and networks retry.
- **Double-entry ledger**, immutable and append-only, with full audit trail.
- **Reconciliation** with external systems.

---

## 12. What the Numbers Tell Us (Before Picking Tech)

| Finding | Implication for technology choice |
|---|---|
| ~1,000 write TPS, ~16 TB hot data | A **relational ACID database** with a single writer is enough on throughput. Distributed SQL or sharding is not required for scale alone |
| ~10,000 read RPS, mostly repeatable | A **cache plus read replicas** removes about 90% of read load from the primary |
| Peak is 10x average | **Autoscaling** and queue-based decoupling are needed. Avoid sizing for peak 24x7 |
| ~1,100 DB connections | A **connection pooling layer** is required |
| Money path must be consistent, side effects need not be | **Outbox + event stream** for notifications, fraud and analytics |
| 7-year retention, ~55 TB | **Tiered storage**: hot OLTP + object storage archive |
| ~0.6 Gbps edge traffic | Network is not a constraint. Focus on cost (egress, cross-AZ) |
| RPO = 0, RTO under 5 min | **Multi-AZ synchronous replication** with automated failover; plan DR for region loss |
| Hot accounts can cap TPS | Ledger design (sub-accounts, append-only entries) matters **more** than DB brand |

Only after this should you map to concrete services (for example managed relational DB, in-memory cache, managed streaming, load balancer, container/compute platform, object storage) and compare cost.

---

## 13. Summary Cheat Sheet

| Dimension | Estimate |
|---|---|
| Transactions / day | 8.64 M |
| Peak total RPS | ~11,000 (1,000 write + 10,000 read) |
| Peak concurrent sessions | ~60,000 |
| In-flight requests at peak | ~2,200 |
| Storage growth | ~21.6 GB/day, ~7.9 TB/year, ~55 TB over 7 years |
| Hot DB size | ~16 TB (12 months with indexes) |
| Edge bandwidth at peak | ~0.6 Gbps |
| App compute at peak | ~220 vCPU, about 55 x 4 vCPU instances (3 AZs) |
| DB write IOPS at peak | ~10,000 (provision ~20,000) |
| DB read QPS at peak (after cache) | ~1,000-2,000 |
| DB connections (before pooling) | ~1,100 |
| Event throughput | ~3,000 msg/s |
| Notifications at peak | ~2,000 / s |
| #1 bottleneck | Primary DB write path and hot-account row contention |
