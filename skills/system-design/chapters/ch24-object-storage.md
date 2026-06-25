# Chapter 24: S3-like Object Storage

## Core Idea
Object storage trades performance for vast scale, low cost, and extreme durability by storing immutable objects in a flat namespace (no directory hierarchy), separating metadata from object data so each scales independently — much like a UNIX inode pointing at file data blocks.

## Frameworks Introduced
- **Metadata/data separation (UNIX inode analogy)**: store object info in a metadata store; store contents on data nodes. The metadata entry maps the object name to a UUID; the UUID locates the bytes.
  - When to use: any object store needing independent scaling of "lots of small metadata" vs "huge object bytes."
  - How: API service → IAM (authz) → metadata store (name→UUID) → data store (UUID→bytes).
- **Durability strategy selection (replication vs erasure coding)**: choose the redundancy scheme by latency-sensitivity vs cost.
  - When to use: replication for latency-sensitive reads; erasure coding for cost/durability efficiency on cold data.
  - How: 3x replication → 200% overhead, 6 nines; 8+4 erasure coding → 50% overhead, 11 nines, but slower reads (must gather pieces).

## Key Concepts
- **Bucket**: logical container for objects with a globally unique name.
- **Object**: an individual piece of data (data + metadata) stored in a bucket, identified by a URI.
- **Object immutability**: objects can be deleted or replaced but never updated in place ("write once, read many" — ~95% of ops are reads).
- **Data routing service**: stateless gRPC/REST front of the data node cluster; queries placement service, reads/writes data nodes.
- **Placement service**: maintains the virtual cluster map (physical topology); replicated across 5–7 nodes via Paxos/Raft; heartbeats data nodes.
- **Erasure coding**: uses parity bits so lost data can be reconstructed from surviving pieces (e.g. 8+4 survives any 4 losses).
- **Failure domain isolation**: spreading replicas/parity across racks/DCs so one critical event can't kill all copies.
- **Multipart upload**: split a large file into independently uploaded chunks, each returning an etag (MD5), reassembled on completion.
- **Compaction**: garbage collection by copying live objects into a new file and updating the object-mapping table in a transaction.

## Mental Models
- Use **replication** when reads are latency-sensitive; use **erasure coding** when storage cost and durability dominate (cold/archival data).
- Use a **WAL-merged big file + offset table (SQLite/RocksDB co-located on the data node)** when you'd otherwise create millions of tiny files — avoids wasted 4KB blocks and inode exhaustion.
- Use **`hash(bucket_name, object_name)` sharding** for the object table since most queries are by name; add a separate **denormalized listing table sharded by bucket_id** because listing is otherwise a slow scatter-gather.

## Anti-patterns
- **One file per object**: wastes disk blocks (every file consumes a whole 4KB block) and exhausts inodes; OSes handle huge inode counts poorly.
- **Sharding the object table by bucket_id alone**: a single bucket can hold billions of objects → hotspot.
- **Treating listing as a first-class fast query**: object stores aren't optimized for it; sacrifice listing speed or denormalize.

## Reference Tables

Storage type comparison:
| | Block | File | Object |
|---|---|---|---|
| Mutable | Y | Y | N (versioning) |
| Cost | High | Med-High | Low |
| Performance | Med-VeryHigh | Med-High | Low-Med |
| Access | SAS/iSCSI/FC | CIFS/SMB/NFS | RESTful API |
| Scalability | Medium | High | Vast |
| Good for | VMs, DBs | General FS | Unstructured/binary |

Replication vs erasure coding:
| | Replication (3x) | Erasure coding (8+4) |
|---|---|---|
| Storage overhead | 200% | 50% |
| Durability | 6 nines | 11 nines |
| Read latency | Low | Higher (gather pieces) |
| Compute | Low | High (parity calc) |
| Best for | Latency-sensitive | Cost/durability |

## Worked Example
Durability via replication: HDD annual failure rate ≈ 0.81%. Three independent copies across separate failure domains push the probability that all three fail to roughly 0.81%³ ≈ 5.3×10⁻⁷, yielding ~6 nines of durability. Switching to 8+4 erasure coding (12 pieces, survives any 4 losses) achieves 11 nines at only 50% overhead instead of 200%.

Multipart upload flow: client initiates → data store returns `upload_id` → client uploads chunks independently, each returning an `etag` (MD5) → client sends "complete" with `upload_id` + part numbers + etags → data store reassembles → garbage collector reclaims stale parts.

## Key Takeaways
1. Separate metadata from data so each store scales on its own dimension.
2. Pick replication vs erasure coding explicitly: latency vs cost/durability.
3. Always spread redundancy across failure domains, not just across nodes.
4. Merge small objects into large WAL-appended files with an offset table to avoid inode/block waste.
5. Shard objects by `hash(bucket_name, object_name)`; denormalize a separate table for listing.
6. Use checksums per file and per object to detect silent corruption.

## Connects To
- **Ch27 Digital Wallet / Ch28 Stock Exchange**: WAL/append-only files, RocksDB (LSM-tree), and replication-for-durability recur there.
- **Ch26 Payment System**: shares the consistency-vs-latency tradeoff and Paxos/Raft for critical-service replication.
