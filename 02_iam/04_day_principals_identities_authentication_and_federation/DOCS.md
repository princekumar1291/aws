# Day 4 — Principals, identities, authentication, and federation

**Module 02 — IAM and STS**

Your GitHub Actions job uploads a release to S3. The deployment turns green. Thirty seconds later, the application on EC2 fails to start.

```text
CI job     PutObject  releases/v42/orders-service.zip    200 OK
EC2 app    GetObject  releases/v42/orders-service.zip    403 AccessDenied
```

You sign in, download the same file successfully and restart the application. It fails again.

**Whose permissions would you investigate first?**

Start with the credentials the application actually used. Three actors touched the same object. Each made a separate request, and your successful download tested only one of them.

---

## 1. What we will learn

By the end of this lesson, you should be able to trace a request from the person or program that started it to the AWS principal that made it.

| Question | What you will learn |
|---|---|
| Who made the request? | Distinguish users, groups, roles and role sessions. |
| How did they obtain access? | Trace workforce sign-in, GitHub federation and EC2 instance profiles. |
| What does AWS evaluate? | Separate permission to assume a role from permission to use S3. |
| Where did the request fail? | Use identity evidence to choose the next diagnostic step. |

**Prerequisites** — Day 1’s API request model, Day 2’s account boundaries and Day 3’s `aws sts get-caller-identity` command. The practical works offline with Python 3.

---

## 2. What is AWS IAM?

AWS Identity and Access Management (IAM) lets you define identities and control access to AWS resources.

Imagine everyone on your team uses one shared access key. The engineer needs to inspect a release, the pipeline needs to publish it, and the application needs to download it. If you give that key upload permission, every holder of the key can attempt uploads with the same authority. Rotating it also affects all three consumers.

Instead, give each actor a separate access path.

```mermaid
flowchart LR
    Human["Engineer"] -->|Identity Center| H["Inspection session"]
    Job["GitHub Actions"] -->|OIDC| C["Publisher session"]
    App["EC2 application"] -->|Instance profile| R["Runtime session"]
    H -->|GetObject| S3[("S3 release")]
    C -->|PutObject| S3
    R -->|GetObject| S3
```

The arrows show the **intended design**. We still need evidence that each process obtained the expected credentials and that AWS permits the requested operation.

[AWS IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) recommend federation and temporary credentials for people, and roles with temporary credentials for workloads.

## 3. Identity, principal, credential and permission

These words describe different parts of the same request.

| Term | Meaning | Example |
|---|---|---|
| Identity | An IAM object to which permissions can be attached | The role `OrdersRuntime` |
| Principal | The caller AWS evaluates for a request | A session of `OrdersRuntime` |
| Credentials | Material the client uses to authenticate | Temporary access key ID, secret access key and session token |
| Action | The operation being authorized | `s3:GetObject` |
| Resource | The target of the operation | `arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip` |
| Context | Additional facts available during evaluation | Whether the request used secure transport |

**Authentication** establishes who made a request. **Authorization** determines whether that caller may perform the action on the resource under the applicable conditions. [How IAM works](https://docs.aws.amazon.com/IAM/latest/UserGuide/intro-structure.html)

### 3.1 Which identities can actually make requests?

| Identity or object | How it works |
|---|---|
| AWS account root user | Has extensive account authority. Protect it with MFA and reserve it for tasks requiring root. |
| IAM user | A persistent identity in an account. It can have credentials and make requests directly. |
| IAM user group | Collects IAM users so you can manage shared permissions. It cannot sign in, hold credentials or make a request. |
| IAM role | A persistent definition of who can assume it and what access it can provide. Multiple sessions can use the same role. |
| Role session | A temporary identity obtained by assuming a role. Its credentials can authenticate API requests. |
| AWS service principal | Identifies an AWS service in a policy. For example, a role can trust `ec2.amazonaws.com`. |

An IAM user named Priya belongs to the IAM group `Developers`. A group policy allows an S3 read. Priya uses her IAM user credentials to make the request. **Priya is the caller.** The group explains one possible source of her permission.

If Priya assumes a role first, the subsequent S3 request uses the role session. Her IAM user’s group permissions do not automatically carry over into that session.

See [IAM identities](https://docs.aws.amazon.com/IAM/latest/UserGuide/id.html) and [principals in AWS policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html).

### 3.2 Root user versus administrator

An administrator role can have broad permissions. Assuming it still creates a role session. It does not turn you into the account root user. Some account operations specifically require root, and applicable controls can limit an administrator session.

## 4. A role and a session have different ARNs

Consider these fictional Amazon Resource Names (ARNs).

```text
IAM role
arn:aws:iam::111111111111:role/ArtifactPublisher

STS role session
arn:aws:sts::111111111111:assumed-role/ArtifactPublisher/build-1842
```

Read the second ARN from left to right.

- `sts` identifies the AWS Security Token Service namespace.
- `111111111111` is the account containing the assumed role.
- `assumed-role` tells you that these credentials represent a role session.
- `ArtifactPublisher` is the role name.
- `build-1842` is the session name.

A later run can use the same role with a different session name. The name helps correlate activity with a build, but a name alone cannot prove which repository or person initiated it. Check the original assumption event and the corresponding workflow run when attribution matters.

---

## 5. How an engineer signs in through federation

**Federation** lets AWS rely on identity information from a trusted identity provider (IdP). A company can manage employee sign-in centrally and assign AWS access without creating a separate IAM user for every engineer in every account.

In this example, Priya uses IAM Identity Center with a corporate identity provider.

```mermaid
sequenceDiagram
    participant P as Priya
    participant IdP as Corporate IdP
    participant IC as IAM Identity Center
    participant CLI as AWS CLI
    participant S3 as Amazon S3
    P->>CLI: Start SSO login
    CLI->>IC: Start browser authorization
    P->>IdP: Sign in and complete MFA
    IdP-->>IC: Confirm identity
    IC-->>CLI: Authorized SSO session
    CLI->>IC: Request assigned account and role
    IC-->>CLI: Temporary role credentials
    CLI->>S3: Signed GetObject request
    S3-->>CLI: Object or error
```

### 5.1 What happens before Priya signs in?

An administrator assigns Priya or her workforce group a **permission set** in a particular AWS account. Identity Center provisions and manages a corresponding IAM role in that account.

A workforce group used for account assignments and an IAM user group inside an account are different objects. You do not add the generated IAM role to an IAM user group.

### 5.2 What happens after sign-in?

The CLI can use the authorized single sign-on (SSO) session to obtain temporary credentials for an assigned role. It uses those credentials to sign the S3 request. S3 evaluates that AWS request. Priya’s corporate password never needs to be sent to S3.

This explains a common incident. Priya can sign in successfully but cannot see the expected AWS account. Check her account assignment and group membership before inspecting the bucket policy.

[Identity Center permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html) · [AWS CLI SSO configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)

---

## 6. How GitHub Actions obtains AWS credentials

A continuous integration (CI) job needs to publish a release without depending on an engineer’s browser session. GitHub Actions supports **OpenID Connect (OIDC)** for this purpose.

```mermaid
sequenceDiagram
    participant Job as GitHub Actions job
    participant GH as GitHub OIDC provider
    participant STS as AWS STS
    participant S3 as Amazon S3
    Job->>GH: Request an identity token
    GH-->>Job: Token with signed claims
    Job->>STS: AssumeRoleWithWebIdentity
    alt Token and role trust accepted
        STS-->>Job: Temporary publisher credentials
        Job->>S3: Signed PutObject request
        S3-->>Job: Upload succeeds or fails
    else Federation fails
        STS-->>Job: No session issued
    end
```

### 6.1 What does the token tell AWS?

A claim is a statement in the token. Three claims matter especially when reviewing the trust relationship.

| Claim | Question |
|---|---|
| `iss` — issuer | Which provider issued the token? |
| `aud` — audience | Which recipient was the token intended for? |
| `sub` — subject | Which workflow context does the token represent? |

For the standard AWS integration, review the intended audience and constrain the subject to the approved repository and deployment context. A job using a GitHub environment can have a different subject from a branch-based job. Check the actual subject format for the repository before writing trust conditions.

### 6.2 Three independent decisions

1. **Can the job request an OIDC token?** GitHub’s `id-token: write` permission enables that request.
2. **Can the job obtain an AWS session?** STS validates the token and evaluates the role’s trust requirements.
3. **Can the session upload the release?** AWS evaluates the signed S3 request for `s3:PutObject` on the target object.

If step 2 fails, adding an S3 permission to the role cannot repair the trust relationship. If step 2 succeeds and S3 denies step 3, investigate the effective session and S3 authorization.

[GitHub OIDC with AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) · [STS AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)

---

## 7. How an EC2 application obtains credentials

The release is uploaded. How does the application download it when nobody is logged in?

### 7.1 Role versus instance profile

- The **role** defines trust and permissions.
- The **instance profile** is the container AWS uses to associate a role with an EC2 instance.
- The **Instance Metadata Service (IMDS)** makes temporary credentials for that attached role available to software on the instance.

```mermaid
flowchart TD
    Profile["Instance profile containing OrdersRuntime"] --> EC2["EC2 instance"]
    EC2 --> App["Orders application"]
    App --> SDK["AWS SDK credential provider chain"]
    SDK --> Choice{"Earlier credential source selected?"}
    Choice -->|Yes| Other["Use that source"]
    Choice -->|No| IMDS["Try the EC2 metadata provider"]
    IMDS -->|Credentials available| Role["OrdersRuntime session"]
    IMDS -->|Unavailable| Fail["Credential resolution fails"]
    Role --> S3["Signed S3 request"]
    Other --> S3
```

### 7.2 Why attaching the correct role may still leave the app broken

Suppose an old service configuration injects AWS credentials into the application environment. The application’s software development kit (SDK) selects them before it reaches the instance metadata provider.

You connect to the instance and run an identity check. Your interactive shell has no injected credentials and correctly reports `OrdersRuntime`. The application is still using a different identity.

**Check the caller from the failing process’s credential context.** An authorized diagnostic using the same SDK session as the application gives stronger evidence than a command in an unrelated shell. Never print secret keys, session tokens or metadata credential responses.

When the SDK uses the instance profile provider, AWS rotates the role credentials and supported SDKs refresh them. Copying temporary values into a static configuration loses that automatic refresh behavior.

[EC2 IAM roles](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) · [Instance profile credentials and rotation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-security-credentials.html)

---

## 8. Solve the opening incident

Here is the intended access for our example. Each actor needs access only to the relevant release objects.

| Actor | Intended role or assignment | Required action |
|---|---|---|
| Engineer | Release inspection | `s3:GetObject` |
| GitHub Actions | `ArtifactPublisher` | `s3:PutObject` |
| EC2 application | `OrdersRuntime` | `s3:GetObject` |

In this fictional incident, the application confirms that it is using `OrdersRuntime`. The team then finds that its only relevant allow covers this resource pattern.

```text
Allowed    arn:aws:s3:::orders-production-deployments/releases/v41/*
Requested  arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip
```

**The role is correct. The resource scope is stale.** The permission for version 41 does not match version 42. Assume there is no other applicable allow, no explicit deny and no additional encryption-key requirement in this example.

The narrow fix is to authorize the required version 42 object for the runtime role. Preserve version 41 access if rollback still requires it. Then verify that the application can download version 42 and that its intended restrictions still hold.

A real HTTP 403 alone would not prove this diagnosis. Check the exact object key, applicable policies, any explicit denies and encryption requirements. A missing object can also produce a 403 when the caller lacks bucket listing permission. [S3 GetObject behavior](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html)

---

## 9. Practical — trace the three callers

### Part A — Offline exercise

Predict the result of each row before running this Python example.

```python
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
```

Expected output

```text
devops-engg s3:GetObject MATCH
ArtifactPublisher s3:PutObject MATCH
OrdersRuntime s3:GetObject NO MATCH
OrdersRuntime s3:PutObject NO MATCH
```

Change only the runtime pattern to `releases/v42/orders-service.zip` and rerun. **Only row three should change.** Row four checks that fixing download access did not also grant upload access.

This exercise compares one action and one key pattern per role. It omits role trust, credential validation, resource policies and other IAM controls. A match is evidence about this model only.

### Part B — Optional identity check

Use your trusted sandbox profile for this optional check. Replace the example profile `devops-engg` with the name of your own learning profile.

```bash
aws sts get-caller-identity \
  --profile devops-engg \
  --region ap-south-1 \
  --query '{Account:Account,Arn:Arn}' \
  --output json \
  --no-cli-pager
```

The profile selects the credential configuration. The Region applies to the STS request. The query displays only the account and ARN. Keep the output private.

Identify the principal type, account, role and session name where applicable. Explain which of the three actors you actually tested. [GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) requires no permission grant and cannot demonstrate S3 access.

No infrastructure creation or cleanup is required for this exercise.

---

## 10. Interview and revision questions

1. Can an IAM user group appear as the caller of an S3 request?
2. Why can two requests show the same role name but different session names?
3. Why can an engineer complete MFA and still lack access to an AWS account?
4. Does GitHub’s `id-token: write` allow an S3 upload?
5. Why might a shell and an application on the same instance report different AWS identities?
6. Why test a forbidden upload after fixing a download?
7. What evidence would you need before blaming the runtime role for a 403?

### Answer guide

1. No. The group distributes permissions to IAM users. It cannot authenticate.
2. The role persists while separate assumptions create individual sessions.
3. Authentication can succeed without the required account assignment.
4. No. The job still needs an accepted role assumption and authorization for the S3 operation.
5. Their environments, profiles or SDK credential sources can differ.
6. It checks that the fix preserved least privilege.
7. Confirm the application’s actual caller, requested action, exact object, object existence and applicable access controls.

## 11. Key takeaways

- Trace each AWS request to the process and credentials that made it.
- Distinguish the permission to obtain a session from the permissions exercised with it.
- A successful deployment can coexist with a runtime access failure.
- Verify both the intended success and an operation that should remain forbidden.

**Day 5 — Policy JSON and the basics of policy evaluation.** We will turn the version 42 example into an IAM policy and work through allow, implicit deny and explicit deny.
