# Day 1 — AWS as an API-driven platform: practical steps

[Topic index](../README.md) · [Detailed explanation](DOCS.md) · [Course progress](../../PROGRESS.md)

## What we will learn through this practical

- Draw the management path and application request path for a simple system.
- Inspect instance state and health evidence in the EC2 console.
- Compare a successful management request with a failed application operation.
- Explain what a static health response proves and leaves unverified.
- Verify cleanup and record actual observations and recall answers.

## Day 1

**Trace request paths and distinguish a running process from working behavior.**

**Learner status:** Not performed or reported yet.

Use a browser signed in to your own learning account with read access to EC2. Check the account menu and choose your approved Region. If you have no sandbox, use the sample observations below. No instance, public endpoint or security group change is required. Existing resources can still incur charges.

### Part A: draw and challenge a small application

1. Choose a simple HTTP application, such as an orders API. Write one operation that a user needs to complete successfully.
2. Draw these participants: engineer, pipeline, infrastructure management interface, application entry point, application runtime, and persistent data.
3. Label management arrows with the requested operation. Label application arrows with the actual user request or data access.
4. Identify three access decisions: the engineer/pipeline changing infrastructure, the application accessing a protected resource, and a user invoking a protected application operation.
5. Mark what a successful infrastructure change proves. Separately mark the check that would prove the chosen user operation works.
6. Introduce a denied deployment request. Record the expected customer impact as a hypothesis, what remains uncertain, and two observations that would distinguish possible outcomes.
7. Introduce a broken application dependency while resource inspection still works. Record a hypothesis and two pieces of evidence that would narrow the problem.
8. Explain the diagram aloud without reading the theory. Save questions and corrections in the observations section below.

**Expected result:** you can describe both paths and avoid inferring application health from the success of an unrelated management operation.

### Part B — Inspect AWS without deploying anything

1. In the AWS Management Console, search for **EC2**. Choose **Instances → Instances** and clear any search filters. Record the selected Region and whether any instances are visible.
2. If an existing sandbox instance is available, select its row. Compare **Instance state** with **Status check**. Open **Status and alarms** and inspect the system and instance checks. Leave all actions untouched.
3. Read the evidence carefully. A running instance with passing checks is useful infrastructure evidence. You still need an application test. An empty list is valid. Check the Region and account before concluding that an instance is missing.
4. If access is denied, record the failed console operation and skip the live inspection. Do not launch an instance to populate the screen.

See [Viewing EC2 status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_status.html).

### Part C — Compare the two paths

If your sandbox already provides an approved read-only health URL, open it in a browser. Open Developer Tools → **Network**, reload the page and select the request for the health path. Inspect **Status** and **Response**. Do not share headers, cookies or tokens. Without such a URL, use these sample observations.

| Observation | What you can conclude | What to check next |
|---|---|---|
| EC2 checks pass, health URL returns 404 | An HTTP server answered, but the route was missing | Compare the URL with the deployed route |
| Correct route returns 200 for a static page | That route responded | Verify a read-only operation requiring the application dependency |
| Browser reports connection refused | No HTTP status was returned | Verify the intended host, port and listener |
| Health responds but an order lookup fails | The health check misses part of the request path | Compare application logs and database connectivity |

**Controlled test.** On paper, replace the incorrect path `/heath` with `/health`. The example changes from 404 to 200. The EC2 state stays unchanged. Explain why restarting the instance would have been unnecessary.

```mermaid
flowchart TD
    A["EC2 state and status checks"] --> B{"Health endpoint responds?"}
    B -->|No| C["Check network path and listener"]
    B -->|Yes| D{"Expected status and content?"}
    D -->|No| E["Check route and application logs"]
    D -->|Yes| F["Verify a representative order lookup"]
```

A deployment gate should evaluate the expected result. An HTTP client can complete a transfer even when the server returned 404.

### Cleanup and learner observations

Close the browser tabs and sign out of the sandbox. No infrastructure was created. Keep existing resources unchanged. Record what you actually saw and label sample results separately.

- Diagram and required user operation —
- Console state and checks, or why unavailable —
- Missing route and corrected route —
- Evidence for a connection failure —
- What remains unverified —
- Cleanup and answers to the eight questions in DOCS.md —
- Questions for discussion —
