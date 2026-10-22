# Plugins

CILogg process plugins add live data sources, file converters and tools. They run as separate executable processes and communicate with CILogg through protocol version 1. A single plugin can expose several actions and capabilities.

This chapter covers using plugins at commit `ca4c6074fea48643810ff6d92182146c427f1b65`. For authoring and the wire contract, see [Plugin Development](https://github.com/dm17ryk/klogg/wiki/Plugin-Development). For the two preinstalled log sources, see [Android Logcat and Syslog](https://github.com/dm17ryk/klogg/wiki/Android-Logcat-and-Syslog).

## What is available now

| Capability | What the host supports |
| --- | --- |
| `datasource` | Plugin writes batches of text records into a host-managed capture file, opened as a live tab |
| `converter` | Plugin receives an input path and a host-assigned output path; a successful output is opened in the viewer |
| `tool` | Plugin performs an action and can report a result, progress and native panel content |

ADB Logcat and Syslog Server are preinstalled and enabled by default. Demonstration plugins, including the generated data source, are initially disabled. Shipped log-source packages and their SDK files are included in Windows installer/portable distributions, Linux DEB/RPM/AppImage packages and macOS app bundles/DMGs.

Python plugins need Python 3.9 or later. CILogg can use its configured runtime, `CILOGG_SCRIPT_PYTHON`, bundled runtime locations and Python on PATH. Shipped Python plugins use only the standard library and include their SDK module.

The current protocol does not provide a message-decoder registration capability. A Wireshark/TShark backend, multiline protocol engine and new scripted message-decoder capability are planned. Existing declarative [Message Previews](https://github.com/dm17ryk/klogg/wiki/Message-Previews) remain a separate current feature.

## Enable, configure and invoke

1. Open **Plugins → Manage Plugins…**.
2. Select a plugin. The table shows its name, version, enabled status and process state; the diagnostic area shows the selected descriptor and jobs.
3. Use **enable** if needed. Configure persistent options with **configure**.
4. Close or leave the manager open and choose the plugin action from the **Plugins** menu or toolbar. Fill in the action's arguments when prompted.
5. Inspect a capture tab, plugin panel or job result as appropriate for that action.

Enabled means available to invoke; it does not immediately launch the plugin. An enabled process starts on its first action and initializes before invocation. Persistent configuration and per-action arguments are separate. For example, Syslog's text encoding is configuration, while its listen address and UDP port belong to a Start action.

The host keeps panels in the originating window. Invocation can target an existing tab/window, and file-targeted actions receive that context. If multiple windows are open, start the action from the intended one or use explicit CLI selectors.

## Stop, restart and recover

Cancellation applies to a plugin job. Closing a live capture tab sends a stream-stop notification. Disabling a plugin stops its work. Captured log files survive stopping a stream, a plugin failure and a restart; recorded data is retained for inspection.

A failed plugin requires an explicit **restart** in Manage Plugins. Restart completes only after an enabled plugin initializes successfully, so inspect the restart job if it fails. Restarting does not resume old streams: invoke Start again to create a new capture.

Use **remove** to remove a user-installed copy. User installs take precedence over shipped copies. An invalid user override is reported instead of silently running the shipped version. If a shipped plugin has been disabled, the saved choice survives rescans and upgrades. A user-installed package cannot enable itself merely by declaring `enabled_by_default`.

Plugins run with the current user's OS permissions. Separate processes isolate their lifecycle from the viewer, but do not provide an OS security sandbox. Install packages from a source you trust and review any persistent external access that a particular plugin performs.

## Install a folder or ZIP

Open Manage Plugins and choose **Install Folder…** or **Install ZIP…**. A package has `plugin.json` at its root, an executable or Python entry point, the SDK where required, and its runtime dependencies. Select the package itself rather than an unrelated parent directory.

The host validates package identity, protocol, manifest, relative paths and archive entries. Package paths must not escape the package or use links, Windows device names, or components ending in a dot or space. IDs use lowercase ASCII letters, digits, dots, underscores and hyphens. These constraints apply across platforms.

After installation, enable and configure the plugin, then invoke an action. If a runtime dependency is missing, installation can be present while initialization still fails; inspect the job/diagnostic details. Runtime binaries are not replaced by an update while that process is running.

## Browse and update from a catalog

1. Choose **Plugins → Browse Plugins…**.
2. Confirm the HTTPS catalog URL and click **Fetch Catalog**.
3. Select the desired platform/version entry, then click **Install / Update Selected**.
4. Inspect the management job and return to Manage Plugins to verify the installed entry and configuration.

Every catalog package requires SHA-256. The host checks the package against the advertised checksum. Updates preserve enabled state and configuration. The default repository catalog starts empty and only advertises release assets after publication and verification, so an empty catalog is not necessarily an error.

Each returned catalog entry has a host-generated `entry_id` identifying its exact version, platform, URL and checksum. The Browse dialog passes this identifier automatically. CLI callers should pass it as `catalog_entry_id`; a plugin ID alone is rejected if several different entries match. Refreshing the catalog supersedes older results, and obsolete selections are rejected.

## Capture storage and limits

Open Manage Plugins for current storage usage, **Storage Limits…** and **Open Captures Folder**. The defaults are:

| Setting | Default |
| --- | --- |
| Per-capture maximum | 1 GiB (`1073741824` bytes) |
| Total captured/output data | 10 GiB (`10737418240` bytes) |
| Free-space reserve | 512 MiB (`536870912` bytes) |

Zero disables the corresponding limit. Settings persist across updates and application restarts. When a limit is reached, capture stops and recorded data remains. The host does not automatically delete old files. After retaining anything you need, delete old captures manually to release space.

Converter outputs share these limits. The host reserves capacity before conversion and monitors output while the process runs. A violation terminates the converter process and keeps the partial output. These are managed-storage checks, not filesystem quotas: a plugin with current-user permissions can write elsewhere, and writes between monitoring ticks remain possible.

Stream backpressure also bounds traffic: JSON-RPC messages are limited to 1 MiB and pending stream traffic to 8 MiB. The SDK waits for acknowledgements after the host writes and flushes a batch. That limits host/plugin buffering; an external source such as UDP syslog can still lose input under overload.

## Secrets in configuration

Plugins can declare configuration fields with `type:"secret"`. The GUI masks these values and offers an explicit clear control. `get_plugins` removes secret values/defaults and reports only whether each is set through `configuredSecrets`.

Omitting a secret in a configuration update preserves its existing value; sending an empty string clears it. Values are saved locally with current-user permissions, not encrypted credential storage. Plugin authors must also avoid copying credentials into diagnostic output, action results and panels.

## CLI and MCP examples

These Commander operations require a running CILogg instance:

```console
cilogg command --action get_plugins --pretty
cilogg command --action plugin_manage --plugin-operation enable --plugin-id org.cilogg.generated-source
cilogg command --action invoke_plugin --plugin-id org.cilogg.generated-source --plugin-action start
cilogg command --action get_plugin_job --plugin-job-id JOB_ID
cilogg command --action cancel_plugin_job --plugin-job-id JOB_ID
```

`invoke_plugin` returns a job identifier promptly; poll `get_plugin_job` for action completion. A live source can remain running until cancelled, stopped or its source closes. Supply `--tab-id`, or `--window-index` with `--tab-index`, when an invocation needs a particular existing tab/window.

Management operations are `install`, `remove`, `enable`, `disable`, `configure`, `restart`, `catalog` and `update`. Pass operation options or invocation arguments with `--json-file`. For a local install, save `install-plugin.json`:

```json
{"path":"/absolute/path/plugin-package.zip"}
```

```console
cilogg command --action plugin_manage --plugin-operation install --json-file install-plugin.json
```

To configure the generated source, save `plugin-config.json`:

```json
{"configuration":{"prefix":"DEMO"}}
```

```console
cilogg command --action plugin_manage --plugin-operation configure --plugin-id org.cilogg.generated-source --json-file plugin-config.json
```

To configure host storage, omit the plugin ID and save `storage-limits.json`:

```json
{"storage_limits":{"max_capture_bytes":1073741824,"max_total_bytes":10737418240,"min_free_bytes":536870912}}
```

```console
cilogg command --action plugin_manage --plugin-operation configure --json-file storage-limits.json
```

`get_plugins` returns a `storage` object containing `directory`, `limits`, `captured_bytes`, `reserved_bytes` and `available_bytes`. Use that directory rather than guessing capture paths. Portable builds place plugin data beside portable settings; ordinary builds use application data.

Native MCP discovers the same actions through normal command discovery and invokes the Commander implementation. See [MCP and AI Clients](https://github.com/dm17ryk/klogg/wiki/MCP-and-AI-Clients) for transport setup.

## Troubleshooting

| Symptom | Next check |
| --- | --- |
| An action is absent | Check that the plugin is installed, valid and enabled; inspect the manifest and manager state. |
| Enabling did not launch a process | Invoke an action; enabled plugins start lazily. |
| Initialization fails | Check Python 3.9+, executable/dependency paths, plugin diagnostics and protocol version. |
| A failed plugin stays unavailable | Use explicit restart, then invoke the desired action again. |
| Updating did not restart a live source | Old streams stay stopped; start a new job explicitly. |
| A capture stops unexpectedly | Check job errors, per-file/total/free-space limits and source disconnects. Recorded data remains available. |
| Catalog selection is rejected | Fetch again and choose the exact entry; do not reuse a selection from a superseded catalog. |
| A package installs but cannot run on this machine | Check OS, architecture and all packaged runtime dependencies. |

## Source reference

- [Plugin user and SDK guide](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/plugin-sdk.md)
- [Manager, catalog/storage operations and stream writes](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/plugins/src/pluginmanager.cpp)
- [Manage/Browse dialogs and native panels](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/pluginuicontroller.cpp)
- [Manifest/path validation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/plugins/src/pluginmanifest.cpp)
- [Python SDK backpressure](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/plugins/sdk/python/cilogg_plugin.py)
- [Public CLI action names](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/cli.h)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
