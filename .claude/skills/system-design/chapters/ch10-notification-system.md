# Chapter 10: Design a Notification System

## Core Idea
A scalable notification system fans out push, SMS, and email through third-party providers, using message queues to decouple notification servers from delivery workers and removing single points of failure.

## Frameworks Introduced
- **Decoupled fan-out via message queues**: Separate notification servers (validation, metadata fetch) from workers (delivery) using per-channel queues as buffers.
  - When to use: high-volume, multi-channel delivery where channels scale independently and traffic is bursty.
  - How: trigger service → notification server (validate, fetch data) → channel-specific message queue → workers → third-party services (APNS/FCM/Twilio/SendGrid).
- **Reliability via persistence + retry + dedup**: Guarantee at-least-once delivery without duplicates.
  - When to use: any notification path where loss is unacceptable but duplicates annoy users.
  - How: persist every notification to a log DB; retry on third-party failure; dedup by checking event ID before sending.

## Key Concepts
- **APNS**: Apple Push Notification Service for iOS push.
- **FCM**: Firebase Cloud Messaging for Android push.
- **Device token**: Per-device identifier collected at install/signup, stored in a device-tokens table, used to target push.
- **Trigger service**: A microservice, cron job, or distributed system that emits events to start notifications.
- **Notification server**: Provides send APIs, validates emails/phone numbers, fetches render data from cache/DB.
- **Deduplication**: Discarding a notification if its event ID was already processed.
- **Notification template**: Preformatted content for consistency and efficiency.
- **Notification settings**: Per-user, per-channel opt-in/opt-out stored in a settings table.
- **Rate limiting**: Capping notification frequency per user to avoid spamming.

## Mental Models
- Use **message queues as buffers** when notification volume is bursty — they absorb spikes and let workers scale to queue depth.
- Use **per-channel separation** (push/SMS/email) so each provider and worker pool scales independently.
- Use **event-ID dedup** as the cheap defense against the duplicates that at-least-once retry inevitably creates.
- Respect **notification settings** before sending — check opt-out early in the pipeline.

## Anti-patterns
- **Single notification server holding DB + cache**: a SPOF that can't scale components independently; move state out and scale horizontally.
- **Fire-and-forget delivery**: no persistence or retry means silent data loss when a provider fails.
- **Retry without dedup**: at-least-once retry without event-ID checks sends users duplicate notifications.
- **Ignoring opt-out**: sending to users who disabled a channel violates preferences and trust.

## Reference Tables

### Channels & providers
| Channel | Provider |
|---------|----------|
| iOS push | APNS |
| Android push | FCM |
| SMS | Twilio, Nexmo |
| Email | SendGrid, Mailchimp |

### Scale targets
| Channel | Volume/day |
|---------|-----------|
| Push | 10 million |
| Email | 5 million |
| SMS | 1 million |

### Initial design problems → improved design
| Problem | Fix |
|---------|-----|
| SPOF (one notification server) | Multiple servers, horizontal scaling |
| Can't scale DB/cache/processing independently | Move DB & cache out of server |
| Performance bottleneck | Message queues + worker pools |

## Worked Example
**Improved sending flow**: (1) Trigger services call the notification server's API. (2) The server validates the request and fetches metadata (e.g., device tokens, email) from cache/DB. (3) It checks the event ID for deduplication and the user's notification settings for opt-out. (4) It enqueues the event into the channel-specific message queue, persisting to the notification log DB. (5) Workers pull from the queue and call the matching third-party service (APNS for iOS, FCM for Android, Twilio for SMS, SendGrid for email). (6) On provider failure, the worker retries. Event-tracking captures open rate, click rate, and engagement.

## Key Takeaways
1. Remove the SPOF: pull DB/cache out of the notification server and scale servers horizontally.
2. Message queues decouple validation from delivery and buffer bursty volume.
3. Reliability = persistence (log DB) + retry + event-ID deduplication together.
4. Per-channel design lets push, SMS, and email scale and fail independently.
5. Templates, settings (opt-out), and rate limiting are first-class, not afterthoughts.

## Connects To
- **Ch 11**: News Feed's fanout service triggers a notification service to alert friends of new posts.
- **Ch 12**: Chat System sends push notifications (via this design) when a recipient is offline.
