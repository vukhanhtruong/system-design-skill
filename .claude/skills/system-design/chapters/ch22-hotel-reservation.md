# Chapter 22: Hotel Reservation System

## Core Idea
Design a hotel-chain booking system (5000 hotels, 1M rooms) on a relational database, reserving room *types* against a per-date inventory table, preventing double-booking with idempotency keys and optimistic locking, and supporting 10% overbooking.

## Frameworks Introduced
- **Room-type inventory model**: track availability per `(hotel_id, room_type_id, date)` rather than per physical room.
  - When to use: hotels (unlike Airbnb) book a *type* of room; the room number is assigned at check-in.
  - How: `room_type_inventory(hotel_id, room_type_id, date, total_inventory, total_reserved)`, one row per date, pre-populated by a daily CRON job; availability check `if (total_reserved + numToReserve) <= 110% * total_inventory`.
- **Idempotent reservation API**: prevent the same user double-clicking "book".
  - When to use: a user submits the booking form twice.
  - How: generate a globally-unique `reservation_id` when the order is created; send it on submit; a UNIQUE constraint on the `reservation_id` column rejects the duplicate insert.
- **Optimistic locking** (recommended concurrency control): let concurrent updates proceed, detect conflicts on write.
  - When to use: low data contention (reservation QPS is low, ~3 TPS).
  - How: add a `version` column; read version before update; on update set `version = version + 1` and require the stored version to match the read one — DB rejects the write if it changed.

## Key Concepts
- **Overbooking**: deliberately selling up to 110% of inventory, anticipating cancellations.
- **Idempotency key**: the `reservation_id`, enforced by a UNIQUE constraint, so repeated submits create one reservation.
- **Pessimistic locking**: `SELECT ... FOR UPDATE` locks rows until commit; serializes updates but doesn't scale and can deadlock.
- **Optimistic locking**: version-number conflict detection, no DB lock; degrades under high contention (many rollbacks).
- **Database constraint**: `CHECK ((total_inventory - total_reserved) >= 0)` — DB-enforced guardrail, like optimistic locking but in the schema.
- **CDC (Change Data Capture)**: Debezium streams DB changes into Redis to keep the inventory cache eventually consistent.
- **Saga**: sequence of local transactions with compensating transactions on failure — eventually consistent cross-service atomicity.
- **Two-phase commit (2PC)**: protocol for atomic commit across nodes; not performant (one slow node blocks all).

## Mental Models
- Choose a **relational DB with ACID** here: workload is read-heavy / light-write (few visitors convert), data is clearly structured, and ACID prevents negative balances and double-charges.
- Use **optimistic locking or DB constraints** when contention is low; reserve pessimistic locking for heavy contention (but expect scalability pain).
- **Co-locate dependent operations** (reservation + inventory) in one service/relational DB to get atomicity for free, rather than forcing pure microservices and paying for 2PC/Saga complexity.
- Scale stateless services by replication; the **DB is the bottleneck** — shard by `hash(hotel_id) % servers_cnt` since every query filters on `hotel_id`.

## Anti-patterns
- **Client-side-only double-click prevention**: disabling the button fails if JS is off — back it with an idempotent API.
- **Non-serializable reads without locking**: two users both read "99/100", both reserve, both commit → double-booking.
- **Pessimistic locking for low-contention, long transactions**: locks held too long block everyone and risk deadlock; doesn't scale.
- **Pure microservices with per-service DBs for inventory+reservation**: turns one ACID transaction into a distributed-consistency problem (2PC/Saga) for little benefit.

## Reference Tables

### Concurrency-control options
| Option | How | Best when | Cons |
|--------|-----|-----------|------|
| Pessimistic locking | `SELECT ... FOR UPDATE` locks rows till commit | heavy contention | deadlocks; not scalable; long locks block others |
| Optimistic locking | `version` column, conflict check on write | low contention (recommended) | poor under high contention (rollbacks) |
| Database constraint | `CHECK(total_inventory - total_reserved >= 0)` | small contention | poor under high contention; not version-controlled; not all DBs support |

### Cross-service consistency
| Technique | Nature | Tradeoff |
|-----------|--------|----------|
| Two-phase commit | atomic across nodes | one lagging node blocks all; not performant |
| Saga | local txns + compensating txns | eventually consistent; added complexity |
| Same relational DB (chosen) | single ACID transaction | not "pure" microservices |

## Worked Example
**Optimistic-lock conflict on inventory.** Two users book the last room for the same `(hotel_id, room_type_id, date)`. Both read the row with `version = 5`, `total_reserved = 99/100`. User A commits `UPDATE ... SET total_reserved = 100, version = 6 WHERE version = 5` — succeeds (1 row affected). User B issues the same `WHERE version = 5`, but the row is now `version = 6`, so 0 rows match — the update is rejected and B's transaction rolls back, avoiding the double-booking. With overbooking, the guard is `<= 110% * total_inventory` rather than `<= total_inventory`.

## Key Takeaways
1. Reserve room *types* against a per-date inventory row (`total_inventory`, `total_reserved`), pre-filled by a CRON job; overbooking is just a `110%` factor in the check.
2. Pick a relational DB for ACID — essential to prevent double-charges and double-booking on a light-write, read-heavy workload.
3. Stop same-user double-booking with an idempotency key (`reservation_id`) backed by a UNIQUE constraint.
4. Stop multi-user races with optimistic locking (version column) or a DB CHECK constraint — both fit low contention; avoid pessimistic locking's scalability cost.
5. Scale by sharding on `hash(hotel_id)` and caching inventory in Redis (CDC/Debezium); accept brief cache/DB inconsistency since the DB is the source of truth.
6. Keep reservation+inventory in one ACID DB instead of paying for 2PC/Saga across microservices.

## Connects To
- **Ch 19**: contrast — exactly-once delivery there vs. exactly-once *effect* here via idempotency keys.
- **Ch 23**: also trades availability for consistency on critical data and uses `user_id`/`hotel_id` style partition keys.
