# redis-clone

**Build-your-own-Redis in Java — RESP protocol server with persistence, replication, and vector similarity search.**

> 🚧 **Active development.**

A Redis-compatible server implemented from scratch: the RESP wire protocol, core data structures, TTL expiration, AOF persistence, and leader-follower replication — plus a vector similarity index (HNSW) to understand how vector databases work internally.

## Stack

`Java 21` `Netty/NIO` `JMH` (benchmarks)

## Roadmap

- [ ] RESP protocol parser + command dispatcher (`GET`/`SET`/`DEL`/`EXPIRE`…)
- [ ] Core data structures — strings, hashes, lists, sets, sorted sets
- [ ] TTL + active/passive expiration
- [ ] AOF persistence + snapshotting (RDB-style)
- [ ] Replication — leader/follower, PSYNC-style resync
- [ ] **Vector similarity search** — brute force → HNSW index (`VADD`/`VSEARCH`-style commands)
- [ ] JMH benchmarks vs real Redis — published numbers

## Why

"Build your own X" is the fastest way to internalize how a system actually works — and rare depth in interviews. The vector index connects it to modern AI infrastructure (Redis vector search, pgvector, etc.).
