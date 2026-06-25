# Patterns & Techniques

## Horizontal Scaling + Stateless Tier
**When**: any web service expecting growth.
**How**: move session state out of web servers (to cache/DB); put servers behind a load balancer; add servers to scale.
**Trade-offs**: needs external session store; load balancer becomes critical path (make it HA). (Ch01)

## Database Replication (Master-Slave)
**When**: read-heavy workloads.
**How**: writes → master; reads → replicas; promote a replica on master failure.
**Trade-offs**: replication lag → stale reads; write throughput still single-master. (Ch01, Ch06)

## Sharding
**When**: one DB can't hold data/write load.
**How**: partition by a shard key (user_id, hotel_id); route queries by key.
**Trade-offs**: cross-shard joins/transactions hard; resharding painful; hotspot risk on bad key. (Ch01, Ch06, Ch22)

## Consistent Hashing + Virtual Nodes
**When**: distributing keys across a changing set of nodes (cache, KV store, pub/sub).
**How**: hash nodes & keys to a ring; key → next node clockwise; vnodes per server for even, capacity-weighted load.
**Trade-offs**: more vnodes = better balance but more metadata. (Ch05)

## Quorum Consensus (W + R > N)
**When**: tunable consistency over replicas.
**How**: N replicas; require W write acks + R read acks; `W+R>N` → strong consistency.
**Trade-offs**: higher W/R = stronger consistency, higher latency; pair with sloppy quorum + hinted handoff for availability. (Ch06)

## Conflict Detection: Vector Clocks
**When**: concurrent writes in an AP store.
**How**: each node keeps `[server, counter]`; compare on read; surface conflicts to client/app.
**Trade-offs**: clock size grows; needs trimming; client must resolve. (Ch06)

## Anti-Entropy: Merkle Trees
**When**: syncing replicas with minimal transfer.
**How**: hash buckets into a tree; compare roots, recurse only into differing subtrees.
**Trade-offs**: tree rebuild cost; bucketing granularity tuning. (Ch06)

## Rate Limiting Algorithms
**When**: protect APIs from abuse/overload.
**How**: Token Bucket (allow bursts, refill rate), Leaking Bucket (smooth FIFO), Fixed Window (simple), Sliding Window Log (accurate, heavy), Sliding Window Counter (smoothed). Counters in Redis with Lua for atomicity.
**Trade-offs**: accuracy vs memory; distributed sync adds latency/race conditions. (Ch04)

## Snowflake Unique IDs
**When**: distributed, roughly time-sortable 64-bit IDs.
**How**: 1 sign + 41 timestamp + 5 datacenter + 5 machine + 12 sequence bits.
**Trade-offs**: needs NTP clock sync; clock skew/rollback breaks ordering. (Ch07)

## Fanout (Write / Read / Hybrid)
**When**: feed/timeline delivery.
**How**: write = precompute into follower caches; read = assemble at query time; hybrid = push for normal users, pull for celebrities.
**Trade-offs**: write = fast reads/expensive writes; read = cheap writes/slow reads. (Ch11, Ch17)

## Precompute + Cache (vs compute-on-demand)
**When**: read-heavy, expensive-to-compute results (autocomplete, map tiles, transcoded video).
**How**: precompute popular results, serve from cache/CDN; compute rare cases on demand.
**Trade-offs**: storage + staleness vs latency. (Ch13, Ch14, Ch18)

## Spatial Indexing
**When**: "find nearby" queries.
**How**: Geohash (grid prefix; search cell + 8 neighbors), Quadtree (density-balanced subdivision), Google S2 (Hilbert curve → 1D).
**Trade-offs**: geohash simple but boundary issues; quadtree adapts to density but in-memory build. (Ch16, Ch17, Ch18)

## Block Storage + Delta Sync
**When**: file sync (Drive/Dropbox).
**How**: split files into ~4MB hashed blocks; transfer only changed blocks; dedup by hash; compress.
**Trade-offs**: block metadata overhead; small-edit efficiency huge win. (Ch15)

## Message Queue Decoupling
**When**: smooth spikes, decouple producers/consumers, async work.
**How**: producers write to queue; workers consume; scale workers independently; persist before send.
**Trade-offs**: added latency + ordering complexity; need idempotent consumers. (Ch01, Ch10, Ch19)

## Log-Based Queue (partitions, WAL, ISR, pull)
**When**: high-throughput durable streaming.
**How**: topic → partitions (parallel + per-partition order); WAL on disk; consumers track offsets; replicate via ISR; consumers pull.
**Trade-offs**: ordering only within a partition; rebalancing pauses. (Ch19)

## Stream Aggregation with Windows
**When**: real-time counts/top-N (ad clicks, metrics).
**How**: tumbling/sliding windows on event time; watermarks for late events; lambda (batch+stream) for accuracy; reconciliation batch.
**Trade-offs**: event-time correctness vs latency; exactly-once needs dedup. (Ch20, Ch21)

## Idempotency + Exactly-Once
**When**: billing, inventory, payments.
**How**: client idempotency key; dedup by offset/key; reconciliation to catch drift.
**Trade-offs**: key storage + lookup; reconciliation lag. (Ch21, Ch22, Ch26)

## Optimistic Locking
**When**: low-contention concurrent updates (reservations).
**How**: version column; `UPDATE ... WHERE version = X`; retry on 0 rows.
**Trade-offs**: cheap when conflicts rare; retry storms under high contention. (Ch22)

## Double-Entry Ledger
**When**: money movement.
**How**: every transaction = balanced debit + credit rows; balances derived from ledger.
**Trade-offs**: more writes; gives auditability + correctness. (Ch26)

## Distributed Transactions: Saga / TC-C (not 2PC)
**When**: multi-service state change (wallet transfer).
**How**: Saga = local txns + compensations (choreography/orchestration); TC-C = Try → Confirm/Cancel.
**Trade-offs**: 2PC blocks + single coordinator; saga/TC-C eventual consistency + compensation logic. (Ch27)

## Event Sourcing + CQRS
**When**: auditable, replayable state (wallet, exchange).
**How**: append immutable events (commands must be deterministic); rebuild state by replay; separate read model (CQRS); snapshots to speed replay.
**Trade-offs**: replay/snapshot complexity; eventual read consistency. (Ch27, Ch28)

## Erasure Coding
**When**: durable object storage at lower cost than 3× replication.
**How**: k data + m parity fragments across failure domains; reconstruct from any k.
**Trade-offs**: CPU on read/repair; higher write latency vs replication. (Ch24)

## In-Memory Sorted Ranking
**When**: leaderboards, order books.
**How**: Redis sorted set (skip list); ZINCRBY/ZREVRANGE; shard by score range for scale.
**Trade-offs**: memory bound; hash partitioning forces scatter-gather for top-K. (Ch25, Ch28)
