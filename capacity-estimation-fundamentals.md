# Capacity Estimation Fundamentals

> *Before designing a system, learn to estimate: requests per second, DAU / MAU, read/write ratio, storage, network bandwidth, cache size, database connections, and peak traffic and growth. The goal is a number that is **right within an order of magnitude**, not a precise one.*

---

## Table of Contents
1. [Why Estimate?](#1-why-estimate)
2. [Numbers Worth Memorizing](#2-numbers-worth-memorizing)
3. [DAU and MAU](#3-dau-and-mau)
4. [Requests Per Second (RPS)](#4-requests-per-second-rps)
5. [Read / Write Ratio](#5-read--write-ratio)
6. [Storage Requirements](#6-storage-requirements)
7. [Network Bandwidth](#7-network-bandwidth)
8. [Cache Size](#8-cache-size)
9. [Database Connections](#9-database-connections)
10. [Peak Traffic and Traffic Growth](#10-peak-traffic-and-traffic-growth)
11. [Worked Example: Photo-Sharing App](#11-worked-example-photo-sharing-app)
12. [Estimation Template](#12-estimation-template)
13. [Common Mistakes](#13-common-mistakes)
14. [Key Takeaways](#14-key-takeaways)

---

## 1. Why Estimate?

Estimation tells you **which problems are real** before you pick technology.

| Question | Answered by |
|---|---|
| Does one database server suffice, or do we need sharding? | RPS, storage |
| Do we need a cache? How big? | Read/write ratio, hot data size |
| Do we need a CDN? | Bandwidth |
| How many app servers? | Peak RPS, CPU per request |
| How many DB connections, and do we need a pooler? | Concurrency |
| Will the design survive next year? | Growth rate |

### Standard approach

```mermaid
flowchart LR
    A[Users<br/>MAU / DAU] --> B[Actions per user<br/>per day]
    B --> C[Requests/day]
    C --> D[Avg RPS]
    D --> E[Peak RPS]
    E --> F[Servers, DB, cache]
    C --> G[Data per request]
    G --> H[Storage + bandwidth]
    E --> I[Growth<br/>x years]
```

**Rules of thumb:** round aggressively, state assumptions, and always compute **average -> peak -> future**.

---

## 2. Numbers Worth Memorizing

### Time

| Unit | Value | Approximation |
|---|---|---|
| Seconds per day | 86,400 | **~10^5** |
| Seconds per month | ~2.6 M | ~2.5 x 10^6 |
| Seconds per year | ~31.5 M | ~3 x 10^7 |
| **1 million requests/day** | | **~12 RPS** |
| **100 million requests/day** | | **~1,200 RPS** |
| **1 billion requests/day** | | **~12,000 RPS** |

### Data sizes

| Unit | Bytes |
|---|---|
| 1 KB | 10^3 |
| 1 MB | 10^6 |
| 1 GB | 10^9 |
| 1 TB | 10^12 |
| 1 PB | 10^15 |

### Typical item sizes

| Item | Size |
|---|---|
| Short text (tweet, comment) | 200-300 B |
| User profile row | 1-5 KB |
| JSON API response | 2-10 KB |
| Photo (compressed) | 200 KB - 2 MB |
| 1 minute of video (720p) | ~10-30 MB |
| Log line | 200-500 B |

### Latency (order of magnitude)

| Operation | Time |
|---|---|
| Memory read | ~100 ns |
| SSD random read | ~100 us |
| Same-AZ network round trip | ~0.5 ms |
| Cross-AZ round trip | ~1-2 ms |
| Cross-region round trip | 50-150 ms |
| Simple DB query (indexed) | 1-10 ms |

### Rough throughput of single components

| Component | Order of magnitude |
|---|---|
| Stateless web/API server (4-8 vCPU) | 200-1,000 RPS (depends on CPU per request) |
| Relational DB primary (32-64 vCPU) | 5,000-10,000 simple writes/s, 20,000-50,000 reads/s |
| Redis / in-memory cache node | 50,000-100,000+ ops/s |
| Kafka broker | 10-100+ MB/s |
| Load balancer | tens of thousands RPS and above |

These are **starting points**. Validate with load testing.

---

## 3. DAU and MAU

| Term | Meaning |
|---|---|
| **Registered users** | Everyone who ever signed up (includes dormant accounts) |
| **MAU** (Monthly Active Users) | Unique users active at least once in 30 days |
| **DAU** (Daily Active Users) | Unique users active at least once in a day |
| **Stickiness** | `DAU / MAU`, showing how often monthly users come back |
| **Concurrent users** | Users active at the same moment, which is what actually loads servers |

### Typical ratios

| Product type | DAU / MAU (stickiness) | MAU / Registered |
|---|---|---|
| Messaging / social feed | 40-60% | 30-60% |
| E-commerce | 5-15% | 10-30% |
| Banking / fintech | 10-30% | 30-60% |
| Utilities / B2B tools | 20-40% | varies |
| Ride-hailing / food delivery | 10-25% | 20-40% |

```
Registered 100 M  ->  MAU 40 M (40%)  ->  DAU 12 M (30% stickiness)
```

### Concurrent users (Little's Law)

```
Concurrent = DAU x sessions/day x avg session length (s) / 86,400
```

**Example:** 1 M DAU x 3 sessions x 180 s / 86,400 = **~6,250 average concurrent**. At 10x peak that is ~60,000.

> Capacity is driven by **DAU and concurrency**, not by registered users.

---

## 4. Requests Per Second (RPS)

### Core formula

```
Requests/day = DAU x actions per user per day x requests per action
Average RPS  = Requests/day / 86,400
Peak RPS     = Average RPS x peak factor
```

### Example

```
DAU = 10 M, each user makes 20 requests/day
Requests/day = 200 M
Average RPS  = 200,000,000 / 86,400 = ~2,300 RPS
Peak (3x)    = ~7,000 RPS
```

### Remember hidden requests
- One screen load may trigger **5-20 API calls** (feed, notifications, profile, ads, analytics).
- Polling, heartbeats, retries, and health checks add load.
- Fan-out: one user action can trigger many internal calls (a fan-out of 5 makes 1,000 external RPS become 5,000 internal RPS).

### Servers needed

```
Servers = Peak RPS / RPS per server / target utilization
        = 7,000 / 500 / 0.5 = ~28 servers (add N+1 or AZ-failure headroom)
```

### Concurrency of in-flight requests (Little's Law)

```
In-flight = RPS x average latency
          = 7,000 x 0.2 s = 1,400 concurrent requests
```

---

## 5. Read / Write Ratio

The ratio decides **caching, replication, and database choice**.

| System | Typical read : write |
|---|---|
| Social feed / news | 100 : 1 or more |
| URL shortener | 100 : 1 to 1,000 : 1 |
| E-commerce catalogue | 50 : 1 to 100 : 1 |
| Banking app | ~10 : 1 |
| Chat / messaging | ~1 : 1 |
| IoT telemetry / logging | write-heavy, 1 : 100 or more |
| Collaborative editing | ~1 : 1 |

### Calculation

```
Total RPS = 10,000  and  read:write = 9:1
Reads  = 9,000 RPS
Writes = 1,000 RPS
```

### What it implies

| Pattern | Design response |
|---|---|
| Read-heavy | Cache, read replicas, CDN, denormalization |
| Write-heavy | Queues, batching, append-only logs, partitioning/sharding, LSM-based stores |
| Balanced | Careful tuning, partitioning by key |

Writes are usually the **harder** problem to scale, since reads can be replicated and cached while writes need coordination.

---

## 6. Storage Requirements

### Formula

```
Storage/day  = writes/day x size per record
Total        = Storage/day x 365 x retention years
Provisioned  = Total x (1 + index overhead) x replication factor x (1 + growth/safety margin)
```

### Multipliers people forget

| Factor | Typical multiplier |
|---|---|
| Indexes | +50% to +100% of table size |
| Replication | x3 (or x1.5 with erasure coding for objects) |
| Backups / snapshots | +1x to +2x |
| Free-space headroom (do not run disks full) | +30-40% |
| Compression | -50% to -75% (for text/logs) |
| Media variants (thumbnails, transcodes) | +20-50% of the original |

### Example

```
Posts: 5 M new posts/day x 1 KB metadata       = 5 GB/day
Per year                                        = 5 x 365 = ~1.8 TB
With indexes (+100%)                            = ~3.6 TB
x3 replicas                                     = ~11 TB/year provisioned
5 years (no growth)                             = ~55 TB
```

### Tiering

| Tier | Data | Storage type |
|---|---|---|
| Hot | Recent (days to months), frequently queried | SSD-backed DB / cache |
| Warm | Older, occasionally accessed | Cheaper DB or object storage |
| Cold / archive | Compliance, rarely read | Object storage / archive class |

Separate **metadata** (small, structured, in the database) from **blobs** (large, in object storage). A photo's metadata is ~1 KB but the photo is ~500 KB, a 500x difference.

---

## 7. Network Bandwidth

### Formulas

```
Bandwidth (bytes/s) = RPS x bytes per request
Bits/s              = bytes/s x 8
Daily volume        = bytes/s x 86,400
```

Compute **ingress** (uploads, writes) and **egress** (downloads, reads) separately. Egress is usually far larger and also the one you pay for.

### Example

```
Reads  : 5,000 RPS x 100 KB response  = 500 MB/s  = 4 Gbps
Writes :   500 RPS x 500 KB upload    = 250 MB/s  = 2 Gbps
```

### Quick conversions

| | |
|---|---|
| 1 MB/s | 8 Mbps |
| 125 MB/s | 1 Gbps |
| 1 TB/day | ~11.6 MB/s = ~93 Mbps |
| 1 Gbps sustained | ~10.8 TB/day |

### Implications
- **Large static content** (images, video, JS) should go through a **CDN**, which takes most egress off your origin.
- **Cross-AZ and internet egress are billed**, so large east-west traffic and replication have cost, not just capacity.
- Internal service-to-service traffic can be **3-5x** the edge traffic. Do not forget it.
- Check **per-instance limits**: a single server NIC (for example 10 Gbps) can become the ceiling for media or file serving.

---

## 8. Cache Size

### Approach

Caches work because access is skewed: roughly **20% of data serves 80% of reads** (Pareto principle; real systems are often even more skewed).

```
Cache size = (daily read volume of unique items x average item size) x hot fraction (about 20%)
```

### Example

```
Reads/day                = 500 M
Average cached item size = 2 KB
Daily read traffic       = 500 M x 2 KB = 1 TB   (upper bound, duplicates counted)
Hot 20%                  = ~200 GB
```

Alternatively, size by **working set**: `active entities x size per entity`:

```
1 M DAU x 5 KB per user (balance + recent items) = 5 GB
```

### Hit ratio and the load that remains

```
DB read load = read RPS x (1 - hit ratio)

10,000 read RPS:  90% hit -> 1,000 DB QPS
                  99% hit ->   100 DB QPS
```

Going from 90% to 99% cuts DB reads **10x**. Hit ratio matters more than raw cache size.

### Cache nodes

```
Nodes = cache size / memory per node (usable ~70-75%)  x  replication
200 GB / ~45 GB usable per 64 GB node = ~5 nodes, plus replicas -> ~10
```

Also check **ops/s** per node (about 50,000-100,000) and **per-key hot spots** (one celebrity key can saturate one node).

### Considerations

| Topic | Note |
|---|---|
| Eviction | LRU/LFU. TTL for freshness |
| Consistency | Cache-aside is eventually consistent, so do not cache data needing exact values (e.g. balance before debit) |
| Cold start | Empty cache after restart can overload the DB, so pre-warm or rate-limit |
| Stampede | Many misses for one key at once, so use request coalescing or locks |

---

## 9. Database Connections

Connections are a **scarce resource**: each costs memory (roughly 5-10 MB in some engines) and CPU for context switching. More connections does **not** mean more throughput.

### Naive count (what the app tier can open)

```
Connections = app instances x pool size per instance
            = 80 x 20 = 1,600
```

### Needed count (Little's Law)

```
Active connections needed = DB queries/s x average query time (s)

4,000 QPS x 5 ms = 20 concurrently busy connections
```

A common heuristic for the ideal pool size on the DB side:

```
pool size ~ (DB cores x 2) + effective disk spindles
32-core DB -> roughly 65-100 connections doing useful work
```

### Reconcile the two

| Observation | Action |
|---|---|
| Naive count (1,600) much larger than needed (20-100) | Use a **connection pooler/proxy** (PgBouncer, RDS Proxy, ProxySQL) to multiplex |
| Serverless / many short-lived instances | A pooler is **mandatory**, as each invocation can open a new connection |
| Long transactions | Hold connections, so keep transactions short and never call external services inside them |
| Replicas | Each replica has its own limit, so split read pools from write pools |

### Also size
- **Pool per service**, with a hard cap, so one service cannot starve another.
- Max connections setting on the DB (default values are often too low or too high).
- Queueing: when the pool is exhausted, requests wait. Set timeouts to fail fast.

---

## 10. Peak Traffic and Traffic Growth

### Peak factor

Average hides reality. Size for peak, not average.

| Domain | Typical peak / average | Extreme events |
|---|---|---|
| Social / content | 2-3x | Viral event 5-10x |
| E-commerce | 3-5x | Flash sale / Black Friday 10-50x |
| Banking / payments | 5-10x | Salary day, month-end |
| Streaming | 2-3x (evening) | Live event 10x+ |
| Ticketing | 10-100x | On-sale moment |
| Business tools | 2x (working hours) | Month-end reporting |

```
Peak RPS = Average RPS x peak factor
```

Also consider **burst** (seconds-level spikes within the peak hour) and **thundering herd** (retries, cache expiry, many clients on the hour).

### Peak rule of thumb

If you only know the daily total and the peak is concentrated: assume **50% of daily traffic arrives in about 4 hours** or **~10% of daily traffic in the peak hour**:

```
Peak RPS = daily requests x 10% / 3,600
100 M/day -> 100 M x 0.10 / 3,600 = ~2,800 RPS (vs ~1,160 average, so ~2.4x)
```

### Headroom

| Practice | Why |
|---|---|
| Target 50-60% CPU utilization at peak | Absorb bursts and give autoscaling time |
| N+1 / survive loss of one AZ | Failures happen during peak too |
| Load-test at 1.5-2x expected peak | Find the real limit |
| Autoscale + pre-scale for known events | Autoscaling is not instant |

### Growth

Use **compound growth**:

```
Future = Current x (1 + g)^n
```

| Year | g = 50% / year | g = 100% / year |
|---|---|---|
| 0 | 1.0x | 1.0x |
| 1 | 1.5x | 2x |
| 2 | 2.25x | 4x |
| 3 | 3.4x | 8x |
| 5 | 7.6x | 32x |

**Cumulative storage** under growth (sum of a geometric series):

```
Total after n years = S1 x (g^n - 1) / (g - 1)    where g = growth multiplier (1.5 means +50%/yr)

S1 = 6 TB in year 1, g = 1.5, n = 3  ->  6 x (3.375 - 1) / 0.5 = ~28.5 TB
```

### Planning horizons

| Horizon | Purpose |
|---|---|
| Now | Does today's design work? |
| 12-18 months | Procurement, architecture runway |
| 3-5 years | Will the data model and partitioning scheme still hold? |

Design so that the **next 10x** is a configuration change (add nodes, add partitions), not a rewrite.

---

## 11. Worked Example: Photo-Sharing App

### Inputs and assumptions

| Item | Value |
|---|---|
| MAU | 100 M |
| DAU / MAU | 30% -> **DAU = 30 M** |
| Per DAU per day | 20 reads (feed views, profile views) + 2 writes (likes, comments, posts) |
| Posts with photo | 10% of writes |
| Photo size | 500 KB |
| Metadata per post | 1 KB; per like/comment 200 B |
| Peak factor | 3x |

### Step 1: RPS

```
Reads/day  = 30 M x 20 = 600 M       -> 600 M / 86,400 = ~7,000 RPS
Writes/day = 30 M x 2  =  60 M       ->  60 M / 86,400 =   ~700 RPS
Total avg  = ~7,700 RPS
Peak (3x)  = ~23,000 RPS  (reads ~21,000, writes ~2,100)
Read:write = 10 : 1
```

### Step 2: Storage

```
Photos     : 6 M/day x 500 KB          = 3 TB/day     -> ~1.1 PB/year  (object storage)
Post meta  : 6 M x 1 KB                =   6 GB/day
Likes/etc. : 54 M x 200 B              = ~10.8 GB/day
Metadata   : ~17 GB/day                -> ~6.1 TB/year (database)
```

Thumbnails and transcodes add ~30% to photo storage. Metadata with indexes is about 12 TB/year.

### Step 3: Bandwidth

```
Ingress : 3 TB/day / 86,400 = ~35 MB/s  = ~280 Mbps avg  -> ~0.8 Gbps peak
Egress  : 600 M reads x 200 KB (incl. images) = 120 TB/day
          = ~1.4 GB/s = ~11 Gbps avg -> ~33 Gbps peak   => CDN is required
```

### Step 4: Cache

```
Metadata reads: 600 M/day x 2 KB = 1.2 TB/day traffic
Hot 20%                          = ~240 GB cache
64 GB nodes (~45 GB usable)      = ~6 nodes + replicas  -> ~12 nodes
At 90% hit ratio: DB reads at peak = 21,000 x 0.1 = ~2,100 QPS
```

### Step 5: Database connections

```
App servers at ~300 RPS each:    23,000 / 300 = ~77  -> 80 servers
Naive connections:               80 x 20      = 1,600
DB QPS at peak:                  2,100 reads + 2,100 writes = 4,200
Needed active connections:       4,200 x 5 ms = ~21
```

Use a pooler: 1,600 client connections multiplexed onto roughly 100 server connections.

### Step 6: Growth (50% / year)

| Year | Peak RPS |
|---|---|
| 0 | ~23,000 |
| 1 | ~35,000 |
| 2 | ~52,000 |
| 3 | ~78,000 |
| 5 | ~175,000 |

Metadata after 3 years: `6.1 TB x (1.5^3 - 1) / 0.5` = **~29 TB**, which pushes towards partitioning and tiering.

### What this tells us

| Finding | Design implication |
|---|---|
| ~33 Gbps peak egress | CDN, since the origin cannot serve this |
| ~1.1 PB/year of photos | Object storage, lifecycle tiers |
| Read-heavy 10:1 | Cache + read replicas |
| ~4,200 DB QPS | A single well-sized primary handles throughput, so the pressure is on storage and growth |
| 1,600 naive connections | Connection pooler |
| 3.4x growth in 3 years | Partitioning plan must exist from the start |

---

## 12. Estimation Template

Copy this and fill it in for any design.

```
1. USERS
   Registered: ____   MAU: ____   DAU: ____ (DAU/MAU = ___%)
   Concurrent (avg / peak): ____ / ____

2. TRAFFIC
   Actions per DAU per day: ____   Requests per action: ____
   Requests/day: ____   Avg RPS: ____   Peak factor: ___x   Peak RPS: ____
   Read:write = ____ : ____   -> Read RPS ____  Write RPS ____

3. STORAGE
   Writes/day: ____   Size per record: ____   Per day: ____   Per year: ____
   Retention: ____ yrs   Index/replica/backup multipliers: ____
   Hot vs cold split: ____

4. BANDWIDTH
   Ingress peak: ____   Egress peak: ____   CDN needed? ____

5. CACHE
   Hot data size: ____   Hit ratio target: ____   Nodes: ____

6. DATABASE
   Peak QPS (after cache): ____   Active connections (QPS x latency): ____
   App-side connections (instances x pool): ____   Pooler needed? ____

7. COMPUTE
   RPS per server: ____   Utilization target: ___%   Servers: ____ (+ AZ headroom)

8. GROWTH
   Growth rate: ___%/yr   Year 1 / 3 / 5 peak RPS: ____ / ____ / ____
   Year 3 storage: ____

9. BOTTLENECKS
   Top 3: ____ , ____ , ____
```

---

## 13. Common Mistakes

| Mistake | Fix |
|---|---|
| Sizing by **registered** users | Use DAU and concurrency |
| Using **average** instead of **peak** | Always multiply by a peak factor |
| Forgetting **hidden requests** (fan-out, polling, retries) | Count internal calls and multiple API calls per screen |
| Ignoring **index, replica and backup** multipliers on storage | Apply them explicitly |
| Storing **blobs in the database** | Metadata in DB, blobs in object storage + CDN |
| Treating cache as free | Account for memory, hit ratio, and cold-start behavior |
| Letting the app tier open **unbounded DB connections** | Pooler + per-service caps |
| No **growth** factor | Compound growth over 1-5 years |
| False precision (e.g. "8,347 RPS") | Round, state assumptions, and aim for the right order of magnitude |
| Never validating | Load-test and replace assumptions with measured data |

---

## 14. Key Takeaways

- **Estimate in a chain:** users -> actions -> requests/day -> average RPS -> **peak RPS** -> resources.
- **1 million requests/day is about 12 RPS.** This single conversion unlocks most estimates.
- **DAU and concurrency** drive load, not registered users.
- The **read/write ratio** drives the architecture: read-heavy means cache and replicas, write-heavy means queues and partitioning.
- **Storage** = records x size x retention, then multiply for indexes, replicas, and backups. Separate metadata from blobs.
- **Bandwidth**: compute ingress and egress separately. High egress means CDN.
- **Cache** around 20% of the hot working set, and remember that hit ratio matters more than size.
- **DB connections** needed = QPS x query time, which is far fewer than the app tier can open, so use a pooler.
- **Peak and growth** are what break systems: apply peak factors, keep 40-50% headroom, and compound growth yearly.
- State assumptions, round numbers, and **validate with load tests**.
