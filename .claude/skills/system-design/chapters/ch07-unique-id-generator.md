# Chapter 7: Design a Unique ID Generator in Distributed Systems

## Core Idea
Generate unique, time-sortable, 64-bit numeric IDs at >10,000/sec across many machines without a central coordinator — Twitter's Snowflake achieves this by packing a timestamp, machine identity, and a per-millisecond sequence into a single 64-bit integer.

## Frameworks Introduced
- **Snowflake bit-packing**: Encode identity + time + sequence into one 64-bit integer so each node generates IDs independently yet uniquely.
  - When to use: distributed system needing unique, roughly time-ordered, 64-bit numeric IDs at high throughput with no single point of failure.
  - How: lay out 1 sign bit + 41 timestamp bits + 5 datacenter bits + 5 machine bits + 12 sequence bits; sequence increments within the same millisecond and resets to 0 each new millisecond.

## Key Concepts
- **Auto-increment key**: A DB-assigned `+1` primary key; works on one node but does not scale or stay ordered across distributed nodes.
- **Multi-master replication**: Each DB increments by `k` (number of servers) to avoid collisions; breaks ordering and scales poorly when nodes are added/removed.
- **UUID**: A 128-bit ID generated independently per server with no coordination; too large for 64 bits and not time-sortable.
- **Ticket Server**: A single centralized DB handing out incrementing numeric IDs; simple but a single point of failure.
- **Custom epoch**: A chosen start time subtracted from the timestamp to maximize the lifespan of the 41 timestamp bits (Twitter uses `1288834974657` = Nov 04, 2010).
- **Sequence number**: 12-bit counter distinguishing IDs created in the same millisecond on the same machine (up to 4096/ms).
- **NTP (Network Time Protocol)**: Keeps machine clocks synchronized so timestamps stay monotonic and IDs remain ordered.

## Mental Models
- Use **Snowflake** when you need decentralized generation + time ordering; use a **Ticket Server** only for small-scale systems that can tolerate one central node.
- Use **UUID** when you can drop the 64-bit and sortability constraints in exchange for zero coordination.
- Treat the 64 bits as a **budget**: spend more on timestamp for longer lifespan, more on sequence for higher per-ms throughput — tune per use case.

## Anti-patterns
- **DB auto-increment in distributed systems**: doesn't scale across data centers and can't guarantee global uniqueness without coordination.
- **Assuming synchronized clocks**: clock drift breaks time-ordering; mitigate with NTP, but it remains a real-world hazard.
- **Using UUIDs when sortability matters**: random 128-bit values are not time-ordered and waste space against a 64-bit target.

## Reference Tables

### Snowflake 64-bit layout
| Field | Bits | Range | Purpose |
|-------|------|-------|---------|
| Sign | 1 | always 0 | keeps value positive |
| Timestamp | 41 | ~69 years | ms since custom epoch; gives time ordering |
| Datacenter ID | 5 | 2^5 = 32 | up to 32 datacenters |
| Machine ID | 5 | 2^5 = 32 | up to 32 machines per datacenter |
| Sequence | 12 | 2^12 = 4096 | IDs per machine per millisecond |

### Option comparison
| Approach | Numeric | 64-bit | Time-sortable | Coordination | SPOF |
|----------|---------|--------|---------------|--------------|------|
| Multi-master replication | yes | yes | no | DB step config | distributed |
| UUID | no | no (128) | no | none | none |
| Ticket Server | yes | yes | yes | central DB | yes |
| Snowflake | yes | yes | yes | none | none |

## Worked Example
Timestamp 41 bits at millisecond resolution = 2^41 ms ≈ 69 years of IDs from the custom epoch. Per machine throughput = 4096 IDs/ms × 1000 ms = ~4.1 million IDs/sec on a single node — far above the 10,000/sec requirement. With 5+5 identity bits, the scheme supports 32 datacenters × 32 machines = 1024 generators, each producing time-ordered IDs concurrently and without collision.

## Key Takeaways
1. Snowflake's power is packing identity, time, and a counter into 64 bits so nodes never coordinate yet never collide.
2. The 41-bit timestamp as the high-order field is what makes IDs sortable by creation time.
3. Bit allocation is a tunable budget — trade sequence bits for timestamp bits per workload.
4. Reject auto-increment and UUID early by mapping requirements (numeric, 64-bit, sortable, decentralized) against each option.
5. Clock synchronization (NTP) is a hard dependency; flag clock drift as a known risk.

## Connects To
- **Ch 8**: URL Shortener uses a distributed unique ID generator, then Base62-encodes the ID to produce the short URL.
- **Ch 12**: Chat System generates message IDs with a Snowflake-style 64-bit generator (or local per-channel sequences) to order messages.
