# CherryCore Roadmap

This roadmap converts the v0.1 architecture into measurable delivery phases. Phase completion depends on tests and evidence, not merely on deploying services.

## Phase 1 — Identity + Memory

**Target:** 10 agents; 100k–1M memory chunks.

Deliverables:
- Versioned Cherry identity schema.
- PostgreSQL + pgvector baseline.
- Memory API for ingest and scoped retrieval.
- Embedding service and model/version metadata.
- Provenance, confidence, validity, and source references.
- Initial hybrid search and retrieval evaluation set.
- Backup and restore procedure.

Exit criteria:
- Agents can write and retrieve only within authorized scopes.
- Duplicate ingestion is detected.
- Every returned memory includes provenance and model metadata where applicable.
- Baseline latency, recall, and storage growth are measured.

Suggested DB node: 16 vCPU, 64 GB RAM, 0.5–1 TB usable NVMe.

## Phase 2 — Shared Intelligence

**Target:** 100 agents.

Deliverables:
- Deduplication and memory merge workflow.
- Agent/project references to shared memories.
- ACL and row-level security enforcement.
- Task queue and retry/back-pressure handling.
- Conflict detection for contradictory or stale memories.
- Audit and evaluation dashboards.

Exit criteria:
- Shared records are not copied once per agent.
- Conflicts and low-confidence memories are surfaced rather than silently overwritten.
- Permission tests cover cross-agent and cross-project access.
- Ingest and retrieval operate concurrently under load.

Suggested DB node: 32 vCPU, 128 GB RAM, 1–2 TB usable NVMe.

## Phase 3 — 1,000-Agent Scale Test

**Target:** 1,000 agents; 10M–100M vectors.

Deliverables:
- Worker-pool scheduling and model gateway controls.
- Rate limits, quotas, and back-pressure.
- Primary/standby and read-replica validation.
- WAL archive, backup, restore, and failover drills.
- Load tests for concurrent ingest and retrieval.
- Capacity and cost model based on measured workload.

Exit criteria:
- Test 100 and 300 QPS with concurrent ingest.
- Retrieval p95 target ≤ 100 ms.
- Recall@10 target ≥ 95% on a representative test set.
- Authorization correctness and data isolation pass.
- Failover and restore are demonstrated.

Suggested DB node for scale testing: 64 vCPU, 256–512 GB RAM, 3–6 TB usable NVMe. This is a benchmark starting point, not a capacity guarantee.

## Phase 4 — Beyond 1,000 Agents

**Target:** up to 10,000 agents as a future scale objective.

Possible work, triggered by benchmark evidence:
- Add read replicas and archive tiers.
- Partition event data by time or scope where query patterns justify it.
- Evaluate sharding or a complementary retrieval store if a measured bottleneck remains.
- Expand observability, governance, and tenant isolation.

Do not scale infrastructure simply because the agent count increased. Measure retrieval QPS, ingest rate, index size, working set, replication lag, and p95/p99 latency first.

## Cross-phase engineering gates

- Security and authorization tests are required for every phase.
- Memory provenance and retention rules must remain enforceable.
- Model and embedding versions must be recorded.
- No core identity mutation or high-impact action without approval.
- Performance claims must link to reproducible benchmark results.
