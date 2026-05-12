# Security

Amazon OpenSearch Serverless (AOSS) has no internal users and no OpenSearch Security plugin. All access control is IAM-based. Data plane access is governed by data access policies, and human access to OpenSearch Dashboards is governed by SAML federation.

Encryption at rest is enabled on every collection by default. The encryption policy controls only whether an AWS-owned key or a customer-managed AWS Key Management Service (KMS) key is used.

Network isolation is controlled via network policies that set `AllowFromPublic` and `SourceVPCEs`. Unlike provisioned domain VPC configuration, network policies can be updated after collection creation. VPC endpoints for AOSS carry their own security groups, which restrict which hosts inside the VPC can reach the collection endpoint on port 443.

This pillar covers eight sub-domains: encryption at rest, network isolation at the policy layer, network isolation at the VPC layer, data plane access, control plane access, human access, application-layer protection, and cross-account boundary. For RAG workloads, one additional review question covers retrieval authorization.

## Design Principles

- Use customer-managed KMS keys for collections handling sensitive or regulated data. AWS-owned keys do not provide key rotation control or audit visibility through AWS KMS. [AOSS encryption policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-encryption.html)
- Set `AllowFromPublic: false` and specify `SourceVPCEs` for all production collections. A network policy with `AllowFromPublic: true` and no `SourceVPCEs` restriction exposes the collection endpoint to the public internet. [AOSS network policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-network.html)
- Attach security groups to VPC endpoints restricting inbound to port 443 from known application security groups. Allowing `0.0.0.0/0` inbound on the VPC endpoint exposes the collection to any host in the VPC. [VPC security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- Grant only the minimum required index-level permissions in data access policies. Principals also require `aoss:APIAccessAll` to call collection endpoints. Wildcard grants on `index/*/*` expose all indexes in the collection to the principal. [AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)
- Separate the IAM role used for collection management from the principal in data access policies. A single identity with both control plane and data plane permissions creates a path for privilege escalation. [AOSS IAM reference](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/security-iam-serverless.html)
- Use SAML authentication for human access to OpenSearch Dashboards. SAML applies only to browser-based Dashboards access, not API operations. Long-lived IAM credentials used for Dashboards access cannot be scoped to browser sessions. [AOSS SAML authentication](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-saml.html)
- Encrypt PII or regulated fields at the application layer before indexing. AOSS encryption policies protect storage but do not prevent authorized principals from reading plaintext field values in query results. [AWS Security Pillar: protecting data at rest](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/protecting-data-at-rest.html)

## Provisioned vs. Serverless Contrast

| Feature/Behavior | Amazon OpenSearch Service (Provisioned) | Amazon OpenSearch Serverless |
|---|---|---|
| Access control model | Fine-grained access control (FGAC) with internal users, roles, and role mappings via the OpenSearch Security plugin | No internal users; access controlled via IAM-based data access policies and SAML federation; principals require `aoss:APIAccessAll` to call collection endpoints ([AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)) |
| Network isolation | VPC deployment configured at domain creation; cannot be changed after creation | Network access controlled via network policies (`AllowFromPublic`, `SourceVPCEs`) that can be updated after collection creation ([AOSS network policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-network.html)) |
| Encryption at rest defaults | Enabled at domain creation; cannot be changed | Every collection is encrypted at rest by default; the encryption policy controls only whether AWS-owned or customer-managed KMS keys are used ([AOSS encryption policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-encryption.html)) |

## Review Questions

### AOSSSEC01: Encryption at Rest

Every AOSS collection is encrypted at rest by default. The encryption policy determines only the key type: `AWS_OWNED_KMS_KEY` or a customer-managed KMS key. Collections handling sensitive or regulated data require a customer-managed key so that you control key rotation, key deletion, and access audit trails through AWS KMS. Confirm whether each collection's encryption policy specifies a customer-managed KMS key or relies on the default AWS-owned key.

**Best Practices**

- Create a dedicated KMS key per collection or per security boundary, and reference it in the AOSS encryption policy. Customer-managed keys give you control over rotation schedules and allow you to audit key usage in AWS CloudTrail. [AOSS encryption policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-encryption.html)
- Enable automatic key rotation on customer-managed KMS keys used for AOSS collections. AWS KMS rotates the key material annually when automatic rotation is enabled. [AWS KMS key rotation](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- Apply a KMS key policy that restricts key usage to the specific IAM principals and AWS services that require it. Overly permissive key policies undermine the value of customer-managed keys. [AWS KMS key policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)

**Improvement Plan**

- Identify all AOSS collections using `AWS_OWNED_KMS_KEY` by reviewing encryption policies in the AWS console or via the `aoss:ListEncryptionPolicies` API. Prioritize collections that store regulated or sensitive data. [AOSS encryption policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-encryption.html)
- Create a customer-managed KMS key in AWS KMS, then update the AOSS encryption policy to reference the new key ARN. Changing the encryption policy does not re-encrypt existing data retroactively. Plan for a re-index if your compliance framework requires it. [AWS KMS developer guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- Add an AWS Config rule or AWS Security Hub custom insight to detect AOSS collections that use `AWS_OWNED_KMS_KEY`, so new collections are caught before they reach production. [AWS Config managed rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)

Risk Level: High

---

### AOSSSEC02: Network Policy

AOSS network policies control whether a collection endpoint is reachable from the public internet or only from specified VPC endpoints. A policy with `AllowFromPublic: true` and no `SourceVPCEs` restriction means any client on the internet can attempt to reach the endpoint. IAM authentication is still required, but the attack surface is larger. For production collections, set `AllowFromPublic: false` and list the specific VPC endpoint IDs in `SourceVPCEs`. Network policies can be updated after collection creation. This control can be applied to existing collections after creation.

**Best Practices**

- Set `AllowFromPublic: false` in the network policy for every production collection. This ensures the collection endpoint is not reachable from the public internet regardless of IAM policy configuration. [AOSS network policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-network.html)
- Specify `SourceVPCEs` in the network policy to restrict access to named VPC endpoints. Listing specific endpoint IDs prevents access from VPC endpoints in other accounts or VPCs. [AOSS network policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-network.html)
- Review network policies on a scheduled basis. Confirm that every change setting `AllowFromPublic: true` has a corresponding change control record. [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)

**Improvement Plan**

- Audit all existing network policies using `aoss:ListSecurityPolicies` with `type=network`. Flag any policy where `AllowFromPublic` is `true` or where `SourceVPCEs` is empty. [AOSS network policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-network.html)
- Create an AOSS VPC endpoint in the VPC where your application runs, then update the network policy to reference that endpoint ID and set `AllowFromPublic: false`. [AOSS VPC endpoint setup](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vpc.html)
- Use AWS CloudTrail to alert on `aoss:UpdateSecurityPolicy` events where the policy type is `network` and the change sets `AllowFromPublic` to `true`, so any future policy relaxation triggers an immediate review. Network policies are security policies in the AOSS API. The relevant CloudTrail event is `UpdateSecurityPolicy`, not `UpdateAccessPolicy`. [AWS CloudTrail event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)

Risk Level: High

---

### AOSSSEC03: VPC Endpoint Security Groups

An AOSS VPC endpoint is an interface endpoint that accepts inbound HTTPS traffic on port 443. The security groups attached to the endpoint determine which sources inside the VPC can reach it. If the inbound rule allows `0.0.0.0/0` on port 443, any host in the VPC, including compromised instances or lateral-movement paths, can reach the collection endpoint. Restrict inbound rules to the specific security groups assigned to your application instances or containers.

**Best Practices**

- Attach a dedicated security group to the AOSS VPC endpoint with an inbound rule that allows TCP 443 only from the security group IDs of your application tier. Do not use CIDR ranges broader than the application subnet. [VPC security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- Review the default outbound rule on the endpoint security group. Interface VPC endpoints require outbound rules to allow response traffic back to callers. Remove only rules that permit egress to resources the endpoint has no reason to initiate connections to. Blanket removal of all outbound rules can break endpoint DNS resolution and TLS handshake responses. [VPC security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- Enable AWS VPC Flow Logs on the endpoint ENI to capture accepted and rejected traffic. Flow logs provide evidence for security investigations and help detect unexpected source IPs. [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)

**Improvement Plan**

- Review the security groups attached to each AOSS VPC endpoint. Identify any inbound rule that allows `0.0.0.0/0` or a broad CIDR on port 443. [AOSS network policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-network.html)
- Replace broad CIDR inbound rules with security group references pointing to the application tier security group. This ensures only your application instances can initiate connections to the endpoint. [VPC security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- Enable AWS Config rule `vpc-sg-open-only-to-authorized-ports` or a custom rule to detect security groups with unrestricted inbound on port 443 attached to AOSS endpoints. [AWS Config managed rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)

Risk Level: High

---

### AOSSSEC04: Data Access Policy Least Privilege

AOSS data access policies control which principals can perform which operations on which indexes. A principal also requires the `aoss:APIAccessAll` IAM permission to call collection endpoints. The data access policy then further scopes what that principal can do. Granting `aoss:*` on `index/*/*` gives the principal every index operation on every index in the collection. Confirm that data access policies grant only the specific operations (for example, `aoss:ReadDocument`, `aoss:WriteDocument`) on the specific index patterns that each principal requires.

**Best Practices**

- Scope data access policy rules to named index patterns rather than `index/*/*`. An ingestion role that writes to `logs-*` does not need access to `metrics-*` or `vectors-*`. [AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)
- Grant only the operations each principal requires. Read-only consumers need `aoss:ReadDocument` and `aoss:DescribeIndex`. They do not need `aoss:WriteDocument` or `aoss:DeleteIndex`. [AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)
- Scope the `aoss:APIAccessAll` IAM permission to the specific collection ARN in the IAM policy condition. Granting `aoss:APIAccessAll` on `*` allows the principal to call any collection endpoint in the account. [AOSS IAM reference](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/security-iam-serverless.html)

**Improvement Plan**

- Review all data access policies using `aoss:ListAccessPolicies` with `type=data`. Identify any rule that grants `aoss:*` or uses `index/*/*` as the resource pattern. [AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)
- Replace wildcard operation grants with explicit operation lists. Map each principal to its required operations and index patterns, then rewrite the policy rules accordingly. [AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)
- Use the IAM policy simulator to test each principal's effective permissions for `aoss:APIAccessAll` and confirm the resource scope is limited to the intended collection ARNs. IAM Access Analyzer identifies external access paths. The policy simulator evaluates privilege scope for a given principal, which is the correct tool for this review. [IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)

Risk Level: High

---

### AOSSSEC05: IAM Least Privilege for Control Plane

Control plane actions such as `aoss:CreateCollection` and `aoss:DeleteCollection` modify or destroy AOSS resources. Granting these actions to broad principals, such as developer roles or application roles, creates risk of accidental or malicious collection deletion. Restrict control plane actions to a dedicated deployment role used only by your IaC pipeline. Application roles must have no control plane permissions.

**Best Practices**

- Create a dedicated IAM role for AOSS collection management and restrict `aoss:CreateCollection`, `aoss:DeleteCollection`, and `aoss:UpdateCollection` to that role. Do not attach these permissions to application roles or developer roles. [AOSS IAM reference](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/security-iam-serverless.html)
- Apply an AWS Organizations Service Control Policy (SCP) that denies `aoss:DeleteCollection` for all principals except the designated deployment role. SCPs enforce an explicit deny that no IAM policy in the affected account can override, which is the correct mechanism for preventing accidental or unauthorized deletion. IAM permission boundaries define the maximum permissions a role can receive but do not issue explicit denies that override role policies. [AWS Organizations SCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- Use AWS CloudTrail to alert on `aoss:DeleteCollection` events from any principal other than the designated deployment role. Unexpected deletion events warrant immediate investigation. [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)

**Improvement Plan**

- Use the IAM policy simulator to identify all principals that currently have `aoss:DeleteCollection` or `aoss:*` in their effective permissions. [IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
- Remove `aoss:DeleteCollection` and `aoss:CreateCollection` from any role that is not the designated deployment role. Replace with the minimum set of read-only control plane actions the role actually requires. [AOSS IAM reference](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/security-iam-serverless.html)
- Enable AWS Config rule `iam-policy-no-statements-with-admin-access` and supplement it with a custom rule that flags policies granting `aoss:*` to non-deployment principals. [AWS Config managed rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)

Risk Level: High

---

### AOSSSEC06: SAML for OpenSearch Dashboards

SAML authentication in AOSS applies only to browser-based Dashboards access. All API operations use IAM authentication. When human users access Dashboards with long-lived IAM credentials, those credentials cannot be scoped to a browser session. Revoking them requires modifying the IAM policy. SAML sessions are time-bounded. The `sessionTimeout` parameter accepts values from 5 to 720 minutes. The default is 60 minutes. Confirm that all human users who access Dashboards authenticate via a SAML identity provider.

**Best Practices**

- Configure a SAML provider in AOSS and map identity provider groups to data access policy principals. This ensures Dashboards access is governed by your corporate identity lifecycle, including deprovisioning. [AOSS SAML authentication](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-saml.html)
- Set `sessionTimeout` to a value consistent with your organization's session policy. The default is 60 minutes. Reduce it for collections containing sensitive data. [AOSS SAML authentication](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-saml.html)
- Require multi-factor authentication (MFA) at the identity provider level for all users who access AOSS Dashboards via SAML. AOSS does not enforce MFA directly. Enforcement must happen at the IdP. [AWS IAM Identity Center MFA](https://docs.aws.amazon.com/singlesignon/latest/userguide/enable-mfa.html)

**Improvement Plan**

- Identify any human users currently accessing AOSS Dashboards with long-lived IAM credentials by reviewing CloudTrail for API calls to the collection endpoint from IAM user principals rather than assumed-role sessions. `aoss:DashboardsAccessAll` is the IAM action that controls Dashboards access, but the CloudTrail event name for browser-initiated Dashboards sessions differs by IdP configuration. Filter on the collection endpoint hostname in CloudTrail data events as a complementary check. [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- Configure a SAML identity provider in AOSS, map your IdP groups to the appropriate data access policy principals, and communicate the new Dashboards URL to affected users. [AOSS SAML authentication](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-saml.html)
- After SAML is configured, remove `aoss:DashboardsAccessAll` from IAM policies attached to human user roles to prevent fallback to IAM-based Dashboards access. [AOSS IAM reference](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/security-iam-serverless.html)

Risk Level: Medium

---

### AOSSSEC07: Application-Layer Encryption

AOSS encryption policies protect data at the storage layer. A principal with a valid data access policy grant can read plaintext field values from query results, regardless of the KMS key type used. For fields containing PII, payment card data, or other regulated content, encrypting the field value at the application layer before indexing ensures that even a principal with read access cannot read the sensitive value. Decryption requires a separate key. Confirm whether your workload identifies regulated fields and applies application-layer encryption before those values reach the AOSS index.

**Best Practices**

- Identify regulated fields (for example, national ID numbers, payment card numbers, health record identifiers) and encrypt them at the application layer using AWS KMS or AWS Encryption SDK before indexing. Store only the ciphertext in the AOSS field. [AWS Encryption SDK](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/introduction.html)
- Store the encryption key reference or key alias as a separate metadata field in the document so that authorized consumers can identify which key to use for decryption. Do not store the key material in the index. [AWS KMS developer guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- Document which index fields are application-layer encrypted in your data dictionary. This prevents future schema changes from inadvertently indexing plaintext versions of regulated fields. [AWS Security Pillar: protecting data at rest](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/protecting-data-at-rest.html)

**Improvement Plan**

- Conduct a data classification review of all fields indexed in AOSS collections. Identify fields that contain PII, PHI, PCI data, or other regulated content that must not be readable by all principals with index read access. [AWS Security Pillar: data classification](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/data-classification.html)
- For each identified field, implement application-layer encryption in the ingestion pipeline using AWS KMS GenerateDataKey. Replace the plaintext field value with the ciphertext before the document is sent to the AOSS bulk index API. [AWS KMS GenerateDataKey](https://docs.aws.amazon.com/kms/latest/APIReference/API_GenerateDataKey.html)
- Update data access policies to remove read access to encrypted fields from principals that do not have a business need to decrypt them. Combine data access policy scoping with application-layer encryption for defense in depth. [AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)

Risk Level: Medium

---

### AOSSSEC08: Cross-Account Access Boundary

AOSS data access policies do not accept cross-account principal ARNs directly. The API rejects a policy document that names a principal from a different account. The supported cross-account pattern is assume-role. A principal in the external account assumes an IAM role in the collection-owning account, and that role is listed as the principal in the data access policy. The trust boundary to audit is the IAM role's trust policy and AWS Resource Access Manager (RAM) VPC endpoint shares, not the data access policy document itself. Confirm that no VPC endpoint is shared with an unintended account via RAM, that IAM role trust policies granting cross-account assume-role to AOSS roles are reviewed, and that SCPs bound the set of accounts that can reach the collection.

**Best Practices**

- Review all AOSS VPC endpoints to confirm they are not shared with other AWS accounts via AWS Resource Access Manager (RAM). Sharing a VPC endpoint with another account allows that account's principals to reach the collection endpoint network path. [AWS Resource Access Manager](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html)
- Apply an SCP that denies `aoss:APIAccessAll` from principals outside the designated organizational unit. This ensures that even a correctly assume-role chain cannot reach an AOSS collection from an unauthorized account. [AWS Organizations SCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- Review the trust policies of all IAM roles listed as principals in AOSS data access policies. Flag any trust relationship that allows `sts:AssumeRole` from an account outside your expected set. [IAM role trust policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html)

**Improvement Plan**

- Audit all IAM roles with `aoss:APIAccessAll` that also appear in data access policies. For each role, inspect the trust policy for cross-account `sts:AssumeRole` principals and verify each is intentional. [AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)
- Review AWS RAM shares in the account to confirm no AOSS VPC endpoint is shared with external accounts. Remove any unintended shares. [AWS Resource Access Manager](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html)
- Use AWS CloudTrail to monitor for `aoss:CreateAccessPolicy` and `aoss:UpdateAccessPolicy` events. Alert when the policy document contains a principal ARN that does not belong to the collection-owning account, even though the API will reject it, so that misconfiguration attempts are detected. [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)

Risk Level: High

### AOSSSEC09: Retrieval Authorization

A RAG pipeline that retrieves documents from an AOSS index must ensure that only documents authorized for the requesting user are returned. If documents with different authorization levels are mixed in the same index and no access control is applied, a user receives responses grounded in documents they are not authorized to read. Metadata filters applied at query time enforce authorization at the application layer only. A caller that constructs the query directly against the AOSS API can omit the filter. Defense-in-depth requires combining data access policy scoping with application-layer filter injection. Confirm whether the AOSS index contains only documents authorized for retrieval by the intended user population, and verify that both layers of control are in place and tested.

**Best Practices**

- Separate documents with different authorization levels into distinct AOSS indexes or collections, each with a data access policy that restricts access to the authorized principal set. Index-level separation enforced by data access policies is the stronger control because it cannot be bypassed by omitting a query filter. [AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)
- If documents with mixed authorization levels must share an index, apply an authorization metadata field on every document and enforce it as a mandatory filter in every retrieval query. Treat the filter injection as a security control, not a convenience feature. Test that the application layer cannot construct a query that omits it. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Audit the data access policy for each vector search collection to confirm that no principal has broader read access than its authorization level permits. Restrict the retrieval IAM role to `aoss:ReadDocument` on the specific index patterns it serves. [AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)

**Improvement Plan**

- Map the authorization levels of all documents in each vector search collection. Identify any collection where documents with different authorization levels are mixed and neither index-level data access policy scoping nor query-time metadata filter enforcement is in place. [AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)
- For mixed-authorization collections, either separate documents into authorization-scoped indexes or add an authorization metadata field and enforce it as a mandatory filter in all retrieval queries. If the filter approach is used, add server-side validation in the retrieval layer to reject queries that lack the authorization filter before they reach AOSS. [AOSS vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- Add integration tests that verify two independent controls. First, confirm that a principal with restricted access cannot retrieve unauthorized documents via the application retrieval API. Second, confirm that the same principal cannot bypass the filter by calling the AOSS search API directly, because the data access policy does not grant read access to the unauthorized index. [AWS Well-Architected Generative AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/welcome.html)

Risk Level: High

---

## Anti-Patterns

- **Granting `aoss:APIAccessAll` or wildcard data access policy permissions to application roles.** Wildcard grants expose all indexes in the collection to the principal, violating least privilege. An application role that ingests documents into one index does not need read or delete access to other indexes in the same collection. [AOSS data access policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)
- **Deploying AOSS on a public endpoint in environments where all other AWS services are VPC-isolated.** Public endpoint access bypasses the network perimeter controls applied to other services in the same environment. A workload that routes all other AWS API calls through VPC endpoints but leaves AOSS on a public endpoint creates an inconsistent security boundary that is difficult to audit. [AOSS network policies](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-network.html)
- **Not separating the data access policy principal from the IAM role used for collection management.** A single identity with both control plane permissions (`aoss:DeleteCollection`) and data plane permissions (`aoss:WriteDocument`) creates a privilege escalation path. A compromised application credential can destroy the collection it writes to. [AOSS IAM reference](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/security-iam-serverless.html)
