# Chapter 23: Distributed Email Service

## Core Idea
Design a Gmail-scale email service (1B users) using HTTP/REST instead of SMTP/POP/IMAP for clients, a custom-leaning NoSQL metadata store partitioned by `user_id`, object storage for attachments, async queues for send/receive/reindex, and Elasticsearch (or an LSM-tree engine) for per-user search.

## Frameworks Introduced
- **Distributed mail server over HTTP**: replace the single-server local-file model with a horizontally scalable service.
  - When to use: modern scale where disk I/O on one server is the bottleneck and HA/reliability are required.
  - How: keep SMTP for server-to-server exchange and IMAP/POP for native clients, but expose a RESTful HTTP API (`POST /v1/messages`, `GET /v1/folders`, `GET /v1/folders/{id}/messages`) for web clients; store metadata, attachments, cache, and search separately.
- **Async send/receive via message queues**: decouple web servers from SMTP workers.
  - When to use: sending/receiving mail and reindexing for search.
  - How (send): web server validates (size, same-domain short-circuit), runs spam check, puts the message on the outgoing queue (attachment referenced from object store); SMTP outgoing workers pull, do spam/virus checks, route to the destination via the MX record; failures go to an error queue and retry with exponential backoff. Monitor queue size for stuck recipients or under-scaled consumers.
- **Per-user partitioning + denormalization**: keep one user's data on one shard and pre-build query-specific tables.
  - When to use: nearly all operations are isolated to a single user; Cassandra forbids filtering on non-partition/clustering keys.
  - How: partition key = `user_id`; denormalize the emails table into separate `read` and `unread` emails tables so read/unread fetch is a direct lookup.

## Key Concepts
- **SMTP / POP / IMAP / HTTPS**: SMTP sends server-to-server; POP downloads and deletes from server; IMAP downloads but keeps on server; HTTPS powers web clients (chosen for flexibility/extensibility).
- **MX record**: DNS record telling a sending server which host accepts mail for a domain.
- **TimeUUID `email_id`**: clustering key that sorts emails by creation time.
- **Conversation threading**: reconstructed by clients from `Message-Id`, `In-Reply-To`, `References` headers.
- **LSM tree (Log-Structured Merge-Tree)**: write-optimized on-disk index — buffer in memory until a threshold, then merge to the next disk layer; used in Cassandra, BigTable, RocksDB.
- **Object store for attachments**: large base64-encoded files (≤25MB typical) go to S3-style storage, referenced by metadata.
- **Real-time push**: WebSockets push new-mail updates, falling back to long-polling for old browsers.
- **IP warm-up**: gradually building sending reputation over 2–6 weeks so mail isn't flagged as spam.

## Mental Models
- Use **HTTP/REST for clients** (not SMTP/IMAP) for flexibility and extensibility, while still speaking SMTP between servers.
- **Trade availability for consistency** on the metadata DB — data loss is unacceptable, so accept brief unavailability during failover/partition (CP choice).
- For **search**, optimize for writes: it's write-heavy (reindex on every mail op) but read-light (users rarely search); Elasticsearch off-the-shelf vs. a custom LSM-tree engine that can *be* the datastore.
- Partition everything by **`user_id`** because operations don't cross users — this makes nearly every component independently scalable.

## Anti-patterns
- **One file per email on a local filesystem**: disk I/O becomes the bottleneck and a single disk/server failure loses data — distribute and replicate.
- **Filtering read/unread by scanning a folder in-memory (Cassandra)**: doesn't scale; denormalize into read/unread tables instead.
- **Reusing the same servers/IPs for marketing and important mail**: drags reputation down so important mail lands in spam — classify and use dedicated IPs.
- **Spinning up a fresh mail server and blasting mail**: lands in spam — warm up the IP slowly and set up SPF/DKIM, feedback loops, fast spammer bans.

## Reference Tables

### Email protocols
| Protocol | Direction | Behavior |
|----------|-----------|----------|
| SMTP | send | server-to-server transfer |
| POP | receive | download then delete from server |
| IMAP | receive | download but keep on server |
| HTTPS | web client | not a mail protocol; used here for REST API |

### Metadata DB options
| Option | Verdict |
|--------|---------|
| Relational | indexes headers/body, but optimized for small chunks |
| Distributed object store | good for backup, can't search / mark-read efficiently |
| NoSQL (BigTable) | what Gmail uses, but not open-sourced |

### Google search vs email search
| | Scope | Sorting | Accuracy |
|--|-------|---------|----------|
| Google | whole internet | by relevance | indexing lags, not instant |
| Email | user's own mailbox | by attribute (time/date) | indexing fast, results accurate |

### Elasticsearch vs custom search engine
| | Elasticsearch | Custom (LSM) |
|--|---------------|--------------|
| Scaling | scales to a point | fine-tuned for email, scales further |
| Ops | separate service to maintain | can be the datastore itself |
| Effort | off-the-shelf | significant engineering |

## Worked Example
**Read/unread denormalization in Cassandra.** Cassandra prohibits filtering on a non-partition/clustering column, so an `is_read` boolean on the emails table can't back an efficient "show unread in this folder" query — the only workaround is fetching the whole folder and filtering in-memory, which breaks at scale. Instead, maintain two tables, `read_emails` and `unread_emails`, both partitioned by `user_id`. Marking a message read moves its row from `unread_emails` to `read_emails`; the unread view becomes a direct partition scan with no in-memory filtering.

## Key Takeaways
1. Use HTTP/REST for web clients while keeping SMTP for server exchange and IMAP/POP for native clients.
2. Partition all data by `user_id` so operations stay single-user and components scale independently.
3. Pick a CP metadata store (BigTable-like) — reliability beats availability when losing email is unacceptable.
4. Store attachments in object storage and reference them; queue send/receive/reindex asynchronously with retries + exponential backoff.
5. Denormalize for query shapes Cassandra can't filter (read vs unread tables); sort emails with a TimeUUID id.
6. Search is write-heavy/read-light: Elasticsearch off-the-shelf or a custom LSM-tree engine optimized for sequential writes.
7. Email deliverability is a domain problem: dedicated IPs, slow warm-up, SPF/DKIM, feedback loops, fast spammer bans.

## Connects To
- **Ch 19**: async send/receive and reindexing run on the distributed message queue with retries.
- **Ch 21**: LSM trees underpin the write-optimized stores used for both ad-data and email search/metadata.
- **Ch 22**: same CP-over-AP choice for critical data and the same per-entity (`user_id`/`hotel_id`) partition-key strategy.
