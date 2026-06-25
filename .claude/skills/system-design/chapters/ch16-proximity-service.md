# Chapter 16: Proximity Service

## Core Idea
Finding businesses near a point is slow with 2D range scans because a B-tree index only accelerates one dimension; the fix is a geospatial index that collapses 2D coordinates into a sortable 1D key (Geohash, Quadtree, or Google S2) so proximity becomes a prefix/subtree lookup.

## Frameworks Introduced
- **Geospatial indexing (2D to 1D)**: encode latitude/longitude into a single value whose locality is preserved, turning proximity search into key matching.
  - When to use: read-heavy "find within radius" or "k-nearest" queries over geographic data.
  - How: pick a scheme — hash-based (even grid, Geohash) or tree-based (Quadtree, S2, R-tree) — then query by shared prefix (Geohash) or subtree (Quadtree).
- **Geohash radius matching + neighbor search**: choose the geohash length whose grid size matches the search radius, then also query the 8 neighboring cells to fix boundary exclusion.
  - When to use: fixed-radius proximity search where simplicity and easy updates matter.
  - How: look up geohash length from a radius mapping table; compute the user's geohash + its 8 neighbors; fetch business IDs for all 9 cells in parallel; rank by true distance.

## Key Concepts
- **Geohash**: recursive quadrant subdivision (alternating longitude/latitude bits) encoding lat/long into a 12-precision alphanumeric string; longer shared prefix means closer.
- **Quadtree**: in-memory tree recursively splitting space into 4 quadrants until each leaf holds < x businesses (e.g. 100); built per LBS server at startup.
- **Google S2**: maps the sphere to a 1D index along a Hilbert curve; supports min/max level + max cells, ideal for geofencing arbitrary areas.
- **Hilbert curve**: space-filling curve where points close in 1D are close in 2D.
- **Boundary issue**: businesses near a grid edge fall in a neighboring cell; two close points can share no prefix, two far points can share a long one.
- **LBS (Location-Based Service)**: stateless, read-only, read-heavy service answering proximity queries.
- **Geofencing**: defining and querying arbitrary bounded areas (S2's strength).

## Mental Models
- Use Geohash when you need a fixed-radius search, easy implementation, and easy index updates with no tree to rebuild.
- Use Quadtree when distribution is uneven (dense cities, sparse rural) or you need k-nearest, since it adapts grid size to density.
- Use S2 when you need geofencing over arbitrary regions with variable precision (used by Google Maps).
- Cache on geohash, not raw GPS coordinates: GPS is imprecise and shifts as users move, but a geohash cell is stable.

## Anti-patterns
- **2D range-scan SQL (`lat BETWEEN ... AND long BETWEEN ...`)**: scans the table; one-dimensional indexes can't accelerate both axes — use a 1D geospatial key.
- **Even fixed-size grid**: ignores density skew, overloading city grids and wasting rural ones.
- **Ignoring boundary cells**: returns incomplete results for businesses just across a grid edge — always query the 8 neighbors.
- **Sharding the geohash index unnecessarily**: it fits on one server (~GBs); use read replicas, not shards.

## Reference Tables

| Index | Pros | Cons |
|---|---|---|
| Geohash | easy to implement, no tree to build/rebuild, fixed-radius results, easy updates | boundary issues, cannot adapt grid to density |
| Quadtree | k-nearest support, adapts grid to density | harder to implement, update may require rebuilding the tree |
| Google S2 | advanced geofencing, variable precision (min/max level), used in Google Maps | hardest to implement |

| Estimation | Value |
|---|---|
| DAU | 100 million |
| Businesses | 200 million |
| Searches/user/day | 5 |
| Search QPS | (100M × 5) / 86,400 ≈ 5,000 |
| Quadtree build time | a few minutes (n log n) |
| Quadtree leaf cap | ~100 businesses |

| Cache key | Cache value |
|---|---|
| geohash | list of business IDs in that grid |
| business_id | business details (name, address, reviews) |

## Worked Example
A user searches for restaurants within 500 m at lat 37.776720, long -122.416730. The load balancer forwards to the LBS. Using the geohash radius mapping table, 500 m corresponds to geohash length 6. The LBS computes the user's length-6 geohash plus its 8 neighboring geohashes, giving a list of 9 cells `[my_geohash, neighbor1, ..., neighbor8]` — the neighbors prevent boundary exclusion. For each of the 9 cells it queries the Geohash Redis server in parallel to collect candidate business IDs, then fetches full details from the Business Info Redis server, sorts by true distance from the user, and returns the ranked list.

## Key Takeaways
1. Never range-scan 2D coordinates; collapse them to a 1D geospatial key so proximity is prefix/subtree matching.
2. Match geohash length to search radius via a reference table, and always query the 8 neighbor cells to handle boundaries.
3. Choose Geohash for fixed-radius simplicity, Quadtree for density-adaptive k-nearest, S2 for geofencing.
4. The Quadtree is in-memory per server, built at startup (minutes); roll releases incrementally since a building tree can't serve traffic.
5. Cache on geohash (stable) rather than raw GPS (noisy, moving).
6. The geospatial index fits on one server — scale reads with replicas, and shard the business table by business_id.

## Connects To
- **Ch 17 (Nearby Friends)**: same geohash spatial concepts, but locations constantly change — the hard part shifts from indexing to streaming updates.
- **Ch 18 (Google Maps)**: reuses geohashing for tiling/routing-tile lookup over geographic space.
