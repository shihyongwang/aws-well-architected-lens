Last Reviewed: 2026-04

# Security

## Scope

Amazon OpenSearch Service (provisioned) requires operators to configure all security controls explicitly: encryption at rest and in transit, network isolation, Fine-Grained Access Control (FGAC), audit logging, and IAM access policies. AOSS enforces encryption by default and manages network isolation automatically. Provisioned domains expose each control as a separate configuration choice.

Core sub-domains cover data protection (KMS encryption, TLS, node-to-node encryption), network security (VPC, security groups, Dashboards access), identity and access management (FGAC, IAM policies, SAML), and compliance (audit logging, CloudTrail).

For RAG workloads, retrieval authorization must confirm that vector search results respect the caller's data access permissions. For custom package workloads, S3 bucket access controls protect the package files from unauthorized modification. For cross-cluster replication workloads, replication security must prevent the follower domain from accessing data beyond its authorized scope.

Note: Custom package S3 access controls and RAG retrieval authorization are covered in this pillar.

## Design Principles

1. Encrypt all data at rest with a customer-managed KMS key. AWS-managed keys provide encryption and rotate automatically on an annual schedule, but do not give you on-demand rotation control or the ability to revoke access. Customer-managed keys give you both.
2. Enforce HTTPS and a minimum TLS policy on every domain endpoint. Unencrypted HTTP connections expose credentials and document content to network interception. TLS 1.2 or higher is the minimum acceptable policy.
3. Deploy every production domain inside a VPC. Public-access domains are reachable from any internet-connected client. VPC deployment restricts access to clients within the VPC or connected via VPN or Direct Connect.
4. Enable FGAC with role-based access control mapped to IAM roles. Resource-based access policies alone cannot enforce per-index or per-document access boundaries. FGAC provides the granularity required for multi-tenant and compliance workloads.
5. Enable audit logging and route logs to CloudWatch Logs with a retention policy. Audit logs are the authoritative record of who accessed what data and when. Compliance attestation and incident investigation both depend on them.

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless | Implication |
|---|---|---|---|
| Encryption at rest | Optional; must be explicitly enabled; supports customer-managed KMS keys | Always enabled; AWS-managed key by default; customer-managed KMS keys supported | Provisioned requires explicit enablement; AOSS cannot be deployed without encryption |
| VPC deployment | Optional; public access is available | Not applicable; AOSS uses VPC endpoints (interface endpoints) | Provisioned can be deployed publicly; AOSS always uses endpoint-based access |
| FGAC | Full role-based, document-level, and field-level security | Data access policies only; no document-level or field-level security | Provisioned supports finer-grained access; AOSS cannot enforce per-document access |
| Audit logging | Optional; must be explicitly enabled | Not available as a configurable feature | Provisioned supports full audit logging; AOSS does not expose audit logs |

See index.md for the full AOS vs. AOSS comparison table.

## Review Questions

### AOSSEC01: Encryption at Rest with KMS

Is encryption at rest enabled on the domain, and is a customer-managed KMS key used rather than the AWS-managed key?

Encryption at rest protects data stored on EBS volumes and S3 (for UltraWarm and snapshots) from unauthorized physical access. The AWS-managed key (`aws/es`) rotates automatically on an annual schedule but does not support on-demand rotation or key revocation. A customer-managed KMS key gives you control over rotation schedule, key policy, and access revocation.

Best Practices:
- Enable encryption at rest using a customer-managed KMS key. Specify the key ARN in the domain configuration ([Encryption of data at rest for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/encryption-at-rest.html)).
- Configure automatic key rotation on the customer-managed KMS key. AWS KMS rotates the key material annually when automatic rotation is enabled ([AWS KMS key rotation documentation](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)).
- Restrict the KMS key policy to the OpenSearch Service principal and the IAM roles that manage the domain. Deny all other principals ([Encryption of data at rest for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/encryption-at-rest.html)).

Improvement Plan:
- Enable encryption at rest in the domain configuration. Note that enabling encryption at rest on an existing domain triggers a blue/green deployment ([Encryption of data at rest for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/encryption-at-rest.html)).
- Create a customer-managed KMS key with a key policy that grants access only to the OpenSearch Service principal and domain administrators ([AWS KMS documentation](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)).

Risk Level: High
Tier: Core

---

### AOSSEC02: Encryption in Transit

Is `EnforceHTTPS` enabled on the domain, and is the TLS security policy set to `Policy-Min-TLS-1-2-2019-07` or higher?

If `EnforceHTTPS` is off, clients can connect over plain HTTP, sending credentials and document content in the clear. The TLS security policy controls which cipher suites and protocol versions the endpoint accepts. Older policies still allow TLS 1.0 and weak ciphers.

Best Practices:
- Enable `EnforceHTTPS` in the domain configuration to reject all HTTP connections ([Data protection in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/data-protection.html)).
- Set the TLS security policy to `Policy-Min-TLS-1-2-2019-07` to enforce TLS 1.2, or `Policy-Min-TLS-1-2-PFS-2023-10` to enforce TLS 1.2 with perfect forward secrecy (PFS) ([Data protection in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/data-protection.html)).
- Verify that all client applications support TLS 1.2 before enforcing the minimum TLS policy ([Data protection in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/data-protection.html)).

Improvement Plan:
- Enable `EnforceHTTPS` and set the TLS policy in the domain configuration via IaC. These settings do not trigger a blue/green deployment ([Data protection in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/data-protection.html)).
- Audit client applications for TLS version support. Update any clients that use TLS 1.0 or 1.1 ([Data protection in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/data-protection.html)).

Risk Level: High
Tier: Core

---

### AOSSEC03: Node-to-Node Encryption

Is node-to-node encryption enabled to protect data in transit between cluster nodes?

When OpenSearch copies data between nodes (for shard replication) or synchronizes cluster state, that traffic is unencrypted by default. Enabling node-to-node encryption wraps all inter-node communication in TLS.

Best Practices:
- Enable node-to-node encryption in the domain configuration. It applies to all inter-node communication including shard replication and cluster state updates ([Node-to-node encryption for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ntn.html)).
- Note that enabling node-to-node encryption on an existing domain triggers a blue/green deployment. Plan accordingly ([Node-to-node encryption for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ntn.html)).

Improvement Plan:
- Enable node-to-node encryption in the domain IaC configuration. Schedule the resulting blue/green deployment during a maintenance window ([Node-to-node encryption for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ntn.html)).
- Verify node-to-node encryption is enabled by checking the domain configuration in the OpenSearch Service console after the blue/green deployment completes ([Node-to-node encryption for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ntn.html)).

Risk Level: High
Tier: Core

---

### AOSSEC04: VPC Deployment and Dashboards Access Pattern

Is the domain deployed inside a VPC, and is OpenSearch Dashboards access restricted to authorized users via a VPN, bastion host, or reverse proxy?

Public-access domains are reachable from any internet-connected client. VPC deployment restricts access to clients within the VPC or connected via VPN or AWS Direct Connect. OpenSearch Dashboards requires browser access, which requires deploying a reverse proxy or VPN for VPC-deployed domains.

Best Practices:
- Deploy the domain in a VPC with subnets in at least two Availability Zones. Configure security groups to allow access only from authorized CIDR ranges or security group IDs ([Launching your Amazon OpenSearch Service domains within a VPC](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vpc.html)).
- Use an Application Load Balancer (ALB) as a reverse proxy for OpenSearch Dashboards access. Configure the ALB with HTTPS and an ACM certificate ([Launching your Amazon OpenSearch Service domains within a VPC](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vpc.html)).
- Restrict security group inbound rules to the minimum required source CIDR ranges or security group IDs. Avoid `0.0.0.0/0` inbound rules ([Launching your Amazon OpenSearch Service domains within a VPC](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vpc.html)).

Improvement Plan:
- Migrating a public-access domain to VPC deployment is not supported in place. You must create a new VPC-deployed domain and migrate data via snapshot/restore ([Launching your Amazon OpenSearch Service domains within a VPC](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vpc.html)).
- Deploy an ALB reverse proxy for Dashboards access with SAML authentication configured at the ALB level ([Launching your Amazon OpenSearch Service domains within a VPC](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vpc.html)).

Risk Level: High
Tier: Core

---

### AOSSEC05: FGAC Configuration

Is Fine-Grained Access Control (FGAC) enabled, and are roles and role mappings configured to enforce least-privilege access at the index level?

FGAC provides role-based access control (RBAC) with index-level, document-level, and field-level security. If FGAC is not enabled, every authenticated user can read every index. That is a non-starter for multi-tenant or compliance-bound workloads.

Best Practices:
- Enable FGAC when creating the domain. You can enable it on an existing domain via a blue/green deployment, so plan the maintenance window accordingly ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).
- Create FGAC roles with index-level permissions scoped to the minimum required indices and actions. Avoid granting `indices:*` to application roles ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).
- Map FGAC roles to IAM roles using backend role mappings. This allows IAM-authenticated callers to receive FGAC permissions through IAM role mappings instead of internal user accounts ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).

Improvement Plan:
- Audit existing FGAC role mappings. Identify roles with `indices:*` or `cluster:*` permissions and replace with scoped permissions ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).
- Enable document-level security for indices containing PII or multi-tenant data. Configure document-level filters based on a tenant identifier field ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).

Risk Level: High
Tier: Core

---

### AOSSEC06: Audit Logging

Is audit logging enabled, and are audit logs routed to CloudWatch Logs with a retention policy that meets compliance requirements?

Audit logs capture authentication attempts, authorization decisions, and data access events. You need them for compliance attestation (SOC 2, PCI DSS, HIPAA) and for investigating security incidents.

Best Practices:
- Enable audit logging in the domain configuration (disabled by default). Select the log categories required for your compliance framework, as the default configuration does not capture all event types ([Audit logs for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/audit-logs.html)).
- Route audit logs to a CloudWatch Logs log group. Set retention to at least 90 days for operational use and longer for compliance requirements ([Audit logs for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/audit-logs.html)).
- Create CloudWatch Logs metric filters on the audit log group to alert on authentication failures exceeding a threshold (for example, 10 failures in 5 minutes) ([Amazon CloudWatch Logs documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html)).

Improvement Plan:
- Enable audit logging via the domain configuration console or IaC. Configure the log categories to capture the events required by your compliance framework ([Audit logs for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/audit-logs.html)).
- Set the CloudWatch Logs retention policy to match your compliance framework's log retention requirement ([Amazon CloudWatch Logs documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html)).

Risk Level: High
Tier: Core

---

### AOSSEC07: CloudTrail Control-Plane Audit

Are AWS CloudTrail management events enabled for the OpenSearch Service API to capture control-plane operations (domain creation, deletion, configuration changes, access policy updates)?

CloudTrail management events log every API call to the OpenSearch Service control plane. If the trail is missing or paused, you have no record of who changed the domain access policy, toggled encryption, or kicked off a version upgrade. This is separate from OpenSearch audit logging, which covers data-plane operations.

Best Practices:
- Verify that a CloudTrail trail is active in the AWS account and region where provisioned domains run. Confirm it captures management events for the `es` service ([Auditing Amazon OpenSearch Service domains with AWS CloudTrail](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudtrailauditing.html)).
- Route CloudTrail logs to a centralized S3 bucket with object lock enabled. Restrict write access to the CloudTrail service principal only ([AWS CloudTrail documentation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)).
- Create CloudWatch Logs metric filters on the CloudTrail log group to alert on sensitive control-plane operations. These include domain deletion, access policy changes, and encryption configuration changes ([Auditing Amazon OpenSearch Service domains with AWS CloudTrail](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudtrailauditing.html)).

Improvement Plan:
- Audit the CloudTrail configuration for the account. Verify management events are captured and the trail is not paused ([AWS CloudTrail documentation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)).
- Add CloudWatch alarms for domain deletion and access policy modification events. Route to the security team SNS topic ([Auditing Amazon OpenSearch Service domains with AWS CloudTrail](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-cloudtrailauditing.html)).

Risk Level: High
Tier: Core

---

### AOSSEC08: Security Group Periodic Audit

Are security group rules for VPC-deployed domains reviewed on a defined cadence to remove overly permissive inbound rules, and is AWS Config used to detect rule drift?

Security groups act as the network-layer gatekeeper for VPC-deployed domains. Rules that made sense at deployment can drift as the network topology changes. A security group allowing `0.0.0.0/0` inbound on port 443 opens the domain endpoint to every host that can reach the VPC. This includes peered VPCs, VPN clients, and Direct Connect peers, not just your application servers.

Best Practices:
- Review security group inbound rules quarterly. Remove any rules that allow access from CIDR ranges broader than required. Replace CIDR-based rules with security group ID references where possible ([Launching your Amazon OpenSearch Service domains within a VPC](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vpc.html)).
- Enable the AWS Config rule `restricted-common-ports` to detect security groups that allow unrestricted inbound access on common ports. Route Config findings to the security team ([AWS Config documentation](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)).
- For remote model connector egress, restrict outbound rules to the specific external API endpoints rather than allowing all outbound traffic ([Launching your Amazon OpenSearch Service domains within a VPC](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vpc.html)).

Improvement Plan:
- Audit all security groups associated with OpenSearch Service domains. Identify rules with source `0.0.0.0/0` or `/0` and replace with specific CIDR ranges or security group IDs ([Launching your Amazon OpenSearch Service domains within a VPC](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vpc.html)).
- Enable AWS Config continuous compliance monitoring for security group rules. Set up automatic notifications when Config detects non-compliant rules ([AWS Config documentation](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)).

Risk Level: Medium
Tier: Core

---

### AOSSEC09: IAM Access Policy Least Privilege

Does the domain's resource-based access policy restrict access to specific IAM principals, and does it deny anonymous access?

A domain access policy with `Principal: *` (anonymous access) or `Action: es:*` granted to broad principals is an open door that ignores least-privilege and leaves the domain exposed.

Best Practices:
- Configure the domain access policy to allow access only to specific IAM role ARNs or IAM user ARNs. Deny all other principals ([Identity and Access Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ac.html)).
- Use condition keys (`aws:SourceIp`, `aws:SourceVpc`) to further restrict access to requests originating from authorized networks ([Identity and Access Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ac.html)).
- Scope IAM actions to the minimum required. Application roles that only search need `es:ESHttpGet` and `es:ESHttpPost` but not `es:ESHttpDelete` or `es:ESHttpPut` ([Identity and Access Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ac.html)).

Improvement Plan:
- Audit the domain access policy for `Principal: *` entries and replace with specific IAM principal ARNs ([Identity and Access Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ac.html)).
- Use IAM Access Analyzer to identify external access to the domain and remediate any unintended public access ([AWS IAM Access Analyzer documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)).

Risk Level: High
Tier: Core

---

### AOSSEC10: SAML for Dashboards

Is SAML authentication configured for OpenSearch Dashboards to integrate with the corporate identity provider?

By default, Dashboards users authenticate using internal user accounts with HTTP basic authentication. Internal users require manual lifecycle management (creation, password rotation, deactivation) and do not integrate with corporate SSO or MFA policies.

Best Practices:
- Configure SAML authentication for Dashboards using the corporate identity provider (IdP). Map IdP groups to FGAC roles using backend role mappings ([SAML authentication for OpenSearch Dashboards](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/saml.html)).
- Enforce MFA at the IdP level for all Dashboards users. OpenSearch Service delegates authentication to the IdP and inherits its MFA policy ([SAML authentication for OpenSearch Dashboards](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/saml.html)).
- Set the SAML session timeout to match your corporate session policy. The default is 1,440 minutes (24 hours), and the configurable minimum is 60 minutes ([SAML authentication for OpenSearch Dashboards](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/saml.html)).

Improvement Plan:
- Configure SAML in the domain security configuration. Provide the IdP metadata URL or XML and configure the SP-initiated SSO URL ([SAML authentication for OpenSearch Dashboards](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/saml.html)).
- Map IdP groups to FGAC roles in the role mapping configuration. Verify that each Dashboards user receives only the permissions required for their role ([SAML authentication for OpenSearch Dashboards](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/saml.html)).

Risk Level: Medium
Tier: Core

---

### AOSSEC11: Master User Hardening

Is the FGAC master user restricted to break-glass scenarios, and is the master user password rotated on a defined schedule?

The FGAC master user has full access to every index, role, and cluster setting. Routing routine application traffic through this account sidesteps role-based controls and leaves a gap in the audit trail. If the master user credential leaks, an attacker owns the entire cluster.

Best Practices:
- Restrict the master user to break-glass scenarios only. Create application-specific FGAC roles with scoped permissions for all routine access ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).
- Store the master user password in AWS Secrets Manager and rotate on a defined schedule (for example, every 90 days). After each rotation, update the domain's master user password via the `UpdateDomainConfig` API to keep the domain in sync ([AWS Secrets Manager documentation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)).
- Enable audit logging to capture all actions performed by the master user. Review master user activity in audit logs monthly ([Audit logs for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/audit-logs.html)).

Improvement Plan:
- Audit current FGAC role mappings to identify any application roles mapped to the master user. Replace with scoped roles ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).
- Migrate the master user password to Secrets Manager if it is currently stored in a configuration file or environment variable. After rotating the secret, update the domain's master user password via the `UpdateDomainConfig` API to keep the domain in sync ([AWS Secrets Manager documentation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)).

Risk Level: High
Tier: Core

---

### AOSSEC12: Application-Layer Encryption for PII

For indices containing personally identifiable information (PII), is application-layer encryption applied to sensitive fields before indexing?

Encryption at rest protects data from physical storage access but does not prevent authorized OpenSearch users from reading PII fields in search results. Application-layer encryption of PII fields means only callers with the decryption key can read the plaintext value. Encrypted fields are opaque to OpenSearch and cannot be searched, filtered, or aggregated. Only apply application-layer encryption to fields that are stored for retrieval, not for query-time access.

Best Practices:
- Encrypt PII fields (for example, email addresses, phone numbers, SSNs) at the application layer before indexing. Store only the encrypted ciphertext in OpenSearch. Because encrypted fields are opaque to OpenSearch, apply this technique only to fields that do not need to be searched or aggregated ([AWS Well-Architected Framework: Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)).
- Use AWS KMS for application-layer encryption. The KMS key policy controls which IAM principals can decrypt the field values ([AWS KMS documentation](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)).
- Use field-level security in FGAC to exclude PII fields from search results for roles that do not require access to plaintext PII ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).

Improvement Plan:
- Identify all indices containing PII fields. Apply application-layer encryption to each PII field before indexing ([AWS Well-Architected Framework: Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)).
- Configure FGAC field-level security to exclude PII fields from roles that do not require plaintext access ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).

Risk Level: High
Tier: Workload-Specific [compliance/PII]

---

### AOSSEC13: Cross-Cluster Replication Security

Is cross-cluster replication (CCR) configured with IAM-based authentication between the leader and follower domains, and is the follower domain's access restricted to only the replicated indices?

CCR requires the follower domain to authenticate to the leader domain. If the follower domain's IAM role has overly broad permissions on the leader, it can access indices beyond the intended replication scope.

Best Practices:
- Configure the leader domain's access policy to allow the follower domain's IAM role access only to the specific indices being replicated ([Cross-cluster replication for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/replication.html)).
- Enable node-to-node encryption on both the leader and follower domains to protect replication traffic ([Cross-cluster replication for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/replication.html)).

Improvement Plan:
- Audit the leader domain's access policy for the follower domain's IAM role. Scope permissions to the minimum required index patterns ([Cross-cluster replication for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/replication.html)).
- Test replication failover by promoting the follower index to a primary index in a non-production environment ([Cross-cluster replication for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/replication.html)).

Risk Level: High
Tier: Workload-Specific [cross-cluster]

---

### AOSSEC14: Dashboards Tenant Isolation

For multi-tenant deployments, is OpenSearch Dashboards tenant isolation configured to prevent tenants from accessing each other's saved objects (dashboards, visualizations, index patterns)?

Dashboards tenants are isolated namespaces for saved objects. When tenant isolation is not configured, everyone lands in the global tenant and can see (or overwrite) each other's dashboards and visualizations.

Best Practices:
- Create a private tenant for each user group or customer. Map FGAC roles to tenants using the tenant permissions configuration ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).
- Disable the global tenant for production multi-tenant deployments to prevent accidental cross-tenant access ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).
- Test tenant isolation by logging in as a user from one tenant. Verify that saved objects from other tenants are not visible ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).

Improvement Plan:
- Audit the current tenant configuration in Dashboards. Identify users assigned to the global tenant and migrate them to private tenants ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).
- Create a tenant provisioning runbook for onboarding new tenants. Include tenant creation, role mapping, and index pattern configuration steps ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).

Risk Level: High
Tier: Workload-Specific [multi-tenant]

---

### AOSSEC15: RAG Retrieval Authorization

For RAG workloads, does the vector search pipeline enforce the caller's data access permissions when retrieving documents from the k-NN index?

A RAG pipeline that skips authorization checks on retrieval can hand back documents the caller has no business reading. In multi-tenant or compliance-sensitive deployments, this is a straight data leakage path.

Best Practices:
- Apply FGAC document-level security to the k-NN index using a filter that restricts results to documents the caller is authorized to access ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).
- Pass the caller's identity as a pre-filter in the k-NN query using the `filter` parameter. This restricts the approximate nearest neighbor search to the authorized document subset ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).
- Audit retrieval results in a non-production environment to verify that documents from unauthorized tenants do not appear in search results ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).

Improvement Plan:
- Add a document-level security filter to the k-NN index FGAC role that restricts access based on a tenant identifier field ([Fine-grained access control in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)).
- Test retrieval authorization with a cross-tenant query in a non-production environment. Verify that no cross-tenant documents are returned ([k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)).

Risk Level: High
Tier: Workload-Specific [RAG/vector]

---

### AOSSEC16: S3 Bucket Access Controls for Custom Packages

Is the S3 bucket used for custom packages restricted to the OpenSearch Service principal and authorized administrators, with public access blocked?

Anyone can read or tamper with synonym files and dictionaries sitting in a public S3 bucket. A quietly modified synonym file changes search behavior with no OpenSearch-level alert to flag the change. OpenSearch Service accesses custom package files through an internal mechanism that does not pass KMS permissions. SSE-KMS encryption on the bucket will cause package loading to fail silently. Use SSE-S3 (AES-256) instead.

Best Practices:
- Enable S3 Block Public Access on the custom package bucket. Verify that no bucket policy or ACL grants public read or write access ([Amazon S3 Block Public Access documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)).
- Restrict the bucket policy to allow `s3:GetObject` only to the IAM role used by the OpenSearch Service domain and the IAM roles used to upload new package versions. Consult the custom packages documentation for the current recommended bucket policy pattern ([Custom packages for Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/custom-packages.html)).
- Enable S3 server-side encryption using SSE-S3 (AES-256) on the custom package bucket. Do NOT use SSE-KMS. OpenSearch Service cannot access files protected with a KMS key, and the failure is silent ([Amazon S3 server-side encryption documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html)).

Improvement Plan:
- Audit the custom package S3 bucket policy and ACLs. Remove any public access grants ([Amazon S3 Block Public Access documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)).
- Enable S3 Block Public Access at the bucket level and verify with the S3 console's public access indicator ([Amazon S3 Block Public Access documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)).

Risk Level: Medium
Tier: Workload-Specific [custom packages]

---

### AOSSEC17: Remote Model Connector Credential Security

Are credentials used by remote model connectors (for example, API keys for Amazon Bedrock or third-party embedding services) stored in AWS Secrets Manager and rotated on a defined schedule?

Remote model connectors authenticate to external embedding or inference services using credentials. For AWS-native services (Amazon Bedrock, SageMaker), use IAM role-based authentication. The connector assumes an IAM role with scoped permissions, and no API key exists to leak. For third-party services, the connector needs an API key. If that key is hardcoded in the connector configuration, it sits in the cluster state where any user with `cluster:admin` permissions can read it. Rotating the credential requires updating the connector config.

Best Practices:
- Use IAM role-based authentication for connectors to AWS-native services (Amazon Bedrock, SageMaker). Scope the IAM role to the minimum required actions and resource ARNs. Do not use API keys for AWS-native connectors ([ML connectors for AWS services in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ml-amazon-connector.html)).
- Store third-party connector credentials in AWS Secrets Manager. Reference the secret ARN in the connector configuration rather than embedding the credential value ([AWS Secrets Manager documentation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)).
- Configure automatic secret rotation in Secrets Manager for third-party credentials that support rotation. Update the connector configuration to use the new secret version after rotation ([AWS Secrets Manager rotation documentation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)).

Improvement Plan:
- Audit all remote model connector configurations for hardcoded credentials. Migrate each to Secrets Manager ([AWS Secrets Manager documentation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)).
- Configure a Secrets Manager rotation Lambda for each connector credential. Test rotation in a non-production environment before enabling in production ([AWS Secrets Manager rotation documentation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)).

Risk Level: High
Tier: Workload-Specific [RAG/vector]

See also: AOSREL20, AOSCOST18

---

### AOSSEC18: OpenSearch Ingestion Pipeline IAM Least Privilege

Does the IAM role used by each OpenSearch Ingestion pipeline follow least-privilege principles, granting only the permissions required to read from the source and write to the target domain?

An overly broad pipeline IAM role turns a compromised pipeline into a pivot point that can read from or write to data sources it was never meant to touch. A role with `es:*` on all domains is a lateral movement risk waiting to happen.

Best Practices:
- Create a dedicated IAM role for each pipeline with only the permissions required for the specific source and target. Avoid using broad managed policies ([Amazon OpenSearch Ingestion documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html)).
- Use IAM Access Analyzer to verify that the pipeline role does not have unintended access to other resources ([AWS IAM Access Analyzer documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)).
- Scope the pipeline role's S3 permissions to the specific DLQ bucket and prefix. Do not grant `s3:*` on the entire account ([Identity and Access Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ac.html)).

Improvement Plan:
- Audit existing pipeline IAM roles for overly broad permissions. Reduce to the minimum required for the pipeline's source and target ([Identity and Access Management in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ac.html)).
- Run IAM Access Analyzer on the pipeline role after each pipeline configuration change to detect unintended access grants ([AWS IAM Access Analyzer documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)).

Risk Level: Medium
Tier: Workload-Specific [OpenSearch Ingestion pipelines]

See also: AOSOPS15

---

## Anti-Patterns

- Deploying a domain with public access and a permissive resource policy. Any internet-connected client can send requests to the domain endpoint. Detected by [AOSSEC04].
- Enabling FGAC but mapping all application roles to the `all_access` built-in role. FGAC is enabled but provides no access restriction, and every authenticated user has full cluster access. Detected by [AOSSEC05].
- Storing connector API keys as plaintext in the connector configuration body. Any user with `cluster:admin` permissions can read the credential from the cluster state. Detected by [AOSSEC17].
- Using the AWS-managed KMS key (`aws/es`) for encryption at rest. You cannot rotate the key on demand or revoke access by disabling the key. Detected by [AOSSEC01].
- Using the FGAC master user for routine application access. This bypasses role-based access controls and creates an audit gap. A compromised master user credential gives an attacker full cluster access. Detected by [AOSSEC11].
- Granting OpenSearch Ingestion pipeline roles broad permissions (for example, `es:*` on all domains). This allows a compromised pipeline to read from or write to unintended data sources. Detected by [AOSSEC18].