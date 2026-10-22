# Quick Start

This walkthrough takes you from opening a log to producing a focused, reusable investigation. It uses ordinary text logs and the current desktop interface.

## 1. Install and launch

Download a package for your system from [GitHub Releases](https://github.com/dm17ryk/klogg/releases). Follow [Installation](https://github.com/dm17ryk/klogg/wiki/Installation) if you are choosing between an installer, portable archive, AppImage, DEB/RPM, or macOS package.

Launch CILogg from your desktop, or pass one or more files on the command line:

```text
cilogg application.log
cilogg application.log service.log
```

If you launch without files, session settings determine whether previous documents reopen. A missing file is different from an empty file; check the selected tab and file path before starting a search.

## 2. Open a sample log

Choose **File → Open** or drag a log from your file manager. You can also save these synthetic lines as `application.log` and open it:

```text
2026-10-19 10:00:00 INFO request=100 operation=start
2026-10-19 10:00:01 WARN request=100 retry=1
2026-10-19 10:00:02 ERROR request=100 code=TIMEOUT
2026-10-19 10:00:03 INFO request=101 operation=start
2026-10-19 10:00:04 INFO request=101 operation=complete
```

The upper pane is the source view; the lower pane is the filtered view. The search field controls the filtered results. If characters look wrong, select the correct encoding before interpreting the data. See [Opening Files](https://github.com/dm17ryk/klogg/wiki/Opening-Files).

## 3. Find important events

Enter `ERROR` in the search field and run the search. For an exact-text task, use fixed-string mode. To include several event types in regex mode, use:

```regex
WARN|ERROR
```

You should see the warning and timeout rows in source order. Now search for `request=100` to investigate the complete visible sequence for that request. Search results identify lines; they do not automatically establish a distributed trace or request/response correlation.

Use [Search and Filtering](https://github.com/dm17ryk/klogg/wiki/Search-and-Filtering) to learn regex, logical combinations, match context, result modes, and Quick Find.

## 4. Keep useful evidence

Mark an important row using the mark gutter or `m` while the log view has focus. Marks help you return to evidence while changing the search. Check the filtered-view mode: a view showing marks and matches may contain rows that do not match the current pattern.

For several nonadjacent rows, use Ctrl-click. Ctrl+Shift-click adds a range. Explicit Copy or Save selected uses the selected rows rather than all rows between the first and last selection. Wrapped continuations still belong to their original physical row.

The full selection and export behavior is documented in [Navigation and Selection](https://github.com/dm17ryk/klogg/wiki/Navigation-and-Selection).

## 5. Add visual emphasis

Use a highlighter set for repeated event categories such as severity. Use color labels for a particular request ID or identifier you are tracking temporarily. These tools change display emphasis; they do not remove source content or make an error disappear from search.

See [Highlighting and Labels](https://github.com/dm17ryk/klogg/wiki/Highlighting-and-Labels) for rule precedence, captures, and import/export.

## 6. Inspect captures and counts

Open **Tools → Regex Lab** to experiment with a capture such as:

```regex
request=(?<request>[0-9]+)
```

Choose a source/scope and evaluate it. Inspect the captured values and their source locations. Run Value Counts when you want exact frequencies for a selected capture. Read [Regex Lab](https://github.com/dm17ryk/klogg/wiki/Regex-Lab) and [Value Counts](https://github.com/dm17ryk/klogg/wiki/Value-Counts) before interpreting missing/empty captures, occurrence counts, capped results, or stale source state.

## 7. Follow a live file

If the application continues to write to the file, enable Follow to keep the view near new data. Auto-refresh controls ongoing search updates. File monitoring or polling must be enabled for updates to be detected.

A live tail, a paused communication session, and a frozen analysis scan have different lifecycles. See [Live Logs and Rotation](https://github.com/dm17ryk/klogg/wiki/Live-Logs-and-Rotation) and [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams).

## 8. Save a reusable workspace

Use **File → Save project…** to save a `.cilogproj` manifest with a sibling configuration snapshot folder. Keep them together. A project references source log files; it does not copy the logs into an evidence bundle. See [Projects and Configuration](https://github.com/dm17ryk/klogg/wiki/Projects-and-Configuration).

## Where to go next

For message formats, start with [Message Previews](https://github.com/dm17ryk/klogg/wiki/Message-Previews). For devices, start with [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams). For repeatable workflows, use [Actions](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters), [Python](https://github.com/dm17ryk/klogg/wiki/Python-Scripting), [Scenarios](https://github.com/dm17ryk/klogg/wiki/Scenarios-and-Test-Automation), or [MCP](https://github.com/dm17ryk/klogg/wiki/MCP-and-AI-Clients).

Source references: [viewer documentation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/DOCUMENTATION.md), [selection](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/discontiguous-selection.md), [project format](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/CONFIGURATION_EXPORTS.md).


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
