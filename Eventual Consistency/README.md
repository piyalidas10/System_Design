# Eventual Consistency

> What consistency models exist, how quorums (N/W/R) tune them, and how real systems like Dynamo and DynamoDB expose the trade-off.

Related guides: [CAP Theorem](../CAP_Theorem/README.md) · [Quorum](../Quorum/README.md) · [Replication](../Replication/README.md) · [Database Replicas](../Database_Replicas/README.md) · [Saga](../Saga/README.md) · [Event Ordering](../Event%20Ordering/README.md) · [Delivery Guarantees](../Delivery%20Guarantees/README.md) · [Consumers](../Consumers/README.md)

---

## Table of Contents

1. [Why consistency is a trade-off](#1-why-consistency-is-a-trade-off)
2. [Client-side consistency models](#2-client-side-consistency-models)
3. [Variations of eventual consistency](#3-variations-of-eventual-consistency)
4. [Server-side view: replication and N / W / R](#4-server-side-view-replication-and-n--w--r)
5. [Runnable demo: quorum checker](#5-runnable-demo-quorum-checker)
6. [Implementing session guarantees](#6-implementing-session-guarantees)
7. [Partitions: majority quorum vs write-always](#7-partitions-majority-quorum-vs-write-always)
8. [Real-world example: DynamoDB read consistency](#8-real-world-example-dynamodb-read-consistency)
9. [User-perceived consistency](#9-user-perceived-consistency)
10. [Practical techniques](#10-practical-techniques)
11. [Comparison table](#11-comparison-table)
12. [Best practices & pitfalls](#12-best-practices--pitfalls)
13. [Interview Q&A](#13-interview-qa)
14. [Key takeaways](#14-key-takeaways)
15. [Sources](#15-sources)
16. [Note on provenance](#16-note-on-provenance)

---

## 1. Why consistency is a trade-off

Early databases hid distribution behind **ACID** transactions. At internet scale, **network partitions are a given**, and the CAP theorem (Brewer, PODC 2000; proved by Gilbert and Lynch, 2002) says that during a partition you must choose between **consistency** and **availability**. Werner Vogels (Amazon CTO) argues that since the choice is forced, systems should expose it and let the application owner tune it.

Note that "C" in CAP is **not** the "C" in ACID: ACID consistency means a transaction takes the database from one valid state to another; CAP/replica consistency is about all replicas agreeing on a value.

```mermaid
flowchart LR
    W[Write to replica A] --> A[(Replica A)]
    A -. async replication .-> B[(Replica B)]
    A -. async replication .-> C[(Replica C)]
    R[Read from replica C] --> C
    note["Inconsistency window: C may still return the old value"]
    C --- note
```

See also [CAP Theorem](../CAP_Theorem/README.md).

---

## 2. Client-side consistency models

From the point of view of a client that reads and writes:

| Model | Guarantee after a write completes |
|---|---|
| **Strong** | Every subsequent read (by anyone) sees the new value |
| **Weak** | Subsequent reads are *not* guaranteed to see it; a number of conditions must be met first. The time until the update is visible is the **inconsistency window** |
| **Eventual** | A specific form of weak: if no new updates are made, **eventually** all reads return the last value |

**DNS** is the canonical eventually-consistent system: updates propagate through caches in a hierarchy, and with a TTL-bounded delay every client sees the new record.

---

## 3. Variations of eventual consistency

| Variation | Meaning |
|---|---|
| **Causal consistency** | If A tells B it wrote something, B's later reads see it (and its causal ancestors); unrelated processes get no guarantee |
| **Read-your-writes** | After you write, your own subsequent reads see that write (never an older value) |
| **Session consistency** | Read-your-writes, but only within a session; a new session may start with no guarantee |
| **Monotonic reads** | Once you've seen a value, you never see an older one |
| **Monotonic writes** | The system serialises a single process's writes |

Monotonic reads + read-your-writes are the properties most users actually notice: "my comment vanished after refresh" breaks the first; "I saved but see the old value" breaks the second.

---

## 4. Server-side view: replication and N / W / R

Let **N** = number of replicas, **W** = replicas that must acknowledge a write, **R** = replicas contacted for a read.

> **If W + R > N**, the write set and read set always overlap, so a read sees the latest write ⇒ **strong consistency**.
> If **W + R ≤ N**, reads may hit replicas that missed the write ⇒ **weak / eventual**.

| Configuration | Result |
|---|---|
| N=2, W=2, R=1 (synchronous replication) | Strong |
| N=2, W=1, R=1 | Not guaranteed (eventual) |
| N=3, W=2, R=2 | Strong; the common fault-tolerant setup |
| R=1, W=N | Optimised for reads (fast reads, slow/fragile writes) |
| W=1, R=N | Optimised for writes (fast writes, slow reads) |
| W < (N+1)/2 | Risk of **conflicting writes** (two disjoint write sets) |

```mermaid
flowchart LR
    subgraph "N = 3 replicas"
      R1[(R1)]
      R2[(R2)]
      R3[(R3)]
    end
    Wr["Write, W=2"] --> R1
    Wr --> R2
    Rd["Read, R=2"] --> R2
    Rd --> R3
    R2 -. overlap: has latest .-> Rd
```

Asynchronous RDBMS replication (log shipping, read replicas) is eventual consistency in this model — see [Replication](../Replication/README.md), [Database Replicas](../Database_Replicas/README.md), and [Quorum](../Quorum/README.md).

---

## 5. Runnable demo: quorum checker

**This code was executed and its assertions passed.**

```python
def classify(n, w, r):
    if w + r > n:
        return "strong (read/write sets overlap)"
    return "weak/eventual (W+R <= N)"

def write_conflict_risk(n, w):
    return w < (n + 1) / 2

assert classify(3, 2, 2).startswith("strong")
assert classify(2, 2, 1).startswith("strong")
assert classify(2, 1, 1).startswith("weak")
assert classify(3, 1, 1).startswith("weak")
assert classify(3, 1, 3).startswith("strong")   # W=1, R=N: write-optimised
assert classify(3, 3, 1).startswith("strong")   # R=1, N=W: read-optimised
assert write_conflict_risk(3, 1) and not write_conflict_risk(3, 2)
```

Printed results:

```
N=3 W=2 R=2: strong (read/write sets overlap); conflicting-writes risk=False
N=2 W=2 R=1: strong (read/write sets overlap); conflicting-writes risk=False
N=2 W=1 R=1: weak/eventual (W+R <= N); conflicting-writes risk=True
N=3 W=1 R=1: weak/eventual (W+R <= N); conflicting-writes risk=True
N=3 W=1 R=3: strong (read/write sets overlap); conflicting-writes risk=True
```

Note `N=3, W=1, R=3` is "strong" for reads but still risks conflicting writes — W+R>N does not prevent two concurrent writers from each reaching only one replica.

---

## 6. Implementing session guarantees

Vogels notes that **stickiness** (routing a client/session to the same server) gives read-your-writes and monotonic reads cheaply, but costs load balancing and failover flexibility. Alternatively the **client tracks versions** (last-written/last-seen version) and rejects or retries reads from replicas that are behind.

```mermaid
sequenceDiagram
    participant U as Client
    participant P as Primary
    participant Rp as Replica (lagging)
    U->>P: write x=2 (version 7)
    P-->>U: ok, version 7
    U->>Rp: read x (min_version=7)
    Rp-->>U: I'm at version 6 → retry / go to primary
    U->>P: read x
    P-->>U: x=2
```

---

## 7. Partitions: majority quorum vs write-always

During a partition you pick a side of the CAP trade-off:

- **Majority quorum** — only the side holding a majority keeps accepting reads/writes; the minority side is **unavailable**. Consistency is kept.
- **Write-always** — every side keeps accepting writes and the divergent histories are **merged after the partition heals**. Amazon's shopping cart is the classic example (a deleted item may reappear, but you never lose an add). Availability is kept.

Amazon's **Dynamo** lets the application owner tune N, W and R for the workload.

---

## 8. Real-world example: DynamoDB read consistency

From the DynamoDB developer guide:

- Tables and local secondary indexes offer two read options: **eventually consistent** (the **default**) and **strongly consistent**. All reads from **global secondary indexes (GSIs)** and **streams** are eventually consistent.
- An eventually consistent read might not reflect a just-completed write; repeating it after a short time should return the newer item. It costs **half** a strongly consistent read.
- Set `ConsistentRead=true` on `GetItem`, `Query` or `Scan` to get the most up-to-date data, reflecting all prior successful writes — only on tables and LSIs.
- DynamoDB provides **read-committed** isolation: reads return committed values and never a write that ultimately failed.
- **Global tables:** the default mode **MREC** (multi-Region eventual consistency) replicates typically within about a second; **MRSC** (multi-Region strong consistency) synchronously replicates to another Region before the write returns.

This is the N/W/R trade-off turned into an API flag: pay more for freshness.

---

## 9. User-perceived consistency

Vogels' summary: inconsistency is tolerated to gain performance and to survive partitions. What matters is **user-perceived consistency** — the inconsistency window should be **shorter than the time before the user's next page load**. If the replica catches up before the user looks again, nobody notices.

Design implication: apply strong consistency only where users or money would notice (balances, inventory decrement, unique usernames) and use eventual consistency for feeds, counts, recommendations, search indexes.

---

## 10. Practical techniques

*General knowledge — not from the fetched pages.*

| Technique | What it does |
|---|---|
| **Read repair** | On a read, compare replicas and write the newest value back to stale ones |
| **Anti-entropy / Merkle trees** | Background process compares replica hashes and syncs differences |
| **Hinted handoff** | A node temporarily holds writes for an unreachable replica and replays them |
| **Vector clocks / versions** | Detect concurrent updates so conflicts can be surfaced |
| **Last-writer-wins** | Pick the highest timestamp; simple, may lose updates (clock skew) |
| **CRDTs** | Data types (counters, sets) whose merge is commutative, associative and idempotent — replicas converge without coordination |
| **Saga / compensation** | For cross-service business transactions use local transactions + compensating actions instead of distributed locks — see [Saga](../Saga/README.md) |
| **Outbox + idempotent consumers** | Reliable event propagation between services — see [Delivery Guarantees](../Delivery%20Guarantees/README.md) |
| **Version in events** | Drop stale/out-of-order updates — see [Event Ordering](../Event%20Ordering/README.md) |

---

## 11. Comparison table

| Property | Strong | Eventual |
|---|---|---|
| Read after write | Always latest | May be stale for the inconsistency window |
| Availability under partition | Reduced (minority side blocked) | High (keep serving) |
| Latency | Higher (coordination, quorums) | Lower |
| Cost (DynamoDB) | 1× read unit | ½× read unit |
| Conflicts | Prevented | Must be detected/merged |
| Typical use | Banking balance, inventory lock | Feeds, likes, DNS, caches, search indexes |

---

## 12. Best practices & pitfalls

**Best practices**

- Choose consistency **per operation**, not per system.
- Offer read-your-writes for the user's own data (sticky routing or version tokens).
- Make every handler idempotent and every merge deterministic.
- Monitor **replication lag** and alert when it exceeds your user-perceived window.
- Document which reads may be stale (UI, API docs).

**Pitfalls**

- Reading from a replica immediately after writing to the primary.
- Assuming W+R>N prevents all anomalies (it doesn't stop concurrent conflicting writers or give transactions).
- Last-writer-wins with unsynchronised clocks silently losing data.
- Confusing ACID "consistency" with CAP "consistency".
- Using GSIs or streams where a strongly consistent read is required.

---

## 13. Interview Q&A

**Q1. What is eventual consistency?**
If no new updates are made, all replicas eventually converge and reads return the last written value; in the meantime reads may be stale.

**Q2. Is eventual consistency the same as "no consistency"?**
No — it's a defined guarantee (convergence) and can be strengthened with session guarantees such as read-your-writes.

**Q3. Explain N, W, R.**
N replicas, W acks per write, R replicas per read. W+R>N gives overlap and strong reads; N=3, W=2, R=2 is common.

**Q4. How do you give users read-your-writes with async replicas?**
Route their reads to the primary for a short time after a write, use sticky sessions, or pass a version token that replicas must satisfy.

**Q5. CAP: what do you sacrifice during a partition?**
Either consistency (keep accepting writes on both sides and merge later) or availability (block the minority side).

**Q6. Which DynamoDB reads can't be strongly consistent?**
GSIs and streams.

**Q7. How do you resolve conflicting writes?**
LWW, vector-clock-based detection with app-level merge, or CRDTs.

**Q8. ACID consistency vs CAP consistency?**
ACID: invariants hold after a transaction. CAP: all nodes see the same data.

---

## 14. Key takeaways

- Partitions are inevitable, so you trade consistency against availability/latency.
- Eventual consistency = convergence without a freshness promise; strengthen it with session guarantees.
- W+R>N ⇒ overlapping quorums ⇒ strong reads; the knobs let you optimise for read or write.
- What matters to users is that the inconsistency window is shorter than their next page load.
- Use strong consistency selectively; use CRDTs, versions, outbox and sagas to live with the rest.

---

## 15. Sources

- Werner Vogels — [Eventually Consistent – Revisited](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)
- AWS — [DynamoDB read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)
- Apache Kafka / Confluent and SQS pages used elsewhere in this series: [Delivery Guarantees](../Delivery%20Guarantees/README.md)

---

## 16. Note on provenance

- **From fetched pages:** the CAP history, strong/weak/eventual definitions, DNS example, the five eventual-consistency variations, N/W/R rules and example configurations, stickiness/versions, majority-quorum vs write-always (shopping cart), Dynamo tunability and "user-perceived consistency" (Vogels); DynamoDB read consistency, GSI/stream limits, read-committed, half cost, MREC/MRSC (AWS docs).
- **General knowledge / author synthesis:** §10 techniques (read repair, anti-entropy, hinted handoff, CRDTs, LWW), the note that `W+R>N` doesn't stop concurrent conflicting writes, the lagging-replica sequence diagram, comparison table, Mermaid diagrams and Q&A.
- **Images:** no verified diagram image was available for these sources, so only Mermaid diagrams are used.
- **Code:** the quorum checker was executed and its assertions passed. No other code is included.
