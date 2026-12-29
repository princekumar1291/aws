# Day 6 — Roles, trust policies, STS, and temporary credentials

**Module 02 — IAM and STS**

On Day 5, we gave `OrdersRuntime` permission to download two releases from S3. Today the application fails before it downloads either file.

```text
09:00  EC2 instance starts with the OrdersRuntime role
09:01  Application calls sts:AssumeRole on OrdersRuntime
09:01  AccessDenied
09:01  Application exits before calling S3
```

A teammate suggests adding `s3:GetObject` again. Another suggests allowing the role to assume itself.

**What would you check before changing either policy?**

Check why the application calls `AssumeRole` at all. In this example, EC2 has already obtained credentials for the attached role. The application can use those credentials through the AWS SDK. Its extra attempt to assume the same role is the failing request.

By the end of this lesson, you’ll be able to prove that diagnosis and explain when an explicit role assumption really is necessary.

---

## 1. What we will learn

| Question | What you should be able to explain |
|---|---|
| Who can use a role? | Read the role’s trust policy and identify the caller. |
| Who can assign a role to EC2? | Distinguish `iam:PassRole` from `sts:AssumeRole`. |
| What does STS return? | Identify the role session, temporary credentials and expiration. |
| Which permissions apply? | Separate the source identity’s permissions from the target session’s permissions. |
| Why does a long-running job fail? | Diagnose role chaining, expired credentials and failed refresh. |

**Prerequisites** — Day 4’s role session ARN and Day 5’s policy evaluation rules. Use the IAM console and the supplied fictional records.

## 2. Separate the three decisions

Imagine a deployment engineer launches an EC2 instance. The application on that instance must download `releases/v42/orders-service.zip`.

Three different authorization decisions are involved.

| Decision | Whose authority matters? | What is being checked? |
|---|---|---|
| Assign the role | Deployment identity | Can it launch the instance and pass this role to EC2? |
| Obtain a role session | EC2 service | Does the role trust EC2 to assume it? |
| Download the release | Application using role credentials | May this session read the specific S3 object? |

```mermaid
flowchart TD
    Deploy["Deployment identity"] -->|Launch with instance profile| EC2["EC2"]
    Deploy -.-> Pass["Check iam:PassRole on OrdersRuntime"]
    EC2 -->|Assume role| Trust{"Does OrdersRuntime trust EC2?"}
    Trust -->|No| Stop["No usable runtime session from this role"]
    Trust -->|Yes| Session["Temporary role credentials"]
    Session --> SDK["Application SDK"]
    SDK -->|Signed GetObject| S3{"Is the object read allowed?"}
    S3 -->|Yes| Read["Download release"]
    S3 -->|No| Denied["Investigate S3 authorization"]
```

The dotted line represents a permission check during deployment. There is no separate `PassRole` API call that returns credentials. When investigating it in CloudTrail, inspect the service operation that received the role, such as `RunInstances`. [AWS guidance on passing roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)

---

## 3. Read the policies for the EC2 path

### 3.1 The trust policy belongs to OrdersRuntime

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TrustEC2",
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Read this from the role’s perspective. “I trust the EC2 service to assume me.”

| Field | Why it matters |
|---|---|
| `Principal.Service` | Identifies EC2 as the trusted service. |
| `Action` | Specifies the operation through which EC2 obtains a session. |
| `Effect` | Allows the matching assumption request. |
| No `Resource` field | The role holding this trust policy is already the target. |

Notice what is absent. The policy grants no S3 access, and it does not name the application’s existing role session as a trusted caller.

### 3.2 The deployment identity needs permission to pass the role

Here is the relevant part of the deployer’s permissions policy.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PassOrdersRuntimeToEC2",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111111111111:role/OrdersRuntime",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "ec2.amazonaws.com"
        }
      }
    }
  ]
}
```

This statement permits passing one role to one service. The deployer still needs the appropriate EC2 permissions. Passing the role does not give the deployer a set of `OrdersRuntime` credentials.

**Why restrict both the role and the service?** A deployer who controls the code running on an instance can influence how that code uses its assigned permissions. Review the roles that a deployment identity can pass just as carefully as its direct permissions. AWS requires the passed role and receiving service to be in the same account. [PassRole permissions and conditions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)

### 3.3 The runtime role needs its S3 permissions

This is where the Day 5 policy belongs. It allows reads of the approved release objects and denies insecure release reads.

These three policies belong in two places. Put the trust policy on the runtime role, the pass-role permission on the deployer, and the S3 permissions on the runtime role.

## 4. How the application gets credentials

An **instance profile** is the container used to associate an IAM role with EC2. It can contain one role. The profile and role can have different names, especially when created through APIs or infrastructure as code.

```mermaid
sequenceDiagram
    participant EC2 as EC2 service
    participant STS as AWS STS
    participant IMDS as Instance metadata
    participant SDK as Application SDK
    participant S3 as Amazon S3
    EC2->>STS: Assume OrdersRuntime
    STS-->>EC2: Temporary credentials
    EC2->>IMDS: Make role credentials available
    SDK->>IMDS: Request credentials through provider
    IMDS-->>SDK: Credentials and expiration
    SDK->>S3: Signed GetObject request
    S3-->>SDK: Object or error
```

This is a conceptual flow. It assumes the SDK selects the EC2 instance metadata provider. A different credential source configured earlier in the provider chain can change the caller.

EC2 rotates these credentials and makes replacements available at least five minutes before the old credentials expire. Supported SDK providers can retrieve the replacements automatically. An application that copies the initial values into a static configuration can keep using an expired set.

**Return to the opening incident.** The role trusts EC2. The application’s second `AssumeRole` request comes from a role session, a different principal. For this workload, remove the redundant assumption from the application configuration, let the SDK use the instance profile, verify the caller in the application’s own credential context, then retry the approved download.

[EC2 instance profiles](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) · [Credential rotation and when self-assumption is unnecessary](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-security-credentials.html)

---

## 5. When an explicit AssumeRole call makes sense

Now change the requirement. A release operator in a tooling account needs temporary read-only access to inspect the release in the application account.

| Component | Fictional value |
|---|---|
| Source account | `222222222222` |
| Source role | `ReleaseOperator` |
| Target account | `111111111111` |
| Target role | `devops-engg` |
| Session name | `inspection-1842` |

We use a separate inspection role so a human investigation does not require adding human trust to the EC2 runtime role.

### 5.1 Source account — may the operator request the target role?

Attach this permissions policy to `ReleaseOperator` in the tooling account.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RequestInspectionRole",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::111111111111:role/devops-engg"
    }
  ]
}
```

### 5.2 Target account — does the inspection role trust that caller?

This trust policy belongs to `devops-engg` in the application account.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TrustReleaseOperator",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222222222222:role/ReleaseOperator"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Read the two ARNs carefully. The source policy points **toward the target** through `Resource`. The target trust policy points **back to the source** through `Principal`.

```mermaid
sequenceDiagram
    participant Op as ReleaseOperator session
    participant STS as AWS STS
    participant Role as Target trust policy
    participant S3 as Amazon S3
    Op->>STS: AssumeRole for devops-engg
    Note over Op,STS: Source permission names the target role
    STS->>Role: Evaluate target trust for the source
    alt Assumption authorized
        STS-->>Op: Temporary devops-engg credentials
        Op->>S3: Sign GetObject with devops-engg credentials
        S3-->>Op: Release or access error
    else Assumption denied
        STS-->>Op: No target session
    end
```

For this cross-account request, both sides must permit the assumption. Other applicable restrictions can still block it. Same-account evaluation has additional rules, so avoid applying this two-policy requirement universally. [STS AssumeRole authorization](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)

### 5.3 Target account — what may the resulting session do?

Attach this permissions policy to `devops-engg`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "InspectRelease42",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip"
    }
  ]
}
```

Assume this is the only relevant S3 grant and the Day 5 storage assumptions still apply. The `devops-engg` session can read v42. It cannot read v41 or upload a replacement.

**Can the operator bring its original permissions into this session?** No. An API request signed with the new credentials uses the assumed role’s access. The original credentials may still be usable separately. The permissions of the two roles do not add together. [Switching roles through the AWS API](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-api.html)

---

## 6. Trace the STS request from the CLI

The following is an illustrative profile for an already authorized sandbox. It assumes an existing source profile named `learning-operator`. The fictional account IDs are for study.

```ini
[profile devops-engg]
source_profile = learning-operator
role_arn = arn:aws:iam::111111111111:role/devops-engg
role_session_name = inspection-1842
duration_seconds = 1800
region = ap-south-1
```

| Setting | What it controls |
|---|---|
| `source_profile` | Where the CLI gets credentials to sign the assumption request |
| `role_arn` | Which role STS is asked to assume |
| `role_session_name` | The session label that appears in the assumed-role ARN |
| `duration_seconds` | Requested lifetime of 1,800 seconds, or 30 minutes |
| `region` | Default Region used by the profile |

With a real, approved equivalent of that profile, you can check the caller with this command.

```bash
aws sts get-caller-identity \
  --profile devops-engg \
  --query '{Account:Account,Arn:Arn}' \
  --output json \
  --no-cli-pager
```

On a cache miss, the CLI uses the source credentials to request a target session. It then uses the target credentials for `GetCallerIdentity`. A valid cached session can be reused.

Illustrative output

```json
{
  "Account": "111111111111",
  "Arn": "arn:aws:sts::111111111111:assumed-role/devops-engg/inspection-1842"
}
```

The account changed because the effective role belongs to the application account. The session name helps correlate activity but is insufficient by itself to prove who initiated it.

### 6.1 What happened to the credentials?

The underlying `AssumeRole` response includes these fields. The caller check above displays only account and ARN.

| Field | Purpose |
|---|---|
| `AccessKeyId` | Identifies the temporary credential set |
| `SecretAccessKey` | Used by the client to sign requests |
| `SessionToken` | Must accompany requests made with the temporary credentials |
| `Expiration` | Time after which that credential set stops working |

The CLI profile handles these values for you. Keep credential responses and caches out of shell logs, CI output and Git.

[AWS CLI role profiles](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html) · [AssumeRole response](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)

## 7. Why a two-hour session request can fail

The operator is already using temporary credentials from `ReleaseOperator`. Using those credentials to assume `devops-engg` is **role chaining**.

| Setting or scenario | Duration |
|---|---|
| Minimum requested through the AssumeRole API | 900 seconds |
| Default when duration is omitted | 3,600 seconds |
| Configurable maximum on a role | 1–12 hours |
| Maximum for a chained CLI or API session | 3,600 seconds |

Suppose the target role maximum is four hours. The operator requests 7,200 seconds. That fits the role maximum but exceeds the chaining limit. **STS rejects the request.** It does not silently shorten the session to an hour.

Now suppose STS issues a 30-minute session at 09:00 UTC.

| Time | Observation |
|---|---|
| 09:00 | STS issues credentials expiring at 09:30. |
| 09:20 | The original credentials are still within their lifetime. |
| 09:31 | A process holding only those original values cannot use them successfully. |
| 09:31 | A refreshable provider can continue if it obtained valid replacement credentials. |

A two-hour job can run across several shorter sessions. The provider must still have a working way to renew them. Check the source login and trust relationship if refresh fails.

The one-hour chaining rule does not set the lifetime of credentials EC2 delivers directly through its instance profile. [AWS session duration rules](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage-assume.html)

### 7.1 What if the caller supplies a session policy?

Suppose the role’s identity policy allows v41 and v42, but an optional session policy names v42 and v43. The permissions available through those role policies are limited to their intersection.

| Object | Role policy | Session policy | Result through this grant |
|---|---|---|---|
| v41 | Allow | No allow | No access |
| v42 | Allow | Allow | Access |
| v43 | No allow | Allow | No access |

A session policy cannot expand the role’s identity-based permissions. The third row illustrates why naming v43 in the session policy is insufficient. Resource-based grants need separate analysis. [STS session policies](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)

---

## 8. Practical — diagnose the first failed operation

Open the [Day 6 practical](https://github.com/princekumar1291/aws/blob/main/02_iam/06_day_roles_trust_policies_sts_and_temporary_credentials/PRACTICAL.md). Inspect role trust, compare the two release reads in IAM Policy Simulator and review existing CloudTrail events where available.

Predict the outcome of these six scenarios before checking the answer column.

| Change | Expected result |
|---|---|
| Both sides permit assumption and the `devops-engg` session reads v42 | Read succeeds in the model |
| Remove the source grant | No target session |
| Trust a different source role | No target session |
| Request two hours through role chaining | Duration rejected |
| Assume successfully, then request v41 | S3 read denied |
| Reuse the original 30-minute credentials after 31 minutes | Credentials expired |

For each failure, answer two questions. **Did STS issue the target session? Which request failed first?** That distinction tells you where to investigate.

The lab creates no AWS resources. The simulator checks the read policy. Review trust and credential lifetime separately.

## 9. Production troubleshooting guide

| Symptom | First evidence to inspect |
|---|---|
| Instance launch reports an `iam:PassRole` denial | Deployment caller, target role ARN and receiving service |
| Application cannot find credentials | Attached instance profile, SDK provider selection and metadata availability |
| EC2 application tries to assume its own role | Whether the application can use the existing instance profile credentials directly |
| Cross-account `AssumeRole` returns `AccessDenied` | Source caller, target ARN, trust principal, conditions and applicable restrictions |
| Caller check succeeds but S3 returns 403 | Effective session, exact key, S3 permissions, object existence and encryption requirements |
| Job fails after running for a while | Credential expiration, refresh errors and source session validity |

**Incident response detail** — Removing a principal from a trust policy can prevent new assumptions. Do not rely on that change alone to invalidate credentials that were already issued. AWS documents a separate mechanism for [revoking active role session permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html).

---

## 10. Interview and revision questions

1. Which identity needs `iam:PassRole` when a pipeline launches EC2 with a role?
2. Why does the EC2 trust policy include a principal but omit the target role ARN?
3. Why can an application use its role successfully even if assuming that same role again would fail?
4. What must agree across the two accounts before the operator obtains a session?
5. Can a four-hour role maximum guarantee a two-hour chained session?
6. Can a successful `GetCallerIdentity` call prove that v42 is readable?
7. Why might a credential refresh fail even though the previous S3 request succeeded?

### Answer guide

1. The deployment identity passing the role to EC2.
2. The policy identifies who may assume the role. Its attachment identifies the target.
3. EC2 has already obtained the credentials. A second assumption would be a new request from another principal.
4. The source must be authorized to request the target, and the target must trust the source under the applicable conditions.
5. No. The chained session is limited to one hour.
6. No. It identifies the caller. S3 evaluates the object request separately.
7. The existing session may still work while the source login has expired or permission to obtain a replacement has changed.

## 11. Key takeaways

- Separate assigning a role, assuming it and using its credentials.
- Follow the caller at each step. The deployment identity, EC2 service and application session have different responsibilities.
- Diagnose the first failed operation before changing permissions.
- Design long-running jobs around credential renewal and test what happens when renewal fails.

**Day 7 — Resource policies, permission boundaries, and organization policies.** We’ll investigate how an apparently correct role policy can still leave a request denied.
