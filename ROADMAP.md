# AWS roadmap — detailed learning with a flexible six-month horizon

This plan is tailored to a DevOps engineer with 1.5 years of experience. Understanding and practical ability take priority over finishing quickly. Six months is a planning horizon, not a deadline.

## Pace and learning loop

The current outline has 90 learning units. Expand it when a topic needs more explanation, guided practice, troubleshooting, prerequisite work, or revision. Do not compress learning into the original three-month schedule or turn the outline count into a completion requirement.

No fixed weekly-hours commitment has been provided. A numbered day is a learning unit that may take several sessions. Revisit prior concepts through recall and scenarios, and track presentation, practice, and demonstrated understanding separately.

For each topic, explain the mechanism, trace a worked example, practice it, investigate a relevant failure, verify the outcome, and discuss tradeoffs. All selected concepts receive detailed teaching. Project and assessment units provide integration and evidence.

## Indicative six-month progression

These periods are planning guides and may move as understanding and practical work develop. The topic sequence below remains the baseline; additional units can be inserted before unstarted lessons when needed.

| Approximate period | Focus | Evidence to work toward |
|---|---|---|
| Month 1 | Foundations, identity, permissions, and networking | Explain request and traffic paths, reason about access decisions, and diagnose basic failures. |
| Month 2 | Compute, storage, load balancing, scaling, DNS, and TLS | Build and explain application infrastructure, persistence, routing, and failure behavior. |
| Month 3 | Managed data services and container foundations | Justify data-service choices, investigate operational problems, and deliver reproducible artifacts and containers. |
| Month 4 | Kubernetes on AWS, serverless, messaging, and event-driven behavior | Trace workloads, identity, networking, retries, and failure recovery across service boundaries. |
| Month 5 | Infrastructure as code, delivery, observability, encryption, secrets, and operations | Review changes, release and roll back applications, and investigate issues using evidence. |
| Month 6 and additional time if needed | Governance, security operations, recovery, cost, project, and revision | Demonstrate a system, explain tradeoffs, investigate failures, restore data, and close learning gaps. |

A tabletop design is useful learning, but it is not evidence of an actual deployment or recovery. Record practical results honestly.

## Folder lifecycle

Create each numbered topic folder only when it starts, with a README.md index listing day names and subjects. Create each NN_day_topic_name subfolder only when that learning unit starts, containing DOCS.md and PRACTICAL.md with clear learning headings and full detail.

Preserve all started lesson numbers, folder names, content, and observations. Future slots are provisional: if added depth changes the sequence, renumber only unstarted units and synchronize the curriculum, roadmap, topic index, and progress. Do not create future directories in advance.

## Concept sequence

| Current outline slots | Concept | Folder created when topic starts | Learning mode | Planned outcome |
|---|---|---|---|---|
| 1–3 | AWS foundations | `01_aws_foundations` | Detailed | Understand AWS as an API-driven platform and reason about scope, ownership, and failure. |
| 4–9 | IAM and STS | `02_iam` | Detailed | Reason about who can do what, on which resource, under which conditions, and diagnose denied requests. |
| 10–16 | VPC networking | `03_vpc` | Detailed | Trace traffic through AWS networks and systematically explain reachability and isolation. |
| 17–20 | EC2 | `04_ec2` | Detailed | Operate virtual machines as reproducible application capacity with secure access and useful diagnostics. |
| 21–22 | EBS | `05_ebs` | Detailed | Understand block storage persistence, performance, snapshots, and recovery. |
| 23–26 | S3 | `06_s3` | Detailed | Use object storage securely and reason about API behavior, durability, access, and lifecycle. |
| 27–28 | Elastic Load Balancing | `07_elb` | Detailed | Understand load-balancer routing and use health and request evidence to diagnose failures. |
| 29–30 | EC2 Auto Scaling | `08_auto_scaling` | Detailed | Scale and replace compute using signals, launch definitions, and controlled rollouts. |
| 31–32 | Route 53 | `09_route53` | Detailed | Understand authoritative DNS, caching, routing policies, and service discovery. |
| 33 | AWS Certificate Manager | `10_acm` | Detailed | Understand certificate issuance, validation, renewal, and attachment to AWS endpoints. |
| 34 | CloudFront | `11_cloudfront` | Detailed | Reason about edge caching, origin access, cache keys, and content freshness. |
| 35 | EFS | `12_efs` | Detailed | Understand shared file storage and compare it with block and object storage. |
| 36–38 | RDS and Aurora | `13_rds` | Detailed | Operate managed relational databases with informed connectivity, availability, and recovery choices. |
| 39–40 | DynamoDB | `14_dynamodb` | Detailed | Understand access-pattern-driven NoSQL design and its operational implications. |
| 41 | ElastiCache | `15_elasticache` | Detailed | Reason about application caching, eviction, availability, and database protection. |
| 42 | ECR | `16_ecr` | Detailed | Manage container artifacts and understand secure, reproducible image delivery. |
| 43–44 | ECS and Fargate | `17_ecs` | Detailed | Understand AWS-native container scheduling and compare its operational model with EKS. |
| 45–49 | EKS | `18_eks` | Detailed | Operate Kubernetes on AWS with an understanding of identity, networking, storage, and responsibility. |
| 50–51 | Lambda | `19_lambda` | Detailed | Understand event-driven compute, concurrency, retry behavior, and runtime operations. |
| 52 | API Gateway | `20_api_gateway` | Detailed | Understand managed API endpoints and the boundaries between gateway and backend behavior. |
| 53 | SQS | `21_sqs` | Detailed | Reason about durable queues, delivery semantics, retries, and consumer capacity. |
| 54 | SNS | `22_sns` | Detailed | Understand publish-subscribe delivery and fan-out designs. |
| 55 | EventBridge | `23_eventbridge` | Detailed | Understand event routing and scheduled automation with failure-aware consumers. |
| 56–59 | Terraform on AWS | `24_terraform` | Detailed | Build repeatable AWS infrastructure and manage state, changes, drift, and recovery. |
| 60 | CloudFormation | `25_cloudformation` | Detailed | Understand AWS-native declarative provisioning and its operational lifecycle. |
| 61–63 | CI/CD on AWS | `26_ci_cd` | Detailed | Build a secure path from a source change to a verified, reversible deployment. |
| 64–66 | CloudWatch and application observability | `27_cloudwatch` | Detailed | Use metrics, logs, traces, and alarms to answer operational questions. |
| 67 | CloudTrail | `28_cloudtrail` | Detailed | Investigate AWS API activity and distinguish audit evidence from application telemetry. |
| 68 | AWS Config | `29_aws_config` | Detailed | Understand resource configuration history, evaluation, and drift-related investigations. |
| 69–70 | KMS | `30_kms` | Detailed | Understand encryption key use, authorization, auditability, and recovery consequences. |
| 71 | Secrets Manager and Parameter Store | `31_secrets_manager` | Detailed | Deliver configuration and secrets with clear access, rotation, and application behavior. |
| 72 | Systems Manager | `32_systems_manager` | Detailed | Operate compute through managed access, inventory, commands, and maintenance workflows. |
| 73–74 | Organizations and multi-account governance | `33_organizations` | Detailed | Use account boundaries and organization controls to separate responsibilities and reduce blast radius. |
| 75–76 | AWS security operations | `34_security_services` | Detailed | Connect threat findings and preventive controls to concrete remediation decisions. |
| 77–79 | Backups and disaster recovery | `35_backup_disaster_recovery` | Detailed | Turn business recovery requirements into tested architecture and restore procedures. |
| 80 | Cost visibility and optimization | `36_cost_optimization` | Detailed | Explain cost by workload and optimize without hiding reliability or security tradeoffs. |
| 81–87 | Integrated DevOps capstone | `37_capstone` | Project | Build and explain a production-style learning system with reproducible infrastructure and operational evidence. |
| 88–90 | Revision and practical assessment | `38_review` | Assessment | Check retained understanding through explanation, diagnosis, and an end-to-end practical review. |

## Current 90-unit outline — expandable

| Day | Concept | Lesson | Practice or evidence |
|---|---|---|---|
| 1 | AWS foundations | AWS as an API-driven platform | Draw the path from a deployment request to a running application; separate administration from application traffic. |
| 2 | AWS foundations | Accounts, Regions, Availability Zones, and failure boundaries | Design a two-AZ deployment on paper and identify what still fails when a dependency is shared. |
| 3 | AWS foundations | Learning account, CLI identity, and cost visibility | Prepare a learning-account checklist, verify identity if access is available, and document a cost and cleanup plan. |
| 4 | IAM and STS | Principals, identities, authentication, and federation | Map a human login, a CI job, and an EC2 workload to appropriate identities and credentials. |
| 5 | IAM and STS | Policy JSON and the basics of policy evaluation | Write narrowly scoped policy examples and evaluate allow, implicit deny, and explicit deny cases. |
| 6 | IAM and STS | Roles, trust policies, STS, and temporary credentials | Trace an AssumeRole request from the caller through trust to the resulting role session. |
| 7 | IAM and STS | Resource policies, permission boundaries, and organization policies | Work through permission scenarios without assuming every policy combines in the same way. |
| 8 | IAM and STS | Cross-account access, OIDC, conditions, and least privilege | Design a CI-to-AWS role with constrained trust and separate environment permissions. |
| 9 | IAM and STS | IAM troubleshooting and an integrated access lab | Diagnose denied calls using the caller, action, resource, context, and relevant policy layers. |
| 10 | VPC networking | CIDR, IP addressing, VPCs, and subnets | Plan non-overlapping address ranges and explain subnet capacity and AZ placement. |
| 11 | VPC networking | Route tables, internet gateways, and public versus private subnets | Trace inbound and outbound paths and identify the conditions needed for internet reachability. |
| 12 | VPC networking | Security groups, network ACLs, and connection tracking | Debug a TCP request and its return traffic against both filtering layers. |
| 13 | VPC networking | Outbound connectivity, NAT, and VPC endpoints | Compare egress and private service-access designs, including dependency and cost implications. |
| 14 | VPC networking | VPC DNS, resolvers, private hosted zones, and hybrid resolution | Trace an application hostname lookup and distinguish DNS failure from routing failure. |
| 15 | VPC networking | VPC Flow Logs and a reachability troubleshooting method | Investigate controlled failures using packet direction, routes, filters, DNS, and flow evidence. |
| 16 | VPC networking | Peering, Transit Gateway, VPN, and a multi-AZ network design | Compare connectivity patterns and produce a network diagram with explicit traffic paths. |
| 17 | EC2 | Instance families, AMIs, CPU architecture, and capacity | Choose compute for example workloads and explain compatibility and capacity constraints. |
| 18 | EC2 | Instance lifecycle, bootstrapping, user data, and instance metadata | Trace a failed bootstrap from launch through operating-system and application startup. |
| 19 | EC2 | Instance roles, IMDS, network interfaces, and access | Explain how a workload obtains credentials and how operators access and inspect it. |
| 20 | EC2 | EC2 operations, status checks, recovery, and purchasing choices | Diagnose a failing instance and compare replacement, recovery, and capacity-purchase decisions. |
| 21 | EBS | Volumes, filesystems, IOPS, throughput, and latency | Trace an application's I/O path and identify whether capacity, IOPS, throughput, or the filesystem is limiting it. |
| 22 | EBS | Snapshots, encryption, resizing, and restore workflows | Write and, when practical, exercise a recoverable volume-expansion and restore procedure. |
| 23 | S3 | Buckets, keys, objects, APIs, consistency, and storage semantics | Model a backup and artifact layout and distinguish object operations from filesystem operations. |
| 24 | S3 | Access control, bucket policies, ownership, and encryption | Diagnose bucket-versus-object access and encrypted-object access with example policies. |
| 25 | S3 | Versioning, lifecycle, storage classes, and replication | Design retention and recovery for accidental overwrite, deletion, and regional disruption. |
| 26 | S3 | Events, multipart transfers, presigned access, and troubleshooting | Trace an upload or download failure and design an artifact-delivery workflow. |
| 27 | Elastic Load Balancing | ALB, NLB, listeners, target groups, and health checks | Choose a load-balancer type and draw the request and health-check paths. |
| 28 | Elastic Load Balancing | TLS, routing rules, connection behavior, and 4xx/5xx diagnosis | Investigate unhealthy targets and separate client, load-balancer, and application errors. |
| 29 | EC2 Auto Scaling | Launch templates, groups, scaling policies, and capacity | Create a capacity plan that connects workload signals to safe scaling decisions. |
| 30 | EC2 Auto Scaling | Health replacement, lifecycle hooks, instance refresh, and failure testing | Plan a rolling replacement and diagnose why capacity does not become healthy. |
| 31 | Route 53 | Delegation, hosted zones, records, aliases, and DNS caching | Trace a lookup from a client resolver to authoritative DNS and explain cached answers. |
| 32 | Route 53 | Routing policies, health checks, private DNS, and failover | Design and critique DNS-based failover with realistic client-caching behavior. |
| 33 | AWS Certificate Manager | TLS certificate lifecycle, validation, regional scope, and renewal | Draw the browser-to-endpoint trust path and diagnose a validation or certificate mismatch. |
| 34 | CloudFront | Distributions, cache behavior, origins, invalidation, and access | Design static-content delivery and diagnose a stale response or origin access failure. |
| 35 | EFS | NFS, mount targets, access points, permissions, and performance | Choose storage for shared application files and trace a failed mount or denied file operation. |
| 36 | RDS and Aurora | Managed database architecture, endpoints, subnets, and connectivity | Trace an application connection and distinguish network, authentication, and database errors. |
| 37 | RDS and Aurora | High availability, replicas, failover, and connection management | Compare availability and read-scaling designs and plan application behavior during failover. |
| 38 | RDS and Aurora | Backups, recovery, upgrades, performance, and operational diagnosis | Build a restore procedure and investigate latency using connections, locks, I/O, and workload evidence. |
| 39 | DynamoDB | Keys, access patterns, indexes, partitions, and consistency | Design keys for concrete queries and explain what a query or scan will read. |
| 40 | DynamoDB | Capacity, throttling, hot keys, streams, and recovery | Diagnose uneven traffic and compare changes to keys, capacity, or application behavior. |
| 41 | ElastiCache | Cache patterns, TTLs, eviction, failover, and cache failure | Design a cache-aside flow and handle stale data, misses, stampedes, and cache unavailability. |
| 42 | ECR | Repositories, image digests, authentication, scanning, and retention | Trace an image push and pull, distinguish tags from digests, and design retention. |
| 43 | ECS and Fargate | Clusters, task definitions, services, launch options, and IAM roles | Draw the lifecycle of a container task and distinguish execution and application permissions. |
| 44 | ECS and Fargate | Networking, deployment, scaling, logging, and failed-task diagnosis | Investigate a task that cannot pull an image, start, or pass load-balancer health checks. |
| 45 | EKS | EKS architecture, Kubernetes prerequisites, and operational responsibility | Map API server, nodes, pods, controllers, and AWS integrations; review Kubernetes gaps first. |
| 46 | EKS | Cluster access and workload access to AWS | Separate Kubernetes API authorization from pod access to AWS services and design both paths. |
| 47 | EKS | VPC CNI, pod addresses, DNS, Services, and ingress | Trace traffic into and out of a pod and diagnose DNS, address exhaustion, and routing issues. |
| 48 | EKS | Nodes, scheduling, autoscaling, storage, and disruption | Diagnose a pending pod and design capacity, persistent storage, and voluntary-disruption behavior. |
| 49 | EKS | Add-ons, upgrades, observability, and a cluster incident exercise | Plan an upgrade and work through a failure spanning Kubernetes and AWS infrastructure. |
| 50 | Lambda | Invocation models, execution environments, concurrency, and IAM | Trace an invocation and explain permissions, startup behavior, and concurrency pressure. |
| 51 | Lambda | Retries, idempotency, destinations, networking, and diagnosis | Design duplicate-safe processing and investigate errors, timeouts, and downstream overload. |
| 52 | API Gateway | API types, integrations, authentication, throttling, and access logs | Trace a request through authorization and integration and diagnose an API failure. |
| 53 | SQS | Queue types, visibility, acknowledgments, dead-letter queues, and idempotency | Design a resilient worker and diagnose a growing backlog or repeatedly processed message. |
| 54 | SNS | Topics, subscriptions, filtering, delivery, and fan-out | Design delivery to multiple consumers and distinguish topic delivery from consumer processing. |
| 55 | EventBridge | Event buses, rules, patterns, targets, schedules, and failure handling | Trace an event from producer to target and design observable handling for failed delivery. |
| 56 | Terraform on AWS | Providers, resources, dependencies, plans, and state | Explain how configuration, provider APIs, and state interact during a change. |
| 57 | Terraform on AWS | Remote state, locking, sensitive values, and environment separation | Design a state layout with controlled access and concurrency. |
| 58 | Terraform on AWS | Modules, composition, imports, drift, and lifecycle decisions | Build a small reusable network-and-service module and reconcile an externally changed resource. |
| 59 | Terraform on AWS | Infrastructure change review, recovery, and practical integration | Produce a reviewable plan, diagnose a failed change, and document cleanup and recovery. |
| 60 | CloudFormation | Templates, stacks, change sets, drift, rollback, and CDK context | Compare deployment workflows and diagnose a failed stack update using events and dependencies. |
| 61 | CI/CD on AWS | Build pipelines, artifacts, environment roles, and AWS integrations | Map an existing Jenkins or GitHub Actions pipeline to short-lived AWS access and immutable artifacts. |
| 62 | CI/CD on AWS | Rolling, blue-green, canary, health gates, and database compatibility | Select a deployment strategy and define what evidence permits promotion or triggers rollback. |
| 63 | CI/CD on AWS | Pipeline implementation, rollback, and failure diagnosis | Build or design a pipeline that can recover from a bad artifact, denied permission, or unhealthy release. |
| 64 | CloudWatch and application observability | Metrics, dimensions, statistics, percentiles, and alarms | Choose indicators for availability, latency, saturation, and errors and define useful alarm behavior. |
| 65 | CloudWatch and application observability | Logs, queries, retention, correlation, and collection | Investigate a request across application and infrastructure logs with a stated hypothesis. |
| 66 | CloudWatch and application observability | Dashboards, SLO thinking, tracing, and incident investigation | Create an operational view and investigate a simulated latency or availability regression. |
| 67 | CloudTrail | Events, trails, coverage, identity attribution, and change investigation | Reconstruct a configuration change and identify what evidence is or is not being collected. |
| 68 | AWS Config | Recording, configuration timelines, rules, and remediation design | Correlate a resource change with a compliance finding and design controlled remediation. |
| 69 | KMS | Symmetric keys, envelope encryption, and service integrations | Draw the relationship between data, data keys, key-encryption keys, and service requests. |
| 70 | KMS | Key policies, IAM, grants, rotation, and denied-decryption diagnosis | Work through access scenarios and explain the consequences of disabling or deleting a key. |
| 71 | Secrets Manager and Parameter Store | Secret storage, retrieval, caching, rotation, and configuration | Design secret delivery and diagnose access denial, stale credentials, and failed rotation. |
| 72 | Systems Manager | Session Manager, managed nodes, Run Command, and maintenance | Trace managed-node connectivity and design auditable access and an operational runbook. |
| 73 | Organizations and multi-account governance | Organizations, organizational units, accounts, and SCPs | Design dev, production, security, and logging account boundaries and evaluate example SCP effects. |
| 74 | Organizations and multi-account governance | Identity Center, delegated administration, and landing-zone patterns | Map human access and centralized operations across a small organization. |
| 75 | AWS security operations | GuardDuty, Inspector, and Security Hub in an investigation | Triage example findings, identify evidence, and choose containment and remediation actions. |
| 76 | AWS security operations | WAF, Shield, exposure review, and practical security response | Trace abusive traffic and design application and edge controls with observable outcomes. |
| 77 | Backups and disaster recovery | RPO, RTO, backup policy, retention, and failure scenarios | Translate example business needs into measurable recovery requirements. |
| 78 | Backups and disaster recovery | Recovery patterns, cross-account and cross-Region dependencies | Compare recovery designs and inventory identity, key, artifact, data, and DNS dependencies. |
| 79 | Backups and disaster recovery | Restore drills, failover, failback, and recovery evidence | Conduct a tabletop or lab restore and record achieved recovery times and missing dependencies. |
| 80 | Cost visibility and optimization | Cost allocation, usage analysis, commitments, and architecture tradeoffs | Estimate a learning workload, find its main cost drivers, and compare justified changes. |
| 81 | Integrated DevOps capstone | Requirements, architecture, threat assumptions, and cost plan | Write requirements, select EC2 or ECS or EKS, and justify the smallest suitable architecture. |
| 82 | Integrated DevOps capstone | Infrastructure, network, identities, and state | Provision or fully specify the network and runtime with reviewed infrastructure code. |
| 83 | Integrated DevOps capstone | Application, artifact, data, and secret delivery | Connect an immutable application artifact to data and secrets with scoped access. |
| 84 | Integrated DevOps capstone | Delivery pipeline, health validation, and rollback | Automate a release and demonstrate a failed release returning to a known-good state. |
| 85 | Integrated DevOps capstone | Observability, alerting, and incident runbooks | Create actionable signals and write a runbook tied to observed failure symptoms. |
| 86 | Integrated DevOps capstone | Controlled failures, backup restore, and recovery evidence | Demonstrate a dependency failure or replacement and a verified data restore. |
| 87 | Integrated DevOps capstone | Security and cost review, cleanup, and architecture walkthrough | Deliver an evidence-based walkthrough, address findings, and remove billed learning resources. |
| 88 | Revision and practical assessment | Identity, networking, compute, and storage assessment | Solve unseen access and reachability cases and identify weak concepts. |
| 89 | Revision and practical assessment | Containers, delivery, observability, security, and recovery assessment | Explain architecture choices and investigate a multi-service failure. |
| 90 | Revision and practical assessment | Final practical assessment and continued-learning plan | Rebuild or explain the system without a tutorial and record targeted follow-up topics. |

## Practical milestones — use evidence, not a deadline

- **After identity practice:** explain a human, CI, and workload identity; reason about a denied request without adding blanket permissions.
- **After infrastructure fundamentals:** draw and explain network, compute, object/block storage, load balancing, and scaling dependencies.
- **After deployment and automation practice:** describe data and container-service choices and produce an infrastructure change with a reviewable plan.
- **After operations and recovery practice:** investigate an operational issue, explain audit and encryption dependencies, and design a measurable restore exercise.
- **After the integrated project:** present the project with architecture, code or explicit designs, deployment evidence, a rollback plan, monitoring, and recovery results.
- **During the final review and any further revision:** solve unseen scenarios, list remaining gaps, and choose the next specialization.

## Prerequisite handling

The order respects the conceptual prerequisites in the curriculum. Basic observability and cost checks are introduced inside early labs; the dedicated CloudWatch and cost modules later provide deeper treatment. Early encryption, secrets, audit, and access examples are revisited when their dedicated modules arrive.

Terraform begins after you understand the AWS resources it manages. Earlier labs can use diagrams, the console, or explained CLI examples. Existing Terraform familiarity can be used during those labs without skipping the later state and change-management lessons.

EKS focuses on AWS integration and operation. If Kubernetes fundamentals are new, include a prerequisite review and adjust the calendar rather than silently compressing it.

## References and maintenance

The operational lens is informed by the [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html). This schedule is a custom estimate, not an AWS-published completion guarantee.

Check official service documentation when preparing each lesson. Keep examples, prices, quotas, and service behavior current as the course progresses. Update the outline when additional depth is needed.

