# Day 9 — Investigate two S3 failures and verify a least-privilege recovery

## What we will learn through this practical

- Reconstruct the caller, action and object ARN from two synthetic CloudTrail records.
- Compare the result of an authorization check with the service response.
- Isolate missing permissions, missing keys and explicit denies.
- Verify the recovery plan and write a concise incident report.

## 1. Open the investigation tools

Read the synthetic data events and policies in [Day 9](DOCS.md). Use two browser tabs, one for CloudTrail and one for IAM. No real release or existing bucket is required.

Use an approved learning account. Check your account in the AWS Management Console, then open **IAM → Policy simulator → Custom**. Use the JSON editor inside the simulator. Keep other drafts and boundaries out of the test unless a step explicitly calls for them. Choose the service and action, enter the complete resource ARN, run the simulation and expand the result to read its explanation.

These are fictional resources. The simulator evaluates permissions without executing the operation. Do not create or attach a policy, role or bucket. If you cannot access the simulator, use the decision tables as a walkthrough and leave the UI checks pending. [AWS simulator instructions](https://docs.aws.amazon.com/IAM/latest/UserGuide/policies_policy-simulator-how-to.html)

Do not create a trail, enable data event logging or run paid log queries. The supplied records stand in for historical evidence.

## 2. Build an evidence table

Cover the answer guide in the lesson. The upload succeeded at 09:00:08 UTC for the exact key `releases/v43/orders-service.zip`. For the exercise, a storage owner confirms that only this release and `releases/v42/orders-service.zip` exist in the bucket. The two failures happened within four seconds of the upload.

```mermaid
flowchart TD
    A["Client error and request ID"] --> B["Match recorded event"]
    B --> C["Identify principal and required action"]
    B --> D["Compare requested key with manifest"]
    C --> E["Predict authorization"]
    D --> F["Verify exact object state"]
    E --> G["Explain HTTP response"]
    F --> G
    G --> H["Retest allowed and prohibited operations"]
```

Use the request IDs to connect the CLI or application error to the S3 event. In a real incident, verify account, Region and time too. Failed requests may have retries with different IDs. Do not merge records just because their error code matches.

| Request | Session role | API operation | IAM action | Exact key | Does it exist? |
|---|---|---|---|---|---|
| P9 | | | | | |
| R9 | | | | | |

### Compare the console with the incident record

1. In **CloudTrail → Event history**, choose the Region used by the STS request. Clear the default read-only filter and set **Event name** to `AssumeRoleWithWebIdentity`. Choose the relevant time window. If an authorized event exists, open its event record and inspect the requested role and session name.
2. If the list is empty, verify the Region, filters and time. Do not run a deployment for evidence. A successful event would establish session issuance only.
3. Open **Trails** if permitted. Inspect an existing trail’s data event selectors without editing them. Does the scope cover this bucket and read operations? Event history will not display the two S3 data events even when a trail captured them. Use the supplied P9 and R9 records.
4. In section 3 of the lesson, compare the caller ARN and the exact key for each request. Compare them with the manifest. The capital O in the runtime request matters.

| Request | Role | Required permission | Key exists? |
|---|---|---|---|
| P9 | OrdersProdPublisher | s3:GetObject | Yes |
| R9 | OrdersRuntime | s3:GetObject | No, uppercase O |

See [CloudTrail history filters](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events-console.html) and [S3 event coverage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging-s3-info.html).

## 3. Test policy decisions in the console

1. Copy the first complete policy in [section 5](DOCS.md#5-evaluate-the-policies-and-the-object-state-separately) into the simulator. This is the publisher’s write grant. Choose **S3 → GetObject** because the recorded API operation is HeadObject.
2. Paste the first ARN below, run the simulation and expand the reason. Expect an implicit deny. Switch the action to **PutObject** and expect allow. Return to **GetObject**.
3. Replace the publisher draft with the runtime policy. Test the second ARN below. Expect allow. Compare the predicted permission with the 403 in the supplied event. The simulator has no inventory.
4. Use the first ARN again under the runtime draft. The read decision remains allowed. Now the key also matches the existing artifact. Verify the third ARN for rollback.

```text
arn:aws:s3:::orders-production-deployments/releases/v43/orders-service.zip
arn:aws:s3:::orders-production-deployments/releases/v43/Orders-service.zip
arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip
```

If an authorized lab bucket exists, you can inspect **S3 → General purpose buckets → your lab bucket → Objects**. Open a known prefix and compare a listed key to your own manifest. An inability to list is inconclusive. The example bucket names are fictional. Never change access to inspect them.

## 4. Separate a permission result from an S3 response

Work through these cases using the confirmed inventory. The HTTP statuses below are predictions under the lesson’s assumptions. The IAM simulator returns policy decisions only.

| Case | Permission to read | Key exists | Expected response |
|---|---|---|---|
| Publisher, correct key | No | Yes | 403 |
| Runtime, capital O, no list access | Yes | No | 403 |
| Runtime, capital O, hypothetical list access | Yes | No | 404 |
| Runtime, corrected key | Yes | Yes | 200 |
| Runtime, v42 missing in a second scenario, no list access | Yes | No | 403 |

A 404 would improve the diagnostic information without restoring the artifact. Keep listing permissions unchanged. [S3 metadata behavior](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadObject.html)

## 5. Verify recovery and negative tests

With only the runtime draft, check **PutObject** on the first ARN and **GetObject** on `arn:aws:s3:::orders-production-deployments/reports/monthly-sales.csv`. Both should be implicitly denied.

In the runtime draft, add this second statement to the existing Statement array, separated by a comma. Leave the allow intact.

```json
{
  "Effect": "Deny",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::orders-production-deployments/releases/v43/orders-service.zip"
}
```

Retest the first ARN. The decision changes to explicit deny. Remove only the extra statement and confirm the allow returns.

Restore the publisher draft. Verify **GetObject** and **DeleteObject** remain denied for the first ARN. Temporarily change the action in the draft to `["s3:PutObject", "s3:GetObject"]`. The read now passes, violating the write-only design. Restore the single upload action. Confirm read and delete are denied and upload remains allowed.

## 6. Write the incident decision and recovery plan

Before reading the example, write five lines covering impact, cause per request, corrective change, verification and rollback trigger.

> **Sample incident update**
> The release is paused after two failed metadata checks. The publisher uploaded the lowercase key, then attempted a read outside its write-only role. The runtime requested a differently capitalized key that does not exist. Keep both IAM roles unchanged. Pass the manifest key to the runtime and require successful artifact verification plus a health check before promotion. Keep v42 serving if either check fails.

For production, the release manifest must come from a trusted source. Confirm the expected artifact digest using the downloaded bytes before promotion. The console exercise verifies policy and status predictions only. It cannot prove application health, integrity or actual rollback readiness.

## 7. Troubleshooting, cleanup and learner observations

If the result differs, check the selected action, resource ARN, capitalization and extra policies. Compare historical evidence with the configuration that was in effect at the time. Discard simulated policies and sign out. Keep real incident identifiers and credentials private.

- My prediction for P9 and R9 —
- The evidence that disproved my first hypothesis —
- Why a 404 is still a failed recovery —
- What the simulator could not establish —
- Negative test and rollback test results —
- My five-line incident update —
- IAM concepts I want to revisit —
