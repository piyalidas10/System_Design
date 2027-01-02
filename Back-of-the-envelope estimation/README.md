# System Design: Back-of-the-Envelope Estimation

> *Interview preparation notes, beginner to advanced. Back-of-the-envelope estimation is the skill of quickly sizing storage, bandwidth, QPS, servers, databases and cost before writing any code or picking any technology.*

When designing Twitter, Instagram, Netflix or YouTube, you should be able to estimate:

1. How much data the application generates.
2. How much storage is required.
3. How much network bandwidth is consumed.
4. How many requests arrive every second.
5. How many application servers are required.
6. How many database servers or replicas are needed.
7. How much the infrastructure costs.

You don't need exact numbers. You need **reasonable estimates and a clear explanation of your assumptions**.

---

## Table of Contents
- [Part 1: Storage Estimation](#part-1-storage-estimation)
- [Part 2: Bandwidth Estimation](#part-2-bandwidth-estimation)
- [Part 3: Instagram Storage Estimation](#part-3-instagram-storage-estimation)
- [Part 4: QPS Estimation](#part-4-qps-estimation)
- [Part 5: Server Estimation](#part-5-server-estimation)
- [Part 6: Database Capacity Estimation](#part-6-database-capacity-estimation)
- [Part 7: Geographic Distribution](#part-7-geographic-distribution)
- [Part 8: Hardware Capacity Cheat Sheet](#part-8-hardware-capacity-cheat-sheet)
- [Part 9: Cost Estimation](#part-9-cost-estimation)
- [Part 10: Interview Formula Cheat Sheet](#part-10-interview-formula-cheat-sheet)
- [Part 11: Estimation Approach in an Interview](#part-11-estimation-approach-in-an-interview)
- [Part 12: Practice Questions](#part-12-practice-questions)
- [Learning Roadmap](#learning-roadmap)

---

# Part 1: Storage Estimation

## 1. Understand storage units

The fundamental unit is the byte. For interviews, use **decimal units** (powers of 10) for simpler math.

| Unit | Bytes | Power of 10 |
|---|---|---|
| 1 KB | 1,000 | 10³ |
| 1 MB | 1,000,000 | 10⁶ |
| 1 GB | 1,000,000,000 | 10⁹ |
| 1 TB | 1,000,000,000,000 | 10¹² |
| 1 PB | 1,000,000,000,000,000 | 10¹⁵ |
| 1 EB | 1,000,000,000,000,000,000 | 10¹⁸ |

> **Note:** Real computing also uses binary units: 1 KiB = 1,024 bytes, 1 MiB = 1,024 KiB, 1 GiB = 1,024 MiB. Decimal is easier for estimation.

## 2. Typical sizes to memorize

| Item | Assumed size | Notes |
|---|---|---|
| Text character | **1 byte** | About one ASCII character |
| Smartphone photo | **4 MB** | Average assumed in our examples |
| HD video | **50 MB/min** | Assumed encoding bitrate |
| 4K video | **300 MB/min** | Assumed higher-quality encoding |

These are estimation assumptions, not fixed sizes. Real sizes depend on compression, resolution, format and bitrate.

## 3. Storage estimation formula

$$\text{Total Storage} = \text{Number of Files} \times \text{Average File Size}$$

For long-term storage:

$$\text{Total Storage} = \text{Daily Storage} \times \text{Retention Days}$$

### Example: Twitter storage

Assume:
- 500 million tweets per day.
- Each tweet takes 300 bytes.
- 10% of tweets contain an image.
- Each image is 4 MB.

**Step 1: Text storage**

$$500M \times 300B = 150\,GB/day$$

**Step 2: Image storage**

Number of images: $500M \times 10\% = 50M$

$$50M \times 4MB = 200\,TB/day$$

| Component | Daily storage |
|---|---|
| Text | 150 GB |
| Images | 200 TB |
| **Total** | **≈ 200.15 TB/day** |

Images dominate the storage requirement.

**Step 3: Annual storage**

$$200.15\,TB \times 365 \approx 73\,PB/year$$

This assumes the same daily upload rate all year.

### Architecture implication

Don't store large media files in relational database tables.

```mermaid
flowchart TD
    C["Angular / Mobile client"] --> G["API Gateway / Backend"]
    G --> P[("PostgreSQL<br/>tweet metadata, user IDs, image URLs")]
    G --> S[("S3 / Object storage<br/>images and videos")]
    S --> CDN["CDN<br/>delivers media closer to users"]
    CDN --> C
```

AWS implementation:
- PostgreSQL: Amazon RDS.
- Images/videos: Amazon S3.
- CDN: Amazon CloudFront.
- API routing: Application Load Balancer or API Gateway.

---

# Part 2: Bandwidth Estimation

## 4. Bits vs bytes

Storage is measured in **bytes**. Network bandwidth is measured in **bits per second**.

$$1\ Byte = 8\ bits$$

| Unit | Meaning |
|---|---|
| Mbps | Megabits per second |
| Gbps | Gigabits per second |
| MB/s | Megabytes per second |
| GB/s | Gigabytes per second |

$$1\,MB/s = 8\,Mbps \qquad 1\,GB/s = 8\,Gbps$$

**Remember:** MB and Mb are not the same.

## 5. Bandwidth estimation formula

$$\text{Bandwidth} = \frac{\text{Total Data Transferred}}{\text{Time}}$$

$$\text{Average Bandwidth} = \frac{\text{Daily Data}}{86{,}400}$$

A day has $24 \times 60 \times 60 = 86{,}400$ seconds. For mental math, approximate this as **100,000 seconds**. That underestimates the true average by about 13.6%.

### Example: YouTube bandwidth

Assume:
- 1 billion hours of video watched daily.
- HD video uses 50 MB/minute.

**Step 1: Hours to minutes:** $1B \times 60 = 60B$ minutes.

**Step 2: Total video data**

$$60B \times 50MB = 3{,}000B\ MB = 3{,}000\,PB/day$$

**Step 3: Average bandwidth** (using 100,000 s)

$$\frac{3000\,PB}{100000} = 30\,TB/s$$

**Step 4: Convert to bits**

$$30\,TB/s \times 8 = 240\,Tbps$$

Estimated average video delivery bandwidth: **240 Tbps** (simplified lecture assumptions). Using 86,400 s the result is about **278 Tbps**.

## 6. Peak bandwidth

Traffic is not uniform through the day.

$$Peak = Average \times 2\text{ to }3$$

| Metric | Bandwidth |
|---|---|
| Average | 100 Gbps |
| Peak multiplier | 3× |
| Required peak | 300 Gbps |

## 7. The 80/20 rule and caching

- About 20% of content can generate 80% of traffic.
- Popular videos and images get far more requests.
- Caching popular content reduces origin server traffic.

**Example:** users request 100,000 videos and the CDN cache hit ratio is 80%.

$$Cache\ Hits = 100{,}000 \times 80\% = 80{,}000$$

$$Origin\ Requests = 100{,}000 - 80{,}000 = 20{,}000$$

So 80% is served by the CDN and 20% reaches the origin.

> **Important:** A CDN hit reduces *origin* traffic, but the CDN still delivers the data to the user. It does not eliminate total internet bandwidth consumption.

---

# Part 3: Instagram Storage Estimation

## 8. Daily and yearly storage

Assume:
- 500 million daily active users.
- Each user uploads 2 photos per day.
- Each photo is 4 MB.

| Step | Calculation | Result |
|---|---|---|
| Daily uploads | 500M × 2 | 1B photos |
| Daily storage | 1B × 4 MB | 4 PB/day |
| Annual storage | 4 PB × 365 | 1,460 PB ≈ 1.46 EB/year |
| 5-year storage | 1.46 EB × 5 | 7.3 EB |

The lecture rounds this to 1.5 EB/year and 7.5 EB over five years.

## 9. Replication and backup

With three copies:

$$7.3\,EB \times 3 = 21.9\,EB \approx 22\,EB$$

- **Replication** keeps extra copies for availability and durability.
- **Backup** provides recovery from accidental deletion, corruption or ransomware.
- Replication is **not** a replacement for backup.

Production planning should also account for compression, deduplication, lifecycle policies, retention and storage overhead.

---

# Part 4: QPS Estimation

## 10. What is QPS?

**Queries Per Second**: how many requests a system processes every second.

| Term | Meaning |
|---|---|
| QPS | Queries per second |
| RPS | Requests per second |
| TPS | Transactions per second |
| RPM | Requests per minute |
| DAU | Daily Active Users |
| MAU | Monthly Active Users |

QPS and RPS are often used interchangeably, though QPS can specifically mean database queries.

$$Average\ QPS = \frac{Total\ Daily\ Requests}{86{,}400} \approx \frac{Daily\ Requests}{100{,}000}$$

## 11. Twitter read QPS

Assume 300 million DAU, each reading 100 tweets per day.

- Daily requests: $300M \times 100 = 30B$
- Average read QPS: $\frac{30B}{100{,}000} = 300{,}000$ (about 300K/s)
- Peak read QPS (3× multiplier): $300{,}000 \times 3 = 900{,}000$

## 12. Twitter write QPS

Assume 500 million tweets per day.

$$Average\ Write\ QPS = \frac{500M}{100{,}000} = 5{,}000$$

Peak write QPS: $5{,}000 \times 3 = 15{,}000$

### Read-to-write ratio

$$\frac{300{,}000}{5{,}000} = 60$$

| Metric | Value |
|---|---|
| Read QPS | 300K |
| Write QPS | 5K |
| Read:write | **60:1** |

### Architecture implication

For a read-heavy platform, optimize:
- Redis caching.
- CDN caching for media.
- Database read replicas.
- Efficient feed generation.
- Horizontal scaling of read APIs.

---

# Part 5: Server Estimation

## 13. How many requests can one server handle?

There is no universal answer. It depends on CPU and RAM, network bandwidth, application complexity, database calls, external API dependencies, response size, and concurrency and latency requirements.

Illustrative starting assumptions:

| Operation | Approx. QPS per server |
|---|---|
| Simple cached response | 50K–100K |
| Moderate API operations | 5K–10K |
| Complex database operations | 100–1K |
| ML inference | Highly workload-dependent |

These are not guaranteed hardware benchmarks.

## 14. Server estimation formula

$$Servers = \frac{Peak\ QPS}{Capacity\ per\ Server}$$

Example: peak 100,000 QPS, one server handles 10,000 QPS:

$$\frac{100{,}000}{10{,}000} = 10\ servers$$

That is at full assumed capacity, and production systems should not run at 100% utilization.

## 15. CPU utilization and redundancy

Assume a base of 10 servers, 70% target utilization, 20% redundancy buffer.

1. Utilization adjustment: $\frac{10}{0.70} = 14.29$
2. Add 20% redundancy: $14.29 \times 1.20 = 17.15$
3. Provision about **18 servers**.

General formula:

$$N = \left\lceil \frac{Peak\ Load}{Server\ Capacity \times Target\ Utilization} \times (1 + Buffer) \right\rceil$$

The 20% buffer is applied after the utilization adjustment.

> **Important:** The lecture's 172-server example uses a different sequence of adjustments and rounding. Always state your calculation method clearly.

## 16. Netflix server estimation

Assume 200 million subscribers, 50 million concurrent viewers at peak, and 10,000 concurrent streams per server.

| Step | Calculation | Result |
|---|---|---|
| Concurrency | 50M / 200M | 25% streaming at once |
| Streaming servers | 50M / 10,000 | 5,000 |
| +20% buffer | 5,000 × 1.2 | 6,000 |
| +10% buffer | 6,000 × 1.1 | **6,600** |

This is based on the lecture's hypothetical streams-per-server assumption.

> **Real-world correction:** Netflix-style delivery relies heavily on CDNs and distributed edge caching. 6,600 should not be read as the number of centralized application servers needed to deliver all video streams.

## 17. Other Netflix services

| Service | Responsibility | Example infrastructure |
|---|---|---|
| Authentication | Login and token validation | API servers |
| Recommendation | Personalized content | ML inference services |
| User profile | Preferences and watch history | Backend + database |
| Billing | Subscription payments | Transaction services |
| Streaming | Video delivery | CDN + edge infrastructure |

Example: authentication needs 1 million QPS at 10,000 QPS per server:

$$\frac{1{,}000{,}000}{10{,}000} = 100\ servers$$

That is before utilization and redundancy allowances. Recommendation servers depend on model size, inference latency, GPU/CPU capacity and caching.

---

# Part 6: Database Capacity Estimation

## 18. PostgreSQL connections

Assume one PostgreSQL instance supports 200 active connections, and each request holds a connection for 100 ms.

One connection can process $\frac{1}{0.1} = 10$ requests/s, so:

$$200 \times 10 = 2{,}000\ requests/s\ (theoretical)$$

> **200 concurrent connections do not automatically mean 2,000 successful queries per second.** Real throughput depends on query complexity, indexes, locks, CPU, disk I/O and transaction duration.

### What if we need 100,000 QPS?

Under the simplified assumption: $\frac{100{,}000}{2{,}000} = 50$ database instances. This is generally not a sensible first solution. Optimize the database architecture instead.

## 19. Database optimization techniques

1. **Redis caching**: serve frequently accessed data from memory instead of querying PostgreSQL repeatedly.
2. **Connection pooling**: reuse connections rather than opening one per API request.
3. **Read replicas**: distribute read traffic across multiple instances.
4. **Sharding**: split data across partitions when one database cannot handle the workload.

### 90% cache hit ratio

Incoming traffic 100,000 QPS, cache hit ratio 90%:

- Cache hits: $100{,}000 \times 0.90 = 90{,}000$
- Database requests: $100{,}000 \times 0.10 = 10{,}000$

That is a **90% reduction** in database traffic (100K to 10K QPS), assuming all requests are cacheable and each miss causes one database request.

> **Connection pooling does not reduce the number of queries by itself.** It reduces connection-management overhead. Caching is what reduces query traffic.

---

# Part 7: Geographic Distribution

## 20. Multi-region server estimation

Suppose the application needs 1,000 servers globally.

| Region | Traffic | Base servers | With 20% buffer |
|---|---|---|---|
| USA | 30% | 300 | 360 |
| Europe | 25% | 250 | 300 |
| Asia | 35% | 350 | 420 |
| Other | 10% | 100 | 120 |
| **Total** | **100%** | **1,000** | **1,200** |

Why distribute geographically?
- Lower latency.
- Better availability.
- Disaster recovery.
- Regional compliance.
- Shorter distance between users and services.

### AWS architecture example

- Route 53 for DNS-based routing.
- AWS WAF for web protection.
- ALB for regional application traffic.
- EC2 or ECS for backend services.
- ElastiCache for caching.
- RDS or Aurora for relational data.
- CloudFront for content delivery.

Multi-region database writes and replication need additional consistency and failover planning.

---

# Part 8: Hardware Capacity Cheat Sheet

## 21. Numbers worth remembering

| Component | Rough estimate |
|---|---|
| CPU core | 1K–10K simple operations/sec |
| 32-core server | 30K–300K simple operations/sec |
| Network interface | 10 Gbps / 25 Gbps |
| SSD | ~100K IOPS (device-dependent) |
| HDD | ~100–200 IOPS |
| Database connections | Workload-dependent |
| Cached API server | 50K–100K QPS (illustrative) |

IOPS = Input/Output Operations Per Second.

Hardware specs alone cannot establish application QPS. Benchmark your actual workload.

---

# Part 9: Cost Estimation

## 22. Infrastructure cost

Suppose one cloud server costs \$100–\$500/month and you need 1,000 servers:

- Minimum: 1,000 × \$100 = \$100,000/month
- Maximum: 1,000 × \$500 = \$500,000/month

| Servers | Monthly at \$100 | Monthly at \$500 |
|---|---|---|
| 100 | \$10,000 | \$50,000 |
| 500 | \$50,000 | \$250,000 |
| 1,000 | \$100,000 | \$500,000 |
| 2,000 | \$200,000 | \$1M |

These are hypothetical compute-only estimates. Actual AWS cost depends on instance types, region, discounts, storage, data transfer, load balancing and other services.

### Why optimization matters

If infrastructure costs \$1M/month, a 20% reduction saves \$200,000/month, or **\$2.4M per year**.

---

# Part 10: Interview Formula Cheat Sheet

## 23. Formulas

| Calculation | Formula |
|---|---|
| Daily storage | Files/day × average file size |
| Annual storage | Daily storage × 365 |
| Replicated storage | Base storage × number of copies |
| Average bandwidth | Total data / seconds |
| Peak bandwidth | Average bandwidth × peak multiplier |
| Average QPS | Daily requests / 86,400 |
| Peak QPS | Average QPS × peak multiplier |
| Server count | Peak QPS / server capacity |
| Utilization-adjusted servers | Required servers / target utilization |
| Cache misses | Requests × (1 − hit ratio) |
| Concurrent users | Total users × concurrency percentage |
| Infrastructure cost | Number of servers × monthly cost per server |

## 24. Numbers to memorize

| Value | Meaning |
|---|---|
| 1,000 | KB per MB, and MB per GB |
| 8 | Bits per byte |
| 86,400 | Seconds per day |
| 2–3× | Peak multiplier |
| 60–70% | Target CPU utilization |
| 80/20 | Caching heuristic |
| 3 copies | Illustrative redundancy |

---

# Part 11: Estimation Approach in an Interview

## 25. The four-step framework

```mermaid
flowchart LR
    A["1. Users and traffic<br/>DAU, requests/user,<br/>read/write ratio, concurrency"] --> B["2. Storage and bandwidth<br/>file sizes, retention,<br/>replication, transfer"]
    B --> C["3. QPS and servers<br/>avg/peak QPS, capacity,<br/>utilization, redundancy"]
    C --> D["4. Architecture<br/>cache, replicas, CDN,<br/>LB, sharding, multi-region"]
```

**Example: a social media app with 10M DAU**

| Area | What to estimate |
|---|---|
| Traffic | Read QPS, write QPS, peak QPS |
| Storage | Photos, videos, metadata |
| Bandwidth | Upload and download traffic |
| Infrastructure | App servers, databases, cache |
| Production architecture | Load balancer + API + Redis + PostgreSQL + object storage + CDN |

## 26. Important corrections to remember

The lecture is good for learning mental math, but don't blindly memorize every assumption.

| Lecture statement | Clarification |
|---|---|
| Divide by 100,000 seconds | Use 86,400 for accurate average QPS/bandwidth |
| Three copies of data | Replication and backup are separate requirements |
| 200 PostgreSQL connections = 2K QPS | Only under the simplified 100 ms connection-holding assumption |
| One server handles 10K QPS | Depends on the actual workload, so benchmark |
| 10% extra servers handles failures | Failure tolerance needs explicit N+1 or N+N planning |
| 80/20 caching | A useful heuristic, not a universal law |
| Video server count | CDN/edge delivery must be considered |

Three related but **not interchangeable** metrics:

- **Concurrency**: how many requests or sessions are active at once.
- **Throughput**: how many requests complete per second.
- **Latency**: how long an individual request takes.

---

# Part 12: Practice Questions

Try these without a calculator.

**Q1. A platform stores 100 million photos daily, each 4 MB. What is daily storage?**
Options: 40 TB / 400 TB / 4 PB / 40 PB
**Answer: 400 TB.** 100M × 4 MB = 400 million MB = 400 TB.

**Q2. A system receives 10 billion requests daily. What is the approximate average QPS using 100,000 seconds?**
Options: 10,000 / 100,000 / 1 million / 10 million
**Answer: 100,000.** 10B / 100,000 = 100,000 QPS.

**Q3. A system receives 50,000 QPS and each server handles 5,000 QPS. How many servers at full capacity?**
Options: 5 / 10 / 15 / 20
**Answer: 10.** 50,000 / 5,000 = 10.

**Q4. A service has 100,000 requests/sec and an 80% cache hit ratio. How many requests reach the database (one query per miss)?**
Options: 80,000 / 50,000 / 20,000 / 10,000
**Answer: 20,000.** 100,000 × (1 − 0.8) = 20,000 requests/sec.

**Q5. A system needs 100 TB of storage. How much is needed for three full copies?**
Options: 100 TB / 200 TB / 300 TB / 400 TB
**Answer: 300 TB**, excluding separate backup requirements.

**Q6. A service has 200,000 average QPS and a 3× peak multiplier. What is peak QPS?**
Options: 200,000 / 400,000 / 600,000 / 800,000
**Answer: 600,000.** 200,000 × 3 = 600,000.

---

# Learning Roadmap

After mastering these calculations, the natural next topics are:

1. Four-step system design framework.
2. Functional vs non-functional requirements (see [`Functional vs Non-Functional Requirements`](../Functional%20vs%20Non-Functional%20Requirements/README.md)).
3. API design and database schema.
4. Load balancing and horizontal scaling.
5. Caching strategies.
6. Database replication and sharding.
7. Message queues and asynchronous processing.
8. Consistency, availability and partition tolerance.
9. High availability and disaster recovery.
10. Monitoring, observability and capacity planning.

**Recommendation:** practise the Twitter and Instagram examples until you can calculate storage, bandwidth and QPS independently in 5–10 minutes. Then move on to full architecture design. This gives a strong foundation for designing enterprise systems such as banking applications, social platforms and video streaming services.
