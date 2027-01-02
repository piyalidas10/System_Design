# Idempotency: Designing Safe Retries in Distributed Systems

> *A complete guide to idempotency — what it is, why networks make it mandatory, how HTTP methods behave, the Idempotency-Key pattern used by Stripe/PayPal/AWS, race-condition handling, idempotent consumers in message queues, and production implementation patterns.*

---

## Table of Contents
1. [What is Idempotency?](#1-what-is-idempotency)
2. [Why Do We Need It? The Retry Problem](#2-why-do-we-need-it-the-retry-problem)
3. [Idempotent vs Safe vs Pure](#3-idempotent-vs-safe-vs-pure)
4. [Idempotency in HTTP Methods](#4-idempotency-in-http-methods)
5. [Natural vs Engineered Idempotency](#5-natural-vs-engineered-idempotency)
6. [The Idempotency-Key Pattern](#6-the-idempotency-key-pattern)
7. [Request Lifecycle & State Machine](#7-request-lifecycle--state-machine)
8. [Handling Concurrency (Race Conditions)](#8-handling-concurrency-race-conditions)
9. [Idempotency Store Design](#9-idempotency-store-design)
10. [Idempotency in Message Queues & Event-Driven Systems](#10-idempotency-in-message-queues--event-driven-systems)
11. [Delivery Semantics: At-Most / At-Least / Exactly-Once](#11-delivery-semantics-at-most--at-least--exactly-once)
12. [Distributed Transactions: Sagas, Outbox & Idempotent Steps](#12-distributed-transactions-sagas-outbox--idempotent-steps)
13. [Idempotency Strategies Comparison](#13-idempotency-strategies-comparison)
14. [Implementation Examples](#14-implementation-examples)
15. [Real-World Examples](#15-real-world-examples)
16. [Pitfalls & Best Practices](#16-pitfalls--best-practices)
17. [System Design Interview Q&A](#17-system-design-interview-qa)
18. [Key Takeaways](#18-key-takeaways)

---

## 1. What is Idempotency?

An operation is **idempotent** if performing it **once or many times produces the same result/system state**.

**Mathematical definition:**

```
f(f(x)) = f(x)
```

**Everyday analogies**
- Pressing the **elevator call button** 10 times → the elevator still comes once.
- Setting a **thermostat to 22°C** repeatedly → still 22°C.
- **Not idempotent:** pressing "add 1 to counter" → every press changes state.

| Operation | Idempotent? | Why |
|---|---|---|
| `SET balance = 100` | ✅ Yes | Same final state however many times |
| `balance = balance + 100` | ❌ No | Each execution adds again |
| `DELETE user 42` | ✅ Yes (state) | After first call user is gone; later calls leave the same state |
| `INSERT order` (auto id) | ❌ No | Creates a new row every time |
| `UPSERT order WHERE id = X` | ✅ Yes | Same row ends up with same data |

```mermaid
flowchart LR
    A[Client sends request] --> B[Server executes]
    B --> C[State S1]
    A2[Client retries same request] --> B2[Server executes again]
    B2 --> C2[State S1 - unchanged]
    C --- C2
```

> **Key idea:** idempotency is about the **effect on system state**, not necessarily returning byte-identical responses.

---

## 2. Why Do We Need It? The Retry Problem

Networks are unreliable. A client **cannot distinguish** between these three failures:

1. Request never reached the server.
2. Server processed it, but the **response was lost**.
3. Server crashed midway.

So the only safe client behaviour is to **retry** — and retries must not cause duplicate side effects (double charge, duplicate order, duplicate email).

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Payment Server
    participant DB as Database

    C->>S: POST /pay $100
    S->>DB: Debit $100 (committed)
    S--xC: Response lost (timeout)
    Note over C: Did it work? Unknown!
    C->>S: Retry POST /pay $100
    S->>DB: Debit $100 AGAIN
    Note over DB: Customer charged $200 ❌
```

### Common sources of duplicates
| Source | Example |
|---|---|
| Client retry / timeout | Mobile app on flaky network |
| User double-click | "Pay Now" clicked twice |
| Load balancer / proxy retry | Gateway retries on 502/504 |
| Message broker redelivery | Kafka/SQS at-least-once delivery |
| Consumer crash before ack | Message reprocessed after restart |
| Cron/scheduler overlap | Two job instances run same task |
| Webhook retries | Provider resends until it gets a 2xx |

---

## 3. Idempotent vs Safe vs Pure

| Property | Meaning | Example |
|---|---|---|
| **Safe** | Does not modify server state (read-only) | `GET`, `HEAD`, `OPTIONS` |
| **Idempotent** | Repeating has the same *effect* as once | `PUT`, `DELETE`, `GET` |
| **Pure function** | Same input → same output, no side effects | `sum(a, b)` |

```mermaid
flowchart TB
    subgraph Idempotent
        subgraph Safe
            GET
            HEAD
            OPTIONS
        end
        PUT
        DELETE
    end
    POST[POST - not idempotent by default]
    PATCH[PATCH - depends on payload]
```

> Every **safe** method is idempotent, but not every idempotent method is safe (`PUT`, `DELETE` change state).

---

## 4. Idempotency in HTTP Methods

| Method | Safe | Idempotent | Notes |
|---|:---:|:---:|---|
| `GET` | ✅ | ✅ | Read only |
| `HEAD` | ✅ | ✅ | Headers only |
| `OPTIONS` | ✅ | ✅ | Capabilities |
| `PUT` | ❌ | ✅ | Replace full resource at a known URI |
| `DELETE` | ❌ | ✅ | First call 204, later calls 404 — *state* is the same |
| `POST` | ❌ | ❌ | Creates new resource each time → needs an **Idempotency-Key** |
| `PATCH` | ❌ | ⚠️ Depends | `{"status":"paid"}` ✅ vs `{"increment": 1}` ❌ |

### PUT vs POST

```mermaid
flowchart LR
    subgraph PUT["PUT /orders/123 (idempotent)"]
        P1[Call 1] --> R1[Order 123 = X]
        P2[Call 2] --> R1
        P3[Call 3] --> R1
    end
    subgraph POST["POST /orders (NOT idempotent)"]
        Q1[Call 1] --> O1[Order 101]
        Q2[Call 2] --> O2[Order 102]
        Q3[Call 3] --> O3[Order 103]
    end
```

### DELETE nuance
Response codes may differ (`204` then `404`) yet the system state is identical — idempotency concerns **state**, not response codes.

---

## 5. Natural vs Engineered Idempotency

### A. Natural idempotency (design the operation correctly)
Prefer **absolute** operations over **relative** ones.

| ❌ Relative (non-idempotent) | ✅ Absolute (idempotent) |
|---|---|
| `stock = stock - 1` | `SET stock = 49 WHERE version = 7` |
| `INSERT INTO orders (...)` | `INSERT ... ON CONFLICT (order_id) DO NOTHING` |
| `counter++` | `SET counter = 10` |
| `append item to list` | `PUT entire list` / add to a **set** |

### B. Engineered idempotency (add a mechanism)
When the operation is inherently non-idempotent (charge card, send email, create order):

1. **Idempotency key** — client-generated unique id per logical operation.
2. **Unique constraint** — DB enforces uniqueness of business id.
3. **Deduplication table** — record processed message IDs.
4. **Conditional / versioned writes** — optimistic locking, compare-and-set.
5. **State machine guards** — only allow `PENDING → PAID` once.

```mermaid
flowchart TD
    A{Is operation naturally idempotent?}
    A -- Yes --> B[Use PUT / absolute SET / UPSERT]
    A -- No --> C{Can it be made absolute?}
    C -- Yes --> B
    C -- No --> D[Add Idempotency Key + dedup store]
```

---

## 6. The Idempotency-Key Pattern

Popularized by **Stripe**, and described in the IETF draft *"The Idempotency-Key HTTP Header Field"*.

### How it works
1. Client generates a unique key (UUID v4 / ULID) **per logical operation** — not per attempt.
2. Client sends it in a header: `Idempotency-Key: 8e03978e-40d5-43e8-bc93-6894a57f9324`.
3. Server stores `key → (request fingerprint, status, response)`.
4. On retry with the same key, server **returns the stored response** instead of re-executing.

```http
POST /v1/payments HTTP/1.1
Host: api.example.com
Idempotency-Key: 8e03978e-40d5-43e8-bc93-6894a57f9324
Content-Type: application/json

{ "amount": 10000, "currency": "INR", "customer": "cus_123" }
```

### Architecture

```mermaid
flowchart LR
    Client -->|POST + Idempotency-Key| GW[API Gateway / Service]
    GW --> IS[(Idempotency Store<br/>Redis / DB)]
    GW --> BL[Business Logic]
    BL --> DB[(Primary DB)]
    BL --> EXT[Payment Provider / Email / etc.]
    IS -. cached response .-> GW
```

### Flow: first request vs retry

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant I as Idempotency Store
    participant B as Business Logic / DB

    Note over C,B: First attempt
    C->>S: POST /pay (Key: K1)
    S->>I: lookup K1
    I-->>S: not found
    S->>I: insert K1 = IN_PROGRESS (atomic)
    S->>B: process payment
    B-->>S: success
    S->>I: update K1 = COMPLETED + response
    S--xC: 201 Created (lost in network)

    Note over C,B: Retry
    C->>S: POST /pay (Key: K1)
    S->>I: lookup K1
    I-->>S: COMPLETED + stored response
    S-->>C: 201 Created (replayed, no re-execution)
```

### Request fingerprinting
Store a **hash of the request body** with the key. If the same key arrives with a **different payload**, reject it:

```
Idempotency-Key: K1, body = {amount: 100}   → processed
Idempotency-Key: K1, body = {amount: 999}   → 422 / 409  "key reused with different parameters"
```

### Who generates the key?
| Approach | Pros | Cons |
|---|---|---|
| **Client-generated UUID** | Works across retries; standard | Client must persist it across retries |
| **Server-derived (hash of payload + user)** | No client changes | Two legitimately identical purchases get merged |
| **Business id** (e.g. `order_id`) | Natural uniqueness | Needs to exist before the call |

---

## 7. Request Lifecycle & State Machine

```mermaid
stateDiagram-v2
    [*] --> NotFound
    NotFound --> InProgress: atomic insert key (lock)
    InProgress --> Completed: business logic success, save response
    InProgress --> Failed: non-retryable error, save error
    InProgress --> NotFound: crash + lock TTL expires
    Completed --> Completed: retry returns cached response
    Failed --> Failed: retry returns cached error
    Completed --> [*]: TTL expires (24h-7d)
```

### Decision flow on every request

```mermaid
flowchart TD
    A[Incoming request with Idempotency-Key] --> B{Key exists in store?}
    B -- No --> C[Atomically insert IN_PROGRESS]
    C --> D{Insert succeeded?}
    D -- No, lost race --> E[409 Conflict / wait & poll]
    D -- Yes --> F[Execute business logic]
    F --> G{Success?}
    G -- Yes --> H[Store COMPLETED + response]
    G -- Non-retryable error --> I[Store FAILED + error]
    G -- Transient error --> J[Delete key, allow retry]
    H --> K[Return response]
    I --> K
    B -- Yes --> L{Payload hash matches?}
    L -- No --> M[422 Key reused with different payload]
    L -- Yes --> N{Status?}
    N -- COMPLETED/FAILED --> O[Return stored response]
    N -- IN_PROGRESS --> P[409 Conflict or Retry-After]
```

### Recommended status codes
| Situation | Code |
|---|---|
| First success | `200/201` |
| Replayed response | Same as original (optionally header `Idempotent-Replayed: true`) |
| Same key still processing | `409 Conflict` (+ `Retry-After`) |
| Same key, different payload | `422 Unprocessable Entity` |
| Missing key where required | `400 Bad Request` |

---

## 8. Handling Concurrency (Race Conditions)

Two identical requests arriving **simultaneously** can both pass a naive `if not exists → process` check.

```mermaid
sequenceDiagram
    participant R1 as Request 1
    participant R2 as Request 2
    participant I as Store

    Note over R1,R2: ❌ Naive check-then-act
    R1->>I: GET K1 → none
    R2->>I: GET K1 → none
    R1->>I: SET K1, process payment
    R2->>I: SET K1, process payment
    Note over I: Double charge!
```

### ✅ Fix: make "claim the key" a single atomic operation

```mermaid
sequenceDiagram
    participant R1 as Request 1
    participant R2 as Request 2
    participant I as Store

    R1->>I: SET K1 IN_PROGRESS NX EX 60
    I-->>R1: OK (lock acquired)
    R2->>I: SET K1 IN_PROGRESS NX EX 60
    I-->>R2: nil (already exists)
    R2-->>R2: return 409 / wait
    R1->>R1: process payment
    R1->>I: SET K1 COMPLETED + response
```

### Atomic primitives
| Technology | Primitive |
|---|---|
| Redis | `SET key value NX EX ttl` |
| SQL | `INSERT ... ` with `UNIQUE` / `PRIMARY KEY` on key; `ON CONFLICT DO NOTHING` |
| DynamoDB | `PutItem` with `ConditionExpression: attribute_not_exists(pk)` |
| MongoDB | Unique index + insert |
| ZooKeeper / etcd | Create ephemeral node / lease |

### The crash problem
If the server dies after claiming the key (`IN_PROGRESS`) but before finishing:
- Use a **lock TTL** so the key becomes reclaimable.
- Better: perform the **business write and the key completion in the same DB transaction** so they succeed or fail together.

```mermaid
flowchart LR
    subgraph TX["Single DB Transaction"]
        A[Insert idempotency key] --> B[Create order / debit account]
        B --> C[Save response]
    end
    TX --> D{Commit}
    D -- ok --> E[Both exist]
    D -- fail --> F[Neither exists, safe to retry]
```

---

## 9. Idempotency Store Design

### Schema (SQL)

```sql
CREATE TABLE idempotency_keys (
    key            VARCHAR(255) NOT NULL,
    user_id        BIGINT       NOT NULL,          -- scope keys per tenant/user
    request_hash   CHAR(64)     NOT NULL,          -- SHA-256 of body + path + method
    status         VARCHAR(16)  NOT NULL,          -- IN_PROGRESS | COMPLETED | FAILED
    response_code  INT,
    response_body  JSONB,
    created_at     TIMESTAMP    NOT NULL DEFAULT now(),
    locked_until   TIMESTAMP,
    expires_at     TIMESTAMP    NOT NULL,
    PRIMARY KEY (user_id, key)
);
CREATE INDEX idx_idem_expires ON idempotency_keys (expires_at);
```

### Redis vs SQL

| Aspect | Redis | SQL / DynamoDB |
|---|---|---|
| Speed | Very fast | Slower |
| Atomic with business write | ❌ Not in same transaction | ✅ Same transaction possible |
| Durability | Risk on failover/eviction | Strong |
| TTL cleanup | Native | Needs cron / native TTL (DynamoDB) |
| Best for | High-throughput API dedup, short-lived locks | Money / critical writes |

```mermaid
flowchart TD
    A{What are you protecting?}
    A -- Payments / ledger --> B[SQL: key + business write in one transaction]
    A -- High-volume API / notifications --> C[Redis SET NX + TTL]
    A -- Serverless / AWS --> D[DynamoDB conditional put + TTL]
```

### Design rules
- **Scope** keys per user/tenant (`user_id + key`) to prevent collisions or cross-tenant leakage.
- **TTL**: 24 hours (Stripe) to 7 days — long enough to cover client retry windows.
- Store **response** (status + body) for faithful replay.
- Store **request hash** to detect misuse.
- Never log full sensitive bodies from the store.

---

## 10. Idempotency in Message Queues & Event-Driven Systems

Brokers (Kafka, SQS, RabbitMQ, Pub/Sub) generally guarantee **at-least-once** delivery → consumers **will** see duplicates.

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as Queue / Kafka
    participant C as Consumer
    participant DB as DB

    P->>Q: publish msg M1
    Q->>C: deliver M1
    C->>DB: apply effect
    C--xQ: ack lost / consumer crashes
    Q->>C: redeliver M1
    Note over C: Without dedup → effect applied twice
```

### Idempotent consumer pattern

```mermaid
flowchart TD
    A[Receive message M with unique id] --> B[Begin DB transaction]
    B --> C{INSERT message_id INTO processed_messages}
    C -- unique violation --> D[Already processed: skip + ack]
    C -- inserted --> E[Apply business effect]
    E --> F[Commit]
    F --> G[Ack message]
```

```sql
-- Business effect + dedup record in ONE transaction
BEGIN;
INSERT INTO processed_messages (message_id) VALUES ('evt_9f3a');   -- fails on duplicate
UPDATE accounts SET balance = balance + 100 WHERE id = 7;
COMMIT;
```

### Producer-side idempotency
- **Kafka idempotent producer** (`enable.idempotence=true`): broker dedups using `(ProducerID, Partition, SequenceNumber)` — prevents duplicates caused by producer retries within a session.
- **Kafka transactions**: atomic write across partitions + offset commit → "exactly-once" in Kafka-to-Kafka pipelines.
- **SQS FIFO**: `MessageDeduplicationId` dedups within a 5-minute window.

```mermaid
sequenceDiagram
    participant P as Kafka Producer (idempotent)
    participant B as Broker
    P->>B: Batch (PID=5, seq=10)
    B-->>P: ack lost
    P->>B: Retry Batch (PID=5, seq=10)
    B-->>P: Duplicate sequence detected, discard, ack
```

---

## 11. Delivery Semantics: At-Most / At-Least / Exactly-Once

| Semantics | Behaviour | Risk | Typical use |
|---|---|---|---|
| **At-most-once** | Send, never retry | Message loss | Metrics, non-critical logs |
| **At-least-once** | Retry until acked | **Duplicates** | Most systems (default) |
| **Exactly-once** | Processed once effectively | High complexity | Payments, ledgers |

> **True exactly-once delivery is impossible** over an unreliable network (Two Generals Problem).
> **Practical formula:**
>
> ### `At-least-once delivery + Idempotent processing = Effectively-once`

```mermaid
flowchart LR
    A[At-least-once delivery<br/>retries guarantee no loss] --> C((+))
    B[Idempotent consumer<br/>dedup guarantees no duplicates] --> C
    C --> D[Effectively-once processing]
```

---

## 12. Distributed Transactions: Sagas, Outbox & Idempotent Steps

In microservices, a business flow spans services. Each step may be retried, so **every step and every compensation must be idempotent**.

### Saga with retries

```mermaid
sequenceDiagram
    participant O as Order Service
    participant P as Payment Service
    participant I as Inventory Service

    O->>P: ChargeCard(order=55, key=pay-55)
    P-->>O: OK
    O->>I: Reserve(order=55, key=res-55)
    I--xO: timeout
    O->>I: Reserve(order=55, key=res-55)  (retry)
    I-->>O: OK (dedup'd by key if first succeeded)
    Note over O,I: Failure → compensating action Refund(key=ref-55) must also be idempotent
```

### Transactional Outbox + Idempotent Consumer

```mermaid
flowchart LR
    subgraph Service A
        A1[Business logic] --> A2[(DB: orders + outbox table<br/>same transaction)]
    end
    A2 --> R[Relay / CDC - Debezium]
    R --> K[[Kafka]]
    K --> C[Service B consumer]
    C --> D[(processed_messages<br/>dedup table)]
    C --> E[Apply effect once]
```

- **Outbox** guarantees the event is published *at least once* (atomic with DB write).
- **Idempotent consumer** guarantees the effect is applied *only once*.

---

## 13. Idempotency Strategies Comparison

| Strategy | How | Pros | Cons | Use when |
|---|---|---|---|---|
| **Natural (PUT/UPSERT/SET)** | Absolute state writes | Zero extra infra | Not always possible | Updates, config |
| **Idempotency-Key header** | Client key + store | Generic, standard | Needs store + TTL | Payments, POST APIs |
| **DB unique constraint** | Unique business id | Simple, strong | Only prevents insert dupes | Order/invoice creation |
| **Dedup table (consumer)** | Store processed message ids | Works with any broker | Table growth, cleanup | Queue consumers |
| **Optimistic locking (version)** | `WHERE version = n` | Prevents lost updates | Retries on conflict | Concurrent updates |
| **State machine guard** | Allowed transitions only | Business-safe | Needs modeling | Order/payment lifecycle |
| **Broker-level (Kafka idempotent producer / SQS FIFO)** | Sequence/dedup id | Built in | Limited scope/window | Producer retries |

---

## 14. Implementation Examples

### A. Python (FastAPI + Redis)

```python
import hashlib, json, uuid
import redis
from fastapi import FastAPI, Header, HTTPException, Request
from fastapi.responses import JSONResponse

app = FastAPI()
r = redis.Redis(host="localhost", port=6379, decode_responses=True)

LOCK_TTL = 60            # seconds an in-progress claim is held
RESULT_TTL = 24 * 3600   # keep results 24h

def fingerprint(body: bytes) -> str:
    return hashlib.sha256(body).hexdigest()

@app.post("/payments")
async def create_payment(request: Request, idempotency_key: str = Header(...)):
    body = await request.body()
    fp = fingerprint(body)
    key = f"idem:{idempotency_key}"

    # 1. Atomically claim the key
    claimed = r.set(key, json.dumps({"status": "IN_PROGRESS", "fp": fp}), nx=True, ex=LOCK_TTL)

    if not claimed:
        record = json.loads(r.get(key))
        if record["fp"] != fp:
            raise HTTPException(422, "Idempotency-Key reused with different payload")
        if record["status"] == "IN_PROGRESS":
            raise HTTPException(409, "Request in progress")
        return JSONResponse(record["response"], status_code=record["code"],
                            headers={"Idempotent-Replayed": "true"})

    # 2. Execute business logic
    try:
        result = {"payment_id": str(uuid.uuid4()), "status": "succeeded"}  # call PSP, write DB...
    except Exception:
        r.delete(key)          # transient failure -> allow retry
        raise

    # 3. Persist result for replay
    r.set(key, json.dumps({"status": "COMPLETED", "fp": fp, "code": 201, "response": result}),
          ex=RESULT_TTL)
    return JSONResponse(result, status_code=201)
```

### B. Node.js / Express + PostgreSQL (key + business write in one transaction)

```javascript
app.post("/orders", async (req, res) => {
  const key = req.header("Idempotency-Key");
  if (!key) return res.status(400).json({ error: "Idempotency-Key required" });

  const client = await pool.connect();
  try {
    await client.query("BEGIN");

    // Claim key (unique PK). If it exists, nothing is inserted.
    const claim = await client.query(
      `INSERT INTO idempotency_keys (user_id, key, status, expires_at)
       VALUES ($1, $2, 'IN_PROGRESS', now() + interval '24 hours')
       ON CONFLICT (user_id, key) DO NOTHING RETURNING key`,
      [req.user.id, key]
    );

    if (claim.rowCount === 0) {
      await client.query("ROLLBACK");
      const { rows } = await pool.query(
        "SELECT status, response_code, response_body FROM idempotency_keys WHERE user_id=$1 AND key=$2",
        [req.user.id, key]
      );
      if (rows[0].status === "COMPLETED")
        return res.status(rows[0].response_code).set("Idempotent-Replayed", "true").json(rows[0].response_body);
      return res.status(409).json({ error: "Request in progress" });
    }

    const order = await client.query(
      "INSERT INTO orders (user_id, total) VALUES ($1, $2) RETURNING *",
      [req.user.id, req.body.total]
    );

    await client.query(
      "UPDATE idempotency_keys SET status='COMPLETED', response_code=201, response_body=$3 WHERE user_id=$1 AND key=$2",
      [req.user.id, key, order.rows[0]]
    );

    await client.query("COMMIT");
    res.status(201).json(order.rows[0]);
  } catch (e) {
    await client.query("ROLLBACK");
    res.status(500).json({ error: "internal" });
  } finally {
    client.release();
  }
});
```

### C. Java (Spring) — idempotent Kafka consumer

```java
@Transactional
@KafkaListener(topics = "payments")
public void handle(PaymentEvent event) {
    try {
        processedRepo.saveAndFlush(new ProcessedMessage(event.getId())); // unique PK
    } catch (DataIntegrityViolationException dup) {
        return; // already processed -> skip, offset still committed
    }
    accountService.credit(event.getAccountId(), event.getAmount());
}
```

### D. SQL patterns

```sql
-- UPSERT (idempotent insert)
INSERT INTO orders (order_id, user_id, total)
VALUES ('ord_123', 7, 500)
ON CONFLICT (order_id) DO NOTHING;

-- Optimistic locking (idempotent conditional update)
UPDATE inventory SET qty = 49, version = version + 1
WHERE sku = 'A1' AND version = 7;

-- State-machine guard: only the first call succeeds
UPDATE payments SET status = 'PAID'
WHERE id = 55 AND status = 'PENDING';
```

### E. Client-side retry with the SAME key

```python
import uuid, requests, time, random

key = str(uuid.uuid4())             # generated ONCE per logical operation
for attempt in range(5):
    try:
        r = requests.post(url, json=payload, headers={"Idempotency-Key": key}, timeout=5)
        if r.status_code < 500: break
    except requests.RequestException:
        pass
    time.sleep(min(2 ** attempt, 30) + random.random())   # exponential backoff + jitter
```

---

## 15. Real-World Examples

| System | Mechanism |
|---|---|
| **Stripe** | `Idempotency-Key` header on POST; results saved 24h; error if params differ |
| **PayPal** | `PayPal-Request-Id` header |
| **AWS** | `ClientToken` / `ClientRequestToken` (EC2 RunInstances, CloudFormation) |
| **AWS SQS FIFO** | `MessageDeduplicationId` (5 min window) |
| **Kafka** | Idempotent producer + transactions |
| **Google Cloud** | `requestId` fields (UUID) on create operations |
| **Razorpay / UPI** | Unique transaction/reference ids prevent double debit |
| **Webhooks (Stripe, GitHub)** | Event `id` used by receiver to dedupe retried deliveries |
| **Terraform / Kubernetes** | Declarative desired state — applying repeatedly is idempotent |
| **Ansible** | Modules check state before changing it |

```mermaid
flowchart LR
    U[User taps Pay] --> A[App generates key K]
    A --> B[POST /pay + K]
    B -->|timeout| C[App retries with SAME K]
    C --> D[Server finds K → returns original result]
    D --> E[User charged exactly once ✅]
```

---

## 16. Pitfalls & Best Practices

### Common pitfalls
| Pitfall | Consequence | Fix |
|---|---|---|
| Generating a **new key on each retry** | Defeats the purpose | Generate once per logical operation, persist it |
| **Check-then-act** without atomicity | Race → duplicates | Atomic `SET NX` / unique constraint |
| Idempotency record **outside** business transaction | Crash leaves inconsistent state | Same DB transaction, or outbox |
| Not **validating payload** against key | Wrong replay returned | Store and compare request hash |
| **Global** key namespace | Cross-tenant collisions / leaks | Scope by user/tenant |
| TTL too short | Late retry → duplicate | Cover max client retry window (≥24h for payments) |
| Caching **transient 5xx** as final | Client stuck with failure | Only persist deterministic outcomes |
| Dedup table grows forever | Storage bloat | TTL / partition / purge job |
| Side effects outside txn (email, PSP call) | Duplicate external effect | Pass idempotency key downstream to provider |
| Relying on `DELETE`/`PUT` semantic only | Missed hidden side effects (audit, events) | Make side effects idempotent too |

### Best practices checklist
- ✅ Prefer **natural idempotency** (PUT, UPSERT, absolute SET) wherever possible.
- ✅ Require `Idempotency-Key` on all **non-idempotent POST** endpoints that move money or create resources.
- ✅ Use **UUIDv4/ULID**, generated client-side once per operation.
- ✅ Claim keys with **atomic** operations.
- ✅ Store **fingerprint + status + response**.
- ✅ Propagate the key **downstream** to third-party calls (PSP, email provider).
- ✅ Use **exponential backoff with jitter** on client retries.
- ✅ Make **consumers idempotent** — assume duplicates always happen.
- ✅ Return `Idempotent-Replayed: true` and keep the original status code.
- ✅ Monitor: replay rate, conflict (409) rate, store size, key-mismatch (422) count.

---

## 17. System Design Interview Q&A

**Q1. What is idempotency and why does it matter?**
An operation is idempotent when repeating it yields the same state as executing it once. Because networks can lose requests or responses, clients must retry; idempotency makes retries safe and prevents duplicate charges/orders.

**Q2. Which HTTP methods are idempotent?**
`GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE`. `POST` is not; `PATCH` depends on the payload.

**Q3. How do you make a `POST /payments` idempotent?**
Client sends a unique `Idempotency-Key`. Server atomically claims the key (`SET NX` / unique insert), processes the payment, stores the response with the key, and replays that response on retries. Compare a request hash to reject key reuse with different payloads.

**Q4. Two identical requests arrive at the same moment. What happens?**
The atomic claim lets only one proceed. The other receives `409 Conflict` (or waits/polls) and later gets the stored result.

**Q5. What if the server crashes after claiming the key but before finishing?**
Use a lock TTL so the claim expires, and ideally write business data and key status in a **single DB transaction**, so either both persist or neither does.

**Q6. How long should keys be retained?**
Longer than the maximum client retry window — typically 24 hours to 7 days (Stripe: 24h).

**Q7. Where would you store idempotency keys — Redis or SQL?**
Redis for high-throughput, low-risk operations; SQL (same transaction as the business write) for financial/critical operations. DynamoDB with conditional writes + TTL for serverless.

**Q8. Is exactly-once delivery possible?**
Not truly, in a distributed system. We achieve **effectively-once** with at-least-once delivery plus idempotent consumers.

**Q9. How do you make a Kafka/SQS consumer idempotent?**
Record the message/event ID in a `processed_messages` table with a unique constraint in the same transaction as the business effect; skip if the insert violates uniqueness.

**Q10. Difference between idempotent and safe?**
Safe = no state change (read-only). Idempotent = repeated calls have same effect. `DELETE` is idempotent but not safe.

**Q11. How does idempotency relate to retries & backoff?**
Retry + exponential backoff + jitter handles transient failures; idempotency ensures those retries don't duplicate side effects. They must be designed together.

**Q12. How do you handle idempotency across microservices?**
Propagate the key through the call chain, make each saga step and compensation idempotent, use the transactional outbox for reliable publishing, and idempotent consumers on the receiving side.

**Q13. Should a replayed response be identical to the first?**
Yes for success/deterministic errors — return the stored status and body. Don't cache transient failures (e.g., 503) as final.

**Q14. Does `DELETE` returning 404 on second call violate idempotency?**
No. Idempotency is about server **state**, which is the same (resource absent), not about identical response codes.

---

## 18. Key Takeaways

1. **Networks fail → clients retry → servers must tolerate duplicates.**
2. **Idempotency = same effect no matter how many times applied.**
3. Prefer **absolute/natural** operations (PUT, UPSERT, `SET x = v`); engineer idempotency (keys, dedup tables) only when needed.
4. **Idempotency-Key** = client-generated, once per logical operation, reused on every retry.
5. Claiming a key must be **atomic**; persist key status **with** the business write.
6. Store **request fingerprint + response**; reject mismatched payloads; scope by tenant; apply a TTL.
7. **At-least-once + idempotent consumer = effectively-once.**
8. Every saga step, webhook handler, and queue consumer must be idempotent.
9. Pair with **exponential backoff + jitter** and propagate keys to downstream providers.

```mermaid
mindmap
  root((Idempotency))
    Why
      Unreliable networks
      Retries
      Duplicate side effects
    Natural
      PUT
      DELETE
      UPSERT
      Absolute SET
    Engineered
      Idempotency-Key
      Unique constraint
      Dedup table
      Optimistic lock
      State machine
    Concurrency
      Atomic SET NX
      Unique insert
      Single transaction
    Messaging
      At-least-once
      Idempotent consumer
      Kafka idempotent producer
      Outbox
    Operations
      TTL
      Fingerprint
      Backoff and jitter
      Monitoring
```
