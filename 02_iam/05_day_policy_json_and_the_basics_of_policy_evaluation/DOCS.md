# Day 5 — Policy JSON and the basics of policy evaluation

**Module 02 — IAM and STS**

Yesterday, the EC2 application could read release 41 but failed to download release 42. The application was using the correct role, `OrdersRuntime`. Its permissions covered the old release path.

A teammate proposes this change.

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::orders-production-deployments/releases/*"
}
```

**Would you approve this change?**

It fixes the immediate download. It also allows the application to read release 43 when someone uploads it, along with debug files and other objects under `releases/`.

If the deployment requirement is “read the current release and retain one rollback release,” the proposed permission is too broad. Today we’ll write the narrower policy and prove exactly which requests it matches.

---

## 1. What we will learn

| Skill | What you should be able to do |
|---|---|
| Read policy JSON | Explain every field in a permissions policy. |
| Match a request | Check the action, resource and conditions together. |
| Predict the decision | Distinguish allow, implicit deny and explicit deny. |
| Review a deployment | Preserve rollback access and catch unintended permissions. |
| Troubleshoot S3 | Explain why a download can succeed while listing fails. |

**Prerequisites** — Day 4’s distinction between a role and a role session. Use IAM Policy Simulator in an authorized sandbox or follow the decision tables.

## 2. Start with the request

Before opening the policy editor, write down what the application actually needs to do.

| Request detail | Example |
|---|---|
| Principal | A session of the `OrdersRuntime` role |
| API operation | S3 `GetObject` |
| IAM action | `s3:GetObject` |
| Bucket | `orders-production-deployments` |
| Object key | `releases/v42/orders-service.zip` |
| Transport | HTTPS, so `aws:SecureTransport` is true |

Read the S3 path from left to right. The fictional bucket `orders-production-deployments` holds deployments for the Orders service in production. The prefix `releases/v42/` identifies release 42, and `orders-service.zip` is the deployable archive.

The resource for this request is the **object ARN**.

```text
arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip
```

The application already knows the key. It can request that object directly. It has no requirement to browse the bucket, upload a replacement or delete an older release.

### Assumptions for today

The role and general-purpose S3 bucket are in the same account. The application requests the current contents of a key without specifying an S3 version ID. The objects exist and use S3-managed encryption keys. Assume no other policies grant or restrict access.

These assumptions let us isolate the role’s permissions. Real decisions can also involve bucket policies, session policies, permissions boundaries, organization policies and other controls. We’ll study how those interact on Day 7. [AWS policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

---

## 3. Write the permissions policy

Here is the complete **identity-based policy** for our fictional runtime role. The first statement allows two exact downloads. The second explicitly denies reads under the release prefix when the request does not use TLS.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadApprovedReleases",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": [
        "arn:aws:s3:::orders-production-deployments/releases/v41/orders-service.zip",
        "arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip"
      ]
    },
    {
      "Sid": "DenyInsecureReleaseReads",
      "Effect": "Deny",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::orders-production-deployments/releases/*",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

Read each statement as a sentence.

- **ReadApprovedReleases** — Allow this role to read either of these two objects.
- **DenyInsecureReleaseReads** — Deny this role permission to read any object under `releases/` over an insecure connection.

The second statement applies to this role. Other callers, such as the publisher, do not inherit it. It also covers only `GetObject`. Do not treat it as a bucket-wide transport rule.

### 3.1 Understand every field

| Field | Meaning | Common mistake |
|---|---|---|
| `Version` | IAM policy language version | Replacing it with today’s date |
| `Statement` | One or more rules | Assuming the first match ends evaluation |
| `Sid` | Optional statement identifier, unique within this IAM policy | Expecting the name to enforce behavior |
| `Effect` | `Allow` or `Deny` when the statement matches | Treating a failed condition as a deny |
| `Action` | Permission being evaluated | Guessing it from a CLI command name |
| `Resource` | ARN or ARNs the statement covers | Supplying a bucket ARN for an object read |
| `Condition` | Additional tests on the request context | Assuming a condition in one statement restricts every other statement |

`2012-10-17` is the current IAM policy language version. You keep it when editing the policy. Git history or IAM managed policy versions track revisions separately. [Policy elements](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html) · [Version](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_version.html) · [Sid](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_sid.html)

### 3.2 Why is there no Principal field?

The policy is attached to `OrdersRuntime`. That attachment tells AWS whose permissions the document describes. An identity-based policy cannot contain a `Principal` element.

A role’s **trust policy** answers a different question. Who may assume the role? That policy names trusted principals. The permissions policy above governs requests made using the resulting role credentials. [AWS Principal reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html)

---

## 4. How a statement matches a request

For the statements we wrote, all three checks must pass.

```mermaid
flowchart TD
    A{"Does the action match?"} -->|Yes| R{"Does any resource match?"}
    A -->|No| Skip["Statement does not apply"]
    R -->|No| Skip
    R -->|Yes| C{"Are all required conditions satisfied?"}
    C -->|No| Skip
    C -->|Yes| E["Statement contributes its Allow or Deny"]
```

An absent `Condition` adds no extra test. Within the first statement, either listed object ARN can match. The caller does not need to request both objects.

### 4.1 Trace a secure download of release 42

| Check | ReadApprovedReleases | DenyInsecureReleaseReads |
|---|---|---|
| Does `s3:GetObject` match? | Yes | Yes |
| Does the v42 object ARN match? | Yes, exact ARN | Yes, wildcard |
| Does the condition pass? | No condition required | No, the request used TLS |
| Statement result | Allow | Does not apply |

**Final decision — Allow.** The word `Deny` appears in the policy, but its condition is false for this request.

### 4.2 Change only the transport

Keep the same caller, action and object. Model a request where `aws:SecureTransport` is false.

The first statement still allows the read. The second now matches as well. An applicable explicit deny overrides the allow.

**Final decision — Explicit deny.** Moving the allow to the bottom of the document changes nothing. Set this condition in the simulator. There is no reason to send a real request over insecure transport.

[AWS global condition keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-securetransport) · [Condition operators](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html)

## 5. Allow, implicit deny and explicit deny

For today’s same-account model, use this decision tree after determining which statements apply.

```mermaid
flowchart TD
    Request["Collect matching statements"] --> D{"Any matching Deny?"}
    D -->|Yes| Explicit["Explicit deny"]
    D -->|No| A{"Any matching Allow?"}
    A -->|Yes| Allow["Allow"]
    A -->|No| Implicit["Implicit deny"]
```

| Decision | Why it happened | What to investigate |
|---|---|---|
| Allow | A matching allow exists and there is no matching deny | Verify the intended operation succeeds. |
| Implicit deny | No matching allow exists in this model | Check for an incorrect action, ARN or condition before adding access. |
| Explicit deny | A deny statement matches | Find the matching restriction and understand its purpose. Another allow cannot override it. |

### 5.1 Predict six decisions

| Request | TLS | Matching statements | Decision |
|---|---|---|---|
| Read v41 for rollback | Yes | Allow | Allow |
| Read v42 for deployment | Yes | Allow | Allow |
| Read v43 | Yes | None | Implicit deny |
| Read v42 | No | Allow and Deny | Explicit deny |
| Read v43 | No | Deny | Explicit deny |
| Upload v42 | Yes | None | Implicit deny |

Look closely at the two v43 requests. Both fail, but for different reasons. Adding v43 to the allow list would enable its secure download. The insecure download would remain denied.

[AWS explanation of implicit and explicit denies](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_AccessPolicyLanguage_Interplay.html)

---

## 6. Why a download can work while listing fails

An engineer runs a bucket listing and gets `AccessDenied`. The application downloads its release successfully. How can both observations be correct?

| S3 API operation | IAM permission for this example | Resource |
|---|---|---|
| `GetObject` | `s3:GetObject` | Object ARN |
| `HeadObject` | `s3:GetObject` | Object ARN |
| `ListObjectsV2` | `s3:ListBucket` | Bucket ARN |
| `PutObject` | `s3:PutObject` | Object ARN |

Compare the resource shapes.

```text
Bucket       arn:aws:s3:::orders-production-deployments
All objects  arn:aws:s3:::orders-production-deployments/*
One object   arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip
```

The trailing `/*` changes the resource being matched. It does not include the bucket itself. Also, the API operation and IAM action can have different names. Searching for an `s3:ListObjectsV2` permission will lead you in the wrong direction.

If the application genuinely needs to discover releases, design a separate `s3:ListBucket` statement on the bucket ARN and consider restricting the requested prefix using `s3:prefix`. Listing permission alone does not grant access to object contents.

[S3 API operations and required permissions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-with-s3-policy-actions.html) · [S3 condition examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/amazon-s3-policy-keys.html)

### 6.1 Release number versus S3 version ID

In `releases/v42/orders-service.zip`, the characters `v42` are part of the key chosen by your deployment process. A request for a specific S3 object version using `versionId` generally requires `s3:GetObjectVersion`. These are different ways of identifying content.

An exact key grant also does not guarantee immutable content. If the publisher replaces the bytes at that key, the runtime can read the new current contents under the same permission. [S3 GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html)

## 7. Two policy review mistakes

### Mistake 1 — Pairing actions and resources by array position

Suppose you want the runtime to read a release and upload a report. A reviewer sees this statement.

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": [
    "arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip",
    "arn:aws:s3:::orders-production-deployments/reports/deployment-status.json"
  ]
}
```

AWS does not pair action one with resource one. Both actions support object resources, so all four combinations match.

Follow the two arrows from each action. The `PutObject` arrow to `orders-service.zip` shows why this statement also allows the runtime to overwrite the release archive.

```mermaid
flowchart LR
    subgraph Actions
        Get("s3:GetObject")
        Put("s3:PutObject")
    end
    subgraph Resources
        Archive("orders-service.zip")
        Report("deployment-status.json")
    end

    Get -->|Allowed| Archive
    Get -->|Allowed| Report
    Put -->|Allowed| Archive
    Put -->|Allowed| Report

    classDef action fill:#1b2538,stroke:#39455c,color:#ffffff
    classDef resource fill:#1c2920,stroke:#3a493d,color:#ffffff
    class Get,Put action
    class Archive,Report resource
```

| Action | Release archive | Report |
|---|---|---|
| GetObject | Intended | Unintended |
| PutObject | **Unintended overwrite** | Intended |

Use two statements when each action needs a different resource. The practical has you write and test that correction.

### Mistake 2 — Assuming a conditional allow constrains every grant

Imagine we remove the explicit deny and put a TLS requirement on the allow instead. With only that conditional allow, an insecure read has no match and is implicitly denied.

Now another policy grants the same read without a condition. In our model, that second grant allows the insecure request. A matching explicit deny would have prevented it.

**A condition controls the statement that contains it.** When reviewing a change, examine other applicable grants as well.

---

## 8. Practical — test the policy in the console

Open the [Day 5 practical](https://github.com/princekumar1291/aws/blob/main/02_iam/05_day_policy_json_and_the_basics_of_policy_evaluation/PRACTICAL.md). Use **IAM → Policy simulator → Custom** to test the two-statement policy.

1. Predict the six decisions in section 5 before running the simulation.
2. Run the baseline and compare the matching statement IDs with your predictions.
3. Reverse the statements. Every decision should stay the same.
4. Add a second allow for v43. Its secure read should succeed and its insecure read should still fail.
5. Split the overly broad statement from section 7. Confirm that the runtime can read the release and write the report while the opposite operations remain unavailable.

The simulator evaluates the supplied inputs without touching the objects. Check actual role and resource controls separately.

## 9. How to investigate a real AccessDenied

Start with the failed operation and collect evidence before editing permissions.

1. **Caller** — Confirm the identity from the same credential context as the failing process.
2. **Operation** — Identify the actual API call. A deployment tool may list objects before downloading one.
3. **Target** — Compare the exact bucket and key, including capitalization. [S3 object keys are case-sensitive](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html).
4. **Context** — Check the conditions on each relevant statement.
5. **Other controls** — Inspect applicable resource policies, boundaries, session restrictions, organization controls and encryption requirements.
6. **Retest** — Verify the intended operation and confirm that an unrelated operation remains forbidden.

A generic S3 403 alone cannot tell you which policy decision occurred. A missing key can also produce a 403 when the caller lacks listing permission. Use [IAM Access Analyzer policy validation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html) to catch policy grammar issues and review findings, then test the intended behavior separately.

---

## 10. Interview and revision questions

1. Why does the policy use `2012-10-17` even when you edit it today?
2. Can you add `Principal` to the role’s identity-based permissions policy?
3. Does a failed condition on an allow create an explicit deny?
4. Can an exact allow override a broader matching deny?
5. Why can a known object download succeed while listing fails?
6. What extra access can a combined read/write statement accidentally grant?
7. When v43 goes live and v42 becomes the rollback release, which tests should change?

### Answer guide

1. The date identifies the policy language version.
2. No. The attachment identifies whose permissions the policy describes.
3. No. That statement does not apply. Other statements still matter.
4. No. A matching explicit deny wins regardless of statement order or specificity.
5. Listing requires a separate bucket-level permission.
6. It can permit overwriting the release and reading the report.
7. Secure reads of v42 and v43 should succeed. Retire v41 access if rollback no longer requires it. Insecure reads and unauthorized writes should still fail.

## 11. Key takeaways

- Write down the caller, action, resource and context before writing JSON.
- Match statements individually, then evaluate their combined effect.
- Treat rollback access and forbidden operations as part of your release tests.

**Day 6 — Roles, trust policies, STS, and temporary credentials.** We’ll move one step earlier in the request path and investigate how a caller obtains the `OrdersRuntime` session in the first place.
