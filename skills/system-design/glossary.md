# Glossary

**ACK level (0/1/all)** — message-queue producer durability: 0 = fire-forget, 1 = leader only, all = all in-sync replicas (Ch19).
**AP system** — availability + partition tolerance; serves stale data during partitions (Ch06).
**APNS / FCM** — Apple Push Notification Service / Firebase Cloud Messaging; mobile push providers (Ch10).
**Availability (nines)** — uptime %; 99.9% ≈ 8.8h/yr down, 99.99% ≈ 52min/yr (Ch02, Ch06).
**Back-of-envelope estimation** — quick QPS/storage/bandwidth math to size a design (Ch02).
**Base62** — encoding using `[0-9a-zA-Z]`; 62^7 ≈ 3.5T short URLs in 7 chars (Ch08).
**BFS** — breadth-first traversal; preferred over DFS for web crawling (Ch09).
**Bloom filter** — probabilistic set membership; no false negatives, used to skip disk reads (Ch06, Ch08).
**CAP theorem** — pick 2 of Consistency, Availability, Partition tolerance; partition tolerance is mandatory (Ch06).
**CDC (Change Data Capture)** — stream DB changes to sync caches/indexes (Ch22).
**CDN** — edge cache for static/media content (Ch01, Ch14, Ch18).
**Consistent hashing** — ring hashing minimizing key remap on node change (Ch05).
**CP system** — consistency + partition tolerance; rejects writes during partitions (Ch06).
**CQRS** — Command Query Responsibility Segregation; separate write/read models (Ch27).
**Delta sync** — transfer only changed blocks of a file (Ch15).
**Double-entry ledger** — every transaction recorded as balanced debit + credit (Ch26).
**Downsampling** — reduce time-series resolution as data ages (Ch20).
**Erasure coding** — split data into k + m parity fragments; durability at less storage than replication (Ch24).
**Event sourcing** — store immutable events as source of truth; derive state by replay (Ch27, Ch28).
**Event time vs processing time** — when event occurred vs when processed; affects aggregation accuracy (Ch21).
**Exactly-once** — each event affects result once; via dedup + reconciliation (Ch19, Ch21).
**Fanout on write/read** — push to followers at write time vs pull at read time; hybrid for celebrities (Ch11).
**FIX protocol** — Financial Information eXchange; standard trading message protocol (Ch28).
**Geohash** — hierarchical base32 grid encoding of lat/long; longer = more precise (Ch16).
**GOP (Group of Pictures)** — video chunk unit aligned for parallel transcoding (Ch14).
**Gossip protocol** — nodes randomly exchange heartbeats for decentralized failure detection (Ch06).
**Hinted handoff** — temporary node accepts writes for a down node, syncs on recovery (Ch06).
**Idempotency key** — client-supplied key making a retried request safe (Ch22, Ch26, Ch27).
**ISR (in-sync replicas)** — replicas caught up to leader; eligible for ACK=all (Ch19).
**Leaking bucket** — FIFO-queue rate limiter with fixed outflow rate (Ch04).
**LSM tree / SSTable** — write-optimized storage: memtable + sorted on-disk tables (Ch06, Ch23).
**Lambda architecture** — batch + stream layers combined for accuracy + freshness (Ch21).
**Load balancer** — distributes traffic across stateless servers (Ch01).
**Master-slave replication** — writes to master, reads from replicas (Ch01, Ch06).
**Matching engine** — pairs buy/sell orders by price-time priority (Ch28).
**Merkle tree** — hash tree for efficient replica diffing (Ch06).
**Offset** — consumer's position in a partition log (Ch19).
**Optimistic locking** — version-check on write; retry on conflict; no held locks (Ch22).
**Overbooking** — sell >100% capacity expecting cancellations (Ch22).
**Partition (queue)** — ordered shard of a topic enabling parallel consumption (Ch19).
**Pessimistic locking** — `SELECT ... FOR UPDATE`; holds lock; deadlock-prone at scale (Ch22).
**PSP (Payment Service Provider)** — third party that handles card data (Ch26).
**Pull vs push model** — consumer-paced fetch vs broker-pushed delivery; pull avoids overwhelming consumers (Ch19, Ch20).
**Quadtree** — recursive 2D space subdivision balancing density (Ch16).
**Quorum (W+R>N)** — read/write replica counts guaranteeing overlap → strong consistency (Ch06).
**Rate limiter** — caps request rate; token/leaking bucket, fixed/sliding window (Ch04).
**Reconciliation** — end-of-day batch comparison to detect inconsistencies (Ch21, Ch26).
**Redis sorted set** — skip-list-backed sorted structure; O(log n) rank ops (Ch25).
**Saga** — sequence of local transactions with compensations; choreography or orchestration (Ch27).
**Sharding** — horizontal data partition across DBs (Ch01, Ch06, Ch22).
**Skip list** — probabilistic ordered structure backing Redis sorted sets (Ch25).
**Sloppy quorum** — use healthy nodes when preferred ones are down (Ch06).
**Snowflake** — Twitter 64-bit time-ordered ID: timestamp + datacenter + machine + sequence (Ch07).
**Stateless web tier** — servers hold no session state → free horizontal scaling (Ch01).
**Token bucket** — refill-rate rate limiter allowing bursts (Ch04).
**Trie** — prefix tree; autocomplete with cached top-k at nodes (Ch13).
**Tumbling / sliding window** — fixed non-overlapping vs overlapping aggregation windows (Ch21, Ch19).
**TC-C (Try-Confirm-Cancel)** — 2-phase reservation pattern for distributed transactions (Ch27).
**Vector clock** — per-node counters detecting concurrent version conflicts (Ch06).
**Virtual nodes (vnodes)** — multiple ring positions per server for even load (Ch05).
**WAL (write-ahead log)** — append-only log written before applying changes; durability (Ch19, Ch24).
**Watermark** — threshold marking when late events are dropped from a window (Ch21).
**WebSocket** — bidirectional persistent connection for real-time push (Ch12, Ch17).
