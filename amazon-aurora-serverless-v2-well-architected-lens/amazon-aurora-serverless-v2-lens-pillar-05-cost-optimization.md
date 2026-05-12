Last Reviewed: 2026-04

# Cost Optimization

## Scope

Aurora Serverless v2 charges per ACU-hour consumed, with costs scaling continuously as the cluster adjusts capacity. Operators do not select instance types. Cost management centers on ACU range configuration (minimum and maximum), storage configuration (Standard vs. I/O-Optimized), backup retention, reader instance count, and feature-level costs (RDS Proxy, Global Database, and Data API). The minimum ACU determines the idle cost floor. The maximum ACU determines the peak cost ceiling. The gap between the two defines the scaling range and the billing variability.

Core sub-domains cover cost allocation tagging, minimum ACU right-sizing for idle cost, maximum ACU right-sizing, and scale-to-zero for non-production environments. Additional sub-domains cover I/O-Optimized vs. Standard storage cost analysis, AWS Budgets and anomaly detection, backup retention cost management, Aurora cloning for dev/test, reader instance cost governance, and Serverless v2 vs. provisioned cost comparison.

For workloads using Aurora Global Database, RDS Proxy, or the Data API, additional cost considerations apply to cross-region replication charges, proxy instance pricing, and per-request API billing.

## Design Principles

1. Set the minimum ACU to the lowest value that meets cold-start latency requirements. The minimum ACU defines the capacity floor that incurs charges at all times.
2. Tag every Aurora cluster with cost allocation tags before deployment. If tags are missing, cost attribution to teams, applications, or environments requires manual reconciliation against instance identifiers in the billing report.
3. Use Aurora cloning instead of snapshot-restore for development and test environments. Cloning creates a full copy in minutes using copy-on-write, with no storage cost until the clone diverges from the source. Snapshot-restore copies all data immediately and incurs full storage charges from the start.
4. Evaluate I/O-Optimized storage when I/O charges exceed 25% of the total Aurora bill. Switching removes per-I/O charges, making I/O costs predictable regardless of query volume.
5. Review ACU consumption patterns monthly. The maximum ACU is a ceiling, not a cost commitment. A cluster with maximum 128 ACU that never scales above 4 ACU is not over-provisioned. But a cluster with minimum 16 ACU whose p5 consumption is 2 ACU pays for 14 ACU of idle capacity in every billing period.

## Serverless v2 vs. Provisioned Contrast

| Feature/Behavior | Aurora Serverless v2 | Aurora Provisioned | Implication |
|---|---|---|---|
| Pricing model | ACU-hours consumed (continuous scaling) | Instance-hours (fixed capacity) | Serverless v2 costs vary with load. Provisioned costs are fixed regardless of utilization |
| Idle cost floor | Minimum ACU x hours (can be as low as 0.5 ACU, or 0 ACU with scale-to-zero) | Full instance-hour charge even when idle | Serverless v2 has a lower idle floor. Provisioned pays the same whether busy or idle |
| Reserved capacity | Not available for Serverless v2 | Reserved Instances and Savings Plans reduce per-hour cost | Provisioned benefits from long-term commitments. Serverless v2 is pay-as-you-go only |
| Storage pricing | Standard (pay-per-I/O) or I/O-Optimized (included) | Standard (pay-per-I/O) or I/O-Optimized (included) | Same storage options for both |
| Scale-to-zero | Available (0 ACU minimum). Cluster pauses after idle timeout | Not available. Instance runs continuously | Serverless v2 incurs no compute cost while paused. Provisioned cannot pause |
| Reader cost | Each reader scales independently. Pay only for consumed ACU | Each reader pays full instance-hour | Serverless v2 readers cost less during low-traffic periods. Provisioned readers cost the same always |

See index.md for the full Serverless v2 vs. Provisioned comparison table.

## Review Questions

### AASCOST01: Cost Allocation Tags

Do all Aurora Serverless v2 clusters have cost allocation tags applied, and are those tags activated in AWS Cost Explorer?

Aurora costs appear as a single RDS line item in the billing report. If cost allocation tags are missing, the team must manually reconcile costs against cluster identifiers in the billing report. Tags enable automated cost reporting and per-team chargebacks in AWS Cost Explorer.

Best Practices:
- Apply cost allocation tags (e.g., `Environment`, `Team`, `Application`, `CostCenter`) to every Aurora cluster at creation time. Include tags in the IaC template so they are applied consistently ([Tagging Amazon RDS resources](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Tagging.html)).
- Activate the tags in the AWS Billing and Cost Management console. Tags are not visible in Cost Explorer until they are activated. Activation takes up to 24 hours to propagate ([Activating user-defined cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/activating-tags.html)).
- Use AWS Config rules to detect clusters missing required tags. Enforce tagging via SCP or IAM condition keys that deny `rds:CreateDBCluster` unless required tags are present ([Tagging Amazon RDS resources](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Tagging.html)).

Improvement Plan:
- Audit existing clusters for missing or inconsistent tags using `aws rds describe-db-clusters` and filtering for absent tag keys. Tag untagged clusters and activate the tags in the AWS Billing and Cost Management console ([Tagging Amazon RDS resources](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Tagging.html)).
- Create a Cost Explorer report filtered by the `Application` tag. Verify that all Aurora costs are attributed to a known application.

Risk Level: Medium
Tier: Core

---

### AASCOST02: Minimum ACU Right-Sizing for Idle Cost

Is the minimum ACU set to the lowest value that meets the workload's cold-start latency requirement?

The minimum ACU is the idle cost floor. Each ACU above the required minimum adds cost during idle periods. For example, a cluster with minimum ACU of 8 costs 16x more during idle than a cluster with minimum ACU of 0.5. The tradeoff is cold-start latency. A higher minimum ACU keeps more memory warm, reducing time to serve the first query after an idle period. `max_connections` is derived from the configured maximum ACU, not the minimum. Raising the minimum ACU does not increase the connection limit ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).

Best Practices:
- Set the minimum ACU to 0.5 for workloads that can tolerate a brief warm-up period after idle. This is the lowest non-zero value and provides the lowest idle cost ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Look up `max_connections` for the configured maximum ACU in the Serverless v2 capacity documentation. If the application's peak connection count reaches 80% of that limit, raise the maximum ACU (not the minimum) and reboot to apply the new `max_connections` value (AASPERF04) ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Monitor `ServerlessDatabaseCapacity` over a 30-day period. If the p5 (5th percentile) consumption exceeds the minimum ACU by more than 2 ACU, the minimum is set correctly. If the p5 equals the minimum for all observed periods, lower the minimum ACU and measure cold-start latency before and after ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).

Improvement Plan:
- Query CloudWatch for the p5 `ServerlessDatabaseCapacity` over the past 30 days. If the p5 exceeds the current minimum by more than 2 ACU, the minimum is set correctly. If the p5 equals the minimum for all measured periods, lower the minimum by 50% and measure cold-start latency for 7 days to quantify the tradeoff ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Document the rationale for the minimum ACU in the IaC template or operational runbook so future reviewers understand why the value was chosen.

Risk Level: Medium
Tier: Core

---

### AASCOST03: Maximum ACU Right-Sizing

Is the maximum ACU reviewed quarterly to confirm it reflects actual peak requirements rather than an arbitrary large number?

The maximum ACU is not a cost commitment. You only pay for ACU consumed, not the maximum. An unreviewed maximum leaves capacity planning gaps undetected. A maximum ACU of 256 on a cluster that peaked at 16 ACU means a spike to 64 ACU is within bounds and doubles the monthly bill. Make the maximum ACU a deliberate choice based on observed peaks plus headroom, not a default.

Best Practices:
- Set the maximum ACU based on observed peak `ServerlessDatabaseCapacity` plus 20-50% headroom for traffic spikes. Review the maximum after every major application release or traffic pattern change (AASPERF01) ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Create an AWS Budgets alert that triggers when Aurora costs exceed the expected monthly amount. This catches scenarios where the cluster scales to a higher ACU than anticipated for 24 hours or more ([AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)).
- Document the maximum ACU rationale (e.g., "peak observed was 24 ACU during Black Friday 2025, maximum set to 32 ACU to provide 33% headroom") in the IaC template or operational runbook.

Improvement Plan:
- Query CloudWatch for the peak `ServerlessDatabaseCapacity` over the past 90 days. If the peak is below 50% of the configured maximum, determine whether the high ceiling is intentional for future growth. If not, reduce it to observed peak plus 20% headroom ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Set a CloudWatch alarm at 70% of the maximum ACU (AASPERF01). The same alarm serves as both a performance early warning and a cost early warning.

Risk Level: Low
Tier: Core

---

### AASCOST04: Scale-to-Zero for Non-Production Environments

Are non-production clusters (development, staging, QA) configured with scale-to-zero (0 ACU minimum) so they incur no compute cost during idle periods?

Serverless v2 supports scaling to 0 ACU, where the cluster pauses compute after a configurable idle timeout. While paused, you pay only for storage. For development and test clusters active only during business hours (10 hours per day, 5 days per week), scale-to-zero reduces compute costs by 70% compared to a minimum ACU of 0.5. The tradeoff is a resume delay when the first connection arrives after pausing. Resume takes 15 seconds. If paused for more than 24 hours, Aurora places the cluster into a deeper sleep and resume takes 30 seconds. AWS recommends client connection timeouts exceeding 15 seconds for scale-to-zero workloads ([Aurora Serverless v2 auto-pause](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)).

Best Practices:
- Set the minimum ACU to 0 and configure the idle timeout to match the team's work schedule for all non-production clusters. The cluster pauses automatically after the timeout period with no active connections ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Communicate the resume behavior to development teams. Set client connection timeouts above 15 seconds (AWS recommendation). For clusters idle more than 24 hours, use 30 seconds or more to cover the deeper sleep resume. Adjust CI/CD timeouts accordingly ([Aurora Serverless v2 auto-pause](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)).
- Do not use scale-to-zero for production clusters unless the workload genuinely has extended idle periods (hours or days) and the cold-start latency is acceptable. For production clusters with continuous traffic, scale-to-zero provides no benefit because the cluster never idles long enough to pause.

Improvement Plan:
- Inventory all non-production Serverless v2 clusters. For each with minimum ACU above 0, calculate the monthly savings from switching to scale-to-zero based on average idle hours ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Modify non-production clusters to use 0 ACU minimum. Monitor for CI/CD pipeline failures caused by the cold-start delay and adjust timeouts accordingly.

Risk Level: Medium
Tier: Core

---

### AASCOST05: I/O-Optimized vs. Standard Storage Cost Analysis

Has the team compared I/O-Optimized and Standard storage costs for the workload, and is the cost-optimal configuration in use?

Aurora Standard storage charges per GiB-month plus per million I/O requests. Aurora I/O-Optimized charges a higher per GiB-month rate but includes all I/O costs. For I/O-heavy workloads (OLTP with high transaction rates, analytics with large scans), I/O-Optimized reduces the total Aurora bill by 40% on average. For low-I/O workloads (infrequent queries, small datasets), Standard is cheaper because the per-GiB premium of I/O-Optimized exceeds the actual I/O charges.

Best Practices:
- Pull `VolumeReadIOPs` and `VolumeWriteIOPs` from CloudWatch for the past 90 days. Multiply total I/O by the per-I/O price and compare against the I/O-Optimized storage premium. Switch to whichever configuration has the lower total cost (AASPERF06) ([Aurora I/O-Optimized](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).
- Re-evaluate after major workload changes (new application features, traffic growth, query pattern shifts). A workload that was low-I/O at launch may become I/O-heavy as data volume grows ([Aurora I/O-Optimized](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).
- Switch between Standard and I/O-Optimized via `modify-db-cluster --storage-type`. The change takes effect immediately with no downtime. You can switch back to Standard once per 30-day period ([Aurora I/O-Optimized](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).

Improvement Plan:
- Calculate the I/O cost percentage from the last 3 billing cycles. If I/O costs exceed 25% of total Aurora spend, switch to I/O-Optimized. If I/O costs are below 10%, stay on Standard ([Aurora I/O-Optimized](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).
- Set a calendar reminder to re-evaluate the storage configuration quarterly, especially after major application releases or traffic changes.

Risk Level: Medium
Tier: Core

---

### AASCOST06: AWS Budgets and Cost Anomaly Detection

Are AWS Budgets alerts and Cost Anomaly Detection configured for Aurora costs?

Serverless v2 costs vary with traffic patterns. A traffic spike or a runaway query that keeps the cluster at maximum ACU for 24 hours doubles the monthly bill. If cost alerting is not configured, the team does not detect overruns until the monthly bill arrives. AWS Budgets provides threshold-based alerts, while Cost Anomaly Detection uses machine learning to flag unusual spend patterns. Cost Anomaly Detection does not require a fixed threshold.

Best Practices:
- Create an AWS Budgets alert for RDS/Aurora costs with thresholds at 80% and 100% of the expected monthly budget. Configure notifications to the responsible team via SNS or email ([AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)).
- Enable AWS Cost Anomaly Detection for the RDS service. This detects unexpected spend patterns (e.g., a dev cluster left at high ACU over a weekend) that a fixed budget threshold does not catch ([AWS Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)).
- Add a forecasted spend alert in AWS Budgets. This alerts the team when projected end-of-month costs exceed the budget, providing lead time to investigate before the overrun is finalized ([AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)).

Improvement Plan:
- Review existing budget alerts for Aurora. If none exist, create them using the cost allocation tags applied in AASCOST01 to scope the budget to specific clusters or teams ([AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)).
- Enable Cost Anomaly Detection if it is not active. Review the first month of alerts to calibrate the sensitivity and reduce false positives.

Risk Level: Medium
Tier: Core

---

### AASCOST07: Backup Retention Cost Awareness

Is the automated backup retention period set to match the workload's recovery requirements, rather than an excessive value that accumulates unnecessary storage costs?

AWS stores Aurora automated backups in Amazon S3 and charges per GiB-month. The default retention is 1 day. Increasing to 35 days (the maximum) stores 35 days of incremental backups, adding storage cost proportional to the daily write volume. Set the retention period to match the workload's point-in-time recovery requirement (AASREL04).

Best Practices:
- Set the backup retention period to the minimum number of days required by the workload's RPO and compliance requirements. A retention period of 7-14 days provides PITR coverage sufficient for production workloads that do not have extended discovery windows ([Backing up and restoring an Aurora cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/BackupRestoreAurora.html)).
- Monitor backup storage costs in AWS Cost Explorer. Filter by the `BackupUsage` usage type to see Aurora backup charges separately from data storage charges ([Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/)).
- For non-production environments, set retention to 1 day (the minimum). Dev/test clusters do not need multi-day PITR capability ([Backing up and restoring an Aurora cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/BackupRestoreAurora.html)).

Improvement Plan:
- Audit each cluster's backup retention period against its documented RPO requirement (AASREL04). Reduce retention on clusters where the configured period exceeds the requirement ([Backing up and restoring an Aurora cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/BackupRestoreAurora.html)).
- Delete manual snapshots that are older than the workload's retention requirement. Manual snapshots persist until explicitly deleted and accumulate storage charges.

Risk Level: Low
Tier: Core

---

### AASCOST08: Aurora Cloning for Cost-Efficient Dev/Test

Are development and test environments created using Aurora cloning rather than snapshot-restore?

Aurora cloning creates a full database clone in minutes using copy-on-write, regardless of database size. The clone shares source storage until data is modified. A freshly created clone incurs minimal additional storage cost before data diverges. Snapshot-restore copies all data to new storage immediately, incurring full storage charges from the start. For workloads that create dev/test environments frequently, cloning reduces storage costs until data diverges.

Best Practices:
- Use `aws rds restore-db-cluster-to-point-in-time --restore-type copy-on-write` to create clones for dev/test. This is faster and cheaper than restoring from a snapshot ([Aurora cloning](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)).
- Set the clone's ACU range to the minimum needed for testing (e.g., 0.5 min / 4 max). Dev/test clones do not need the same ACU range as production (AASCOST02) ([Aurora cloning](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)).
- Delete clones promptly after testing completes. Each page modified after divergence incurs full storage charges from that point forward. Automate clone cleanup using scheduled Lambda functions or CI/CD pipeline teardown steps ([Aurora cloning](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)).

Improvement Plan:
- Identify dev/test environments created via snapshot-restore. Migrate the workflow to use Aurora cloning instead. Measure the storage cost difference over a billing cycle ([Aurora cloning](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)).
- Add automated clone deletion to the CI/CD pipeline. Set a maximum clone lifetime (e.g., 7 days) with a Lambda function that deletes expired clones.

Risk Level: Medium
Tier: Core

---

### AASCOST09: Reader Instance Cost Governance

Are reader instance count and ACU ranges governed to prevent unnecessary reader cost during low-traffic periods?

Each Serverless v2 reader scales independently and incurs its own ACU-hour charges. A cluster with three readers at 8 ACU each costs 24 ACU-hours per hour for readers alone. During low-traffic periods, readers scale to minimum ACU and each incurs a minimum-ACU charge per hour. Auto Scaling policies that add or remove readers are unavailable on Serverless v2. Every reader is a fixed cost commitment at its minimum ACU.

Best Practices:
- Pre-create only the number of readers required to meet your read-availability and failover objectives (AASREL12, AASPERF07). Each additional reader adds a permanent minimum-ACU cost floor ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Set the reader minimum ACU equal to or lower than the writer minimum ACU. Readers that serve only read traffic during off-peak hours need less capacity than the writer ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Review reader utilization monthly. Query CloudWatch for `ServerlessDatabaseCapacity` on each reader over the past 30 days. If any reader stays at minimum ACU with zero `DatabaseConnections` for more than 90% of the period, remove it to eliminate the idle ACU-hour charge ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).

Improvement Plan:
- Audit the number of readers in each cluster against documented read-availability requirements. If any reader has no defined purpose (failover target, read separation, or analytics offload), remove it to reduce cost.
- For non-production clusters, remove dedicated readers and route all traffic to the writer. Add readers only when load testing read scalability.

Risk Level: Medium
Tier: Core

---

### AASCOST10: Serverless v2 vs. Provisioned Cost Comparison

Has the team compared the total cost of Serverless v2 against provisioned Aurora for the workload's traffic pattern?

Serverless v2 is not cheaper for all workloads. A right-sized provisioned instance with Reserved Instance pricing costs less than Serverless v2 for workloads with steady, predictable traffic. Serverless v2 is more cost-effective for workloads with a peak-to-trough ratio above 2:1 or idle periods exceeding 8 hours per day. The right choice depends on the workload's utilization profile.

Best Practices:
- Calculate the monthly Serverless v2 cost from the actual `ServerlessDatabaseCapacity` CloudWatch data: average ACU x hours x per-ACU-hour price. Compare against the provisioned instance-hour cost for an instance type that provides equivalent peak capacity, both at on-demand rates and with Reserved Instance pricing ([Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/)).
- For workloads with a peak-to-trough ratio below 1.5:1 and no idle periods, provisioned with Reserved Instances costs less. For workloads with a ratio above 3:1 or idle periods exceeding 8 hours daily, Serverless v2 costs less. Workloads between these ranges require a detailed cost comparison ([Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/)).
- Re-evaluate the comparison annually or after major workload shifts (for example, a 2x or greater change in peak ACU consumption). A workload that starts with variable traffic may stabilize over time, making provisioned more cost-effective.

Improvement Plan:
- Export 90 days of `ServerlessDatabaseCapacity` data. Calculate the average, p50, p95, and peak ACU. Map the peak ACU to the equivalent provisioned instance type and compare monthly costs ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- If provisioned is cheaper, plan a migration with blue/green deployment to move from Serverless v2 to provisioned. If Serverless v2 is cheaper, document the analysis and schedule the next comparison for 12 months later or after a 2x change in peak ACU.

Risk Level: Low
Tier: Core

---

### AASCOST11: Global Database Cross-Region Cost

**[Workload-Specific: Global Database]** If the workload uses Aurora Global Database, are the cross-region replication costs and secondary cluster ACU costs included in the total cost of ownership calculation?

Aurora Global Database replicates data from the primary region to secondary regions. Secondary clusters incur ACU-hour, storage, and cross-region data transfer charges for the replication stream. A secondary cluster with the same ACU range as the primary doubles the compute cost. Setting the secondary's minimum ACU equal to the primary's over-provisions it for a standby-only role.

Best Practices:
- Set the secondary cluster's minimum ACU to the lowest value that keeps replication lag within the RPO target. The secondary does not need to match the primary's minimum ACU unless it also serves read traffic (AASPERF13) ([Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)).
- Monitor `AuroraGlobalDBReplicationLag` on the secondary. If lag stays below half the RPO target when the secondary runs at minimum ACU, reduce the minimum ACU by 1 ACU and remeasure for 7 days ([Monitoring Aurora Global Database replication](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-monitoring.html)).
- Include cross-region data transfer charges in the cost model. Data transfer from the primary to secondary region is charged at the standard inter-region rate of $0.02 per GiB. For write-heavy workloads averaging 100 MiB/s of writes, transfer charges reach $5,200/month and can exceed ACU costs. Use the AWS Pricing Calculator to estimate this cost before deploying Global Database ([AWS data transfer pricing](https://aws.amazon.com/ec2/pricing/on-demand/#Data_Transfer)).

Improvement Plan:
- Calculate the monthly cost of each secondary cluster (ACU-hours + storage + data transfer) and add it to the Global Database total cost of ownership. Compare against the cost of alternative DR strategies (e.g., cross-region backup copy with longer RTO) ([Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)).
- If the secondary cluster serves only as a DR standby (not for read traffic), reduce its minimum ACU to the lowest level that maintains acceptable replication lag.

Risk Level: Medium
Tier: Workload-Specific [Global Database]

---

### AASCOST12: RDS Proxy Cost-Benefit Analysis

**[Workload-Specific: RDS Proxy]** If the workload uses RDS Proxy, has the team verified that the proxy cost is justified by the connection management benefits it provides?

RDS Proxy charges per vCPU-hour of the associated Aurora cluster. For a cluster running at 16 ACU (8 vCPUs), the proxy adds $0.015 per vCPU-hour on top of the ACU cost. For workloads that already manage connections well and do not experience connection storms, RDS Proxy adds cost but delivers no connection management benefit. The proxy is most cost-justified for Lambda-based burst workloads (AASPERF11) or workloads needing connection pinning for failover resilience (AASREL07).

Best Practices:
- Calculate the monthly RDS Proxy cost based on the cluster's average vCPU consumption. Compare this against the operational cost of managing connection issues (developer time investigating connection exhaustion, incident response for connection storms) ([RDS Proxy pricing](https://aws.amazon.com/rds/proxy/pricing/)).
- If the workload does not use Lambda, does not experience connection storms, and the application-side pool is well-configured (AASPERF04), remove the proxy to save cost ([Using RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).
- Monitor the `ClientConnections` to `DatabaseConnections` ratio on the proxy. A ratio of 10:1 confirms effective multiplexing. A ratio near 1:1 indicates the proxy provides minimal value at its cost ([Monitoring RDS Proxy with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).

Improvement Plan:
- Pull the RDS Proxy cost from the last 3 billing cycles. If it exceeds 15% of total Aurora spend and the multiplexing ratio is near 1:1, evaluate removing the proxy ([RDS Proxy pricing](https://aws.amazon.com/rds/proxy/pricing/)).
- For workloads where the proxy is justified, set the proxy target group to use the minimum number of connections needed. Over-provisioned proxy connections still consume database-side resources.

Risk Level: Low
Tier: Workload-Specific [RDS Proxy]

---

### AASCOST13: Data API Cost Model Awareness

**[Workload-Specific: Data API]** If the workload uses the Data API, does the team understand the per-request pricing model and its cost implications at different query volumes?

The Data API charges per API request on top of the underlying Aurora ACU-hour charges. For low-volume workloads (hundreds of requests per day), the per-request cost adds under $1/month. For high-volume workloads (millions of requests per day), the per-request cost exceeds the savings from eliminating connection management infrastructure. The Data API is cost-optimal for infrequent, lightweight database interactions.

Best Practices:
- Calculate the monthly Data API request cost based on current request volume. Compare against the cost of RDS Proxy or application-side connection pooling for the same query volume ([Data API pricing](https://aws.amazon.com/rds/aurora/pricing/)).
- Use the Data API for workloads with fewer than 100 requests per second. Above this threshold, persistent connections with connection pooling cost less ([Using the Data API](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)).
- Batch multiple SQL statements into a single `BatchExecuteStatement` API call where possible. Each batch counts as a single API request, reducing per-request charges for bulk operations ([Using the Data API](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)).

Improvement Plan:
- Monitor Data API request volume using CloudWatch metrics. If monthly request volume exceeds the break-even point with persistent connections, evaluate migrating high-volume paths to direct connections while keeping low-volume paths on the Data API ([Using the Data API](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)).
- Review Data API usage patterns for opportunities to batch requests. Consolidate sequential single-statement calls into batch calls where the application logic allows.

Risk Level: Low
Tier: Workload-Specific [Data API]

---

## Anti-Patterns

1. **Minimum ACU set higher than measured requirements.** Every ACU above the required minimum incurs charges continuously. A minimum of 8 ACU costs 16x more during idle than a minimum of 0.5 ACU. Set the minimum based on observed p5 consumption and cold-start latency requirements. Connection limits are controlled by the maximum ACU, not the minimum (AASCOST02).

2. **Non-production clusters running continuously with positive minimum ACU.** Dev and test clusters active 10 hours a day, 5 days a week, pay for 118 idle hours per week if they cannot scale to zero. Enable scale-to-zero (0 ACU minimum) on all non-production clusters (AASCOST04).

3. **Using snapshot-restore for dev/test environment provisioning.** Snapshot-restore copies all data to new storage immediately, incurring full storage charges from the start. Aurora cloning uses copy-on-write and incurs minimal additional storage cost until the clone diverges. Use cloning for dev/test (AASCOST08).

4. **Never comparing Serverless v2 cost against provisioned.** Serverless v2 is not always cheaper. Workloads with steady, predictable traffic can cost less on right-sized provisioned instances with Reserved Instance pricing. Run the comparison annually (AASCOST10).

5. **Ignoring I/O costs on Standard storage.** On Standard storage, I/O charges appear as a separate billing line item. Teams that review only instance costs miss them. For I/O-heavy workloads, I/O charges reach 40% or more of the total Aurora bill. Evaluate I/O-Optimized storage when I/O costs exceed 25% of spend (AASCOST05).

6. **Global Database secondary cluster sized identically to primary for standby-only use.** A secondary cluster that exists purely for DR does not need the same minimum ACU as the primary. It needs enough capacity to keep replication lag within the RPO target, which is lower for a standby-only cluster than for one that also serves read traffic (AASCOST11).
