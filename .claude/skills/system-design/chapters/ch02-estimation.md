# Chapter 2: Back-of-the-envelope Estimation

## Core Idea
Use quick, rough calculations grounded in powers of two, standard latency numbers, and availability targets to sanity-check whether a design can meet its scale requirements — the process matters more than precision.

## Frameworks Introduced
- **Back-of-the-envelope Estimation**: rapid approximate math (per Jeff Dean) to size capacity and performance.
  - When to use: in the high-level design phase, to validate a design against scale constraints.
  - How: (1) write down assumptions, (2) compute QPS and peak QPS, (3) estimate storage / cache / server counts, (4) round aggressively and label every unit.

## Key Concepts
- **QPS (Queries Per Second)**: sustained request rate = total daily ops / 86,400 s.
- **Peak QPS**: spike rate, commonly estimated as ~2× average QPS.
- **Power of two**: data volumes expressed in 2^n (KB=2^10, MB=2^20, GB=2^30, TB=2^40, PB=2^50 bytes).
- **Latency numbers**: standard relative timings for cache/memory/disk/network operations.
- **Availability (nines)**: uptime percentage mapped to allowed downtime per year.
- **SLA (Service Level Agreement)**: provider's availability commitment; cloud providers target 99.9%+.
- **DAU / MAU**: daily / monthly active users — the base for traffic estimation.
- **Storage estimation**: object size × objects/day × retention period.

## Mental Models
- Think "memory is fast, disk is slow" — avoid disk seeks; an SSD random read (~150 µs) dwarfs main memory (~100 ns).
- Compress data before sending over the network — bandwidth and inter-region latency (~150 ms) dominate.
- Round to clean numbers: treat 99,987 / 9.1 as 100,000 / 10 = 10,000.
- Always label units (write "5 MB", not "5") to avoid order-of-magnitude errors.

## Anti-patterns
- **Chasing precision**: exact arithmetic wastes interview time; the magnitude is what matters.
- **Unlabeled numbers**: ambiguous units lead to 1000× mistakes.
- **Hidden assumptions**: failing to state DAU%, object sizes, retention makes results unverifiable.

## Reference Tables

Latency numbers every programmer should know (2020):

| Operation | Latency |
|---|---|
| L1 cache access | 0.5 ns |
| L2 cache access | 7 ns |
| Main memory access | 100 ns |
| SSD random read | 150 µs |
| Round-trip in same data center | 500 µs |
| HDD random seek | 10 ms |
| Inter-region data center round-trip | 150 ms |

Availability (nines) → downtime per year:

| Availability | Downtime / year |
|---|---|
| 99% (two nines) | ~3.65 days |
| 99.9% (three nines) | ~8.8 hours |
| 99.99% (four nines) | ~52 minutes |
| 99.999% (five nines) | ~5.3 minutes |
| 99.9999% (six nines) | ~31.56 seconds |

Powers of two (approximate byte sizes):

| Power | Approx | Name |
|---|---|---|
| 2^10 | ~1 thousand | 1 KB |
| 2^20 | ~1 million | 1 MB |
| 2^30 | ~1 billion | 1 GB |
| 2^40 | ~1 trillion | 1 TB |
| 2^50 | ~1 quadrillion | 1 PB |

## Worked Example
**Twitter QPS and storage.**
Assumptions: 300M MAU, 50% are DAU, 2 tweets/user/day, 10% of tweets carry media, 5-year retention.

QPS:
- DAU = 300M × 50% = 150M
- Tweet QPS = (150M × 2) / 86,400 s ≈ 3,500 QPS
- Peak QPS = 2 × 3,500 ≈ 7,000 QPS

Storage (media):
- Tweet components: `tweet_id` 64 B, `text` 140 B, `media` 1 MB
- Daily media = 150M × 2 × 10% × 1 MB = 30 TB/day
- 5-year media = 30 TB × 365 × 5 ≈ 55 PB

## Key Takeaways
1. Lead with assumptions written down — they make the estimate auditable.
2. Compute QPS first, then derive peak QPS (~2×), storage, cache, and server counts.
3. Memorize the latency table and the nines table; they anchor most estimates.
4. Round aggressively and label every unit.
5. Cloud SLAs aim for 99.9%+; know what downtime that implies.

## Connects To
- **Ch 1**: estimates tell you which scaling step (cache, replicas, shards) is warranted.
- **Ch 3**: estimation is the back-of-the-envelope step inside the high-level design phase.
- **Ch 6**: sizing replicas and quorum (N/W/R) builds on availability reasoning.
