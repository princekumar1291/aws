# Day 3 — Learning account, CLI identity, and cost visibility

[Foundations index](../README.md) · [Practical](PRACTICAL.md) · [Progress](../../PROGRESS.md)

**Module 01 · AWS Foundations**

Today you will use the AWS Command Line Interface (CLI) to reason about two questions that come up before every deployment. Who will make the request, and who will pay for the resources it creates?

**Suggested time** — 2–3 hours including the practical. You can work through the identity and billing sections in separate sessions.

## What we will learn

| Section | What you should be able to do |
|---|---|
| [1–4](#day-3) · Accounts and identities | Explain how a personal Git push can coexist with company AWS credentials. Choose an appropriate learning account and protect root access. |
| [5–9](#5-how-aws-credentials-work) · Credentials and profiles | Trace a CLI command from profile selection to a signed request. Explain why two shells can use different callers. |
| [10–14](#10-aws-security-token-service) · Caller and target | Read an ARN, diagnose a Region mismatch and decide where to verify identity in a deployment. |
| [15–17](#15-how-aws-usage-becomes-a-bill) · Cost visibility | Calculate the cost of retained storage, investigate a spending increase and distinguish a forecast from a charge. |
| [18–22](#18-practical) · Practice and revision | Block a simulated deployment, investigate failures and write a cleanup plan. |

## Day 3

Day 1 gave us a request and a caller. Day 2 gave us accounts and Regions. Today we put them together. Imagine you just pushed a personal Terraform project. The prompt still shows an AWS Region and a work identity. You want to run a lab in Mumbai. **What evidence would convince you that the next command belongs in your learning environment?**

You need a basic understanding of shell commands and the account, Region and Availability Zone model from [Day 2](../02_day_accounts_regions_availability_zones_and_failure_boundaries/DOCS.md). The first exercise runs offline with Python 3. Use only a trusted personal or authorized sandbox profile for live commands. All identities, prices and incident examples below are illustrative.

## 1. What can go wrong before a deployment?

You switch GitHub to your personal account, clone your learning repository and open a terminal. Your commit reaches the correct repository. You then run a Terraform plan. The plan contains one new instance, exactly as expected. Is it safe to apply?

**Pause here.** The plan answers a question about the proposed change. You still need to establish which credentials the provider selected and where it intends to create that instance. A successful personal Git push gives you no evidence about either.

## 2. One laptop, several independent identities

```mermaid
flowchart LR
    Git["GitHub CLI"] -->|GitHub session| Repo["Personal repository"]
    CLI["AWS CLI"] -->|Credential provider| Work["Company AWS role"]
    TF["Terraform"] -->|Provider settings| Role["Deployment role"]
    K["kubectl"] -->|Kubeconfig context| Cluster["Production cluster"]
    Tab["Browser tab"] -->|Console session| Lab["Personal sandbox"]
```

Each tool decides how to obtain credentials. Tools can share a source when configured to do so. For example, a Kubernetes authentication plugin might call the AWS CLI. A GitHub profile switch alone gives no reason to expect any of those other sessions to change.

| Clue | What it actually tells you | What remains unknown |
|---|---|---|
| Git author name and email | Attribution stored in a commit | Which account is authorized to push |
| GitHub CLI shows a personal account | Which GitHub account that CLI selected | Which credentials another Git transport or AWS will use |
| Browser shows a sandbox console | The account and role in that particular browser session | Which credentials a separate terminal will resolve |
| Shell prompt shows a Region | What a local prompt plugin reports | Whether a particular command overrides it |
| AWS profile called learning | The name of a local configuration | Which principal AWS recognizes |
| AWS Security Token Service (STS) returns an ARN | The effective caller for that signed request | Permission for a different API, or the final target of another tool |

A local profile name can be arbitrary. Renaming a production profile to `sandbox` changes a label. The account assignment, role and credential source can all remain unchanged. Likewise, signing into a different console tab does not rewrite an already issued CLI session. A browser can participate in an explicit CLI login flow, which is why you must inspect the account in the approval page.

**Before the first request** — Establish the intended target independently before asking the tool what it selected. Copying the observed account into the expected field makes every wrong account pass.

## 3. Why companies separate AWS accounts

Every AWS account has a 12-digit ID. It provides an ownership and administrative boundary for resources. Within it, AWS Identity and Access Management (IAM) controls who can perform actions. Many quotas also apply per account and Region. Charges can be attributed to an account even if an organization consolidates payment.

### 3.1 What two virtual private clouds (VPCs) protect

Suppose development and production use separate virtual private clouds (VPCs). Network routing can keep an application in development from connecting directly to a production database. Now consider a cleanup job calling the EC2 control plane. If its role can delete eligible volumes across the account, a mistake in its filter can select production storage. Network separation alone cannot narrow the permissions of that API caller.

### 3.2 What changes with separate accounts?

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

An **organizational unit (OU)** groups accounts for governance. The organization root is the top-level container in the hierarchy. The root *user* discussed next is a sign-in identity for an account. Those two meanings of root are easy to confuse. See [AWS Organizations terminology](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_getting-started_concepts.html).

If the cleanup role has access only to development, the job cannot simply use that same authority to administer production. Separation also lets you apply stricter controls in production, review spending by environment and keep development from consuming some production quotas. Check for role trust and resource policies that deliberately allow access across accounts.

### 3.3 Your learning account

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

## 4. The AWS root user

### 4.1 Compare three ways to act in an account

| Question | Root user | IAM user | IAM role |
|---|---|---|---|
| What is it? | Account identity with extensive authority | Persistent identity created in an account | Identity that an authorized caller or service can assume |
| How is it used? | Account sign-in for tasks that require root | Configured console access or programmatic credentials | Temporary session credentials |
| How long does it last? | Tied to the account | Exists until removed | Role persists, individual sessions expire |
| Typical use | Root-required account tasks | Specific use cases that need an IAM user | Federated humans, workloads and deployment jobs |

### 4.2 Why keep root out of everyday labs?

Imagine a script logs the credentials it uses. A narrowly scoped role limits what a leaked session can do. Root access can expose account controls and resources far beyond the scope of the experiment. Protecting the recovery email matters because the account recovery process depends on it.

For a standalone account you own, protect the root sign-in and recovery email, enable multi-factor authentication (MFA), keep a recovery method available and avoid root access keys. Reserve root for tasks that require it. For an organization-managed account, follow the owner's recovery process. Use a scoped non-root session for daily work. See [AWS root user guidance](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html).

### 4.3 The course timeline and the account plan

Look up the plan shown for your actual account. Under the current Free account plan, access ends after six months or credit exhaustion, whichever comes first. AWS describes automatic closure at expiry unless upgraded and limits on available features. Joining AWS Organizations can automatically upgrade the plan to Paid. On a Paid plan, usage outside applicable allowances or credits may incur charges. Older accounts can have different terms. Keep reusable work outside ephemeral lab resources and check the plan before following an account setup tutorial. [AWS account plan details](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)

## 5. How AWS credentials work

When you run `aws ec2 describe-instances`, the CLI needs to authenticate the request before EC2 can decide if the caller may inspect instances. A **credential provider** is the mechanism a client uses to obtain the credentials for that job.

### 5.1 Long-term access keys

A long-term access key consists of an access key ID and a secret access key. The ID identifies the key. The client uses the secret when signing the request. A long-term key can remain usable until disabled, deleted or otherwise invalidated. Someone must protect it, rotate it when needed, monitor its use and retire it.

### 5.2 Temporary credentials

| Component | Purpose |
|---|---|
| Access key ID | Identifies the issued credentials |
| Secret access key | Used locally as part of request signing |
| Session token | Accompanies requests made with the temporary credentials |
| Expiration | Time after which that credential set can no longer be used |

**Why can a two-hour job work with shorter-lived credentials?** A supported provider may refresh credentials before they expire. The human login session and the credentials used for API calls have separate lifetimes. When the underlying login expires, interactive renewal may be necessary. A program holding only a copied set of temporary values has no built-in way to renew them.

Temporary credentials reduce how long a leaked set remains usable. Anyone who obtains usable credentials may still exercise their authority during that window. Keep tokens, secret keys and credential files private. See [Temporary security credentials in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html).

## 6. What happens when the CLI sends a request?

```bash
aws ec2 describe-instances --profile learning --region ap-south-1
```

The command requests instance information from Amazon Elastic Compute Cloud (EC2). The CLI translates the command into an API operation. Here is a simplified path for a normal signed request.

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

### 6.1 Locate the failure before changing anything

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

## 7. AWS CLI profiles

A profile is a named group of settings. You can use several profiles for one account, such as read-only and deployment access, or use a different profile for each account. A profile can also select a default Region and output format.

### 7.1 Where the configuration lives

```text
~/.aws/
├── config           Profile settings and provider configuration
├── credentials      Shared credentials, if used
├── cli/cache/       Cached credentials for supported CLI flows
├── sso/cache/       Identity Center session cache
└── login/cache/     Console login cache
```

The directories you see depend on how you sign in. Treat the contents of the whole directory as private. You can inspect profile names with `aws configure list-profiles` without displaying credentials.

### 7.2 Read a config file

```ini
[default]
region = ap-south-1
output = json

[profile learning]
region = ap-south-1
output = json

[profile staging]
region = us-east-1
output = json
```

This file gives the learning profile Mumbai as its default Region. It provides no credential source on its own. If a matching profile in the shared credentials file contains keys, the CLI may obtain them there. A profile using a temporary sign-in provider can work without long-term access keys in that file.

| File | Default section | Named section |
|---|---|---|
| `~/.aws/config` | `[default]` | `[profile learning]` |
| `~/.aws/credentials` | `[default]` | `[learning]` |

One common typo is copying the section header from one file into the other. Check the file in use before assuming your login failed. [AWS CLI file settings](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)

## 8. IAM Identity Center and single sign-on

Suppose a company has 100 developers, 15 DevOps engineers and ten accounts. Creating separate users in every account would make onboarding, access changes and offboarding difficult to manage. Single sign-on (SSO) lets a person authenticate through a central identity source and select an account assignment.

### 8.1 What a permission set does

An administrator assigns a user or group a permission set in an account. The permission set describes access and Identity Center provisions a corresponding IAM role. The CLI uses an SSO session to obtain role credentials for the selection. A single login can be associated with multiple profiles. Select the assigned account and role explicitly. [AWS CLI Identity Center setup](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)

```mermaid
flowchart TD
    Engineer["Engineer"] --> IdP["Identity provider and MFA"]
    IdP --> SSO["IAM Identity Center"]
    SSO --> Dev["Development<br/>Developer"]
    SSO --> Test["Staging<br/>DeploymentOperator"]
    SSO --> Prod["Production<br/>ProductionReadOnly"]
```

Imagine you choose ProductionReadOnly. Successful authentication establishes who signed in. The account assignment determines which role credentials you can obtain. Permissions in development do not automatically follow you into production.

### 8.2 Configure an assigned profile

For an existing authorized Identity Center assignment, the first command starts the configuration wizard. The second starts or renews a login for a configured profile. Avoid reconfiguring a profile already used by another project.

```bash
aws configure sso --profile learning
aws sso login --profile learning
```

Here is a simplified example of a generated configuration. The URL and account are illustrative. Use the wizard for your own configuration.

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

| Field | How to interpret it |
|---|---|
| `sso_session` | Links this profile to the named session section below it |
| `sso_account_id` | Account from the assignment |
| `sso_role_name` | Assigned role or permission set selected in the wizard |
| `region` | Default Region for workload requests |
| `output` | Format the CLI uses to display results |
| `sso_start_url` | Access portal used for the sign-in flow |
| `sso_region` | Region where Identity Center is configured |
| `sso_registration_scopes` | Access scope requested during client registration |

### 8.3 Why are there two Regions?

The session section locates the sign-in service. The profile chooses an assignment and default workload Region. Here Identity Center is in Northern Virginia and the intended EC2 workload is in Mumbai. Changing the SSO Region to fix an empty EC2 listing can break login. The assigned permission set name may appear within a longer generated role name in STS.

### 8.4 From browser sign-in to temporary credentials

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

### 8.5 An alternative for an eligible personal console identity

For an eligible non-root IAM or federated console identity, AWS CLI v2.32.0 or later supports `aws login --profile learning`. This requires appropriate sign-in permissions, described by AWS under SignInLocalDevelopmentAccess. Review the browser identity before approving. Use the Identity Center flow if that is your access method. Do not create long-lived keys to work around a failed login. [AWS CLI console login](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)

## 9. How the CLI chooses credentials

### 9.1 Common credential providers

When two terminals run the same command, one may load a different environment or configuration file. First find the source of the credentials, then determine which identity they represent. This table groups common sources by use case. The [CLI precedence reference](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) describes resolution order.

| Source | Where you may encounter it |
|---|---|
| Environment variables | A shell or CI runner with exported credentials |
| Assume-role configuration | A deployment profile that first uses another source identity |
| Web identity | A workload exchanging an identity token for role credentials |
| IAM Identity Center | Engineers choosing an assigned account and permission set |
| Shared credentials or config file | Local profiles with credentials or provider settings |
| Console login | Temporary developer access through browser sign-in |
| External credential process | A configured program supplies credentials |
| Container credentials | An Amazon ECS task with an assigned task role |
| Instance profile | An application running with a role attached to an EC2 instance |

### 9.2 Why a shell can surprise you

Treat credential selection and Region selection as separate questions. Named profiles normally live in `~/.aws/config`. Shared credentials may also be present in `~/.aws/credentials`. Environment variables can redirect those files. In an ordinary shell, `--profile learning` explicitly selects the profile for this invocation. Setting `AWS_PROFILE=learning` alone can leave exported access keys taking precedence. A profile can itself obtain credentials from another source. Inspect what was resolved and verify the result. [CLI configuration sources](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) and [file settings](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)

| Environment variable | What it can influence |
|---|---|
| `AWS_PROFILE` | Selected named profile |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | Credentials inherited by a child process |
| `AWS_CONFIG_FILE`, `AWS_SHARED_CREDENTIALS_FILE` | Locations of the configuration and credentials files |
| `AWS_REGION`, `AWS_DEFAULT_REGION` | Destination Region for compatible requests |

Imagine a previous job exported temporary credentials, then you selected a learning profile in the same shell. The prompt updates. The old variables may still be present. Check their names without disclosing values.

```bash
python3 - <<'PY'
import os
for name in sorted(os.environ):
    if name.startswith("AWS_"):
        print(name)
PY
```

If you see unexpected sources, pause. Inspect the trusted profile configuration privately or open an isolated personal session. Do not delete shared configuration while troubleshooting.

## 10. AWS Security Token Service

AWS Security Token Service (STS) can issue temporary credentials and identify a caller. These operations answer different questions.

| Operation | What it does |
|---|---|
| `GetCallerIdentity` | Identifies the principal that made the request |
| `AssumeRole` | Requests temporary credentials for an IAM role |
| `AssumeRoleWithWebIdentity` | Exchanges a supported web identity token for role credentials |
| `AssumeRoleWithSAML` | Uses a federated SAML assertion to request role credentials |
| `GetSessionToken` | Issues temporary session credentials in supported scenarios such as MFA-backed IAM user access |

### 10.1 Verify your effective identity

```bash
aws sts get-caller-identity --profile learning --region ap-south-1 --output json --no-cli-pager
```

| Option | Why we include it |
|---|---|
| `--profile learning` | Select the intended profile for this invocation |
| `--region ap-south-1` | Choose the requested Region for the STS call |
| `--output json` | Make the response fields explicit |
| `--no-cli-pager` | Print directly to the terminal |

The command asks STS to describe the caller. It does not assume a new role as its API operation, although a configured credential provider may assume a role to obtain the credentials used to call STS. Here is a fictional response for a conventional role session.

```json
{
  "UserId": "AROAEXAMPLE:practice-42",
  "Account": "111111111111",
  "Arn": "arn:aws:sts::111111111111:assumed-role/TrainingReadOnly/practice-42"
}
```

| Part | Meaning |
|---|---|
| Account | Account containing the effective calling identity. Preserve it as a string, including leading zeroes. |
| arn / aws / sts | Amazon Resource Name prefix, partition and service namespace for this session |
| Empty field after sts | This session ARN carries no workload Region. The CLI Region option applies to this request. |
| assumed-role / TrainingReadOnly | A role session using this role name |
| practice-42 | Session name, which can change across logins. It is insufficient to prove a human's identity. |
| UserId | Identifier whose format depends on the principal type. For a role session it includes the role's unique ID and session name. |

## 11. How to read an Amazon Resource Name

An Amazon Resource Name (ARN) identifies a resource or principal. Its field layout depends on the service. Learn the structure and you can often spot a wrong target before touching infrastructure.

```text
arn:partition:service:region:account-id:resource
arn:aws:ec2:ap-south-1:111111111111:instance/i-0123456789abcdef0
```

### 11.1 Break down the EC2 example

| Component | Value | What to check |
|---|---|---|
| Prefix | `arn` | Standard ARN prefix |
| Partition | `aws` | Standard commercial AWS partition |
| Service | `ec2` | Elastic Compute Cloud |
| Region | `ap-south-1` | Mumbai |
| Account | `111111111111` | Expected resource owner |
| Resource | `instance/i-0123456789abcdef0` | Resource type and specific instance ID |

### 11.2 Compare an IAM user, a role and a session

```text
IAM user     arn:aws:iam::111111111111:user/learning-user
IAM role     arn:aws:iam::111111111111:role/TrainingReadOnly
                                     ↓ assumed by an authorized caller
STS session  arn:aws:sts::111111111111:assumed-role/TrainingReadOnly/practice-42
```

Compare the session ARN with `arn:aws:iam::111111111111:role/TrainingReadOnly`. The latter describes a persistent IAM role. The former represents a particular session. Neither ARN contains the secret needed to act as that principal.

A second person may receive a different session for that same role. If the role session changes after a fresh login, compare the account, actual role name and session context before concluding that access changed.

### 11.3 Why some ARN fields are empty

The IAM examples omit Region. The general-purpose S3 bucket ARN `arn:aws:s3:::example-learning-bucket` omits both Region and account ID. The bucket still has an owner and a Region. You cannot infer either from that ARN alone. See [AWS ARN formats](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html).

## 12. Can STS succeed while EC2 denies access?

**Yes.** Imagine you run the identity command and see the expected account and role. Your next command fails.

```bash
aws ec2 describe-instances --profile learning --region ap-south-1
```

```text
An error occurred (UnauthorizedOperation) when calling the DescribeInstances operation
```

AWS documents a special property of [GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html). It requires no permission grant, and even an explicit deny of that operation does not hide the caller information. The request still needs valid credentials and connectivity. Success says nothing about whether the caller can read bills, list instances or launch one. Each subsequent request has its own authorization decision.

**Authentication** establishes the caller's identity. **Authorization** determines whether that identity may perform the specific operation in context. In this example, start by checking whether the expected role is authorized for `ec2:DescribeInstances` and whether applicable controls restrict it. Repeated logins with the same role will not add a missing permission.

## 13. Which Region wins?

For a standard AWS CLI v2 regional request the first applicable Region below wins.

1. Explicit `--region` option
2. `AWS_REGION`
3. `AWS_DEFAULT_REGION`
4. Selected profile's `region`

| Source | Example | Location |
|---|---|---|
| Profile | `ap-south-1` | Mumbai |
| `AWS_DEFAULT_REGION` | `us-east-1` | Northern Virginia |
| `AWS_REGION` | `ap-southeast-1` | Singapore |
| `--region` | `ap-south-2` | Hyderabad |

```bash
aws ec2 describe-instances --profile learning --region ap-south-2
```

The explicit option in this example sends the regional request to Hyderabad. Omitting the flag leaves Singapore. Reading only the profile would suggest Mumbai in both cases. Check for custom endpoints and wrappers as well. [AWS CLI environment variable precedence](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html)

### 13.1 The case of the missing instance

A deployment succeeded, yet an EC2 listing returns this response.

```json
{"Reservations": []}
```

An empty result describes one query. Before deploying a duplicate instance, confirm the account and role, the actual deployment Region, resource ID, filters and lifecycle state. For an approved profile you can compare the stored Region with the resolved configuration.

```bash
aws configure get region --profile learning
aws configure list --profile learning
aws sts get-caller-identity --profile learning --region ap-south-1
```

The first reads a stored setting. The second shows effective settings and their sources and may resolve credentials, so keep its output private. The third identifies the caller. None of these can tell you which Region a separate deployment provider selected. Compare with the deployment's own configuration.

## 14. Where Terraform and CI/CD can change identity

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

A pipeline checks STS with a bootstrap role in account A. A deployment provider then assumes a deployment role in B. The first result is accurate about A, yet insufficient for deploying to B. Check the identity at the stage that uses the final credentials. Also check the configured target resource, provider alias and Region. Some resource policies permit cross-account access without switching roles. STS identifies the caller, while a bucket or queue can belong to someone else.

**Before approving a plan**, check the environment, state location, provider configuration, role and target Region together. A correct state location can still be paired with an unintended deployment role. If you cannot explain how a provider obtained its credentials, pause before applying changes.

## 15. How AWS usage becomes a bill

Launching one EC2 instance can start several independent meters. Compute is one. Storage, public addresses, monitoring, snapshots and network traffic can each have their own pricing dimensions. A useful estimate starts by listing what the architecture creates.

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

Billing runs independently of the deployment. Resource use is metered, rated according to the pricing model, incorporated into billing data, then evaluated by reporting tools. Notifications come later. A stopped resource can have prior charges arriving in reports and a live resource can exist before any charge appears.

## 16. Stopping compute and deleting storage

```text
Hour 0             Hour 2                                Hour 24
Compute  [ running ] stopped ...................................
Storage  [ provisioned and still retained                     ]
```

### 16.1 Work through both meters

Suppose compute costs $0.12 per running hour and an attached volume costs $0.02 per provisioned hour for this size. Ignore credits, taxes, transfer, rounding and real service-specific units. The instance runs for two hours. The volume remains for 24 hours in total.

```text
Compute         2 × $0.12 = $0.24
Volume         24 × $0.02 = $0.48
Total                       $0.72
After the stop 22 × $0.02 = $0.44 of that total
```

The final line is already included. During the first two hours both meters ran. If both had ended at hour two, the total would have been $0.28. Stopping a typical EBS-backed On-Demand instance stops its running compute usage once stopped. Retained EBS storage can still accrue charges. [EC2 lifecycle and billing](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)

If a hypothetical $0.72 credit covers the entire eligible cost, the amount due for this example can be zero while usage and credit consumption are real. When comparing reports, align the account, dates, services, cost metric and handling of credits. A budget tracking net spend may fail to warn about rapid credit use. Check the plan balance separately.

### 16.2 What else could keep accruing charges?

| Resource | What to inspect at cleanup |
|---|---|
| EC2 and EBS | Instance state, retained volumes and provisioned performance |
| Snapshots | Copies retained independently of the original volume |
| NAT gateway | Provisioned gateway time and data processing |
| Load balancer | Provisioned time and usage dimensions |
| Public IPv4 | Allocated addresses and relevant address usage |
| RDS | Database compute, storage and retained backups |
| EKS | Cluster and supporting compute, volumes and networking |
| CloudWatch | Log ingestion, retention and custom metrics |
| S3 | Stored objects, versions, requests, retrieval and transfer |
| Route 53 | Hosted zones, queries and enabled features |

This inventory is a starting point for future labs. Check actual service pricing and account eligibility before provisioning anything.

## 17. Bills, Cost Explorer and AWS Budgets

| Question | Best starting point | Limitation |
|---|---|---|
| What still exists right now? | Service inventory in every relevant account and Region | A list can be filtered, paginated or inaccessible |
| What has AWS estimated for this billing period? | [Bills](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/getting-viewing-bill.html), expand service and Region | Open-month estimates can change |
| Which service changed since yesterday? | [Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-enable.html), daily costs grouped by service, then Region | Enabling prepares current-month data in about 24 hours, historical data can take longer |
| Will someone be alerted? | [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html), inspect metric, scope and recipients | Standard cost budget updates typically occur 8–12 hours apart, up to three times a day |

A permission error on Billing may reflect a missing IAM permission or the account's IAM access setting for the particular console page. The setting alone grants no policy permission. Organization member visibility can differ from payer visibility. [Billing access controls](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/control-access-billing.html)

### 17.1 Bills — what has AWS charged so far?

Choose a billing period. Expand the service and Region breakdown where available. An open month's estimate may change. Compare like periods and check whether the view includes multiple accounts before attributing a charge to one exercise.

### 17.2 Cost Explorer — which change explains the increase?

Imagine these fictional costs for two equally long reporting periods.

| Service group | Earlier | Later | Increase |
|---|---:|---:|---:|
| EC2 | $50 | $52 | $2 |
| EBS | $10 | $12 | $2 |
| RDS | $40 | $43 | $3 |
| Network infrastructure | $15 | $95 | $80 |
| CloudWatch | $5 | $8 | $3 |
| **Total** | **$120** | **$210** | **$90** |

Network infrastructure explains $80 of the $90 increase, about 89%. Start there. These are grouped categories for the example. In Cost Explorer, group by service, isolate the relevant charges, then inspect Region and usage type. Compare daily usage with the deployment timeline. A jump in gateway hours suggests a different investigation from a jump in bytes processed through an existing gateway.

### 17.3 Budgets — when would you get an alert?

For an illustrative $5 monthly budget, 50% actual equals $2.50 already measured and 80% forecast equals a $4 projected monthly total. Forecasts depend on available history. An email alert alone never shuts anything down. Even configured actions depend on when data arrives, what the action covers and whether it succeeds. See [cost budget setup](https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html).

| Example alert | Threshold | Is it exceeded at $2.10 actual and $4.30 forecast? |
|---|---:|---|
| 20% actual | $1.00 | Yes |
| 50% actual | $2.50 | No |
| 80% forecast | $4.00 | Yes, if the forecast is available |
| 100% actual | $5.00 | No |

A Paid account can incur $20 of applicable charges despite a $5 notification threshold. Alerts depend on the reporting delay, filters, recipient and cost metric. Decide how you will respond before creating the alert.

## 18. Practical

### 18.1 Offline — block a deployment to the wrong account

Run this example in a shell. The two IDs are deliberately different. Predict the exit status before reading the output.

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

Expected output for the mismatched account

```text
ERROR: AWS account mismatch
Expected: 111111111111
Actual: 222222222222
Deployment blocked
```

The process exits with status 1. A CI job configured to stop on failure can use that result to block a later step. Replace only the actual account with `111111111111` and try again. You should see `Account matched` with exit status 0.

**What is still missing?** This toy example trusts its inputs and checks only the account. An administrator session in the intended account would also pass. The [full practical](PRACTICAL.md#2-run-a-local-failure-exercise) adds an exact role check, Region comparison and missing evidence. It also calculates the storage cost from section 16.

### 18.2 Optional live path — gather evidence

Use only the intended learning profile. If you lack an approved account, complete the offline path. No infrastructure deployment is required.

1. Check `aws --version` and `aws configure list-profiles`. A local profile name does not prove the assignment.
2. Inspect AWS variable names as shown in section 9. Investigate unexpected work configuration before continuing.
3. Choose the applicable sign-in method from section 8. Check the account in the browser before approving.
4. Compare the stored Region with the resolved settings from section 13.
5. Run the STS command from section 10 and compare both account and principal with your independent target. An unexpected admin role is a reason to stop.
6. Check the browser account separately. Review the billing period, plan, credits and service breakdown if available. Treat missing visibility as unknown.
7. Draft a monthly budget on paper or inspect the console setup. Choose the thresholds from section 17, a private recipient and no actions. Cancel without saving for this exercise.
8. Record only sanitized findings. Follow the [practical sign-out instructions](PRACTICAL.md#7-prove-the-lab-is-over), especially if you have other SSO sessions on this machine.

## 19. Production troubleshooting scenarios

### 19.1 CLI shows account A, Terraform targets B

Trace the provider alias, assumed role and credentials injected into the runner. Compare them with the intended deployment identity. Verify again in the same provider context before approving. A local CLI lookup cannot settle a question about a remote runner.

### 19.2 Yesterday the CLI worked, today it says ExpiredToken

Check whether the shell inherited a temporary session or uses a refreshable provider. For the approved Identity Center profile, renew with `aws sso login --profile learning` and repeat the caller check. If stale environment credentials remain in use, refreshing a different profile will not change the caller.

### 19.3 The profile is named learning, but STS shows another account

Stop before running any workload command. Inspect the selected profile, its credential source, account assignment and any role assumption. Check the browser identity used during login. Repeat the comparison against your original independent expectation. Never change the expected ID just to pass the check.

### 19.4 Costs rise after stopping every instance

Start with usage type and usage dates, then compare against the inventory. An increase reported today for compute used yesterday may be delayed billing. Storage usage continuing beyond the stop time suggests something may still exist. Confirm ownership, retention requirements and dependencies before removing any resource.

### 19.5 Quick diagnostic reference

| Symptom | First check | Reasoning |
|---|---|---|
| Profile could not be found | Profile spelling, selected config file and shell | Local configuration failed before the service operation |
| ExpiredToken or expired SSO session | Which provider is in use, then renew that session | A broader IAM policy cannot refresh credentials |
| Correct account, unexpected admin role | Selected assignment, role chain and browser login | A valid session can exceed the intended scope |
| STS works, Billing denied | Relevant Billing console setting, role and account scope | The operations have different authorization checks |
| No instances visible after a successful deploy | Check caller, Region, filters and actual deployment target | An empty list in one scope cannot justify a duplicate deployment |
| Bill grows after cleanup | Compare usage dates, resource types and retained dependencies | Delayed reporting and continuing usage require different responses |

## 20. A checklist for future infrastructure labs

Before launching, restrict the task's permissions, choose bounded resource sizes, estimate duration, schedule a reminder and write the teardown steps. During the lab, track resources including automatically created dependencies. Afterward verify their final states and revisit billing after the reporting delay. A tag such as ExpiresAt is metadata unless an automation actually acts on it.

### Before creation

- [ ] Confirm the account, final role, Region and intended resource owner.
- [ ] Draw the dependencies and identify the minimum permissions.
- [ ] List each billable component, estimate usage and decide a stop time.
- [ ] Decide what data must survive and how you will verify teardown.

### During the exercise

- [ ] Track lab resource IDs privately, including dependent resources created automatically.
- [ ] Check resource state, network paths and security settings.
- [ ] Test the expected behavior and one controlled failure.
- [ ] Record sanitized observations and investigate unexpected charges or resources.

### After the exercise

- [ ] Check for controllers or automation that would recreate deleted resources.
- [ ] Remove disposable resources in dependency order. Preserve required data.
- [ ] Verify volumes, backups, addresses, gateways and inventory in each relevant Region.
- [ ] Compare later billing data with the expected usage window.
- [ ] Review your notes for sensitive information before publishing.

## 21. Interview and revision questions

### Fundamentals

1. How does an AWS account differ from a local profile?
2. How does an IAM user differ from an assumed role session?
3. Why avoid root access keys?
4. Which three components make up temporary AWS credentials?
5. Which two tasks can STS help with?

### Intermediate

6. How can `AWS_PROFILE` and an explicit `--profile` lead to different results?
7. Which Region wins when `AWS_REGION` and `AWS_DEFAULT_REGION` disagree?
8. Why can caller identification succeed while an EC2 listing fails?
9. Why might the SSO Region differ from the workload Region?
10. How do you distinguish an IAM role ARN from an assumed-role ARN?

### Production scenarios

11. After a personal GitHub push, what evidence do you need before applying a Terraform plan?
12. A deployment succeeded and the EC2 listing is empty. What do you investigate first?
13. Can a Paid account with a $5 budget incur $50 of charges?
14. Why might storage cost keep growing after you stopped every instance?
15. A CI job authenticates in account A and deploys into B. Where should you verify identity?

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

### Eight quick checks before a live lab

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

## 22. Key takeaways

1. Choose the expected account independently before observing the actual caller.
2. GitHub, terminal, browser and deployment identities can all differ.
3. Temporary AWS credentials include a session token and expire.
4. Authentication and authorization answer different questions.
5. STS identifies the caller for a specific request.
6. Verify the final account, role, resource and Region together.
7. A budget alert can arrive after spending has crossed the threshold.
8. Stopping compute can leave independently billed resources behind.

**Try explaining the opening scenario in your own words.** A personal GitHub push succeeded, your prompt still shows a work identity and your plan proposes one instance. Which facts do you still need before deploying? How would you know later that all billable resources were cleaned up?

[Open the complete practical](PRACTICAL.md) · [Return to Foundations](../README.md)

**Next lesson — Day 4, IAM principals, identities, authentication and federation.** We will trace how a person, a CI job and an EC2 workload each obtain access.
