# Saga Pattern: Distributed Transactions Without 2PC

> *A saga is a reliably coordinated sequence of local transactions. If a step fails, previously completed steps are undone with compensating transactions. It keeps data consistent across microservices without distributed locks or two-phase commit.*

---

## Table of Contents
1. [Context and Problem](#1-context-and-problem)
2. [What is a Saga?](#2-what-is-a-saga)
3. [Key Concepts: Compensable, Pivot, Retryable](#3-key-concepts-compensable-pivot-retryable)
4. [Choreography-Based Saga](#4-choreography-based-saga)
5. [Orchestration-Based Saga](#5-orchestration-based-saga)
6. [Choreography vs Orchestration](#6-choreography-vs-orchestration)
7. [Saga Failure and Compensation Walkthrough](#7-saga-failure-and-compensation-walkthrough)
8. [Reliability: Making Sagas Work in Practice](#8-reliability-making-sagas-work-in-practice)
9. [Data Anomalies and Countermeasures](#9-data-anomalies-and-countermeasures)
10. [Saga vs 2PC](#10-saga-vs-2pc)
11. [Implementation Options](#11-implementation-options)
12. [When to Use / When Not to Use](#12-when-to-use--when-not-to-use)
13. [Pitfalls and Best Practices](#13-pitfalls-and-best-practices)
14. [Interview Q&A](#14-interview-qa)
15. [Key Takeaways](#15-key-takeaways)
16. [Sources](#16-sources)

---

## 1. Context and Problem

With the **Database per Service** pattern, each microservice owns its data store. That gives loose coupling and independent scaling, but a business transaction that **spans several services** can no longer use one local ACID transaction.

> **Example (e-commerce):** a customer has a credit limit. Creating an order must ensure it does not exceed the limit. `Orders` and `Customers` live in different databases owned by different services, so the application cannot simply open one ACID transaction.

| ACID property | Within a single service | Across services |
|---|---|---|
| **Atomicity** | All operations succeed or none | No automatic all-or-nothing |
| **Consistency** | Valid state to valid state | Must be maintained by design |
| **Isolation** | Concurrent transactions behave as sequential | Not provided |
| **Durability** | Committed changes persist | Per service only |

**Two-phase commit (2PC)** is usually *not an option*: it needs every participant (and the broker) to support distributed transactions, holds locks while waiting for the slowest participant, is a blocking protocol with a coordinator single point of failure, and reduces availability.

**The question:** how do you implement transactions that span services?

---

## 2. What is a Saga?

> *"Implement each business transaction that spans multiple services as a saga. A saga is a reliably coordinated sequence of local transactions. The coordination mechanism, which often uses asynchronous messaging, ensures that the saga finishes: either all steps complete successfully or, if a local transaction fails because it violates a business rule, the changes made by the completed steps are undone by compensating transactions."* (microservices.io)

Each **local transaction**:
1. Completes its work atomically **within a single service**.
2. Updates that service's database.
3. Triggers the next step through an **event or message**.

If a local transaction fails, the saga runs **compensating transactions** to reverse the effects of the preceding steps.

![From 2PC to Saga](https://microservices.io/i/sagas/From_2PC_To_Saga.png)

*Figure: replacing one distributed transaction with a saga of local transactions. Source: microservices.io*

![Saga overview](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/saga-overview.png)

*Figure: saga overview. Source: Azure Architecture Center*

```mermaid
flowchart LR
    T1["T1: Create order<br/>(Order Service)"] --> T2["T2: Reserve credit<br/>(Customer Service)"] --> T3["T3: Reserve stock<br/>(Inventory Service)"] --> T4["T4: Schedule shipment<br/>(Shipping Service)"]
    T4 -. "failure" .-> C3["C3: Release stock"]
    C3 --> C2["C2: Release credit"] --> C1["C1: Cancel order"]
    classDef comp fill:#ffe0e0,stroke:#c53030
    class C1,C2,C3 comp
```

The saga guarantees the system ends up in a **consistent final state**: either *T1 ... Tn* all complete, or *T1 ... Tk* run followed by compensations *Ck ... C1*, applied in reverse order.

---

## 3. Key Concepts: Compensable, Pivot, Retryable

Saga steps fall into three categories (Azure Architecture Center):

| Type | Meaning | Examples |
|---|---|---|
| **Compensable transaction** | Can be undone by another transaction with the opposite effect | Create order (PENDING), reserve credit, reserve stock |
| **Pivot transaction** | The **point of no return**. If it succeeds, the saga will run to completion; if it fails, earlier steps are compensated. It may be the last compensable step or the first retryable step | Capture payment, confirm booking with the airline |
| **Retryable transaction** | After the pivot; **idempotent**, repeated until it succeeds, so the saga always reaches its final state | Send confirmation email, update loyalty points, ship order |

```mermaid
flowchart LR
    subgraph Comp["Compensable steps (can be rolled back)"]
      A["Create order PENDING"] --> B["Reserve credit"] --> C["Reserve stock"]
    end
    C --> P{{"Pivot:<br/>charge card"}}
    subgraph Ret["Retryable steps (must eventually succeed)"]
      D["Arrange shipment"] --> E["Send receipt"] --> F["Mark order APPROVED"]
    end
    P --> D
```

**Design rule:** order the steps so risky, reversible steps come first, put the pivot at the point where the outcome is certain, and make everything after it retryable and idempotent.

**Compensation is a semantic undo, not a rollback.** The original change was already committed and may have been seen by others. You issue a new action such as `refund`, `release reservation`, or `cancel order`.

---

## 4. Choreography-Based Saga

In **choreography**, there is **no central controller**. Each service performs its local transaction, then **publishes a domain event** that triggers the next service's local transaction. Services react to each other's events.

![Choreography-based create-order saga](https://microservices.io/i/sagas/Create_Order_Saga.png)

*Source: microservices.io, "Create Order" saga using choreography.*

![Choreography pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/choreography-pattern.png)

*Source: Azure Architecture Center.*

**Create Order saga (choreography), per microservices.io**

1. The `Order Service` receives `POST /orders` and creates an `Order` in the **`PENDING`** state.
2. It emits an **`Order Created`** event.
3. The `Customer Service` event handler attempts to **reserve credit**.
4. It emits an event indicating the outcome.
5. The `Order Service` event handler either **approves** or **rejects** the `Order`.

```mermaid
sequenceDiagram
    participant Client
    participant OS as Order Service
    participant Bus as Message Broker
    participant CS as Customer Service
    Client->>OS: POST /orders
    OS->>OS: Create Order (PENDING) + outbox event
    OS-->>Client: 202 Accepted (orderId)
    OS->>Bus: OrderCreated
    Bus->>CS: OrderCreated
    CS->>CS: Try to reserve credit
    alt credit available
        CS->>Bus: CreditReserved
        Bus->>OS: CreditReserved
        OS->>OS: Order = APPROVED
    else credit limit exceeded
        CS->>Bus: CreditLimitExceeded
        Bus->>OS: CreditLimitExceeded
        OS->>OS: Order = REJECTED
    end
```

---

## 5. Orchestration-Based Saga

In **orchestration**, a **central saga orchestrator** (an object or service) holds the workflow. It **sends commands** to participants telling them which local transaction to run, receives their **replies**, and decides the next step, including compensation on failure. It stores and interprets the state of each saga.

![Orchestration-based create-order saga](https://microservices.io/i/sagas/Create_Order_Saga_Orchestration.png)

*Source: microservices.io, "Create Order" saga using orchestration.*

![Orchestrator pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/orchestrator.png)

*Source: Azure Architecture Center.*

**Create Order saga (orchestration), per microservices.io**

1. The `Order Service` receives `POST /orders` and creates the **`Create Order` saga orchestrator**.
2. The orchestrator creates an `Order` in **`PENDING`**.
3. It sends a **`Reserve Credit`** command to the `Customer Service`.
4. The `Customer Service` attempts to reserve credit.
5. It sends back a **reply** indicating the outcome.
6. The orchestrator **approves** or **rejects** the `Order`.

```mermaid
sequenceDiagram
    participant Client
    participant OR as Saga Orchestrator (Order Service)
    participant CS as Customer Service
    participant IS as Inventory Service
    Client->>OR: POST /orders
    OR->>OR: Create Order (PENDING), persist saga state
    OR->>CS: Command: ReserveCredit
    CS-->>OR: Reply: CreditReserved
    OR->>IS: Command: ReserveStock
    IS-->>OR: Reply: StockReserved
    OR->>OR: Order = APPROVED, saga completed
    OR-->>Client: result (via poll or callback)
```

### Orchestrator as a state machine

```mermaid
stateDiagram-v2
    [*] --> OrderPending
    OrderPending --> CreditReserving: send ReserveCredit
    CreditReserving --> StockReserving: CreditReserved
    CreditReserving --> Rejecting: CreditRejected
    StockReserving --> Approving: StockReserved
    StockReserving --> ReleasingCredit: StockFailed
    ReleasingCredit --> Rejecting: CreditReleased
    Approving --> Completed: approve order
    Rejecting --> Failed: reject order
    Completed --> [*]
    Failed --> [*]
```

---

## 6. Choreography vs Orchestration

| Aspect | Choreography | Orchestration |
|---|---|---|
| **Control** | Decentralized, services react to events | Centralized in an orchestrator |
| **Coupling** | Services coupled via event contracts | Participants coupled to the orchestrator's commands; participants don't know each other |
| **Best for** | Simple workflows, few services (about 2-4 steps) | Complex workflows, many steps/branches, frequent changes |
| **Single point of failure** | None added; responsibility is distributed | The orchestrator (must be made highly available) |
| **Visibility** | Hard to see the whole flow; needs distributed tracing | Flow is explicit in one place |
| **Cyclic dependencies** | Risk (services consume each other's events) | Avoided; orchestrator manages flow |
| **Adding a step** | Can be confusing; many consumers to update | Change the orchestrator |
| **Testing** | Hard: all services must run to simulate the transaction | Easier: test the orchestrator against mocked participants |
| **Extra complexity** | Event routing and correlation | Coordination logic and state persistence |

| Choreography: Pros / Cons (Azure) | Orchestration: Pros / Cons (Azure) |
|---|---|
| Good for simple workflows with few services and no coordination logic | Better for complex workflows or when adding new services |
| No extra coordination service | Avoids cyclic dependencies |
| No single point of failure | Clear separation of responsibilities simplifies service logic |
| *Con:* confusing to add steps; hard to track who responds to what | *Con:* needs coordination logic; orchestrator is a point of failure |
| *Con:* risk of cyclic dependency; integration testing is hard | |

**Rule of thumb:** start with choreography for 2-3 services; move to orchestration when the flow has branches, timeouts, parallel steps, or more than a few participants.

---

## 7. Saga Failure and Compensation Walkthrough

An order saga with payment and inventory. **Stock reservation fails**, so earlier steps are compensated in reverse order.

```mermaid
sequenceDiagram
    participant OR as Orchestrator
    participant O as Order Service
    participant P as Payment Service
    participant I as Inventory Service
    OR->>O: CreateOrder (PENDING)
    O-->>OR: OrderCreated
    OR->>P: ReservePayment / Authorize
    P-->>OR: PaymentAuthorized
    OR->>I: ReserveStock
    I-->>OR: StockUnavailable (business failure)
    Note over OR: Failure! Start compensation in reverse order
    OR->>P: Compensate: VoidAuthorization
    P-->>OR: PaymentVoided
    OR->>O: Compensate: RejectOrder
    O-->>OR: OrderRejected
    Note over OR: Saga ends in consistent FAILED state
```

**Compensation rules**
- Compensations must be **idempotent** and **retryable** (they cannot be allowed to fail permanently).
- Compensate in **reverse order** of completed steps.
- Steps that have no effect yet (the failing step itself) need no compensation, but the compensating action must tolerate "nothing to undo".
- If a compensation keeps failing, alert a human (a stuck-saga queue); Azure notes that compensating transactions might not always succeed and can leave the system inconsistent.

---

## 8. Reliability: Making Sagas Work in Practice

### 8.1 Atomically update state AND publish a message

A service must update its database **and** publish an event. It cannot use a distributed transaction spanning the DB and the broker. Use one of:

| Pattern | Idea |
|---|---|
| **Transactional Outbox** | Write the event into an `outbox` table in the **same local transaction** as the state change; a relay (poller or CDC such as Debezium) publishes it to the broker |
| **Event Sourcing** | Store state changes as events; the event store is also the message source |

```mermaid
flowchart LR
    S["Service"] -->|"one local ACID transaction"| DB[("Service DB<br/>business table + outbox table")]
    DB -->|"CDC / poller"| R["Message relay"]
    R --> B[["Message broker"]]
    B --> N["Next saga participant"]
```

### 8.2 Idempotent consumers

Brokers deliver **at least once**, so messages can arrive twice. Participants must process each message idempotently (de-duplicate by message ID / saga ID + step, or make operations naturally idempotent). See the [Idempotent Consumer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer).

### 8.3 Telling the client the outcome

A saga is asynchronous, but the client's `POST /orders` is synchronous. Options (microservices.io):

| Option | How |
|---|---|
| **Respond when the saga completes** | Hold the request until `OrderApproved` / `OrderRejected` is received |
| **Poll** | Return `orderId` immediately; the client calls `GET /orders/{orderId}` periodically |
| **Push** | Return `orderId`, then notify the client by WebSocket or webhook when done |

### 8.4 Other operational needs

- **Persist saga state** (current step, correlation ID, timestamps) so the saga survives restarts.
- **Timeouts** for steps that never reply, followed by compensation.
- **Correlation IDs** on every command/event; propagate trace context ([OpenTelemetry](../Security%20%26%20Observability/oauth-oidc-mtls-zerotrust-otel-slo.md)).
- **Monitoring and tracking** of in-flight, failed, and stuck sagas. Debugging gets harder as participants grow.
- **Semantic states** like `PENDING` / `APPROVED` / `REJECTED` make the intermediate state explicit to users.

---

## 9. Data Anomalies and Countermeasures

Sagas lack the **Isolation** of ACID: other transactions can see partial results while a saga is running (and may see changes that are later compensated).

| Anomaly | Description |
|---|---|
| **Lost updates** | One saga overwrites changes made by another without considering them |
| **Dirty reads** | A saga/transaction reads data from another saga that has not finished (and may be rolled back by compensation) |
| **Fuzzy / non-repeatable reads** | Two steps of a saga read different values because data changed between the reads |

**Countermeasures** (Azure Architecture Center, from *Microservices Patterns*):

| Countermeasure | How it helps |
|---|---|
| **Semantic lock** | Application-level flag (e.g. `status = PENDING`) marking a record as being updated by a saga; other sagas wait, fail, or treat it specially |
| **Commutative updates** | Design operations to give the same result in any order (e.g. `credit -= x` rather than `credit = value`) |
| **Pessimistic view** | Reorder steps so updates happen in **retryable** steps, avoiding exposure of data that might be compensated |
| **Reread value** | Re-read data before updating to confirm it is unchanged; if it changed, abort the step and restart the saga |
| **Version file** | Keep a log of operations on a record and apply them in the correct sequence |
| **Risk-based concurrency (by value)** | Use sagas for low-risk operations and distributed transactions or stronger controls for high-value ones |

---

## 10. Saga vs 2PC

| | **Two-Phase Commit (2PC)** | **Saga** |
|---|---|---|
| Consistency | Strong (atomic commit) | **Eventual**, with compensation |
| Isolation | Locks held across participants | **No isolation**; countermeasures needed |
| Rollback | Automatic | **Manual**: you write compensating transactions |
| Availability | Blocking; coordinator and participants must be up | Higher; local transactions, asynchronous |
| Coupling and latency | Tight; slowest participant dictates | Loose; each step independent |
| Participant requirements | All must support XA / distributed transactions | Any service with a local transaction and messaging |
| Scales to microservices / NoSQL / brokers | Poorly | Well |
| Complexity | In the infrastructure | **In the application** (compensations, idempotency, state) |

---

## 11. Implementation Options

| Approach | Notes |
|---|---|
| **Eventuate Tram Sagas** (Java) | Framework by Chris Richardson; orchestration-based sagas; used in the FTGO example app |
| **Axon Framework** | Event-sourcing + saga support (Java) |
| **MassTransit / NServiceBus** | .NET saga state machines |
| **Temporal / Cadence** | Durable workflow engines; code-defined sagas with retries and timers |
| **AWS Step Functions** | Managed state machine; `Catch` + compensation states |
| **Azure Durable Functions** | Orchestrator functions with compensation logic |
| **Camunda / Zeebe, Netflix Conductor** | BPMN / workflow-based orchestration |
| **Plain events on Kafka / RabbitMQ / SNS+SQS** | Choreography with the transactional outbox |

Example code (microservices.io): Eventuate Tram customers-and-orders examples for [choreography](https://github.com/eventuate-tram/eventuate-tram-examples-customers-and-orders) and [orchestration](https://github.com/eventuate-tram/eventuate-tram-sagas-examples-customers-and-orders).

### Minimal orchestrator sketch (pseudo-code)

```python
def create_order_saga(order):
    done = []                                   # completed compensable steps
    try:
        order_id = order_svc.create_pending(order);     done.append(lambda: order_svc.reject(order_id))
        credit_svc.reserve(order.customer_id, order.total, order_id)
        done.append(lambda: credit_svc.release(order.customer_id, order_id))
        stock_svc.reserve(order.items, order_id)
        done.append(lambda: stock_svc.release(order.items, order_id))

        payment_svc.capture(order_id)           # PIVOT: after this, only retry forward
        retry_forever(shipping_svc.schedule, order_id)      # retryable, idempotent
        retry_forever(order_svc.approve, order_id)
    except BusinessFailure:
        for compensate in reversed(done):       # reverse order
            retry_forever(compensate)           # compensations must succeed eventually
        raise
```

---

## 12. When to Use / When Not to Use

**Use sagas when**
- You need data consistency across services **without tight coupling**.
- You must **roll back or compensate** if one operation in the sequence fails.
- You use Database per Service and cannot (or should not) use 2PC.
- The business accepts **eventual consistency** with visible intermediate states.

**Sagas may not be suitable when**
- Transactions are **tightly coupled** and need strict isolation.
- **Compensating transactions occur in earlier participants** in complex ways, or steps cannot be undone at all.
- There are **cyclic dependencies** between services.
- Strong consistency is mandatory for every step; consider keeping the data in one service or database.

---

## 13. Pitfalls and Best Practices

| Pitfall | Better approach |
|---|---|
| No compensation designed for a step | Define the compensating action for every compensable step up front |
| Non-idempotent steps or compensations | Make all handlers idempotent with deduplication keys |
| Dual write (DB + broker) | Transactional outbox or event sourcing |
| Putting the pivot too early | Do reversible, risk-prone steps first; pivot last before retryable steps |
| Treating compensation as rollback | It is a new business action visible to others; model it explicitly (`CANCELLED`, `REFUNDED`) |
| Unbounded waits | Timeouts and dead-letter queues for stuck sagas |
| Invisible flow in choreography | Correlation IDs, distributed tracing, and a saga dashboard |
| Orchestrator as a god service | Keep it to workflow only; business logic stays in participants |
| Ignoring isolation | Apply semantic locks, commutative updates, reread values |
| Long sagas | Keep sagas short; consider redesigning service boundaries if sagas span too many services |

---

## 14. Interview Q&A

**Q1. Why can't we just use 2PC across microservices?**
It requires all participants to support distributed transactions, blocks while holding locks, creates a coordinator single point of failure, and lowers availability. It doesn't fit independent services, NoSQL stores, and message brokers.

**Q2. What is a compensating transaction?**
A new local transaction that semantically undoes the effect of an earlier committed step (refund, release reservation, cancel). It is not a database rollback, since the original change was already committed.

**Q3. Choreography vs orchestration?**
Choreography is decentralized (services react to events); it suits simple flows but gets hard to follow. Orchestration uses a central coordinator that issues commands and tracks state; it suits complex flows but adds a component to keep highly available.

**Q4. What is a pivot transaction?**
The point of no return. Before it, steps can be compensated; after it, all remaining steps must be retryable and eventually succeed.

**Q5. How do you avoid losing events if the DB commit succeeds but publishing fails?**
Use the transactional outbox: write the event in the same local transaction and publish via a relay (polling or CDC), giving at-least-once delivery; consumers are idempotent.

**Q6. What data anomalies can sagas cause and how do you mitigate them?**
Lost updates, dirty reads and fuzzy reads, because there is no isolation. Mitigate with semantic locks, commutative updates, pessimistic view (reorder steps), reread values, version files.

**Q7. How does a client learn the result of an asynchronous saga?**
Wait for completion before replying, return an ID and let the client poll, or push the result via WebSocket/webhook.

**Q8. What if a compensating transaction fails?**
Retry with backoff (it must be idempotent); after limits, move to a dead-letter / manual-intervention queue and alert. Compensation must be designed so it can eventually succeed.

---

## 15. Key Takeaways

- **Saga = a sequence of local transactions + compensating transactions**, replacing distributed ACID transactions across services.
- Two coordination styles: **choreography** (events, decentralized) and **orchestration** (central orchestrator, commands and replies).
- Classify steps: **compensable -> pivot -> retryable**; make post-pivot steps idempotent so the saga always finishes.
- You trade **isolation and automatic rollback** for availability and loose coupling; you must write compensations and add isolation countermeasures.
- Reliability needs the **transactional outbox**, **idempotent consumers**, persisted saga state, timeouts, and observability.
- Use sagas when you accept eventual consistency; avoid them for tightly coupled, strictly isolated transactions.

---

## 16. Sources

- Chris Richardson, *Pattern: Saga*, microservices.io (definition, choreography/orchestration examples, drawbacks, client outcome options, images): https://microservices.io/patterns/data/saga.html
- Microsoft Azure Architecture Center, *Saga Design Pattern* (compensable/pivot/retryable, choreography vs orchestration tables, data anomalies and countermeasures, when to use): https://learn.microsoft.com/en-us/azure/architecture/patterns/saga
- Chris Richardson, *Microservices Patterns* (Manning), chapter 4, sagas and isolation countermeasures: https://microservices.io/book
- Azure Architecture Center, *Idempotent Consumer pattern*: https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer
- Hector Garcia-Molina and Kenneth Salem, *Sagas* (1987), the original paper that introduced the term.

> The implementation-options table, state diagrams, walkthrough, and pseudo-code are the author's illustrations built on the concepts from the sources above.
