# Sustainability

Amazon OpenSearch Serverless (AOSS) operators cannot select Graviton instances or specific hardware. AWS manages the underlying infrastructure. Unlike compute services that scale to zero, AOSS maintains a minimum OCU floor even during idle periods. Sustainability improvements come from efficient query and indexing patterns that reduce OCU consumption toward this floor, and from data lifecycle policies that reduce the energy required to replicate stored data across Availability Zones. This pillar covers eight sub-domains: region selection, data retention, query efficiency (general), query efficiency (vector), ingestion efficiency, idle resources, vector storage efficiency, and binary storage efficiency.

## Design Principles

- Deploy in AWS regions with higher renewable energy proportions when data residency requirements permit.
- Configure data lifecycle policies on time series collections to remove data beyond its useful life.
- Use pre-filtering, pagination, and field projection to reduce OCU consumption per query.
- Use bulk indexing APIs to reduce API call overhead per document indexed.
- Disable redundancy for non-production collections outside active development periods.

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless |
|---|---|---|
| Idle resource energy waste | Idle instances consume full instance-hour cost and energy even with zero queries | OCU consumption scales toward the minimum floor during idle periods, reducing but not eliminating idle energy waste ([AOSS capacity management](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)) |
| Infrastructure control | Operators can right-size instances and select Graviton-based instance types for better energy efficiency | AWS manages the underlying hardware; operators cannot select Graviton or specific hardware; sustainability improvements come from efficient query and indexing patterns ([AWS Sustainability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/sustainability-pillar/sustainability-pillar.html)) |

## Review Questions

### AOSSSUS01: Region Selection

Confirm whether AOSS collections are deployed in AWS regions with higher renewable energy proportions when data residency requirements permit. AWS publishes its global infrastructure sustainability commitments and regional renewable energy progress. Where data residency rules do not constrain region choice, a lower-carbon region reduces the environmental impact of every OCU-hour consumed.

**Best Practices**
- Review the AWS Sustainability Pillar guidance on region selection to identify regions with higher renewable energy proportions before selecting a deployment region. [AWS Sustainability Pillar: Region selection](https://docs.aws.amazon.com/wellarchitected/latest/sustainability-pillar/sustainability-pillar.html)
- Use the AWS Customer Carbon Footprint Tool to track the carbon emissions attributed to your existing AWS usage by service and region, and use that data to inform future region decisions. [AWS Customer Carbon Footprint Tool](https://aws.amazon.com/aws-cost-management/aws-customer-carbon-footprint-tool/)

**Improvement Plan**
- Document the data residency constraints for each AOSS collection. For collections with no residency constraint, evaluate whether a lower-carbon region is viable. [AWS Sustainability Pillar: Region selection](https://docs.aws.amazon.com/wellarchitected/latest/sustainability-pillar/sustainability-pillar.html)
- Review the AWS Customer Carbon Footprint Tool quarterly to track whether your AOSS region choices are contributing to a lower overall carbon footprint over time. [AWS Customer Carbon Footprint Tool](https://aws.amazon.com/aws-cost-management/aws-customer-carbon-footprint-tool/)

Risk Level: Low

---

### AOSSSUS02: Data Lifecycle Policies

Confirm whether data lifecycle policies are configured to delete expired data and reduce storage replication energy. Retaining data beyond its useful life wastes OCU storage and increases the energy required to replicate that data across Availability Zones. AOSS native data lifecycle policies support retention periods from 24 hours to 3,650 days and apply only to time series collections.

**Best Practices**
- Define a `MinIndexRetention` value on every time series collection that matches the business retention requirement. Do not leave retention open-ended. [Amazon OpenSearch Serverless lifecycle documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)
- Review retention requirements with data owners before setting the policy. A policy that is too short causes data loss. A policy that is too long wastes storage OCUs and replication energy. [Amazon OpenSearch Serverless lifecycle documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)

**Improvement Plan**
- Audit all time series collections for the presence of a data lifecycle policy. Flag any collection with no lifecycle policy as a sustainability and cost risk. [Amazon OpenSearch Serverless lifecycle documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)
- Add a lifecycle policy resource to every time series collection in your IaC templates and enforce it via a pipeline policy check. [Amazon OpenSearch Serverless lifecycle documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)

Risk Level: Medium

---

### AOSSSUS03: Efficient Query Patterns (General)

Confirm whether pre-filtering, pagination, and field projection are used to reduce OCU consumption per query. Retrieving the full `_source` on large documents with no pre-filter increases OCU consumption per query. Returning only the fields the application needs, and paginating large result sets, reduces the compute work per request.

**Best Practices**
- Use the `_source` includes parameter or `fields` parameter to return only the fields required by the application, rather than retrieving the full document source. [Amazon OpenSearch Serverless indexing documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Apply term and range filters before full-text or k-NN queries to reduce the number of documents scored or ranked per request. [Amazon OpenSearch Serverless vector search documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Use `search_after` pagination instead of deep `from`/`size` offsets. Deep pagination scans and discards large result windows, consuming OCUs with no corresponding return of useful data. [Amazon OpenSearch Serverless indexing documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)

**Improvement Plan**
- Audit query patterns in your application code. Identify any query that retrieves the full `_source` when only a subset of fields is used downstream. [Amazon OpenSearch Serverless indexing documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Add field projection to all queries that do not require the full document. Measure the OCU reduction using `SearchOCU` in the `AWS/AOSS` CloudWatch namespace before and after the change. [Amazon OpenSearch Serverless vector search documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)

Risk Level: Medium

---

### AOSSSUS04: Bulk Indexing

Confirm whether bulk indexing APIs are used to reduce per-document compute overhead. Single-document index calls at scale generate one API call per document, consuming more OCUs than equivalent bulk requests. Batching documents into bulk requests reduces the number of API round-trips and the indexing OCU cost per document.

**Best Practices**
- Use the OpenSearch bulk API for all high-throughput ingestion. Batch documents into requests of 5 to 15 MB or 500 to 1,000 documents, whichever limit is reached first. [Amazon OpenSearch Serverless indexing documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Monitor `IndexingOCU` in the `AWS/AOSS` namespace before and after switching to bulk indexing to confirm the OCU reduction. [Amazon OpenSearch Serverless scaling documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)

**Improvement Plan**
- Identify any ingestion path that calls the single-document index API in a loop. Refactor it to accumulate documents and flush using the bulk API. [Amazon OpenSearch Serverless indexing documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Set a bulk batch size target in your ingestion pipeline configuration and enforce it via code review or integration tests. [Amazon OpenSearch Serverless indexing documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)

Risk Level: Medium

---

### AOSSSUS05: Non-Production Idle Resources

Confirm whether redundancy is disabled or non-production collections are decommissioned when not in active use. Active standby replicas outside business hours consume OCUs and energy for workloads that serve no traffic. With redundancy enabled, the OCU floor is 2 OCUs total. With redundancy disabled, the floor is 1 OCU total.

**Best Practices**
- Set `StandbyReplicas: DISABLED` on all development, staging, and test collections to halve the idle OCU floor and reduce replication energy outside business hours. [Amazon OpenSearch Serverless scaling documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Decommission non-production collections that are not actively used in a sprint or test cycle. Recreate them from IaC when needed. [Amazon OpenSearch Serverless scaling documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)

**Improvement Plan**
- Audit all collections and identify any non-production collection with `StandbyReplicas: ENABLED`. Update each to `DISABLED` via IaC. [Amazon OpenSearch Serverless scaling documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Add a policy check in your IaC pipeline that blocks non-production collections from being deployed with redundancy enabled. [Amazon OpenSearch Serverless scaling documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)

Risk Level: Low

---

### AOSSSUS06: Vector Quantization

Confirm whether vector quantization is evaluated for vector search collections where recall requirements permit. int8 quantization reduces vector storage size by up to 4x compared to float32, which reduces the energy required to store and replicate vectors across Availability Zones. Recall typically decreases by 1 to 3 percent (model-dependent). Benchmark against your ground-truth dataset to confirm the tradeoff is acceptable before committing.

**Best Practices**
- Evaluate kNN Byte Vector (int8) as the default vector data type for new vector search collections. Measure recall against your ground-truth evaluation dataset before committing. [Amazon OpenSearch Serverless kNN Byte Vector announcement](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-knnbytevector-newdatatypes/)
- Review the AOSS vector search documentation for supported data types and quantization options before selecting a vector field mapping. [Amazon OpenSearch Serverless vector search documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)

**Improvement Plan**
- Run a side-by-side benchmark comparing float32 and int8 vector indexes on your corpus. Measure recall at k=10 and OCU consumption per query before deciding. [Amazon OpenSearch Serverless kNN Byte Vector announcement](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-knnbytevector-newdatatypes/)
- If recall meets your threshold with int8, re-index the production corpus using the kNN Byte Vector field type and decommission the float32 index. [Amazon OpenSearch Serverless vector search documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)

Risk Level: Low

---

### AOSSSUS07: Metadata Filtering on Vector Search

Confirm whether metadata filtering is applied on vector search queries to scope retrieval before k-NN ranking. A k-NN query that has no pre-filter scans the full vector index. It consumes more OCUs per query than a filtered search. Applying term or range filters before k-NN ranking reduces the candidate set and the OCU cost per query.

**Best Practices**
- Apply metadata pre-filters (term, range, or keyword filters) on vector search queries to reduce the candidate set before k-NN ranking. [Amazon OpenSearch Serverless vector search documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Review the automatic semantic enrichment announcement to understand how AOSS can attach metadata to documents at ingest time, enabling more selective pre-filters at query time. [Amazon OpenSearch Serverless automatic semantic enrichment announcement](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-introduces-automatic-semantic-enrichment/)

**Improvement Plan**
- Audit vector search queries in your application. Identify any query that performs k-NN ranking across the full index with no pre-filter on a high-selectivity metadata field. [Amazon OpenSearch Serverless vector search documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Add metadata fields (for example, `tenant_id`, `document_type`, `date_range`) to your index mapping and apply them as pre-filters on all vector search queries where the field has high selectivity. [Amazon OpenSearch Serverless automatic semantic enrichment announcement](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-introduces-automatic-semantic-enrichment/)

Risk Level: Medium

---

### AOSSSUS08: Binary Storage Efficiency

Confirm whether large binary payloads (images, PDFs, audio) are stored in Amazon S3 with only extracted text and metadata indexed in AOSS. Storing binary content directly in AOSS documents wastes OCU storage and increases the energy required to replicate that data across Availability Zones. S3 is purpose-built for object storage and optimized for storage at scale, making it a better fit for binary content than an OCU-backed search index.

**Best Practices**
- Store binary assets (images, PDFs, audio files) in Amazon S3 and index only the extracted text, metadata, and an S3 object reference in AOSS. [Amazon OpenSearch Serverless indexing documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Use Amazon S3 as the source of truth for binary content. Include the S3 URI as a metadata field in the AOSS document so the application can retrieve the original asset when needed. [Amazon S3 documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

**Improvement Plan**
- Audit your AOSS index mappings for fields that store base64-encoded binary content or large byte arrays. Replace them with S3 object references. [Amazon OpenSearch Serverless indexing documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Update your ingestion pipeline to upload binary assets to S3 first, then index the extracted text and S3 URI into AOSS. Measure the OCU storage reduction after migration. [Amazon S3 documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

Risk Level: Medium

---

## Anti-Patterns

- **Retaining time series data indefinitely with no data lifecycle policy.** Unbounded data accumulation wastes OCU storage and increases replication energy across Availability Zones. Define a `MinIndexRetention` value on every time series collection and enforce it via IaC. [Amazon OpenSearch Serverless lifecycle documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)

- **Storing full-precision float32 vectors and skipping quantization evaluation.** Full-precision vectors consume 4x more storage than int8 quantized vectors. The additional storage increases replication energy. Recall loss on standard embedding benchmarks is typically under 1 percent when switching from float32 to int8. Run your own benchmark to confirm before committing. Evaluate kNN Byte Vector (int8) against your recall threshold before committing to float32. [Amazon OpenSearch Serverless vector search documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)

- **Running non-production collections with redundancy enabled outside business hours.** Active standby replicas outside business hours consume OCUs and energy for workloads that serve no traffic. Set `StandbyReplicas: DISABLED` on all non-production collections and enforce this via IaC policy checks. [Amazon OpenSearch Serverless scaling documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
