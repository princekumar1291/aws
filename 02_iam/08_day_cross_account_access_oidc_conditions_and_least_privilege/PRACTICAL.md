# Day 8 — Test GitHub OIDC trust and cross-account release permissions

## What we will learn through this practical

- Reproduce the failed deployment after adding a GitHub environment.
- Build a staging configuration from the production design and verify isolation in both directions.
- Detect an overly broad trust policy with a negative test.
- Distinguish a failed cross-account assumption from a failed S3 write.

## 1. Prepare a local terminal

Read [Day 8](DOCS.md) first. From the root of your local course repository, run the following commands in Bash or Zsh. Keep this terminal in the day folder for the remaining exercises.

```bash
cd 02_iam/08_day_cross_account_access_oidc_conditions_and_least_privilege
python3 --version
ls DOCS.md PRACTICAL.md
```

Expect Python 3.8 or newer and both Markdown files. If the folder is missing, check your current directory and repository revision. The Python commands below use only the standard library. Paste each complete block, including the final `PY` on a line by itself.

**Cost and scope.** This exercise uses synthetic claim values and local files. It makes no network calls, requests no credentials, creates no resources and has no AWS cost. The workflow in the lesson is a design example. Leave it in Markdown. Never paste a live token into the lab.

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

## 3. Reproduce the change and test trust

This block loads the three JSON examples in lesson order. It derives a separate staging trust policy in memory. The function checks one federated provider, one action and exact string conditions. A missing claim fails the comparison. It assumes GitHub already issued an authentic, unexpired token. It does not verify signatures, contact STS or implement other IAM operators.

```bash
python3 - <<'PY'
from pathlib import Path
import copy, json, re

docs = Path("DOCS.md").read_text()
claims, trust, permissions = [
    json.loads(s) for s in re.findall(r"^```json\n(.*?)\n```", docs, re.M | re.S)
]
prefix = "token.actions.githubusercontent.com:"
prod = trust["Statement"][0]
stage = copy.deepcopy(prod)
stage["Principal"]["Federated"] = (
    "arn:aws:iam::222222222222:oidc-provider/token.actions.githubusercontent.com"
)
stage["Condition"]["StringEquals"][prefix + "sub"] = (
    "repo:acme@123456/orders@456789:environment:staging"
)

def check(policy, token, account):
    provider = f"arn:aws:iam::{account}:oidc-provider/token.actions.githubusercontent.com"
    if token.get("iss") != "https://token.actions.githubusercontent.com":
        return "DENY issuer"
    if policy["Principal"]["Federated"] != provider:
        return "DENY provider"
    if policy["Effect"] != "Allow" or policy["Action"] != "sts:AssumeRoleWithWebIdentity":
        return "DENY statement"
    for key, expected in policy["Condition"]["StringEquals"].items():
        assert key.startswith(prefix)
        claim = key[len(prefix):]
        if token.get(claim) != expected:
            return "DENY " + claim
    return "ALLOW"

old = copy.deepcopy(prod)
old["Condition"]["StringEquals"][prefix + "sub"] = (
    "repo:acme@123456/orders@456789:ref:refs/heads/main"
)
staging = dict(claims, sub=claims["sub"].replace("production", "staging"))
feature = dict(claims, ref="refs/heads/feature/cart")
other = dict(claims, sub=claims["sub"].replace("orders@456789", "other@777777"))
absent = {k: v for k, v in claims.items() if k != "ref"}
cases = [
    ("old trust after change", old, claims, "111111111111", "DENY sub"),
    ("production", prod, claims, "111111111111", "ALLOW"),
    ("staging into production", prod, staging, "111111111111", "DENY sub"),
    ("staging", stage, staging, "222222222222", "ALLOW"),
    ("production into staging", stage, claims, "222222222222", "DENY sub"),
    ("feature", prod, feature, "111111111111", "DENY ref"),
    ("missing ref", prod, absent, "111111111111", "DENY ref"),
    ("other repository", prod, other, "111111111111", "DENY sub"),
    ("wrong audience", prod, dict(claims, aud="other"), "111111111111", "DENY aud"),
]
for label, policy, token, account, expected in cases:
    result = check(policy, token, account)
    print(label, "=>", result)
    assert result == expected, label

weaker = copy.deepcopy(prod)
del weaker["Condition"]["StringEquals"][prefix + "ref"]
observed = check(weaker, feature, "111111111111")
print("feature without ref check =>", observed)
assert observed == "ALLOW", "Expected to reproduce overly broad trust"
assert check(prod, feature, "111111111111") == "DENY ref"
print("original policy still rejects feature")
PY
```

Expected output

```text
old trust after change => DENY sub
production => ALLOW
staging into production => DENY sub
staging => ALLOW
production into staging => DENY sub
feature => DENY ref
missing ref => DENY ref
other repository => DENY sub
wrong audience => DENY aud
feature without ref check => ALLOW
original policy still rejects feature
```

**Interpret the controlled failure.** The last experiment deliberately makes the feature branch pass the simplified trust test. This is a failed security requirement even though the model correctly predicts the result. The production policy remains unchanged. In a real deployment, GitHub environment restrictions could prevent the job from reaching STS in the first place.

**Try another prediction.** In your terminal copy of the block, change the production token’s audience by inserting `claims["aud"] = "other"` just before the loop over cases. The original expectation will fail because the model checks the audience first. Rerun the unchanged block to recover. Its reporting order is a teaching choice.

## 4. Check both destinations and an existing key

The trust check established which role the job could obtain. Now test a session’s permissions independently. This example accepts only the single trailing wildcard used in the lesson. It assumes one allow statement and no other relevant policies. The list of existing objects is synthetic.

```bash
python3 - <<'PY'
from pathlib import Path
import json, re

raw = Path("DOCS.md").read_text()
policy = json.loads(re.findall(r"^```json\n(.*?)\n```", raw, re.M | re.S)[2])
prod = policy["Statement"][0]
stage = dict(prod, Resource="arn:aws:s3:::orders-staging-deployments/releases/*")
prod_bucket = "arn:aws:s3:::orders-production-deployments/"
stage_bucket = "arn:aws:s3:::orders-staging-deployments/"
new = "releases/v43/orders-service.zip"
old = "releases/v42/orders-service.zip"
existing = {prod_bucket + old}

def decide(statement, action, arn):
    pattern = statement["Resource"]
    assert pattern.endswith("/*") and pattern.count("*") == 1
    if (statement["Effect"] != "Allow" or statement["Action"] != action
            or not arn.startswith(pattern[:-1])):
        return "DENY"
    return "ALLOW replacement" if arn in existing else "ALLOW"

put = "s3:PutObject"
cases = [
    ("prod to prod", prod, put, prod_bucket + new, "ALLOW"),
    ("stage to stage", stage, put, stage_bucket + new, "ALLOW"),
    ("stage to prod", stage, put, prod_bucket + new, "DENY"),
    ("prod to stage", prod, put, stage_bucket + new, "DENY"),
    ("reports", prod, put, prod_bucket + "reports/payroll.csv", "DENY"),
    ("similar prefix", prod, put, prod_bucket + "releases-old/orders-service.zip", "DENY"),
    ("delete", prod, "s3:DeleteObject", prod_bucket + old, "DENY"),
    ("existing key", prod, put, prod_bucket + old, "ALLOW replacement"),
]
for label, statement, action, resource, expected in cases:
    result = decide(statement, action, resource)
    print(label, "=>", result)
    assert result == expected, label
PY
```

Expected output

```text
prod to prod => ALLOW
stage to stage => ALLOW
stage to prod => DENY
prod to stage => DENY
reports => DENY
similar prefix => DENY
delete => DENY
existing key => ALLOW replacement
```

Notice the slash after `releases`. It excludes `releases-old`. The original policy still allows a replacement. Before calling this design write-once, require an enforceable safeguard and an independent overwrite test. [AWS conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) explains the difference between creating an absent key and replacing an existing one.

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

If Python reports a missing file, check the working directory. A JSON unpacking error means the expected three fenced examples were missing or reordered. If a case raises an assertion, compare its first differing claim, action or ARN with the lesson. Repeat the unchanged block after each experiment.

No cleanup is required. The modified objects lived only in the Python process. No workflow, provider, bucket or IAM role was created.

Record your results without including tokens or account credentials.

- Which subject changed when the environment was added —
- Why the branch still needs a separate check —
- Which negative test exposed overly broad trust —
- Which operation could still replace a release —
- Where the second STS call failed in the broker scenario —
- My preferred account design and the trade-off —
