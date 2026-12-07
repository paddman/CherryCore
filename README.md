# CherryCore

**One Identity, Thousand Minds**

CherryCore is the shared intelligence and memory foundation for the Cherry agent ecosystem. It is designed to let many specialized agents work through a common, governed memory layer while preserving identity, provenance, permissions, and auditability.

> **Project status:** Architecture baseline (v0.2 Hybrid). This repository currently contains design documentation and deployment blueprints; runtime services and production capacity have not yet been implemented or benchmarked. Runtime services and production capacity have not yet been implemented or benchmarked.

## Goals

- Maintain a consistent Cherry identity and versioned decision principles.
- Provide shared long-term memory for 10,000+ logical agents, with pooled runtime execution.
- Avoid duplicating the same knowledge and embeddings for every agent.
- Make every memory traceable to its source, scope, confidence, and validity.
- Route agent tasks and model inference through controlled gateways.
- Keep high-impact actions behind policy checks and human approval.

## Architecture

```text
Cherry Agents (target: 1,000)
        |
        v
Agent Gateway + Task Queue + Policy Gate
        |
        +---------------------------+
        |                           |
        v                           v
Memory API                    Model Gateway
(search / ingest /            (embedding / LLM /
 merge / deduplicate)          inference queue)
        |                           |
        +-------------+-------------+
                      |
                      v
             PostgreSQL + pgvector
       Identity / Memory / Knowledge /
          Events / Provenance
```

### Core components

| Component | Responsibility |
|---|---|
| Cherry Agents | Specialized workers using local, open-source, or cloud models |
| Agent Gateway | Task routing, agent identity, quotas, and execution boundaries |
| Task Queue | Asynchronous work distribution and retry handling |
| Policy Gate | Permission checks and approval requirements |
| Memory API | Ingest, search, merge, deduplicate, and retrieve memories |
| Model Gateway | Embedding and LLM routing, batching, and inference queues |
| PostgreSQL + pgvector | Shared identity, memory, knowledge, event, and provenance store |

## Memory design

The initial design uses one PostgreSQL + pgvector memory platform rather than introducing multiple vector databases at the start.

Key logical tables:

- `identity_versions`: versioned identity, personality, and decision principles.
- `memory_items`: facts and summaries with hash, provenance, confidence, validity, and scope.
- `memory_embeddings`: vectors linked to memory records and tagged with embedding model/version.
- `agent_events`: append-only raw events, partitioned by time where useful.
- `agent_memory_refs`: references from agents and projects to shared memories without copying vectors.

Retrieval uses scope-aware hybrid search (SQL/full-text + vector search), followed by reranking and a bounded Top-K context sent to the model.

## Capacity assumptions

The first large-scale planning target is 10,000+ logical agent identities. This does **not** mean 1,000 model processes must run simultaneously. Agents should be scheduled through worker pools and model gateways.

For 1,536-dimensional vectors, raw vector storage is approximately:

| Vectors | FP32 | FP16 (`halfvec`) |
|---:|---:|---:|
| 1 million | 6.15 GB | 3.08 GB |
| 10 million | 61.52 GB | 30.80 GB |
| 100 million | 615.20 GB | 308.00 GB |
| 1 billion | 6.15 TB | 3.08 TB |

These figures exclude row/TOAST overhead, indexes, text, WAL, replicas, and backups. Capacity must be validated with representative data and workload benchmarks.

## Roadmap

1. **Identity + Memory:** schema, Memory API, embedding and retrieval; validate with 10 agents and 100k–1M chunks.
2. **Shared Intelligence:** deduplication, provenance, ACL, queues, conflict resolution; validate with 100 agents.
3. **1,000-Agent Scale Test:** test 10M–100M vectors, concurrent ingest/retrieval, failover, restore, peak load, and rate limits.
4. **Beyond 1,000:** add replicas, archive, partitioning, or sharding only when measurements show a bottleneck.

## Engineering principles

- Keep raw conversations separate from extracted long-term memories.
- Deduplicate before embedding where possible.
- Never mix vectors from incompatible embedding models in the same search space.
- Enforce tenant/agent scope and row-level security.
- Preserve provenance and append-only audit events.
- Require human approval for identity changes and high-impact actions.
- Benchmark before scaling infrastructure.

## Documentation

- [Architecture v0.1](docs/architecture-v0.1.md)
- [Roadmap](docs/roadmap.md)
- [Three-Node Cognitive Cluster v0.1](docs/three-node-cognitive-cluster-v0.1.md)
- [3-Node Cluster Design](docs/cluster-3-node.md)
- [Hybrid Deployment Blueprint: A30 + DeepSeek API](docs/deployment-blueprint-hybrid.md)
- [Hybrid Model Routing Policy](config/model-routing.hybrid.yaml)
- [Environment Template](.env.example)

## Non-goals of v0.1

- Claiming shared consciousness across agents.
- Running one dedicated LLM process per agent.
- Treating vector search as a replacement for data lifecycle, permissions, or knowledge quality.
- Claiming performance targets as achieved before tests exist.

## License

No license has been added yet. Until a license is selected, the repository's contents are not granted an open-source reuse license by default.
