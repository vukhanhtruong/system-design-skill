# Chapter 28: Stock Exchange

## Core Idea
An electronic exchange must match buyers and sellers with microsecond latency and deterministic, replayable ordering; it achieves this by running everything on one big server communicating via mmap, a sequencer stamping every order/fill, an O(1) order book, and event sourcing with Raft for high availability.

## Frameworks Introduced
- **Matching engine (cross engine) with sequencer**: maintains a per-symbol order book and matches orders deterministically.
  - When to use: the critical-path core of any exchange.
  - How: sequencer stamps each inbound order and outbound fill with a sequence ID → matching engine matches by FIFO at each price level → emits two fills (buy + sell) per match.
- **O(1) order book (doubly-linked list + maps)**: structure for fast place/match/cancel.
  - When to use: hot in-memory book on the critical path.
  - How: place = append to list tail O(1); match = remove from head O(1); cancel = `orderMap` lookup O(1) + unlink via prev-pointer O(1).
- **Single-server + mmap event bus**: collapse network/disk latency by co-locating processes and communicating through a shared file.
  - When to use: pushing from tens of ms to tens of µs.
  - How: processes talk via mmap (UNIX syscall mapping a file to memory); put the file in `/dev/shm` so there's no disk access; run a CPU-pinned application loop (no context switch, no lock contention).

## Key Concepts
- **Limit order**: buy/sell at a fixed price; may not match immediately or only partially. **Market order**: no price, executes at current market immediately (design supports limit only).
- **Bid / Ask**: highest price a buyer will pay / lowest a seller will accept.
- **L1/L2/L3 market data**: best bid-ask + qty / multiple price levels / levels with queued quantity per level.
- **FIX protocol**: tag-value securities-transaction message format used across vendors.
- **Sequencer**: single writer stamping sequence IDs for fairness, fast replay, and exactly-once.
- **Fill (execution)**: outbound matched result; one match generates two fills (buy side and sell side).
- **Candlestick**: open/close/high/low + volume over an interval, built by the market data publisher.
- **Ring buffer**: fixed-size, pre-allocated, lock-free circular queue (with padding so the sequence number isn't in a shared cache line).
- **Colocation**: brokers rent servers in the exchange data center to slash latency.
- **Functional vs latency determinism**: sequencer guarantees same outcome regardless of wall-clock time; latency determinism is tracked via p99/p99.99 (GC pauses cause spikes).

## Mental Models
- **Strip the critical path of everything non-essential** — even logging — to minimize latency; non-critical flows (market data, reporting) get separate, looser latency budgets.
- Use **event sourcing (store immutable transitions, not current state)** so the system is replayable and deterministic — package the order manager as a library each component holds to avoid extra calls.
- Use **multicast over reliable UDP** for market data so all subscribers receive it simultaneously (otherwise early receivers gain an unfair, manipulable edge).
- Use **leader-only outbound publishing**: stateful replicas process inbound events but only the leader emits outbound; heartbeats detect failure, Raft elects a new leader.

## Anti-patterns
- **Microservices over the network for the critical path**: network hops + sequencer disk usage cap you at tens of ms; you want tens of µs.
- **Logging/extra work on the critical path**: removed entirely for latency.
- **Locks/shared threads on the hot loop**: causes contention; use a CPU-pinned single application loop.
- **Non-cacheable URLs for public data** (`/data?from=123&to=456`): harder to defend against DDoS than cacheable `/data/recent`.

## Reference Tables

Three exchange flows:
| Flow | On critical path? | Priority |
|---|---|---|
| Trading (gateway→order mgr→matching engine) | Yes | Lowest latency |
| Market data (executions→publisher→data service) | No | Timeliness/fairness |
| Reporting (orders/executions→DB) | No | Accuracy/compliance |

Order book op complexity (doubly-linked list + maps):
| Operation | Complexity | Mechanism |
|---|---|---|
| Place | O(1) | append to tail |
| Match | O(1) | remove from head |
| Cancel | O(1) | orderMap lookup + prev-pointer unlink |

Data transport: Unicast (1→1), Broadcast (1→subnet), Multicast (1→hosts across subnets — used for fair market data).

## Worked Example
Order book structures and matching:
```
class PriceLevel { Price limitPrice; long totalVolume; List<Order> orders; }
class Book<Side> { Side side; Map<Price, PriceLevel> limitMap; }
class OrderBook { Book<Buy> buyBook; Book<Sell> sellBook;
                  PriceLevel bestBid; PriceLevel bestOffer; Map<OrderID,Order> orderMap; }
```
`handleOrder` first rejects if `sequenceId != nextSequence` (OUT_OF_ORDER) and validates the order. A NEW buy matches against `sellBook`; FIFO `match` iterates orders at the price level while `leavesQuantity > 0`, takes `min(resting qty, order qty)`, increments matched, removes the filled resting order, and `generateMatchedFill()`. A CANCEL fails if the order isn't in `orderMap` (already matched), else unlinks it and sets status CANCELED.

## Key Takeaways
1. Put the critical path on one server, communicate via mmap in `/dev/shm`, and pin a single application loop to a CPU — tens of µs, not ms.
2. The sequencer makes matching deterministic and replayable (fairness + exactly-once + fast recovery).
3. Use a doubly-linked-list + maps order book for O(1) place/match/cancel, FIFO matching per price level.
4. Event sourcing stores immutable transitions; replicate the event store with Raft, leader-only outbound publishing.
5. Distribute market data via multicast over reliable UDP for fairness.
6. Separate critical (trading) from non-critical (market data, reporting) flows with different latency budgets.

## Connects To
- **Ch27 Digital Wallet**: shares event sourcing, deterministic state machines, mmap/`/dev/shm`, snapshots, and Raft replication.
- **Ch26 Payment System**: exactly-once and idempotency goals, achieved here via the sequencer.
