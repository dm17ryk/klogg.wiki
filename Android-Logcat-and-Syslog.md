# Android Logcat and Syslog

CILogg ships two process plugins for collecting live logs: **ADB Logcat** for Android devices and **Syslog Server** for UDP messages. Both are preinstalled and enabled by default, use the normal plugin job/cancellation system, and write retained host-managed captures that you can search like ordinary log files.

This chapter describes commit `ca4c6074fea48643810ff6d92182146c427f1b65`. Both plugins require Python 3.9+. ADB Logcat also requires Android SDK platform-tools. See [Plugins](https://github.com/dm17ryk/klogg/wiki/Plugins) for runtime setup, storage limits, installation and restart behavior.

## Start an Android logcat capture

1. Install Android platform-tools and connect a device or start an emulator. Enable and authorize USB debugging on the device where applicable.
2. Open **Plugins → Manage Plugins…**, select **ADB Logcat**, and use **configure**. Set **ADB executable** to the native `adb`/`adb.exe`, or leave it empty for discovery. Optionally set a default device serial.
3. Choose **Plugins → List ADB Devices**. The panel shows serial, state and description, with capture buttons for ready devices and **Refresh devices**.
4. Click a device's capture button, or choose **Plugins → Start ADB Logcat** and enter a listed serial. Select a format/buffer and optional filters.
5. Inspect the new live capture tab. Start more jobs to collect independent devices in separate tabs.

An empty action serial uses the configured default, or ADB's own device selection. If more than one device is available, an explicit serial makes the intended target clear. Large device panels cap capture buttons to fit host panel bounds; use the Start action with a listed serial for additional devices.

With no configured path, discovery checks `ANDROID_HOME`, `ANDROID_SDK_ROOT`, common SDK locations and PATH. On Windows, configure the native platform-tools `adb.exe`: `.bat` and `.cmd` wrappers are rejected. Device serials and filter values are passed as separate literal process arguments with shell execution disabled.

### Logcat options

| Option | Supported values |
| --- | --- |
| Device serial | A listed device serial; empty uses configured/ADB default selection |
| Log format | `threadtime` (default), `time`, `brief`, `long`, `process`, `raw`, `tag`, `thread` |
| Log buffer | `default`, `main`, `system`, `radio`, `events`, `crash`, `all` |
| Filters | Space-separated `tag:priority` values, such as `DemoTag:D *:S` |

Supported priority characters are `V`, `D`, `I`, `W`, `E`, `F`, `S` and Android's `*` default-priority character. `A` is rejected. Keep filters in Android logcat form; they are not CILogg regexes. You can apply a viewer search after capture independently of these source-side filters.

For example, `DemoTag:D *:S` requests debug-or-higher output from one tag and silences others. `*:I` requests info-or-higher for all tags. The plugin includes existing device logs and never clears the device's log buffers.

Logcat formats can affect the physical shape of output. For example, a long-format event can span several rows. Current [Message Previews](https://github.com/dm17ryk/klogg/wiki/Message-Previews) still parse one raw line at a time; a multiline protocol engine is planned separately.

### Stop or recover logcat

Cancel the plugin job or close its capture tab to stop that job's logcat process. The plugin leaves the ADB server running. Batches are bounded, with idle and final-partial-batch flushing, so a quiet source does not need to fill a large batch before delivery.

A disconnect or command failure is reported in job details. Reconnect and start a new capture job. If the plugin process itself has failed, explicitly restart it in Manage Plugins before starting again. Existing capture data survives.

## Start a local syslog receiver

1. In Manage Plugins, select **Syslog Server** and configure message encoding, annotated/raw output, maximum severity and allowed senders.
2. Choose **Plugins → Start Syslog Server**.
3. For an initial local check, use numeric bind address `127.0.0.1`, UDP port `5514`, and optionally message count `1`.
4. Send a synthetic local UDP message to that address/port. The capture opens in a live tab and the status panel reports the listener.
5. Cancel the job or close its capture tab when finished.

The normal default is **127.0.0.1:514**, accepting local traffic only. Port `514` may require privileges on Unix systems, so `5514` is convenient for an unprivileged local exercise. The bind value must be a numeric IPv4 or IPv6 address; a hostname such as `localhost` is not accepted by the action.

For a manual synthetic test after starting the local listener, run the following in a Python 3 interpreter:

```python
import socket

message = b"<14>1 2026-01-01T00:00:00Z demo-host demo-app 42 DEMO - device online"
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sender:
    sender.sendto(message, ("127.0.0.1", 5514))
```

This example uses invented host/application names.

### Receive from another device

Bind explicitly to the computer's LAN-interface address, `0.0.0.0` for all IPv4 interfaces, or `::` for IPv6. The IPv6 listener is IPv6-only in the current implementation. Point the sending device to this computer's reachable address and selected UDP port, and allow that UDP port through the relevant firewall.

Configure **Allowed sender IPs/CIDRs** before accepting remote traffic. Entries can be separated by commas or whitespace. An empty allowlist accepts every reachable sender. UDP syslog has no sender authentication; an IP/CIDR restriction is a receive filter, not authenticated sender identity. Restrict the bind/interface and surrounding network access to the intended senders.

### Syslog configuration and action fields

| Setting | Values / behavior |
| --- | --- |
| Message encoding | `utf-8`, `latin-1`, `cp1252`; invalid bytes are replaced during decoding |
| Capture format | `annotated` or `raw`; annotated is default |
| Maximum severity | `0..7`, accepting severities numerically at or below the maximum |
| Allowed senders | IP addresses and CIDR networks; empty accepts all reachable senders |
| Listen address | Numeric IPv4/IPv6 address; default `127.0.0.1` |
| UDP port | `1..65535`; default `514` |
| Messages | `0` for unlimited, otherwise an accepted-message limit up to `1000000` |

Severity numbers are `0 emergency`, `1 alert`, `2 critical`, `3 error`, `4 warning`, `5 notice`, `6 info`, `7 debug`. A maximum of `4` accepts emergency through warning. Plain messages with no recognized priority remain accepted when severity filtering is enabled. Sender/severity-rejected messages do not count toward the accepted-message limit.

### How syslog records are displayed

Each UDP datagram becomes one capture record. Annotated output adds UTC reception time, sender IP/port, facility, severity and detected format before the complete received message. It recognizes RFC 3164 legacy and RFC 5424 header shapes; plain or malformed messages remain available with unknown metadata. This header recognition is not a claim of complete protocol validation.

Raw output omits the host annotations. Both modes strip trailing CR/LF/NUL framing and render embedded control characters as `\xNN`, keeping multiline datagrams in one capture row. Structured data and message text are retained, rather than discarded after header recognition.

The plugin uses bounded batches and host acknowledgements for capture writes. UDP itself has no acknowledgement/retransmission guarantee, so sustained overload can drop messages before capture. Do not treat a displayed count as proof that every network datagram was received.

Cancel the job, close its capture tab or disable the plugin to release the UDP port. Job cancellation can finish the already-received batch while the capture remains open; cancellation credit/ack waits are limited to one second. A closed stream or plugin shutdown still stops it.

## CLI and native MCP

Use the following IDs and actions with the existing running CILogg instance:

| Plugin | ID | Actions |
| --- | --- | --- |
| ADB Logcat | `org.cilogg.adb-logcat` | `devices`, `start` |
| Syslog Server | `org.cilogg.syslog-server` | `start` |

List devices:

```console
cilogg command --action invoke_plugin --plugin-id org.cilogg.adb-logcat --plugin-action devices
```

For a synthetic emulator selection, save `logcat-start.json`:

```json
{"serial":"emulator-5554","buffer":"all","format":"threadtime","filters":"*:I"}
```

```console
cilogg command --action invoke_plugin --plugin-id org.cilogg.adb-logcat --plugin-action start --json-file logcat-start.json
```

Replace the serial with an actual ready device. To configure a Windows ADB path, save `adb-config.json`:

```json
{"configuration":{"adb_path":"C:\\Android\\platform-tools\\adb.exe","serial":""}}
```

```console
cilogg command --action plugin_manage --plugin-operation configure --plugin-id org.cilogg.adb-logcat --json-file adb-config.json
```

For the local syslog example, save `syslog-start.json`:

```json
{"bind":"127.0.0.1","port":5514,"count":0}
```

```console
cilogg command --action invoke_plugin --plugin-id org.cilogg.syslog-server --plugin-action start --json-file syslog-start.json
```

Persistent syslog configuration can be supplied separately, for example `syslog-config.json` for a local-only synthetic exercise:

```json
{
  "configuration": {
    "encoding": "utf-8",
    "output": "annotated",
    "max_severity": 7,
    "allowed_senders": "127.0.0.1/32"
  }
}
```

```console
cilogg command --action plugin_manage --plugin-operation configure --plugin-id org.cilogg.syslog-server --json-file syslog-config.json
cilogg command --action get_plugin_job --plugin-job-id JOB_ID
cilogg command --action cancel_plugin_job --plugin-job-id JOB_ID
```

Replace `JOB_ID` with the returned job identifier. Apply configuration before starting a syslog job: the current job snapshots its configuration when it starts. For another window/tab, use the normal invocation selectors. Native MCP discovers these same plugin commands and calls the same Commander implementation; see [MCP and AI Clients](https://github.com/dm17ryk/klogg/wiki/MCP-and-AI-Clients).

## Analyze and retain a capture

Search, highlight and follow the live capture as with any file. Use [Regex Lab](https://github.com/dm17ryk/klogg/wiki/Regex-Lab) to inspect captures and [Value Counts](https://github.com/dm17ryk/klogg/wiki/Value-Counts) to count extracted tags/statuses. Analysis freezes a starting snapshot; new log records do not automatically enter an existing analysis job. Rerun when **Newer data available** appears.

Manage Plugins exposes **Open Captures Folder**, usage and **Storage Limits…**. Defaults are 1 GiB per file, 10 GiB total and a 512 MiB free-space reserve. Reaching a limit stops recording and retains existing data. Stopping a job does not delete its file, and restarting a plugin does not resume the old stream.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| ADB is not found | Configure the native executable or install platform-tools in a discoverable SDK/PATH location. |
| Device is unauthorized/offline | Authorize debugging, reconnect, refresh the device list, then select a ready device. |
| More than one device error | Pass the listed serial explicitly. |
| Logcat filter is rejected | Use `tag:priority` tokens; allowed priorities are `VDIWEFS*`, not `A`. |
| Syslog cannot bind | Check numeric address, local interface, port availability and privileges; try local port `5514`. |
| Remote syslog never arrives | Check bind interface/family, sender destination, UDP firewall and allowlist. Loopback does not receive remote packets. |
| Some severities are absent | Review maximum severity and whether the header has a recognized priority. |
| Data looks garbled | Select the sender's encoding; replacement characters can indicate decoding mismatches. |
| Recording stops during a long run | Inspect job details, disk/storage limits, device disconnects and plugin process state. |

## Source reference

- [ADB Logcat user guide](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/examples/adb-logcat/README.md), [manifest](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/examples/adb-logcat/plugin.json) and [implementation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/examples/adb-logcat/main.py)
- [Syslog Server user guide](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/examples/syslog-server/README.md), [manifest](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/examples/syslog-server/plugin.json) and [implementation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/examples/syslog-server/main.py)
- [Plugin lifecycle/storage guide](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/plugin-sdk.md)
- [Public CLI action names](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/cli.h)
- [Android ADB reference](https://developer.android.com/tools/adb) and [logcat reference](https://developer.android.com/tools/logcat)
- [RFC 3164](https://www.rfc-editor.org/rfc/rfc3164) and [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
