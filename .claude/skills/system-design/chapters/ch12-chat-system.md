# Chapter 12: Design a Chat System

## Core Idea
A real-time chat system uses WebSocket for bidirectional message flow over persistent connections to stateful chat servers, stores history in a key-value store keyed by message ID, and uses message-ID sequencing for ordering and cross-device sync.

## Frameworks Introduced
- **Protocol selection for receiving messages**: Choose how the server pushes messages to clients.
  - When to use: real-time delivery to clients behind a server-initiated push need.
  - How: reject **polling** (redundant requests) and **long polling** (wasteful for inactive users) in favor of **WebSocket**, a bidirectional persistent connection used for both send and receive.
- **Stateless vs stateful service split**: Separate connection-bearing servers from everything else.
  - When to use: any system mixing persistent connections with ordinary request/response.
  - How: **stateless services** (signup, login, profile, service discovery) sit behind a load balancer; **stateful chat servers** hold persistent WebSocket connections and handle delivery/sync.
- **Message synchronization across devices**: Detect new messages per device.
  - When to use: users with multiple devices needing consistent history.
  - How: each device tracks `cur_max_message_id`; a message is new if its recipient ID equals the logged-in user and its message ID in the KV store is greater than `cur_max_message_id`.

## Key Concepts
- **WebSocket (ws)**: Bidirectional, persistent connection chosen for both sending and receiving.
- **Polling**: Client periodically asks the server for messages — inefficient and redundant.
- **Long polling**: Connection held open until a message arrives — wasteful for inactive users.
- **Key-value store**: Chat history storage; chosen for easy horizontal scaling, low latency, and good long-tail handling (used by Facebook Messenger and Discord).
- **Local sequence number**: Message ID unique only within a channel/group — sufficient because ordering only needs to hold within a conversation.
- **Service discovery**: Recommends the best chat server for a client (by geography, capacity), implemented with Apache Zookeeper.
- **Heartbeat**: Periodic client signal; absence beyond a threshold (e.g., 30s) marks the user offline.
- **Message inbox (sync queue)**: Per-recipient queue holding messages from different senders, used in group chat.

## Mental Models
- Use **WebSocket** when the server must push in real time; polling/long-polling are fallbacks with worse efficiency.
- Use a **KV store, not a relational DB**, for chat history — random access on huge indexes is expensive in RDBMS.
- Use **local (per-channel) sequence numbers** over a global generator when ordering only matters within a conversation — simpler and sufficient.
- Use **copy-to-inbox fanout** for group chat: simple sync, but acceptable only because groups cap at 100 members.

## Anti-patterns
- **Polling for real-time chat**: floods the server with redundant requests and adds latency.
- **Relational DB for chat history**: large indexes make random access expensive; KV stores scale better.
- **Global IDs when local suffice**: a global 64-bit generator is overkill when per-channel ordering is all that's required.
- **Presence pub/sub for large groups**: per-friend-pair channels work for small groups but don't scale to huge ones.

## Reference Tables

### Receive-side protocol comparison
| Protocol | Mechanism | Drawback |
|----------|-----------|----------|
| Polling | client asks periodically | redundant requests |
| Long polling | connection open until message | wasteful for inactive users |
| WebSocket | persistent bidirectional | chosen — used for send + receive |

### Data models
| Chat type | Primary key | Notes |
|-----------|-------------|-------|
| One-on-one | message_id | decides message sequence |
| Group | (channel_id, message_id) composite | local per-group sequence sufficient |

### Scale
| Metric | Value |
|--------|-------|
| DAU | 50 million |
| Group max | 100 members |
| Message size | up to 100,000 chars |
| History retention | permanent |

## Worked Example
**One-on-one message flow**: (1) User A sends a message to Chat Server 1 over its WebSocket. (2) Chat Server 1 assigns a unique message ID and stores the message in the KV store. (3) If User B is online, the message is forwarded to Chat Server 2, which holds B's persistent WebSocket. (4) If User B is offline, a push notification is sent (via the Notification System).

**Cross-device sync**: User B's phone has `cur_max_message_id = 100`; on connect it queries the KV store for messages where recipient = B and message_id > 100, pulling exactly the missed messages and advancing the pointer.

## Key Takeaways
1. WebSocket is the protocol of record for bidirectional real-time chat; polling/long-polling lose.
2. Split stateless services (login/profile) from stateful chat servers (WebSocket connections).
3. Store history in a KV store keyed by message ID — scales horizontally with low latency.
4. Local per-channel sequence numbers are enough; reserve Snowflake-style global IDs only if needed.
5. Presence uses heartbeats + a pub/sub fanout (per-friend-pair channels) that suits small groups.

## Connects To
- **Ch 7**: Message IDs can come from a global 64-bit Snowflake generator, though local sequences are preferred.
- **Ch 10**: Offline recipients are reached via the Notification System's push channel.
- **Ch 11**: Group-chat copy-to-inbox and presence fanout mirror the news-feed fanout-on-write model.
