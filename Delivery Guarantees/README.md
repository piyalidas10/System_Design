# Delivery Guarantees (At-Most-Once, At-Least-Once, Exactly-Once)

> What a messaging system can promise about delivery, where each promise breaks, and how "exactly once" is really built.

Related guides: [Consumers](../Consumers/README.md) · [Event Ordering](../Event%20Ordering/README.md) · [Idempotency](../Idempotency/README.md) · [Kafka](../Kafka/README.md) · [Saga](../Saga/README.md) · [Message Queue](../Message%20Queue/README.md) · [Event-Driven Architecture](../Event-Driven%20Architecture/README.md)

---

## Table of Contents

1. [The three guarantees](#1-the-three-guarantees)
2. [What "committed" means in Kafka](#2-what-committed-means-in-kafka)
3. [Producer-side semantics](#3-producer-side-semantics)
4. [Consumer-side semantics and the commit order](#4-consumer-side-semantics-and-the-commit-order)
5. [Runnable demo: commit order decides loss vs duplication](#5-runnable-demo-commit-order-decides-loss-vs-duplication)
6. [Exactly-once in Kafka](#6-exactly-once-in-kafka)
7. [Exactly-once to external systems](#7-exactly-once-to-external-systems)
8. [SQS: standard vs FIFO](#8-sqs-standard-vs-fifo)
9. [Idempotent consumer pattern](#9-idempotent-consumer-pattern)
10. [Transactional outbox (dual-write problem)](#10-transactional-outbox-dual-write-problem)
11. [Why "exactly once" is really "effectively once"](#11-why-exactly-once-is-really-effectively-once)
12. [Comparison table](#12-comparison-table)
13. [Best practices & pitfalls](#13-best-practices--pitfalls)
14. [Interview Q&A](#14-interview-qa)
15. [Key takeaways](#15-key-takeaways)
16. [Sources](#16-sources)
17. [Note on provenance](#17-note-on-provenance)

---

## 1. The three guarantees

| Guarantee | Meaning | Failure behaviour | Typical use |
|---|---|---|---|
| **At-most-once** | Delivered 0 or 1 times | Messages may be **lost**; never redelivered | Metrics, logs where loss is acceptable |
| **At-least-once** | Delivered 1 or more times | Never lost, but **duplicates** possible | Most business systems (+ idempotent consumers) |
| **Exactly-once** | Delivered once and only once | Neither loss nor duplicates | Payments, inventory — expensive and scope-limited |

```mermaid
flowchart LR
    A["At-most-once<br/>send, don't retry"] --> L["Risk: LOSS"]
    B["At-least-once<br/>retry until ack"] --> D["Risk: DUPLICATES"]
    C["Exactly-once<br/>retry + dedupe/transaction"] --> X["Cost: latency, complexity, bounded scope"]
```

Kafka's default is **at-least-once**. You get at-most-once by disabling producer retries and committing offsets *before* processing (Confluent).

---

## 2. What "committed" means in Kafka

Kafka treats a message as **committed** to the log once it is safely replicated: it will not be lost as long as **at least one in-sync replica** broker stays alive. Everything below builds on that durability — the open questions are about retries and consumer position, not about whether the broker kept the data.

![Kafka log anatomy](https://kafka.apache.org/images/log_anatomy.png)

*Image: Apache Kafka documentation.*

---

## 3. Producer-side semantics

| Semantics | How (Confluent) |
|---|---|
| **At-most-once** | Fire and forget, or wait only for the leader's ack, and don't retry |
| **At-least-once** | Resend if no response arrives (response could have been lost *after* the write succeeded ⇒ duplicate) |
| **Idempotent producer** (since 0.11.0.0) | Producer ID + per-partition **sequence number** let the broker discard duplicates and keep order |
| **Exactly-once** | **Transactional** delivery across partitions — higher latency |

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    P->>B: send(m, seq=7)
    B-->>P: ack lost in network
    P->>B: retry send(m, seq=7)
    Note over B: sees (producerId, seq=7) already written → drops duplicate
    B-->>P: ack
```

---

## 4. Consumer-side semantics and the commit order

The guarantee on the consumer side is decided by **the order of "process" and "save position"** (Confluent):

| Semantics | Order | If it crashes between the two steps |
|---|---|---|
| **At-most-once** | Save position → process | Message was recorded as read but never processed ⇒ **lost** |
| **At-least-once** | Process → save position | Message processed but position not saved ⇒ **re-processed** (use a primary key so updates are idempotent) |
| **Exactly-once (Kafka→Kafka)** | Write output *and* offset in one transaction | Both or neither |

The consumer's position/offset model:

![Consumer position, committed offset, high watermark](https://docs.confluent.io/_images/consumer_position_image.png)

*Image: Confluent docs.*

---

## 5. Runnable demo: commit order decides loss vs duplication

A tiny simulation of one consumer that crashes once while handling `m1`, then restarts from its committed offset. **This code was executed and its assertions passed.**

```python
class Broker:
    def __init__(self, msgs): self.msgs = msgs; self.committed = 0

def run(mode, crash_at):
    """Consume messages; crash once while handling message index crash_at;
    restart from the committed offset."""
    b = Broker(["m0", "m1", "m2"]); processed = []; crashed = False
    while b.committed < len(b.msgs):
        pos = b.committed
        try:
            while pos < len(b.msgs):
                if mode == "at-most-once":
                    b.committed = pos + 1                 # commit first ...
                    if pos == crash_at and not crashed:
                        crashed = True; raise RuntimeError("crash before processing")
                    processed.append(b.msgs[pos])         # ... then process
                else:                                     # at-least-once
                    processed.append(b.msgs[pos])         # process first ...
                    if pos == crash_at and not crashed:
                        crashed = True; raise RuntimeError("crash before commit")
                    b.committed = pos + 1                 # ... then commit
                pos += 1
        except RuntimeError:
            pass
    return processed

assert run("at-most-once", 1)  == ["m0", "m2"]                # m1 lost
assert run("at-least-once", 1) == ["m0", "m1", "m1", "m2"]    # m1 duplicated
```

Output: at-most-once → `['m0', 'm2']`; at-least-once → `['m0', 'm1', 'm1', 'm2']`.

---

## 6. Exactly-once in Kafka

For **Kafka-to-Kafka** pipelines (consume → transform → produce), exactly-once means writing the **output records and the consumed offsets in the same transaction**. Downstream consumers choose what they see with `isolation_level`:

| `isolation_level` | Reads |
|---|---|
| `read_uncommitted` (default) | All records, including those of open/aborted transactions |
| `read_committed` | Only records of committed transactions |

```mermaid
flowchart LR
    In[(Input topic)] --> App[Consume + process]
    App -->|"transaction: output records + offsets"| Out[(Output topic)]
    Out --> R["Reader with read_committed<br/>sees only committed records"]
```

*Cost:* extra coordination and latency; therefore not the default.

---

## 7. Exactly-once to external systems

Kafka's transaction cannot span an arbitrary database or API. Confluent's options:

1. Use **Kafka Connect** offset management.
2. Store the **offset together with the data** in the destination, atomically, and on restart read the offset back from the destination (the HDFS connector example).

Many systems claim exactly-once but do not account for failures outside the system itself (Confluent) — see §11.

---

## 8. SQS: standard vs FIFO

| | Standard | FIFO |
|---|---|---|
| Delivery | **At-least-once**; duplicates and out-of-order delivery can occur | Producer-side deduplication via **deduplication ID** |
| Ordering | Best effort | Per message group ID |
| Duplicate protection | None built in — consumers must be idempotent | Retrying with the same dedup ID creates no duplicate, provided at least one ack arrives before the dedup interval expires |

Even with FIFO, a consumer that processes a message and crashes before deleting it will see it again after the visibility timeout. The dedup ID protects the **producer→queue** hop only.

---

## 9. Idempotent consumer pattern

Because most brokers are at-least-once, make the consumer safe to repeat. microservices.io's pattern: record processed message IDs in the database **inside the business transaction** — a `PROCESSED_MESSAGES` table keyed by `(subscriberId, messageId)`; if the insert fails, roll back and ignore the message. Or store the ID on the business entity.

![Idempotent Consumer](https://microservices.io/i/IdempotentConsumer/IdempotentConsumer.png)

*Image: microservices.io.*

Runnable example: see [Consumers §8](../Consumers/README.md#8-idempotent-consumers) (SQLite, assertions passed). Also [Idempotency](../Idempotency/README.md) and the [Azure Idempotent Consumer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer).

---

## 10. Transactional outbox (dual-write problem)

*General knowledge — not from the fetched pages.*

A service that updates its DB **and** publishes an event has a dual-write problem: either step can fail alone, causing a lost or phantom event. The **outbox pattern** writes the event to an `outbox` table in the *same local transaction* as the business change; a separate relay (poller or CDC) publishes it to the broker with at-least-once semantics. Combined with an idempotent consumer, the end-to-end effect is exactly-once.

```mermaid
flowchart LR
    S[Service] -->|"one DB transaction"| DB[(Business table + Outbox table)]
    DB --> Relay[Relay / CDC]
    Relay -->|at-least-once| Broker[(Broker)]
    Broker --> C[Idempotent consumer]
```

For multi-service workflows see [Saga](../Saga/README.md).

---

## 11. Why "exactly once" is really "effectively once"

A sender cannot tell "request lost" from "response lost" — both look like silence (the Two Generals problem). So it must either give up (maybe lost) or retry (maybe duplicate). True exactly-once *delivery* is not achievable over an unreliable network; what systems offer is **exactly-once *processing/effect***:

> **at-least-once delivery + idempotent/transactional processing = effectively-once**

The guarantee also has a **boundary**: Kafka transactions cover Kafka topics; once you call an email API or a third-party payment service, you need idempotency keys or deduplication there too.

---

## 12. Comparison table

| Aspect | At-most-once | At-least-once | Exactly-once (effective) |
|---|---|---|---|
| Producer | No retry | Retry on timeout | Idempotent producer / transactions |
| Consumer | Commit then process | Process then commit | Offset + output atomic, or dedupe by ID |
| Loss | Possible | No | No |
| Duplicates | No | Possible | No (within scope) |
| Latency / complexity | Lowest | Low | Highest |
| Typical | Telemetry | Default for business events | Money, inventory, counters |

---

## 13. Best practices & pitfalls

**Best practices**

- Default to **at-least-once + idempotent consumers**.
- Use stable **business IDs** (or idempotency keys) rather than random ones generated at retry time.
- Keep the dedup record and the business effect in **one transaction**.
- Use the outbox pattern instead of dual writes.
- Define the **scope** of any exactly-once claim (which systems are inside the transaction).
- Retain dedup records at least as long as the broker's maximum redelivery window.

**Pitfalls**

- Committing the offset before processing and not realising data can be lost.
- Assuming a FIFO queue or `acks=all` removes the need for idempotency.
- Dedup table without a unique constraint (race conditions).
- Expiring dedup keys before the message can still be redelivered.
- Exactly-once Kafka settings assumed to cover a database write.

---

## 14. Interview Q&A

**Q1. Define the three delivery guarantees.**
At-most-once: may lose, never duplicates. At-least-once: never loses, may duplicate. Exactly-once: neither.

**Q2. What does Kafka provide by default?**
At-least-once.

**Q3. How do you get at-most-once in Kafka?**
Disable producer retries and commit offsets before processing.

**Q4. How does the idempotent producer work?**
Producer ID + sequence number per partition; the broker rejects already-seen sequences.

**Q5. How does Kafka achieve exactly-once for stream processing?**
Output records and consumed offsets are committed in one transaction; readers use `read_committed`.

**Q6. Can you have exactly-once delivery?**
Not strictly over a network that can drop acknowledgements; you get exactly-once *effect* using at-least-once + idempotency/transactions.

**Q7. Why is the outbox pattern needed?**
To avoid dual-write inconsistency between the database and the broker.

**Q8. SQS FIFO deduplication — what does it protect?**
Producer retries within the dedup interval; consumers still need idempotency.

---

## 15. Key takeaways

- Where you place "commit" relative to "process" decides loss vs duplication.
- At-least-once + idempotent consumer is the practical default.
- Exactly-once is bounded by the system that owns the transaction.
- Use the outbox pattern for DB + event atomicity; sagas for cross-service flows.

---

## 16. Sources

- Confluent — [Kafka delivery semantics](https://docs.confluent.io/kafka/design/delivery-semantics.html)
- Confluent — [Kafka consumer design](https://docs.confluent.io/kafka/design/consumer-design.html)
- AWS — [SQS FIFO queue logic](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html)
- AWS — [SQS standard queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- microservices.io — [Idempotent Consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html)
- Microsoft Learn — [Idempotent Consumer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)
- Apache Kafka — [documentation](https://kafka.apache.org/documentation/) (diagram)

---

## 17. Note on provenance

- **From fetched pages:** the three definitions; "committed" with in-sync replica; producer and consumer semantics, idempotent producer (0.11.0.0, producer ID + sequence), transactions, `isolation_level`, the offset-with-data approach for external systems, "default is at-least-once", and the caveat about systems ignoring outside failures (Confluent); SQS standard/FIFO facts (AWS); processed-messages table design (microservices.io). Images are the sources' own and returned HTTP 200.
- **General knowledge / author synthesis:** the outbox section, the Two Generals / "effectively once" argument, dedup-retention advice, the comparison table, Mermaid diagrams and Q&A.
- **Code:** the commit-order simulation was executed and its assertions passed (a toy model, not a real Kafka client). The SQLite idempotent-consumer example lives in [Consumers](../Consumers/README.md) and was also executed.
