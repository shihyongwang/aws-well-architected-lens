# Reliability

Amazon OpenSearch Serverless (AOSS) manages multi-AZ replication automatically when redundancy is enabled. Operators cannot configure AZ placement, shard counts, or replica counts. Those decisions belong to the service. Scaling is automatic and transparent, but scaling events produce transient HTTP 429 and 503 responses that clients must handle. AOSS automatically creates hourly snapshots with a 14-day retention window. Index-level restore is supported to the original collection only, and snapshots cannot be restored to a new collection. Collection type is immutable after creation. A mismatch between collection type and access pattern requires full re-ingestion. This pillar covers eight sub-domains: collection configuration (immutable), redundancy, recovery planning, source data durability, client resilience, capacity ceiling, ingestion resilience, and vector search reliability.

## Design Principles

- Enable redundancy (`StandbyReplicas: ENABLED`) for all production collections to maintain active standby replicas across Availability Zones for higher availability. [AOSS capacity management](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Match collection type to access pattern before creation. Collection type cannot be changed after creation, and a mismatch requires full re-ingestion. [AOSS collection types](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)
- Retain source data outside AOSS in Amazon S3, Kinesis, or Kafka for recovery beyond the 14-day snapshot window. [AOSS snapshots](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-snapshots.html)
- Implement retry logic with exponential backoff and jitter for all AOSS API calls. OCU scaling events produce transient 429 and 503 responses that a well-behaved client must absorb. [AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Decouple ingestion pipelines from AOSS using a buffer such as Kinesis Data Streams, Amazon SQS, or Amazon MSK. A direct write path with no buffer means scaling-event errors cause data loss, and the producer must implement its own retry queue to prevent it. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless |
|---|---|---|
| Snapshot and restore | Automated hourly snapshots in S3; on-demand manual snapshots with full index restore | Automatic hourly snapshots with 14-day retention; index-level restore to the original collection only; snapshots cannot be restored to a new collection ([AOSS snapshots](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-snapshots.html)) |
| Scaling behavior | Manual instance type changes or Auto-Tune; can cause cluster instability during blue/green deployments | Automatic and transparent; OCUs scale without operator intervention, but scaling events produce transient 429/503 responses ([AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)) |
| Multi-AZ configuration | Configured explicitly with a chosen number of AZs and replica shards | Automatic when redundancy is enabled (`StandbyReplicas: ENABLED`); operators cannot choose AZ placement ([AOSS capacity management](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)) |

## Review Questions

### AOSSREL01: Collection Type Selection

AOSS offers three collection types: Search, Time Series, and Vector Search. Each type is optimized for a distinct access pattern. Search collections support full-text search and ad-hoc queries. Time Series collections are optimized for append-heavy log and metrics ingestion with time-based queries. Vector Search collections support k-nearest neighbor (k-NN) similarity search for embedding-based workloads. Collection type cannot be changed after creation. A workload that starts with the wrong type must delete the collection, create a new one with the correct type, and re-ingest all data. Confirm that the collection type for each collection matches the primary access pattern of the workload that uses it.

**Best Practices**

- Document the primary access pattern for each collection before creation and map it to the correct collection type. Use Search for full-text and ad-hoc queries, Time Series for append-heavy time-ordered data, and Vector Search for embedding similarity workloads. [AOSS collection types](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)
- Validate the collection type selection in a non-production environment before creating production collections. Run representative queries against a sample dataset to confirm the type supports the required query patterns. [AOSS collection types](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)
- Record the collection type and the rationale for the selection in your IaC configuration or architecture decision record. This prevents future operators from attempting to change the type and documents the re-ingestion cost if the type must change. [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

**Improvement Plan**

- Audit all existing collections by listing them with `aoss:ListCollections` and comparing each collection type against the access pattern of the workload that uses it. Flag any mismatch. [AOSS collection types](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)
- For mismatched collections, plan a re-ingestion. Create a new collection with the correct type, re-ingest data from the source system (S3, Kinesis, or Kafka), validate query results, then cut over traffic and delete the old collection. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Add a collection type validation step to your IaC pipeline so that any collection creation request is reviewed against the documented access pattern before deployment. [AWS CloudFormation AOSS resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-collection.html)

Risk Level: High

---

### AOSSREL02: Redundancy

The `StandbyReplicas` setting controls whether AOSS maintains active standby replicas across Availability Zones. With `StandbyReplicas: ENABLED`, AOSS maintains replicas in multiple AZs and the OCU floor is 2 OCUs total (1 OCU indexing plus 1 OCU search). With `StandbyReplicas: DISABLED`, the floor drops to 1 OCU total (0.5 OCU indexing plus 0.5 OCU search), but active standby replicas are removed. A collection with redundancy disabled has reduced availability. A single-AZ disruption can affect the collection until AOSS recovers. Confirm that all production collections have `StandbyReplicas: ENABLED`.

**Best Practices**

- Set `StandbyReplicas: ENABLED` for every production collection at creation time. Changing this setting after creation is possible but causes a brief reconfiguration period. [AOSS capacity management](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Use `StandbyReplicas: DISABLED` only for non-production collections where cost reduction outweighs availability requirements. Document the decision in your IaC configuration. [AOSS capacity management](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Monitor the `StandbyReplicas` setting for all production collections using AWS Config or a scheduled Lambda function that calls `aoss:BatchGetCollection` and alerts on any collection where the setting is `DISABLED`. [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)

**Improvement Plan**

- List all collections using `aoss:ListCollections` and call `aoss:BatchGetCollection` to retrieve the `StandbyReplicas` value for each. Flag any production collection where the value is `DISABLED`. [AOSS capacity management](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Update the collection configuration to enable redundancy using `aoss:UpdateCollection` with `StandbyReplicas: ENABLED`. Plan for the OCU floor to increase from 1 OCU to 2 OCUs total after the change. [AOSS capacity management](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Add a compliance check in your IaC pipeline that rejects any collection resource definition for a production environment that sets `StandbyReplicas` to `DISABLED`. [AWS CloudFormation AOSS resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-collection.html)

Risk Level: High

---

### AOSSREL03: RTO/RPO Targets

AOSS automatically creates hourly snapshots with a 14-day retention window. Index-level restore is supported to the original collection only. You cannot restore a snapshot to a new collection. This means your recovery time objective (RTO) must account for the time to restore an index to an existing collection, and your recovery point objective (RPO) is bounded by the hourly snapshot interval. AOSS snapshots do not satisfy RPO requirements shorter than one hour. Retain source data in an external system to meet sub-hourly RPO targets. Confirm that your RTO and RPO targets are documented and that the recovery procedure has been tested against the AOSS snapshot constraints.

**Best Practices**

- Document RTO and RPO targets for each AOSS collection and verify that the targets are achievable given the hourly snapshot interval and the index-level restore constraint. [AOSS snapshots](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-snapshots.html)
- Test the index restore procedure at least once per quarter. Confirm the restore completes within your RTO and that the restored data matches your RPO expectations. [AWS Well-Architected Reliability Pillar: testing recovery procedures](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/test-recovery-procedures.html)
- For workloads with RPO requirements shorter than one hour, retain source data in Amazon S3, Kinesis Data Streams, or Amazon MSK so that you can replay events from the last known good snapshot forward. [AOSS snapshots](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-snapshots.html)

**Improvement Plan**

- Review the current RTO and RPO targets for each production collection. If no targets exist, define them in collaboration with the application owner and document them in the service runbook. [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- Conduct a tabletop exercise that simulates accidental index deletion. Walk through the restore procedure using the AOSS snapshot restore API and measure the actual recovery time against the RTO target. [AOSS snapshots](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-snapshots.html)
- If the restore-to-original-collection constraint conflicts with your recovery architecture (for example, you need to restore to a parallel collection for validation), design a re-ingestion path from the external source system as the primary recovery mechanism. ([AOSS backup and restore announcement](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-backup-restore/))

Risk Level: Medium

---

### AOSSREL04: Source Data Outside AOSS

AOSS snapshots have a 14-day retention window. If a collection is deleted or data is corrupted and the issue is not detected within 14 days, the data is unrecoverable from AOSS snapshots alone. For workloads where the indexed data has business value beyond the snapshot window, the source data must exist in a durable external system: Amazon S3, Kinesis Data Streams, Amazon MSK, or another persistent store. Confirm that every production collection has an identified source-of-truth outside AOSS from which the collection can be fully rebuilt.

**Best Practices**

- Retain all source documents in Amazon S3 before indexing them into AOSS. S3 provides 11 nines of durability and serves as the authoritative source for re-ingestion if the collection must be rebuilt. [Amazon S3 durability](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.html)
- For streaming ingestion pipelines, configure Kinesis Data Streams or Amazon MSK with a retention period that covers your maximum acceptable re-ingestion window. The default Kinesis retention is 24 hours. Extend it to 7 days for workloads with longer recovery windows. [Kinesis Data Streams data retention](https://docs.aws.amazon.com/streams/latest/dev/kinesis-extended-retention.html)
- Document the re-ingestion procedure in the collection runbook. Include which source system to read from, which ingestion pipeline to use, and how to verify completeness after re-ingestion. [AWS Well-Architected Reliability Pillar: backup data](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/back-up-data.html)

**Improvement Plan**

- For each production collection, identify whether a durable external source-of-truth exists. If no external source exists, the collection data is at risk of permanent loss after 14 days or on accidental deletion. [AOSS snapshots](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-snapshots.html)
- Implement an S3-backed ingestion pipeline that writes source documents to S3 before or alongside indexing into AOSS. Use S3 versioning and lifecycle policies to retain documents for the required recovery window. [Amazon S3 versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- Test the full re-ingestion path at least once. Create a test collection, re-ingest from the external source, and validate that the document count and query results match the production collection. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)

Risk Level: High

---

### AOSSREL05: Retry Logic

AOSS scales OCUs automatically in response to load. During a scaling event, the service can return HTTP 429 (Too Many Requests) or HTTP 503 (Service Unavailable) responses for a brief period. Clients that do not implement retry logic with exponential backoff and jitter will fail permanently on these transient errors. This causes data loss for ingestion pipelines and failed queries for search clients. Confirm that all clients, both ingestion and search, implement retry logic with exponential backoff and jitter for 429 and 503 responses. Use AWS Fault Injection Service (FIS) with the `aws:network:disrupt-vpc-endpoint` action to validate that retry logic behaves correctly under simulated network disruption.

**Best Practices**

- Implement exponential backoff with jitter for all AOSS API calls. Start with a base delay of 100 milliseconds, double on each retry, and add random jitter to prevent thundering herd behavior during recovery from a scaling event. [Exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- Set a maximum retry count and a maximum total wait time for each AOSS API call. Retrying indefinitely can cause ingestion pipeline backpressure to propagate upstream. A bounded retry window allows the pipeline to shed load gracefully. [AWS Well-Architected Reliability Pillar: handling transient failures](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/design-interactions-in-a-distributed-system-to-mitigate-or-withstand-failures.html)
- Use the AWS Fault Injection Service (FIS) `aws:network:disrupt-vpc-endpoint` action to simulate VPC endpoint disruption and validate that your retry logic handles 429 and 503 responses and preserves all documents. [AWS FIS actions reference](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html)

**Improvement Plan**

- Review the AOSS client code in all ingestion and search services. Confirm that HTTP 429 and 503 responses trigger a retry with backoff rather than an immediate failure or silent drop. [AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
- Create an AWS FIS experiment template that uses `aws:network:disrupt-vpc-endpoint` targeting the AOSS VPC endpoint. Run the experiment in a non-production environment and confirm that the ingestion pipeline recovers and preserves all documents. [AWS FIS actions reference](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html)
- Add CloudWatch alarms on `IngestionRequestErrors` and `SearchRequestErrors` in the `AWS/AOSS` namespace to detect elevated error rates during scaling events. Use these alarms to trigger runbook procedures if the error rate does not recover within the expected window. [AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)

Risk Level: High

---

### AOSSREL06: Account-Level OCU Maximum Capacity

AOSS enforces an account-level OCU maximum for indexing and search independently. The default maximum is 10 OCUs for indexing and 10 OCUs for search. The absolute service limit is 1,700 OCUs each. When a collection's OCU demand approaches the configured account-level maximum, AOSS throttles requests rather than scaling further. This produces the same 429 responses as a transient scaling event, but the throttling persists until the maximum is increased via a service quota increase request. Confirm that the account-level OCU maximum is monitored and that a process exists to request an increase before the limit is reached.

**Best Practices**

- Monitor `SearchOCU` and `IndexingOCU` metrics in the `AWS/AOSS` CloudWatch namespace. Set alarms at 70% and 90% of the configured account-level maximum to provide lead time for a quota increase request. [AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)
- Request a proactive OCU quota increase before a growth event such as a product launch or data migration. AWS Service Quotas increases for AOSS are not instantaneous. Submit the request at least two weeks in advance. [AWS Service Quotas](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html)
- Document the current configured OCU maximum and the process for requesting an increase in the collection runbook. Include the AWS Support case template and the expected lead time. [AWS Service Quotas](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html)

**Improvement Plan**

- Check the current account-level OCU maximum for indexing and search using the AWS Service Quotas console or the `servicequotas:GetServiceQuota` API for the `aoss` service. Compare the current maximum against peak observed OCU consumption. [AWS Service Quotas](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html)
- Create CloudWatch alarms on `SearchOCU` and `IndexingOCU` that trigger at 70% of the configured maximum. Route the alarm to an SNS topic that notifies the on-call team and links to the quota increase runbook. [AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)
- If the workload is expected to grow beyond the default 10 OCU maximum, submit a proactive quota increase request through AWS Service Quotas before the growth event occurs. [AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)

Risk Level: Medium

---

### AOSSREL07: Ingestion Buffer

A direct write path from an ingestion pipeline to AOSS propagates every transient AOSS error back to the producer. If the producer does not implement its own retry queue, documents are dropped. A buffer such as Kinesis Data Streams, Amazon SQS, or Amazon MSK decouples the producer from AOSS. The producer writes to the buffer, and a consumer reads from the buffer and retries AOSS writes independently. Confirm that production ingestion pipelines use a buffer between the data source and AOSS.

**Best Practices**

- Place a Kinesis Data Streams, Amazon SQS, or Amazon MSK buffer between the data producer and the AOSS indexing endpoint. The buffer absorbs backpressure during OCU scaling events. The consumer retries AOSS writes independently, preserving all documents. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Configure the buffer retention period to cover the maximum expected AOSS recovery time. For Kinesis Data Streams, the default retention is 24 hours. Extend it to 7 days for workloads where a prolonged AOSS outage is possible. [Kinesis Data Streams data retention](https://docs.aws.amazon.com/streams/latest/dev/kinesis-extended-retention.html)
- Use Amazon OpenSearch Ingestion as the consumer between the buffer and AOSS. OpenSearch Ingestion handles retry logic, batching, and dead-letter queue routing natively. [Amazon OpenSearch Ingestion](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)

**Improvement Plan**

- Identify all ingestion pipelines that write directly to AOSS collection endpoints with no intermediate buffer. Review the pipeline architecture diagrams and the AOSS network policy `SourceVPCEs` to find direct producer connections. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Introduce a Kinesis Data Streams or SQS queue between the producer and the AOSS consumer. Migrate the producer to write to the queue and deploy a consumer that reads from the queue and indexes into AOSS with retry logic. [Amazon Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)
- Configure a dead-letter queue (DLQ) on the consumer to capture documents that fail after the maximum retry count. Monitor the DLQ depth with a CloudWatch alarm so that persistent indexing failures are detected and investigated. [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)

Risk Level: Medium

---

### AOSSREL08: k-NN Dimension Mismatch

Dimension mismatches cause silent data loss. Documents with the wrong vector size are rejected at ingest time. Queries still return HTTP 200, but the rejected documents are absent from results. AOSS vector search collections use the OpenSearch k-NN plugin. When you create a k-NN index, you set the `dimension` parameter to match the output size of the embedding model. AOSS vector search supports up to 16,000 dimensions. This makes a dimension mismatch a reliability concern, not just a configuration error. Confirm that the `dimension` parameter in every k-NN index mapping matches the output dimension of the embedding model used at ingest time.

**Best Practices**

- Record the embedding model name, version, and output dimension in the index mapping documentation and in the IaC configuration that creates the index. Treat the `dimension` value as a contract between the embedding model and the index. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Add a pre-ingestion validation step that checks the dimension of each embedding vector before sending it to the AOSS bulk index API. Reject and alert on any vector whose dimension does not match the expected value. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- When changing embedding models, create a new index with the correct `dimension` value and re-ingest all documents. Do not attempt to index new-model embeddings into an index created for a different model. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)

**Improvement Plan**

- Audit all k-NN indexes in AOSS vector search collections. Retrieve the index mapping using the OpenSearch `_mapping` API and compare the `dimension` value against the output dimension of the embedding model currently used by the ingestion pipeline. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- If a mismatch is found, check the `IngestionRequestErrors` metric in the `AWS/AOSS` namespace for elevated error counts that correlate with the ingestion of mismatched vectors. Use CloudWatch Logs Insights to identify the specific documents that failed. [AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)
- Create a new index with the correct `dimension` value, re-ingest all documents from the source system, validate document count and a sample of query results, then cut over the ingestion pipeline and search clients to the new index. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)

Risk Level: High

---

### AOSSREL09: Vector Recall Quality as Reliability Signal

For RAG workloads, reliability includes semantic correctness, not just availability. A collection can return HTTP 200 with low latency while serving semantically incorrect results when embedding model versions drift or corpus quality degrades. Standard reliability metrics such as latency and error rate do not detect this condition. Confirm that your workload monitors recall quality as a reliability signal, separate from latency and error rate monitoring.

**Best Practices**

- Maintain a query-document evaluation dataset with ground-truth relevance labels. Run scheduled recall evaluations against the AOSS collection and track recall at K (R@K) over time. A declining R@K trend signals corpus or model drift before users report degraded results. [AWS Machine Learning Lens: continuous improvement](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/wellarchitected-machine-learning-lens.html)
- Record the embedding model name and version as a metadata field on every indexed document. When the query-time model version differs from the stored vector model version, treat the mismatch as a reliability incident and trigger a re-embedding plan. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Define a recall threshold below which the collection is considered degraded. Automate an alert when the scheduled recall evaluation falls below the threshold, and include a re-indexing runbook as the remediation step. [AWS Well-Architected Generative AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html)

**Improvement Plan**

- Build or adopt an offline recall evaluation pipeline that queries the AOSS collection with a representative set of test queries and compares the retrieved documents against ground-truth relevance labels. Schedule the pipeline to run at least weekly. [AWS Machine Learning Lens](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/wellarchitected-machine-learning-lens.html)
- Instrument the ingestion pipeline to record the embedding model version as an index field (for example, `embedding_model_version`) on every document. Use an AOSS aggregation query to detect when multiple model versions are present in the same index, which indicates a mixed-version corpus. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Define a re-embedding trigger. Set a recall threshold or a corpus change percentage that initiates a full re-indexing run with the current embedding model. Document the trigger value and the re-indexing procedure in the collection runbook. [AWS Well-Architected Generative AI Lens: retrieval quality](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html)

Risk Level: Medium

## Anti-Patterns

- **Using a Search collection for time-series log ingestion or a Time Series collection for ad-hoc full-text search.** Collection type is immutable after creation. A mismatch requires deleting the collection and re-ingesting all data from the source system. Choosing the wrong type at creation is a costly configuration mistake in AOSS because there is no in-place correction path. [AOSS collection types](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)
- **Writing directly to AOSS from ingestion pipelines with no intermediate buffer.** Transient 429 and 503 responses during OCU scaling events cause data loss if the producer has no retry queue. A direct write path with no buffer transfers the reliability burden entirely to the producer. Any producer that lacks proper retry logic drops documents silently. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- **Not accounting for AOSS cold start latency in failover procedures.** A collection in a backup region or a collection that has been idle will experience elevated first-query latency during incident recovery, potentially extending RTO beyond the documented target. AOSS does not guarantee its SLA on the first query after an idle period, with no warning from standard error rate or throughput metrics. Include cold start warm-up steps in recovery runbooks. [AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html)
