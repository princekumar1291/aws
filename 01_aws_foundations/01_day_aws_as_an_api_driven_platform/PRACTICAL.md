# Day 1 — AWS as an API-driven platform: practical steps

[Topic index](../README.md) · [Detailed explanation](DOCS.md) · [Course progress](../../PROGRESS.md)

## What we will learn through this practical

- Draw the management path and application request path for a simple system.
- Run an isolated local HTTP server and compare reachability with endpoint behavior.
- Inspect HTTP status codes and curl exit status, including --fail.
- Explain what a static health response proves and leaves unverified.
- Verify cleanup and record actual observations and recall answers.

## Day 1

**Trace request paths and distinguish a running process from working behavior.**

**Learner status:** Not performed or reported yet.  
**Exercise types:** Tabletop architecture exercise and local HTTP exercise.  
**AWS resources:** None required.  
**Prerequisites:** Two terminal windows, Python 3, curl, and basic shell familiarity. If those tools are unavailable, complete Part A and record Part B as pending.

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

### Part B: observe concrete HTTP results locally

Use this small demonstration to practice interpreting evidence. Python's built-in server is for this local exercise; it is not a production server. Its command-line options include the bind address and served directory. [Python documentation](https://docs.python.org/3/library/http.server.html)

The commands below are instructions for you to run. Expected results are examples, not a record of your results.

#### Step 1: check the local tools

In Terminal A:

```bash
python3 --version
curl --version
```

Expected: version information for both tools. Record the actual versions. You do not need to install or configure AWS tools for this exercise.

#### Step 2: create an isolated directory

Still in Terminal A:

```bash
aws_day1_dir="$(mktemp -d "${TMPDIR:-/tmp}/aws-day1.XXXXXX")"
printf '%s\n' "$aws_day1_dir"
```

The variable holds a newly created temporary directory. Keep this terminal open so the value remains available for later commands and cleanup. The directory begins empty and should contain only this exercise's file.

#### Step 3: start a local HTTP server

In Terminal A:

```bash
python3 -m http.server 18080 \
  --bind 127.0.0.1 \
  --directory "$aws_day1_dir"
```

- `-m http.server` runs Python's built-in module.
- `18080` is the listening port.
- `--bind 127.0.0.1` limits the listener to local loopback.
- `--directory` selects the isolated directory rather than your project files.

Expected: the terminal stays occupied by the server and reports its listening address. If the port is already in use, choose another unused port such as 18081 and use that same port in every following curl command. Do not stop an unrelated process to free the port.

#### Step 4: distinguish reachability from required behavior

In Terminal B:

```bash
curl -i --max-time 5 http://127.0.0.1:18080/
curl -i --max-time 5 http://127.0.0.1:18080/health
```

`-i` includes response headers; `--max-time 5` limits the duration of each request.

Expected, with a new empty directory:

| Request | Expected observation | What it establishes |
|---|---|---|
| GET / | HTTP 200 with a directory page. | A responder can serve this path. |
| GET /health | HTTP 404. | The responder is reachable, but this required path is absent. |

Headers and HTML vary by installed Python version. Focus on the status and behavior rather than matching a full output string.

Observe the request log in Terminal A. Ask why a live server and a successful root request do not establish that every required endpoint works.

#### Step 4b: inspect the shell exit status

Before creating the health file, run these commands in Terminal B:

```bash
curl --silent --show-error --max-time 5 \
  --output /dev/null --write-out 'http_status=%{http_code}\n' \
  http://127.0.0.1:18080/health
printf 'curl_exit=%s\n' "$?"

curl --fail --silent --show-error --max-time 5 \
  --output /dev/null http://127.0.0.1:18080/health
printf 'curl_exit=%s\n' "$?"
```

Expected: the first request reports HTTP 404 and exit 0. The second exits 22 for the missing path. Run each printf immediately after its curl command. [curl documentation](https://curl.se/docs/manpage.html#-f)

Explain how a pipeline could incorrectly accept the first result. The flag helps detect this error; it does not validate the endpoint's business meaning.

#### Step 5: change the served content and verify again

In Terminal A, press **Ctrl+C** to stop the server. In that same terminal, create one static file:

```bash
printf 'ok\n' > "$aws_day1_dir/health"
```

Restart the server:

```bash
python3 -m http.server 18080 \
  --bind 127.0.0.1 \
  --directory "$aws_day1_dir"
```

In Terminal B:

```bash
curl -i --max-time 5 http://127.0.0.1:18080/health
```

Expected: HTTP 200 and body `ok`.

Explain what changed. The server now serves a static file; this response does not check a database, authentication system, or business transaction. A check is only evidence for the behavior it actually exercises.

#### Step 6: distinguish an HTTP error from no connection

Stop the server with **Ctrl+C** in Terminal A. Repeat the same curl request in Terminal B.

Expected, if no other process has taken over the port: curl cannot establish the connection and exits unsuccessfully. This differs from the earlier HTTP 404, where a server did receive and answer the request.

If results differ, record what you observed rather than overwriting it with the expected result.

#### Step 7: clean up

In the original Terminal A, after stopping the server:

```bash
rm -- "$aws_day1_dir/health"
rmdir -- "$aws_day1_dir"
unset aws_day1_dir
```

These commands remove the one file and the now-empty exercise directory. If rmdir reports that the directory is not empty, inspect it and understand the remaining content before removing anything else.

**Expected cleanup:** the exercise server is stopped and its temporary directory is removed. The learning documents remain.

### Interpret the health check

Follow the branch for each of your three observations. Compare the HTTP status with the exit status that a pipeline would see.

```mermaid
flowchart TD
    Probe["GET /health on localhost"] --> Response{"Did the server respond?"}
    Response -->|No| Offline["Connection failed<br/>Check the process and port"]
    Response -->|Yes| Status{"HTTP status in this lab?"}
    Status -->|404| Missing["File missing"]
    Missing --> Normal["Default curl exits 0"]
    Missing --> Fail["With --fail curl exits 22"]
    Status -->|200| File["Static file served"]
    File --> Scope["Database and order flow still untested"]
```

### Troubleshooting the exercise

| Symptom | Check |
|---|---|
| Command not found | Confirm whether Python 3 or curl is installed; Part A remains usable. |
| Address already in use | Choose an unused port and update the server and client commands consistently. |
| Curl cannot connect while the server should be active | Check Terminal A for startup errors, the selected port, and whether the process is still running. |
| /health is already present before Step 5 | Confirm you used a fresh empty directory and the expected server process. |
| /health stays absent after Step 5 | Verify the file was created in the same directory passed to --directory. |
| Cleanup has an empty or missing directory variable | Return to the original Terminal A and recover the exact printed path before changing or deleting files. |

### Relate the exercise to AWS

Write a short explanation of why a resource-status check, a process check, an HTTP route check, and a business-operation check answer different questions.

For the AWS diagram, identify the management request and the application request separately. The local server is an analogy for evidence collection, not a simulation of AWS service internals.

### Observations and learner answers

**Status:** Awaiting your results. Do not mark this section complete based on expected outputs.

- Tool versions:
- Diagram and required user operation:
- Root request observation:
- Missing endpoint observation:
- Curl exit status with and without --fail:
- Endpoint observation after adding the file:
- Observation after stopping the server:
- Cleanup result:
- What each observation proves:
- What remains unverified:
- Answers to the eight questions in DOCS.md:
- Questions for discussion:

### Completion evidence

You should be able to explain the two request paths, distinguish the local HTTP outcomes, identify what a static success response does not test, and state whether you completed the local lab or only the tabletop exercise.

Report your actual observations in the chat. We will record practical completion separately from lesson presentation.

