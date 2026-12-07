# Cherry Core v0.1 — Three-Node Cognitive Cluster

**Codename:** One Identity, Thousand Minds  
**Architecture mode:** Hybrid Local + DeepSeek API  
**Hardware confirmed:** One NVIDIA A30 24 GB accelerator and DeepSeek API access.  
**Status:** Proposed architecture; deployment and capacity are not yet benchmarked.

> **Superseded hardware proposal:** Earlier revisions discussed six RTX 6000 Ada GPUs. That is not the current available hardware. The current design uses one A30 and DeepSeek API. See [Hybrid Deployment Blueprint](deployment-blueprint-hybrid.md) for the authoritative service placement and deployment plan.

## Mission

Build a three-node cognitive platform for 10,000+ logical agents with one versioned Cherry identity, shared long-term memory, individual agent scopes, associative knowledge, episodic history, and governed model routing.

This is a software architecture inspired by selected human memory functions, not a biological brain or a claim of consciousness.

## Three-node roles

| Node | Preferred role | Main services |
|---|---|---|
| Node 01 — Control | Identity and interaction | OpenClaw, Cherry Core API, Identity Service, Agent Registry, Policy Gate, Model Router |
| Node 02 — Memory | Canonical memory | PostgreSQL + pgvector, graph relations/API, Memory API, PgBouncer, backups |
| Node 03 — Runtime | Specialist execution and local AI | Hermes workers, task workers, one A30 inference endpoint, embedding worker, restricted Codex engineering workspace |

Critical stateless services can move between nodes. The A30 remains attached to its physical host; it does not become a shared 72 GB or cluster-wide GPU pool.

## Hybrid intelligence

- DeepSeek API handles complex reasoning and planning when cloud processing is allowed.
- The single A30 handles local embeddings, lightweight inference, classification, and local fallback.
- CPU handles PostgreSQL, graph traversal, event processing, scheduling, and worker orchestration.
- OpenClaw owns communication and session gateway functions.
- Hermes owns specialist agent execution, tools, and skills.
- Codex owns repository engineering tasks, not persistent agent orchestration.

All frameworks use Cherry-owned APIs and the Model Gateway. Cherry Core owns canonical identity and long-term memory. Framework-native memory is a local execution aid/cache and must not silently replace canonical memory.

## Cognitive memory

Implement seven explicit software memory functions:

1. Working memory — active task context and temporary state.
2. Episodic memory — timestamped events and outcomes.
3. Semantic memory — facts and concepts.
4. Procedural memory — validated skills and workflows.
5. Affective context — importance, urgency, and user feedback metadata, not actual emotions.
6. Associative memory — typed graph relationships among events, people, projects, concepts, and skills.
7. Meta-memory — provenance, confidence, freshness, conflicts, and knowledge gaps.

Identity is separately versioned and cannot be silently rewritten by memory ingestion.

## Associative retrieval

Use PostgreSQL for canonical records, ACL, provenance, and graph-edge tables; pgvector for semantic similarity; full-text search for exact terms; and graph traversal for multi-hop relationships. Add a dedicated graph database only if benchmarked traversal patterns justify it.

Every memory and edge must carry appropriate source, confidence, timestamp, and scope. Similarity is not proof of a factual relationship.

## 10,000+ logical agents

An agent is a durable identity/profile, policy scope, memory references, skills, and task endpoint. It is not necessarily an always-running process or a dedicated model instance.

Use pooled Hermes workers, per-agent quotas, queue back-pressure, task cancellation, bounded retries, and model routing. Validate logical identity count separately from simultaneous active tasks and inference concurrency.

## Capacity and resilience

The A30 has 24 GB VRAM. One accelerator cannot serve unlimited concurrent LLM sessions. DeepSeek API adds cloud reasoning capacity but introduces external network dependency, rate limits, usage charges, and data-governance requirements.

The three-node cluster must have explicit database quorum, failover, fencing, backups, and off-cluster WAL archive. A three-node cluster is not a DR site. Exact CPU/RAM/NVMe/network sizing remains pending hardware inventory.

## Deployment and validation

Follow [Hybrid Deployment Blueprint](deployment-blueprint-hybrid.md) and [3-Node Cluster Design](cluster-3-node.md).

Roll out from 10 to 100, 1,000, then 10,000 logical agents. Benchmark retrieval QPS, active task concurrency, queue lag, A30 VRAM, API rate limits/cost, memory growth, failover, and restore. Performance targets are not achieved until measured on the actual deployment.
