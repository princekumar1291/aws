# 01 — AWS foundations

## Folder details

| Field | Details |
|---|---|
| Folder | 01_aws_foundations |
| Subject | AWS foundations |
| Learning goal | Understand AWS as an API-driven platform and reason about scope, ownership, and failure. |
| Current outlined units | Day 1–Day 3; expand when a concept needs more depth |
| Pace | Depth first; a lesson can take several sessions |
| Lessons presented | Days 1–3 |
| Next lesson | [Day 4 — Principals, identities, authentication, and federation](../02_iam/04_day_principals_identities_authentication_and_federation/DOCS.md) |
| Practical completion | Awaiting learner results |

[Course roadmap](../ROADMAP.md) · [Learning progress](../PROGRESS.md)

## Day names, topics, and lesson folders

| Day name | Topic | Day folder | Status |
|---|---|---|---|
| Day 1 | AWS as an API-driven platform | `01_day_aws_as_an_api_driven_platform` | Presented; practical and understanding not confirmed |
| Day 2 | Accounts, Regions, Availability Zones, and failure boundaries | `02_day_accounts_regions_availability_zones_and_failure_boundaries` | Presented; practical and understanding not confirmed |
| Day 3 | Learning account, CLI identity, and cost visibility | `03_day_learning_account_cli_identity_and_cost_visibility` | Presented, practical and understanding not confirmed |

## Detailed lesson links

### Day 1 — AWS as an API-driven platform

- [DOCS.md — explanation and learning objectives](01_day_aws_as_an_api_driven_platform/DOCS.md)
- [PRACTICAL.md — practical objectives, numbered steps, verification, and observations](01_day_aws_as_an_api_driven_platform/PRACTICAL.md)
- What we learn: Understand AWS services, resources, actions, callers, and API endpoints. Trace an authenticated service request and distinguish authentication from authorization. Separate control-plane operations from application and data-plane behavior. Distinguish accepted changes, running capacity, and meaningful application readiness. Reason about timeouts, retries, idempotency, and operational responsibility.

### Day 2 — Accounts, Regions, Availability Zones, and failure boundaries

- [DOCS.md — explanation and learning objectives](02_day_accounts_regions_availability_zones_and_failure_boundaries/DOCS.md)
- [PRACTICAL.md — practical objectives, numbered steps, verification, and observations](02_day_accounts_regions_availability_zones_and_failure_boundaries/PRACTICAL.md)
- What we learn: Distinguish account ownership from Region and Availability Zone placement. Explain regional and zonal resource scope, including VPCs, subnets, instances, and volumes. Interpret AZ names and stable AZ IDs using current mapping rules. Identify shared dependencies in a multi-AZ application. Calculate surviving capacity and distinguish availability, durability, and recovery.

### Day 3 — Learning account, CLI identity, and cost visibility

- [DOCS.md — caller identity, Region selection and billing](03_day_learning_account_cli_identity_and_cost_visibility/DOCS.md)
- [PRACTICAL.md — console account checks, billing and optional CLI verification](03_day_learning_account_cli_identity_and_cost_visibility/PRACTICAL.md)
- Learn to compare a signed caller identity with a trusted target, distinguish Region settings, read cost estimates and verify cleanup.

## How this folder grows

Each lesson has a numbered day folder using the course day number: NN_day_topic_name. Each day folder contains its own DOCS.md and PRACTICAL.md, with a clear heading describing what you will learn.

Create a day folder only when that lesson is requested. Keep the full explanations, diagrams, examples, and troubleshooting in DOCS.md and the full practical procedure, expected results, cleanup, and learner observations in PRACTICAL.md.

Saying **next** advances to the next manageable learning unit. Allow full explanations, practical work, troubleshooting, and revision; the overall planning horizon is around six months and remains flexible. Reorganizing or re-planning does not advance progress or confirm exercise completion.
