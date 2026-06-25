# Interactive Visualizations

Generate self-contained interactive HTML explainers (via the **Artifact** tool)
to teach animatable system-design concepts to a human who is **studying**.

## When to offer (proactively)

Offer a visual only when BOTH hold:

1. **Study context** — the user is learning/understanding a concept.
   - **Study cues:** "explain…", "teach me…", "help me understand…", "how does
     X work?", "what is X?", "I'm studying X".
   - **Suppress cues:** "design a system for…", "let's do the interview",
     "scope/requirements for…", "estimate QPS/storage", or any active 4-step
     design / back-of-envelope workflow.
   - **Mixed signals** (studying a concept *while* designing) → treat as design
     context and suppress. The user can still ask explicitly.
2. **Catalog concept** — the concept is in the Catalog below. Proactive offers
   stay within the catalog.

Make the offer in one line, e.g. *"Want an interactive visual of this?"*
Generate only if the user opts in.

If the user declines, remember that concept **by name** and do not re-offer it
again in the conversation unless they explicitly ask.

## Explicit requests ("visualize this")

- **Animatable concept (catalog or not):** generate the Artifact.
- **Non-animatable concept** (e.g. CAP theory, estimation math): do NOT generate
  an interactive Artifact. Briefly explain it doesn't meet the animatable
  criteria, and offer a text/ASCII or static conceptual explanation instead.

## What counts as "animatable"

All three must hold:

1. **Changing state over time** — something moves, fills, evicts, or expands.
2. **A user-adjustable parameter** — at least one knob (rate, node count, W/R,
   algorithm) that visibly changes behavior.
3. **A meaningful before/after or stepwise transition** representable **without
   external assets** (fits the Artifact CSP).

Concepts failing any of these (static theory, prose flows, pure math) are
non-animatable and are not offered.

## Catalog

Concepts worth offering proactively, each with a suggested visual metaphor so
output is consistent and high-quality.

| Concept | Chapter | Visual metaphor |
|---|---|---|
| Rate limiter (token/leaking bucket, sliding window) | ch04 | tokens drip into bucket; requests pass/drop; slider for refill rate + capacity |
| Load balancer | ch01 | requests flow to N backends; toggle algorithm (round-robin / least-conn); kill a node and watch redistribution |
| Consistent hashing ring | ch05 | keys + servers placed on a ring; add/remove a node → see which keys remap; toggle virtual nodes |
| Cache eviction (LRU) | ch01, ch08 | access sequence fills a fixed cache; least-recently-used evicted |
| Sharding | ch01 | keys routed to shards by hash/range |
| Fanout write vs read | ch11 | a post propagates push (on write) vs pull (on read); add a "celebrity" to expose the trade-off |
| Quorum (W+R>N) | ch06 | N replicas; dial W and R; visualize when reads see latest write |
| Bloom filter | ch06, ch08 | bits set on insert; query shows possible-vs-definitely-not; false-positive demo |
| Trie autocomplete | ch13 | type characters → tree path lights up → top-k suggestions |
| A* pathfinding | ch18 | grid; watch the frontier expand toward the goal |
| Tumbling / sliding window | ch19, ch21 | event stream bucketed over time windows |

This is a starting set, not a hard limit — explicit requests may target other
animatable concepts (proactive offers stay within the catalog).

## How to build the Artifact

- **Self-contained:** single HTML file, inline CSS + JS. No external network
  resources — no CDN imports, no external fonts/images, no module imports/fetch.
  Must run under the Artifact CSP.
- **Interactive controls:** at minimum play/pause or step; sliders/toggles for
  the concept's key parameters (rate, node count, W/R, algorithm).
- **Narration:** a one-line "what to notice" so the visual teaches, not just
  animates.
- **Labeled state:** label the moving parts (tokens, requests, keys, replicas)
  so it's readable without prose.
- **Design quality:** load the `artifact-design` skill for look-and-feel when
  available. If unavailable, use the rules above — its absence must **not** block
  generation.

## If the Artifact tool is unavailable

Do not proactively offer a visualization. For an explicit request, explain that
interactive Artifact generation isn't available in this environment and fall back
to a text/ASCII description.
