# Chapter 27: Digital Wallet

## Core Idea
A digital wallet at 1M TPS needs atomic cross-account transfers plus provable correctness; the chapter evolves from sharded Redis → distributed transactions (2PC / TC-C / saga) → event sourcing (immutable events + deterministic state machine) → Raft-replicated, mmap-accelerated, CQRS, sharded raft groups.

## Frameworks Introduced
- **TC-C (Try-Confirm/Cancel)**: a 2PC variant using two independent local transactions per resource and compensating actions.
  - When to use: distributed money transfer needing parallelism and low latency, database-agnostic.
  - How: Try reserves resources (deduct sender locally now); if all yes → Confirm (credit receiver); if any no → Cancel (refund sender). Always deduct before add.
- **Saga**: ordered sequence of independent local transactions, each with a compensating transaction; on failure, roll back in reverse.
  - When to use: microservice distributed transactions; linear (non-parallel) execution acceptable.
  - How: choreography (services react to events) or orchestration (central coordinator drives order — preferred for wallets).
- **Event sourcing**: store immutable events (state transitions), not current state; replay to reconstruct any historical state.
  - When to use: auditability, reproducibility, proving logic correctness across code changes.
  - How: command (intent, may fail) → deterministic state machine validates → emits events (facts) → events applied to update state; both queued FIFO.

## Key Concepts
- **2PC (two-phase commit)**: coordinator asks all DBs to prepare, then commit if all say yes; locks held until commit (contention), coordinator is a SPOF.
- **Phase status table**: per-shard, atomically-updated record tracking TC-C try/confirm/cancel state for coordinator recovery.
- **Out-of-order flag**: handles a cancel arriving before its try — on later try, the set flag forces failure.
- **Command vs event**: commands are non-deterministic intents (can fail, may do IO); events are immutable facts already applied.
- **Deterministic state machine**: validates commands and applies events with no external IO/randomness, so replay is reproducible.
- **CQRS**: separate read-only state machines serve balance queries from the immutable event list, isolated from the write path.
- **mmap**: maps a disk file into process memory (append-fast, also cached); placing it in `/dev/shm` removes disk access entirely.
- **RocksDB (LSM-tree)**: write-optimized local state store; reads optimized via caching.
- **Snapshot**: periodic state dump (e.g. to HDFS) so replay needn't start from the very beginning.

## Mental Models
- Use **TC-C when latency matters** (parallelizable); use **saga when linear execution is fine** and you want microservice-native rollback.
- **Only the event list needs high reliability** — state and snapshots regenerate from events, but events can't regenerate from commands (commands are non-deterministic). Replicate events via Raft.
- Use **deduct-before-add ordering** so any in-flight inconsistent state is unspendable and recoverable.
- Move from external Kafka/DB to **local append-only files + mmap + RocksDB** to kill network/disk latency, then add Raft for durability.

## Anti-patterns
- **2PC as the default**: lock contention kills throughput and the coordinator is a single point of failure.
- **Regenerating events from commands**: impossible — commands are non-deterministic (IO/randomness).
- **Adding before deducting in TC-C try phase** (or crediting receiver in try): creates spendable phantom funds; only "sender −$1, receiver NOP" is a valid try.
- **Non-deterministic state machine**: breaks replay/reproducibility.
- **Polling for balance updates**: not real-time and overloads query services — push from read state machines instead.

## Reference Tables

2PC vs TC-C:
| | First phase | 2nd phase success | 2nd phase fail |
|---|---|---|---|
| 2PC | txns not committed yet | commit all | cancel all |
| TC-C | txns already committed/canceled locally | execute new txns if needed | reverse committed txn |

TC-C vs Saga:
| | TC-C | Saga |
|---|---|---|
| Compensation | Cancel phase | rollback phase |
| Central coordination | Yes | Yes (orchestration) |
| Execution order | any | linear |
| Parallel execution | Yes | No |
| Sees partial inconsistency | Yes | Yes |
| Logic location | Application | Application |

Per-node TPS vs node count (for 1M TPS, ×2 for two legs):
| Per-node TPS | Nodes |
|---|---|
| 100 | 20,000 |
| 1,000 | 2,000 |
| 10,000 | 200 |

## Worked Example
TC-C transfer A→C of $1 (two independent transactions, never one cross-DB txn):
| Phase | Op | A | C |
|---|---|---|---|
| 1 | Try | −$1 (local txn) | NOP |
| 2 | Confirm | NOP | +$1 (local txn) |
| 2 | Cancel | +$1 (refund) | NOP |
Choice "NOP / +$1" and "−$1 / +$1" as a try are invalid — we can't atomically commit across DBs without 2PC.

Final sharded lifecycle (saga orchestration over raft groups): user sends transfer (`A−1`, `C+1`) to saga coordinator → coordinator writes phase status record → routes `A−1` to partition 1's raft leader → leader validates, converts to event, replicates across raft group → read state machine pushes result back → coordinator records success, sends `C+1` to its partition similarly → records success → informs client.

## Key Takeaways
1. Prefer TC-C (parallel, low-latency) over 2PC (lock contention + SPOF); saga for linear microservice rollback.
2. Always deduct before adding so in-flight states are unspendable.
3. Event sourcing gives auditability + reproducibility; replay immutable events through a deterministic state machine.
4. Only the event list needs replication (Raft) — state/snapshots regenerate; commands can't regenerate events.
5. Use local append-only files + mmap (`/dev/shm`) + RocksDB for performance, snapshots to bound replay cost.
6. Use CQRS with push (not polling) to give users real-time balance updates.

## Connects To
- **Ch26 Payment System**: the ledger/idempotency/reconciliation correctness goals this chapter satisfies with distributed transactions and event sourcing.
- **Ch28 Stock Exchange**: reuses event sourcing, sequencer determinism, mmap/`/dev/shm`, and Raft leader election.
