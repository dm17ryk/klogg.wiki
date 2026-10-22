# Communication streams

CILogg can capture a serial port to a log file, follow that file in a normal log tab, send reusable commands, and react to received lines. A communication session owns its connection, capture path, logging state, response counters, and Actions settings. You can keep several sessions open and choose a separate destination for manual sends.

This chapter covers the implemented serial/COM workflow. For outgoing payloads, continue with [Actions and parameters](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters); for receive-triggered behavior, see [Automatic responses](https://github.com/dm17ryk/klogg/wiki/Automatic-Responses). Opening a URL downloads a file for viewing; it does not create a serial communication session or an arbitrary network endpoint.

## Open a capture

1. Connect the serial device and choose **File > Open COM port...**.
2. Select **Port**. The list includes the operating system's available serial ports, with a description when available. A port already captured by CILogg is marked **in use** and cannot be selected in this dialog. If no ports are available, the list shows **none**.
3. Set **Baud**, **Data bits**, **Parity**, **Stop bits**, and **Flow control** to match the device. Flow-control choices are **None**, **RTS/CTS**, and **XON/XOFF**.
4. Choose **File**, or use **Browse...** to select a capture log. Its containing directory must exist and the file must be writable.
5. Optionally enable **Add timestamp to log**, choose a **Timestamp format**, and enable **Log transmitted data**.
6. Enable **Use this COM for actions** if you want this session available in the Actions window. New sessions opened with this option also start with automatic responses enabled; inspect the [response gates](https://github.com/dm17ryk/klogg/wiki/Automatic-Responses#enable-the-right-switches) before receiving data.
7. Click **Open**. CILogg opens the capture file in a tab and follows incoming additions.

The suggested filename contains the lower-case port name, baud rate, and local timestamp, for example `com7_115200_2026-10-22_14-30-00.log`. After you edit the path yourself, changing the port or baud does not overwrite that choice. Capture files are opened for append: selecting an existing file continues writing at its end.

**File > Preferences...** stores default serial settings, capture location, timestamp options, transmit logging, and the line ending used by the action editor. The Open dialog starts from those defaults. A command-line `open_com` request inherits omitted serial options from the same Preferences values.

## Inspect and search incoming data

The capture tab is a file-backed log view. Use the normal search, filtering, wrapping, highlighting, and follow controls while capture continues. **View > Follow File** controls whether the view follows appended text. It is separate from the connection state: moving away from the end of a file does not pause the serial port.

The status bar shows the active connected port and baud, such as `COM7 @ 115200`. An **(actions)** suffix identifies a session with Actions enabled. It does not identify the sole destination: several sessions may have that flag, and the **Action tabs** combobox chooses where manual actions go.

The **Encoding** menu changes how the current log file is decoded for display. It does not change serial settings, transmitted bytes, or automatic-response decoding. Basic action String sequences use Latin-1; response text matching also uses Latin-1. Use explicit byte sequences or an expression such as `utf8(...)` when the device requires another wire representation.

## Pause, play, and close

Right-click the communication tab, or use **File > COM port > connection**, for **Pause**, **Play**, **Start new file**, **Close**, **Actions enabled**, and **Automatic responses enabled**. The File submenu appears when there are open or paused communication sessions. The English source label is singular **COM port**; some existing documentation calls it “COM ports.”

| Operation | Connection and capture behavior | State retained |
| --- | --- | --- |
| **Pause** | Stops the capture worker, closes the serial port, flushes/closes the capture file, and retains a retryable session in the tab. No input is captured during the gap. | Capture path/settings, logging choice, and response counters. |
| **Play** | Reopens a paused session's configured port and appends to the same capture file. | Existing response counters; it does not replay missed input. |
| **Close** in the connection menu | Ends the communication session. The already captured file remains available as a log tab. | The file on disk; the live session is no longer available for sends. |
| Close the document tab | Closes the tab and its associated session. | Previously written capture contents remain on disk. |

Pause is a connection operation, not a promise to hold the port open. Play may be temporarily unavailable while the old worker is still closing. If you see **The paused stream is still closing**, retry after cleanup completes. A disconnected or unavailable device can also leave the capture open as a retryable paused session; reconnect the device and use Play.

Pausing or closing invalidates queued action and response work, and clears unfinished line data. Reopening does not revive those pending sends. Resume preserves response counts; starting a new session initializes them again. After an intentional Close, use **Open COM port...** to establish a new session.

## Start a new log file without reconnecting

Use **Start new file** while the connection is open to split a long capture into separate files:

1. Select the communication tab and choose **Start new file** from its context menu or connection submenu.
2. CILogg generates a fresh filename in the capture location, adding a numeric suffix when needed to avoid reusing an existing file.
3. A new log tab opens. The same serial session switches its output file to that tab; the previous file stays open for review.

Rotation keeps the connection and session-level response counters. It flushes the previous file and resets line-start handling and the response line buffer at the boundary. Avoid rotating in the middle of a protocol line when you need that line to trigger a response. The old tab is now historical; issue subsequent tab-targeted communication commands against the new tab ID, discovered with `get_info`.

Rotation requires an open connection. A paused session must be played first. CILogg reports errors if it cannot create, open, or switch to the next capture file.

## Logging, timestamps, and comments

Capture logging and communication are separate controls. `stop_logging` stops normal RX/TX capture-file writes while the connection continues receiving and observing data. Actions and eligible automatic responses can still operate. `start_logging` resumes writes; the missing interval is not reconstructed.

When timestamps are enabled, each received line begins with the configured timestamp followed by `[RX] - `. A line that arrives in several chunks gets one prefix at its start. With transmit logging enabled, outgoing payloads are recorded with `[TX] - ` and an optional timestamp; a newline is added to the TX log entry if needed. These prefixes are capture-file text, not bytes added to the device protocol.

`add_comment` writes a comment plus CRLF to the capture, with an optional ISO timestamp. Response comments also append to the capture. Explicit append operations are independent of the normal RX/TX logging switch, so disabling logging is not a guarantee that no comments will be written.

Sensitive typed action parameters cause outgoing payloads to be redacted in transmit observations and TX logging. Marking a parameter sensitive does not redact incoming data echoed by the device. See [parameter handling](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters#validate-and-remember-parameters).

## Control the same session from the CLI

These are PowerShell examples with synthetic paths and a sample port. Choose an existing writable directory and a real available port before running them:

```powershell
cilogg command --action open_com --port COM7 --file C:\Logs\bench.log --baud 115200 --data-bits 8 --parity none --stop-bits 1 --flow-control none --timestamps --log-transmits --use-for-actions
cilogg command --action get_info --pretty --require-running
```

Find the intended tab's `tabId` in the returned windows/tabs, then assign it:

```powershell
$tab = 'replace-with-tab-id'
cilogg command --action get_comm_status --tab-id $tab --pretty --require-running
cilogg command --action pause_comm --tab-id $tab --require-running
cilogg command --action play_comm --tab-id $tab --require-running
cilogg command --action stop_logging --tab-id $tab --require-running
cilogg command --action start_logging --tab-id $tab --require-running
cilogg command --action add_comment --tab-id $tab --text 'Begin measurement' --timestamp --require-running
cilogg command --action start_new_comm_file --tab-id $tab --require-running
```

Rediscover the new tab ID after rotation. To end an open connection, use `stop_comm` with its tab selector, or `close_com --port COM7`. `stop_comm` expects an open session; use the GUI connection **Close** for a paused session. `play_comm` is the preferred start/resume command; `start_comm` remains a compatibility alias. Both succeed when the target is already open, and `pause_comm` succeeds when already paused.

Tab-targeted commands normally accept either `--tab-id <id>` or `--window-index <n> --tab-index <n>`. Omitting selectors targets the current tab, so use stable IDs for repeatable work. `--require-running` prevents open commands from launching a new GUI; non-open commands already require a running instance.

`get_comm_status` reports `connected`, `paused`, `loggingEnabled`, `actionsEnabled`, `autoResponsesEnabled`, `autoResponsesActive`, `selectedForActions`, and `responseCounters` under `com`. `isActionsPort` is a compatibility alias for the per-tab Actions flag. An accepted command is not an acknowledgement from the device; inspect capture output or wait for an expected response.

## Troubleshooting and supported limits

| Symptom | Check |
| --- | --- |
| Open is disabled | Select an available, unused port, an existing capture directory, and a nonempty timestamp format when timestamps are enabled. |
| The connection becomes paused | Inspect the reported serial/file error, device availability, port ownership, and capture-file write access; then use Play. |
| Data is not appearing in the view | Check connection status, `loggingEnabled`, and Follow File separately. |
| Actions cannot be sent | Enable Actions for a connected tab and select it in **Action tabs**. |
| A response stopped firing after a toggle | Complete a fresh newline-terminated line; partial lines spanning eligibility changes cannot trigger replies. |
| `clear_comm` did not erase the capture | Its current implementation reloads the live view. It is not a separate buffer-clear facility. |

**Edit > Clear file...** is different from `clear_comm`: after confirmation it truncates the actual file on disk. For a fresh capture segment, use **Start new file**.

This serial workflow does not establish generic UDP, HID, or advanced Docklight endpoint support, a Wireshark backend, or communication dashboards. Those should not be inferred from the presence of serial actions or roadmap documents.

## Source references

This page was checked against source at commit `ca4c6074fea48643810ff6d92182146c427f1b65`; examples were checked against command parsing and implementation, without a hardware run.

- [Connection dialog and input checks](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/opencomportdialog.cpp)
- [Session lifecycle, buffers, and counters](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/streamsession.cpp)
- [Serial worker, append mode, timestamps, and logging](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/serialcaptureworker.cpp)
- [Capture naming and serial defaults](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/comportutils.cpp)
- [Menus, rotation, status, and Commander handlers](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/mainwindow.cpp)
- [English menu labels](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/mainwindowtext.cpp)
- [CLI syntax and validation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/cli.h)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
