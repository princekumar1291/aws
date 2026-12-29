# Day 9 — Investigate two S3 failures and verify a least-privilege recovery

## What we will learn through this practical

- Reconstruct the caller, action and object ARN from two synthetic CloudTrail records.
- Compare the result of an authorization check with the service response.
- Isolate missing permissions, missing keys and explicit denies.
- Verify the recovery plan and write a concise incident report.

## 1. Set up the offline lab

You need Bash or Zsh, Python 3.8 or newer and the matching [Day 9 lesson](DOCS.md). Start at the root of the AWS learning repository and run the following block once. Stay in the day folder for the remaining commands.

```bash
cd 02_iam/09_day_iam_troubleshooting_and_an_integrated_access_lab
python3 --version
ls DOCS.md PRACTICAL.md
```

Expect a Python version and both Markdown files. Each subsequent block runs independently. Include the final `PY` on its own line. The quoted shell delimiter keeps the contents unchanged as they pass to Python.

**Cost and scope.** These steps read local Markdown and use the Python standard library. They make no AWS calls, write no files, request no tokens and incur no AWS charges. The AWS examples in the lesson are separate reference commands. There is no need to run them or enable data events.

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

Run the extractor. It reads the JSON blocks from the lesson in order, selects the event list and turns the two S3 fields into object ARNs. The ARN splitting assumes exactly the two sample role sessions.

```bash
python3 - <<'PY'
from pathlib import Path
import json, re

raw = Path("DOCS.md").read_text(encoding="utf-8")
events, publisher, runtime = [
    json.loads(block) for block in re.findall(r"^```json\n(.*?)\n```", raw, re.M | re.S)
]
actions = {"HeadObject": "s3:GetObject"}
for event in events:
    params = event["requestParameters"]
    role = event["userIdentity"]["arn"].split("/")[1]
    resource = "arn:aws:s3:::" + params["bucketName"] + "/" + params["key"]
    print(event["requestID"], role, event["eventName"], actions[event["eventName"]])
    print(resource)
PY
```

Expected output

```text
P9 OrdersProdPublisher HeadObject s3:GetObject
arn:aws:s3:::orders-production-deployments/releases/v43/orders-service.zip
R9 OrdersRuntime HeadObject s3:GetObject
arn:aws:s3:::orders-production-deployments/releases/v43/Orders-service.zip
```

**Stop and predict.** Which request would you expect IAM Policy Simulator to allow? If you changed only the publisher’s permissions, which request would still fail? Do not infer object existence from the status alone.

## 3. Reproduce both 403s and isolate the causes

The model below reads both policies from the lesson. It supports single action strings, exact resources or a single trailing wildcard and the explicit deny used in this exercise. It evaluates role identity statements for these examples only. Its S3 response function models ordinary current objects in a general purpose bucket with the assumptions in the lesson.

Read the two functions separately. The first evaluates policy statements without consulting storage. The second consults the inventory and checks whether the caller can list the bucket when a key is missing.

```bash
python3 - <<'PY'
from pathlib import Path
import json, re

raw = Path("DOCS.md").read_text(encoding="utf-8")
events, publisher, runtime = [
    json.loads(block) for block in re.findall(r"^```json\n(.*?)\n```", raw, re.M | re.S)
]
bucket = "arn:aws:s3:::orders-production-deployments"
current = bucket + "/releases/v43/orders-service.zip"
rollback = bucket + "/releases/v42/orders-service.zip"
inventory = {current, rollback}
roles = {"OrdersProdPublisher": publisher, "OrdersRuntime": runtime}

def decision(policy, action, resource):
    allowed = False
    for statement in policy["Statement"]:
        if statement["Action"] != action:
            continue
        patterns = statement["Resource"]
        if isinstance(patterns, str):
            patterns = [patterns]
        for pattern in patterns:
            matches = (resource.startswith(pattern[:-1]) if pattern.endswith("*")
                       else resource == pattern)
            if matches and statement["Effect"] == "Deny":
                return "explicitDeny"
            if matches and statement["Effect"] == "Allow":
                allowed = True
    return "allowed" if allowed else "implicitDeny"

def head(policy, resource):
    auth = decision(policy, "s3:GetObject", resource)
    if auth != "allowed":
        return auth, 403
    if resource in inventory:
        return auth, 200
    can_list = decision(policy, "s3:ListBucket", bucket) == "allowed"
    return auth, 404 if can_list else 403

def extra(policy, effect, action, resource):
    rule = {"Effect": effect, "Action": action, "Resource": resource}
    return {"Statement": policy["Statement"] + [rule]}

def verify(label, actual, expected):
    print(label, "=>", *actual)
    if actual != expected:
        raise SystemExit("Mismatch in " + label + ", expected " + str(expected))

baseline = {"P9": ("implicitDeny", 403), "R9": ("allowed", 403)}
requests = {}
for event in events:
    params = event["requestParameters"]
    obj = "arn:aws:s3:::" + params["bucketName"] + "/" + params["key"]
    role = event["userIdentity"]["arn"].split("/")[1]
    rid = event["requestID"]
    requests[rid] = obj
    verify(rid, head(roles[role], obj), baseline[rid])

listed = extra(runtime, "Allow", "s3:ListBucket", bucket)
verify("list experiment", head(listed, requests["R9"]), ("allowed", 404))
verify("correct key", head(runtime, current), ("allowed", 200))
blocked = extra(runtime, "Deny", "s3:GetObject", current)
verify("explicit deny", head(blocked, current), ("explicitDeny", 403))
verify("rollback", head(runtime, rollback), ("allowed", 200))

tests = [
    ("publish release", publisher, "s3:PutObject", current, "allowed"),
    ("publisher read", publisher, "s3:GetObject", current, "implicitDeny"),
    ("publisher delete", publisher, "s3:DeleteObject", current, "implicitDeny"),
    ("runtime upload", runtime, "s3:PutObject", current, "implicitDeny"),
    ("runtime reports", runtime, "s3:GetObject", bucket + "/reports/monthly-sales.csv", "implicitDeny"),
    ("runtime list", runtime, "s3:ListBucket", bucket, "implicitDeny"),
]
for label, policy, action, resource, expected in tests:
    verify(label, (decision(policy, action, resource),), (expected,))
print("Recovery checks passed")
PY
```

Expected output

```text
P9 => implicitDeny 403
R9 => allowed 403
list experiment => allowed 404
correct key => allowed 200
explicit deny => explicitDeny 403
rollback => allowed 200
publish release => allowed
publisher read => implicitDeny
publisher delete => implicitDeny
runtime upload => implicitDeny
runtime reports => implicitDeny
runtime list => implicitDeny
Recovery checks passed
```

Explain each controlled experiment.

| Experiment | Sole change from its baseline | Interpretation |
|---|---|---|
| List experiment | Give R9 bucket listing in memory | The missing object becomes distinguishable. It still cannot be read. |
| Correct key | Use the manifest key with the original runtime role | The existing grant permits the actual object. |
| Explicit deny | Add a deny on the correct key to a copy of the runtime policy | A matching explicit deny overrides the allow. |
| Rollback | Request the existing v42 key with the original runtime role | Rollback remains readable. |

The word `allowed` on the list experiment refers to the object read policy evaluation. It does not imply a successful response. None of the experimental policies are attached anywhere.

## 4. Prove that the tests catch an overly broad fix

In a temporary copy of the preceding terminal block, insert this line immediately before `tests = [`.

```python
publisher = extra(publisher, "Allow", "s3:GetObject", current)
```

Run the edited block. The publisher read becomes `allowed` and the program exits unsuccessfully with `Mismatch in publisher read`. The runtime already succeeded with its corrected key. The new publisher grant violates the design. Restore the original by rerunning the unedited block.

For a second failure, change only `inventory = {current, rollback}` to `inventory = {current}`. Expect `Mismatch in rollback`. The role still has the read grant, but the recovery artifact is unavailable. This is why a rollback check needs more than a policy review.

## 5. Compare the local model with real investigation tools

This is a tabletop exercise. Use the sample evidence in [Sections 3 and 6](DOCS.md) and explain what you would inspect using authorized read-only access.

1. In CloudTrail Event history, select the account and Region where the role was assumed. Filter by `AssumeRoleWithWebIdentity` and inspect the time, role ARN, role session name and error fields. A successful event establishes session issuance.
2. For P9 and R9, check whether an existing data event source covered this bucket and read operations at the time. If coverage is missing, use retained client logs and the storage owner’s verification. Record the gap explicitly.
3. In IAM Policy Simulator, use the IAM role as the policy source. Choose `s3:GetObject` and paste the exact object ARN from the extractor. Compare P9 and R9. Supply required condition inputs if the real policies use them.
4. If a simulation disagrees with the live request, compare the historical session with current policy versions. Review the bucket policy, session policy, boundary, relevant organization controls, endpoint and encryption context. The Python model handles none of those layers.

See [CloudTrail event coverage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging-s3-info.html), [IAM simulation limits](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html) and [S3 metadata response rules](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadObject.html).

## 6. Write the incident decision and recovery plan

Before reading the example, write five lines covering impact, cause per request, corrective change, verification and rollback trigger.

> **Sample incident update**
> The release is paused after two failed metadata checks. The publisher uploaded the lowercase key, then attempted a read outside its write-only role. The runtime requested a differently capitalized key that does not exist. Keep both IAM roles unchanged. Pass the manifest key to the runtime and require successful artifact verification plus a health check before promotion. Keep v42 serving if either check fails.

For production, the release manifest must come from a trusted source. Confirm the expected artifact digest using the downloaded bytes before promotion. The offline lab verifies policy and status predictions only. It cannot prove application health, integrity or actual rollback readiness.

## 7. Troubleshooting, cleanup and learner observations

If `DOCS.md` is missing, check the working directory. If unpacking fails, confirm the three fenced JSON blocks are intact and in the original order. If a command is waiting for more input, put the closing `PY` at the start of a line. If a deliberate failure persists, rerun the original unmodified block.

The Python processes discard all policy copies on exit. No cloud cleanup is required. Keep any real incident identifiers and credentials out of this public repository.

- My prediction for P9 and R9 —
- The evidence that disproved my first hypothesis —
- Why a 404 is still a failed recovery —
- What the simulator could not establish —
- Negative test and rollback test results —
- My five-line incident update —
- IAM concepts I want to revisit —
