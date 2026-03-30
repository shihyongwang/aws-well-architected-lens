# Amazon OpenSearch Serverless Well-Architected Lens

Amazon OpenSearch Serverless (AOSS) is a serverless deployment option for Amazon OpenSearch Service that removes cluster management and scales compute automatically via OpenSearch Compute Units (OCUs). This lens applies the six pillars of the AWS Well-Architected Framework to AOSS-specific behaviors, constraints, and capabilities: OCU-based scaling, immutable collection types, IAM-based data access policies, automatic multi-AZ replication, and OCU-hour pricing with no Reserved Instance option. The primary audience is cloud architects, security engineers, reliability engineers, and cost engineers who operate AOSS workloads or are evaluating a migration from Amazon OpenSearch Service (provisioned) to AOSS.

## Pillars

| Pillar | File | Focus |
|--------|------|-------|
| Operational Excellence | [aoss-custom-lens-pillar-01-operational-excellence.md](aoss-custom-lens-pillar-01-operational-excellence.md) | OCU and health monitoring, data lifecycle, IaC, audit, runbooks, and migration readiness |
| Security | [aoss-custom-lens-pillar-02-security.md](aoss-custom-lens-pillar-02-security.md) | Encryption, network isolation, data access policies, IAM least privilege, and SAML |
| Reliability | [aoss-custom-lens-pillar-03-reliability.md](aoss-custom-lens-pillar-03-reliability.md) | Collection type selection, redundancy, backup/restore, retry logic, and ingestion resilience |
| Performance Efficiency | [aoss-custom-lens-pillar-04-performance-efficiency.md](aoss-custom-lens-pillar-04-performance-efficiency.md) | OCU sizing, index mapping design, k-NN tuning, query optimization, and cold start |
| Cost Optimization | [aoss-custom-lens-pillar-05-cost-optimization.md](aoss-custom-lens-pillar-05-cost-optimization.md) | OCU cost tracking, redundancy cost impact, Collection Groups, Savings Plans, and collection design |
| Sustainability | [aoss-custom-lens-pillar-06-sustainability.md](aoss-custom-lens-pillar-06-sustainability.md) | Query efficiency, data lifecycle, vector quantization, idle resources, and binary storage |

## Glossary

| Term | Definition |
|------|------------|
| AOSS | Amazon OpenSearch Serverless; a serverless deployment option for Amazon OpenSearch Service that removes cluster management and scales compute via OpenSearch Compute Units (OCUs). |
| OCU | OpenSearch Compute Unit; each OCU is a combination of 6 GiB of memory, corresponding vCPU, and data transfer to Amazon S3. The smallest billable unit is 0.5 OCU. The default account-level maximum is 10 OCUs for indexing and 10 OCUs for search, configurable up to 1,700 OCUs each. |
| Collection | The primary resource in AOSS; a logical grouping of one or more indexes that share a collection type, encryption policy, network policy, and data access policy. |
| Collection_Type | The immutable classification of a collection: Search (full-text and ad-hoc queries), Time Series (append-heavy time-ordered data), or Vector Search (embedding similarity workloads). Cannot be changed after creation. |
| Data_Access_Policy | An AOSS policy that grants IAM principals or SAML identities specific index-level permissions (for example, aoss:ReadDocument, aoss:WriteDocument) on named index patterns within a collection. |
| Network_Policy | An AOSS policy that controls whether a collection endpoint is reachable from the public internet (AllowFromPublic) or only from specified VPC endpoints (SourceVPCEs). Can be updated after collection creation. |
| Encryption_Policy | An AOSS policy that specifies whether a collection is encrypted with an AWS-owned KMS key (AWS_OWNED_KMS_KEY) or a customer-managed KMS key. Every collection is encrypted at rest by default. |
| VPC_Endpoint | An AWS interface endpoint that allows resources inside a VPC to reach the AOSS collection endpoint without traversing the public internet. |
| VPCE | Abbreviation for VPC Endpoint; used in AOSS network policy syntax as SourceVPCEs. |
| Index | A named data structure within an AOSS collection that stores documents and their field mappings. Multiple indexes can exist within a single collection. |
| k-NN | k-Nearest Neighbor; a vector similarity search algorithm used in AOSS Vector Search collections to find the k most similar vectors to a query vector. AOSS supports up to 16,000 dimensions. |
| Standby_Replicas | The Enable redundancy setting (API: StandbyReplicas) controls whether active standby replicas are maintained. Disabling redundancy reduces the OCU floor but lowers availability. |
| SAML | Security Assertion Markup Language; a federation protocol used in AOSS to authenticate human users to OpenSearch Dashboards via an external identity provider. Applies only to browser-based Dashboards access, not API operations. |
| CloudWatch | Amazon CloudWatch; the AWS monitoring service used to collect AOSS metrics (SearchOCU, IndexingOCU, SearchRequestLatency, IngestionRequestLatency, SearchRequestErrors, IngestionRequestErrors) in the AWS/AOSS namespace. |
| CloudTrail | AWS CloudTrail; the AWS audit logging service that records AOSS management API calls by default. Data events (indexing and search operations) require explicit configuration. |
| IAM | AWS Identity and Access Management; the service that controls which AWS principals can perform AOSS control plane actions (aoss:CreateCollection, aoss:DeleteCollection) and grants the aoss:APIAccessAll permission required to call collection endpoints. |
| KMS | AWS Key Management Service; the service used to create and manage customer-managed encryption keys for AOSS collections. |
| S3 | Amazon Simple Storage Service; used as the durable source-of-truth for AOSS source data and as the storage backend for AOSS automatic snapshots. |
| OpenSearch_Dashboard | The browser-based visualization and query interface for AOSS collections. Human access is authenticated via SAML; API access uses IAM. |
| OpenSearch_Service_Provisioned | Amazon OpenSearch Service in provisioned mode; the predecessor deployment model where operators configure instance types, shard counts, AZ placement, and cluster topology. |
| Lens | A custom AWS Well-Architected Framework lens; a set of review questions, best practices, and improvement plans tailored to a specific technology or workload type, used within the AWS Well-Architected Tool. |
| Well_Architected_Tool | The AWS Well-Architected Tool; a service in the AWS console that guides workload reviews against the AWS Well-Architected Framework pillars and custom lenses. |
| Risk_Level | A classification assigned to each review question indicating the severity of the gap if the best practice is not followed: High (significant risk to availability, security, or cost), Medium (moderate risk), or Low (minor risk). |

## Sources

### Pillar 1: Operational Excellence

- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/logging-using-cloudtrail.html
- https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-collection.html
- https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-securitypolicy.html
- https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-opensearchserverless-accesspolicy.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/creating-opensearch-service-pipeline.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/custom-packages.html
- https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html
- https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html

### Pillar 2: Security

- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-encryption.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-network.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/security-iam-serverless.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-saml.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vpc.html
- https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html
- https://docs.aws.amazon.com/kms/latest/developerguide/overview.html
- https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/protecting-data-at-rest.html
- https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html

### Pillar 3: Reliability

- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-snapshots.html
- https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-backup-restore/
- https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html
- https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html
- https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/wellarchitected-machine-learning-lens.html
- https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html
- https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/

### Pillar 4: Performance Efficiency

- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/monitoring-cloudwatch.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html
- https://opensearch.org/docs/latest/benchmark/user-guide/install-and-configure/configuring-benchmark/
- https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-opensearch-service-gpu-accelerated-auto-optimized-vector-indexes/
- https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-ai-connectors-hybrid-search/
- https://aws.amazon.com/blogs/big-data/auto-optimize-your-amazon-opensearch-service-vector-database/

### Pillar 5: Cost Optimization

- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/tag-collection.html
- https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html
- https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
- https://aws.amazon.com/opensearch-service/pricing/
- https://aws.amazon.com/about-aws/whats-new/2024/06/amazon-opensearch-serverless-entry-cost-half-collection-types/
- https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-opensearch-serverless-supports-collection-groups/
- https://aws.amazon.com/blogs/aws/introducing-database-savings-plans-for-aws-databases/
- https://aws.amazon.com/blogs/big-data/amazon-opensearch-serverless-cost-effective-search-capabilities-at-any-scale/
- https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-knnbytevector-newdatatypes/

### Pillar 6: Sustainability

- https://docs.aws.amazon.com/wellarchitected/latest/sustainability-pillar/sustainability-pillar.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scaling.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-lifecycle.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-indexing.html
- https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html
- https://aws.amazon.com/aws-cost-management/aws-customer-carbon-footprint-tool/
- https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-knnbytevector-newdatatypes/
- https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-opensearch-serverless-introduces-automatic-semantic-enrichment/
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html
