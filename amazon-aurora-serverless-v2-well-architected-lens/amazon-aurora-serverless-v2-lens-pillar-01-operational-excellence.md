Last Reviewed: 2026-04

# Operational Excellence

## Scope

Amazon Aurora Serverless v2 replaces static instance class selection with dynamic ACU (Aurora Capacity Unit) allocation. Operators set minimum and maximum ACU bounds. Aurora scales compute and memory within them. Monitor ACU alarm coverage, scaling-ceiling proximity, and connection limits. `max_connections` derives from the maximum ACU and stays constant. It changes only when you modify the maximum ACU setting and reboot the instance.

This pillar covers both Aurora PostgreSQL and Aurora MySQL running on Serverless v2. Where engine-specific behavior differs (slow log parameter names, connection formulas, parameter group defaults), each question notes the difference.

Core sub-domains cover observability (CloudWatch metrics and alarms, Database Insights, Enhanced Monitoring, and slow query logs) and automation (IaC, blue/green deployments, and RDS event subscriptions). Additional sub-domains cover engine lifecycle management (version currency and parameter group governance) and operational readiness (runbooks for capacity ceiling, failover, and restore scenarios).

For Global Database workloads, additional observability covers cross-region replication lag and secondary cluster health. For compliance workloads, data-plane auditing uses pgaudit (PostgreSQL), the MySQL audit plugin, slow query logs, and Database Insights. Database Activity Streams are unavailable on Serverless v2. For multi-tenant workloads, per-tenant connection and query tracking require dedicated review.

## Design Principles

1. Alarm on ACU ceiling proximity before performance degrades. `ServerlessDatabaseCapacity` in the `AWS/RDS` namespace reports current ACU for each DB instance. When this value nears the maximum ACU, the cluster cannot scale further and query latency increases. A 90% threshold gives the team time to raise the ceiling.
2. Set min/max ACU based on measured workload data. Minimum ACU determines idle cost and cold-query latency. Maximum ACU determines the scaling ceiling and peak throughput.
3. Represent every cluster configuration in infrastructure-as-code. An Aurora Serverless v2 cluster includes a DB cluster, DB instances (writer and readers), a cluster parameter group, a DB subnet group, and security groups. Optionally include an RDS Proxy. Drift from IaC creates undocumented changes that are hard to detect and reproduce.
4. Keep the engine version current within one minor version of the latest release. Aurora engine updates deliver security patches, performance improvements, and new features. Outdated engine versions accumulate unpatched CVEs and miss query optimizer improvements that reduce ACU consumption.
5. Use blue/green deployments for major engine upgrades and risky parameter changes. In-place major version upgrades risk extended downtime if the upgrade fails. Blue/green deployments create a staging environment synchronized with production, allow pre-switchover validation, and complete in under a minute.

## Serverless v2 vs. Provisioned Contrast

| Feature/Behavior | Aurora Serverless v2 | Aurora Provisioned | Implication |
|---|---|---|---|
| Capacity metric | `ServerlessDatabaseCapacity` (ACU) tracks current allocated capacity per instance | Instance class defines fixed CPU and memory. `CPUUtilization` and `FreeableMemory` are primary metrics | Serverless v2 requires ACU-ceiling alarms. Provisioned requires instance-utilization alarms |
| Scaling mechanism | Automatic. Scales in 0.5 ACU increments within min/max bounds. Transparent to connections | Manual instance class change via modify-db-instance. Triggers a brief outage or requires blue/green | Serverless v2 scaling needs no operator intervention. Provisioned scaling requires change management |
| Maximum connections | Constant. Derived from the configured maximum ACU, not the current ACU. Changes only when the maximum ACU setting is modified and the instance is rebooted | Fixed by instance class (determined by memory) | Serverless v2 sets `max_connections` at configuration time based on maximum ACU. Alarm thresholds use a fixed count derived from that setting, not a moving percentage |
| Parameter groups | Cluster parameter group only. Parameter changes that require a restart need a manual reboot | Both cluster and DB instance parameter groups. Some instance parameters apply and do not need a reboot | Serverless v2 has a simpler parameter model but all static parameter changes require an explicit reboot |
| Scaling to zero ACU | Supported. Minimum ACU can be set to 0 for clusters that tolerate resume latency | Not applicable. Instances always run | Serverless v2 dev/test clusters can reduce idle compute cost to zero. Set minimum ACU above 0 on production clusters to avoid cold-start latency |
| Database Insights | Supported. Essential because ACU-based scaling makes traditional CPU% analysis insufficient | Supported | Both support Database Insights. Serverless v2 benefits more because the CPU% denominator changes as ACU scales |

## Review Questions

### AASOPS01: ServerlessDatabaseCapacity Alarm Coverage

Are `ServerlessDatabaseCapacity` alarms configured for every DB instance in the cluster (writer and each reader) to detect approach to the maximum ACU?

`ServerlessDatabaseCapacity` reports current ACU for a single DB instance, not the cluster. At maximum ACU, the instance cannot scale further. Additional load increases query latency, saturates the thread pool, and eventually causes connection refusal. Because the metric is absolute, recalculate the threshold whenever you change the maximum ACU.

Best Practices:
- Set a `ServerlessDatabaseCapacity` alarm at 90% of the maximum ACU for the writer (for example, maximum ACU 64 → threshold 57.6). Use a 5-minute evaluation period with 3 consecutive datapoints to avoid transient spikes ([Monitoring Amazon Aurora metrics with Amazon CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Create a separate alarm for each reader. Readers scale independently. A reader at its ACU ceiling degrades read latency while the writer stays healthy ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Automate threshold recalculation. When you change the maximum ACU, update the threshold to match. Use a CloudFormation parameter or CDK construct that derives the threshold from the maximum ACU parameter ([Amazon CloudWatch alarms documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)).

Improvement Plan:
- Audit existing `ServerlessDatabaseCapacity` alarms. Verify every instance (writer and readers) has one, and that each threshold equals 90% of the current maximum ACU ([Monitoring Amazon Aurora metrics with Amazon CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Add a dashboard panel that overlays `ServerlessDatabaseCapacity` against the maximum ACU line—this shows at a glance how close each instance is to ceiling during incident triage ([Amazon CloudWatch dashboards documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html)).

Risk Level: High
Tier: Core

---

### AASOPS02: Core CloudWatch Alarm Coverage

Are CloudWatch alarms configured for `DatabaseConnections`, `CPUUtilization`, `FreeableMemory`, `CommitLatency`, `DMLLatency`, and `Deadlocks` in the `AWS/RDS` namespace?

`ServerlessDatabaseCapacity` (AASOPS01) detects scaling-ceiling pressure. These metrics detect problems that persist even with ACU headroom. High `CommitLatency` with low ACU usage points to lock contention or storage I/O pressure, not a scaling problem. A `Deadlocks` alarm catches application-level concurrency bugs that ACU scaling cannot resolve.

Best Practices:
- Set a `DatabaseConnections` alarm at 80% of `max_connections` for the maximum ACU. Serverless v2 holds `max_connections` constant at a value derived from the maximum ACU. Aurora MySQL defaults: 1 ACU = 90, 4 ACU = 135, 8 = 1,000, 16 = 2,000, 32 = 3,000, 64 = 4,000, 128 = 5,000. For Aurora PostgreSQL: 1 ACU = 189, 4 ACU = 823, 8 ACU = 1,669, 16 ACU = 3,360, 32 ACU and above = 5,000. When you change the maximum ACU, update the alarm threshold and reboot the instance to apply the new `max_connections` value ([Aurora Serverless v2 capacity and scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Set a `CPUUtilization` alarm at `Average >= 90` over a 5-minute period. In Serverless v2, `CPUUtilization` is a percentage of current ACU, not of a fixed instance class. Sustained 90% means the workload consumes 90% of allocated compute at the current ACU level ([Monitoring Amazon Aurora metrics with Amazon CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Set a `Deadlocks` alarm at `Sum >= 1` over a 5-minute period. Deadlocks indicate application-level concurrency issues that require query or transaction redesign, not capacity scaling ([Monitoring Amazon Aurora metrics](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Set `CommitLatency` and `DMLLatency` alarm thresholds to match the application SLA. A spike in `CommitLatency` with stable ACU indicates storage-layer pressure or lock contention ([Monitoring Amazon Aurora metrics](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).

Improvement Plan:
- Audit existing CloudWatch alarms against the full metric list. Add missing alarms for `FreeableMemory` (alarm when below 256 MiB at minimum ACU) and `FreeLocalStorage` (alarm at 5 GiB remaining) to catch memory pressure and temporary tablespace exhaustion ([Monitoring Amazon Aurora metrics with Amazon CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Route all High-severity alarms to an on-call system via SNS. Route Medium alarms to a team channel for async review ([Amazon SNS documentation](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)).

Risk Level: High
Tier: Core

---

### AASOPS03: RDS Event Subscriptions and EventBridge Integration

Are RDS event subscriptions configured to capture cluster-level and instance-level events (failover, scaling, backup, maintenance), and are EventBridge rules routing these events to the operations team?

Aurora publishes events for failover initiation and completion, automated backup start and finish, maintenance window actions, and configuration changes. If no event subscription exists, these events stay in the RDS console and never reach the operations team. EventBridge rules can route events to SNS, Lambda, or a ticketing system for automated incident creation.

Best Practices:
- Create a `db-cluster` event subscription covering `failover`, `maintenance`, `notification`, and `configuration change`. Route to an SNS topic monitored by the operations team ([Working with Amazon RDS event notification](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Events.html)).
- Create a `db-instance` subscription covering `availability`, `failover`, `recovery`, and `notification`. This captures reader promotion and reboot completion events ([Working with Amazon RDS event notification](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Events.html)).
- Create EventBridge rules matching RDS event patterns and routing them to a ticketing system. Filter by `detail-type` values `RDS DB Cluster Event` and `RDS DB Instance Event` ([Creating a rule that triggers on an Amazon Aurora event](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-cloud-watch-events.html)).

Improvement Plan:
- Audit existing RDS event subscriptions. Verify both cluster-level and instance-level events are covered and add missing categories ([Working with Amazon RDS event notification](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Events.html)).
- Test event delivery by adding a tag to the cluster and confirming the notification reaches the operations channel ([Working with Amazon RDS event notification](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Events.html)).

Risk Level: Medium
Tier: Core

---

### AASOPS04: Database Insights Adoption

Is Database Insights enabled on every DB instance in the cluster, and is the mode set to Advanced for production workloads that require retention beyond 7 days?

Database Insights succeeds Performance Insights, consolidating database observability under the CloudWatch console with fleet-level monitoring, lock analysis, execution plan capture, and slow SQL tracking. AWS announced an end-of-support date for the legacy Performance Insights console. Check the AWS Personal Health Dashboard for the specific date and migration guidance. After that date, instances default to Database Insights Standard Mode (7-day retention). The underlying API still uses `--enable-performance-insights` combined with the `--database-insights-mode` parameter (standard or advanced).

Aurora Serverless v2 scales ACU automatically, so `CPUUtilization` is relative to a moving denominator. A query consuming 80% CPU at 4 ACU reports a different value than the same query at 32 ACU. Database Insights reports database load in Average Active Sessions (AAS), broken down by wait event, SQL statement, user, and host. Because AAS measures absolute load rather than a percentage of allocated capacity, it stays consistent regardless of ACU level.

Best Practices:
- Enable Database Insights on every DB instance (writer and readers) in the cluster. Standard Mode provides 7-day retention at no additional cost. For production workloads requiring post-incident analysis beyond 7 days, enable Advanced Mode with a minimum 465-day (15-month) retention period ([Amazon CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).
- Use the `db.load` metric to alarm on database load (AAS). AAS consistently above the vCPU count at the current ACU indicates query contention. This metric is more stable than `CPUUtilization` for Serverless v2 because it reports absolute load, not a percentage of changing allocation ([Amazon CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).
- Use the fleet-level monitoring dashboard to compare load across all cluster instances. It highlights readers where a single expensive query drives disproportionate ACU consumption ([Amazon CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).
- Review Top SQL and lock analysis weekly to identify the highest-load queries. Correlate with `ServerlessDatabaseCapacity` trends to determine whether load is driving ACU scaling or whether an inefficient query is hidden by additional capacity ([Amazon CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).

Improvement Plan:
- Audit all instances for Database Insights status. If any still use the legacy Performance Insights console, migrate to Advanced Mode before the end-of-support date in the AWS Personal Health Dashboard. Use `--database-insights-mode advanced --enable-performance-insights --performance-insights-retention-period 465` when creating or modifying instances ([Enabling Database Insights Advanced Mode](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.TurningOnAdvanced.html)).
- Create a `DBLoadCPU` alarm (CPU component of database load) with a threshold based on the vCPU count at the maximum ACU. This catches CPU-bound workloads approaching the scaling ceiling from a query perspective ([Amazon CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).

Risk Level: Medium
Tier: Core

---

### AASOPS05: Enhanced Monitoring Configuration

Is Enhanced Monitoring set to 60 seconds for development clusters and 30 seconds or less for production clusters on every DB instance in the cluster?

CloudWatch Aurora metrics are published at 1-minute granularity. Enhanced Monitoring delivers OS-level metrics (CPU per-process breakdown, memory breakdown, file system usage, network stats) at intervals as short as 1 second. For capacity incidents, Enhanced Monitoring shows whether OS-level CPU is saturated at the current ACU. It also shows which processes consume memory and whether swap is active. CloudWatch metrics alone cannot distinguish between Aurora engine CPU and OS overhead.

Best Practices:
- Enable Enhanced Monitoring on every DB instance. Set the interval to 30 seconds for production and 60 seconds for dev/test. The 1-second interval generates high log volume. Reserve it for short-term troubleshooting ([Enhanced Monitoring for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Monitoring.OS.html)).
- Monitor the `RDSOSMetrics` log group for OS-level metrics. Use CloudWatch Logs Insights queries to identify processes consuming disproportionate CPU or memory during high-ACU periods ([Enhanced Monitoring for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Monitoring.OS.html)).
- Verify the IAM role `rds-monitoring-role` (or a custom role) has the `AmazonRDSEnhancedMonitoringRole` managed policy. Enhanced Monitoring publishes to CloudWatch Logs under this role. A missing or misconfigured role causes silent failure ([Enhanced Monitoring for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Monitoring.OS.html)).

Improvement Plan:
- Audit all instances for Enhanced Monitoring status and interval. Enable it on any disabled instance or any production instance where the interval exceeds 30 seconds ([Enhanced Monitoring for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Monitoring.OS.html)).
- Create a Logs Insights saved query reporting top CPU-consuming processes over the last 24 hours. Review weekly to catch background process overhead ([Enhanced Monitoring for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_Monitoring.OS.html)).

Risk Level: Medium
Tier: Core

---

### AASOPS06: Slow Query Log Configuration

Are slow query logs enabled with thresholds aligned to latency targets, and routed to CloudWatch Logs?

Slow query logs capture queries exceeding a configurable time threshold. Database Insights (AASOPS04) shows aggregate database load by wait event and SQL. Slow query logs provide per-execution detail, including query plans, parameter values, and execution times.

Best Practices:
- **Aurora MySQL**: Set `slow_query_log = 1` and `long_query_time` aligned to the latency SLA (for example, 1 s for OLTP, 5 s for analytics). Set `log_output = FILE` to route slow logs to CloudWatch Logs. On Aurora MySQL 3.x, enable `log_slow_extra = 1` for additional execution statistics ([Aurora MySQL database log files](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_LogAccess.Concepts.MySQL.html)).
- **Aurora PostgreSQL**: Set `log_min_duration_statement` to the latency threshold in milliseconds (for example, 1000 for 1 s). Set `log_statement = none` to rely on duration-based capture only ([Aurora PostgreSQL database log files](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_LogAccess.Concepts.PostgreSQL.html)).
- Route slow query logs to CloudWatch Logs. Create a Logs Insights query returning the top 10 slowest queries by average execution time daily, and use it as input for weekly optimization review ([Publishing Aurora MySQL logs to Amazon CloudWatch Logs](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Integrating.CloudWatch.html)).

Improvement Plan:
- Audit the cluster parameter group for slow log configuration. Enable slow query logging if disabled. Verify `log_output` (MySQL) or `log_destination` (PostgreSQL) routes logs to CloudWatch Logs, not to table or local file ([Aurora MySQL database log files](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_LogAccess.Concepts.MySQL.html)).
- Create a CloudWatch Logs metric filter counting slow queries per hour. Alert when the count exceeds baseline to catch regressions after deployments ([Amazon CloudWatch Logs metric filters documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringPolicyExamples.html)).

Risk Level: Medium
Tier: Core

See also: AASOPS04, AASPERF09

---

### AASOPS07: Infrastructure-as-Code Usage

Is the Aurora Serverless v2 cluster (DB cluster, DB instances, cluster parameter group, DB subnet group, security groups, and optionally RDS Proxy) defined in infrastructure-as-code?

Manual console changes create drift invisible to code review and hard to reproduce after a disaster recovery event. A console change not reflected in IaC causes the next deployment to overwrite the change or fail with a conflict.

Best Practices:
- Define the `AWS::RDS::DBCluster` with `EngineMode: provisioned` and `ServerlessV2ScalingConfiguration` (MinCapacity, MaxCapacity) in CloudFormation or equivalent IaC. Include all associated resources: `AWS::RDS::DBInstance` (one per writer/reader), `AWS::RDS::DBClusterParameterGroup`, `AWS::RDS::DBSubnetGroup`, and `AWS::EC2::SecurityGroup` ([AWS CloudFormation Aurora resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-rds-dbcluster.html)).
- Store IaC in version control and require pull request review for all cluster changes. Tag the CloudFormation stack with the repository URL and branch for traceability ([AWS Well-Architected Framework: Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)).
- Run CloudFormation drift detection weekly via EventBridge to detect manual changes that diverge from the stack definition. Alert on findings ([Detecting unmanaged configuration changes to stacks and resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html)).

Improvement Plan:
- Import existing clusters using `--change-set-type IMPORT` or generate a template with the AWS IaC Generator ([AWS CloudFormation resource import documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/resource-import.html)).
- Run CloudFormation drift detection on a weekly schedule and route drift findings to the operations team SNS topic ([Detecting unmanaged configuration changes to stacks and resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html)).

Risk Level: Medium
Tier: Core

---

### AASOPS08: Engine Version Currency

Is the cluster running a supported Aurora engine version, and is there a process to apply minor version updates within a defined SLA?

Aurora engine updates deliver security patches, query optimizer improvements, and bug fixes. An outdated minor version accumulates unpatched CVEs and misses improvements that reduce ACU consumption. Aurora PostgreSQL and Aurora MySQL follow different version numbering schemes and release cadences.

Best Practices:
- Check the engine version monthly via the RDS console or `describe-db-clusters` API. Apply minor version updates within 30 days for non-production and within 60 days for production ([Upgrading Amazon Aurora MySQL DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Updates.html)).
- Enable the RDS maintenance window and schedule it during the lowest-traffic period. Minor version updates trigger a brief outage during the window (typically under 30 seconds for Serverless v2) ([Maintaining an Amazon Aurora DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_UpgradeDBInstance.Maintenance.html)).
- Subscribe to the AWS Health Dashboard and RDS event notifications for engine version deprecation notices. Aurora announces end-of-support dates at least 12 months in advance ([Amazon RDS FAQ on Aurora versions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.VersionPolicy.html)).

Improvement Plan:
- Create an EventBridge rule matching AWS Health events for Aurora engine deprecation. Route to the operations team to trigger an upgrade plan ([Amazon EventBridge documentation](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)).
- Document the minor version upgrade procedure in the runbook. Include pre-upgrade snapshot, upgrade initiation, and post-upgrade smoke test steps ([Upgrading Amazon Aurora PostgreSQL DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Updates.html)).

Risk Level: Medium
Tier: Core

---

### AASOPS09: Blue/Green Deployment for Major Engine Upgrades

Are major engine version upgrades (for example, Aurora MySQL 2.x to 3.x, or Aurora PostgreSQL 15.x to 16.x) performed using Amazon RDS Blue/Green Deployments?

In-place major version upgrades can fail mid-process. If it encounters an incompatible query, deprecated parameter, or plugin issue, the cluster remains degraded during the fix. Blue/green deployments create a fully synchronized staging environment (green) running the target engine version. You validate the green environment before switching over. The switchover completes in under a minute, and rollback is immediate if validation fails.

Best Practices:
- Use RDS Blue/Green Deployments for all major engine upgrades. Create the green environment, validate application compatibility against it, then switch over during a low-traffic window ([Using Amazon RDS Blue/Green Deployments for database updates](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/blue-green-deployments.html)).
- Run the application test suite against the green environment before switching over. Confirm all queries return expected results, stored procedures execute correctly, and no deprecation warnings appear in the error log ([Using Amazon RDS Blue/Green Deployments for database updates](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/blue-green-deployments.html)).
- Take a manual snapshot of the blue (production) cluster immediately before switchover. It serves as a known-good restore point if post-switchover issues arise after promotion ([Creating a DB cluster snapshot for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_CreateSnapshotCluster.html)).

Improvement Plan:
- Document the blue/green deployment procedure in the runbook. Include steps for green environment creation, validation, switchover, post-switchover health checks, and rollback ([Using Amazon RDS Blue/Green Deployments for database updates](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/blue-green-deployments.html)).
- Maintain a compatibility test suite covering deprecated SQL syntax, changed default parameters, and plugin compatibility for the target engine version. Run it against the green environment before every major upgrade ([Upgrading Amazon Aurora MySQL DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Updates.html)).

Risk Level: High
Tier: Core

See also: AASREL06

---

### AASOPS10: Parameter Group Governance

Are custom cluster parameter groups in use (not the default), with a process to review, test, and apply changes through a controlled workflow?

The default cluster parameter group cannot be modified. Any customization requires a custom parameter group. In Serverless v2, all parameter changes go through the cluster parameter group. There is no instance parameter group. Static parameter changes require an explicit DB instance reboot to take effect. Forgetting the reboot leaves the cluster running on the old value with no error or warning.

Best Practices:
- Create a custom cluster parameter group at cluster creation. Name it after the cluster and environment (for example, `myapp-prod-aurora-pg16-params`) for traceability ([Working with parameter groups for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_WorkingWithParamGroups.html)).
- Test parameter changes in a non-production cluster before production. For static parameters, include the reboot step to verify the parameter takes effect and the application reconnects cleanly ([Working with parameter groups for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_WorkingWithParamGroups.html)).
- Track parameter group changes in IaC. Define the group with explicit overrides in CloudFormation or CDK. Avoid modifying parameters via the console without also updating IaC ([AWS CloudFormation Aurora parameter group reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-rds-dbclusterparametergroup.html)).

Improvement Plan:
- Audit the cluster's parameter group. If it uses the default, create a custom group, copy current settings, and associate it with the cluster. Associating the new group requires a reboot to apply static parameters ([Working with parameter groups for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_WorkingWithParamGroups.html)).
- Document all non-default parameter values and the rationale for each override in IaC comments or a change log. This prevents knowledge loss when team members rotate ([Working with parameter groups for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_WorkingWithParamGroups.html)).

Risk Level: Medium
Tier: Core

---

### AASOPS11: Operational Runbooks

Does the team have documented runbooks for the top five operational scenarios (ACU scaling-ceiling breach, unplanned failover, point-in-time recovery, blue/green deployment failure, and connection exhaustion)?

Documented runbooks reduce MTTR by providing step-by-step procedures any on-call engineer can follow independently. Aurora Serverless v2 has operational scenarios that differ from provisioned Aurora. An ACU ceiling breach requires raising the maximum ACU via API, not a reboot. Connection exhaustion requires understanding that `max_connections` is constant and does not decrease during scale-down.

Best Practices:
- Maintain runbooks in a version-controlled wiki or runbook system. Link each runbook to its CloudWatch alarm so engineers can navigate from alert to resolution procedure directly ([AWS Well-Architected Framework: Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)).
- Test runbooks quarterly by simulating failure conditions in a non-production cluster. For ACU ceiling tests, set maximum ACU to a low value (for example, 2 ACU) and run a load test to validate alarm and runbook behavior ([AWS Well-Architected Framework: Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)).
- Include escalation paths and AWS Support contacts in each runbook for scenarios requiring AWS involvement, such as storage volume recovery or replication failures ([AWS Support documentation](https://docs.aws.amazon.com/awssupport/latest/user/getting-started.html)).

Improvement Plan:
- Create runbooks for each of these five scenarios ([AWS Well-Architected Framework: Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)):
  1. ACU ceiling breach: raise max ACU, identify the root cause query.
  2. Unplanned failover: verify writer promotion, confirm application reconnection.
  3. Point-in-time recovery: select restore time, launch new cluster, validate data.
  4. Blue/green deployment rollback: revert switchover, delete the green environment.
  5. Connection exhaustion: identify connection consumers, implement RDS Proxy.
- Attach runbook links to CloudWatch alarm descriptions so they appear in SNS notifications ([Amazon CloudWatch documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)).

Risk Level: Medium
Tier: Core

---

### AASOPS12: Global Database Cross-Region Monitoring

**[Workload-Specific: Global Database]** Is cross-region replication lag monitored for Aurora Global Database deployments, and are alarms configured to detect when the secondary cluster falls behind the RPO threshold?

Aurora Global Database replicates data from the primary region to up to five secondary regions. Cross-region replication lag is under 1 second. `AuroraGlobalDBReplicationLag` in the secondary region reports lag in milliseconds. If lag exceeds the RPO, a primary region failure causes data loss beyond the acceptable threshold. Lag spikes result from high write throughput on the primary, network congestion between regions, or the secondary cluster hitting its ACU ceiling.

Best Practices:
- Set an `AuroraGlobalDBReplicationLag` alarm in each secondary region at the RPO threshold (for example, 1000 ms for a 1-second RPO). Use a 1-minute evaluation period with 3 consecutive datapoints ([Using Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)).
- Monitor `ServerlessDatabaseCapacity` on the secondary writer. A secondary at its ACU ceiling cannot apply replicated writes fast enough, causing lag to increase. Set the secondary's maximum ACU high enough to handle the primary's peak write throughput ([Aurora Serverless v2 capacity and scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Test managed planned failover annually by promoting a secondary region to primary. Verify the application reconnects to the new primary endpoint and data consistency holds ([Using Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)).

Improvement Plan:
- Add `AuroraGlobalDBReplicationLag` to the dashboard alongside `ServerlessDatabaseCapacity` for both clusters. This visualizes the relationship between write volume and replication lag ([Using Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)).
- Document the unplanned failover procedure in the runbook. Include steps to detach the secondary, promote it to standalone, update application endpoints, and verify data consistency ([Using Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)).

Risk Level: High
Tier: Workload-Specific [Global Database]

See also: AASREL10

---

### AASOPS13: Multi-Tenant Connection and Schema Monitoring

**[Workload-Specific: multi-tenant]** For multi-tenant workloads sharing a single Aurora Serverless v2 cluster, are per-tenant connection usage and query activity tracked to detect noisy-neighbor conditions?

In a shared-cluster model, one tenant running an expensive query drives ACU to the ceiling, increasing cost and degrading latency for all other tenants. Per-tenant visibility requires tracking connections and query load by database user or schema. Serverless v2 provides no built-in per-tenant resource limits. Monitoring is the primary detection mechanism.

Best Practices:
- Assign each tenant a dedicated database user. Use the Database Insights Top SQL breakdown by user to identify which tenant drives the most load ([Amazon CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).
- Monitor `DatabaseConnections` per database user using `information_schema.processlist` (MySQL) or `pg_stat_activity` (PostgreSQL). Publish per-tenant connection counts as custom CloudWatch metrics via a Lambda function on a 1-minute schedule ([Monitoring Amazon Aurora metrics with Amazon CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Set per-tenant connection limits using `CREATE USER ... WITH MAX_USER_CONNECTIONS` (MySQL) or `ALTER ROLE ... CONNECTION LIMIT` (PostgreSQL) to prevent a single tenant from exhausting all connections ([Aurora MySQL reference](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Reference.html)).

Improvement Plan:
- Correlate tenant database user with `ServerlessDatabaseCapacity` trends and Database Insights query times to build a per-tenant cost attribution model. Publish a weekly report to identify tenants driving disproportionate ACU consumption ([Amazon CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).
- Migrate high-consumption tenants to a dedicated cluster to eliminate cross-tenant impact ([AWS Well-Architected Framework: Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)).

Risk Level: Medium
Tier: Workload-Specific [multi-tenant]

---

### AASOPS14: Compliance Audit Coverage for Data-Plane Activity

**[Workload-Specific: compliance/audit]** For compliance workloads requiring SQL statement and connection logging, has the team identified an alternative to Database Activity Streams, which are unavailable on Serverless v2?

Database Activity Streams (DAS) provide a tamper-resistant, near-real-time audit trail of all database activity on provisioned Aurora instances. DAS is unavailable on Serverless v2. Compliance workloads on Serverless v2 rely on pgaudit (PostgreSQL) or the MySQL audit plugin (`server_audit_logging`), slow query logs, Database Insights query statistics, and CloudTrail for control-plane API calls. None of these provide the same encryption-separated, tamper-resistant audit trail that DAS offers on provisioned Aurora.

Best Practices:
- **Aurora PostgreSQL**: Install and configure `pgaudit`. Set `pgaudit.log` to capture the required statement classes (`read`, `write`, `ddl`, `role`, or `all`) per the compliance requirement. Route audit output to CloudWatch Logs ([Using pgaudit to log database activity](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Appendix.PostgreSQL.CommonDBATasks.Extensions.html)).
- **Aurora MySQL**: Enable `server_audit_logging = 1` in the cluster parameter group. Set `server_audit_events` to `CONNECT,QUERY,TABLE` to capture connections, queries, and table access events. Route audit logs to CloudWatch Logs via the Aurora MySQL log export feature ([Using Advanced Auditing with Aurora MySQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Auditing.html)).
- Route audit logs from CloudWatch Logs to an S3 bucket with object lock for tamper resistance. Set the S3 lifecycle policy to match the retention requirement (for example, 7 years for PCI DSS) ([Amazon CloudWatch Logs documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)).

Improvement Plan:
- Map each compliance requirement to an available Serverless v2 mechanism. Identify gaps where DAS was the only acceptable solution ([Using Database Activity Streams with Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/DBActivityStreams.html)).
- If the compliance framework requires DAS-level encryption-separated tamper resistance, run the workload on provisioned Aurora instead of Serverless v2 ([Aurora Serverless v2 requirements and limitations](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.requirements.html)).

Risk Level: High
Tier: Workload-Specific [compliance/audit]

---

## Anti-Patterns

1. **Alarming only on `CPUUtilization` and ignoring `ServerlessDatabaseCapacity`.** In Serverless v2, `CPUUtilization` is a percentage of the current ACU, which changes as the cluster scales. A cluster at maximum ACU with 60% CPU has less remaining capacity than one at 10% of maximum ACU with 90% CPU. `ServerlessDatabaseCapacity` detects scaling-ceiling proximity (AASOPS01).

2. **Using the default cluster parameter group for production workloads.** The default parameter group cannot be modified. Any needed parameter change requires creating a custom parameter group, associating it with the cluster, and rebooting. This turns a planned parameter change into an unplanned multi-step operation (AASOPS10).

3. **Setting minimum and maximum ACU to the same value.** This disables auto-scaling entirely and turns Serverless v2 into a fixed-capacity deployment with no cost or performance benefit over provisioned Aurora (AASOPS01).

4. **Running a major engine version upgrade in-place on a production cluster.** If the upgrade encounters an incompatible query or parameter, the cluster stays degraded during remediation. Blue/green deployments provide pre-switchover validation and instant rollback (AASOPS09).

5. **Deploying the Aurora cluster through the console and managing it manually.** Drift between console state and partial IaC causes deployment failures and makes disaster recovery unreproducible (AASOPS07).

6. **Ignoring the Performance Insights to Database Insights migration.** After the end-of-support date in the AWS Personal Health Dashboard, the legacy Performance Insights console is unsupported and instances default to Standard Mode with 7-day retention. Production workloads relying on longer retention lose historical query data (AASOPS04).
