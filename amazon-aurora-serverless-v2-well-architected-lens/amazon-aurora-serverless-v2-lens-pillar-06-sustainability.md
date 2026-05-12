Last Reviewed: 2026-04

# Sustainability

## Scope

Aurora Serverless v2 automatically scales compute capacity, adjusting resource consumption to match actual demand. This elasticity reduces idle compute compared to provisioned instances, which run at fixed capacity regardless of utilization. Sustainability optimization for Serverless v2 focuses on minimizing the idle resource floor (minimum ACU) and removing idle compute during low-traffic periods via scale-to-zero. Additional focus areas include reducing unnecessary I/O through query and index optimization, right-sizing reader instances, and deleting data that has exceeded its retention period.

Core sub-domains cover region selection for renewable energy, Graviton-based ACU efficiency, demand-aligned auto-scaling, and scale-to-zero for idle-period suspension. Additional sub-domains cover query optimization to reduce I/O and compute consumption, backup and snapshot lifecycle management, reader instance right-sizing, I/O-Optimized storage for I/O efficiency, data retention and cleanup, and connection efficiency.

## Design Principles

1. Use Serverless v2 auto-scaling as the primary sustainability mechanism. The cluster scales down when demand drops, releasing compute capacity that provisioned instances would hold idle. The wider the gap between minimum and maximum ACU, the more effectively the cluster matches energy consumption to actual demand.
2. Set the minimum ACU to the lowest value the workload tolerates. Every ACU above the true minimum runs continuously, consuming energy whether the cluster is serving queries or idle. For non-production environments, scale-to-zero pauses compute after the configured idle timeout when no connections are active.
3. Tune queries and add indexes to reduce the ACU and I/O required per transaction. A query that performs a full table scan consumes more compute and I/O than the same query served by an index lookup. Reducing per-query resource consumption lowers the average ACU level and the total energy consumed.
4. Select AWS regions with higher renewable energy commitments when latency and data residency allow. Region selection can improve the workload's sustainability profile with no architecture changes.
5. Delete data that has exceeded its retention requirement. Storage consumes energy for replication, backup, and durability maintenance. Data retained beyond the required retention period continues to consume storage energy with no operational value.

## Serverless v2 vs. Provisioned Contrast

| Feature/Behavior | Aurora Serverless v2 | Aurora Provisioned | Implication |
|---|---|---|---|
| Compute scaling | Automatic, continuous (0.5 ACU increments) | Fixed capacity. Manual resize or Auto Scaling for readers | Serverless v2 matches compute to demand automatically. Provisioned runs at fixed capacity regardless of demand |
| Idle behavior | Scales to minimum ACU. Can scale to 0 ACU (pause) | Runs at full instance capacity regardless of load | Serverless v2 releases unused compute. Provisioned consumes fixed energy during idle periods |
| Graviton architecture | ACU runs on Graviton processors | Available via specific instance families (db.r7g, db.r8g) | Both use energy-efficient Graviton. Serverless v2 gets it automatically |
| Reader scaling | Readers scale ACU independently based on load | Readers run at fixed instance capacity | Serverless v2 readers consume only the energy their load requires. Provisioned readers are fixed |
| Storage efficiency | Same Aurora shared storage layer | Same Aurora shared storage layer | No difference. Both use the same efficient distributed storage |

See index.md for the full Serverless v2 vs. Provisioned comparison table.

## Review Questions

### AASSUS01: Region Selection for Renewable Energy

**[Workload-Specific: sustainability-focused]** Is the Aurora cluster deployed in an AWS region with a higher renewable energy commitment, where latency and data residency requirements allow?

AWS publishes sustainability data by region, including the percentage of energy sourced from renewables. Selecting a region with a higher renewable energy mix reduces the workload's carbon footprint without architecture changes.

Latency requirements and data residency regulations constrain region selection. This question applies to teams with flexibility in region choice and to new deployments.

Best Practices:
- Review AWS sustainability data when selecting a region for new Aurora clusters. Prefer regions with higher renewable energy percentages when latency and compliance requirements allow ([AWS Sustainability](https://aws.amazon.com/sustainability/)).
- For multi-region deployments using Aurora Global Database, evaluate placing the secondary region in a location with a higher renewable energy commitment. Secondary clusters serve only replication and DR traffic, so latency constraints on region choice are less strict than for the primary (AASREL10) ([AWS Sustainability](https://aws.amazon.com/sustainability/)).

Improvement Plan:
- Document the latency and data residency constraints that determine region selection for the workload. If no constraint prevents choosing a greener region, plan a migration ([AWS Sustainability](https://aws.amazon.com/sustainability/)).

Risk Level: Low
Tier: Workload-Specific [sustainability-focused]

---

### AASSUS02: Graviton-Based ACU Efficiency

Is the team aware that Aurora Serverless v2 ACUs run on Graviton processors, and are workloads migrated from provisioned x86 instances benefiting from this efficiency?

Serverless v2 runs on AWS Graviton processors, which deliver higher performance per watt than x86 alternatives. Teams migrating from provisioned Aurora on x86 instance families (db.r6i, db.m6i) to Serverless v2 gain the Graviton efficiency automatically. Teams running provisioned x86 instances alongside Serverless v2 can capture the same gain by migrating to Serverless v2 or to Graviton-based provisioned instances.

Best Practices:
- Use Aurora Serverless v2 for workloads with variable traffic patterns. The Graviton-based ACU provides better performance per watt than x86 provisioned instances, and the auto-scaling further reduces energy consumption during low-traffic periods ([Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)).
- For workloads that remain on provisioned Aurora, use Graviton-based instance families (db.r7g, db.r8g) rather than x86 families (db.r6i, db.m6i). Graviton instances deliver comparable or better performance at lower energy consumption ([AWS Graviton](https://aws.amazon.com/ec2/graviton/)).

Improvement Plan:
- Inventory all Aurora clusters. Identify provisioned clusters running on x86 instance types. Evaluate migration to Serverless v2 or to Graviton-based provisioned instances ([Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)).

Risk Level: Low
Tier: Core

---

### AASSUS03: Demand-Aligned Auto-Scaling

Is the ACU range configured so the cluster scales down to minimum ACU during low-traffic periods, rather than holding excess capacity?

Serverless v2 reduces energy consumption only when the cluster scales down during low-demand periods. If the minimum ACU exceeds the workload's idle requirement, the cluster holds capacity that consumes energy but serves no queries. If the maximum ACU is below the peak requirement, the cluster cannot scale up. It spends more time at 100% CPU, consuming more energy per query than if it had scaled higher and completed the work faster.

Best Practices:
- Set the minimum ACU to the lowest value that meets cold-start latency requirements (AASCOST02). Connection limits are derived from the maximum ACU, not the minimum. Every ACU above the required minimum runs continuously and consumes energy regardless of query activity ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Monitor `ServerlessDatabaseCapacity` to verify that the cluster scales down during off-peak hours. If the metric stays flat at or near the minimum ACU during known low-traffic periods, the scaling is working. If it stays elevated, investigate whether connection pools or background jobs are preventing scale-down ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Ensure application connection pools release idle connections so the cluster can scale down. Persistent idle connections signal to the cluster that capacity is needed, preventing scale-down even when no queries are running (AASPERF04) ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).

Improvement Plan:
- Review the `ServerlessDatabaseCapacity` metric over a 7-day period. Identify periods where the cluster stayed at elevated capacity with no active queries. Investigate whether idle connections, cron jobs, or monitoring queries are preventing scale-down ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Reduce the minimum ACU if the p5 consumption is consistently at the minimum and cold-start latency is acceptable (AASCOST02).

Risk Level: Medium
Tier: Core

---

### AASSUS04: Scale-to-Zero for Idle Compute Reduction

Are non-production clusters configured with scale-to-zero (0 ACU minimum) so they consume no compute energy during idle periods?

Scale-to-zero pauses cluster compute entirely after a configurable idle timeout. While paused, the cluster consumes no compute energy. Only storage continues. For development, staging, and QA clusters active 10 hours per day on a 5-day week, scale-to-zero reduces compute energy by 70%. This reduction compares to a cluster running continuously at minimum ACU.

Best Practices:
- Set the minimum ACU to 0 on all non-production clusters. Configure the idle timeout to match the team's work patterns (AASCOST04) ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- For production clusters with idle periods exceeding 2 hours (for example, internal tools), evaluate scale-to-zero if a 15-second resume delay is acceptable. Set client timeouts above 15 seconds. If idle for more than 24 hours, set timeouts to 30 seconds or more for the deeper sleep resume path ([Aurora Serverless v2 auto-pause](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)).

Improvement Plan:
- Inventory all non-production Serverless v2 clusters. Enable scale-to-zero on any with minimum ACU above 0 and no documented reason to stay warm ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Monitor the frequency of scale-to-zero events. A cluster that never pauses despite being configured for scale-to-zero may have persistent connections preventing the idle timeout from triggering (AASSUS03).

Risk Level: Medium
Tier: Core

---

### AASSUS05: Query and Index Optimization for Resource Efficiency

Are the most resource-intensive queries tuned with targeted indexes to minimize the compute and I/O consumed per transaction?

A query that performs a full table scan reads every row, consuming more ACU and I/O than the same query served by an index lookup. Query optimization reduces ACU consumption and energy use. The query and index optimization practices in AASPERF03 apply here.

Best Practices:
- Use Database Insights (AASPERF02) to identify the top SQL statements by ACU consumption. Tune the top 5 statements with targeted indexes before addressing lower-ranked queries ([Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).
- Run `EXPLAIN ANALYZE` on high-ACU queries to identify sequential scans, inefficient joins, and sort operations that spill to disk. Each of these consumes more compute than necessary (AASPERF03) ([Amazon Aurora best practices](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.BestPractices.html)).
- Remove unused indexes. Each index increases write amplification (every INSERT, UPDATE, and DELETE must update all indexes), consuming extra I/O and compute on every write operation (AASPERF03) ([Amazon Aurora best practices](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.BestPractices.html)).

Improvement Plan:
- Measure the average `ServerlessDatabaseCapacity` before and after optimizing the top 5 queries. A reduction in average ACU confirms that the optimization reduced energy consumption ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Schedule quarterly query optimization reviews. Correlate the Database Insights top SQL list with the average ACU trend to prioritize optimization work by expected ACU reduction.

Risk Level: Medium
Tier: Core

---

### AASSUS06: Backup and Snapshot Lifecycle Management

Are backup retention periods and manual snapshots managed to avoid storing data beyond the required recovery window?

Automated backups and manual snapshots consume storage in Amazon S3. The storage layer maintains backup data with continuous replication for durability, consuming energy. Backup data beyond the required recovery window provides no operational value but still consumes storage energy. Manual snapshots persist until explicitly deleted and accumulate storage charges with no upper bound.

Best Practices:
- Set the automated backup retention period to match the workload's RPO requirement. Do not exceed the required retention (AASCOST07) ([Backing up and restoring an Aurora cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/BackupRestoreAurora.html)).
- Audit manual snapshots quarterly. Delete snapshots older than the workload's retention requirement or created for one-time purposes (for example, pre-migration snapshots) that have passed their useful date ([Backing up and restoring an Aurora cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/BackupRestoreAurora.html)).
- For non-production clusters, set backup retention to 1 day (the minimum). Dev/test environments do not need multi-day PITR capability (AASCOST07).

Improvement Plan:
- List all manual snapshots with `aws rds describe-db-cluster-snapshots --snapshot-type manual`. Delete snapshots older than the retention requirement ([Backing up and restoring an Aurora cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/BackupRestoreAurora.html)).
- Automate manual snapshot cleanup with a scheduled Lambda function that deletes snapshots older than a configurable age.

Risk Level: Low
Tier: Core

---

### AASSUS07: Reader Instance Right-Sizing for Sustainability

Are reader instances scaled to match actual read demand, rather than running excess readers during low-traffic periods?

Each Serverless v2 reader consumes ACU independently. A cluster with three readers at minimum ACU 2 each consumes 6 ACU even with no read traffic. Aurora does not support dynamic reader addition and removal on Serverless v2. Every pre-created reader is a permanent energy commitment at its minimum ACU.

Best Practices:
- Pre-create only the number of readers required for read-availability and failover objectives (AASPERF07, AASREL12). Each additional reader adds a permanent energy baseline that persists regardless of traffic ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Set reader minimum ACU to the lowest value that avoids cold-start latency for the read workload. Readers do not need the same minimum ACU as the writer unless they serve the same query mix (AASCOST09) ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- For non-production clusters, remove dedicated readers entirely. Route all traffic to the writer. Add readers only during load testing (AASCOST09).

Improvement Plan:
- Review `ServerlessDatabaseCapacity` per reader over the past 30 days. If any reader consistently stays at minimum ACU with negligible query activity, remove it to stop the idle energy consumption ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Audit each reader against its documented purpose (failover target, read separation, analytics offload). If no purpose is documented, remove it.

Risk Level: Low
Tier: Core

---

### AASSUS08: I/O-Optimized Storage for I/O Efficiency

Is I/O-Optimized storage evaluated to remove the cost-driven need for I/O-avoidance workarounds that add architectural components and increase total resource consumption?

On Standard storage, teams add caching layers, denormalized data, or restructured queries solely to reduce I/O charges. These workarounds add architectural components that increase total compute footprint (for example, running an ElastiCache cluster as an I/O avoidance layer). I/O-Optimized storage removes the per-I/O charge that drives these workarounds.

Best Practices:
- Evaluate I/O-Optimized storage for workloads where I/O cost avoidance has driven architectural complexity (AASCOST05, AASPERF06). If switching to I/O-Optimized allows simplifying the architecture (e.g., removing a caching layer), the sustainability benefit increases because fewer running components consume less total energy ([Aurora I/O-Optimized](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).
- After switching to I/O-Optimized, review whether I/O-avoidance caching layers or denormalization patterns can be removed. Document the decision and the expected reduction in system complexity.

Improvement Plan:
- Identify architectural components that exist primarily to reduce Aurora I/O costs (e.g., read-through caches, materialized views refreshed on a schedule). Calculate the energy cost of running those components vs. the I/O cost savings they provide on Standard storage ([Aurora I/O-Optimized](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).
- If I/O-Optimized makes those components unnecessary, plan their removal as a sustainability improvement.

Risk Level: Low
Tier: Core

---

### AASSUS09: Data Retention and Cleanup

Is application data that has exceeded its retention requirement deleted or archived to reduce ongoing storage energy consumption?

Aurora storage consumes energy for replication (6 copies across 3 AZs), backup maintenance, and I/O operations. Data kept in the database beyond its required retention period consumes that energy with no operational benefit. Unlike log systems with automatic expiry policies, relational databases require explicit application-level data deletion or archival.

Best Practices:
- Define retention policies for each table or data domain. Implement scheduled cleanup jobs (e.g., a Lambda function or database event scheduler) that delete or archive rows past the retention period ([Amazon Aurora best practices](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.BestPractices.html)).
- For data that must be retained for compliance but is never queried, archive it to Amazon S3 (via `SELECT INTO OUTFILE S3` for MySQL or `aws_s3.query_export_to_s3` for PostgreSQL). Then delete from Aurora. S3 storage is more energy-efficient for cold data than Aurora's 6-copy replicated storage ([Exporting data from Aurora to S3](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Integrating.SaveIntoS3.html)).
- Monitor table sizes over time. A table that grows monotonically while business data volume stays flat indicates missing cleanup logic.

Improvement Plan:
- Audit the largest tables by row count and storage size. For each table, confirm that a retention policy exists and that cleanup jobs are running on schedule ([Amazon Aurora best practices](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.BestPractices.html)).
- For tables that have no retention policy, work with the application team to define retention requirements. Implement cleanup jobs for tables where data older than the retention period has no operational value.

Risk Level: Medium
Tier: Core

---

### AASSUS10: Connection Efficiency

Are database connections managed to minimize the compute overhead of idle connections and connection churn?

Each database connection consumes memory on the Aurora instance in proportion to the current ACU. Idle connections hold memory but serve no queries, preventing the cluster from scaling down. Connection churn (repeatedly opening and closing connections) consumes CPU cycles on handshake processing. Both patterns increase average ACU consumption beyond what the query workload requires, adding energy use with no throughput gain.

Best Practices:
- Configure a 5-minute idle timeout in the application connection pool to release idle connections and allow the cluster to scale down (AASPERF04) ([Amazon Aurora best practices](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.BestPractices.html)).
- For Lambda-based workloads, use RDS Proxy to multiplex connections (AASPERF11). RDS Proxy removes per-invocation connection overhead and reduces total connection count ([Using RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).
- Monitor `DatabaseConnections` in CloudWatch. If the connection count stays high during known low-traffic periods, investigate which clients are holding idle connections and configure them to release sooner ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).

Improvement Plan:
- Correlate `DatabaseConnections` with `ServerlessDatabaseCapacity` over a 7-day period. If connections remain high while query throughput drops, idle connections are preventing scale-down. Configure shorter idle timeouts in the application connection pool ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- For workloads where multiple microservices connect to the same cluster, evaluate whether RDS Proxy or a shared connection pool reduces total connection count and enables better scale-down behavior.

Risk Level: Low
Tier: Core

---

## Anti-Patterns

1. **Non-production clusters running continuously, never pausing to conserve compute.** Dev, staging, and QA clusters active 10 hours a day consume compute energy for 14 idle hours per day if they cannot pause. Enable scale-to-zero so the cluster consumes no compute energy during idle periods (AASSUS04).

2. **Minimum ACU set higher than the workload requires.** Excess minimum ACU runs continuously, consuming energy whether queries are flowing or not. Set the minimum based on observed p5 consumption and connection requirements, not estimates (AASSUS03, AASCOST02).

3. **Idle database connections preventing cluster scale-down.** Applications that hold open connections but send no queries signal to the cluster that capacity is needed. The cluster stays at a higher ACU than the query workload requires, consuming energy that serves no queries. Configure connection pool idle timeouts (AASSUS10).

4. **Retaining manual snapshots indefinitely.** Manual snapshots persist until deleted and accumulate storage that consumes energy for replication and durability. Delete snapshots that are no longer needed for recovery (AASSUS06).

5. **Running multiple readers with high minimum ACU during off-peak hours.** Each reader consumes ACU independently. Three readers at minimum 4 ACU each consume 12 ACU continuously during idle periods. Remove readers that have no documented purpose and set the remaining reader minimum ACU to the lowest acceptable value (AASSUS07).

6. **Never optimizing high-ACU queries.** A frequently executed inefficient query can account for a disproportionate share of total ACU consumption. Optimizing it with a proper index reduces average ACU consumption and total energy use (AASSUS05).
