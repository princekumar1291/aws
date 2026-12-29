# Day 5 — Practical on writing and testing IAM policies

[Lesson](DOCS.md) · [IAM index](../README.md) · [Course progress](../../PROGRESS.md)

## What we will learn through this practical

- Read the actual policy from the lesson and explain each matching statement.
- Reproduce an allow, an implicit deny and an explicit deny.
- Verify that changing statement order cannot change a decision in this exercise.
- Write separate statements for downloading a release and uploading a report.
- Test the deployment, rollback and negative cases before recommending a change.

Use an approved learning account. Check your account in the AWS Management Console, then open **IAM → Policy simulator → Custom**. Use the JSON editor inside the simulator. Keep other drafts and boundaries out of the test unless a step explicitly calls for them. Choose the service and action, enter the complete resource ARN, run the simulation and expand the result to read its explanation.

These are fictional resources. The simulator evaluates permissions without executing the operation. Do not create or attach a policy, role or bucket. If you cannot access the simulator, use the decision tables as a walkthrough and leave the UI checks pending. [AWS simulator instructions](https://docs.aws.amazon.com/IAM/latest/UserGuide/policies_policy-simulator-how-to.html)

## 1. Establish the test scope

Use the fictional role OrdersRuntime and the bucket orders-production-deployments. Assume one account and an already authenticated role session. Evaluate the identity policies shown in this exercise alone.

The simulator takes a policy document, action, resource and optional condition values. A policy decision alone never establishes object existence or live access.

```mermaid
flowchart TD
    Need["Define intended release access"] --> Predict["Predict each request outcome"]
    Predict --> Run["Run the draft in IAM Policy simulator"]
    Run --> Compare{"Do the decisions match the requirement?"}
    Compare -->|No| Inspect["Inspect matching statement IDs"]
    Inspect --> Edit["Narrow the relevant statement"]
    Edit --> Run
    Compare -->|Yes| Negative["Verify rollback and forbidden operations"]
```

## 2. Predict the result before looking at the output

Write the decision and matching statement IDs for each request. TLS here is the simulated value of `aws:SecureTransport`. Do not disable transport security on a real client.

| Case | Operation | Key | TLS | Your prediction |
|---|---|---|---|---|
| Rollback | GetObject | releases/v41/orders-service.zip | true | |
| Current | GetObject | releases/v42/orders-service.zip | true | |
| Future | GetObject | releases/v43/orders-service.zip | true | |
| Insecure current | GetObject | releases/v42/orders-service.zip | false | |
| Insecure future | GetObject | releases/v43/orders-service.zip | false | |
| Replace release | PutObject | releases/v42/orders-service.zip | true | |

## 3. Test the policy with request conditions

1. Copy the complete policy from [Day 5, section 3](DOCS.md#3-write-the-permissions-policy). Look for both `ReadApprovedReleases` and `DenyInsecureReleaseReads`.
2. Paste it in **Custom** mode. Select **S3 → GetObject**. Set the resource to `arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip`.
3. Under global request conditions set **aws:SecureTransport** to **true**. Run the simulation. The matching allow covers v42.
4. Change only the version segment of the requested ARN. Test v41, then v43. Restore v42 and switch the condition to **false**. Test v42 and v43 again. This changes simulated context only.
5. Restore **true**, select **PutObject** and test v42. Check the action’s resource field again after changing actions.

| Test | Expected decision | Why |
|---|---|---|
| v41 and v42 reads, secure | Allowed | Both object ARNs are approved |
| v43 read, secure | Implicit deny | No matching allow |
| v42 and v43 reads, insecure | Explicit deny | The transport deny covers every release |
| v42 write | Implicit deny | Neither read statement grants upload |

Swap the two statements in the draft and rerun the v42 insecure case. An explicit deny still wins. If a result differs, check whether the global condition is missing and whether the action still points at the right ARN.

## 4. Catch an overly broad fix

Change only the allow statement’s resource to `"arn:aws:s3:::orders-production-deployments/releases/*"`. A secure v43 read now passes. This violates the original requirement. Restore the two exact ARNs and verify v43 is denied again.

Now assume v43 has been approved. Add its exact ARN as a third array entry. Check the secure and insecure reads again. Expect allow and explicit deny respectively. Discard this draft before continuing.

## 5. Test read and write separation

Use a new **Custom** test. Paste the deliberately broad policy below. Simulate each action against each object ARN, one pair at a time.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": [
        "arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip",
        "arn:aws:s3:::orders-production-deployments/reports/deployment-status.json"
      ]
    }
  ]
}
```

| Operation | Broad policy | Corrected policy |
|---|---|---|
| Read the release | Allow | Allow |
| Write the release | Allow, unintended | Implicit deny |
| Read the report | Allow, unintended | Implicit deny |
| Write the report | Allow | Allow |

Write your own two-statement correction. Replace the entire draft and repeat all four tests. Compare with the answer below.

<details>
<summary>Reveal one correct policy after writing your draft</summary>

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadRelease",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip"
    },
    {
      "Sid": "WriteReport",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::orders-production-deployments/reports/deployment-status.json"
    }
  ]
}
```

This standalone exercise tests only action and resource pairing. Replacing the full policy from section 3 with this answer would remove the rollback grant and the insecure-read deny. Preserve both when combining production requirements.

</details>

## 6. Troubleshoot unexpected results

If all four operations remain allowed, check for another selected policy or a leftover two-action statement. If the editor rejects the draft, make sure it contains the complete document and no Markdown fences. Keep the report and release ARNs separate.

## 7. Cleanup and observations

Discard the drafts and sign out of the learning account. No objects or policies were created. Record only sanitized results.

- My six predicted decisions —
- Which statement ID explains the transport denial —
- Which negative test caught the broad wildcard —
- How I separated download and upload permissions —
- What I would change to support v43 with v42 rollback —
- One control outside this model that I would inspect in a live incident —
