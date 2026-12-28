# Day 1 — AWS as an API-driven platform: documentation

[Topic index](../README.md) · [Practical steps](PRACTICAL.md) · [Course progress](../../PROGRESS.md)

## What we will learn

- Understand AWS services, resources, actions, callers, and API endpoints.
- Trace an authenticated service request and distinguish authentication from authorization.
- Separate control-plane operations from application and data-plane behavior.
- Distinguish accepted changes, running capacity, and meaningful application readiness.
- Reason about timeouts, retries, idempotency, and operational responsibility.

## Day 1

**AWS as an API-driven platform**

**Teaching status:** Presented in this learning chat.  
**Practical status:** Not yet reported by the learner.  
**Study time:** About two hours, including discussion, the local exercise, and recall.  
**Prerequisites:** Basic familiarity with servers, HTTP, and an application deployment.

### Learning outcomes

By the end of this lesson, explain how a tool requests an AWS operation, distinguish a service from a resource, identify the caller and target of a request, separate management operations from workload behavior, and choose evidence that actually proves application readiness.

### Begin with the workload

Imagine a small orders application. A pipeline builds a release. Clients send HTTP requests. The application reads and writes its database.

Before selecting a service, list the requirements: execute code, receive traffic, persist data, control changes, detect problems, and recover. These requirements guide the architecture. Choosing a product name before identifying the requirement makes design decisions harder to justify.

Our examples are hypothetical teaching scenarios. They are not observations about your employer's infrastructure.

### Cloud computing changes how capacity is requested

AWS exposes infrastructure capabilities on demand, with usage-based charging. Instead of purchasing and installing the underlying equipment for each request, you provision capabilities through service interfaces. [AWS: Cloud computing](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/what-is-cloud-computing.html)

For a DevOps engineer, a central question is whether another person or pipeline can reproduce a change from explicit inputs. An API makes automation possible; it does not ensure that the automation has the correct identity, target, configuration, or verification.

### Service, resource, action, and endpoint

A service provides a capability; a resource is a particular object managed by a service. EC2 and S3 are service names; a particular instance and a particular bucket are resources. [AWS IAM: How IAM works](https://docs.aws.amazon.com/IAM/latest/UserGuide/intro-structure.html)

| Term | Meaning in the teaching example |
|---|---|
| Service | The capability being used, such as EC2. |
| Resource | The specific instance the application runs on. |
| Action | The operation requested, such as describing the instance. |
| Endpoint | The network destination accepting a service request. |
| Caller or principal | The identity associated with a request. |
| Workload | The application and supporting components delivering useful behavior. |

Suppose an engineer says “the instance is missing.” Ask which account and Region were inspected, which identity was used, and which resource identifier was expected. This does not prove the cause; it converts a vague symptom into a question that can be checked.

### Tools are clients of service interfaces

The AWS CLI exposes public service APIs through shell commands. A browser console, an SDK used by a program, and an infrastructure provider give you different ways of expressing operations; they do not remove the need for credentials, scope, and correct inputs. [AWS CLI introduction](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)

A useful conceptual flow is:

```mermaid
sequenceDiagram
    participant Op as Operator
    participant CLI as AWS CLI
    participant EC2 as EC2 endpoint
    Op->>CLI: Inspect a specific instance
    CLI->>CLI: Select credentials, Region and instance ID
    CLI->>EC2: Signed DescribeInstances request
    EC2->>EC2: Check identity, permissions and inputs
    alt Request succeeds
        EC2-->>CLI: Instance details
        CLI-->>Op: Report observed state
        Op->>Op: Verify the required application behavior
    else Request fails
        EC2-->>CLI: Error response
        CLI-->>Op: Investigate the failed request
    end
```

This diagram groups responsibilities. It does not specify a universal internal processing order or imply that every request passes through one central proxy.

Here is a read-only command example to study. The profile and instance ID are illustrative; running it requires a configured learning profile and a real accessible instance:

```bash
aws ec2 describe-instances \
  --profile learning \
  --region ap-south-1 \
  --instance-ids i-0123456789abcdef0
```

- `aws ec2` selects the service command group.
- `describe-instances` requests instance information.
- `--profile learning` selects a local named configuration; do not assume its name proves the effective AWS identity.
- `--region` chooses the regional target.
- `--instance-ids` narrows the requested resource.

The response describes instance information. It is not a test of an application's HTTP endpoint. [AWS CLI: describe-instances](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html)

We will configure and verify CLI identity in Day 3. Today's hands-on exercise runs locally.

### Authentication and authorization answer different questions

Authentication establishes who is associated with a request. Authorization decides whether the requested operation is permitted. Evaluate a request using its principal, action, resource, and relevant context. Successful authentication alone does not establish permission. Some service operations permit anonymous requests, so the details are operation-specific. [AWS IAM: Request components](https://docs.aws.amazon.com/IAM/latest/UserGuide/intro-structure.html)

Think separately about the pipeline's access to infrastructure, the application's access to AWS resources, and a customer's login to the application. Those are different access decisions. A successful customer login does not establish the application's database permissions.

For authenticated AWS API calls, request signing is another part of the client-service exchange. AWS SDKs and the CLI handle signing with resolved credentials. Signature Version 4 binds authentication information to request details; it is not a substitute for authorization. [AWS: Request signing](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html)

### Identifiers are different from credentials

An Amazon Resource Name, or ARN, identifies a resource. Its exact format depends on the resource type; some fields can be empty. Knowing an ARN does not grant access. [AWS: ARN reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html)

For example:

```text
arn:aws:iam::123456789012:role/learning-deploy-role
```

The example identifies an IAM role in an illustrative account. It is neither an access key nor a login session. When writing policies later, check the correct resource format rather than copying one ARN pattern into every service.

### Control plane and data plane

AWS separates most services into management operations, called the control plane, and the primary workload function, called the data plane. Creating a bucket is a management action; transferring its objects is workload activity. Describing a resource can also be a management action even though it is read-only. [AWS: Control and data planes](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/control-planes-and-data-planes.html)

| Example | What it concerns |
|---|---|
| Launching an instance | Creating capacity. |
| Describing instance configuration | Inspecting managed resource state. |
| Creating a bucket | Configuring a storage resource. |
| Retrieving an object | Using the storage service's primary function. |
| A client calling the orders application | Exercising the application's request path. |

**An API request is not automatically a control-plane operation.** Classify the function being performed, not whether a tool, HTTP request, or read-only operation is involved.

In our application design, draw the management path separately from user traffic:

```mermaid
flowchart LR
  P[Engineer or pipeline] --> M[AWS management APIs]
  M --> R[Configure application resources]
  U[Application client] --> L[Application entry point]
  L --> A[Orders application]
  A --> D[Application data]
```

This is an application-level diagram, not a claim that every arrow corresponds to a separate AWS service.

### What that separation means during an incident

Existing resources can continue doing useful work during an impairment of their management APIs. AWS discusses this resilience property as static stability. It also describes the tradeoff between pre-existing capacity and recovery that depends on provisioning more capacity during a failure. [AWS: Static stability](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/static-stability.html)

Consider this hypothetical observation: a release fails, but existing customer requests still work. An appropriate first hypothesis is that the failed change has not disrupted the running request path. Inspect the exact failed operation and actual request behavior before drawing a broader conclusion.

Conversely, successful resource inspection does not prove that clients can reach the application. In a diagnosis, ask what each observation actually establishes.

This separation helps investigation; it is not a guarantee that an application has no shared dependencies.

### Accepted change, running capacity, and application readiness

RunInstances requests EC2 instance creation using an image and other launch inputs. An instance then has its own lifecycle. [AWS: RunInstances](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_RunInstances.html)

An EC2 instance can be pending or running, among other states. Running-instance usage can be billed even while an application is idle or broken; a stopped instance can still have separately billed associated resources. [AWS: Instance lifecycle and billing](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)

For the hypothetical orders deployment, distinguish these claims:

```mermaid
flowchart TD
    API["Launch request accepted"] --> VM["Instance reaches running state"]
    VM --> OS["Operating system starts"]
    OS --> Init["Bootstrap installs the intended release"]
    Init --> App["Application process starts"]
    App --> Dep{"Required dependencies usable?"}
    Dep -->|No| Fix["Investigate the failing dependency"]
    Dep -->|Yes| Order{"Can a user submit an order?"}
    Order -->|No| Trace["Trace the failed operation"]
    Order -->|Yes| Ready["Order submission verified"]
```

This sequence is a teaching model, not an EC2 status list. Each stage needs evidence appropriate to the requirement.

For example, a working TCP connection establishes less than a successful authenticated HTTP operation. A static health response establishes less than a transaction that exercises the required dependency. Select a readiness check deliberately: an expensive or fragile check can itself create operational problems.

### A timeout leaves uncertainty

A mutating request can return before background work completes, and a timeout can leave the caller uncertain about the outcome. Retrying without understanding the operation can create unintended duplicates. EC2 documents operation-specific idempotency, including supported client-token behavior. [AWS: EC2 API idempotency](https://docs.aws.amazon.com/ec2/latest/devguide/ec2-api-idempotency.html)

In a pipeline, therefore, separate the request outcome from the resource outcome. Inspect evidence, preserve relevant request identifiers, and apply the documented retry behavior. Do not assume that a fresh retry is harmless or that one timeout proves nothing was created.

### Desired, observed, and useful state

These are general engineering distinctions:

- **Desired state:** what the deployment definition asks for.
- **Observed state:** what inspection currently reports.
- **Useful application state:** whether the behavior required by users works.

Suppose a learning design asks for two application instances. A resource listing reports two instances, but both have a configuration error. The observed count can agree with the desired count while the useful application behavior fails.

Later, infrastructure-as-code and container lessons will build on this distinction. For now, define what successful deployment means before choosing its success signal.

### Operational responsibility remains explicit

AWS manages underlying cloud infrastructure. Customer responsibilities depend on the service: with EC2 they include the guest OS and application, while with more abstracted services the provider manages more of the underlying platform. Customers still make data and access decisions. [AWS: Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)

For an incident, identify the component, the evidence, and who can act. In our example, a faulty application query needs application-level investigation; an overly broad permission needs configuration review. Neither is resolved by the fact that the application is hosted on AWS.

### Worked diagnosis cases

The following are hypothetical starting points, not proven root causes:

| Observation | Initial question | Useful evidence |
|---|---|---|
| A deployment request is denied | Which caller, operation, target, and conditions were involved? | Exact service error, effective identity, request ID, and applicable configuration. |
| Resource inspection succeeds but the application times out | Which part of the application request path fails? | Client error details and network, listener, process, and dependency observations. |
| A process is alive but a required endpoint fails | What did the process check actually establish? | The specific HTTP response, request logs, route configuration, and dependency behavior. |
| A creation request times out | What outcome is known and what remains uncertain? | Resource inspection and the documented idempotency and retry contract. |

Work from the observation toward a testable hypothesis. “Restart everything” changes the system before you know which fact explains the symptom.

### Practical work

curl normally does not treat an HTTP error response as a transfer failure. A 404 can accompany exit status 0; --fail makes HTTP error responses fail in the usual cases. [curl documentation](https://curl.se/docs/manpage.html#-f)

For a pipeline gate, define the required endpoint, response, and meaningful behavior. A command completing successfully is useful evidence only when its success condition matches the deployment requirement.

Follow [Day 1 practical steps](PRACTICAL.md#day-1). First draw a management path and an application path. Then use a small local HTTP server to observe a reachable process, a missing endpoint, and a working static endpoint.

The local exercise demonstrates evidence and request behavior. It does not emulate AWS, IAM, an actual application readiness probe, or a cloud deployment.

### Understanding questions

1. Give one AWS service and one particular resource managed by it.
2. What does a successful authentication establish, and what still needs authorization?
3. Why is a read-only operation not automatically a data-plane operation?
4. What can a successful resource-inspection command establish? What can it not establish?
5. Why can an existing application keep serving during a failed deployment?
6. A process is running but the required user operation fails. What evidence would you collect next?
7. A creation request times out. Why might immediate blind retries be unsafe?
8. What must your deployment's success condition prove for the application you operate?

Answer in your own words using an example from your work. Record the answers and your actual exercise observations in PRACTICAL.md.

**Next planned lesson:** Day 2 — Accounts, Regions, Availability Zones, and failure boundaries.

