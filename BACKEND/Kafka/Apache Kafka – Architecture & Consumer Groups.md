

## 1. Core Components

| Component      | Description                                                                                                                          |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Topic          | Logical category/stream where messages are stored. Similar to a queue, but messages are retained and can be consumed multiple times. |
| Broker         | Kafka server responsible for storing and serving messages.                                                                           |
| Partition      | Subdivision of a topic that enables parallel processing and scalability.                                                             |
| Consumer       | Application/service that reads messages from Kafka.                                                                                  |
| Consumer Group | Group of consumers sharing the workload of consuming a topic.                                                                        |
| Offset         | Position of a message within a partition, tracked by consumers.                                                                      |

## 2. Topic & Partitions

- A topic can have multiple partitions.
    
- Messages are distributed across partitions.
    
- Each partition maintains message ordering.
    
- Different partitions can be consumed in parallel.
    
- Kafka does not guarantee ordering across partitions.
    

Example:

```
Topic: orders
  ├── Partition 0
  ├── Partition 1
  └── Partition 2
```

## 3. Consumer Groups

- Multiple backend instances can belong to the same consumer group.
    
- Kafka distributes topic partitions among consumers in a group.
    
- One partition is assigned to only one consumer within a group at a time.
    
- Multiple consumer groups can independently consume the same topic.
    

### Maximum Parallel Consumers

```
Active Consumers = min(Partitions, Consumers)
```

Examples:

|Partitions|Consumers|Active Consumers|
|---|---|---|
|3|5|3|
|5|5|5|
|10|5|5|
|4|4|4|

**Important:** Consumers exceeding the partition count remain idle for that topic.

### Consumer Failure & Rebalancing

- If a consumer crashes or leaves the group, Kafka triggers a rebalance.
    
- Its partitions are reassigned to remaining consumers.
    
- This allows the consumer group to continue processing.
    

## 4. Horizontal Scaling in Production

- Kubernetes HPA can increase/decrease backend instances based on configured metrics.
    
- Increasing backend instances does NOT automatically increase Kafka partitions.
    
- Kafka partitions and backend instances are scaled independently.
    

Example:

```
Initial:
3 Partitions + 3 Consumers
= 3 Active Consumers

After HPA scaling:
3 Partitions + 6 Consumers
= 3 Active Consumers
= 3 Idle Consumers
```

To increase partitions, use:

- Kafka CLI (`kafka-topics.sh`)
    
- Kafka Admin API
    
- Custom automation/controller
    

**KEDA:**

- Can monitor Kafka consumer lag.
    
- Automatically scales backend consumer instances.
    
- Does NOT automatically increase Kafka topic partitions.
    

## 5. Kafka Message Key & Partition Assignment

A Kafka message can contain:

- Topic
    
- Key
    
- Value
    

Example:

```
{
  "key": "ORDER-101",
  "value": "Payment Completed"
}
```

### How Kafka Chooses a Partition

With the default key-based partitioning strategy:

```
Partition = positiveHash(key) % NumberOfPartitions
```

- Same key generally maps to the same partition.
    
- Different keys may map to the same or different partitions.
    
- Actual partition depends on the partitioner and hash implementation.
    

### Why Use Message Keys?

To maintain ordering for related entities.

Examples:

|Domain|Recommended Key|
|---|---|
|E-commerce|orderId|
|Banking|accountId|
|User activity|userId|
|Inventory|productId|

Example:

```
Key: ORDER-101

Partition 0:
  1. Order Created
  2. Payment Completed
  3. Order Shipped
```

All events for the same order go to the same partition, preserving their partition order.

**Note:** Consumers must also process records sequentially when application-level processing order matters.

## 6. Important: Increasing Partition Count

Suppose initially:

```
3 Partitions
ORDER-101 → Partition 0
```

After increasing partitions to 4:

```
4 Partitions
ORDER-101 → Possibly Partition 2
```

Why?

The partition calculation depends on the number of partitions:

```
hash(key) % 3
hash(key) % 4
```

Consequences:

- Old messages remain in their original partitions.
    
- New messages with the same key may go to a different partition.
    
- Events for the same entity can now be processed by different consumers.
    
- Ordering across the old and new partitions is NOT guaranteed.
    

**Important:** Plan partition count carefully when using key-based partitioning and requiring strict entity-level ordering.

## 7. Messages Without Keys

With the default Java producer partitioner:

- Messages with keys use key-based partitioning.
    
- Messages without keys use sticky partitioning.
    
- Sticky partitioning batches records to a partition before switching to another partition.
    

## Quick Revision

|Concept|Remember|
|---|---|
|Topic|Logical message stream|
|Broker|Kafka server|
|Partition|Parallelism + ordering|
|Consumer Group|Shared consumption workload|
|Offset|Consumer's reading position|
|Rebalancing|Redistributing partitions|
|HPA|Scales backend instances|
|KEDA|Scales consumers based on event metrics|
|Message Key|Controls partition assignment|
|Same Key|Same partition, with unchanged partitioning configuration|
|More Partitions|More potential parallelism, but ordering implications|

### Golden Rules

1. Maximum active consumers in a group = `min(partitions, consumers)`.
    
2. One partition can have only one active consumer per consumer group at a time.
    
3. Kafka guarantees ordering only within a partition.
    
4. Same key generally maps to the same partition.
    
5. Scaling backend instances does not scale Kafka partitions.
    
6. Increasing partition count can change key-to-partition mapping.
    
7. Multiple consumer groups can independently read the same topic.