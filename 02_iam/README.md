# 02 — IAM and STS

**Folder** — `02_iam` · **Prerequisite** — [AWS foundations](../01_aws_foundations/README.md)

Reason about who can do what, on which resource, under which conditions, and diagnose denied requests.

## Day names, topics and folders

| Day | Topic | Day folder | Status |
|---|---|---|---|
| Day 4 | Principals, identities, authentication, and federation | `04_day_principals_identities_authentication_and_federation` | Presented, practice and understanding unconfirmed |
| Day 5 | Policy JSON and the basics of policy evaluation | `05_day_policy_json_and_the_basics_of_policy_evaluation` | Presented, practice and understanding unconfirmed |
| Day 6 | Roles, trust policies, STS, and temporary credentials | `06_day_roles_trust_policies_sts_and_temporary_credentials` | Presented, practice and understanding unconfirmed |
| Day 7 | Resource policies, permission boundaries, and organization policies | `07_day_resource_policies_permission_boundaries_and_organization_policies` | Presented, practice and understanding unconfirmed |
| Day 8 | Cross-account access, OIDC, conditions, and least privilege | `08_day_cross_account_access_oidc_conditions_and_least_privilege` | Presented, practice and understanding unconfirmed |
| Day 9 | IAM troubleshooting and an integrated access lab | `09_day_iam_troubleshooting_and_an_integrated_access_lab` | Presented, practice and understanding unconfirmed |

## Day 4 — Principals, identities, authentication, and federation

- [Detailed lesson](04_day_principals_identities_authentication_and_federation/DOCS.md) — follow an engineer, a GitHub Actions publisher and an EC2 application through the same release.
- [Practical](04_day_principals_identities_authentication_and_federation/PRACTICAL.md) — use IAM Policy Simulator to diagnose a version mismatch, test least privilege and plan for rollback. An optional caller check uses an existing learning profile.

## Day 5 — Policy JSON and the basics of policy evaluation

- [Detailed lesson](05_day_policy_json_and_the_basics_of_policy_evaluation/DOCS.md) — match S3 requests to IAM statements and distinguish implicit from explicit deny.
- [Practical](05_day_policy_json_and_the_basics_of_policy_evaluation/PRACTICAL.md) — test the policy in the IAM console, catch an overly broad grant and separate release reads from report writes.

## Day 6 — Roles, trust policies, STS, and temporary credentials

- [Detailed lesson](06_day_roles_trust_policies_sts_and_temporary_credentials/DOCS.md) — compare EC2 instance profiles with explicit role assumption and trace the resulting session.
- [Practical](06_day_roles_trust_policies_sts_and_temporary_credentials/PRACTICAL.md) — inspect role trust and CloudTrail records and distinguish failed assumption, expired credentials and denied resource access.

## Day 7 — Resource policies, permission boundaries, and organization policies

- [Detailed lesson](07_day_resource_policies_permission_boundaries_and_organization_policies/DOCS.md) — diagnose an S3 rollback failure and trace grants, permissions boundaries and organization policies.
- [Practical](07_day_resource_policies_permission_boundaries_and_organization_policies/PRACTICAL.md) — test a draft boundary, review the bucket deny and inherited controls and verify approved and prohibited operations.

## Day 8 — Cross-account access, OIDC, conditions, and least privilege

- [Detailed lesson](08_day_cross_account_access_oidc_conditions_and_least_privilege/DOCS.md) — follow a GitHub Actions job into AWS, compare direct federation with role chaining and scope release writes.
- [Practical](08_day_cross_account_access_oidc_conditions_and_least_privilege/PRACTICAL.md) — review OIDC trust and simulate writes to separate staging and production buckets.

## Day 9 — IAM troubleshooting and an integrated access lab

- [Detailed lesson](09_day_iam_troubleshooting_and_an_integrated_access_lab/DOCS.md) — correlate two S3 failures with role sessions, policy results and exact object keys.
- [Practical](09_day_iam_troubleshooting_and_an_integrated_access_lab/PRACTICAL.md) — correlate sample CloudTrail events and test allowed and denied operations in the console.

All six IAM lessons have been presented. Day 10 begins VPC networking with CIDR, IP addressing and subnets. Future day folders are created on request.

[Course roadmap](../ROADMAP.md) · [Learning progress](../PROGRESS.md)
