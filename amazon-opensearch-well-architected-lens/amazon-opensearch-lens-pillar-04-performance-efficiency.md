Last Reviewed: 2026-04

# Performance Efficiency

## Scope

Amazon OpenSearch Service (provisioned) requires operators to select instance types, configure JVM heap settings, provision EBS volumes, establish performance baselines, and tune indexing and query pipelines. Unlike AOSS, which abstracts compute and storage provisioning, provisioned domains expose every performance variable as an explicit configuration choice.

Core sub-domains cover compute selection (instance type, JVM heap sizing), storage provisioning (EBS type and throughput), query performance (explicit mappings, cache configuration, Auto-Tune), and indexing performance (bulk configuration, segment management).

For RAG and vector search workloads, additional performance concerns include k-NN engine selection, disk-optimized vector mode, hybrid search pipeline configuration, normalization strategy, pre-filter placement, and reciprocal rank fusion (RRF). For search-heavy workloads, concurrent segment search reduces query latency by parallelizing execution across segments within a single shard. For UltraWarm workloads, query performance characteristics differ from hot storage and require separate SLA targets.

## Design Principles

1. Select the current-generation instance type for the workload profile. OR2 instances deliver up to 26% higher indexing throughput than OR1 and up to 70% higher than R7g. Previous-generation instances deliver lower performance per instance-hour at similar or higher cost.
2. Keep JVM heap below the 32 GiB compressed ordinary object pointer (OOP) threshold. Heap sizes above 32 GiB disable compressed OOPs, increasing pointer size from 4 bytes to 8 bytes and reducing effective heap capacity. The performance impact is measurable and avoidable.
3. Establish performance baselines before tuning anything. If there is no baseline, you cannot tell whether a configuration change helped or hurt. Baselines also give you a reference point for catching regressions after upgrades.
4. Use explicit index mappings for all production indices. Dynamic mapping infers field types from the first document indexed. A field inferred as `text` instead of `keyword` causes aggregation failures. Updating the field type requires a full reindex.
5. Start bulk indexing with 3-5 MiB per request and tune upward based on what the cluster can handle. Requests above 15 MiB push GC pressure up and risk 429 rejections when JVM is already under load.

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless | Implication |
|---|---|---|---|
| Instance type selection | Operator-configured; choose from OpenSearch-optimized families (OR2, OM2, OI2) and standard Graviton families (c8g, m8g, r8g, r8gd) | Not applicable; AWS manages compute allocation | Provisioned requires instance type expertise; AOSS abstracts compute selection |
| JVM heap sizing | Operator-configured; heap is set per instance type and must stay below the 32 GiB compressed OOP threshold | Not applicable; AWS manages JVM configuration | Provisioned requires heap sizing decisions; AOSS removes that responsibility |
| EBS volume type and throughput | Operator-configured; gp3 allows independent IOPS and throughput provisioning | Not applicable; AOSS uses managed storage | Provisioned requires storage I/O planning; AOSS abstracts storage provisioning |
| Auto-Tune | Operator-enabled; adjusts JVM heap, queue sizes, and cache sizes; nondisruptive changes apply immediately, JVM changes during off-peak window | Not applicable; AWS manages all tuning | Provisioned requires Auto-Tune configuration; AOSS has no equivalent operator control |

See index.md for the full AOS vs. AOSS comparison table.

## Review Questions

### AOSPERF01: Instance Type Selection and Generation Currency

Do provisioned domains use current-generation instance types (OR2, OM2, OI2, c8g, m8g, r8g, or r8gd)?

OR2 delivers up to 26% higher indexing throughput than OR1 and up to 70% higher than R7g per AWS internal benchmarks ([AWS announcement](https://aws.amazon.com/about-aws/whats-new/2025/03/aws-or2-om2-instances-opensearch-service/)). OM2 delivers up to 15% higher throughput than OR1 and up to 66% higher than M7g per the same benchmarks. Previous-generation instances (R6g, M6g, R7g, M7g, OR1) remain available but provide lower performance per instance-hour.

Best Practices:
- Use OR2 for indexing-heavy workloads. Use OM2 for workloads requiring larger JVM heap per vCPU. Use c8g, m8g, r8g, or r8gd for workloads that require a different vCPU-to-memory ratio ([Supported instance types in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/supported-instance-types.html)).
- Use OI2 for storage-intensive workloads. OI2 is available as a hot node from OpenSearch 2.11+. The multi-tier storage architecture with OI2 as warm nodes requires OpenSearch 3.3+ ([Supported instance types in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/supported-instance-types.html)).

Improvement Plan:
- Evaluate current instance types against OR2 and OM2 benchmarks. Plan a blue/green deployment to migrate to the current generation ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).

Risk Level: Medium
Tier: Core

See also: AOSCOST05, AOSSUS08

---

### AOSPERF02: JVM Heap Sizing and Circuit Breaker Awareness

Is JVM heap configured below the 32 GiB compressed OOP threshold, and are circuit breaker limits understood?

The parent circuit breaker default is 95% of JVM heap. Heap above 32 GiB disables compressed OOPs, increasing pointer size from 4 to 8 bytes and reducing effective heap capacity.

Best Practices:
- Keep heap at or below 32 GiB. Monitor `JVMMemoryPressure` and `MasterJVMMemoryPressure` CloudWatch metrics in the `AWS/ES` namespace ([Sizing Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/sizing-domains.html)).
- Set a `JVMMemoryPressure` alarm at `Maximum >= 95` (the AWS-recommended threshold). Optionally add a second alarm at 80% as an early warning ([Recommended CloudWatch alarms for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/cloudwatch-alarms.html)).

Improvement Plan:
- If heap exceeds 32 GiB, resize to a larger instance type with more vCPUs rather than increasing heap further. This triggers a blue/green deployment ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).

Risk Level: High
Tier: Core

---

### AOSPERF03: EBS Volume Type and Throughput Provisioning

Do EBS volume type (gp3 vs. gp2 vs. io1) and provisioned throughput match the workload's indexing and query I/O requirements?

gp3 decouples IOPS and throughput from volume size. gp2 ties IOPS to volume size at 3 IOPS/GiB. gp3 volume size increases are applied in-place (no blue/green deployment) with no upper limit. Decreasing volume size still triggers a blue/green deployment. A second volume change within 6 hours of the first also triggers blue/green.

Best Practices:
- Use gp3 for new domains. Provision IOPS and throughput based on measured peak I/O from performance baselines ([Sizing Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/sizing-domains.html)).
- Monitor `FreeStorageSpace` and I/O wait metrics to right-size provisioned throughput ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).
- Increase gp3 volume size in-place rather than pre-provisioning excess storage. In-place increases complete with no blue/green deployment, making storage scaling a low-risk operation. Use the dry-run option before applying the change to confirm it will not trigger blue/green for your specific domain ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).

Improvement Plan:
- Migrate existing gp2 volumes to gp3 via blue/green deployment. Measure peak I/O before migrating to set accurate IOPS and throughput values ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).
- For domains with gp3 volumes that were provisioned above 3 TiB before March 2026, the first volume increase may still trigger a one-time blue/green deployment. Run a dry-run change to confirm before applying ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).

Risk Level: Medium
Tier: Core

---

### AOSPERF04: Performance Baselines

Has the team established documented performance baselines for indexing throughput, search throughput, and JVM pressure under representative load?

If there is no baseline, you cannot tell whether an upgrade or configuration change made things better or worse. Baselines also give you a reference point for catching regressions after version upgrades or Auto-Tune adjustments.

Best Practices:
- Capture CloudWatch metrics for `IndexingRate`, `IndexingLatency`, `SearchRate`, `SearchLatency`, `JVMMemoryPressure`, and `CPUUtilization` during a representative load test before any production change ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).
- Re-capture baselines after every major version upgrade, instance type change, or shard topology change. Compare p50, p90, and p99 latencies against the previous baseline to detect regressions ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Improvement Plan:
- Run a load test using the production query and indexing mix. Document p50, p90, and p99 latencies. Store results in version control as the baseline for post-change comparison ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).
- Create a CloudWatch dashboard that overlays current metrics against the stored baseline values. Review the dashboard after every configuration change to confirm performance has not regressed ([Amazon CloudWatch documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)).

Risk Level: Medium
Tier: Core

---

### AOSPERF05: Explicit Index Mappings

Do all production indices use explicit mappings rather than relying on dynamic mapping?

Dynamic mapping guesses field types from the first document it sees. A field inferred as `text` instead of `keyword` breaks aggregations, and the only fix is a full reindex.

Best Practices:
- Define explicit mappings for all fields before indexing production data. Disable dynamic mapping on indices where field types are fully known ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Improvement Plan:
- Audit existing indices for dynamically mapped fields using the GET mapping API. Reindex with explicit mappings where field types are incorrect ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Risk Level: Medium
Tier: Core

---

### AOSPERF06: Shard Strategy for Performance

Are primary shard count and size tuned for the workload's query and indexing patterns, and are replicas sized to meet read throughput requirements?

Shard count directly affects query parallelism because more shards allow more parallel query execution across nodes, but each shard adds JVM heap overhead for metadata. Replicas are the primary mechanism for scaling read throughput because each replica can serve search requests independently. Over-sharding wastes heap and slows recovery. Under-sharding limits parallelism on large datasets.

Best Practices:
- Size primary shards at 10-30 GiB for search-latency-sensitive workloads. Use fewer, larger shards (30-50 GiB) for write-heavy log analytics workloads where indexing throughput matters more than query parallelism ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Add replicas to scale read throughput. Each replica shard can serve search requests independently, so doubling replicas doubles search capacity for read-heavy workloads ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Keep total shard count per node within the limit: 1,000 per node through OpenSearch 2.15, or 1,000 per 16 GiB JVM heap from 2.17+. Monitor shard count using the `_cat/shards` API ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).

Improvement Plan:
- Audit current shard sizes using the `_cat/shards` API. Reindex over-sharded indices into a new index with fewer primary shards. Use the shrink API for read-only indices ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Measure `SearchRate` and `SearchLatency` before and after adding replicas to confirm the expected throughput improvement ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Risk Level: Medium
Tier: Core

See also: AOSOPS05, AOSREL04, AOSSUS06

---

### AOSPERF07: Bulk Indexing Configuration

Are bulk indexing requests sized starting at 3-5 MiB per request and tuned upward, and is the bulk thread pool queue depth monitored?

Requests above 15 MiB increase GC pressure and risk 429 rejections during JVM pressure events.

Best Practices:
- Start with 3-5 MiB per bulk request and tune upward based on measured indexing throughput and latency. Monitor the `ThreadpoolWriteQueue` CloudWatch metric and set an alarm when the queue depth exceeds the thread pool size ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Improvement Plan:
- Measure current bulk request sizes using slow logs. Start at 3-5 MiB per request and tune upward. Add retry logic with exponential backoff for 429 responses ([Handling errors in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/handling-errors.html)).

Risk Level: Medium
Tier: Core

---

### AOSPERF08: Refresh Interval Tuning

Is `index.refresh_interval` tuned for the workload's near-real-time requirements, and is it increased during bulk indexing operations to reduce segment creation overhead?

By default, OpenSearch refreshes every 1 second, creating a new Lucene segment each time. That costs heap and I/O. For write-heavy workloads where sub-second search visibility is not needed, a longer refresh interval cuts segment creation overhead and lifts indexing throughput.

Best Practices:
- Increase `index.refresh_interval` to 30 seconds or higher for log analytics and batch indexing workloads where near-real-time search is not required. This reduces segment creation overhead and improves indexing throughput ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).
- Set `index.refresh_interval` to `-1` (disable automatic refresh) during initial bulk load. Re-enable after the load completes to trigger a single refresh ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).
- For search-latency-sensitive workloads that require near-real-time visibility, keep the default 1-second interval. Do not increase it beyond what the search SLA allows ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Improvement Plan:
- Measure current `IndexingRate` and `IndexingLatency` with the default refresh interval. Increase the interval and re-measure to quantify the throughput improvement ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).
- Apply the refresh interval setting via index template so new indices inherit the correct value automatically ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Risk Level: Medium
Tier: Core

---

### AOSPERF09: Segment Merge Policy and Force Merge

Is the segment merge policy configured for the workload's write pattern, and is force merge scheduled on read-only indices to reduce segment count?

Every Lucene segment has its own term dictionary, stored fields metadata, doc values, and file handles. More segments means every query has to scan more data structures, which adds latency. Force merging a read-only index down to 1 segment per shard gets rid of that overhead and frees heap.

Best Practices:
- Schedule force merge via ISM policies on indices that have transitioned to read-only state (for example, after rollover). Target 1 segment per shard for indices that will not receive further writes ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Monitor segment count per shard using the `_cat/segments` API. A shard with more than 50 segments is a candidate for force merge ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).
- Schedule force merge during low-traffic windows. Force merge is CPU and I/O intensive and can temporarily increase query latency on the affected shard ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Improvement Plan:
- Identify read-only indices with high segment counts using the `_cat/segments` API. Add a force merge action to the ISM policy for those indices ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Monitor `FreeStorageSpace` before and after force merge to measure storage reduction. Document the expected storage savings in the operational runbook ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Risk Level: Medium
Tier: Core

See also: AOSCOST10, AOSSUS07

---

### AOSPERF10: Field Data and Doc Values Configuration

Are `doc_values` disabled on fields that are never used for sorting or aggregations, and is `fielddata` on `text` fields avoided?

`doc_values` are on-disk columnar structures used for sorting and aggregations, enabled by default on every field type except `text`. Turning them off on fields you never sort or aggregate on shrinks the index and speeds up indexing. Enabling `fielddata` on `text` fields loads the entire uninverted index into JVM heap. Fielddata is a leading cause of heap exhaustion on aggregation-heavy clusters.

Best Practices:
- Disable `doc_values` on non-text fields that are never used for sorting or aggregations. Set `"doc_values": false` in the field mapping ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).
- Avoid enabling `fielddata: true` on `text` fields. Use a `keyword` sub-field for aggregations and sorting instead of loading fielddata into heap ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).
- Monitor `JVMMemoryPressure` after enabling fielddata on any field. Fielddata is loaded lazily and can cause sudden heap spikes on the first aggregation query ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Improvement Plan:
- Audit index mappings for `text` fields with `fielddata: true`. Replace with `keyword` sub-fields or `keyword` type fields for aggregation use cases ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).
- Identify high-cardinality fields that are mapped as `keyword` but never used for aggregations. Disable `doc_values` on those fields to reduce index size ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Risk Level: Medium
Tier: Core

---

### AOSPERF11: Slow Log Configuration for Performance Diagnosis

Are search slow logs and indexing slow logs enabled with thresholds calibrated to the workload's latency targets?

Slow logs pinpoint which queries and indexing operations are causing latency spikes. They are the go-to tool for tracking down performance regressions in production.

Best Practices:
- Enable search slow logs at the `warn` level for queries exceeding 5 seconds and at the `info` level for queries exceeding 1 second. Calibrate thresholds to the workload's p99 latency target ([Monitoring OpenSearch logs](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/createdomain-configure-slow-logs.html)).
- Enable indexing slow logs at the `warn` level for operations exceeding 500 milliseconds. Route logs to CloudWatch Logs and create metric filters to count slow operations per hour ([Monitoring OpenSearch logs](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/createdomain-configure-slow-logs.html)).
- Use CloudWatch Logs Insights to surface the top 10 slowest queries by average latency each day. Correlate slow query patterns with index mapping or query structure issues ([Amazon CloudWatch Logs Insights documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html)).

Improvement Plan:
- Enable slow logs via the OpenSearch Service console or IaC. Set `index.search.slowlog.threshold.query.warn` and `index.indexing.slowlog.threshold.index.warn` at the index level ([Monitoring OpenSearch logs](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/createdomain-configure-slow-logs.html)).
- After enabling slow logs, review the first 7 days of output to identify recurring slow query patterns. Optimize those queries or add appropriate indices ([Monitoring OpenSearch logs](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/createdomain-configure-slow-logs.html)).

Risk Level: Medium
Tier: Core

---

### AOSPERF12: UltraWarm Tier Query Performance

Have separate SLA targets been established for queries against UltraWarm indices?

UltraWarm uses S3 as the primary backend with a caching layer. First-access latency is higher than hot storage because data must be fetched from S3 before serving. Repeated queries against cached data approach hot storage latency.

Best Practices:
- Set separate p90 latency SLA targets for UltraWarm queries. Use index aliases to route time-range queries to the appropriate tier ([UltraWarm storage for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ultrawarm.html)).
- Warm up frequently queried UltraWarm indices by running representative queries after migration to populate the cache ([UltraWarm storage for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ultrawarm.html)).

Improvement Plan:
- Measure `SearchLatency` separately for hot and UltraWarm indices using index-level CloudWatch metrics. Adjust SLA targets to reflect UltraWarm's higher first-access latency ([UltraWarm storage for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ultrawarm.html)).

Risk Level: Medium
Tier: Workload-Specific [UltraWarm/Cold]

See also: AOSREL11, AOSCOST03, AOSSUS04

---

### AOSPERF13: Query and Request Cache Configuration

Are the query cache and request cache enabled and sized appropriately?

The request cache caches the results of aggregations and hit counts for search requests that use `size=0`. The query cache caches filter context results at the segment level.

Best Practices:
- Enable the request cache for aggregation-heavy dashboard workloads. Monitor cache hit rates via CloudWatch. Avoid caching queries with high-cardinality filter values that produce low hit rates ([Query DSL in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/searching.html)).

Improvement Plan:
- Review cache hit rate metrics. Increase `indices.requests.cache.size` if hit rates are high and eviction rates are elevated. Disable caching for queries that are never repeated ([Sizing Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/sizing-domains.html)).

Risk Level: Low
Tier: Core

---

### AOSPERF14: Star-Tree Index for Aggregation Performance

Version: 2.17+

Is star-tree indexing evaluated for append-only indices where aggregation query latency is the primary performance bottleneck?

Star-tree indexing pre-computes aggregations across configured dimension combinations at index time, building a hierarchical structure that queries can traverse instead of scanning every document. For aggregation-heavy workloads on append-only data (logs, metrics, events), this can reduce aggregation query latency by 8x to 1000x depending on cardinality and query pattern. The trade-off is a 1-9% increase in indexing latency and merge time, and the index must be append-only (no updates or deletes).

Best Practices:
- Evaluate star-tree indexing on OpenSearch 2.17 and later for append-only indices where aggregation latency dominates the performance profile. Configure the star-tree with the specific dimensions and metrics the workload aggregates on. Avoid high-cardinality dimensions, which reduce the pre-computation benefit ([Star-tree index in OpenSearch](https://docs.opensearch.org/latest/mappings/supported-field-types/star-tree/)).
- Enable star-tree indexing at the index mapping level using `index.composite_index` settings. Set `index.append_only.enabled` to `true` on the index. Supported metric types are sum, min, max, avg, and value_count ([Star-tree index in OpenSearch](https://docs.opensearch.org/latest/mappings/supported-field-types/star-tree/)).
- Measure aggregation query latency before and after enabling star-tree indexing. Compare p50 and p99 latencies for the target aggregation queries to quantify the improvement ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Improvement Plan:
- Identify indices with high aggregation query volume using slow logs or Cluster Insights Query View. Evaluate whether those indices are append-only and whether the aggregated dimensions and metrics can be pre-configured in a star-tree definition ([Star-tree index in OpenSearch](https://docs.opensearch.org/latest/mappings/supported-field-types/star-tree/)).
- Test star-tree indexing in a non-production domain with representative data. Measure indexing throughput impact (expect 1-9% increase in indexing latency) alongside aggregation latency improvement before applying to production ([Star-tree index in OpenSearch](https://docs.opensearch.org/latest/mappings/supported-field-types/star-tree/)).

Risk Level: Medium
Tier: Workload-Specific [log analytics/metrics]
Version: 2.17+

---

### AOSPERF15: Auto-Tune Effectiveness

Is Auto-Tune enabled, and do its scheduled maintenance windows align with low-traffic periods?

Auto-Tune adjusts JVM heap size, JVM young generation settings, queue sizes, cache sizes, and request size thresholds based on observed workload patterns. Nondisruptive changes apply immediately, while JVM changes are scheduled during the off-peak window.

Best Practices:
- Enable Auto-Tune on all production domains. Configure maintenance windows during off-peak hours. Review Auto-Tune recommendations in the console before applying ([Auto-Tune for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/auto-tune.html)).

Improvement Plan:
- If Auto-Tune is disabled, enable it and configure a maintenance window. Review the Auto-Tune history in the console to verify that applied changes improved performance metrics ([Auto-Tune for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/auto-tune.html)).

Risk Level: Medium
Tier: Core

See also: AOSOPS11, AOSSUS05

---

### AOSPERF16: Concurrent Segment Search

Is concurrent segment search enabled for search-heavy workloads on OpenSearch 2.13 and later?

Concurrent segment search parallelizes query execution across segments within a single shard, reducing p99 latency for complex aggregations and large shard queries.

Best Practices:
- Enable concurrent segment search on domains running OpenSearch 2.13 and later with search-heavy workloads. Monitor `CPUUtilization` to ensure the additional parallelism does not saturate CPU ([Concurrent segment search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/concurrent-segment-search.html)).

Improvement Plan:
- Enable concurrent segment search via domain configuration. Run A/B latency tests comparing p50 and p99 `SearchLatency` before and after enabling. Disable if CPU utilization increases beyond acceptable thresholds ([Concurrent segment search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/concurrent-segment-search.html)).

Risk Level: Low
Tier: Workload-Specific [search-heavy workloads]
Version: 2.13+

---

### AOSPERF17: k-NN Engine and Parameter Selection

Are the k-NN engine (NMSLIB, Faiss, or Lucene) and index parameters (`ef_construction`, `m`, `ef_search`) selected based on the workload's recall, latency, and memory requirements?

Faiss is the recommended engine for new k-NN indices and supports both HNSW and IVF algorithms. NMSLIB remains available but is a legacy option. Lucene can do both exact and approximate k-NN search.

Best Practices:
- Use Faiss with HNSW for general-purpose ANN workloads. Use Lucene for exact k-NN on small corpora. Set `ef_construction` and `m` based on the recall-latency tradeoff measured during offline evaluation ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Improvement Plan:
- Run offline recall benchmarks with representative query vectors. Tune `ef_search` to meet the target recall at the required latency. Document the chosen parameters and the benchmark results ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]

See also: AOSREL13, AOSCOST14

---

### AOSPERF18: Auto-Optimize for k-NN Index Configuration

Version: 2.17+

Has the team evaluated the auto-optimize service to determine k-NN index parameters (engine, HNSW graph settings, quantization level) instead of manual tuning?

Auto-optimize is a job-based service that runs on separate AWS infrastructure. Provide a representative vector dataset in S3 (Parquet or JSONL), specify a recall target and latency tolerance, and the service returns up to three ranked recommendations. It tunes `ef_construction`, `m`, `ef_search`, and quantization method (binary at 32x/16x/8x, scalar at 4x). A typical job completes in 30 to 60 minutes.

Best Practices:
- Use auto-optimize for new k-NN indices on OpenSearch 2.17 and later when the team does not have established benchmarks for HNSW parameters and quantization levels. Provide a representative dataset that reflects the production vector distribution ([Auto-optimize for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-auto-optimize.html)).
- Set the recall target to match the workload's retrieval quality requirement (for example, 0.95 for RAG workloads where high recall is critical). The service trades off latency and memory against the recall target ([Auto-optimize for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-auto-optimize.html)).
- Auto-optimize supports Faiss and Lucene engines with HNSW only. For workloads using NMSLIB or IVF, manual parameter tuning remains necessary ([Auto-optimize for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-auto-optimize.html)).

Improvement Plan:
- Identify k-NN indices where parameters were set with no recall benchmarks. Run an auto-optimize job with a representative dataset to validate or improve the current configuration ([Auto-optimize for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-auto-optimize.html)).
- Compare the auto-optimize recommendations against the current index configuration. Measure recall, latency, and memory consumption before and after applying the recommended parameters ([Auto-optimize for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-auto-optimize.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]
Version: 2.17+

---

### AOSPERF19: GPU-Accelerated Vector Indexing and Force Merge

Version: 3.1+

For large vector corpora, is GPU-accelerated indexing evaluated to reduce index build time and cost?

GPU-accelerated indexing offloads HNSW graph construction to GPU instances managed by AWS. For billion-scale vector datasets, this reduces indexing time from hours to under an hour and cuts indexing cost by up to 75% compared to CPU-based indexing. GPU-accelerated force merge applies the same acceleration to segment consolidation, which is critical for k-NN performance because k-NN queries execute sequentially across segments within a shard.

Best Practices:
- Evaluate GPU-accelerated indexing on OpenSearch 3.1 and later for k-NN indices with more than 100 million vectors, where CPU-based indexing takes hours. Measure indexing time and cost against the CPU baseline ([GPU-accelerated vector indexing in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/gpu-acceleration-vector-index.html)).
- Use GPU-accelerated force merge after bulk indexing to consolidate segments down to 1 per shard. This is the same force merge best practice as for CPU-based indices, but completes faster on large vector indices ([GPU-accelerated force merge in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/gpu-acceleration-index-force-merge.html)).
- Disable refresh interval (`"refresh_interval": "-1"`) during GPU-accelerated bulk indexing and re-enable after the load completes to maximize throughput ([GPU-accelerated vector indexing in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/gpu-acceleration-vector-index.html)).

Improvement Plan:
- For large k-NN indices built with CPU-based indexing, evaluate rebuilding with GPU acceleration on the next reindex cycle. Suitable triggers include an embedding model update, dimension change, or quantization migration ([GPU-accelerated vector indexing in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/gpu-acceleration-vector-index.html)).
- Add GPU-accelerated force merge to the ISM policy or post-indexing runbook for large k-NN indices on OpenSearch 3.1 and later ([GPU-accelerated force merge in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/gpu-acceleration-index-force-merge.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]
Version: 3.1+

---

### AOSPERF20: Disk-Optimized Vector Mode

Is disk-optimized vector mode evaluated for large vector corpora where JVM heap is the binding constraint?

Disk-optimized mode uses binary quantization to compress vectors before storing them on disk rather than in JVM heap, reducing memory requirements compared to in-memory mode. Binary quantization compresses each dimension to 1 bit, achieving 32x compression. Query latency increases to the low hundreds of milliseconds.

Best Practices:
- Use disk-optimized vector mode on OpenSearch 2.17 and later when the vector corpus exceeds available JVM heap. Measure recall and latency against the in-memory baseline before switching ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Improvement Plan:
- Estimate vector corpus size and compare against available JVM heap. If heap is the binding constraint, enable disk-optimized mode and run recall benchmarks to verify acceptable accuracy ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]
Version: 2.17+

---

### AOSPERF21: Hybrid Search Pipeline Configuration

Do hybrid search pipelines combine vector and keyword search results using a search pipeline with a normalization processor?

Hybrid search needs a search pipeline that normalizes BM25 and k-NN scores before combining them into a single ranked list.

Best Practices:
- Configure a search pipeline with a `normalization-processor` before combining BM25 and k-NN scores. Test the pipeline with representative queries to verify that combined results outperform either sub-query alone ([Neural search tutorial for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Improvement Plan:
- Create a search pipeline with normalization and combination processors. Run A/B tests comparing hybrid search against pure BM25 and pure k-NN using offline recall metrics ([Neural search tutorial for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]

---

### AOSPERF22: Normalization Strategy and Weight Tuning

Are the normalization strategy (`min_max` or `z_score`) and combination weights tuned for the workload?

`z_score` normalization, available on OpenSearch 3.0 and later, handles score distributions with outliers better than `min_max`. Combination weights control the relative contribution of BM25 and k-NN scores.

Best Practices:
- Use `z_score` normalization on OpenSearch 3.0 and later for workloads with skewed score distributions. Tune combination weights using offline evaluation against a labeled query set ([Neural search tutorial for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Improvement Plan:
- Evaluate `min_max` vs. `z_score` normalization using offline recall metrics. Adjust combination weights in 0.1 increments and measure NDCG or MRR against the labeled query set ([Neural search tutorial for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Risk Level: Low
Tier: Workload-Specific [RAG/vector]
Version: 3.0+

---

### AOSPERF23: Pre-filter Placement

Are pre-filters in hybrid search queries placed correctly to avoid post-filter recall degradation?

Post-filtering applies the filter after k-NN retrieval. The k-NN step pulls candidates with no filter constraints, so the final result set contains fewer than k matching documents. Pre-filtering narrows the candidate set first, so k-NN only searches within the filtered population.

Best Practices:
- Use pre-filters (filter context in the k-NN query) rather than post-filters (query context applied after k-NN) when filtering is required. Verify that pre-filter selectivity does not reduce the candidate pool below the required k ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Improvement Plan:
- Audit existing k-NN queries for post-filter patterns. Convert to pre-filter placement. Measure recall before and after to confirm improvement ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]

---

### AOSPERF24: Reciprocal Rank Fusion (RRF)

Is reciprocal rank fusion (RRF) evaluated as an alternative to score normalization for hybrid search?

RRF combines ranked lists from multiple sub-queries by rank position rather than score magnitude. This makes it resilient to score scale differences between BM25 and k-NN. RRF is available on OpenSearch 2.19 and later.

Best Practices:
- Evaluate RRF against score normalization using offline recall metrics. Use RRF when sub-query score distributions are difficult to normalize consistently ([Neural search tutorial for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Improvement Plan:
- Configure a search pipeline with an RRF processor. Run A/B tests comparing RRF against `min_max` and `z_score` normalization using NDCG or MRR metrics ([Neural search tutorial for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Risk Level: Low
Tier: Workload-Specific [RAG/vector]
Version: 2.19+

---

### AOSPERF25: Relevance Baseline Establishment

Has a relevance baseline been established using the Search Relevance Workbench before deploying search configuration changes?

The Search Relevance Workbench, available on OpenSearch 3.1 and later, provides a UI for comparing search configurations against a labeled query set using NDCG and other metrics.

Best Practices:
- Establish a labeled query set with relevance judgments before making search configuration changes. Use the Search Relevance Workbench to measure NDCG against the baseline for each candidate configuration ([Search Relevance Workbench in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).
- Run A/B experiments in the Search Relevance Workbench for every search configuration change. Require a measurable NDCG improvement before deploying to production ([Search Relevance Workbench in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Improvement Plan:
- Create a labeled query set from production query logs. Configure the Search Relevance Workbench with the baseline configuration. Document the baseline NDCG score for future comparisons ([Search Relevance Workbench in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).
- Define a minimum NDCG improvement threshold for deployment approval. Document experiment results in the change management record ([Search Relevance Workbench in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vector-search.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]
Version: 3.1+

---

### AOSPERF26: Inference Latency Budgeting

Is inference latency from remote model connectors included in the end-to-end search latency budget?

Remote model connectors call external embedding or reranking APIs, and their latency stacks on top of the OpenSearch query time. If you do not budget for it, the workload will miss the end-to-end SLA.

Best Practices:
- Measure end-to-end search latency including inference time. Set separate latency budgets for the OpenSearch query phase and the inference phase. Monitor inference latency via the connector's CloudWatch metrics ([ML connectors for AWS services in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ml-amazon-connector.html)).

Improvement Plan:
- Add inference latency to the performance baseline. Set CloudWatch alarms on inference latency exceeding the budget. Evaluate caching inference results for repeated queries to reduce latency ([ML connectors for AWS services in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ml-amazon-connector.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]


## Anti-Patterns

- Using previous-generation instance types (R6g, M6g, R7g, OR1) for new provisioned domains. This forgoes up to 70% higher indexing throughput available from OR2 at the same or lower cost per instance-hour. Detected by [AOSPERF01].
- Setting JVM heap above 32 GiB. This disables compressed OOPs, increasing pointer size from 4 to 8 bytes and reducing effective heap capacity. Detected by [AOSPERF02].
- Relying on dynamic mapping for production indices. A field inferred as `text` instead of `keyword` causes aggregation failures and requires a full reindex to correct. Detected by [AOSPERF05].
- Sending bulk indexing requests larger than 15 MiB. This increases GC pressure and causes 429 rejections during JVM pressure events. Detected by [AOSPERF07].
- Applying k-NN filters as post-filters rather than pre-filters. This reduces recall because the k-NN step retrieves candidates before the filter is applied. Detected by [AOSPERF23].
- Leaving read-only indices with high segment counts and no scheduled force merge. Per-segment overhead accumulates, increasing query latency and heap consumption. Detected by [AOSPERF09].