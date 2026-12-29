# Day 7 — Diagnose an S3 rollback failure across IAM and AWS Organizations policies

## What we will learn through this practical

- Reproduce a rollback failure with two independent causes.
- Test which changes restore the required access and which broaden it too far.
- Compare same-account role and session grants, then trace an organization policy.
- Write a recovery recommendation that accounts for the reason behind a denial.

Read [the lesson](DOCS.md) first. Use this fictional incident for every step.

## 1. Prepare the exercise

You need a terminal with Bash or Zsh and Python 3.8 or newer. Run the blocks in a terminal, from any directory. Each block is self-contained.

```bash
python3 --version
```

Expect a Python 3 version. If Python is unavailable, work through the tables on paper and use the expected output to check your reasoning.

**Scope and cost.** No credentials, network calls, package installs, persistent files or cloud resources are involved. AWS charges for these steps are zero. This is a local teaching model. It accepts facts you derive from the policies, so a wrong assumption about an ARN or condition will affect your conclusion. It does not parse policy JSON or simulate the full AWS authorization engine.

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

Before running the code, predict both the outcome and the cause for every row. Each experiment starts from the original state.

| Experiment | Boundary includes v41 | Bucket denies v41 | Your prediction |
|---|---|---|---|
| Original | No | Yes | |
| Approve in boundary | Yes | Yes | |
| Clear quarantine | No | No | |
| Resolve both | Yes | No | |

## 3. Isolate the causes

The shell passes the lines between `<<'PY'` and `PY` to Python. The quoted delimiter prevents shell expansion. The function records all blockers in a list. In AWS, a single explicit deny already decides the request and a 403 may mention just one reason.

```bash
python3 - <<'PY'
def inspect_read(in_boundary, quarantined):
    blockers = []
    if quarantined:
        blockers.append("bucket explicit deny")
    if not in_boundary:
        blockers.append("boundary missing allow")
    return "DENY / " + " / ".join(blockers) if blockers else "ALLOW"

cases = [
    ("original", False, True),
    ("boundary changed", True, True),
    ("quarantine cleared", False, False),
    ("both resolved", True, False),
]
for label, permitted, blocked in cases:
    print(label, "=>", inspect_read(permitted, blocked))
PY
```

Expected output

```text
original => DENY / bucket explicit deny / boundary missing allow
boundary changed => DENY / bucket explicit deny
quarantine cleared => DENY / boundary missing allow
both resolved => ALLOW
```

The role grant stayed constant throughout. Adding another identical role grant changes none of the inputs. If the incident is real, obtain the artifact owner’s decision on the quarantine. The last row assumes the artifact was independently approved.

## 4. Compare grants and organization controls

Here we isolate one S3 read. `role_grant` means an identity-based allow. The bucket can be silent or name an exact role or session ARN. The model assumes root and account allow the action, one OU lies between them, and no session policy applies. Each string in `ou_allows` stands for the service coverage of one policy at that OU. The explicit deny flags represent already matched statements.

Predict how many of these nine reads will succeed.

```bash
python3 - <<'PY'
def decide(role_grant=True, bucket="silent", boundary=True,
           ou_allows=("all",), scp_deny=False, rcp_deny=False,
           bucket_deny=False):
    if scp_deny:
        return "DENY / SCP explicit deny"
    if rcp_deny:
        return "DENY / RCP explicit deny"
    if bucket_deny:
        return "DENY / bucket explicit deny"
    if not any(service in ("all", "s3") for service in ou_allows):
        return "DENY / no OU allow"
    if bucket == "session":
        return "ALLOW / direct session grant"
    if not (role_grant or bucket == "role"):
        return "DENY / no grant"
    if not boundary:
        return "DENY / boundary missing allow"
    return "ALLOW / role"

cases = [
    ("boundary alone", dict(role_grant=False)),
    ("bucket names role", dict(role_grant=False, bucket="role")),
    ("role limited", dict(role_grant=False, bucket="role", boundary=False)),
    ("session grant", dict(role_grant=False, bucket="session", boundary=False)),
    ("quarantine", dict(bucket="session", boundary=False, bucket_deny=True)),
    ("EC2 only", dict(ou_allows=("ec2",))),
    ("two OU policies", dict(ou_allows=("ec2", "all"))),
    ("parent deny", dict(scp_deny=True)),
    ("resource deny", dict(rcp_deny=True)),
]
for name, changes in cases:
    print(name, "=>", decide(**changes))
PY
```

Expected output

```text
boundary alone => DENY / no grant
bucket names role => ALLOW / role
role limited => DENY / boundary missing allow
session grant => ALLOW / direct session grant
quarantine => DENY / bucket explicit deny
EC2 only => DENY / no OU allow
two OU policies => ALLOW / role
parent deny => DENY / SCP explicit deny
resource deny => DENY / RCP explicit deny
```

Three reads succeed. Compare rows 3 and 4. The grant recipient changes which implicit limits apply. Compare rows 6 and 7. The second allow at the same OU restores service coverage. An explicit deny still wins in row 8.

**Try a controlled failure.** In the block above, change the two-policy tuple to `("ec2", "lambda")` and rerun it. Expect `two OU policies => DENY / no OU allow`. Both policies permit services, but neither covers S3. Restore the original tuple to reproduce the initial result.

The model returns one reason in a chosen order. Never infer AWS error ordering from it. It omits wildcard principal conditions, explicit identity and boundary denies, cross-account evaluation, different services and most request context. Use [AWS evaluation rules](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html) when those details matter.

## 5. Verify the proposed recovery with positive and negative tests

Assume the owner has cleared v41 and the role and boundary should permit exactly the two approved downloads. An upload and a future release must remain unavailable. The code models a request as an action and key in a single fixed bucket. Set intersection represents the identity-based route. There are no other grants or restrictions in this test.

```bash
python3 - <<'PY'
def read(release):
    return ("s3:GetObject", "releases/" + release + "/orders-service.zip")

v41, v42, v43 = [read(v) for v in ("v41", "v42", "v43")]
upload = ("s3:PutObject", v42[1])
role = {v41, v42}
boundary = {v41, v42}
expected = {v41: True, v42: True, v43: False, upload: False}
effective = role & boundary
for request, required in expected.items():
    allowed = request in effective
    print(*request, "ALLOW" if allowed else "DENY")
    if allowed != required:
        raise SystemExit("Unexpected result for " + str(request))
print("All four checks passed")
PY
```

Expected output

```text
s3:GetObject releases/v41/orders-service.zip ALLOW
s3:GetObject releases/v42/orders-service.zip ALLOW
s3:GetObject releases/v43/orders-service.zip DENY
s3:PutObject releases/v42/orders-service.zip DENY
All four checks passed
```

**Prove the tests catch a mistake.** Add `v43` to the role set only. All four checks should still pass because the boundary excludes it. Now add `v43` to the boundary set too. The script should stop with `Unexpected result` on v43 and exit unsuccessfully. Restore both sets and rerun the original block.

This demonstrates why reviewing both policies matters even when a negative test passes. An unnecessarily broad role grant can become effective when a boundary changes later.

## 6. Make the incident decision

Write a short incident update using the evidence above. Include the exact failed operation, both observed controls, who must approve a change and how you will test it.

If the storage team reports a compromised build, keep it quarantined. Coordinate a known-good alternative and verify the approved key, artifact integrity and application health. If v41 has been independently cleared, review the narrowly scoped changes with the relevant policy owners. Repeat the authorized positive and negative tests in an isolated learning environment before relying on any real recovery plan.

If the model output differs, check spelling, capitalization and Boolean values. A one-element Python tuple requires a trailing comma. If the shell keeps prompting, put the closing `PY` alone at the start of its line.

## 7. Cleanup and learner observations

Each Python process exits after its block. There are no AWS resources to remove. Discard any temporary copies you made. Record only sanitized observations.

- My original prediction and any mismatch —
- The two independent blockers —
- Why a second allow at the OU changed the result —
- Which negative test failed when both sets expanded —
- My incident update and approval decision —
- A question I still have —
