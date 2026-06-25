# Chapter 19: Distributed Message Queue

## Core Idea
Build a message queue that adds event-streaming features (long data retention, repeated consumption, ordering) on top of basic produce/consume, by storing immutable messages in an append-only WAL split into partitions and replicated across brokers.

## Frameworks Introduced
- **WAL-backed partition storage**: persist messages as an append-only write-ahead log, split into read-only segments (only the latest segment accepts writes).
  - When to use: write-heavy + read-heavy, no update/delete, sequential access pattern.
  - How: append to latest segment; locate any message by (topic, partition, offset); rely on sequential disk access (HDDs hit several MB/s sequentially) plus aggressive OS disk caching.
- **Batching for throughput**: group messages on producer, broker, and consumer.
  - When to use: tuning for high throughput; small I/O is the enemy of throughput.
  - How: buffer messages in-memory, send larger batches in one request; larger batch = higher throughput + higher latency; smaller batch = lower latency + lower throughput. For low-latency (traditional MQ) tuning, use smaller batches and add partitions to compensate.
- **Consumer rebalancing**: reassign partitions to consumers when membership/partition count changes.
  - When to use: a consumer joins/leaves a group, or a partition is added/removed, or heartbeats stop.
  - How: all group consumers connect to one coordinator (found by `hash(group name)`); on change, coordinator elects a group leader; leader computes the partition dispatch plan and reports it back; coordinator broadcasts it.

## Key Concepts
- **Topic / Partition / Broker**: a topic is sharded into partitions (servers hosting them are brokers); messages spread evenly across partitions.
- **Offset**: position of a message within a partition; FIFO order is preserved only within a partition.
- **Partition key**: determines a message's partition via `hash(key) % numPartitions`; same key (e.g. `user_id`) keeps order for that key. Keys need not be unique and may be missing.
- **Consumer group**: set of consumers sharing the work; each group keeps its own offset; messages replicated per group, not per consumer.
- **Pull model**: consumers fetch batches from a given offset, controlling their own consumption rate (chosen here over push).
- **ISR (in-sync replicas)**: replicas within `replica.lag.max.messages` of the leader; a message is committed once all ISR members sync it.
- **ACK levels**: producer durability/latency knob (0/1/all).
- **ZooKeeper**: hierarchical KV store holding metadata + consumer state, doing service discovery and broker leader election.

## Mental Models
- Use a **pull model** when consumers vary in processing power or do batch work — the broker can't know a consumer's capacity; pull lets slow consumers avoid being overwhelmed (mitigate idle latency with long polling).
- Use **more partitions** when you need more parallelism/consumers — a group can't have more active consumers than partitions.
- Use the **partition key** when ordering matters for a logical entity — co-locate its messages in one partition.
- Treat the message as **immutable** to avoid copies in a high-volume pipeline; keep schema consistent across producer/queue/consumer.

## Anti-patterns
- **Separate topic per consumer filter**: wastes storage (same message duplicated) and tightly couples producer to each new consumer requirement — use message filtering (tags) instead.
- **Push model for heterogeneous consumers**: fast producers overwhelm slow consumers since the broker controls the rate.
- **All replicas of a partition on one node / one DC**: a single failure loses the partition — spread replicas across brokers (and DCs, accepting latency).
- **`ACK=all` with a too-large ISR**: one slow replica stalls the whole partition; tune the minimum ISR.

## Reference Tables

### ACK levels (durability vs latency)
| ACK | Producer waits for | Speed | Durability |
|-----|--------------------|-------|------------|
| all | all ISR replicas sync the message | slowest | highest |
| 1 | leader receives the message | fast | low (lost if leader dies pre-replication) |
| 0 | nothing (fire and forget) | fastest | lowest |

### Push vs Pull (consumer)
| | Push | Pull |
|--|------|------|
| Latency | lower (broker pushes on arrival) | higher; extra calls when empty (use long polling) |
| Rate control | broker controls; can overwhelm consumer | consumer controls; scales to catch up |
| Batch processing | broker can't size batches | consumer fetches large batches |

### Delivery semantics
| Semantic | Producer | Consumer | Result |
|----------|----------|----------|--------|
| At-most-once | async send, no retry | commit offset immediately, then process | may lose messages, never duplicates |
| At-least-once | retry with ack=1/all | process, then commit offset | no loss; possible duplicates (need dedup) |
| Exactly-once | — | — | friendliest but very costly to implement |

## Worked Example
**At-least-once duplicate via offset.** A consumer in group 1 fetches the message at offset 6, processes it (writes to a DB), then crashes *before committing* the offset. A replacement consumer reads the last committed offset (still 6), re-fetches and re-processes that message — a duplicate. This is why at-least-once requires duplicate-tolerant downstreams or dedup. Contrast at-most-once: committing offset 6 *before* processing means a crash mid-processing skips the message entirely (loss, no duplicate).

## Key Takeaways
1. Persist messages in an append-only WAL split into segments; sequential disk + OS cache make even HDDs fast enough.
2. Partitions give ordering (within a partition) and scalability; a consumer group can't exceed its partition count in active consumers.
3. Batching is the central throughput lever and trades directly against latency.
4. Replication + ISR + tunable ACK is how you trade durability against producer latency.
5. Default to the pull model and at-least-once; reach for exactly-once only when duplicates are unacceptable.
6. Offload metadata and consumer state to ZooKeeper so brokers only manage message data.

## Connects To
- **Ch 20**: uses Kafka as a reliable buffer between metrics collectors and the time-series DB.
- **Ch 21**: ad-click aggregation runs on Kafka partitions, consumer groups, and offsets, and needs exactly-once.
- **Ch 23**: email send/receive flows queue work in message queues for async SMTP delivery and reindexing.
