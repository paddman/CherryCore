# CherryCore 3-Node Cluster Design

**Version:** 0.2  
**Mode:** Hybrid Local + DeepSeek API  
**Hardware confirmed:** 1 × NVIDIA A30 24 GB across the cluster; DeepSeek API available.  
**Hardware not yet confirmed:** CPU, RAM, NVMe, NIC, and exact node inventory.

> This document supersedes the earlier generic GPU-host proposal. For the authoritative service placement, routing, secrets, framework integration, and deployment stages, see [Hybrid Deployment Blueprint](deployment-blueprint-hybrid.md).

## Three-node layout

| Node | Preferred role | Services |
|---|---|---|
| Node 01 — Control | Gateway and identity | OpenClaw, Cherry Core API, Identity, Agent Registry, Policy Gate, Model Router |
| Node 02 — Memory | Canonical memory | PostgreSQL + pgvector, graph relations/API, Memory API, PgBouncer, backup/WAL jobs |
| Node 03 — Runtime | Agent execution and local AI | Hermes workers, task workers, A30 inference endpoint, embedding worker, restricted Codex engineering workspace |

This is preferred placement, not hard isolation. Stateless APIs and workers may move to healthy nodes. The A30 is physically attached to one host and is not shared VRAM across the cluster.

## Hardware assumptions

- Exactly one NVIDIA A30 accelerator, 24 GB VRAM.
- DeepSeek API is the preferred route for complex hosted reasoning.
- Do not assume additional RTX 6000/A100 GPUs are part of this deployment.
- CPU, RAM, NVMe, network, and OS specifications must be inventoried before sizing requests and limits.
- Keep database working storage on local enterprise NVMe; do not place live PostgreSQL PGDATA on NFS.

## Hybrid inference policy

- DeepSeek API: complex reasoning, planning, synthesis, and tasks approved for cloud processing.
- A30: local embeddings, lightweight inference, classification, and local fallback when a suitable model fits.
- CPU: database, graph traversal, scheduler, queue coordination, and CPU fallback.
- Codex: engineering workflow only, not a 10,000-agent runtime.
- OpenClaw: communication/session gateway.
- Hermes: specialist runtime and tool/skill execution.

All model requests should pass through the Cherry Model Gateway. Use server-side model aliases and secret-managed credentials. Do not place API keys in agent prompts, skills, source control, or client-side configuration.

## Database and reliability

Use PostgreSQL + pgvector as canonical memory. A three-node HA deployment may use Patroni with a three-member DCS quorum, one member per physical node, and PgBouncer. Configure replication mode and failover behavior deliberately and test loss of each node.

Backups and WAL archives must leave the three-node failure domain. Replication is not backup. Define RPO/RTO and restore procedures before production.

## Network

Separate management, service, database replication, and backup traffic using dedicated VLANs/interfaces where available. Use redundant NIC and switch paths if hardware permits. Do not expose PostgreSQL, DCS, or Patroni control endpoints to user networks.

## Agent scale

10,000+ is a target for logical agent identities and scheduled tasks, not a promise of 10,000 simultaneous active LLM sessions. Use pooled Hermes workers, per-agent quotas, back-pressure, queue limits, and measured concurrency.

## Rollout

1. Inventory all three hosts and network/storage failure domains.
2. Establish PostgreSQL HA, backup, WAL archive, and restore test.
3. Deploy Cherry API, Identity, Memory API, and Model Gateway.
4. Connect DeepSeek API and test timeout, rate-limit, quota, and outage behavior.
5. Deploy local A30 inference and embedding service with concurrency limits.
6. Integrate OpenClaw, Hermes, and Codex using the ownership boundaries in the Hybrid Deployment Blueprint.
7. Validate with 10, 100, 1,000, then 10,000 logical agents; benchmark actual active concurrency separately.
