# MCP and AI Clients

CILogg includes a native Model Context Protocol (MCP) server for local AI clients. It exposes Commander actions, GUI inspection/control, batch scenarios, remote-lab CLI modes, and console search. The server and client setup are built into `cilogg` and `cilogg_portable`; serving MCP does not require a separate Python/Node server or an installer script.

The server starts before GUI initialization. It uses local **stdio**, not an HTTP MCP endpoint. CILogg's remote lab HTTP service is a separate feature; see [Lab Controller](https://github.com/dm17ryk/klogg/wiki/Lab-Controller).

## Register CILogg with a supported client

Install or move CILogg to its intended location first: registration stores the current executable's absolute path. Preview and install, then restart/reload the AI client:

```text
cilogg mcp install --client codex --client claude-code --dry-run
cilogg mcp install --client codex --client claude-code
```

Without `--client`, setup detects available clients. Repeat `--client` to select more than one. Supported names are `codex`, `claude-code`, `cursor`, `vscode`, and `claude-desktop`.

```text
cilogg mcp install
cilogg mcp install --client all --dry-run
cilogg mcp install --client cursor --no-skills
cilogg mcp uninstall --client codex
```

`--client all` also prepares configuration for clients that are not installed. `--no-skills` skips generated guidance files. `--home <directory>` redirects setup into an isolated home, useful for inspection/testing:

```text
cilogg mcp install --client all --home ./mcp-setup-preview --dry-run
```

Setup merges a server named `cilogg` into user configuration and creates `cilogg-mcp/SKILL.md` for Codex, Claude Code, and Cursor. It parses selected configurations before beginning writes, uses atomic replacement for each file, and backs up changed existing files with `.cilogg-backup-<timestamp>-<id>` suffixes. Repeating setup leaves identical content unchanged. This is per-file protection, not a transaction that rolls back all earlier files after a later filesystem error.

| Client | Configuration location/format used by this revision |
| --- | --- |
| Codex | `$CODEX_HOME/config.toml`, default `~/.codex/config.toml`; `[mcp_servers.cilogg]` |
| Claude Code | `~/.claude.json`; `mcpServers.cilogg` |
| Cursor | `~/.cursor/mcp.json`; `mcpServers.cilogg` |
| VS Code | Platform application-data directory, `Code/User/mcp.json`; `servers.cilogg` with `type: "stdio"` |
| Claude Desktop | Platform application-data directory, `Claude/claude_desktop_config.json`; `mcpServers.cilogg` |

The application-data root is `%APPDATA%` on Windows, `~/Library/Application Support` on macOS, and `$XDG_CONFIG_HOME` (default `~/.config`) on other platforms. VS Code support targets its default profile.

Unrelated settings and other servers are preserved. Existing CILogg environment/tuning settings are retained while its executable/transport entry is updated. Invalid configuration stops preparation with an error. VS Code JSONC comments/trailing commas are accepted on read, but setup writes ordinary JSON. Standard Codex TOML tables preserve comments; less common inline/dotted table forms can be reserialized. Uninstall removes server registration while retaining skills and backups.

## Configure another stdio MCP client

Print the exact entry for this machine:

```text
cilogg mcp config
```

For example, its output has this shape; replace the illustrative path with the command's actual output:

```json
{"command":"/absolute/path/to/cilogg","args":["mcp","serve"]}
```

Put it under the server configuration key required by your client. A typical JSON client entry is:

```json
{
  "mcpServers": {
    "cilogg": {
      "command": "/absolute/path/to/cilogg",
      "args": ["mcp", "serve"]
    }
  }
}
```

The client launches `cilogg mcp serve` and owns its stdin/stdout. The transport is newline-delimited UTF-8 JSON-RPC; diagnostics go to stderr. Do not insert a shell wrapper that prints status banners to stdout. The server negotiates MCP versions `2025-11-25`, `2025-06-18`, `2025-03-26`, and `2024-11-05`, and offers tools, a command-catalog resource, and an inspection prompt.

To inspect or generate the optional client guidance:

```text
cilogg mcp skill
cilogg mcp skill --output ./cilogg-mcp
```

The first prints the guidance; the second writes `SKILL.md` in the specified directory.

The native CLI also provides `cilogg mcp commands` to print discovery output and `cilogg mcp execute <action> --json <argument-object>` to use the same Commander argument mapping without an MCP client. For example, against a running GUI:

```powershell
cilogg mcp execute get_info --json '{}'
```

## Start with discovery and session inspection

| MCP tool | Use |
| --- | --- |
| `cilogg_commands(query?, area?)` | Discover Commander actions/options and help for CLI modes; `area: "gui"` inspects current Qt controls |
| `cilogg_status()` | Inspect running windows, tabs, communication ports, and stable tab IDs |
| `cilogg_state(window_index?)` | Inspect GUI/search/follow/action state |
| `cilogg_execute(action, arguments?)` | Execute a discovered Commander action |
| `cilogg_cli(mode, arguments?, background?, timeout_ms?)` | Run a dedicated CLI mode using a literal argument array |
| `cilogg_jobs(operation?, job_id?)` | List/read/cancel background processes owned by this MCP session |

Discovery areas include `all`, `commander`, `gui`, `application`, `scenario`, `lab`, `lab-controller`, `lab-agent`, `grep`, and `mcp`. Discovery derives its catalog from the same binary's CLI help. Use it when releases differ instead of assuming a separate fixed MCP command list.

The following are **MCP tool argument objects**, not shell commands. First call `cilogg_commands`:

```json
{"area":"commander","query":"search"}
```

Then call `cilogg_status` with `{}`. Select a returned tab ID and call `cilogg_execute`:

```json
{
  "action": "search",
  "arguments": {
    "tab_id": "replace-with-discovered-tab-id",
    "text": "ERROR|WARN",
    "regex": true
  }
}
```

Arguments use underscores: CLI `--tab-id` becomes `tab_id`, `--window-index` becomes `window_index`, and so on. True flags are supplied; false flags are omitted. To turn a feature off, use the corresponding explicit negative flag, for example `{"disabled":true}` for `set_follow_mode` or `{"no_timestamps":true}` for an applicable capture setting. `enabled:false` does not mean `--disabled`.

`definition` and `parameters` JSON objects replace `json_file` and `params_json_file` files. For example, `send_action` can use `{"id":12,"tab_id":"…","parameters":{"channel":2}}`; the ID and parameter names must match an existing configured action. See [Actions and Parameters](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters).

Successful `cilogg_execute` results contain the `action` and its `payload`; a successful empty CLI result becomes an empty payload object. This is an MCP wrapper around the direct CLI payload. Batch CLI calls return `exit_code`, `stdout`, `stderr`, and `output_truncated` on success. A foreground nonzero CLI exit is surfaced as a tool error, so use background jobs and their retained output when a long failing run needs detailed inspection.

## Launch a GUI deliberately

GUI Commander operations require a running CILogg. The MCP server adds `--require-running`, including to open actions, to avoid accidentally creating a desktop session. If no GUI is running, launch it explicitly through `cilogg_cli`:

```json
{"mode":"application","arguments":["--new-session"]}
```

Application mode launches a detached GUI and returns `started`, `pid`, and `detached`; this is launch acceptance, not proof that the GUI is ready. Poll `cilogg_status`/`cilogg_state` before operating it. Detached GUI windows survive MCP server shutdown.

The other modes are `command`, `scenario`, `lab`, `lab-controller`, `lab-agent`, `grep`, and `mcp`. Pass arguments without `cilogg`, a shell, or the mode prefix:

```json
{
  "mode": "scenario",
  "arguments": ["validate", "--suite-file", "/work/tests/smoke-suite.json"]
}
```

Shell operators, variable expansion, and redirection are not interpreted. Use absolute paths that exist on the machine running the server. `grep` selects the companion `cilogg_grep` executable; that executable must be present. Nested `mcp serve` jobs are rejected.

## Control a dialog or custom pane

First call `cilogg_execute` with `{"action":"get_ui","arguments":{"window_index":0}}`, or use `cilogg_commands` with `area: "gui"`. Select a unique `objectName` or the returned `objectPath`. Paths identify the current UI tree; rediscover them after opening/closing dialogs.

For example, open the verified Script Runner action:

```json
{"action":"invoke_action","arguments":{"object_name":"showScriptRunnerAction","window_index":0}}
```

Inspect again. For a discovered text control, a property edit has this form:

```json
{
  "action": "set_ui",
  "arguments": {
    "object_name": "replace-with-discovered-object-name-or-path",
    "definition": {"text":"/work/tests/inspect_tabs.py"},
    "window_index": 0
  }
}
```

Supported properties include `text`, `checked`, `value`, `currentIndex`, `currentText`, `currentFont`, and `currentColor`, where applicable. Models use `indexPath` (zero-based row path), `column`, `editText`, and `checkState` (`0`, `1`, `2`). `@clipboard` targets clipboard text. Password inspection is redacted; disabled, hidden, read-only, and modal-blocked controls reject mutations.

`activate_ui` presses a control or activates a model item. `text` sends one portable Qt key sequence such as `Ctrl+A`; `Menu` opens a keyboard context menu. Mouse gestures use widget-local coordinates:

```json
{
  "action": "activate_ui",
  "arguments": {
    "object_name": "replace-with-discovered-pane-object",
    "definition": {
      "event":"drag",
      "x":10,"y":20,"toX":200,"toY":100,
      "modifiers":["Shift"]
    }
  }
}
```

Events are `click`, `double_click`, `drag`, and `wheel`. The default button is `left`; `right` and `middle` are supported. Modifiers are `Ctrl`, `Alt`, `Shift`, or `Meta`. Omitted starting coordinates use the widget center. Drag requires `toX`/`toY`; wheel accepts `delta` (default `120`). Target the viewport object for mouse operations on item views.

Activations are queued so a subsequent call can inspect/control a newly opened modal dialog. Operations launched through this interface use inspectable Qt dialogs. Poll UI/state after activation instead of assuming immediate completion. This control surface covers CILogg Qt UI, not another application's or the operating system's UI.

## Run longer work as an owned background job

For a long scenario, call `cilogg_cli`:

```json
{
  "mode":"scenario",
  "arguments":["run","--suite-file","/work/tests/smoke-suite.json","--report-dir","/work/reports/run-001"],
  "background":true
}
```

It returns `job_id`, `mode`, `state`, `pid`, `exit_code`, `stdout`, `stderr`, and `output_truncated`. Then call `cilogg_jobs`:

```json
{"operation":"read","job_id":"replace-with-returned-job-id"}
```

```json
{"operation":"cancel","job_id":"replace-with-returned-job-id"}
```

`operation` defaults to `list`; other operations are `read` and `cancel`. Job states include `running`, `completed`, `failed`, and `cancelled`. Session job IDs are different from remote lab `jobId` values and from analysis/plugin job IDs.

Foreground `cilogg_cli` calls default to a 30,000 ms timeout; `timeout_ms` can be `1` through `86,400,000`. A long foreground call supports MCP cancellation. Background services/runs avoid holding a foreground call open; use them for `lab-controller` and `lab-agent` processes as well.

Each session retains at most 32 background jobs, including completed ones. Reconnect to clear retained jobs. Output is bounded to 8 MiB per stdout/stderr stream with `output_truncated` indicating a limit was hit. Save full scenario reports/artifacts to disk when complete evidence matters.

Closing the MCP session kills its owned background jobs and an active foreground child; detached GUI windows remain. Cancelling a CLI job kills that process and does not guarantee scenario cleanup/report finalization. Cancelling a Commander requesting process may leave accepted GUI work running. Inspect GUI state before retrying a mutation, and use the feature's own stop/cancel action when available.

## Diagnose setup and request errors

| Symptom | Next step |
| --- | --- |
| Client cannot launch server | Run `cilogg mcp config`, verify executable path and installed runtime, then reload the client |
| No clients detected | Choose a supported `--client` explicitly |
| Setup rejects TOML/JSON | Repair that configuration; inspect the reported file and keep its backup |
| `No running CILogg instance.` | Launch the GUI deliberately, then poll status |
| Unknown action/argument | Rediscover with `cilogg_commands`; use underscore names and typed values |
| Another CLI operation is active | Wait/cancel it; use owned background jobs for long work |
| Timeout/cancel during a mutation | Inspect the affected state before retrying |
| Missing script interpreter/device/port | Meet the normal prerequisites in the Python, scenario, or communication chapter |

The MCP server runs local commands with the permissions of its user and can change CILogg settings, files, actions, and communication state. Connect trusted local clients and review device-mutating requests. Stdio transport is local process communication; the server does not add a Python-code sandbox or make serial hardware available remotely by itself.

See [Command-Line Interface](https://github.com/dm17ryk/klogg/wiki/Command-Line-Interface), [Python Scripting](https://github.com/dm17ryk/klogg/wiki/Python-Scripting), [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams), [Plugins](https://github.com/dm17ryk/klogg/wiki/Plugins), and [Troubleshooting](https://github.com/dm17ryk/klogg/wiki/Troubleshooting) for underlying task behavior.

## Source references

- [Built-in MCP guide and supported transport/client workflows](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/MCP.md)
- [Runtime, argument mapping, subprocesses, timeouts, cancellation, jobs, and setup CLI](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/mcp/runtime.cpp)
- [Client paths, configuration merging, backups, and generated skills](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/mcp/install.cpp)
- [MCP protocol and tool schemas](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/mcp/protocol.cpp)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
