# Cherry Core Hybrid Deployment Blueprint

**Version:** 0.2  
**Mode:** Hybrid Local + DeepSeek API  
**Physical footprint:** 3 nodes, 1 × NVIDIA A30 24 GB, DeepSeek API  
**Agent target:** 10,000+ logical agent identities, pooled execution  
**Status:** Deployment design and configuration template; not yet deployed or load-tested.

## 1. Operating decision

Cherry Core runs in **Hybrid mode**:

- DeepSeek API is the preferred cloud reasoning provider for complex planning, synthesis, and tasks that benefit from stronger hosted models.
- The single NVIDIA A30 is the local accelerator for embedding, lightweight local inference, classification, reranking where a supported model fits, and local fallback.
- PostgreSQL + pgvector and the knowledge graph remain under Cherry Core control. The cloud model provider does not own canonical memory.
- OpenClaw is the communication/session gateway.
- Hermes Agent is the specialist runtime and skill execution environment.
- Codex is the engineering tool for repository work, code generation, tests, and maintenance. It is not the runtime for every specialist agent.

**Important:** the A30 has 24 GB VRAM. It is one shared accelerator, not three GPUs and not a pooled cluster-wide VRAM resource. Do not reserve the full GPU simultaneously for multiple services. Schedule GPU workloads with explicit concurrency and memory limits.

## 2. Three-node service placement

The three machines are a logical deployment layout. Confirm actual CPU, RAM, NVMe, NIC, and OS specifications before setting resource requests.

| Node | Preferred role | Services |
|---|---|---|
| Node 01 — Control | Gateway and identity | OpenClaw, Cherry Core API, Identity Service, Agent Registry, Policy Gate, Model Router |
| Node 02 — Memory | Canonical data | PostgreSQL + pgvector, graph tables/API, Memory API, PgBouncer, backup/WAL jobs |
| Node 03 — Runtime | Agent execution and local AI | Hermes workers, task workers, A30 inference endpoint, embedding worker, Codex engineering environment |

### High availability placement

- OpenClaw gateway: primary on Node 01; document and test a standby/recovery path on Node 03. Session state must be persisted or backed up before failover is considered reliable.
- Cherry Core API and Memory API: stateless replicas on Nodes 01 and 03.
- PostgreSQL: primary on Node 02, replicas on Nodes 01 and 03 when their storage/network capacity permits. Use Patroni or another explicit HA manager plus a three-member DCS quorum. Never rely on a plain database container restart as failover.
- Task broker: use a durable, replicated broker for important work. Redis may be used for cache/ephemeral coordination; do not treat an unreplicated Redis instance as the authoritative task ledger.
- Hermes: scale stateless worker processes across Nodes 01 and 03; use bounded concurrency and per-agent queues/quotas.
- A30 inference: endpoint hosted on Node 03. If Node 03 fails, use DeepSeek API for eligible tasks and CPU degradation for local-only tasks.
- Codex: run in a restricted engineering workspace with repository-scoped credentials. It is invoked for engineering jobs, not as a persistent 10,000-agent worker pool.

Three-node quorum can tolerate one node loss only when quorum, fencing, and storage/replication conditions are healthy. A three-node design is not a backup or disaster-recovery site.

## 3. Request routing policy

### Preferred routes

| Task class | Preferred route | Fallback |
|---|---|---|
| Complex reasoning / planning | DeepSeek API | Local model on A30 if quality and context are sufficient |
| Long synthesis | DeepSeek API | Queue or split into smaller local tasks |
| Embedding | A30 local embedding service | CPU embedding worker |
| Classification / extraction | A30 local model | DeepSeek API if local queue is saturated and policy allows |
| Memory search | PostgreSQL full-text + pgvector + graph | Exact SQL/full-text search |
| Reranking | A30 local reranker if benchmarked | CPU reranker or no-rerank mode |
| Coding / repository changes | Codex engineering workflow | Approved local coding model / manual review |
| Tool execution | Hermes | Retry through bounded worker queue |
| User channels / sessions | OpenClaw | Recovery gateway procedure |

Do not send every message to DeepSeek. First retrieve permitted memory, classify the task, then choose local or cloud reasoning. Avoid sending secrets, credentials, restricted data, or private memory to an external provider unless the data policy explicitly permits it.

### Model Router contract

All frameworks call a Cherry-owned Model Gateway rather than embedding provider-specific credentials in each agent.

Suggested internal operations:
- `POST /v1/chat/completions` — OpenAI-compatible chat routing.
- `POST /v1/embeddings` — local embedding endpoint.
- `POST /v1/rerank` — optional local reranking.
- `GET /healthz` and `GET /readyz` — health and readiness.
- `GET /v1/models` — expose only configured model aliases.

Use logical aliases such as `cherry-reasoning`, `cherry-local-fast`, and `cherry-embedding`. Map them to actual provider model IDs in server-side configuration after checking the provider account and current API catalog. Do not assume a model name or API feature without validating it.

## 4. Memory ownership and framework integration

Cherry Core owns canonical memory. Framework-specific memory remains a cache or execution aid.

### OpenClaw
- Owns chat channels, gateway sessions, routing, and user-facing interaction.
- Calls Cherry Identity and Memory APIs before constructing context.
- Sends conversation/event records to the ingestion queue under configured consent and retention rules.
- Does not maintain a separate authoritative copy of Cherry's identity.

### Hermes Agent
- Owns specialist execution, tools, skills, and delegated subagent work.
- Receives an agent ID, scope, task, and bounded memory context from Cherry Core.
- May use Hermes-native working/procedural memory locally.
- Publishes validated outcomes, skill candidates, and episodic summaries back through Memory API.
- Must not silently overwrite root identity or shared canonical facts.

### Codex
- Owns engineering tasks: inspect repository, implement issues, run tests, review diffs, and propose changes.
- Uses a dedicated engineering identity and repository-scoped permissions.
- Accesses Cherry memory through explicit context/API integration where configured.
- Does not receive unrestricted access to production secrets or the whole memory store.
- Changes to core identity, access policy, and production deployment require review/approval.

### Shared identity model

- One versioned Cherry root identity.
- Individual agent profiles and policy scopes.
- Shared knowledge references with ACL checks.
- Agent-specific episodic memory and working context.
- Every memory has provenance, confidence, timestamp, scope, and retention policy.

## 5. A30 utilization policy

One A30 should be treated as a shared local inference resource.

Suggested initial allocation policy (not a fixed MIG layout):
1. Keep a small local embedding model resident or load it on demand.
2. Run one lightweight local LLM only if VRAM remains available after embedding and KV-cache requirements.
3. Run reranking as a separate low-concurrency service, or on CPU if GPU contention increases.
4. Use a queue and admission control. Do not let all Hermes workers submit GPU jobs simultaneously.
5. Export GPU utilization, memory usage, queue depth, batch size, latency, and OOM/retry counts.

MIG can be considered only after confirming the exact A30 SKU, driver, CUDA, and MIG profile support for the intended workload. Do not assume arbitrary partition sizes.

## 6. Secrets and configuration

Never commit real API keys, passwords, tokens, private keys, or production URLs containing credentials.

Use a secret manager or protected environment files with restrictive permissions. Example environment names:

```dotenv
CHERRY_MODE=hybrid
CHERRY_PUBLIC_BASE_URL=https://cherry.example.invalid
CHERRY_DATABASE_URL=postgresql://cherry_app:REPLACE_ME@postgres-primary:5432/cherry
CHERRY_REDIS_URL=redis://redis:6379/0
CHERRY_MODEL_GATEWAY_URL=http://model-gateway:8080

DEEPSEEK_API_BASE=https://api.deepseek.com
DEEPSEEK_API_KEY=
DEEPSEEK_REASONING_MODEL=

LOCAL_OPENAI_BASE_URL=http://a30-inference:8000/v1
LOCAL_OPENAI_API_KEY=
LOCAL_FAST_MODEL=
LOCAL_EMBEDDING_MODEL=

OPENCLAW_GATEWAY_URL=
OPENCLAW_SHARED_SECRET=
HERMES_WORKER_CONCURRENCY=4
CODEX_WORKSPACE_ROOT=/workspace/CherryCore
```

The model names are intentionally blank: configure them from the current provider account and the actual local serving engine. Keep `.env` out of Git and commit only `.env.example`.

## 7. Deployment stages

### Stage A — Foundation
- Verify OS, DNS, NTP, firewall, storage, and redundant networking on all three nodes.
- Establish PostgreSQL HA, backups, WAL archive, and restore test.
- Deploy Cherry API, Memory API, Identity Service, and Model Gateway.
- Create a separate secret store and service identities.

### Stage B — Hybrid model access
- Deploy A30 inference endpoint on Node 03.
- Deploy local embedding worker and validate dimensions/model version.
- Configure DeepSeek API key as a secret.
- Add routing aliases and cloud/local policy.
- Test provider timeout, rate limit, quota exhaustion, and outage behavior.

### Stage C — Framework integration
- Connect OpenClaw to Cherry Core API and Memory API.
- Connect Hermes workers to task queue, Model Gateway, and Memory API.
- Set up Codex in a restricted engineering workspace.
- Validate that framework-local memory is not treated as canonical memory.

### Stage D — Scale and resilience
- Start with 10 logical agents, then 100, then 1,000.
- Validate 10,000 logical identities and scheduling separately from active concurrency.
- Benchmark jobs/sec, retrieval QPS, queue lag, GPU contention, API spend, and memory growth.
- Test one-node failure, DeepSeek outage, A30 outage, restore, and credential rotation.

## 8. Acceptance tests

- Local embedding works with DeepSeek unavailable.
- DeepSeek reasoning works while A30 is occupied.
- Cloud routing never sends data outside its permitted scope.
- Agent identities and permissions are enforced on every memory request.
- Duplicate memory ingestion is idempotent.
- OpenClaw, Hermes, and Codex cannot independently mutate root identity.
- Queue back-pressure prevents GPU/API overload.
- API timeouts, rate limits, and quota exhaustion trigger bounded retries and circuit breakers.
- PostgreSQL backup restore and node failover are demonstrated.
- Model IDs, embedding dimensions, and model versions are recorded with every request/memory vector.

## 9. Operational warnings

- A30 is one 24 GB GPU. It cannot serve unlimited simultaneous LLM sessions.
- DeepSeek API availability, rate limits, model names, context windows, and pricing can change; verify against the current provider account and documentation.
- Cloud API calls create network dependency and possible usage charges.
- Do not store provider API keys in OpenClaw/Hermes agent prompts, skill files, Codex instructions, or Git.
- Do not claim 10,000 concurrent active agents from a 10,000-entry agent registry. Measure real task concurrency and throughput.
- Do not put PostgreSQL primary data on NFS/shared storage as a shortcut.
