# How Big Tech Prevents Cache Stampede | Locking & Double-Check Locking (System Design)

**Complete Guide: Cache Stampede, Locking, Double-Check Locking, Redis, Request Coalescing & System Design**

This guide covers six topics, starting at beginner level and moving towards enterprise backend architecture.

One practical example is used throughout:

> An e-commerce application where **10,000 users open the same popular product page simultaneously**.

**Technology stack**

- Backend: Python + FastAPI
- Cache: Redis
- Database: PostgreSQL
- Architecture: Multiple FastAPI instances behind a Load Balancer

## Table of Contents

1. [What is Cache Stampede?](#1-what-is-cache-stampede)
2. [Real-time Example: 10,000 Users Accessing One Product](#2-real-time-example-10000-users-accessing-one-product)
3. [Locking: How Does It Work?](#3-locking-how-does-it-work)
4. [Double-Check Locking: Why Do We Need It?](#4-double-check-locking-why-do-we-need-it)
5. [Implementation: FastAPI + Redis + PostgreSQL](#5-implementation-fastapi--redis--postgresql)
6. [Request Coalescing](#6-request-coalescing-can-we-avoid-making-everyone-wait)
7. [Enterprise System Design](#7-enterprise-system-design-how-do-we-combine-everything)
8. [System Design Interview Questions and Answers](#8-system-design-interview-questions-and-answers)
9. [Practical Test Cases](#9-practical-test-cases-how-would-you-test-this-architecture)
10. [Final Comparison](#10-final-comparison-what-should-you-use-and-when)
11. [What You Should Remember](#11-what-you-should-remember)

---

## 1. What is Cache Stampede?

First, understand how caching normally works. Imagine the application has this product:

```json
{
  "product_id": 101,
  "name": "iPhone",
  "price": 70000,
  "stock": 25
}
```

Without caching, every request goes to PostgreSQL.

### Normal cache flow

```mermaid
flowchart TD
    A[User requests product] --> B[Check Redis Cache]
    B -->|Cache HIT| C[Return cached data<br/>No database query]
    B -->|Cache MISS| D[Fetch from database]
    D --> E[Update Redis]
    E --> F[Return data]
```

### The problem

Suppose Redis stored the product data with a **TTL (Time To Live) of 10 minutes**. After 10 minutes the cache expires. Suddenly, 10,000 users request the same product.

| Request | Cache result | What happens |
|---|---|---|
| User 1 | MISS | Queries PostgreSQL |
| User 2 | MISS | Queries PostgreSQL |
| User 3 | MISS | Queries PostgreSQL |
| User 4 | MISS | Queries PostgreSQL |
| ... | MISS | Queries PostgreSQL |
| User 10,000 | MISS | Queries PostgreSQL |

The database receives 10,000 identical queries. This is called **Cache Stampede**.

<img src="./imgs/sample request same data.png" />

### Why is it dangerous?

1. Database CPU usage increases.
2. Database connections become exhausted.
3. Query response time increases.
4. Other application requests become slow.
5. The database may become unavailable.

> **Key observation:** We don't need 10,000 database queries. We need just **one** query to rebuild the cache.

---

## 2. Real-time Example: 10,000 Users Accessing One Product

### Scenario A: Without any protection

```text
10,000 simultaneous requests
        |
10,000 cache misses
        |
PostgreSQL: 10,000 queries
```

### Scenario B: With locking

```text
10,000 simultaneous requests
        |
Redis distributed lock
        |
One request acquires the lock
        |
Other requests wait and retry cache reads
        |
One request fetches PostgreSQL data
        |
Redis cache updated
        |
All waiting requests read the updated cache
```

The database workload can be reduced from 10,000 queries to **one** query for that cache key during a successful regeneration.

<img src="./imgs/only one database query.png" />

<img src="./imgs/one db query everyone else reads.png" />

> **Important:** This assumes the lock doesn't expire prematurely and the requests share the same distributed lock.

---

## 3. Locking: How Does It Work?

A **lock** allows only one request to perform a particular operation at a time.

<img src="./imgs/locking gate.png" />

Think of a public washroom with one key:

- Person 1 gets the key.
- Person 2 must wait.
- Person 3 must wait.
- Person 1 finishes and returns the key.
- Another person can now enter.

The same idea applies to cache rebuilding.

### Step-by-step execution

| Step | Request 1 | Request 2 |
|---|---|---|
| 1 | Cache MISS | |
| 2 | Acquires lock | |
| 3 | Queries DB | Cache MISS |
| 4 | Updates cache | Cannot acquire lock |
| 5 | Releases lock | Waits/retries cache |
| 6 | Returns result | Reads cache HIT |

The important thing is that **Request 2 must not independently query the database**.

### How Locking Works Inside a Backend System – Step by Step

Let's number every point from the video transcript and explain what happens inside the backend.

<img src="./imgs/lock inside a backend system.png" />

#### 1. Cache has expired

<img src="./imgs/Cache has expired.png" />

Imagine an e-commerce application.

Product 101 is stored in Redis, but its cache TTL has expired.

```text
Redis:
product:101 → EXPIRED
```

Now a user opens the product page.

#### 2. First user sends a request

The request reaches the backend.

```text
User 1
   |
   v
FastAPI Backend
   |
   v
Check Redis Cache
```

The backend tries to find `product:101` in Redis.

#### 3. Backend gets a Cache MISS

<img src="./imgs/Backend gets a Cache MISS.png" />

Redis doesn't contain the product data because the cache has expired.

```text
Redis GET product:101

Result: NULL
```

Normally, the backend would query PostgreSQL immediately.

But we don't want thousands of requests to do that.

Instead, the backend first tries to acquire a lock.

<img src="./imgs/tries to acquire a lock.png" />

#### 4. First request acquires the lock

<img src="./imgs/First request acquires the lock.png" />

The backend asks Redis for permission to rebuild the cache.

For example:

```text
SET lock:product:101 token-123 NX PX 15000
```

Redis successfully creates the lock.

```text
Lock acquired
```

Request 1 now owns the lock.

#### 5. First request becomes responsible for rebuilding the cache

<img src="./imgs/rebuilding the cache.png" />

Request 1 performs three operations:

1. Fetches the latest product information from PostgreSQL.
2. Stores the product information in Redis.
3. Releases the lock.

```text
FastAPI
   |
   |----> PostgreSQL
   |       Fetch product 101
   |
   |----> Redis
           Store product 101
           Release lock
```
<img src="./imgs/Releases the lock.png" />

#### 6. Cache becomes fresh again

Redis now contains the latest product information.

<img src="./imgs/Cache becomes fresh again.png" />

```json
{
  "product_id": 101,
  "name": "iPhone",
  "price": 70000
}
```

The cache is available again.

#### 7. Second user sends a request

Now imagine User 2 arrives while User 1 is still fetching data from PostgreSQL.

User 2 also checks Redis.

#### 8. Second request gets Cache MISS

Why?

Because User 1 hasn't finished updating Redis yet.

```text
User 2
   |
   v
FastAPI Backend
   |
   v
Redis GET product:101
   |
   v
NULL
```
<img src="./imgs/Second request gets Cache MISS.png" />

#### 9. Second request tries to acquire the lock

<img src="./imgs/Second request tries to acquire the lock.png" />

User 2 also asks Redis:

```text
SET lock:product:101 token-456 NX PX 15000
```

But Redis already has:

```text
lock:product:101 = token-123
```

Therefore, Redis rejects User 2's lock acquisition.

```text
Lock acquisition failed
```
<img src="./imgs/Lock acquisition failed.png" />

#### 10. Second request waits

User 2 must not independently query PostgreSQL.

Instead, it waits and checks whether the cache has been rebuilt.

<img src="./imgs/Second request waits.png" />

#### 11. Third and fourth requests arrive

The same thing happens.

| Request | Cache | Lock | Action |
|---|---|---|---|
| User 1 | MISS | Acquired | Queries DB |
| User 2 | MISS | Failed | Waits |
| User 3 | MISS | Failed | Waits |
| User 4 | MISS | Failed | Waits |

#### 12. All new requests wait

Imagine 10,000 users are requesting the same product.

- Request 1 owns the lock.
- Requests 2–10,000 cannot acquire it.
- They wait or periodically check Redis.

Only Request 1 is responsible for rebuilding the cache.

<img src="./imgs/All new requests wait.png" />

Every new request waits because someone else is already fetching the data. Now the first request finishes. The cache has been updated. The lock is released.

#### 13. First request finishes

Request 1 completes its work:

1. Receives product data from PostgreSQL.
2. Updates Redis.
3. Releases the lock.
4. Returns the response to User 1.

Now the lock is available again.

<img src="./imgs/First request finishes.png" />

#### 14. Waiting requests continue

<img src="./imgs/Waiting requests continue.png" />

#### 15. But now something interesting happens
Instead of going to the database, they read the data directly from the cache.

<img src="./imgs/Waiting requests reach from cache.png" />

The database is no longer needed. Think about what we achieved. 10,000 users requested the same data. Without locking, the database received 10,000 queries. With locking, the database received only one query.
Every other request simply reused the same cacheed result. This is exactly why locking is one of the most common techniques used to prevent cash stampede.

<img src="./imgs/One database query thousands of cache reads.png" />

#### 16. Database receives only one query

Compare the two scenarios:

| Scenario | Database queries |
|---|---|
| Without locking | 10,000 |
| With successful locking | 1 |

99.99% fewer database queries.

Calculation:

$$
\frac{10000-1}{10000}\times100=99.99\%
$$

#### 17. Why locking prevents Cache Stampede

Because only one request is allowed to rebuild the cache while other requests reuse the newly generated result.

This protects PostgreSQL from unnecessary repeated queries.

#### 18. The next important question

The video now introduces an important question:

<img src="./imgs/How do waiting requests know that the cache has already been updated.png" />

How do waiting requests know that the cache has already been updated?

There are two possible approaches:

- Continue checking Redis periodically until the data appears.
- Use a notification mechanism to inform waiting requests that the cache is ready.

The first approach is commonly implemented through polling.

This leads us to the next concept: Double-Check Locking.

<img src="./imgs/double check lock coding 1.png" />

<img src="./imgs/why double check matters.png" />

But locking is not perfect. Waiting requests increase response time. If rebuilding the cache takes longer than expected, every waiting request also waits longer. So locking solves one problem but introduces another trade-off. That is exactly how system design works. Every solution has advantages and every solution has costs.

<img src="./imgs/Longer rebuild longer wait.png" />

### Important clarification: Locking does not mean all requests automatically wait inside Redis

In a real backend implementation, there are different ways to handle this:
- Poll Redis periodically to see whether the cache is updated.
- Wait for a notification that the result is ready.
- Use a shared in-flight operation.
- Return a controlled temporary response if the wait exceeds a deadline.
A Redis lock itself does not automatically queue and hold all waiting HTTP requests. The backend application implements that waiting/retry behavior.

### Check your understanding
1. 10,000 users request the same expired cache entry. Which request gets permission to rebuild the cache?
i) All 10,000 requests
ii) Only the request that successfully acquires the lock
iii) The database selects a request

Correct : The lock allows one request to become responsible for rebuilding the cache.

2. Request 2 gets a cache miss, but Request 1 already owns the lock. What should Request 2 do?
i) Immediately query PostgreSQL
ii) Delete Request 1's lock
iii) Wait or retry checking the cache

Correct : Request 2 must not perform the same database work while Request 1 owns the lock.

3. Request 1 updates Redis and releases the lock. What should the waiting requests do?
i) Read the updated cache
ii) Always query PostgreSQL
iii) Rebuild the cache again

Correct : The cache now contains fresh data, so waiting requests should read it.

4. What is the main disadvantage of locking mentioned in the video?
i) It deletes database records
ii) Waiting requests can experience increased response time
iii) It prevents Redis from storing data

Correct : Locking reduces database load but waiting requests can experience higher latency.


### What is a distributed lock?

Now imagine three FastAPI servers:

- Server 1 receives Request 1.
- Server 2 receives Request 2.
- Server 3 receives Request 3.

A normal Python threading lock will **not** coordinate all three servers, because each server has its own memory and its own Python process.

We need a shared locking mechanism. A **Redis distributed lock** solves this coordination problem:

```text
SET lock:product:101 unique-token NX PX 15000
```

| Redis command part | Purpose |
|---|---|
| `SET` | Create a lock key |
| `lock:product:101` | Lock for product 101 |
| `unique-token` | Unique ownership token |
| `NX` | Create only if the key doesn't exist |
| `PX 15000` | Lock expires after 15,000 milliseconds |

Only one server can successfully create this lock at a time. The unique token ensures that one request doesn't accidentally release another request's lock.

---

## 4. Double-Check Locking: Why Do We Need It?

This is one of the most important concepts in this topic.

### Incorrect implementation

```python
if cache_miss:
    acquire_lock()
    data = fetch_from_database()
    update_cache(data)
    release_lock()
```

At first glance it looks correct, but there is a hidden problem. Consider this timeline:

**Request 1**

1. Checks Redis.
2. Cache MISS.
3. Acquires lock.
4. Starts fetching data from PostgreSQL.

**Request 2**

1. Checks Redis.
2. Cache MISS.
3. Tries acquiring lock.
4. Fails because Request 1 owns the lock.
5. Waits.

**Request 1 finishes**

1. Updates Redis.
2. Releases lock.

**Request 2 wakes up**

Here is the problem: if Request 2 immediately queries PostgreSQL, it performs unnecessary work. The cache has already been updated by Request 1.

### Correct implementation: Double-Check Locking

We check the cache **twice**.

```mermaid
flowchart TD
    A[1. Check Redis cache] -->|HIT| R[Return cached data]
    A -->|MISS| B[Acquire lock]
    B --> C[2. Check Redis AGAIN]
    C -->|HIT: another request rebuilt it| R
    C -->|MISS| D[Fetch PostgreSQL data]
    D --> E[Update Redis]
    E --> F[Release lock]
    F --> G[Return response]
```

**Why does the second check work?** While Request 2 was waiting for the lock, Request 1 may already have rebuilt the cache. The second check prevents Request 2 from repeating the database operation.

> **Rule to remember:**
> First cache check → Acquire lock → Second cache check → Database query only if necessary.

---

## 5. Implementation: FastAPI + Redis + PostgreSQL

### Architecture

```mermaid
flowchart TD
    FE[Angular Frontend<br/>Product page request] --> LB[Load Balancer]
    LB --> F1[FastAPI 1]
    LB --> F2[FastAPI 2]
    LB --> F3[FastAPI 3]
    F1 --> R[(Redis<br/>Product cache + distributed lock)]
    F2 --> R
    F3 --> R
    F1 --> P[(PostgreSQL<br/>Source of truth)]
    F2 --> P
    F3 --> P
```

### Step 1. Install dependencies

```bash
pip install fastapi uvicorn redis asyncpg
```

### Step 2. Create Redis connection

`redis_client.py`

```python
import redis.asyncio as redis

redis_client = redis.from_url(
    "redis://localhost:6379",
    decode_responses=True
)
```

### Step 3. Implement distributed lock

We need two operations: acquire the lock, and release it safely.

```python
import uuid

async def acquire_lock(redis_client, lock_key):
    token = str(uuid.uuid4())

    acquired = await redis_client.set(
        lock_key,
        token,
        nx=True,
        px=15000
    )

    if acquired:
        return token

    return None
```

`NX` and `PX` ensure:

- Only one owner at a time.
- The lock has an expiration time.
- An abandoned lock does not remain forever.

Now release the lock safely:

```python
RELEASE_LOCK = """
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('del', KEYS[1])
else
    return 0
end
"""

async def release_lock(redis_client, lock_key, token):
    await redis_client.eval(
        RELEASE_LOCK,
        1,
        lock_key,
        token
    )
```

**Why a Lua script?** Imagine:

- Request 1 acquires a lock.
- Request 1 takes longer than expected and its lock expires.
- Request 2 acquires a new lock.
- Request 1 finally finishes.

If Request 1 simply executed `DEL lock_key`, it could delete Request 2's lock. The Lua script checks ownership before deleting, atomically.

### Step 4. Implement Double-Check Locking

`main.py` (complete simplified implementation)

```python
import asyncio
import json
import uuid

from fastapi import FastAPI, HTTPException

from redis_client import redis_client

app = FastAPI()

CACHE_TTL = 600
LOCK_TTL_MS = 15000

RELEASE_LOCK = """
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('del', KEYS[1])
else
    return 0
end
"""


async def acquire_lock(redis_client, lock_key):
    token = str(uuid.uuid4())
    acquired = await redis_client.set(
        lock_key,
        token,
        nx=True,
        px=LOCK_TTL_MS
    )
    return token if acquired else None


async def fetch_product_from_db(product_id: int):
    # Replace with a real asyncpg query against PostgreSQL
    ...


@app.get("/products/{product_id}")
async def get_product(product_id: int):
    cache_key = f"product:{product_id}"
    lock_key = f"lock:product:{product_id}"

    # STEP 1: First cache check
    cached = await redis_client.get(cache_key)
    if cached:
        return json.loads(cached)

    # STEP 2: Try acquiring distributed lock
    token = await acquire_lock(redis_client, lock_key)

    if token:
        try:
            # STEP 3: Second cache check
            cached = await redis_client.get(cache_key)
            if cached:
                return json.loads(cached)

            # STEP 4: Fetch from PostgreSQL
            product = await fetch_product_from_db(product_id)

            # STEP 5: Update Redis
            await redis_client.set(
                cache_key,
                json.dumps(product),
                ex=CACHE_TTL
            )
            return product

        finally:
            # STEP 6: Release only our own lock
            await redis_client.eval(RELEASE_LOCK, 1, lock_key, token)

    # STEP 7: Another request owns the lock.
    # Wait and repeatedly check the cache.
    for _ in range(50):
        await asyncio.sleep(0.1)
        cached = await redis_client.get(cache_key)
        if cached:
            return json.loads(cached)

    # Do not send a synchronized wave to PostgreSQL.
    raise HTTPException(
        status_code=503,
        detail="Product cache is being rebuilt. Retry shortly."
    )
```

> This is an educational implementation. Production deployments should also handle Redis failures, database timeouts, lock renewal, cancellation, metrics and retry policies.

### Step 5. What happens when 10,000 users call the API?

Suppose the product cache has expired.

| Time | Event |
|---|---|
| 0 ms | 10,000 requests arrive |
| 5 ms | Request 1 acquires Redis lock |
| 10 ms | Other requests fail lock acquisition |
| 15 ms | Request 1 checks cache again |
| 20 ms | Request 1 queries PostgreSQL |
| 2 seconds | PostgreSQL returns product |
| 2,010 ms | Request 1 updates Redis |
| 2,015 ms | Request 1 releases lock |
| Afterward | Waiting requests read Redis |

The database only needs to rebuild that product cache **once**, assuming the lock remains valid throughout the operation.

### Important production considerations

**1. Lock expiration**

We used 15 seconds. What if the database takes 20 seconds? The lock expires while Request 1 is still working, and Request 2 may acquire a new lock and also query the database.

Solutions:

- Choose an appropriate lock TTL.
- Set database timeouts.
- Renew the lock while the owner is working.
- Use fencing tokens when stale lock owners could cause correctness problems.

**2. Waiting requests**

Don't make 10,000 requests sleep for a long time without limits. Use:

- Bounded waiting.
- Small randomized retry intervals (jitter).
- Request timeouts.
- Concurrency limits.
- Graceful 503 responses when necessary.

**3. Redis failure**

If Redis is unavailable, don't automatically allow all requests to query PostgreSQL. Use a controlled fallback policy, such as database concurrency limits, stale data where acceptable, or temporary failure responses.

**4. Lock correctness**

A Redis lock with `SET NX PX` and token-checked release is a useful coordination mechanism, but it is **not** a universal guarantee of distributed correctness. For operations where stale lock holders could overwrite newer results, use fencing tokens or another stronger coordination strategy.

---

## 6. Request Coalescing: Can We Avoid Making Everyone Wait?

Instead of making hundreds of requests wait individually, can we merge identical requests into one operation? The answer is **Request Coalescing**.

### The difference

- **Locking:** Multiple requests try to acquire a lock. One request wins, and others wait or retry.
- **Request Coalescing:** Multiple identical requests are combined into one shared operation. All callers receive the result of that operation.

### Real-world example

Suppose these requests arrive:

```text
Request 1 → Product 101
Request 2 → Product 101
Request 3 → Product 101
Request 4 → Product 101
Request 5 → Product 101
```

Instead of starting five database queries, the backend creates one shared operation:

```text
                 Product 101
                      |
                Shared Future
                      |
                Database Query
                      |
                Product Result
                      |
          -----------------------
          |    |    |    |      |
          R1   R2   R3   R4     R5
```

All five requests receive the same result.

### Python implementation using asyncio

Python's `asyncio` allows multiple coroutines to `await` the same Future/Task. Simple single-process implementation:

```python
import asyncio

inflight = {}

async def fetch_product(product_id):
    await asyncio.sleep(2)
    return {
        "product_id": product_id,
        "name": "iPhone",
        "price": 70000
    }

async def get_product_coalesced(product_id):
    if product_id not in inflight:
        task = asyncio.create_task(fetch_product(product_id))
        inflight[product_id] = task

    task = inflight[product_id]

    try:
        return await task
    finally:
        if task.done():
            if inflight.get(product_id) is task:
                del inflight[product_id]
```

> This is an educational single-process example. In production, protect creation and cleanup with an `asyncio.Lock` or an appropriate single-flight abstraction to avoid races.

### Very important limitation

This implementation works **only within one Python process**. With three FastAPI servers:

- Server 1 has its own `inflight` dictionary.
- Server 2 has its own `inflight` dictionary.
- Server 3 has its own `inflight` dictionary.

Each server might start its own database query. For cross-server coordination, use a shared distributed mechanism, such as Redis-based locking and result publication, or another distributed single-flight implementation.

### Locking vs Request Coalescing

| Feature | Locking | Request Coalescing |
|---|---|---|
| Main purpose | Control access | Merge identical work |
| Multiple requests | Wait for lock | Share one result |
| Database queries | One during valid lock ownership | One per shared operation scope |
| Coordination | Lock mechanism | Shared operation/future |
| Implementation | Redis lock | Single-flight mechanism |
| Multiple servers | Distributed lock required | Distributed coordination required |

---

## 7. Enterprise System Design: How Do We Combine Everything?

A production-style e-commerce caching architecture:

```mermaid
flowchart TD
    U[Angular Frontend] --> CDN[CDN]
    CDN --> LB[Load Balancer]
    LB --> API[FastAPI Cluster]
    API --> RC[(Redis Cluster<br/>Product cache)]
    API --> RL[(Redis lock)]
    API --> PG[(PostgreSQL)]
    API -.-> OT[OpenTelemetry]
    OT -.-> PR[Prometheus]
    PR -.-> GR[Grafana]
```

### Architecture components

| Component | Responsibility |
|---|---|
| Angular frontend | Sends product requests |
| CDN | Caches suitable public content |
| Load Balancer | Distributes requests |
| FastAPI cluster | Processes backend requests |
| Redis Cluster | Stores product cache |
| Redis lock | Coordinates cache rebuilding |
| PostgreSQL | Stores authoritative product data |
| OpenTelemetry | Collects traces and metrics |
| Prometheus | Monitors system health |
| Grafana | Displays dashboards |

### Complete request lifecycle

1. User requests product 101.
2. CDN checks whether it has a valid cached response.
3. If not, the request reaches the load balancer.
4. Load balancer selects a FastAPI server.
5. FastAPI checks Redis.
6. If cache HIT, return immediately.
7. If cache MISS, try acquiring the distributed lock.
8. Lock owner checks the cache again.
9. If still missing, query PostgreSQL.
10. Store the result in Redis.
11. Release the lock.
12. Other requests read the updated cache.

### Additional enterprise protection techniques

Locking is not the only protection you should consider.

| Technique | What it solves |
|---|---|
| Distributed locking | Prevents multiple servers rebuilding the same key |
| Double-check locking | Prevents redundant DB queries after waiting |
| Request coalescing | Shares one in-flight computation |
| TTL jitter | Prevents many keys expiring simultaneously |
| Stale-while-revalidate | Serves old-but-acceptable data while refreshing |
| Rate limiting | Controls incoming request volume |
| Circuit breaker | Prevents repeated calls to an unhealthy dependency |
| DB connection pool | Limits database connections |
| Concurrency limiter | Controls simultaneous expensive operations |

### What is TTL jitter?

Imagine 100,000 products all have exactly a 10-minute cache TTL. Many keys could expire around the same time. Instead, use a random TTL:

```python
import random

ttl = 600 + random.randint(0, 120)
```

Now cache entries expire over a range of 10–12 minutes, reducing synchronized expiration across different cache keys.

### What is Stale-While-Revalidate?

Suppose your cached product data is slightly old but still acceptable to display. Instead of forcing every user to wait for a fresh database query:

1. Serve the existing cached value.
2. Start a background refresh.
3. Update Redis when fresh data is available.
4. Future requests receive the updated value.

This is useful for product catalogs, news feeds and other data where a short delay in freshness is acceptable.

It is **not** suitable for every operation. For example, displaying stale stock availability or stale account balances may cause serious business problems.

---

## 8. System Design Interview Questions and Answers

**Q1. What is Cache Stampede?**
Cache Stampede happens when a cache entry expires and multiple requests simultaneously try to fetch the same data from the database, creating excessive database load.

**Q2. How do you prevent Cache Stampede?**
Use distributed locking, double-check locking, request coalescing, TTL jitter and stale-while-revalidate.

**Q3. Why do we need Redis distributed locking?**
Because our application may have multiple backend instances. A normal in-memory lock cannot coordinate different servers. Redis provides a shared coordination mechanism.

**Q4. Why do we need Double-Check Locking?**
Because another request might rebuild the cache while our request is waiting for the lock. Checking the cache again avoids unnecessary database queries.

**Q5. What happens if the lock owner crashes?**
The lock should have an expiration time (TTL). If the owner crashes, Redis eventually removes the expired lock, allowing another request to acquire it.

**Q6. What happens if the lock expires before the database query finishes?**
Another request might acquire the lock while the original request is still running, causing duplicate database queries. Use lock renewal, suitable timeouts and fencing tokens where necessary.

**Q7. Why do we need a unique token for Redis locks?**
To ensure that a request releases only the lock it owns. Otherwise, an expired lock might be acquired by another request and accidentally deleted by the previous owner.

**Q8. What is Request Coalescing?**
It combines identical concurrent requests into one shared operation. Instead of executing the same expensive computation multiple times, callers share its result.

**Q9. Is Request Coalescing the same as Distributed Locking?**
No. Locking controls access to a critical operation. Request coalescing shares one in-flight computation among callers. Both can reduce duplicate work.

**Q10. How do you prevent database overload if Redis goes down?**
Use database concurrency limits, circuit breakers, rate limiting, controlled fallback and graceful failures. Never allow every incoming request to bypass Redis and overload PostgreSQL.

---

## 9. Practical Test Cases: How Would You Test This Architecture?

| Test | Scenario | Expected result |
|---|---|---|
| TC1 | Cache HIT | No DB query |
| TC2 | One cache MISS | One DB query |
| TC3 | 100 concurrent requests for same key | One cache rebuild |
| TC4 | Lock already acquired | Other requests wait/retry |
| TC5 | Cache updated while waiting | Waiting request reads cache |
| TC6 | Lock owner crashes | Lock expires and another request can acquire it |
| TC7 | DB takes longer than lock TTL | Detect possible duplicate rebuild |
| TC8 | Redis unavailable | Controlled fallback |
| TC9 | Different product IDs requested | Independent cache rebuilding |
| TC10 | Request coalescing | Same-key requests share one operation within its coordination scope |

### Important monitoring metrics

- Cache hit ratio.
- Cache miss ratio.
- Number of lock acquisition successes.
- Number of lock acquisition failures.
- Lock acquisition latency.
- Number of waiting requests.
- Database queries per cache key.
- Cache rebuild duration.
- Redis errors.
- PostgreSQL connection pool utilization.

For example, if lock acquisition failures suddenly increase, it may indicate high contention for a particular cache key.

---

## 10. Final Comparison: What Should You Use and When?

| Situation | Recommended approach |
|---|---|
| Simple single-server application | In-process single-flight |
| Multiple backend servers | Distributed locking |
| Multiple identical requests | Request coalescing |
| Cache rebuild after expiration | Double-check locking |
| Thousands of cache keys expiring together | TTL jitter |
| Slightly outdated data is acceptable | Stale-while-revalidate |
| Critical database operations | Locking plus appropriate concurrency and consistency controls |

### The complete picture

```mermaid
flowchart TD
    A[Incoming requests<br/>Thousands of simultaneous requests] --> B[Cache lookup]
    B -->|Cache HIT| H[Return data]
    B -->|Cache MISS| C[Cache Stampede Protection]
    C --> C1[Distributed Lock]
    C1 --> C2[Double-Check Locking]
    C2 --> C3[Request Coalescing]
    C3 --> D[One cache rebuild<br/>Fetch from PostgreSQL and update Redis]
    D --> E[Return cached result<br/>Reduced unnecessary database work]
```

---

## 11. What You Should Remember

1. **Cache Stampede:** Thousands of requests simultaneously hit the database after a cache expires.
2. **Locking:** Only one request gets permission to rebuild the cache.
3. **Double-Check Locking:** Check the cache again after acquiring the lock to avoid unnecessary database queries.
4. **Request Coalescing:** Combine identical in-flight requests so multiple callers share one result.

> **Note:** The source video explains locking and double-check locking in detail and introduces request coalescing as the next topic. The Redis implementation, enterprise architecture, TTL jitter, stale-while-revalidate and interview extensions above are additional engineering explanations.
