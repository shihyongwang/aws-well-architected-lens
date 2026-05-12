# Performance Efficiency

This pillar covers performance efficiency for Amazon OpenSearch Serverless (AOSS) workloads across nine sub-domains: measurement and baselines, index design, vector search tuning, ingestion efficiency, query optimization, workload separation, regression monitoring, retrieval quality, and cold start. AOSS scales compute capacity through OpenSearch Compute Units (OCUs). There are no instance types to select and no cluster topology to configure. Sharding is fully managed by AWS. Operators cannot set primary shard counts or replica counts per index. Collections that have been idle experience cold start latency on the first query after inactivity. Vector search collections use the OpenSearch k-NN plugin and support up to 16,000 dimensions. AOSS supports GPU-accelerated and auto-optimized vector indexes.

## Design Principles

- Establish `SearchRequestLatency` and `IngestionRequestLatency` baselines in the `AWS/AOSS` CloudWatch namespace before production deployment. Baselines are required to distinguish normal variance from regression.
- Define explicit index mappings before bulk ingestion. Dynamic mapping creates unintended field types that require re-indexing all affected data to correct.
- Tune k-NN parameters or evaluate the auto-optimize feature. Operators do not choose the underlying k-NN engine explicitly in AOSS.
- Use bulk indexing APIs for all high-throughput ingestion. Single-document API calls at scale consume more OCUs per document than equivalent bulk requests.
- Apply pre-filters (term, range, keyword) before k-NN or full-text queries to reduce the scanned document set and lower OCU consumption per query.

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless |
|---|---|---|
| Shard management | Operator configures primary shard count and replica count per index; re-indexing required to change shard count | Sharding fully managed by AWS; operators cannot configure shard count or replica count per index ([AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)) |
| Instance type selection | Operator selects instance types (e.g., r6g.2xlarge.search) and enables UltraWarm for warm data | No instance types to select; performance scales via OCUs; no warm or cold tier equivalent ([AOSS overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)) |
| Cold start behavior | No cold start; cluster is always running | Collections idle for a period may experience cold start latency on the first query after inactivity ([AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)) |

## Review Questions

### AOSSPERF01: Performance Baselines

Your workload needs P50, P90, and P99 latency baselines before you can detect regressions or validate capacity decisions. The `AWS/AOSS` CloudWatch namespace publishes `SearchRequestLatency` and `IngestionRequestLatency` as the primary latency signals. OpenSearch Benchmark (`opensearch-project/opensearch-benchmark`) supports AOSS directly. Pass `service:aoss` in `--client-options` to target a serverless collection endpoint during load testing.

**Best Practices**

- Create CloudWatch alarms on `SearchRequestLatency` P99 and `IngestionRequestLatency` P99 in the `AWS/AOSS` namespace to detect latency spikes before users report them. [CloudWatch metrics for AOSS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)
- Run OpenSearch Benchmark with `service:aoss` in `--client-options` against a staging collection before production deployment to establish baseline throughput and latency. See the [OpenSearch Benchmark user guide](https://opensearch.org/docs/latest/benchmark/user-guide/install-and-configure/configuring-benchmark/) for AOSS-specific configuration options. [OpenSearch Benchmark configuration](https://opensearch.org/docs/latest/benchmark/user-guide/install-and-configure/configuring-benchmark/)

**Improvement Plan**

- If no baselines exist, run a representative load test using OpenSearch Benchmark against a staging collection and record P50/P90/P99 for both `SearchRequestLatency` and `IngestionRequestLatency`. [OpenSearch Benchmark configuration](https://opensearch.org/docs/latest/benchmark/user-guide/install-and-configure/configuring-benchmark/)
- Publish baseline values as CloudWatch dashboard annotations so future deployments can be compared against the established baseline. [CloudWatch metrics for AOSS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)

Risk Level: Medium

### AOSSPERF02: Explicit Index Mappings

Dynamic mapping infers field types from the first document indexed. A numeric string in the first document gets mapped as `text`. Subsequent documents with the same field as an integer will fail or produce unexpected behavior. You cannot change a field mapping in place. Correcting a dynamic mapping conflict requires re-indexing all affected documents.

**Best Practices**

- Define explicit mappings for all high-cardinality fields, date fields, and fields used in aggregations or sort operations before ingesting any data. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Set `"dynamic": "strict"` on indexes where the schema is fully known to prevent unintended fields from being indexed. Note that strict mode rejects documents with unexpected fields rather than indexing them. Coordinate mapping updates with ingestion pipeline deployments to avoid ingestion failures when the schema evolves. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)

**Improvement Plan**

- Audit existing indexes for dynamically mapped fields using the `_mapping` API. Identify fields where the inferred type does not match the intended type. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Create a new index with explicit mappings, re-index data using the `_reindex` API, and update application aliases to point to the corrected index. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)

Risk Level: Medium

### AOSSPERF03: k-NN Parameter Tuning

AOSS vector search uses the OpenSearch k-NN plugin. Operators do not choose the underlying vector engine explicitly. AOSS manages engine selection. Default k-NN parameters are not optimized for any specific embedding model, corpus size, or query volume. AOSS supports GPU-accelerated vector indexes and an auto-optimize feature that selects parameters based on your collection's characteristics.

**Best Practices**

- Evaluate the auto-optimize feature before manually tuning `ef_construction`, `m`, and `ef_search`. Auto-optimize selects parameters based on your embedding dimensionality and query patterns. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- If you tune manually, benchmark recall and latency at your target query volume using OpenSearch Benchmark before committing parameters to production. [GPU-accelerated and auto-optimized vector indexes](https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-opensearch-service-gpu-accelerated-auto-optimized-vector-indexes/)
- Review the auto-optimize blog post for guidance on when GPU-accelerated indexes provide latency improvements over CPU-based indexes. [Auto-optimize vector database](https://aws.amazon.com/blogs/big-data/auto-optimize-your-amazon-opensearch-service-vector-database/)

**Improvement Plan**

- If default parameters are in use and have not been evaluated, enable the auto-optimize feature on a staging collection and compare recall and P99 latency against the current production configuration. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Document the chosen k-NN parameters and the embedding model dimensionality together. A parameter set tuned for 768-dimensional vectors is not valid for 1,536-dimensional vectors. [GPU-accelerated and auto-optimized vector indexes](https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-opensearch-service-gpu-accelerated-auto-optimized-vector-indexes/)

Risk Level: Medium

### AOSSPERF04: Bulk Indexing

Indexing one document per API call at scale is the primary ingestion anti-pattern in AOSS. Each individual index request carries full HTTP overhead and consumes OCU capacity independently. Batching the same documents into bulk requests reduces OCU consumption per document and increases ingestion throughput.

**Best Practices**

- Use the `_bulk` API for all ingestion pipelines that process more than 10 documents per second. Target batch sizes between 5 MB and 15 MB per bulk request as a starting point, then tune based on `IngestionRequestLatency` and OCU metrics. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Monitor `IndexingOCU` in the `AWS/AOSS` namespace during bulk ingestion to confirm OCU consumption is within expected bounds. [CloudWatch metrics for AOSS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)

**Improvement Plan**

- If your ingestion pipeline uses single-document index calls, refactor it to accumulate documents in a buffer and flush using the `_bulk` API when the buffer reaches a target size or age threshold. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- After switching to bulk ingestion, compare `IngestionRequestLatency` P99 and `IndexingOCU` before and after the change to quantify the improvement. [CloudWatch metrics for AOSS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)

Risk Level: High

### AOSSPERF05: Pre-Filters

A k-NN query that has no pre-filter scans the entire vector index before ranking results. On a large corpus, this produces high OCU consumption and elevated latency even when the result set is small. Pre-filters (term, range, keyword) reduce the candidate set before the k-NN or full-text ranking phase runs.

**Best Practices**

- Apply term or range pre-filters on high-selectivity fields (tenant ID, date range, category) before k-NN queries to reduce the scanned document set. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Use field projection (`_source_includes`) to return only the fields your application needs. Retrieving the full `_source` on large documents increases OCU consumption per query. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)

**Improvement Plan**

- Profile your top query patterns using `SearchRequestLatency` P99 and identify queries that scan the full index with no filters applied. [CloudWatch metrics for AOSS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)
- Add pre-filters to high-volume queries and measure the change in `SearchRequestLatency` P99 and `SearchOCU` to confirm the reduction. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)

Risk Level: Medium

### AOSSPERF06: Workload Separation

AOSS allocates OCUs separately for indexing and search within a collection. When both workloads share a collection and their OCU demands peak at the same time, each workload competes for the same OCU pool. Separating high-throughput indexing from latency-sensitive search into distinct collections allows each workload to scale independently.

**Best Practices**

- Monitor `SearchOCU` and `IndexingOCU` in the `AWS/AOSS` namespace on shared collections. If both metrics approach their configured maximums simultaneously, evaluate separating the workloads. [CloudWatch metrics for AOSS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)
- Use separate collections for workloads with independently variable OCU demands, such as a real-time ingestion pipeline and an interactive search application. [AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)

**Improvement Plan**

- If `SearchOCU` and `IndexingOCU` both approach their maximums during peak periods, create a dedicated collection for the higher-throughput workload and update ingestion or query clients to target the new collection endpoint. [AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- After separation, set independent CloudWatch alarms on `SearchOCU` and `IndexingOCU` for each collection to detect future contention early. [CloudWatch metrics for AOSS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)

Risk Level: Medium

### AOSSPERF07: Latency Regression Monitoring

A schema change, query pattern change, or corpus growth event can degrade latency. Error rate alarms do not detect this condition. Monitoring `SearchRequestLatency` and `IngestionRequestLatency` for regression after each change event lets you detect performance problems before they affect users.

**Best Practices**

- Set CloudWatch alarms on `SearchRequestLatency` P99 and `IngestionRequestLatency` P99 with thresholds derived from your established baselines. Alert when either metric exceeds the baseline by a defined percentage. [CloudWatch metrics for AOSS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)
- Record a latency snapshot before and after each schema change, query pattern change, or corpus growth event to detect regressions immediately. [CloudWatch metrics for AOSS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)

**Improvement Plan**

- If latency is not monitored for regression, create CloudWatch alarms on `SearchRequestLatency` P99 and `IngestionRequestLatency` P99 using the baselines established in AOSSPERF01. ([Monitoring Amazon OpenSearch Serverless with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- Add latency regression checks to your deployment pipeline. Run a representative query set after each deployment and compare P99 against the pre-deployment baseline before marking the deployment complete. [OpenSearch Benchmark configuration](https://opensearch.org/docs/latest/benchmark/user-guide/install-and-configure/configuring-benchmark/)

Risk Level: Medium

### AOSSPERF08: Hybrid Search

A k-NN-only query returns results ranked by vector similarity. A BM25-only query returns results ranked by keyword relevance. When query intent is ambiguous, neither approach alone produces optimal results. AOSS supports hybrid search combining both signals.

**Best Practices**

- Evaluate hybrid search (k-NN + BM25) for RAG pipelines where queries can be either semantic or keyword-oriented. For workloads where all queries are purely semantic (for example, pre-embedded questions with no keyword component), k-NN-only search avoids the added query complexity and latency of hybrid normalization. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Test hybrid search with a representative query set and compare recall and relevance against k-NN-only and BM25-only baselines before enabling it in production. [Amazon OpenSearch Serverless AI connectors and hybrid search](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-ai-connectors-hybrid-search/)

**Improvement Plan**

- If your RAG pipeline uses k-NN-only queries and users report poor results on keyword-specific queries, enable hybrid search on a staging collection and evaluate relevance using your ground-truth query set. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Tune the hybrid search normalization and combination parameters against your evaluation dataset before promoting to production. [Amazon OpenSearch Serverless AI connectors and hybrid search](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-ai-connectors-hybrid-search/)

Risk Level: Medium

### AOSSPERF09: Cold Start Mitigation

An AOSS collection that has been idle for a period returns the first query in seconds rather than milliseconds. For workloads with P99 latency SLAs, this cold start response can breach the SLA before the collection warms up. A scheduled warm-up query prevents cold start from affecting production traffic.

**Best Practices**

- For latency-sensitive workloads with P99 SLAs, implement a scheduled warm-up query that runs against the collection at an interval shorter than the idle timeout. This keeps the collection active and prevents cold start. [AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Document the expected cold start latency for each collection in your runbook so on-call engineers can distinguish a cold start event from a performance regression. [AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)

**Improvement Plan**

- If no warm-up strategy exists, create an EventBridge Scheduler rule that invokes a lightweight query against the collection endpoint at a regular interval to prevent idle timeout. [AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Add a `SearchRequestLatency` P99 alarm with a threshold set above your normal operating range but below your SLA breach threshold. A cold start event triggers this alarm before it breaches the SLA. [CloudWatch metrics for AOSS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)

Risk Level: Medium

## Anti-Patterns

- **Not pre-creating index mappings before bulk ingestion.** Dynamic mapping infers field types from the first document, producing type conflicts. Resolving them requires re-indexing all affected documents. A field mapped as `text` by dynamic mapping cannot be re-mapped to `keyword` in place. Define explicit mappings before the first document is indexed. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- **Storing large binary payloads as base64-encoded fields in AOSS documents.** Indexing images, PDFs, or other binary content as encoded fields inflates document size, increases OCU consumption per query, and degrades search latency across the collection. Store binary content in Amazon S3 and index only extracted text and metadata in AOSS. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- **Not accounting for AOSS cold start latency in latency-sensitive applications.** A collection that has been idle will return the first query in seconds rather than milliseconds. An application with a P99 latency SLA that does not implement a warm-up strategy will breach its SLA on the first query after inactivity. [AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- **Using default k-NN parameters and skipping tuning for embedding dimensionality and query volume.** Default parameters are not optimized for any specific embedding model or corpus size. They produce suboptimal recall and elevated latency at scale. Evaluate the auto-optimize feature or tune parameters against a representative query set before production deployment. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
