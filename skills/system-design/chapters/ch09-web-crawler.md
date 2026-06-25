# Chapter 9: Design a Web Crawler

## Core Idea
A web crawler traverses the web as a directed graph (pages = nodes, hyperlinks = edges), using BFS from seed URLs through a URL Frontier, while balancing scalability, robustness, politeness, and extensibility.

## Frameworks Introduced
- **URL Frontier with front/back queues**: Separate prioritization from politeness using two queue layers.
  - When to use: large-scale crawling that must respect per-host rate limits while still crawling important pages first.
  - How: **Front queues** (managed by a Prioritizer) rank URLs by importance; **Back queues** (one per host) enforce one-request-per-host politeness via a mapping table and per-host worker threads.
- **The crawl loop (BFS pipeline)**: Seed URLs → URL Frontier → HTML Downloader (+ DNS Resolver) → Content Parser → Content Seen? → URL Extractor → URL Filter → URL Seen? → back to Frontier.
  - When to use: standard search-engine indexing crawl.
  - How: dequeue URL, download, parse, dedup content by hash, extract links, filter, dedup URLs, enqueue new ones.

## Key Concepts
- **Seed URLs**: Starting points chosen to reach as many links as possible, selected by locality or topic.
- **URL Frontier**: FIFO-based store of URLs yet to be downloaded; the heart of prioritization and politeness.
- **BFS**: Breadth-first traversal, preferred because web depth can be extreme (DFS would go too deep).
- **Politeness**: Limiting to one request per host at a time with delays, to avoid overwhelming servers.
- **Content Seen?**: Duplicate-content detection by comparing page hash values.
- **URL Seen?**: Tracks already-visited URLs to avoid re-crawling and loops.
- **robots.txt**: Per-site rules the crawler must respect for which paths may be crawled.
- **Spider trap**: A structure (e.g., infinitely deep URLs) that loops a crawler forever; mitigated with URL length limits.
- **Consistent hashing**: Distributes crawl load evenly across downloader servers.

## Mental Models
- Use **front queues for priority, back queues for politeness** — keep the two concerns separate so important pages get crawled without hammering any single host.
- Use **BFS, not DFS**, because the web's depth is unbounded.
- Use a **DNS cache** because DNS resolution is a hidden latency bottleneck in high-QPS crawling.
- Detect duplicates by **hash comparison** at both the content level (Content Seen?) and URL level (URL Seen?).

## Anti-patterns
- **Ignoring politeness**: bombarding one host with parallel requests gets you blocked and harms the target server.
- **Treating all pages equally**: standard BFS ignores page quality/importance; add a Prioritizer.
- **No spider-trap defense**: infinite URL spaces trap the crawler; cap URL length and filter.
- **Repeated DNS lookups**: synchronous DNS per fetch throttles throughput; cache it.

## Reference Tables

### Component responsibilities
| Component | Responsibility |
|-----------|----------------|
| Seed URLs | Crawl starting points (by locality/topic) |
| URL Frontier | Stores URLs to download; FIFO + priority/politeness |
| HTML Downloader | Fetches pages from frontier URLs |
| DNS Resolver | URL → IP (cached) |
| Content Parser | Validates & parses; discards malformed pages |
| Content Seen? | Hash-based duplicate content detection |
| Content Storage | HTML on disk; popular pages in memory |
| URL Extractor | Pulls new links from parsed pages |
| URL Filter | Excludes blacklisted/erroneous URLs |
| URL Seen? | Dedup visited URLs |

### Scale estimates
| Metric | Value |
|--------|-------|
| Pages/month | 1 billion |
| Avg QPS | 400 pages/sec |
| Peak QPS | 800 pages/sec |
| Retention | 5 years |
| Storage | ~30 PB |

## Worked Example
**URL Frontier politeness mechanism**: A **Queue router** ensures each back queue (b1…bn) holds URLs from only one host; a **Mapping table** maps host → queue; a **Queue selector** assigns each worker thread to one FIFO queue. Worker thread *i* downloads pages sequentially from its single host, inserting a delay between downloads. Combined with **front queues** where a Prioritizer scores URLs and a biased Queue selector samples high-priority queues more often, the system crawls important pages first without violating per-host rate limits.

## Key Takeaways
1. Model the web as a directed graph and traverse with BFS, not DFS.
2. The URL Frontier is the design centerpiece: front queues = priority, back queues = politeness.
3. Politeness (one request per host + delay) is mandatory to avoid bans and being a bad citizen.
4. Dedup at two levels: Content Seen? (page hash) and URL Seen? (visited URLs).
5. Robustness via consistent hashing, error handling, timeouts; extensibility via pluggable content-type modules.

## Connects To
- **Ch 7**: Consistent hashing here echoes ID/data distribution patterns used across distributed systems.
- **Ch 11/12**: Message-queue decoupling and stateless horizontal scaling recur as cross-cutting scaling strategies.
