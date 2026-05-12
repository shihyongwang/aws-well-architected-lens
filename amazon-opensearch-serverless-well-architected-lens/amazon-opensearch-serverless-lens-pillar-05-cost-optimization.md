# Cost Optimization

Amazon OpenSearch Serverless (AOSS) pricing is OCU-hour based with no Reserved pricing option. The minimum floor is 0.5 OCU per compute dimension. A collection with redundancy disabled uses 1 OCU total (0.5 OCU indexing and 0.5 OCU search). A collection with redundancy enabled uses 2 OCUs total (1 OCU indexing and 1 OCU search). Collections with unique AWS Key Management Service (KMS) keys cannot share OCUs, which means each additional collection with a distinct KMS key multiplies the minimum cost floor. Collection Groups allow collections with separate KMS keys to share OCU resources within a security boundary. AWS Database Savings Plans provide up to 35% savings on serverless OCU-hour costs for a 1-year hourly spend commitment. This pillar covers nine sub-domains: cost visibility, right-sizing via redundancy control, commitment discounts, storage cost via lifecycle policies, multi-tenancy via Collection Groups, collection design, alerting, tagging, and vector storage efficiency.

## Design Principles

- Track OCU costs per collection using AWS Cost Explorer or AWS Cost and Usage Reports (CUR) with AOSS-specific dimensions.
- Disable redundancy for all non-production collections. The floor drops from 2 OCUs to 1 OCU per collection.
- Evaluate AWS Database Savings Plans for steady workloads. A 1-year hourly commitment reduces OCU-hour costs by up to 35%.
- Configure data lifecycle policies on time series collections. Unbounded data accumulation is the primary driver of unexpected storage cost growth.
- Use Collection Groups for multi-tenant workloads with separate KMS keys to share OCU resources within a security boundary.
- Consolidate indexes into collections where the access pattern and security boundary permit. Each collection with a unique KMS key instantiates its own OCU pool.

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless |
|---|---|---|
| Pricing model | Instance-hours plus EBS storage; 1-year and 3-year Reserved Instance discounts available | OCU-hours consumed; no Reserved pricing option; minimum floor is 0.5 OCU per compute dimension. |
| Cost predictability | Reserved Instances yield a fixed, predictable monthly cost | Variable; scales with actual OCU consumption; more cost-efficient for spiky or intermittent workloads. |
| Idle cost floor | EBS storage charges continue when a domain is stopped | Minimum OCU floor applies even with no activity: 0.5 OCU indexing + 0.5 OCU search without redundancy, or 1 OCU indexing + 1 OCU search with redundancy. |

For current OCU-hour rates and detailed pricing information, see the [Amazon OpenSearch Service pricing page](https://aws.amazon.com/opensearch-service/pricing/).

## Review Questions

### AOSSCOST01: Cost Tracking

Confirm whether AWS Cost Explorer or CUR with AOSS-specific dimensions is used to track OCU costs per collection. Cost tracking is required to identify which collections drive the highest spend and to detect unexpected cost growth.

**Best Practices**
- Enable AWS Cost Explorer and filter by the `Amazon OpenSearch Service` service dimension to view AOSS OCU costs per collection. [AWS Cost Explorer documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- Configure CUR with resource-level granularity to attribute OCU costs to individual collections and environments. [Amazon OpenSearch Serverless cost-effective search blog](https://aws.amazon.com/blogs/big-data/amazon-opensearch-serverless-cost-effective-search-capabilities-at-any-scale/)

**Improvement Plan**
- Enable Cost Explorer and create a saved filter for AOSS to review OCU spend weekly. [AWS Cost Explorer documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- Set up CUR delivery to an S3 bucket and query it with Amazon Athena to produce per-collection cost reports. [Amazon OpenSearch Serverless cost-effective search blog](https://aws.amazon.com/blogs/big-data/amazon-opensearch-serverless-cost-effective-search-capabilities-at-any-scale/)

Risk Level: Medium

---

### AOSSCOST02: Non-Production Redundancy

Confirm whether redundancy is disabled for non-production collections. With redundancy disabled, the OCU floor is 1 OCU total (0.5 OCU indexing + 0.5 OCU search). With redundancy enabled, the floor is 2 OCUs total. Non-production collections do not require the availability guarantees that redundancy provides.

**Best Practices**
- Set `StandbyReplicas: DISABLED` on all development, staging, and test collections to halve the idle OCU floor. [Amazon OpenSearch Serverless scaling documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Review the June 2024 announcement on reduced entry cost for AOSS collection types to understand the per-collection-type floor behavior. [Amazon OpenSearch Serverless entry cost reduction announcement](https://aws.amazon.com/about-aws/whats-new/2024/06/amazon-opensearch-serverless-entry-cost-half-collection-types/)

**Improvement Plan**
- Audit all collections and identify any non-production collection with `StandbyReplicas: ENABLED`. Update each to `DISABLED` via IaC. [Amazon OpenSearch Serverless scaling documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Add a policy check in your IaC pipeline that blocks non-production collections from being deployed with redundancy enabled. [Amazon OpenSearch Serverless entry cost reduction announcement](https://aws.amazon.com/about-aws/whats-new/2024/06/amazon-opensearch-serverless-entry-cost-half-collection-types/)

Risk Level: Medium

---

### AOSSCOST03: AWS Database Savings Plans

Confirm whether AWS Database Savings Plans have been evaluated for this workload. These plans provide up to 35% savings on serverless OCU-hour costs for a 1-year hourly spend commitment. They apply to workloads with stable OCU consumption over three or more months.

**Best Practices**
- Review the AWS Database Savings Plans announcement to understand eligibility and commitment mechanics before purchasing. [Introducing Database Savings Plans for AWS databases](https://aws.amazon.com/blogs/aws/introducing-database-savings-plans-for-aws-databases/)
- Use the AWS Cost Explorer Savings Plans recommendations tool to estimate savings based on your trailing OCU consumption. [Amazon OpenSearch Service pricing page](https://aws.amazon.com/opensearch-service/pricing/)

**Improvement Plan**
- Open the Cost Explorer Savings Plans recommendations page, select "Database Savings Plans", and review the recommended commitment amount. The tool analyzes your trailing usage and computes the commitment level that maximizes savings at a safe commitment threshold. [Introducing Database Savings Plans for AWS databases](https://aws.amazon.com/blogs/aws/introducing-database-savings-plans-for-aws-databases/)
- Start with the recommended commitment amount from Cost Explorer rather than a manually calculated figure. Commit only to the portion of spend you are confident will persist. On-demand pricing covers any usage above the commitment. Any committed hourly spend that is not consumed in a given hour is forfeited. Over-committing increases effective cost. [Amazon OpenSearch Service pricing page](https://aws.amazon.com/opensearch-service/pricing/)

Risk Level: Medium

---

### AOSSCOST04: Data Lifecycle Policies

Confirm whether data lifecycle policies are configured for all time series collections. Time series data accumulates indefinitely when no lifecycle policy is configured. Storage costs grow unbounded in that case. AOSS native data lifecycle policies support retention periods from 24 hours to 3,650 days and apply only to time series collections.

**Best Practices**
- Define a `MinIndexRetention` value on every time series collection that matches the business retention requirement, not an open-ended default. [Amazon OpenSearch Serverless lifecycle documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)
- Review retention requirements with data owners before setting the policy. A policy that is too short causes data loss. A policy that is too long wastes storage OCUs. [Amazon OpenSearch Serverless lifecycle documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)

**Improvement Plan**
- Audit all time series collections for the presence of a data lifecycle policy. Flag any collection with no lifecycle policy as a cost risk. [Amazon OpenSearch Serverless lifecycle documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)
- Add a lifecycle policy resource to every time series collection in your IaC templates and enforce it via a pipeline policy check. [Amazon OpenSearch Serverless lifecycle documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)

Risk Level: High

---

### AOSSCOST05: Collection Groups

Confirm whether Collection Groups have been evaluated for multi-tenant workloads that use separate KMS keys per tenant. Collections with unique KMS keys cannot share OCUs. Each collection instantiates its own OCU pool. Collection Groups allow collections with separate KMS keys to share OCU resources within a defined security boundary. All collections in a Collection Group must be of the same collection type (all Search, all Time Series, or all Vector Search). Mixed-type grouping is not supported.

**Best Practices**
- Evaluate Collection Groups for any architecture where multiple tenants each require a dedicated KMS key but share a common collection type, access pattern, and security boundary. [Amazon OpenSearch Serverless Collection Groups announcement](https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-opensearch-serverless-supports-collection-groups/)
- Document the security boundary and the common collection type for each Collection Group to confirm that OCU sharing does not violate tenant isolation requirements and that all collections in the group share the same type constraint. [Amazon OpenSearch Serverless Collection Groups announcement](https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-opensearch-serverless-supports-collection-groups/)

**Improvement Plan**
- Identify all multi-tenant collection sets where each tenant has a unique KMS key and all collections share the same type. Calculate the OCU floor reduction achievable by migrating to a Collection Group. Mixed-type sets must be split into separate groups before migration. [Amazon OpenSearch Serverless Collection Groups announcement](https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-opensearch-serverless-supports-collection-groups/)
- Pilot a Collection Group with two tenants of the same collection type in a non-production environment before migrating production workloads. [Amazon OpenSearch Serverless Collection Groups announcement](https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-opensearch-serverless-supports-collection-groups/)

Risk Level: Medium

---

### AOSSCOST06: Collection Consolidation

Confirm whether the workload creates one collection per index when a single collection with multiple indexes would suffice. Each collection with a unique KMS key instantiates its own OCU pool. Unnecessary collection proliferation multiplies the minimum cost floor by the number of collections.

**Best Practices**
- Group indexes that share the same access pattern, security boundary, and KMS key into a single collection to share the OCU pool. [Amazon OpenSearch Serverless overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)
- Review the AOSS cost-effective search blog for collection design patterns that minimize OCU floor costs. [Amazon OpenSearch Serverless cost-effective search blog](https://aws.amazon.com/blogs/big-data/amazon-opensearch-serverless-cost-effective-search-capabilities-at-any-scale/)

**Improvement Plan**
- Inventory all collections and their indexes. Identify any collection that contains only one index and has no security or access pattern reason to be isolated. [Amazon OpenSearch Serverless overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)
- Consolidate eligible single-index collections into shared collections via a re-indexing plan, then decommission the original collections. [Amazon OpenSearch Serverless cost-effective search blog](https://aws.amazon.com/blogs/big-data/amazon-opensearch-serverless-cost-effective-search-capabilities-at-any-scale/)

Risk Level: Medium

---

### AOSSCOST07: AWS Budgets Alerts

Confirm whether AWS Budgets alerts are configured for Amazon OpenSearch Serverless spending. OCU cost growth goes undetected until the monthly bill arrives when no budget alert is configured. A budget alert at 80% of the expected monthly spend gives you time to investigate before the threshold is breached.

**Best Practices**
- Create an AWS Budgets cost budget scoped to the `Amazon OpenSearch Service` service with a monthly threshold and an alert at 80% of the forecasted amount. [AWS Budgets documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- Configure a second alert at 100% of the budget to trigger an immediate notification when the threshold is exceeded. [AWS Budgets documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)

**Improvement Plan**
- Create a budget for each environment (production, staging, development) with thresholds derived from the trailing 30-day average OCU spend. [AWS Budgets documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- Route budget alert notifications to a team Slack channel or PagerDuty integration via Amazon SNS so the alert reaches the on-call engineer immediately. [AWS Budgets documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)

Risk Level: Medium

---

### AOSSCOST08: Cost Allocation Tags

Confirm whether all AOSS collections are tagged with cost allocation tags. Tags are required to attribute AOSS costs to specific teams, applications, or environments in Cost Explorer or CUR. All AOSS costs appear as a single line item, making it impossible to identify which team or application drives the highest spend.

**Best Practices**
- Apply cost allocation tags (for example, `Environment`, `Team`, `Application`) to every AOSS collection at creation time via IaC. [Tagging Amazon OpenSearch Serverless collections](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/tag-collection.html)
- Activate the tags as cost allocation tags in the AWS Billing console so they appear as filterable dimensions in Cost Explorer. After activation, allow up to 24 hours for tags to appear in Cost Explorer. Historical costs before activation are not retroactively attributed. [Tagging Amazon OpenSearch Serverless collections](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/tag-collection.html)

**Improvement Plan**
- Audit all existing collections for missing or inconsistent tags using AWS Config or a CUR query. Remediate gaps using IaC updates. [Tagging Amazon OpenSearch Serverless collections](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/tag-collection.html)
- Add a tag compliance check to your IaC pipeline that blocks collection creation if required cost allocation tags are absent. [Tagging Amazon OpenSearch Serverless collections](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/tag-collection.html)

Risk Level: Low

---

### AOSSCOST09: Vector Quantization

Confirm whether kNN Byte Vector (int8 quantization) is evaluated for vector search collections. int8 quantization reduces vector storage size by up to 4x compared to float32, which reduces OCU consumption for vector search workloads. Recall typically decreases by 1–3% (model-dependent). Benchmark against your ground-truth dataset before production deployment to confirm the tradeoff is acceptable.

**Best Practices**
- Evaluate kNN Byte Vector (int8) as the default vector data type for new vector search collections. Measure recall against your ground-truth evaluation dataset before committing. [Amazon OpenSearch Serverless kNN Byte Vector announcement](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-knnbytevector-newdatatypes/)
- Review the AOSS vector search documentation for supported data types and quantization options before selecting a vector field mapping. [Amazon OpenSearch Serverless vector search documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)

**Improvement Plan**
- Run a side-by-side benchmark comparing float32 and int8 vector indexes on your corpus using OpenSearch Benchmark. Measure recall at k=10 and OCU consumption per query. [Amazon OpenSearch Serverless kNN Byte Vector announcement](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-knnbytevector-newdatatypes/)
- If recall meets your threshold with int8, re-index the production corpus using the kNN Byte Vector field type and decommission the float32 index. [Amazon OpenSearch Serverless vector search documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)

Risk Level: Medium

---

## Anti-Patterns

- **Creating one collection per index when a single collection with multiple indexes would suffice.** Each collection with a unique KMS key instantiates its own OCU pool, multiplying the minimum cost floor by the number of collections. Consolidate indexes that share the same access pattern and security boundary into a single collection. [Amazon OpenSearch Serverless overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)

- **Running non-production collections with redundancy enabled.** Redundancy doubles the OCU floor. Disabling it for non-production collections reduces the idle cost floor by half. Set `StandbyReplicas: DISABLED` on all non-production collections and enforce this via IaC policy checks. [Amazon OpenSearch Serverless scaling documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)

- **Not tagging AOSS collections with cost allocation tags.** All AOSS costs appear as a single line item in Cost Explorer when cost allocation tags are not configured, making it impossible to identify which team or application drives the highest spend. Apply `Environment`, `Team`, and `Application` tags at collection creation and activate them as cost allocation tags in the AWS Billing console. [Tagging Amazon OpenSearch Serverless collections](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/tag-collection.html)
