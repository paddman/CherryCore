# Cherry Core v0.1 — Three-Node Cognitive Cluster

**Codename:** One Identity, Thousand Minds  
**Architecture date:** 2026-12-07  
**Status:** Proposed high-end design; hardware selection, implementation, and benchmarks remain open.

## 1. Mission

Build a three-physical-node cognitive cluster for 10,000+ logical agents, with a path to 100,000+ and potentially more. The system provides a consistent Cherry identity, governed shared memory, agent-specific memories, associative knowledge, event history, and continuous evaluation.

This is a software cognitive architecture inspired by selected human memory functions. It is not a biological brain and does not establish consciousness or subjective feelings.

**Important capacity distinction:** 10,000 logical agents do not require 10,000 simultaneously loaded LLMs. Agents are identities, policies, memory scopes, and task endpoints. Runtime workers and model inference are pooled and scheduled. Actual simultaneous throughput must be established by workload benchmarks.

## 2. Physical topology

Three nodes form one high-availability cluster. All nodes participate in quorum and can host workloads. Each node has a preferred service role, but critical services are replicated across the cluster.

### Proposed high-end per-node envelope

| Resource | Node 01 | Node 02 | Node 03 |
|---|---:|---:|---:|
| CPU | 2 × AMD EPYC, up to 128 cores/socket | Same | Same |
| RAM | 1 TB ECC | 1 TB ECC | 1 TB ECC |
| GPU | 2 × NVIDIA RTX 6000 Ada 48 GB | Same | Same |
| GPU VRAM | 96 GB | 96 GB | 96 GB |
| Local NVMe | 8–16 TB | 8–16 TB | 8–16 TB |
| Network | 2 × 100 GbE | 2 × 100 GbE | 2 × 100 GbE |

**Cluster totals (illustrative):** up to 768 CPU cores, 3 TB RAM, 6 GPUs / 288 GB aggregate VRAM, and 24–48 TB raw NVMe.

The RTX 6000 Ada has 48 GB VRAM per card, not 96 GB. GPU memory is not automatically pooled across nodes. Confirm exact CPU SKU, PCIe lane budget, GPU chassis compatibility, power, cooling, NIC support, and storage endurance before procurement. This is a high-end target, not a claim that the user's existing hardware matches it.

### Node responsibilities

#### Node 01 — BRAIN / Identity and Orchestration
- Cherry Identity Service and versioned identity policy.
- Cognitive Orchestrator and planner.
- Agent Directory, registry, and lifecycle management.
- Model Gateway and inference scheduling.
- API ingress, authentication, authorization, and Policy Gate.
- Active model serving with capacity-aware fallback.

#### Node 02 — MEMORY / Long-Term Memory
- PostgreSQL HA member and pgvector retrieval.
- Knowledge Graph store and graph traversal API.
- Episodic and semantic memory services.
- Memory consolidation, deduplication, and summarization workers.
- Object storage for raw documents, media, and immutable evidence.
- Backup, WAL archive, and memory export services.

#### Node 03 — NERVES / Agent Runtime and Learning
- Agent Runtime Pool and task execution workers.
- Event bus, queue, scheduler, and workflow engine.
- Procedural memory and tool execution.
- Evaluation, feedback, and learning pipeline.
- Observability, metrics, traces, and audit processing.
- Secondary inference and embedding workers.

These are preferred roles, not hard isolation. Kubernetes scheduling and failover policies allow critical services to move to surviving nodes.

## 3. Cluster network

Use two physically separate network planes where possible:

1. **Storage / replication plane:** 100 GbE, preferably dual links with redundant switching and tested MTU. RDMA/RoCEv2 is optional and should be introduced only after lossless-network configuration and workload validation.
2. **Service / client plane:** redundant 25/100 GbE for API, agent, and user traffic.
3. **Management plane:** separate BMC/IPMI and out-of-band management network.

Avoid a single switch or single NIC as a cluster-wide failure point. Three hosts alone do not create network redundancy if they all depend on one switch.

GPU collectives across nodes should not be assumed to behave like one large GPU. Prefer model replicas and routed inference first; use distributed tensor/pipeline parallelism only for models that require it and after fabric benchmarking.

## 4. Platform and high availability

Proposed platform:
- RKE2 Kubernetes with all three nodes participating in control-plane/etcd quorum.
- NVIDIA GPU Operator and device plugin.
- Local NVMe for high-performance working sets.
- PostgreSQL with Patroni and a three-member consensus/replication design; one writable primary and replicas, with tested failover.
- PgBouncer for connection pooling.
- Redis or equivalent for ephemeral cache/coordination where appropriate.
- NATS JetStream or Kafka-compatible event streaming, sized by measured event rate and retention.
- S3-compatible object storage for raw memory artifacts and backups.
- Prometheus, Grafana, OpenTelemetry, and centralized logs.

Three-node quorum tolerates one node failure for quorum-based control services, but capacity falls and some workloads may need to be throttled. A three-node cluster is not a substitute for off-cluster backups or disaster recovery. Replication is not backup.

Do not run every stateful component at maximum replica count without checking memory, disk, and CPU contention. Reserve resources for system services and recovery.

## 5. Cognitive architecture: seven memory systems

The memory architecture is inspired by human cognitive functions. It is implemented as explicit, testable software services:

1. **Working Memory:** current task context, active plan, temporary state, and bounded context window.
2. **Episodic Memory:** timestamped events, interactions, outcomes, and experience timelines.
3. **Semantic Memory:** facts, concepts, entities, and learned knowledge.
4. **Procedural Memory:** validated workflows, skills, tool procedures, and execution policies.
5. **Affective Context:** importance, urgency, user-stated preference, and interaction feedback. This is metadata, not a claim of actual emotion.
6. **Associative Memory:** graph edges linking concepts, people, events, projects, skills, and outcomes.
7. **Meta-Memory:** source quality, confidence, freshness, conflicts, retrieval history, and knowledge gaps.

### Identity is separate from memory

Cherry Identity must not be silently rewritten by ordinary memory ingestion. It is versioned and includes:
- Stable identity and role definition.
- Core principles and behavioral constraints.
- User-approved preferences and boundaries.
- Decision policy and escalation rules.
- Version history, author, approval, and rollback.

Each agent has its own identity/profile and memory scope, but can reference shared memories when policy permits. The root Cherry identity is not duplicated and independently mutated by every worker.

## 6. Associative Neural Memory Graph

Use a hybrid retrieval model:

- PostgreSQL stores canonical records, relationships, metadata, ACL, and provenance.
- pgvector stores semantic embeddings and performs similarity retrieval.
- A graph representation stores typed relationships and supports multi-hop traversal.
- Full-text search handles exact terms and lexical matching.
- A reranker combines semantic similarity, graph relevance, time, confidence, and access policy.

Initial graph node types:
- Identity, Agent, Person, Organization, Project, Concept, Event, Document, Skill, Decision, Outcome, Memory.

Initial edge types:
- RELATED_TO, CAUSED_BY, PART_OF, WORKED_ON, LEARNED_FROM, CONTRADICTS, SUPPORTS, SUPERSEDES, EXPERIENCED_AT, USED_BY, DERIVED_FROM.

Every edge should carry provenance, confidence, timestamp, and scope where applicable. Do not treat a vector similarity score as a factual relationship.

Start with relational edge tables and recursive queries or a graph extension where sufficient. Introduce a dedicated graph database only if measured traversal patterns justify the operational cost.

## 7. Memory lifecycle

### Write / consolidation path

1. Capture source event.
2. Authenticate source and enforce scope.
3. Normalize, classify, redact, and apply retention rules.
4. Calculate content hash and detect duplicates.
5. Extract entities, facts, events, skills, and candidate relations.
6. Assign confidence and provenance.
7. Embed eligible chunks with a recorded embedding model/version.
8. Store canonical memory and graph edges.
9. Queue consolidation to merge repeated episodes into stable semantic knowledge.
10. Audit all changes; require approval for identity changes and sensitive actions.

### Recall path

1. Identify task, agent identity, and permitted scope.
2. Load relevant working memory.
3. Run hybrid retrieval across exact text, vector similarity, and graph traversal.
4. Apply temporal validity, confidence, and ACL filters.
5. Rerank and assemble a bounded context.
6. Return memories with citations/provenance and uncertainty.
7. Record recall outcome and user/agent feedback.

### Forgetting and correction

Support retention expiry, deletion requests, superseded facts, and correction workflows. Do not erase audit obligations silently. Tombstones and provenance must preserve required auditability while preventing deleted content from being used in future retrieval.

## 8. Agent scale model

Target tiers:
- 10,000 logical agents: first large-scale operating target.
- 100,000 logical agents: future directory and scheduling target.
- 1,000,000+ logical agents: long-term design horizon, not a present capacity claim.

A logical agent consists of:
- Agent ID and versioned profile.
- Role, skills, tools, and policy scopes.
- Memory namespace/reference permissions.
- Runtime state and task queue.
- Model routing preference and budget.
- Evaluation and audit history.

Use pooled stateless workers rather than one always-on process per agent. Keep durable agent identity and state in databases; keep transient execution in worker pools. Enforce quotas, priorities, concurrency limits, cancellation, retries, and back-pressure.

## 9. Model and GPU scheduling

Model Gateway responsibilities:
- Route tasks by capability, latency, privacy, and cost.
- Support local GPU models and approved remote models.
- Separate embedding, extraction, classification, coding, and reasoning queues.
- Batch compatible requests.
- Apply per-agent token and concurrency budgets.
- Track model version, prompt version, latency, throughput, and quality.
- Provide fallback and circuit-breaker behavior.

Do not assume 6 GPUs can serve 10,000 agents concurrently at arbitrary context length. Capacity depends on model size, quantization, KV cache, context length, tokens per second, batching, and workload mix. Benchmark representative models and concurrency before setting service-level objectives.

## 10. Storage and capacity planning

For 1,536 dimensions, vector payload alone is approximately:
- FP32: 6.15 KB/vector.
- FP16: 3.08 KB/vector.

Approximate raw FP16 payload:
- 10M vectors: 30.8 GB.
- 100M vectors: 308 GB.
- 1B vectors: 3.08 TB.

These figures exclude row/TOAST overhead, graph edges, HNSW indexes, source text, metadata, WAL, replicas, backups, and object storage.

Control growth with:
- Deduplication before embedding.
- Episodic-to-semantic consolidation.
- Tiered retention and archival.
- Embedding only useful, retrievable content.
- Re-embedding only when justified by model migration.
- Measuring graph-edge growth independently of vector count.

## 11. Security and governance

- OIDC/OAuth2 service identity and short-lived credentials.
- RBAC plus scope-aware authorization and PostgreSQL RLS.
- Tenant, project, agent, and memory-level ACL.
- Encryption in transit and at rest.
- Secrets management; never commit credentials.
- Append-only audit for access, writes, model calls, and actions.
- Human approval for root identity changes, external side effects, and high-impact actions.
- Prompt-injection and untrusted-source handling at ingestion and tool boundaries.
- Data export, retention, correction, and deletion workflows.
- Separate development, staging, and production namespaces.

## 12. Failure behavior

- One node down: etcd quorum remains with two members; reschedule eligible services, reduce throughput, and protect memory consistency.
- Two nodes down: cluster quorum is lost; fail closed for writes and follow documented recovery. Do not permit split-brain.
- GPU unavailable: route to remaining GPU capacity or queue/degrade gracefully.
- Memory primary unavailable: promote only through the HA manager and verify replication state.
- Event backlog: apply back-pressure and preserve durable events.
- Storage full: stop nonessential ingestion before corrupting the database; alert early.
- Network partition: enforce quorum and fencing; never allow independent writable primaries.

## 13. Observability and SLO candidates

Measure:
- Retrieval p50/p95/p99 and recall@K.
- Graph traversal latency and depth.
- Ingest throughput, deduplication ratio, and queue lag.
- Memory growth by type, tenant, and agent.
- GPU utilization, VRAM, tokens/sec, and queue time.
- Agent task completion, retries, failures, and cost.
- ACL denial and cross-scope security test results.
- Replication lag, backup age, restore time, and failover time.

Initial benchmark targets from the v0.1 planning document:
- 1 job/minute × 1,000 agents ≈ 16.7 jobs/sec.
- At 5 retrievals/job ≈ 83.3 retrieval QPS.
- Benchmark 100 and 300 QPS under concurrent ingest.
- Retrieval p95 ≤ 100 ms and recall@10 ≥ 95% on a representative test corpus.

These are targets to validate, not achieved results or guaranteed performance.

## 14. Implementation phases

### Phase 0 — Hardware and failure-domain validation
- Confirm exact server SKUs, GPU compatibility, NICs, switches, power, cooling, and NVMe endurance.
- Validate 100 GbE throughput and redundancy.
- Run GPU inference and embedding benchmarks.
- Decide Kubernetes and PostgreSQL HA topology.

### Phase 1 — Identity + Memory
- Identity versioning, agent registry, PostgreSQL schema, pgvector, Memory API.
- 10 agents, 100k–1M chunks.
- Provenance, ACL, backup, restore, and retrieval evaluation.

### Phase 2 — Associative memory
- Graph edges, episodic/semantic consolidation, deduplication, conflict detection.
- 100 agents.
- Multi-hop recall evaluation and memory-quality tests.

### Phase 3 — 10,000 logical agents
- Runtime pools, task queues, scheduling, quotas, model routing, observability.
- Load test 10M–100M vectors and representative graph sizes.
- Test 100/300 QPS and concurrent ingest.
- Failure, restore, and authorization drills.

### Phase 4 — 100,000+ logical agents
- Expand worker pools and directory/scheduler capacity.
- Introduce sharding, dedicated graph infrastructure, or additional storage nodes only when benchmarks demonstrate a bottleneck.
- Add physical nodes for capacity and failure-domain expansion; do not expect three machines to scale infinitely.

## 15. Decisions still required

Before production deployment, confirm:
- Exact CPU/GPU models and available hardware.
- Whether all three nodes must be identical or can be role-optimized.
- Storage durability and backup target outside this three-node cluster.
- Required simultaneous active-agent count and task mix.
- Data classification, tenant isolation, retention, and deletion policy.
- Whether local-only inference is mandatory.
