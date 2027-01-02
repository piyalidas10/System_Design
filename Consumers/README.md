# Consumers (Message Consumers, Consumer Groups & Competing Consumers)

> How message consumers read, share work, acknowledge, retry and scale — across Kafka, SQS and Azure Service Bus.

Related guides in this repo: [Kafka](../Kafka/README.md) · [Message Queue](../Message%20Queue/README.md) · [Event-Driven Architecture](../Event-Driven%20Architecture/README.md) · [Idempotency](../Idempotency/README.md) · [Delivery Guarantees](../Delivery%20Guarantees/README.md) · [Event Ordering](../Event%20Ordering/README.md) · [Autoscaling](../Autoscaling/README.md) · [Circuit Breaker](../Circuit%20Breaker/README.md)

---

## Table of Contents

1. [What is a consumer?](#1-what-is-a-consumer)
2. [Competing Consumers pattern](#2-competing-consumers-pattern)
3. [Competing Consumers vs Publisher-Subscriber](#3-competing-consumers-vs-publisher-subscriber)
4. [Kafka consumers: groups, partitions, rebalancing](#4-kafka-consumers-groups-partitions-rebalancing)
5. [Offsets and tracking position](#5-offsets-and-tracking-position)
6. [Acknowledgement, visibility timeout and PeekLock](#6-acknowledgement-visibility-timeout-and-peeklock)
7. [Poison messages and dead-letter queues](#7-poison-messages-and-dead-letter-queues)
8. [Idempotent consumers](#8-idempotent-consumers)
9. [Scaling consumers](#9-scaling-consumers)
10. [Comparison: Kafka vs SQS vs Service Bus](#10-comparison-kafka-vs-sqs-vs-service-bus)
11. [Best practices & pitfalls](#11-best-practices--pitfalls)
12. [Interview Q&A](#12-interview-qa)
13. [Key takeaways](#13-key-takeaways)
14. [Sources](#14-sources)
15. [Note on provenance](#15-note-on-provenance)

---

## 1. What is a consumer?

A **consumer** is a process that receives messages (or events) from a broker and performs work for each one. It sits at the receiving end of a queue or a log:

```mermaid
flowchart LR
    P1[Producer A] --> B[(Broker: queue / topic)]
    P2[Producer B] --> B
    B --> C1[Consumer 1]
    B --> C2[Consumer 2]
    B --> C3[Consumer 3]
```

Two delivery styles exist:

| Style | Who drives | Typical example |
|---|---|---|
| **Pull** | Consumer asks the broker for data at its own pace | Kafka, SQS long polling |
| **Push** | Broker sends data to the consumer | RabbitMQ consumers, Service Bus with a push-based trigger/SDK callback |

Kafka deliberately uses **pull**: the consumer issues fetch requests with an offset, which lets it catch up after a pause and batch reads optimally (see [Confluent consumer design](https://docs.confluent.io/kafka/design/consumer-design.html)).

---

## 2. Competing Consumers pattern

Multiple concurrent consumers read from the **same channel** and *compete* for messages; each message is handled by **one** consumer. Throughput scales by adding consumers.

![Competing Consumers diagram (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/competing-consumers-diagram.png)

*Image: Microsoft Azure Architecture Center — Competing Consumers pattern.*

**Benefits** (from the Azure pattern page):

- **Load levelling** — the queue is a buffer between producers and consumers.
- **Reliability** — a failed consumer instance does not block the producer; with transactional reads, a failed message goes back to the queue.
- **No complex coordination** — consumers need not know about each other.
- **Scalability** — scale consumer count on queue depth.
- **At-least-once delivery** from the queue.

**Use it when:** tasks are independent, the workload is variable, and you need availability.
**Avoid it when:** tasks have strict dependence or sequence, or must run synchronously.

A concrete implementation — Service Bus + Azure Functions with a dead-letter queue:

![Service Bus + Azure Functions competing consumers](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/competing-consumers.svg)

In that example the consumer uses **PeekLock** mode: it *completes* the message on success and *abandons* it on failure (making it available again), and the platform renews the lock automatically. Functions autoscale on queue depth.

---

## 3. Competing Consumers vs Publisher-Subscriber

| Aspect | Competing Consumers | Publisher-Subscriber |
|---|---|---|
| Who gets a message | **One** consumer | **Every** subscriber |
| Purpose | Share work / scale throughput | Fan-out notifications |
| Adding consumers | Increases throughput | Adds another independent copy of the stream |
| Ordering | Not guaranteed across consumers | Per subscriber, depends on broker |

Real systems combine both: a topic fans out to several **subscriptions**, and *each subscription* has a pool of competing consumers. Kafka's consumer groups are exactly that — different groups each see everything; consumers inside one group compete.

See also: [Azure Publisher-Subscriber pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber).

---

## 4. Kafka consumers: groups, partitions, rebalancing

A **consumer group** is identified by `group.id`. The key rule:

> **Each partition is consumed by exactly one consumer within a group at a time.**

![Kafka consumer groups](https://kafka.apache.org/images/consumer-groups.png)

*Image: Apache Kafka documentation.*

Implications:

- Max useful parallelism in a group = **number of partitions**. Extra consumers sit idle.
- Different groups are independent and each reads the full topic (pub/sub semantics).
- One consumer may own several partitions.

```mermaid
flowchart LR
    subgraph Topic
      P0[Partition 0]
      P1[Partition 1]
      P2[Partition 2]
      P3[Partition 3]
    end
    subgraph Group A
      A1[Consumer A1]
      A2[Consumer A2]
    end
    subgraph Group B
      B1[Consumer B1]
    end
    P0 --> A1
    P1 --> A1
    P2 --> A2
    P3 --> A2
    P0 --> B1
    P1 --> B1
    P2 --> B1
    P3 --> B1
```

### Group coordinator and rebalancing

A **group coordinator** (a broker, chosen from `group.id`) tracks group membership and committed offsets in the internal topic `__consumer_offsets`. When members join, leave or crash, partitions are **rebalanced**.

| | Classic protocol | New consumer protocol |
|---|---|---|
| Assignment done by | A group leader on the client side | The broker |
| Style | Eager or cooperative | Incremental |
| Disruption | Higher | Low |
| Enable | default | `group.protocol=consumer` (GA in Kafka 4.0) |

The Confluent page notes that Confluent Platform did not yet support the new protocol at the time of writing — check your distribution.

---

## 5. Offsets and tracking position

A broker must remember how far each consumer has read. The naive options both fail (Confluent):

- Mark a message consumed as soon as it is sent → a consumer crash **loses** it.
- Wait for an ack → a crash before the ack makes it be consumed **twice**.

Kafka's answer is the **consumer offset**: a per-partition integer the consumer commits. The *committed offset is the next offset to read*. If a partition is reassigned, the new owner starts at the last committed offset.

![Consumer position, committed offset, high watermark](https://docs.confluent.io/_images/consumer_position_image.png)

*Image: Confluent docs. Example in the figure: current position 6, committed offset 1, high watermark 10, log end offset 14. A consumer can read only up to the **high watermark**.*

Apache Kafka's own log pictures:

![Kafka log anatomy](https://kafka.apache.org/images/log_anatomy.png)

![Kafka log consumer](https://kafka.apache.org/images/log_consumer.png)

**When you commit relative to processing decides your guarantee** — see [Delivery Guarantees](../Delivery%20Guarantees/README.md).

---

## 6. Acknowledgement, visibility timeout and PeekLock

Queues without a log need another way to know a message was handled.

| System | Mechanism | On failure |
|---|---|---|
| **SQS** | Message becomes invisible for the *visibility timeout* after receive; consumer must **delete** it | If not deleted before timeout, it reappears and is redelivered |
| **Azure Service Bus** | **PeekLock**: lock the message, then **Complete** or **Abandon** | Abandon / lock expiry returns it to the queue; after `MaxDeliveryCount` it is dead-lettered |
| **Kafka** | Commit offset | Uncommitted offsets are re-read after restart/rebalance |

```mermaid
sequenceDiagram
    participant Q as Queue
    participant C as Consumer
    C->>Q: receive (message locked / invisible)
    Q-->>C: message
    alt processed OK
        C->>Q: delete / complete
    else crash or timeout
        Note over Q: lock/visibility expires
        Q-->>C: redeliver (maybe to another consumer)
    end
```

Set the visibility timeout / lock duration **longer than your worst-case processing time**, or extend it while working; otherwise another consumer picks up the same message and you get duplicates.

---

## 7. Poison messages and dead-letter queues

A **poison message** can never be processed successfully (bad payload, bug). Without a limit it is redelivered forever and wastes capacity.

Pattern (Azure page): after a configured number of attempts (e.g. `MaxDeliveryCount`), move it to a **dead-letter queue (DLQ)**, alert on DLQ depth, and let humans or a repair job inspect and replay.

```mermaid
flowchart LR
    Q[(Main queue)] --> C[Consumer]
    C -- success --> Done((Done))
    C -- failure --> R{attempts < max?}
    R -- yes --> Q
    R -- no --> D[(Dead-letter queue)]
    D --> Alert[Alert + inspect + replay]
```

---

## 8. Idempotent consumers

Brokers with at-least-once delivery will sometimes deliver the same message twice, so the consumer must tolerate duplicates. microservices.io's example: an `AccountDebited` message subtracts from a balance — processing it twice gives the wrong balance.

![Idempotent Consumer (microservices.io)](https://microservices.io/i/IdempotentConsumer/IdempotentConsumer.png)

*Image: microservices.io — Idempotent Consumer pattern.*

**Solution:** record the IDs of processed messages in the database, **in the same transaction** as the business change. Either a separate `PROCESSED_MESSAGES` table with primary key `(subscriberId, messageId)` (if the insert fails, roll back and ignore the message), or store the ID in the business entity.

Runnable demonstration (SQLite; **this code was run and its assertions passed**, balance ends at 55):

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE accounts (id TEXT PRIMARY KEY, balance INTEGER)")
db.execute("CREATE TABLE processed_messages (subscriber_id TEXT, message_id TEXT, PRIMARY KEY (subscriber_id, message_id))")
db.execute("INSERT INTO accounts VALUES ('A1', 100)")
db.commit()

def handle(subscriber_id, message_id, account, amount):
    """Dedup insert and business update share one transaction."""
    try:
        with db:  # commit on success, rollback on exception
            db.execute("INSERT INTO processed_messages VALUES (?, ?)", (subscriber_id, message_id))
            db.execute("UPDATE accounts SET balance = balance - ? WHERE id = ?", (amount, account))
        return "processed"
    except sqlite3.IntegrityError:
        return "duplicate-ignored"

assert handle("billing", "m-1", "A1", 30) == "processed"
assert handle("billing", "m-1", "A1", 30) == "duplicate-ignored"   # redelivery
assert handle("billing", "m-2", "A1", 10) == "processed"
assert handle("audit",   "m-1", "A1", 5)  == "processed"           # different subscriber
assert db.execute("SELECT balance FROM accounts WHERE id='A1'").fetchone()[0] == 55
```

More: [Idempotency](../Idempotency/README.md) · [Azure Idempotent Consumer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer).

---

## 9. Scaling consumers

- **Queues (SQS / Service Bus):** scale the number of consumer instances on **queue depth** (or age of oldest message). Functions/Lambda do this automatically.
- **Kafka:** scale consumers up to the partition count. Beyond that, add partitions (which changes key→partition mapping — see [Event Ordering](../Event%20Ordering/README.md)).
- **Backpressure:** pull-based consumers naturally control their rate; cap in-flight messages and use `max.poll.records` / prefetch limits.
- **Results:** if a producer needs a response, use a **reply queue** with a correlation ID.
- **Broker capacity:** a single queue can itself become a bottleneck — partition/shard the queues.

See [Autoscaling](../Autoscaling/README.md).

---

## 10. Comparison: Kafka vs SQS vs Service Bus

| Feature | Kafka | SQS Standard | SQS FIFO | Azure Service Bus |
|---|---|---|---|---|
| Model | Partitioned log; consumers track offsets | Queue; message deleted after processing | Queue with message groups | Queue / topic + subscriptions |
| Competing consumers | Within a consumer group (≤ partitions) | Yes | Yes (parallel across message groups) | Yes |
| Delivery | At-least-once by default | At-least-once | Dedup within window | At-least-once (PeekLock) |
| Ordering | Per partition | Best effort | Per message group | FIFO via sessions |
| Replay | Yes (reset offsets) | No (deleted) | No | No (except via other features) |
| DLQ | Application pattern / Connect | Redrive policy | Redrive policy | Built-in (`MaxDeliveryCount`) |

---

## 11. Best practices & pitfalls

**Best practices**

- Make handlers **idempotent**; assume duplicates.
- Commit/ack **after** successful processing (unless you deliberately want at-most-once).
- Configure a **DLQ** and alert on its depth.
- Keep processing time below the visibility timeout/lock, or renew it.
- Autoscale on backlog, not CPU alone.
- Keep handlers stateless so any consumer can take any message.
- Wrap downstream calls with timeouts and a [circuit breaker](../Circuit%20Breaker/README.md).

**Pitfalls**

- Assuming FIFO when using competing consumers — ordering is not guaranteed across consumers.
- More consumers than partitions in Kafka (idle consumers).
- Long processing causing a Kafka rebalance (missed poll deadline) or SQS redelivery.
- Retrying poison messages forever.
- Committing offsets before processing and silently losing data.

---

## 12. Interview Q&A

**Q1. What are competing consumers?**
Multiple consumers read the same queue; each message goes to exactly one, so throughput scales horizontally and a failed consumer does not stop the system.

**Q2. How is that different from pub/sub?**
Pub/sub delivers every message to every subscriber; competing consumers deliver each message to one consumer in the pool.

**Q3. In Kafka, 10 consumers in a group and a topic with 6 partitions — what happens?**
Six consumers get one partition each; four are idle (a partition is consumed by at most one consumer per group).

**Q4. What is a committed offset?**
The next offset the group should read for a partition; a new owner resumes from it.

**Q5. Why can a consumer see duplicates?**
It processed a message but crashed/timed out before acknowledging, so the broker redelivers. Hence idempotent handlers.

**Q6. What is a poison message and how do you handle it?**
A message that always fails. Limit retries and send it to a dead-letter queue.

**Q7. How do you keep ordering with competing consumers?**
Group related messages (Kafka key → partition, SQS message group ID, Service Bus sessions) so one consumer handles them in order.

**Q8. Pull vs push?**
Pull lets the consumer control pace and batch; push has lower latency but needs flow control.

---

## 13. Key takeaways

- Competing consumers = one message → one consumer; the basis for horizontal scaling.
- Kafka: one partition → one consumer per group; parallelism ≤ partition count.
- Offsets / acks are how a broker knows progress; *when* you commit defines the delivery guarantee.
- Always plan for duplicates (idempotency) and poison messages (DLQ).
- Scale on backlog; ordering requires grouping, which limits parallelism.

---

## 14. Sources

- Microsoft Learn — [Competing Consumers pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/competing-consumers)
- Microsoft Learn — [Publisher-Subscriber pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber)
- Microsoft Learn — [Idempotent Consumer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)
- Confluent — [Kafka consumer design](https://docs.confluent.io/kafka/design/consumer-design.html)
- Confluent — [Kafka delivery semantics](https://docs.confluent.io/kafka/design/delivery-semantics.html)
- microservices.io — [Idempotent Consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html)
- AWS — [SQS FIFO queue logic](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html) · [SQS standard queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- Apache Kafka — [documentation](https://kafka.apache.org/documentation/) (diagrams)

---

## 15. Note on provenance

- **From fetched pages:** the Competing Consumers benefits/considerations and Service Bus + Functions example (Azure); Kafka consumer-group rule, coordinator, `__consumer_offsets`, rebalance-protocol comparison, offset semantics and the position/high-watermark example (Confluent); idempotent-consumer solution and table design (microservices.io); SQS delivery/ordering facts (AWS). All images are the sources' own, hot-linked, and returned HTTP 200 when checked.
- **General knowledge / author synthesis:** the push-vs-pull table beyond Kafka, the comparison table in §10 (partly synthesised; verify against current vendor docs), the visibility-timeout sizing advice, backpressure tips, Mermaid diagrams and the Q&A.
- **Code:** the SQLite idempotent-consumer snippet was executed and its assertions passed. No other code is included.
