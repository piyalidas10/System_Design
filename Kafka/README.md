# Kafka
Apache Kafka was originally developed at LinkedIn around 2010 to handle high-volume data ingestion, activity tracking, and system monitoring.
Apache Kafka is not just a message broker. It was initially designed and implemented by LinkedIn in order to serve as a message queue. Since 2011, Kafka has been open sourced and quickly evolved into a distributed streaming platform, which is used for the implementation of real-time data pipelines and streaming applications.

Apache Kafka is an open-source software platform written in Scala and Java, mainly used for stream processing.

> Queue : 1 Producer 1 Consumer (First in first out)

> PubSub : 1 Producer Multiple Consumers

> Kafka With ZooKeeper

## Tutorials
1. What is Kafka? Kafka Explained : https://www.youtube.com/watch?v=PoWXevbw-Uk&t=10s
2. Apache Kafka : https://kafka.apache.org/23/getting-started/introduction/
3. Apache Kafka Crash Course | What is Kafka? : https://www.youtube.com/watch?v=ZJJHm_bd9Zo
4. Kafka geeksforgeeks : https://www.geeksforgeeks.org/apache-kafka/apache-kafka/
5. Using Kafka With ZooKeeper : https://www.openlogic.com/blog/using-kafka-zookeeper

## What Is Apache Kafka?
Apache Kafka is a distributed event streaming platform that moves data from producers to consumers in real time. Producers write data to Kafka topics, and consumers read from those topics. Topics are divided into partitions, allowing messages to be distributed across multiple brokers for scalability and fault tolerance. Kafka’s append-only log and replication model enable it to achieve extremely high throughput — ranging from thousands to millions of messages per second.

<img src="img/Kafka_Diagram.jpg" width="100%" />

## Kafka Mental Model – 7 Key Building Blocks
1. **Producer** – Creates and publishes events.
2. **Topic** – Categorizes events.
3. **Partitions** – Divide a topic into independently ordered sequences for parallelism.
4. **Brokers** – Store and serve partitions.
5. **Replication** – Provides fault tolerance and availability.
6. **Consumer Groups** – Distribute partition consumption among consumers.
7. **Offsets** – Track each consumer group's progress through each partition.

Example – e-commerce application (a customer places an order, uploads a video, or requests a download):

<img src="img/How Apache Kafka Works in E-Commerce.png" width="100%" />


## Core Components of Apache Kafka
- ✅ Inside Kafka topic can have multiple partitions
- ✅ Consumer will be placed inside a group only. One group can have multiple consumers. So, there can have multiple groups with multiple consumers.
- ✅ **1 Partition = 1 Active Consumer (per group)** : Within a single Kafka consumer group, a partition can only be consumed by one consumer at a time.
- ✅ **Idle Consumers**: If consumers > partitions, those extra consumers sit idle. If you have more consumers in a group than partitions (e.g., 2 consumers for 1 partition), the extra consumers will remain idle.
  - ✅ Within a consumer group, at any time a partition can only be consumed by a single consumer. No you can't have 2 consumers within the same group consuming from the same partition at the same time.
  - ✅ if we have a Kafka topic with 4 partitions & one group with one consumer, then 4 partitions will be assigned to that one consumer only of that group
  - ✅ if we have a Kafka topic with 4 partitions & one group with four consumer, then each partition will be assigned to each one consumer only of that group
  - ✅ if we have a Kafka topic with 4 partitions & one group with five consumer, then 4 partitions will be assigned to four consumers of that group and one consumer will be seated ideal.
  - ✅ if we have a Kafka topic with 4 partitions and two groups (1st group with 4 consumers, 2nd group with 1 consumer), then then 4 partitions will be assigned to four consumers of 1st group and also 4 partitions will be assigned to 1 consumer of 2nd group)
- ✅ How to Parallelize: To increase parallelism, you must increase the partition count of the topic, allowing more consumers in the group to receive assignments.
- ✅ **Alternative for Multiple Processing**: If you need multiple applications to read the same partition simultaneously, use different consumer group IDs for each application.
  - ✅ Kafka Consumer groups allow to have multiple consumer "sort of" behave like a single entity. The group as a whole should only consume messages once. If multiple consumer in a group were to consume the same partitions, these records would be processed multiple times. **If you need to consume a partition multiple times, be sure these consumers are in different groups.**

## Core Concepts of Kafka
To understand Kafka, it’s essential to grasp its core concepts:

**1. Topics** : A topic is a category or stream of records to which producers send data. Topics are partitioned and distributed across Kafka brokers, ensuring scalability and fault tolerance.

- Topics are immutable: Once written, data cannot be changed.
- Each topic can have multiple partitions, enabling parallel processing.

**2. Producers** : Producers are entities (applications or services) that publish messages (data) to Kafka topics. They have control over which topic and partition the data goes to.

**3. Consumers** : Consumers subscribe to Kafka topics and process the messages. Kafka uses Consumer Groups, enabling multiple consumers to read from the same topic while balancing the load across the group.

**4. Brokers** : Kafka brokers are servers that store data and serve client requests. A Kafka cluster can consist of one or more brokers, which work together to ensure fault tolerance.

**5. Partitions** : Each Kafka topic is divided into partitions, and data within a partition is ordered and immutable. This allows Kafka to scale horizontally and distribute data efficiently.

**6. Offset** : Messages in Kafka topics are assigned a unique offset, which is an incremental ID that consumers use to track their read progress.

**7. ZooKeeper** : Historically, ZooKeeper was used to coordinate Kafka brokers and maintain metadata. However, Kafka has been moving toward replacing ZooKeeper with **Kafka Raft (KRaft)** for simplicity and better integration.

## Create Queue model using Kafka
**👉 Queue : 1 Producer 1 Consumer (First in first out)**

We have a Kafka topic with 4 partitions. If in my application, i need Queue model. Then i will create 1 group with 4 consumers. Then each consumer will consume one partition i.e One-To-One mapping means Queue.

✅ No of Cosumers = No. of Partitions

## Create PubSub model using Kafka
> PubSub : 1 Producer Multiple Consumers

We have a Kafka topic with 4 partitions. If in my application, i need PubSub model. Then i will create multiple groups with 4 or less than 4 consumers. Suppose we have 2 groups (1st group with 4 consumers, 2nd group with 1 consumer), then then 4 partitions will be assigned to four consumers of 1st group and also 4 partitions will be assigned to 1 consumer of 2nd group).

## Kafka includes five core APIs
1. The Producer API allows applications to send streams of data to topics in the Kafka cluster.
2. The Consumer API allows applications to read streams of data from topics in the Kafka cluster.
3. The Streams API allows transforming streams of data from input topics to output topics.
4. The Connect API allows implementing connectors that continually pull from some source system or application into Kafka or push from Kafka into some sink system or application.
5. The AdminClient API allows managing and inspecting topics, brokers, and other Kafka objects. Kafka exposes all its functionality over a language independent protocol which has clients available in many programming languages.

## Advantages of Kafka
- High Performance: Kafka can handle gigabytes of data per second.
- Scalability: Easily scales horizontally to meet growing data demands.
- Durability: Data replication ensures no loss of information.
- Flexibility: Supports integration with multiple languages (Java, Python, Go, etc.) and frameworks.
- Open Source: Kafka is free to use and backed by a strong community.

## The use cases of Apache Kafka are
- Messaging
- Website Activity Tracking
- Metrics
- Log Aggregation
- Stream Processing
- Event Sourcing
- Commit Log

1. Real-Time Data Pipelines : Kafka connects multiple data sources and systems in real time, ensuring smooth data flow and processing.
2. Log Aggregation : Organizations use Kafka to centralize logs from multiple systems for monitoring and analysis.
3. Event Streaming : Kafka enables event-driven architectures by streaming events like user activities or system logs.
4. Stream Processing : With tools like Kafka Streams or Apache Flink, businesses can process data streams in real time for analytics and decision-making.
5. Data Integration : Kafka acts as a data bus for integrating multiple systems like databases, microservices, and big data platforms.
6. IoT Applications : Kafka supports real-time processing of IoT sensor data, making it ideal for use cases like smart cities or industrial automation.

**Key Reasons for Using Kafka:**
- Real-time Data Processing: Kafka allows systems to publish, subscribe, and process data streams instantly, crucial for analytics, monitoring, and fraud detection.
- High Throughput & Scalability: Designed to handle trillions of events daily, it scales out by adding more machines to process massive data streams in parallel.
- Reliability & Fault Tolerance: Kafka replicates data across multiple servers, ensuring data safety and system availability even if nodes fail.
- Decoupling Systems (Integration): It serves as a central broker, allowing disparate producers (data creators) and consumers (data users) to interact independently, simplifying complex architectures.
- Data Replayability: Because Kafka stores data in a distributed log, it allows multiple, independent applications to read the same data at their own pace or replay past data.

**Key Concepts and Capabilities:**
- Publish & Subscribe: Acts as a messaging system, allowing applications to send and receive streams of records.
- Storage: Persists data in a distributed, durable, and fault-tolerant manner.
- Stream Processing: Enables real-time processing of data streams via the Kafka Streams API.
- Connectors: Connects to external systems (e.g., databases, search indexes) using pre-built connectors.
- Architecture: Organizes data into topics, which are partitioned across multiple nodes (brokers) to provide scalability and high performance. 

**Common Use Cases:**
- Real-time Data Pipelines: Moving data between systems reliably.
- Event-Driven Applications: Triggering actions based on events.
- Log Aggregation: Collecting and processing log files from multiple servers.
- Real-time Analytics: Analyzing data as it is generated. 

Kafka was originally developed at LinkedIn to handle high-volume data feeds and has become a standard tool in manufacturing, banking, and telecommunications for handling real-time data streaming.

## Kafka With ZooKeeper
Apache ZooKeeper is a centralized service that provides coordination, configuration management, and synchronization for Apache Kafka clusters. It acts as the "executive" or "brain," tracking broker health, managing topic metadata, and handling leader elections.

ZooKeeper provides a highly reliable control plane for distributed coordination of clustered applications through a hierarchical key-value store. The suite of services provided by ZooKeeper include distributed configuration services, synchronization services, leadership election services, and a naming registry. 

> In short, ZooKeeper handles autoscalling.

## Is ZooKeeper Still Useful?
For Kafka — no. Kafka’s ZooKeeper dependency is fully deprecated. ZooKeeper is gone. Kafka 4.0, released March 2025, removed it entirely. KRaft is now the only way to run Kafka.



## Why Kafka? (Different Speeds, Decoupling, Ordering)
Kafka is **not** primarily designed to execute synchronous and asynchronous operations in order. Its main purpose is to **reliably collect, store, distribute and process streams of events between multiple systems, even when they operate at different speeds.**

Example – a bank transfer of ₹10,000 generates many events: debit Account A, credit Account B, update history, SMS, email, fraud check, analytics.

- **Without Kafka:** the banking application directly coordinates every service. If one is slow or down, the whole request becomes slow or fails.
- **With Kafka:** the application publishes an event once; Account, History, SMS, Email, Fraud and Analytics services consume it **independently, at their own speed**.

### Different processing speeds → buffering
| Service           | Processing speed |
| ----------------- | ---------------- |
| Account Service   | 100 events/sec   |
| SMS Service       | 10 events/sec    |
| Analytics Service | 50 events/sec    |
| Fraud Service     | 20 events/sec    |

If Kafka receives 100 events/sec, the slow SMS consumer cannot keep up immediately. Kafka **retains the events** and the consumer catches up later. This is **buffering** and **decoupling producers from consumers**.

### Ordering
- Kafka guarantees ordering **within a partition**, not across all partitions of a topic.
- Different partitions can be processed concurrently; there is no global ordering between them.
- To keep all events of one customer/account in order, use its ID as the **message key** (`key = account_id`) so they all land in the same partition.

### Synchronous vs Asynchronous
| Synchronous                    | Asynchronous                                          |
| ------------------------------ | ----------------------------------------------------- |
| Caller waits for response      | Caller doesn't wait for downstream processing         |
| Direct request-response        | Event/message-based communication                     |
| Tightly coupled                | Loosely coupled                                       |
| Example: fetch account balance | Example: send transaction notification                |

Kafka is commonly used for asynchronous event processing, but producers can also wait synchronously for broker acknowledgements when publishing. Sync/async are not simply properties of Kafka itself.

> Think of Kafka as a **central event highway with temporary storage**, allowing services to exchange messages without depending directly on one another.

## Cluster → Broker → Topic → Partition
- **Cluster** = a group of brokers (a cluster can have just one broker). A Kafka deployment can contain one or more clusters.
- **Broker** = a Kafka server (process) that stores partitions and serves client requests.
- **Topic** = logical category/stream of events (e.g. `orders`, `video-upload`).
- **Partition** = an independently ordered sequence of events within a topic.

Illustrative distribution of partitions across three brokers (not necessarily replicas):

| Broker 1  | Broker 2  | Broker 3  |
| --------- | --------- | --------- |
| Orders P0 | Orders P1 | Orders P2 |
| Video P0  | Video P1  | Video P2  |

### Why partitions?
- With 10,000 orders and a single partition, only one consumer in a group can process it at a time.
- Splitting `orders` into 3 partitions lets 3 consumers process in parallel (e.g. 3,334 / 3,333 / 3,333 events).
- ⚠️ Correction: partitions **do not have to** be on different brokers to achieve parallelism. Parallelism comes from independent partitions + consumers. Spreading partitions across brokers additionally distributes storage, network and CPU load.

## Replication, Leader and Followers
Without replication, a broker crash can make its partitions unavailable. Kafka solves this with **replication**.

- **Replication factor 2** = two copies of each partition; **3** = three copies.
- **Leader replica:** handles writes (and reads by default) for its partition and coordinates replication.
- **Follower replica:** continuously fetches records from the leader; can be elected leader if the leader fails (if eligible / in-sync).
- Replicas of the same partition are normally placed on different brokers.
- ⚠️ Replication does not automatically guarantee zero data loss; it also depends on producer acknowledgements, in-sync replicas and broker configuration.

**Leader/Follower is per partition, NOT per topic.** One partition = one leader at a time. One broker can be leader for some partitions and follower for others.

<img src="img/Kafka Leaders and Followers Explained.png" width="100%" />


Example – topic `orders`, 3 partitions, replication factor 2, 3 brokers:

| Partition | Broker 1 | Broker 2 | Broker 3 |
| --------- | -------- | -------- | -------- |
| P0        | Leader   | Follower | —        |
| P1        | Follower | Leader   | —        |
| P2        | —        | Follower | Leader   |

- Broker 3 has no copy of P0 only because the replication factor is 2 (one leader + one follower). It does not mean every broker stores every partition.
- If Broker 1 crashes, Broker 2's eligible follower of P0 can be elected the new leader → availability is maintained.

## Consumer Groups and Offsets
**Rule:** within one consumer group, a partition is assigned to only **one** consumer at a time.

| Consumers in group | Partitions | Result                           |
| ------------------ | ---------- | -------------------------------- |
| 1                  | 3          | One consumer handles all 3       |
| 2                  | 3          | One handles 2, another handles 1 |
| 3                  | 3          | Each handles 1                   |
| 5                  | 3          | Two consumers remain idle        |

The number of partitions therefore limits the maximum parallelism of a consumer group.

**Offset** = the position of an event within a partition (0, 1, 2, …).
- If a consumer reads offsets 0, 1, 2 and commits offset 3, the next record to read is offset 3.
- Kafka tracks **committed offsets separately per consumer group and per partition**:

| Consumer Group    | Partition | Committed offset |
| ----------------- | --------- | ---------------- |
| order-service     | P0        | 3                |
| order-service     | P1        | 5                |
| analytics-service | P0        | 1                |

- `order-service` and `analytics-service` can consume the same events independently, each with its own progress.
- Committing an offset does **not** delete the event. Deletion is controlled by the retention policy.

## Kafka Knowledge Check
1. **4 partitions, consumer group with 2 consumers – what is possible?** Each consumer gets 2 partitions.
2. **Broker 1 goes down – what keeps partitions served?** A replica (in-sync follower) on another broker becomes leader.
3. **Can two consumer groups read the same topic?** Yes – each group keeps its own committed offsets.
4. **Does offset 5 mean the event is deleted?** No – an offset is a position; retention controls deletion.

**Next learning step:** Consumer Groups, Rebalancing, and how Kafka decides which consumer receives which partition.

## Kafka in the Enterprise AI Data Assistant (Text-to-SQL)
If the application receives e.g. 500 simultaneous user queries, Kafka could handle background work: query audit events, AI execution metrics, application monitoring, usage analytics and security alerts.

```
Angular → NGINX → Node.js API
                    |
                    +--> PostgreSQL (execute SQL)
                    |
                    +--> Kafka
                           +--> Audit Consumer
                           +--> Analytics Consumer
                           +--> Monitoring Consumer
```

**Recommendation:** don't add Kafka to the initial 16 GB RAM implementation. Start with Node.js + PostgreSQL and add Kafka later to demonstrate event-driven architecture.

## Real-World Example: Zomato (Kafka + Database)
Full details: [Zomato_Kafka_Integration.md](Zomato_Kafka_Integration.md)

- Kafka is the **central event backbone** connecting microservices in real time; services publish/consume events instead of calling each other directly.
- **Kafka is NOT your database** – it is an event log (stream). Consumers decide **when, what and where** to save. Kafka does not write to the DB automatically.
- `Kafka = WhatsApp messages (events)`, `DB = final record (official history)`.

Order lifecycle (topics → DB writes):
1. **Order created** → Order Service saves to DB (`status = CREATED`) and publishes to `order-created` (never lose orders).
2. **Restaurant accepts** → consumes `order-created`, updates DB (`CONFIRMED`), publishes `order-confirmed` / `order-rejected`.
3. **Delivery assigned** → consumes `order-confirmed`, finds nearest partner, DB (`ASSIGNED`), publishes `delivery-assigned`.
4. **Driver location** (GPS every 2–5 s, topic `driver-location`) → **not** saved to the main DB; kept in Kafka (stream) and Redis (latest state), sometimes batched to DB later.
5. **ETA & tracking** → consumes `driver-location` + `order-status`, produces `eta-updated`, stores latest state in Redis.
6. **Picked / Delivered** → DB writes #4 and #5; **Payment** → DB write #6 (`SUCCESS`/`FAILED`).

| Use Case          | Storage      |
| ----------------- | ------------ |
| Live location     | ❌ No DB      |
| ETA updates       | ❌ No DB      |
| Current state     | ✅ Redis      |
| Final order state | ✅ DB         |
| Analytics/history | ✅ DB (batch) |

**Two real patterns:**
- Pattern 1 – *Write DB first, then Kafka* (most common): `User → Service → DB → Kafka → Other Services` (strong consistency, no data loss).
- Pattern 2 – *Event Sourcing* (advanced): `User → Kafka → Consumers → DB` (DB can be rebuilt from events).

**Golden rule:** high-frequency data is never written directly to the DB. Kafka → stream, Redis → latest state, DB → final/aggregated data. Writing `driver-location` to the DB every 2 s would fail at scale (millions of writes/sec, DB locks, high latency).

## Diagrams
![Kafka and Database system design](img/Kafka%20%2B%20Database%20system%20design.jpg)

![Message queue](img/message_queue.jpg)

## Related Files in This Folder
- [kafka-fundamentals.md](kafka-fundamentals.md) – detailed Q&A: why Kafka, architecture, partitions, replication, leader/follower, consumer groups, offsets, quiz.
- [Zomato_Kafka_Integration.md](Zomato_Kafka_Integration.md) – Kafka + DB + Redis flow in a food-delivery system.
- PDFs: `Introduction to Kafka.pdf`, `Why do we need Kafka.pdf`, `Kafka Partitions and Consumer Groups in 6 mins.pdf`, `Understanding Kafka Partitioning Strategy.pdf`, `Using Kafka With ZooKeeper.pdf`, `Uber Ride Tracking System.pdf`, `🚀 Big Tech Companies Using Kafka.pdf`.
