# CherryCore 3-Node Cluster Design

**Version:** 0.1  
**Date:** 2026-12-07  
**Scope:** Three physical servers for CherryCore's initial highly available cluster.

## 1. Design goals

- Run the CherryCore memory platform across three independent physical failure domains.
- Keep PostgreSQL + pgvector as the initial shared memory database.
- Survive the loss of one node without losing database quorum or the ability to promote a healthy replica.
- Distribute stateless CherryCore APIs, agents, and workers across all three nodes.
- Keep GPU inference decoupled from the database tier. Connect existing A100/A30 or other inference hosts through the Model Gateway.
- Start with a practical pilot footprint and scale only after representative benchmarks.

This is a three-node HA design, not a claim that 1,000 agents have already been load-tested.

## 2. Logical topology

```text
                  Cherry Clients / Agent SDKs
                              |
                     DNS / Virtual IP
                              |
                 HAProxy pair or node-local
                    health-checked routing
                              |
                 CherryCore API / Agent Gateway
                    distributed across 3 nodes
                              |
             +----------------+----------------+
             |                |                |
          NODE 01           NODE 02           NODE 03
          --------          --------          --------
          API/Workers       API/Workers       API/Workers
          PostgreSQL        PostgreSQL        PostgreSQL
          Patroni           Patroni           Patroni
          etcd              etcd              etcd
          pgvector          pgvector          pgvector
             |                |                |
             +------ Patroni-managed HA -------+
                     primary + replicas
                              |
                       Memory API / PgBouncer
                              |
                 Redis or durable task queue
                              |
                       Model Gateway
                              |
               GPU inference hosts (A100 / A30)
```

All three nodes participate in database HA and the three-member etcd quorum. A node is not merely a passive witness. API and worker services are stateless and may be scheduled on any healthy node.

## 3. Physical server sizing

### Recommended pilot baseline (per node)

| Resource | Baseline per server | Notes |
|---|---|---|
| CPU | 32 physical cores / 64 threads or equivalent | Prefer modern server CPUs with high memory bandwidth |
| RAM | 128 GB ECC | Expandable; PostgreSQL cache and workers compete for memory |
| OS disk | 2 × 480–960 GB enterprise SSD, mirror | Separate from database data |
| Database data | 2 × 3.84 TB enterprise NVMe, mirror | About 3.84 TB usable per node; endurance and power-loss protection required |
| Network | 2 × 25 GbE | Separate VLANs or interfaces for client/API and replication/cluster traffic |
| Management | 1 GbE dedicated OOB/BMC | IPMI/iDRAC/iLO or equivalent |
| Power | Dual PSU | Separate power feeds where available |

This is a pilot baseline. The previous CherryCore architecture's 64 vCPU / 256–512 GB / 3–6 TB usable NVMe profile is the more appropriate starting point for a serious 100M-vector scale test. If the three servers already have higher CPU/RAM, keep the same role layout and increase the resource reservations.

### Storage rules

- Keep each PostgreSQL data directory on local enterprise NVMe.
- Do not put live PostgreSQL `PGDATA` on NFS or a shared filesystem.
- Use independent local disks on each database replica; PostgreSQL replication provides database-level copies.
- Keep backup/WAL archive on separate storage or a separate failure domain. A replica is not a backup.
- Monitor NVMe wear, latency, free space, WAL growth, and checkpoint pressure.

## 4. Node responsibilities

| Node | Database role | Platform role | Notes |
|---|---|---|---|
| Node 01 | Preferred PostgreSQL primary | API, Memory API, Gateway, workers | Normal write leader |
| Node 02 | Synchronous standby / failover candidate | API, retrieval, workers | Can be promoted after primary failure |
| Node 03 | Replica / synchronous candidate | API, queue workers, embedding workers | Participates in quorum and absorbs workload |

Patroni manages PostgreSQL leader election and replica state. Run one etcd member on each physical node to form a 3-member quorum. Use PgBouncer for connection pooling and a health-checked endpoint (HAProxy/Keepalived or equivalent) for database routing.

Do not hard-pin all writes to Node 01 at the application layer. Applications connect to the current primary endpoint. Read-only retrieval may use replicas only when the application can tolerate replication lag and the query semantics allow it.

## 5. Database HA policy

Suggested initial policy:

- PostgreSQL + pgvector on all three nodes.
- Patroni for PostgreSQL HA.
- Three-member etcd quorum, one member per physical node.
- Synchronous replication with one synchronous standby for critical memory writes, subject to latency testing.
- Automatic failover only after Patroni health and quorum checks.
- PgBouncer in front of PostgreSQL.
- WAL archiving plus scheduled base backups to storage outside this three-node failure domain.
- Quarterly restore and failover drills, and after material topology changes.

Synchronous replication improves durability but adds write latency and may reduce write availability if no synchronous standby is healthy. Define the exact Patroni synchronous mode and failover behavior during implementation; test the loss of each individual node before production.

## 6. Network design

Use dedicated VLANs/subnets; example addressing only:

| Network | Example subnet | Purpose |
|---|---|---|
| Management | 10.30.0.0/24 | SSH, BMC, monitoring |
| Cluster / etcd | 10.30.10.0/24 | etcd peer/client and Patroni control |
| PostgreSQL replication | 10.30.20.0/24 | WAL streaming and database replication |
| Service / API | 10.30.30.0/24 | API, agents, Memory API, client traffic |
| Backup | 10.30.40.0/24 | Backup and WAL archive transfer |

Use redundant 25GbE paths where possible. Keep etcd and replication traffic off congested client paths. Apply firewall rules to permit only required source/destination pairs and ports. Do not expose PostgreSQL, etcd, or Patroni control endpoints directly to user networks.

## 7. Service placement

Run stateless services on all three nodes with health checks and placement constraints:

- CherryCore API / Agent Gateway: 2+ replicas across different nodes.
- Memory API: 2+ replicas across different nodes.
- Agent workers: distributed worker pool with bounded concurrency.
- Queue: Redis with Sentinel or a durable queue service; do not treat an unreplicated single Redis instance as a durable source of truth.
- Embedding service: run on CPU or GPU/NPU hosts according to benchmark; avoid starving PostgreSQL.
- Model Gateway: routes to local inference servers, including existing A100/A30 hosts.
- Observability: Prometheus, Grafana, logs, alerting, and database/OS exporters.

For the first pilot, Docker Compose/systemd can be used if operational simplicity is preferred. A three-node Kubernetes/K3s deployment is optional, not a prerequisite. If Kubernetes is used, keep database HA and storage behavior explicit; do not assume a StatefulSet alone provides PostgreSQL failover.

## 8. Failure behavior

| Failure | Expected behavior |
|---|---|
| Node 01 fails | Patroni promotes a healthy eligible replica; API clients reconnect through the primary endpoint |
| Node 02 fails | Primary continues; Node 03 remains available; restore a replacement replica |
| Node 03 fails | Primary and Node 02 continue; replace replica and restore etcd quorum before another failure |
| One 25GbE link fails | Traffic uses the redundant path |
| Primary NVMe fails | Database process/node is removed from service; promote a healthy replica; rebuild failed node |
| Entire cluster/site fails | Restore from off-cluster backup and archived WAL at the DR location |

A three-node cluster tolerates one node failure under a healthy quorum and a valid synchronous/failover configuration. It does not tolerate arbitrary simultaneous failures or loss of the entire site.

## 9. Capacity and operating targets

Start with 10 agents, then 100, then 1,000. Agent count is not a direct measure of database load; measure jobs/sec, retrievals/job, QPS, concurrent ingest, vector count, and working set.

Use the CherryCore architecture targets as test goals, not promises:

- 1,000 agents at one job/minute each: about 16.7 jobs/sec.
- Five retrievals per job: about 83.3 retrieval queries/sec.
- Benchmark at 100 and 300 retrieval QPS with concurrent ingestion.
- Target retrieval p95 <= 100 ms and recall@10 >= 95% on a representative evaluation set.
- Measure authorization correctness, failover time, replica lag, backup restore time, and data loss window.

## 10. Implementation order

1. Provision three physical nodes, firmware, mirrored OS disks, NVMe, and redundant VLANs.
2. Install OS and time synchronization; configure monitoring and secure management.
3. Deploy three-member etcd and validate quorum behavior.
4. Deploy PostgreSQL + pgvector and Patroni; validate leader election and replica health.
5. Configure PgBouncer, primary endpoint, backups, and WAL archive.
6. Deploy CherryCore API and Memory API on at least two nodes.
7. Add queue, workers, embedding service, and Model Gateway.
8. Run node-loss, network-loss, failover, restore, authorization, and load tests.
9. Expand to 100 and 1,000 agents only after test evidence meets the acceptance criteria.

## 11. Production gaps to close

- Confirm actual server CPU, RAM, NVMe model/endurance, NIC count/speed, and rack/power separation.
- Select supported OS and PostgreSQL/pgvector/Patroni versions.
- Decide whether queue durability requires Redis Sentinel, NATS JetStream, or another broker.
- Select off-cluster backup target and DR site.
- Set RPO/RTO and approved failover policy.
- Build repeatable deployment, secrets management, patching, and recovery automation.
