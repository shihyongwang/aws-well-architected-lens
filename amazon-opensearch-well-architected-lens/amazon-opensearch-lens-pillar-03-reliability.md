Last Reviewed: 2026-04

# Reliability

## Scope

Amazon OpenSearch Service (provisioned) requires operators to configure cluster topology for fault tolerance, covering Availability Zone distribution, dedicated master nodes, shard sizing, disk watermark management, and snapshot schedules. Unlike AOSS, which manages infrastructure redundancy automatically, provisioned domains expose every reliability control as an explicit configuration choice.

Core sub-domains cover fault tolerance (multi-AZ, dedicated master nodes, shard sizing), data durability (snapshots, RTO/RPO targets), index lifecycle (ISM rollover), and client resilience (retry logic for 429 and 503 responses).

For RAG workloads, additional reliability concerns include chunking strategy consistency, corpus freshness, embedding version pinning, and offline recall evaluation. For multi-tenant workloads, Workload Management (WLM) query groups prevent a single tenant from exhausting cluster resources. For cross-cluster replication workloads, replication lag monitoring must confirm the follower domain stays within RPO.

## Design Principles

1. Distribute data nodes across three Availability Zones. With zone awareness enabled, OpenSearch prevents primary-replica co-location. A two-AZ deployment loses 50% of data node capacity on AZ failure. That can overwhelm the remaining nodes and cause the cluster to stop accepting writes. Three AZs distribute load so that a single AZ failure leaves 67% of capacity available.
2. Size dedicated master nodes for the cluster's shard count, not its data volume. Master nodes manage cluster state. Their CPU and memory requirements scale with the number of shards and indices, not with document count or index size.
3. Keep shard sizes between 10 GiB and 50 GiB. Shards smaller than 10 GiB waste JVM heap on metadata. Shards larger than 50 GiB slow recovery after node failure and increase the risk of JVM pressure during merge operations.
4. Automate rollover with ISM policies before indices reach the disk watermark. Manual rollover is reactive. ISM rollover policies are proactive and prevent the cluster from entering read-only mode due to disk exhaustion.
5. Test snapshot restorability quarterly. A snapshot that cannot be restored provides no protection. Restore testing is the only way to verify that the backup is valid.

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless | Implication |
|---|---|---|---|
| Multi-AZ configuration | Operator-configured; 2 or 3 AZs; requires explicit node count alignment | AWS-managed; always multi-AZ within the region | Provisioned requires explicit AZ configuration; AOSS handles redundancy automatically |
| Dedicated master nodes | Operator-configured; 3 or 5 nodes recommended for production | Not applicable; no cluster concept | Provisioned requires master node sizing decisions; AOSS has no equivalent |
| Snapshot and restore | Automated hourly snapshots plus operator-initiated manual snapshots; restore to any domain | Automated snapshots only; restore to same collection type | Provisioned supports cross-domain restore; AOSS restore is limited to same collection type |
| Shard configuration | Operator-configured; shard count, size, and replica count are explicit choices | Not applicable; AOSS manages sharding automatically | Provisioned requires shard sizing expertise; AOSS abstracts sharding |

See index.md for the full AOS vs. AOSS comparison table.

## Review Questions

### AOSREL01: Multi-AZ Configuration

Is the domain deployed across three Availability Zones with data node count set to a multiple of three?

A three-AZ deployment distributes primary and replica shards across AZs so that a single AZ failure does not cause data loss or cluster unavailability. With zone awareness enabled, OpenSearch places primary and replica shards in different AZs. A two-AZ deployment risks losing 50% of data node capacity on AZ failure, which can overwhelm the cluster or break dedicated master node quorum.

Best Practices:
- Deploy the domain with three Availability Zones enabled. Set the data node count to a multiple of three (for example, 3, 6, 9) so OpenSearch distributes shards evenly across AZs ([Configuring a multi-AZ domain in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-multiaz.html)).
- Enable dedicated master nodes when using three AZs. If dedicated master nodes are not enabled, data nodes handle cluster state management, which increases the risk of split-brain during AZ failures ([Dedicated master nodes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-dedicatedmasternodes.html)).
- Verify AZ distribution by checking the `_cat/nodes` API. Confirm that nodes are distributed across all three AZs ([Configuring a multi-AZ domain in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-multiaz.html)).

Improvement Plan:
- Migrate two-AZ domains to three-AZ by updating the domain configuration. This triggers a blue/green deployment ([Configuring a multi-AZ domain in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-multiaz.html)).
- Adjust data node count to a multiple of three after enabling three-AZ to ensure even shard distribution ([Configuring a multi-AZ domain in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-multiaz.html)).

Risk Level: High
Tier: Core

See also: AOSOPS09

---

### AOSREL02: Dedicated Master Node Sizing

Are three dedicated master nodes deployed, and are they sized appropriately for the cluster's shard count?

Dedicated master nodes perform only cluster state management (shard allocation, index creation, node join/leave). They do not handle indexing or search. AWS recommends three dedicated master nodes for production domains to maintain quorum during a single node failure. Master node memory requirements scale with shard count, not data volume.

Best Practices:
- Deploy three dedicated master nodes for production domains. Use five master nodes for clusters exceeding 30 data nodes. Consult the AWS sizing guidance for your specific node count ([Dedicated master nodes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-dedicatedmasternodes.html)).
- Size master nodes based on shard count and JVM heap. AWS recommends at least 4 GiB of master node heap for production. Monitor `MasterJVMMemoryPressure` and upsize if it consistently exceeds 85% ([Dedicated master nodes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-dedicatedmasternodes.html)).

Improvement Plan:
- Enable dedicated master nodes on domains that do not have them. This triggers a blue/green deployment ([Dedicated master nodes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-dedicatedmasternodes.html)).
- Upgrade master node instance type if `MasterJVMMemoryPressure` consistently exceeds 85%. This triggers a blue/green deployment ([Dedicated master nodes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-dedicatedmasternodes.html)).

Risk Level: High
Tier: Core

---

### AOSREL03: JVM Circuit Breaker and Data-Node Heap Pressure

Are CloudWatch alarms configured for data-node `JVMMemoryPressure`, and does the team understand the circuit breaker thresholds that block indexing and search?

The JVM circuit breaker uses estimated memory accounting, not raw heap percentage, so a node can encounter an OutOfMemoryError (OOM) even below the parent breaker threshold. Sustained data-node heap pressure above 80% causes GC pauses that increase search latency. Individual child circuit breakers (request, fielddata, in-flight requests) trip first based on their own estimated memory limits. The parent circuit breaker at 95% of JVM heap is a last-resort aggregate that trips when total estimated memory across all child breakers would exceed the parent limit.

Best Practices:
- Configure a `JVMMemoryPressure` alarm at `Maximum >= 95` (the AWS-recommended threshold). Optionally add a second alarm at 80% as an early warning (a custom threshold, not the AWS recommendation) ([Recommended CloudWatch alarms for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cloudwatch-alarms.html)).
- Keep JVM heap at or below 32 GiB to preserve compressed ordinary object pointer (OOP) efficiency. Heap above 32 GiB disables compressed OOPs and reduces effective heap capacity ([Sizing Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/sizing-domains.html)).
- Monitor `JVMMemoryPressure` separately from `MasterJVMMemoryPressure`. Data-node heap pressure and master-node heap pressure have different causes and remediation paths ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Improvement Plan:
- If data-node `JVMMemoryPressure` consistently exceeds 80%, investigate fielddata cache size, large aggregations, or oversized shards as root causes. Resize to a larger instance type if the workload genuinely requires more heap ([Sizing Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/sizing-domains.html)).
- Add a circuit breaker trip runbook. When `JVMMemoryPressure` reaches 95%, reduce the indexing rate and cancel expensive in-flight queries using the Tasks API. Then clear fielddata cache using the `_cache/clear?fielddata=true` API to free heap ([Recommended CloudWatch alarms for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cloudwatch-alarms.html)).

Risk Level: High
Tier: Core

---

### AOSREL04: Shard Sizing

Are primary shard sizes between 10 GiB and 50 GiB? Is the total shard count per node within the applicable limit (1,000 per node through OpenSearch 2.15, or 1,000 per 16 GiB JVM heap from 2.17+)?

Shards smaller than 10 GiB waste JVM heap on per-shard metadata overhead. Shards larger than 50 GiB slow recovery after node failure and increase JVM pressure during segment merge operations. The default shard-per-node limit is 1,000 through OpenSearch 2.15. From OpenSearch 2.17+, the limit is 1,000 per 16 GiB of JVM heap (up to 4,000 per node). Exceeding the limit causes new index creation to fail.

Best Practices:
- Target shard sizes of 10-30 GiB for search-latency-sensitive workloads and 30-50 GiB for write-heavy log analytics workloads ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Calculate the expected shard count per node before provisioning: total shards = (primary shards per index) x (1 + replica count) x (number of indices). Divide by node count to get shards per node ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Use ISM rollover policies to control index size and prevent individual shards from growing beyond 50 GiB ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Improvement Plan:
- Audit current shard sizes using the `_cat/shards` API. Identify shards outside the 10-50 GiB range and plan reindexing or rollover to correct sizing ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Reduce replica count for indices where the replica serves only durability, not read scaling. This reduces total shard count per node ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).

Risk Level: High
Tier: Core

See also: AOSOPS05, AOSPERF06, AOSSUS06

---

### AOSREL05: Disk Watermark Management

Are CloudWatch alarms configured for `FreeStorageSpace`, and is the ISM rollover policy set to trigger before the flood-stage watermark at 95% disk usage?

OpenSearch enforces three disk watermarks. The default thresholds are low (85%), high (90%), and flood-stage (95%). At flood-stage, the cluster sets all indices to read-only. Set the `FreeStorageSpace` alarm threshold at 25% of total EBS storage per node. A fixed 20 GiB threshold is appropriate only for small nodes and fires too late on large nodes.

Best Practices:
- Configure a `FreeStorageSpace` CloudWatch alarm at 25% of total EBS storage per node. This provides advance warning before the flood-stage watermark triggers read-only mode ([Recommended CloudWatch alarms for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cloudwatch-alarms.html)).
- Set ISM rollover conditions to trigger before indices consume 80% of available disk space. This prevents the flood-stage watermark from being reached during normal operations ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Monitor `ClusterIndexWritesBlocked` with a CloudWatch alarm. This metric becomes 1 when the cluster enters read-only mode due to disk exhaustion ([Recommended CloudWatch alarms for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cloudwatch-alarms.html)).

Improvement Plan:
- Add EBS storage capacity to data nodes if `FreeStorageSpace` alarms fire frequently. Alternatively, migrate older indices to UltraWarm to free hot storage ([UltraWarm storage for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ultrawarm.html)).
- If the cluster enters read-only mode, clear the read-only flag using the `_cluster/settings` API after freeing disk space. Document this procedure in the operational runbook ([Recommended CloudWatch alarms for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cloudwatch-alarms.html)).

Risk Level: High
Tier: Core

---

### AOSREL06: Automated and Manual Snapshots

Are automated snapshots enabled, and are manual snapshots taken before configuration changes and version upgrades?

OpenSearch Service takes automated hourly snapshots and retains them for 14 days. Automated snapshots are sufficient for point-in-time recovery within the retention window but do not provide a restore point for changes that occur between snapshot intervals. Manual snapshots provide a known-good restore point before high-risk operations.

Best Practices:
- Verify that automated snapshots are enabled. They are stored in an AWS-managed S3 bucket that you do not control and cannot be disrupted by customer S3 bucket policy changes ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).
- Take a manual snapshot before every configuration change that triggers a blue/green deployment, version upgrade, or ISM policy change ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).
- Store manual snapshots in a dedicated S3 bucket with versioning enabled. Apply a lifecycle policy that retains snapshots for at least 30 days ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).

Improvement Plan:
- Test snapshot restorability by restoring a recent snapshot to a non-production domain. Verify document counts match the source domain ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).
- Automate manual snapshot creation using a Lambda function triggered by EventBridge on a schedule aligned to your RPO ([AWS Lambda documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)).

Risk Level: High
Tier: Core

See also: AOSOPS10, AOSOPS21, AOSCOST11

---

### AOSREL07: RTO/RPO Targets

Are Recovery Time Objective (RTO) and Recovery Point Objective (RPO) targets defined for the domain, and does the current snapshot schedule and cluster configuration meet those targets?

If the team has not agreed on RTO and RPO numbers, there is no way to judge whether the current backup and recovery setup is good enough. A domain with a 1-hour RPO cannot rely on automated hourly snapshots alone, since those snapshots can lag by up to 59 minutes.

Best Practices:
- Define RTO and RPO targets for the domain based on business requirements. Document them in the domain's operational runbook ([AWS Well-Architected Framework: Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)).
- Align the manual snapshot schedule to the RPO target. If the RPO is 15 minutes, automated hourly snapshots are insufficient and a more frequent manual snapshot schedule is required ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).
- Test recovery time by restoring a snapshot to a non-production domain and measuring the time from restore initiation to cluster health green. Verify this meets the RTO target ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).

Improvement Plan:
- Document RTO and RPO targets in the domain's operational runbook. Include the current snapshot schedule and recovery procedure ([AWS Well-Architected Framework: Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)).
- Increase snapshot frequency if the current schedule does not meet the RPO target. Use a Lambda function triggered by EventBridge to automate more frequent snapshots ([AWS Lambda documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)).

Risk Level: Medium
Tier: Core

---

### AOSREL08: ISM Rollover Policy

Does every write-active index have an ISM rollover policy that prevents individual indices from growing beyond the target shard size?

Write-active indices that lack a rollover policy grow until something breaks. A single index accumulates shards too large for efficient recovery or merge. You cannot migrate it to UltraWarm until it has been rolled over.

Best Practices:
- Configure ISM rollover conditions based on index age (for example, 1 day for log indices) or size (for example, 50 GiB). This keeps shard sizes within the 10–50 GiB range ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Use index aliases with the `is_write_index` flag to route writes to the current rollover index. Rollover then proceeds with no application changes required ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Monitor ISM policy execution errors in the OpenSearch Dashboards ISM UI. Failed rollover transitions require manual intervention ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Improvement Plan:
- Audit all write-active indices for ISM rollover policy attachment. Attach rollover policies to any unmanaged write-active indices ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Review ISM policy error states weekly. Create a CloudWatch alarm on ISM error count if the ISM plugin exposes this metric ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Risk Level: High
Tier: Core

See also: AOSOPS04, AOSCOST13, AOSSUS03

---

### AOSREL09: Retry Logic for 429 and 503 Responses

Do client applications implement exponential backoff with jitter for HTTP 429 (Too Many Requests) and 503 (Service Unavailable) responses from the OpenSearch domain?

HTTP 429 means the bulk queue is full or the circuit breaker has tripped. HTTP 503 means the domain is temporarily unreachable (for example, mid-way through a blue/green deployment). Clients that drop these responses instead of retrying with backoff lose the data for good on indexing workloads.

Best Practices:
- Implement exponential backoff with jitter for all 429 and 503 responses. Start with a 1-second base delay and double on each retry up to a maximum of 60 seconds ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).
- Set a maximum retry count (for example, 5 retries) and route requests that exceed the retry limit to a dead-letter queue for manual review ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).
- Monitor `ThroughputThrottle` in CloudWatch. A non-zero value indicates the domain's EBS volumes are being throttled at the storage layer, which causes indexing and search latency to increase ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Improvement Plan:
- Audit client application code for retry logic. Add exponential backoff with jitter for 429 and 503 responses ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).
- Add a dead-letter queue for indexing requests that exceed the retry limit. Monitor DLQ depth with a CloudWatch alarm ([Amazon SQS documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)).

Risk Level: Medium
Tier: Core

---

### AOSREL10: Shard Recovery and ClusterStatus.red Response

Is there a documented procedure for responding to `ClusterStatus.red` and unassigned shards, and are `cluster.routing.allocation` settings configured to allow automatic recovery?

`ClusterStatus.red` means at least one primary shard is unassigned and the data on that shard is unreachable. Shards go unassigned after a node failure, disk exhaustion, or a shard allocation filter mismatch. The `cluster.routing.allocation` settings determine whether OpenSearch tries to recover automatically. If allocation is set to `none` or filtered, those shards stay unassigned until someone intervenes.

Best Practices:
- Verify that `cluster.routing.allocation.enable` is set to `all` (the default). A value of `none` or `primaries` prevents automatic shard recovery after node failure ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).
- Monitor `ClusterStatus.red` with a `Maximum >= 1` alarm over a 1-minute period. Route to an on-call SNS topic for immediate response ([Recommended CloudWatch alarms for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cloudwatch-alarms.html)).
- Use the `_cat/shards?h=index,shard,prirep,state,unassigned.reason` API to identify unassigned shards and their reason. Common reasons are `NODE_LEFT`, `ALLOCATION_FAILED`, and `INDEX_CREATED` ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).

Improvement Plan:
- Document the shard recovery runbook. Check `_cat/shards` for unassigned reason, verify node health, check disk watermarks, and re-enable allocation if it was disabled for maintenance ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).
- If shards remain unassigned after node recovery, use the `_cluster/reroute` API with `retry_failed: true` to retry failed allocations ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).

Risk Level: High
Tier: Core

---

### AOSREL11: UltraWarm and Cold Storage SLA Awareness

Does the team understand the query latency and availability characteristics of UltraWarm and Cold storage tiers, and are SLAs set accordingly?

UltraWarm uses Amazon S3 as the primary backend with a caching layer on warm nodes. UltraWarm is read-only. Data must be migrated from hot storage. Once migrated, UltraWarm indices are queryable using standard APIs. Query latency on UltraWarm is higher than hot storage due to S3 fetch overhead on first access. Cold storage indices cannot be queried directly. They must be migrated back to UltraWarm before querying.

Best Practices:
- Set query latency SLAs for UltraWarm indices separately from hot indices. UltraWarm queries have first-access latency in the seconds range versus milliseconds for hot indices ([UltraWarm storage for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ultrawarm.html)).
- Do not route latency-sensitive queries to UltraWarm indices. Use index aliases to route queries to hot indices for recent data and UltraWarm for historical data ([UltraWarm storage for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ultrawarm.html)).
- Monitor UltraWarm node health using the `WarmFreeStorageSpace` and `WarmCPUUtilization` CloudWatch metrics ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Improvement Plan:
- Document UltraWarm query latency expectations in the domain's operational runbook and communicate them to application teams ([UltraWarm storage for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ultrawarm.html)).
- Configure ISM policies to migrate indices to UltraWarm only after they are no longer required for latency-sensitive queries ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Risk Level: Medium
Tier: Workload-Specific [UltraWarm/Cold]

See also: AOSPERF12, AOSCOST03, AOSSUS04

---

### AOSREL12: Cross-Cluster Replication Lag

Is cross-cluster replication lag monitored, and is there an alert when the follower domain falls behind the RPO threshold?

Cross-cluster replication lag measures the delay between a write on the leader domain and its appearance on the follower domain. `ReplicationLag` is not a native CloudWatch metric for provisioned domains, so custom monitoring is required. If replication lag exceeds the RPO, a leader domain failure results in data loss beyond the acceptable threshold.

Best Practices:
- Monitor replication lag by polling the replication status API (`GET /_plugins/_replication/<follower-index>/_status`) and publishing a custom CloudWatch metric. Configure an alarm when lag exceeds the RPO threshold ([Cross-cluster replication for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/replication.html)).
- Investigate replication lag spikes by checking the follower domain's indexing throughput and the leader domain's write rate. Lag increases when the follower cannot keep pace with the leader's write rate ([Cross-cluster replication for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/replication.html)).
- Test failover by promoting the follower index to a primary index in a non-production environment. Verify that the promotion completes within the RTO target ([Cross-cluster replication for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/replication.html)).

Improvement Plan:
- Create a Lambda function that polls the follower index stats API and publishes a custom CloudWatch metric for replication lag. Configure an alarm with a threshold equal to the RPO target. Route the alarm to the operations team SNS topic ([Cross-cluster replication for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/replication.html)).
- Document the follower promotion procedure in the operational runbook. Include steps to verify data consistency after promotion ([Cross-cluster replication for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/replication.html)).

Risk Level: High
Tier: Workload-Specific [cross-cluster]

---

### AOSREL13: k-NN Dimension Parameter Match

Do all documents indexed into a k-NN index have vectors with the same dimension as the `dimension` parameter in the index mapping?

The k-NN index mapping locks in a fixed vector dimension. If a document arrives with the wrong number of dimensions, it fails to index. Switching to an embedding model with a different output dimension means reindexing every existing document before the new model can go live.

Best Practices:
- Set the `dimension` parameter in the k-NN index mapping to match the output dimension of the embedding model. Document this dependency in the index template ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).
- Validate vector dimensions at the application layer before indexing. Reject documents with incorrect dimensions and route them to a DLQ for investigation ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).
- When updating the embedding model to a different output dimension, create a new index with the updated dimension parameter. Reindex all documents before switching query traffic ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Improvement Plan:
- Audit existing k-NN indices for dimension parameter consistency with the current embedding model ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).
- Add a dimension validation step to the indexing pipeline that rejects documents with incorrect vector dimensions before they reach OpenSearch ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]

See also: AOSPERF17, AOSCOST14

---

### AOSREL14: Segment Replication vs. Document Replication

Version: 2.7+

Has the team evaluated segment replication as an alternative to document replication for write-heavy workloads, and is the chosen replication strategy documented?

Segment replication copies Lucene segment files from the primary shard to replicas instead of reindexing each document on every replica. This reduces CPU usage on replica nodes for write-heavy workloads. Segment replication is available on OpenSearch 2.7 and later.

Best Practices:
- Enable segment replication for write-heavy workloads (log analytics, observability) where replica nodes spend high CPU on document reindexing ([Segment replication in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/segment-replication.html)).
- Monitor `SegmentReplicationBackpressureRejections` via the `_nodes/stats` API (this is not a native CloudWatch metric, so poll it with a Lambda function and publish as a custom metric). A non-zero value indicates the primary shard is producing segments faster than replicas can consume them ([Segment replication in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/segment-replication.html)).
- Note that segment replication increases read-after-write latency compared to document replication. Evaluate this trade-off for workloads that require immediate read consistency after indexing ([Segment replication in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/segment-replication.html)).

Improvement Plan:
- Test segment replication in a non-production domain with a representative write workload. Compare CPU utilization on replica nodes against document replication ([Segment replication in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/segment-replication.html)).
- Enable segment replication at the index level using the `index.replication.type: SEGMENT` setting in the index template ([Segment replication in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/segment-replication.html)).

Risk Level: Medium
Tier: Workload-Specific [write-heavy workloads]

---

### AOSREL15: RAG Chunking Strategy

Is the document chunking strategy for RAG workloads validated against retrieval quality metrics, and is the chunk size documented?

Chunk size has a direct impact on retrieval quality. Chunks that are too large bury the relevant passage in noise. Chunks that are too small strip away the context the model needs for an accurate answer. The right size depends on the embedding model's context window and how the source documents are structured.

Best Practices:
- Choose a chunk size that fits within the embedding model's context window. Context windows vary widely by model (512 tokens for older models, up to 8,192 tokens or more for modern models). Check the model's documentation for the supported context length ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).
- Use overlapping chunks (for example, 20% overlap) to preserve context at chunk boundaries. This reduces the risk of splitting a sentence or concept across two chunks ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).
- Evaluate chunking strategy using offline recall metrics (for example, recall@10) against a labeled evaluation dataset before deploying to production ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Improvement Plan:
- Document the current chunk size, overlap, and chunking method (fixed-size, sentence-boundary, semantic) in the index template comments ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).
- Run an A/B test comparing the current chunking strategy against an alternative. Measure recall@10 and mean reciprocal rank (MRR) on a labeled evaluation dataset ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]

---

### AOSREL16: Corpus Freshness and Drift

Is there a process to detect and remediate corpus drift, where the indexed documents no longer reflect the current state of the source data?

Corpus drift happens when source documents get updated or deleted but the matching chunks in the k-NN index do not. Stale chunks feed the model outdated information and the answers degrade quietly.

Best Practices:
- Implement a change data capture (CDC) pipeline that propagates source document updates and deletions to the k-NN index in near real-time ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Monitor the age of the oldest document in the k-NN index. Alert when the maximum document age exceeds the acceptable staleness threshold ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).
- Schedule a full corpus refresh on a defined cadence (for example, weekly) to catch any documents missed by the CDC pipeline ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Improvement Plan:
- Implement a CDC pipeline using OpenSearch Ingestion or a Lambda-based approach to propagate source document changes to the k-NN index ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Add a corpus freshness metric to the RAG pipeline monitoring dashboard. Alert when freshness falls below the acceptable threshold ([Amazon CloudWatch documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]

---

### AOSREL17: Embedding Version Pinning and Reindexing Triggers

Is the embedding model version pinned in the indexing pipeline, and is there a process to reindex all documents when the embedding model is updated?

Embeddings from different model versions do not live on the same vector space. A query vector from model v2 compared against document vectors from model v1 returns meaningless similarity scores, and retrieval quality drops with no error signal.

Best Practices:
- Pin the embedding model version in the indexing pipeline configuration. Document the model version in the index template metadata ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).
- When updating the embedding model, create a new index with the updated model version and reindex all documents. Validate retrieval quality, then switch query traffic to the new index ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).
- Store the embedding model version as a metadata field on each document. This allows detection of mixed-version indices ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Improvement Plan:
- Audit existing k-NN indices for embedding model version consistency. Identify any indices with mixed-version embeddings and schedule a full reindex ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).
- Add an embedding model version field to the index template and populate it during indexing ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Risk Level: High
Tier: Workload-Specific [RAG/vector]

---

### AOSREL18: Offline Recall Evaluation

Is retrieval quality evaluated offline using a labeled evaluation dataset before deploying changes to the RAG pipeline?

Online A/B testing only catches retrieval quality problems after production users are already affected. Running offline evaluation against a labeled dataset surfaces regressions before they ship.

Best Practices:
- Maintain a labeled evaluation dataset of query-document pairs with relevance judgments. Use it to compute recall@10 and NDCG@10 before and after pipeline changes ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).
- Run offline evaluation as part of the CI/CD pipeline for RAG pipeline changes. Block deployment if recall@10 drops below the baseline ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).
- Update the evaluation dataset quarterly to reflect current query patterns and document corpus ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Improvement Plan:
- Create a labeled evaluation dataset by sampling production queries and having domain experts judge the relevance of retrieved documents ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).
- Integrate offline evaluation into the deployment pipeline. Compute recall@10 and NDCG@10 against the evaluation dataset before each deployment ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]

---

### AOSREL19: Workload Management (WLM) Configuration

Version: 2.18+

Are Workload Management (WLM) query groups configured with CPU and memory limits, is enforcement mode set to `enforced` for production, and are rejection metrics monitored?

WLM groups search traffic into named query groups with configurable CPU and memory limits. If WLM is not in place, a single expensive query or burst from one tenant can exhaust cluster resources and degrade performance for everyone else. WLM in `monitor` mode logs violations but does not enforce limits. In `enforced` mode, WLM rejects queries that exceed the group's resource limits. WLM query groups are available on OpenSearch 2.18 and later.

Best Practices:
- Create WLM query groups for each tenant or query category. Set CPU and memory limits based on observed consumption in `monitor` mode before switching to `enforced` mode ([Workload management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/wlm.html)).
- Switch to `enforced` mode after validating limits in `monitor` mode for at least one week. Monitor rejection rates for the first 48 hours and adjust limits if legitimate queries are being rejected ([Workload management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/wlm.html)).
- Monitor WLM rejection metrics in CloudWatch. Create alarms when rejection rate for any query group exceeds a threshold over a 5-minute window. Correlate rejections with slow log entries to identify inefficient queries ([Workload management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/wlm.html)).

Improvement Plan:
- Enable WLM on OpenSearch 2.18 and later domains. Start in `monitor` mode to observe resource consumption per query group before setting limits ([Workload management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/wlm.html)).
- Create a runbook for handling WLM rejection escalations from tenants. Include steps to temporarily increase limits and investigate the root cause query pattern ([Workload management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/wlm.html)).

Risk Level: Medium
Tier: Workload-Specific [multi-tenant]
Version: 2.18+

---

### AOSREL20: Remote Model Connector Availability Monitoring

Is the availability of remote model connectors (for example, Amazon Bedrock embedding endpoints) monitored, and is there a fallback strategy when the connector is unavailable?

When a remote model connector goes down, the RAG pipeline fails silently. Indexing stalls because new documents cannot be embedded, and queries degrade because the search pipeline cannot generate query vectors. Neither problem shows up in cluster health metrics.

Best Practices:
- Monitor connector availability using a synthetic canary that sends a test embedding request every minute. Alert if the request fails or exceeds the latency SLA ([Amazon CloudWatch Synthetics documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)).
- Implement a fallback strategy for connector unavailability. Queue indexing requests for retry when the connector recovers, or use a cached embedding for query-time failures ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).
- Configure connector retry settings with exponential backoff. Avoid hammering an unavailable endpoint with rapid retries ([Amazon OpenSearch Service documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Improvement Plan:
- Create a CloudWatch Synthetics canary for each remote model connector. Alert when the canary fails ([Amazon CloudWatch Synthetics documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)).
- Document the fallback strategy for connector unavailability in the RAG pipeline runbook ([AWS Well-Architected Framework: Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)).

Risk Level: High
Tier: Workload-Specific [RAG/vector]

See also: AOSSEC17, AOSCOST18

---

## Anti-Patterns

- Deploying a production domain with two Availability Zones. A single AZ failure removes 50% of data node capacity, which can overwhelm the remaining nodes and cause the cluster to stop accepting writes. With three dedicated master nodes split 2/1 across two AZs, losing the AZ with two masters also loses master quorum. Detected by [AOSREL01].
- Running a domain with more than 10 data nodes and no dedicated master nodes. Data nodes handle cluster state management in addition to indexing and search, increasing the risk of instability during high-load events. Detected by [AOSREL02].
- Allowing write-active indices to grow with no rollover policy. A single index accumulates shards larger than 50 GiB, slowing recovery after node failure. When disk space runs low, the cluster enters read-only mode before the team can respond. Detected by [AOSREL08].
- Indexing documents with no retry logic for 429 responses. Bulk queue exhaustion during peak load causes permanent data loss for indexing workloads that do not retry. Detected by [AOSREL09].
- Mixing embeddings from different model versions in the same k-NN index. Similarity scores become inconsistent across documents, and retrieval quality degrades with no error signal to flag the regression. Detected by [AOSREL17].
- Ignoring sustained data-node `JVMMemoryPressure` above 80%. GC pauses increase search latency and the circuit breaker eventually trips, blocking all new indexing requests with HTTP 429 responses. Detected by [AOSREL03].