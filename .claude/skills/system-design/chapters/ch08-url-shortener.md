# Chapter 8: Design a URL Shortener

## Core Idea
Map long URLs to short, unique tokens and redirect on lookup; the core design decision is how to generate the short token — Base62-encoding a unique ID versus hashing the long URL with collision resolution.

## Frameworks Introduced
- **Base62 encoding of a unique ID**: Generate a distributed unique ID, then convert it to a string over `[0-9, a-z, A-Z]` to produce the short URL.
  - When to use: you want guaranteed no collisions and can run a unique ID generator.
  - How: ID generator → integer ID → Base62 convert → short URL; store `<id, shortURL, longURL>`.
- **Hash + collision resolution**: Hash the long URL (CRC32/MD5/SHA-1), take the first 7 chars, resolve collisions by appending a predefined string and rehashing; use a Bloom filter to check existence cheaply.
  - When to use: you want a fixed-length short URL and no dependency on an ID generator.
  - How: hash → truncate to 7 chars → check Bloom filter / DB → if collision, append salt and retry.

## Key Concepts
- **301 redirect**: "Permanently moved" — browser caches it, so later requests skip the shortener service (less load, no analytics).
- **302 redirect**: "Temporary" — browser asks the shortener each time, enabling click tracking and analytics.
- **Base62**: Number system over 62 characters (`0-9`, `a-z`, `A-Z`); a 7-char token covers 62^7 ≈ 3.5 trillion URLs.
- **Bloom filter**: Probabilistic structure for fast "have we seen this?" checks during collision resolution.
- **Read-to-write ratio**: 10:1 here — redirects vastly outnumber creations, so reads must be cache-optimized.
- **Hash collision**: Two long URLs mapping to the same short token; impossible with Base62-of-unique-ID, possible with hashing.

## Mental Models
- Use **Base62** when collision-free generation matters more than fixed length; use **hashing** when fixed length matters and you want to avoid an ID generator.
- Use **301** to offload traffic from your servers; use **302** when click analytics are a business requirement.
- Treat the redirect path as read-heavy: **cache first, DB second**.

## Anti-patterns
- **Sequential, predictable short URLs**: Base62 of a `+1`-incrementing ID makes the "next" URL guessable — a security/enumeration concern.
- **Hash-truncate without collision handling**: taking first 7 chars of a hash and assuming uniqueness will eventually collide and overwrite mappings.
- **Skipping a long-URL existence check**: re-shortening the same long URL creates duplicate rows; check before inserting.

## Reference Tables

### Capacity & scale estimates
| Metric | Value |
|--------|-------|
| Writes | 100M URLs/day |
| Read:Write | 10:1 |
| Records over 10 yrs | 365 billion |
| Storage over 10 yrs | ~365 TB |
| 7-char Base62 capacity | 62^7 ≈ 3.5 trillion |

### Base62 vs Hash + collision resolution
| Property | Base62 | Hash + resolution |
|----------|--------|-------------------|
| Short URL length | grows with ID | fixed (7 chars) |
| Needs unique ID generator | yes | no |
| Collision possible | no | yes (needs resolution) |
| Predict next URL | yes (security risk) | no |

## Worked Example
**Base62 conversion**: ID `2009215674938` → `zn9edcu` (7 chars). Capacity check: a 7-character Base62 token yields 62^7 ≈ 3.5 trillion combinations, comfortably above the 365 billion records needed over 10 years.

**Shortening flow**: (1) Check if `longURL` already in DB → if found, return its `shortURL`. (2) Else generate a unique ID via the distributed ID generator. (3) Base62-encode the ID. (4) Store `<id, shortURL, longURL>`.

**Redirecting flow**: User clicks `shortURL` → look up `<shortURL, longURL>` in cache, fall back to DB on miss → return 301/302 to `longURL`.

## Key Takeaways
1. The central trade-off is Base62-of-ID (collision-free, variable length, needs ID generator) vs hash+resolution (fixed length, no ID generator, collisions possible).
2. A 7-char Base62 token (3.5T capacity) is the sweet spot for billions of URLs.
3. Choose 301 vs 302 deliberately: caching/offload vs analytics.
4. The redirect path is read-dominated — cache the mapping aggressively.
5. Always check whether the long URL already exists before creating a new mapping.

## Connects To
- **Ch 7**: The unique ID generator (Snowflake/distributed) feeds the Base62 approach directly.
- **Ch 1/Scale chapters**: Stateless web tier + DB replication/sharding + cache mirror standard scaling patterns.
