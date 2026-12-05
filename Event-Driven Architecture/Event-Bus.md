This lesson is about **how to design an Event Bus**, step by step. Since we've already discussed Kafka, RabbitMQ, consumers, offsets, retries and ordering, let's connect those concepts to the requirements in this lesson.

I'll explain it using a banking example.

# **1. What does an event look like?**

Imagine a customer transfers ₹5,000 from Account A to Account B.

The Banking Service publishes an event:

```
{
  "id": "EVT-1001",
  "type": "MoneyTransferred",
  "details": {
    "fromAccount": "A101",
    "toAccount": "B101",
    "amount": 5000,
    "currency": "INR"
  }
}
```

An event has three important parts:

| Field     | Meaning                         |
| --------- | ------------------------------- |
| `id`      | Unique identifier of the event  |
| `type`    | What happened                   |
| `details` | Information about what happened |

**Why do we need an event ID?**

Suppose the Banking Service publishes the same event twice because of a network issue. The event ID helps consumers recognize that both messages represent the same event.

# **2. Multiple publishers and subscribers**

An Event Bus should support multiple publishers and subscribers.

## **Banking Event Bus**

**Publishers**

Banking Service

Payment Service

**EVENT BUS**

Routes events to relevant topics and subscribers

**Subscribers**

Notification

Fraud Detection

Transaction History

Analytics

For example, the Payment Service may publish `PaymentCompleted`, while the Banking Service publishes `MoneyTransferred`.

Different subscribers receive the events relevant to them.

# **3. Topics: one event can belong to multiple topics**

A **topic** is a named category or stream of events.

For example:

| Topic           | Events                          |
| --------------- | ------------------------------- |
| `payments`      | PaymentCompleted, PaymentFailed |
| `accounts`      | MoneyDeposited, MoneyWithdrawn  |
| `fraud`         | SuspiciousTransactionDetected   |
| `notifications` | NotificationRequested           |

Suppose `MoneyTransferred` needs to be consumed by multiple types of services.

It can be routed to multiple topics:

**MoneyTransferred (EVT-1001)**

**accounts**

Account updates

**notifications**

Customer alerts

**analytics**

Reports

**Important:** This is a design requirement, not necessarily how Kafka topics work automatically. In Kafka, a producer normally writes a record to a topic. To put it in multiple topics, the producer or a routing component must publish it to each topic.

# **4. Idempotency: process the same event only once**

This is extremely important in financial systems.

Imagine:

1. Banking Service publishes `MoneyTransferred`, ID `EVT-1001`.
2. Notification Service receives it and sends an SMS.
3. Due to a network problem, the same event is delivered again.
4. Notification Service receives `EVT-1001` again.

Should it send another SMS?

Usually, no.

This is called **idempotency**: repeated delivery of the same event should not cause the same business operation to happen twice.

**Event received: EVT-1001**

**Check processed-event database**

New ID

**Process event**

Save ID as processed

Duplicate ID

**Skip processing**

Acknowledge delivery

A simple database table might look like this:

| event_id | status    |
| -------- | --------- |
| EVT-1001 | PROCESSED |
| EVT-1002 | PROCESSED |
| EVT-1003 | PROCESSED |

The consumer checks the event ID before executing the business operation.

**One important detail:** The event ID check and the business operation should be handled atomically where possible. Otherwise, the service could crash after performing the operation but before recording the event as processed.

# **5. Dead Letter Queue (DLQ): where failed events go**

Imagine an event reaches the Notification Service, but the SMS provider is unavailable.

The consumer tries again.

What if it fails repeatedly?

We don't want one bad event to block the entire processing flow forever.

That's why we use a **Dead Letter Queue (DLQ)**.

Example configuration:

- Maximum retries: 3
- Retry strategy: Exponential backoff
- After the final failure: Move event to DLQ

**EVT-1001 received**

**Retry 1 → Failed**

Wait 1 second

**Retry 2 → Failed**

Wait 2 seconds

**Retry 3 → Failed**

Wait 4 seconds

**Dead Letter Queue**

Failed event retained for investigation

This is exponential backoff: the waiting time increases after each failed attempt.

For example:

| Attempt | Waiting time |
| ------- | ------------ |
| 1       | 1 second     |
| 2       | 2 seconds    |
| 3       | 4 seconds    |
| 4       | 8 seconds    |

DLQ is useful because developers can investigate the failure and decide whether the event can safely be replayed.

# **6. Events are immutable**

This connects directly to what we discussed earlier.

**Immutable means an event should not be modified or deleted as part of normal event processing.**

Suppose we have:

```
{
  "id": "EVT-1001",
  "type": "MoneyTransferred",
  "amount": 5000
}
```

Later, we discover that the transfer must be reversed.

We should not edit the original event and change ₹5,000 to ₹0.

Instead, publish a new event:

```
{
  "id": "EVT-1002",
  "type": "MoneyTransferReversed",
  "originalEventId": "EVT-1001",
  "amount": 5000
}
```

The history becomes:

Event 1

**MoneyTransferred +₹5,000**

Event 2

**MoneyTransferReversed -₹5,000**

# **₹0**

Net effect of these two events

Notice the distinction:

- **Immutable:** don't alter the event's contents.
- **Retention:** how long the system keeps the event.
- **Deletion:** Kafka can eventually remove old records according to retention settings.

So immutable does not necessarily mean stored forever.

# **7. Reading events: Push vs Pull**

How does a subscriber receive an event?

There are two common approaches.

**Push model**

**Event Bus**

**Consumer**

Broker delivers messages to the consumer

**Pull model**

**Consumer**

**Event Bus**

Consumer asks for available events

| Feature                          | Push              | Pull          |
| -------------------------------- | ----------------- | ------------- |
| Who initiates?                   | Event Bus         | Consumer      |
| Consumer controls reading speed? | Less directly     | More directly |
| Example                          | RabbitMQ delivery | Kafka polling |

Kafka consumers typically poll for events. RabbitMQ commonly pushes deliveries to consumers.

## **Starting from an event ID or timestamp**

Suppose Analytics Service has crashed.

Before the crash, it processed events up to `EVT-1050`.

After restarting, it wants to continue from where it stopped.

It can resume from its stored offset or checkpoint.

Alternatively, it may want to read events from a particular timestamp, such as 10:00 AM.

| Starting point    | Purpose                              |
| ----------------- | ------------------------------------ |
| Event ID / offset | Resume from a known position         |
| Timestamp         | Find events around a particular time |

In Kafka, the most reliable normal restart mechanism is the **committed consumer offset**. A timestamp can be used to locate an approximate starting offset in a partition.

# **8. Ordering: the hardest requirement**

Let's use a banking account example.

An account starts with ₹10,000.

Two events occur:

- Event 1: Credit ₹5,000
- Event 2: Debit ₹3,000

What should happen?

**Correct order**

1\. Initial balance: ₹10,000

2\. Credit ₹5,000 → ₹15,000

3\. Debit ₹3,000 → ₹12,000

# **₹12,000**

But imagine the events are processed in reverse order.

**Reverse order**

1\. Initial balance: ₹10,000

2\. Debit ₹3,000 → ₹7,000

3\. Credit ₹5,000 → ₹12,000

# **₹12,000**

Same final arithmetic result in this example, but intermediate balances and business decisions may differ.

For example, if the debit were ₹12,000 instead, processing the debit before the credit could cause it to be rejected for insufficient funds, even though processing the credit first would allow it.

Therefore, **event order can be critical**.

# **9. Why can't we just use timestamps?**

Imagine two Banking Service servers:

- Server A publishes a credit event.
- Server B publishes a debit event.

Their clocks might not be perfectly synchronized.

| Server   | Event         | Recorded time |
| -------- | ------------- | ------------- |
| Server A | Credit ₹5,000 | 10:00:05      |
| Server B | Debit ₹3,000  | 10:00:03      |

Does this mean the debit really happened first?

Not necessarily!

Server B's clock could be two seconds ahead or behind Server A's clock.

This is why timestamps from different machines cannot always reliably establish the true order of events.

### **What about clock synchronization and vector clocks?**

- **Clock synchronization:** NTP helps keep server clocks close to a common time, but cannot guarantee perfect synchronization.
- **Vector clocks:** A technique for tracking causal relationships between events in distributed systems. They can help identify concurrent events, but do not magically create one universal total order.

# **10. A simpler solution: partition events by account ID**

For this banking example, a practical solution is to ensure that events for the same account are processed in order.

For example, Kafka can use `accountId` as the message key.

**Kafka topic: account-transactions**

**Partition 0**

Account A101

Credit ₹5,000

Debit ₹3,000

Ordered within partition

**Partition 1**

Account B202

Debit ₹1,000

Credit ₹2,000

Ordered within partition

The idea:

1. Every event has an `accountId`.
2. Kafka uses that ID as the message key.
3. Events for the same key are routed to the same partition.
4. Kafka preserves the order of records within that partition.
5. A consumer processes that partition in order.

**Important:** Kafka guarantees ordering within a partition, not across all partitions. Also, partition-count changes or routing changes need careful handling if long-term per-account ordering is required.

For real banking systems, ordering alone is not enough. You also need transaction validation, idempotency, concurrency control and atomic database updates.

# **11. Let's summarize the complete lesson**

| Requirement          | What it solves                                             |
| -------------------- | ---------------------------------------------------------- |
| Event schema         | Defines the structure of an event                          |
| Multiple publishers  | Allows many services to publish                            |
| Multiple subscribers | Allows many services to consume                            |
| Topics               | Organizes events by category                               |
| Idempotency          | Prevents duplicate business processing                     |
| DLQ                  | Stores events that repeatedly fail                         |
| Immutability         | Prevents changing historical event facts                   |
| Push / Pull          | Defines how consumers receive events                       |
| Event ID / timestamp | Helps consumers find a starting position                   |
| Ordering             | Ensures related events are processed in the right sequence |

## **Check your understanding**

Let's test the most important concepts.

**1. A consumer receives EVT-1001 twice. What should it do on the second delivery?**

Process it again

Recognize the duplicate and avoid repeating the business operation

Delete the entire topic

**Correct**

Idempotency prevents the same event from causing duplicate business effects.

**2. An event fails after the configured retry limit. Where should it go?**

Dead Letter Queue

A new account partition

The database backup

**Correct**

The DLQ isolates repeatedly failing events for investigation.

**3. In Kafka, how can we preserve the order of events for the same account?**

Use the server timestamp only

Use accountId as the message key

Put every account in a different topic

**Correct**

Using accountId as the key routes events for that account to the same partition, where ordering is preserved.

Check answers

## **Score: 3 / 3**

Try again

**My recommendation for your next learning step:** build a small Node.js + Kafka + PostgreSQL banking demo with `MoneyDeposited` and `MoneyWithdrawn` events. It will make topics, partitions, consumer offsets, idempotency and DLQs much easier to understand in practice.