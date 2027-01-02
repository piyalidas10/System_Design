# Event Ordering

> When does order matter, what do Kafka, SQS and Azure actually guarantee, and what do you give up to get it?

Related guides: [Consumers](../Consumers/README.md) · [Delivery Guarantees](../Delivery%20Guarantees/README.md) · [Eventual Consistency](../Eventual%20Consistency/README.md) · [Kafka](../Kafka/README.md) · [Event-Driven Architecture](../Event-Driven%20Architecture/README.md) · [Message Queue](../Message%20Queue/README.md) · [Saga](../Saga/README.md)

---

## Table of Contents

1. [Why ordering is hard](#1-why-ordering-is-hard)
2. [Total vs partial ordering](#2-total-vs-partial-ordering)
3. [Kafka: ordering per partition](#3-kafka-ordering-per-partition)
4. [SQS FIFO: message group ID](#4-sqs-fifo-message-group-id)
5. [SQS Standard: best-effort ordering](#5-sqs-standard-best-effort-ordering)
6. [Azure Service Bus: sessions](#6-azure-service-bus-sessions)
7. [Ordering vs parallelism trade-off](#7-ordering-vs-parallelism-trade-off)
8. [Hot partitions / hot keys](#8-hot-partitions--hot-keys)
9. [Retries, idempotent producers and ordering](#9-retries-idempotent-producers-and-ordering)
10. [Handling out-of-order events when you can't prevent them](#10-handling-out-of-order-events-when-you-cant-prevent-them)
11. [Logical clocks (general background)](#11-logical-clocks-general-background)
12. [Comparison table](#12-comparison-table)
13. [Best practices & pitfalls](#13-best-practices--pitfalls)
14. [Interview Q&A](#14-interview-qa)
15. [Key takeaways](#15-key-takeaways)
16. [Sources](#16-sources)
17. [Note on provenance](#17-note-on-provenance)

---

## 1. Why ordering is hard

In a single-threaded program, order is free. In a distributed system, order can be lost because of:

- **Multiple producers** with unsynchronised clocks.
- **Multiple partitions / shards / queues** — each is its own sequence.
- **Competing consumers** — consumer B may finish message 2 before consumer A finishes message 1 (see [Consumers](../Consumers/README.md)).
- **Retries** — a failed message 1 retried after message 2 succeeded.
- **Network reordering and redelivery.**

Every broker therefore offers **ordering within a scope** (partition, group, session) rather than global ordering — and you choose the scope with your *key*.

---

## 2. Total vs partial ordering

| | Total order | Partial (per-key) order |
|---|---|---|
| Guarantee | All events in one single sequence | Events with the *same key* are ordered; different keys are unordered relative to each other |
| Cost | One writer/queue/partition ⇒ no parallelism | Parallelism = number of keys/partitions |
| When needed | Rare: global ledgers, strict audit sequences | Most real cases: per-user, per-order, per-account |

Most business rules only need order **per entity** ("events of order #42 stay in order"), not across the world. Design for the narrowest scope that is correct.

---

## 3. Kafka: ordering per partition

A Kafka topic is split into partitions; each partition is an append-only log, and ordering is guaranteed **within a partition only**.

![Kafka log anatomy](https://kafka.apache.org/images/log_anatomy.png)

*Image: Apache Kafka documentation — records are appended in order and get increasing offsets.*

**How the producer picks the partition** (Confluent producer design): it can balance randomly, or use a **key** hashed to a partition. For example, using `user id` as the key puts all of one user's data in the same partition, giving consumers locality **and** per-user order.

```mermaid
flowchart LR
    P[Producer] -->|"key = alice"| H{"hash(key) % N"}
    P -->|"key = bob"| H
    H --> P0[Partition 0]
    H --> P1[Partition 1]
    H --> P2[Partition 2]
    P0 --> C0[Consumer in group]
    P1 --> C1[Consumer in group]
    P2 --> C2[Consumer in group]
```

Within a consumer group each partition is read by exactly one consumer, so per-partition order is preserved end to end:

![Kafka consumer groups](https://kafka.apache.org/images/consumer-groups.png)

Batching (`batch.size`, `linger.ms`) happens per partition and does not reorder records.

### Runnable demo — per-key order is preserved, global order is not

The snippet below hashes keys to partitions and asserts that, inside every partition, each key's events remain in sequence. **It was executed and its assertions passed** (with 4 partitions: all `bob` events landed in partition 0; `alice` and `carol` in partition 3 — one key never splits across partitions).

```python
import zlib
from collections import defaultdict

PARTITIONS = 4
def partition(key): return zlib.crc32(key.encode()) % PARTITIONS   # stable hash

events = [("alice", 1), ("bob", 1), ("alice", 2), ("carol", 1), ("bob", 2), ("alice", 3), ("bob", 3)]
parts = defaultdict(list)
for key, seq in events:
    parts[partition(key)].append((key, seq))

for p, evs in parts.items():                 # per-key order inside a partition
    per_key = defaultdict(list)
    for k, s in evs: per_key[k].append(s)
    for k, seqs in per_key.items():
        assert seqs == sorted(seqs)

for k in {"alice", "bob", "carol"}:          # a key maps to exactly one partition
    assert sum(any(e[0] == k for e in evs) for evs in parts.values()) == 1
```

> **Caution:** if you **add partitions** to a topic, `hash(key) % N` changes, so a key may move to another partition and its ordering across the change is lost. Over-provision partitions up front.

---

## 4. SQS FIFO: message group ID

SQS FIFO queues order messages **per message group ID**. (Facts from the AWS FIFO logic page.)

- A group ID is **mandatory**. Messages with different group IDs may be processed out of order relative to each other.
- For **strict total order**, use **one** group ID for everything — at the cost of parallelism.
- Different group IDs allow **parallel consumers**.
- A receive call returns up to **10 messages**. While some messages of a group are in flight, no further messages from the same group are returned until they are deleted or their visibility timeout expires.
- You cannot request a specific group.
- Producer retries with the same **deduplication ID** create no duplicates and keep order, provided at least one ack arrives before the dedup interval expires; consumer retries use the same receive-request attempt ID.

```mermaid
flowchart LR
    subgraph FIFO queue
      G1["group A: A1 → A2 → A3"]
      G2["group B: B1 → B2"]
    end
    G1 --> W1[Worker 1: A1, A2, A3 in order]
    G2 --> W2[Worker 2: B1, B2 in order]
```

Workers 1 and 2 run in parallel, but within each group the order is strict. This is "SQS's partition key".

*No official diagram image could be verified for this page, so only a Mermaid diagram is given.*

---

## 5. SQS Standard: best-effort ordering

SQS **Standard** queues deliver **at least once**, and duplicates and out-of-order delivery may occasionally occur; ordering is **best effort** (AWS). Messages are stored redundantly across AZs. Good fits: decoupling background work, worker allocation, batching — workloads where order does not matter.

If you need order, switch to FIFO (or make the consumer order-tolerant, §10).

---

## 6. Azure Service Bus: sessions

The Azure Competing Consumers page notes that message ordering isn't guaranteed across competing consumers, and that Service Bus can provide **FIFO through message sessions**: messages sharing a `SessionId` are delivered, in order, to one consumer at a time — the same idea as a Kafka key or an SQS group ID.

![Competing consumers (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/competing-consumers-diagram.png)

---

## 7. Ordering vs parallelism trade-off

```mermaid
flowchart LR
    A["1 key / 1 group / 1 partition<br/>total order<br/>no parallelism"] --- B["N keys / N groups<br/>per-key order<br/>parallelism up to N"] --- C["no key / standard queue<br/>no order<br/>max parallelism"]
```

| Choice | Ordering | Max parallelism | Typical use |
|---|---|---|---|
| Single group / partition | Total | 1 consumer | Ledger with strict global sequence |
| Key per entity | Per entity | # of partitions/groups | Orders, accounts, users |
| No ordering | None | Unlimited | Emails, thumbnails, independent jobs |

Rule of thumb: **pick the key so that events that must be ordered share it, and nothing else does.**

---

## 8. Hot partitions / hot keys

Keyed ordering ties all events of a key to one partition/group, which is one consumer. A very active key (a celebrity user, a giant tenant) becomes a **hot partition**: that one consumer lags while others sit idle.

Mitigations:

- Choose a **finer-grained key** (e.g. `order_id` instead of `customer_id`) if the business rule allows it.
- **Salt** the key (`tenant#0…tenant#k`) only if you can give up ordering across the salt buckets.
- Move heavy keys to a dedicated topic/queue and scale that consumer vertically.
- Monitor per-partition lag, not just the total.

Related: [Multi-Tenancy](../Multi-Tenancy/README.md) (noisy neighbour).

---

## 9. Retries, idempotent producers and ordering

Retries are the classic way ordering breaks: message 1 fails, message 2 succeeds, message 1 is retried and lands *after* 2.

- **Kafka idempotent producer** (since 0.11.0.0): a producer ID plus **sequence numbers** let the broker dedupe resends *and keep order* (Confluent delivery-semantics page).
- **SQS FIFO**: the dedup ID makes producer retries safe without reordering.
- **Consumer side**: with competing consumers, a failed message that is retried can overtake or be overtaken. Per-key grouping (§3–§6) avoids this because the whole group is blocked until the message succeeds or is dead-lettered.

Blocking a group behind a poison message is a trade-off: you keep order but stall that key. Decide explicitly whether to skip + dead-letter or halt.

See [Delivery Guarantees](../Delivery%20Guarantees/README.md).

---

## 10. Handling out-of-order events when you can't prevent them

Sometimes you cannot or do not want strict ordering. Make the *consumer* order-tolerant:

| Technique | Idea |
|---|---|
| **Version / sequence number in the event** | Apply only if `event.version > stored.version`; drop stale ones |
| **Last-writer-wins by timestamp** | Simple but vulnerable to clock skew |
| **Commutative operations** | Design updates (increments, set-union) so order does not matter — see CRDTs in [Eventual Consistency](../Eventual%20Consistency/README.md) |
| **Buffer and reorder** | Hold early events briefly until the gap fills (adds latency) |
| **State-carrying events** | Send "balance = 70" instead of "debit 30", so a later event overwrites an earlier one |

---

## 11. Logical clocks (general background)

Wall clocks across machines disagree, so distributed systems use *logical* time:

- **Lamport clock** — a counter incremented on each event and updated to `max(local, received)+1` on receive. Gives a consistent total order that respects causality (if A→B then L(A) < L(B)), but cannot tell concurrent events from ordered ones.
- **Vector clock** — one counter per node; comparing vectors tells you whether events are *causally ordered* or *concurrent*. Used for conflict detection in Dynamo-style stores.
- **Sequence number per key** — the pragmatic approach in event-driven systems; what Kafka offsets, SQS FIFO sequence numbers and idempotent-producer sequence numbers are.

*This section is general knowledge, not drawn from the fetched pages.*

---

## 12. Comparison table

| System | Ordering scope | How you choose it | Parallelism unit | Out-of-order risk |
|---|---|---|---|---|
| Kafka | Per partition | Message key (hash) | Partition (one consumer per group) | Across partitions; when partition count changes; without idempotent producer + retries |
| SQS FIFO | Per message group ID | `MessageGroupId` | Message group | Across groups |
| SQS Standard | Best effort | — | Any | Occasionally |
| Service Bus | Per session | `SessionId` | Session | Across sessions / without sessions |

---

## 13. Best practices & pitfalls

**Best practices**

- Decide which entity needs ordering and key by it.
- Over-provision partitions up front; avoid changing partition count on ordered topics.
- Enable idempotent producers; keep `max in-flight` settings compatible with ordering.
- Put a version/sequence number in events anyway — it's cheap insurance.
- Track consumer lag per partition/group.

**Pitfalls**

- Believing a topic is globally ordered.
- Using a low-cardinality key → hot partitions.
- Adding partitions to a keyed topic mid-flight.
- Using timestamps from different machines as ordering.
- Using SQS Standard where ordering matters.
- Blocking an entire group behind one poison message without alerting.

---

## 14. Interview Q&A

**Q1. Does Kafka guarantee ordering?**
Only within a partition. Use a key to send related events to the same partition.

**Q2. How do you get strict global ordering?**
A single partition / single message group — which means one consumer and no parallelism.

**Q3. What is the SQS FIFO message group ID?**
The ordering scope: messages in one group are delivered in order; different groups can be processed in parallel.

**Q4. Why can adding partitions break ordering?**
`hash(key) % N` changes, so existing keys can map to new partitions while old messages are still unread on the old one.

**Q5. How do retries break order and how do you prevent it?**
A retried message arrives after later ones. Use idempotent producers (sequence numbers), per-key grouping, and version checks in consumers.

**Q6. Order matters but one customer produces 80% of traffic — what do you do?**
Use a finer key (order ID), or isolate the hot key; accept per-order rather than per-customer ordering.

**Q7. Lamport vs vector clocks?**
Lamport gives a causality-consistent total order but can't detect concurrency; vector clocks can.

---

## 15. Key takeaways

- Ordering is always **scoped** — partition, message group, session — never free and global.
- The **key** you choose defines both ordering and your maximum parallelism.
- More ordering ⇒ less parallelism; hot keys are the cost.
- Retries and redelivery threaten order; idempotent producers and per-key blocking mitigate.
- When in doubt, make consumers tolerant with versions or state-carrying events.

---

## 16. Sources

- Confluent — [Kafka producer design](https://docs.confluent.io/kafka/design/producer-design.html)
- Confluent — [Kafka delivery semantics](https://docs.confluent.io/kafka/design/delivery-semantics.html)
- Confluent — [Kafka consumer design](https://docs.confluent.io/kafka/design/consumer-design.html)
- AWS — [SQS FIFO queue logic](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html)
- AWS — [SQS standard queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- Microsoft Learn — [Competing Consumers pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/competing-consumers)
- Apache Kafka — [documentation](https://kafka.apache.org/documentation/) (diagrams)

---

## 17. Note on provenance

- **From fetched pages:** Kafka producer key→partition behaviour and `batch.size`/`linger.ms` (Confluent producer design); idempotent producer with producer ID + sequence number (Confluent delivery semantics); all SQS FIFO and Standard facts (AWS); Service Bus sessions and the "ordering isn't guaranteed" caveat (Azure). Images are the sources' own and returned HTTP 200.
- **General knowledge / author synthesis:** total-vs-partial framing, hot-partition mitigations, the partition-count-change caveat, out-of-order handling techniques, Lamport/vector clocks, comparison table, diagrams and Q&A. Verify vendor-specific settings against current docs.
- **Code:** the Python partitioning demo was executed and its assertions passed. No other code is included.
