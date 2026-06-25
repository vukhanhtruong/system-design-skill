# Chapter 11: Design a News Feed System

## Core Idea
A news feed splits into two flows — feed publishing (write a post, propagate to friends) and feed building (assemble a friend's posts in reverse chronological order) — with the central decision being fanout on write vs fanout on read, resolved by a hybrid model.

## Frameworks Introduced
- **Fanout strategy (write vs read vs hybrid)**: Decide when to propagate a post into friends' feeds.
  - When to use: any feed where the friend-count distribution is skewed (most users normal, some celebrities).
  - How: **fanout on write** pushes a post into friends' feed caches at publish time; **fanout on read** pulls posts at request time; **hybrid** uses push for normal users and pull for high-connection users (celebrities).
- **Fanout-on-write worker pipeline**: Asynchronously update friends' feed caches via a queue.
  - When to use: real-time feeds where read latency must be low.
  - How: (1) fetch friend IDs from graph DB, (2) filter friends via cached user settings (mutes, selective sharing), (3) send friend list + post ID to a message queue, (4) fanout workers update the news feed cache storing `<post_id, user_id>` (not full objects) to save memory, (5) append post IDs with a configurable limit so only recent posts are cached.

## Key Concepts
- **Fanout on write (push)**: Post is pushed to all friends' feeds at write time — fast reads, expensive for users with many friends.
- **Fanout on read (pull)**: Posts gathered at read time — cheap for inactive users, slower reads.
- **Hybrid fanout**: Push for normal users + pull for celebrities, avoiding the hotkey write storm.
- **News feed cache**: Stores `<post_id, user_id>` mappings (IDs only) for memory efficiency.
- **Reverse chronological order**: Default feed sort, chosen for simplicity.
- **Graph database**: Stores friend/relationship data, queried for friend IDs during fanout.
- **Configurable cache limit**: Cap of recent posts per feed, since users mostly view latest content.

## Mental Models
- Use **fanout on write** when reads must be fast and friend counts are bounded; switch to **fanout on read** for celebrities to avoid millions of writes per post.
- Store **IDs, not objects**, in caches — hydrate full content from a separate content cache/DB on read.
- Treat the feed as **two independent pipelines** (publish, build) so they scale and fail separately.
- Cap feed cache to recent posts — the long tail of old posts is rarely read.

## Anti-patterns
- **Pure fanout on write for celebrities**: one post triggers millions of cache writes — a hotkey/write storm; carve them out to pull.
- **Caching full post + user objects in the feed**: explodes memory; cache `<post_id, user_id>` instead.
- **Unbounded feed cache**: storing all historical posts wastes memory users never read; apply a recent-posts limit.

## Reference Tables

### Fanout on write vs on read
| Aspect | Fanout on write (push) | Fanout on read (pull) |
|--------|------------------------|------------------------|
| When propagated | at post time | at read time |
| Read latency | fast | slower |
| Pro | real-time updates | efficient for inactive users |
| Con | resource-heavy for many-friend users | slower feed retrieval |
| Best for | normal users | celebrities / inactive users |

### Five cache layers
| Layer | Stores |
|-------|--------|
| News Feed | post IDs for quick retrieval |
| Content | post details (popular in hot cache) |
| Social Graph | user relationship data |
| Action | likes, replies, shares |
| Counter | counts of likes, replies, followers |

### Scale
| Metric | Value |
|--------|-------|
| Max friends/user | 5,000 |
| DAU | 10 million |

## Worked Example
**Hybrid fanout for a celebrity**: A normal user with ~500 friends publishes a post → Post Service stores it → Fanout Service fetches the 500 friend IDs from the graph DB, filters muted friends via cached settings, queues `(friend_ids, post_id)`, and workers append the post ID to each friend's news feed cache. A celebrity with millions of followers would overwhelm this write path, so their posts are **not** pushed; instead, when a follower builds their feed, the News Feed Service pulls the celebrity's recent posts on read. This hybrid keeps writes bounded and reads fast for the common case.

## Key Takeaways
1. Decompose into two flows: feed publishing and feed building — design each separately.
2. The defining trade-off is fanout on write (fast reads) vs on read (cheap writes); a hybrid resolves the celebrity problem.
3. Cache IDs (`<post_id, user_id>`), not full objects, and cap to recent posts.
4. Use five distinct cache layers (feed, content, social graph, action, counter) so each scales for its access pattern.
5. Fanout runs async via message queue + workers to keep publish latency low.

## Connects To
- **Ch 10**: The fanout service invokes the notification system to alert friends of new posts.
- **Ch 12**: The fanout-on-write/push model reappears in chat's presence fanout and group-message inboxes.
