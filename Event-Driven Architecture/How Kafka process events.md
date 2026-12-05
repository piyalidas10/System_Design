# 9. Kafka retains events according to retention. If event bus always full..how new events occurs ?

Excellent! You're thinking in the right direction. 😊

Your doubt is:

"If Kafka never removes processed events immediately, and all old events remain on disk, won't Kafka eventually become full? Where will new events go?"

**Answer: Kafka doesn't work like a queue with limited empty slots. It works like an ever-growing log, with a retention and cleanup mechanism.**

Let's understand step by step.

## **1. Kafka stores events sequentially**

Imagine Kafka has a topic called `banking-transactions`.

Initially, it is empty.

**Kafka Topic — banking-transactions**

New topic

Waiting for new events

Now your Banking API publishes three events.

**Kafka Topic — banking-transactions**

**E1**

Offset 0

**E2**

Offset 1

**E3**

Offset 2

3 events stored

The consumer processes all three events.

But Kafka retains them.

Now a new transaction occurs.

The Banking API publishes event E4.

**Kafka Topic — banking-transactions**

**E1**

Offset 0

**E2**

Offset 1

**E3**

Offset 2

**E4**

Offset 3

New event appended at the end

Kafka doesn't need to delete E1, E2 and E3 before accepting E4.

It simply appends E4 to the log.

This is similar to adding new entries to a diary. You don't erase yesterday's entry to write today's entry.

## **2. But what happens when Kafka disk becomes full?**

This is where **Retention Policy** comes into the picture.

Suppose you configure Kafka to retain events for 7 days.

**Example: 7-day retention**

1. **Day 1**

   E1, E2, E3 are published.
2. **Day 2**

   E4, E5 are published. Old events remain.
3. **Day 3–6**

   New events keep getting appended.
4. **Day 8**

   Eligible old log segments are deleted according to the retention policy.

   Old data cleaned up

Simplified example: Kafka cleans up eligible log segments, not necessarily individual events exactly at midnight on day 8.

So, Kafka continuously:

1. Accepts new events.
2. Stores events on disk.
3. Allows consumers to read events.
4. Retains old events for the configured period.
5. Deletes eligible old data according to its cleanup policy.

## **3. How does Kafka know where to add a new event?**

Kafka uses something called an **Offset**.

Think of an offset as a sequence number assigned to each record within a partition.

For example:

| Event            | Offset |
| ---------------- | ------ |
| MoneyTransferred | 0      |
| AccountCreated   | 1      |
| PaymentCompleted | 2      |
| MoneyWithdrawn   | 3      |
| MoneyDeposited   | 4      |

The next event gets the next offset in that partition.

Offsets are not reused just because old records are deleted.

## **4. What if Kafka receives more events than it can store?**

Kafka brokers have limited disk space.

For enterprise systems, engineers monitor:

- Disk utilization.
- Incoming event volume.
- Retention period.
- Number of partitions.
- Replication factor.
- Consumer lag.

If storage capacity is insufficient, Kafka can eventually reject writes or encounter disk-related failures.

To avoid this, companies:

- Add more disk capacity.
- Add brokers and distribute partitions.
- Configure appropriate retention.
- Archive historical data when needed.
- Monitor storage usage and alert before disks fill up.

## **5. One important distinction**

**Kafka is not a traditional queue.**

**Traditional queue**

Consume and acknowledge → message normally removed.

**Kafka log**

Consume → record remains until cleanup policy removes it.

**The most important concept to remember:**

Kafka separates two things:

- **Consumption:** Has a consumer read the event?
- **Retention:** Should Kafka still keep the event?

These are independent.

That is why Kafka can accept new events while old events are still stored.

**One question to think about:** Suppose Notification Service has processed all 100 events, but Analytics Service has processed only 60. Should Kafka delete the first 100 events?

The answer is interesting because it introduces a concept called **Consumer Groups and Consumer Offsets**.

---

# Suppose Notification Service has processed all 100 events, but Analytics Service has processed only 60. Should Kafka delete the first 100 events?

**No! Kafka should NOT delete the first 100 events just because Notification Service has processed them.**

Why? Because Analytics Service has processed only 60 events. It still needs events 61–100.

This is exactly why Kafka has a concept called **Consumer Groups and Consumer Offsets**.

Let's understand with your banking example.

## **1. Two independent Consumer Groups**

Suppose the Banking API publishes 100 events to a Kafka topic called `banking-transactions`.

Two services subscribe to this topic:

- Notification Service
- Analytics Service

**Banking API**

Publishes 100 events

**Kafka Topic**

banking-transactions (100 events)

**Notification Group**

# **100/100**

Completed

Next offset: 100

**Analytics Group**

# **60/100**

Processing

Next offset: 60

**Kafka still retains the events**

Both consumer groups maintain independent progress.

Notice something important:

Notification Service and Analytics Service have their own independent offsets.

## **2. What exactly is a Consumer Offset?**

An offset is a position in a Kafka partition.

Imagine Kafka has 100 events:

| Event     | Offset |
| --------- | ------ |
| Event 1   | 0      |
| Event 2   | 1      |
| Event 3   | 2      |
| ...       | ...    |
| Event 100 | 99     |

Now:

| Consumer Group | Last committed offset\* |
| -------------- | ----------------------- |
| Notification   | 99                      |
| Analytics      | 59                      |

\*Assuming sequential processing and that each group has committed its progress through that position.

Kafka stores the committed offsets independently for each consumer group.

Therefore:

- Notification has completed all 100 events.
- Analytics has completed only 60 events.
- Analytics can continue reading from offset 60.

It doesn't need to start from offset 0 again.

## **3. When will Kafka delete the old events?**

Kafka does not normally delete records based on the slowest consumer's progress.

It deletes eligible old log segments according to its retention policy.

For example:

**Kafka retention: 7 days**

**Notification**

100 events processed

**Analytics**

60 events processed

**Kafka**

100 events retained

Illustrative state before retention cleanup.

After the retention period:

Kafka may delete eligible old segments, even if Analytics has not consumed them.

Consumer lag can cause data loss from that consumer's perspective

**Important:** Kafka's normal time/size retention policy does not wait for every consumer group to finish.

If Analytics is too slow and the records expire, it may not be able to read those records anymore.

That's why production systems monitor consumer lag and choose retention periods carefully.

## **4. What if Analytics Service crashes after processing 60 events?**

Suppose:

- Notification has processed 100.
- Analytics has processed 60.
- Analytics crashes.

After restarting, Analytics reads its last committed offset and continues.

## **Analytics Service recovery**

Events 1–60

Already processed

Events 61–100

Pending

**Analytics Service restarts**

Resumes from its committed offset

Continues processing pending events

One technical detail: Kafka tracks committed offsets, not necessarily the exact last event successfully processed. If a consumer crashes before committing an offset, some events may be processed again. This is why idempotent consumers are important.

## **5. One more important concept: Consumer Groups**

Imagine you have:

- Notification Service — 3 instances.
- Analytics Service — 2 instances.

You can run these instances as separate consumers inside their respective consumer groups.

**Kafka Topic: banking-transactions**

100 banking events

**Notification Group**

3 consumers

Consumers share partitions and workload.

**Analytics Group**

2 consumers

Consumers independently read the same topic.

Each consumer group gets its own independent view of the topic. Within a group, partitions are assigned among its consumers.

This allows multiple applications to process the same events independently without interfering with each other's progress.

## **Remember these 4 concepts**

| Term           | Simple meaning                             |
| -------------- | ------------------------------------------ |
| Topic          | Where Kafka stores events                  |
| Consumer       | Application that reads events              |
| Consumer Group | Independent group of consumers             |
| Offset         | Tracks reading progress within a partition |

**The most important takeaway:**

Kafka doesn't ask, "Has Notification Service processed this event?"

It maintains separate progress for Notification, Analytics and other consumer groups.

That's one of the biggest reasons Kafka is so useful in enterprise financial systems.