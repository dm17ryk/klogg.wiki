# Plugin Development

CILogg plugins are executable packages using a newline-delimited JSON-RPC 2.0 protocol over stdin/stdout. They run outside the viewer process. You can write one in any language that implements protocol version 1; the repository provides Python and C++17 helpers.

This chapter documents the current contract at commit `ca4c6074fea48643810ff6d92182146c427f1b65`. For installation, lifecycle and storage controls, see [Plugins](https://github.com/dm17ryk/klogg/wiki/Plugins). For complete live-source examples, see [Android Logcat and Syslog](https://github.com/dm17ryk/klogg/wiki/Android-Logcat-and-Syslog).

## Current capabilities and boundaries

| Manifest capability | Host contract |
| --- | --- |
| `tool` | Invoke an action, return JSON, report progress, and update bounded native panels |
| `datasource` | Open a stream and deliver UTF-8 text records to a host-managed live capture |
| `converter` | Read `input_path`, write the assigned `output_path`, and complete before the host opens the output |

A plugin may declare several capabilities. Its actions each name one declared capability. Current plugin output consists of JSON results, progress, panels, text streams and converter files. There is no protocol-v1 method to register a new preview decoder, embed an arbitrary web interface in a panel, or exchange an unbounded binary stream.

A Wireshark/TShark backend, multiline protocol engine and new scripted message-decoder capability are **planned**, not supported SDK capabilities at this revision. The current [JSON preview language](https://github.com/dm17ryk/klogg/wiki/Message-Previews) is available separately. Native LogSquirl plugin libraries must be ported to this process protocol; they are not directly loadable host extensions.

## Build a small Python tool

Create a folder containing:

| File | Purpose |
| --- | --- |
| `plugin.json` | Package identity, launch command, actions and form definitions |
| `main.py` | Your implementation |
| `cilogg_plugin.py` | A copy of `plugins/sdk/python/cilogg_plugin.py` from the matching source revision |

Python 3.9+ is required. The SDK itself uses only the standard library. Keep any additional dependencies explicit and package or install them for the Python runtime that CILogg actually launches.

Use this complete `plugin.json`:

```json
{
  "id": "org.example.hello",
  "name": "Hello Tool",
  "version": "1.0.0",
  "protocol_version": 1,
  "capabilities": ["tool"],
  "executable": "python",
  "arguments": ["main.py"],
  "configuration": [],
  "actions": [
    {
      "id": "hello",
      "label": "Hello Example",
      "capability": "tool",
      "fields": [
        {"id": "name", "label": "Name", "type": "text", "default": "world"}
      ]
    }
  ]
}
```

Use this `main.py`:

```python
from cilogg_plugin import Job, JsonObject, Plugin

plugin = Plugin()


@plugin.action("hello")
def hello(job: Job, arguments: JsonObject) -> JsonObject:
    job.check_cancelled()
    message = f"Hello, {arguments.get('name', 'world')}!"
    job.panel("hello", "Hello Tool", [{"type": "text", "text": message}])
    return {"message": message}


if __name__ == "__main__":
    plugin.serve()
```

Install the folder with **Plugins → Manage Plugins… → Install Folder…**, enable it and invoke **Hello Example**. CILogg launches the process with the package as its working directory, so the default `Plugin()` finds `plugin.json`. The SDK responds to initialization, dispatches actions on worker threads and correlates the completion response.

Do not print application diagnostics to stdout: stdout belongs to the protocol. Use stderr, for example `print("diagnostic", file=sys.stderr, flush=True)`, or a protocol `log` notification. Never include secrets or raw sensitive payloads in diagnostics.

## Manifest and form reference

`executable` is a package-relative path or the special value `python`; it is not a shell command. Each item in `arguments` is a separate argument. On Windows, a package executable without a suffix receives `.exe`.

IDs must start with a lowercase ASCII letter or digit, contain only lowercase ASCII letters/digits/dots/underscores/hyphens, and be at most 128 characters. Use a reverse-domain identifier that you control. Versions use a three-part form such as `1.0.0` with an optional supported suffix. `protocol_version` must be `1`.

Manifests, protocol messages and CLI plugin JSON requests are bounded to 1 MiB. Manifest forms are flat, with at most 64 fields, and at most 128 actions. Each field has `id` and `type`, usually `label`, plus optional `required`, `default`, numeric `minimum`/`maximum`, and `choices` for a choice field. Supported field types are:

| Type | Value and GUI use |
| --- | --- |
| `text`, `multiline` | String input |
| `secret` | Masked string input with clear/preserve behavior |
| `number`, `integer` | Numeric value with optional bounds |
| `boolean` | Boolean checkbox value |
| `choice` | One of a nonempty `choices` array |
| `file`, `directory` | String path with a native browse control |

Persistent `configuration` fields are separate from an action's `fields`. Python receives current configuration through `plugin.configuration` and an assigned persistent state directory through `plugin.config_directory`. The C++ helper exposes `configuration()`. A host `configure` notification replaces the active configuration object, so read the current object when starting work instead of assuming a startup copy remains current.

Use `type:"secret"` for credentials. Omitted values preserve a previously configured secret; an empty string clears it. The host masks/redacts its own configuration output, but local settings are not encrypted credential storage and your plugin must redact its own output as well.

`enabled_by_default:true` is honored only for valid shipped plugins when the user has no saved choice. User-installed packages cannot enable themselves. An installed update of a shipped plugin retains the host's existing default/choice behavior.

## Write a live source

Declare `datasource` in the manifest and on the stream action. With the Python SDK, a bounded source action can look like this fragment:

```python
@plugin.action("start")
def start(job: Job, arguments: JsonObject) -> JsonObject:
    with job.stream() as stream:
        for index in range(10):
            job.check_cancelled()
            stream.write([f"DEMO record={index}"])
            job.progress((index + 1) / 10)
    return {"records": 10}
```

This fragment assumes the surrounding imports, `plugin = Plugin()` and `plugin.serve()` from the tool example, and a corresponding manifest action. The context manager closes the stream on exit.

For a real source, collect sensible bounded batches rather than one enormous record or an unlimited list. The 1 MiB limit applies to the complete encoded JSON-RPC message, including JSON escaping and envelope fields. Split before reaching that size. The host appends each UTF-8 record and a newline to its capture file; normalize embedded line/control characters yourself if each incoming message must remain one physical capture row.

`stream.write()` waits for acknowledgement. Do not bypass this wait or continuously enqueue notifications while the capture filesystem is slow. Total pending stream traffic is bounded to 8 MiB, and the protocol reader must keep processing acknowledgements and cancellation while jobs run.

Ordinary Python writes check cancellation immediately. For a batch already collected from an external source, `stream.write(records, finish_on_cancel=True)` can finish that batch during job cancellation. The opt-in limits cancellation credit/ack waits to one second and still honors stream stop and plugin shutdown. It is not permission to continue collecting new data indefinitely after cancellation.

## Implement a converter

Declare a `converter` action. CILogg supplies an absolute `input_path` from the selected file context, or accepts the action's input argument, and assigns `output_path` under managed capture storage. The output path is host-controlled even if the caller supplies another value.

Read the input and write only the assigned output. Check cancellation inside long loops. Complete the invoke request only after closing/flushing the output. The host opens the output only after successful completion. Never overwrite the input file.

Converters share capture storage limits. The host reserves capacity and monitors the output during execution. A storage violation terminates the process and retains partial output. The monitoring is not a sandbox quota; do not depend on it to contain arbitrary writes by your code.

## Wire protocol reference

Stdin and stdout carry UTF-8 JSON objects, one per newline, with JSON-RPC `"jsonrpc":"2.0"`. They are not the length-prefixed frames used by CILogg's internal regex worker. Send diagnostics separately on stderr.

Host requests:

| Method | Contract |
| --- | --- |
| `initialize` | Parameters: `protocol_version`, `plugin_id`, `configuration`, `config_directory`, `max_message_bytes`, `max_pending_bytes`. Return an object with matching `plugin_id`, `protocol_version`, capabilities, actions and configuration fields. |
| `invoke` | Parameters: `job_id`, `action`, `arguments`, `context`. Respond to the same JSON-RPC request ID when the action completes or fails. |

The initialization capabilities array must agree with the manifest. Action/configuration descriptions must pass the host's validation. The Python SDK returns these descriptions from its manifest automatically. Do not advertise capabilities the host version does not understand.

Host notifications:

| Method | Parameters / required handling |
| --- | --- |
| `configure` | `configuration`; replace active configuration |
| `cancel` | `job_id`; stop the identified job cooperatively |
| `shutdown` | Stop jobs, close external resources/windows and exit |
| `stream/opened` | `stream_id`; opening handshake completed |
| `stream/ack` | `stream_id`, `sequence`; acknowledge exactly that batch |
| `stream/stop` | `stream_id`; stop writing to that source |

Plugin notifications:

| Method | Parameters |
| --- | --- |
| `progress` | `job_id`, `value` in `0..1` |
| `panel/update` | `job_id`, `panel` with `id`, `title`, `elements` |
| `stream/open` | `job_id`, plugin-generated `stream_id` |
| `stream/data` | `stream_id`, `sequence` starting at `0`, `records` array of strings |
| `stream/close` | `stream_id` |
| `log` | `message` |

For streams, wait for `stream/opened` before data. Increment the sequence only after the matching acknowledgement. The host acknowledges after writing and flushing the capture file. Do not blindly retry a sent batch whose acknowledgement was lost; the protocol requires the expected next sequence, not duplicate delivery.

The host context includes stable window/tab identifiers and `filePath` for a file target. Treat it as invocation context, not a live object reference into GUI memory. The public CLI/MCP invocation returns a host job promptly; the plugin's invoke response completes that asynchronous job later.

Initialization has a ten-second deadline and shutdown a three-second deadline. Keep protocol dispatch responsive while action work runs. On Python, the SDK has a reader and per-job workers; blocking the reader prevents cancel/ack/shutdown handling. Check `job.check_cancelled()` and use interruptible waits around external I/O.

## Native panels and external windows

Panels support plain text and native controls:

| Element `type` | Fields |
| --- | --- |
| `text` | `text` |
| `table` | `columns`, `rows` |
| `progress` | `value` |
| `button` | `label`, `action`, optional `arguments` |

Panel IDs are scoped to the plugin. Reusing an ID updates its dock. The panel remains in the originating window. Bounds include at most 64 elements per update, 32 panels per window, and tables of at most 64 columns, 1,000 rows and 4,096 cells across the update. Paginate or summarize large device inventories rather than assuming arbitrary GUI capacity.

For your own external UI, follow `plugins/sdk/python/external-window`: Tk runs on the main thread while protocol reading and jobs use workers. The external window belongs to the plugin process, not the host panel system. Close it on shutdown and keep the transport responsive.

## C++17 helper

Start from `plugins/sdk/cpp/template`. The header `cilogg_plugin.h` implements the helper inside your executable; it does not link a CILogg host library. The template links Qt Core and supports the Qt5/Qt6 discovery pattern in its CMake file.

Set `CILOGG_PLUGIN_SDK_DIR` to the absolute directory containing `cilogg_plugin.h` and build out of tree. For example, after selecting the appropriate Qt/compiler environment:

```console
cmake -S plugins/sdk/cpp/template -B build_root/plugin-template -DCILOGG_PLUGIN_SDK_DIR=/absolute/path/to/plugins/sdk/cpp
cmake --build build_root/plugin-template --config Release
```

Package the resulting executable, its runtime dependencies and `plugin.json` together. The helper provides action registration, `Job::check()`, progress/panel notifications and `openStream` / `writeStream` / `closeStream`. Inspect the pinned header for the language-specific API; do not assume every Python convenience argument exists in C++.

## Package and publish

Installable folders and ZIPs need `plugin.json` at the package root. Include the SDK module in Python packages and all required native dependencies in executable packages. Reject or avoid links and escaping/ambiguous paths; the host validates these on every platform. Build separate native packages where OS/architecture require them.

The repository's self-contained example packager is:

```console
python scripts/plugins/package_examples.py --output build_root/plugin-packages
```

A catalog has `schema_version:1` and a `plugins` array. Each entry includes `id`, `name`, `version`, `protocol_version`, `os` (`windows`, `linux`, `macos`), `arch` (the Qt build architecture, such as `x86_64` or `arm64`), HTTPS `url` and nonempty `sha256`.

Upload ZIPs to a release first. The example publication workflow can generate a catalog with:

```console
python scripts/plugins/package_examples.py --output build_root/plugin-packages --published-base-url https://github.com/dm17ryk/klogg/releases/download/YOUR_TAG
```

That publication mode downloads the published assets and checks their checksums against the generated packages. Publish the resulting `plugins.json` only after assets exist and verification succeeds. Do not advertise missing assets or blank checksums. Catalog `entry_id` values used during installation are generated by the host from fetched entries, not a field an author needs to fabricate.

## Verification and debugging workflow

Use synthetic data for development. Exercise a small successful action, an invalid argument, cancellation, source-tab closure, slow capture writes, a missing runtime dependency and explicit restart after failure. For converters, check that the original input remains unchanged and that failed output is not opened as successful.

Repository developers can run the documented example checks in a suitable source/build environment:

```console
python -m unittest discover -s tests/plugins -v
python tests/plugins/host_integration.py --build build_root/output/RelWithDebInfo --artifacts build_root/plugin-integration
```

The integration harness requires a built/deployed application.

If a plugin never becomes ready, check stdout for non-protocol output, its initialization response, matching identity/capabilities, Python/runtime dependencies and the ten-second deadline. If it freezes during a stream, check that the reader still handles acknowledgements. If it cannot recover, inspect Manage Plugins diagnostics and explicitly restart it.

## Source reference

- [SDK and package guide](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/plugin-sdk.md)
- [Python SDK](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/sdk/python/cilogg_plugin.py)
- [Generated source example](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/examples/generated-source/main.py) and [manifest](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/examples/generated-source/plugin.json)
- [C++ helper](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/sdk/cpp/cilogg_plugin.h) and [template](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/sdk/cpp/template)
- [Manifest/form validation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/plugins/src/pluginmanifest.cpp)
- [Process/initialization protocol](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/plugins/src/pluginprocess.cpp)
- [Host streams, converters and jobs](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/plugins/src/pluginmanager.cpp)
- [Panel rendering and bounds](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/pluginuicontroller.cpp)
- [Reproducible example packager](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/scripts/plugins/package_examples.py)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
