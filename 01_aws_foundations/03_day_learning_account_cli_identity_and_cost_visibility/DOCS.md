<a name="day-3"></a>

# Day 3 — AWS Learning Account, CLI Identity and Cost Visibility

**Module 01 — AWS Foundations**

Today, we will learn how to work with AWS safely as a DevOps engineer, especially when managing multiple AWS accounts, environments and credentials from the same laptop.

This lesson is particularly relevant to you because you are already working with professional infrastructure while maintaining a personal learning environment.

## Learning material

I have created both detailed documents and pushed them to your personal GitHub repository.

| Material | Local workspace | GitHub |
|---|---|---|
| Detailed documentation | [DOCS.md](DOCS.md) | [View documentation](https://github.com/princekumar1291/aws/blob/main/01_aws_foundations/03_day_learning_account_cli_identity_and_cost_visibility/DOCS.md) |
| Hands-on practical | [PRACTICAL.md](PRACTICAL.md) | [View practical](https://github.com/princekumar1291/aws/blob/main/01_aws_foundations/03_day_learning_account_cli_identity_and_cost_visibility/PRACTICAL.md) |

**Git commit** — [86df54f](https://github.com/princekumar1291/aws/commit/86df54f16e2527e628e4bf3007ea8d76567b6a7e), verified on `main` using `princekumar1291`.

---

# 1. What we are going to learn today

By the end of this lesson, you should understand the following concepts.

| No. | Concept | What you should understand |
|---|---|---|
| 1 | AWS account isolation | Why we separate personal, development, staging and production accounts |
| 2 | Root user | Why it requires additional protection |
| 3 | AWS credentials | How the CLI authenticates an AWS request |
| 4 | AWS profiles | How multiple AWS accounts work on one machine |
| 5 | Credential providers | How the CLI discovers credentials |
| 6 | Credential precedence | Why AWS sometimes uses unexpected credentials |
| 7 | AWS STS | How to determine which identity is making a request |
| 8 | ARN | How to interpret an AWS identity |
| 9 | Region precedence | How AWS selects the Region for a command |
| 10 | AWS billing | How resource usage becomes a charge |
| 11 | AWS Budgets | How to monitor expenses |
| 12 | Cost Explorer | How to investigate AWS spending |
| 13 | Resource cleanup | How to prevent unexpected infrastructure expenses |
| 14 | Production troubleshooting | How to investigate identity and account mismatches |

**Suggested study time:** 2–3 hours, including practical exercises and revision. Take additional time wherever necessary.

---

# 2. Let's start with your actual situation

In your previous message, you showed me that you switched your GitHub account using `ghctx`.

```bash
ghctx
```

Your personal GitHub account became active.

However, your terminal prompt was also showing an AWS Region and a professional AWS identity.

This brings us to an important concept.

**Your GitHub identity and AWS identity are independent.**

You can simultaneously have the following configuration on your laptop.

| Platform | Active identity |
|---|---|
| GitHub | Personal account |
| AWS CLI | Company account |
| AWS Console | Personal account |
| Kubernetes | Production cluster |
| Terraform | Staging account through an assumed role |
| Docker | Company container registry |

Each tool has its own mechanism for selecting credentials and configuration.

Changing one does not necessarily change the others.

## 2.1 How this works internally

```text
                        Your MacBook
                             |
        ┌────────────────────┼────────────────────┐
        |                    |                    |
        v                    v                    v
    GitHub CLI            AWS CLI              kubectl
        |                    |                    |
        v                    v                    v
 GitHub credentials    AWS credentials       kubeconfig
        |                    |                    |
        v                    v                    v
    GitHub API             AWS API          Kubernetes API
        |                    |                    |
        v                    v                    v
 Personal repository   Company account      Production cluster
```

<details>
<summary>Mermaid diagram — Separate identities on one laptop</summary>

```mermaid
flowchart LR
    Git["GitHub CLI"] -->|GitHub session| Repo["Personal repository"]
    CLI["AWS CLI"] -->|Credential provider| Work["Company AWS role"]
    TF["Terraform"] -->|Provider settings| Role["Deployment role"]
    K["kubectl"] -->|Kubeconfig context| Cluster["Production cluster"]
    Tab["Browser tab"] -->|Console session| Lab["Personal sandbox"]
```

</details>

A terminal window is simply an environment in which these programs execute.

It does not provide a universal identity shared by every application.

### Real-world production incident scenario

Suppose you want to practice Terraform on your personal AWS account.

You perform the following actions.

1. Switch to your personal GitHub account.
2. Clone your personal repository.
3. Write Terraform configuration.
4. Initialize Terraform.
5. Review a deployment plan.
6. Apply the deployment.

However, Terraform resolves credentials belonging to your company AWS account.

If those credentials have sufficient permissions, your personal infrastructure could be created inside the company account.

The GitHub account you used to clone the repository provides no protection against that mistake.

This is why experienced DevOps engineers verify the effective identity before executing infrastructure changes.

---

# 3. Understanding an AWS account

We introduced AWS accounts on Day 2. Today we will understand them from an operational perspective.

An AWS account acts as a boundary for several things.

- Resource ownership
- Identity and access management
- Service quotas
- Billing and cost allocation
- Administrative configuration
- Security controls
- Operational isolation

Every AWS account has a unique 12-digit account ID.

For example, consider these fictional accounts.

| Environment | AWS account ID |
|---|---|
| Personal learning | `111111111111` |
| Development | `222222222222` |
| Staging | `333333333333` |
| Production | `444444444444` |
| Security | `555555555555` |

These account IDs are illustrative throughout this lesson.

## 3.1 Why companies use multiple AWS accounts

Imagine an organization that maintains everything in a single AWS account.

```text
AWS Account
│
├── Development VPC
├── Staging VPC
├── Production VPC
├── Development databases
├── Production databases
├── Development IAM roles
├── Production IAM roles
└── Shared infrastructure
```

This architecture is possible, but it places more responsibility on the permissions and configuration within that account.

Consider the consequences of mistakes involving:

- An excessively permissive IAM policy.
- An incorrect Terraform workspace.
- A resource cleanup script.
- An incorrectly configured deployment pipeline.
- A service quota consumed by another environment.
- Compromised development credentials.

A mistake in one environment may affect another environment if the relevant controls allow it.

### A common multi-account architecture

```text
                    AWS Organization
                            |
                   Management Account
                            |
        ┌───────────────────┼───────────────────┐
        |                   |                   |
        v                   v                   v
    Security OU         Workloads OU        Sandbox OU
        |                   |                   |
        |             ┌─────┴─────┐             |
        |             |           |             |
        v             v           v             v
  Security Account  Non-Prod     Prod       Learning
  Log Archive       Accounts     Accounts    Accounts
                       |            |
                  ┌────┴────┐       |
                  v         v       v
                 Dev       UAT     Production
```

<details>
<summary>Mermaid diagram — AWS Organizations hierarchy under the organization root</summary>

```mermaid
flowchart TD
    Root["AWS organization root"] --> Mgmt["Management account"]
    Root --> Sec["Security OU"]
    Root --> Apps["Workloads OU"]
    Root --> Lab["Sandbox OU"]
    Sec --> Audit["Security account"]
    Sec --> Logs["Log archive account"]
    Apps --> Dev["Development<br/>222222222222"]
    Apps --> Stage["Staging<br/>333333333333"]
    Apps --> Prod["Production<br/>444444444444"]
    Lab --> Learn["Training<br/>111111111111"]
```

</details>

OU stands for **Organizational Unit**.

An OU groups AWS accounts so that organizational policies and governance can be applied consistently.

We will cover AWS Organizations, organizational units and Service Control Policies in detail later.

### Advantages of account separation

| Benefit | Explanation |
|---|---|
| Security isolation | Access can be granted independently for different accounts. |
| Reduced blast radius | A mistake in development may remain contained within development. |
| Cost visibility | Spending can be analyzed separately for each account. |
| Quota management | Many service quotas are independently scoped to an account and Region. |
| Compliance | Different controls can be enforced for different environments. |
| Operational independence | Teams can operate within designated boundaries. |

Account separation still allows intentional sharing and cross-account access. A poorly configured cross-account role can weaken the isolation.

---

# 4. AWS root user

When a standalone AWS account is created, it has a root identity associated with the account.

The root identity has extensive administrative authority over the account.

Certain account-specific operations require root access.

## 4.1 Root user vs IAM user vs IAM role

| Property | Root user | IAM user | IAM role |
|---|---|---|---|
| Creation | Associated with account creation | Created through IAM | Created through IAM or AWS services |
| Typical credentials | Account sign-in credentials | Password or access keys, if configured | Temporary session credentials |
| Permissions | Extensive account authority | Based on applicable policies | Based on applicable policies and session context |
| Normal daily operations | Avoid | Appropriate for certain use cases | Preferred for many temporary access scenarios |
| Long-term access keys | Possible but strongly discouraged | Possible | No permanent role access keys |
| Typical usage | Root-required account operations | Specific identity requirements | Human federation, workloads and automation |

We will study these identities extensively in IAM.

## 4.2 Why root access is dangerous for daily activities

Imagine you use root credentials for normal development.

If someone obtains those credentials, the potential impact can include:

- Unauthorized infrastructure creation.
- Resource deletion.
- Modification of account settings.
- Changes to security configuration.
- Access to sensitive resources.
- Unexpected AWS expenses.

The higher the authority of an identity, the greater the potential impact of credential compromise.

## 4.3 Recommended configuration for your personal learning account

- Enable multi-factor authentication for root.
- Protect the associated email account.
- Ensure account recovery mechanisms are available.
- Avoid creating root access keys.
- Use a separate, appropriately permissioned identity for everyday work.
- Prefer temporary credentials.
- Configure billing visibility and alerting.

AWS provides detailed [root user security recommendations](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html).

### Important for our six-month learning plan

AWS currently offers Free and Paid account plans for eligible new accounts.

Under the current Free account plan, access ends after six months or when the available credits are exhausted, whichever happens first. Certain actions, including joining AWS Organizations, can automatically upgrade the account to a Paid plan.

Older accounts may follow different eligibility and billing arrangements.

Therefore, we will check your actual account plan before doing resource-creating practicals. We cannot assume that every AWS service will be free throughout our course.

Reference — [AWS account plans and Free Tier](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html).

---

# 5. How AWS credentials work

Before understanding AWS CLI profiles, you need to understand credentials.

Whenever a client makes an authenticated request to AWS, the client needs a mechanism through which AWS can establish its identity.

For example, consider the following command.

```bash
aws ec2 describe-instances
```

AWS needs to determine:

1. Who is making the request?
2. Are their credentials valid?
3. Which action are they requesting?
4. Which resources and conditions are involved?
5. Does the resulting authorization decision allow the request?

## 5.1 Types of AWS credentials

There are two important categories of programmatic credentials.

### A. Long-term credentials

These generally consist of:

```text
Access Key ID
Secret Access Key
```

An illustrative representation would be:

```ini
aws_access_key_id = EXAMPLE_ACCESS_KEY_ID
aws_secret_access_key = EXAMPLE_SECRET_ACCESS_KEY
```

These credentials can remain usable until they are disabled, deleted or otherwise invalidated.

Long-term credentials introduce operational responsibilities.

- Secure storage
- Rotation
- Revocation
- Access auditing
- Preventing accidental exposure
- Removing unused credentials

### B. Temporary credentials

Temporary AWS credentials consist of:

```text
Access Key ID
Secret Access Key
Session Token
Expiration
```

An illustrative representation would be:

```ini
aws_access_key_id = TEMPORARY_ACCESS_KEY_ID
aws_secret_access_key = TEMPORARY_SECRET_ACCESS_KEY
aws_session_token = TEMPORARY_SESSION_TOKEN
```

The expiration is associated with the issued credentials.

Temporary credentials are commonly obtained through AWS STS, role assumption, federated access and AWS-managed workload credential providers.

## 5.2 Comparison

| Property | Long-term credentials | Temporary credentials |
|---|---|---|
| Expiration | No inherent short session expiration | Limited duration |
| Session token | Generally absent | Required |
| Rotation | Requires lifecycle management | Often handled by the credential provider |
| Exposure duration | Potentially long | Bounded by session lifetime |
| Common DevOps usage | Certain legacy or specialized integrations | EC2 roles, EKS workloads, federation and CI/CD |
| Preferred for our learning | Avoid where possible | Yes |

Temporary credentials can still be dangerous if exposed. Their limited lifetime reduces the time for which those specific credentials remain usable.

---

# 6. How an AWS CLI request works internally

Suppose you execute:

```bash
aws ec2 describe-instances \
  --profile learning \
  --region ap-south-1
```

A simplified execution flow looks like this.

```text
                    AWS CLI command
                           |
                           v
                  Parse command options
                           |
                           v
                   Select AWS profile
                           |
                           v
                Resolve credential provider
                           |
                           v
              Obtain or refresh credentials
                           |
                           v
              Determine Region and endpoint
                           |
                           v
                Construct the API request
                           |
                           v
                    Sign the request
                           |
                           v
                    HTTPS connection
                           |
                           v
                  AWS service endpoint
                           |
                           v
                     Authentication
                           |
                           v
                      Authorization
                           |
                    ┌──────┴──────┐
                    |             |
                  Allow          Deny
                    |             |
                    v             v
              Process request   Return error
```

<details>
<summary>Mermaid diagram — AWS CLI request and possible errors</summary>

```mermaid
flowchart TD
    Input["Parse command and options"] --> Settings["Select profile, provider, Region and endpoint"]
    Settings --> Credentials["Obtain or refresh credentials"]
    Credentials --> Sign["Construct and sign the request"]
    Sign -->|HTTPS| Service["AWS service endpoint"]
    Service --> Auth{"Authentication successful?"}
    Auth -->|No| Invalid["Inspect credentials and session expiry"]
    Auth -->|Yes| Policy{"Action allowed on this target?"}
    Policy -->|No| Denied["Investigate authorization denial"]
    Policy -->|Yes| Process["Process request"]
    Process --> Output["Result or service error"]
```

</details>

There are several stages at which this request can fail.

| Stage | Possible error |
|---|---|
| CLI installation | `command not found: aws` |
| Profile discovery | Profile could not be found |
| Credential resolution | Unable to locate credentials |
| Credential validity | `ExpiredToken` |
| Region configuration | You must specify a region |
| Network | Could not connect to the endpoint URL |
| Authentication | Invalid security token |
| Authorization | `AccessDenied` or `UnauthorizedOperation` |
| Service processing | Service-specific errors |

Understanding the request lifecycle makes troubleshooting significantly easier.

For example, if credentials have expired, modifying an IAM permission policy will not renew those credentials.

---

# 7. AWS CLI profiles

An AWS CLI profile is a named collection of configuration settings.

Profiles allow you to maintain multiple AWS environments on a single machine.

For example:

```text
default
learning
development
staging
production
```

Each profile can select a different credential source, account assignment, IAM role, Region and output format.

## 7.1 Where AWS stores configuration

On macOS and Linux, the common configuration directory is:

```bash
~/.aws/
```

An example structure is:

```text
~/.aws/
├── config
├── credentials
├── cli/
│   └── cache/
├── sso/
│   └── cache/
└── login/
    └── cache/
```

The exact directories depend on the authentication methods being used.

### File 1 — `~/.aws/config`

This file stores configuration settings.

For example:

```ini
[default]
region = ap-south-1
output = json

[profile learning]
region = ap-south-1
output = json

[profile development]
region = ap-south-1
output = json

[profile staging]
region = us-east-1
output = json
```

This example defines the configuration for four profiles.

It does not establish credentials by itself.

### File 2 — `~/.aws/credentials`

This file can contain shared credentials.

For illustration:

```ini
[learning]
aws_access_key_id = EXAMPLE_ACCESS_KEY_ID
aws_secret_access_key = EXAMPLE_SECRET_ACCESS_KEY

[development]
aws_access_key_id = EXAMPLE_ACCESS_KEY_ID
aws_secret_access_key = EXAMPLE_SECRET_ACCESS_KEY
```

Notice the difference in the section naming.

| File | Named profile syntax |
|---|---|
| `~/.aws/config` | `[profile learning]` |
| `~/.aws/credentials` | `[learning]` |

You do not need a credentials file containing permanent access keys when using a supported temporary authentication method.

**Do not share the contents of your credentials file or commit your `.aws` directory to GitHub.**

Official reference — [AWS CLI configuration and credential files](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html).

---

# 8. AWS IAM Identity Center and SSO

SSO stands for **Single Sign-On**.

AWS IAM Identity Center allows organizations to centrally manage workforce access to AWS accounts and applications.

Consider a company with:

- 100 developers
- 15 DevOps engineers
- 10 AWS accounts
- Multiple environments

Managing individual IAM users and credentials independently across every account becomes operationally difficult.

Identity Center provides centralized access management.

## 8.1 How the architecture works

```text
                     Employee
                         |
                         v
                 Identity Provider
                         |
              Company login and MFA
                         |
                         v
                IAM Identity Center
                         |
                         v
                Account Assignments
                         |
         ┌───────────────┼───────────────┐
         |               |               |
         v               v               v
    Development        Staging       Production
         |               |               |
         v               v               v
    Developer        Power User       Read Only
      Access           Access          Access
```

These permission levels are examples.

An administrator can assign different permission sets to the same person across different accounts.

## 8.2 What is a permission set?

A permission set is a collection of access settings used by IAM Identity Center to provision and manage IAM roles in assigned AWS accounts.

For example:

| User | Account | Permission set |
|---|---|---|
| DevOps engineer | Development | DevelopmentAdministrator |
| DevOps engineer | Staging | DeploymentOperator |
| DevOps engineer | Production | ProductionReadOnly |

<details>
<summary>Mermaid diagram — Example account assignments</summary>

```mermaid
flowchart TD
    Engineer["Engineer"] --> IdP["Identity provider and MFA"]
    IdP --> SSO["IAM Identity Center"]
    SSO --> Dev["Development<br/>Developer"]
    SSO --> Test["Staging<br/>DeploymentOperator"]
    SSO --> Prod["Production<br/>ProductionReadOnly"]
```

</details>

The same person can receive different permissions depending on which account and assignment they select.

## 8.3 AWS CLI SSO configuration

If you have a valid Identity Center assignment for a learning account, the initial configuration command is:

```bash
aws configure sso --profile learning
```

The configuration wizard can request:

- SSO session name
- SSO start URL
- SSO Region
- Registration scopes
- AWS account
- Assigned permission set
- Default workload Region
- Output format

An example generated configuration looks like this.

```ini
[profile learning]
sso_session = course
sso_account_id = 111111111111
sso_role_name = TrainingReadOnly
region = ap-south-1
output = json

[sso-session course]
sso_start_url = https://example.awsapps.com/start
sso_region = us-east-1
sso_registration_scopes = sso:account:access
```

### Understanding every field

| Field | Purpose |
|---|---|
| `sso_session` | References a named SSO session configuration |
| `sso_account_id` | Selects the AWS account assignment |
| `sso_role_name` | Selects the assigned permission set or role name |
| `region` | Default workload Region |
| `output` | Default CLI response format |
| `sso_start_url` | Access portal URL |
| `sso_region` | Region associated with the Identity Center configuration |
| `sso_registration_scopes` | Access scope used during registration |

### Important concept — SSO Region vs workload Region

Observe these settings.

```ini
sso_region = us-east-1
region = ap-south-1
```

They have different purposes.

- `sso_region` tells the CLI where the Identity Center service is configured.
- `region` determines the default Region for supported workload service requests.

You can authenticate through an Identity Center instance configured in Northern Virginia and manage EC2 instances in Mumbai.

## 8.4 Logging in

```bash
aws sso login --profile learning
```

A simplified flow is:

```text
AWS CLI
   |
   v
Browser authentication
   |
   v
Identity Provider
   |
   v
MFA and sign-in approval
   |
   v
Identity Center session
   |
   v
Account and role assignment
   |
   v
Temporary AWS credentials
   |
   v
AWS service requests
```

<details>
<summary>Mermaid diagram — Identity Center login and STS caller lookup</summary>

```mermaid
sequenceDiagram
    participant User as Engineer
    participant CLI as AWS CLI
    participant SSO as Identity Center
    participant STS as AWS STS
    User->>CLI: Select learning profile
    CLI->>SSO: Start sign-in
    User->>SSO: Approve sign-in through browser
    SSO-->>CLI: Authorized session
    CLI->>SSO: Request assigned account and role
    SSO-->>CLI: Temporary role credentials
    CLI->>STS: Signed GetCallerIdentity request
    STS-->>CLI: Account, Arn and UserId
    CLI-->>User: Display effective caller
    User->>User: Compare with the intended account and role
```

</details>

Supported providers can refresh temporary credentials while the underlying authentication session remains valid.

Eventually, interactive authentication may be required again.

Reference — [AWS CLI IAM Identity Center authentication](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html).

## 8.5 An alternative for your personal AWS account

If your personal account does not use Identity Center, AWS also supports browser-based console authentication for local development through:

```bash
aws login --profile learning
```

This requires AWS CLI version **2.32.0 or later** and appropriate sign-in permissions for the eligible identity.

For our practicals, use an approved non-root identity.

This feature is useful because it provides temporary CLI credentials without requiring you to maintain permanent IAM access keys.

Reference — [AWS CLI login using console credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html).

You should choose the authentication method appropriate for your account.

---

# 9. Credential provider chain

This is one of today's most important DevOps concepts.

When you execute:

```bash
aws ec2 describe-instances
```

How does the AWS CLI determine which credentials to use?

It can obtain credentials through several different mechanisms.

These mechanisms are known as **credential providers**.

## 9.1 Common credential providers

| Credential source | Example use case |
|---|---|
| Environment variables | Temporary shell credentials or CI/CD |
| Assume role configuration | Cross-account deployments |
| Web identity | Federated workload access, including common CI/CD patterns |
| IAM Identity Center | Employee access |
| Shared credentials file | Locally stored credentials |
| Login credentials | Browser-based local development login |
| External credential process | Credential-management integration |
| AWS configuration file | Profile-specific settings and supported credentials |
| Container credentials | ECS workloads |
| Instance profile credentials | EC2 workloads |

The exact resolution behavior depends on the client, profile configuration and credential provider.

The AWS CLI documents its [configuration and credential precedence](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html).

## 9.2 Environment variables

Common AWS-related environment variables include:

```bash
AWS_PROFILE
AWS_REGION
AWS_DEFAULT_REGION
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_SESSION_TOKEN
AWS_CONFIG_FILE
AWS_SHARED_CREDENTIALS_FILE
```

These variables can influence how the AWS CLI resolves configuration and credentials.

For example:

```bash
export AWS_PROFILE=learning
```

This selects a named profile for subsequent compatible commands in that shell.

```bash
aws sts get-caller-identity
```

The intention is to use the learning profile.

However, exported credential variables can take precedence over profile-based credentials selected through `AWS_PROFILE`.

This is a common source of unexpected account selection.

### Example situation

Imagine your shell contains:

```text
AWS_PROFILE=learning

AWS_ACCESS_KEY_ID=<credentials from another session>
AWS_SECRET_ACCESS_KEY=<credentials from another session>
AWS_SESSION_TOKEN=<credentials from another session>
```

You may expect the learning account because `AWS_PROFILE` says `learning`.

The CLI may resolve the exported credentials instead.

This is one reason we use explicit profile selection and verify the effective identity.

```bash
aws sts get-caller-identity --profile learning
```

Explicit `--profile` selection is different from merely setting `AWS_PROFILE`. The profile itself can also obtain credentials through another configured provider.

### Safe way to inspect AWS environment variables

Avoid printing credential values into a terminal that might be recorded or shared.

Instead, print only variable names.

```bash
python3 - <<'PY'
import os

for name in sorted(os.environ):
    if name.startswith("AWS_"):
        print(name)
PY
```

Example output:

```text
AWS_DEFAULT_REGION
AWS_PROFILE
AWS_REGION
```

This allows you to identify which configuration variables are present without exposing their values.

---

# 10. AWS STS — Security Token Service

AWS STS stands for **AWS Security Token Service**.

STS provides APIs associated with temporary security credentials and identity information.

Some important STS operations include:

| API | Purpose |
|---|---|
| `GetCallerIdentity` | Identify the effective caller |
| `AssumeRole` | Obtain temporary credentials for an IAM role |
| `AssumeRoleWithWebIdentity` | Obtain role credentials using a supported web identity token |
| `AssumeRoleWithSAML` | Obtain role credentials using SAML-based federation |
| `GetSessionToken` | Obtain temporary credentials under supported IAM user scenarios |

We will cover role assumption, trust policies, federation and session permissions in the IAM module.

Today, we focus on `GetCallerIdentity`.

## 10.1 The command every DevOps engineer should know

```bash
aws sts get-caller-identity
```

When working with multiple accounts, I recommend explicitly specifying the intended profile.

```bash
aws sts get-caller-identity \
  --profile learning \
  --region ap-south-1 \
  --output json \
  --no-cli-pager
```

An illustrative response:

```json
{
  "UserId": "AROAEXAMPLE:practice-42",
  "Account": "111111111111",
  "Arn": "arn:aws:sts::111111111111:assumed-role/TrainingReadOnly/practice-42"
}
```

Let's understand every field.

### Account

```json
"Account": "111111111111"
```

This identifies the AWS account containing the effective calling identity.

If you intended to work in your personal learning account, compare this value with the account ID independently obtained from your trusted account details.

Treat account IDs as strings because they may contain leading zeroes.

### UserId

```json
"UserId": "AROAEXAMPLE:practice-42"
```

This identifier depends on the calling principal type.

For an assumed role, it includes information associated with the role's unique ID and session name.

### Arn

```json
"Arn": "arn:aws:sts::111111111111:assumed-role/TrainingReadOnly/practice-42"
```

This identifies the effective principal making the request.

---

# 11. Understanding ARN in depth

ARN stands for **Amazon Resource Name**.

An ARN provides a standardized identifier for AWS resources and identities.

A general ARN format is:

```text
arn:partition:service:region:account-id:resource
```

Different services use different resource formats.

## 11.1 EC2 instance ARN

```text
arn:aws:ec2:ap-south-1:111111111111:instance/i-0123456789abcdef0
```

| Component | Value | Meaning |
|---|---|---|
| Prefix | `arn` | Amazon Resource Name |
| Partition | `aws` | Standard commercial AWS partition |
| Service | `ec2` | Elastic Compute Cloud |
| Region | `ap-south-1` | Mumbai |
| Account | `111111111111` | Owning account |
| Resource type | `instance` | EC2 instance |
| Resource ID | `i-0123456789abcdef0` | Specific instance |

## 11.2 IAM user ARN

```text
arn:aws:iam::111111111111:user/learning-user
```

Notice the empty Region field.

IAM is a global service within its partition.

## 11.3 IAM role ARN

```text
arn:aws:iam::111111111111:role/TrainingReadOnly
```

This identifies the IAM role.

## 11.4 Assumed-role ARN

```text
arn:aws:sts::111111111111:assumed-role/TrainingReadOnly/practice-42
```

This identifies a session created by assuming the role.

Understand the difference between these two.

```text
IAM Role
arn:aws:iam::111111111111:role/TrainingReadOnly
                           |
                           | AssumeRole
                           v
Role Session
arn:aws:sts::111111111111:assumed-role/TrainingReadOnly/practice-42
```

The IAM role is the persistent identity configuration.

The role session represents temporary access obtained through that role.

Multiple people and workloads can potentially assume the same role if its trust configuration and applicable permissions allow them to do so.

They can have different session identities.

## 11.5 S3 bucket ARN

```text
arn:aws:s3:::orders-production-deployments
```

The bucket ARN does not include the Region or account ID in this format.

This is an important reminder that ARN formats are service-specific.

---

# 12. An important interview question about STS

### Does `aws sts get-caller-identity` require an IAM permission?

**No.**

AWS documents that this operation requires no permission grant.

Even if a policy explicitly denies `sts:GetCallerIdentity`, AWS can still return the identity information.

You still need usable credentials and network connectivity to make the authenticated request.

Reference — [AWS STS GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html).

### Consider this situation

```bash
aws sts get-caller-identity
```

Output:

```json
{
  "Account": "111111111111",
  "Arn": "arn:aws:sts::111111111111:assumed-role/TrainingReadOnly/demo"
}
```

Then:

```bash
aws ec2 describe-instances
```

Returns:

```text
UnauthorizedOperation
```

Is this possible?

**Yes.**

The first command established the caller identity.

The second request requires an authorization decision for the corresponding EC2 operation.

A valid identity can lack permission to perform an action.

This connects directly to our Day 1 discussion.

| Concept | Question answered |
|---|---|
| Authentication | Who are you? |
| Authorization | Are you allowed to perform this action? |

---

# 13. AWS Region selection and precedence

Suppose your profile contains:

```ini
[profile learning]
region = ap-south-1
```

Your shell contains:

```bash
export AWS_DEFAULT_REGION=us-east-1
export AWS_REGION=ap-southeast-1
```

You execute:

```bash
aws ec2 describe-instances \
  --profile learning \
  --region ap-south-2
```

Which Region will be selected?

**Hyderabad — `ap-south-2`.**

For standard AWS CLI v2 regional requests, the Region precedence is:

```text
Highest priority
       |
       v
Explicit --region argument
       |
       v
AWS_REGION
       |
       v
AWS_DEFAULT_REGION
       |
       v
Profile region configuration
       |
       v
Lowest priority
```

| Configuration source | Region | Priority |
|---|---|---|
| `--region` | Hyderabad | 1 |
| `AWS_REGION` | Singapore | 2 |
| `AWS_DEFAULT_REGION` | Northern Virginia | 3 |
| Profile | Mumbai | 4 |

If you remove the explicit `--region` option, Singapore becomes the selected Region in this example.

Reference — [AWS CLI environment variable precedence](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html).

## Production troubleshooting example

Your teammate informs you that an EC2 instance is running.

You execute:

```bash
aws ec2 describe-instances
```

The response contains:

```json
{
  "Reservations": []
}
```

You conclude that no instance exists.

That conclusion may be incorrect.

Possible explanations include:

- You selected the wrong AWS account.
- You selected the wrong Region.
- A filter excluded the instance.
- The deployment used another role or account.
- The instance was terminated.
- You inspected a different environment.

### Recommended investigation sequence

```bash
aws sts get-caller-identity --profile learning
```

```bash
aws configure list --profile learning
```

```bash
aws configure get region --profile learning
```

Then, if authorized in the intended learning account:

```bash
aws ec2 describe-instances \
  --profile learning \
  --region ap-south-1
```

Always establish the scope of your investigation before interpreting an empty result.

---

# 14. Why identity verification is especially important in Terraform and CI/CD

Imagine the following deployment architecture.

```text
GitHub Actions
      |
      v
Bootstrap IAM Role
Account A
      |
      | AssumeRole
      v
Deployment IAM Role
Account B
      |
      v
Terraform AWS Provider
      |
      v
EC2 / VPC / RDS resources
```

<details>
<summary>Mermaid diagram — Verifying the final Terraform role</summary>

```mermaid
flowchart TD
    Job["GitHub Actions job"] --> A["Bootstrap role in account A"]
    A -.-> First["CLI identity check sees A"]
    A -->|AssumeRole| B["Deployment role in account B"]
    B --> Provider["Terraform AWS provider"]
    Provider --> Verify{"Expected role, account B and Region?"}
    Verify -->|No| Halt["Stop and inspect the provider"]
    Verify -->|Yes| Resources["Target EC2, VPC or database resources"]
```

</details>

Suppose your pipeline executes an identity check before Terraform assumes the deployment role.

The output shows Account A.

Terraform later assumes a role in Account B and creates infrastructure there.

The original identity check was correct for the bootstrap stage.

However, it did not establish the final deployment identity.

### What should a production deployment verify?

- Expected AWS account ID.
- Expected deployment role.
- Expected Region.
- Expected environment.
- Expected Terraform provider configuration.
- Expected infrastructure state location.
- Actual credentials used at the deployment stage.

This is why we will revisit caller verification when we study Terraform, GitHub Actions, OIDC and cross-account IAM roles.

---

# 15. Understanding AWS billing

Now let's move to another important DevOps responsibility.

**Cost management begins before infrastructure creation.**

Every infrastructure decision can introduce one or more billing dimensions.

An EC2 instance, for example, can involve:

- Instance compute usage.
- EBS storage.
- Provisioned storage performance.
- Public IPv4 addresses.
- Data transfer.
- Snapshots.
- Monitoring.
- Load balancing.
- Network infrastructure.

Launching one logical application can produce multiple independent billing items.

## 15.1 How AWS usage becomes a bill

A simplified model looks like this.

```text
               AWS Resource
                    |
                    v
              Resource Usage
                    |
                    v
                  Metering
                    |
                    v
              Pricing Rules
                    |
                    v
           Discounts and Credits
                    |
                    v
               Billing Data
                    |
          ┌─────────┼─────────┐
          |         |         |
          v         v         v
        Bills      Cost      AWS
                 Explorer   Budgets
```

<details>
<summary>Mermaid diagram — From metered usage to alerts</summary>

```mermaid
flowchart TD
    Use["Resource activity"] --> Meter["Metered usage"]
    Meter --> Price["Pricing rules"]
    Price --> Credits["Adjustments and credits"]
    Credits --> Data["Billing data"]
    Data --> Bill["Bills<br/>Estimated charges"]
    Data --> CE["Cost Explorer<br/>Trends and drivers"]
    Data --> Budget["Budgets<br/>Threshold alerts"]
```

</details>

The stages operate asynchronously.

A resource can be running even though its charges are not yet visible in your billing dashboard.

The reverse can also occur. Charges may appear after you have already deleted the resource because earlier usage has only recently been processed.

---

# 16. Stopping resources vs deleting resources

This is one of the most common AWS cost-management mistakes.

Suppose you create an EC2 instance with an EBS volume.

```text
        EC2 Instance
             |
             v
        EBS Volume
```

When you stop the instance:

```text
        EC2 Instance
           STOPPED
             |
             v
        EBS Volume
        STILL EXISTS
```

For a typical EBS-backed On-Demand instance, running compute usage stops once the instance reaches the stopped state.

The EBS volume remains provisioned and can continue generating storage charges.

Reference — [EC2 instance lifecycle and billing](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html).

## 16.1 Cost calculation example

Let's use fictional prices to understand the mechanism.

These are educational values, not actual AWS pricing.

| Resource | Example rate |
|---|---:|
| EC2 compute | $0.12 per running hour |
| EBS volume | $0.02 per provisioned hour |

Suppose:

- You launch an EC2 instance.
- You use it for two hours.
- You stop the instance.
- Its EBS volume remains provisioned for 24 hours in total.

### Compute cost

```text
2 × $0.12 = $0.24
```

### Storage cost

```text
24 × $0.02 = $0.48
```

### Total cost

```text
Compute = $0.24
Storage = $0.48
----------------
Total   = $0.72
```

Of the total storage cost, $0.44 accumulated after the instance stopped.

```text
22 × $0.02 = $0.44
```

If you had removed all disposable resources after two hours, the simplified total would have been:

```text
Compute = 2 × $0.12 = $0.24
Storage = 2 × $0.02 = $0.04
----------------------------
Total               = $0.28
```

This demonstrates why cleanup must consider all billable dependencies.

## 16.2 Resources we must remember during future practicals

| Resource | Potential cost consideration |
|---|---|
| EC2 | Running instance usage and associated resources |
| EBS | Provisioned storage, performance and retained volumes |
| EBS snapshots | Retained snapshot storage |
| NAT Gateway | Provisioned time and processed data |
| Load balancer | Provisioned time and usage dimensions |
| Public IPv4 addresses | Address usage where applicable |
| RDS | Database compute, storage, backups and related features |
| EKS | Cluster charges and associated infrastructure |
| CloudWatch | Logs, metrics and other billable features |
| S3 | Storage, requests, retrieval and data transfer |
| Route 53 | Hosted zones, queries and other features |

We will verify applicable pricing and cleanup procedures when we reach each service.

---

# 17. AWS Bills vs Cost Explorer vs AWS Budgets

AWS provides multiple tools for understanding costs.

They serve different purposes.

| Feature | AWS Bills | Cost Explorer | AWS Budgets |
|---|---|---|---|
| Primary purpose | Inspect billing charges | Analyze spending patterns | Monitor spending against targets |
| Service breakdown | Yes | Yes | Configurable scope |
| Historical analysis | Billing periods | Detailed analysis | Budget performance |
| Forecasting | Limited | Supported | Supported where sufficient data exists |
| Threshold notifications | No | Separate monitoring features | Yes |
| Automatic spending cap | No | No | No |
| Typical user | Account owner, finance | DevOps, FinOps | Account owner, DevOps, finance |

## 17.1 AWS Bills

The Bills page helps answer questions such as:

- How much has accumulated this month?
- Which service generated charges?
- Which Region contributed to those charges?
- What was the final bill for a previous month?

The current month's charges are estimates until the billing period is finalized.

Official reference — [Understanding your AWS bill](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/getting-viewing-bill.html).

## 17.2 AWS Cost Explorer

Cost Explorer helps investigate spending patterns.

Imagine your monthly expenditure increases unexpectedly.

| Service | Previous month | Current month |
|---|---:|---:|
| EC2 | $50 | $52 |
| EBS | $10 | $12 |
| RDS | $40 | $43 |
| Network infrastructure | $15 | $95 |
| CloudWatch | $5 | $8 |
| **Total** | **$120** | **$210** |

These are fictional amounts.

The total increase is $90.

Network infrastructure contributes $80 of the increase.

You would then investigate the relevant dimensions.

```text
Total AWS cost
       |
       v
Group by service
       |
       v
Identify the largest increase
       |
       v
Group or filter by Region
       |
       v
Inspect usage type
       |
       v
Correlate with deployments and resource inventory
```

This may reveal new NAT Gateway usage, network data processing or another network-related billing item.

Cost Explorer data can take time to become available after initial activation. AWS documents approximately 24 hours for current-month data after enabling it, with older data potentially requiring longer.

Reference — [Enabling AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-enable.html).

## 17.3 AWS Budgets

AWS Budgets helps monitor selected costs and usage against configured targets.

For our learning example, suppose you choose a monthly budget of $5.

You could configure notifications like these.

| Threshold | Amount | Notification type |
|---|---:|---|
| 20% | $1.00 | Actual |
| 50% | $2.50 | Actual |
| 80% | $4.00 | Forecasted |
| 100% | $5.00 | Actual |

These are illustrative values. Choose an amount appropriate for your own finances and account.

### Actual vs forecasted spending

**Actual spending** refers to costs already reflected in the selected billing data.

**Forecasted spending** estimates spending for the remainder of the budget period using available data.

For example:

```text
Monthly budget      = $5.00
Current actual cost = $2.10
Forecasted cost     = $4.30
```

With a 50% actual threshold and an 80% forecasted threshold:

- The actual threshold is $2.50.
- The forecasted threshold is $4.00.
- The forecasted threshold has been exceeded.
- The actual threshold has not yet been exceeded.

Forecast availability depends on sufficient historical data.

### Very important — AWS Budgets is not a hard spending limit

Consider the following situation.

```text
Configured monthly budget = $5
Actual resource usage     = $20
```

AWS can still charge the applicable $20 on a Paid account.

A budget email does not automatically terminate infrastructure.

Standard AWS cost budget information is updated up to three times daily, with updates typically occurring 8–12 hours apart.

An expensive resource can generate charges before you receive a notification.

AWS Budgets also supports configured actions, but those have their own scope, permissions and execution limitations.

Official references — [Managing costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) and [Creating a cost budget](https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html).

---

# 18. Today's practical

We have two practical paths.

- **Practical A** works completely offline without an AWS account.
- **Practical B** uses an existing personal learning account or an explicitly authorized sandbox.

I have verified the offline exercise locally. I have not accessed your AWS accounts or created any AWS resources.

## Practical A — Simulate an account mismatch

### Objective

Understand how a deployment can detect an unexpected AWS account before proceeding.

Run this simplified example locally.

```bash
python3 - <<'PY'
expected_account = "111111111111"
actual_account = "222222222222"

if actual_account != expected_account:
    print("ERROR: AWS account mismatch")
    print("Expected:", expected_account)
    print("Actual:", actual_account)
    print("Deployment blocked")
    raise SystemExit(1)

print("Account matched")
PY
```

Expected output:

```text
ERROR: AWS account mismatch
Expected: 111111111111
Actual: 222222222222
Deployment blocked
```

### What did we learn?

The expected account was defined independently of the observed account.

The comparison failed.

The program returned a non-zero exit status.

A correctly configured CI/CD pipeline can use that failure to prevent subsequent deployment steps.

### Additional exercise

Change:

```python
actual_account = "222222222222"
```

To:

```python
actual_account = "111111111111"
```

Execute the script again.

Expected output:

```text
Account matched
```

The complete practical file contains a more comprehensive exercise that checks five situations.

| Test case | Verified result |
|---|---|
| Intended account, role and Region | `MATCH` |
| Wrong account | `STOP account` |
| Similar but incorrect role name | `STOP identity` |
| Wrong Region | `STOP region` |
| Missing identity evidence | `STOP account` |

All five offline test cases passed during my verification.

The exercise uses simulated data. It does not provide actual AWS authentication or enforce infrastructure permissions.

---

## Practical B — Verify your AWS CLI identity

Only perform the live steps using an appropriate personal learning account or authorized sandbox.

### Step 1 — Check AWS CLI installation

```bash
aws --version
```

Expected format:

```text
aws-cli/2.x.x Python/... Darwin/...
```

### Step 2 — List available profiles

```bash
aws configure list-profiles
```

Example output:

```text
default
learning
development
staging
production
```

This command lists locally configured profiles.

It does not prove which accounts those profiles access.

### Step 3 — Inspect AWS environment variable names

```bash
python3 - <<'PY'
import os

for name in sorted(os.environ):
    if name.startswith("AWS_"):
        print(name)
PY
```

Check whether any unexpected credential-related configuration is present.

Avoid changing your professional profiles while performing this exercise.

### Step 4 — Authenticate to the learning account

If you have an existing Identity Center learning profile:

```bash
aws sso login --profile learning
```

Alternatively, if you have an eligible personal console identity and a supported CLI version:

```bash
aws login --profile learning
```

Choose the applicable method.

If you have no personal learning account configured, continue with the offline practical for now.

### Step 5 — Inspect the selected configuration

```bash
aws configure list --profile learning
```

An illustrative output format:

```text
      Name           Value            Type
      ----           -----            ----
   profile        learning          manual
access_key    ****************       sso
secret_key    ****************       sso
    region      ap-south-1        config-file
```

The exact output depends on the credential provider and CLI version.

Observe:

- Selected profile.
- Credential source.
- Region.
- Configuration source.

Keep the actual output private.

### Step 6 — Verify the effective caller

```bash
aws sts get-caller-identity \
  --profile learning \
  --region ap-south-1 \
  --output json \
  --no-cli-pager
```

Verify:

- Is the account ID the expected personal learning account?
- Is the ARN associated with the intended identity?
- Is the role the expected role?
- Are you accidentally using an administrative identity?
- Are you using root credentials?

If you discover an unexpected account or identity, stop the live exercise.

### Step 7 — Inspect billing visibility

Open [AWS Billing and Cost Management](https://console.aws.amazon.com/cost-management/).

Verify the browser account independently.

Navigate to:

```text
AWS Management Console
    └── Billing and Cost Management
        ├── Bills
        ├── Cost Explorer
        ├── Budgets
        └── Free Tier or account plan information
```

Observe:

- Current account plan.
- Current estimated charges.
- Available credits, where applicable.
- Services contributing to expenses.
- Existing budgets.
- Existing notification thresholds.

If Cost Explorer is disabled, you can skip enabling it during today's exercise.

If billing access is denied, this may involve IAM permissions, account billing-access settings or organization-level visibility.

AWS documents these distinctions in [Billing and Cost Management access controls](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/control-access-billing.html).

### Step 8 — Design a budget

For today's practical, you can draft a budget without saving it.

Navigate to:

```text
Billing and Cost Management
         |
         v
       Budgets
         |
         v
    Create budget
         |
         v
  Customize (advanced)
         |
         v
      Cost budget
```

Example configuration:

| Field | Example value |
|---|---|
| Budget name | `personal-aws-learning` |
| Period | Monthly |
| Budgeting method | Fixed |
| Amount | $5 |
| Scope | Intended learning account, all relevant services and Regions |
| Alert 1 | 50% actual |
| Alert 2 | 80% forecasted |
| Notification | Personal monitored email |
| Budget actions | None for this exercise |

Review the available cost metrics and treatment of credits.

Cancel the draft before saving for the observation-only exercise.

The [complete practical document](PRACTICAL.md) includes detailed instructions, expected results, troubleshooting, cost calculations and cleanup.

---

# 19. Production troubleshooting scenarios

Let's connect today's learning with real DevOps responsibilities.

## Scenario 1 — AWS CLI works, but Terraform deploys to another account

### Symptoms

```text
AWS CLI caller identity → Account A
Terraform resources     → Account B
```

### Possible causes

- Terraform provider assumes another IAM role.
- Terraform has an explicit profile configured.
- A provider alias targets a different account.
- The pipeline uses different credentials from your local shell.
- The execution environment injects credentials.

### Investigation

Inspect the provider configuration, role assumption, execution environment and final deployment identity.

---

## Scenario 2 — Yesterday the AWS CLI worked, today it fails

### Error

```text
ExpiredToken
```

### Possible cause

The temporary credentials have expired.

### Investigation

Identify the authentication method.

For an Identity Center profile, renew the appropriate session.

```bash
aws sso login --profile learning
```

Then verify:

```bash
aws sts get-caller-identity --profile learning
```

After renewing credentials, investigate any separate permission errors that remain.

---

## Scenario 3 — Correct profile, incorrect AWS account

### Symptoms

```text
Profile name → learning
Account ID   → unexpected account
```

### Possible causes

- Incorrect profile configuration.
- Wrong SSO assignment.
- Unexpected credential source.
- Cross-account role assumption.
- Unintended browser identity during login.
- Environment-based credentials when selecting profiles through environment settings.

### Investigation order

1. Inspect the configuration source.
2. Inspect AWS environment variable names.
3. Verify the selected profile.
4. Verify the configured role or assignment.
5. Run `GetCallerIdentity`.
6. Compare the result with independently established expectations.

---

## Scenario 4 — AWS charges continue after stopping EC2

### Possible causes

- Retained EBS volumes.
- Retained snapshots.
- Allocated public IPv4 resources.
- Existing load balancers.
- Existing NAT Gateways.
- Other environments or Regions.
- Delayed reporting of earlier usage.

### Investigation

Start with the billing service and usage-type breakdown.

Then correlate that information with the actual infrastructure inventory.

Avoid deleting resources until ownership and dependencies are understood.

---

# 20. Our standard checklist for every future AWS practical

From now onward, whenever we work on a resource-creating AWS practical, we will cover these three phases.

## Before creation

- [ ] Verify the intended AWS account.
- [ ] Verify the effective IAM identity.
- [ ] Verify the Region.
- [ ] Understand the architecture.
- [ ] Identify required permissions.
- [ ] Identify all billable resources.
- [ ] Estimate potential expenses.
- [ ] Define a cleanup plan.
- [ ] Establish an expected completion time.

## During creation

- [ ] Observe resource IDs.
- [ ] Understand automatically created dependencies.
- [ ] Verify resource states.
- [ ] Understand network connectivity.
- [ ] Inspect applicable security configuration.
- [ ] Test both successful and failure scenarios.
- [ ] Record sanitized observations.

## After completion

- [ ] Remove disposable resources in the appropriate dependency order.
- [ ] Verify that automation will not recreate them.
- [ ] Check retained volumes and snapshots.
- [ ] Check allocated network resources.
- [ ] Verify the final resource inventory.
- [ ] Revisit billing after the reporting delay.
- [ ] Record learning and troubleshooting observations.
- [ ] Review learning documents for sensitive information before publishing.

---

# 21. Interview and revision questions

Try answering these without looking back at the documentation.

### Basic level

1. What is the difference between an AWS account and an AWS CLI profile?
2. What is the difference between an IAM user and an assumed role?
3. Why should root access keys be avoided?
4. What are the three credential components required when using temporary AWS credentials?
5. What is AWS STS?

### Intermediate level

6. What is the difference between `AWS_PROFILE` and explicitly using `--profile`?
7. What happens when `AWS_REGION` and `AWS_DEFAULT_REGION` contain different values?
8. Why can `GetCallerIdentity` succeed while `DescribeInstances` fails?
9. What is the difference between the SSO Region and workload Region?
10. How does an IAM role ARN differ from an assumed-role ARN?

### Production-level scenarios

11. You have successfully switched to your personal GitHub account. How would you establish that Terraform will deploy into your personal AWS account?
12. A deployment succeeded, but you cannot find the EC2 instance. What would you investigate first?
13. You configured an AWS budget of $5. Can your account generate $50 in charges?
14. You stopped every EC2 instance, but storage-related expenses continue. Why?
15. Your CI/CD pipeline authenticates in Account A and deploys into Account B. At which stage should you verify the deployment identity?

---

# 22. Today's key takeaways

Remember these eight points.

1. **A profile name is a local configuration label.** Always verify the effective caller.
2. **GitHub, AWS, Kubernetes and Terraform can use independent credentials.**
3. **Temporary credentials have an expiration and require a session token.**
4. **Authentication and authorization are separate decisions.**
5. **`aws sts get-caller-identity` is an essential identity-verification command.**
6. **Account, identity and Region must be verified independently.**
7. **AWS budget notifications do not impose a guaranteed spending cap.**
8. **Stopping a workload can leave other billable resources provisioned.**

---

# 23. Learning progress

Your repository is now organized as follows.

```text
aws/
└── 01_aws_foundations/
    ├── README.md
    │
    ├── 01_day_aws_as_an_api_driven_platform/
    │   ├── DOCS.md
    │   └── PRACTICAL.md
    │
    ├── 02_day_accounts_regions_availability_zones_and_failure_boundaries/
    │   ├── DOCS.md
    │   └── PRACTICAL.md
    │
    └── 03_day_learning_account_cli_identity_and_cost_visibility/
        ├── DOCS.md
        └── PRACTICAL.md
```

| Day | Topic | Teaching | GitHub |
|---|---|---|---|
| 01 | AWS as an API-driven platform | ✅ Presented | ✅ Pushed |
| 02 | Accounts, Regions, Availability Zones and failure boundaries | ✅ Presented | ✅ Pushed |
| 03 | Learning account, CLI identity and cost visibility | ✅ Presented | ✅ Pushed |
| 04 | IAM principals, identities, authentication and federation | Upcoming | Pending |

I also updated the course README, topic index, glossary and progress records. Your practical completion and understanding remain unconfirmed until you share your results or demonstrate your understanding.

No AWS account was accessed, no cloud infrastructure was created, and no future topic folder has been created.

---

# Next — Module 02: AWS IAM

Our next lesson begins one of the most important AWS subjects for a DevOps engineer.

**Day 4 — Principals, identities, authentication and federation**

We will study:

- What IAM is and why AWS needs it.
- IAM users, groups, roles and principals.
- Root identity vs administrative permissions.
- Authentication vs authorization in greater depth.
- Identity federation.
- How EC2 applications obtain AWS credentials.
- How CI/CD pipelines obtain temporary credentials.
- Why IAM roles are fundamental to AWS architecture.
- Real production identity design patterns.

The following IAM lessons will cover policies, policy evaluation, trust relationships, cross-account access, permission boundaries, explicit denies and troubleshooting in depth.

We will give IAM as much time as necessary before moving to VPC networking.

Whenever you are ready, say **`next`**.

---

## Additional study material

<details>
<summary>Reveal the 15 answers after attempting the questions</summary>

1. An account owns resources. A profile selects local settings and credential sources.
2. A user persists in IAM. A role session expires, even though the role can remain.
3. Root has extensive authority, so a leaked key can expose much more than the lab requires.
4. Access key ID, secret access key and session token. Expiration tells you when they stop working.
5. It can identify callers and issue temporary credentials.
6. Exported credentials can override credentials selected through AWS_PROFILE. Explicit profile selection directs the CLI to that profile and its configured providers. Verify the resolved caller.
7. AWS_REGION wins between those variables. An explicit Region argument overrides both.
8. GetCallerIdentity requires no permission grant. The EC2 action has its own authorization decision.
9. Identity Center can be configured in one Region while the workload runs in another.
10. Look for IAM role versus STS assumed-role, then identify the session name.
11. Verify the final provider account, role, Region, intended resources and state location separately from Git.
12. Compare effective identity and Region with the deployment record, then check filters, resource ID and lifecycle.
13. Yes. A notification threshold cannot enforce a maximum bill.
14. Provisioned volumes and retained snapshots have separate lifetimes.
15. At the deployment stage using the final provider credentials in B. Confirm the target resources too.

</details>

<details>
<summary>Eight quick checks before a live lab</summary>

1. Why can a personal GitHub push and a company AWS session coexist?
2. Where do you get the expected account ID so your check can catch mistakes?
3. Which Region does the CLI use when a profile, AWS_REGION and an explicit flag disagree?
4. Why might a role session ARN change after login even when the assigned role is unchanged?
5. How can STS succeed and an EC2 read fail?
6. Where should a deployment verify identity if its provider assumes a role?
7. Why might a budget show zero while an EBS volume exists?
8. What evidence distinguishes a late cost report from a resource that is still charging?

[Try the practical](PRACTICAL.md) before checking the answers below.

<details>
<summary>Answer guide</summary>

1. GitHub and AWS resolve credentials independently.
2. Use the approved account assignment or trusted personal account details, independently of the command being tested.
3. The explicit flag wins for that regional invocation.
4. A new session can have a different session name and lifetime.
5. GetCallerIdentity is special. EC2 evaluates its own action and applicable policies.
6. Verify with the final provider credentials and confirm the intended target resource and Region.
7. Data can lag, the budget may filter it out or credits may offset the selected metric.
8. Compare service inventory and timestamps with the usage period and usage type on later billing data.

</details>

</details>

<details>
<summary>Account boundaries and troubleshooting reference</summary>

### What two virtual private clouds (VPCs) protect

Suppose development and production use separate virtual private clouds (VPCs). Network routing can keep an application in development from connecting directly to a production database. Now consider a cleanup job calling the EC2 control plane. If its role can delete eligible volumes across the account, a mistake in its filter can select production storage. Network separation alone cannot narrow the permissions of that API caller.

An **organizational unit (OU)** groups accounts for governance. The organization root is the top-level container in the hierarchy. The root *user* discussed next is a sign-in identity for an account. Those two meanings of root are easy to confuse. See [AWS Organizations terminology](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_getting-started_concepts.html).

If the cleanup role has access only to development, the job cannot simply use that same authority to administer production. Separation also lets you apply stricter controls in production, review spending by environment and keep development from consuming some production quotas. Check for role trust and resource policies that deliberately allow access across accounts.

### Your learning account

Use a personal account dedicated to labs or a sandbox explicitly provided for learning. A distinct account gives resources their own ownership boundary. It does not rule out shared billing, organizational restrictions, cross-account permissions or accidental use of a different profile.

Record these privately before a lab.

| Decision | Example only | Why decide in advance |
|---|---|---|
| Account and owner | 111111111111, personal sandbox | Compare against a trusted console or account assignment |
| Expected identity | TrainingReadOnly role | A correct account can still contain an overly powerful role |
| Workload Region | ap-south-1, Mumbai | Region selection determines where regional resources are inspected |
| Allowed work | Identify caller and inspect billing if permitted | Unexpected access is a reason to investigate |
| Cost owner and alert destination | Learner, monitored personal inbox | Someone must notice and act |
| Stop time and evidence | End of lab, resource inventory checked again | A browser tab closing does not cancel an AWS resource |

If you lack a sandbox, the offline exercise is sufficient to practice the decisions. There is no need to borrow a company profile.

### Locate the failure before changing anything

| What you see | Where to start | Why |
|---|---|---|
| `command not found: aws` | CLI installation and shell path | The AWS client never started. |
| Profile could not be found | Spelling, config location and selected shell | The command could not load the requested profile. |
| Unable to locate credentials | Credential provider and login setup | There is no usable credential source for signing. |
| `ExpiredToken` | Session renewal | Adding IAM permissions cannot renew a token. |
| You must specify a Region | Effective Region settings | The client needs a regional destination. |
| Could not connect to endpoint URL | Endpoint, DNS, proxy and connectivity | A policy edit cannot fix a connection failure. |
| Invalid security token | Credential source and completeness of the session | A temporary key pair also needs its matching token. |
| `AccessDenied` or `UnauthorizedOperation` | Caller, requested action, target and policies | Determine what AWS evaluated before changing access. |

### Quick diagnostic reference

| Symptom | First check | Reasoning |
|---|---|---|
| Profile could not be found | Profile spelling, selected config file and shell | Local configuration failed before the service operation |
| ExpiredToken or expired SSO session | Which provider is in use, then renew that session | A broader IAM policy cannot refresh credentials |
| Correct account, unexpected admin role | Selected assignment, role chain and browser login | A valid session can exceed the intended scope |
| STS works, Billing denied | Relevant Billing console setting, role and account scope | The operations have different authorization checks |
| No instances visible after a successful deploy | Check caller, Region, filters and actual deployment target | An empty list in one scope cannot justify a duplicate deployment |
| Bill grows after cleanup | Compare usage dates, resource types and retained dependencies | Delayed reporting and continuing usage require different responses |

[Temporary credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html) · [ARN formats](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html)

</details>

[Foundations index](../README.md) · [Complete practical](PRACTICAL.md) · [Current progress](../../PROGRESS.md)
