# Python Scripting

Use a Python script to inspect open tabs, send configured actions, wait for responses, and react to communication events. CILogg launches a separate Python process and supplies its bundled `klogg` client package. The Python import name remains `klogg` even though the application is CILogg.

For assertion-based runs with JSON/JUnit reports, use [Scenarios and Test Automation](https://github.com/dm17ryk/klogg/wiki/Scenarios-and-Test-Automation). For scripts that extend the application through a plugin manifest, use [Plugins](https://github.com/dm17ryk/klogg/wiki/Plugins).

## Choose a script scope

| Scope | GUI | CLI | Lifetime and access |
| --- | --- | --- | --- |
| Per tab | **Tools → Script Runner → Run On Active Tab** | `run_script` with an explicit tab selector | Owned by a communication (`com`) tab; closing it removes its script run |
| Global | **Tools → Script Runner → Run Global** | `run_global_script` | One application-wide run without a tab owner |

The Script Runner is also available from the main toolbar. Its **Script** and optional **Args JSON** fields accept files. It provides **Rerun Selected**, **Stop Selected**, **Rerun Global**, and **Stop Global** controls. The window displays state, exit code, errors, callback errors, subscription information, dropped-event count, and recent output. Per-tab execution rejects ordinary file/URL tabs with `Requested tab is not a live communication tab.` Use global scope to inspect those tabs.

**Current global-rerun limitation:** `run_global_script` rejects an existing global run record even after it finishes or is cancelled. **Rerun Global** stops then starts without clearing that record, so it can return `A global Python script is already configured or running.` The stop/subscription-clear actions do not forget the record. For repeatable development use a communication-tab script or a fresh GUI session without a restored global binding; do not assume the global rerun control replaces a remembered run.

Tab ownership does not replace explicit target selection in Python. `app.current_tab()` resolves the active GUI tab when called; it is not an implicit reference to a script's owner. Pass an ID/port in arguments or discover a suitable `TabRef` when the target must stay fixed.

## Prepare the Python runtime

The application looks for the runtime support directory at:

```text
<directory containing cilogg>/python_runtime/
```

It must contain `worker_bootstrap.py` and the `klogg` package. Scenarios additionally need `scenario_bootstrap.py`. Installing an interpreter alone does not replace these support files.

Interpreter discovery checks candidates in this order, accepting the first existing/resolvable candidate:

| Platform | Candidates beneath `python_runtime` |
| --- | --- |
| Windows | `python.exe`, then `python/python.exe` |
| Other platforms | `bin/python3`, `bin/python`, then `python/bin/python3` |

Next it checks `CILOGG_SCRIPT_PYTHON`, then `python3` and `python` on `PATH`. A bundled interpreter therefore takes precedence over `CILOGG_SCRIPT_PYTHON` in this revision. Use a Python 3 interpreter capable of running the shipped package; third-party dependencies must be installed for the interpreter that actually wins discovery.

For an installation without a bundled interpreter, set a candidate before launching the GUI or batch runner:

```powershell
$env:CILOGG_SCRIPT_PYTHON = 'D:\tools\python\python.exe'
cilogg
```

```bash
export CILOGG_SCRIPT_PYTHON=/path/to/venv/bin/python
cilogg
```

A running GUI inherits its environment at startup, so setting the variable in a later Commander shell does not reconfigure that process. No interpreter selector in Preferences is established by these sources.

CILogg sets the worker's `PYTHONPATH` to include its runtime support directory while retaining an existing `PYTHONPATH`. It starts an ordinary script with the script's directory as its working directory. For scenarios, the working directory is the scenario's directory or, for a suite, the suite manifest's directory.

The launcher supplies `CILOGG_SCRIPT_PORT` and `CILOGG_SCRIPT_TOKEN` for a local authenticated RPC connection. Do not manufacture or publish these values. Running a script that calls the client directly using `python my_script.py` outside CILogg fails with `klogg scripting environment is not initialized` unless CILogg has initialized that environment.

## Run a first script

Save this synthetic example as `inspect_tabs.py`:

```python
import json
from klogg import app, log

args = app.script_args() or {}
log(args.get("label", "Tab snapshot"))
for window in app.get_info().get("windows", []):
    for tab in window.get("tabs", []):
        print(json.dumps({
            "tabId": tab.get("tabId"),
            "name": tab.get("displayName"),
            "sourceType": tab.get("sourceType"),
        }), flush=True)
```

Optionally save `inspect_args.json`:

```json
{"label":"Before the device test"}
```

Run it through **Tools → Script Runner**, or against a running GUI:

```text
cilogg command --action run_global_script --script-file inspect_tabs.py --args-json-file inspect_args.json
cilogg command --action get_global_script_status --pretty
```

For a per-tab run, discover a communication tab's `tabId` using `get_info` and substitute it below:

```text
cilogg command --action run_script --tab-id <tab-id> --script-file inspect_tabs.py --args-json-file inspect_args.json
cilogg command --action get_script_status --tab-id <tab-id> --pretty
```

These commands start asynchronous GUI-owned work. A successful launch does not prove that the Python program finished successfully. Read status after launch; `print(..., flush=True)` and `klogg.log(...)` appear in the Script Runner/status output tail, not as the launch command's stdout stream. `log` prefixes a line with `[klogg]`.

`app.script_args()` returns the decoded JSON value, or `None` without arguments. Use a JSON object for the examples on this page. Argument files remain files read by the worker; keep them available for the run.

## Find a tab and send an existing action

The public application object provides:

| API | Result/use |
| --- | --- |
| `app.get_info()` | Full windows/tabs payload |
| `app.tabs()` | `TabRef` objects for all tabs |
| `app.live_tabs()` | Connected tabs whose `sourceType` is `com` |
| `app.find_tabs(port_name="COM7", source_type="com")` | Matching tabs; port matching is case insensitive |
| `app.current_tab()` | Active window's current tab, or `KloggError` |
| `app.tab(tab_id="…")` | A reference to a known tab |
| `app.tab(window_index=0, tab_index=0)` | A reference using zero-based indices |
| `tab.info()` | Current tab metadata; raises if it cannot be found |
| `app.get_actions()`, `app.get_responses()` | Lists of configured definitions |

Use discovered IDs and check ambiguity. For example, save as `send_configured_action.py`:

```python
from klogg import app, log

args = app.script_args() or {}
matches = app.find_tabs(port_name=args["port"], source_type="com")
if len(matches) != 1:
    raise RuntimeError(f"Expected one tab for {args['port']}, found {len(matches)}")
tab = matches[0]
tab.reset_response_counter(name=args["response"])
tab.send_action(int(args["actionId"]), parameters=args.get("parameters"))
reply = tab.wait_response(name=args["response"], timeout_ms=3000)
log(reply)
```

Its JSON arguments can be:

```json
{"port":"COM7","actionId":12,"response":"READY","parameters":{}}
```

This example requires an existing action with ID `12`, a configured response named `READY`, a connected device, and the appropriate Actions destination. Replace these synthetic values with those discovered in your configuration. The API sends configured actions; there is no general `tab.write_bytes(...)` method in this client. Response waiting/counters use configured response matching rather than an arbitrary text predicate. See [Actions and Parameters](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters).

Other `TabRef` operations include:

| API | Purpose |
| --- | --- |
| `tab.start_comm()`, `tab.stop_comm()` | Start/stop communication |
| `tab.get_comm_status()` | Inspect connection, logging, and response state |
| `tab.start_logging()`, `tab.stop_logging()` | Toggle capture logging |
| `tab.add_comment("phase 2", timestamp=True)` | Append a capture comment |
| `tab.get_response_counter(response_id=7)` | Read one response counter |
| `tab.get_response_counter(name="READY")` | Read a named response counter |
| `tab.get_response_counter(all=True)` | Read all response counters |
| `tab.reset_response_counter(...)` | Reset a counter using the same selectors |
| `tab.get_filters(predefined=False)` | Inspect filters |
| `tab.set_filter(filter_string="ERROR", search=True)` | Apply/run a filter |
| `tab.clear_comm()` | Clear communication data/view |

`wait_response` accepts exactly one of `response_id=` or `name=`; counters accept exactly one of `response_id=`, `name=`, or `all=True`. `set_filter` accepts `filter_id`, `filter_index`, or `filter_string`, plus `predefined`, `search`, `auto_refresh`, `before_context`, `after_context`, `max_matches`, and `match_mode`. Context/limit values must be nonnegative and `match_mode` is `contains`, `whole_word`, or `whole_line`.

The application also exposes `create_action(definition)`, `update_action(action_id, definition)`, `delete_action(action_id)`, and equivalent response methods. They change the configured definitions; use the schema in the Actions chapter.

## Subscribe to events and run the dispatcher

Registration alone does not execute callbacks. Call `klogg.run()` to dispatch queued events and timers. This synthetic monitor watches a selected communication tab for ten seconds:

```python
from klogg import app, log, run, set_timeout, stop

args = app.script_args() or {}
matches = app.find_tabs(port_name=args["port"], source_type="com")
if len(matches) != 1:
    raise RuntimeError("Select exactly one communication tab")
tab = matches[0]

def received(event):
    log(f"{event.timestamp} {event.port_name}: {event.text}")

def ready(event):
    log(f"Response {event.response_name}, counter={event.counter}")

tab.on_receive(received)
tab.on_response(ready, name="READY")
set_timeout(stop, 10_000)
try:
    run()
finally:
    tab.clear_event_handlers()
```

Arguments are `{"port":"COM7"}`. The named response must already be configured to receive response callbacks; raw receive callbacks do not require that definition.

A per-tab worker's subscriptions are limited to its owning communication tab, including subscriptions registered through `app`. Use a global worker for application-wide/multiple-tab observation. In a per-tab worker, set the monitor's port argument to its owner port.

| Registration | Callback data |
| --- | --- |
| `tab.on_receive(handler)` | `ReceiveEvent`: received text/bytes |
| `tab.on_response(handler, response_id=7)` or `name="READY"` | `ResponseEvent`: match, response ID/name, counter |
| `tab.on_send(handler)` | `SendEvent`: transmitted text/bytes |
| `tab.on_action_send(handler, action_id=12)` or `name="Ping"` | `ActionSendEvent`: transmit details, action ID/name, step index |
| `app.on_receive(handler, tab_id=…, port_name=…)` | Application subscription, optionally filtered |
| `app.on_response(handler, response_id=…, name=…, tab_id=…, port_name=…)` | Application response subscription with optional filters |
| `app.on_send(handler, tab_id=…, port_name=…)` | Application transmit subscription |
| `app.on_action_send(handler, action_id=…, name=…, tab_id=…, port_name=…)` | Application action-transmit subscription |
| `app.on_tab_open(handler)`, `app.on_tab_close(handler)` | `TabLifecycleEvent` |
| `app.on_comm_start(handler)`, `app.on_comm_stop(handler)` | `CommLifecycleEvent` |

Traffic events include `tab_id`, `window_index`, `tab_index`, `window_id`, `file_path`, `display_name`, `port_name`, `timestamp`, `raw_bytes`, and `hex_string`. Receive/send/action-send events have `text`; response events have `matched_text`, `response_id`, `response_name`, and `counter`. Lifecycle events include `source_type` and `event_type`. These are communication/application events, not a watcher for every new line appended to any ordinary log file.

`set_timeout(handler, delay_ms)` returns a one-shot timer ID. `set_interval(handler, interval_ms)` returns a repeating timer ID. `clear_timer(id)` cancels either. Timers are dispatched by `run()` too. `stop()` exits that local dispatcher and returns control to the script; it does not close the GUI or stop a communication stream. `sleep_ms(ms)` only sleeps and does not dispatch callbacks.

Callbacks run sequentially in the dispatch loop. Keep them short: a slow handler delays other events/timers. The client queue holds 1,000 events and discards the oldest when full, reporting `droppedEvents`. Exceptions are recorded as `lastCallbackError` and re-raised; an uncaught callback exception can fail the worker. This event stream should not be treated as a lossless replacement for the capture file.

**Subscription-clear scope:** the Python client sends a selector, but the server clears all subscriptions for the current worker in this revision. `tab.clear_event_handlers()` additionally removes that tab's local handlers; `app.clear_event_handlers()` removes local application handlers. If one worker watches several tabs or mixes scopes, clearing one can stop server delivery for the others too. Re-register the subscriptions you still need.

## Observe, stop, and diagnose a run

```text
cilogg command --action get_script_status --all --pretty
cilogg command --action get_script_subscriptions --tab-id <tab-id> --pretty
cilogg command --action get_global_script_status --pretty
cilogg command --action get_global_script_subscriptions --pretty
cilogg command --action clear_script_subscriptions --tab-id <tab-id>
cilogg command --action clear_global_script_subscriptions
cilogg command --action stop_script --tab-id <tab-id>
cilogg command --action stop_script --all
cilogg command --action stop_global_script
```

Status/subscription/clear/stop actions accept a tab selector or `--all`. Despite the per-tab wording in some help text, this revision's `--all` implementation iterates the whole supervisor run list, **including the global run**. Thus `stop_script --all` also stops an active global worker, and status/subscription lists can contain `scope: "global"`. Use a tab selector to target only one communication-tab run. The dedicated global actions accept neither tab selectors nor `--all`.

Status fields include `scope`, `state`, `scriptFile`, `argsJsonFile`, owner tab metadata, `enabled`, `autostart`, `broken`, `exitCode`, `lastError`, `lastCallbackError`, `dispatchState`, `droppedEvents`, `subscriptions`, and `outputTail`. `get_script_status --all` wraps entries in `runs`. States are `idle`, `starting`, `running`, `stopping`, `finished`, `failed`, and `cancelled`. `finished` means normal exit code zero; `failed` means startup/runtime failure; a requested external stop becomes `cancelled`.

The GUI/Commander stop operations call `QProcess::kill()` in this revision. Do not rely on `finally` blocks or a graceful shutdown handshake after an external stop. `is_stop_requested()` is available for cooperative polling, but it does not make the external Stop action graceful. For planned cleanup, stop your dispatcher yourself and let the program finish normally.

Command failures raise `KloggError`, with `code`, `message`, and `payload` attributes. Transport failures can raise `RuntimeError`; JSON and ordinary Python errors retain their usual exception types. Catch only errors you can handle:

```python
from klogg import KloggError, app, log

try:
    status = app.current_tab().get_comm_status()
except KloggError as exc:
    log(f"{exc.code}: {exc.message}")
    raise
```

For `No Python runtime was found for script execution`, inspect discovery order and the GUI's inherited environment. For a missing bootstrap error, repair the `python_runtime` support directory. If callbacks never run, check subscriptions, whether `run()` is active, and whether the selected tab is receiving communication events. See [Troubleshooting](https://github.com/dm17ryk/klogg/wiki/Troubleshooting).

Scripts run as the user running CILogg, with ordinary filesystem/network/process access. The local RPC token authenticates the worker connection; it does not sandbox Python code. Run scripts and argument files from a trusted source.

## Source references

- [Public exports](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/python_runtime/klogg/__init__.py) and [client methods/event dispatcher](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/python_runtime/klogg/client.py)
- [Interpreter discovery, subprocess environment, status, and stopping](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/scriptsupervisor.cpp)
- [Script Runner controls](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/scriptrunnerwindow.cpp)
- [Tools menu and toolbar entrypoints](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/mainwindow.cpp)
- [Worker bootstrap](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/python_runtime/worker_bootstrap.py) and [exception attributes](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/python_runtime/klogg/exceptions.py)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
