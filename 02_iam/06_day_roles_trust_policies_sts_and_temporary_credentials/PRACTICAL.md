# Day 6 — Practical on tracing AssumeRole and temporary credentials

[Day 6 lesson](DOCS.md) · [IAM index](../README.md) · [Progress](../../PROGRESS.md)

## What we will learn through this practical

- Identify who passes a role, who assumes it and who calls the workload API.
- Read the source permission and target trust policy in opposite directions.
- Change one variable at a time and identify the first failing operation.
- Test the duration limit and distinguish credential expiration from successful renewal.

Use an approved learning account. Check your account in the AWS Management Console, then open **IAM → Policy simulator → Custom**. Use the JSON editor inside the simulator. Keep other drafts and boundaries out of the test unless a step explicitly calls for them. Choose the service and action, enter the complete resource ARN, run the simulation and expand the result to read its explanation.

These are fictional resources. The simulator evaluates permissions without executing the operation. Do not create or attach a policy, role or bucket. If you cannot access the simulator, use the decision tables as a walkthrough and leave the UI checks pending. [AWS simulator instructions](https://docs.aws.amazon.com/IAM/latest/UserGuide/policies_policy-simulator-how-to.html)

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
| RequestInspectionRole | ReleaseOperator permissions | Can the source role assume `devops-engg`? |
| TrustReleaseOperator | `devops-engg` trust policy | Does the target trust this source role? |
| InspectRelease42 | `devops-engg` permissions | Does the role grant the v42 object read? |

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

## 3. Inspect the role and separate the policies

1. Open **IAM → Roles** in a sandbox. Select an existing role you may inspect. The lesson names are fictional. If they do not exist, use the policies in [section 5](DOCS.md#5-when-an-explicit-assumerole-call-makes-sense) as your evidence. Do not create roles or change trust to match this example.
2. In the role summary find **Maximum session duration**. Under **Trust relationships**, identify the principal and action. Under **Permissions**, expand an attached policy and inspect its JSON. Record separately who can assume the role and what the session can do.
3. For a sandbox EC2 instance, look at **EC2 → Instances → select instance → Security → IAM role** if present. Follow the link and check whether the role trusts the EC2 service. If there is no instance, compare the service trust with the human role trust in the lesson.
4. Return to **IAM → Policy simulator → Custom**. Paste only the complete identity policy containing `InspectRelease42`. Choose S3 **GetObject** on `arn:aws:s3:::orders-production-deployments/releases/v42/orders-service.zip`. Run the simulation. Expect allow. Change only v42 to v41 and expect implicit deny.

This tests downstream read permission. A trust policy has a principal and belongs on a role. Do not paste it into the identity policy editor. Read [role trust](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_update-role-trust-policy.html) and [session settings](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_update-role-settings.html) without saving changes.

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

## 5. Trace the first failed operation

Open **CloudTrail → Event history** in the Region where an existing sandbox role assumption occurred. Clear the default read-only filter, choose **Event name** and search for `AssumeRole`. Pick an event you are permitted to inspect. Compare the source identity, requested role ARN, timestamp and any error code. A missing event is inconclusive. Do not assume a different role to generate evidence. [CloudTrail console instructions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events-console.html)

Use this worked comparison when you have no matching events. The six cases are independent.

| Change | Target session issued? | First outcome |
|---|---|---|
| Baseline | Yes | The v42 read is allowed |
| Source lacks the grant | No | Source cannot request this target |
| Target trusts another source | No | Target trust does not admit this caller |
| Request 7,200 seconds | No | Exceeds the one-hour role chaining limit |
| Read v41 | Yes | Target role lacks the read grant |
| Use the original credentials at minute 31 | Yes, earlier | The 30-minute credentials have expired |

A generic STS denial may require reviewing both sides. A successful role assumption does not establish that S3 authorized the later read.

## 6. Test duration and renewal on a timeline

In the lesson, the configured role maximum is four hours but this is a chained role session. For a new request, 899 seconds is below the minimum, 900 and 3,600 seconds fit, and 3,601 seconds exceeds the chain limit. At minute 16 the original 900-second credentials have expired.

For a 30-minute session issued at minute 0, draw expiration at minute 30. Draw a replacement issued at minute 25 and expiring at minute 55.

| Minute | Original usable? | Latest usable after one refresh? |
|---|---|---|
| 20 | Yes | Yes |
| 29 | Yes | Yes |
| 31 | No | Yes |
| 56 | No | No |

These are predicted outcomes. The simulator cannot issue, expire or renew credentials. A real refresh depends on the provider and source credentials.

## 7. Optional CLI profile review without running it

Find the INI block in the lesson. Trace the source profile, target role ARN, session name, duration and Region. Write the expected assumed-role ARN on paper. Compare with the fictional caller response in the lesson.

Explain why an existing cached session can let the caller check succeed even if a new assumption would now fail. A cached session is evidence about the credentials used for that request. It cannot prove that the next refresh will succeed.

## 8. Troubleshoot and clean up

If both reads are allowed, check whether another draft or a broader resource is included. If the expected event is missing, review Region, event name and time range. A web identity exchange uses a different event name from an ordinary role assumption.

Discard simulated policies and sign out. Keep private identifiers and all credential material out of the repository.

## 9. Learner observations

- My five policy owners —
- Why passing the role is different from assuming it —
- First failed step in each scenario —
- Why v41 fails for `devops-engg` but is available to the runtime —
- Why the original credential set failed after 31 minutes —
- What happens when renewal fails —
- A remaining question for Day 7 —
