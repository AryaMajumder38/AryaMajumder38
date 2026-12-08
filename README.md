### Hi, I'm Arya Majumder

**Backend Engineer (Go, Python)** · Distributed Systems, Resilient APIs & AI Infrastructure
Kolkata, India *(Open to Relocation & Remote)* · `aryamazumder26@gmail.com`

---

#### Featured Projects

- **[Veritas — Go API Gateway & Grounded RAG Platform](https://github.com/AryaMajumder38/fake-news-detection)** `Go` `Python` `Redis (Lua)` `Qdrant` `Docker` `Fly.io`
  Production Go reverse proxy (atomic Redis Lua token-bucket rate limiter, custom 3-state mutex circuit breaker, response caching, Distroless Docker on Fly.io) powering a confidence-gated Qdrant RAG pipeline with 20h scheduled RSS/spaCy NER/Google Fact Check ingestion, composite re-ranking, and anti-hallucination guardrails.
- **[proglog — Distributed Commit Log Service](https://github.com/AryaMajumder38/distribute_go)** `Go` `gRPC` `Protobuf` `HashiCorp Raft` `Serf` `mTLS` `Casbin`
  Append-only segmented write-ahead log with `mmap` O(1) indexing, gRPC streaming, HashiCorp Raft consensus & snapshots, Serf SWIM gossip auto-discovery, `cmux` single-port multiplexing, `cfssl` mTLS, Casbin RBAC interceptors, and a custom leader/follower client load balancer *(adapted from Distributed Services with Go)*.
- **[Go-TCP-CHAT — Concurrent TCP Chat Server](https://github.com/AryaMajumder38/Go-TCP-CHAT)** `Go` `TCP` `Redis` `Docker`
  Multi-room concurrent TCP chat server built from scratch with goroutines per client, channel-based broadcasting, mutex-protected state, generic ring buffer (`Queue[T]`), Redis Pub/Sub & message history, integration tests, and Docker Compose.

---

#### Core Stack
- **Languages:** Go (Primary), Python, TypeScript, SQL
- **Backend & Distributed Systems:** gRPC + Protobuf, REST, Redis (Lua, Caching, Streams, Pub/Sub), Raft, Serf, mTLS, RBAC, WAL, `mmap`
- **Databases & Infra:** PostgreSQL, Qdrant, MongoDB, Docker (Multi-Stage / Compose), Fly.io
- **AI Infrastructure:** Grounded RAG Pipelines, Semantic Search (HNSW / Cosine), PyTorch, HuggingFace Transformers, spaCy NER
