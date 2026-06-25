# Chapter 1: Scale From Zero To Millions Of Users

## Core Idea
Scaling is an iterative journey: start with one server, then incrementally add tiers (DB separation, load balancers, replication, caching, CDN, sharding) as load grows — each step removing a specific bottleneck or single point of failure.

## Frameworks Introduced
- **Incremental Scaling Path**: single server → separate DB → load balancer + horizontal web tier → DB replication → cache + CDN → stateless web tier → multi-data-center → message queues → DB sharding.
  - When to use: as a default mental walkthrough whenever asked "how would you scale this?"
  - How: identify the current bottleneck (CPU, DB reads, single point of failure, latency), apply the next applicable step, re-evaluate.
- **Master-Slave Replication**: master takes all writes; slaves serve reads (read replicas typically outnumber masters since reads >> writes).
  - When to use: read-heavy workloads needing higher read throughput and availability.
  - How: route writes to master, reads to slaves; on slave failure reroute reads; on master failure promote a slave and run recovery scripts.
- **Sharding (horizontal DB scaling)**: split data across shards by a sharding key (e.g., `user_id`), each shard sharing schema but holding unique data.
  - When to use: when a single DB server can no longer hold or serve the data.
  - How: choose a sharding key that distributes data evenly; map key → shard; handle resharding, hotspots, and cross-shard joins.

## Key Concepts
- **Vertical scaling (scale up)**: add CPU/RAM to one server; simple but capped by hardware and has no redundancy.
- **Horizontal scaling (scale out)**: add more servers behind a load balancer; suited to large scale.
- **Load balancer**: distributes traffic across servers, providing redundancy and easy capacity addition.
- **Cache**: in-memory store of frequently read, infrequently changed data, sitting in front of the DB.
- **CDN**: geographically distributed servers caching static assets (images, CSS, JS) near users.
- **Stateless web tier**: web servers hold no session state; session data lives in a shared store (NoSQL/Redis), enabling auto-scaling.
- **Message queue**: durable buffer for asynchronous producer→consumer communication; decouples components.
- **Resharding**: redistributing data when a shard fills up or distribution becomes uneven.
- **Celebrity (hotspot) problem**: one shard overwhelmed by access to a popular key; mitigated by dedicating a shard.
- **Denormalization**: duplicating data so queries hit a single table, avoiding cross-shard joins.

## Mental Models
- Think of each scaling step as removing one bottleneck — don't add a tier until a problem demands it.
- Use a cache when data is read frequently but modified infrequently.
- Use a message queue when you want to decouple a slow/spiky workload from the request path.
- Think "stateless" first: pushing state out of web servers is the prerequisite for painless horizontal scaling.

## Anti-patterns
- **Keeping session state on web servers**: breaks horizontal scaling and auto-scaling because requests must stick to one server.
- **Relying on vertical scaling alone**: hits a hardware ceiling and provides no failover (single point of failure).
- **No expiration policy on cache**: stale data lingers in memory permanently.
- **Cross-shard joins**: become very expensive after sharding; denormalize instead.
- **Poor sharding key choice**: causes uneven distribution and hotspots.

## Reference Tables

| Concern | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Mechanism | Bigger machine (CPU/RAM) | More machines |
| Ceiling | Hardware limit | Effectively unbounded |
| Redundancy | None (SPOF) | Yes (failover) |
| Complexity | Low | Higher (LB, sync) |

| Cache consideration | Guideline |
|---|---|
| Use case | Read-heavy, write-light data |
| Expiration | Set TTL — not too long, not too short |
| Consistency | DB and cache not in one transaction → can drift |
| SPOF | Use multiple cache servers across data centers |
| Eviction | LRU is the most common policy |

| NoSQL fits when... |
|---|
| Need super-low latency |
| Data unstructured / no relations |
| Only serialize/deserialize (JSON, XML, YAML) |
| Must store massive data volume |

## Worked Example
Scaling a web app: Start with one server running app + DB + cache. Traffic grows → move DB to its own server (independent scaling of web vs data tiers). More users → add a load balancer and a second web server for redundancy. Reads spike → add master-slave replication so slaves absorb reads. Latency complaints → add a cache for hot DB queries and a CDN for static assets. To enable auto-scaling → move session data to a shared store, making the web tier stateless. Global users → deploy a second data center with GeoDNS routing and cross-DC replication. Spiky background work → introduce a message queue. DB outgrows one box → shard by `user_id`. At each step, only one bottleneck is addressed.

## Key Takeaways
1. Keep the web tier stateless — it unlocks horizontal and auto-scaling.
2. Build redundancy at every tier to eliminate single points of failure.
3. Use caching and CDNs to cut latency and offload the database.
4. Scale the data tier with sharding once a single server can't cope.
5. Decouple components (message queues) for flexibility and resilience.
6. Prefer horizontal scaling over vertical for large systems.

## Connects To
- **Ch 2**: estimating QPS/storage tells you when each scaling step is needed.
- **Ch 5**: consistent hashing solves the resharding problem named here.
- **Ch 6**: a distributed key-value store applies sharding, replication, and consistency at depth.
