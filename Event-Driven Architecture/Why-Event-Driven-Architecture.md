# Why Event-Driven approach ?

Excellent question! Actually, **yes, we can build a banking application without Event-Driven Architecture.** We can use the normal approach with REST APIs.

So why do companies like banks, payment gateways and insurance companies use Event-Driven Architecture?

Let's compare both approaches using the same banking example.

## **1. Normal approach (without Event Bus)**

Imagine you transfer ₹5,000 from your bank account.

Your Banking API needs to communicate with several services.

**Banking Application**

Transfer ₹5,000

Direct REST API calls

**Account Service**

Update balance

**Notification Service**

Send SMS

**Transaction Service**

Save history

**Fraud Service**

Check fraud

Your Banking API might execute something like:

```
async function transferMoney() {

  await accountService.updateBalance();

  await transactionService.saveHistory();

  await notificationService.sendSMS();

  await fraudService.checkTransaction();

}
```

Here, the Banking API directly calls every service.

**What problems might occur?**

1. If Notification Service is down, your API might wait or fail.
2. If you add another service, you need to modify your Banking API.
3. If 10 services need the same transaction information, the Banking API must communicate with all of them.
4. The Banking API becomes increasingly complicated.

This is called **Tight Coupling** when services become dependent on each other.

## **2. Event-Driven approach (with Event Bus)**

Now let's change the architecture.

Instead of calling every service directly, the Banking API publishes one event.

**Banking Application**

Transfer ₹5,000

Publish one event

**Event Bus**

MoneyTransferred

**Account Service**

Update balance

**Notification**

Send SMS

**Transaction History**

Save history

**Fraud Detection**

Check fraud

The Banking API doesn't need to know about all four services.

It simply publishes:

```
await eventBus.publish("MoneyTransferred", {
  transactionId: "TXN1001",
  amount: 5000,
  currency: "INR"
});
```

The interested services subscribe to the event and process it independently.

## **3. Let's compare both approaches**

| Situation                 | Normal REST approach   | Event-Driven                  |
| ------------------------- | ---------------------- | ----------------------------- |
| Add a new service         | Modify API integration | New subscriber                |
| Notification service down | May affect API flow    | Can retry independently       |
| Multiple consumers        | Direct calls to each   | One event, multiple consumers |
| Service dependency        | More tightly coupled   | Loosely coupled               |
| Processing                | Often synchronous      | Often asynchronous            |
| Complexity                | Simpler initially      | More infrastructure           |

## **4. A real-world example: What if notification fails?**

Suppose you transfer ₹5,000.

In the normal approach:

- Banking API calls Account Service.
- Banking API calls Transaction History.
- Banking API calls Notification.
- Notification Service is down.

Depending on how you implement error handling, your entire API request might fail even though the money transfer has already succeeded.

This is a dangerous situation if you don't handle it correctly.

With Event-Driven Architecture:

- Money transfer succeeds.
- Event is published reliably.
- Notification Service tries to consume the event.
- Notification Service is temporarily unavailable.
- It retries later.

The money transfer doesn't need to wait for an SMS to be sent.



Key advantage

**Business operations and secondary operations can work independently.**



Important: Publishing an event must itself be reliable. In financial applications, patterns such as Transactional Outbox help ensure that a successful database transaction doesn't lose its corresponding event.

## **5. Does that mean normal REST APIs are bad?**

Absolutely not!

Both approaches are useful.

Consider these examples:

**Use REST APIs when you need an immediate response.**

Customer logs in

REST API

Authentication Service validates credentials

Immediate response

Login successful / failed

**Use Events when other systems need to react to something that happened.**

Customer transfers money

Publish event

Event Bus

Multiple consumers

SMS, Email, Audit, Analytics

## **6. What do real enterprise applications use?**

Usually, they use a combination of both.

For example, a banking application:

**Angular 19 Frontend**

HTTP / REST

**Node.js Banking API**

Validates request and coordinates transaction

**PostgreSQL**

Stores transaction and outbox event atomically

Outbox publisher

**Kafka / Event Bus**

MoneyTransferred event

**Notification**

**Audit Service**

**Fraud Detection**

**Analytics**

Here:

- REST API handles the customer's immediate request.
- PostgreSQL maintains the financial transaction.
- Event Bus distributes information about the completed transaction.
- Independent services perform additional work.

One important financial-system rule: don't assume that publishing `MoneyTransferred` automatically makes the actual transfer safe. The debit and credit must be coordinated with proper database transactions, consistency controls and idempotency. The event bus is not a replacement for those controls.

## **Remember this simple analogy**

Imagine a school.

**Normal approach:** The principal personally calls every teacher whenever a student is absent.

**Event-Driven approach:** The principal announces, "Student Rahul is absent today." Every interested teacher receives the announcement and updates their own records.

The principal doesn't need to know which teachers need that information.

**That's the fundamental reason for Event-Driven Architecture: instead of one application directly managing every dependent application, it announces what happened and lets interested applications react independently.**