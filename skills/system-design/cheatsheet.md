# Cheatsheet — Decision Rules & Quick Reference

## Interview time-box (45 min, Ch3)
| Phase | Time | Do |
|---|---|---|
| Scope | 3–10m | clarify reqs, scale, functional + non-functional |
| High-level | 10–15m | box diagram + back-of-envelope |
| Deep dive | 10–25m | bottlenecks, edge cases, trade-offs |
| Wrap-up | 3–5m | failures, monitoring, "with more time…" |

## Estimation constants (Ch2)
| Op | Latency | | Availability | Down/yr |
|---|---|---|---|---|
| Memory ref | 100 ns | | 99% | 3.65 d |
| SSD read | 150 µs | | 99.9% | 8.8 h |
| Disk seek | 10 ms | | 99.99% | 52 min |
| Intra-DC RTT | 500 µs | | 99.999% | 5.3 min |
| Cross-region | 150 ms | | | |
- QPS = DAU × actions/day ÷ 86,400. **Peak ≈ 2× avg.** Read:write often 10:1+.

## Consistency: pick CP or AP (Ch6)
- **Need every read correct** (banking, inventory) → **CP**, quorum `W+R>N`.
- **Need always-on, tolerate stale** (feeds, carts) → **AP**, eventual consistency.
- N=3, W=2, R=2 = strong + tolerant of 1 node down (default).
- W=1 fast writes / R=1 fast reads (weaker). W=N or R=N → that side blocks on any failure.

## Hashing choice
- Fixed node set, simple → modulo. **Nodes change often → consistent hashing + vnodes** (Ch5).

## Rate limiter pick (Ch4)
| Need | Use |
|---|---|
| Allow bursts | Token Bucket |
| Smooth constant rate | Leaking Bucket |
| Simplest, tolerate edge spikes | Fixed Window |
| Exact, memory OK | Sliding Window Log |
| Accurate + cheap | Sliding Window Counter |

## Feed / timeline fanout (Ch11)
- Normal users → **fanout on write** (precompute).
- Celebrity / millions of followers → **fanout on read** (pull). Use **hybrid** in practice.

## Real-time transport (Ch12)
- Server→client push needed → **WebSocket**. Avoid polling/long-polling at scale.

## Nearby / geo search (Ch16)
- Simple, uniform density → **Geohash** (precision 6 ≈ 500m; search cell + 8 neighbors).
- Skewed density → **Quadtree** (≤100 per node). Massive scale at Google → **S2**.

## Queue model (Ch19)
- **Always pull, not push** (consumer-paced, no overwhelm).
- Need order → keep related keys in same **partition**. Durability → ACK=all + ISR.

## Stream aggregation (Ch21)
- Accuracy matters → use **event time + watermark**, not processing time.
- Billing → **exactly-once** (offset dedup + end-of-day **reconciliation**). Never at-most-once for money.

## Concurrency control (Ch22)
- Low contention → **optimistic locking** (version + retry).
- Avoid **pessimistic** / distributed locks at scale (deadlocks). Inventory → DB CHECK constraint + idempotency key.

## Distributed transactions (Ch27)
| Pattern | Use when | Cost |
|---|---|---|
| 2PC | small, same-DC | blocking, coordinator SPOF — avoid at scale |
| TC-C | reservation semantics | app-level try/confirm/cancel |
| Saga | long multi-service flow | compensation logic, eventual |

## Money correctness rules (Ch26, Ch27)
- Idempotency key on every mutating payment call.
- **Never store raw card data** — delegate to PSP.
- Use **double-entry ledger**; reconcile against PSP settlement file daily.
- Deterministic commands only (event sourcing replay).

## Durability vs cost (Ch24)
- Hot, latency-critical → **3× replication**. Cold, cost-sensitive → **erasure coding** (more CPU, less storage).

## Tells & smells
- All data on one server / stateful web tier → can't scale horizontally (Ch1).
- Modulo hashing + node churn → mass cache miss (Ch5).
- Fanout-on-write for a celebrity → write amplification blowup (Ch11).
- Processing-time aggregation → wrong counts under lag (Ch21).
- 2PC in a hot path → lock contention + stalls (Ch27).
- GC pause / network hop in latency-critical loop → tail-latency killer (Ch28).
