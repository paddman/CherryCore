# CherryCore Architecture v0.1

**Date:** 2026-12-07  
**Status:** Design baseline; implementation and capacity are not yet validated.

## 1. Design intent

CherryCore provides a shared memory and orchestration foundation for the Cherry agent ecosystem.

The system should preserve:

- One versioned Cherry identity and its decision principles.
- Shared knowledge that agents can reference without duplicating every record or vector.
- Source provenance, confidence, validity windows, and access scope for memories.
- Clear separation between raw events, extracted memories, and model-generated conclusions.
- Permission checks, audit records, and human approval for high-impact operations.

The phrase **One Identity, Thousand Minds** describes coordinated agents using a governed shared platform. It is not a claim that agents share consciousness.

## 2. Logical architecture

```text
                 Cherry Agents (target: 1,000)
                              |
                              v
             Agent Gateway + Task Queue + Policy Gate
                              |
                 +------------+------------+
                 |                         |
                 v                         v
             Memory API               Model Gateway
       search / ingest / merge      embedding / LLM routing
          deduplicate                    inference queue
                 |                         |
                 +------------+------------+
                              |
                              v
                    PostgreSQL + pgvector
              Identity / Memory / Knowledge /
                    Events / Provenance
```

### Components

| Component | Responsibility |
|---|---|
| Agent Gateway | Authenticates agents, routes tasks, applies quotas and execution boundaries |
| Task Queue | Decouples task submission from execution; supports retries and back-pressure |
| Policy Gate | Evaluates scopes and permissions; holds high-impact actions for approval |
| Memory API | Provides ingest, search, merge, deduplication, and retrieval operations |
| Model Gateway | Routes embedding and LLM requests to local, open-source, or cloud models |
| PostgreSQL + pgvector | Stores structured identity, memories, embeddings, events, and provenance |

The target of 1,000 agents does not require 1,000 dedicated model processes. Agent workers should be scheduled through pools, and inference should be shared through the Model Gateway.

## 3. Memory data model

Initial logical tables:

### `identity_versions`

Stores versioned identity configuration, personality boundaries, and decision principles. Changes to core identity should be reviewed and audited.

### `memory_items`

Stores extracted facts, summaries, and knowledge records. Suggested fields include:

- `memory_id`
- `memory_type`
- `content`
- `content_hash`
- `source_ref` / provenance
- `confidence`
- `valid_from` and `valid_until`
- `scope` / tenant / project
- `created_at` and `updated_at`

### `memory_embeddings`

Stores vector representations linked to `memory_items`, including the embedding model ID and version. Vectors produced by incompatible models must not be mixed in the same search space.

### `agent_events`

Append-only event records. Partition by time when query volume and retention make it useful.

### `agent_memory_refs`

Maps an agent or project to shared memory records. This allows shared knowledge to be referenced without copying the source record or vector.

These are logical design names, not a claim that database migrations already exist.

## 4. Ingestion and retrieval

### Ingestion path

1. Receive content through an authenticated Memory API.
2. Check tenant, agent, and project permissions.
3. Normalize input and calculate a stable content hash.
4. Classify content and remove or redact data that should not enter long-term memory.
5. Deduplicate against existing records.
6. Chunk and embed eligible content.
7. Store the memory, embedding metadata, and provenance.
8. Emit an auditable event.

### Retrieval path

1. Authenticate the requesting agent.
2. Resolve the permitted memory scope.
3. Run hybrid retrieval: structured SQL filters and full-text search together with pgvector search.
4. Rerank candidates using relevance and policy constraints.
5. Return a bounded Top-K set with source and confidence metadata.
6. Pass the selected context to the model.

Vector search finds semantically similar content; it does not decide whether a memory is true, current, authorized, or useful. Those checks remain part of the retrieval and evaluation pipeline.

## 5. Storage estimates

For 1,536 dimensions, approximate raw vector storage is:

| Vector count | FP32 | FP16 (`halfvec`) |
|---:|---:|---:|
| 1 million | 6.15 GB | 3.08 GB |
| 10 million | 61.52 GB | 30.80 GB |
| 100 million | 615.20 GB | 308.00 GB |
| 1 billion | 6.15 TB | 3.08 TB |

These estimates use vector payload size only. They exclude row and TOAST overhead, HNSW/IVFFlat indexes, source text, metadata, WAL, replicas, and backups.

### Illustrative annual growth for 1,000 agents

Assuming one vector per chunk and 365 days:

| Per-agent write rate | Chunks/year | FP16 raw vector/year |
|---|---:|---:|
| 10 chunks/day | 3.65 million | 11.24 GB |
| 100 chunks/day | 36.5 million | 112.42 GB |
| 1 chunk/minute, 24×7 | 525.6 million | 1.62 TB |

These are planning scenarios, not measured usage. Deduplication, summarization, retention, and write eligibility should reduce unnecessary growth.

## 6. Initial infrastructure envelope

Suggested starting points per database node:

| Stage | CPU | RAM | Usable NVMe |
|---|---:|---:|---:|
| PoC: 1M vectors | 16 vCPU | 64 GB | 0.5–1 TB |
| Pilot: 10M vectors | 32 vCPU | 128 GB | 1–2 TB |
| Scale test: 100M vectors | 64 vCPU | 256–512 GB | 3–6 TB |

Embedding and LLM inference servers are separate from the database nodes. Final sizing depends on text volume, index size, retention, WAL, replication, working set, concurrency, and measured latency.

## 7. Reliability and security

- Start with PostgreSQL primary + standby and PgBouncer.
- Use read replicas for retrieval only when replication lag is acceptable.
- Configure backup and WAL archiving, and regularly test restore.
- Apply row-level security and service identities.
- Keep audit events append-only.
- Enforce agent, tenant, project, and memory scopes in the API and database.
- Require human approval before changing core identity or executing high-impact actions.
- Define retention and deletion behavior for each memory type.

## 8. Performance validation targets

Planning workload:

- 1 job/minute × 1,000 agents = approximately 16.7 jobs/second.
- At 5 retrievals/job = approximately 83.3 retrieval queries/second.
- Benchmark the whole retrieval system at 100 and 300 QPS with concurrent ingest.
- Target retrieval p95 ≤ 100 ms.
- Target recall@10 ≥ 95% on a representative, labeled test set.
- Measure authorization correctness separately.
- Measure LLM latency and throughput separately from database retrieval.

These are acceptance targets, not current performance claims. Benchmark on the actual deployment hardware and representative data.

## 9. Scale-out decision

Do not introduce more database technologies before a measured bottleneck exists.

1. Tune schema, query plans, indexes, and connection pooling.
2. Add read replicas and archive tiers where workload supports them.
3. Partition high-volume event tables based on actual query patterns.
4. Evaluate sharding or a complementary vector system only after benchmark evidence.

PostgreSQL partitioning alone does not distribute data across multiple machines.


## Current deployment mode (v0.2)

The current hardware baseline is one NVIDIA A30 24 GB accelerator plus DeepSeek API access. The earlier six-GPU RTX 6000 Ada proposal is not the active deployment assumption.

- OpenClaw: communication and session gateway.
- Hermes Agent: specialist execution, skills, and worker pool.
- Codex: restricted engineering workflow, not a general-purpose 10,000-agent runtime.
- Cherry Core: owns root identity, canonical memory, policy, and Model Gateway.
- DeepSeek API: preferred cloud reasoning for eligible complex tasks.
- A30: local embedding, lightweight inference, classification, and local fallback.
- PostgreSQL + pgvector: canonical memory store; graph relations and provenance remain under Cherry Core control.

See [Hybrid Deployment Blueprint](deployment-blueprint-hybrid.md) for deployment, secrets, routing, and acceptance tests. Logical agent count is distinct from simultaneous inference concurrency.
