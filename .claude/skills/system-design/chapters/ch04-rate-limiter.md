# Chapter 4: Design A Rate Limiter

## Core Idea
A rate limiter caps the request rate from a client or service to prevent abuse, control cost, and protect server stability — the design centers on choosing the right limiting algorithm and a fast, shared counter store (Redis) that works in a distributed environment.

## Frameworks Introduced
- **Token Bucket**: a bucket holds up to N tokens, refilled at a fixed rate; each request consumes one token, requests with no token available are dropped.
  - When to use: most common default; when bursts should be allowed up to bucket size.
  - How: parameters = bucket size + refill rate; allow if token present, else reject.
- **Leaking Bucket**: requests enter a FIFO queue and are processed (leak out) at a fixed rate; full queue → drop.
  - When to use: when a stable, smooth outflow rate is required.
  - How: parameters = queue (bucket) size + outflow rate.
- **Fixed Window Counter**: time split into fixed windows; a counter per window, reset each window; reject once limit hit.
  - When to use: simple needs where edge spikes are acceptable.
  - How: increment counter on request; reset at window boundary.
- **Sliding Window Log**: store a timestamp log per client; on each request drop timestamps outside the window and count the rest.
  - When to use: when accuracy is paramount.
  - How: keep timestamps (e.g., Redis sorted set); count within rolling window.
- **Sliding Window Counter**: blends fixed window + sliding log, weighting the previous window's count by overlap.
  - When to use: when you want near-accuracy with low memory.
  - How: estimate = current window count + previous window count × overlap fraction.

## Key Concepts
- **Throttling**: rejecting/delaying requests that exceed the configured rate.
- **Burst**: a short surge of requests above the average rate.
- **Throttle rule**: a configurable policy (limit per client/endpoint/time unit).
- **API gateway middleware**: a service layer that enforces rate limiting before requests reach backends.
- **Race condition**: concurrent counter reads/writes producing incorrect counts in distributed setups.
- **Lua script / sorted set (Redis)**: atomic operations used to fix race conditions on counters.
- **Eventual consistency**: synchronization model for multi-data-center rate-limiter state.

## Mental Models
- Use Token Bucket when bursts up to a cap are fine; use Leaking Bucket when you need a steady drain.
- Think of Fixed Window's flaw as "double-counting at the seam" — two adjacent windows can each fill near the boundary.
- Use a centralized in-memory store (Redis) for counters because rate-limiting is hot-path and must be fast.
- Place the limiter in middleware / an API gateway when using microservices, rather than per-service code.

## Anti-patterns
- **Client-side rate limiting**: unreliable — clients can be tampered with or bypassed.
- **Fixed Window without smoothing**: a burst at window edges can pass nearly 2× the quota.
- **Ignoring race conditions**: naive read-increment-write loses counts under concurrency.
- **Sliding Window Log at scale**: accurate but memory-heavy (a timestamp per request).

## Reference Tables

| Algorithm | Memory | Burst handling | Accuracy | Notes |
|---|---|---|---|---|
| Token Bucket | Efficient | Allows bursts (up to bucket size) | Good | Easy to implement; needs tuning |
| Leaking Bucket | Efficient | Smooths bursts (steady outflow) | Good | Recent requests may be delayed |
| Fixed Window Counter | Efficient | Poor (edge spikes) | Low at edges | Simplest |
| Sliding Window Log | High | Accurate | Highest | Stores all timestamps |
| Sliding Window Counter | Efficient | Handles bursts | Approximate | Good accuracy/memory trade-off |

| Placement | Trade-off |
|---|---|
| Client-side | Unreliable, easily bypassed |
| Server-side | Reliable, full control |
| Middleware / API gateway | Flexible, good fit for microservices |

## Worked Example
**Token Bucket sizing.** Suppose an endpoint should allow 5 requests/second with short bursts up to 10. Configure bucket size = 10, refill rate = 5 tokens/sec. A client idle for 2s accumulates the full 10 tokens, so a 10-request burst passes instantly; the bucket then empties and refills at 5/sec, so sustained throughput settles at 5 req/s. Counters live in Redis; a Lua script does the atomic "check token, decrement" to avoid race conditions across multiple rate-limiter instances.

## Key Takeaways
1. Token Bucket is the most common default; Leaking Bucket when smooth output matters.
2. Prefer server-side or API-gateway placement; never trust client-side limiting.
3. Fixed Window is simplest but leaks at window edges; sliding variants fix this.
4. Store counters in a fast centralized cache (Redis) and make updates atomic.
5. In distributed setups, handle race conditions (locks/Lua/sorted sets) and accept eventual consistency across data centers.
6. Inform throttled clients (e.g., HTTP 429) and monitor to tune rules.

## Connects To
- **Ch 1**: the cache tier and stateless web tier host the limiter's counters.
- **Ch 2**: estimating QPS sets the limits and memory budget for counters.
- **Ch 3**: this chapter follows the 4-step framework (scope → high-level → deep dive).
