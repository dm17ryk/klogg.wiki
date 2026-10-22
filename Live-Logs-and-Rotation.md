# Live Logs and Rotation

CILogg can keep an open disk log up to date while another program writes it. Three controls affect different parts of that workflow: file monitoring detects changes, **Follow File** keeps the view at the tail, and **Auto-refresh** updates the active search results.

| Control | Purpose | Where |
|---|---|---|
| Filesystem monitoring / polling | Notice that the open source changed and index its new content | **File > Preferences... > File** |
| **Follow File** | Keep the view at the end as content arrives | **View > Follow File**, toolbar, **F**, or **F10** |
| **Auto-refresh** | Search appended content and update the filtered result | Search-bar toggle; default shortcut **8** while a log pane has focus |

Following the tail does not by itself enable search auto-refresh. File changes can still be detected while Follow is off, allowing you to read an earlier part of an actively written file.

## Watch a growing file

1. Open the path that the producer is actively writing, such as `application.log`.
2. In **Preferences > File**, leave **Enable filesystem change monitoring** enabled. Enable polling as needed for the filesystem you use.
3. Run a useful filter, such as `ERROR|WARN` with regex enabled.
4. Enable the search bar's **Auto-refresh** if you want newly appended matches to appear in the lower pane.
5. Enable **View > Follow File** or press **F/F10** to keep the view at the tail.
6. Turn Follow off when you want to read a stable earlier location. Row navigation such as Up/Down also disables follow so you can inspect history.

Newly appended lines are indexed without treating the entire file as new. With Auto-refresh active, the current result is extended as additional matching lines arrive. Without it, the existing filter result is not a complete search of subsequently appended content; run Search again when you need an updated result.

Enabling Auto-refresh with a nonempty expression starts a fresh compiled search. Editing the expression or its matching/context controls suspends the old automatic search until you run the updated one. This prevents an edited expression from silently being applied as if it were the previous completed filter.

### Follow on load and follow on scroll

- **General > Follow file on load** enables Follow for newly opened files. It is off by default.
- **File > Turn on follow on scroll past the end** allows scrolling beyond the bottom to enter Follow. It is on by default and can be disabled if it is easy to trigger accidentally.
- **Ctrl+End** or **Shift+G** moves to the bottom; repeating the command while already there can enter Follow.
- The command-line `--follow` option can follow initially opened files. See [Command Line](https://github.com/dm17ryk/klogg/wiki/Command-Line-Interface).

At least one monitoring method must be enabled. If both filesystem monitoring and polling are disabled, Follow File is disabled too. Reloading manually remains available through **View > Reload** and the platform Refresh shortcut, commonly F5 on Windows/Linux.

## What happens on rotation or replacement

Disk logs commonly rotate by renaming the old file and creating a new file at the same path. CILogg tries to follow the **name you opened**, so that `application.log` continues to mean the producer's current `application.log` rather than a renamed historical file.

The source checks file identity as well as size/content. When identity changes, CILogg reloads the file and treats it as replaced even if the new bytes happen to equal the old bytes. Changed content in an already indexed region is also treated as a truncation/replacement and triggers a full reindex.

| Change | Expected handling |
|---|---|
| Rows appended to the same source | Extend the line index; extend the active search if Auto-refresh is running |
| File shortened or existing content overwritten | Reindex, invalidate the old search results, and clear marks |
| A new file replaces the opened path | Reload/reindex the new identity at that path; invalidate old row-based state |

The search status can display **File truncated on disk**. With Auto-refresh armed, a truncated source is searched again after loading completes. Otherwise, run the search again yourself. Old marks are cleared because their source line locations no longer refer to the same content.

Rotation notifications and file identities depend on the operating system and filesystem. If a source appears stale after rotation, use Reload and inspect the current path and contents. Do not assume that a retained result tab represents a frozen copy of a replaced source; export evidence before rotation when you need to preserve it.

This is disk-file monitoring. Rotating an active COM capture with **Start new file** is a separate workflow described in [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams).

## Tune monitoring for a network share

Some network shares, remote mounts, and sftp-mounted directories do not deliver reliable native change notifications.

1. Open **File > Preferences... > File**.
2. Enable **Enable polling**.
3. Set **Polling interval (ms):** to balance update delay against repeated checks. The default interval is **2000 ms**; the dialog accepts **10–3,600,000 ms**.
4. Append a recognizable line from the producer and confirm that it arrives in the main pane.
5. Check Follow and Auto-refresh separately if the file updates but the tail or result does not move.

Native monitoring defaults on. Polling additionally defaults on for Windows and off for other platforms. Both can be enabled together. If native watch registration fails while native monitoring is requested, the watcher can force fallback polling even when the polling checkbox is off.

### Full versus fast modification detection

**Use fast modification detection** is off by default.

- With it off, CILogg checks the hash of the already indexed portion to distinguish an append from modification of old content. This is more thorough but can involve substantial reading on a large or slow source.
- With it on, CILogg checks the first and last parts instead. It can reduce repeated reading but can miss changes confined to the middle of the file.

Enable fast detection only when that tradeoff fits how the producer writes logs. For a producer that rewrites existing records, the more thorough mode gives stronger change detection. A longer polling interval can reduce checking frequency without weakening which portions are checked.

On Windows, **Advanced > Keep file closed (file reload required)** reduces how long CILogg holds the file open. Consider it when another program needs to replace or rotate a file and the open handle matters. Close and reopen the tab after changing it: despite the control's reload wording, the current source reads this policy when the file-data object is created. It does not eliminate reading or guarantee every producer's rotation behavior.

## Explain a stale result

| Symptom | Check |
|---|---|
| Main pane never sees appended content | Filesystem monitoring, polling, the opened path, and whether the producer has flushed the data |
| Main pane updates but does not stay at the bottom | Follow File |
| Main pane grows but lower results stay unchanged | Auto-refresh, or rerun Search |
| Auto-refresh appears enabled but results stop at a fixed count | **Advanced > Maximum matches**; a reached limit suspends incremental result updates |
| Text changes in the middle are missed | Disable fast modification detection and reload |
| Marks disappear after replacement | Expected invalidation of old source locations |

When **match limit reached; auto-refresh suspended** is shown, the result is deliberately capped. Raise/clear the limit and rerun the search; toggling Auto-refresh off/on also starts a fresh search. The Auto-refresh button's checked state alone does not establish that an unlimited scan is current.

For encoding and other responsiveness options, continue with [Settings and Performance](https://github.com/dm17ryk/klogg/wiki/Settings-and-Performance).

## Source references

- [Monitoring, hash-check tradeoffs and changing-file documentation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/DOCUMENTATION.md#browsing-changing-log-files)
- [File-identity replacement and reindex decisions](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/logdata/src/logdata.cpp)
- [Native monitoring and polling fallback](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/filewatch/src/filewatcher.cpp)
- [Auto-refresh state, truncation handling, and capped-result status](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/crawlerwidget.cpp)
- [Default monitoring/follow settings](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/settings/include/configuration.h), [polling validation and platform controls](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/optionsdialog.cpp), and [follow shortcuts](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/settings/src/shortcuts.cpp)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
