# Day 8 — Test GitHub OIDC trust and cross-account release permissions

## What we will learn through this practical

- Reproduce the failed deployment after adding a GitHub environment.
- Build a staging configuration from the production design and verify isolation in both directions.
- Detect an overly broad trust policy with a negative test.
- Distinguish a failed cross-account assumption from a failed S3 write.

## 1. Prepare a read-only review

Open the [Day 8 policies and workflow](DOCS.md). Use a sandbox and, optionally, an existing GitHub repository where you are authorized to view environment settings. No repository, token, role, workflow or provider needs to be created. Keep credentials and logs out of the exercise.

Use an approved learning account. Check your account in the AWS Management Console, then open **IAM → Policy simulator → Custom**. Use the JSON editor inside the simulator. Keep other drafts and boundaries out of the test unless a step explicitly calls for them. Choose the service and action, enter the complete resource ARN, run the simulation and expand the result to read its explanation.

These are fictional resources. The simulator evaluates permissions without executing the operation. Do not create or attach a policy, role or bucket. If you cannot access the simulator, use the decision tables as a walkthrough and leave the UI checks pending. [AWS simulator instructions](https://docs.aws.amazon.com/IAM/latest/UserGuide/policies_policy-simulator-how-to.html)

## 2. Predict which operation fails

```mermaid
flowchart TD
    A["GitHub job"] --> B{"Trust matches?"}
    B -->|No| C["No role session"]
    B -->|Yes| D{"Optional broker hop authorized?"}
    D -->|No| E["No target session"]
    D -->|Yes or direct| F{"Target can write key?"}
    F -->|No| G["S3 denied"]
    F -->|Yes| H["Upload permitted in model"]
```

Start with the default production claims in the lesson. Predict what happens if you change only the environment, then only the Git ref. Finally, predict what happens if the job obtains the correct session but writes to the staging bucket. Identify the first failed operation in each case.

## 3. Check trust and compare claims

1. In **IAM → Identity providers**, select the existing GitHub provider if one is available. Compare its URL and audience with `https://token.actions.githubusercontent.com` and `sts.amazonaws.com`. If absent, use the sample details in the lesson. Leave provider settings unchanged.
2. In **IAM → Roles**, select the approved publishing role and open **Trust relationships**. Compare the provider’s account with the role’s account. Check the federated principal, `sts:AssumeRoleWithWebIdentity` action and required condition keys. Use the lesson trust policy if no role exists.
3. In an authorized GitHub repository, open **Settings → Environments** and view the existing production environment if available. Inspect deployment branch restrictions and required reviewers. Leave settings unchanged. Under **Actions**, open an existing run and compare the branch and environment to the policy. A run summary alone cannot establish the exact signed subject.
4. Compare the sample claims in section 4 of the lesson to the policy in section 5. These are manual predictions. IAM Custom mode cannot exchange an OIDC token or validate role trust.

| Job change | First condition to investigate |
|---|---|
| Production on main, expected issuer and audience | All three sample conditions match |
| Old branch-based subject after adding an environment | Subject now ends with `environment:production` |
| Staging job asks for production | Subject has the wrong environment |
| Different repository or repository ID | Subject identifies another repository |
| Production on a feature branch | The separate ref condition fails |
| Missing ref or wrong audience | A required exact match fails |

Cover the `ref` condition on paper. Which additional row could now match? The feature branch can have the same environment subject. Restore the check on your worksheet. Leave the deployed role unchanged.

See [AWS provider details](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) and [GitHub environment settings](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments).

## 4. Test both destinations in the IAM console

In **Policy simulator → Custom**, paste only the production permissions policy in [section 6](DOCS.md#6-limit-what-the-session-can-do). Select **S3 → PutObject**. Test one complete object ARN at a time.

```text
arn:aws:s3:::orders-production-deployments/releases/v43/orders-service.zip
arn:aws:s3:::orders-staging-deployments/releases/v43/orders-service.zip
arn:aws:s3:::orders-production-deployments/reports/payroll.csv
arn:aws:s3:::orders-production-deployments/releases-old/orders-service.zip
```

Only the first write should be allowed. Replace the production bucket name in the policy with `orders-staging-deployments` for a separate staging draft. Rerun all four requests. Only the second should now pass. If both buckets pass, look for a leftover production policy or a wildcard in the bucket name.

Restore the production draft. On the production ARN, change v43 to v42 and test **DeleteObject** and **PutObject**. Expect deny and allow, respectively. If v42 exists, the write may replace it. The simulator neither checks its existence nor overwrites it. Review [conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) before treating a release as immutable.

## 5. Trace the alternative cross-account design

Assume GitHub already obtained a dedicated production broker session. Compare the two halves of the second STS call.

**Broker identity policy statement in account 222222222222**

```json
{
  "Effect": "Allow",
  "Action": "sts:AssumeRole",
  "Resource": "arn:aws:iam::111111111111:role/OrdersProdPublisher"
}
```

**Target trust policy statement in account 111111111111**

```json
{
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::222222222222:role/OrdersBroker"
  },
  "Action": "sts:AssumeRole"
}
```

These are statements for a separate design. The target still needs its S3 permissions. For this tabletop exercise, assume every other policy permits the request and no alternate grants exist. Cover the last column and predict the first failure.

| Broker permission | Target trusts this broker | Target can upload | First failure |
|---|---|---|---|
| Missing | Yes | Yes | STS refuses the second assumption |
| Yes | Missing | Yes | STS refuses the second assumption |
| Yes | Yes | Missing | S3 denies the target session |
| Yes | Yes | Yes | None in this model |

**Design review.** If both environments could assume the same unrestricted broker, the target would see the same trusted AWS role in both cases. Explain how separate broker roles or direct federation preserve the intended distinction. The cross-account rules are documented in [AWS policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html).

## 6. Verify, recover and record observations

Recheck the original draft if the outcomes differ. Inspect the exact action, prefix and account. Discard simulator drafts, close the read-only review tabs and sign out. No settings should have changed.

Record your results without including tokens or account credentials.

- Which subject changed when the environment was added —
- Why the branch still needs a separate check —
- Which negative test exposed overly broad trust —
- Which operation could still replace a release —
- Where the second STS call failed in the broker scenario —
- My preferred account design and the trade-off —
