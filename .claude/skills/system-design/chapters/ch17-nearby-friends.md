# Chapter 17: Nearby Friends

## Core Idea
Unlike proximity search over static businesses, friend locations change constantly, so the system is built around a real-time fan-out: persistent WebSocket connections push location updates through a Redis pub/sub channel per user to only the friends within the configured radius.

## Frameworks Introduced
- **Shared-backend fan-out via WebSocket + Redis pub/sub**: instead of peer-to-peer, route every location update through stateful WebSocket servers and a per-user pub/sub channel.
  - When to use: real-time location/event sharing among a known social graph on flaky mobile connections.
  - How: each user has a Redis pub/sub channel; a user's WebSocket server publishes their updates to that channel; WebSocket servers handling that user's online friends subscribe and forward to clients within radius.
- **Pre-allocated channels + consistent hashing**: provision pub/sub channels for all feature users up front and distribute them across the Redis cluster with consistent hashing.
  - When to use: large channel counts where unused channels cost nothing in memory but resubscription churn is costly during scaling.
  - How: pre-create all channels (idle channels use no memory); record channel-to-server mapping in service discovery (ZooKeeper/etcd); use consistent hashing so adding/removing nodes moves minimal channels.

## Key Concepts
- **WebSocket server**: stateful server holding persistent client connections; saves location to history DB + cache, publishes to the user's channel, and forwards inbound updates to clients within radius.
- **Redis location cache**: most-recent location per active user with a TTL; expiry means the user is inactive and is removed.
- **Redis pub/sub**: lightweight message bus, one channel per user, that broadcasts a location update to all subscribed WebSocket servers.
- **Location history DB**: write-optimized store (Cassandra) of all location data for analytics/ML.
- **Service discovery (ZooKeeper/etcd)**: tracks which Redis nodes are alive and the channel-to-server hash ring.
- **Client initialization**: on connect, fetch friends, subscribe to their channels, fetch their cached locations, forward to client.
- **Draining**: marking a WebSocket server in the LB so no new connections arrive before teardown, allowing graceful shutdown.
- **Geohash channels**: pool of pub/sub channels keyed by geohash to support a "random nearby person" feature.

## Mental Models
- Use a shared backend fan-out, not P2P: mobile connections are flaky and power-constrained, so a server mesh is the practical fan-out point.
- Use TTL-based liveness: a cache entry's expiry is itself the "user went inactive" signal — no separate presence tracking.
- Pre-allocate idle channels because empty pub/sub channels cost no memory, eliminating bring-up coordination when users come online.
- Use consistent hashing for the Redis cluster so scaling moves the fewest channels and minimizes resubscription storms.

## Anti-patterns
- **Peer-to-peer location sharing on mobile**: impractical given flaky connections and battery limits.
- **Bringing up channels on demand when users connect**: forces coordination/notification to active servers; pre-allocate instead.
- **Hard-killing WebSocket servers during scale-down**: drops live connections; mark "draining" in the LB first.
- **Naive (non-consistent) hashing of channels**: rebalancing reshuffles nearly all channels, causing mass resubscription and missed updates.

## Reference Tables

| Estimation | Value |
|---|---|
| Total users | 1 billion (10% use feature) |
| Daily feature users | 100 million; 10% concurrent ≈ 10 million |
| "Nearby" radius | 5 miles (configurable) |
| Location refresh interval | 30 s |
| Location update QPS | 10M / 30 ≈ 334,000/s |
| Avg friends/user | 400; ~10% online ≈ 40 updates to forward each |
| Inactive timeout | 10 min (via cache TTL) |

| Redis pub/sub scaling | Value |
|---|---|
| Memory for all channels | ~200 GB (e.g. 2 servers × 100 GB) |
| Update push load | ~14 million pushes/sec |
| Per-server push capacity | ~100,000/sec |
| Servers needed for load | ≥ 140 (CPU-bound, distributed cluster) |

| Data | Store | Why |
|---|---|---|
| Current location | Redis cache | needs TTL eviction, only current location matters |
| Location history | Cassandra | write-heavy |

## Worked Example
A user moves and their mobile client sends a location update every 30 s. The load balancer routes it to that user's WebSocket server over its persistent connection. The server (1) writes the point to the Cassandra location history DB, (2) updates the Redis location cache and keeps it in-memory for distance math, then (3) publishes the location to the user's Redis pub/sub channel. Redis broadcasts to every WebSocket server subscribed to that channel — i.e. servers holding the user's ~40 online friends. Each subscribing server computes the distance to its connected friend and forwards the update only if within the 5-mile threshold. The pub/sub layer needs ~140 Redis servers (14M pushes/s ÷ 100k each), distributed with consistent hashing and tracked in ZooKeeper.

## Key Takeaways
1. The defining constraint is constant location change — design around real-time fan-out, not a static spatial index.
2. Fan out through stateful WebSocket servers + per-user Redis pub/sub channels rather than P2P.
3. Use cache TTL as the liveness signal: expiry equals inactive, no separate presence service.
4. Pre-allocate all channels (idle ones are free) and distribute with consistent hashing to minimize resubscription churn.
5. Split storage: Redis (TTL) for current location, Cassandra for write-heavy history.
6. The pub/sub tier is CPU-bound at ~14M pushes/s, needing ~140 distributed Redis servers with ZooKeeper/etcd service discovery.

## Connects To
- **Ch 16 (Proximity Service)**: shares geohash spatial concepts (reused for the random-nearby-person feature) but inverts the static-vs-dynamic location assumption.
- **Ch 18 (Google Maps)**: both batch/stream frequent mobile location updates into write-heavy stores (Cassandra) and weigh WebSocket vs alternatives for push.
