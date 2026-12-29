# Day 3 — Practical on verifying an AWS learning account and planning cleanup

[Theory](DOCS.md) · [Foundations index](../README.md) · [Progress](../../PROGRESS.md)

## What we will learn through this practical

- Catch wrong-account, wrong-role and wrong-Region mistakes before a deployment.
- Optionally select a personal AWS CLI profile without changing the default profile.
- Check the account menu and Region before opening billing.
- Trace cost estimates, draft an alert and define cleanup evidence without launching anything.

## Day 3

**Time guide** — Allow 30–45 minutes. Use a browser and an approved learning account. Steps 3–4 are optional CLI comparisons. For a console-only lab, go from step 2 to step 5. You will review billing and cancel a budget draft before saving. Do not enable any additional services.

Keep raw output private. This repository is public. Do not paste real account numbers, ARNs, usernames, organization details, cost screenshots, credentials or cache files into it. Use the observation template at the end.

## 1. Write an independent target card

Fill this out privately before opening the account menu. Use the example column for the paper comparison.

| Item | Practice example | Live source |
|---|---|---|
| Owner and account | Personal lab, 111111111111 | Verified personal account details or sandbox assignment |
| Intended identity | TrainingReadOnly role | Independently assigned role or approved non-root identity |
| Workload Region | ap-south-1 | Your lab plan and permitted Regions |
| Permitted operation | Caller lookup | Approved scope |
| Cost plan | Simulate $5 monthly, review at $2.50 | Actual plan, monitored inbox and personally acceptable amount |
| Stop condition | Any mismatch or missing evidence | Same rule for live practice |

If you lack an account, use steps 1, 2, 6 and 7 with the supplied examples. Mark the live checks as unperformed. If you own a standalone account, verify root MFA, recovery access and a separate daily identity. Avoid root credentials for the CLI. If you have only a work profile, use the sample cases.

## 2. Check the browser session and challenge your assumptions

1. Open **AWS Management Console** in your sandbox. Expand the account menu in the top right. Compare the account number and displayed identity with your target card. Keep the raw values private.
2. Open **EC2 → Instances** and inspect the Region selector. Compare its code with your planned Region. A global service page can hide this distinction.
3. If a value differs or is unavailable, stop the live check. Use the examples below to decide which evidence you would need. Only resume in a verified sandbox session.

| Practice case | Decision |
|---|---|
| Expected account, TrainingReadOnly, Mumbai | Continue with permitted checks |
| Account 222222222222 instead of 111111111111 | Stop and confirm the account assignment |
| TrainingReadOnlyAdmin instead of TrainingReadOnly | Stop and verify the exact assigned identity |
| Correct identity, us-east-1 instead of ap-south-1 | Select the intended Region and confirm it again |
| No account evidence | Leave the check pending |

The displayed console identity covers the browser session. A terminal may use a different role. The optional steps below demonstrate how to check that distinction.

**Cost worksheet.** Use invented rates of $0.12 per compute hour and $0.02 per storage hour. Two compute hours cost $0.24 and 24 storage hours cost $0.48. The total is $0.72. Of the storage cost, 22 × $0.02 = $0.44 accrued after compute stopped.

## 3. Optional CLI comparison — inspect the CLI first

Use a trusted terminal, separate from work tooling. The commands below assume macOS with zsh or bash. For installation follow the [official CLI v2 instructions](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html). Skip this step for a console-only exercise.

```bash
aws --version
aws configure list-profiles
```

The first command should show AWS CLI v2. The second lists configured profile names. Inspect unexpected credential variables, AWS_PROFILE, AWS_REGION, redirected config paths or custom endpoints privately. A variable's presence alone cannot tell you the final caller. Stop if company settings or unfamiliar credential helpers might be involved. Use an isolated personal environment instead of deleting shared configuration.

For the examples below, use `learning` only if that is your intended profile. Substitute your actual approved personal profile and Region throughout. If the name is already used for something else, choose a fresh name. Do not overwrite an unrelated profile.

### Option A — existing Identity Center assignment

Use the first command only for initial profile setup. If already configured, skip to the second command.

```bash
aws configure sso --profile learning
aws sso login --profile learning
```

1. For initial setup, choose a distinct session name. Enter the access portal URL and Identity Center Region provided by the sandbox owner. Accept the standard account access scope if appropriate.
2. Check the browser identity and portal before approving. Cancel if it opens your employer's login unexpectedly.
3. Select only the approved learning account and permission set. Enter the workload default Region and JSON output when prompted. The wizard may complete sign-in as part of setup.
4. The login command renews access for the configured profile. A successful login still needs the caller check below.

[Identity Center CLI setup](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)

### Option B — eligible personal console login

If you use an eligible non-root console identity outside Identity Center, verify CLI v2.32.0 or later and the required local development sign-in permissions. Use this path instead of option A.

```bash
aws login --profile learning
```

Select the intended Region when prompted. Confirm the correct account and identity in the browser before granting access. Cancel any unexpected profile replacement. If the command is unavailable or denied, inspect the version and approved sign-in options. Stay offline if access is unavailable. Do not grant yourself administrator access as a shortcut. [Console login prerequisites](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)

## 4. Optional CLI comparison — compare configuration with live evidence

Once you trust the profile and its credential source, inspect it locally. The second command may resolve temporary credentials. Keep its output private.

```bash
aws configure get region --profile learning
aws configure list --profile learning
```

The first reads the stored Region and can be empty. The second shows resolved settings with type and location. Inspect the Region row and credential source. Avoid sharing even partially masked output. A stored Region can differ from the effective Region. [Configuration list reference](https://docs.aws.amazon.com/cli/latest/reference/configure/list.html)

Now make a signed caller lookup only in the approved learning environment.

```bash
aws sts get-caller-identity \
  --profile learning \
  --region ap-south-1 \
  --query '{Account:Account,Arn:Arn,UserId:UserId}' \
  --output json \
  --no-cli-pager
```

- The profile is explicit for this invocation. The Region flag selects the requested Region for STS.
- The query selects and labels fields locally. It cannot limit the permissions of a session.
- JSON makes the fields easy to compare. Disabling the pager sends the result directly to the terminal.
- Compare Account with the private target card. Compare the identity type and role with your actual assignment. Identity Center roles often have a generated AWSReservedSSO_ name. Use the full expected role when comparing. A root identity or unexpected role means stop.
- A successful match establishes who called STS. It does not establish which Region a different command will use. Preserve the same explicit options and recheck if you switch shell, provider or role.

[GetCallerIdentity response fields](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)

### Decide whether to continue

Check your observations against the target you wrote down in step 1. Verify the requested Region separately because the caller ARN does not contain it.

```mermaid
flowchart TD
    Lookup{"Did the STS request succeed?"}
    Lookup -->|No| Login["Stop and inspect login or connectivity"]
    Lookup -->|Yes| Account{"Expected account?"}
    Account -->|No| Profile["Stop and inspect the profile"]
    Account -->|Yes| Role{"Expected non-root identity?"}
    Role -->|No| Review["Stop and check the selected role"]
    Role -->|Yes| Region{"Intended workload Region?"}
    Region -->|No| Config["Stop and check Region settings"]
    Region -->|Yes| Tab["Verify the browser account separately in step 5"]
```

### Diagnose before retrying

| Observation | Next safe move |
|---|---|
| Profile missing | Check local profile names and configuration paths. Never fall back silently to default. |
| Login expired | Renew using the same approved provider, then repeat the lookup. |
| Network or endpoint error | Check the Region, trusted endpoint settings and network. Keep certificate verification enabled. |
| Unexpected account or role | Stop. Review profile mapping and selected browser session, then check again. |
| Billing denied after a match | Record that visibility is unavailable. Check the account's Billing permissions with its owner. |

## 5. Inspect billing without creating resources

1. Open [Billing and Cost Management](https://console.aws.amazon.com/cost-management/) in the authorized personal session. Independently compare the browser's account with the target card. The CLI check cannot validate this tab.
2. Check the displayed plan and any available credit balance and expiry. For managed accounts, identify who sees the bill. If access is restricted, record unknown instead of zero.
3. Open **Bills**, select the current month and expand a service, then its Region if available. Record privately the period and whether the amount is estimated. An empty month is a valid observation. Do not create usage to populate the graph.
4. If **Cost Explorer** is already enabled, select month to date, daily granularity and group by service. Filter one service and group by Region. Compare the dates, cost metric and credit treatment before interpreting differences. First-time activation changes reporting settings, so skip this step if disabled.
5. Inspect existing budgets, their scopes, thresholds and recipients. A missing budget means you have no evidence of an alert for that scope.

See [Bills](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/getting-viewing-bill.html) and [Cost Explorer availability](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-enable.html).

## 6. Draft an alert and test your response on paper

Draft this without saving anything. The amounts are examples, not a spending recommendation.

1. In **Budgets**, choose **Create budget**, **Customize (advanced)** and **Cost budget**, or write the same fields on paper.
2. Choose a unique name, monthly recurring period and fixed example amount of USD 5. Use all services and Regions within the intended account scope. Check whether the billing view includes other accounts.
3. Choose a cost metric and review inclusions. For early warning about resource consumption, consider excluding credits where the configuration allows. For out-of-pocket estimates compare against the net amount on Bills.
4. Add an actual threshold at 50% and a forecasted threshold at 80% if available. Select a monitored private address for email. Skip actions. Forecasts may be unavailable with limited history.
5. Verify the summary shows the intended account, period, scope, amounts and recipient. **Cancel before saving** for this exercise. If you separately choose to create a real alert in your own account, review [pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/) and [AWS setup instructions](https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html) first. After saving, reopen it to verify the configuration. This does not test email delivery.

**Scenario** — Actual cost is $2.10, forecast is $4.30. Which threshold is exceeded? Only the $4 forecast threshold. If actual spend jumps to $6 before the next refresh, the email cannot cap the spend at $5. Investigate the cost driver, scope and usage period. Check current inventory before deciding what to stop.

## 7. Prove the lab is over

Use the invented rates from step 2. You stopped compute at hour two but found a volume at hour 24. The total has reached $0.72. If that volume remains another ten hours, add $0.20 for a total of $0.92. This is a simplified model, not an AWS quote.

Write a teardown plan for a future EC2 lab using this inventory.

| Item | What to verify before acting | Evidence to collect afterward |
|---|---|---|
| Instance | Exact lab ID, owner, role, Region and whether a controller will recreate it | Intended final state, no replacement |
| Volume | Whether data is disposable and delete-on-termination setting | Volume removed or retention justified with cost |
| Snapshot | Backup ownership and retention requirements | No unintended retained copies |
| Allocated address | Whether any other service depends on it | No unintended allocation remains |
| Billing | Usage type and time period | Later reports agree with the expected usage window |

No real infrastructure was created in this exercise. Do not delete pre-existing resources. Close the draft budget without saving and sign out of the browser if appropriate. For option B, use `aws logout --profile learning` to clear that login. For option A, be aware that [aws sso logout](https://docs.aws.amazon.com/cli/latest/reference/sso/logout.html) clears cached SSO sessions across profiles. Avoid disrupting other sessions on a shared workstation. Follow your approved sign-out process. Logging out never removes running resources.

## 8. Learner observations

Record sanitized results only. Leave live items as unperformed when practicing offline.

- Path taken and results of the five practice cases —
- How I established the expected account independently —
- Caller account and role match, mismatch or unperformed —
- Why the configured and requested Regions could differ —
- Billing visibility and reporting limitations —
- Alert threshold crossed in the scenario and my first response —
- What could still cost money after stopping compute —
- What I would verify before considering cleanup complete —
- Remaining question —
