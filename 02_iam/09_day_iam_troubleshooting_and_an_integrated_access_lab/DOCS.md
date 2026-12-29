# Day 9 — IAM troubleshooting and an integrated access lab

Two alerts arrive during the same Orders deployment. Both say `403 Forbidden`. One engineer proposes adding S3 read access to the deployment role. Another suggests waiting for S3 to finish propagating the upload.

Before changing anything, look at this fictional timeline. Times are in UTC.

```text
09:00:00  GitHub Actions   AssumeRoleWithWebIdentity   Success
09:00:08  Publisher        PutObject                   200
09:00:09  Publisher        HeadObject                  403   request P9
09:00:12  EC2 runtime      HeadObject                  403   request R9
```

**Can one upload succeed and both checks fail for different reasons?** Your job is to explain each failure and restore the release with the smallest justified change.

## 1. What we will learn

Days 4–8 covered identities, policies, role sessions, organization controls and GitHub federation. By the end of this lab, you should be able to do the following.

- Find the first failed operation for each caller.
- Map an API operation to the IAM action AWS checks.
- Correlate application logs with AWS CloudTrail records.
- Use IAM Policy Simulator to test a hypothesis and explain its limits.
- Verify recovery without silently expanding production access.

## 2. Identify the caller before opening IAM

The publisher and runtime are independent processes. In this scenario, the runtime polls for a release announced by a separate scheduler. It can start checking even when the publisher’s verification step fails.

```mermaid
sequenceDiagram
    participant P as GitHub publisher
    participant T as AWS STS
    participant S as Amazon S3
    participant R as EC2 runtime
    P->>T: AssumeRoleWithWebIdentity
    T-->>P: OrdersProdPublisher session
    P->>S: PutObject
    S-->>P: 200 OK
    P->>S: HeadObject P9
    S-->>P: 403 Forbidden
    R->>S: HeadObject R9
    S-->>R: 403 Forbidden
```

For an authorized investigation, run this read-only AWS Command Line Interface (CLI) command in the failing job or runtime using the same credential source as the application.

```bash
aws sts get-caller-identity --query '[Account,Arn]' --output text
```

The query selects the account and Amazon Resource Name (ARN). The output format makes them easy to compare. Example results from the two environments follow.

```text
111111111111  arn:aws:sts::111111111111:assumed-role/OrdersProdPublisher/orders-8241
111111111111  arn:aws:sts::111111111111:assumed-role/OrdersRuntime/i-0123456789abcdef0
```

The account matches. The roles differ. Running this command on your laptop would identify your laptop’s caller. Even on the same host, an application can select different credentials from the CLI. For a past request, prefer evidence recorded at the time. [GetCallerIdentity reference](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)

| First symptom | First investigation |
|---|---|
| No credentials found | Check how the process obtains credentials. It may have failed before contacting AWS. |
| `ExpiredToken` | Check session expiration and credential refresh. |
| `AccessDenied` during role assumption | Inspect the requested role, trust conditions and caller or identity provider. |
| Expected session obtained, then S3 rejects a request | Reconstruct the exact S3 operation, key and policy context. |

Authentication establishes identity. Authorization determines whether that identity may perform an operation. The successful upload proves the publisher could perform that write at that time. It says nothing about the runtime’s credentials.

## 3. Recover the two requests from CloudTrail

CloudTrail records AWS API activity. You need to know which events were collected before using a missing record as evidence.

| Evidence | Event category | Where to look |
|---|---|---|
| STS role assumption | Management | CloudTrail Event history in the relevant account and Region |
| S3 `PutObject` and `HeadObject` | Data | An existing trail or event data store configured for the relevant S3 object events |

Event history covers 90 days of management events per Region. It excludes S3 object data events. Data event logging is off by default and can incur charges. A selector capturing only writes could show the upload while omitting both reads. Enabling collection later cannot reconstruct earlier requests. [CloudTrail Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) · [S3 event types](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging-s3-info.html) · [Data event logging](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)

For a job using the Mumbai regional STS endpoint, this example searches recent management events.

```bash
aws cloudtrail lookup-events \
  --region ap-south-1 \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRoleWithWebIdentity \
  --max-items 10 \
  --query 'Events[].[EventTime,EventId,Username]' \
  --output table
```

The filter selects one event name. The ten-result limit keeps the first inspection small. Narrow the time window for a busy account and inspect the matching event’s role ARN and session name. This command cannot retrieve P9 or R9. [CloudTrail lookup-events](https://docs.aws.amazon.com/cli/latest/reference/cloudtrail/lookup-events.html)

Here is a reduced, synthetic extract from a separately configured S3 data event log. The request IDs are shortened for the exercise.

```json
[
  {
    "requestID": "P9",
    "eventName": "HeadObject",
    "userIdentity": {"arn": "arn:aws:sts::111111111111:assumed-role/OrdersProdPublisher/orders-8241"},
    "requestParameters": {"bucketName": "orders-production-deployments", "key": "releases/v43/orders-service.zip"},
    "errorCode": "AccessDenied"
  },
  {
    "requestID": "R9",
    "eventName": "HeadObject",
    "userIdentity": {"arn": "arn:aws:sts::111111111111:assumed-role/OrdersRuntime/i-0123456789abcdef0"},
    "requestParameters": {"bucketName": "orders-production-deployments", "key": "releases/v43/Orders-service.zip"},
    "errorCode": "AccessDenied"
  }
]
```

Match the service’s `requestID` with the application error where available. CloudTrail’s `eventID` identifies the event record. Check the time, Region and caller as well. Notice the capital **O** in R9. [CloudTrail record fields](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)

## 4. Translate the API call into a permission

A `HeadObject` request asks for object metadata without downloading the body. For an ordinary current object in an S3 general purpose bucket, AWS checks **`s3:GetObject`**. There is no separate `s3:HeadObject` permission.

| API operation | IAM action | Resource in this incident |
|---|---|---|
| `PutObject` | `s3:PutObject` | Object ARN |
| `HeadObject` | `s3:GetObject` | Object ARN |
| `ListObjectsV2` | `s3:ListBucket` | Bucket ARN |

The [S3 permission reference](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-with-s3-policy-actions.html) maps API operations to policy actions. When the requested key is absent, S3’s response depends on whether the caller can list the bucket.

```mermaid
flowchart TD
    H["HeadObject"] --> K{"Exact key exists?"}
    K -->|Yes| G{"Read authorized?"}
    G -->|Yes| OK["200 metadata"]
    G -->|No| F["403 Forbidden"]
    K -->|No| L{"ListBucket permitted?"}
    L -->|Yes| N["404 Not Found"]
    L -->|No| F
```

This diagram explains the observed outcomes under our assumptions. It does not describe the internal order of S3 checks. **A 403 alone cannot establish whether the key exists.** [S3 HeadObject behavior](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadObject.html)

## 5. Evaluate the policies and the object state separately

Assume HTTPS, S3-managed encryption, one account, no version ID and no other grants or applicable restrictions. Both callers lack `s3:ListBucket`. The Day 8 publisher still has this policy.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::orders-production-deployments/releases/*"
  }]
}
```

For this release, the runtime has been approved to read the current and rollback release prefixes.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": [
      "arn:aws:s3:::orders-production-deployments/releases/v43/*",
      "arn:aws:s3:::orders-production-deployments/releases/v42/*"
    ]
  }]
}
```

The successful upload record names `releases/v43/orders-service.zip`. A storage owner independently confirms the lowercase key exists and `releases/v43/Orders-service.zip` is absent.

| Evidence | P9 — publisher | R9 — runtime |
|---|---|---|
| Required action | `s3:GetObject` | `s3:GetObject` |
| Matching read grant | No | Yes, the v43 prefix matches |
| Exact key exists | Yes | No |
| Diagnosis | Missing read grant for the verification step | Incorrect key hidden behind a 403 |

S3 keys are case-sensitive. S3 also provides strong read-after-write consistency for object metadata. With a completed write to the same bucket and no intervening change, waiting will never turn `Orders-service.zip` into `orders-service.zip`. [Object key naming](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html) · [S3 consistency](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

## 6. Test the hypothesis with IAM Policy Simulator

In an authorized learning account, select the role in IAM Policy Simulator, choose S3, select `GetObject` and supply the full object ARN. The equivalent CLI example uses the **IAM role ARN** as the policy source. The STS session ARN identifies the historical caller.

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111111111111:role/OrdersRuntime \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::orders-production-deployments/releases/v43/Orders-service.zip \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision,MissingContextValues]' \
  --output json
```

The source selects the role’s policies. The action and resource reproduce R9. The query also exposes missing condition inputs. With only the policies above, expect this illustrative result.

```text
[["s3:GetObject", "allowed", []]]
```

Repeat with the publisher role and lowercase key. Expect `implicitDeny`. A matching deny statement would instead produce `explicitDeny` in the evaluated policies.

**Why can the simulator say allowed while S3 returns 403?** The simulator evaluates policy inputs. It never issues the object request or checks whether the key exists. It also uses the selected policies and supplied context, which may differ from the original session. Resource control policies are unsupported, and endpoint policies or role chaining can produce differences. [IAM Policy Simulator limits](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html) · [Simulation CLI](https://docs.aws.amazon.com/cli/latest/reference/iam/simulate-principal-policy.html)

If the evidence still disagrees, inspect the role policy version active at the time, bucket policy, permissions boundary, session policy, caller’s service control policies and resource’s resource control policies. Check endpoint restrictions and encryption requirements where applicable. A detailed denial message can identify one reason even when several apply. [IAM evaluation rules](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html) · [S3 403 troubleshooting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-403-errors.html)

## 7. Recover without widening access

**P9.** The publisher’s intended job is upload only. Keep the write grant. Record the successful upload response and exact key, then have the existing runtime reader verify the approved artifact before promotion. If independent verification by the publisher is mandatory, review a narrowly scoped read grant knowing it also permits downloading the object body.

**R9.** Correct the deployment configuration to use `orders-service.zip`. Pass the exact key from the release manifest to the runtime so two scripts cannot construct different names.

Pause promotion until the runtime verifies the expected artifact and passes its health check. If verification fails, retain the known-good v42 deployment. A successful metadata read alone cannot establish application health or artifact integrity.

## 8. Practical walkthrough

Open the [Day 9 integrated practical](https://github.com/princekumar1291/aws/blob/main/02_iam/09_day_iam_troubleshooting_and_an_integrated_access_lab/PRACTICAL.md). Use the CloudTrail console for event history and IAM Policy Simulator for the policy checks. The supplied records support a walkthrough without account access.

1. Predict both decisions before running the simulations.
2. Compare each policy decision with the supplied S3 response.
3. Change one variable at a time. Predict why list access would change the error without restoring the release.
4. Verify the corrected key, rollback access and prohibited operations. Write a short incident report.

## 9. Revision questions

1. Which IAM action should you simulate for the ordinary metadata request?
2. Why might CloudTrail show role assumption and no S3 reads?
3. What evidence distinguishes a wrong key from a missing read permission?
4. Would a successful runtime read justify granting the publisher read access?
5. What should stay denied after recovery?

### Answer guide

1. `s3:GetObject` on the object ARN.
2. Event history covers management events. The object reads require matching data event collection.
3. Compare the exact requested key and effective permissions with independently verified object state.
4. **No.** The roles have different responsibilities. Define which role must perform verification.
5. Under this design, the publisher still cannot read or delete releases. The runtime cannot upload artifacts or read unrelated prefixes.

## 10. Key takeaways

Treat each failure as a separate request. Record **caller, action, resource, context and time**. Check the resource’s actual state alongside the policy decision. The smallest correct fix in this incident changes the deployment workflow and the key, with zero IAM changes.

**Day 10** begins Amazon Virtual Private Cloud (VPC) networking with Classless Inter-Domain Routing (CIDR), IP addressing and subnet design.
