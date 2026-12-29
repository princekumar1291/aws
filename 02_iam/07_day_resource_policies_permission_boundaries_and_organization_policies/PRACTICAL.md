# Day 7 — Diagnose an S3 rollback failure across IAM and AWS Organizations policies

## What we will learn through this practical

- Reproduce a rollback failure with two independent causes.
- Test which changes restore the required access and which broaden it too far.
- Compare same-account role and session grants, then trace an organization policy.
- Write a recovery recommendation that accounts for the reason behind a denial.

Read [the lesson](DOCS.md) first. Use this fictional incident for every step.

## 1. Prepare the exercise

Use an approved learning account. Check your account in the AWS Management Console, then open **IAM → Policy simulator → Custom**. Use the JSON editor inside the simulator. Keep other drafts and boundaries out of the test unless a step explicitly calls for them. Choose the service and action, enter the complete resource ARN, run the simulation and expand the result to read its explanation.

These are fictional resources. The simulator evaluates permissions without executing the operation. Do not create or attach a policy, role or bucket. If you cannot access the simulator, use the decision tables as a walkthrough and leave the UI checks pending. [AWS simulator instructions](https://docs.aws.amazon.com/IAM/latest/UserGuide/policies_policy-simulator-how-to.html)

The console’s Custom mode can test identity policies and one permissions boundary. The bucket deny and organization policy exercises below use a separate review. You do not need permission to administer an organization.

## 2. Write down a prediction

Take the same-account read of `releases/v41/orders-service.zip`. The role grants the read, its boundary omits v41 and the bucket explicitly denies it. All applicable organization policies permit the request. No session policy applies.

```mermaid
flowchart LR
    A["Role grants v41"] --> B["Inspect boundary"]
    A --> C["Inspect bucket"]
    B --> D["Record every blocker"]
    C --> D
    D --> E["Retest each change separately"]
```

Before opening the simulator, predict both the outcome and the cause for every row. Each experiment starts from the original state.

| Experiment | Boundary includes v41 | Bucket denies v41 | Your prediction |
|---|---|---|---|
| Original | No | Yes | |
| Approve in boundary | Yes | Yes | |
| Clear quarantine | No | No | |
| Resolve both | Yes | No | |

## 3. Isolate the boundary in the console

1. In **Custom** mode, enter this identity policy. It grants exactly the two approved reads.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReleaseAndRollback",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": [
        "arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip",
        "arn:aws:s3:::orders-production-deployments/releases/v41/orders-service.zip"
      ]
    }
  ]
}
```

2. Add **S3 → GetObject**. Copy the v41 object ARN from the policy into the resource field. Run the simulation and repeat with v42. Both should be allowed.
3. In the simulator, add the complete `ApprovedRuntimeRead` policy from [section 4](DOCS.md#4-why-the-permissions-boundary-changes-rollback) as the **permissions boundary**. Keep the identity policy selected. Recheck both ARNs. Expect implicit deny for v41 and allow for v42.
4. If v41 still passes, check whether you accidentally added the boundary as a second identity policy. If both fail, confirm you retained the original grant and selected the exact object ARN.
5. In the simulated boundary only, replace its resource string with the same two-element array as the identity policy. Confirm v41 passes in this isolated test. Keep the actual bucket quarantine unchanged.

## 4. Investigate the second blocker

Read the `QuarantineV41` statement in [section 5](DOCS.md#5-the-second-reason-rollback-fails). If an existing lab bucket is available, **S3 → General purpose buckets → select bucket → Permissions → Bucket policy** shows its own policy. Inspect only. Never edit a bucket policy for this test.

The console’s Custom mode cannot include this bucket policy. Combine the evidence on paper.

| Scenario | Expected full decision | Reason |
|---|---|---|
| Original | Denied | Quarantine applies and the boundary omits v41 |
| Boundary approved | Denied | Bucket deny still applies |
| Quarantine cleared | Denied | Boundary still omits v41 |
| Both resolved after approval | Allowed | Grant survives both checks |

An exact same-account role ARN grant remains limited by a boundary omission. An exact session ARN grant is evaluated differently, but a matching explicit deny still applies to it. Review [the principal comparison](DOCS.md#41-why-the-principal-in-a-bucket-policy-matters).

## 5. Check inherited controls and negative cases

For the fictional organization, write down the root, production OU and account. Consider three scenarios without changing live policies.

| SCPs at the OU, with S3 allowed at the other levels | Predicted result |
|---|---|
| EC2 only | Missing S3 allow at the OU |
| EC2 plus FullAWSAccess | S3 passes this check |
| FullAWSAccess and matching explicit deny | Denied despite the broad allow |

An applicable resource control policy deny on the bucket’s account also blocks the read. Custom mode cannot simulate these organization policies. Review [SCP inheritance](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html) and [RCP evaluation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps_evaluation.html).

In the simulator, test **GetObject** on v43 and **PutObject** on v42. Both should remain denied. In the identity draft alone, add the v43 ARN. The two-item boundary still blocks it. Now add the same ARN to the boundary draft. A v43 read succeeds, exposing the overly broad change. Remove v43 from both drafts and verify denial again.

## 6. Make the incident decision

Write a short incident update using the evidence above. Include the exact failed operation, both observed controls, who must approve a change and how you will test it.

If the storage team reports a compromised build, keep it quarantined. Coordinate a known-good alternative and verify the approved key, artifact integrity and application health. If v41 has been independently cleared, review the narrowly scoped changes with the relevant policy owners. Repeat the authorized positive and negative tests in an isolated learning environment before relying on any real recovery plan.

## 7. Cleanup and learner observations

Close the simulator without attaching anything. No organization, bucket or role settings were changed. Record UI observations separately from the worked policy comparisons.

- My original prediction and any mismatch —
- The two independent blockers —
- Why a second allow at the OU changed the result —
- Which negative test failed when both sets expanded —
- My incident update and approval decision —
- A question I still have —
