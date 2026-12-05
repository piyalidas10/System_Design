# Let's understand **Event-Driven Architecture (EDA)** from the beginning, using a real-world banking example.

You mentioned something very important:

> One thing is published to an Event Bus, then no change.

You are talking about a fundamental concept in event-driven systems: **Immutable Events**.

Let's understand why financial systems heavily use this architecture.

## **1. First, understand a real-world example**

Imagine you transfer ₹5,000 from your SBI bank account to another person's account.

What happens?

**Bank transaction**

**Your account**

# **-₹5,000**

**Receiver**

# **+₹5,000**

The bank needs to perform several operations:

1. Deduct ₹5,000 from your account.
2. Credit ₹5,000 to the receiver.
3. Generate a transaction receipt.
4. Send SMS/email notifications.
5. Update transaction history.
6. Perform fraud monitoring.

Now imagine implementing all these operations inside one application.

The banking application would need to directly communicate with multiple systems.

This creates tight coupling.

## **2. What is Event-Driven Architecture?**

Instead of directly communicating with every system, we introduce an **Event Bus**.

Think of an Event Bus as a central communication channel.

One application publishes an event, and other applications subscribe to that event.

**Banking Application**

Publishes an event

Publish

**EVENT BUS**

Example: Apache Kafka, RabbitMQ

TransactionCompleted event

Multiple subscribers receive the event

**Account Service**

Update balance

**Notification**

Send SMS/email

**Transaction History**

Save transaction

**Fraud Detection**

Check transaction

**Important:** The Banking Application doesn't need to know which applications are listening to the event.

It publishes the event, and interested services consume it.

This is called loose coupling.

## **3. What exactly is an Event?**

An event is simply a record of something that has already happened.

For example:

- MoneyTransferred
- PaymentCompleted
- AccountCreated
- LoanApproved
- CustomerRegistered
- OrderPlaced

Let's take MoneyTransferred.

An event might look like this:

```
{
  "eventId": "EVT1001",
  "eventType": "MoneyTransferred",
  "eventVersion": 1,
  "transactionId": "TXN5001",
  "fromAccount": "ACC101",
  "toAccount": "ACC202",
  "amount": 5000,
  "currency": "INR",
  "timestamp": "2026-12-05T10:30:00Z"
}
```

This event communicates:

"₹5,000 was transferred from ACC101 to ACC202."

Notice the wording: **was transferred**.

It describes something that already happened, not something that might happen.

## **4. Why do we say an event cannot be changed?**

This is the most important concept.

Imagine the bank publishes this event:

```
{
  "transactionId": "TXN5001",
  "amount": 5000,
  "status": "SUCCESS"
}
```

After publishing it, the bank discovers that the transaction was incorrect.

Should the bank go back and modify the original event?

**No!**

Why?

Because the original event is a historical record of what happened.

Instead, the bank publishes another event.

For example:

**Event 1:**

```
{
  "eventId": "EVT1001",
  "transactionId": "TXN5001",
  "amount": 5000,
  "eventType": "MoneyTransferred"
}
```

**Event 2:**

```
{
  "eventId": "EVT1002",
  "transactionId": "TXN5001",
  "amount": 5000,
  "eventType": "MoneyTransferReversed",
  "reason": "Incorrect transaction"
}
```

**Event history**

1. **10:30 AM — MoneyTransferred**

   Original event

   ₹5,000 transferred.
2. **10:35 AM — MoneyTransferReversed**

   New event

   The original transfer was reversed.

**₹0 net transfer**

Assuming the reversal completed successfully.

The original event remains unchanged.

The new event records the correction.

This is called **Immutability**.

In simple words:

- Old event = Never overwrite.
- New information = Publish a new event.
- Correction = Publish another event.
- History = Preserve everything.

## **5. Why is immutability important in financial systems?**

Imagine someone changes a transaction record from ₹50,000 to ₹5,000.

How would the bank know what the original transaction was?

If historical records can be silently modified, auditing becomes difficult.

Immutable events help with:

| Benefit         | Why it matters                             |
| --------------- | ------------------------------------------ |
| Audit trail     | Know exactly what happened                 |
| Fraud detection | Identify suspicious transaction history    |
| Compliance      | Provide transaction records to auditors    |
| Debugging       | Investigate historical failures            |
| Recovery        | Replay events to rebuild application state |
| Transparency    | Preserve original transaction information  |

This is why immutable event records are particularly valuable in banking, insurance, payment processing and financial systems.

## **6. What happens if a subscriber fails?**

Suppose the banking application publishes:

`MoneyTransferred`

Three services receive the event:

- Account Service — Success
- Notification Service — Failed
- Transaction History Service — Success

What happens to the failed notification?

The event can be retained by the messaging platform, depending on its configuration, and the notification service can retry processing it.

For example:

**Event processing**

**Account Service**

Success

**Notification Service**

Failed

Retry processing the event.

**Transaction History**

Success

**Notification Service retries**

Eventually successful

This is another major benefit: one subscriber's failure doesn't necessarily stop the other subscribers.

In real financial systems, you also need:

- Retry mechanisms.
- Dead Letter Queues (DLQ).
- Idempotency (avoid processing the same transaction twice).
- Event ordering where required.
- Reliable event publishing, often using the Transactional Outbox pattern.

## **7. Event Bus vs Event Store — Are they the same?**

No. This is an important distinction.

| Event Bus                      | Event Store                        |
| ------------------------------ | ---------------------------------- |
| Transports events              | Persists event history             |
| Delivers events to subscribers | Stores events for future retrieval |
| Supports event distribution    | Supports historical reconstruction |
| Example: Kafka, RabbitMQ       | Example: EventStoreDB              |

One clarification: Kafka can retain events for a configured period and support replay. It can act as an event log, not just a simple message bus.

Also, immutable means consumers should not rewrite the original event. It doesn't mean the underlying infrastructure can never delete data or change its retention policy.

## **8. How this connects to Event Sourcing**

There is one more concept worth learning.

**Event Sourcing** is an architectural pattern where the application stores events as the primary source of truth instead of storing only the latest state.

Example:

Suppose an account has ₹10,000.

Instead of storing only the current balance, we preserve the events:

| Event          | Amount  | Balance |
| -------------- | ------- | ------- |
| AccountOpened  | +10,000 | ₹10,000 |
| MoneyDeposited | +5,000  | ₹15,000 |
| MoneyWithdrawn | -2,000  | ₹13,000 |
| MoneyWithdrawn | -1,000  | ₹12,000 |

The current balance can be reconstructed by replaying these events.

**Event history**

AccountOpened (+₹10,000)

MoneyDeposited (+₹5,000)

MoneyWithdrawn (-₹2,000)

MoneyWithdrawn (-₹1,000)

**Replay / Calculate**

Current balance

**₹12,000**

This is called Event Sourcing.

Remember:

- Event-Driven Architecture = How services communicate using events.
- Immutable Events = Published historical facts aren't overwritten.
- Event Sourcing = Store events as the primary source of truth.
- Event Bus = Distribute events between services.

These concepts are related, but they are not the same.

## **9. Check your understanding**

Let's see whether you've understood the most important concept.

**Scenario:** A bank publishes an event saying ₹5,000 was transferred. Later, the bank discovers that the transaction needs to be reversed.

What should the bank do?

Modify the original event from ₹5,000 to ₹0.

Delete the original event and publish a new one.

Keep the original event and publish a new reversal event.

Ask every subscriber to modify its event.

Check answer

**My suggestion for your next learning step:** Learn Apache Kafka using a banking transaction example with Angular 19, Node.js and PostgreSQL. You can build a small application where one service publishes a `MoneyTransferred` event and multiple consumer services independently process it. This will make Event Bus, Producer, Consumer, Topic, Partition and Event Replay much easier to understand.