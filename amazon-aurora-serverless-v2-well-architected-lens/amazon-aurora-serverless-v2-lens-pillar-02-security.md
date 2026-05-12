Last Reviewed: 2026-04

# Security

## Scope

Aurora Serverless v2 requires operators to configure and maintain all security controls, including encryption at rest and in transit, network isolation, authentication, credential lifecycle management, and audit logging. Serverless v2 runs exclusively inside a VPC, but the `PubliclyAccessible` flag exposes the endpoint to the internet when the subnet has an internet gateway route.

This pillar covers both Aurora PostgreSQL and Aurora MySQL running on Serverless v2. Where engine-specific behavior differs (SSL parameter names, IAM authentication token format, audit plugin availability), each question notes the difference.

Core sub-domains cover data protection (encryption at rest with KMS and encryption in transit with TLS enforcement) and network security (VPC deployment, public accessibility, and security groups). Additional sub-domains cover identity and access management (IAM database authentication, master user credential management, and RDS API least privilege) and audit and compliance (CloudTrail and security group drift detection).

For RDS Proxy workloads, TLS enforcement and IAM authentication between the proxy and the database require dedicated review. For Data API workloads, IAM authorization for HTTP-based database access adds a separate authentication surface. For multi-account DR workloads, cross-account snapshot sharing security requires encryption key policy coordination.

## Design Principles

1. Encrypt all data at rest with a customer-managed KMS key from cluster creation. Encryption must be enabled at cluster creation and cannot be changed afterward. The AWS-managed key (`aws/rds`) rotates automatically but supports neither on-demand rotation nor access revocation. A customer-managed key supports on-demand rotation and can be disabled to revoke access.
2. Enforce TLS on every client connection. Unencrypted connections expose credentials and query results to network interception. Aurora supports TLS enforcement through the `rds.force_ssl` parameter (PostgreSQL) or `require_secure_transport` parameter (MySQL).
3. Disable public accessibility on every production cluster. All Aurora clusters run in a VPC, but the `PubliclyAccessible` flag assigns a public IP address to the endpoint. Combined with a `0.0.0.0/0` inbound security group rule, this makes the database reachable from the internet.
4. Use IAM database authentication for application workloads instead of static passwords. IAM authentication generates short-lived tokens (15-minute lifetime), eliminating the need to store database passwords in application configuration. Token generation scales with ACU in Serverless v2.
5. Rotate the master user password automatically through Secrets Manager managed rotation. The master user has full database privileges. A password that never rotates remains valid indefinitely. Secrets Manager managed rotation handles this automatically with zero application downtime.

## Serverless v2 vs. Provisioned Contrast

| Feature/Behavior | Aurora Serverless v2 | Aurora Provisioned | Implication |
|---|---|---|---|
| Encryption at rest | Must be enabled at cluster creation. Cannot be changed afterward. Supports customer-managed KMS keys | Same | Both require the encryption decision at creation time. Retrofitting encryption requires creating a new cluster |
| TLS enforcement | Controlled by `rds.force_ssl` (PostgreSQL) or `require_secure_transport` (MySQL) in the cluster parameter group | Same parameters available in cluster and instance parameter groups | Same enforcement mechanism. Serverless v2 uses cluster parameter group only |
| VPC deployment | Required. All Aurora clusters run in a VPC | Required | Both require VPC. The security risk is the `PubliclyAccessible` flag, not the VPC itself |
| IAM database authentication | Supported. Token generation throughput scales with current ACU allocation | Supported. Token throughput fixed by instance class | Serverless v2 can handle more concurrent IAM auth token validations at higher ACU levels |
| Secrets Manager managed rotation | Supported. Aurora manages the rotation Lambda automatically | Same | Both support managed rotation with zero application downtime |
| Database Activity Streams | Not supported | Supported in both synchronous and asynchronous modes | Serverless v2 does not support Database Activity Streams. Compliance workloads must use alternative audit mechanisms (pgaudit, MySQL audit plugin, slow query logs) |

## Review Questions

### AASSEC01: Encryption at Rest with KMS

Is encryption at rest enabled on the cluster using a customer-managed KMS key?

Aurora encryption at rest protects data stored in the cluster volume, automated backups, snapshots, and read replicas. Encryption must be enabled at cluster creation. It cannot be changed on an existing cluster. The AWS-managed key (`aws/rds`) rotates automatically each year but supports neither on-demand rotation nor access revocation. A customer-managed KMS key supports on-demand rotation and can be disabled to revoke access. Snapshots from an encrypted cluster are also encrypted. Restoring or sharing snapshots across accounts requires the recipient to have KMS key access.

Best Practices:
- Enable encryption at rest using a customer-managed KMS key when creating the cluster. Specify the key ARN in the `KmsKeyId` parameter of the `create-db-cluster` API or the `AWS::RDS::DBCluster` CloudFormation resource ([Encrypting Amazon Aurora resources](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Overview.Encryption.html)).
- Enable automatic key rotation on the customer-managed KMS key. KMS rotates the key material annually. The old material remains available for decryption of data encrypted before rotation ([AWS KMS key rotation documentation](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)).
- Restrict the KMS key policy to the RDS service principal (`rds.amazonaws.com`), the cluster management roles, and IAM roles in accounts that need to restore shared snapshots. Deny all other principals ([Encrypting Amazon Aurora resources](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Overview.Encryption.html)).

Improvement Plan:
- If the cluster uses the AWS-managed key, switch by creating a new cluster with a customer-managed key and migrating data via snapshot/restore or logical replication ([Encrypting Amazon Aurora resources](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Overview.Encryption.html)).
- If the cluster is unencrypted, create a new encrypted cluster and migrate data. Unencrypted clusters cannot be encrypted in place ([Encrypting Amazon Aurora resources](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Overview.Encryption.html)).

Risk Level: High
Tier: Core

---

### AASSEC02: Encryption in Transit and TLS Enforcement

Is TLS enforced on every client connection to the cluster, and is the minimum TLS version set to 1.2 or higher?

Clients transmit credentials and query results in cleartext if TLS is not enforced. Aurora supports TLS enforcement through engine-specific parameters. Aurora PostgreSQL uses `rds.force_ssl = 1` in the cluster parameter group. Aurora MySQL uses `require_secure_transport = ON`. Both accept TLS 1.2 and 1.3 connections when enforced. The Aurora cluster endpoint uses an AWS-managed certificate from the `rds-ca-rsa2048-g1` (or later) certificate authority.

Best Practices:
- **Aurora PostgreSQL**: Set `rds.force_ssl = 1` in the cluster parameter group to reject all non-SSL connections. Verify by attempting a connection with `sslmode=disable` and confirming it is refused ([Using SSL/TLS to encrypt a connection to a DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.SSL.html)).
- **Aurora MySQL**: Set `require_secure_transport = ON` in the cluster parameter group to reject all non-TLS connections. This is a dynamic parameter. No reboot is required ([Using SSL/TLS to encrypt a connection to a DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.SSL.html)).
- Configure clients to use `sslmode=verify-full` (PostgreSQL) or `--ssl-mode=VERIFY_IDENTITY` (MySQL) to validate both the certificate and hostname. `sslmode=require` encrypts the connection but does not prevent man-in-the-middle attacks ([Using SSL/TLS to encrypt a connection to a DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.SSL.html)).
- Monitor the RDS CA certificate expiration date. When AWS rotates the CA, clients must update their trust store. AWS announces CA rotations at least 6 months in advance via the RDS console and AWS Health Dashboard ([Rotating your SSL/TLS certificate](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.SSL-certificate-rotation.html)).

Improvement Plan:
- Audit the cluster parameter group for `rds.force_ssl` (PostgreSQL) or `require_secure_transport` (MySQL). Enable TLS enforcement if unset ([Using SSL/TLS to encrypt a connection to a DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.SSL.html)).
- Audit client connection strings for SSL mode. Replace `sslmode=prefer` or `sslmode=require` with `sslmode=verify-full` and distribute the RDS CA certificate bundle to all application hosts ([Using SSL/TLS to encrypt a connection to a DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.SSL.html)).

Risk Level: High
Tier: Core

---

### AASSEC03: VPC Deployment and Public Accessibility

Is the cluster deployed inside a VPC with the `PubliclyAccessible` flag set to `false` on every DB instance?

All Aurora clusters run inside a VPC. The risk is the `PubliclyAccessible` flag on each DB instance. When set to `true`, the instance receives a public IP address. If the subnet has an internet gateway route and the security group allows inbound from `0.0.0.0/0`, the database is reachable from the internet. Setting `PubliclyAccessible` to `false` restricts access to within the VPC, VPN, Direct Connect, or VPC peering.

Best Practices:
- Set `PubliclyAccessible = false` on every DB instance in the cluster (writer and readers). Verify with the `describe-db-instances` API or the RDS console ([Working with a DB instance in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)).
- Place the cluster in private subnets (no internet gateway route). Use a DB subnet group that references only private subnets ([Working with a DB instance in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)).
- For developer access from outside the VPC, use SSM Session Manager port forwarding or an EC2 bastion host instead of enabling public accessibility ([AWS Systems Manager Session Manager documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)).

Improvement Plan:
- Audit all DB instances for `PubliclyAccessible`. Set to `false` on any instance where it is `true`. This change takes effect immediately. No reboot required ([Working with a DB instance in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)).
- Enable the `rds-instance-public-access-check` AWS Config rule to detect instances with `PubliclyAccessible = true`. Route findings to the security team ([AWS Config managed rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)).

Risk Level: High
Tier: Core

---

### AASSEC04: Security Group Least Privilege

Do the security groups attached to the cluster allow inbound access only from authorized application security groups or specific CIDR ranges, and are all `0.0.0.0/0` inbound rules removed?

Security groups control network access to the Aurora cluster at the instance level. A `0.0.0.0/0` rule on port 3306 or 5432 exposes the database to every host that reaches the VPC: peered VPCs, VPN clients, and Direct Connect peers. Reference source security group IDs in inbound rules. Use CIDR ranges only when security group references are unavailable.

Best Practices:
- Configure inbound rules to allow access only from the security group IDs of application servers, Lambda functions, or RDS Proxy instances. Avoid CIDR-based rules when security group references are possible ([Amazon VPC security groups documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)).
- Remove all inbound rules with source `0.0.0.0/0` or `::/0` on the database port. If VPN or Direct Connect clients need access, add the specific VPN CIDR range rather than a wildcard ([Amazon VPC security groups documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)).
- Restrict outbound rules to the minimum required. Aurora clusters need outbound to AWS endpoints (CloudWatch, KMS, Secrets Manager) and optionally to external endpoints for Lambda or custom DNS. Block all other outbound traffic ([Amazon VPC security groups documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)).

Improvement Plan:
- Audit all security groups attached to the cluster. Identify inbound rules with source `0.0.0.0/0` or `/0` and replace with specific security group IDs or CIDR ranges ([Amazon VPC security groups documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)).
- Enable the `restricted-common-ports` AWS Config rule to detect unrestricted inbound access on database ports. Route findings to the security team ([AWS Config managed rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)).

Risk Level: High
Tier: Core

See also: AASSEC09

---

### AASSEC05: IAM Database Authentication

Is IAM database authentication enabled on the cluster, and do application workloads use IAM auth tokens instead of static database passwords?

IAM database authentication generates short-lived tokens (15-minute lifetime) using the caller's IAM credentials. The token replaces the static password in the connection string. IAM auth eliminates the need to store, distribute, or rotate database passwords. In Serverless v2, token validation throughput scales with ACU, so higher ACU supports more concurrent IAM-authenticated connections. IAM database authentication is supported for both Aurora PostgreSQL and Aurora MySQL.

Best Practices:
- Enable IAM database authentication by setting `EnableIAMDatabaseAuthentication = true`. This change takes effect immediately. No reboot required ([IAM database authentication for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.html)).
- Create database users that authenticate via IAM. For Aurora MySQL, use `CREATE USER 'app_user' IDENTIFIED WITH AWSAuthenticationPlugin AS 'RDS'`. For Aurora PostgreSQL, use `CREATE USER app_user; GRANT rds_iam TO app_user` ([IAM database authentication for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.html)).
- Grant the `rds-db:connect` IAM action scoped to the specific DB resource ID and database user in the IAM policy. Avoid wildcards in the resource ARN ([IAM database authentication for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.html)).
- Call `generate-db-auth-token` in the application before each connection or pool refresh. Cache the token for its 15-minute lifetime to reduce IAM endpoint calls ([IAM database authentication for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.html)).

Improvement Plan:
- Audit the cluster for IAM authentication status. Enable if disabled. Identify database users that still authenticate with static passwords and migrate to IAM auth ([IAM database authentication for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.html)).
- For workloads that cannot use IAM auth (legacy applications, third-party tools), use Secrets Manager managed rotation as a fallback (see AASSEC06) ([IAM database authentication for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.html)).

Risk Level: Medium
Tier: Core

---

### AASSEC06: Master User Credential Management

Is the master user password managed by AWS Secrets Manager with automatic rotation enabled, and is the master user restricted to administrative operations only?

The master user has full database privileges. Do not use the master user for routine application traffic. A password that never rotates remains valid indefinitely, extending exposure if compromised. Aurora supports Secrets Manager managed rotation. RDS handles the rotation lifecycle automatically with zero downtime. Reserve the master user for break-glass scenarios, schema migrations, and user provisioning.

Best Practices:
- Enable Secrets Manager managed rotation at cluster creation using `--manage-master-user-password` in `create-db-cluster` or `ManageMasterUserPassword: true` in CloudFormation. RDS creates the secret and manages the rotation Lambda automatically ([Managing the master user password with Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-secrets-manager.html)).
- Set the rotation interval to 7 days for production clusters (the default). After each rotation, fetch the new value from Secrets Manager ([Managing the master user password with Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-secrets-manager.html)).
- Create separate database users with scoped privileges for application workloads. Use the master user only for user provisioning, schema changes, and emergency access. Audit master user activity via slow query logs, `pgaudit` (PostgreSQL), or `server_audit_logging` (MySQL) ([Aurora MySQL security](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Security.html)).

Improvement Plan:
- If the master user password is in a config file, environment variable, or Parameter Store, migrate to Secrets Manager managed rotation. Run `modify-db-cluster --manage-master-user-password` to enable managed rotation on an existing cluster ([Managing the master user password with Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-secrets-manager.html)).
- Audit database activity for master user connections. Migrate any application using the master user to a scoped application user with IAM auth (AASSEC05) or a Secrets Manager rotated credential ([Aurora MySQL security](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Security.html)).

Risk Level: High
Tier: Core

See also: AASSEC05

---

### AASSEC07: IAM Least Privilege for RDS API Access

Do IAM policies for operators and CI/CD pipelines grant only the minimum required RDS API actions, and do they use resource-level conditions to scope access to specific clusters?

An IAM policy with `rds:*` on `Resource: *` lets anyone with that policy create, modify, or delete any Aurora cluster in the account. A compromised CI/CD pipeline with broad RDS permissions will delete clusters, modify configurations, and share snapshots with unauthorized accounts.

Best Practices:
- Scope IAM policies to the minimum required RDS actions. Application deployments typically need only `rds:DescribeDBClusters` and `rds:DescribeDBInstances`. Administrative roles need `rds:ModifyDBCluster` and `rds:CreateDBClusterSnapshot` scoped to specific cluster ARNs ([IAM policy actions for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/security_iam_service-with-iam.html)).
- Use IAM condition keys to restrict actions by cluster tag, engine type, or cluster identifier. For example, `rds:cluster-tag/Environment: production` limits the policy to clusters tagged as production ([IAM policy conditions for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/security_iam_service-with-iam.html)).
- Deny `rds:ModifyDBClusterSnapshotAttribute` and `rds:CopyDBClusterSnapshot` in all policies except those held by the DR team. These are the primary vectors for data exfiltration via snapshot sharing ([IAM policy actions for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/security_iam_service-with-iam.html)).

Improvement Plan:
- Use IAM Access Analyzer to identify IAM policies with broad RDS permissions. Replace `rds:*` with scoped action lists ([AWS IAM Access Analyzer documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)).
- Review CI/CD pipeline IAM roles for unnecessary RDS permissions. Remove `rds:DeleteDBCluster` from any pipeline that only reads cluster status ([AWS IAM Access Analyzer documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)).

Risk Level: Medium
Tier: Core

---

### AASSEC08: CloudTrail Control-Plane Audit

Is AWS CloudTrail enabled to capture all RDS control-plane API calls (cluster creation, deletion, modification, snapshot operations, parameter group changes)?

CloudTrail management events log every API call to the RDS control plane. A missing trail leaves no record of configuration changes, parameter group modifications, cross-account snapshot sharing, or cluster deletions. This covers control-plane operations only. For data-plane auditing (SQL statements) on Serverless v2, see AASOPS14.

Best Practices:
- Verify a CloudTrail trail is active in the account and region. Confirm it captures management events for the `rds` service ([Logging Amazon RDS API calls with CloudTrail](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/logging-using-cloudtrail.html)).
- Route CloudTrail logs to a centralized S3 bucket with object lock enabled and write access restricted to the CloudTrail service principal only ([AWS CloudTrail documentation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)).
- Create CloudWatch Logs metric filters on the CloudTrail log group to alert on sensitive control-plane operations including `DeleteDBCluster`, `ModifyDBCluster`, `ModifyDBClusterSnapshotAttribute` (snapshot sharing), and `RestoreDBClusterToPointInTime` ([Logging Amazon RDS API calls with CloudTrail](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/logging-using-cloudtrail.html)).

Improvement Plan:
- Audit the CloudTrail configuration for the account. Verify management events are captured and the trail is not paused ([AWS CloudTrail documentation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)).
- Add CloudWatch alarms for `DeleteDBCluster` and `ModifyDBClusterSnapshotAttribute` events. Route to the security team SNS topic ([Logging Amazon RDS API calls with CloudTrail](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/logging-using-cloudtrail.html)).

Risk Level: High
Tier: Core

---

### AASSEC09: Security Group Periodic Audit

Are security group rules for the Aurora cluster reviewed on a defined cadence to remove overly permissive inbound rules, and is AWS Config used to detect rule drift?

Security group rules correct at deployment can drift as the network topology evolves. Common drift examples include rules added during troubleshooting, broadened CIDRs for migrations, and stale entries from decommissioned peerings.

Best Practices:
- Review inbound rules quarterly. Remove CIDR ranges broader than required. Replace CIDR-based rules with security group ID references where possible ([Amazon VPC security groups documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)).
- Enable the `rds-sg-no-unrestricted-access` AWS Config rule (or `restricted-common-ports` for broader coverage) to detect unrestricted inbound access on database ports. Route findings to the security team ([AWS Config managed rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)).
- Track rule changes using CloudTrail events for `AuthorizeSecurityGroupIngress` and `RevokeSecurityGroupIngress`. Alert on any change to security groups attached to the cluster ([Amazon VPC security groups documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)).

Improvement Plan:
- Audit all security groups attached to the cluster. Document the business justification for each inbound rule. Remove any rule that lacks a current justification ([Amazon VPC security groups documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)).
- Enable AWS Config continuous compliance monitoring for the cluster's security groups. Configure SNS notifications when Config detects non-compliant rules ([AWS Config documentation](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)).

Risk Level: Medium
Tier: Core

See also: AASSEC04

---

### AASSEC10: RDS Proxy TLS and IAM Authentication

**[Workload-Specific: RDS Proxy]** Is TLS enforced between RDS Proxy and the Aurora cluster, and does the proxy use IAM authentication or Secrets Manager credentials rather than static passwords?

RDS Proxy sits between the application and the database, pooling and reusing connections. If TLS is not enforced between proxy and cluster, database traffic travels unencrypted within the VPC. The proxy authenticates to the database using credentials stored in Secrets Manager. Credentials stored outside Secrets Manager or left unrotated provide indefinite access, extending exposure if compromised.

Best Practices:
- Enable TLS enforcement on the RDS Proxy by setting `RequireTLS = true` in the proxy configuration. This encrypts all connections from the proxy to the Aurora cluster endpoint ([Using Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).
- Configure the proxy target group to reference Secrets Manager ARNs. Use the same managed rotation as the master user (AASSEC06) or create a dedicated proxy user with a separate rotated secret ([Using Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).
- Enable IAM authentication on the proxy endpoint so callers authenticate with IAM tokens. This covers the full path from application through proxy to database ([Using Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).

Improvement Plan:
- Audit the RDS Proxy for TLS enforcement. Enable `RequireTLS` if disabled ([Using Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)).
- Verify all Secrets Manager secrets referenced by the proxy have automatic rotation enabled. Rotate any secret not rotated within the interval ([AWS Secrets Manager documentation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)).

Risk Level: Medium
Tier: Workload-Specific [RDS Proxy]

---

### AASSEC11: Data API Authentication and Authorization

**[Workload-Specific: Data API]** For workloads using the RDS Data API, are IAM policies scoped to the minimum required Data API actions and the specific cluster ARN?

The RDS Data API provides HTTP-based SQL access, allowing applications (particularly Lambda functions) to execute SQL without managing persistent connections. Authentication is handled entirely through IAM. An overly broad IAM policy with `rds-data:*` on `Resource: *` lets the caller execute arbitrary SQL against any Data API-enabled cluster in the account.

Best Practices:
- Scope IAM policies to the specific Data API actions required: `rds-data:ExecuteStatement`, `rds-data:BatchExecuteStatement`, and `rds-data:BeginTransaction`. Avoid granting `rds-data:*` ([Using the Data API for Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)).
- Restrict the `Resource` element to the specific cluster ARN. Do not use wildcard resource ARNs ([Using the Data API for Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)).
- Grant the Data API caller `secretsmanager:GetSecretValue` scoped to the specific secret ARN holding the database credentials ([Using the Data API for Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)).

Improvement Plan:
- Audit IAM policies that grant `rds-data:*` actions. Replace with scoped action lists and cluster-specific resource ARNs ([Using the Data API for Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)).
- Use IAM Access Analyzer to identify principals with unintended Data API access ([AWS IAM Access Analyzer documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)).

Risk Level: Medium
Tier: Workload-Specific [Data API]

---

### AASSEC12: Cross-Account Snapshot Sharing Security

**[Workload-Specific: DR/multi-account]** If Aurora snapshots are shared across AWS accounts, is the customer-managed KMS key configured for cross-account decrypt access? Is snapshot sharing restricted to specific account IDs?

Aurora cluster snapshots inherit the encryption key from the source cluster. When sharing an encrypted snapshot cross-account, the recipient account must have `kms:Decrypt` and `kms:CreateGrant` permissions on the customer-managed KMS key. If the cluster uses the AWS-managed key (`aws/rds`), cross-account snapshot sharing is unavailable. Sharing with an unintended account risks data exfiltration.

Best Practices:
- Share snapshots only with specific AWS account IDs. Never set the snapshot attribute to `all` (public sharing). Use the `modify-db-cluster-snapshot-attribute` API with the `--values-to-add` parameter specifying exact account IDs ([Sharing a DB cluster snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-share-snapshot.html)).
- Update the KMS key policy to grant `kms:Decrypt` and `kms:CreateGrant` to the recipient account's IAM principal, scoped to the specific snapshot use case ([Sharing a DB cluster snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-share-snapshot.html)).
- In the recipient account, copy the shared snapshot to a locally owned KMS key before restoring. This removes the dependency on the source account's KMS key ([Copying a DB cluster snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-copy-snapshot.html)).

Improvement Plan:
- Audit shared snapshots via `describe-db-cluster-snapshot-attributes`. Verify no snapshot is shared with `all` (public). Remove sharing for account IDs that no longer need access ([Sharing a DB cluster snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-share-snapshot.html)).
- Add a CloudTrail metric filter for `ModifyDBClusterSnapshotAttribute` events. Alert the security team whenever snapshot sharing is modified ([Logging Amazon RDS API calls with CloudTrail](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/logging-using-cloudtrail.html)).

Risk Level: High
Tier: Workload-Specific [DR/multi-account]

See also: AASSEC01

---

## Anti-Patterns

1. **Omitting encryption at rest when creating a cluster.** Encryption cannot be enabled on an existing cluster. Retrofitting requires a new encrypted cluster and full data migration (AASSEC01).

2. **Leaving `PubliclyAccessible = true` on a production DB instance.** Combined with a permissive security group, this exposes the database endpoint to the internet. Verify `PubliclyAccessible` in every IaC template. Default values vary by tool (AASSEC03).

3. **Using the master user for routine application traffic.** The master user has full database privileges. Routine application use bypasses role-based access control and creates a permanent escalation path if the credential leaks (AASSEC06).

4. **Storing database passwords in configuration files or environment variables.** Static passwords do not expire, are hard to rotate across distributed applications, and risk being committed to version control. Use IAM auth or Secrets Manager instead (AASSEC05, AASSEC06).

5. **Granting `rds:*` on `Resource: *` to CI/CD pipeline IAM roles.** A compromised pipeline can delete clusters, share snapshots cross-account, or modify security-critical parameters (AASSEC07).

6. **Sharing an encrypted snapshot cross-account using the AWS-managed KMS key.** The AWS-managed key cannot be shared cross-account. The API call fails with an explicit error. Copy the snapshot with a customer-managed key and share the copy instead (AASSEC12).
