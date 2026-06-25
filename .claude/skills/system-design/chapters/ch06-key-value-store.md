# Chapter 6: Design A Key-Value Store

## Core Idea
A distributed key-value store with `put(key,value)` / `get(key)` is built by combining consistent hashing for partitioning, N-way replication, quorum-based tunable consistency, and failure-handling machinery (vector clocks, gossip, sloppy quorum/hinted handoff, Merkle trees) — all governed by the CAP theorem trade-off.

## Frameworks Introduced
- **CAP Theorem**: a system can guarantee at most two of Consistency, Availability, Partition tolerance.
  - When to use: choosing behavior during a network partition. Since partitions are unavoidable, real systems pick CP or AP (CA is impossible).
  - How: CP → block writes to keep data consistent (e.g., banking); AP → keep serving (possibly stale) reads/writes, reconcile later.
- **Quorum Consensus**: with N replicas, a write needs W acks and a read needs R responses.
  - When to use: tuning the latency↔consistency balance.
  - How: `W + R > N` guarantees strong consistency. Common config N=3, W=R=2. R=1,W=N optimizes reads; W=1,R=N optimizes writes.
- **Vector Clock**: a list of `[server, version]` pairs per data item to detect ancestor vs. conflicting (sibling) versions.
  - When to use: resolving concurrent-write conflicts across replicas.
  - How: increment the writing server's counter (or add an entry). X is an ancestor of Y if all X counters ≤ Y's; otherwise they're conflicting siblings needing reconciliation.
- **Gossip Protocol**: decentralized failure detection via heartbeat counters exchanged with random nodes.
  - When to use: detecting node failures without a central monitor.
  - How: each node increments and periodically gossips its heartbeat; a member whose heartbeat stalls past a threshold is marked offline.
- **Merkle Tree**: hash tree over key-space buckets for efficient replica reconciliation.
  - When to use: synchronizing replicas after permanent failures.
  - How: compare root hashes; if they differ, recurse into child hashes to find and sync only the divergent buckets.

## Key Concepts
- **Strong consistency**: a read always returns the most recent write.
- **Weak consistency**: a read may miss the latest write.
- **Eventual consistency**: given time, all replicas converge (the AP default).
- **Coordinator**: a node acting as proxy between client and the store.
- **Sloppy quorum**: pick the first W/R *healthy* nodes on the ring, skipping down ones, to stay available.
- **Hinted handoff**: a temporary node holds writes for a down node and pushes them back on recovery.
- **Commit log / memtable / SSTable**: write path — durable log → in-memory cache → flushed Sorted String Table on disk.
- **Bloom filter**: probabilistic structure to locate which SSTable may hold a key on the read path.

## Mental Models
- Think of `W + R > N` as "read and write sets must overlap" → at least one replica has the latest value.
- During a partition you must choose: CP blocks writes; AP accepts stale data and reconciles later.
- Use vector clocks to tell "newer" from "concurrent" — concurrency means conflict, not staleness.
- Use Merkle trees to sync only what differs, not the whole dataset.

## Anti-patterns
- **Assuming a CA system**: impossible in practice since network partitions are inevitable.
- **Trusting a single failure report**: mark a node down only with ≥2 independent sources (hence gossip).
- **Unbounded vector clocks**: clock size grows with updates; trim entries to cap it.
- **`W + R ≤ N`**: read/write sets may not overlap → strong consistency not guaranteed.

## Reference Tables

Quorum configurations (N replicas):

| Config | Effect |
|---|---|
| R=1, W=N | Fast reads, slow writes |
| W=1, R=N | Fast writes, slow reads |
| W + R > N | Strong consistency guaranteed |
| N=3, W=2, R=2 | Common balanced default |
| W + R ≤ N | Strong consistency NOT guaranteed |

CAP system types:

| Type | Guarantees | Sacrifices | Example |
|---|---|---|---|
| CP | Consistency + Partition tolerance | Availability | Banking |
| AP | Availability + Partition tolerance | Consistency | Eventual-consistency stores |
| CA | Consistency + Availability | Partition tolerance | Not viable in real systems |

Failure handling:

| Failure | Mechanism |
|---|---|
| Detection | Gossip protocol (heartbeats) |
| Temporary | Sloppy quorum + hinted handoff |
| Permanent | Merkle tree reconciliation |
| Data center outage | Replicate across data centers |

## Worked Example
**Quorum config decision.** With N=3 replicas, choose W=2, R=2. Check strong consistency: W + R = 4 > N = 3 ✓, so any read quorum (2 nodes) overlaps any write quorum (2 nodes) on at least one replica that holds the latest write. A write succeeds after 2 of 3 acks (tolerating 1 slow/down replica); a read waits for 2 of 3 responses and picks the freshest version (resolving via vector clock if siblings appear). If instead a partition isolates one replica, an AP system uses sloppy quorum — the first 2 *healthy* nodes serve the write, and hinted handoff replays it to the recovered node later.

## Key Takeaways
1. Partition the data with consistent hashing; replicate to N nodes (place replicas in distinct data centers).
2. CAP forces a CP-vs-AP choice during partitions; CA is unattainable.
3. Tune N/W/R: `W + R > N` for strong consistency; N=3, W=R=2 is the standard balance.
4. Resolve concurrent writes with vector clocks (ancestor vs. sibling); trim clocks to bound size.
5. Detect failures with gossip; handle temporary failures with sloppy quorum + hinted handoff; reconcile permanent ones with Merkle trees.
6. Write path = commit log → memtable → SSTable; read path uses cache then Bloom filter over SSTables.

## Connects To
- **Ch 5**: consistent hashing is the partitioning and replica-placement mechanism here.
- **Ch 1**: applies replication, sharding, and multi-data-center ideas at full depth.
- **Ch 2**: availability nines and replica sizing inform N/W/R choices.
