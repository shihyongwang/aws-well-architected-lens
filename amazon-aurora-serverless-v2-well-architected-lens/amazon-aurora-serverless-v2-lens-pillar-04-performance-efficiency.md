Last Reviewed: 2026-04

# Performance Efficiency

## Scope

Aurora Serverless v2 abstracts instance type selection and capacity provisioning behind an ACU (Aurora Capacity Unit) range. Operators do not choose instance families or vCPU counts. Instead, performance tuning covers ACU ceiling selection, query and index tuning, connection management, storage configuration, and read/write traffic routing to the correct endpoints.

Core sub-domains cover ACU capacity sizing for peak performance, query performance analysis with Database Insights, index and query plan optimization, and connection pooling strategy. Additional sub-domains cover parameter group tuning, I/O-Optimized storage selection, read/write traffic separation, performance baselining, slow query identification, and local storage acceleration with Aurora Optimized Reads.

For workloads using RDS Proxy, the Data API, or Aurora Global Database, additional performance considerations apply. These include connection multiplexing overhead, HTTP-based access latency, and cross-region read locality.

## Design Principles

1. Set the maximum ACU high enough that the cluster never throttles under peak load. Aurora Serverless v2 scales automatically, but only up to the configured maximum. If the workload hits the ceiling, queries queue and latency spikes. The maximum ACU is a performance guardrail, not a cost control.
2. Use Database Insights to identify the top SQL statements by wait time before tuning anything. Tuning queries before collecting load data can target queries that contribute little to load. Database Insights identifies the queries that contribute the most to database load.
3. Separate read and write traffic at the endpoint level. Sending all queries to the writer instance leaves reader capacity unused and concentrates load on a single node. The reader endpoint distributes read traffic across all available readers.
4. Establish performance baselines before and after every configuration change. A missing baseline leaves no way to measure whether a parameter change, ACU adjustment, or new index helped or hurt.
5. Choose I/O-Optimized storage for I/O-heavy workloads where I/O costs exceed 25% of the total Aurora bill. The included I/O pricing removes per-I/O charges, making I/O costs predictable regardless of query volume.

## Serverless v2 vs. Provisioned Contrast

| Feature/Behavior | Aurora Serverless v2 | Aurora Provisioned | Implication |
|---|---|---|---|
| Compute sizing | ACU range (min/max). Scales in 0.5-ACU increments | Fixed instance type (e.g., db.r6g.2xlarge) | Serverless v2 requires ACU ceiling planning. Provisioned requires instance type selection |
| Memory allocation | Proportional to current ACU (~2 GiB per ACU) | Fixed to instance type | Serverless v2 memory grows and shrinks with load. Provisioned memory is static |
| `max_connections` | Constant. Derived from the configured maximum ACU. Changes only when the maximum ACU setting is modified and the instance is rebooted | Fixed per instance type | Neither Serverless v2 nor provisioned drops connections during normal operation. Serverless v2 bases the limit on maximum ACU. Provisioned bases it on instance class. |
| Storage I/O pricing | Standard (pay-per-I/O) or I/O-Optimized (included) | Standard (pay-per-I/O) or I/O-Optimized (included) | Same storage options. I/O-Optimized removes I/O cost variability for both |
| Local storage (Optimized Reads) | Available on supported ACU levels | Available on db.r6gd, db.r7gd, db.x2gd | Serverless v2 gets local NVMe automatically at sufficient ACU. Provisioned requires specific instance family |
| Read scaling | Pre-create readers at low minimum ACU. Each reader scales ACU independently with load | Aurora Auto Scaling policies add/remove provisioned readers dynamically based on CPU utilization | Aurora Auto Scaling reader policies are not supported on Serverless v2. Pre-created readers handle demand by scaling their ACU vertically |

See index.md for the full Serverless v2 vs. Provisioned comparison table.

## Review Questions

### AASPERF01: ACU Capacity Ceiling for Peak Performance

Is the maximum ACU configured high enough that the cluster never reaches the ceiling during peak workload periods?

Aurora Serverless v2 scales automatically, but only up to the configured maximum ACU. When the cluster reaches its ceiling, queries queue, latency rises, and `ServerlessDatabaseCapacity` flatlines at the maximum value. The maximum ACU is a performance guardrail. Setting it too low creates a hard limit that query optimization cannot resolve.

Best Practices:
- Set the maximum ACU based on observed peak `ServerlessDatabaseCapacity` plus at least 20% headroom. Monitor the metric over a full business cycle (weekly, monthly, quarterly peaks) before finalizing the ceiling ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Create a CloudWatch alarm that fires when `ServerlessDatabaseCapacity` exceeds 80% of the configured maximum ACU for more than 5 minutes. The alarm gives early warning before the cluster hits the ceiling ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Review maximum ACU after every major application release or traffic pattern change. A new feature that doubles query volume will require raising the ceiling ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).

Improvement Plan:
- Query CloudWatch for the peak `ServerlessDatabaseCapacity` over the past 30 days. If the peak exceeds 80% of the current maximum ACU, increase the maximum ACU to provide at least 20% headroom above the observed peak ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Add the 80% ceiling alarm to the operational dashboard and the on-call notification channel (AASOPS01).

Risk Level: High
Tier: Core

---

### AASPERF02: Database Insights for Query Performance Analysis

Is Database Insights enabled, and is the team using it to identify the top SQL statements by wait time, CPU consumption, and call frequency?

Database Insights (the successor to Performance Insights) provides a visual breakdown of database load by wait event, SQL statement, host, and user. The `DBLoad` metric shows the number of active sessions, and `DBLoadCPU` shows CPU-attributed load. Optimizing a query that accounts for 40% of total wait time reduces more load than optimizing ten queries that each account for 1%.

Best Practices:
- Enable Database Insights in Standard mode (free, 7-day retention) at a minimum on every cluster. Use Advanced mode (465+ day retention, paid) for production workloads that require historical trend analysis or compliance-driven retention ([Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).
- Review the top SQL tab weekly. Sort by total wait time to identify the statements with the highest aggregate impact. Focus optimization effort on the top 5 statements before addressing lower-ranked queries ([Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).
- Correlate `DBLoad` spikes with `ServerlessDatabaseCapacity` scaling events. When DBLoad increases sharply and ACU does not scale fast enough, review wait events to identify the bottleneck: CPU, I/O, lock contention, or network ([Monitoring Aurora with Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).

Improvement Plan:
- Enable Database Insights on clusters where it is not active. Run `aws rds modify-db-instance --database-insights-mode standard` for the free tier ([Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DatabaseInsights.html)).
- Create a recurring calendar task to review the top SQL tab. Document the top 5 statements and their wait profiles as the baseline for the next review cycle (AASPERF08).

Risk Level: Medium
Tier: Core

---

### AASPERF03: Query Plan Analysis and Index Optimization

Does the team analyze the most resource-intensive queries with `EXPLAIN` (or `EXPLAIN ANALYZE`), and does the team identify and create missing indexes based on actual query patterns?

A missing index forces a sequential scan (PostgreSQL) or full table scan (MySQL) that reads every row in the table. For large tables, this dominates query time and drives up both ACU consumption and I/O cost. Adding the right index can reduce a query from seconds to under 10 ms. Conversely, unused indexes consume storage, slow down writes, and increase I/O during vacuum (PostgreSQL) or buffer pool churn (MySQL).

Best Practices:
- Run `EXPLAIN ANALYZE` on every query identified in the Database Insights top SQL list (AASPERF02). Look for sequential scans on large tables, nested loop joins with high row estimates, and sort operations that spill to disk ([PostgreSQL EXPLAIN documentation](https://www.postgresql.org/docs/current/sql-explain.html), [MySQL EXPLAIN documentation](https://dev.mysql.com/doc/refman/8.0/en/explain.html)).
- Create composite indexes that match the `WHERE`, `JOIN`, and `ORDER BY` clauses of the most expensive queries. Place high-selectivity columns first in the index definition ([Amazon Aurora best practices](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.BestPractices.html)).
- Periodically audit for unused indexes. In PostgreSQL, query `pg_stat_user_indexes` for indexes with zero `idx_scan`. In MySQL, query `performance_schema.table_io_waits_summary_by_index_usage` for indexes with zero read operations. Drop confirmed unused indexes to reduce write amplification ([Amazon Aurora best practices](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.BestPractices.html)).

Improvement Plan:
- Take the top 5 queries from Database Insights and run `EXPLAIN ANALYZE` on each. Document the current plan and identify missing indexes. Create the indexes and re-run `EXPLAIN ANALYZE` to confirm the plan changed from sequential scan to index scan ([Amazon Aurora best practices](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.BestPractices.html)).
- Schedule a quarterly unused-index audit. Remove indexes that have had zero scans since the last audit.

Risk Level: Medium
Tier: Core

---

### AASPERF04: Connection Pooling Strategy

Is a connection pooling mechanism in place to prevent excessive connection overhead and to protect the database from connection storms?

Each database connection consumes memory on the Aurora instance. Serverless v2 holds `max_connections` constant at a value derived from the maximum ACU. Lambda functions open one connection per concurrent invocation, exhausting the fixed limit during bursts. A connection pooler (application-side pool, RDS Proxy, or a compatible external pooler) reuses existing connections, reducing connection overhead and the risk of exhausting the fixed limit.

Best Practices:
- Configure application-side connection pools with a maximum size below `max_connections` for the configured maximum ACU. Because `max_connections` is constant within the ACU range, the pool maximum does not change for scale-down events ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- Set connection idle timeout in the pool to reclaim unused connections. A 5-minute idle timeout reclaims idle connections before they accumulate. Idle connections consume memory on the database instance and serve no queries ([Amazon Aurora best practices](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.BestPractices.html)).
- Monitor `DatabaseConnections`. Alarm at 80% of `max_connections` for the configured maximum ACU as early warning of connection pressure ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).

Improvement Plan:
- Audit connection pool settings. Look up `max_connections` for your configured maximum ACU in the Serverless v2 capacity documentation and verify the total pool size across all instances stays below it ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).
- If the application uses a framework with default unlimited connections, configure explicit pool limits before the next deployment.

Risk Level: Medium
Tier: Core

---

### AASPERF05: Parameter Group Tuning for Performance

Are database engine parameters reviewed and tuned for the workload's performance profile, rather than left entirely at defaults?

Aurora Serverless v2 uses DB cluster parameter groups. Default values require no tuning for general-purpose workloads. These parameters have measurable performance impact for specific workload types. For PostgreSQL, `work_mem` controls sort and hash memory before spilling to disk, and `shared_preload_libraries` controls which extensions load at startup. The `random_page_cost` parameter influences the planner's preference for index scans over sequential scans. For MySQL, `innodb_buffer_pool_size` scales automatically with ACU, but `tmp_table_size`, `max_heap_table_size`, and `join_buffer_size` can be tuned to reduce disk-based temporary tables.

Best Practices:
- Review parameter group settings against the workload profile. For OLTP workloads with small transactions, keep `work_mem` (PostgreSQL) or `sort_buffer_size` (MySQL) conservative to avoid memory pressure from high concurrency. For analytics queries, increase these values to reduce disk spills ([Working with parameter groups](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_WorkingWithParamGroups.html)).
- Set `random_page_cost` to 1.1 (PostgreSQL) for Aurora. Aurora uses SSD-backed distributed storage where random reads incur the same I/O cost as sequential reads. The default value of 4.0 biases the planner toward sequential scans when index scans would be faster ([Amazon Aurora PostgreSQL best practices](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.BestPractices.html)).
- Use a custom parameter group rather than the default group. The default group cannot be modified. Apply changes that require a reboot during a planned maintenance window ([Working with parameter groups](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_WorkingWithParamGroups.html)).

Improvement Plan:
- Compare the current parameter group against the Aurora documentation's recommended values for the engine version. Adjust any parameter that deviates from recommendations and has no documented justification ([Working with parameter groups](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_WorkingWithParamGroups.html)).
- After changing any parameter, re-run the performance baseline test (AASPERF08) to confirm that the change reduced p99 latency or increased throughput for the target query.

Risk Level: Medium
Tier: Core

---

### AASPERF06: I/O-Optimized Storage Configuration

Has the team evaluated Aurora I/O-Optimized storage for workloads where I/O costs exceed 25% of the total Aurora bill?

Aurora offers two storage configurations, Standard (pay-per-I/O) and I/O-Optimized (I/O costs included in the storage price, with a higher per-GiB-month rate). For I/O-heavy workloads, switching to I/O-Optimized reduces total cost by 40% on average while also removing I/O cost variability from the billing model. The performance behavior is identical. The difference is purely in pricing. With I/O-Optimized, query I/O volume does not affect the storage bill.

Best Practices:
- Calculate the I/O cost percentage from the last 3 months of Aurora billing. If I/O costs exceed 25% of the total Aurora spend, evaluate I/O-Optimized storage ([Aurora I/O-Optimized](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).
- Switch to I/O-Optimized via `modify-db-cluster --storage-type aurora-iopt1`. The change takes effect immediately with no downtime. You can switch back to Standard once per 30-day period ([Aurora I/O-Optimized](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).
- After switching, monitor the monthly bill for 2-3 months to confirm the expected savings materialized. I/O-Optimized is not beneficial for low-I/O workloads where the higher per-GiB rate exceeds the I/O cost savings ([Aurora I/O-Optimized](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).

Improvement Plan:
- Pull `VolumeReadIOPs` and `VolumeWriteIOPs` from CloudWatch for the past 90 days. Multiply total I/O operations by the per-I/O price and compare against the I/O-Optimized storage premium to determine which configuration is cheaper ([Monitoring with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- If the workload is seasonal, evaluate I/O costs during peak months, not just averages. A seasonal workload with I/O-heavy peak months can still benefit from I/O-Optimized even when baseline I/O is low.

Risk Level: Medium
Tier: Core

---

### AASPERF07: Read/Write Endpoint Separation

Is read traffic routed to the reader endpoint (or custom endpoints) so that reader instances share the query load instead of concentrating all traffic on the writer?

Aurora provides the cluster (writer) endpoint, the reader endpoint, and custom endpoints. The writer endpoint always routes to the current primary instance. The reader endpoint load-balances connections across all reader instances using DNS round-robin. Sending all queries to the writer leaves readers idle and concentrates load on a single node. Routing eligible read queries to the reader endpoint reduces writer load with no database-level tuning required.

Best Practices:
- Configure the application to use the writer endpoint for INSERT, UPDATE, DELETE, and DDL statements. Use the reader endpoint for SELECT statements that tolerate replication lag under 20 ms ([Aurora connection endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html)).
- For workloads that require read-after-write consistency on specific queries, route those queries to the writer endpoint. Route all other reads to the reader endpoint ([Aurora connection endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html)).
- Use custom endpoints to create endpoint groups for different workload types. Route analytics queries to a subset of readers with higher ACU settings. Keep OLTP reads on a separate reader set ([Creating a custom endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html)).

Improvement Plan:
- Audit application connection strings to identify which endpoints are in use. If the writer endpoint is used for all traffic, refactor the application to use the reader endpoint for eligible SELECT queries ([Aurora connection endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html)).
- Measure writer `CPUUtilization` before and after the split. It will drop in proportion to the read traffic redirected to readers.

Risk Level: Medium
Tier: Core

---

### AASPERF08: Performance Baselines and Benchmarking

Has the team established documented performance baselines for query latency, throughput, and ACU consumption under representative load?

A performance baseline measures the impact of any change, including parameter updates, index additions, ACU range adjustments, or engine upgrades. A team that skips the baseline has no reference point to quantify the effect of a change or detect regressions. Capture p50, p90, and p99 query latencies, transactions per second, and the `ServerlessDatabaseCapacity` profile under representative load.

Best Practices:
- Capture CloudWatch metrics for `ServerlessDatabaseCapacity`, `CPUUtilization`, `DatabaseConnections`, `SelectLatency`, `InsertLatency`, `UpdateLatency`, `DeleteLatency`, and `CommitLatency` during a representative load test. Store the results in version control as the baseline document ([Monitoring Aurora metrics](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Re-capture baselines after every engine version upgrade, parameter group change, or ACU range modification. Compare p50, p90, and p99 latencies against the previous baseline to detect regressions ([Monitoring Aurora metrics](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringAurora.html)).
- Use Database Insights (AASPERF02) to capture the top SQL wait-time breakdown as part of the baseline. A shift in the dominant wait event after a change indicates a performance characteristic change even if aggregate latency appears similar.

Improvement Plan:
- Run a load test using the production query mix against a clone of the production cluster. Document p50, p90, and p99 latencies for the top 10 queries. Store the baseline alongside the test harness configuration so it can be reproduced ([Aurora cloning](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)).
- Create a CloudWatch dashboard that overlays current metrics against the stored baseline values. Review the dashboard after every configuration change.

Risk Level: Medium
Tier: Core

---

### AASPERF09: Slow Query Log Configuration and Analysis

Are slow query logs enabled with thresholds calibrated to the workload's latency targets, and does the team review the logs weekly?

Slow query logs capture queries exceeding a configured duration threshold, providing per-execution detail that complements the aggregate view from Database Insights. For PostgreSQL, the `log_min_duration_statement` parameter controls the threshold. For MySQL, the `slow_query_log` and `long_query_time` parameters control logging. If slow query logs are disabled, the team relies on Database Insights alone, which provides aggregate statistics but not full query text with bind parameter values.

Best Practices:
- For PostgreSQL, set `log_min_duration_statement` to a value aligned with the workload's p99 latency target (e.g., 1000 ms for OLTP, 10000 ms for analytics). This captures queries that exceed the target and avoids flooding the log with fast queries ([PostgreSQL logging parameters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Reference.html)).
- For MySQL, set `slow_query_log = 1` and `long_query_time` to the target threshold in seconds. Enable `log_output = FILE` to route slow query logs to CloudWatch Logs via the Aurora MySQL log export feature ([MySQL slow query log](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_LogAccess.Concepts.MySQL.html)).
- Route slow query logs to CloudWatch Logs and create metric filters to count slow queries per hour. Set a CloudWatch alarm that fires when the count exceeds a threshold, indicating a systemic performance regression ([Publishing Aurora logs to CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Integrating.CloudWatch.html)).

Improvement Plan:
- Enable slow query logging on clusters where it is not active. Start at 5 seconds and lower the threshold as the team resolves the slowest queries (AASOPS06).
- Review slow query log output weekly. Correlate slow queries with the Database Insights top SQL list (AASPERF02) to prioritize optimization work (AASPERF03).

Risk Level: Medium
Tier: Core

See also: AASOPS06

---

### AASPERF10: Aurora Optimized Reads for Local Storage Acceleration

Is Aurora Optimized Reads evaluated for workloads with large temporary table operations, sorting, or hash joins that spill to disk?

Aurora Optimized Reads uses local NVMe storage on the instance to accelerate operations that spill to the shared storage layer. This includes temporary tables, sort operations, hash joins, and materialized common table expressions (CTEs) that exceed `work_mem` (PostgreSQL) or `tmp_table_size` (MySQL). For workloads with frequent spill-to-disk activity, Optimized Reads reduces query latency for those operations by 8x. Serverless v2 instances get local NVMe storage automatically when scaled to sufficient ACU levels.

Best Practices:
- Verify that the Aurora engine version supports Optimized Reads for Serverless v2. All Serverless v2 instances use the `db.serverless` class, so no instance class selection applies ([Aurora Optimized Reads](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).
- Identify queries that create large temporary tables or spill sorts to disk. In PostgreSQL, look for `Sort Method: external merge` in `EXPLAIN ANALYZE` output. In MySQL, look for `Using temporary; Using filesort` in the `EXPLAIN` output. These queries benefit the most from Optimized Reads ([Aurora Optimized Reads](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).
- Set the minimum ACU high enough to keep local NVMe storage available during the workload periods that generate the most spill-to-disk activity. If the cluster scales below the NVMe threshold, temporary operations fall back to shared storage ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).

Improvement Plan:
- Query the `pg_stat_statements` view (PostgreSQL) or `performance_schema` (MySQL) to identify queries with high temporary disk usage. Evaluate Optimized Reads for the cluster if these queries account for more than 10% of total query time ([Aurora Optimized Reads](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)).
- Measure the target queries' latency before and after enabling Optimized Reads. Document the improvement as part of the performance baseline (AASPERF08).

Risk Level: Medium
Tier: Core

---

### AASPERF11: RDS Proxy Connection Multiplexing

**[Workload-Specific: serverless compute / Lambda]** If the workload uses AWS Lambda or other burst-concurrency compute, is RDS Proxy deployed to multiplex connections and reduce connection establishment overhead?

Lambda functions launch up to 1,000 concurrent executions per second by default, each opening its own database connection. If no proxy is deployed, each invocation establishes a TCP connection, completes the TLS handshake, and authenticates. This adds 30–100 ms to the first query and risks exhausting the fixed `max_connections` limit. RDS Proxy maintains a warm pool, multiplexing Lambda invocations and eliminating per-invocation connection cost.

Best Practices:
- Deploy RDS Proxy between Lambda and Aurora. Configure the proxy's `MaxConnectionsPercent` to limit the proxy's connection pool to a percentage of `max_connections` that leaves headroom for non-Lambda clients ([Using RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).
- Set `ConnectionBorrowTimeout` on the proxy to a value that matches the Lambda function's timeout minus the expected query duration. This prevents Lambda invocations from waiting indefinitely for a connection during traffic spikes ([RDS Proxy connection pooling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).
- Monitor `ClientConnections` and `DatabaseConnections` on the RDS Proxy. A large gap between the two confirms multiplexing is working. If `DatabaseConnections` approaches the limit, increase `MaxConnectionsPercent` or raise the maximum ACU and reboot to apply the new `max_connections` value ([Monitoring RDS Proxy with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).

Improvement Plan:
- If Lambda functions connect directly to Aurora, deploy RDS Proxy and update the Lambda environment variable to use the proxy endpoint. Measure the p50 and p99 query latency before and after to quantify the connection overhead reduction ([Using RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).
- Load-test the Lambda function at peak concurrency to verify that the proxy's connection pool does not saturate. Adjust `MaxConnectionsPercent` based on the test results.

Risk Level: Medium
Tier: Workload-Specific [serverless compute / Lambda]

---

### AASPERF12: Data API for HTTP-Based Database Access

**[Workload-Specific: lightweight / serverless applications]** If the workload uses lightweight or infrequent database calls, has the Data API been evaluated as an alternative to persistent TCP connections?

The Data API provides an HTTP endpoint for executing SQL against Aurora, requiring neither persistent TCP connections nor connection pool management. Each call is a stateless HTTPS request authenticated via IAM or Secrets Manager. For Lambda functions, Step Functions, or AppSync resolvers making infrequent database calls, the Data API removes connection management. The trade-off is higher per-call latency (HTTP overhead) and a maximum result set size of 1 MiB per response.

Best Practices:
- Use the Data API for workloads that make fewer than 100 queries per second and do not require sub-10 ms query latency. The HTTP overhead adds 5-20 ms per call compared to a persistent TCP connection ([Using the Data API](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)).
- Enable the Data API at the cluster level. Use IAM authentication for the API calls to avoid managing database credentials in application code (AASSEC05, AASSEC11) ([Using the Data API](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)).
- For workloads that mix high-frequency and low-frequency database access, use the Data API for low-frequency paths (for example, admin operations and Step Functions workflows). Use persistent connections for high-frequency paths (for example, real-time API serving) ([Using the Data API](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)).

Improvement Plan:
- Identify Lambda functions or Step Functions that establish TCP connections for fewer than 10 queries per invocation. Evaluate migrating those functions to the Data API to remove connection management overhead ([Using the Data API](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)).
- Measure end-to-end latency for the migrated calls. If the HTTP overhead is acceptable, remove the connection pool configuration and VPC networking dependency from those functions.

Risk Level: Medium
Tier: Workload-Specific [lightweight / serverless applications]

---

### AASPERF13: Global Database Read Locality

**[Workload-Specific: Global Database / multi-region reads]** If the workload uses Aurora Global Database, are read queries routed to the nearest secondary region to minimize network latency?

Aurora Global Database replicates data to secondary regions with replication lag under one second. Applications in those regions can read from the local secondary cluster instead of crossing regions to the primary. For read-heavy workloads with users in multiple geographies, routing reads to the nearest region reduces round-trip latency from hundreds of milliseconds to single-digit milliseconds. Write traffic must still go to the primary region.

Best Practices:
- Configure application instances in each region to use the local secondary cluster's reader endpoint for read queries. Use the primary cluster's writer endpoint (routed via Global Accelerator or DNS) for write queries ([Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)).
- Monitor `AuroraGlobalDBReplicationLag` in each secondary region. If the lag exceeds the workload's staleness tolerance, route latency-sensitive reads back to the primary until the lag recovers ([Monitoring Aurora Global Database replication](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-monitoring.html)).
- Size the secondary cluster's ACU range to handle the expected read traffic from that region. An undersized secondary forces reads to queue, negating the latency benefit of local reads (AASPERF01) ([Aurora Serverless v2 scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)).

Improvement Plan:
- Measure read query latency from each application region to the primary cluster vs. the local secondary. Calculate the latency reduction achievable by routing reads locally ([Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)).
- Implement application-level routing logic that directs reads to the local secondary endpoint and writes to the primary endpoint. Test the routing under failover conditions to verify that writes redirect correctly after a Global Database failover (AASREL10).

Risk Level: Medium
Tier: Workload-Specific [Global Database / multi-region reads]

---

## Anti-Patterns

1. **Maximum ACU set too low as a cost control measure.** The maximum ACU is a performance ceiling, not a budget tool. When the cluster hits the ceiling, queries queue and latency spikes. Use AWS Budgets or cost anomaly detection for cost management. Set the maximum ACU based on peak performance requirements (AASPERF01).

2. **All traffic routed through the writer endpoint.** Sending read queries to the writer instance leaves every reader's compute capacity unused. The writer handles replication, writes, and all reads, while readers serve no queries. Use the reader endpoint for eligible SELECT queries to distribute load (AASPERF07).

3. **Tuning parameters with no performance baseline established.** Changing `work_mem`, `random_page_cost`, or `long_query_time` without before-and-after measurements makes it impossible to know whether p99 latency improved or regressed. A parameter change that improves one query plan increases latency for another. Always capture baselines before and after (AASPERF08).

4. **Relying on default `random_page_cost = 4.0` for Aurora PostgreSQL.** Aurora uses SSD-backed shared storage where random reads incur the same I/O cost as sequential reads. The default value biases the query planner toward sequential scans when index scans would be faster. Set `random_page_cost = 1.1` for Aurora (AASPERF05).

5. **Lambda functions opening direct TCP connections, bypassing a pooling layer.** Each Lambda invocation establishes a new connection, adding 30-100 ms of overhead and risking `max_connections` exhaustion during bursts. Use RDS Proxy to multiplex connections (AASPERF11, AASREL07).

6. **Never reviewing slow query logs after enabling them.** Enabling slow query logging and never reviewing the output produces log storage costs with no performance benefit. Schedule weekly review of slow query output and correlate with Database Insights top SQL data (AASPERF09, AASPERF02).
