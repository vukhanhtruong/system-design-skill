# Chapter 21: Ad Click Event Aggregation

## Core Idea
Aggregate ~1B daily ad-click events into per-minute click counts and top-N rankings with a Kafka-fed MapReduce-style stream processor, using event time + watermarks for accuracy and exactly-once semantics because the output drives billing.

## Frameworks Introduced
- **MapReduce DAG aggregation**: map → aggregate → reduce nodes, each doing one task and passing results downstream.
  - When to use: turning a big unbounded stream into regular-sized aggregates with parallel distributed compute.
  - How: map node reads/filters/transforms and partitions by `ad_id` (e.g. `ad_id % 3`); aggregate node counts clicks per `ad_id` in-memory each minute; reduce node merges results (maintains a heap for top-N). Intermediate data stays in-memory, passed via TCP/shared memory.
- **Lambda vs Kappa architecture**: how to combine batch and streaming.
  - When to use: Lambda when batch and streaming paths differ enough to justify two codebases; Kappa to avoid that by reusing one stream-processing path for reprocessing.
  - How (Kappa, chosen): recalculation reads raw data as a batch job into a *separate* aggregation service (so real-time isn't impacted), feeds the second queue, and updates the aggregation DB.
- **Star schema for filtering**: pre-aggregate per dimension.
  - When to use: fast filtering by `ip`, `user_id`, `country`.
  - How: store `(ad_id, click_minute, <dimension>, count)` rows so filtered results are pre-computed; the filter fields are the **dimensions**. Cost: many more buckets/records.

## Key Concepts
- **Event time vs processing time**: when the click happened vs when the server processed it; they diverge due to async queues and network delay.
- **Watermark**: a deliberate extension of the aggregation window to catch slightly-late events (short = lower latency, more misses; long = higher latency, fewer misses).
- **Tumbling (fixed) window**: non-overlapping fixed windows — used for the per-minute click count.
- **Sliding window**: overlapping windows — used for top-N most clicked in last M minutes.
- **Second message queue**: holds aggregated output to enable end-to-end exactly-once atomic commit and decouple producer/consumer.
- **Reconciliation**: end-of-day batch job recomputing aggregates from raw data and comparing against the aggregation DB.
- **Hotspot**: a disproportionately popular `ad_id` overloading one aggregation node.
- **records-lag**: Kafka metric to watch (instead of queue size) since it's a distributed commit log.

## Mental Models
- Store **both raw and aggregated** data: raw (in cold storage) for debugging/backfill/recalculation, aggregated for fast queries.
- Use **event time** when accuracy matters (billing) and absorb late events with a watermark; mop up the rest with reconciliation rather than over-optimizing for rare misses.
- Reach for **exactly-once** only when small duplicate percentages cost real money — here at-least-once isn't enough.
- Scale the three decoupled pieces (queue, aggregation service, DB) independently; for the aggregation service, multi-processing via YARN scales further than multi-threading.

## Anti-patterns
- **At-least-once for billing**: even a small duplicate percentage = millions in discrepancy.
- **Storing only aggregated data**: it's derived/lossy — without raw data you can't backfill after an aggregation bug.
- **Processing time for accuracy-critical aggregation**: async + network delay make results inaccurate.
- **Storing last-seen offset alone (in HDFS/S3) for dedup**: risks the result never reaching downstream, or duplicates if the ack is lost — commit offset and downstream result atomically (distributed transaction), or make downstream idempotent.

## Reference Tables

### Lambda vs Kappa
| | Lambda | Kappa |
|--|--------|-------|
| Paths | separate batch + streaming | single stream-processing path |
| Codebases | two to maintain | one |
| Reprocessing | via batch path | re-run through the same stream engine |

### Delivery guarantees (for billing data)
| Guarantee | Fit here |
|-----------|----------|
| At-most-once | unacceptable (loses revenue events) |
| At-least-once | insufficient (duplicates = $ discrepancy) |
| Exactly-once | **required** — chosen |

### Window functions
| Window | Used for |
|--------|----------|
| Tumbling (fixed) | per-minute click count |
| Sliding | top-N clicked ads in last M minutes |
| Hopping / Session | (mentioned, not used) |

### Processing system types
| | Online service | Batch (offline) | Streaming (near real-time) |
|--|----------------|-----------------|-----------------------------|
| Input | user requests | bounded, finite | unbounded streams |
| Output | client responses | materialized views/metrics | materialized views/metrics |
| Measure | availability, latency | throughput | throughput, latency |
| Example | online shopping | MapReduce | Flink |

## Worked Example
**Exactly-once via atomic offset commit.** A consumer reads offset 100, aggregates the click, and must send the result downstream. If it crashes after sending but before recording offset 100, the replacement re-reads offset 100 and double-counts. The fix: store the consumed offset *together with* the downstream write in one distributed transaction — either both happen or neither — so offset 100 is processed exactly once. (Equivalently, make the downstream idempotent so re-applying offset 100 is harmless.)

## Key Takeaways
1. Decouple ingest → aggregate → store with Kafka; the second queue enables end-to-end exactly-once.
2. Aggregate with a MapReduce DAG, partitioning by `ad_id`; keep a heap for top-N.
3. Use Kappa so recalculation reuses the aggregation path (one codebase) — reading raw data through a separate aggregation instance.
4. Use event time + watermark for accuracy; reconcile end-of-day to catch the rest.
5. Billing demands exactly-once; dedup by atomically committing offset with the downstream result (or idempotent downstream).
6. Pre-aggregate dimensions in a star schema for fast filtering; handle hotspots by splitting a hot `ad_id` across extra nodes.

## Connects To
- **Ch 19**: the whole pipeline rides on Kafka partitions, consumer groups, offsets, and exactly-once semantics.
- **Ch 20**: same Kafka + stream-processor aggregation pattern and the same agent/pipeline/query aggregation-placement choice.
