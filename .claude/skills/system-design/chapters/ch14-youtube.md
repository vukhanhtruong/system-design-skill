# Chapter 14: Design YouTube

## Core Idea
A video platform separates the heavy, slow upload+transcoding pipeline (blob storage to transcoded variants via a DAG) from the fast streaming path (served entirely from CDN edge servers), so playback latency is decoupled from processing cost.

## Frameworks Introduced
- **DAG transcoding model**: represent transcoding as a Directed Acyclic Graph of tasks (encode, thumbnail, watermark) instead of a monolithic job.
  - When to use: a multi-output, partially-parallelizable processing job where stages have dependencies.
  - How: a preprocessor splits the video by GOP into chunks and builds the DAG from a config file; a DAG scheduler breaks the graph into stages of tasks; a resource manager assigns tasks to workers via priority queues.
- **CDN-fronted streaming**: never stream from origin; distribute transcoded variants to CDN edge servers and stream from the closest one.
  - When to use: globally distributed, read-heavy media delivery.
  - How: after transcoding, push variants to CDN; clients fetch via a streaming protocol (MPEG-DASH, HLS, HDS) from the nearest edge.

## Key Concepts
- **Container**: file wrapper for video+audio+metadata (MP4, AVI).
- **Codec**: compression/decompression algorithm (H.264, VP9).
- **GOP (Group of Pictures)**: aligned chunk of frames; the unit videos are split into for parallel transcoding and old-client compatibility.
- **Preprocessor**: splits video by GOP, generates the DAG from config, persists GOPs+metadata to temp storage for retry.
- **DAG scheduler**: splits the DAG into sequential/parallel stages and enqueues tasks.
- **Resource manager**: holds task queue, worker queue, running queue + a task scheduler that pairs optimal task to worker.
- **Pre-signed URL**: time-limited upload credential restricting uploads to authorized users.
- **DRM**: content protection (Apple FairPlay, Google Widevine) alongside AES encryption and watermarking.

## Mental Models
- Use a DAG when one input fans out to many derived outputs with dependencies — it maximizes parallelism and isolates failures to single tasks.
- Use message queues between modules to decouple upload, transcoding, and notification so each scales and retries independently.
- Use chunked parallel uploads (GOP-split) for fast, resumable transfers instead of one large blocking upload.
- Tier delivery by popularity: CDN for hot videos, cheaper high-capacity servers for the long tail.

## Anti-patterns
- **Streaming from origin storage**: forces every playback through your servers; CDN edge delivery is mandatory at scale.
- **Monolithic transcoding job**: blocks parallelism and forces full restart on any failure; decompose into a DAG of retryable tasks.
- **CDN-caching every video including the long tail**: CDN is expensive — serve rarely-watched videos from cheaper servers or encode on demand.

## Reference Tables

| Estimation | Value |
|---|---|
| DAU | 5 million |
| Avg video size | 300 MB (max 1 GB) |
| Daily storage need | 150 TB |
| CDN cost | 5M × 5 videos × 0.3 GB × $0.02 ≈ $150,000/day |

| Transcoding stage | Tasks |
|---|---|
| Stage 1 | split into video, audio, metadata |
| Stage 2 (video branch) | video encoding (resolutions/codecs/bitrates) + thumbnail |
| Cross-cutting | watermark overlay |

| Optimization area | Techniques |
|---|---|
| Speed | parallel chunked uploads, distributed upload centers (CDN as hub), message-queue decoupling |
| Safety | pre-signed URLs, DRM (FairPlay/Widevine), AES encryption, watermarking |
| Cost | CDN only for popular videos, on-demand encoding for cold videos, regional distribution, custom CDN + ISP partnership |

## Worked Example
A 300 MB upload flows in two parallel tracks. Track 1: the video lands in original blob storage; the preprocessor GOP-splits it and persists chunks to temp storage. The DAG scheduler stages tasks — stage 1 splits into video/audio/metadata, stage 2 runs video encoding and thumbnail generation in parallel — and the resource manager pairs each task to a worker via its priority queues. On completion: (3a) transcoded variants go to transcoded storage and out to the CDN; (3b) a completion event hits the completion queue, and a handler updates metadata and notifies the user. Track 2 (concurrent): the client sends video metadata (name, size, format) to the API server. Playback later streams the appropriate variant from the nearest CDN edge over HLS/DASH.

## Key Takeaways
1. Decouple upload/transcoding from streaming; the latter is pure CDN edge delivery.
2. Model transcoding as a DAG so encode, thumbnail, and watermark run in parallel and any single task is independently retryable.
3. Run upload and metadata updates as parallel tracks reconciled by a completion queue.
4. GOP-split videos for resumable parallel uploads and per-chunk transcoding.
5. Control cost by tiering CDN by popularity and encoding cold videos on demand.
6. Protect content with pre-signed upload URLs plus DRM/AES/watermarking; classify errors as recoverable (retry) vs non-recoverable (stop, return code).

## Connects To
- **Ch 15 (Google Drive)**: both split large files into chunks/blocks for parallel, resumable transfer and store in blob/S3.
- **Ch 18 (Google Maps)**: both serve precomputed static assets (transcoded variants / map tiles) from CDN edge by popularity.
