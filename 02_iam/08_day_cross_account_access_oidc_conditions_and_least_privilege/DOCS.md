# Day 8 — Cross-account access, OIDC, conditions, and least privilege

Your GitHub Actions workflow publishes an Orders release from `main`. You add one line to require production approval.

```yaml
environment: production
```

The reviewer approves the job. The next step fails.

```text
Before the change    AssumeRoleWithWebIdentity succeeded
After the change     AccessDenied on sts:AssumeRoleWithWebIdentity
S3 upload            Never started
```

The branch, repository and AWS role are unchanged. **What changed in the identity that AWS received?**

## 1. What we will learn

- Trace how GitHub Actions obtains temporary AWS credentials without storing long-lived AWS keys.
- Read an OpenID Connect (OIDC) token’s claims and predict whether a trust policy matches.
- Separate staging and production permissions across two AWS accounts.
- Compare direct federation with cross-account role assumption.
- Locate a failure before changing permissions and test that forbidden operations stay blocked.

## 2. Design the release path

We will use a fictional repository called `acme/orders`. A build job produces an artifact. A separate publishing job uploads the approved artifact. The application runtime from Day 7 reads it later.

| Environment | AWS account | Publishing role | Permitted destination |
|---|---|---|---|
| Staging | `222222222222` | `OrdersStagePublisher` | `s3://orders-staging-deployments/releases/*` |
| Production | `111111111111` | `OrdersProdPublisher` | `s3://orders-production-deployments/releases/*` |

Both jobs run from `main`. Only the production job should obtain the production role. Each bucket belongs to the account in its row. Assume ordinary single-part uploads with S3-managed encryption and no additional grants or restrictions unless stated.

**Start with the operation.** The publisher needs to upload a known file to a known key. It has no reason to read customer data, delete releases, administer IAM or assume the application’s runtime role.

## 3. How GitHub obtains AWS credentials

OIDC lets a trusted issuer make signed statements about an identity. Here GitHub is the issuer, the identity is a workflow job, and AWS Security Token Service (STS) verifies the evidence before issuing a role session.

```mermaid
sequenceDiagram
    participant J as Publishing job
    participant G as GitHub OIDC
    participant T as AWS STS
    participant S as Amazon S3
    J->>G: Request ID token for sts.amazonaws.com
    G-->>J: Signed job identity token
    J->>T: AssumeRoleWithWebIdentity with token and role ARN
    T->>T: Validate token and evaluate role trust
    T-->>J: Temporary AWS credentials and expiration
    J->>S: Sign PutObject using AWS credentials
    S-->>J: Success or AccessDenied
```

There are two different credentials in this sequence.

| Credential | Issued by | Used for |
|---|---|---|
| OIDC ID token, a signed JSON Web Token (JWT) | GitHub | Presenting job identity to STS |
| Access key ID, secret access key and session token | AWS STS | Signing AWS API requests as the role session |

The first exchange needs no pre-existing AWS access key. Once issued, the AWS session has its own expiration. If the ID token expires five minutes after the exchange, that alone does not terminate a 15-minute AWS session. Keep both credentials out of logs. [AWS web identity API](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)

## 4. Diagnose the failed approval change

A **claim** is a named fact inside the token. These are selected fictional claims after the change.

```json
{
  "iss": "https://token.actions.githubusercontent.com",
  "aud": "sts.amazonaws.com",
  "sub": "repo:acme@123456/orders@456789:environment:production",
  "ref": "refs/heads/main"
}
```

| Claim | Question it answers |
|---|---|
| `iss` — issuer | Who signed this token? |
| `aud` — audience | Which recipient is the token intended for? |
| `sub` — subject | Which repository and job context does GitHub identify? |
| `ref` — Git reference | Which branch or tag triggered this run? |

Compare the subjects for a push to the same branch using GitHub’s default subject template with immutable IDs.

```text
Before  repo:acme@123456/orders@456789:ref:refs/heads/main
After   repo:acme@123456/orders@456789:environment:production
```

**The environment replaces the branch context inside the default subject.** The separate `ref` claim still identifies `main`. A trust policy expecting the first string rejects the second. S3 has received no request, so expanding the bucket permissions cannot fix this failure.

GitHub.com uses owner and repository IDs in the default subject for repositories created after July 15, 2026. Older repositories may use the name-only form, such as `repo:acme/orders:environment:production`. Opt-ins, renames, transfers and customized subject templates can affect the format. Check the repository’s actual configuration before writing an exact match. [GitHub OIDC subject reference](https://docs.github.com/en/actions/reference/security/oidc)

## 5. Write the production role’s trust policy

For direct federation, register GitHub’s OIDC provider in each account containing a role that trusts it. Use `https://token.actions.githubusercontent.com` as the provider URL and `sts.amazonaws.com` as the audience for this example. The provider and its trusting role must be in the same AWS account. [AWS OIDC provider setup](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)

Attach the following trust policy to `OrdersProdPublisher` in our design.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111111111111:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:acme@123456/orders@456789:environment:production",
          "token.actions.githubusercontent.com:ref": "refs/heads/main"
        }
      }
    }
  ]
}
```

Read the statement from the outside in.

1. **Principal** identifies the registered provider. Many repositories use the same issuer, so this alone cannot identify our repository.
2. **Action** selects the STS operation that exchanges a web identity token.
3. **Condition** requires a case-sensitive match for all three keys. A missing required key also fails this `StringEquals` check.

| Job | Audience matches | Subject matches | Ref matches | Trust result |
|---|---|---|---|---|
| Production from `main` | Yes | Yes | Yes | Allow |
| Staging from `main` | Yes | No | Yes | Deny |
| Production from `feature/cart` | Yes | Yes | No | Deny |
| Production token intended for another audience | No | Yes | Yes | Deny |

The third row explains why checking the branch separately matters. AWS supports GitHub’s `ref` condition key. IAM also requires a meaningful `sub` condition for GitHub trust. A repository-wide wildcard can still admit unintended jobs. [AWS GitHub condition keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html) · [GitHub trust requirements](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html) · [IAM condition logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-logic-multiple-context-keys-or-values.html)

Configure the GitHub production environment to restrict deployment branches and require review where supported. The word `production` in a token identifies an environment. It does not independently prove that a human reviewed the deployment. Protect workflow changes too, because another workflow matching the same claims could qualify. [GitHub environment protections](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)

## 6. Limit what the session can do

Attach this separate **permissions policy** to the production role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::orders-production-deployments/releases/*"
    }
  ]
}
```

The trust policy decides who can obtain the session. This policy supplies the session’s upload permission. Day 7’s boundaries, resource policies and organization controls still apply.

| Request | Result under our assumptions |
|---|---|
| Upload `releases/v43/orders-service.zip` | Allowed |
| Upload `reports/payroll.csv` | Denied |
| Delete `releases/v42/orders-service.zip` | Denied |
| Upload a replacement at `releases/v42/orders-service.zip` | **Allowed** |

The last row matters during rollback. A publisher with `PutObject` can write an existing key even without `DeleteObject`. If releases must be immutable, design and enforce a write-once control. Unique filenames alone cannot enforce that requirement. [S3 PutObject behavior](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html)

For staging, change the provider account to `222222222222`, the subject suffix to `environment:staging` and the destination to `arn:aws:s3:::orders-staging-deployments/releases/*`. Keep the branch and audience checks. Test each role against the other environment’s bucket.

## 7. Connect GitHub Actions to the role

This example stops after verifying the caller. It uses fictional account details and performs no upload. It would require the provider, role and environment described above.

```yaml
name: Verify production identity
"on":
  push:
    branches: [main]

jobs:
  verify:
    runs-on: ubuntu-latest
    environment: production
    permissions:
      id-token: write
    steps:
      - uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
        with:
          role-to-assume: arn:aws:iam::111111111111:role/OrdersProdPublisher
          role-session-name: orders-${{ github.run_id }}
          aws-region: ap-south-1
          role-duration-seconds: 900
          allowed-account-ids: "111111111111"
      - run: aws sts get-caller-identity --query Arn --output text
```

- `id-token: write` lets the job request an OIDC token. AWS evaluates the role separately.
- The action requests a 900-second session. The account check catches an unexpected account, and the session name connects the run to its AWS identity.
- The job needs no source checkout. Keep unrelated build steps outside the job that receives production credentials.

For a fictional run numbered 8241, expect an ARN like this.

```text
arn:aws:sts::111111111111:assumed-role/OrdersProdPublisher/orders-8241
```

This confirms the active identity. Only a separate authorization check can establish upload access. [GitHub OIDC setup](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) · [AWS credentials action](https://github.com/aws-actions/configure-aws-credentials) · [GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)

## 8. When is this actually cross-account access?

Our two-account design uses **direct federation**. Each job exchanges its GitHub token directly for a role in the destination account. Neither AWS account needs to trust the other.

A central tooling design introduces a second STS call.

```mermaid
flowchart TD
    G["GitHub production job"] -->|AssumeRoleWithWebIdentity| A["Account 222222222222 - OrdersBroker"]
    A -->|AssumeRole| B["Account 111111111111 - OrdersProdPublisher"]
    B -->|PutObject| S["Production bucket"]
```

In this alternative, three permissions decisions matter after the broker session exists.

| Location | Required authorization |
|---|---|
| Broker identity policy in the tooling account | Allow `sts:AssumeRole` on the exact production role ARN |
| Production role trust policy | Trust `arn:aws:iam::222222222222:role/OrdersBroker` for `sts:AssumeRole` |
| Production role permissions | Allow the approved S3 upload |

The second call uses AWS role credentials. Production sees the broker as the caller. Do not assume the original GitHub claims are automatically re-evaluated there. If staging can obtain the same broker with the same permissions, it may also reach production. Use distinct broker roles and constrained trust if you choose this design.

Role chaining limits the second session to one hour. For these two environments, I would choose direct federation so each target role can evaluate the GitHub claims itself. [Cross-account authorization](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html) · [STS role chaining](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)

## 9. Practical walkthrough and troubleshooting

Open the [Day 8 console practical](https://github.com/princekumar1291/aws/blob/main/02_iam/08_day_cross_account_access_oidc_conditions_and_least_privilege/PRACTICAL.md). Use the trust policy for a claim comparison and the permissions policy in IAM Policy Simulator.

1. Reproduce the branch-to-environment subject mismatch.
2. Test staging, production, a feature branch and a different repository.
3. Cover the branch check on paper and identify which unwanted job could now qualify.
4. Compare a missing cross-account trust relationship with a denied upload.

| Symptom | Investigate first |
|---|---|
| Job waits for approval | GitHub environment rules |
| Job cannot request an ID token | Job permissions and OIDC availability |
| STS rejects the token | Issuer, audience, validity and registered provider |
| STS denies role assumption | Target role, action and exact trust conditions |
| Expected caller ARN, then S3 403 | Object ARN, action and Day 7 policy layers |

## 10. Check your understanding

1. Why did adding approval break the original workflow?
2. Can a production job from another branch have the same default environment subject?
3. Why can an upload-only role still damage rollback?
4. In the broker design, can a production trust policy alone authorize the cross-account hop?

### Answer guide

1. Adding the environment changed the subject expected by the trust policy.
2. **Yes.** Check the separate `ref` claim and enforce environment deployment rules.
3. It can replace an existing release at a permitted key.
4. **No.** The broker also needs permission to assume the target role.

## 11. Key takeaways

Debug a deployment by finding the **first failed operation**. GitHub controls whether the job can request identity evidence. STS evaluates whether that identity can obtain the role. The destination service evaluates what the resulting session may do.

**Day 9** brings these decisions together in an IAM troubleshooting lab.
