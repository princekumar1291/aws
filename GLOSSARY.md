# Working AWS glossary

This is a starting vocabulary, not a replacement for the detailed lessons. Definitions will be refined as the course reaches each concept.

| Term | Working meaning |
|---|---|
| Service | A named AWS product exposing capabilities through documented interfaces. |
| Resource | A particular thing created or managed through a service, such as one instance or bucket. |
| API | A defined interface for requesting operations and receiving results. |
| Control plane | The interfaces and mechanisms for managing a service's configuration and resources. |
| Data plane | The path providing the service's primary workload function. |
| Principal | The identity making a request; the precise form matters during authorization. |
| Authentication | Establishing the identity associated with a request. |
| Authorization | Deciding whether that identity may perform the requested action in its context. |
| Account | An AWS resource-ownership and administrative boundary; organizational controls can apply above it. |
| Region | A geographic AWS deployment area containing multiple Availability Zones. |
| Availability Zone | A location within a Region made up of one or more discrete data centers. |
| Blast radius | The set of users, systems, or data affected by a particular failure or change. |
| State | Information that must persist or be reconstructed for the system to behave correctly. |
| Desired state | A description of how a system should be configured. |
| Observed state | What inspection and telemetry show the system is doing now. |
| RPO | Recovery point objective: how much data loss over time the business can tolerate. |
| RTO | Recovery time objective: how long the business can tolerate recovery taking. |
| Idempotency | An operation or workflow property that permits retries without an additional unintended effect. |
| Least privilege | Granting the permissions needed for the task, with appropriate scope and conditions. |
| Failure domain | A boundary within which one failure can affect multiple components. |
| AZ ID | A consistent identifier for the same physical Availability Zone across AWS accounts. |
| Regional resource | A resource scoped to the Region where it is created; inspect its own service behavior. |
| Zonal resource | A resource with placement in one Availability Zone. |
| Redundancy | Additional components or copies intended to preserve required behavior under specified failures. |
| Failover | Switching to an alternative component or environment when the active one cannot serve the requirement. |
| Availability | Whether the required operation can be completed when needed. |
| Durability | Retention of stored information despite relevant failure scenarios. |
| AWS CLI profile | Local name for configuration that can select a credential source and default Region. |
| Credential provider | Mechanism that retrieves credentials for a client. |
| STS | AWS Security Token Service, which can issue temporary credentials and identify a caller. |
| Role session | Temporary identity obtained when a role is assumed. |
| MFA | Multi-factor authentication, which requires distinct kinds of evidence at sign-in. |
| Cost budget | A spending target evaluated against selected cost data. Email alerts alone do not cap usage. |
| IAM | AWS Identity and Access Management, for managing identities and access to AWS resources. |
| IAM user group | A collection of IAM users used to assign permissions. The group cannot make requests. |
| Federation | Access based on identity evidence from a trusted provider. |
| Permission set | An IAM Identity Center access configuration used to provision roles in assigned accounts. |
| OIDC | OpenID Connect, an identity protocol used here for workload federation. |
| Instance profile | A container for an IAM role associated with an EC2 instance. |
| IMDS | Instance Metadata Service, which can provide temporary credentials for an attached application role. |
| Identity-based policy | A permissions policy attached to an IAM user, group or role. |
| Statement | A policy rule with an effect, a scope and optional conditions. |
| Implicit deny | Access fails because a required grant is missing, with no applicable explicit deny. |
| Explicit deny | An applicable Deny statement blocks the request even if another statement allows it. |
| Condition key | A named request context value such as aws:SecureTransport that a policy can test. |
| Trust policy | A resource-based policy on an IAM role specifying who may assume it and under which conditions. |
| iam:PassRole | Permission AWS checks when a caller assigns an IAM role to a service. |
| Role chaining | Using credentials from one role session to assume another role. |
| Session policy | An optional policy that can narrow the permissions available through an assumed role’s identity policies. |
| Resource-based policy | A policy attached to a resource that identifies principals and the actions it allows or denies. |
| Permissions boundary | A managed policy limiting what identity-based policies can grant to a user or role. |
| Organizational unit (OU) | A group of AWS accounts or nested OUs that can inherit organization policies. |
| Service control policy (SCP) | An AWS Organizations policy limiting permissions for principals in member accounts. |
| Resource control policy (RCP) | An AWS Organizations policy limiting access to supported resources in member accounts. |
| ID token | A signed token from an identity provider containing claims about the authenticated identity. |
| Claim | A named fact in a token, such as the Git reference that triggered a workflow. |
| Issuer (iss) | The identity provider that issued a token. |
| Audience (aud) | The intended recipient of a token. |
| Subject (sub) | The identity described by a token within the issuer’s scope. |
| CloudTrail | AWS service that records account activity, including supported API calls. |
| Management event | A record of a control plane operation, such as assuming an IAM role. |
| Data event | A record of a resource operation, such as reading an S3 object, when collected. |
| Request ID | A service-generated identifier used to correlate a request with logs. |
| IAM Policy Simulator | A tool that evaluates permissions for selected policy inputs without performing the simulated operation. |

[Day 9](02_iam/09_day_iam_troubleshooting_and_an_integrated_access_lab/DOCS.md) compares policy decisions with S3 responses during a failed release.

[Day 8](02_iam/08_day_cross_account_access_oidc_conditions_and_least_privilege/DOCS.md) applies these terms to GitHub Actions federation and production releases.

[Day 7](02_iam/07_day_resource_policies_permission_boundaries_and_organization_policies/DOCS.md) traces a failed rollback through these controls.

[Day 6](02_iam/06_day_roles_trust_policies_sts_and_temporary_credentials/DOCS.md) traces role assignment, assumption and credential refresh.

[Day 5](02_iam/05_day_policy_json_and_the_basics_of_policy_evaluation/DOCS.md) applies these terms to S3 releases and rollback.

[Day 4](02_iam/04_day_principals_identities_authentication_and_federation/DOCS.md) connects these concepts in a release workflow.

Foundational definitions are introduced with official references in [Day 1](01_aws_foundations/01_day_aws_as_an_api_driven_platform/DOCS.md#day-1), [Day 2](01_aws_foundations/02_day_accounts_regions_availability_zones_and_failure_boundaries/DOCS.md#day-2) and [Day 3](01_aws_foundations/03_day_learning_account_cli_identity_and_cost_visibility/DOCS.md#day-3). Terms used in later modules receive service-specific treatment there.

