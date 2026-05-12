Last Reviewed: 2026-04

# Sustainability

## Scope

Amazon OpenSearch Service (provisioned) requires operators to make decisions that affect energy consumption and resource efficiency. These decisions span region selection, instance type generation, replica count, index lifecycle, and storage tier usage. Unlike AOSS, which abstracts infrastructure management, provisioned domains give operators direct control over configuration choices that determine the workload's carbon footprint.

Core sub-domains cover compute efficiency (current-generation instances, right-sized replicas), storage efficiency (binary payload offload, ISM expiry policies, UltraWarm/Cold tier adoption). Region selection for renewable energy is a workload-specific concern constrained by latency and data residency requirements.

## Design Principles

1. Select AWS regions with higher renewable energy commitments for new provisioned domains. AWS publishes sustainability data by region. Choosing a region with a higher renewable energy percentage reduces the carbon footprint of the workload. No architecture changes are required.
2. Use current-generation instance types for provisioned domains. OR2 and OM2 are current-generation OpenSearch Optimized instance families. Standard Graviton families (c8g, m8g, r8g, r8gd) are also available. All deliver higher performance per watt than previous-generation instances such as R6i, M6i, C6i, R6g, and M6g ([AWS Graviton](https://aws.amazon.com/ec2/graviton/)).
3. Store binary payloads in Amazon S3 rather than indexing them in OpenSearch. Indexing raw binary content (images, audio, video) in OpenSearch wastes compute and storage on data that cannot be searched. For PDFs and documents, the ingest attachment processor can extract searchable text, but storing the raw binary alongside the extracted text doubles storage. Offload the raw binary to S3 and index only the extracted text and metadata.
4. Configure ISM expiry policies to delete indices that have exceeded their retention period. Keeping indices alive past their retention window wastes storage and the energy that goes into maintaining shard replicas. ISM expiry policies clean them up automatically.
5. Right-size replica counts to the minimum required for availability and query throughput. Every replica shard uses the same storage and compute as the primary. The default replica count is 1. For read-only indices that are backed by snapshots, dropping replicas to 0 removes the copy entirely, cutting storage in half for those indices.

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless | Implication |
|---|---|---|---|
| Instance type control | Operator-configured; OpenSearch-optimized families (OR2, OM2, OI2) and standard Graviton families (c8g, m8g, r8g, r8gd) available | Not applicable; AWS manages compute selection | Provisioned allows explicit current-generation adoption; AOSS abstracts instance selection |
| Replica count control | Operator-configured; replicas can be reduced to 1 or 0 for read-only indices | Not applicable; AOSS manages replication internally | Provisioned allows replica right-sizing for sustainability; AOSS does not expose this control |
| Index lifecycle control | Operator-configured via ISM; expiry policies delete indices automatically | Not applicable; AOSS does not support ISM | Provisioned supports automated data expiry; AOSS requires manual index management |
| Storage tier control | Operator-configured; UltraWarm and Cold tiers reduce active compute for cold data | Not applicable; AOSS has a single managed storage tier | Provisioned allows tiered storage to reduce active compute; AOSS has no equivalent |

See index.md for the full AOS vs. AOSS comparison table.

## Review Questions

### AOSSUS01: Region Selection for Renewable Energy

Are provisioned domains deployed in AWS regions with higher renewable energy commitments?

AWS publishes sustainability data per region. Deploying in a region with a higher renewable energy mix lowers the workload's carbon footprint.

Note: For workloads where latency and data residency requirements are fixed, region selection is constrained. This question applies to teams with flexibility in region choice.

Best Practices:
- Review AWS sustainability data when selecting a region for new provisioned domains. Prefer regions with higher renewable energy commitments when latency and data residency requirements allow ([AWS Sustainability](https://aws.amazon.com/sustainability/)).

Improvement Plan:
- Evaluate whether existing provisioned domains can be migrated to regions with higher renewable energy commitments. Document the latency and data residency constraints that limit region selection ([AWS Sustainability](https://aws.amazon.com/sustainability/)).

Risk Level: Low
Tier: Workload-Specific [compliance/sustainability]

---

### AOSSUS02: Binary Payload Offload to S3

Are binary payloads (PDFs, images, audio files) stored in Amazon S3 rather than indexed in OpenSearch?

Images, audio, and video are not searchable in OpenSearch, so indexing them just wastes storage. The ingest attachment processor can pull searchable text out of PDFs and documents, but storing the raw binary alongside the extracted text doubles storage. Put the raw files in S3 and index only the extracted text and metadata.

Best Practices:
- Store binary payloads in S3 and index only the extracted text and metadata in OpenSearch. Use S3 object URLs as references in the OpenSearch document ([Amazon S3 documentation](https://docs.aws.amazon.com/s3/index.html)).

Improvement Plan:
- Audit existing indices for binary field types (`binary`) and documents processed via the ingest attachment processor that store raw binary data. Migrate raw binary content to S3 and replace with S3 object references. Reindex with the updated mapping ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Risk Level: Medium
Tier: Core

---

### AOSSUS03: ISM Expiry Policies

Do ISM policies include expiry actions that delete indices after they exceed their retention period?

Indices kept past their useful life still burn storage and the energy needed to maintain shard replicas. Setting up ISM to delete them automatically eliminates that waste.

Best Practices:
- Define ISM policies with a delete action triggered after the index exceeds its retention period. Apply the policy to all time-series and log indices ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Improvement Plan:
- Audit existing ISM policies for missing delete actions. Add delete actions with appropriate retention periods. Verify that the policies are applied to all time-series indices ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Risk Level: Medium
Tier: Core

See also: AOSOPS04, AOSREL08, AOSCOST13

---

### AOSSUS04: UltraWarm and Cold Storage Tier Adoption for Sustainability

Are infrequently accessed indices migrated to UltraWarm or Cold storage tiers to reduce the active compute footprint?

UltraWarm and Cold tiers store data in S3, which draws less active compute than hot EBS-backed nodes. Leaving infrequently queried data on hot storage ties up data node CPU and memory for no good reason.

Best Practices:
- Define ISM policies that migrate indices to UltraWarm after a configurable number of days. UltraWarm reduces the active compute required to serve cold data compared to hot EBS storage ([UltraWarm storage for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ultrawarm.html)).
- Migrate indices to Cold storage after they are no longer queried regularly. Cold storage has the lowest active compute footprint of the three tiers ([UltraWarm storage for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ultrawarm.html)).
- Monitor hot storage consumption using the `FreeStorageSpace` CloudWatch metric and index-level storage stats via the `_cat/indices` API. A large volume of infrequently queried indices on hot storage indicates an opportunity to reduce active compute ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Improvement Plan:
- Audit indices by last-access date using the `_cat/indices` API (check `docs.count` and index age) or by reviewing slow log patterns. Create ISM policies to migrate indices older than 30 days to UltraWarm and indices older than 90 days to Cold storage ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Measure the reduction in data node CPU utilization after migrating cold data to UltraWarm. Document the energy efficiency improvement in the sustainability runbook ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Risk Level: Medium
Tier: Core

See also: AOSREL11, AOSPERF12, AOSCOST03

---

### AOSSUS05: Auto-Tune for Resource Efficiency

Is Auto-Tune enabled to continuously adjust JVM heap, thread pool queues, and cache sizes based on observed workload patterns?

Auto-Tune cuts resource waste by adjusting JVM and cluster settings to match what the workload actually needs. Queue sizes, cache sizes, and request thresholds change on the fly. Auto-Tune holds JVM heap and young generation adjustments for the off-peak window to avoid disrupting production traffic.

Best Practices:
- Enable Auto-Tune on all production domains. It is enabled by default on new domains. Verify it is enabled on domains created before Auto-Tune became the default ([Auto-Tune for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/auto-tune.html)).
- Configure off-peak windows during low-traffic hours. Auto-Tune applies JVM and thread pool changes only during these windows, reducing the risk of disrupting production traffic ([Auto-Tune for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/auto-tune.html)).
- Review Auto-Tune scheduled actions in the OpenSearch Service console to confirm changes are being applied. A domain where Auto-Tune has not applied any changes in 30 days indicates a misconfigured or missing maintenance window ([Auto-Tune for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/auto-tune.html)).

Improvement Plan:
- Verify Auto-Tune is enabled on all production domains. Enable it on any domain where it is disabled ([Auto-Tune for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/auto-tune.html)).
- After enabling Auto-Tune, monitor `JVMMemoryPressure` and `CPUUtilization` over the following 7 days to confirm that Auto-Tune's adjustments reduce resource consumption ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Risk Level: Low
Tier: Core

See also: AOSOPS11, AOSPERF15

---

### AOSSUS06: Shard Right-sizing for Sustainability

Are shard sizes kept within the 10-50 GiB recommended range to avoid wasting JVM heap on oversized or undersized shards?

Shards above 50 GiB push JVM heap pressure up during segment merges, triggering GC pauses that burn CPU. Shards under 10 GiB waste heap on per-shard metadata for data that packs into fewer, larger shards. Both cases increase energy cost per query and per indexed document.

Best Practices:
- Target shard sizes of 10-30 GiB for search-latency-sensitive workloads and 30-50 GiB for write-heavy log analytics workloads. Use ISM rollover policies to enforce size limits automatically ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Monitor shard sizes using the `_cat/shards` API. Identify shards outside the 10-50 GiB range and plan reindexing or rollover to correct sizing ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Keep total shard count per node within the applicable limit: 1,000 per node through OpenSearch 2.15, or 1,000 per 16 GiB JVM heap from 2.17+. Each shard consumes JVM heap for metadata regardless of its data volume ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).

Improvement Plan:
- Audit current shard sizes using the `_cat/shards` API. Reindex over-sharded indices into a new index with fewer primary shards. Use the shrink API for read-only indices ([Choosing the number of shards in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
- Add ISM rollover conditions based on index size (for example, 50 GiB) to prevent individual shards from growing beyond the recommended range ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Risk Level: Low
Tier: Core

See also: AOSOPS05, AOSREL04, AOSPERF06

---

### AOSSUS07: Force Merge for Sustainability

Is force merge scheduled on read-only indices to reduce segment count and the associated per-segment compute overhead?

Every Lucene segment costs CPU cycles for maintenance (compaction, cache warming) and takes JVM heap for its own data structures. Indices that received high-frequency small writes before going read-only accumulate segments above the 50-segment threshold where force merge pays off. Merging down to 1 segment per shard eliminates that overhead and cuts the compute needed to serve queries.

Best Practices:
- Schedule force merge via ISM policies on indices that transitioned to read-only state (for example, after rollover). Target 1 segment per shard for indices that will not receive further writes ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Schedule force merge during low-traffic windows. Force merge is CPU and I/O intensive and temporarily increases energy consumption during the merge operation ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).
- Monitor segment count per shard using the `_cat/segments` API. A shard with more than 50 segments is a candidate for force merge ([Amazon OpenSearch Service best practices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp.html)).

Improvement Plan:
- Identify read-only indices with high segment counts using the `_cat/segments` API. Add a force merge action to the ISM policy for those indices ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Measure `CPUUtilization` and `FreeStorageSpace` before and after force merge to quantify the resource efficiency improvement ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Risk Level: Low
Tier: Core

See also: AOSPERF09, AOSCOST10

---

### AOSSUS08: Current-Generation Instance Adoption for Energy Efficiency

Do provisioned domains use current-generation instance types (OR2, OM2, c8g, m8g, r8g, or r8gd)?

These families deliver higher performance per watt than x86 equivalents ([AWS Graviton](https://aws.amazon.com/ec2/graviton/)). Switching from R6i, M6i, or C6i reduces energy consumption per query and per indexed document.

Best Practices:
- Use OR2 or OM2 instances for provisioned domains. Use c8g, m8g, r8g, or r8gd for workloads that require a different vCPU-to-memory ratio ([Supported instance types in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/supported-instance-types.html)).

Improvement Plan:
- Identify provisioned domains still using x86 instance types (R6i, M6i, C6i, or earlier x86 families). Plan blue/green deployments to migrate to current-generation equivalents. Measure CPU utilization before and after to confirm the performance-per-watt improvement ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).

Risk Level: Low
Tier: Core

See also: AOSPERF01, AOSCOST05

---

### AOSSUS09: Replica Count Right-sizing

Are replica counts set to the minimum required for availability and query throughput?

Every replica shard uses the same storage and compute as the primary. The default replica count is 1. For read-only indices that are backed by snapshots, dropping replicas to 0 removes the copy entirely, cutting storage in half for those indices.

Best Practices:
- Set replica count to 1 for production indices. Reduce to 0 for read-only indices that are backed by snapshots and can be restored if lost. Increase replicas only when query throughput requires additional read capacity ([Sizing Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/sizing-domains.html)).

Improvement Plan:
- Audit existing indices for replica counts above 1. Reduce replicas on indices with low query volume. Monitor `SearchRate` and `SearchLatency` after reduction to confirm that query throughput is not affected ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Risk Level: Low
Tier: Core

## Anti-Patterns

- Deploying provisioned domains on previous-generation x86 instance types (R6i, M6i, C6i) or previous-generation Graviton instances (R6g, M6g) when current-generation equivalents (OR2, OM2, c8g, m8g, r8g, r8gd) are available. This consumes more energy per query and per indexed document. Detected by [AOSSUS08].
- Retaining indices beyond their retention period with no ISM expiry policies. This consumes storage and the energy required to maintain shard replicas for data with no operational value. Detected by [AOSSUS03].
- Indexing binary payloads (images, audio) directly in OpenSearch. Raw binary content is not natively searchable. Offloading to S3 reduces index size and energy consumption. Detected by [AOSSUS02].
- Setting replica count to 2 or higher on indices with low query volume. This consumes storage and compute proportional to the primary shard and provides no query throughput benefit. Detected by [AOSSUS09].
- Keeping infrequently accessed data on hot EBS storage. This consumes active data node compute for data queried only occasionally. Migrating to UltraWarm or Cold storage reduces the active compute footprint. Detected by [AOSSUS04].
- Leaving read-only indices with high segment counts and no scheduled force merge. Per-segment compute overhead accumulates, wasting CPU cycles on maintenance operations for data that no longer changes. Detected by [AOSSUS07].