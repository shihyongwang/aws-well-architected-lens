# Operational Excellence

Amazon OpenSearch Serverless (AOSS) removes cluster topology management entirely, shifting operational responsibility to capacity and health observability. Instead of managing nodes, shards, and cluster health, operators monitor `SearchOCU` and `IndexingOCU` consumption against account-level limits and track error rates at the collection level.

## Scope

This pillar covers nine sub-domains: capacity observability, health observability, data lifecycle management, infrastructure as code, audit trail configuration, runbook readiness, OpenSearch Ingestion pipeline observability, migration readiness, and vector operations consistency. Each sub-domain maps to at least one review question below.

Vector search collections introduce three additional sub-domains: chunking strategy, corpus freshness, and source attribution metadata. These sub-domains apply to all collection types used in retrieval-augmented generation (RAG) pipelines.

## Design Principles

- Monitor OCU capacity using `SearchOCU` and `IndexingOCU` in the `AWS/AOSS` CloudWatch namespace. There are no node or cluster health metrics.
- Monitor collection health using `SearchRequestErrors`, `IngestionRequestErrors`, and HTTP 4xx/5xx metrics. Error rates indicate operational failures that are distinct from capacity exhaustion and require different remediation paths.
- Manage data lifecycle for time series collections using AOSS native data lifecycle policies (24 hours to 3,650 days). AOSS does not support Index State Management (ISM).
- Automate all AOSS resource creation through infrastructure as code (IaC). Resources created through the AWS Management Console cannot be version-controlled, peer-reviewed, or reliably reproduced.
- Verify that an AWS CloudTrail trail is active in each AWS Region where AOSS collections are deployed. Management events are logged by default. Data events require explicit configuration through Advanced Event Selectors.
- Define runbooks for OCU limit increases, collection deletion recovery, and data access policy misconfiguration before production deployment.
- For vector search collections, pin the embedding model version in both the ingestion pipeline and the query pipeline. Deploy version changes to both pipelines simultaneously to prevent embedding space mismatch, which produces degraded recall. AOSS produces no error signals for this condition.

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless |
|---|---|---|
| Cluster health monitoring | Track ClusterStatus.red/yellow, JVMMemoryPressure, and node-level metrics via CloudWatch | Monitor `SearchOCU` and `IndexingOCU` in the `AWS/AOSS` namespace; no node or cluster health metrics exist ([AOSS CloudWatch metrics](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html)) |
| Index lifecycle management | ISM policies are natively supported and configurable per index | ISM is not supported. For time series collections, use AOSS native data lifecycle policies (`MinIndexRetention`, 24h to 3,650d). For search and vector search collections, manage lifecycle via EventBridge and Lambda. ([AOSS data lifecycle policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html)) |
| Deployment topology | Operator configures instance types, AZ count, dedicated master nodes, UltraWarm/Cold tiers | No topology to configure; AWS manages all infrastructure automatically ([AOSS overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)) |

## Review Questions

### AOSSOPS01: OCU Capacity Monitoring

AOSS scales OCUs automatically, but each AWS account has a configurable maximum: 10 OCUs each for indexing and search by default, with an absolute service limit of 1,700 OCUs each. When `SearchOCU` or `IndexingOCU` reaches the configured account-level maximum, AOSS returns HTTP 429 responses until OCU demand decreases or the maximum is increased. CloudWatch alarms on these metrics are required for advance warning before throttling begins.

`SearchOCU` and `IndexingOCU` are account-level aggregate metrics. They do not identify which collection is consuming OCUs. When an alarm fires, use per-collection `SearchRequestLatency` and `IngestionRequestLatency` metrics to determine which collection is driving consumption before adjusting the account-level maximum.

**Best Practices**

- Create separate CloudWatch alarms on `SearchOCU` and `IndexingOCU` in the `AWS/AOSS` namespace. The two OCU pools scale independently and can approach their limits at different rates. Set each alarm threshold at 80% of the configured account-level maximum, with a 5-minute evaluation period and three consecutive datapoints before the alarm state changes. ([Monitoring Amazon OpenSearch Serverless with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- Review the current account-level OCU maximum in the AWS Service Quotas console and submit an increase request before production workloads approach the limit. Quota increase requests for AOSS are not instantaneous. Submit them at least two weeks before an anticipated growth event. ([Amazon OpenSearch Serverless scaling](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html))
- Create a CloudWatch dashboard that plots `SearchOCU` and `IndexingOCU` alongside the configured maximum to support capacity planning and on-call triage. ([Amazon CloudWatch dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html))

**Improvement Plan**

- If no alarms exist, create CloudWatch alarms on `SearchOCU` and `IndexingOCU` with a threshold at 80% of the configured maximum and route alarm notifications to an Amazon SNS topic. ([Monitoring Amazon OpenSearch Serverless with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- If the account-level maximum is at the default of 10 OCUs and production workloads are growing, submit a Service Quotas increase request before the limit is reached. ([Requesting a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html))
- If OCU consumption is consistently near the maximum across multiple collections, evaluate whether separating workloads into distinct collections would distribute OCU demand. (See AOSSPERF06.)

Risk Level: High

---

### AOSSOPS02: Collection Health Monitoring

OCU metrics measure capacity consumption, not request success. A collection can operate well within OCU limits while returning elevated error rates due to malformed queries, data access policy misconfigurations, or ingestion schema violations. `SearchRequestErrors`, `IngestionRequestErrors`, and HTTP 4xx/5xx metrics in the `AWS/AOSS` namespace capture these failure modes independently of capacity.

**Best Practices**

- Create CloudWatch alarms on `SearchRequestErrors` and `IngestionRequestErrors` in the `AWS/AOSS` namespace to detect operational failures that are distinct from capacity exhaustion. ([Monitoring Amazon OpenSearch Serverless with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- Monitor HTTP 4xx rates to detect data access policy misconfigurations and malformed client requests. An elevated 4xx rate with stable OCU consumption indicates an authorization or request format problem, not a capacity problem. ([Monitoring Amazon OpenSearch Serverless with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- Monitor HTTP 5xx rates to detect service-side errors. A 5xx spike that resolves within two minutes is a transient OCU scaling event. A 5xx rate that persists beyond five minutes warrants investigation and requires an AWS Support case. ([Monitoring Amazon OpenSearch Serverless with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- Set alarm thresholds based on a 7-day measured baseline error rate rather than a fixed absolute value to reduce false positives during normal traffic variation. ([Creating a CloudWatch alarm based on a static threshold](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html))

**Improvement Plan**

- If no alarms exist on error metrics, create CloudWatch alarms on `SearchRequestErrors` and `IngestionRequestErrors` with thresholds derived from a 7-day baseline. ([Monitoring Amazon OpenSearch Serverless with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- If HTTP 4xx rates are elevated, use `aoss:ListAccessPolicies` to review the data access policies for affected collections and confirm that application principals have the correct index-level permissions. ([Data access control for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))
- If HTTP 5xx rates are elevated and persistent, check whether the ingestion pipeline uses a buffer (Amazon Kinesis Data Streams, Amazon SQS, or Amazon MSK) that preserves all documents during retries. ([Amazon OpenSearch Serverless ingestion](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))

Risk Level: Medium

---

### AOSSOPS03: Data Lifecycle Policies for Time Series Collections

AOSS does not support Index State Management (ISM). For time series collections, the only native mechanism to control data retention is the AOSS data lifecycle policy, which sets a `MinIndexRetention` period between 24 hours and 3,650 days. Time series data accumulates indefinitely when no lifecycle policy is configured, increasing storage costs and OCU consumption. Data deleted by a lifecycle policy is permanent and cannot be recovered. Test the retention period in a non-production collection before applying it to production.

**Best Practices**

- Configure an AOSS data lifecycle policy with a `MinIndexRetention` value that matches the business retention requirement for each time series collection. Review the retention period with data owners before setting it. A period that is too short causes irreversible data loss. ([Setting a data lifecycle policy for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- Use the `aoss:BatchGetEffectiveLifecyclePolicy` API to verify the effective lifecycle policy applied to each collection and confirm that the intended policy is active. ([Setting a data lifecycle policy for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- Manage lifecycle policies using the `AWS::OpenSearchServerless::LifecyclePolicy` CloudFormation resource type so that retention settings are version-controlled and auditable. ([AWS::OpenSearchServerless::LifecyclePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-lifecyclepolicy.html))
- For search and vector search collections, where native lifecycle policies are not supported, implement index deletion using Amazon EventBridge Scheduler rules and an AWS Lambda function that calls the OpenSearch `DELETE /<index>` API. ([Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html))

**Improvement Plan**

- If no lifecycle policy exists on a time series collection, first test a policy in a non-production collection to confirm the deletion behavior matches the intended retention period, then create the policy on the production collection. ([Setting a data lifecycle policy for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- If lifecycle policies are managed through the console, migrate them to IaC using the `AWS::OpenSearchServerless::LifecyclePolicy` CloudFormation resource type or the equivalent Terraform resource. ([AWS::OpenSearchServerless::LifecyclePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-lifecyclepolicy.html))
- Run `aoss:BatchGetEffectiveLifecyclePolicy` against all time series collections and document the results as a baseline for ongoing compliance checks. ([Setting a data lifecycle policy for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))

Risk Level: High

---

### AOSSOPS04: Infrastructure as Code

AOSS collections, network policies, encryption policies, and data access policies created through the AWS Management Console cannot be reliably reproduced, diffed, or audited. Managing these resources with CloudFormation resource types `AWS::OpenSearchServerless::Collection`, `AWS::OpenSearchServerless::SecurityPolicy`, and `AWS::OpenSearchServerless::AccessPolicy` provides a version-controlled, reviewable record of all AOSS configuration.

There is no AWS Config managed rule that detects console-created AOSS resources. Enforce IaC-only creation using an AWS Organizations Service Control Policy (SCP) that denies `aoss:CreateCollection` when the request does not originate from the designated CI/CD pipeline role.

**Best Practices**

- Manage all AOSS collections using `AWS::OpenSearchServerless::Collection` in CloudFormation or an equivalent IaC tool. ([AWS::OpenSearchServerless::Collection](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-collection.html))
- Manage network policies and encryption policies using `AWS::OpenSearchServerless::SecurityPolicy`. ([AWS::OpenSearchServerless::SecurityPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-securitypolicy.html))
- Manage data access policies using `AWS::OpenSearchServerless::AccessPolicy` so that principal-to-index permission grants are version-controlled and peer-reviewed before deployment. ([AWS::OpenSearchServerless::AccessPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-accesspolicy.html))
- Apply an SCP that denies `aoss:CreateCollection`, `aoss:DeleteCollection`, and `aoss:CreateSecurityPolicy` for all principals except the designated IaC deployment role in production accounts. ([AWS Organizations SCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html))

**Improvement Plan**

- If collections are console-managed, import existing resources into IaC state using CloudFormation resource import, then enforce IaC-only changes going forward. ([Importing existing resources into a CloudFormation stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/resource-import.html))
- If data access policies are managed ad hoc, consolidate them into a single IaC-managed `AWS::OpenSearchServerless::AccessPolicy` per collection and remove manually created policies. ([Data access control for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))
- Route all AOSS resource changes through a CI/CD pipeline with code review so that policy changes are reviewed before they reach production. ([AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html))

Risk Level: Medium

---

### AOSSOPS05: CloudTrail Configuration

CloudTrail logs AOSS management events (collection creation, policy changes, deletion) by default when a trail is active in the Region. Data events, which capture indexing and search operations against collection endpoints, are not logged by default. Configuring data events for AOSS requires Advanced Event Selectors. Unlike Amazon S3, there is no single-toggle option to enable all AOSS data events. You must specify each collection endpoint ARN explicitly in the Advanced Event Selector configuration.

**Best Practices**

- Verify that a CloudTrail trail is active in each AWS Region where AOSS collections are deployed and confirm that `aoss.amazonaws.com` management events appear in the CloudTrail event history. ([Logging Amazon OpenSearch Serverless API calls using AWS CloudTrail](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/logging-using-cloudtrail.html))
- For collections where an audit trail of data operations is required, configure CloudTrail data events for each collection endpoint ARN using Advanced Event Selectors. ([Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html))
- Store CloudTrail logs in an Amazon S3 bucket with S3 Object Lock enabled and CloudTrail log file validation turned on to prevent tampering, particularly for regulated workloads. ([Validating CloudTrail log file integrity](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html))
- Use AWS CloudTrail Lake or Amazon Athena queries on CloudTrail S3 logs to audit which principals performed data operations on each collection. ([AWS CloudTrail Lake](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html))

**Improvement Plan**

- If no CloudTrail trail is active in a Region with AOSS collections, create a multi-Region trail and verify that `aoss.amazonaws.com` events appear in the event history. ([Logging Amazon OpenSearch Serverless API calls using AWS CloudTrail](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/logging-using-cloudtrail.html))
- If data events are required, add the collection endpoint ARNs to the trail using Advanced Event Selectors with `eventSource = aoss.amazonaws.com`. ([Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html))
- If CloudTrail logs are not retained for the required audit period, configure an S3 Lifecycle policy on the log bucket with a retention period that meets the compliance requirement. ([Managing your storage lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html))

Risk Level: Medium

---

### AOSSOPS06: Runbooks

Operational incidents on AOSS follow patterns that differ from provisioned OpenSearch Service. OCU limit increases require an AWS Service Quotas request and are not instantaneous. Collection deletion is irreversible and cannot be undone through snapshot restore to a new collection. Data access policy misconfigurations produce HTTP 403 errors that are not always immediately distinguishable from network policy issues. Documented runbooks prevent incident response from depending on individual knowledge rather than a repeatable process.

Store runbooks in a location that is accessible during an incident and does not depend on the AOSS collection being operational. An internal wiki, an AWS Systems Manager OpsCenter OpsItem template, or a version-controlled document repository are suitable options.

**Best Practices**

- Document a runbook for OCU limit increase requests that includes the Service Quotas console path, the required justification fields, and the expected approval lead time. ([Requesting a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html))
- Document a runbook for collection deletion recovery that covers the 14-day snapshot window, index-level restore procedures, and the fallback to source data re-ingestion when the snapshot window has elapsed. (See AOSSREL03 and AOSSREL04.) ([Amazon OpenSearch Serverless overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html))
- Document a runbook for data access policy misconfiguration that explains how to identify the affected principal using CloudTrail, how to update the policy using `aoss:UpdateAccessPolicy`, and how to verify that access is restored. ([Data access control for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))

**Improvement Plan**

- If no runbooks exist, create them for the three highest-frequency incident types: OCU limit exhaustion, accidental collection deletion, and data access policy misconfiguration. ([Operational readiness and change management](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/ops_ready_to_support.html))
- Conduct a tabletop exercise for each runbook before production deployment to verify that the documented steps are accurate and complete. ([Operational readiness and change management](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/ops_ready_to_support.html))
- Review and update runbooks after each incident to incorporate lessons learned. ([Learn from all operational events and failures](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/learn-from-all-operational-events-and-failures.html))

Risk Level: Medium

---

### AOSSOPS07: Embedding Model Version Consistency

Mismatched embedding model versions between ingestion and query produce degraded recall. AOSS produces no error signals for this condition. AOSS does not validate embedding dimensionality consistency at the API layer, so queries succeed with HTTP 200 while returning semantically incorrect results. Vector search collections store embeddings generated by a specific model version. If the model version used at query time differs from the version used during ingestion, the query vector and stored vectors occupy different positions in the embedding space.

**Best Practices**

- Pin the embedding model version explicitly in both the ingestion pipeline and the query pipeline configuration. Store the version identifier as a parameter in your IaC template so that version changes require a deliberate update. ([Amazon OpenSearch Serverless vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html))
- Deploy model version changes to both the ingestion pipeline and the query pipeline in the same deployment event to prevent a window where the two pipelines use different versions. ([Amazon OpenSearch Serverless vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html))
- Record the embedding model name and version as a metadata field (for example, `embedding_model_version`) on each indexed document so that the version used to generate stored vectors is auditable. ([Indexing data in Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))
- When upgrading the embedding model, create a new index, re-embed and re-index the full corpus into that index, validate recall against your evaluation dataset, then use an index alias to atomically cut over the query pipeline. Do not index new-model embeddings into an index created for a different model. ([Amazon OpenSearch Serverless vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html))

**Improvement Plan**

- If the ingestion and query pipelines reference different model versions, create a new index with the target model's dimension, re-embed the corpus, validate recall, then cut over the index alias. Use an alias to make the cutover atomic so queries are not interrupted during the migration. ([Amazon OpenSearch Serverless vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html))
- If model version is not recorded as index metadata, add a `embedding_model_version` field to the index mapping and backfill it during the next re-indexing cycle. ([Indexing data in Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))
- Add a pre-deployment gate to the CI/CD pipeline that reads the model version from the ingestion configuration and the query service configuration and fails the deployment if they do not match. ([AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html))

Risk Level: High

---

### AOSSOPS08: Migration Readiness Assessment

Moving from Amazon OpenSearch Service (provisioned) or self-managed Elasticsearch to AOSS requires resolving several incompatibilities before cutover. The following gaps do not produce errors at migration time but cause silent failures or require full re-ingestion to correct if discovered after cutover:

- ISM policies have no direct equivalent in AOSS and must be replaced with native data lifecycle policies for time series collections, or with Amazon EventBridge and AWS Lambda for other collection types.
- Fine-grained access control (FGAC) internal users and role mappings must be rewritten as AOSS data access policies before any traffic is routed to the new collection.
- Provisioned domain snapshots cannot be restored to AOSS collections. Data must be re-ingested from the source system.
- `number_of_shards` and `number_of_replicas` settings in index templates are silently ignored by AOSS.
- Collection type is immutable after creation. Selecting the wrong type requires deleting the collection and re-ingesting all data.
- Custom dictionary packages (synonyms, stop words, language analyzer dictionaries) are not supported in AOSS. File-based synonym paths must be converted to inline synonym arrays in the index mapping analyzer configuration.
- Amazon OpenSearch Ingestion (OSIS) pipelines require the target AOSS collection to be accessible through a VPC endpoint. Public-endpoint collections cannot be used as an OSIS sink.

**Best Practices**

- Replace ISM policies with AOSS native data lifecycle policies for time series collections, setting `MinIndexRetention` to match the existing ISM retention period. For search and vector search collections, implement equivalent lifecycle logic using Amazon EventBridge Scheduler and AWS Lambda. ([Setting a data lifecycle policy for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- Rewrite FGAC role mappings as AOSS data access policies, granting only the minimum required index-level permissions to each principal. ([Data access control for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))
- Re-ingest data from the source system (Amazon S3, Amazon Kinesis, or Apache Kafka) using an Amazon OpenSearch Ingestion pipeline rather than attempting to restore provisioned snapshots. ([Amazon OpenSearch Ingestion](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/creating-opensearch-service-pipeline.html))
- Remove `number_of_shards` and `number_of_replicas` from all index templates before migration. AOSS ignores these settings silently, which can mask configuration errors in the migrated templates. ([Indexing data in Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))
- Confirm the collection type (Search, Time Series, or Vector Search) matches the primary access pattern before creating the collection. The type cannot be changed after creation. ([Amazon OpenSearch Serverless overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html))
- Convert all file-based synonym dictionaries to inline synonym arrays in the index mapping analyzer configuration and validate synonym behavior against representative queries before cutover. ([Custom packages for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/custom-packages.html))

**Improvement Plan**

- Conduct a pre-migration audit that inventories all ISM policies, FGAC role mappings, custom packages, and index templates in the source cluster and maps each to its AOSS equivalent or documents the gap requiring manual remediation. ([Setting a data lifecycle policy for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- Build and test AOSS data access policies in a non-production collection before cutover, verifying that each application principal can perform its required operations. ([Data access control for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))
- Run a parallel ingestion test using an Amazon OpenSearch Ingestion pipeline to validate that source data loads correctly into the target AOSS collection before decommissioning the source cluster. Confirm the target collection is VPC-accessible before configuring the OSIS pipeline. ([Amazon OpenSearch Ingestion](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/creating-opensearch-service-pipeline.html))

Risk Level: Medium

---

### AOSSOPS09: Chunking Strategy for RAG Corpus

Documents indexed into vector search collections for RAG pipelines require a defined, version-controlled chunking strategy. Chunk size, overlap, and metadata fields must be applied consistently across all ingestion runs. Inconsistent chunking produces vectors of different semantic granularity in the same index, degrading retrieval quality. AOSS produces no error signal when this happens.

**Best Practices**

- Define chunk size, overlap, and metadata fields in a version-controlled configuration file before the first ingestion run and apply the same configuration to all subsequent runs. ([Amazon OpenSearch Serverless vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html))
- Store the chunking configuration version as an explicit index field (for example, `chunk_config_version`) on each indexed document so you can identify which configuration produced each chunk in the corpus. ([Indexing data in Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))
- Treat a chunking configuration change as a breaking change. Create a new index with the updated configuration, re-ingest the full corpus, validate recall against your evaluation dataset, then use an index alias to cut over. ([AWS Well-Architected Generative AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html))

**Improvement Plan**

- Audit the current ingestion pipeline for a documented chunking configuration. If none exists, define one, commit it to version control, and apply it before the next ingestion run. ([Amazon OpenSearch Serverless vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html))
- Add a pre-ingestion validation step that reads the chunking configuration version from version control and fails the pipeline if the configuration has changed and no corresponding new index and alias cutover plan exists. ([AWS Well-Architected Generative AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html))

Risk Level: High

---

### AOSSOPS10: Corpus Freshness

A RAG corpus that contains stale documents produces responses grounded in outdated information. Confirm whether the workload defines how frequently source documents are re-ingested, how stale documents are identified and removed, and whether the corpus state is tracked.

**Best Practices**

- Define a corpus freshness policy that specifies the maximum acceptable age of indexed documents and the re-ingestion frequency. Agree on the policy with the application owner and document it in the collection runbook. ([Setting a data lifecycle policy for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- Track the corpus state using a `last_ingested_at` timestamp metadata field on each document and a `corpus_refreshed_at` index-level metadata field. These fields let you determine when the corpus was last updated from the index itself. ([Indexing data in Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))
- For time series collections, use AOSS native data lifecycle policies to automatically remove documents older than the freshness window. ([Setting a data lifecycle policy for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))

**Improvement Plan**

- If no freshness policy exists, define one in collaboration with the application owner and document it in the collection runbook before production deployment. ([Setting a data lifecycle policy for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
- Implement a scheduled re-ingestion pipeline that reads from the source system, identifies documents updated since the last run using a change timestamp or event stream, and re-indexes them into AOSS. Use the source URI as the deduplication key to identify documents that need updating. ([Indexing data in Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))

Risk Level: Medium

---

### AOSSOPS11: Source Attribution Metadata

RAG responses must be traceable to source documents. Confirm whether retrieved documents include document ID, source URI, ingestion timestamp, and chunk index as explicit AOSS index fields. These fields are required to trace a generated response back to its source document.

Note that AOSS does not support native upsert semantics. Updating an existing document by source URI during re-ingestion requires a search-then-delete-then-index pattern or an `_update_by_query` operation. At scale, `_update_by_query` is resource-intensive. Plan for this in the ingestion pipeline design.

**Best Practices**

- Define `doc_id`, `source_uri`, `ingested_at`, and `chunk_index` as explicit keyword or date fields in the index mapping for every vector search collection used in a RAG pipeline. ([Indexing data in Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))
- Return these metadata fields in the `_source` of search responses using the `_source_includes` parameter. This allows the application to attach source attribution to generated responses instead of retrieving the full document. ([Amazon OpenSearch Serverless vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html))
- Use `source_uri` as the deduplication key during re-ingestion. Query for documents with matching `source_uri`, delete them, then index the updated version. ([Indexing data in Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))

**Improvement Plan**

- Audit the current index mapping for `doc_id`, `source_uri`, `ingested_at`, and `chunk_index` fields. Add any missing fields to the mapping and backfill them during the next re-ingestion run. ([Indexing data in Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html))
- Update the application layer to include source attribution metadata in every RAG response so users can verify the grounding documents. ([AWS Well-Architected Generative AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html))

Risk Level: Medium

---

## Anti-Patterns

- **Using AOSS for transactional workloads that require ACID guarantees.** AOSS is an eventually consistent search engine. It does not provide transaction isolation, rollback, or atomic multi-document writes. Use a relational or document database for workloads that require ACID semantics. ([Amazon OpenSearch Serverless overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html))
- **Managing AOSS resources through the AWS Management Console instead of IaC.** Console-created collections, network policies, encryption policies, and data access policies cannot be diffed, peer-reviewed, or reliably reproduced across environments. Manage all AOSS resources using CloudFormation or an equivalent IaC tool. ([AWS::OpenSearchServerless::Collection](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-collection.html))
- **Granting the same IAM identity both collection management permissions and data access policy permissions.** A single identity with both control plane permissions (`aoss:DeleteCollection`) and data plane permissions (`aoss:WriteDocument`) creates a privilege escalation path where a compromised application credential can destroy the collection it writes to. Separate these roles. ([Data access control for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html))
- **Monitoring only OCU metrics and omitting error rate and latency tracking.** A collection can operate within OCU limits while returning elevated HTTP 4xx or 5xx rates due to policy misconfigurations or schema violations. `SearchRequestErrors` and `IngestionRequestErrors` are required to detect these failures independently of capacity metrics. ([Monitoring Amazon OpenSearch Serverless with Amazon CloudWatch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html))
- **Migrating to AOSS before testing ISM replacement strategies in a non-production environment.** ISM policies, FGAC role mappings, custom dictionary packages, and provisioned snapshot restore are all unsupported in AOSS. Discovering these gaps after cutover requires rollback or full re-ingestion. ([Setting a data lifecycle policy for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html))
