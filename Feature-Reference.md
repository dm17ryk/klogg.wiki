# Feature Reference

This is the capability map for the documented source edition. Follow a feature's guide for its workflow, limits, and automation interfaces. Availability in your installed binary depends on its version and package.

## Log exploration

| Capability | Guide |
|---|---|
| Local files, multiple tabs/windows, recent files, favorites | [Opening Files](https://github.com/dm17ryk/klogg/wiki/Opening-Files) |
| ZIP/7z/TAR and gzip/bzip2/xz/lzma extraction | [Opening Files](https://github.com/dm17ryk/klogg/wiki/Opening-Files) |
| Download a remote URL; open clipboard text | [Opening Files](https://github.com/dm17ryk/klogg/wiki/Opening-Files) |
| Encoding detection and manual selection | [Opening Files](https://github.com/dm17ryk/klogg/wiki/Opening-Files), [Settings](https://github.com/dm17ryk/klogg/wiki/Settings-and-Performance) |
| Regex and fixed-string line filtering; logical search | [Search and Filtering](https://github.com/dm17ryk/klogg/wiki/Search-and-Filtering) |
| Quick Find, match context, result modes, marks and navigation | [Search](https://github.com/dm17ryk/klogg/wiki/Search-and-Filtering), [Navigation](https://github.com/dm17ryk/klogg/wiki/Navigation-and-Selection) |
| Whole-row/text selection, Ctrl-selected discontiguous ranges, focused copy/save | [Navigation and Selection](https://github.com/dm17ryk/klogg/wiki/Navigation-and-Selection) |
| Highlighter sets, capture emphasis, color variation, quick color labels | [Highlighting and Labels](https://github.com/dm17ryk/klogg/wiki/Highlighting-and-Labels) |
| Follow, file monitoring, polling, overwrite detection and auto-refresh | [Live Logs and Rotation](https://github.com/dm17ryk/klogg/wiki/Live-Logs-and-Rotation) |

## Inspection and analysis

| Capability | Guide |
|---|---|
| Scoped regex evaluation, captures, match/source inspection | [Regex Lab](https://github.com/dm17ryk/klogg/wiki/Regex-Lab) |
| Exact capture-value frequencies, deterministic ranking, literal filter creation | [Value Counts](https://github.com/dm17ryk/klogg/wiki/Value-Counts) |
| Declarative JSON field previews, nested/reusable blocks, enums, encodings | [Message Previews](https://github.com/dm17ryk/klogg/wiki/Message-Previews) |
| Scratchpad formatting and text transformations | [Scratchpad](https://github.com/dm17ryk/klogg/wiki/Scratchpad) |
| Bounded analysis jobs, paging, cancellation and freshness | [Regex Lab](https://github.com/dm17ryk/klogg/wiki/Regex-Lab), [Value Counts](https://github.com/dm17ryk/klogg/wiki/Value-Counts), [CLI](https://github.com/dm17ryk/klogg/wiki/Command-Line-Interface) |

## Communication and automation

| Capability | Guide |
|---|---|
| Current communication endpoints, capture controls and counters | [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams) |
| Action definitions, parameters, expressions, repeats and destinations | [Actions and Parameters](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters) |
| Per-tab automatic response switches, matching, counters and gates | [Automatic Responses](https://github.com/dm17ryk/klogg/wiki/Automatic-Responses) |
| Python execution, CILogg command bindings and script lifecycle | [Python Scripting](https://github.com/dm17ryk/klogg/wiki/Python-Scripting) |
| Scenario runner, suites, logical device bindings and reports | [Scenarios and Test Automation](https://github.com/dm17ryk/klogg/wiki/Scenarios-and-Test-Automation) |
| Remote controller, agent, job queue and artifacts | [Lab Controller](https://github.com/dm17ryk/klogg/wiki/Lab-Controller) |
| Commander command surface and JSON inspection | [Command Line Interface](https://github.com/dm17ryk/klogg/wiki/Command-Line-Interface) |
| Native MCP and AI-client access to the shared command surface | [MCP and AI Clients](https://github.com/dm17ryk/klogg/wiki/MCP-and-AI-Clients) |

## Reuse and integration

| Capability | Guide |
|---|---|
| Selective configuration exports and project snapshots | [Projects and Configuration](https://github.com/dm17ryk/klogg/wiki/Projects-and-Configuration) |
| Install/manage process plugins and inspect jobs/storage | [Plugins](https://github.com/dm17ryk/klogg/wiki/Plugins) |
| ADB Logcat and UDP syslog source integrations | [Android Logcat and Syslog](https://github.com/dm17ryk/klogg/wiki/Android-Logcat-and-Syslog) |
| Python/C++ process SDK, manifests and catalog publication | [Plugin Development](https://github.com/dm17ryk/klogg/wiki/Plugin-Development) |
| Build, test and contribute | [Building and Contributing](https://github.com/dm17ryk/klogg/wiki/Building-and-Contributing) |

## Planned work

The advanced Workbench plan includes linked charts/dashboards, broader structured queries, additional protocol testing capabilities, and integrations. The separately prepared Wireshark-backed message-decoder proposal includes text-log framing, AT conversations, and nested SRING payloads. These plans do not establish current product availability.

Use [Roadmap and Feature Status](https://github.com/dm17ryk/klogg/wiki/Roadmap-and-Feature-Status) to distinguish delivered foundations from future work. Existing JSON preview profiles for a protocol are not the same as a working TShark engine integration.


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
