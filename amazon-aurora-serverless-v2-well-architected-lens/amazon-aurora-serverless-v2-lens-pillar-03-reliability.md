Last Reviewed: 2026-04

# Reliability

## Scope

Aurora Serverless v2 shares the same distributed storage layer as provisioned Aurora, replicating six copies of data across three Availability Zones automatically. Storage-layer durability is identical. Reliability differences are at the compute layer only. ACU-based scaling creates capacity ceiling constraints and resume-latency tradeoffs that do not exist in provisioned Aurora. Connection limits are fixed at the maximum ACU setting, not dynamic.

This pillar covers both Aurora PostgreSQL and Aurora MySQL running on Serverless v2. Where engine-specific behavior differs (backtracking availability, failover promotion priority), each question notes the difference.

Core sub-domains cover fault tolerance, capacity resilience, data durability, and connection resilience. These include Multi-AZ configuration, failover behavior, deletion protection, ACU ceiling settings, cold-start tradeoffs, automated backups, point-in-time recovery, RTO/RPO targets, RDS Proxy pooling for Lambda, and application retry logic.

For Global Database workloads, cross-region DR with managed planned failover and unplanned failover require dedicated review. For Aurora MySQL workloads, backtracking provides sub-minute undo capability that supplements point-in-time recovery. For read-heavy workloads, reader pre-provisioning and ACU range configuration affect read availability during traffic spikes.

## Design Principles

1. Deploy at least one reader instance in a different Availability Zone from the writer. Aurora replicates data across three AZs at the storage layer, but compute endpoints must also span AZs. A single-instance cluster has no failover target. An AZ failure causes a full outage until Aurora provisions a replacement, which takes up to 15 minutes.
2. Set the maximum ACU ceiling based on measured peak workload plus a headroom margin. A ceiling that is too low causes latency degradation and connection refusal under peak load. A ceiling set generously incurs no cost when idle because Serverless v2 bills only for consumed ACU.
3. Test point-in-time recovery quarterly. A backup that has never been restored is unvalidated. A successful restore with verified data integrity confirms recovery works.
4. Define RTO and RPO targets before choosing the backup and replication strategy. The backup configuration, snapshot frequency, and failover architecture cannot be evaluated until recovery targets are documented.
5. Deploy RDS Proxy for Lambda-based workloads and architectures with high connection churn. Lambda burst concurrency opens one connection per concurrent invocation. A workload that lacks a pooling layer can exhaust the connection limit during bursts. RDS Proxy maintains a warm pool of reusable connections, multiplexing Lambda invocations over them and eliminating per-invocation connection cost.

## Serverless v2 vs. Provisioned Contrast

| Feature/Behavior | Aurora Serverless v2 | Aurora Provisioned | Implication |
|---|---|---|---|
| Storage redundancy | 6 copies across 3 AZs at the storage layer (automatic) | Same | Both share the same distributed storage layer. Storage durability is identical |
| Multi-AZ compute | Requires explicit reader instance(s) in different AZ(s) for failover targets | Same | Both require explicit reader provisioning. Neither provides automatic compute redundancy if no readers exist |
| Failover time | Typically under 35 seconds with a reader in another AZ | Same | Both rely on reader promotion. Serverless v2 does not add latency to the failover process |
| Connection behavior during scaling | `max_connections` is held constant at a value derived from the configured maximum ACU. Connections are not dropped when the cluster scales down within its ACU range. The value changes only when the maximum ACU setting is modified and the instance is rebooted | `max_connections` is fixed by instance class | Both Serverless v2 and provisioned have a fixed connection limit. Serverless v2 bases that limit on the maximum ACU setting. Provisioned bases it on instance class memory. |
| Automated backups | Continuous, 1-35 day retention (default 1 day) | Same | Both use the same continuous backup mechanism |
| Backtracking | Supported for Aurora MySQL (not PostgreSQL) | Same | Both support backtracking for Aurora MySQL with a configurable target window |

## Review Questions

### AASREL01: Multi-AZ Configuration

Does the cluster have at least one reader instance in a different Availability Zone from the writer?

Aurora stores six copies across three AZs at the storage layer, so data is durable even with a single compute instance. A single-instance cluster has no failover target. If the writer AZ fails, Aurora provisions a replacement from scratch in up to 15 minutes. With a reader in a second AZ, Aurora promotes the reader to writer in under 35 seconds.

Best Practices:
- Deploy at least one reader instance and place it in a different AZ from the writer. Use the `AvailabilityZone` parameter on the `AWS::RDS::DBInstance` resource to control placement ([High availability for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)).
- For mission-critical workloads, deploy readers in two additional AZs (three AZs total) so that a single AZ failure leaves both a new writer and at least one reader available ([High availability for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)).
- Set failover priority tiers via the `PromotionTier` parameter. Tier 0 readers are promoted first. Assign the highest max-ACU reader to tier 0 so the promoted writer handles write traffic immediately ([High availability for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)).

Improvement Plan:
- Audit the cluster for reader count and AZ distribution using `describe-db-instances`. Add a reader in a different AZ if the cluster has only one instance ([High availability for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)).
- Verify failover priority tiers. Ensure the tier 0 reader has a max ACU setting sufficient for write traffic ([Aurora Serverless v2 capacity and scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).

Risk Level: High
Tier: Core

---

### AASREL02: ACU Capacity Ceiling Configuration

Is the maximum ACU set based on measured peak workload plus a headroom margin, and is it reviewed after workload changes?

At maximum ACU, the instance cannot scale further. Additional load raises query latency and eventually causes connection refusal. Setting maximum ACU too low saves nothing during idle periods (Serverless v2 bills only for consumed ACU) but increases query latency and causes connection refusal under peak load.

Best Practices:
- Set the maximum ACU to at least 120% of the highest observed `ServerlessDatabaseCapacity` value during peak traffic. Review the CloudWatch metric over a 30-day window to capture weekly peaks ([Aurora Serverless v2 capacity and scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Review the maximum ACU setting after any workload change: new application features, traffic growth, or additional tenants in a multi-tenant cluster. A setting that was adequate six months ago can become a constraint as traffic grows ([Aurora Serverless v2 capacity and scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Configure the AASOPS01 alarm at 90% of maximum ACU to provide early warning before the ceiling is reached ([Monitoring Amazon Aurora metrics with Amazon CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).

Improvement Plan:
- Query the `ServerlessDatabaseCapacity` CloudWatch metric for the maximum value over the past 30 days. If the peak exceeds 80% of the current maximum ACU, raise the ceiling ([Aurora Serverless v2 capacity and scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Add a quarterly calendar reminder to review the maximum ACU setting against current peak usage trends ([AWS Well-Architected Framework: Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)).

Risk Level: High
Tier: Core

See also: AASOPS01

---

### AASREL03: Minimum ACU and Cold-Start Latency

Is the minimum ACU set to a value that avoids unacceptable cold-query latency for the workload's latency SLA?

Minimum ACU determines the compute and memory available when the cluster is idle. At 0 ACU (scale-to-zero), the cluster must resume before serving the first query. Resume takes 15 seconds. Instances paused for more than 24 hours take 30 seconds or more to resume ([Aurora Serverless v2 auto-pause](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)). At 0.5 ACU, the buffer cache holds under 1 GiB. The first queries after an idle period hit storage rather than cache. For production OLTP, set minimum ACU high enough to keep the working set in buffer cache, avoiding cold-start latency.

Best Practices:
- For production OLTP, set minimum ACU high enough that `BufferCacheHitRatio` stays above 99% during the lowest-traffic period. Monitor this metric during off-peak hours to validate the minimum ACU setting ([Aurora Serverless v2 capacity and scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- For development and test clusters that tolerate multi-second resume latency, set minimum ACU to 0 (scale-to-zero) to reduce idle compute cost to zero ([Aurora Serverless v2 capacity and scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Document the minimum ACU decision and the latency SLA it supports. Include the `BufferCacheHitRatio` baseline in the documentation so future reviewers understand the rationale ([AWS Well-Architected Framework: Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)).

Improvement Plan:
- Monitor `BufferCacheHitRatio` during off-peak hours for one week. If it drops below 99%, increase the minimum ACU by 0.5 ACU increments until the ratio stabilizes above 99% ([Monitoring Amazon Aurora metrics with Amazon CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- For clusters using 0 ACU (scale-to-zero), measure the resume latency by sending a test query after an idle period. If the latency exceeds the application SLA, raise the minimum ACU ([Aurora Serverless v2 capacity and scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).

Risk Level: Medium
Tier: Core

See also: AASCOST02

---

### AASREL04: Automated Backup and Retention

Is automated backup enabled with a retention period aligned to the RPO, and is the backup window configured during the lowest-traffic period?

Aurora takes continuous automated backups to Amazon S3. The retention period determines how far back you can restore with point-in-time recovery. The default is 1 day. You can restore to any second within the last 24 hours. For production workloads requiring recovery from events discovered after 24 hours, 1 day is insufficient. If data corruption is discovered 48 hours later, a 1-day retention period means every backup already contains the corruption.

Best Practices:
- Set the backup retention period to at least 7 days for production workloads. The maximum is 35 days. Align the retention period to the RPO target defined in AASREL06 ([Backing up and restoring an Aurora DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/BackupRestoreAurora.html)).
- Configure the backup window during the lowest-traffic period to minimize performance impact ([Backing up and restoring an Aurora DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/BackupRestoreAurora.html)).
- Verify backups succeed by checking `LatestRestorableTime` in `describe-db-clusters`. A value more than 5 minutes old indicates a backup failure ([Backing up and restoring an Aurora DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/BackupRestoreAurora.html)).

Improvement Plan:
- Audit the backup retention period. If set to the default 1 day, increase it to match the RPO target ([Backing up and restoring an Aurora DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/BackupRestoreAurora.html)).
- Create a CloudWatch alarm or Lambda function that checks `LatestRestorableTime` every hour and alerts if it falls behind by more than 5 minutes ([Monitoring Amazon Aurora metrics with Amazon CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).

Risk Level: High
Tier: Core

---

### AASREL05: Point-in-Time Recovery Testing

Is point-in-time recovery (PITR) tested on a defined cadence, and does the team verify data integrity after each test restore?

PITR restores the cluster to a new cluster at any second within the retention window. The restore creates a new cluster with a new endpoint. Applications must connect to the new endpoint after recovery. An untested PITR procedure is unvalidated for data integrity and operational readiness.

Best Practices:
- Test PITR quarterly by restoring to a new cluster from the previous day. Verify row counts, checksum critical tables, and confirm application connectivity to the restored cluster ([Restoring a DB cluster to a specified time](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-pitr.html)).
- Measure the time from restore initiation to cluster-available status. Verify this meets the RTO target defined in AASREL06. Restore time depends on cluster volume size and the distance between the restore point and the most recent snapshot ([Restoring a DB cluster to a specified time](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-pitr.html)).
- After the test restore, delete the test cluster to avoid ongoing costs. Automate the restore-validate-delete cycle using a Step Functions workflow triggered by EventBridge on a quarterly schedule ([AWS Step Functions documentation](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)).

Improvement Plan:
- Schedule the first PITR test within the next 30 days. Document the restore time, data validation results, and any issues encountered ([Restoring a DB cluster to a specified time](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-pitr.html)).
- Automate the PITR test with a Step Functions workflow that restores, validates, and deletes the test cluster. Store test results in an S3 bucket for audit purposes ([AWS Step Functions documentation](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)).

Risk Level: High
Tier: Core

See also: AASREL06

---

### AASREL06: RTO/RPO Targets

Are Recovery Time Objective (RTO) and Recovery Point Objective (RPO) targets defined for the cluster, and does the current backup, replication, and failover configuration meet those targets?

Undefined RTO and RPO targets make it impossible to evaluate whether the current configuration meets them. A cluster with a 15-minute RPO cannot rely solely on continuous automated backups if the team takes 30 minutes to notice a corruption event and initiate a restore.

Best Practices:
- Define RTO and RPO targets based on business requirements. Document them in the runbook ([AWS Well-Architected Framework: Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)).
- Map each target to a specific mechanism. For RPO under 1 second, use Aurora Global Database (AASREL10). For RPO of minutes, continuous automated backups with PITR are sufficient. For RTO under 1 minute, ensure a reader instance exists in a different AZ for fast failover ([High availability for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)).
- Test recovery time by restoring from a backup (AASREL05) and measuring end-to-end time from initiation to application-accessible. Verify this meets the RTO target ([Restoring a DB cluster to a specified time](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-pitr.html)).

Improvement Plan:
- Document RTO and RPO targets in the runbook. Include the current backup retention period, failover architecture, and Global Database status ([AWS Well-Architected Framework: Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)).
- If the current configuration does not meet the defined targets, identify the gap and implement the appropriate mechanism (add a reader for RTO, extend retention for RPO, add Global Database for cross-region RPO) ([High availability for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)).

Risk Level: Medium
Tier: Core

---

### AASREL07: Connection Management with RDS Proxy

Is RDS Proxy deployed for workloads that experience connection churn or Lambda-based burst access?

Serverless v2 holds `max_connections` constant at a value derived from the maximum ACU. The limit does not decrease when the cluster scales down within its ACU range. For Lambda-based workloads, each concurrent invocation opens a new connection, and a burst can exhaust the fixed connection limit. RDS Proxy maintains a warm pool of database connections, multiplexing Lambda invocations over them and eliminating per-invocation connection overhead.

Best Practices:
- Deploy RDS Proxy for Lambda-based workloads and any application that opens and closes connections frequently. Configure the proxy with the cluster writer and reader endpoints as targets ([Using Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).
- Set the proxy `MaxConnectionsPercent` to a value that leaves headroom for the database's internal connections. A starting point of 80% reserves 20% of `max_connections` for administrative and monitoring connections ([Using Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).
- Monitor the proxy's `DatabaseConnectionsCurrentlySessionPinned` CloudWatch metric. Pinned sessions bypass connection multiplexing and reduce the proxy's effectiveness. Identify and remove session pinning causes (session variables, temporary tables, prepared statements in MySQL) ([Using Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).

Improvement Plan:
- If the cluster experiences connection errors during Lambda spikes or high-concurrency bursts, deploy RDS Proxy. Measure connection error rates before and after to quantify the improvement ([Using Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).
- Audit application code for session pinning patterns. Refactor to avoid session-level variables and temporary tables where possible ([Using Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).

Risk Level: Medium
Tier: Core

See also: AASSEC10

---

### AASREL08: Failover Testing

Is unplanned failover tested on a defined cadence by triggering a manual failover and measuring promotion time, application reconnection, and data consistency?

Aurora failover promotes a reader to writer in under 35 seconds when a reader exists in another AZ. Remaining recovery time depends on how quickly the application detects and reconnects to the new writer. The cluster endpoint DNS TTL is 5 seconds, but connection pools configured with a longer TTL continue routing to the old IP until they expire their cache. Testing failover reveals these gaps before an actual AZ failure.

Best Practices:
- Test failover quarterly by calling `failover-db-cluster` on the production cluster during a low-traffic window. Measure time from API call to first successful write on the new writer ([Amazon Aurora failover](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)).
- Verify the application reconnects within the RTO target. If it caches DNS, configure the connection pool to honor the 5-second cluster endpoint TTL ([Amazon Aurora failover](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)).
- After failover, verify data consistency by comparing row counts and checksums on critical tables before and after the event ([Amazon Aurora failover](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)).

Improvement Plan:
- Schedule the first failover test within the next 30 days. Document the failover time, application reconnection time, and any errors observed ([Amazon Aurora failover](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)).
- If the application does not reconnect within the RTO target, investigate DNS caching, connection pool configuration, and retry logic. Deploy RDS Proxy (AASREL07), which reduces failover-related connection disruption ([Using Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).

Risk Level: High
Tier: Core

---

### AASREL09: Deletion Protection and Snapshot-on-Delete

Is deletion protection enabled on the cluster, and is the `SkipFinalSnapshot` parameter set to `false` so a final snapshot is created if the cluster is ever deleted?

A single `delete-db-cluster` API call with `SkipFinalSnapshot = true` permanently destroys the cluster and all its data. Deletion protection requires a separate `modify-db-cluster` call before deletion can proceed. Combined with a CloudTrail alarm on `DeleteDBCluster` (AASSEC08), this creates defense in depth against accidental or malicious data destruction.

Best Practices:
- Enable deletion protection on every production cluster. Set `DeletionProtection = true` in the cluster configuration ([Deletion protection for Aurora clusters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DeleteCluster.html)).
- Set `SkipFinalSnapshot = false` and provide a `FinalDBSnapshotIdentifier` in any deletion workflow. This ensures a final snapshot is created even if deletion protection is intentionally disabled for decommissioning ([Deletion protection for Aurora clusters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DeleteCluster.html)).
- Use an SCP (Service Control Policy) in AWS Organizations to deny `rds:DeleteDBCluster` for all principals except a designated break-glass role. This prevents accidental deletion even if the IAM policy allows it ([AWS Organizations SCPs documentation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)).

Improvement Plan:
- Audit all clusters for deletion protection status. Enable it on any cluster where it is disabled ([Deletion protection for Aurora clusters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DeleteCluster.html)).
- Verify IaC templates set `SkipFinalSnapshot = false` and provide a snapshot identifier. CloudFormation skips the final snapshot on stack deletion unless explicitly configured ([AWS CloudFormation Aurora resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-rds-dbcluster.html)).

Risk Level: High
Tier: Core

---

### AASREL10: Global Database for Cross-Region Disaster Recovery

**[Workload-Specific: Global Database]** If your workload requires cross-region disaster recovery, have you deployed an Aurora Global Database with at least one secondary region? Have you validated both the managed failover and detach-and-promote procedures?

Aurora Global Database replicates data from the primary region to up to five secondary regions with replication lag under one second. During a regional outage, promote a secondary cluster to primary. The managed planned failover path (for planned events like region migration) and the unplanned failover path (detach and promote, for actual disasters) have different operational characteristics. Workloads requiring RPO under 1 second and RTO under 1 minute must validate both paths before a real outage.

Best Practices:
- Deploy at least one secondary region with Aurora Global Database. Configure the secondary cluster with the same minimum ACU as the primary so promotion avoids a cold-start delay ([Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)).
- Use managed planned failover for scheduled region switches. This path ensures zero data loss by synchronizing the primary and secondary before switching roles ([Using switchover or failover in Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html)).
- For unplanned disaster recovery, practice the detach-and-promote procedure. Document the target RTO and verify the secondary region can serve production traffic within it ([Recovering from an unplanned outage](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html)).
- Monitor `AuroraGlobalDBReplicationLag`. Alarm at the RPO threshold so you are alerted before lag becomes unacceptable ([Monitoring Aurora Global Database replication](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-monitoring.html)).

Improvement Plan:
- If no secondary region exists, create one and configure the secondary cluster ACU range to match the primary. Run a managed planned failover exercise to validate the procedure ([Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)).
- Create a runbook for unplanned failover that covers DNS updates, application connection string changes, and post-promotion validation queries.

Risk Level: High
Tier: Workload-Specific [Global Database]

---

### AASREL11: Aurora Backtracking for Rapid Recovery from Human Error

**[Workload-Specific: Aurora MySQL]** If you are running Aurora MySQL, have you enabled Backtracking for rapid in-place rewind of the cluster after accidental data changes?

Aurora Backtracking rewinds the cluster to a specific point in time instead of restoring from a snapshot. A snapshot-based PITR restore takes 5 minutes or more depending on cluster volume. Backtracking completes in under 1 minute, regardless of database size. Backtracking is available only for Aurora MySQL and must be enabled at cluster creation time. It cannot be added to an existing cluster.

Best Practices:
- Enable Backtracking when creating the Aurora MySQL cluster. Set `BacktrackWindow` to at least 24 hours (86400 seconds) to cover errors discovered within the first 24 hours ([Aurora MySQL Backtracking](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Managing.Backtrack.html)).
- Monitor `BacktrackChangeRecordsCreationRate` and `BacktrackChangeRecordsStored` in CloudWatch. If the stored records approach the window limit, increase the window or investigate unusually high write rates ([Backtracking metrics](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Managing.Backtrack.html)).
- Combine Backtracking with automated backups and PITR. Backtracking covers fast, in-place recovery from recent errors, while PITR covers longer-duration or more complex recovery scenarios (AASREL05).

Improvement Plan:
- For existing MySQL clusters without Backtracking, migrate to a new cluster with Backtracking enabled via snapshot restore or Aurora cloning ([Aurora MySQL Backtracking](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Managing.Backtrack.html)).
- Document the Backtracking procedure in the runbook, including how to identify the correct timestamp from application logs.

Risk Level: Medium
Tier: Workload-Specific [Aurora MySQL]

---

### AASREL12: Reader Pre-Provisioning for Read Availability

**[Workload-Specific: read-heavy]** If your workload routes read traffic to reader instances, have you pre-created sufficient reader instances to handle peak read load?

Aurora Auto Scaling for reader count (CPU-based) is unavailable on Serverless v2. Pre-create reader instances at a low minimum ACU instead. Pre-created readers at minimum ACU of 0.5 cost $0.06/hour each at idle and scale up when read load arrives. For read-heavy workloads, relying on a single reader creates a single point of failure for read traffic. If that reader fails or is overloaded, read queries reroute to the writer, increasing the writer's ACU consumption.

Best Practices:
- Pre-create at least two reader instances for production read-heavy workloads. Place them in different Availability Zones for redundancy. Set their minimum ACU to a low value (for example, 0.5 ACU) so they cost little when idle ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Set reader minimum ACU to avoid cold-start latency during scale-out. Readers starting at minimum ACU must scale up, adding latency to the first queries they serve (AASREL03).
- Use the reader endpoint for read traffic rather than connecting to individual instance endpoints. The reader endpoint load-balances connections across available readers ([Aurora connection endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html)).

Improvement Plan:
- If only one reader exists, add a second reader in a different AZ. Set both readers to a low minimum ACU. Monitor the `AuroraReplicaLag` metric to ensure readers keep up with replication ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Review the current reader ACU minimum. Increase it if Database Insights (AASOPS04) shows that readers spend the first minutes after launch at high CPU due to connection storms.

Risk Level: Medium
Tier: Workload-Specific [read-heavy]

---

### AASREL13: Application Retry Logic for Failover and Scaling Events

**[Workload-Specific: application resilience]** Does your application implement retry logic with exponential backoff that handles transient connection errors during Aurora failover and ACU scaling events?

Serverless v2 generates transient connection resets during failover (10-20 seconds) and latency spikes during rapid ACU scaling. Applications that lack retry logic return failures during these expected events. A retry strategy with exponential backoff allows recovery from brief disruptions.

Best Practices:
- Implement retry logic for all database calls using exponential backoff with jitter. Start at 100 ms and cap at 5 seconds. Limit retries to 3-5 attempts to avoid masking persistent failures ([Best practices with Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.BestPractices.html)).
- Detect Aurora-specific error codes that indicate failover in progress. For PostgreSQL, watch for `57P01` (admin shutdown) and `08006` (connection failure). For MySQL, watch for error 1105 with the message "The last transaction was aborted due to an unknown error" ([Aurora failover best practices](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)).
- Use the cluster endpoint for write traffic and the reader endpoint for read traffic. These DNS endpoints resolve to the current writer or reader within seconds of a failover ([Aurora connection endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html)).
- Set the JVM/runtime DNS TTL to 30 seconds or less. Default JVM settings cache DNS indefinitely, preventing discovery of the new writer after failover ([Setting the JVM TTL for DNS name lookups](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/jvm-ttl-dns.html)).

Improvement Plan:
- Audit application code for database call sites without retry logic. Add a shared retry wrapper for the Aurora-specific error codes listed above ([Best practices with Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.BestPractices.html)).
- Run a chaos test using `failover-db-cluster` CLI to trigger a failover and measure the application recovery time. Iterate on retry parameters until the recovery meets the RTO target (AASREL06).

Risk Level: Medium
Tier: Workload-Specific [application resilience]

---

## Anti-Patterns

1. **Single-instance cluster with no reader.** Running only a writer instance provides no Multi-AZ compute redundancy. A single Availability Zone failure takes the database offline until Aurora provisions a replacement in up to 15 minutes. Always maintain at least one reader in a different AZ (AASREL01).

2. **Minimum ACU equals maximum ACU.** Setting the same value for both turns Serverless v2 into a fixed-capacity deployment. The cluster loses the ability to handle traffic spikes and cannot scale down during idle periods. Maintain a range between min and max ACU (AASREL02, AASREL03).

3. **Default one-day backup retention, never reviewed.** The default backup retention period is one day. If an accidental data modification is discovered after 24 hours, PITR can no longer reach the pre-modification state. Set retention to at least seven days and align it with the workload's recovery requirements (AASREL04).

4. **Never testing point-in-time recovery.** Enabling automated backups does not validate the restore procedure. A failed PITR attempt during an actual incident delays recovery. Test PITR at least quarterly by restoring to a new cluster and running validation queries (AASREL05).

5. **Lambda functions connecting directly to Aurora, bypassing RDS Proxy.** Lambda's burst concurrency model opens hundreds of connections in seconds, potentially exhausting the fixed `max_connections` limit derived from the maximum ACU setting. Each failed attempt returns an error to the calling Lambda. Place RDS Proxy between Lambda and Aurora to pool and reuse connections (AASREL07).

6. **JVM applications using default infinite DNS caching.** The JVM caches DNS lookups indefinitely by default. After an Aurora failover, the cluster endpoint resolves to the new writer, but JVM applications continue sending traffic to the old IP address until the process restarts. Set `networkaddress.cache.ttl` to 30 seconds or less (AASREL13).
