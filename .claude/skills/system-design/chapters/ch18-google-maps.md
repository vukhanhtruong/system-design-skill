# Chapter 18: Design Google Maps

## Core Idea
Maps at planetary scale rests on tiling everything spatial: map rendering serves precomputed 256x256 image/vector tiles from CDN by geohash, and navigation runs A* over hierarchical "routing tiles" rather than one global road graph — so only the relevant tiles are ever loaded.

## Frameworks Introduced
- **Hierarchical routing tiles + A***: subdivide the world road graph into small interconnected tiles at multiple detail levels; pathfind by stitching tiles as the algorithm traverses.
  - When to use: shortest-path over a graph too large to fit/process whole.
  - How: offline pipeline turns raw road data into graph routing tiles in S3; the shortest-path service derives geohashes from source/destination, loads those tiles, and runs A*, using coarser tiles for long-haul segments and detailed tiles near endpoints.
- **Geohash-addressed static map tiles on CDN**: serve map tiles as static assets keyed by geohash + zoom level from the nearest CDN PoP.
  - When to use: serving petabytes of read-heavy precomputed imagery globally.
  - How: client (or a small API) computes the tile's geohash/zoom; fetch the static tile from the closest CDN point-of-presence; number of tiles quadruples per zoom level.

## Key Concepts
- **Map projection**: translating 3D sphere points to a 2D plane; Google uses Web Mercator (modified Mercator).
- **Geocoding**: address to lat/long (reverse geocoding is the inverse), often via interpolation over GIS street-network data.
- **Geohashing**: recursive 4-quadrant subdivision encoding a geographic area into a string; addresses tiles.
- **Map tile**: a 256x256 piece of the map at a given zoom; world = one tile at lowest zoom, quadruples each level up.
- **Routing tile**: graph fragment (intersections = nodes, roads = edges) holding references to neighbor tiles; comes in multiple detail levels.
- **A***: heuristic shortest-path algorithm (a variation of Dijkstra) run over stitched routing tiles.
- **ETA service**: ML-based travel-time prediction from traffic data, called by the route planner.
- **Ranker service**: orders candidate routes by user filters (avoid tolls/freeways).
- **Web Mercator**: the specific projection variant chosen for rendering.

## Mental Models
- Tile everything spatial: imagery into map tiles, road graph into routing tiles — load only what the current view/route needs to bound memory and bandwidth.
- Use detail hierarchies for long operations: coarse routing tiles for the highway middle of a trip, detailed tiles near origin/destination, mirroring zoom levels in rendering.
- Serve precomputed static assets from CDN, never build them per request: dynamic tile generation crushes servers and defeats caching.
- Prioritize availability over consistency for location data: it's constantly superseded by newer updates, so stale points are harmless.

## Anti-patterns
- **One global road graph for pathfinding**: A* performance is graph-size-sensitive; the world graph is infeasible — subdivide into routing tiles.
- **Dynamically generating map tiles per request**: huge server load and uncacheable; precompute static tiles served by geohash from CDN.
- **Sending full tile images always**: bandwidth-heavy; send vector paths/polygons and let the client render to save data.
- **Pinning tile-geohash calculation in the client forever**: forcing client updates is hard; consider a small URL-calculation API as an alternative.

## Reference Tables

| Estimation | Value |
|---|---|
| DAU | 1 billion |
| World map storage | ~70 PB (after compressing similar tiles, e.g. desert) |
| Nav usage | 35 min/week/user -> 5B minutes/day |
| Navigation QPS | ~200k normal, ~1M peak (batched GPS updates) |
| Lowest zoom | entire world = single 256x256 tile |
| Per zoom level | tile count quadruples |

| Data type | Store | Why |
|---|---|---|
| Routing tiles | S3 object storage | no DB features needed; cache aggressively, compress adjacency lists |
| User location | Cassandra | write-heavy; user_id partition key, timestamp clustering key |
| Geocoding (lat/long to place) | Redis | frequent reads, infrequent writes |
| Map tile images | CDN | precomputed static, served by nearest PoP |

| Delivery protocol | Verdict |
|---|---|
| Mobile push | rejected — payload limited, no web support |
| Long polling | heavier server compute |
| SSE | viable but one-directional |
| WebSocket | preferred — bidirectional, lower footprint |

## Worked Example
A navigation request `GET /v1/nav?origin=...&destination=...` enters the navigation service. The geocoding service resolves both endpoints to lat/long pairs (querying Redis). The shortest-path service derives geohashes from those pairs to identify the origin and destination routing tiles in S3, then runs A* starting from the origin tile, stitching in neighboring tiles as it traverses — using coarse, low-detail tiles for the long middle stretch and detailed tiles near the endpoints to keep memory low. The route planner calls the ETA service (ML over traffic data) for travel time and the ranker service to order routes per user filters (avoid tolls). For adaptive rerouting, each navigating user's path is stored as the origin tile plus successively coarser super-tiles up to the destination; when an accident hits a tile, only users whose final super-tile contains that tile need checking for reroute.

## Key Takeaways
1. Tile both rendering (map tiles) and routing (routing tiles); load only the tiles the current view or route requires.
2. Run A* over hierarchical routing tiles — coarse for long-haul, detailed near endpoints — never over a global graph.
3. Serve map tiles as static, geohash-addressed assets from CDN PoPs; quadrupling per zoom level.
4. Match each data type to its store: S3 (routing tiles), Cassandra (write-heavy location), Redis (geocoding), CDN (tiles).
5. Send vector tiles instead of images to save bandwidth and let clients render.
6. Store navigating users by origin + coarsening super-tiles so a single tile-incident check identifies who needs rerouting; push updates over WebSocket.

## Connects To
- **Ch 16 (Proximity Service)**: shares geohash spatial indexing to address tiles/cells over geographic space.
- **Ch 17 (Nearby Friends)**: both ingest frequent batched mobile location updates into Cassandra and favor WebSocket for server-to-client push.
- **Ch 14 (YouTube)**: both serve precomputed static assets (map tiles / transcoded videos) from CDN edge by popularity.
