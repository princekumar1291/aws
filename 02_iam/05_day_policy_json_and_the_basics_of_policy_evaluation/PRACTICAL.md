# Day 5 — Practical on writing and testing IAM policies

[Lesson](DOCS.md) · [IAM index](../README.md) · [Course progress](../../PROGRESS.md)

## What we will learn through this practical

- Read the actual policy from the lesson and explain each matching statement.
- Reproduce an allow, an implicit deny and an explicit deny.
- Verify that changing statement order cannot change a decision in this exercise.
- Write separate statements for downloading a release and uploading a report.
- Test the deployment, rollback and negative cases before recommending a change.

**Time** — 35–50 minutes. **Requirements** — Python 3.8 or newer, bash or zsh, and a local copy of the Day 5 folder. This exercise only reads DOCS.md and changes in-memory examples. It makes no AWS requests, creates no resources and incurs no AWS charges.

## 1. Establish the test scope

Use the fictional role OrdersRuntime and the bucket orders-production-deployments. Assume one account and an already authenticated role session. Evaluate the identity policies shown in this exercise alone.

The model supports only the concrete forms used below. It compares actions without case sensitivity and S3 keys with case sensitivity. It handles exact resources, a single trailing wildcard, and the specific Bool test used in the lesson. It deliberately omits other policy types, principal evaluation, missing context keys, general IAM wildcard syntax and service-specific behavior. Do not use it to approve deployed access.

```mermaid
flowchart TD
    Need["Define intended release access"] --> Predict["Predict each request outcome"]
    Predict --> Run["Evaluate the lesson JSON locally"]
    Run --> Compare{"Do the decisions match the requirement?"}
    Compare -->|No| Inspect["Inspect matching statement IDs"]
    Inspect --> Edit["Narrow the relevant statement"]
    Edit --> Run
    Compare -->|Yes| Negative["Verify rollback and forbidden operations"]
```

Open a terminal at the root of the AWS learning repository. Move into the lesson directory once.

```bash
cd 02_iam/05_day_policy_json_and_the_basics_of_policy_evaluation
python3 --version
ls DOCS.md PRACTICAL.md
```

If you are already inside the lesson folder, skip the cd command. Stay in this same directory for the following exercises. Nothing needs to be installed from a package manager.

## 2. Predict the result before looking at the output

Write the decision and matching statement IDs for each request. TLS here is a Boolean input to a local function. Do not disable transport security on a real client.

| Case | Operation | Key | TLS | Your prediction |
|---|---|---|---|---|
| Rollback | GetObject | releases/v41/orders-service.zip | true | |
| Current | GetObject | releases/v42/orders-service.zip | true | |
| Future | GetObject | releases/v43/orders-service.zip | true | |
| Insecure current | GetObject | releases/v42/orders-service.zip | false | |
| Insecure future | GetObject | releases/v43/orders-service.zip | false | |
| Replace release | PutObject | releases/v42/orders-service.zip | true | |

## 3. Read the actual JSON and run the checks

Copy the whole block, from python3 to the final PY. The quoted heredoc sends the program to Python without shell substitution.

```bash
python3 - <<'PY'
import json
import re
from pathlib import Path

text = Path("DOCS.md").read_text(encoding="utf-8")
documents = [json.loads(raw) for raw in re.findall(
    r"^```json\n(.*?)\n```", text, re.MULTILINE | re.DOTALL
)]
policy, = [doc for doc in documents if "Statement" in doc]
rules = policy["Statement"]
bucket = "arn:aws:s3:::orders-production-deployments/"

def many(value):
    return [value] if isinstance(value, str) else value

def resource_matches(pattern, target):
    if "*" not in pattern:
        return pattern == target
    if pattern.count("*") != 1 or not pattern.endswith("*"):
        raise ValueError("Unsupported resource pattern")
    return target.startswith(pattern[:-1])

def evaluate(statements, action, key, tls):
    hits = []
    for rule in statements:
        if action.lower() not in [a.lower() for a in many(rule["Action"])]:
            continue
        if not any(resource_matches(r, bucket + key)
                   for r in many(rule["Resource"])):
            continue
        if "Condition" in rule:
            if rule["Condition"] != {"Bool": {"aws:SecureTransport": "false"}}:
                raise ValueError("Unsupported condition")
            if tls:
                continue
        hits.append((rule["Effect"], rule.get("Sid", "Unnamed")))
    effects = {effect for effect, sid in hits}
    if "Deny" in effects:
        decision = "EXPLICIT_DENY"
    elif "Allow" in effects:
        decision = "ALLOW"
    else:
        decision = "IMPLICIT_DENY"
    return decision, sorted(sid for effect, sid in hits)

cases = [
    ("rollback", "s3:GetObject", "releases/v41/orders-service.zip", True, "ALLOW"),
    ("current", "s3:GetObject", "releases/v42/orders-service.zip", True, "ALLOW"),
    ("future", "s3:GetObject", "releases/v43/orders-service.zip", True, "IMPLICIT_DENY"),
    ("insecure-current", "s3:GetObject", "releases/v42/orders-service.zip", False, "EXPLICIT_DENY"),
    ("insecure-future", "s3:GetObject", "releases/v43/orders-service.zip", False, "EXPLICIT_DENY"),
    ("overwrite", "s3:PutObject", "releases/v42/orders-service.zip", True, "IMPLICIT_DENY"),
]
for label, action, key, tls, expected in cases:
    result, matches = evaluate(rules, action, key, tls)
    print(label, result, ", ".join(matches) or "-")
    assert result == expected, label
    assert evaluate(rules[::-1], action, key, tls) == (result, matches)
print("Statement order checks passed")

extra = {
    "Sid": "ReadFutureRelease",
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": bucket + "releases/v43/orders-service.zip",
}
for tls, expected in [(True, "ALLOW"), (False, "EXPLICIT_DENY")]:
    decision, _ = evaluate(rules + [extra], "s3:GetObject",
                           "releases/v43/orders-service.zip", tls)
    print("v43 with extra allow", tls, decision)
    assert decision == expected
PY
```

Expected output

```text
rollback ALLOW ReadApprovedReleases
current ALLOW ReadApprovedReleases
future IMPLICIT_DENY -
insecure-current EXPLICIT_DENY DenyInsecureReleaseReads, ReadApprovedReleases
insecure-future EXPLICIT_DENY DenyInsecureReleaseReads
overwrite IMPLICIT_DENY -
Statement order checks passed
v43 with extra allow True ALLOW
v43 with extra allow False EXPLICIT_DENY
```

### How to interpret the program

- The regular expression extracts fenced JSON examples. The assignment to `policy,` requires exactly one full document with a Statement field.
- `many` converts a single value into a list so both JSON forms use the same comparisons.
- `resource_matches` interprets the final star as a prefix match. Without the star, the full ARN must match exactly.
- `continue` skips a rule whose action, resource or condition fails. A skipped rule contributes no effect.
- The program records all matches so you can see why a deny won. Real AWS error messages do not necessarily expose every matching rule.
- The slice `rules[::-1]` reverses statement order. The extra allow is evaluated in memory without modifying the original.

## 4. Reproduce an overly broad change

In a copy of the step 3 terminal block, insert the following immediately before the line that starts with `cases =`. Do not edit the committed policy.

```python
rules[0]["Resource"] = bucket + "releases/*"
```

Predict the first assertion failure. The future release now has an allow, so the program should stop at `AssertionError: future`. This is a successful negative test. Restore the original block to recover the intended behavior.

## 5. Write two statements and test all four combinations

The requirement has changed. The application must read the v42 archive and write one report. It must never use this grant to replace the release or read the report.

First write a complete identity policy on paper or in an unsaved editor. Use the following test to check your answer. Replace the JSON between the triple quotes with your draft. The initial example demonstrates the overly broad grant from section 7 of the lesson.

```bash
python3 - <<'PY'
import json

policy = json.loads("""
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
""")

def many(x):
    return [x] if isinstance(x, str) else x

for s in policy["Statement"]:
    assert s["Effect"] == "Allow" and "Condition" not in s
    assert set(s) <= {"Effect", "Action", "Resource", "Sid"}

for op in ("GetObject", "PutObject"):
    for key in ("releases/v42/orders-service.zip", "reports/deployment-status.json"):
        arn = "arn:aws:s3:::orders-production-deployments/" + key
        granted = any("s3:" + op in many(s["Action"])
                      and arn in many(s["Resource"])
                      for s in policy["Statement"])
        expected = (op, key) in {
            ("GetObject", "releases/v42/orders-service.zip"),
            ("PutObject", "reports/deployment-status.json"),
        }
        print(op, key, granted, "PASS" if granted == expected else "FAIL")
PY
```

This second test isolates the two exact actions and two exact resources. Use the action capitalization shown. Do not add a wildcard, condition or deny to this small test.

Expected result before the correction

```text
GetObject releases/v42/orders-service.zip True PASS
GetObject reports/deployment-status.json True FAIL
PutObject releases/v42/orders-service.zip True FAIL
PutObject reports/deployment-status.json True PASS
```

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

Expected result after the correction

```text
GetObject releases/v42/orders-service.zip True PASS
GetObject reports/deployment-status.json False PASS
PutObject releases/v42/orders-service.zip False PASS
PutObject reports/deployment-status.json True PASS
```

The two false results are intentional. The model checks only these four pairs. Review every other grant separately before concluding that a real caller cannot perform either operation.

## 6. Troubleshoot unexpected results

| Symptom | First check |
|---|---|
| FileNotFoundError | Confirm the current directory contains both Day 5 files. |
| JSONDecodeError | Check quotation marks, commas and brackets. Standard JSON does not support comments or trailing commas. |
| ValueError when loading the lesson | Confirm exactly one JSON block in DOCS.md contains a full policy with Statement. |
| No assertion failure after broadening access | Use normal Python execution with assertions enabled and confirm the change is before the test loop. |
| All four operations remain allowed | Check whether you left the combined broad allow in the policy. A narrow allow does not remove a broader one. |

## 7. Cleanup and observations

The programs exit after the checks. No AWS resources or persistent files are created. Discard unsaved test drafts if no longer needed. Keep any real credentials, account IDs and organization details out of this public repository.

- My six predicted decisions —
- Which statement ID explains the transport denial —
- Which negative test caught the broad wildcard —
- How I separated download and upload permissions —
- What I would change to support v43 with v42 rollback —
- One control outside this model that I would inspect in a live incident —
