# Chapter 5: Design Consistent Hashing

## Core Idea
Consistent hashing maps both keys and servers onto a hash ring so that adding or removing a server remaps only a small fraction of keys (≈ k/n) instead of nearly all of them — enabling smooth horizontal scaling.

## Frameworks Introduced
- **Consistent Hashing**: hash keys and servers onto a ring of `0 … 2^160−1` (e.g., SHA-1); a key belongs to the first server found going clockwise from the key's position.
  - When to use: distributing keys/requests across a server pool that grows and shrinks (caches, distributed stores, load balancers).
  - How: (1) hash each server (by IP/name) onto the ring; (2) hash each key onto the ring; (3) walk clockwise to find the owning server; (4) on add/remove, only keys in the affected arc move.
- **Virtual Nodes**: represent each physical server by many points on the ring instead of one.
  - When to use: to fix uneven partition sizes and non-uniform key distribution in the basic scheme.
  - How: place V virtual nodes per server; more virtual nodes → smaller standard deviation → more balanced load. Node count can be made proportional to server capacity (heterogeneity).

## Key Concepts
- **Rehashing problem**: with `hash(key) % N`, changing N remaps most keys, causing mass cache misses.
- **Hash ring**: the hash output space wrapped end-to-end into a circle.
- **Server lookup**: clockwise traversal from a key's position to the next server.
- **Affected range**: the arc of keys that must be redistributed when a server is added/removed.
- **Virtual node**: one of several ring positions assigned to a single physical server.
- **Hotspot**: a server overloaded by uneven key distribution; reduced via virtual nodes.
- **Standard deviation (of load)**: shrinks as virtual node count rises, indicating more balanced distribution.

## Mental Models
- Think of the ring as "each key goes to the next server clockwise" — adding a server steals only the slice between it and its predecessor.
- Use virtual nodes when one-point-per-server gives lopsided arcs; more points = smoother load.
- Trade-off: more virtual nodes → better balance but more metadata/memory to track positions.

## Anti-patterns
- **Modulo hashing for a dynamic pool**: `hash(key) % N` causes near-total remapping on resize.
- **One ring position per server**: leads to uneven partitions and hotspots.
- **Too few virtual nodes**: distribution stays skewed; too many wastes memory.

## Reference Tables

| Approach | Keys remapped on resize | Load balance | Cost |
|---|---|---|---|
| `hash(key) % N` | ~all keys | Even (when N fixed) | Cheap but fragile |
| Consistent hashing (basic) | Only affected arc (~k/n) | Can be uneven | Low |
| Consistent hashing + virtual nodes | Only affected arc | Balanced (↑ vnodes ↓ stddev) | More metadata |

Affected-range rules:

| Event | Affected keys |
|---|---|
| Add server s4 | Keys between s4 and its counter-clockwise predecessor (s3) move to s4 |
| Remove server s1 | Keys between s1 and its predecessor (s0) move to the next clockwise server |

## Worked Example
**Adding a server to the ring.** Servers s0, s1, s2, s3 sit on the ring. A new server s4 is inserted. Walk counter-clockwise from s4 until the previous server (s3) is found: only the keys located in the arc between s3 and s4 are reassigned from their old owner to s4. Every other key stays put — no global rehash. Symmetrically, removing s1 reassigns only the arc between s1 and its predecessor s0 to the next clockwise server. This is why consistent hashing remaps ≈ k/n keys instead of nearly all of them.

## Key Takeaways
1. Replace `hash(key) % N` with a hash ring to avoid mass remapping on resize.
2. On add/remove, only the keys in one arc move (≈ k/n), minimizing cache misses.
3. Use virtual nodes to balance load and reduce hotspots.
4. More virtual nodes → smaller load variance, at the cost of more metadata.
5. Make virtual-node count proportional to capacity to support heterogeneous servers.

## Connects To
- **Ch 1**: directly solves the resharding problem raised in DB sharding.
- **Ch 6**: a key-value store partitions and replicates data on a consistent-hashing ring.
