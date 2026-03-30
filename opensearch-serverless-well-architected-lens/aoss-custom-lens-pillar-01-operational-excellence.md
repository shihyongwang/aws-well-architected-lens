# Operational Excellence

Amazon OpenSearch Serverless (AOSS) removes cluster topology management entirely, shifting operational responsibility to capacity and health observability. Instead of managing nodes, shards, and cluster health, operators monitor `SearchOCU` and `IndexingOCU` consumption against account-level limits and track error rates at the collection level.

This pillar covers eight sub-domains: capacity observability, health observability, data lifecycle management, infrastructure as code, audit trail configuration, runbook readiness, migration readiness, and vector operations consistency. Each sub-domain maps to at least one review question below.

For RAG workloads, three additional review questions address corpus governance: chunking strategy, corpus freshness, and source attribution metadata.

## Design Principles

- Monitor OCU capacity using `SearchOCU` and `IndexingOCU` in the `AWS/AOSS` CloudWatch namespace; there are no node or cluster health metrics.
- Monitor collection health using `SearchRequestErrors`, `IngestionRequestErrors`, and HTTP 4xx/5xx metrics; error rates indicate operational failures distinct from capacity exhaustion.
- Manage data lifecycle for time series collections using AOSS native data lifecycle policies (24 hours to 3,650 days); AOSS does not support Index State Management (ISM).
- Automate all AOSS resource creation via IaC; console-created resources cannot be audited or reproduced reliably.
- Verify that a CloudTrail trail is active in each region; management events are logged by default, but data events require explicit configuration.
- Define runbooks for OCU limit increases, collection deletion recovery, and data access policy misconfiguration before going to production.
- Pin embedding model versions in both ingestion and query pipelines; deploy version changes to both simultaneously to prevent embedding space mismatch that silently degrades recall.

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless |
|---|---|---|
| Cluster health monitoring | Track ClusterStatus.red/yellow, JVMMemoryPressure, and node-level metrics via CloudWatch | Monitor `SearchOCU` and `IndexingOCU` in the `AWS/AOSS` namespace; no node or cluster health metrics exist ([AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)) |
| Index lifecycle management | ISM policies are natively supported and configurable per index | ISM is not supported. For time series collections, use AOSS native data lifecycle policies (`MinIndexRetention`, 24h to 3,650d). For search and vector search collections, manage lifecycle via EventBridge and Lambda. ([AOSS data lifecycle policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)) |
| Deployment topology | Operator configures instance types, AZ count, dedicated master nodes, UltraWarm/Cold tiers | No topology to configure; AWS manages all infrastructure automatically ([AOSS overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)) |

## Review Questions

### RQ1: OCU Capacity Monitoring

AOSS scales OCUs automatically, but each AWS account has a configurable maximum: 10 OCUs each for indexing and search by default, with an absolute service limit of 1,700 OCUs each. When `SearchOCU` or `IndexingOCU` reaches the configured account-level maximum, AOSS returns HTTP 429 (Too Many Requests) responses until OCU demand decreases or the maximum is increased. Without CloudWatch alarms on these metrics, you have no advance warning before throttling begins.

Best Practices:

- Create CloudWatch alarms on `SearchOCU` and `IndexingOCU` in the `AWS/AOSS` namespace set to alert at 80% of the configured account-level maximum. ([AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- Review the current account-level OCU maximum in the Service Quotas console and request an increase before workloads approach the limit. ([AOSS scaling limits](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html))
- Use CloudWatch dashboards to visualize `SearchOCU` and `IndexingOCU` trends over time, enabling capacity planning before limits are reached. ([CloudWatch dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html))
- Set separate alarms for indexing and search OCUs; the two pools scale independently and may exhaust at different rates. ([AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html))

Improvement Plan:

- If no alarms exist, create CloudWatch alarms on `SearchOCU` and `IndexingOCU` with a threshold at 80% of the configured maximum. ([AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- If the account-level maximum is at the default of 10 OCUs and production workloads are growing, submit a Service Quotas increase request before the limit is reached. ([Service Quotas console](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html))
- If OCU consumption is consistently near the maximum, evaluate whether workload separation into distinct collections would distribute OCU demand. ([AOSS scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html))

Risk Level: High

---

### RQ2: Collection Health Monitoring

OCU metrics measure capacity consumption, not request success. A collection can operate well within OCU limits while returning elevated error rates due to malformed queries, data access policy misconfigurations, or ingestion schema violations. `SearchRequestErrors`, `IngestionRequestErrors`, and HTTP 4xx/5xx metrics in the `AWS/AOSS` namespace capture these failure modes independently of capacity.

Best Practices:

- Create CloudWatch alarms on `SearchRequestErrors` and `IngestionRequestErrors` in the `AWS/AOSS` namespace to detect operational failures separate from capacity exhaustion. ([AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- Monitor HTTP 4xx rates to detect data access policy misconfigurations and malformed client requests. ([AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- Monitor HTTP 5xx rates to detect service-side errors that may indicate transient scaling events or internal failures. ([AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- Set alarm thresholds based on a measured baseline error rate rather than a fixed absolute value; this reduces false positives during normal traffic variation. ([CloudWatch alarm best practices](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html))

Improvement Plan:

- If no alarms exist on error metrics, create CloudWatch alarms on `SearchRequestErrors` and `IngestionRequestErrors` with thresholds derived from a 7-day baseline. ([AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- If HTTP 4xx rates are elevated, audit data access policies to confirm that application principals have the correct index-level permissions. ([AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))
- If HTTP 5xx rates are elevated during peak ingestion, evaluate whether the ingestion pipeline uses a buffer (Kinesis Data Streams, SQS, or MSK) to absorb bursts. ([AOSS ingestion](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))

Risk Level: Medium

---

### RQ3: Data Lifecycle Policies for Time Series Collections

AOSS does not support Index State Management (ISM). For time series collections, the only native mechanism to control data retention is the AOSS data lifecycle policy, which sets a `MinIndexRetention` period between 24 hours and 3,650 days. Without a lifecycle policy, time series data accumulates indefinitely, increasing storage costs and OCU consumption. Use the [`aoss:BatchGetEffectiveLifecyclePolicy`](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html) API to audit the effective policy applied to each collection.

Best Practices:

- Configure an AOSS data lifecycle policy with a `MinIndexRetention` value that matches the business retention requirement for each time series collection. ([AOSS data lifecycle policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- Use the `aoss:BatchGetEffectiveLifecyclePolicy` API to verify the effective lifecycle policy on each collection, confirming that the intended policy is applied. ([AOSS lifecycle API](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- Manage lifecycle policies via IaC so that retention settings are version-controlled and auditable. ([AWS CloudFormation AOSS resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-collection.html))
- For search and vector search collections, where native lifecycle policies are not supported, implement index deletion via EventBridge scheduled rules and Lambda. ([EventBridge scheduled rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html))

Improvement Plan:

- If no lifecycle policy exists on a time series collection, create one with a `MinIndexRetention` value aligned to the data retention requirement. ([AOSS data lifecycle policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- If lifecycle policies are managed via the console, migrate them to IaC using `AWS::OpenSearchServerless::LifecyclePolicy` or equivalent Terraform resources. ([AWS CloudFormation AOSS resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-collection.html))
- Run `aoss:BatchGetEffectiveLifecyclePolicy` against all time series collections and document the results as a baseline for ongoing compliance checks. ([AOSS lifecycle API](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))

Risk Level: High

---

### RQ4: Infrastructure as Code

AOSS collections, network policies, encryption policies, and data access policies created through the AWS console cannot be reliably reproduced, diffed, or audited. IaC management using CloudFormation resource types `AWS::OpenSearchServerless::Collection`, `AWS::OpenSearchServerless::SecurityPolicy`, and `AWS::OpenSearchServerless::AccessPolicy` provides a version-controlled, reviewable record of all AOSS configuration.

Best Practices:

- Manage all AOSS collections using `AWS::OpenSearchServerless::Collection` in CloudFormation or an equivalent IaC tool. ([CloudFormation AOSS Collection](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-collection.html))
- Manage network policies and encryption policies using `AWS::OpenSearchServerless::SecurityPolicy`. ([CloudFormation AOSS SecurityPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-securitypolicy.html))
- Manage data access policies using `AWS::OpenSearchServerless::AccessPolicy` so that principal-to-index permission grants are version-controlled. ([CloudFormation AOSS AccessPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-accesspolicy.html))
- Enforce IaC-only resource creation through AWS Config rules or Service Control Policies (SCPs) that deny console-based creation of AOSS resources in production accounts. ([AWS Config managed rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html))

Improvement Plan:

- If collections are console-managed, import existing resources into IaC state using CloudFormation import or Terraform import, then enforce IaC-only changes going forward. ([CloudFormation resource import](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/resource-import.html))
- If data access policies are managed ad hoc, consolidate them into a single IaC-managed policy per collection and remove manually created policies. ([AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))
- Add AOSS resource creation to the CI/CD pipeline so that all changes go through code review before deployment. ([AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html))

Risk Level: Medium

---

### RQ5: CloudTrail Configuration

CloudTrail logs AOSS management events (collection creation, policy changes, deletion) by default. Data events, which capture indexing and search operations against collection endpoints, are not logged by default and require explicit configuration. For workloads subject to audit requirements, the absence of data event logging creates a gap in the audit trail.

Best Practices:

- Verify that a CloudTrail trail is active in each AWS region where AOSS collections are deployed. ([CloudTrail AOSS logging](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/logging-using-cloudtrail.html))
- For collections where an audit trail of data operations is required, explicitly configure CloudTrail data events for the collection endpoints. ([CloudTrail data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html))
- Store CloudTrail logs in an S3 bucket with Object Lock enabled to prevent tampering, particularly for regulated workloads. ([CloudTrail log file integrity](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html))
- Use CloudTrail Lake or Athena queries on CloudTrail S3 logs to audit which principals performed data operations on each collection. ([CloudTrail Lake](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html))

Improvement Plan:

- If no CloudTrail trail is active in a region with AOSS collections, create a trail covering that region. ([CloudTrail AOSS logging](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/logging-using-cloudtrail.html))
- If data events are not configured for collections with audit requirements, add the collection endpoint ARNs to the trail's data event selectors. ([CloudTrail data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html))
- If CloudTrail logs are not retained for the required audit period, configure an S3 lifecycle policy on the log bucket to match the retention requirement. ([S3 lifecycle policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html))

Risk Level: Medium

---

### RQ6: Runbooks

Operational incidents on AOSS follow patterns that differ from provisioned OpenSearch Service. OCU limit increases require a Service Quotas request with lead time. Collection deletion is irreversible and cannot be undone via snapshot restore to a new collection. Data access policy misconfigurations produce HTTP 403 errors that are not always immediately distinguishable from network policy issues. Without documented runbooks for these scenarios, incident response time increases.

Best Practices:

- Document a runbook for OCU limit increase requests, including the Service Quotas console path, the required justification fields, and the expected approval lead time. ([Service Quotas](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html))
- Document a runbook for collection deletion recovery, covering the 14-day snapshot window, index-level restore procedures, and the fallback to source data re-ingestion when the snapshot window has elapsed. ([AOSS overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html))
- Document a runbook for data access policy misconfiguration, including how to identify the affected principal, how to update the policy, and how to verify that access is restored. ([AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))
- Store runbooks in a location accessible during an incident, such as an internal wiki or an S3 bucket with public-read access within the organization's network. ([AWS Systems Manager OpsCenter](https://docs.aws.amazon.com/systems-manager/latest/userguide/OpsCenter.html))

Improvement Plan:

- If no runbooks exist, create them for the three highest-frequency incident types: OCU limit exhaustion, accidental collection deletion, and data access policy misconfiguration. ([AOSS overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html))
- Conduct a tabletop exercise for each runbook before going to production to verify that the documented steps are accurate and complete. ([AWS Well-Architected operational readiness](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/ops_ready_to_support.html))
- Review and update runbooks after each incident to incorporate lessons learned. ([AWS Well-Architected operational excellence](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html))

Risk Level: Medium

---

### RQ7: Embedding Model Version Consistency

Mismatched embedding model versions between ingestion and query produce degraded recall without error signals. AOSS does not validate embedding dimensionality consistency at the API layer, so queries succeed with HTTP 200 while returning semantically incorrect results. Vector search collections store embeddings generated by a specific model version. If the model version used at query time differs from the version used during ingestion, the query vector and stored vectors occupy different positions in the embedding space.

Best Practices:

- Pin the embedding model version explicitly in both the ingestion pipeline and the query pipeline configuration. ([AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html))
- Deploy model version changes to both the ingestion pipeline and the query pipeline in the same deployment event to prevent a window where the two pipelines use different versions. ([AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html))
- Record the embedding model version as a metadata field on each indexed document so that the version used to generate stored vectors is auditable. ([AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))
- When upgrading the embedding model, re-embed and re-index the full corpus before switching the query pipeline to the new model version. ([AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html))

Improvement Plan:

- If the ingestion and query pipelines reference different model versions, halt query traffic to the affected collection, re-embed the corpus with the target model version, and redeploy both pipelines simultaneously. ([AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html))
- If model version is not recorded as index metadata, add a `model_version` field to the index mapping and backfill it during the next re-indexing cycle. ([AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))
- Implement a pre-deployment check in the CI/CD pipeline that compares the model version in the ingestion configuration against the model version in the query configuration and fails the deployment if they differ. ([AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html))

Risk Level: High

---

### RQ8: Migration Readiness Assessment

Moving from Amazon OpenSearch Service (provisioned) or self-managed Elasticsearch to AOSS requires resolving several incompatibilities before cutover. The critical gaps are:

- ISM policies have no equivalent in AOSS and must be replaced with native data lifecycle policies for time series collections or EventBridge/Lambda for other collection types.
- Fine-grained access control (FGAC) internal users and role mappings must be rewritten as AOSS data access policies.
- Provisioned snapshots cannot be restored to AOSS collections.
- Sharding settings in index templates are silently ignored by AOSS.
- Collection type is immutable after creation.
- Custom dictionary packages (synonyms, stop words) are not supported in AOSS; file-based synonym lists must be converted to inline synonym arrays in the index mapping.

Best Practices:

- Replace ISM policies with AOSS native data lifecycle policies for time series collections, setting `MinIndexRetention` to match the existing ISM retention period. For search and vector search collections, implement equivalent lifecycle logic using EventBridge and Lambda. ([AOSS data lifecycle policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- Rewrite FGAC role mappings as AOSS data access policies, granting only the minimum required index-level permissions to each principal. ([AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))
- Re-ingest data from the source system (S3, Kinesis, or Kafka) rather than attempting to restore provisioned snapshots to AOSS; provisioned snapshots cannot be restored to AOSS collections. ([OpenSearch Ingestion pipelines](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/creating-opensearch-service-pipeline.html))
- Remove shard count and replica count settings from index templates before migration; AOSS ignores these settings silently, which can mask configuration errors. ([AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))
- Select the collection type (Search, Time Series, or Vector Search) before creation; the type cannot be changed after the collection is created. ([AOSS overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html))
- Convert file-based synonym dictionaries to inline synonym arrays in the index mapping analyzer configuration; AOSS does not support the custom packages feature available in provisioned OpenSearch Service. ([AOSS custom packages limitation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/custom-packages.html))

Improvement Plan:

- Conduct a pre-migration audit that inventories all ISM policies, FGAC role mappings, custom packages, and index templates in the source cluster, then maps each to its AOSS equivalent or documents the gap. ([AOSS data lifecycle policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- Build and test the AOSS data access policies in a non-production collection before cutover, verifying that each application principal can perform its required operations. ([AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))
- Run a parallel ingestion test using OpenSearch Ingestion pipelines to validate that the source data loads correctly into the target AOSS collection before decommissioning the source cluster. ([OpenSearch Ingestion pipelines](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/creating-opensearch-service-pipeline.html))
- Validate synonym behavior after converting file-based dictionaries to inline arrays by running a representative set of synonym-dependent queries against the AOSS collection. ([AOSS custom packages limitation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/custom-packages.html))

Risk Level: Medium

---

### RQ9: Chunking Strategy for RAG Corpus

Documents indexed into vector search collections for RAG pipelines require a defined, version-controlled chunking strategy. Chunk size, overlap, and metadata fields must be applied consistently across all ingestion runs. Inconsistent chunking produces vectors of different semantic granularity in the same index, degrading retrieval quality without any error signal from AOSS.

Best Practices:

- Define chunk size, overlap, and metadata fields in a version-controlled configuration file before the first ingestion run. Apply the same configuration to all subsequent runs. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Store the chunking configuration version as an index metadata field so you can identify which configuration produced each document in the corpus. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Treat a chunking configuration change as a breaking change: create a new index with the updated configuration, re-ingest the full corpus, validate recall, then cut over. [AWS Well-Architected Generative AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html)

Improvement Plan:

- Audit the current ingestion pipeline for a documented chunking configuration. If none exists, define one and add it to version control before the next ingestion run. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Add a pre-ingestion validation step that reads the chunking configuration from version control and fails the pipeline if the configuration has changed without a corresponding index version bump. [AWS Well-Architected Generative AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html)

Risk Level: High

---

### RQ10: Corpus Freshness

A RAG corpus that contains stale documents produces responses grounded in outdated information. Confirm whether the workload defines how frequently source documents are re-ingested, how stale documents are identified and removed, and whether the corpus version is tracked.

Best Practices:

- Define a corpus freshness policy that specifies the maximum acceptable age of indexed documents and the re-ingestion frequency. [AOSS data lifecycle policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)
- Track the corpus version as an index alias or a metadata field so you can identify when the corpus was last fully refreshed. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Use AOSS data lifecycle policies to automatically remove documents older than the freshness window from time series collections. [AOSS data lifecycle policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)

Improvement Plan:

- If no freshness policy exists, define one in collaboration with the application owner and document it in the collection runbook. [AOSS data lifecycle policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)
- Implement a scheduled re-ingestion pipeline that reads from the source system, identifies documents updated since the last run, and re-indexes them into AOSS. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)

Risk Level: Medium

---

### RQ11: Source Attribution Metadata

RAG responses must be traceable to source documents. Confirm whether retrieved documents include document ID, source URI, ingestion timestamp, and chunk index as AOSS index fields. Without these fields, you cannot trace a generated response back to the source document that grounded it.

Best Practices:

- Index document ID, source URI, ingestion timestamp, and chunk index as explicit fields in every AOSS document in a vector search collection. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Include these metadata fields in the `_source` returned by search queries so the application can attach source attribution to generated responses. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Use the source URI field as a deduplication key during re-ingestion to identify and update stale documents. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)

Improvement Plan:

- Audit the current index mapping for the presence of document ID, source URI, ingestion timestamp, and chunk index fields. Add any missing fields to the mapping and backfill them during the next re-ingestion run. [AOSS indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html)
- Update the application layer to include source attribution metadata in every RAG response so users can verify the grounding documents. [AWS Well-Architected Generative AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html)

Risk Level: Medium

---

## Anti-Patterns

- Using AOSS for transactional workloads that require ACID guarantees. AOSS is an eventually consistent search engine; it does not provide transaction isolation, rollback, or atomic multi-document writes. ([AOSS overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html))
- Managing AOSS collections, network policies, encryption policies, and data access policies through the AWS console without IaC. Console-created resources cannot be diffed, reviewed, or reliably reproduced across environments. ([CloudFormation AOSS Collection](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-collection.html))
- Granting the same IAM identity both collection management permissions (control plane) and data access policy permissions (data plane). A single identity with both collection management and data access permissions violates least privilege and creates a path for privilege escalation. ([AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))
- Monitoring only OCU metrics without tracking error rates and latency. A collection can operate within OCU limits while returning elevated HTTP 4xx or 5xx rates; `SearchRequestErrors` and `IngestionRequestErrors` are required to detect these failures. ([AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- Migrating to AOSS without testing ISM replacement strategies in a non-production environment first. ISM policies, FGAC role mappings, and custom dictionary packages all require AOSS-specific replacements; discovering gaps after cutover requires rollback or re-ingestion. ([AOSS data lifecycle policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
