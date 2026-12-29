# Day 7 — Resource policies, permission boundaries, and organization policies

Your deployment succeeds. Ten minutes later, the application starts returning errors. You trigger a rollback and see this in the deployment log.

```text
10:00  OrdersRuntime  GetObject  releases/v42/orders-service.zip  200 OK
10:10  OrdersRuntime  GetObject  releases/v41/orders-service.zip  403 AccessDenied
10:11  OrdersRuntime  GetObject  releases/v42/orders-service.zip  200 OK
```

You open the IAM role. Its policy explicitly allows both files.

**How can S3 deny an action that IAM allows?** And why would adding another `Allow` fail to restore rollback?

## 1. What we will learn

- Trace one request from an assumed role to an Amazon S3 object.
- Identify which policies can grant access and which can only limit it.
- Explain why a bucket policy can grant access even when the role policy is silent.
- Calculate the effect of a permissions boundary and inherited AWS Organizations policies.
- Diagnose two independent reasons for the same 403 and verify a safe recovery.

## 2. Reconstruct the exact request

Day 6 explained how Amazon EC2 obtained temporary credentials for `OrdersRuntime`. Today those credentials work. The question is whether the resulting session may read **this object**.

| Request field | Evidence in this fictional incident |
|---|---|
| Principal making the call | `arn:aws:sts::111111111111:assumed-role/OrdersRuntime/i-0123456789abcdef0` |
| IAM role behind the session | `arn:aws:iam::111111111111:role/OrdersRuntime` |
| Action | `s3:GetObject` |
| Resource | `arn:aws:s3:::orders-production-deployments/releases/v41/orders-service.zip` |
| Context | HTTPS, same member account owns the role and bucket |

An Amazon Resource Name (ARN) identifies an AWS resource or principal. Notice the two different ARNs above. The role persists across deployments. The session represents a particular use of that role.

Assume both keys exist, the bucket owner owns both objects, and S3 manages the encryption keys. We request the current object at each key. `v41` and `v42` are directory-like parts of the key, so neither request supplies an S3 version ID. There is no session policy or endpoint restriction in this incident.

**What does the second successful v42 read prove?** The application can reach S3 and authenticate for that read. It tells us very little about a policy that matches only v41.

## 3. Where can the permission come from?

### 3.1 An identity-based policy follows the role

Here is the relevant statement from the role’s policy.

```json
{
  "Sid": "ReadReleaseAndRollback",
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": [
    "arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip",
    "arn:aws:s3:::orders-production-deployments/releases/v41/orders-service.zip"
  ]
}
```

There is no `Principal` field. Attaching the policy to the role identifies who receives the permission. Both reads match this statement. Neither an upload nor a read of v43 matches it.

### 3.2 A resource-based policy belongs to the bucket

Now run a separate thought experiment. Remove the role’s read grant, assume all applicable limits permit the read, and put this policy on the bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrdersRuntimeToReadV42",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:role/OrdersRuntime"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip"
    }
  ]
}
```

The bucket policy needs a `Principal` because the bucket can receive requests from many identities. The object ARN specifies exactly which data this statement covers.

| Same-account experiment | v42 | v41 |
|---|---|---|
| Only the original role grant | Allow | Allow |
| Only the bucket grant above | Allow | Implicit deny |
| Both grants together | Allow | Allow |

The third row is easy to get wrong. A bucket policy that **allows only v42 in one statement** does not prohibit reads of v41 granted elsewhere. For this same-account S3 example, one matching grant is sufficient when all applicable limits permit it. [AWS policy evaluation rules](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html) and [S3 bucket policy examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html) explain the underlying behavior.

For a **direct cross-account** read by a role in account A from a bucket in account B, both sides must authorize the request. If the caller first assumes a role in B, evaluate the subsequent S3 read using that new role session. The account that started the deployment can differ from the account making the read. [AWS cross-account evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html)

## 4. Why the permissions boundary changes rollback

Return to the incident. Restore the original role grant for both files. The platform team has attached this managed policy as the role’s **permissions boundary**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ApprovedRuntimeRead",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip"
    }
  ]
}
```

A boundary sets the maximum permissions that identity-based policies can grant to an IAM user or role. This lets a platform team delegate policy maintenance while limiting what those policies can authorize. The team must also control who can change or remove the boundary.

For the identity-based grant, take the intersection.

```text
Role allows       {v41, v42}
Boundary allows   {v42}
Surviving reads   {v42}
```

- **v41** fails because the boundary has no matching allow. This is an implicit deny.
- **v42** passes this check because both policies allow it.
- Removing the role grant would leave no permission from this pair. The boundary grants nothing on its own.

Attaching a policy as a boundary changes its function even when the JSON is identical. During an incident, inspect **how the policy is attached**. [AWS permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)

### 4.1 Why the principal in a bucket policy matters

Suppose a reviewer proposes granting v41 in the bucket policy. Keep the same boundary and assume no explicit denies for this comparison.

| Same-account bucket grant names | Does the boundary’s omission of v41 block that grant? |
|---|---|
| IAM role ARN in `Principal` | Yes. The grant to the role remains subject to its boundary. |
| Exact assumed-role session ARN in `Principal` | No. The grant goes directly to that session. |

In the second case, an implicit deny in an identity policy, boundary or session policy does not limit that direct session grant. **An applicable explicit deny still wins.** Organization controls still apply. This is why reviewing just the IAM role can miss effective permissions. The distinction here concerns exact ARNs in `Principal`. Wildcard principals with conditions have separate rules. [AWS rules for role and session principals](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html)

## 5. The second reason rollback fails

The storage team shows you another statement in the bucket policy.

```json
{
  "Sid": "QuarantineV41",
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::orders-production-deployments/releases/v41/orders-service.zip"
}
```

Read the effect first. The wildcard makes this **deny** apply to every principal for the specified read. It grants no public access. The exact key explains why v42 still works.

```mermaid
flowchart TD
    A["Read v41"] --> B{"Bucket quarantine matches?"}
    B -->|Yes| C["Explicit deny"]
    B -->|No| D{"Boundary allows v41?"}
    D -->|No| E["Implicit deny"]
    D -->|Yes| F["Role grant permits read"]
```

This is a diagnostic shortcut for our incident. The role grant is fixed and all other controls permit the request. The first branch gives a sufficient reason to deny. It can hide a second problem.

| Change from the original incident | Boundary permits v41 | Quarantine applies | Result |
|---|---|---|---|
| None | No | Yes | Denied |
| Expand only the boundary | Yes | Yes | Denied |
| Clear only the quarantine | No | No | Denied |
| Both conditions resolved | Yes | No | Allowed |

**Before changing access**, find out why v41 was quarantined before planning a rollback. If the artifact is unsafe, keep the deny and use an approved recovery build. A successful download would prove access, never artifact safety.

## 6. What changes inside AWS Organizations?

### 6.1 A service control policy follows the caller’s account

A service control policy (SCP) limits what principals in member accounts can do. An organizational unit (OU) groups accounts so they can inherit policies. Trace the path for our ordinary workload role.

```mermaid
flowchart TD
    R["Organization root - FullAWSAccess"] --> P["Production OU - EC2 only"]
    P --> A["Account 111111111111 - FullAWSAccess"]
    A --> W["OrdersRuntime"]
    W -->|GetObject| S["S3 object"]
```

Assume the OU’s only SCP permits EC2 actions. The root and account permit S3, but the OU does not. **The read fails even with administrator permissions on the role.**

Work through an SCP path in two steps.

1. At each level, combine the matching allows from the SCPs attached there. At least one must cover the request at **every** level from root through each OU to the account.
2. A matching explicit deny anywhere on that path blocks the request. A child account cannot override it.

A common configuration mistake is attaching an EC2-only allow policy alongside `FullAWSAccess` at the same OU. The broader allow still covers S3. In the diagram, the restricted OU policy replaced that broader allow.

SCPs grant no permissions. They do not restrict management-account principals or service-linked roles. See [SCP evaluation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html) and [SCP scope and exceptions](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html).

### 6.2 A resource control policy follows the resource’s account

A resource control policy (RCP) limits access to supported resources in member accounts, including S3 resources. It can restrict a request from a principal outside your organization.

Imagine an external partner reading your bucket directly. Your organization’s SCP on the bucket account does not govern that external role. An applicable RCP on the bucket account can deny the read even when the partner’s identity policy and your bucket policy both allow it.

With RCPs enabled, AWS attaches `RCPFullAWSAccess` throughout the hierarchy. It cannot be detached. Look for applicable denies on the resource’s path. The default policy grants no access by itself. [RCP scope](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html) and [RCP evaluation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps_evaluation.html)

## 7. Practical walkthrough and troubleshooting

Open the [Day 7 console practical](https://github.com/princekumar1291/aws/blob/main/02_iam/07_day_resource_policies_permission_boundaries_and_organization_policies/PRACTICAL.md). Use Custom mode in IAM Policy Simulator for the boundary check.

1. Predict the result for each of the four quarantine and boundary combinations in Section 5.
2. Compare the simulated boundary decision with the bucket deny statement. Evaluate both blockers together on paper.
3. Compare an EC2-only OU with one that also has `FullAWSAccess`. Explain the change without modifying the role.
4. Test a recovery that permits approved reads while rejecting v43 and an upload.

In a real incident, capture the principal, action, exact resource, request time and request ID. Compare one successful request with one failure. Check the identity and bucket grants, boundary, session policy, caller’s SCP path and resource’s RCP path.

S3 can include extra denial context for eligible requests. It may report only one policy type or reason even when several apply. If the policies appear correct, check the actual key, endpoint policy and any additional AWS Key Management Service permissions required by the object’s encryption. [Troubleshooting S3 403 errors](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-403-errors.html)

## 8. Check your understanding

1. A bucket policy allows v42. The same-account role policy allows v41. All limits permit both. Can the role read v41?
2. A boundary permits v42. Neither the role nor the bucket grants the read. What happens?
3. The storage team clears the quarantine and rollback still fails. Which fact from our incident explains it?
4. A partner outside your organization reads your bucket directly. Which organization policy on your side can restrict that read?

### Answer guide

1. **Yes.** The role supplies a grant. The bucket’s v42 statement is silent about v41.
2. **Implicit deny.** A boundary cannot supply the missing grant.
3. **The boundary still omits v41.** Removing one blocker leaves the other in effect.
4. **An RCP.** It applies to the supported resource in your member account.

## 9. Key takeaways

When you see `AccessDenied`, ask three questions in order.

- **Who made this exact request?** Identify the active session and both accounts.
- **Where does the grant come from?** Identify the matching statement and whom it names.
- **What can still block it?** Check applicable limits and explicit denies, then verify both intended access and prohibited operations.

**Day 8** will use these rules to design cross-account deployment access with OpenID Connect (OIDC), trust conditions and least privilege.
