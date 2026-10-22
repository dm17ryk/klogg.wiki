# Troubleshooting

Start with the exact CILogg version, the affected source type, and the smallest workflow that reproduces the problem. A file-view issue, a serial capture issue, a plugin failure, and a headless scenario failure have different owners and diagnostic paths.

## The application does not start

Check that the download matches your operating system and CPU architecture. Extract the entire portable package and keep its runtime files together. Verify the asset checksum against the selected release's checksum file.

For a Windows source build, deploy Qt beside each executable you run. Test executables also need their platform plugins; use the repository's test helper. For Linux AppImages, check executable permission and the [official FUSE guidance](https://docs.appimage.org/user-guide/troubleshooting/fuse.html). For macOS, read the release's platform requirements and use the correct DMG.

See [Installation](https://github.com/dm17ryk/klogg/wiki/Installation) and [Building and Contributing](https://github.com/dm17ryk/klogg/wiki/Building-and-Contributing).

## A command is not found

The shell might not have CILogg on PATH. Run the full executable path. In PowerShell, use `&` before a quoted executable path. Confirm the binary's `--version`, then consult its `--help`, `command --help`, or the appropriate scenario/lab subcommand help.

A command described for newer source can be absent from an older installed build. Do not solve this by guessing action names. Use the discovery/help surfaces described in [Command Line Interface](https://github.com/dm17ryk/klogg/wiki/Command-Line-Interface).

## A log displays unreadable text

Select the expected **Encoding** before searching. Confirm the file is a text log rather than an HTML download response, an archive that was not extracted, or a binary capture. If the source came from a clipboard or rendered console, invisible bytes or line endings may already have changed.

For a protocol payload, distinguish display text, hex characters, base64 content, and original binary bytes. A string of hex digits is not automatically interpreted as bytes everywhere. See [Message Previews](https://github.com/dm17ryk/klogg/wiki/Message-Previews).

## Search returns too much, too little, or unexpected rows

Check fixed-string/regex/logical mode, case sensitivity, active file, and the exact pattern. The filtered view may include marked lines or configured context in addition to direct matches. Search history completion can select a different case-sensitive entry from the one you intended.

Try a simple known literal first. Then add regex structure incrementally. Use [Regex Lab](https://github.com/dm17ryk/klogg/wiki/Regex-Lab) to inspect captures instead of changing several flags at once. Highlighter rules and color labels are separate from filter membership.

Some patterns use the Qt fallback rather than the accelerated matcher. A valid advanced regex can be slower. See [Search and Filtering](https://github.com/dm17ryk/klogg/wiki/Search-and-Filtering).

## New lines appear but search results stop updating

Follow controls the viewed position; Auto-refresh controls repeated filtering. File monitoring or polling detects changes. Check all three. Network filesystems may require polling when native notifications are unreliable.

If the file was replaced or truncated, earlier results can be stale and the view may reset. Re-run scoped analysis after changing the file or its encoding. See [Live Logs and Rotation](https://github.com/dm17ryk/klogg/wiki/Live-Logs-and-Rotation).

## Analysis is partial or navigation is disabled

Regex Lab and Value Counts expose scope, limits, job state, and freshness. A capped, cancelled, expired, or source-changed result is not equivalent to a complete scan of the whole file. Inspect the status/reason and the denominator before interpreting percentages or totals.

If the source was rewritten, closed, or reinterpreted, old locations may no longer be valid. Reopen the intended source and evaluate a fresh job. A larger table page is not a request to rescan a larger source scope.

## A preview does not match or shows a decode error

Confirm the definition is enabled and selected, the detector regex matches the actual line, and the selected buffer capture exists. Match offset/width units and the configured representation to your sample. A preview of a single source line cannot automatically reconstruct a message split across many timestamped records.

Check reusable block dependencies and the current schema/runtime compatibility notes. Prefer the validated minimal examples in [Message Previews](https://github.com/dm17ryk/klogg/wiki/Message-Previews) when developing a new definition. The planned Wireshark backend is not part of this documented implementation.

## A communication stream will not open or resume

Check device presence, endpoint settings, current ownership by another program, and whether the selected tab is the intended session. A paused session's Play/Resume path can reopen its endpoint; do not assume the underlying connection remained open while paused. Check diagnostics and counters after resuming.

A receive buffer, a line-oriented presentation log, and an exact wire recording have different fidelity. See [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams).

## An action or automatic reply does not run

Inspect the selected action, required parameters, payload validation, intended destination, connection state, Actions state, and per-tab Auto responses state. Definitions alone do not establish that a tab is eligible to send. Repeated sends and response-triggered actions can also be cancelled or superseded by state changes.

Use [Actions and Parameters](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters) and [Automatic Responses](https://github.com/dm17ryk/klogg/wiki/Automatic-Responses) to inspect the actual gates and current JSON semantics. Test with a benign endpoint and synthetic messages before enabling a large response set.

## A script, plugin, or scenario fails

Check the configured interpreter/executable and dependencies, then inspect the script/plugin job diagnostics. A plugin that failed may require explicit restart. A queued job is not a finished job; poll the correct job surface.

For Android, confirm the configured ADB executable and device state. For syslog, confirm bind address/port, filtering, permitted senders, and whether a test packet reaches the machine. For scenarios, validate suite/mapping files before execution, then inspect the report and artifacts.

Do not merge stderr into stdout when parsing CLI JSON. Keep the native command response envelope separate from any later asynchronous job status.

## A saved project is missing data

Keep its `.cilogproj` manifest and referenced snapshot folder together. Original logs are referenced, not copied. Check moved paths and temporary downloads/extractions. A restored device context does not guarantee the device can be reopened. See [Projects and Configuration](https://github.com/dm17ryk/klogg/wiki/Projects-and-Configuration).

## Collect useful diagnostics

Record the version/commit, OS/architecture, source encoding, relevant settings, reproduction steps, expected/actual behavior, and a small sanitized input. For a crash, retain the generated diagnostics and review what you share. For a development build, use the repository's artifact collection scripts.

Use [Support and Reporting Issues](https://github.com/dm17ryk/klogg/wiki/Support-and-Reporting-Issues). Include the exact error and operation, rather than a screenshot of an empty result alone.


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
