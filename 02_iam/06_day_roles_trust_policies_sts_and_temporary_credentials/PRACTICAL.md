# Day 6 — Practical on tracing AssumeRole and temporary credentials

[Day 6 lesson](DOCS.md) · [IAM index](../README.md) · [Progress](../../PROGRESS.md)

## What we will learn through this practical

- Identify who passes a role, who assumes it and who calls the workload API.
- Read the source permission and target trust policy in opposite directions.
- Change one variable at a time and identify the first failing operation.
- Test the duration limit and distinguish credential expiration from successful renewal.

**Requirements** — Python 3.8 or newer and bash or zsh. Allow 30–45 minutes. These exercises read the accompanying Markdown and use fictional events in memory. There are no AWS API calls, costs, credentials, installs or persistent changes. You can complete every step offline.

## Day 6

## 1. Identify the policy owners

Open [DOCS.md](DOCS.md) and locate the five statements by their Sid values. For each one, record its owner and the request you would investigate if it failed.

| Statement ID | Owner in your diagram | Question it answers |
|---|---|---|
| TrustEC2 | | |
| PassOrdersRuntimeToEC2 | | |
| RequestInspectionRole | | |
| TrustReleaseOperator | | |
| InspectRelease42 | | |

<details>
<summary>Check the five owners</summary>

| Statement ID | Owner | Request or decision |
|---|---|---|
| TrustEC2 | OrdersRuntime trust policy | May the EC2 service assume the role? |
| PassOrdersRuntimeToEC2 | Deployment identity | May this deployment pass this specific role to EC2? |
| RequestInspectionRole | ReleaseOperator permissions | Does the source grant access to request ReleaseInspector? |
| TrustReleaseOperator | ReleaseInspector trust policy | Does the target trust this source role? |
| InspectRelease42 | ReleaseInspector permissions | Does the role grant the v42 object read? |

The EC2 path and the inspection path are independent. The inspection role does not require permission to pass OrdersRuntime.

</details>

## 2. Trace the EC2 incident on paper

Imagine the instance has the correct profile, the SDK has already obtained valid OrdersRuntime credentials and the application immediately calls AssumeRole on OrdersRuntime.

```mermaid
flowchart TD
    Start["App starts"] --> Already{"Usable instance profile credentials?"}
    Already -->|No| Check["Inspect profile and SDK provider"]
    Already -->|Yes| Need{"Does this operation need a different role?"}
    Need -->|No| Reuse["Use the existing provider for S3"]
    Need -->|Yes| New["Trace a separate role assumption"]
    Reuse --> Verify["Verify caller and exact object read"]
```

Answer before proceeding.

1. Does a role session of OrdersRuntime match the service principal in TrustEC2?
2. Would changing the v42 object ARN affect an STS denial?
3. Which two pieces of evidence would you request after a developer removes the redundant assumption?

**Expected reasoning** — The service principal and application session differ. Changing an S3 permission cannot authorize this STS operation. Verify the effective caller from the same application credential context and verify the exact release download. A shell lookup alone does not test the application.

## 3. Prepare the local exercise

From the root of your AWS repository, enter this lesson folder. Skip the first command if already there.

```bash
cd 02_iam/06_day_roles_trust_policies_sts_and_temporary_credentials
python3 --version
ls DOCS.md PRACTICAL.md
```

The program below loads JSON examples from the lesson. It accepts only the shapes used here. The principal comparison uses the configured source role ARN as a simplifying input. A real request signed by that role’s session has an STS session ARN. This exercise does not implement IAM principal resolution, policy grammar, signature validation, explicit denies, resource grants or the full policy evaluation process.

## 4. Predict the six outcomes

For each row, write whether the target session is issued, whether the original credentials are still usable and where the request stops.

| Case | Single change relative to baseline |
|---|---|
| Baseline | Both policies match, 30-minute chained session, read v42 at minute 10 |
| No source grant | Source permissions do not authorize the target |
| Wrong trust | Target trusts a different role |
| Too long | Ask for a chained session of 7,200 seconds |
| Wrong object | Read v41 instead |
| Expired | Attempt the v42 read after 31 minutes with no refresh |

## 5. Run the trace

Paste the entire block into your terminal. The single quotes around PY prevent the shell from expanding the Python code. Nothing is written to the lesson files.

```bash
python3 - <<'PY'
import json
import re
from pathlib import Path

raw = Path("DOCS.md").read_text(encoding="utf-8")
examples = re.findall(r"^```json\n(.*?)\n```", raw, re.M | re.S)
rules = {}
for example in examples:
    doc = json.loads(example)
    for rule in doc.get("Statement", []):
        sid = rule["Sid"]
        assert sid not in rules
        rules[sid] = rule

source = "arn:aws:iam::222222222222:role/ReleaseOperator"
target = "arn:aws:iam::111111111111:role/ReleaseInspector"
runtime = "arn:aws:iam::111111111111:role/OrdersRuntime"
service = "ec2.amazonaws.com"
trust = rules["TrustEC2"]
passing = rules["PassOrdersRuntimeToEC2"]
assert trust["Principal"]["Service"] == service
assert trust["Action"] == "sts:AssumeRole" and trust["Effect"] == "Allow"
assert passing["Action"] == "iam:PassRole" and passing["Effect"] == "Allow"
assert passing["Resource"] == runtime
assert passing["Condition"]["StringEquals"]["iam:PassedToService"] == service
print("EC2 policy references agree")

def trace(grant=True, trusted=None, seconds=1800, version=42, minute=10):
    source_rule = rules["RequestInspectionRole"]
    trust_rule = rules["TrustReleaseOperator"]
    permission = rules["InspectRelease42"]
    if not grant or source_rule["Resource"] != target or (
        source_rule["Action"], source_rule["Effect"]
    ) != ("sts:AssumeRole", "Allow"):
        return "NO_SESSION", "SOURCE_GRANT"
    if trusted is None:
        trusted = trust_rule["Principal"]["AWS"]
    if trusted != source or (
        trust_rule["Action"], trust_rule["Effect"]
    ) != ("sts:AssumeRole", "Allow"):
        return "NO_SESSION", "TARGET_TRUST"
    role_max = 4 * 3600
    chain_max = 3600
    if not 900 <= seconds <= min(role_max, chain_max):
        return "NO_SESSION", "DURATION"
    if minute * 60 >= seconds:
        return "ISSUED", "EXPIRED"
    obj = f"arn:aws:s3:::example-orders-artifacts/releases/v{version}/app.zip"
    if permission["Resource"] != obj or (
        permission["Action"], permission["Effect"]
    ) != ("s3:GetObject", "Allow"):
        return "ISSUED", "S3_DENIED"
    return "ISSUED", "READ_OK"

cases = [
    ("baseline", {}, ("ISSUED", "READ_OK")),
    ("no-source", {"grant": False}, ("NO_SESSION", "SOURCE_GRANT")),
    ("wrong-trust", {"trusted": "arn:aws:iam::222222222222:role/Other"},
     ("NO_SESSION", "TARGET_TRUST")),
    ("too-long", {"seconds": 7200}, ("NO_SESSION", "DURATION")),
    ("wrong-object", {"version": 41}, ("ISSUED", "S3_DENIED")),
    ("expired", {"minute": 31}, ("ISSUED", "EXPIRED")),
]
for label, changes, expected in cases:
    result = trace(**changes)
    print(label, *result)
    assert result == expected, label
PY
```

Expected output

```text
EC2 policy references agree
baseline ISSUED READ_OK
no-source NO_SESSION SOURCE_GRANT
wrong-trust NO_SESSION TARGET_TRUST
too-long NO_SESSION DURATION
wrong-object ISSUED S3_DENIED
expired ISSUED EXPIRED
```

### Read the trace

- The first four assertions after the role definitions check that the EC2 trust and pass-role statements refer to the intended service and role.
- The source statement names the target role. The target trust names the source role. The program uses separate checks so you can distinguish their owners.
- The timing check uses the smaller of the four-hour configured role maximum and the one-hour chaining limit for this specific CLI example.
- Once a session has been issued, the model checks the credential age and then the precise object ARN.
- These result labels are teaching labels. AWS can return the same generic AccessDenied for several different causes. The order of the model’s checks is a debugging aid, not a claim about AWS internal processing order.

## 6. Change the duration and test renewal

Before running this block, predict what happens at minute 31 if a provider obtained a replacement at minute 25. Use a 30-minute lifetime for both credential sets.

```bash
python3 - <<'PY'
lifetime = 30
for minute in (20, 29, 31, 56):
    static_valid = minute < lifetime
    issued = 25 if minute >= 25 else 0
    refreshed_valid = minute < issued + lifetime
    print(minute, static_valid, refreshed_valid)
PY
```

Expected output, with columns for elapsed minutes, original credentials and credentials after one successful refresh

```text
20 True True
29 True True
31 False True
56 False False
```

The replacement is valid until minute 55. The last line assumes no further renewal. Minute 25 is an invented refresh time for this simulation. Real refresh timing depends on the credential provider.

**Challenge** — In the step 5 block, add the following lines immediately before the final PY line. Keep the existing six tests.

```python
for duration in (899, 900, 3600, 3601):
    print(duration, *trace(seconds=duration))
```

Expected extra output

```text
899 NO_SESSION DURATION
900 ISSUED READ_OK
3600 ISSUED READ_OK
3601 NO_SESSION DURATION
```

These cases use the baseline read at minute 10. A 15-minute session still works at minute 10. Change the read time to minute 16 for the 900-second case and predict its new result.

## 7. Review the CLI profile without running it

Find the INI block in the lesson. Trace the source profile, target role ARN, session name, duration and Region. Write the expected assumed-role ARN on paper. Compare with the fictional caller response in the lesson.

Explain why an existing cached session can let the caller check succeed even if a new assumption would now fail. A cached session is evidence about the credentials used for that request. It cannot prove that the next refresh will succeed.

## 8. Troubleshoot and clean up

| Symptom | First check |
|---|---|
| FileNotFoundError | Verify the current directory contains DOCS.md. |
| KeyError for a statement ID | Confirm you are using the Day 6 lesson and that the JSON examples are intact. |
| Shell waits for more input | Make sure the closing PY starts in column one. Cancel with Ctrl+C if needed. |
| Assertion error after changing inputs | Compare the modified case with the original expected values. Restore the original block for a clean baseline. |

The code uses Python’s standard library and retains no credentials or resources. No cleanup is required. Avoid saving real role ARNs, account details, session tokens or logs in the public repository.

## 9. Learner observations

- My five policy owners —
- Why passing the role is different from assuming it —
- First failed step in each scenario —
- Why v41 fails for the inspector but is available to the runtime —
- Why the original credential set failed after 31 minutes —
- What happens when renewal fails —
- A remaining question for Day 7 —
