# Chapter 25: Real-time Gaming Leaderboard

## Core Idea
A real-time leaderboard needs O(log N) score updates and rank queries at scale; the Redis sorted set (hash map + skip list) delivers exactly that, where a relational DB would require expensive table scans or correlated subqueries.

## Frameworks Introduced
- **Redis sorted set for ranking**: store the leaderboard as a sorted set keyed per tournament (e.g. `leaderboard_feb_2021`); members are user IDs scored by points.
  - When to use: real-time top-K and individual-rank queries over millions of users.
  - How: `ZINCRBY` on a win, `ZREVRANGE 0 9` for top 10, `ZREVRANK` for a user's rank, `ZRANGE`/`ZREVRANGE` around a rank for neighbors.
- **Sharding choice (range vs hash partitioning)**: when one Redis node can't hold the data/QPS.
  - When to use: range partitioning (by score) when you must compute exact rank; Redis Cluster hash partitioning when you only need scattered top-K.
  - How: range partition keeps shards score-ordered so rank = local rank + O(1) counts of higher shards; hash partitioning forces scatter-gather for top-K and makes exact rank hard. Author prefers fixed/range partitions.

## Key Concepts
- **Sorted set**: a Redis structure kept sorted by score, internally a hash map (user→score) plus a skip list (score→users ordered).
- **Skip list**: a sorted linked list with multi-level express indexes enabling O(log N) search (e.g. 64 nodes: 11 hops vs 62 in a plain list).
- **ZADD / ZINCRBY**: insert-or-update score / increment score, both O(log N).
- **ZREVRANGE / ZRANGE**: fetch a rank range descending/ascending, O(log N + M) where M is result size.
- **ZREVRANK / ZRANK**: fetch a user's position descending/ascending, O(log N).
- **Write sharding (NoSQL)**: append `user_id % num_partitions` to the partition key to spread hot "current month" writes.
- **Scatter-gather**: query every shard for partial results and merge in the application; cost grows with partition count.
- **Percentile fallback**: when exact rank is infeasible at scale, a cron job computes score-distribution percentiles to show "you're in the top X%."

## Mental Models
- Use **Redis sorted set** when you need real-time rank; use a **relational DB** only at trivial scale (it needs an O(N) correlated subquery to compute rank).
- Use **range partitioning** when exact rank matters; use **hash partitioning (Redis Cluster)** only when top-K alone suffices.
- Use **MySQL as the durable source of truth** behind Redis so the leaderboard can be reconstructed from WAL entries after a Redis outage.

## Anti-patterns
- **Computing rank with a correlated subquery** (`SELECT COUNT(*) WHERE score >= ...`): full scan, doesn't scale.
- **A new physical table per month**: just add a `month` column (or per-month sorted-set key); maintaining tables is needless overhead.
- **Clients updating their own score directly**: man-in-the-middle/proxy lets players forge scores — only game servers may write.
- **Hash partitioning when exact rank is required**: there's no straightforward way to compute global rank.

## Reference Tables

Redis sorted-set operations:
| Op | Purpose | Complexity |
|---|---|---|
| ZADD | insert/update score | O(log N) |
| ZINCRBY | increment score (starts at 0 if new) | O(log N) |
| ZREVRANGE | top-K / range descending | O(log N + M) |
| ZRANK / ZREVRANK | a user's rank | O(log N) |

Partitioning tradeoffs:
| | Range (by score) | Hash (Redis Cluster) |
|---|---|---|
| Top-K | query top shard | scatter-gather all shards |
| Exact rank | local + O(1) higher counts | hard / not straightforward |
| Latency w/ many shards | better | degrades |

## Worked Example
Player "mary1934" wins a match:
```
ZINCRBY leaderboard_feb_2021 1 'mary1934'
```
Fetch top 10:
```
ZREVRANGE leaderboard_feb_2021 0 9 WITHSCORES
→ [(user2,score2),(user1,score1),...]
```
Show neighbors around a user: first get position via `ZREVRANK leaderboard_feb_2021 mary1934` (say 361), then
```
ZREVRANGE leaderboard_feb_2021 357 365
```
Storage sizing: 25M MAU × (24-byte ID + score) ≈ 650MB; even doubled for skip-list overhead it fits a single Redis node. 2500 peak updates/sec is well within one Redis instance.

## Key Takeaways
1. Reach for a Redis sorted set for any real-time ranking problem — O(log N) updates and ranks.
2. Only game servers write scores; client-direct updates are forgeable.
3. Shard by range when exact rank is required; hash partitioning kills rank queries.
4. Keep MySQL as durable backing store + reconstruction source after Redis failure.
5. At extreme scale, fall back to percentile buckets instead of exact rank.

## Connects To
- **Ch27 Digital Wallet**: Redis in-memory sharding + reconstruction from a durable log mirrors the wallet's event replay.
- **Ch15 (rate limiter family)**: same Redis-as-fast-counter pattern.
