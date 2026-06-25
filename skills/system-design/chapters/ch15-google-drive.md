# Chapter 15: Design Google Drive

## Core Idea
A file sync service splits every file into fixed-size, hash-identified blocks so that syncing transfers only changed blocks (delta sync), deduplicates identical content, and reconstructs files by joining blocks in order — minimizing bandwidth while guaranteeing no data loss.

## Frameworks Introduced
- **Block-based storage + delta sync**: chop files into 4 MB blocks with unique hashes; on change, transfer only the modified blocks.
  - When to use: large files edited incrementally across devices with bandwidth constraints.
  - How: block servers split/compress/encrypt files into blocks stored independently in S3; on edit, diff block hashes and upload only changed blocks; reconstruct by joining blocks in order.
- **Notification + offline backup queue**: keep clients consistent via pub/sub for online clients and a queue for offline ones.
  - When to use: multi-device sync where clients connect intermittently.
  - How: online clients learn of changes via the notification service (long polling); offline clients have changes buffered in the offline backup queue and pull on reconnect.

## Key Concepts
- **Block**: a chunk of a file (max 4 MB) with a unique hash, stored independently in cloud storage.
- **Delta sync**: transferring only modified blocks rather than the whole file.
- **Block server**: splits, compresses, encrypts files into blocks and uploads to S3.
- **Metadata DB**: User, File, Block, and File Version tables tracking who owns what and how to reconstruct files.
- **Namespace**: per-user root directory; a file is uniquely identified by namespace + relative path.
- **Notification service**: pub/sub (long polling) that informs online clients of add/edit/delete.
- **Offline backup queue**: buffers change info for offline clients to sync on reconnect.
- **De-duplication**: removing duplicate blocks at account level via hash comparison.
- **Cold storage**: cheaper tier (S3 Glacier) for inactive files.

## Mental Models
- Use content-hash block identity to get delta sync, dedup, and integrity checks all at once — the hash is the universal key.
- Use "first write wins" conflict resolution: the first version to reach the server is processed; the loser keeps both copies for the user to merge or override.
- Use a `pending` to `uploaded` status flow driven by an S3 callback so metadata never claims a file exists before its bytes are durably stored.
- Tier storage by access frequency: hot in S3, cold in Glacier; cap revision count to bound version storage.

## Anti-patterns
- **Re-uploading the whole file on every edit**: wastes bandwidth; transfer only changed blocks via delta sync.
- **Single-server design**: cannot reach 500 PB / 10M DAU; shard by user_id, replicate metadata, use S3 with cross-region replication.
- **Marking a file uploaded before S3 confirms**: risks dangling metadata; gate the status transition on the S3 callback.

## Reference Tables

| Constraint | Value |
|---|---|
| Free space / user | 10 GB |
| Max file size | 10 GB |
| Avg upload size | 500 KB |
| Upload frequency | 2 files/day/user |
| DAU | 10 million |
| Total storage | 500 PB |
| Block size | max 4 MB |

| Metadata table | Stores |
|---|---|
| User | profiles, preferences |
| File | size, name, path |
| Block | blocks needed to reconstruct each file |
| File Version | revision history |

| Failure | Recovery |
|---|---|
| Load balancer | secondary LB activates |
| Block server | pending tasks reassigned |
| Metadata DB | promote slave to master, redirect to replicas |
| Cloud storage | cross-region replication fetch |
| Notification service | clients reconnect to alternative servers |

## Worked Example
A user edits a 30 MB document already split into eight 4 MB blocks (block hashes B1..B8). They change content affecting only blocks B3 and B6. The client computes hashes for all blocks, sees B3 and B6 differ from the stored hashes, and the block server uploads only those two new blocks (compressed + encrypted) to S3 — ~8 MB instead of 30 MB. Metadata is written with status `pending`; once S3 fires its completion callback, status flips to `uploaded` and the notification service long-polls the change to the user's other online devices, which fetch updated metadata and download only B3'/B6' to reconstruct the file. An offline device finds the change waiting in the offline backup queue on reconnect.

## Key Takeaways
1. Split files into 4 MB hash-identified blocks; the hash drives delta sync, dedup, and integrity.
2. Sync only changed blocks (delta sync) plus per-type compression to slash bandwidth.
3. Gate metadata `pending` to `uploaded` on the S3 callback to avoid dangling references.
4. Resolve conflicts with first-write-wins, preserving both copies for manual merge.
5. Use long-polling pub/sub for online clients and an offline backup queue for the rest.
6. Cut cost with account-level de-duplication, revision caps, and cold storage (Glacier).

## Connects To
- **Ch 14 (YouTube)**: both chunk large files for parallel/resumable transfer and store in blob/S3.
- **Ch 17 (Nearby Friends)**: both use pub/sub-style notification to push changes to interested clients.
