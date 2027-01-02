# Quorum in Distributed Systems

> *A quorum is the minimum number of nodes that must agree or acknowledge for an operation to be considered valid. It is the mechanism that lets replicated systems stay consistent and keep working when some nodes fail or the network splits.*

---

## Table of Contents
1. [What is a Quorum?](#1-what-is-a-quorum)
2. [Majority Quorum Math](#2-majority-quorum-math)
3. [Quorum for Consensus (Raft / Paxos)](#3-quorum-for-consensus-raft--paxos)
4. [Quorum for Replicated Data (R + W > N)](#4-quorum-for-replicated-data-r--w--n)
5. [Tunable Consistency in Cassandra](#5-tunable-consistency-in-cassandra)
6. [Multi-Datacenter Quorums](#6-multi-datacenter-quorums)
7. [Network Partitions and Split Brain](#7-network-partitions-and-split-brain)
8. [Sloppy Quorum, Hinted Handoff and Repair](#8-sloppy-quorum-hinted-handoff-and-repair)
9. [Quorum in Real Systems](#9-quorum-in-real-systems)
10. [Limitations and Pitfalls](#10-limitations-and-pitfalls)
11. [Interview Q&A](#11-interview-qa)
12. [Key Takeaways](#12-key-takeaways)
13. [Sources](#13-sources)

---

## 1. What is a Quorum?

When data or decisions are spread across several machines, you need a rule for "enough of them agree". A **quorum** is that rule: the minimum number of votes (or replica acknowledgements) needed before an operation counts.

The most common choice is a **majority**: more than half of the nodes. Any two majorities **must overlap in at least one node**, and that overlap is what makes quorums useful:

- Two competing leaders cannot both win a majority vote, so there is **at most one leader**.
- A read quorum and a write quorum can be chosen so they always share a node, so a read **sees the latest acknowledged write**.

```mermaid
flowchart LR
    subgraph Cluster["5-node cluster (majority quorum = 3)"]
      N1((N1)):::q
      N2((N2)):::q
      N3((N3)):::q
      N4((N4))
      N5((N5))
    end
    W["Write acknowledged by N1, N2, N3"] --> N1 & N2 & N3
    classDef q fill:#cde8ff,stroke:#2b6cb0
```

> Quorums trade a little latency (waiting for several nodes) for **correctness under failure**.

---

## 2. Majority Quorum Math

```
Quorum size        = floor(N / 2) + 1
Failures tolerated = N - quorum = floor((N - 1) / 2)
```

| Nodes (N) | Quorum | Failures tolerated |
|---|---|---|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | **1** |
| 4 | 3 | 1 |
| 5 | 3 | **2** |
| 6 | 4 | 2 |
| 7 | 4 | **3** |

**Why use an odd number of nodes?** Going from 3 to 4 nodes adds cost but tolerates no extra failures (still 1), and from 5 to 6 likewise (still 2). Even-sized clusters can also split into two equal halves where **neither side has a majority**, so the cluster stalls. Prefer 3, 5 or 7.

---

## 3. Quorum for Consensus (Raft / Paxos)

**Consensus** means multiple servers agree on a value, and once decided, the decision is final. In the words of the Raft site: *typical consensus algorithms make progress when any majority of their servers is available; for example, a cluster of 5 servers can continue to operate even if 2 servers fail. If more servers fail, they stop making progress (but will never return an incorrect result).*

Quorums are used in two places in Raft/Paxos-style protocols:

| Use | Quorum rule |
|---|---|
| **Leader election** | A candidate becomes leader only after receiving votes from a majority of servers |
| **Log replication / commit** | An entry is committed once the leader has stored it on a majority |

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    participant F3 as Follower 3 (down)
    participant F4 as Follower 4 (slow)
    C->>L: set x = 3
    L->>L: append to local log
    par replicate
        L->>F1: AppendEntries(x=3)
        L->>F2: AppendEntries(x=3)
        L--xF3: AppendEntries (no response)
        L-->>F4: AppendEntries (delayed)
    end
    F1-->>L: ack
    F2-->>L: ack
    Note over L: Leader + F1 + F2 = 3 of 5 = majority, so entry is COMMITTED
    L->>C: OK
    F4-->>L: ack (later)
```

Because any two majorities overlap, a newly elected leader always has a node that saw every committed entry, so **committed data is never lost** across leader changes.

---

## 4. Quorum for Replicated Data (R + W > N)

Leaderless and Dynamo-style stores (Amazon Dynamo, Apache Cassandra, Riak, Voldemort) replicate each key to **N** replicas. Each operation chooses how many replicas must respond:

| Symbol | Meaning |
|---|---|
| **N** (replication factor) | Number of replicas that store each key |
| **W** | Replicas that must acknowledge a **write** before it succeeds |
| **R** | Replicas that must respond to a **read** |

### The overlap rule

```
R + W > N   =>   every read quorum intersects every write quorum
              =>   a read always contacts at least one replica holding the latest acknowledged write
```

Apache Cassandra documentation: *"It is common to pick read and write consistency levels such that the replica sets overlap, resulting in all acknowledged writes being visible to subsequent reads... For example, if RF = 3, a QUORUM request will require responses from at least 2/3 replicas. If QUORUM is used for both writes and reads, at least one of the replicas is guaranteed to participate in both the write and the read request, which in turn guarantees that the quorums will overlap and the write will be visible to the read."*

```mermaid
flowchart LR
    subgraph Replicas["N = 3 replicas"]
      A["Replica A<br/>x = 5 (new)"]
      B["Replica B<br/>x = 5 (new)"]
      C["Replica C<br/>x = 4 (stale)"]
    end
    W["Write x=5, W = 2"] --> A
    W --> B
    R["Read x, R = 2"] --> B
    R --> C
    B -. "overlap: B has the newest value" .-> R
```

With `N=3, W=2, R=2` (2 + 2 > 3) the read contacts B and C. B returns `x=5`, C returns `x=4`. The coordinator picks the **newest version** (by timestamp or version) and repairs C.

### Choosing R and W

| Configuration (N = 3) | R + W > N? | Behavior |
|---|---|---|
| **W = 2, R = 2** | Yes (4 > 3) | Balanced; strong reads; tolerates 1 node down for both reads and writes |
| **W = 3, R = 1** | Yes (4 > 3) | Fast reads, slow writes; writes fail if any replica is down |
| **W = 1, R = 3** | Yes (4 > 3) | Fast writes, slow reads; reads fail if any replica is down |
| **W = 1, R = 1** | No (2 < 3) | Fastest and most available; **eventual consistency**, stale reads possible |

Lower `W`/`R` means lower latency and higher availability but weaker consistency, and vice versa. This is the CAP/PACELC trade-off made tunable **per operation**.

---

## 5. Tunable Consistency in Cassandra

Cassandra turns `R`/`W` into named **consistency levels**, so you don't need to know the replication factor. *Write operations are always sent to all replicas, regardless of consistency level; the consistency level only controls how many responses the coordinator waits for before answering the client.*

| Level | Replicas that must respond |
|---|---|
| `ANY` | One replica, **or** the coordinator stores a hint (writes only) |
| `ONE` / `TWO` / `THREE` | 1 / 2 / 3 replicas |
| **`QUORUM`** | A majority of all replicas: `floor(RF/2) + 1` |
| `ALL` | Every replica |
| **`LOCAL_QUORUM`** | A majority in the **local datacenter** |
| `EACH_QUORUM` | A majority in **each** datacenter (writes) |
| `LOCAL_ONE` | One replica, in the local datacenter |

### Dynamo-style data placement

Keys are placed on a **consistent-hash ring** and replicated to the next RF distinct nodes clockwise:

![Cassandra token ring, replication factor 3](https://cassandra.apache.org/doc/5.0/cassandra/_images/ring.svg)

*Source: Apache Cassandra documentation, "Dynamo". Eight nodes, RF = 3: the key range (t1, t2] is stored on nodes 2, 3 and 4.*

![Cassandra virtual nodes](https://cassandra.apache.org/doc/5.0/cassandra/_images/vnodes.svg)

*Source: Apache Cassandra documentation. Virtual nodes give each physical node several tokens so load stays balanced.*

```mermaid
sequenceDiagram
    participant Cl as Client
    participant Co as Coordinator
    participant R1 as Replica 1
    participant R2 as Replica 2
    participant R3 as Replica 3 (down)
    Cl->>Co: INSERT ... (CL = QUORUM, RF = 3)
    par write goes to ALL replicas
        Co->>R1: mutation
        Co->>R2: mutation
        Co--xR3: mutation (unreachable, hint stored)
    end
    R1-->>Co: ack
    R2-->>Co: ack
    Note over Co: 2 of 3 acks = QUORUM reached
    Co->>Cl: success
```

---

## 6. Multi-Datacenter Quorums

With replicas in several datacenters, a global `QUORUM` requires cross-DC round trips (tens to hundreds of ms). Cassandra provides local variants:

**Example:** 2 datacenters, `RF = 3` in each (6 replicas in total)

| Level | Acks needed | Meaning |
|---|---|---|
| `QUORUM` | 4 of 6 | Needs replicas from both DCs; slow |
| **`LOCAL_QUORUM`** | **2 of 3 in the local DC** | Fast; reads see the latest write **from the same DC** |
| `EACH_QUORUM` | 2 in DC1 **and** 2 in DC2 | Strongest, slowest; used for writes |
| `LOCAL_ONE` | 1 in the local DC | Fast and weak |

`LOCAL_QUORUM` reads and writes are the usual production choice: low latency, and clients homed to one DC read their own writes, while replication to the other DC happens asynchronously.

---

## 7. Network Partitions and Split Brain

A **partition** splits the cluster into groups that cannot talk to each other. Without a quorum rule, both sides might elect a leader or accept writes (**split brain**) and diverge.

```mermaid
flowchart LR
    subgraph Majority["Side A: 3 nodes (has quorum)"]
      A1((N1)) --- A2((N2)) --- A3((N3))
    end
    subgraph Minority["Side B: 2 nodes (no quorum)"]
      B1((N4)) --- B2((N5))
    end
    Majority -. "network partition" .- Minority
```

| Side | Can elect a leader? | Accepts writes? |
|---|---|---|
| **A (3 of 5)** | Yes, has a majority | Yes |
| **B (2 of 5)** | No | **No**: rejects writes or serves stale reads only |

- The minority side **sacrifices availability to preserve consistency** (a "CP" choice in CAP terms).
- When the partition heals, side B catches up from the leader. No conflicting history exists, because B never committed anything.
- Even-sized cluster example: 4 nodes split 2/2, so **neither side** has the 3 needed and the whole cluster stalls. This is another reason to use odd sizes.
- Spread nodes across **failure domains** (racks, availability zones). With 3 nodes in 3 AZs, losing one AZ still leaves a quorum of 2. With 3 nodes in only 2 AZs, losing the AZ that holds 2 of them loses the quorum.

---

## 8. Sloppy Quorum, Hinted Handoff and Repair

Strict quorums can make writes fail when the designated replicas are down. Dynamo-style systems add mechanisms that favor availability and then converge later:

| Mechanism | What it does |
|---|---|
| **Sloppy quorum** | Accept the write on *other healthy nodes* when designated replicas are unreachable, counting them toward the quorum. **Weakens** the R + W > N guarantee, because the overlap may not contain the real replicas |
| **Hinted handoff** | The coordinator (or stand-in node) stores a *hint* and replays the write to the failed replica when it returns. In Cassandra, `ANY` succeeds with just a hint |
| **Read repair** | If replicas return different versions, the coordinator writes the newest back to the stale ones |
| **Anti-entropy repair** | Replicas compare **Merkle trees** (hash trees) of their data and sync mismatches in the background; guarantees eventual consistency |
| **Conflict resolution** | Cassandra uses **last-write-wins** by mutation timestamp (per column), so clock synchronization (NTP) matters. The original Dynamo used vector clocks |

---

## 9. Quorum in Real Systems

| System | Where quorum is used |
|---|---|
| **etcd, Consul** (Raft) | Leader election and log commit need a majority; usually 3 or 5 members |
| **ZooKeeper** (ZAB) | Writes commit when a majority of the ensemble acknowledges; ensembles are odd-sized |
| **Kafka (KRaft)** | Controller quorum uses Raft to store cluster metadata; partition durability uses `acks=all` with `min.insync.replicas` |
| **Apache Cassandra** | Tunable `QUORUM` / `LOCAL_QUORUM` consistency levels over RF replicas |
| **Amazon Dynamo / DynamoDB-style** | Dynamo paper introduced `N, R, W` quorums, sloppy quorums, and hinted handoff |
| **MongoDB** | Replica set elections need a majority; `w: "majority"` write concern; `readConcern: "majority"` |
| **Google Spanner / CockroachDB / TiKV** | Each data range is a Paxos or Raft group that commits on a majority of replicas |

Rule of thumb for sizing: **3 nodes** tolerate 1 failure (the common default), **5 nodes** tolerate 2 (for critical control planes), and more than 7 rarely helps because every write waits on a larger majority.

---

## 10. Limitations and Pitfalls

| Pitfall | Detail |
|---|---|
| **`R + W > N` is not full linearizability** | Sloppy quorums, concurrent writes, last-write-wins with skewed clocks, and failed writes that partially applied can still produce stale or surprising reads |
| **Compare-and-set needs more than quorum** | Cassandra provides single-partition lightweight transactions (Paxos-based) when you need conditional updates |
| **Latency follows the slowest member of the quorum** | Waiting for the 2nd of 3 replicas is limited by the 2nd-fastest node; tail latency grows with quorum size and cross-DC distance |
| **Losing the majority halts writes** | By design; plan alerts for quorum loss and a documented recovery procedure |
| **Quorum membership changes are delicate** | Adding or removing nodes (reconfiguration) must preserve overlap; use the protocol's safe membership-change procedure, one node at a time |
| **Correlated failures** | Quorum assumes independent failures; place replicas in different racks/AZs/regions |
| **Clock dependence** | Last-write-wins needs time sync; use NTP/PTP monitoring |
| **Wrong cluster size** | Even sizes waste capacity; very large sizes slow every commit |

---

## 11. Interview Q&A

**Q1. What is a quorum, and why a majority?**
The minimum set of nodes whose agreement makes an operation valid. A majority works because any two majorities share at least one node, which prevents two conflicting decisions and guarantees committed data survives leader changes.

**Q2. How many failures does a 5-node cluster tolerate?**
Quorum is 3, so it tolerates 2 failures. With 3 failures it stops making progress but never returns an incorrect result.

**Q3. Why is a 4-node cluster not better than 3?**
Quorum is 3 for both, so both tolerate exactly 1 failure. The 4-node cluster costs more and can split 2/2 with no majority.

**Q4. Explain `R + W > N`.**
If read and write quorum sizes sum to more than the replica count, the two sets must overlap, so each read touches a replica holding the latest acknowledged write.

**Q5. When would you use `W = 1, R = 1`?**
When availability and latency matter more than freshness, e.g. view counters or caches, accepting eventual consistency.

**Q6. `QUORUM` vs `LOCAL_QUORUM` in a multi-DC Cassandra cluster?**
`QUORUM` needs a majority across all DCs (cross-DC latency). `LOCAL_QUORUM` needs a majority inside the local DC, giving low latency with read-your-writes inside that DC.

**Q7. What happens to the minority side during a partition?**
It cannot elect a leader or commit writes, so it sacrifices availability to keep consistency. After healing it catches up from the majority.

**Q8. What is a sloppy quorum?**
Counting writes accepted by non-designated healthy nodes toward the quorum when the real replicas are down, trading consistency for availability, with hinted handoff later delivering the data.

---

## 12. Key Takeaways

- A **quorum** is the minimum agreement needed for a valid operation; a **majority** is `floor(N/2) + 1`.
- Any two majorities **overlap**, which prevents split brain and keeps committed data durable.
- A cluster of `N` tolerates `floor((N-1)/2)` failures, so use **odd sizes** (3, 5, 7).
- For replicated data, `R + W > N` makes read and write sets intersect, giving strong reads. Lower `R`/`W` trades consistency for latency and availability.
- Cassandra exposes this as `ONE`, `QUORUM`, `LOCAL_QUORUM`, `EACH_QUORUM`, `ALL`; writes always go to all replicas, and the level only decides how many acks to wait for.
- The minority side of a partition **stops**; that is the cost of consistency.
- Quorum alone is not full linearizability. Watch sloppy quorums, clock skew and concurrent writes.
- Spread replicas across failure domains so one failure does not remove the quorum.

---

## 13. Sources

- Apache Cassandra documentation, *Dynamo* (tunable consistency, `R + W > N`, consistency levels, token ring and vnodes images): https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html
- Raft consensus algorithm (majority availability, consensus definition): https://raft.github.io/
- Ongaro and Ousterhout, *In Search of an Understandable Consensus Algorithm (Raft paper)*: https://raft.github.io/raft.pdf
- DeCandia et al., *Dynamo: Amazon's Highly Available Key-value Store* (N, R, W quorums, sloppy quorum, hinted handoff): https://www.cs.cornell.edu/courses/cs5414/2017fa/papers/dynamo.pdf

> The majority-math tables, multi-datacenter examples, and the "real systems" table are standard distributed-systems knowledge summarized by the author; they were not copied from a single fetched page.
