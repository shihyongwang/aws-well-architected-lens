Last Reviewed: 2026-04

# Operational Excellence

## Scope

Amazon OpenSearch Service (provisioned) requires operators to manage cluster health monitoring, index lifecycle automation, deployment change management, service software updates, and runbook readiness. Unlike Amazon OpenSearch Serverless (AOSS), provisioned domains expose the full cluster control plane, where you configure alarms, slow logs, ISM policies, blue/green deployment windows, Auto-Tune settings, and EventBridge rules.

Core sub-domains cover observability (CloudWatch metrics and alarms, slow logs, EventBridge), automation (ISM, Auto-Tune), infrastructure-as-code, deployment management (blue/green, service software updates), and operational readiness (runbooks, index template governance).

For workloads using OpenSearch Ingestion pipelines, additional observability covers pipeline throughput and dead-letter queue (DLQ) depth. IAM least-privilege for pipeline roles is covered in Pillar 02: Security. For cross-cluster search (CCS) workloads, connection health and query routing configuration require dedicated review.

## Design Principles

1. Instrument every cluster health signal before it becomes an incident. Provisioned domains surface `ClusterStatus.red`, `ClusterIndexWritesBlocked`, `JVMMemoryPressure`, and `FreeStorageSpace` in the `AWS/ES` CloudWatch namespace. Alarms on these metrics are the first line of defense against data loss and write outages.
2. Automate index lifecycle with ISM policies rather than manual operations. Manual rollovers and deletions introduce human error and risk leaving indices unmanaged. ISM policies execute transitions deterministically based on conditions such as index age, size, or document count.
3. Represent every domain configuration in infrastructure-as-code. Drift between the IaC definition and the live domain state is the leading cause of undocumented configuration changes.
4. Treat blue/green deployments as planned maintenance windows, not background events. Configuration changes that trigger a blue/green replacement (instance type changes, major version upgrades, enabling encryption at rest) require pre-change snapshots and post-change smoke tests.
5. Keep service software current within one minor version of the latest available release. Outdated service software accumulates unpatched CVEs and misses performance improvements.

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless | Implication |
|---|---|---|---|
| Cluster health alarms | You configure CloudWatch alarms on `AWS/ES` metrics | No cluster concept; collection-level metrics only | Provisioned requires explicit alarm setup; AOSS abstracts cluster health |
| Index lifecycle management | ISM policies automate rollover, migration, deletion | No ISM; data lifecycle policies provide time-based expiry only | Provisioned supports complex multi-step lifecycle; AOSS supports only time-based expiry |
| Blue/green deployments | Triggered by instance type changes, major upgrades, encryption changes | Not applicable; AWS manages infrastructure | Provisioned operators must plan maintenance windows; AOSS has no equivalent disruption |
| Service software updates | Operator-initiated or auto-scheduled; you control timing | AWS manages all software updates | Provisioned gives update timing control; AOSS removes that control |

See index.md for the full AOS vs. AOSS comparison table.

## Review Questions

### AOSOPS01: Cluster Health Alarm Coverage

Are CloudWatch alarms configured for `ClusterStatus.red`, `ClusterStatus.yellow`, `Nodes`, `JVMMemoryPressure`, `CPUUtilization`, `FreeStorageSpace`, and `ClusterIndexWritesBlocked` in the `AWS/ES` namespace?

`ClusterStatus.red` means at least one primary shard is unassigned and data is unavailable. `ClusterIndexWritesBlocked` means the cluster has entered read-only mode due to low disk space. Both conditions require immediate response.

Best Practices:
- Configure a `ClusterStatus.red` alarm with `Maximum >= 1` over a 1-minute period and route it to an on-call SNS topic ([Recommended CloudWatch alarms for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cloudwatch-alarms.html)).
- Configure a `ClusterIndexWritesBlocked` alarm with `Maximum >= 1` over a 5-minute period. This metric signals that the cluster is rejecting incoming write requests ([Recommended CloudWatch alarms for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cloudwatch-alarms.html)).
- Set `FreeStorageSpace` alarm threshold at 25% of total EBS storage per node. For a 1 TiB node this is 256 GiB. A fixed 20 GiB threshold is appropriate only for small nodes and fires too late on large nodes ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).
- Monitor `JVMMemoryPressure` with a `Maximum >= 95` alarm over a 1-minute period for 3 consecutive times. Optionally add a second alarm at 80% as an early warning before the circuit breaker activates ([Recommended CloudWatch alarms for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cloudwatch-alarms.html)).

Improvement Plan:
- Audit existing CloudWatch alarms against the full recommended alarm list in the OpenSearch Service documentation ([Recommended CloudWatch alarms for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cloudwatch-alarms.html)).
- Add missing alarms for `Nodes`, `MasterJVMMemoryPressure`, `SearchLatency`, `IndexingLatency`, `ThreadpoolWriteQueue`, and `ThreadpoolSearchQueue` to cover master node health, latency regressions, and thread pool saturation ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).
- Route all High-severity alarms to an on-call system via SNS. Route Medium alarms to a team chat channel for async review ([Amazon SNS documentation](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)).

Risk Level: High
Tier: Core

---

### AOSOPS02: Cluster Insights Adoption

Version: 2.17+

Is Cluster Insights enabled to proactively detect shard sizing issues, disk watermark risks, security misconfigurations, and resource-intensive queries?

Cluster Insights is a built-in monitoring feature that analyzes cluster health across nodes, indices, shards, and queries. It surfaces issues such as oversized shards, low disk watermarks, and resiliency gaps along with step-by-step remediation guidance. Insights appear in the AWS Console (Cluster Health tab), OpenSearch Dashboards, and Amazon EventBridge. The Query View extension (2.19+) adds live dashboards, Top N queries, and latency breakdowns. Cluster Insights runs at no additional cost.

Best Practices:
- Enable Cluster Insights on all domains running OpenSearch 2.17 or later. Verify that the latest service software update is applied, as Cluster Insights requires it on 2.17 and 2.19 domains ([Cluster Insights in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cluster-insights.html)).
- Create EventBridge rules that route Cluster Insights events to SNS or a ticketing system. This turns passive console-only alerts into actionable tickets that reach the on-call team ([Cluster Insights in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cluster-insights.html)).
- Review the Cluster Insights 30-day trend graphs weekly to catch slow-moving degradation (gradual shard growth, creeping disk usage) that point-in-time alarms miss ([Cluster Insights in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cluster-insights.html)).

Improvement Plan:
- Audit existing domains for Cluster Insights availability. Enable it on all eligible domains and verify insights are surfacing in the Cluster Health tab ([Cluster Insights in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cluster-insights.html)).
- For domains running OpenSearch 2.19 or later, enable Query View to identify resource-intensive queries that contribute to cluster hotspots ([Cluster Insights in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cluster-insights.html)).

Risk Level: Low
Tier: Core
Version: 2.17+

---

### AOSOPS03: Slow Log Configuration

Are search slow logs and indexing slow logs enabled, and are thresholds set to capture queries and indexing operations that exceed acceptable latency targets?

Slow logs capture queries and indexing operations that exceed configurable time thresholds, providing the per-query timing data needed to diagnose latency regressions in production.

Best Practices:
- Enable search slow logs at the `warn` level for queries exceeding 5 seconds and at the `info` level for queries exceeding 2 seconds ([Monitoring OpenSearch logs](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/createdomain-configure-slow-logs.html)).
- Enable indexing slow logs at the `warn` level for operations exceeding 500 milliseconds ([Monitoring OpenSearch logs](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/createdomain-configure-slow-logs.html)).
- Route slow logs to CloudWatch Logs and create metric filters to count slow query occurrences per hour ([Monitoring OpenSearch logs](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/createdomain-configure-slow-logs.html)).

Improvement Plan:
- Enable slow logs via the OpenSearch Service console or IaC. Set `index.search.slowlog.threshold.query.warn` and `index.indexing.slowlog.threshold.index.warn` at the index level ([Monitoring OpenSearch logs](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/createdomain-configure-slow-logs.html)).
- Create a CloudWatch Logs Insights query to surface the top 10 slowest queries by average latency each day ([Amazon CloudWatch Logs Insights documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html)).

Risk Level: Medium
Tier: Core

---

### AOSOPS04: ISM Policy Coverage

Does every index in the domain have an ISM policy that automates rollover, replica reduction, migration to UltraWarm or Cold storage, and deletion?

Unmanaged indices pile up on hot storage and inflate shard count over time. ISM policies handle retention and lifecycle transitions automatically, removing the need for ad-hoc operator action.

Best Practices:
- Attach an ISM policy to every index template so new indices inherit lifecycle rules automatically ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Configure rollover conditions based on index age (for example, 1 day for log indices) or size (for example, 50 GiB). This keeps shard sizes within the 10–50 GiB range ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Include a delete state with a retention period aligned to your data retention policy. Omitting a delete state causes unbounded index growth ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Improvement Plan:
- Audit all indices for ISM policy attachment using the ISM explain API. Identify unmanaged indices and attach appropriate policies ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Review ISM policy error states in the OpenSearch Dashboards ISM UI. Failed transitions require manual intervention and indicate policy misconfiguration ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Risk Level: High
Tier: Core

See also: AOSREL08, AOSCOST13, AOSSUS03

---

### AOSOPS05: Shard Governance

Are primary shard sizes within the recommended range (10-30 GiB for search workloads, 30-50 GiB for log analytics)? Is the total shard count per node within the applicable limit (1,000 per node through OpenSearch 2.15, 1,000 per 16 GiB JVM heap from 2.17+)? Is there a process to detect and remediate overshard conditions?

The default shard-per-node limit is 1,000. Exceeding it causes new index creation to fail with a `validation_exception`. Shards under 10 GiB burn JVM heap on metadata for very little data. Shards over 50 GiB slow recovery after a node goes down and push JVM pressure up during segment merges. Shard count drives master node memory requirements more than any other factor.

Best Practices:
- Target shard sizes of 10-30 GiB for search-latency-sensitive workloads and 30-50 GiB for write-heavy log analytics workloads. Calculate expected shard count per node before provisioning ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Monitor total shard count per node using the `_cat/shards` API. Poll via a Lambda function and publish a custom CloudWatch metric. Stay below 80% of the applicable limit (1,000 per node through OpenSearch 2.15, 1,000 per 16 GiB JVM heap from 2.17+) ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Use ISM rollover policies to control index size and prevent individual shards from growing beyond 50 GiB. Configure rollover on age or size thresholds ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Improvement Plan:
- Audit current shard sizes using the `_cat/shards` API. Identify shards outside the 10-50 GiB range and plan reindexing or rollover to correct sizing ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Reduce primary shard count on over-sharded indices by reindexing into a new index with fewer shards. Use the shrink API for indices that rolled over and no longer receive writes ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).

Risk Level: High
Tier: Core

See also: AOSREL04, AOSPERF06, AOSSUS06

---

### AOSOPS06: Zone-Aware Shard Allocation

Is zone awareness enabled, and is the data node count set to a multiple of the number of Availability Zones to ensure even shard distribution?

Zone awareness instructs OpenSearch to distribute primary and replica shards across Availability Zones. If zone awareness is off, OpenSearch may place a primary shard and its replica on nodes in the same AZ, and an AZ failure takes out both copies. Zone awareness is a configuration setting distinct from the number of AZs selected for the domain.

Best Practices:
- Enable zone awareness in the domain configuration. Set the data node count to a multiple of the AZ count (for example, 3, 6, or 9 nodes for a 3-AZ domain). OpenSearch then distributes shards evenly ([Configuring a multi-AZ domain in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-multiaz.html)).
- Verify zone awareness is active by checking the `_cat/nodes` API. Confirm that nodes are distributed across all configured AZs ([Configuring a multi-AZ domain in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-multiaz.html)).
- Use three AZs for production domains. A two-AZ deployment loses 50% of data node capacity on AZ failure, which can overwhelm the remaining nodes. With three dedicated master nodes split 2/1 across two AZs, losing the AZ with two masters also loses master quorum ([Configuring a multi-AZ domain in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-multiaz.html)).

Improvement Plan:
- Audit the domain configuration for zone awareness status. Enable it if disabled. Note that enabling zone awareness on an existing domain triggers a blue/green deployment ([Configuring a multi-AZ domain in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-multiaz.html)).
- Adjust data node count to a multiple of the AZ count after enabling zone awareness to ensure even shard distribution ([Configuring a multi-AZ domain in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-multiaz.html)).

Risk Level: High
Tier: Core

---

### AOSOPS07: Infrastructure-as-Code Usage

Is the domain configuration defined in infrastructure-as-code using `AWS::OpenSearchService::Domain` (or `AWS::Elasticsearch::Domain` for legacy Elasticsearch domains)?

Manual console changes create configuration drift that is invisible to code review and difficult to reproduce. IaC puts every configuration change through code review and version control, making it reproducible after a disaster recovery event.

Best Practices:
- Define all domain properties in `AWS::OpenSearchService::Domain` CloudFormation resources or equivalent IaC tool resources. Include instance type, node count, EBS configuration, encryption settings, and access policy ([AWS CloudFormation resource type reference for OpenSearch Service](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchservice-domain.html)).
- Store IaC in version control and require pull request review for all domain configuration changes ([AWS Well-Architected Framework: Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)).
- Use CloudFormation drift detection to identify manual changes that diverge from the stack definition ([Detecting unmanaged configuration changes to stacks and resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html)).

Improvement Plan:
- Import existing manually-created domains into CloudFormation using a change set with `--change-set-type IMPORT` or use the AWS IaC Generator to generate a CloudFormation template from existing resources. Alternatively, recreate the domain from IaC with a blue/green migration ([AWS CloudFormation resource import documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/resource-import.html)).
- Run CloudFormation drift detection on a weekly schedule via EventBridge and alert on detected drift ([Detecting unmanaged configuration changes to stacks and resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html)).

Risk Level: Medium
Tier: Core

---

### AOSOPS08: CloudTrail Data Events for OpenSearch

Are CloudTrail data events enabled for the OpenSearch domain to capture document-level API calls for compliance or PII audit requirements?

CloudTrail management events capture control-plane operations (domain creation, policy changes). Data events capture data-plane operations (index, search, delete document). For workloads subject to compliance requirements, data events give you the audit trail you need to demonstrate access control enforcement.

Best Practices:
- Enable CloudTrail data events for the OpenSearch domain endpoint and route them to a dedicated S3 bucket with object lock enabled ([Auditing Amazon OpenSearch Service domains with AWS CloudTrail](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudtrailauditing.html)).
- Retain CloudTrail logs for the period required by your compliance framework (for example, 7 years for PCI DSS) ([AWS CloudTrail documentation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)).

Improvement Plan:
- Enable data event logging in the CloudTrail console under the trail configuration for the relevant AWS account and region ([Auditing Amazon OpenSearch Service domains with AWS CloudTrail](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudtrailauditing.html)).
- Create CloudWatch Logs metric filters on the CloudTrail log group to alert on unauthorized access attempts (HTTP 403 responses) ([Auditing Amazon OpenSearch Service domains with AWS CloudTrail](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudtrailauditing.html)).

Risk Level: Medium
Tier: Workload-Specific [compliance/PII]

---

### AOSOPS09: Blue/Green Deployment Awareness

Does the team understand which configuration changes trigger a blue/green deployment, and is there a pre-change snapshot and post-change smoke test procedure?

Blue/green deployments provision a new cluster, migrate data, then decommission the old cluster. During migration, the domain remains available but write throughput may drop. Changes that trigger blue/green include instance type changes, major version upgrades, enabling encryption at rest, and changing the number of Availability Zones. For large clusters (30 or more data nodes), select the Capacity Optimized deployment strategy. It attempts a full swap first, then falls back to sequential batch replacement if the AZ lacks capacity, preventing deployment rejections that would otherwise block the change.

Best Practices:
- Take a manual snapshot before any configuration change that triggers a blue/green deployment. Automated snapshots run on an hourly schedule and do not capture state at the moment of the change ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).
- Monitor the domain status using the `DescribeDomain` API or the OpenSearch Service console during blue/green deployments. The domain transitions through `Processing` and returns to `Active` when complete ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).
- Schedule blue/green-triggering changes during low-traffic windows and notify downstream consumers of potential latency increases ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).
- For clusters with 30 or more data nodes, select the Capacity Optimized deployment strategy in the domain configuration. This prevents deployment failures caused by insufficient AZ capacity and eliminates the need to retry during off-peak hours or in a different AZ ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).

Improvement Plan:
- Review the list of configuration changes that trigger blue/green deployments in the OpenSearch Service documentation. Add this list to your change management runbook ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).
- Implement a post-change smoke test that verifies cluster health is green, shard count matches expectations, and a sample query returns expected results ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).
- For large clusters, evaluate switching from the default Full Swap strategy to Capacity Optimized. Note that Capacity Optimized batch fallback takes longer to complete than a successful full swap ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).

Risk Level: High
Tier: Core

See also: AOSREL01

---

### AOSOPS10: Snapshot Lifecycle Management

Are automated snapshot retention policies configured, is the snapshot repository health monitored, and is snapshot restorability tested on a defined cadence?

OpenSearch Service takes automated hourly snapshots and retains them for 14 days. Automated snapshots are sufficient for point-in-time recovery within the retention window but do not provide a restore point for changes between snapshot intervals. A snapshot that has never been restored is an assumption, not a backup. The only proof that a snapshot works is a successful restore.

Best Practices:
- Take a manual snapshot before every configuration change that triggers a blue/green deployment, version upgrade, or ISM policy change. Store manual snapshots in a dedicated S3 bucket with versioning enabled ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).
- Monitor the automated snapshot repository status using the `_snapshot` API. Alert when the most recent automated snapshot is older than 2 hours, which indicates a repository access failure ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).
- Test snapshot restorability quarterly by restoring a recent snapshot to a non-production domain and verifying document counts match the source domain ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).

Improvement Plan:
- Add S3 lifecycle rules to the manual snapshot bucket to delete snapshots older than the RPO. This prevents unbounded S3 storage growth from manual snapshots ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).
- Automate snapshot verification by restoring to a temporary domain on a weekly schedule using a Lambda function triggered by EventBridge. Document the restore test results in the operational runbook ([AWS Lambda documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)).

Risk Level: High
Tier: Core

See also: AOSREL06, AOSCOST11

---

### AOSOPS11: Auto-Tune Configuration

Is Auto-Tune enabled, and are maintenance windows configured to avoid peak traffic periods?

Auto-Tune adjusts JVM heap size, JVM young generation settings, queue sizes, cache sizes, and request size thresholds based on observed workload patterns. Nondisruptive changes apply immediately. JVM heap and young generation changes are scheduled during the domain's off-peak window.

Best Practices:
- Auto-Tune is enabled by default on new domains. Verify it is not disabled on existing domains and that an off-peak window is configured for blue/green changes ([Auto-Tune for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/auto-tune.html)).
- Configure the off-peak window to align with your lowest-traffic period. Auto-Tune schedules JVM heap and JVM young generation changes (which require blue/green) during this window. Queue and cache adjustments apply immediately and do not disrupt traffic ([Auto-Tune for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/auto-tune.html)).
- Review Auto-Tune scheduled actions in the OpenSearch Service console to confirm changes are being applied and to audit what was changed ([Auto-Tune for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/auto-tune.html)).

Improvement Plan:
- Enable Auto-Tune via the domain configuration console or IaC. Set a maintenance window of at least 2 hours during off-peak hours ([Auto-Tune for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/auto-tune.html)).
- After enabling Auto-Tune, monitor `SearchLatency` and `IndexingLatency` over the following 7 days to confirm performance improvement ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Risk Level: Medium
Tier: Core

See also: AOSPERF15, AOSSUS05

---

### AOSOPS12: Service Software Update Management

Is the domain running the latest available service software, and is there a process to apply updates within a defined SLA?

Service software updates deliver security patches, bug fixes, and performance improvements. Domains running outdated service software are excluded from new features and accumulate unpatched CVEs.

Best Practices:
- Check the domain's service software version in the OpenSearch Service console monthly. Apply available updates within 30 days of release ([Service software updates in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/service-software.html)).
- Enable optional automatic service software updates for non-production domains to validate update behavior before applying to production ([Service software updates in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/service-software.html)).
- Subscribe to the AWS Health Dashboard for OpenSearch Service notifications to receive advance notice of mandatory updates ([AWS Health documentation](https://docs.aws.amazon.com/health/latest/ug/what-is-aws-health.html)).

Improvement Plan:
- Create an EventBridge rule that triggers on `AWS Health` events for OpenSearch Service and routes notifications to your operations team ([Amazon EventBridge documentation](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)).
- Document the service software update procedure in your runbook, including pre-update snapshot, update initiation, and post-update health verification steps ([Service software updates in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/service-software.html)).

Risk Level: Medium
Tier: Core

---

### AOSOPS13: Operational Runbooks

Does the team have documented runbooks for the five common operational scenarios: cluster red status, disk watermark breach, JVM circuit breaker trip, failed ISM policy transition, and blue/green deployment failure?

A well-maintained runbook lets any on-call engineer resolve common incidents independently, cutting mean time to resolution (MTTR).

Best Practices:
- Maintain runbooks in a version-controlled wiki or runbook system. Link each runbook to the corresponding CloudWatch alarm so on-call engineers can access it directly from the alarm notification ([AWS Well-Architected Framework: Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)).
- Test runbooks quarterly by simulating the failure condition in a non-production domain and verifying the runbook steps resolve the issue ([AWS Well-Architected Framework: Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)).
- Include escalation paths and AWS Support contact procedures in each runbook for scenarios that require AWS involvement ([AWS Support documentation](https://docs.aws.amazon.com/awssupport/latest/user/getting-started.html)).

Improvement Plan:
- Create runbooks for cluster red status recovery, disk watermark breach response, JVM circuit breaker reset, ISM policy error remediation, and blue/green deployment rollback ([AWS Well-Architected Framework: Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)).
- Attach runbook links to CloudWatch alarm descriptions so they appear in SNS notifications ([Amazon CloudWatch documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)).

Risk Level: Medium
Tier: Core

---

### AOSOPS14: Index Template Governance

Is there a governance process for index template changes, including review, testing in a non-production domain, and rollout procedures?

Index templates define mappings, settings, and aliases for new indices. A bad template change, say flipping a field from `keyword` to `text`, can trigger mapping conflicts that block indexing and force a full reindex to fix.

Best Practices:
- Store all index templates in version control and require peer review before applying changes to production ([Index templates in OpenSearch](https://opensearch.org/docs/latest/index-management/index-templates/)).
- Test template changes in a non-production domain with a representative data sample before applying to production ([Index templates in OpenSearch](https://opensearch.org/docs/latest/index-management/index-templates/)).
- Use composable index templates (`_component_template`) to separate mapping, settings, and alias concerns, reducing the blast radius of a single template change ([Index templates in OpenSearch](https://opensearch.org/docs/latest/index-management/index-templates/)).

Improvement Plan:
- Audit existing index templates for undocumented dynamic mapping (`dynamic: true`). Replace with explicit mappings to prevent unexpected field type inference ([Explicit mapping in OpenSearch](https://opensearch.org/docs/latest/field-types/mappings/)).
- Implement a CI/CD pipeline step that validates index template JSON against a schema before deployment ([AWS Well-Architected Framework: Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)).

Risk Level: Medium
Tier: Workload-Specific [multi-tenant]

---

### AOSOPS15: OpenSearch Ingestion Pipeline Observability

Are OpenSearch Ingestion pipelines monitored for throughput, latency, DLQ depth, and error rates?

OpenSearch Ingestion pipelines run as managed Data Prepper instances. Pipeline failures can silently drop data if DLQ depth is not monitored. Throughput metrics indicate whether the pipeline is keeping pace with the upstream source.

Best Practices:
- Monitor `recordsIn`, `recordsOut`, and `recordsFailed` metrics for each pipeline in CloudWatch. A growing gap between `recordsIn` and `recordsOut` indicates backpressure or processing errors ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Monitor `e2eLatency` to detect processing delays even when record counts look healthy. A pipeline that processes every record but takes 30 minutes per batch still violates near-real-time ingestion SLAs ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Set pipeline capacity (OCU count) based on peak ingestion throughput requirements. Under-provisioned pipelines cause backpressure that propagates to upstream producers ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).

Improvement Plan:
- Create CloudWatch dashboards for each pipeline showing `recordsIn`, `recordsOut`, `recordsFailed`, and DLQ depth over a 24-hour rolling window ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Implement DLQ resync procedures in your runbook. Parse failed records, correct the root cause, and replay from the DLQ ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).

Risk Level: Medium
Tier: Core

See also: AOSSEC18

---

### AOSOPS16: EventBridge Event Rule Configuration

Are EventBridge rules configured to capture OpenSearch Service domain events (domain creation, deletion, configuration changes, service software update availability)?

OpenSearch Service publishes domain lifecycle events to EventBridge. If no event rules exist, configuration changes and software update notifications stay buried in the console and never reach the operations team.

Best Practices:
- Create EventBridge rules for `AWS Health` events with source `aws.health` and service `OPENSEARCH` to capture service software update notifications and maintenance window announcements ([Amazon EventBridge documentation](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)).
- Create EventBridge rules for OpenSearch Service API calls via CloudTrail to capture domain configuration changes. Route to SNS for operations team notification ([Amazon EventBridge documentation](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)).
- Test event rules by triggering a non-destructive configuration change (for example, adding a tag) and verifying the notification is received ([Amazon EventBridge documentation](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)).

Improvement Plan:
- Audit existing EventBridge rules for OpenSearch Service coverage. Add rules for any missing event types ([Amazon EventBridge documentation](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)).
- Route EventBridge notifications to a ticketing system to create change records automatically for audit purposes ([Amazon EventBridge documentation](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)).

Risk Level: Low
Tier: Core

---

### AOSOPS17: Cross-Cluster Search Configuration

Are cross-cluster search (CCS) connections configured with appropriate timeout settings, and is connection health monitored?

CCS allows a local domain to query indices on remote domains. Misconfigured connection timeouts or unhealthy remote connections cause CCS queries to fail or return partial results. The caller may not receive a clear error message.

Best Practices:
- Configure CCS connections with explicit timeout values aligned to your query SLA. The default timeout is too long for latency-sensitive workloads that require sub-second responses ([Cross-cluster search for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cross-cluster-search.html)).
- Monitor remote connection health using the `_remote/info` API. Alert when a connection is not in `Active` state or when the connection count drops to zero ([Cross-cluster search for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cross-cluster-search.html)).
- Ensure the remote domain's access policy permits the local domain's IAM role to execute search requests ([Cross-cluster search for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cross-cluster-search.html)).

Improvement Plan:
- Document all CCS connections in your IaC and include connection health checks in your operational runbook ([Cross-cluster search for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cross-cluster-search.html)).
- Create a synthetic monitor that executes a CCS query every 5 minutes and alerts if the query fails or exceeds the latency SLA ([Amazon CloudWatch Synthetics documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)).

Risk Level: Medium
Tier: Workload-Specific [cross-cluster]

---

### AOSOPS18: Custom Package Lifecycle Management

Are custom packages (synonym files, stop word lists, custom dictionaries) versioned in S3, updated via the correct procedure, validated for compatibility before version upgrades, and reviewed on a quarterly schedule?

Custom packages are uploaded to S3 and associated with a domain. Overwriting an S3 object in an unversioned bucket makes rollback impossible. Uploading a new file to S3 does not refresh the analyzer automatically. The package association must be updated in OpenSearch Service to apply the change.

Best Practices:
- Enable S3 versioning on the custom package bucket. Use versioned object keys (for example, `synonyms-v3.txt`) and track the active version in IaC ([Custom packages for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/custom-packages.html)).
- Follow the update procedure: (1) upload the new package to S3, (2) update the package association in OpenSearch Service. On Elasticsearch 7.8 and later (including all OpenSearch versions), search analyzers configured with `updateable: true` refresh automatically after association update. For other analyzers, close and reopen the index. Verify with the `_analyze` API ([Custom packages for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/custom-packages.html)).
- Validate custom packages against the target OpenSearch version in a non-production domain before upgrading production. Review synonym files quarterly with domain experts ([Custom packages for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/custom-packages.html)).

Improvement Plan:
- Audit the custom package S3 bucket for versioning. Enable it if absent. Document the current package version for each domain in IaC ([Amazon S3 versioning documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)).

Risk Level: Medium
Tier: Workload-Specific [custom packages]

---

### AOSOPS19: Elasticsearch End-of-Life Status

Is the domain running an Elasticsearch version that has reached end-of-life, and is there a migration plan to OpenSearch?

Multiple Elasticsearch versions have reached or are approaching end of support. ES 1.5, 2.3, 5.1–5.5, 6.0–6.7, and 7.1–7.8 ended standard support on November 7, 2025. They enter end of extended support on November 7, 2026. ES 5.6 extended support runs through November 7, 2028. ES 6.8, 7.9, and 7.10 have no announced end-of-support date. Regardless of support status, migrate all Elasticsearch versions to OpenSearch to access current features and security patches. See the [Elasticsearch version support schedule](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html) for the latest dates.

Best Practices:
- Check the current domain engine version in the OpenSearch Service console. If the domain runs Elasticsearch 7.10 or earlier, plan an upgrade to OpenSearch ([Supported versions of OpenSearch and Elasticsearch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)).
- Review the Elasticsearch-to-OpenSearch migration guide for breaking changes in query DSL, API endpoints, and client library compatibility before upgrading ([Upgrading Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html)).
- Test client applications against an OpenSearch domain in a non-production environment before upgrading production ([Upgrading Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html)).

Improvement Plan:
- Create an upgrade plan with a target OpenSearch version, upgrade path (no version skipping), and rollback procedure ([Upgrading Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html)).
- Replace Elasticsearch client libraries with their OpenSearch equivalents (`elasticsearch-py` → `opensearch-py`, `elasticsearch-java` → `opensearch-java`, `elasticsearch-js` → `opensearch-js`) before upgrading the domain. These are drop-in replacements for the majority of migration scenarios ([OpenSearch clients documentation](https://opensearch.org/docs/latest/clients/)).
- Review the OpenSearch breaking changes documentation for each version in the upgrade path. Enable deprecation logging on the source domain to identify queries using removed syntax ([Upgrading Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html)).

Risk Level: High
Tier: Core

---

### AOSOPS20: Upgrade Path Planning

Is the upgrade path from the current version to the target version documented, and does it avoid skipping major versions?

OpenSearch Service does not support skipping major versions during upgrades. Upgrading from Elasticsearch 7.10 to OpenSearch 2.x requires an intermediate upgrade to OpenSearch 1.x.

Best Practices:
- Document the full upgrade path from the current version to the target version. Include each intermediate version and the estimated time for each step ([Upgrading Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html)).
- Use the in-place upgrade feature for both minor and major version upgrades. Take a manual snapshot before each upgrade as a rollback option in case the upgrade needs to be reversed ([Upgrading Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html)).
- Verify that the target version supports all features and plugins used by the domain before starting the upgrade ([Supported versions of OpenSearch and Elasticsearch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)).

Improvement Plan:
- Use the OpenSearch Service upgrade dry-run feature to identify issues before executing the upgrade ([Upgrading Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html)).
- Schedule each upgrade step during a maintenance window with a rollback plan that uses the pre-upgrade snapshot ([Upgrading Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html)).

Risk Level: High
Tier: Core

---

### AOSOPS21: Pre-Upgrade Manual Snapshot

Is a manual snapshot taken immediately before each upgrade, and is the snapshot verified as restorable?

Automated snapshots run on an hourly schedule and do not capture state at the moment of the upgrade. A manual snapshot taken immediately before the upgrade provides a known-good restore point if the upgrade fails or causes data corruption. For general snapshot retention and repository health monitoring, see [AOSOPS10].

Best Practices:
- Take a manual snapshot to a dedicated S3 bucket immediately before each upgrade. Verify the snapshot status is `SUCCESS` before proceeding ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).
- Retain the pre-upgrade snapshot for at least 30 days after the upgrade completes to allow for delayed issue detection ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).

Improvement Plan:
- Add a pre-upgrade snapshot step to the upgrade runbook with a verification check before proceeding ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).
- Automate snapshot verification by restoring to a temporary domain and running a document count check against the original ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).

Risk Level: High
Tier: Core

See also: AOSREL06

---

### AOSOPS22: Post-Upgrade Smoke Test Validation

Is there a documented smoke test procedure that validates cluster health, shard allocation, and query correctness after each upgrade?

Upgrades can introduce subtle behavioral changes that are not immediately visible in cluster health metrics. A smoke test that exercises representative queries and verifies expected results catches regressions before they affect production users.

Best Practices:
- Execute a smoke test immediately after each upgrade. Verify cluster health is green, shard count matches the pre-upgrade count, and a representative sample query returns expected results ([Upgrading Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html)).
- Include latency assertions in the smoke test. A query that returns correct results but takes 10x longer than before the upgrade indicates a performance regression ([Upgrading Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html)).
- Automate the smoke test and integrate it into the upgrade runbook ([AWS Well-Architected Framework: Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)).

Improvement Plan:
- Create a smoke test script that queries the `_cluster/health` API, the `_cat/shards` API, and a representative search endpoint. Assert expected values for each ([Upgrading Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html)).
- Define rollback criteria in the upgrade runbook. If the smoke test fails within 1 hour of upgrade completion, initiate rollback from the pre-upgrade snapshot ([Creating index snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).

Risk Level: Medium
Tier: Core

---

### AOSOPS23: Deployment Model Selection

Has the team evaluated whether provisioned domains or AOSS is the appropriate deployment model for the workload, based on feature requirements, cost model, and operational overhead?

Provisioned domains and AOSS have different cost models, feature sets, and operational overhead. Provisioned domains incur instance-hour charges on intermittent workloads. AOSS lacks ISM and custom packages, which blocks certain workloads.

Best Practices:
- Use provisioned domains for workloads that require ISM policies, custom packages, cross-cluster replication, dedicated master nodes, or document-level FGAC ([Comparing OpenSearch Service and OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-comparison.html)).
- Use AOSS for workloads with unpredictable or intermittent traffic patterns where the serverless scaling model reduces idle costs ([What is Amazon OpenSearch Serverless?](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)).
- Compare the cost of provisioned Reserved Instances against AOSS OCU pricing for your expected workload volume before committing to a deployment model ([Amazon OpenSearch Service pricing](https://aws.amazon.com/opensearch-service/pricing/)).

Improvement Plan:
- Complete the deployment model selection checklist in the AOS vs. AOSS comparison table in index.md before provisioning a new domain ([Comparing OpenSearch Service and OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-comparison.html)).
- Re-evaluate the deployment model annually as workload patterns and AOSS feature availability evolve ([Comparing OpenSearch Service and OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-comparison.html)).

Risk Level: Medium
Tier: Core

---

### AOSOPS24: OpenSearch Ingestion Native RDS/Aurora Integration

Is the OpenSearch Ingestion pipeline using the native RDS/Aurora source plugin for database change data capture (CDC), rather than a custom Lambda-based approach?

The native RDS/Aurora source plugin in OpenSearch Ingestion handles CDC with built-in retry logic, DLQ support, and IAM-based authentication. Custom Lambda-based CDC implementations require managing retry logic, error handling, and scaling independently.

Best Practices:
- Use the `rds` source plugin in OpenSearch Ingestion for CDC from Amazon RDS or Aurora. It supports MySQL binary log replication and PostgreSQL WAL-based logical replication ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Configure the pipeline with an S3 DLQ to capture failed records for replay ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Monitor `recordsFailed` and DLQ depth metrics to detect CDC processing errors ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).

Improvement Plan:
- Migrate existing Lambda-based CDC pipelines to OpenSearch Ingestion native source plugins. Validate data fidelity by comparing document counts before and after migration ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Test DLQ resync by intentionally failing a batch of records and verifying they appear in the DLQ and can be replayed ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).

Risk Level: Medium
Tier: Workload-Specific [OpenSearch Ingestion pipelines]

---

### AOSOPS25: Pipeline DLQ and Resync Testing

Is the OpenSearch Ingestion pipeline DLQ tested for correct failure capture and resync behavior? (See also [AOSOPS24] for DLQ configuration guidance.)

A DLQ that is configured but never tested may silently fail to capture records due to IAM permission errors or S3 bucket policy misconfigurations. Untested DLQs provide false confidence in data durability.

Best Practices:
- Test DLQ capture by sending a malformed record through the pipeline and verifying it appears in the DLQ S3 bucket ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Document the DLQ resync procedure. Parse failed records from S3, correct the root cause, and replay using the pipeline's resync capability ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Monitor DLQ depth with a CloudWatch alarm. Alert when DLQ depth exceeds zero to catch failures immediately ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).

Improvement Plan:
- Add DLQ testing to the pipeline deployment runbook. Run a DLQ test after each pipeline configuration change ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Create a CloudWatch alarm on DLQ depth and route it to the operations team SNS topic ([Amazon CloudWatch documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)).

Risk Level: Medium
Tier: Workload-Specific [OpenSearch Ingestion pipelines]

---

## Anti-Patterns

- Configuring CloudWatch alarms only on `ClusterStatus.red` and ignoring `ClusterIndexWritesBlocked`. The cluster enters read-only mode and rejects all write requests before `ClusterStatus.red` is triggered. Detected by [AOSOPS01].
- Managing index lifecycle manually (ad-hoc rollovers, manual deletions). This creates gaps in retention coverage and accumulates unmanaged indices that exhaust hot storage. Detected by [AOSOPS04].
- Allowing indices to grow with no shard size governance. A single index accumulates shards larger than 50 GiB, slowing recovery after node failure. When shard count per node approaches 1,000, new index creation fails. Detected by [AOSOPS05].
- Configuring provisioned domains through the console and skipping IaC. This creates configuration drift that is invisible to code review and cannot be reproduced after a disaster recovery event. Detected by [AOSOPS07].
- Initiating a blue/green deployment with no pre-change manual snapshot and no verified restore test. This leaves no verified restore point if the deployment fails or causes data corruption. Detected by [AOSOPS10].
- Running Elasticsearch 7.10 or earlier with no migration plan. This accumulates unpatched CVEs and blocks access to OpenSearch features. Detected by [AOSOPS19].