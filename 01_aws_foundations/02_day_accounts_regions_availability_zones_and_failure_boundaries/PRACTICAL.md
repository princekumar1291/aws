# Day 2 — Accounts, Regions, Availability Zones, and failure boundaries: practical steps

[Topic index](../README.md) · [Detailed explanation](DOCS.md) · [Course progress](../../PROGRESS.md)

## What we will learn through this practical

- Draw account, Region, AZ, VPC, subnet, application, and database boundaries.
- Investigate the loss of each AZ and identify a hidden shared dependency.
- Calculate surviving capacity with a local example.
- Optionally inspect caller identity, AZ IDs, and subnet placement using existing authorized access.
- Propose improvements and distinguish calculations, inspections, and untested design assumptions.

## Day 2

**Design a two-AZ application and investigate its failure boundaries.**

**Learner status:** Not performed or reported yet.  
**Exercise types:** Tabletop architecture and local capacity calculation; optional read-only AWS inspection.  
**Resources created:** None by the instructions below.  
**Time:** About 45–75 minutes, with extra time for discussion.

### Part A: identify scope and ownership

1. Use the hypothetical production account 222222222222 and sandbox account 111111111111. These are teaching identifiers, not your actual accounts.
2. Select ap-south-1 for the primary design. Use ap-south-2 only as a possible future recovery location; drawing it does not deploy anything.
3. Draw one regional VPC in the production account.
4. Draw Subnet A in AZ A and Subnet B in AZ B. Put one application instance in each subnet. Use A and B as diagram labels; actual AZ names and IDs can be inspected in Part D.
5. Add one Single-AZ database in AZ A, used by both application instances.
6. Add a regional application entry point configured for both application AZs.
7. Mark the pipeline identity and application identity. Label the runtime dependency on the database.
8. Write which resources belong to the account, which are regional, and which have a specific AZ placement.

**Expected evidence:** a diagram with explicit scope and dependency arrows. Explain why two different accounts do not imply different physical locations.

### Part B: reason about failures before changing the design

Create a table in your observations with these columns: failed component or boundary, surviving components, required operation still possible, capacity remaining, evidence needed, proposed improvement.

Evaluate:

1. Application process A stops while its AZ and database remain available.
2. AZ A is unavailable.
3. AZ B is unavailable.
4. The primary Region is unavailable for the required regional dependency.
5. A bad application release is deployed to both application instances.
6. A shared policy change removes a permission both instances need.
7. A valid but unwanted database update occurs.

Keep unknowns explicit. For example, do not claim that the application in AZ B completes an order after the database in AZ A is lost.

**Expected reasoning:** component survival and end-to-end success are different questions. Redundant application copies do not automatically provide independent data or identity dependencies.

### Test each failure scenario

Trace a single order after the simulated failure. Record the first missing requirement. If the path survives, use Part C to check whether the remaining instances can handle peak demand.

```mermaid
flowchart TD
    Fault["Remove the failed component or AZ"] --> Route{"Can traffic reach a healthy app?"}
    Route -->|No| Path["Investigate routing and application availability"]
    Route -->|Yes| Data{"Can the app access the required data?"}
    Data -->|No| Shared["Identify the failed dependency or permission"]
    Data -->|Yes| Correct{"Can the app complete a correct order?"}
    Correct -->|No| Code["Inspect release and data integrity"]
    Correct -->|Yes| Load["Calculate surviving capacity in Part C"]
```

### Part C: calculate surviving capacity locally

Assume peak traffic is 800 requests per second. The capacity figures below are hypothetical sustained capacities, not AWS instance benchmarks.

Run this calculation using Python 3:

```bash
python3 - <<'PY'
peak_rps = 800

for zones, per_zone_rps in [(2, 500), (2, 1000), (3, 500)]:
    normal_rps = zones * per_zone_rps
    surviving_rps = (zones - 1) * per_zone_rps
    outcome = "SUFFICIENT" if surviving_rps >= peak_rps else "INSUFFICIENT"
    print(
        f"{zones} AZs x {per_zone_rps} requests/s: "
        f"normal={normal_rps}, after_one_AZ_loss={surviving_rps}, {outcome}"
    )
PY
```

Expected output:

```text
2 AZs x 500 requests/s: normal=1000, after_one_AZ_loss=500, INSUFFICIENT
2 AZs x 1000 requests/s: normal=2000, after_one_AZ_loss=1000, SUFFICIENT
3 AZs x 500 requests/s: normal=1500, after_one_AZ_loss=1000, SUFFICIENT
```

The calculation creates no files and makes no network requests. If Python is unavailable, calculate the same rows manually.

Now answer:

1. Why is 1,000 requests/s of normal capacity insufficient to guarantee handling 800 requests/s after one of two equal AZs is lost?
2. Does a sufficient application-tier number prove that the database and network can sustain the workload?
3. What additional headroom and measurements would a real system need?
4. What delay or dependency is introduced if your plan depends on creating extra capacity after the failure?

**Limit:** this is capacity arithmetic, not a simulation of AWS outages, routing, database promotion, replication, or autoscaling.

### Part D: optional read-only AWS inspection

Use this part only if you already have a configured, authenticated learning profile. Replace learning with the intended profile name. If access is not ready, record this part as pending and continue to Part E; Day 3 covers setup.

These commands are instructions for the learner. They have not been run against your account by the tutor.

#### Step 1: verify the caller

```bash
aws sts get-caller-identity \
  --profile learning \
  --region ap-south-1 \
  --output json \
  --no-cli-pager
```

Inspect Account, Arn, and UserId. Confirm the intended account and identity before further inspection. This output identifies the caller; it does not say which Region holds your application. [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)

#### Step 2: list standard AZs and stable IDs

```bash
aws ec2 describe-availability-zones \
  --profile learning \
  --region ap-south-1 \
  --filters Name=zone-type,Values=availability-zone \
  --query 'AvailabilityZones[].{Zone:ZoneName,ZoneId:ZoneId,State:State}' \
  --output table \
  --no-cli-pager
```

- --region makes the target explicit.
- --filters selects standard Availability Zones rather than Local or Wavelength Zones.
- --query selects fields from the returned JSON.
- Zone is the AZ name; ZoneId is the stable cross-account identifier.

Record actual results rather than assuming a fixed count, row order, or exact mapping. A listed zone does not prove every desired instance type has available capacity there. [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-availability-zones.html)

If comparing with another account you are authorized to inspect, perform the same identity and zone checks with its profile. Compare IDs, and do not assume all name mappings must differ. [AWS AZ mapping rules](https://docs.aws.amazon.com/global-infrastructure/latest/regions/az-ids.html)

#### Step 3: inspect subnet placement, if permitted

```bash
aws ec2 describe-subnets \
  --profile learning \
  --region ap-south-1 \
  --query 'Subnets[].{Subnet:SubnetId,VPC:VpcId,AZ:AvailabilityZone,AZID:AvailabilityZoneId,CIDR:CidrBlock}' \
  --output table \
  --no-cli-pager
```

Identify subnets sharing one VPC and compare their AZ placements. An empty result is possible; do not create a VPC or subnets just to populate this table. [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-subnets.html)

#### Step 4: interpret errors and missing results

| Observation | Appropriate next check |
|---|---|
| Profile not found | Verify the configured profile name; setup belongs to Day 3. |
| Credentials missing or expired | Establish or refresh the intended authenticated session. |
| Caller account differs from expectation | Stop and inspect profile/role selection before continuing. |
| EC2 describe request denied | Check the exact action and intended permissions; identity verification is not proof of EC2 authorization. |
| No subnet rows | Confirm account, Region, query, and whether any subnet is expected there. |
| Unexpected zone names or IDs | Inspect actual mappings and current rules rather than relying on an old memorized rule. |

Do not enable Regions, edit policies, create resources, or change production configuration as part of this inspection exercise.

### Part E: improve the design and state what remains untested

1. Select the exact fault you want the design to tolerate: instance loss, one AZ loss, regional unavailability, an identity mistake, a bad release, or a logical data error.
2. For one-AZ loss, remove the shared Single-AZ database dependency through a justified availability design. State the chosen database deployment mode and what must be tested.
3. Calculate surviving application and dependency capacity at peak load.
4. Describe failure detection, routing changes, database connection recovery, and the expected interruption window.
5. For regional recovery, list missing requirements: data, infrastructure, configuration, permissions, keys, secrets, artifacts, and traffic redirection.
6. For bad releases or unwanted data writes, identify how staged changes and a usable recovery point differ from merely deploying another copy.
7. Record remaining uncertainty. A complete diagram is a design artifact, not a tested recovery result.

**Cleanup:** no cloud resources or persistent local artifacts are created by these procedures. There are no exercise resources to remove.

### Observations and learner answers

**Status:** Awaiting your actual results.

- Logical and physical placement diagram:
- Scope table:
- AZ A failure analysis:
- AZ B failure analysis:
- Bad release and identity-change analysis:
- Capacity calculation results:
- Optional AWS inspection performed or pending:
- Observed AZ names and IDs:
- Subnet-placement observations:
- Improved design:
- Untested assumptions and expected interruption:
- Answers to the eight questions in DOCS.md:
- Questions for discussion:

### Completion evidence

Explain the distinction between account, Region, and AZ; identify a hidden shared dependency; calculate surviving capacity; and state what was designed, calculated, inspected, and not tested.

Report observations in the chat. Presentation, exercise completion, and confirmed understanding are tracked separately.
