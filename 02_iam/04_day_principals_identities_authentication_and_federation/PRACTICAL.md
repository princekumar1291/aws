# Day 4 — Practical on tracing human, CI and EC2 identities

[Lesson](DOCS.md) · [IAM index](../README.md) · [Progress](../../PROGRESS.md)

## What we will learn through this practical

- Map three actors to credential sources, AWS role sessions, actions and resources.
- Isolate role assumption failures from failures during a later S3 operation.
- Reproduce a missing release permission and check that a narrow fix preserves a forbidden operation.
- Explain which identity an optional live STS check actually verified.

## Day 4

**Time** — Allow 30–45 minutes. Steps 1–5 need only Python 3 and a terminal. Step 6 is optional and needs AWS CLI v2 with an existing trusted learning profile. Skip live work if you only have company credentials.

**Scope and cost** — The local examples create no files and make no network calls. The optional command only asks STS to identify your caller. Do not create a bucket, role, EC2 instance, GitHub workflow or access key. All names and assignments below are fictional.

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

## 3. Run the offline model

Paste this whole block into zsh or bash. The quoted heredoc sends the Python program to the interpreter without shell expansion. The final PY must start in column one.

```bash
python3 - <<'PY'
from fnmatch import fnmatchcase

rules = {
    "devops-engg": ("s3:GetObject", "releases/*"),
    "ArtifactPublisher": ("s3:PutObject", "releases/*"),
    "OrdersRuntime": ("s3:GetObject", "releases/v41/*"),
}

requests = [
    ("devops-engg", "s3:GetObject"),
    ("ArtifactPublisher", "s3:PutObject"),
    ("OrdersRuntime", "s3:GetObject"),
    ("OrdersRuntime", "s3:PutObject"),
]

key = "releases/v42/orders-service.zip"

for role, action in requests:
    allowed_action, pattern = rules[role]
    match = action == allowed_action and fnmatchcase(key, pattern)
    print(role, action, "MATCH" if match else "NO MATCH")
PY
```

The dictionary gives each role one allowed action and one pattern. The loop tests both requirements. Python’s `fnmatchcase` matches a string against the example case-sensitive pattern. This code does not interpret AWS policies or sign requests.

Expected output

```text
devops-engg s3:GetObject MATCH
ArtifactPublisher s3:PutObject MATCH
OrdersRuntime s3:GetObject NO MATCH
OrdersRuntime s3:PutObject NO MATCH
```

The third request has the correct action but misses the allowed version. The fourth fails both tests. The next step isolates the action mismatch.

## 4. Fix one thing and test again

In the previous block, replace only the OrdersRuntime rule with this line and run the block again.

```python
    "OrdersRuntime": ("s3:GetObject", "releases/v42/orders-service.zip"),
```

Expected output

```text
devops-engg s3:GetObject MATCH
ArtifactPublisher s3:PutObject MATCH
OrdersRuntime s3:GetObject MATCH
OrdersRuntime s3:PutObject NO MATCH
```

Only the runtime download changed. That is your positive check. The runtime upload is still rejected even though the key now matches. That is your negative check.

### Challenge — protect rollback

Change only the key to `releases/v41/orders-service.zip` and run the narrow version 42 model again. The runtime download fails. Why does this matter if deployment rolls back?

Run this separate check to compare a two-version release window with an unrestricted release prefix.

```bash
python3 - <<'PY'
allowed = {"releases/v41/orders-service.zip", "releases/v42/orders-service.zip"}
for version in (41, 42, 43):
    key = f"releases/v{version}/orders-service.zip"
    print(key, "MATCH" if key in allowed else "NO MATCH")
PY
```

Expected output

```text
releases/v41/orders-service.zip MATCH
releases/v42/orders-service.zip MATCH
releases/v43/orders-service.zip NO MATCH
```

For this last check only the resource dimension changes. The intended action remains GetObject. A broad `releases/*` pattern would match version 43 too. If rollback matters, decide explicitly which older releases to retain and when to remove their access.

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
| Python not found | Use the manual table in step 2. Leave execution unconfirmed. |
| Shell continues prompting | Check the closing PY and quotation marks. Cancel with Ctrl+C if needed. |
| All runtime checks unexpectedly pass | Verify the action comparison still uses `and` with the key comparison. |
| AWS profile missing or expired | Review the approved profile and renew through its normal sign-in method. Stay offline if unavailable. |

No resources or credentials were created by the local model. There are no files to delete. Close the terminal when finished and follow your existing session sign-out procedure if you used a live profile. Do not clear unrelated sessions.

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
