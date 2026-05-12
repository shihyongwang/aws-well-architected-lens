Last Reviewed: 2026-04

# Cost Optimization

## Scope

Amazon OpenSearch Service (provisioned) requires operators to manage costs across compute (instance type selection, Reserved Instance coverage), storage (EBS, UltraWarm, Cold tiers), and operational overhead (snapshot lifecycle, compression). AOSS charges per OpenSearch Compute Unit (OCU) with a minimum charge even when idle. Provisioned domains incur costs based on instance-hours, EBS storage, and UltraWarm/Cold storage.

Core sub-domains cover compute cost management (right-sizing, Reserved Instance coverage, idle cost floor), storage cost management (UltraWarm/Cold adoption, compression, snapshot lifecycle), and operational cost management (AWS Budgets, cost allocation tags).

For RAG and vector search workloads, additional cost concerns include vector quantization strategies that reduce memory requirements and inference costs incurred through remote model connectors. For OpenSearch 3.x workloads, OI2 multi-tier storage and Derived Source offer storage cost reductions.

## Design Principles

1. Tag every provisioned domain with cost allocation tags before deployment. If tags are missing, cost attribution to teams, applications, or environments requires manual reconciliation. Tags enable automated cost reporting in AWS Cost Explorer.
2. Cover steady-state compute with Reserved Instances. On-Demand pricing for provisioned domains is higher per instance-hour than Reserved Instance pricing. Domains with predictable workloads benefit from 1-year or 3-year reservations to reduce compute costs.
3. Move infrequently accessed indices to UltraWarm or Cold storage. UltraWarm costs less per GiB than hot EBS storage, and Cold storage costs less than UltraWarm. ISM policies automate the migration on predefined conditions such as index age or size threshold.
4. Compress indices with the zstd codec for log and analytical workloads. The zstd codec reduces stored index size by up to 35% on log workloads compared to the default LZ4 codec, reducing both EBS storage costs and snapshot storage costs.
5. Schedule force merge on read-only indices to reduce segment count. Fewer segments mean less overhead from per-segment data structures, which reduces both disk usage and heap consumption.

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless | Implication |
|---|---|---|---|
| Pricing model | Instance-hours plus EBS storage plus UltraWarm/Cold storage | OCU-hours for indexing and search, plus managed storage | Provisioned costs scale with reserved capacity; AOSS costs scale with actual usage |
| Idle cost floor | No minimum; a stopped or idle domain still incurs instance-hour charges | Minimum OCU charge even when idle; see AOSS pricing for current rates | Provisioned is more cost-efficient for continuously active workloads; AOSS minimum floor applies even with zero traffic |
| Reserved Instance coverage | Available; 1-year and 3-year terms reduce instance-hour costs | Not applicable; AOSS has no Reserved Instance model | Provisioned allows long-term cost commitments; AOSS pricing is pay-per-use only |
| Storage tier options | Hot (EBS), UltraWarm (S3-backed), Cold (S3-backed) | Managed storage only; no UltraWarm or Cold tier | Provisioned supports tiered storage for cost optimization; AOSS has a single storage tier |

See the [AOS vs. AOSS comparison table](index.md) for the full comparison.

## Review Questions

### AOSCOST01: Cost Tracking and Allocation Tags

Do all provisioned domains have cost allocation tags applied, and are those tags activated in AWS Cost Explorer?

If cost allocation tags are not activated in the Billing console, Cost Explorer cannot break down spending by team, application, or environment.

Best Practices:
- Apply cost allocation tags (for example, `Environment`, `Team`, `Application`) to every provisioned domain at creation time. Activate the tags in the AWS Billing console ([Tagging Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-awsresourcetagging.html)).

Improvement Plan:
- Audit existing domains for missing or inconsistent tags using AWS Config. Activate cost allocation tags in the Billing console. Create Cost Explorer reports filtered by tag to verify attribution ([Tagging Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-awsresourcetagging.html)).

Risk Level: Medium
Tier: Core

---

### AOSCOST02: Reserved Instance Coverage

Is steady-state provisioned domain compute covered by Reserved Instances?

On-Demand rates run higher per instance-hour than Reserved Instance pricing. For domains with predictable workloads, 1-year or 3-year reservations make sense. Amazon OpenSearch Service supports both Reserved Instances and Database Savings Plans ([Database Savings Plans pricing](https://aws.amazon.com/savingsplans/database-pricing/)) as commitment-based discount options.

Best Practices:
- Purchase Reserved Instances for instance types used by steady-state provisioned domains. Review RI coverage reports in AWS Cost Explorer monthly ([Amazon OpenSearch Service pricing](https://aws.amazon.com/opensearch-service/pricing/)).
- Evaluate Database Savings Plans as an alternative to Reserved Instances. Database Savings Plans apply automatically across instance type changes, offering flexibility as cluster topology evolves ([Database Savings Plans pricing](https://aws.amazon.com/savingsplans/database-pricing/)).

Improvement Plan:
- Use the Reserved Instance recommendations in AWS Cost Explorer and the Savings Plan Purchase Analyzer in the Billing and Cost Management console. Evaluate both options against historical OpenSearch Service usage. Review commitments quarterly as instance types change ([Amazon OpenSearch Service pricing](https://aws.amazon.com/opensearch-service/pricing/), [AWS Savings Plans documentation](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html)).

Risk Level: Medium
Tier: Core

---

### AOSCOST03: UltraWarm/Cold Storage Adoption

Are infrequently accessed indices migrated to UltraWarm or Cold storage tiers?

UltraWarm costs less per GiB than hot EBS, and Cold costs less than UltraWarm. ISM policies automate the migration, so no one has to move indices by hand.

Best Practices:
- Define ISM policies that migrate indices to UltraWarm after a configurable number of days and to Cold storage after a longer retention period. Verify that query SLA targets account for UltraWarm's higher first-access latency ([UltraWarm storage for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ultrawarm.html)).

Improvement Plan:
- Identify indices that have not been queried in the past 30 days using slow logs or access patterns. Create ISM policies to migrate them to UltraWarm. Measure storage cost reduction after migration ([UltraWarm storage for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ultrawarm.html)).

Risk Level: Medium
Tier: Core

See also: AOSREL11, AOSPERF12, AOSSUS04

---

### AOSCOST04: Right-sizing Data Nodes

Are data node instance types and counts sized to actual workload requirements rather than over-provisioned for peak capacity?

Over-provisioned domains burn money on idle capacity. Under-provisioned domains hit performance ceilings and start throwing 429 rejections.

Best Practices:
- Monitor `CPUUtilization`, `JVMMemoryPressure`, and `FreeStorageSpace` CloudWatch metrics to identify over-provisioned nodes. Right-size by reducing instance count or switching to a smaller instance type via blue/green deployment ([Sizing Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/sizing-domains.html)).

Improvement Plan:
- Review CPU and memory utilization over a 30-day period. If average CPU utilization is below 30% and JVM pressure is below 50%, evaluate reducing instance count or switching to a smaller instance type ([Sizing Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/sizing-domains.html)).

Risk Level: Medium
Tier: Core

---

### AOSCOST05: Graviton Instance Adoption for Cost

Are provisioned domains using current-generation instance types (OR2, OM2, OI2, c8g, m8g, r8g, or r8gd) to reduce compute costs?

Graviton-based instances deliver higher performance per instance-hour than x86 equivalents at the same or lower price. OR2 delivers up to 26% higher indexing throughput than OR1 and up to 70% higher than R7g per AWS internal benchmarks. Switching from R7g to OR2 reduces cost per indexed document. Standard Graviton families (c8g, m8g, r8g, r8gd) provide similar cost-per-vCPU advantages for workloads that do not fit the OR2/OM2 profile.

Best Practices:
- Use OR2 or OM2 for new provisioned domains. Use c8g, m8g, r8g, or r8gd for workloads that require a different vCPU-to-memory ratio ([Supported instance types in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/supported-instance-types.html)).
- Compare the cost per instance-hour between the current instance type and the Graviton equivalent using the AWS pricing page. Graviton instances cost 10–20% less per instance-hour than x86 equivalents at the same memory tier ([Amazon OpenSearch Service pricing](https://aws.amazon.com/opensearch-service/pricing/)).

Improvement Plan:
- Identify provisioned domains still using previous-generation x86 instance types (R6i, M6i, C6i) or previous-generation Graviton instances (R6g, M6g). Plan blue/green deployments to migrate to current-generation equivalents (OR2, OM2, c8g, m8g, r8g, r8gd). Measure CPU utilization and indexing throughput before and after to confirm the improvement ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).

Risk Level: Medium
Tier: Core

See also: AOSPERF01, AOSSUS08

---

### AOSCOST06: Dedicated Master Node Right-sizing

Are dedicated master nodes sized to the minimum instance type that can handle the cluster's shard count, rather than over-provisioned?

Dedicated master nodes are frequently over-provisioned because operators size them for data volume rather than shard count. Master node memory requirements scale with shard count and index count, not with document count or index size. A cluster with 5,000 shards does not need the same master node instance type as a cluster with 50,000 shards.

Best Practices:
- Size master nodes based on shard count: a small master instance (for example, `m7g.large.search` or equivalent current-generation) handles up to 5,000 shards. Use a larger instance type for clusters with more than 5,000 shards. Check the current instance type catalog for the latest available master node families ([Dedicated master nodes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-dedicatedmasternodes.html)).
- Monitor `MasterJVMMemoryPressure` in CloudWatch. If sustained pressure is below 30%, the master nodes are over-provisioned and can be downsized ([Monitoring cluster metrics with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudwatchmetrics.html)).

Improvement Plan:
- Review current master node instance type against the cluster's shard count. If `MasterJVMMemoryPressure` is consistently below 30%, downsize master nodes via a blue/green deployment ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).

Risk Level: Low
Tier: Core

---

### AOSCOST07: Idle Cost Floor Awareness

Do teams understand the cost floor for provisioned domains versus AOSS?

Provisioned domains incur instance-hour charges continuously as long as the domain is running. There is no idle discount. AOSS has a minimum OCU charge even when idle. For workloads with intermittent traffic, the cost comparison depends on the ratio of active to idle time.

Best Practices:
- Calculate the break-even point between provisioned instance-hour costs and AOSS costs for the workload's traffic pattern. Use AWS Cost Explorer to compare actual costs ([Amazon OpenSearch Service pricing](https://aws.amazon.com/opensearch-service/pricing/)).

Improvement Plan:
- For domains with low utilization (less than 20% of hours with active traffic), evaluate migrating to AOSS. Document the cost comparison and the migration feasibility assessment ([Amazon OpenSearch Serverless overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)).

Risk Level: Low
Tier: Core

---

### AOSCOST08: AWS Budgets Alerts

Are AWS Budgets alerts configured for provisioned domain costs?

If there are no budget alerts in place, cost overruns from traffic spikes, misconfigured instance types, or forgotten test domains only show up when the monthly bill lands.

Best Practices:
- Create AWS Budgets alerts for OpenSearch Service costs with thresholds at 80% and 100% of the monthly budget. Configure alerts to notify the responsible team via SNS or email ([AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)).

Improvement Plan:
- Review existing budget alerts for OpenSearch Service. Add forecasted spend alerts to detect overruns before the end of the billing period. Tag domains to enable per-domain budget tracking ([AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)).

Risk Level: Medium
Tier: Core

---

### AOSCOST09: Index Codec and Compression Strategy

Version: 2.9+

Are index codec settings configured to reduce stored index size?

The default LZ4 codec prioritizes speed. The zstd codec (available on OpenSearch 2.9 and later) reduces stored index size by up to 35% on log workloads at the cost of higher indexing CPU. The best_compression codec uses DEFLATE (zlib) and provides moderate compression, but zstd achieves similar ratios with lower CPU cost.

Best Practices:
- Use the zstd codec on OpenSearch 2.9 and later for log and analytical indices where storage cost reduction outweighs the additional indexing CPU. Use the default LZ4 codec for latency-sensitive indexing workloads or domains running OpenSearch versions before 2.9 ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Improvement Plan:
- Measure current index size and indexing CPU utilization. Test zstd codec on a representative index and compare storage size and indexing latency. Apply the codec via index template for new indices ([Indexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Risk Level: Low
Tier: Core
Version: 2.9+

---

### AOSCOST10: Index Segment Force Merge Scheduling

Is force merge scheduled on read-only indices to reduce segment count and storage overhead?

Every segment carries its own term dictionaries, doc values, and stored fields structures that eat memory and disk. Merging segments on indices that no longer receive writes clears out that overhead.

Best Practices:
- Schedule force merge via ISM policies on indices that have transitioned to read-only state (for example, after rollover). Target 1 segment per shard for indices that will not receive further writes ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Improvement Plan:
- Identify read-only indices with high segment counts using the `_cat/segments` API. Add a force merge action to the ISM policy for those indices. Monitor `FreeStorageSpace` before and after to measure storage reduction ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Risk Level: Low
Tier: Core

See also: AOSPERF09, AOSSUS07

---

### AOSCOST11: Snapshot Storage Lifecycle

Are automated snapshot retention policies configured to delete snapshots older than the required retention period?

Snapshots in S3 cost money. Keeping them around past the recovery point objective (RPO) is spending storage budget on restore points you will never use.

Best Practices:
- Configure snapshot retention policies to delete snapshots older than the RPO. Use S3 lifecycle policies on the snapshot bucket to transition older snapshots to S3 Glacier for long-term retention at lower cost ([Snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).

Improvement Plan:
- Review current snapshot retention settings. Delete snapshots older than the RPO. Add S3 lifecycle rules to the snapshot bucket to automate future cleanup ([Snapshots in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-snapshots.html)).

Risk Level: Low
Tier: Core

See also: AOSOPS10, AOSREL06

---

### AOSCOST12: EBS Volume Type Selection (gp3 vs. gp2)

Are EBS volumes configured as gp3 rather than gp2 for provisioned domains?

gp3 decouples IOPS and throughput from volume size, while gp2 ties IOPS to volume size at 3 IOPS/GiB. At 1 TiB, gp2 delivers 3,072 IOPS while gp3 delivers 3,000 IOPS baseline, but gp3 allows provisioning additional IOPS independently.

Best Practices:
- Use gp3 for all new provisioned domains. Provision IOPS and throughput based on measured peak I/O from performance baselines rather than over-provisioning storage to get more IOPS ([Sizing Amazon OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/sizing-domains.html)).
- Review the AWS pricing page to compare gp3 and gp2 costs for the current storage size. gp3 is less expensive per GiB than gp2 at equivalent IOPS ([Amazon OpenSearch Service pricing](https://aws.amazon.com/opensearch-service/pricing/)).

Improvement Plan:
- Identify existing domains using gp2 volumes. Migrate to gp3 via a blue/green deployment. Set IOPS and throughput values based on the measured peak I/O before migration ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).

Risk Level: Medium
Tier: Core

---

### AOSCOST13: ISM-Based Index Expiry for Cost Control

Are ISM policies configured to delete indices that have exceeded their retention period, distinct from tiering to UltraWarm or Cold storage?

Tiering moves data to cheaper storage, but expiry deletes it outright. For data with a fixed retention period (say, 90-day log retention), an ISM expiry policy stops the meter completely once the window closes, instead of paying Cold storage costs indefinitely.

Best Practices:
- Define ISM policies with a delete action triggered after the index exceeds its retention period. Apply the policy to all time-series and log indices ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Set the delete action retention period to match the business or compliance requirement. Do not retain data in any storage tier beyond the required retention window ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Improvement Plan:
- Audit existing ISM policies for missing delete actions. Add delete actions with appropriate retention periods to all time-series index policies ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).
- Review Cold storage indices for data that has exceeded its retention period. Delete them manually and add ISM expiry policies to prevent future accumulation ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Risk Level: Medium
Tier: Core

See also: AOSOPS04, AOSREL08, AOSSUS03

---

### AOSCOST14: Vector Quantization for k-NN Cost Reduction

Is vector quantization (scalar quantization or binary quantization) used to reduce memory requirements and storage costs for k-NN indices?

Full-precision float32 vectors take 4 bytes per dimension. Quantization compresses that down. fp16 cuts to 2 bytes, scalar (SQ8) to 1 byte, and binary goes all the way down to 1 bit per dimension.

Best Practices:
- Evaluate scalar quantization (SQ8, 1 byte per dimension) for k-NN indices where recall requirements allow a small accuracy tradeoff. Use disk-optimized mode (which applies binary quantization internally) when JVM heap is the binding constraint ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Improvement Plan:
- Measure current k-NN index memory consumption. Run offline recall benchmarks with scalar and binary quantization. Adopt the quantization level that meets recall requirements at the lowest memory cost ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]

See also: AOSREL13, AOSPERF17

---

### AOSCOST15: OI2 Multi-tier Storage Evaluation

Are OI2 instances with multi-tier storage evaluated for workloads on OpenSearch 3.3 and later?

OI2 provides a hot tier (local NVMe cache) and a writable warm tier (S3-backed managed storage). Standard Managed Storage charges apply for warm data.

Best Practices:
- Evaluate OI2 multi-tier storage for workloads where the active dataset exceeds local NVMe capacity but requires write access to warm data. Compare total cost against UltraWarm (read-only) for the same data volume ([Amazon OpenSearch Service instance types](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/supported-instance-types.html)).

Improvement Plan:
- Estimate the ratio of hot to warm data for the workload. Calculate OI2 multi-tier storage costs versus hot EBS storage costs. Plan a blue/green deployment to migrate to OI2 if the cost reduction justifies the migration effort ([Making configuration changes in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-configuration-changes.html)).

Risk Level: Medium
Tier: Workload-Specific [OpenSearch 3.x features]
Version: 3.3+

---

### AOSCOST16: ISM Policy Compatibility with OI2 Warm Tier

Are ISM policies updated to account for OI2's writable warm tier?

ISM policies originally written for UltraWarm assume a read-only warm tier. OI2's warm tier accepts writes, so replica reduction or force merge steps in those policies produce different results than they do against UltraWarm.

Best Practices:
- Review ISM policies before migrating to OI2. Update policies that assume read-only warm storage to account for OI2's writable warm tier behavior ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Improvement Plan:
- Audit existing ISM policies for actions that assume read-only warm storage. Test updated policies in a non-production domain before applying to production ([Index State Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html)).

Risk Level: Medium
Tier: Workload-Specific [OpenSearch 3.x features]
Version: 3.3+

See also: AOSOPS04

---

### AOSCOST17: Derived Source Adoption

Version: 3.1+

Is Derived Source evaluated for analytical and log workloads on OpenSearch 3.1 and later, and does the team understand the access pattern requirements and reindex cost?

Derived Source does not store the `_source` field. Instead, it rebuilds `_source` on the fly from indexed fields, cutting index storage by 30-50% depending on document structure and field types. You cannot flip this on for an existing index. You have to create a new index and reindex into it. Applications that fetch `_source` frequently will see higher retrieval latency than they would with stored `_source`.

Best Practices:
- Evaluate Derived Source for log and analytical indices where `_source` retrieval accounts for less than 5% of queries. Measure storage reduction on a representative index before enabling in production ([Amazon OpenSearch Service features](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/features-by-version.html)).
- Audit application query patterns for `_source` retrieval frequency before enabling Derived Source. Use Derived Source only on indices where `_source` retrieval is infrequent ([Amazon OpenSearch Service features](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/features-by-version.html)).
- Plan Derived Source adoption as a reindex operation. Schedule the reindex during a low-traffic window and use index aliases to switch traffic to the new index after reindexing completes ([Reindexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Improvement Plan:
- Identify indices where `_source` retrieval is infrequent. Enable Derived Source on a test index and measure storage reduction and retrieval latency before applying to production ([Amazon OpenSearch Service features](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/features-by-version.html)).
- Estimate reindex duration based on index size and cluster throughput. Plan a cutover strategy using index aliases to switch traffic to the new index after reindexing completes ([Reindexing data in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html)).

Risk Level: Medium
Tier: Workload-Specific [OpenSearch 3.x features]
Version: 3.1+

---

### AOSCOST18: Inference Cost Visibility

Are inference costs from remote model connectors tracked separately from OpenSearch Service costs?

Remote model connectors call external embedding and inference APIs (Amazon Bedrock, SageMaker, and other inference services) that bill separately from OpenSearch Service. If you leave inference costs out of the total cost of ownership calculation for RAG workloads, the bill will be a surprise.

Best Practices:
- Tag inference API calls with cost allocation tags. Use AWS Cost Explorer to track inference costs separately from OpenSearch Service instance costs ([ML connectors for AWS services in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ml-amazon-connector.html)).

Improvement Plan:
- Review AWS Cost Explorer for inference API costs associated with the RAG workload. Set AWS Budgets alerts for inference costs. Evaluate caching embedding results to reduce inference call volume ([ML connectors for AWS services in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ml-amazon-connector.html)).

Risk Level: Medium
Tier: Workload-Specific [RAG/vector]

## Anti-Patterns

- Running provisioned domains on On-Demand pricing for steady-state workloads. This incurs higher per-instance-hour costs than Reserved Instance pricing for predictable workloads. Detected by [AOSCOST02].
- Retaining indices not queried in the past 30 days on hot EBS storage. This pays hot storage rates for data that UltraWarm serves at a lower cost per GiB. Detected by [AOSCOST03].
- Using the default LZ4 codec for log indices and skipping zstd evaluation. This forgoes up to 35% storage reduction available from zstd on log workloads. Detected by [AOSCOST09].
- Retaining manual snapshots beyond the RPO with no lifecycle policy. This accumulates S3 storage costs for snapshots that exceed the recovery window. Detected by [AOSCOST11].
- Storing full-precision float32 vectors in k-NN indices and skipping quantization evaluation. This consumes 4 bytes per dimension when scalar quantization reduces it to 1 byte with minimal recall impact. Detected by [AOSCOST14].
- Running provisioned domains on previous-generation x86 instance types (R6i, M6i, C6i) or previous-generation Graviton instances (R6g, M6g) when current-generation equivalents (OR2, OM2, c8g, m8g, r8g, r8gd) are available. This pays higher per-instance-hour costs for lower performance per watt. Detected by [AOSCOST05].