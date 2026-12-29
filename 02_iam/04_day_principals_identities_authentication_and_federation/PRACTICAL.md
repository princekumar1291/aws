# Day 4 — Practical on tracing human, CI and EC2 identities

[Lesson](DOCS.md) · [IAM index](../README.md) · [Progress](../../PROGRESS.md)

## What we will learn through this practical

- Map three actors to credential sources, AWS role sessions, actions and resources.
- Isolate role assumption failures from failures during a later S3 operation.
- Reproduce a missing release permission and check that a narrow fix preserves a forbidden operation.
- Explain which identity an optional live STS check actually verified.

## Day 4

Use an approved learning account. Check your account in the AWS Management Console, then open **IAM → Policy simulator → Custom**. Use the JSON editor inside the simulator. Keep other drafts and boundaries out of the test unless a step explicitly calls for them. Choose the service and action, enter the complete resource ARN, run the simulation and expand the result to read its explanation.

These are fictional resources. The simulator evaluates permissions without executing the operation. Do not create or attach a policy, role or bucket. If you cannot access the simulator, use the decision tables as a walkthrough and leave the UI checks pending. [AWS simulator instructions](https://docs.aws.amazon.com/IAM/latest/UserGuide/policies_policy-simulator-how-to.html)

The optional CLI check in step 6 is independent. Skip it if you have only a browser.

## 1. Draw the release from memory

An engineer inspects a release, GitHub Actions publishes it and an EC2 application downloads it. All three operations refer to the key `releases/v42/orders-service.zip` in a fictional bucket.

Before opening the answer, give each actor a credential source, role or assignment, action and verification method. Distinguish the system that issues identity evidence from the service that receives the object request.

<details>
<summary>Compare your map with the example</summary>

| Actor | How the actor gets credentials | Example assignment or role | Operation | What evidence matters? |
|---|---|---|---|---|
| Engineer | Workforce login through Identity Center and an assigned permission set | devops-engg | s3:GetObject | Caller from the same CLI profile and the exact object read |
| CI job | GitHub OIDC token exchanged at STS | ArtifactPublisher | s3:PutObject | Job’s assumed-role session and upload result |
| EC2 application | SDK uses temporary credentials from an attached instance profile | OrdersRuntime | s3:GetObject | Caller resolved in the application’s own context and the failing key |

`devops-engg` is a shorthand for the exercise. An actual Identity Center role can have a generated name. A group is a way to assign access, never the caller in this example.

</details>

## 2. Predict the failures

Assume the following three simplified rules. Only the example bucket is in scope.

| Role | Action | Allowed object key pattern |
|---|---|---|
| devops-engg | s3:GetObject | releases/* |
| ArtifactPublisher | s3:PutObject | releases/* |
| OrdersRuntime | s3:GetObject | releases/v41/* |

Write down the result of these four requests against the version 42 key.

1. `devops-engg` downloads the file.
2. ArtifactPublisher uploads the file.
3. OrdersRuntime downloads the file.
4. OrdersRuntime uploads the file.

For each failure, indicate whether the requested action, object pattern or both are mismatched. A successful upload says nothing about a later download by another identity.

## 3. Test the three callers in the AWS console

Start with the runtime. Paste this complete identity policy in **Custom** mode.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::orders-production-deployments/releases/v41/*"
  }]
}
```

1. Choose **S3** and add **GetObject** and **PutObject**. For both actions enter `arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip`. Avoid the default all-resources selection.
2. Run the simulation. Both actions should show implicit deny. The read targets a different release and the write has no matching action grant.
3. Replace the draft with the engineer’s rule. Change the resource suffix from `releases/v41/*` to `releases/*`. Leave the action unchanged. Run again. Only the read should be allowed.
4. Replace the action with `s3:PutObject` for the publisher. Retest the same ARN. Only the write should now be allowed.

Each draft represents a different role. Combining them would accidentally model a single role with all three sets of permissions.

## 4. Fix the runtime and protect rollback

Restore the original runtime draft. Replace its resource with `arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip`. Repeat the v42 tests. The download should now pass while the upload stays denied. Change only the requested key to v41. The old version is no longer readable.

For a rollback-safe grant, replace the single resource string with this array.

```json
[
  "arn:aws:s3:::orders-production-deployments/releases/v41/orders-service.zip",
  "arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip"
]
```

Test **GetObject** separately for v41, v42 and v43. Expect allow, allow, implicit deny. Repeat **PutObject** on v42 and confirm implicit deny. This checks the permission design. It gives no evidence about whether any of those files exist.

## 5. Diagnose three incidents without changing permissions

```mermaid
flowchart TD
    Start["Which operation failed?"] --> Token["Request GitHub token"]
    Start --> Assume["AssumeRoleWithWebIdentity"]
    Start --> Read["S3 GetObject"]
    Token --> G["Check job permission and workflow context"]
    Assume --> T["Check issuer, audience, subject and role trust"]
    Read --> Caller{"Expected application caller?"}
    Caller -->|No| Source["Inspect SDK credential source"]
    Caller -->|Yes| Scope["Verify key, action, policies and encryption"]
```

For each incident, write the first piece of evidence you would collect. Then compare your decision with the guide.

| Observation | First useful check | Why |
|---|---|---|
| A job cannot request its GitHub token | Effective job permissions including id-token and workflow context | AWS role assumption has not happened yet. |
| STS rejects the web identity exchange | Intended role, configured provider, audience and allowed subject | A bucket grant cannot make STS issue a session. |
| A shell on EC2 reads the release but the app fails | Effective caller from the same SDK session as the failing process | Different credential sources can select different roles on the same instance. |

If the application caller is correct, check the exact key, its existence with an authorized owner, effective permissions and any relevant encryption requirements. A 403 by itself cannot establish the cause.

## 6. Optional read-only caller check

1. Independently record the expected account and identity from the approved sandbox assignment. Keep the details private.
2. Confirm that `devops-engg` is your intended sandbox profile. Substitute its actual name and approved Region if needed. Avoid a default profile fallback.
3. Run the command only for that trusted profile.

```bash
aws sts get-caller-identity \
  --profile devops-engg \
  --region ap-south-1 \
  --query '{Account:Account,Arn:Arn}' \
  --output json \
  --no-cli-pager
```

The Region flag selects the requested STS Region. The query limits displayed fields. The last options request JSON and direct terminal output. Read [GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) for response details.

A possible fictional result is shown below.

```json
{
  "Account": "111111111111",
  "Arn": "arn:aws:sts::111111111111:assumed-role/devops-engg/practice"
}
```

Identify the service namespace, account, role and session. If you see an IAM user ARN, identify it as a user instead. If anything differs from your approved expectation, stop. Do not publish the response.

This verifies one CLI invocation. It cannot tell you which AWS identity a remote runner or EC2 application used. For those, you would need evidence from their own execution contexts.

## 7. Troubleshooting and cleanup

| Symptom | What to check |
|---|---|
| Every runtime request passes | Remove extra policy drafts and confirm the resource is an object ARN. |
| All requests fail | Confirm the selected service, action and exact case of the object key. |
| Profile unavailable | Skip the optional CLI check. Your browser session has its own credentials. |

Discard the simulator drafts and sign out of the sandbox. No S3 requests or role changes are needed.

## 8. Learner observations

Keep real account identifiers, credentials, tokens and organization details out of this public repository. Record only sanitized conclusions.

- My three actor-to-role mappings —
- Which action and resource check failed initially —
- Which row changed after the fix —
- What remained forbidden —
- How I would preserve rollback access —
- Why a shell can differ from a service process —
- Optional STS check, matched, mismatched or unperformed —
- Question to revisit on Day 5 —
