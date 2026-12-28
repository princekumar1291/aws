# Day 3 — Learning account, CLI identity, and cost visibility

[Foundations index](../README.md) · [Practical](PRACTICAL.md) · [Progress](../../PROGRESS.md)

## What we will learn

- Separate GitHub authentication, Git authorship, AWS console sessions and command-line credentials.
- Set up a learning boundary and select a suitable temporary access method.
- Trace how a named profile becomes a caller, read an assumed-role ARN and identify the limits of that evidence.
- Distinguish a profile's configured Region from the Region a command uses.
- Explain why a running resource, a bill estimate, a credit balance and a budget alert can tell different stories.
- Build a plan to detect mistakes before a change and verify cleanup afterward.

## Day 3

Day 1 gave us a request and a caller. Day 2 gave us accounts and Regions. Today we put them together. Imagine you just pushed a personal Terraform project. The prompt still shows an AWS Region and a work identity. You want to run a lab in Mumbai. **What evidence would convince you that the next command belongs in your learning environment?**

## 1. One laptop, several independent identities

| Clue | What it actually tells you | What remains unknown |
|---|---|---|
| Git author name and email | Attribution stored in a commit | Which account is authorized to push |
| GitHub CLI shows a personal account | Which GitHub account that CLI selected | Which credentials another Git transport or AWS will use |
| Browser shows a sandbox console | The account and role in that particular browser session | Which credentials a separate terminal will resolve |
| Shell prompt shows a Region | What a local prompt plugin reports | Whether a particular command overrides it |
| AWS profile called learning | The name of a local configuration | Which principal AWS recognizes |
| AWS Security Token Service (STS) returns an ARN | The effective caller for that signed request | Permission for a different API, or the final target of another tool |

A local profile name can be arbitrary. Renaming a production profile to `sandbox` changes a label. The account assignment, role and credential source can all remain unchanged. Likewise, signing into a different console tab does not rewrite an already issued CLI session. A browser can participate in an explicit CLI login flow, which is why you must inspect the account in the approval page.

**Operational habit:** Establish the intended target independently before asking the tool what it selected. Copying the observed account into the expected field makes every wrong account pass.

## 2. Prepare a learning account

Use a personal account dedicated to labs or a sandbox explicitly provided for learning. A distinct account gives resources their own ownership boundary. It does not rule out shared billing, organizational restrictions, cross-account permissions or accidental use of a different profile.

For a standalone account you own, protect the root sign-in and recovery email, enable multi-factor authentication (MFA), keep a recovery method available and avoid root access keys. Reserve root for tasks that require it. For an organization-managed account, follow the owner's recovery process. Use a scoped non-root session for daily work. See [AWS root user guidance](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html).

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

### The course timeline and the AWS account plan are independent

Look up the plan shown for your actual account. Under the current Free account plan, access ends after six months or credit exhaustion, whichever comes first. AWS describes automatic closure at expiry unless upgraded and limits on available features. Joining AWS Organizations can automatically upgrade the plan to Paid. On a Paid plan, usage outside applicable allowances or credits may incur charges. Older accounts can have different terms. Keep reusable work outside ephemeral lab resources and check the plan before following an account setup tutorial. [AWS account plan details](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)

## 3. How a profile becomes a request

A **credential provider** is a way for software to obtain credentials. A profile may describe a login session, an assigned role, or another source. Temporary AWS credentials include an access key ID, secret access key and session token, with an expiration. The CLI uses these to sign requests. The human sign-in and the AWS credentials used by the application have different lifetimes. While the login remains valid, supported providers can refresh credentials. Eventually interactive sign-in may be needed again.

```text
Human approves sign-in with an assigned identity
              |
              v
Profile selects provider and account/role settings
              |
              v
Provider obtains or refreshes temporary credentials
              |
              v
CLI resolves the service endpoint and signs a request
              |
              v
STS GetCallerIdentity returns Account, Arn and UserId
              |
              v
Compare to independently recorded expectations
```

### Two common paths for people

**IAM Identity Center.** An administrator assigns a user or group a permission set in an account. The permission set describes access and Identity Center provisions a corresponding IAM role. The CLI uses an SSO session to obtain role credentials for the selection. A single login can be associated with multiple profiles. Select the assigned account and role explicitly. [AWS CLI Identity Center setup](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)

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

The session section locates the sign-in service. The profile chooses an assignment and default workload Region. Here Identity Center is in Northern Virginia and the intended EC2 workload is in Mumbai. Changing the SSO Region to fix an empty EC2 listing can break login. The assigned permission set name may appear within a longer generated role name in STS.

**Console-based local development login.** For an eligible non-root IAM or federated console identity, AWS CLI v2.32.0 or later supports `aws login --profile learning`. This requires appropriate sign-in permissions, described by AWS under SignInLocalDevelopmentAccess. Review the browser identity before approving. Use the Identity Center flow if that is your access method. Do not create long-lived keys to work around a failed login. [AWS CLI console login](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)

### Which settings win?

Treat credential selection and Region selection as separate questions. Named profiles normally live in `~/.aws/config`. Shared credentials may also be present in `~/.aws/credentials`. Environment variables can redirect those files. In an ordinary shell, `--profile learning` explicitly selects the profile for this invocation. Setting `AWS_PROFILE=learning` alone can leave exported access keys taking precedence. A profile can itself obtain credentials from another source. Inspect what was resolved and verify the result. [CLI configuration sources](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) and [file settings](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)

For a standard AWS CLI v2 regional request the first applicable Region below wins.

1. Explicit `--region` option
2. `AWS_REGION`
3. `AWS_DEFAULT_REGION`
4. Selected profile's `region`

Suppose the profile says Mumbai, the environment says Singapore via AWS_REGION, and the command specifies Hyderabad. A regional request uses Hyderabad. Omitting the flag leaves Singapore. Reading only the profile would suggest Mumbai in both cases. Check for custom endpoints and wrappers as well. [AWS CLI environment variable precedence](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html)

## 4. Read the evidence from STS

```bash
aws sts get-caller-identity --profile learning --region ap-south-1 --output json --no-cli-pager
```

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

Compare the session ARN with `arn:aws:iam::111111111111:role/TrainingReadOnly`. The latter describes a persistent IAM role. The former represents a particular session. Neither ARN contains the secret needed to act as that principal.

AWS documents a special property of [GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html). It requires no permission grant, and even an explicit deny of that operation does not hide the caller information. The request still needs valid credentials and connectivity. Success says nothing about whether the caller can read bills, list instances or launch one. Each subsequent request has its own authorization decision.

### A deployment can change identity again

A pipeline checks STS with a bootstrap role in account A. A deployment provider then assumes a deployment role in B. The first result is accurate about A, yet insufficient for deploying to B. Check the identity at the stage that uses the final credentials. Also check the configured target resource, provider alias and Region. Some resource policies permit cross-account access without switching roles. STS identifies the caller, while a bucket or queue can belong to someone else.

## 5. Visibility into spending

A second pipeline runs independently of the deployment. Resource use is metered, rated according to the pricing model, incorporated into billing data, then evaluated by reporting tools. Notifications come later. A stopped resource can have prior charges arriving in reports and a live resource can exist before any charge appears.

| Question | Best starting point | Limitation |
|---|---|---|
| What still exists right now? | Service inventory in every relevant account and Region | A list can be filtered, paginated or inaccessible |
| What has AWS estimated for this billing period? | [Bills](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/getting-viewing-bill.html), expand service and Region | Open-month estimates can change |
| Which service changed since yesterday? | [Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-enable.html), daily costs grouped by service, then Region | Enabling prepares current-month data in about 24 hours, historical data can take longer |
| Will someone be alerted? | [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html), inspect metric, scope and recipients | Standard cost budget updates typically occur 8–12 hours apart, up to three times a day |

A permission error on Billing may reflect a missing IAM permission or the account's IAM access setting for the particular console page. The setting alone grants no policy permission. Organization member visibility can differ from payer visibility. [Billing access controls](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/control-access-billing.html)

### Worked example with invented rates

Suppose compute costs $0.12 per running hour and an attached volume costs $0.02 per provisioned hour for this size. Ignore credits, taxes, transfer, rounding and real service-specific units. The instance runs for two hours. The volume remains for 24 hours in total.

```text
Compute         2 × $0.12 = $0.24
Volume         24 × $0.02 = $0.48
Total                       $0.72
After the stop 22 × $0.02 = $0.44 of that total
```

The final line is already included. During the first two hours both meters ran. If both had ended at hour two, the total would have been $0.28. Stopping a typical EBS-backed On-Demand instance stops its running compute usage once stopped. Retained EBS storage can still accrue charges. [EC2 lifecycle and billing](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)

If a hypothetical $0.72 credit covers the entire eligible cost, the amount due for this example can be zero while usage and credit consumption are real. When comparing reports, align the account, dates, services, cost metric and handling of credits. A budget tracking net spend may fail to warn about rapid credit use. Check the plan balance separately.

### Alerts, prevention and cleanup

For an illustrative $5 monthly budget, 50% actual equals $2.50 already measured and 80% forecast equals a $4 projected monthly total. Forecasts depend on available history. An email alert alone never shuts anything down. Even configured actions depend on when data arrives, what the action covers and whether it succeeds. See [cost budget setup](https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html).

Before launching, restrict the task's permissions, choose bounded resource sizes, estimate duration, schedule a reminder and write the teardown steps. During the lab, track resources including automatically created dependencies. Afterward verify their final states and revisit billing after the reporting delay. A tag such as ExpiresAt is metadata unless an automation actually acts on it.

## 6. Diagnose by symptom

| Symptom | First check | Reasoning |
|---|---|---|
| Profile could not be found | Profile spelling, selected config file and shell | Local configuration failed before the service operation |
| ExpiredToken or expired SSO session | Which provider is in use, then renew that session | A broader IAM policy cannot refresh credentials |
| Correct account, unexpected admin role | Selected assignment, role chain and browser login | A valid session can exceed the intended scope |
| STS works, Billing denied | Relevant Billing console setting, role and account scope | The operations have different authorization checks |
| No instances visible after a successful deploy | Check caller, Region, filters and actual deployment target | An empty list in one scope cannot justify a duplicate deployment |
| Bill grows after cleanup | Compare usage dates, resource types and retained dependencies | Delayed reporting and continuing usage require different responses |

## 7. Check your understanding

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
