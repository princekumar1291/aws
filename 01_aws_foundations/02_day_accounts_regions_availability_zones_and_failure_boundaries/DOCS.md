# Day 2 — Accounts, Regions, Availability Zones, and failure boundaries: documentation

[Topic index](../README.md) · [Practical steps](PRACTICAL.md) · [Course progress](../../PROGRESS.md)

## What we will learn

- Distinguish account ownership from Region and Availability Zone placement.
- Explain regional and zonal resource scope, including VPCs, subnets, instances, and volumes.
- Interpret AZ names and stable AZ IDs using current mapping rules.
- Identify shared dependencies in a multi-AZ application.
- Calculate surviving capacity and distinguish availability, durability, and recovery.

## Day 2

**Accounts, Regions, Availability Zones, and failure boundaries**

**Teaching status:** Presented in this learning chat.  
**Learner practical status:** Not reported.  
**Prerequisite:** Day 1's distinction between management operations and application behavior.  
**Time:** About two hours including diagramming, capacity arithmetic, and discussion.

### What to learn

Distinguish logical ownership from physical placement. Explain which failures account, Region, and Availability Zone separation address. Place common resource types correctly, find shared dependencies in a multi-AZ design, and calculate whether surviving capacity can handle the workload.

### Three boundaries answer different questions

| Boundary | Main question | What it does not establish by itself |
|---|---|---|
| Account | Who owns and administers the resources and access? | Independent physical placement or an operationally independent workload. |
| Region | Which geographic service deployment holds these regional resources? | That the application has replicas, data, or a usable recovery environment elsewhere. |
| Availability Zone (AZ) | Which isolated location within a Region holds the zonal components? | That the application's full dependency path survives losing another location. |

Think of these as different dimensions. A production and sandbox account can use the same physical AZ. One account can operate across several Regions. Several application copies can be in different AZs yet share a failing database.

These are architecture observations; they do not claim that any particular company environment is configured this way.

### Accounts: resource ownership, access, and costs

An AWS account provides a resource and access-management boundary and a basis for billing. Access between accounts requires appropriate explicit authorization; it is not implicitly granted because the same company owns both. [AWS: What is an account?](https://docs.aws.amazon.com/accounts/latest/reference/accounts-welcome.html)

An account ID is a 12-digit identifier. It identifies the account, not a particular engineer, IAM role, or terminal profile. [AWS account identifiers](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-identifiers.html)

In this hypothetical design:

```text
Sandbox account:    111111111111
Production account: 222222222222

Several engineers and application roles can exist within each account.
```

Both values are illustrative. A label such as prod or an engineer's login email is not a substitute for checking the effective account and identity.

Using separate accounts can support different production and non-production controls, ownership, cost allocation, and containment of mistakes. Quotas and request limits also have service-specific account and regional scopes; inspect the relevant limit rather than assuming all limits are identical. [AWS: Benefits of multiple accounts](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/benefits-of-using-multiple-aws-accounts.html)

**Design inference:** separation is weakened if one pipeline identity can alter everything or if environments still share essential runtime dependencies. Account separation does not turn a publicly reachable endpoint into a private one, nor does it remove the need for correct permissions.

### Regions: deployment location and regional scope

A Region is a geographic area containing multiple AZs. Most AWS services support Region-specific resources, and regional resources do not automatically appear in another Region. [AWS Regions and AZs](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html)

Two example codes are:

| Code | Region name |
|---|---|
| ap-south-1 | Asia Pacific (Mumbai) |
| ap-south-2 | Asia Pacific (Hyderabad) |

Choose a Region using user latency, organizational data-location requirements, required feature availability, cost, and recovery needs. Some Regions require account opt-in; the current Region listing documents these differences. [AWS Region reference](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html)

Changing the console's regional view changes what you inspect; it does not move an existing instance. If a resource seems missing, check the caller account and the selected Region before assuming deletion.

For regional recovery, creating an application copy is only one part of the problem. Determine how data, configuration, keys, secrets, networking, artifacts, and traffic reach the recovery environment. Regional separation does not create these dependencies automatically. [AWS: Region isolation](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/regions.html)

### AZs: physical isolation inside a Region

An AZ consists of one or more discrete data centers. AWS designs AZs with separate infrastructure and redundant interconnection to reduce correlated physical failures. An AZ is not simply another rack or another instance. [AWS: Availability Zone isolation](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/availability-zones.html)

Three replicas in one AZ provide a different failure profile from replicas in different AZs. The first can help with individual process or instance failures; loss of their common AZ can still remove all three.

Distinguish the fault you intend to tolerate from the number of copies you deploy.

### The hierarchy is a view of your resources

```mermaid
flowchart TD
    Acct["Production account"] --> IAM["Account IAM identities"]
    Acct --> Mumbai["ap-south-1"]
    Acct -.-> Other["ap-south-2 if provisioned"]
    Mumbai --> VPC["Regional VPC"]
    VPC --> A["Subnet A in AZ A"]
    VPC --> B["Subnet B in AZ B"]
    A --> AppA["Application instance A"]
    B --> AppB["Application instance B"]
```

This is a logical resource-placement diagram. Your account does not own the physical Region, and different accounts use the same underlying AWS geographic infrastructure.

AWS also has global services whose resource scope and control/data plane placement differ from regional services. IAM is global within an AWS partition, so a global label does not mean a separate identity set in every Region or unrestricted permissions everywhere. [AWS: Global service scope](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/global-services.html)

We use the normal commercial AWS context in today's examples. Detailed partition and service-specific recovery behavior can be examined when needed.

### Scope belongs to the particular resource or feature

| Resource or feature | Scope to remember | Operational consequence |
|---|---|---|
| VPC | Regional | One VPC can have subnets in several AZs in that Region. |
| Subnet | One AZ | A subnet cannot span two AZs. |
| EC2 instance placed in a subnet | One AZ | Its subnet placement determines that instance's AZ. |
| EBS volume | One AZ | A volume attaches to instances in its own AZ. |
| General-purpose S3 bucket | One Region | Its Region and the redundancy behavior of the objects' storage classes are separate facts. |
| IAM identity | Global within the partition | Regional application placement does not create separate IAM identities automatically. |

A VPC spans the AZs in its Region, while each subnet remains entirely in one AZ. [VPC scope](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-subnet-basics.html), [subnet scope](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)

EBS attachment requires the instance and volume to be in the same AZ. Calling EBS through a regional API does not make an individual volume attachable across all AZs. [EBS attachment requirements](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-attaching-volume.html)

A general-purpose S3 bucket is created in a Region. [S3 bucket overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingBucket.html) S3 Standard stores data across multiple AZs; One Zone-IA uses one AZ. Do not infer every object's redundancy from the service name alone. [S3 data protection](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.html)

### AZ names and AZ IDs

An AZ name looks like us-east-1a; an AZ ID looks like use1-az1. AZ IDs consistently identify the same physical AZ across accounts.

Current AWS documentation describes account-specific name mappings for accounts created before November 2025 in certain Regions. Newer accounts and other Regions use uniform mappings. Therefore, neither “AZ letters always differ by account” nor “the same letter always proves the same placement” is a safe universal rule. Use AZ IDs for cross-account coordination. [AWS: AZ IDs and mapping rules](https://docs.aws.amazon.com/global-infrastructure/latest/regions/az-ids.html)

### Inspect a complete dependency path

Consider this intentionally incomplete architecture:

```mermaid
flowchart TD
    LB["Regional load balancer"]
    subgraph A["Availability Zone A"]
        AppA["App A"]
        DB[("Single-AZ database")]
    end
    subgraph B["Availability Zone B"]
        AppB["App B"]
    end
    LB --> AppA
    LB --> AppB
    AppA -->|Orders| DB
    AppB -->|Orders| DB
```

The application tier has two AZ placements. The database remains a shared zonal dependency in this example.

If AZ A is lost, App B may survive physically but still fail the operation that needs the database. If AZ B is lost, App A and the database remain, but the surviving application capacity still needs to support traffic.

An Application Load Balancer is configured with subnets in multiple AZs. This does not supply missing database resilience or application capacity. [ALB subnet requirements](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html)

To improve the example, examine database availability configuration as well as application placement. RDS offers different Multi-AZ deployment models; their failover and read-serving behavior differ. Select the actual mode and test application recovery rather than assuming one standby pattern describes every RDS deployment. [RDS Multi-AZ modes](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

For every essential dependency, ask:

1. Does a usable alternative survive the stated fault?
2. Can the surviving application reach and authenticate to it?
3. How is failure detected and traffic redirected?
4. What timeouts, retries, reconnections, or promotion steps occur?
5. Is surviving capacity sufficient?
6. What state could be lost or inconsistent?

These are design questions, not promises that every AWS service fails over identically.

### Replica count is not a capacity plan

Use a deliberately simplified capacity model. Assume each AZ can independently sustain C requests per second, there are N equivalent AZs, and peak load is L.

Normal capacity is N times C. After losing one AZ it is (N minus 1) times C. To support unchanged load without provisioning more capacity:

```text
(N - 1) × C >= L
```

For a peak of 800 requests per second:

| Layout | Normal capacity | After losing one AZ | Capacity conclusion |
|---|---|---|---|
| 2 AZs, 500 requests/s each | 1,000 | 500 | Insufficient |
| 2 AZs, 1,000 requests/s each | 2,000 | 1,000 | Sufficient in this model |
| 3 AZs, 500 requests/s each | 1,500 | 1,000 | Sufficient in this model |

For equivalent AZ capacity, surviving one-AZ loss implies normal utilization no greater than (N-1)/N of total maximum capacity in this idealized model. For two AZs this is 50%; it is not a universal production utilization target.

Real sizing also needs tested headroom for failover overhead, bursts, warm-up, connection limits, and downstream bottlenecks. Autoscaling is a recovery mechanism with dependencies and delay, not evidence that extra ready capacity already exists.

### Different failure scenarios cross different boundaries

The following outcomes are conditional reasoning for the example, not real incident results:

| Scenario | What separation helps with it? | Remaining question |
|---|---|---|
| One application process fails | Another healthy instance or process | Does routing remove the failed target and is application state recoverable? |
| One AZ becomes unavailable | Independent components in another AZ | Do data, credentials, network paths, and capacity survive? |
| A regional dependency is unavailable | An appropriately prepared environment elsewhere | Are data, configuration, and traffic recovery actually usable? |
| A broad identity change removes access | Separation of access and change authority | Does the other environment rely on the same changed identity or policy? |
| A bad release reaches every copy | Controlled rollout, validation, and rollback | Were all supposedly redundant copies changed together? |
| Valid but unwanted data writes spread | Recovery points and protection from logical mistakes | Is there a usable earlier version or restore path? |

A replica designed to preserve current data does not by itself prove recoverability from a logical mistake.

### Availability, durability, and recovery

Use three questions:

- **Availability:** can the required operation be completed when needed?
- **Durability:** is the stored information retained?
- **Recovery:** can useful operation and required data be restored within the required time?

They are related but different. In a hypothetical incident, preserved data can be temporarily unreachable. A running application can serve incorrect data. Fast recovery can require permissions and artifacts that were never tested.

Multi-AZ, multi-Region, and multi-account designs target different failure dimensions. None substitutes for understanding and testing the end-to-end dependency path.

### Production diagnosis: a missing resource

Before declaring a resource deleted, establish:

```mermaid
flowchart TD
    Caller{"Expected caller and account?"}
    Caller -->|No| Identity["Check profile and role"]
    Caller -->|Yes| Region{"Expected Region?"}
    Region -->|No| Target["Check deployment Region"]
    Region -->|Yes| ID["Confirm resource type and ID"]
    ID --> Result{"What did the API return?"}
    Result -->|Denied| Access["Inspect permissions"]
    Result -->|Empty| Scope["Check filters, scope and deployment history"]
    Result -->|Found| Observe["Verify the resource state"]
```

An empty regional listing does not prove the resource never existed anywhere. Equally, a correct account does not prove the Region or resource filter is correct.

The optional practical shows get-caller-identity and zone/subnet inspection. Identity output is not a list of where an application has been deployed.

### Today's practical and recall

Follow [Day 2 practical steps](PRACTICAL.md#day-2). Draw the flawed two-AZ design, calculate surviving capacity, and improve one failure scenario at a time. Optional read-only CLI steps are available if you already have a configured learning profile; otherwise continue with the tabletop exercise and configure access in Day 3.

Answer these questions in your own words:

1. How is an AWS account different from an IAM user or role?
2. Can one account use multiple Regions, and can two accounts use the same physical AZ?
3. Why does changing the console Region not relocate an instance?
4. Why can one VPC span several AZs while one subnet cannot?
5. Why can two application instances in different AZs both become unusable when a shared database fails?
6. With 800 requests/s and 500 requests/s capacity in each of two AZs, what happens after losing one AZ?
7. What should you compare when coordinating AZ placement across accounts?
8. Why is multi-Region placement insufficient evidence of recovery from a bad release or logical data mistake?

**Next planned lesson:** Day 3 — Learning account, CLI identity, and cost visibility.
