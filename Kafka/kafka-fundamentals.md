# Kafka Fundamentals – Why Kafka, Architecture, Partitions, Replication, Consumer Groups and Offsets

## **Q1. So Kafka is used because when we have multiple events or messages with different speeds, with async or sync types, to be executed in a proper order?**

Yes! You are partially correct. You've understood one of the important reasons why Kafka is used in distributed systems.

However, Kafka is not primarily designed to execute synchronous and asynchronous operations in order. Its main purpose is to reliably collect, store, distribute, and process streams of events between multiple systems, even when they operate at different speeds.

Let's understand this with a real-world banking example.

### **1. The problem Kafka solves**

Imagine a banking application where a customer transfers ₹10,000.

This single action generates multiple events:

- Money deducted from Account A.
- Money credited to Account B.
- Transaction history updated.
- SMS notification generated.
- Email notification generated.
- Fraud detection system checks the transaction.
- Analytics system updates transaction statistics.

**Without Kafka**

```
Banking Application
   |
   |-- Transfer ₹10,000
   |-- Update accounts
   |-- Update history
   |-- Send SMS
   |-- Send email
   |-- Fraud detection
   |-- Analytics
```

Problem: The banking application directly coordinates multiple services. If one service is slow or unavailable, the overall request can become slow or fail.

**With Kafka**

```mermaid
flowchart LR
    A[Banking Application] -->|Publish event| K[(Apache Kafka<br/>Event storage / Message stream<br/>Event 1 · Event 2 · Event 3 · Event 4)]
    K --> S1[Account Service]
    K --> S2[History Service]
    K --> S3[SMS Service]
    K --> S4[Email Service]
    K --> S5[Fraud Service]
    K --> S6[Analytics Service]
```

Advantage: Services consume events independently, at their own speed.

### **2. How does Kafka handle different processing speeds?**

Suppose:

| Service          | Processing speed |
| ---------------- | ---------------- |
| Account Service  | 100 events/sec   |
| SMS Service      | 10 events/sec    |
| Analytics Service| 50 events/sec    |
| Fraud Service    | 20 events/sec    |

Imagine Kafka receives 100 events per second.

The SMS service cannot process all 100 immediately.

What happens?

Kafka retains the events. The SMS consumer can process them at its own speed and catch up later.

This is called **buffering** and **decoupling producers from consumers**.

### **3. Does Kafka maintain proper order?**

**Yes, with an important limitation.**

Kafka guarantees message ordering **within a partition**, not across all partitions in a topic.

For example:

**Kafka Topic: `bank-transactions`**

| Partition 0 — Account A       | Partition 1 — Account B       |
| ----------------------------- | ----------------------------- |
| 1. Event 1: Money deducted    | 1. Event 1: Money credited    |
| 2. Event 2: Transaction recorded | 2. Event 2: Transaction recorded |
| 3. Event 3: Balance updated   | 3. Event 3: Balance updated   |
| **Ordered**                   | **Ordered**                   |

Different partitions can be processed concurrently. There is no guaranteed global ordering between them.

To maintain ordering for a particular customer or account, we generally use its ID as the Kafka message key.

For example:

```
key = account_id
```

All events for the same account go to the same partition.

### **4. Synchronous vs Asynchronous processing**

This is another important concept.

| Synchronous                         | Asynchronous                                   |
| ----------------------------------- | ---------------------------------------------- |
| Caller waits for response           | Caller doesn't need to wait for downstream processing |
| Direct request-response             | Event/message-based communication              |
| Tightly coupled                     | Loosely coupled                                |
| Example: Fetch account balance      | Example: Send transaction notification         |

Kafka is commonly used for asynchronous event processing.

However, Kafka producers can also wait synchronously for broker acknowledgements when publishing messages. So synchronous and asynchronous are not simply properties of Kafka itself.

### **5. Remember these four important Kafka concepts**

| Concept   | Responsibility                  |
| --------- | ------------------------------- |
| Producer  | Publishes events                |
| Topic     | Categorizes events              |
| Partition | Stores ordered event sequences  |
| Consumer  | Reads and processes events      |

*Source: All things Kafka - DEV Community*

### **6. Connect this to your Enterprise AI Data Assistant**

Suppose your Text-to-SQL application receives 500 user queries simultaneously.

You could introduce Kafka for background tasks:

- Query audit event.
- AI execution metrics.
- Application monitoring.
- Usage analytics.
- Security alert generation.

Your architecture could look like:

```
Angular
   |
   v
NGINX
   |
   v
Node.js API
   |
   +----> PostgreSQL
   |       Execute SQL
   |
   +----> Kafka
             |
             +--> Audit Consumer
             |
             +--> Analytics Consumer
             |
             +--> Monitoring Consumer
```

**My recommendation:** Don't add Kafka to your initial 16 GB RAM Text-to-SQL implementation. Start with Node.js + PostgreSQL. Add Kafka later when you want to demonstrate event-driven architecture.

The most important concept to remember:

**Kafka helps when multiple independent systems need to exchange events reliably, process them at different speeds, scale independently, and preserve ordering where required.**

Think of Kafka as a central event highway with temporary storage, allowing different services to receive and process messages without directly depending on one another.

---

## **Q2. My understanding of Kafka architecture (11 points)**

1. Kafka is combined of one or more multiple clusters.
2. A cluster is combined of a group of brokers. A cluster can have just one broker. A broker is a server (or a server process running on a machine) that acts as an intermediary.
3. Producer is going to create events like order placed, sent mails, transaction completed etc.
4. Consumer is going to consume those events.
5. Kafka has topics which categorize the events. Publisher can have multiple events. We need to categorize the events.
6. There can be multiple orders. All orders should not be taken care of by one server or broker, because different orders can be processed in parallel. And they can be picked up by consumers at their different rate, but also they can be processed in parallel. So within a topic itself — suppose within order, within uploading a video, within downloading a video, within any topic — we want parallelism. Now for parallelism comes the concept of partition.
7. Suppose for example we are talking about placing an order, and there are, let's say, 10,000 orders. Right now we want parallelism; that is why we have divided that okay, 5,000 orders will be processed by one and 5,000 will be processed by another. Now do you think we should put these two partitions on one server? No. If we are providing partitions they should not be on one server because we want to process them in parallel. So it is better that they both use different resources. Definitely.
8. So within a topic, if we have partitions — suppose T1, P1 is kept on Broker 1 and T1, P2 is kept on Broker 2. Here T1 (topic) is orders. Suppose T2 (topic) is uploading a video. There can be one partition over here. Maybe T2 P2 can be over here and T2 P3 can be over here.
9. Servers are called brokers. A group of brokers is called a cluster.
10. Now a topic can be, suppose, uploading a video or an order being placed, whatever. Right now, for an order being placed we want parallelism. So for that we have partitions for parallelism. Now, a replica will be of every partition. So we have replicas of partitions. Even if things go down we take care of the contingencies — very good availability and reliability.
11. Who is consuming the 1st event? There is offset tracking by consumer groups.

---

## **Q3. Corrected understanding of the 11 points**

Your understanding is developing in the right direction! You've covered almost all the fundamental Kafka architecture concepts.

I'll refine your 11 points, correct a few misunderstandings, and connect them into one mental model.

### **1. Kafka architecture — corrected understanding**

**Your understanding is mostly correct**

| #  | Your understanding                              | Correction / clarification                                                       |
| -- | ----------------------------------------------- | -------------------------------------------------------------------------------- |
| 1  | Kafka consists of one or more clusters.         | A Kafka deployment can contain one or more clusters.                             |
| 2  | A cluster consists of brokers.                  | Correct. A cluster can have one or multiple brokers.                             |
| 3  | Producer creates events.                        | Correct. Producers publish events to Kafka topics.                               |
| 4  | Consumer consumes events.                       | Correct. Consumers read and process events.                                      |
| 5  | Topics categorize events.                       | Correct. A topic is a logical category or stream of events.                      |
| 6  | Multiple orders can be processed in parallel.   | Correct. Partitions enable parallel consumption.                                 |
| 7  | Partitions should be on different servers.      | Often beneficial, but not mandatory. Multiple partitions can exist on one broker.|
| 8  | Topic partitions can be distributed across brokers. | Correct. This allows workload distribution and scalability.                  |
| 9  | Servers are called brokers.                     | Correct. A broker is a Kafka server process.                                     |
| 10 | Replicas provide availability and reliability.  | Correct. Replication protects against broker failures.                           |
| 11 | Consumer groups track offsets.                  | Almost correct. Each consumer group tracks its own committed offsets for each partition. |

Let's understand the important concepts in detail.

### **2. Cluster → Broker → Topic → Partition**

Imagine an e-commerce application.

A customer places an order, uploads a video, or requests a download.

<img src="./img/How Apache Kafka Works in E-Commerce.png" />

*Source: dev.to*

Think of it this way:

**Kafka Cluster** – a group of Kafka brokers

| Broker 1 (Kafka server) | Broker 2 (Kafka server) | Broker 3 (Kafka server) |
| ----------------------- | ----------------------- | ----------------------- |
| Orders P0               | Orders P1               | Orders P2               |
| Video P0                | Video P1                | Video P2                |

Illustrative distribution of topic partitions across three brokers. These are not necessarily replicas.

**Important distinction:**

- **Cluster** = collection of brokers.
- **Broker** = Kafka server.
- **Topic** = logical event category.
- **Partition** = an independently ordered sequence of events within a topic.

### **3. Why do we need partitions?**

This is probably the most important concept you are learning.

Suppose an e-commerce application receives 10,000 orders.

If a topic has only one partition, one consumer in a consumer group can process that partition at a time.

We want parallel processing.

Therefore, we divide the topic into partitions.

**Topic: `orders`**

10,000 order events distributed across three partitions (illustrative).

| Partition   | Order events | Consumer   |
| ----------- | ------------ | ---------- |
| Partition 0 | 3,334        | Consumer 1 |
| Partition 1 | 3,333        | Consumer 2 |
| Partition 2 | 3,333        | Consumer 3 |

Three consumers can process three partitions concurrently.

One important correction to your understanding:

**Partitions do not have to be on different brokers to achieve parallelism.**

For example:

- Broker 1 can contain Partition 0 and Partition 1.
- Broker 2 can contain Partition 2.

Parallelism comes from independent partitions and consumers. Distributing partitions across brokers also helps distribute storage, network and CPU workloads.

### **4. Why do we need replicas?**

Now imagine Broker 1 crashes.

What happens to Partition 0?

Without replication, the data on that partition might become unavailable.

Kafka solves this using **replication**.

For example:

**Topic: `orders` (Replication factor = 2)**

| Broker 1                       | Broker 2                        |
| ------------------------------ | ------------------------------- |
| Leader – Partition 0 (primary copy) | Follower – Partition 0 (replica copy) |
| Leader – Partition 1 (primary copy) | Follower – Partition 1 (replica copy) |

**Broker 1 crashes** → Kafka can elect an eligible in-sync replica on Broker 2 as the new leader → **Availability maintained**.

Remember:

- **Leader replica:** handles reads and writes for that partition.
- **Follower replica:** replicates data from the leader.
- **Replication factor 2:** two copies of each partition.
- **Replication factor 3:** three copies of each partition.

Replicas of the same partition are normally placed on different brokers for fault tolerance.

Replication does not automatically guarantee zero data loss in every failure scenario. This also depends on producer acknowledgements, in-sync replicas and broker configuration.

### **5. What exactly is a Consumer Group?**

Now let's understand your 11th point.

Suppose we have:

- Topic: `orders`
- Partitions: 3
- Consumer Group: `order-service`
- Consumers: 3

**Topic: `orders`**

| Partition | Consumer |
| --------- | -------- |
| P0        | C1       |
| P1        | C2       |
| P2        | C3       |

**Consumer Group: `order-service`** – three consumers working in parallel.

Here is the important rule:

**Within one consumer group, a partition is assigned to only one consumer at a time.**

So:

| Consumers | Partitions | Result                              |
| --------- | ---------- | ----------------------------------- |
| 1         | 3          | One consumer handles all 3          |
| 2         | 3          | One handles 2, another handles 1    |
| 3         | 3          | Each handles 1                      |
| 5         | 3          | Two consumers remain idle           |

This is why the number of partitions influences the maximum parallelism of a consumer group.

### **6. What is an Offset? Who consumes the first event?**

This is exactly where your last point comes in.

Suppose Partition 0 contains:

**Partition 0 — Orders**

| Offset | Event   |
| ------ | ------- |
| 0      | Order A |
| 1      | Order B |
| 2      | Order C |
| 3      | Order D |
| 4      | Order E |

**Offset is the position of an event within a partition.**

Suppose Consumer 1 reads:

- Offset 0 → Order A
- Offset 1 → Order B
- Offset 2 → Order C

After processing, it commits offset 3.

That means the next record to read is at offset 3.

**Important:** Kafka tracks committed offsets separately for each consumer group and partition.

For example:

| Consumer Group    | Partition | Committed offset |
| ----------------- | --------- | ---------------- |
| order-service     | P0        | 3                |
| order-service     | P1        | 5                |
| analytics-service | P0        | 1                |

Notice something interesting:

Both `order-service` and `analytics-service` can consume the same events independently!

They maintain their own progress.

Also, committing an offset does not delete the event from Kafka. Kafka retains events according to its retention policy.

### **7. Complete Kafka mental model**

Remember this sequence:

1. **Producer** – Creates and publishes events.
2. **Topic** – Categorizes events.
3. **Partitions** – Divide a topic into independently ordered sequences for parallelism.
4. **Brokers** – Store and serve partitions.
5. **Replication** – Provides fault tolerance and availability.
6. **Consumer Groups** – Distribute partition consumption among consumers.
7. **Offsets** – Track each consumer group's progress through each partition.

### **8. Check your understanding**

Let's test whether the concepts are clear.

**Kafka knowledge check**

4/4 answered

**1. If a topic has 4 partitions and a consumer group has 2 consumers, what is possible?**

- Both consumers process all 4 partitions independently
- Each consumer gets 2 partitions ✅
- Only one consumer can work

**Correct!** The four partitions can be distributed between two consumers, typically two each.

**2. If Broker 1 goes down, what helps Kafka continue serving its partitions?**

- Consumer offsets
- Replica on another broker ✅
- Producer

**Correct!** An eligible in-sync follower replica can become the new leader.

**3. Can two different consumer groups read the same topic?**

- Yes ✅
- No

**Correct!** Yes. Each group maintains its own committed offsets.

**4. Does offset 5 mean that the event is deleted?**

- Yes
- No ✅

**Correct!** No. Offset identifies a record's position. Kafka retention controls deletion.

**Check answers: 4 / 4 correct**

Try again

**My suggestion for your next learning step:** understand Kafka Consumer Groups, Rebalancing, and how Kafka decides which consumer receives which partition. This will connect partitions, parallel processing and offsets into one complete picture.

---

## **Q4. Create an image of how Kafka works with an e-commerce application (a customer places an order, uploads a video, or requests a download) using the info below**

1. **Producer** – Creates and publishes events.
2. **Topic** – Categorizes events.
3. **Partitions** – Divide a topic into independently ordered sequences for parallelism.
4. **Brokers** – Store and serve partitions.
5. **Replication** – Provides fault tolerance and availability.
6. **Consumer Groups** – Distribute partition consumption among consumers.
7. **Offsets** – Track each consumer group's progress through each partition.

A text-based diagram of the same flow (an image file was not generated; add one under `Kafka/imgs/` if you create it):

```mermaid
flowchart LR
    subgraph Producers
        P1[Customer places order]
        P2[Customer uploads video]
        P3[Customer requests download]
    end

    subgraph Cluster[Kafka Cluster]
        subgraph B1[Broker 1]
            O0[orders P0 - Leader]
            V0[video-upload P0 - Leader]
        end
        subgraph B2[Broker 2]
            O1[orders P1 - Leader]
            O0F[orders P0 - Follower]
        end
        subgraph B3[Broker 3]
            O2[orders P2 - Leader]
            O1F[orders P1 - Follower]
        end
    end

    subgraph CG[Consumer Group: order-service]
        C1[Consumer 1 - offset tracked]
        C2[Consumer 2 - offset tracked]
        C3[Consumer 3 - offset tracked]
    end

    P1 -->|topic: orders| O0
    P1 --> O1
    P1 --> O2
    P2 -->|topic: video-upload| V0
    P3 -->|topic: downloads| B3
    O0 --> C1
    O1 --> C2
    O2 --> C3
```

---

## **Q5. What is Leader vs Followers? In a single topic, Broker 1 has the leader, Broker 2 has the follower, Broker 3 has the leader?**

Yes! Your understanding is correct, but there is one very important distinction:

**Leader and Follower are assigned to individual partitions, NOT to the entire topic.**

A single topic can have multiple partitions, and each partition has its own leader and follower replicas.

<img src="./img/Kafka Leaders and Followers Explained.png" />

### **1. Example: One topic distributed across three brokers**

Suppose we have:

- Topic: `orders`
- Number of partitions: 3
- Replication factor: 2
- Brokers: 3

The distribution could look like this:

| Partition | Broker 1 | Broker 2 | Broker 3 |
| --------- | -------- | -------- | -------- |
| P0        | Leader   | Follower | —        |
| P1        | Follower | Leader   | —        |
| P2        | —        | Follower | Leader   |

Notice:

- Broker 1 is leader for P0.
- Broker 2 is leader for P1.
- Broker 3 is leader for P2.

So, yes, Broker 1, Broker 2 and Broker 3 can all be leaders, but for different partitions of the same topic.

### **2. What does Leader vs Follower actually mean?**

**Leader**

- Handles writes for its partition.
- Serves reads by default.
- Coordinates replication.

**Follower**

- Maintains a copy of the leader's partition data.
- Continuously fetches new records from the leader.
- Can become leader if the current leader fails, provided it is eligible for election.

### **3. What happens if Broker 1 crashes?**

Suppose Broker 1 is the leader of Partition 0.

**Scenario: Broker 1 crashes**

Before failure:

- Broker 1 → P0 Leader
- Broker 2 → P0 Follower

After failure:

- Broker 1 → Down
- Broker 2 → New Leader

Kafka can elect Broker 2's eligible follower replica as the new leader for P0.

This is how Kafka provides fault tolerance and high availability.

### **4. Remember this important rule**

**A single topic can have multiple leaders because each partition has its own leader.**

For example:

- Topic `orders` → 3 partitions.
- P0 → Leader on Broker 1.
- P1 → Leader on Broker 2.
- P2 → Leader on Broker 3.

**One partition = One leader at a time.**

And one broker can simultaneously be:

- Leader for one partition.
- Follower for another partition.
- Leader or follower for many other partitions.

That's the key concept!

---

## **Q6. In P0, Broker 1 is leader, that's why Broker 2 is follower, right? Then why is Broker 2 "none"?**

Exactly! You are correct. 😊

For Partition P0:

- Broker 1 = Leader
- Broker 2 = Follower
- Broker 3 = No replica for P0 (in this example)

Broker 2 is not none. It is the follower.

The reason Broker 3 has no P0 partition is that we assumed a replication factor of 2.

Replication factor 2 means Kafka maintains exactly two copies of P0:

1. One Leader copy.
2. One Follower copy.

It does not mean every broker must store every partition.
