# Lab Controller

CILogg's remote lab has three roles: a controller persists and schedules jobs, an agent advertises serial ports and runs assigned scenarios, and an operator submits/inspects/cancels jobs. It uses the same scenario runner described in [Scenarios and Test Automation](https://github.com/dm17ryk/klogg/wiki/Scenarios-and-Test-Automation).

| Role | Entrypoint | Runs on |
| --- | --- | --- |
| Controller | `cilogg lab-controller serve …` | A machine with persistent state storage |
| Agent | `cilogg lab-agent run …` | A machine with the physical serial devices and Python runtime |
| Operator | `cilogg lab submit/queue/status/cancel/agents/artifacts …` | A machine with the scenario files or a lab client |
| GUI operator view | **Tools → Lab Queue** | A desktop that can reach the controller |

This is an implemented CLI/controller/agent workflow, with the limitations below. It is not an HTTP MCP transport or a general remote desktop service. [MCP and AI Clients](https://github.com/dm17ryk/klogg/wiki/MCP-and-AI-Clients) can invoke these CLI modes.

## Prepare a local controller and token

The controller, agents, and operator clients need the same nonempty shared token in a text file. The files can have different paths on each machine; their trimmed contents must match. Generate a token and restrict file access to the accounts that operate the lab. For example, this PowerShell creates a random token file without displaying it:

```powershell
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
try { $rng.GetBytes($bytes) } finally { $rng.Dispose() }
[System.IO.File]::WriteAllText(
    (Join-Path $PWD 'lab-token.txt'),
    [Convert]::ToBase64String($bytes)
)
```

Run the controller in a dedicated terminal:

```text
cilogg lab-controller serve --listen 127.0.0.1:5091 --state-dir ./lab-state --token-file ./lab-token.txt
```

It opens the operator HTTP service on port `5091` and the agent TCP channel on the next port, `5092`. Both listeners use the selected address. The process stays running; its startup message is human-readable, not a JSON job result.

For another machine to connect, use a numeric interface address reachable by that machine, or `0.0.0.0` to bind all interfaces, and give clients a reachable controller URL such as `http://192.0.2.10:5091` with your actual address substituted. Allow both ports through the appropriate firewall. The example loopback binding is intended for same-machine setup.

The controller creates `lab_controller.sqlite` and a `jobs` directory beneath `--state-dir`. Job bundles and returned artifacts are persisted under the job's directory. Choose writable durable storage and back it up with an appropriate database/filesystem procedure. There is no documented CLI retention/delete command in this revision.

The built-in controller listeners are ordinary TCP/HTTP, with shared-token authentication and no TLS listener options. Use a trusted network or a protected network path appropriate to your lab. The shared token grants access to job submission and agent operations; it does not provide separate read-only/operator roles or sandbox uploaded Python.

## Define an agent inventory

Save this synthetic inventory as `agent.json` on the device machine:

```json
{
  "agentId": "bench-a",
  "displayName": "Bench A",
  "labels": ["serial-bench"],
  "ports": [
    {
      "portName": "COM7",
      "displayName": "DUT UART",
      "capabilityTags": ["dut-uart"],
      "labels": ["fixture-1"],
      "settings": {
        "baudRate": 115200,
        "dataBits": 8,
        "parity": "none",
        "stopBits": "1",
        "flowControl": "none"
      }
    }
  ]
}
```

Replace the port with a real OS port name, such as `COM7` or `/dev/ttyUSB0`. `agentId` is required; `displayName` defaults to it. At least one `ports` entry is required. The inventory is configured JSON, not an automatic scan that proves each listed port is connected.

Agent-level `labels` select a machine. Port `capabilityTags` describe which logical-device requirements it can satisfy. Port `labels` are inventory metadata; scheduling uses the agent labels and capability tags.

Start the agent in another terminal:

```text
cilogg lab-agent run --controller-url http://127.0.0.1:5091 --agent-config ./agent.json --token-file ./lab-token.txt
```

For a remote controller, change the URL and use the token file copied securely to that agent. Include an explicit port in the URL: the agent derives its TCP channel by adding one to the URL's port. It connects, registers the inventory, and sends heartbeats every three seconds. The controller disconnects an agent after more than 15 seconds without a heartbeat.

The agent must have the normal CILogg Qt components, Python support files/interpreter, OS serial permissions, and any scenario dependencies. See [Installation](https://github.com/dm17ryk/klogg/wiki/Installation), [Python Scripting](https://github.com/dm17ryk/klogg/wiki/Python-Scripting#prepare-the-python-runtime), and [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams). The agent runs scenarios through a hidden Qt communication window. It exits when disconnected; automatic reconnection is not implemented in the inspected runner, so restart it after correcting connectivity.

Inspect inventory from an operator terminal:

```text
cilogg lab agents --controller-url http://127.0.0.1:5091 --token-file ./lab-token.txt --pretty
```

The response contains `agents`, whose entries include `agentId`, `displayName`, `labels`, `status`, `lastHeartbeat`, `inventory`, and `lastError`.

## Prepare a portable suite

Use the `device_ready.py` scenario from [Scenarios and Test Automation → Map logical devices](https://github.com/dm17ryk/klogg/wiki/Scenarios-and-Test-Automation#map-logical-devices-to-local-serial-ports), or save this equivalent `device_ready.py`:

```python
from klogg.test import device, expect, scenario, step

scenario("Remote DUT connection")
with step("Inspect assigned serial port"):
    status = device("dut").get_comm_status()
    expect(status.get("com", {}).get("connected", False), "DUT must be connected")
```

Save `lab-suite.json` beside it:

```json
{
  "suiteId": "remote-dut-smoke",
  "name": "Remote DUT smoke",
  "devices": {
    "dut": {
      "capabilityTags": ["dut-uart"],
      "baudRate": 115200,
      "dataBits": 8,
      "parity": "none",
      "stopBits": "1",
      "flowControl": "none"
    }
  },
  "scenarios": [
    {
      "scenarioFile": "device_ready.py",
      "requiredDevices": ["dut"],
      "enabled": true
    }
  ]
}
```

The controller matches `dut` to one unused advertised port containing all its capability tags, case insensitively. With several logical devices, each needs a distinct matching port on one eligible agent. Required devices are collected from suite entries; when none are listed, all declared devices are required. A supplied `--agent-label serial-bench` further restricts the agent's labels.

The scheduler considers queued jobs in creation order and assigns at most one job at a time to each connected agent. It waits when an appropriate agent/port inventory is unavailable; advertised inventory does not reserve a port against unrelated software. Actual port open/lock failures become infrastructure failures when the agent runs the job.

Keep scenario and argument paths **relative to the suite directory** and keep the bundle self-contained. Submission includes the suite manifest, each explicitly listed scenario, and each entry's argument file. It does not discover/import arbitrary sibling Python modules, dependency files, data fixtures, or an entire directory. Provide third-party dependencies on the agent and design scenarios around files that are actually packaged.

**Serial-settings limit:** resolved lab bindings contain nested `settings`, but the agent writes those bindings into a device map while the batch loader reads serial settings at the map entry's top level. In this revision the assigned `portName` reaches the batch run, but nested agent serial overrides are not reliably applied. Put required serial defaults in the suite's `devices` entries, as above, and inspect the report's effective bindings. Do not assume the agent inventory's baud rate overrides a different suite baud rate.

The GUI suite editor drops root fields such as `devices` when saving; maintain advanced lab manifests in a text editor. See the scenario chapter's GUI-save limitation.

## Submit and inspect a job

```text
cilogg lab submit --controller-url http://127.0.0.1:5091 --token-file ./lab-token.txt --suite-file ./lab-suite.json --agent-label serial-bench --pretty
```

A single scenario can also be submitted:

```text
cilogg lab submit --controller-url http://127.0.0.1:5091 --token-file ./lab-token.txt --scenario-file ./smoke.py --args-json-file ./smoke_args.json --pretty
```

Use the hardware-free smoke files from the scenario chapter for the second example. A single-file submission has no suite logical-device declarations; use a suite when the controller must select/bind physical devices. Suite entries carry their own argument files, so `--args-json-file` is only allowed with `--scenario-file`.

Submission prints a job status object containing a generated `jobId` such as `job-<uuid>`. It returns after upload/queueing; process success does not mean the test passed. The advertised `submit --report-dir <path>` is parsed but is not used to download reports in the inspected dispatch path. Use `lab artifacts --output-dir …` explicitly.

```powershell
$common = @('--controller-url', 'http://127.0.0.1:5091', '--token-file', './lab-token.txt')
$json = cilogg lab submit @common --suite-file ./lab-suite.json --agent-label serial-bench
if ($LASTEXITCODE -ne 0) { throw 'Submission failed' }
$job = $json | ConvertFrom-Json
$jobId = $job.jobId
cilogg lab status @common --job-id $jobId --pretty
```

```text
cilogg lab queue --controller-url http://127.0.0.1:5091 --token-file ./lab-token.txt --pretty
cilogg lab status --controller-url http://127.0.0.1:5091 --token-file ./lab-token.txt --job-id <job-id> --pretty
```

`queue` returns `{"jobs":[…]}` and includes stored jobs in creation order, including finished ones. Individual status contains `jobId`, `state`, suite/scenario metadata, timestamps, `assignedAgentId`, `waitReason`, `lastError`, `artifactDir`, `outputTail`, `resolvedBindings`, and `report`.

| State | Meaning |
| --- | --- |
| `queued` | Waiting for an eligible free agent/devices; inspect `waitReason` |
| `assigned` | Controller has sent the job to an agent |
| `running` | Agent has begun execution |
| `passed` | Agent returned a zero batch exit code; inspect report counts/status too |
| `failed` | Agent returned a failed scenario result |
| `failed_infrastructure` | Agent preparation, batch infrastructure, or assigned-agent disconnect failed |
| `cancelled` | Operator cancellation was recorded; see the cancellation caveat below |

Lab operator command exit codes indicate whether the request succeeded, not the remote test result. A successful `status` for a failed job still exits zero. Poll and evaluate `state` plus the final `report`. Current agents send empty output tails rather than a live stream of scenario stdout, so do not wait for log lines in `outputTail` as a progress protocol.

## Cancel a job

```text
cilogg lab cancel --controller-url http://127.0.0.1:5091 --token-file ./lab-token.txt --job-id <job-id> --pretty
```

Cancellation accepts jobs in `queued`, `assigned`, or `running`, records `cancelled`, and sends a cancellation message to an assigned agent. The agent invokes the scenario Stop action, which kills the Python worker. Cancellation of an unknown/already finished job fails with `Job was not found or is already finished.`

**Current cancellation limit:** the controller's later `job_complete` update is not conditional on the job still being active. An agent completion can therefore overwrite `cancelled`; the agent derives its final state from the batch exit code. Re-query status and inspect the final report/agent outcome after cancellation. Do not treat the immediate cancellation response as a guarantee of completed cleanup or a permanent final database state.

If an assigned agent disconnects before completion, the controller marks an `assigned`/`running` job `failed_infrastructure`; it does not automatically resubmit that job. Inspect and submit a new job after fixing the agent. Persisted state does not establish automatic recovery of an in-flight run across a controller restart.

## Retrieve reports and artifacts

```text
cilogg lab artifacts --controller-url http://127.0.0.1:5091 --token-file ./lab-token.txt --job-id <job-id> --output-dir ./downloaded-reports --pretty
```

The controller returns artifact metadata and base64 content; the CLI writes the files beneath `--output-dir` and adds `outputDir` to its JSON payload. The agent currently uploads the scenario JSON report and JUnit XML report when present. It does **not** recursively upload captures, arbitrary files recorded by `artifact(...)`, or all files beneath its working directory.

The agent prepares a job under the temporary `klogg-lab-agent/<job-id>` directory and uses its `artifacts` subdirectory for batch outputs. A JSON artifact `path` can therefore refer to an agent-local path that is not accessible to the operator. Plan separate capture/file collection when needed. The controller's `artifactDir` is a controller-local path, not an automatic network share.

## Inspect the queue in the GUI

Open **Tools → Lab Queue** or its toolbar button. Enter **Controller URL** and **Token File**, then choose **Refresh**. The window shows agents, jobs, and JSON details for a selected job. It remembers the controller URL/token-file path in application settings.

The verified GUI provides inspection and **Open Artifacts**. It has no submit/cancel buttons in this revision; use the operator CLI for those actions. **Open Artifacts** opens the controller-provided `artifactDir` as a local filesystem path. On a different machine this may not exist; use `lab artifacts --output-dir …` to download instead. Refresh is manual.

## HTTP integration reference

Use the CLI unless you need a direct integration. The following endpoints are implemented in the pinned controller; they are not inferred from the service header. Every request needs `X-Klogg-Token: <token>` or `Authorization: Bearer <token>`.

| Method and path | Request | Response |
| --- | --- | --- |
| `POST /api/lab/submit` | JSON `bundle` plus `requestedAgentLabel` | Created job status (`201`) |
| `GET /api/lab/queue` | No body | `jobs` list |
| `GET /api/lab/status?jobId=<id>` | Job query | Job status |
| `POST /api/lab/cancel` | JSON `{"jobId":"…"}` | Updated status |
| `GET /api/lab/agents` | No body | `agents` list |
| `GET /api/lab/artifacts?jobId=<id>` | Job query | Artifact list with names/paths/base64 data |
| `GET /api/lab/snapshot` | No body | `agents`, `jobs`, and `stateDir` for the GUI |

The `bundle` is the serialized `LabJobBundle`, not a raw `.py` or ZIP upload. Its fields include kind, suite/scenario/argument paths, required/logical device definitions, agent label, and file entries containing relative paths and base64 content. Prefer `lab submit` to construct it correctly.

Missing/invalid authentication returns `401` with an `error`; unknown jobs/endpoints return `404`; invalid submissions can return `400`. The companion agent channel uses newline-delimited JSON over TCP on the next port, not these HTTP endpoints. No additional HTTP endpoints or service-management flags are documented here.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Controller cannot start | Token is readable/nonempty; state directory/SQLite driver is available; both listen ports are free |
| Agent cannot connect | Reachable numeric address/URL, explicit HTTP port, next TCP port, matching token, and firewall rules |
| Agent is offline | Heartbeats/connectivity; restart the agent after a disconnect |
| Job stays queued | Agent-level label, capability tags, distinct available ports, and whether the agent already owns a job |
| Infrastructure failure | `lastError`, final `report`, physical port availability/permissions, Python support/runtime files |
| Report settings differ from inventory | Nested-agent-serial-settings limitation; put required defaults in suite `devices` |
| GUI cannot open artifacts | Controller path may be remote; use `lab artifacts` to download |
| Expected captures are missing | Only JSON/JUnit are currently uploaded by the agent |

Remote bundles execute ordinary Python as the agent's user. Restrict lab access to trusted operators/bundles, protect the shared token, and avoid putting credentials in argument/report artifacts. See [Troubleshooting](https://github.com/dm17ryk/klogg/wiki/Troubleshooting) and [Projects and Configuration](https://github.com/dm17ryk/klogg/wiki/Projects-and-Configuration) for local configuration issues.

## Source references

- [Exact lab CLI options and validation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/cli.h)
- [Controller listeners, SQLite persistence, matching, queue states, cancellation, HTTP routing, and authentication](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/labcontrollerservice.cpp)
- [Agent inventory and bundle construction/validation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/labbundleutils.cpp) and [serialized field definitions](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/labtypes.cpp)
- [Agent connection, device map, cancellation, execution, and report upload](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/labagentrunner.cpp)
- [HTTP client endpoints and token header](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/labclient.cpp)
- [Operator dispatch and artifact download; unused submit report directory](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/main.cpp)
- [Lab Queue GUI capabilities and local artifact opening](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/labqueuewindow.cpp)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
