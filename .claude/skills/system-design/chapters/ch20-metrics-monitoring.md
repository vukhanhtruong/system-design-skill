# Chapter 20: Metrics Monitoring and Alerting System

## Core Idea
Collect operational metrics (CPU, memory, RPS) as time-series data, buffer them through Kafka, store in a purpose-built time-series database with down-sampling, then query for dashboards and rule-based alerts.

## Frameworks Introduced
- **Metrics collection: pull vs push**: two ways to get metrics from sources into the collector.
  - When to use: pull when you control the targets and want easy debugging/health checks (Prometheus); push for short-lived jobs and firewalled networks (CloudWatch, Graphite). Large orgs support both.
  - How (pull): collector reads scrape config (interval, IPs, timeout/retry) from service discovery (ZooKeeper/etcd) and scrapes a `/metrics` HTTP endpoint. (push): an agent runs beside the service and pushes (can pre-aggregate first).
- **Buffered ingestion pipeline**: place Kafka between collectors and the time-series DB.
  - When to use: to prevent data loss when the DB is down and to decouple collection from processing.
  - How: collectors (in an auto-scaling group) push to Kafka; stream processors (Flink/Storm/Spark) consume and write to the DB; partition Kafka by metric name (then by tags) so consumers aggregate per metric.
- **Down-sampling / retention rollups**: reduce resolution of old data to save disk.
  - When to use: long-retention metrics rarely queried at full resolution (~85% of queries hit the last 26h per Facebook).
  - How: raw for 7d → 1-minute resolution for 30d → 1-hour resolution for 1y; move very old data to cold storage.

## Key Concepts
- **Time-series data**: values with timestamps identified by a metric name + optional tags/labels; written via the line protocol (`CPU.load host=webserver01,region=us-west <ts> <value>`).
- **Label cardinality**: number of unique label values; must be kept low because the TSDB indexes each label.
- **Consistent hash ring**: positions collectors and servers so each server's metrics are scraped by exactly one collector (avoids double-collection).
- **Service discovery**: holds the rules of when/where to collect (interval, IPs, timeout); collectors poll it or subscribe to change events.
- **Double-delta encoding**: store timestamp deltas instead of full timestamps to compress data.
- **Push gateway**: a buffer that lets short-lived jobs work with a pull model.
- **Alert rule (YAML)**: condition like `expr: up == 0`, `for: 5m` that the alert manager evaluates against the query service.
- **Alert manager**: filters/merges/deduplicates alerts, enforces access control, retries (at-least-once), publishes to Kafka for alert consumers.

## Mental Models
- Use a **purpose-built TSDB** (InfluxDB, Prometheus) — in-memory cache + on-disk storage — not a general-purpose RDBMS or NoSQL; devising a scalable time-series schema by hand is hard.
- Aggregate **where the tradeoff fits**: agent (cheap, simple counters), pipeline (less write volume but loses raw precision), or query-side (no loss but slow queries).
- Use **fire-and-forget** collection — occasional metric loss is acceptable, so don't over-engineer delivery guarantees.
- Prefer **off-the-shelf** for alerting and visualization (Grafana) — hard to justify building these in-house.

## Anti-patterns
- **High-cardinality labels**: explodes the TSDB index and kills performance.
- **Pull across firewalls/multi-DC without push**: every `/metrics` endpoint must be reachable, requiring elaborate networking — push wins here.
- **Writing collectors straight to the TSDB**: a DB outage loses data with no buffer — insert Kafka.
- **Multiple collectors with no coordination**: two collectors scrape the same target twice — use a consistent hash ring.

## Reference Tables

### Push vs Pull (metrics collection)
| Aspect | Pull | Push |
|--------|------|------|
| Debugging | scrape `/metrics` anytime, even from laptop (wins) | missing data may just be network issue |
| Health check | no response = server down (wins) | can't distinguish down from network |
| Short-lived jobs | job may end before scrape (use push gateway) | agent pushes immediately (wins) |
| Firewall / multi-DC | all endpoints must be reachable | LB + auto-scaling receives from anywhere (wins) |
| Transport | typically TCP | typically UDP → lower latency |
| Authenticity | targets pre-configured → trusted | any client can push (whitelist/auth) |

### Aggregation placement
| Where | Pro | Con |
|-------|-----|-----|
| Collection agent | simple, cheap | only trivial logic (e.g. 1-min counter) |
| Ingestion pipeline (Flink) | lower write volume | loses raw data precision |
| Query side | no data loss | slow queries (lots of processing) |

## Worked Example
**Down-sampling 10s → 30s.** A `cpu` series for `host-a` at 10-second resolution holds values 10, 16, 20 (in window 19:00:00) and 30, 20, 30 (in window 19:00:30). The rollup job averages each 30-second window, producing two rows: `19:00:00 → 19` and `19:00:30 → 25`. Six rows become two, shrinking storage while preserving the trend for old data.

## Key Takeaways
1. Model metrics as time-series (name + tags + timestamped values) and store them in a dedicated TSDB.
2. Choose pull vs push by context (debuggability/health-check favor pull; short-lived jobs/firewalls favor push); big orgs run both.
3. Put Kafka between collectors and DB to absorb spikes and survive DB downtime.
4. Apply retention rollups (7d raw → 30d/1m → 1y/1h) plus cold storage, exploiting that most queries hit recent data.
5. Keep label cardinality low or the index suffers.
6. Don't build alerting/visualization from scratch — use rule-based alert managers and Grafana.

## Connects To
- **Ch 19**: the ingestion buffer is exactly the distributed message queue (Kafka partitions/consumer groups).
- **Ch 21**: shares the stream-processing + Kafka aggregation pattern and the aggregate-placement tradeoff.
