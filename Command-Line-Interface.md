# Command-Line Interface

CILogg has several command-line entrypoints. Choose the one that matches the work you want to do; a Commander request that starts a script is different from a batch process whose exit status reports the scenario result.

| Task | Entrypoint | What stays running |
| --- | --- | --- |
| Browse a log interactively | `cilogg [options] [files...]` | The desktop application |
| Inspect or change an existing desktop session | `cilogg command --action …` | The GUI; the requesting process normally returns after the action |
| Run a scenario and collect its final result | `cilogg scenario run …` | A separate batch run, until completion |
| Submit work to a remote serial lab | `cilogg lab …` | The controller/agent; submission returns a job ID |
| Host a lab controller or agent | `cilogg lab-controller serve …`, `cilogg lab-agent run …` | A service process |
| Connect an AI client | `cilogg mcp …` | A local stdio MCP server when serving |
| Search files from a terminal | `cilogg_grep …` | A console search process |

These pages describe source revision `ca4c6074fea48643810ff6d92182146c427f1b65`. Use the help from your installed binary when working with another release:

```text
cilogg --help
cilogg --version
cilogg command --help
cilogg scenario --help
cilogg lab --help
cilogg lab-controller --help
cilogg lab-agent --help
cilogg mcp --help
cilogg_grep --help
```

## Open files and control session startup

Use your installed executable, or replace `cilogg` with its full path. Quote paths containing spaces. A Windows build-tree executable also needs its Qt runtime deployed; see [Installation](https://github.com/dm17ryk/klogg/wiki/Installation).

```powershell
cilogg "D:\logs\application.log" "D:\logs\service.log"
cilogg --follow "D:\logs\application.log"
cilogg --multi --load-session
cilogg --new-session "D:\logs\application.log"
```

| Option | Meaning |
| --- | --- |
| `-h`, `--help` | Print help and exit |
| `-v`, `--version` | Print version/build information and exit |
| `-m`, `--multi` | Allow another GUI instance; use with `-s` to restore a separate session |
| `-s`, `--load-session` | Restore the previous session; default when no files are supplied |
| `-n`, `--new-session` | Do not restore the previous session; default when files are supplied |
| `-f`, `--follow` | Follow files opened at startup |
| `-d`, `--debug <level>` | Increase diagnostic verbosity |
| `-l`, `--log` | Save application diagnostics to a file |
| `--window-width <n>`, `--window-height <n>` | Set the automation/startup window dimensions; supply both |

`--multi` controls GUI instance creation. It does not turn the GUI into a batch runner. Session and project state are described in [Projects and Configuration](https://github.com/dm17ryk/klogg/wiki/Projects-and-Configuration).

## Discover and target the right tab

Commander syntax is:

```text
cilogg command --action <action> [action-specific options]
```

Requests go to the primary running CILogg instance. With no GUI running, `open_file`, `open_url`, and `open_com` can launch one; other actions fail with `No running CILogg instance.` When an open action starts the first GUI, that process continues in the GUI event loop rather than exiting as a short-lived client. Add `--require-running` to an open request when starting a GUI would be undesirable.

First inspect the session:

```powershell
$json = cilogg command --action get_info --pretty
if ($LASTEXITCODE -ne 0) { throw 'get_info failed' }
$info = $json | ConvertFrom-Json
$info.windows | ForEach-Object { $_.tabs } |
    Select-Object tabId, tabIndex, displayName, sourceType
```

The result is a JSON object with a `windows` array. Windows include `windowIndex`, `windowId`, `currentTabId`, `currentTabIndex`, `isActiveWindow`, and `tabs`. Tabs include `tabId`, `tabIndex`, `filePath`, `displayName`, and `sourceType`; communication tabs can also include `com`, and script bindings can include `script`.

For tab-targeted actions, choose **one** selector:

```text
--tab-id <id>
--window-index <zero-based-window> --tab-index <zero-based-tab>
```

Prefer a discovered `tabId`: indices can change as tabs close or move. Actions with optional selectors use the current/active destination where supported; explicit selectors make automation reproducible. `focus_tab`, `close_tab`, and `run_script` require a selector. `--all` exists only for actions that explicitly support it.

For example, focus the first discovered tab:

```powershell
$tabId = $info.windows[0].tabs[0].tabId
cilogg command --action focus_tab --tab-id $tabId
if ($LASTEXITCODE -ne 0) { throw 'focus_tab failed' }
```

## Open, search, follow, and close logs

| Action | Arguments after `--action <action>` |
| --- | --- |
| `open_file` | `--file <path> [--follow]` |
| `open_url` | `--url <url>` |
| `close_file` | `--file <path>` |
| `close_url` | `--url <url>` |
| `get_info` | `[--pretty]` |
| `focus_tab`, `close_tab` | A required tab selector |
| `set_follow_mode` | Optional tab selector and exactly one of `--enabled`, `--disabled` |
| `close_all` | No additional arguments; closes all tabs |
| `close_cilogg` | No additional arguments; closes the application; `close_klogg` is a legacy alias |

Run a search in a known tab:

```powershell
cilogg command --action search --tab-id $tabId --text 'ERROR|WARN' --regex
cilogg command --action set_follow_mode --tab-id $tabId --enabled
```

`search` requires `--text <expression>` and accepts `--regex`, `--case-sensitive`, `--inverse`, `--boolean`, `--auto-refresh`, and `--keep-results`. Search context and limits use nonnegative `--before-context <n>`, `--after-context <n>`, `--max-matches <n>`, and `--match-mode contains|whole_word|whole_line`. `whole_line` cannot be combined with `--boolean`. A successful request starts the GUI search; it is not a terminal export of matching lines.

Reusable filters use:

```text
cilogg command --action get_filters [tab selector] [--filter-id <id> | --filter-index <n>] [--predefined] [--pretty]
cilogg command --action set_filter [tab selector] (--filter-id <id> | --filter-index <n> | --filter-string <expression>) [--predefined] [--search] [--auto-refresh]
```

Use `get_filters` to discover IDs and zero-based indices. `--predefined` selects the predefined collection instead of search history. `--search` applies and runs the filter; `--auto-refresh` also rearms refresh. `set_filter` accepts the search context/limit options above.

## Capture communication streams

See [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams) for serial setup and the meanings of pause, connection state, capture logging, and the Actions destination.

```powershell
cilogg command --action open_com --port COM7 --file 'D:\logs\com7.log' --baud 115200 --data-bits 8 --parity none --stop-bits 1 --flow-control none --timestamps
```

Omitted `open_com` serial settings inherit Preferences. Set them explicitly when repeatability matters.

| `open_com` option | Accepted values |
| --- | --- |
| `--port <name>` | Required OS port name, such as `COM7` or `/dev/ttyUSB0` |
| `--file <path>` | Optional capture path |
| `--baud <n>` | Positive baud rate |
| `--data-bits <n>` | `5`, `6`, `7`, `8` |
| `--parity <value>` | `none`, `even`, `odd`, `mark`, `space` |
| `--stop-bits <value>` | `1`, `1.5`, `2` |
| `--flow-control <value>` | `none`, `hardware`/`rts/cts`, `software`/`xon/xoff` |
| `--timestamps`, `--no-timestamps` | Explicitly enable/disable receive timestamps |
| `--timestamp-format <format>` | Nonempty capture timestamp format |
| `--log-transmits`, `--no-log-transmits` | Explicitly enable/disable transmit logging |
| `--use-for-actions`, `--no-use-for-actions` | Explicitly set/unset the Actions destination |

Discover the resulting communication tab with `get_info`, then use its ID:

```powershell
cilogg command --action get_comm_status --tab-id $tabId --pretty
cilogg command --action pause_comm --tab-id $tabId
cilogg command --action play_comm --tab-id $tabId
cilogg command --action start_new_comm_file --tab-id $tabId
cilogg command --action add_comment --tab-id $tabId --text 'Beginning test phase' --timestamp
cilogg command --action stop_comm --tab-id $tabId
```

`start_comm` is a compatibility name for `play_comm`. `start_logging` and `stop_logging` toggle capture logging. `clear_comm` clears the communication capture/view. `close_com --port <name>` targets a named port; `close_tab` targets a tab. Inspect state after a failed or timed-out mutation before retrying it.

## Actions and responses

Action/response IDs belong to the configured definitions. Discover them before sending:

```text
cilogg command --action get_actions --pretty
cilogg command --action get_responses --pretty
```

| Task | Syntax |
| --- | --- |
| Create a definition | `create_action` or `create_response` with `--json-file <object.json>` |
| Replace a definition | `update_action` or `update_response` with `--id <id> --json-file <object.json>` |
| Delete a definition | `delete_action` or `delete_response` with `--id <id>` |
| Send a configured action | `send_action --id <id> [tab selector] [--params-json-file <object.json>]` |
| Wait for a response | `wait_response (--id <id> | --name <name>) --timeout-ms <positive-ms> [tab selector]` |
| Read/reset counters | `get_response_counter` or `reset_response_counter` with exactly one of `--id <id>`, `--name <name>`, `--all`, and an optional tab selector |
| Enable/disable actions on a tab | `set_actions_enabled (--enabled | --disabled) [tab selector]` |
| Enable/disable automatic responses | `set_auto_responses_enabled (--enabled | --disabled) [tab selector]` |
| Select the Actions destination | `select_actions_tab [tab selector]` |

Each row is an action name passed to `cilogg command --action`. JSON definition/parameter files must contain a JSON object. `--params-json-file` is accepted only by `send_action`. See [Actions and Parameters](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters) for complete definitions and parameter schemas; inventing an arbitrary ID does not create an action.

## Scripts, scenarios, analysis, and plugins

| Workflow | Commands | Details |
| --- | --- | --- |
| Tab/global Python | `run_script`, `run_global_script`, `stop_script`, `stop_global_script`, script status/subscription actions | [Python Scripting](https://github.com/dm17ryk/klogg/wiki/Python-Scripting) |
| GUI scenario runs | `run_scenario`, `run_suite`, `stop_scenario_run`, `get_scenario_status`, `get_scenario_report` | [Scenarios and Test Automation](https://github.com/dm17ryk/klogg/wiki/Scenarios-and-Test-Automation) |
| Batch execution | `cilogg scenario run`, `validate`, `list-devices` | [Scenarios and Test Automation](https://github.com/dm17ryk/klogg/wiki/Scenarios-and-Test-Automation) |
| Remote serial jobs | `cilogg lab submit`, `queue`, `status`, `cancel`, `agents`, `artifacts` | [Lab Controller](https://github.com/dm17ryk/klogg/wiki/Lab-Controller) |
| Plugin operations | `get_plugins`, `plugin_manage`, `invoke_plugin`, `get_plugin_job`, `cancel_plugin_job` | [Plugins](https://github.com/dm17ryk/klogg/wiki/Plugins) |
| Analysis jobs | `regex_evaluate`, `value_counts`, `get_analysis_job`, `get_analysis_results`, `cancel_analysis_job`, `release_analysis_job` | Pinned [analysis command reference](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/analysis-commands.md) |

For console searches, the separate `cilogg_grep` executable accepts `-e/--pattern`, `-A/--after-context`, `-B/--before-context`, `-C/--context`, `-m/--max-count`, `-w/--word-regexp`, and `-x/--line-regexp`. Context/count values are nonnegative; `-w` and `-x` are mutually exclusive. Here `-m` means a match limit, whereas GUI `cilogg -m` means multiple instances.

```text
cilogg_grep --pattern ERROR --context 2 --max-count 20 application.log
```

## Inspect and operate GUI controls

```text
cilogg command --action dump_state --window-index 0 --pretty
cilogg command --action get_ui --window-index 0 --pretty
cilogg command --action get_ui --object-name <name-or-current-object-path> --window-index 0 --pretty
cilogg command --action set_ui --object-name <name-or-current-object-path> --json-file properties.json --window-index 0
cilogg command --action activate_ui --object-name <name-or-current-object-path> --window-index 0
cilogg command --action invoke_action --object-name showScriptRunnerAction --window-index 0
```

These actions use only an optional `--window-index`; tab selectors are not accepted. Inspect first to obtain a unique object name/path. `set_ui` writes supported Qt properties/model values from a JSON object. `activate_ui` can press a control, use `--text <portable-Qt-key-sequence>`, or read a mouse gesture from `--json-file`. Activation can open a modal dialog asynchronously: inspect again before the next step. See [MCP and AI Clients](https://github.com/dm17ryk/klogg/wiki/MCP-and-AI-Clients#control-a-dialog-or-custom-pane) for property and gesture formats.

For diagnostics, `cilogg --dump-ui-tree` starts a separate automation GUI instance, prints its tree, and exits. `cilogg --dump-state-json <path>` writes the primary running instance's state when one can be reached; otherwise it can initialize a new window for the snapshot. Add `--multi` to request a separate instance's snapshot explicitly. These dump options still depend on Qt application components; they are not batch log-analysis commands.

## Parse output and handle failures

| Result | Expected handling |
| --- | --- |
| Exit `0` and JSON stdout | Parse the payload object |
| Exit `0` and empty stdout | Successful action with no return payload |
| Nonzero exit and diagnostic stderr | Treat the action as failed; preserve the message |
| Nonzero exit and JSON stdout for an analysis/batch result | Preserve and inspect the structured failure too |

Commander prints its result **payload**, not an internal `{code,message,payload}` envelope. `--pretty` changes JSON formatting; the legacy misspelling `--preatty` is accepted. Do not merge `2>&1` into stdout before JSON parsing. Windows can mirror human-readable output to stderr; the process exit code is the success indicator.

This external Python launcher correctly handles both JSON and empty success output:

```python
import json
import subprocess

result = subprocess.run(
    ["cilogg", "command", "--action", "get_info"],
    text=True, capture_output=True,
)
if result.returncode:
    raise RuntimeError(result.stderr.strip() or result.stdout.strip())
payload = json.loads(result.stdout) if result.stdout.strip() else None
print(payload)
```

Batch scenario commands have additional result semantics: `0` for a nonfailed completed report, `1` for a failed report, and `2` for validation/infrastructure failure inside the batch runner. Parser failures can use a generic nonzero code. A failed validation can still print JSON to stdout. See the scenario chapter before implementing CI exit handling.

If no instance is found, start the GUI or use an open action without `--require-running`. If a target disappears, rediscover tabs instead of reusing a stale index. For malformed JSON, required-argument errors, port conflicts, and runtime packaging issues, see [Troubleshooting](https://github.com/dm17ryk/klogg/wiki/Troubleshooting).

## Source references

- [CLI help, options, selectors, and validation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/cli.h)
- [Startup, result output, and batch/lab dispatch](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/main.cpp)
- [Commander IPC and GUI request routing](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/kloggapp.h)
- [Current CLI guide](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/README.md#command-line-usage)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
