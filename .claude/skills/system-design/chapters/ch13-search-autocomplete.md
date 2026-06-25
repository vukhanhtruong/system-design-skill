# Chapter 13: Design A Search Autocomplete System

## Core Idea
Autocomplete (typeahead) returns the top-k most popular queries matching a user's prefix in under 100ms by serving from a precomputed, frequency-annotated **Trie** rather than computing rankings live on every keystroke.

## Frameworks Introduced
- **Two-service split (Data Gathering + Query)**: separate the slow offline path that builds ranking structures from the fast online path that serves them.
  - When to use: any read-heavy system where rankings derive from large historical data but change slowly.
  - How: Data Gathering aggregates query logs into a frequency table and rebuilds the Trie on a schedule; Query Service does prefix lookups against the prebuilt Trie.
- **Prefix-cached Trie**: store the precomputed top-k results at every Trie node so a query is a single node lookup, not a subtree traversal+sort.
  - When to use: read latency dominates and the dataset is updated infrequently (weekly).
  - How: at build time, for each node compute and cache its top-5 descendant queries by frequency; at query time, walk to the prefix node and return its cached list.

## Key Concepts
- **Trie (prefix tree)**: tree where each path from root spells a prefix; nodes store query frequency for ranking.
- **Top-k**: the k (here 5) highest-frequency queries sharing the typed prefix.
- **Frequency table**: aggregated map of query string to occurrence count, the input to Trie construction.
- **Analytics logs**: append-only, unindexed raw record of every query typed; source of truth for aggregation.
- **Aggregators**: jobs that roll up logs into a frequency table; interval is tunable (weekly for general, shorter for Twitter-style trending).
- **Workers**: async servers that rebuild the Trie from the frequency table and persist it.
- **Trie Cache**: distributed in-memory copy of the Trie for fast reads.
- **Trie DB**: persistent store of the serialized Trie — a document store (MongoDB snapshot) or a key-value store (prefix to node data).
- **Shard map manager**: routes a prefix to the server owning that prefix range.

## Mental Models
- Use offline batch builds when the answer changes slowly: rebuilding on every one of billions of daily queries is infeasible and top suggestions barely move.
- Use node-level caching when traversal cost is the bottleneck: trade build-time compute and storage for O(prefix-length) reads.
- Cap the prefix length (~50 chars): users rarely type long queries, so bounding it shrinks the search space at no real cost.
- Push work to the edge: AJAX for lightweight async fetches and browser caching for repeat terms cut server load and latency.

## Anti-patterns
- **Real-time Trie updates on every query**: billions of writes/day make per-query Trie mutation infeasible; batch instead.
- **Traversing the whole subtree at query time**: sorting descendants per keystroke blows the latency budget; precompute and cache top-k per node.
- **Indexing analytics logs**: logs are append-only raw data; indexing them is wasted cost since aggregation reads them sequentially.

## Reference Tables

| Aspect | Value / Choice |
|---|---|
| Results returned | up to 5, sorted by popularity |
| Latency target | < 100 ms |
| Scale | 10M DAU, ~48,000 peak QPS |
| Data growth | ~0.4 GB/day new query data |
| Trie rebuild cadence | weekly (general); shorter for trending |
| Prefix length cap | ~50 chars |

| Trie DB option | Mechanism | Fit |
|---|---|---|
| Document store (MongoDB) | snapshot, serialize, store whole Trie | simple periodic full rebuild |
| Key-value store | prefix to node-data per entry | fine-grained prefix lookups |

## Worked Example
A user types "tw". Query Service walks the Trie root to the node for prefix "tw" (2 hops). That node carries a precomputed cached list of its top-5 descendant queries by frequency (e.g. "twitter", "twitch", "twin", ...). The list is returned directly — no subtree traversal, no live sort. Sharding by prefix range (`a-m`, `n-z`, further split `aa-ag`, `ah-an` to balance skew) means a shard map manager routes "tw" to the server owning the `n-z`/`tw` range. The Trie itself was built last week by a worker from the aggregated frequency table and loaded into the distributed Trie Cache.

## Key Takeaways
1. Split the system into an offline build pipeline and an online read path; never build ranking structures inline with reads.
2. Cache top-k at every Trie node to turn each lookup into O(prefix-length) work.
3. Aggregate query logs on a schedule (weekly default) — top suggestions are stable, so frequent rebuilds add no value.
4. Bound prefix length and lean on AJAX + browser caching to protect the latency budget.
5. Shard by prefix range with a shard map manager, splitting hot ranges to balance load.
6. Delete unwanted suggestions through an async filter layer, giving flexible rule-based removal of harmful results.

## Connects To
- **Ch 16 (Proximity Service)**: same offline-index-build, online-read split with sharding for a read-heavy, slowly-changing dataset.
- **Ch 15 (Google Drive)**: hash-based identity (block hashes there, prefix keys here) plus heavy caching of precomputed structures.
