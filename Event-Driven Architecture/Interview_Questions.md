# **1. After executing all events, will the Event Bus become empty?**

**Not necessarily. It depends on the Event Bus technology.**

Let's compare two popular technologies.

### **A. RabbitMQ — Message queue behaviour**

Imagine the Banking Application publishes three messages:

- MoneyTransferred
- AccountCreated
- PaymentCompleted

**RabbitMQ Queue**

**Event 1**

**Event 2**

**Event 3**

Consumer processes messages

**Successfully acknowledged**

Messages are removed from the queue.

Queue becomes empty

In RabbitMQ, when a consumer successfully processes and acknowledges a message, it is normally removed from the queue.

New messages can arrive at any time.

### **B. Apache Kafka — Event log behaviour**

Kafka works differently.

It stores events in a topic for a configured retention period.

**Kafka Topic: banking-transactions**

**E1**

Offset 0

**E2**

Offset 1

**E3**

Offset 2

**E4**

Offset 3

**E5**

Offset 4

Consumer has processed E1–E3

Next offset: 3

E1–E3 are still stored. Processing doesn't automatically delete them.

Even after a consumer processes all five events, Kafka can retain them.

Why?

Because another consumer may want to read the same historical events.

For example:

- Notification Service reads the events.
- Analytics Service reads the same events.
- Audit Service reads the same events.

**Remember: RabbitMQ is commonly used as a message queue; Kafka is commonly used as a distributed event log.**

---

# **2. If an event fails, will it stay in the Event Bus for retry?**

Generally, yes, but the retry mechanism depends on the technology and configuration.

Let's understand with a banking example.

Your application publishes:

`MoneyTransferred: ₹5,000`

The Notification Service receives the event but fails because the email server is unavailable.

### **RabbitMQ retry example**

**RabbitMQ Queue**

MoneyTransferred event

**Notification Service**

Processing failed

Email server unavailable

**Retry Queue**

Try again later

**Dead Letter Queue**

After retry limit / rejection

A common strategy:

1. Consumer receives the event.
2. Processing fails.
3. Message is retried.
4. If retry limit is exceeded, send it to a Dead Letter Queue (DLQ).
5. Investigate and process it again after fixing the problem.

Note: RabbitMQ doesn't automatically implement every retry policy. Retry queues, delayed retries and dead-letter routing need to be configured.

### **Kafka retry example**

Kafka works differently.

- Consumer reads event at offset 10.
- Processing fails.
- The consumer must avoid committing the offset as successfully processed.
- It can retry processing.
- Alternatively, it can publish the failed event to a retry topic or DLQ.

The original event remains in Kafka until its retention policy removes it.

**Important concept: A message remaining in Kafka doesn't automatically mean Kafka will retry it.** Your consumer must implement the retry logic.

---

# **3. Does the Event Bus follow FCFS?**

FCFS means First Come, First Served.

The answer is: **Generally, messages are ordered within a queue or partition, but not necessarily across the entire Event Bus.**

Let's understand.

### **RabbitMQ**

A standard FIFO queue generally delivers messages in queue order.

For example:

| Published order | Event            |
| --------------- | ---------------- |
| 1               | MoneyTransferred |
| 2               | AccountCreated   |
| 3               | PaymentCompleted |

A single consumer processing sequentially can process them in that order.

However, multiple consumers, priorities, requeueing and retries can affect the observed processing order.

### **Kafka**

Kafka guarantees ordering **within a single partition**, not across all partitions in a topic.

Imagine a Kafka topic with two partitions:

**Kafka Topic: transactions**

**Partition 0**

**E1**

**E2**

**E3**

Order preserved: E1 → E2 → E3

**Partition 1**

**E4**

**E5**

**E6**

Order preserved: E4 → E5 → E6

Events from different partitions can be processed concurrently. There is no guaranteed global order between them.

Why does Kafka use partitions?

For scalability and parallel processing.

For example, if one partition handles all transactions, processing can become a bottleneck.

### **Important banking example: Account balance**

Suppose account ACC101 has ₹10,000.

Two transactions arrive:

1. Withdraw ₹2,000.
2. Deposit ₹5,000.

The intended final balance is ₹13,000.

If the order of events matters, we must ensure the events for ACC101 are processed in the correct order.

In Kafka, one common solution is to use `accountId` as the message key.

```
await producer.send({
  topic: "banking-transactions",
  messages: [
    {
      key: "ACC101",
      value: JSON.stringify({
        type: "MoneyWithdrawn",
        amount: 2000
      })
    }
  ]
});
```

Kafka routes messages with the same key to the same partition (under a stable partitioning configuration), preserving their partition order.

---

## **4. Quick comparison — Remember these three concepts**

| Your question              | RabbitMQ                                   | Kafka                                     |
| -------------------------- | ------------------------------------------ | ----------------------------------------- |
| Does the bus become empty? | Usually yes, after acknowledgement         | No, events remain until retention cleanup |
| Does a failed event retry? | Can be retried using configured mechanisms | Consumer must implement retry handling    |
| Does it follow FCFS?       | Queue ordering, subject to configuration   | Ordering within each partition            |

---

## Test your understanding

**1. A Kafka consumer successfully reads an event. Is the event immediately deleted?**

Yes, always

No, it remains according to retention policy

**Correct!**

Kafka retains events independently of consumer progress.

**2. A RabbitMQ consumer processes and acknowledges a message. What normally happens?**

Message is removed from the queue

Message stays forever

**Correct!**

Acknowledgement normally allows RabbitMQ to remove the message.

**3. Where does Kafka guarantee message ordering?**

Across the entire topic

Within a partition

**Correct!**

Kafka guarantees ordering within a partition, not across all partitions.

Submit answers

**Score: 3/3**

**My recommendation:** Learn Kafka's Producer → Topic → Partition → Consumer → Consumer Group → Offset → Retry Topic → DLQ in that order. Once you understand these eight concepts, you'll have a solid foundation for understanding event-driven financial systems.

---

Excellent questions! These four questions cover some of the most important concepts in **Event-Driven Architecture: Consumer Subscription, Message Retention, Event Ordering, and Fault Tolerance**.

Let's use a banking application with Node.js, RabbitMQ and Kafka to understand them.

---

## **5. How does a Consumer know that a new event has arrived?**

A Consumer doesn't need to continuously ask the Event Bus:

"Is there a new event? Is there a new event?"

Instead, it establishes a connection and subscribes to a queue or topic.

The messaging system delivers messages to the consumer according to its subscription and delivery mechanism.

There are two common approaches.

### **A. RabbitMQ — Consumer subscribes to a queue**

Imagine:

- Banking API publishes `MoneyTransferred`.
- RabbitMQ receives the message.
- Notification Service is subscribed to the relevant queue.

**Banking API**

Publisher / Producer

**RabbitMQ**

Queue: transaction-notifications

Message delivered automatically

**Notification Service**

Consumer / Subscriber

Processes new message

In Node.js, a RabbitMQ consumer can look like this:

```
await channel.consume("transaction-notifications", 
  async (message) => {

    const event = JSON.parse(message.content.toString());

    console.log("New event received:", event);

    await sendSMS(event);

    channel.ack(message);
  }
);
```

Here:

- `consume()` registers the consumer.
- RabbitMQ delivers messages when available.
- `sendSMS()` processes the event.
- `ack()` confirms successful processing.

The consumer stays connected and waits for messages.

### **B. Kafka — Consumer continuously polls**

Kafka uses a pull-based model.

The consumer periodically requests records from its assigned topic partitions.

```
await consumer.subscribe({
  topics: ["banking-transactions"]
});

await consumer.run({
  eachMessage: async ({ topic, partition, message }) => {

    const event = JSON.parse(message.value.toString());

    console.log("New event:", event);

    await processTransaction(event);
  }
});
```

The Kafka client internally polls Kafka and delivers available records to your callback.

**Remember:**

| RabbitMQ                                 | Kafka                                        |
| ---------------------------------------- | -------------------------------------------- |
| Consumer subscribes to a queue           | Consumer subscribes to a topic               |
| Broker pushes messages to consumer       | Consumer polls broker                        |
| Acknowledgement controls message removal | Offset management tracks processing progress |

---

## **6. After executing all events, do RabbitMQ and Kafka permanently remove old events?**

This is a very important difference.

**RabbitMQ and Kafka have different storage and deletion mechanisms.**

### **A. RabbitMQ**

By default, when a message is successfully acknowledged, RabbitMQ removes it from the queue.

But what if you want to keep historical transaction records?

You can separately store them in PostgreSQL or another database.

For example:

**RabbitMQ message processing**

MoneyTransferred event

Consumer processes event

**RabbitMQ**

Acknowledged message removed

**PostgreSQL**

Historical transaction retained

RabbitMQ also supports durable queues and persistent messages, so messages can survive broker restarts. However, that doesn't mean acknowledged messages stay forever.

There is no universal retention period such as 7 or 30 days for RabbitMQ messages. You configure message TTL, queue policies, dead-lettering and other storage behaviour.

### **B. Apache Kafka**

Kafka is different.

It stores messages in files on the broker's disk.

Even after a consumer processes an event, Kafka doesn't immediately delete it.

Example:

**Kafka broker — Topic storage**

**E1 — MoneyTransferred**

Processed

Offset 0

**E2 — AccountCreated**

Processed

Offset 1

**E3 — PaymentCompleted**

Processed

Offset 2

All three events can remain on disk after processing.

**Where does Kafka save events?**

On the disk of Kafka broker machines, in partition log files.

Kafka retention is configurable.

Common configurations:

| Configuration            | Meaning                                                     |
| ------------------------ | ----------------------------------------------------------- |
| `retention.ms`           | How long records are retained                               |
| `retention.bytes`        | Maximum configured partition log size                       |
| `cleanup.policy=delete`  | Delete old log segments according to retention              |
| `cleanup.policy=compact` | Retain the latest value for each key, subject to compaction |

For example, if you configure:

```
log.retention.hours=168
```

That is 168 hours = 7 days.

Kafka can delete eligible old log segments after the retention threshold; deletion is not necessarily instantaneous.



Important

&#x20;Kafka retention is independent of whether consumers have processed the messages. Don't assume seven days is a universal default; production configurations vary.



For financial applications, historical transaction records should normally be stored in an appropriate database or audit store with the required retention and compliance controls. Kafka should not automatically be treated as the permanent financial ledger.

---

## **7. How does an Event Bus maintain event order?**

Suppose a customer performs three operations on the same bank account:

1. Withdraw ₹2,000.
2. Deposit ₹5,000.
3. Withdraw ₹1,000.

The bank expects these events to be processed in the correct order.

There are different mechanisms for RabbitMQ and Kafka.

### **A. RabbitMQ — Queue ordering**

A standard RabbitMQ queue generally follows FIFO (First In, First Out).

**RabbitMQ Queue**

Messages arrive in this order

1\. Withdraw ₹2,000

2\. Deposit ₹5,000

3\. Withdraw ₹1,000

**Expected delivery order: 1 → 2 → 3**

However, there is an important catch.

Suppose you have two consumers:

- Consumer A receives event 1.
- Consumer B receives event 2.

Consumer B might finish processing before Consumer A.

So, even if messages are delivered in queue order, their processing completion order isn't necessarily guaranteed.

For strict sequential processing, you can use a single active consumer with appropriate acknowledgement and retry handling.

### **B. Kafka — Partition ordering**

Kafka uses partitions to maintain order.

Let's say all transactions for account `ACC101` go into Partition 0.

**Kafka Topic: banking-transactions**

**Partition 0**

ACC101

Offset 0 — Withdraw ₹2,000

Offset 1 — Deposit ₹5,000

Offset 2 — Withdraw ₹1,000

Order preserved within this partition

**Partition 1 — ACC202**

Other account's transactions can be processed independently.

How does Kafka decide which partition receives an event?

We provide a message key.

```
await producer.send({
  topic: "banking-transactions",
  messages: [
    {
      key: "ACC101",
      value: JSON.stringify({
        type: "MoneyWithdrawn",
        amount: 2000
      })
    }
  ]
});
```

Kafka uses the key to determine the partition.

As long as the partitioning configuration remains stable, events with the same key go to the same partition.

**Why is this useful?**

- ACC101 events maintain their order.
- ACC202 events maintain their order.
- Different accounts can be processed in parallel.

One additional point: Kafka consumer groups assign each partition to one consumer at a time within a group. This helps preserve ordered processing within that partition, provided the application itself processes records sequentially.

---

## **8. What happens if the Event Bus itself goes down?**

Excellent question! This is a real enterprise-level architecture problem.

Imagine:

- Banking API is running.
- PostgreSQL is running.
- Kafka is down.

A customer transfers ₹5,000.

The banking system completes the database transaction, but cannot publish the event.

What happens now?

There are two possible implementations.

### **Scenario A: No backup mechanism**

**Banking API**

Running

**PostgreSQL**

Transaction saved

**Kafka**

Down

Event publishing fails

Risk: The transaction is saved, but its event may be lost if the application doesn't preserve it for later publishing.

For example:

- Money is transferred successfully.
- Notification event is not published.
- Customer doesn't receive SMS.
- Other services don't receive transaction information.

This is why financial applications need reliable event publishing.

### **Scenario B: With Transactional Outbox Pattern**

This is a very important enterprise design pattern.

Instead of directly publishing the event, the Banking API saves two things in the same PostgreSQL database transaction:

1. The actual financial transaction.
2. The event in an `outbox_events` table.

For example:

**transactions table**

| transaction_id | amount | status  |
| -------------- | ------ | ------- |
| TXN1001        | ₹5,000 | SUCCESS |

**outbox_events table**

| event_id | event_type       | published |
| -------- | ---------------- | --------- |
| EVT1001  | MoneyTransferred | false     |

Both records are committed atomically.

**Banking API**

**PostgreSQL — One DB transaction**

**Transactions**

**Outbox Events**

Both committed together

**Outbox Publisher**

Reads unpublished events

**Kafka**

Receives event when available

Now imagine Kafka is down for 10 minutes.

What happens?

1. Banking API saves the transaction.
2. Outbox event is also saved.
3. Outbox Publisher tries to publish it.
4. Kafka is unavailable.
5. Publisher retries later.
6. Kafka comes back online.
7. Publisher sends the pending event.
8. The event is marked as published.



Main benefit

&#x20;The event isn't lost just because Kafka was temporarily unavailable.



One important detail: the publisher may publish the same event more than once if it crashes after publishing but before marking the outbox record as published. Therefore, consumers must be idempotent.

Also, the database transaction must correctly handle the actual financial debit and credit. The outbox only solves reliable event publication; it doesn't automatically make the money transfer atomic across different accounts or services.

---

## Final revision — All 8 concepts together

| Concept                         | What you should remember                                                                                |
| ------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 1. Event Bus becomes empty?     | RabbitMQ usually removes acknowledged messages; Kafka retains events according to retention.            |
| 2. Failed event?                | Retry mechanisms can retry failed events; DLQ handles repeatedly failing messages.                      |
| 3. FCFS?                        | Ordering depends on queue/partition configuration.                                                      |
| 4. Consumer knows about events? | RabbitMQ delivers to subscribed consumers; Kafka consumers poll.                                        |
| 5. Old events deleted?          | RabbitMQ removes acknowledged messages; Kafka deletes eligible old log segments according to retention. |
| 6. Where are events stored?     | RabbitMQ queues and Kafka broker disks.                                                                 |
| 7. How is order maintained?     | RabbitMQ queue ordering; Kafka partition ordering.                                                      |
| 8. Event Bus goes down?         | Use durable messaging, retries and Transactional Outbox.                                                |

---

## What I recommend learning next

Since you're learning Node.js, PostgreSQL and enterprise architecture, I recommend this practical learning sequence:

1. **Node.js Producer**

   Publish `MoneyTransferred` events.
2. **Kafka Topic and Partitions**

   Understand event storage and ordering.
3. **Node.js Consumers**

   Create Notification, Audit and Fraud Detection consumers.
4. **Consumer Groups and Offsets**

   Understand parallel processing and progress tracking.
5. **Retry and Dead Letter Queue**

   Handle failed events.
6. **Transactional Outbox**

   Prevent losing events when Kafka is unavailable.
7. **Idempotency**

   Prevent duplicate processing of financial transactions.

One key takeaway: **A reliable Event-Driven Architecture is not just about publishing and consuming events. It's about ensuring events are not lost, are processed in the correct order where required, and are not accidentally processed twice.**

---

