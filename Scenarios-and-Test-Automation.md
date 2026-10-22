# Scenarios and Test Automation

A scenario is a Python file run through CILogg's scenario bootstrap. It can use the [Python Scripting](https://github.com/dm17ryk/klogg/wiki/Python-Scripting) API plus `klogg.test` assertions, named steps, metrics, and artifacts. A suite runs scenario files sequentially and produces a JSON report and a JUnit XML report.

## Choose interactive or batch execution

| Mode | Start | Completion/result |
| --- | --- | --- |
| Interactive GUI | **Tools → Scenario Runner**, or Commander `run_scenario`/`run_suite` | Poll `get_scenario_status`; retrieve `get_scenario_report` |
| Local batch | `cilogg scenario run …` | Process waits for completion, prints a report, and returns its result code |
| Remote lab | `cilogg lab submit …` | Submission returns a job ID; poll the controller and download artifacts |

Commander launch success means the GUI accepted the run, not that the test passed. Batch mode owns a separate run and can provision mapped communication tabs. It does not attach to the user's current GUI session. The implementation still uses Qt application infrastructure and a hidden window for communication tabs; it is not a Qt-free Python interpreter. See [Installation](https://github.com/dm17ryk/klogg/wiki/Installation) for required application/runtime components.

## Create a scenario without hardware

Save this synthetic example as `smoke.py`:

```python
from klogg import app
from klogg.test import artifact, assert_equal, expect, record_metric, scenario, step

scenario("Argument smoke test", tags=["smoke"])
args = app.script_args() or {}

with step("Check test input"):
    expect(isinstance(args, dict), "Arguments must be an object")
    assert_equal(args.get("expected"), "READY")
    record_metric("input_fields", len(args), "fields")
    artifact("input", args)
```

Save `smoke_args.json` beside it:

```json
{"expected":"READY"}
```

Run one scenario:

```text
cilogg scenario run --scenario-file smoke.py --args-json-file smoke_args.json --report-dir reports/smoke
```

The batch process prints JSON to stdout and writes:

```text
reports/smoke/scenario-report.json
reports/smoke/scenario-report.junit.xml
```

This example passes when the input contains the expected value; changing `READY` to `BUSY` makes the assertion fail. These are copyable synthetic examples, not a claim that the application was executed while writing this documentation.

The Python support files and interpreter must be discoverable as described in [Python Scripting → Prepare the Python runtime](https://github.com/dm17ryk/klogg/wiki/Python-Scripting#prepare-the-python-runtime). Running `python smoke.py` directly does not initialize the CILogg client/report environment.

## Build and validate a suite

Save `smoke-suite.json` next to the two files:

```json
{
  "suiteId": "smoke",
  "name": "Local smoke tests",
  "scenarios": [
    {
      "scenarioFile": "smoke.py",
      "argsJsonFile": "smoke_args.json",
      "enabled": true
    }
  ]
}
```

```text
cilogg scenario validate --suite-file smoke-suite.json
cilogg scenario list-devices --suite-file smoke-suite.json
cilogg scenario run --suite-file smoke-suite.json --report-dir reports/suite
```

| Manifest field | Meaning |
| --- | --- |
| `suiteId` | Optional identifier; defaults to the manifest's filename stem |
| `name` | Optional display name; defaults to the filename stem |
| `scenarios` | Required array of scenario entries |
| Entry `scenarioFile` | Python file; relative paths resolve against the suite directory |
| Entry `argsJsonFile` | Optional JSON argument file; relative to the suite directory |
| Entry `enabled` | Defaults to `true`; false produces a skipped result |
| Entry `requiredDevices` | Optional list of logical devices used by the entry |
| Root `devices` | Optional object declaring logical devices and serial defaults |

Suite arguments belong to each entry. `--args-json-file` is only accepted with a single `--scenario-file`, not with `--suite-file`.

Validation checks JSON structure, referenced files, supported serial settings, declared logical devices, and required mappings. It does not execute/compile the Python scenarios, parse their argument contents as a test would, or prove a physical port/device is usable. Disabled entries are still inspected by suite validation. Failures are collected where supported, so read the whole `errors` array.

Scenarios run in manifest order. A failed scenario is recorded and the bootstrap continues to later entries. `tags` are report metadata; there is no CLI tag-selection option in this revision. The suite uses one Python worker and shared device bindings, so clean up handlers/timers and other state that should not carry into a later scenario.

## Map logical devices to local serial ports

Use logical names in scenarios and keep machine-specific port names in a separate map. Save `device_ready.py`:

```python
from klogg.test import device, expect, record_metric, scenario, step

scenario("Device connection smoke test", tags=["serial"])
with step("Inspect mapped DUT"):
    tab = device("dut")
    status = tab.get_comm_status()
    expect(status.get("com", {}).get("connected", False), "DUT port must be connected")
    record_metric("connected", 1, "boolean")
```

Save `bench-suite.json`:

```json
{
  "suiteId": "bench-smoke",
  "name": "Bench smoke",
  "devices": {
    "dut": {
      "baudRate": 115200,
      "dataBits": 8,
      "parity": "none",
      "stopBits": "1",
      "flowControl": "none",
      "addTimestamps": true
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

Save `device-map.json`:

```json
{
  "devices": {
    "dut": {
      "portName": "COM7",
      "baudRate": 115200
    }
  }
}
```

Use `/dev/ttyUSB0` or your actual OS port name where appropriate. Map entries can also be short strings, for example `{"dut":"COM7"}`, either directly at the root or beneath `devices`. Object entries support `portName`/`port`, `baudRate`, `dataBits`, `parity`, `stopBits`, `flowControl`, `addTimestamps`/`timestamps`, `timestampFormat`, `logTransmits`, and `useForActions`.

```text
cilogg scenario validate --suite-file bench-suite.json --device-map-file device-map.json
cilogg scenario run --suite-file bench-suite.json --device-map-file device-map.json --report-dir reports/bench
```

The required-device set is the union of scenario `requiredDevices`; if none are listed, all declared devices are required. Each required name must be declared and mapped. Map serial overrides take precedence over suite defaults. The runner creates captures beneath the report directory's `captures` folder and supplies active tab bindings to `device("dut")`/`devices()`. A single-scenario batch can also use `--device-map-file`; its map keys supply the logical names.

The local runner reserves each mapped port with a lock under the temporary `cilogg-scenario-locks` directory before opening it. A conflicting scenario lock or an OS/device open failure is an infrastructure failure. See [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams) for serial permissions and port ownership.

`device(name)` raises `KloggError("NotFound", …)` when no active logical binding exists. The interactive Commander launch does not create bindings from a device-map option; use batch/lab mode for automatic mapping, or select already open tabs through `app.find_tabs(...)` in an interactive scenario.

**Current `list-devices` limitation:** the pinned runner checks required mappings before reaching its device-list branch, while the CLI does not accept `--device-map-file` for `list-devices`. Consequently, this command can fail with a missing-map error for suites that require devices. Inspect their `devices` manifest directly and use `validate --device-map-file …` to inspect resolved requirements. The hardware-free suite above has no such requirements.

## Assertions, steps, waits, and evidence

| `klogg.test` API | Behavior |
| --- | --- |
| `scenario(name, tags=None)` | Set the scenario's report name/tags |
| `with step(name): …` | Record a named step, timing, status, and its evidence |
| `expect(condition, message)` | Raise `ScenarioFailure` if false |
| `assert_equal(actual, expected, message="")` | Fail on inequality |
| `fail(message)` | Fail explicitly |
| `skip(message)` | Raise `ScenarioSkip`; skip the current scenario |
| `wait_until(fn, timeout_ms, poll_ms=50, message="")` | Poll a predicate until truthy or fail on timeout |
| `artifact(name, value_or_path)` | Record an inline value or an existing filesystem path |
| `record_metric(name, value, unit="")` | Record a metric in the current step or scenario |
| `devices()` | Return a copy of injected device-binding metadata |
| `device(name)` | Return the bound `TabRef` |

`wait_until` retries exceptions from the predicate and includes the last exception message on timeout. Its polling sleeps do not dispatch the Python event queue. For event-driven waits, use the scripting dispatcher and timers, or query state/counters in the predicate. `skip` inside a step marks that step skipped and propagates to skip the scenario.

Artifacts and metrics attach to the current step when one is active, otherwise to the scenario. An existing string path records a path reference; another value is stored inline. `artifact` does not copy arbitrary files into the report directory or guarantee remote upload. Use JSON-serializable values, keep referenced files, and arrange separate collection when needed.

A normal return or `SystemExit(0)` passes a scenario. Uncaught exceptions and nonzero/other `SystemExit` values fail it, with an error/traceback where available. Disabled entries are skipped. A suite containing a failure is failed; an all-skipped nonempty suite is skipped. CI should check both process status and report counts if it requires at least one executed test.

## Run and inspect scenarios in the GUI

1. Open **Tools → Scenario Runner** (also available on the toolbar).
2. Browse for **Scenario** and optional **Scenario Args**, then choose **Run Scenario**.
3. Watch the scenario/step labels, counts, error summary, and output tail.
4. Use **Open JSON Report** or **Open JUnit Report** once its file exists.
5. Use **Stop** to cancel the active worker.

For simple suites, use **New...** beside **Suite**, **Add**, **Remove**, **Up**, **Down**, each entry's checkbox, **Set Args**, **Clear Args**, and **Save Suite**. **Delete Suite** removes the selected suite file. **Run Suite** saves the editor's suite before starting it.

**Preserve advanced manifests:** this GUI editor reconstructs only root `suiteId`, `name`, and `scenarios`, deriving ID/name from the filename. Saving, including the save performed by **Run Suite**, drops other root fields such as `devices`. Maintain device-aware/lab manifests in a text editor and run them through batch mode or Commander `run_suite`, which does not pass through the GUI editor's save operation.

Equivalent Commander operations against a running GUI are:

```text
cilogg command --action run_scenario --scenario-file smoke.py --args-json-file smoke_args.json
cilogg command --action get_scenario_status --pretty
cilogg command --action get_scenario_report --pretty
```

```text
cilogg command --action run_suite --suite-file smoke-suite.json
cilogg command --action stop_scenario_run
```

These actions accept no tab selectors or `--all`. Only one interactive scenario/suite run can be active; another start returns `A scenario run is already active.`

Status reports include `state`, current suite/scenario/step, total/completed/passed/failed/skipped counts, `exitCode`, `lastError`, `lastCallbackError`, `dispatchState`, `droppedEvents`, `subscriptions`, report paths, and `outputTail`. Terminal states are `finished`, `failed`, and `cancelled`. The report is unavailable until one has been produced; polling too early can return `Scenario report is not available yet.`

Interactive report paths default to `scenario-report.json` and `scenario-report.junit.xml` beside the application executable. They can be overridden with `CILOGG_SCENARIO_REPORT_JSON` and `CILOGG_SCENARIO_REPORT_JUNIT` in the GUI's startup environment. Ensure the selected destination is writable. Batch `--report-dir` chooses a directory for both reports and captures; without it, batch also defaults to the application directory.

## Collect reports and implement CI exit handling

The JSON report includes suite metadata, `status`, `startedAt`, `finishedAt`, `counts`, `scenarios`, and report paths. Scenario entries contain names, filenames, tags, status/error/traceback, metrics, artifacts, and steps. Batch reports add resolved `deviceBindings` and infrastructure metadata. JUnit represents each scenario as a testcase; steps remain in JSON rather than separate testcases.

| Batch result | Exit code | Output |
| --- | --- | --- |
| Successful validation/listing | `0` | JSON payload |
| Completed report without failure | `0` | JSON report; may be passed or skipped |
| Completed failed report | `1` | JSON report |
| Runner validation/infrastructure failure | `2` | Structured payload where produced, otherwise a diagnostic |
| CLI syntax/option parsing failure | Nonzero | Parser diagnostic/help |

Preserve stdout even on a nonzero exit: invalid validation can return `{"valid":false,"errors":[…]}`, and startup/infrastructure failures can return a report. The main dispatcher prints a payload instead of the diagnostic message when both exist. Do not assume every nonzero batch result has stderr text or that every failure creates report files.

```powershell
$json = cilogg scenario run --suite-file smoke-suite.json --report-dir reports/ci
$exitCode = $LASTEXITCODE
if ($json) {
    $report = $json | ConvertFrom-Json
    $report.counts
}
if ($exitCode -ne 0) { exit $exitCode }
```

Use a separate report directory per run to avoid overwriting fixed report filenames. Save JSON, JUnit, and captures as CI artifacts. A `path` recorded by a scenario may point outside that directory and must be collected separately.

## Cancellation and failure recovery

GUI **Stop** and Commander `stop_scenario_run` immediately kill the Python worker in this revision. The runner records `cancelled` and can provide a synthetic report, but Python cleanup/final report writes are not guaranteed. `klogg.stop()` only ends the Python event dispatcher; it is not the same action.

The batch CLI has no separate `scenario cancel` subcommand or CLI run-timeout option. A shell/CI can manage its process lifetime, but forcibly terminating the batch process does not guarantee final reports. Bound device waits within the scenario. Remote jobs use [Lab Controller → Cancel a job](https://github.com/dm17ryk/klogg/wiki/Lab-Controller#cancel-a-job), with the cancellation limitations documented there.

For missing runtimes/bootstrap files, inspect [Python Scripting](https://github.com/dm17ryk/klogg/wiki/Python-Scripting#prepare-the-python-runtime). For device map errors, run validation with the intended map. For lock/open errors, inspect existing port owners before retrying. Preserve the report's infrastructure/error details and see [Troubleshooting](https://github.com/dm17ryk/klogg/wiki/Troubleshooting).

## Source references

- [Batch syntax and option constraints](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/cli.h)
- [Manifest validation, mappings, locking, hidden communication window, and batch result codes](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/scenarioheadlessrunner.cpp)
- [Scenario assertions, steps, metrics, artifacts, and logical devices](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/python_runtime/klogg/test.py)
- [Sequential suite execution and JSON/JUnit generation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/python_runtime/scenario_bootstrap.py)
- [Interactive status, reports, process lifecycle, and cancellation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/scenariorunner.cpp)
- [Scenario Runner GUI and suite-save behavior](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/scenariorunnerwindow.cpp)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
