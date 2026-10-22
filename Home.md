# CILogg documentation

CILogg is a desktop log explorer for investigating large files and live developer workflows. Use it to search and compare relevant lines, inspect captured values, work with communication streams, send configured actions, run Python scenarios, and connect automation clients.

**New here?** Start with [Installation](https://github.com/dm17ryk/klogg/wiki/Installation), then follow the [Quick Start](https://github.com/dm17ryk/klogg/wiki/Quick-Start). For a specific task, use the guide below.

## Choose your workflow

| I want to… | Start here |
|---|---|
| Open a large log, compressed archive, URL, or clipboard text | [Opening Files](https://github.com/dm17ryk/klogg/wiki/Opening-Files) |
| Find errors, combine patterns, or inspect surrounding context | [Search and Filtering](https://github.com/dm17ryk/klogg/wiki/Search-and-Filtering) |
| Mark important rows, select nonadjacent lines, or export evidence | [Navigation and Selection](https://github.com/dm17ryk/klogg/wiki/Navigation-and-Selection) |
| Make important events and identifiers easier to see | [Highlighting and Labels](https://github.com/dm17ryk/klogg/wiki/Highlighting-and-Labels) |
| Follow a growing file or investigate rotation and replacement | [Live Logs and Rotation](https://github.com/dm17ryk/klogg/wiki/Live-Logs-and-Rotation) |
| Test regex captures before applying a pattern | [Regex Lab](https://github.com/dm17ryk/klogg/wiki/Regex-Lab) |
| Count repeated values, rank them, and build literal filters | [Value Counts](https://github.com/dm17ryk/klogg/wiki/Value-Counts) |
| Decode fields in a selected message using a JSON preview | [Message Previews](https://github.com/dm17ryk/klogg/wiki/Message-Previews) |
| Format or decode copied text without changing the log | [Scratchpad](https://github.com/dm17ryk/klogg/wiki/Scratchpad) |
| Capture communication and control a live stream | [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams) |
| Send parameterized commands or configure receive-triggered replies | [Actions and Parameters](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters), [Automatic Responses](https://github.com/dm17ryk/klogg/wiki/Automatic-Responses) |
| Save a reusable workspace and share its configuration | [Projects and Configuration](https://github.com/dm17ryk/klogg/wiki/Projects-and-Configuration) |
| Capture Android logcat or receive syslog | [Android Logcat and Syslog](https://github.com/dm17ryk/klogg/wiki/Android-Logcat-and-Syslog) |
| Install a plugin or build an integration | [Plugins](https://github.com/dm17ryk/klogg/wiki/Plugins), [Plugin Development](https://github.com/dm17ryk/klogg/wiki/Plugin-Development) |
| Drive CILogg from a terminal, Python, or an AI client | [Command Line](https://github.com/dm17ryk/klogg/wiki/Command-Line-Interface), [Python Scripting](https://github.com/dm17ryk/klogg/wiki/Python-Scripting), [MCP](https://github.com/dm17ryk/klogg/wiki/MCP-and-AI-Clients) |
| Run repeatable tests or operate a remote test lab | [Scenarios](https://github.com/dm17ryk/klogg/wiki/Scenarios-and-Test-Automation), [Lab Controller](https://github.com/dm17ryk/klogg/wiki/Lab-Controller) |

## Learn the interface

The main log view shows the source file. The filtered view shows the matching and/or marked lines selected by the current display mode. Searching narrows the evidence you see; it does not rewrite the source. Marks record lines you want to return to. Highlighters and color labels add visual emphasis. The match overview shows where interesting lines occur in the source.

Analysis tools have explicit scope and result limits. A completed scan of a selection answers a different question from a scan of an entire file. Always inspect the tool's completeness and source-state indicators before using a result as evidence.

Communication, scripts, plugins, and scenarios introduce live actions. Read the relevant workflow before attaching automatic replies or executing a scenario against a device.

## Reference and problem solving

- [Feature Reference](https://github.com/dm17ryk/klogg/wiki/Feature-Reference): capabilities and links to their guides.
- [Settings and Performance](https://github.com/dm17ryk/klogg/wiki/Settings-and-Performance): encoding, file monitoring, display, search, and responsiveness.
- [Troubleshooting](https://github.com/dm17ryk/klogg/wiki/Troubleshooting): installation, search, previews, communication, and automation issues.
- [Building and Contributing](https://github.com/dm17ryk/klogg/wiki/Building-and-Contributing): build scripts, tests, documentation changes, and contribution workflow.
- [Roadmap and Feature Status](https://github.com/dm17ryk/klogg/wiki/Roadmap-and-Feature-Status): what is available and what remains planned.
- [Support and Reporting Issues](https://github.com/dm17ryk/klogg/wiki/Support-and-Reporting-Issues): useful bug reports and support channels.

## Downloads and documentation version

[GitHub Releases](https://github.com/dm17ryk/klogg/releases) is the download source for this fork. Select assets by operating system and CPU architecture, and read the release's channel and notes. A `continuous-*` tag identifies a testing channel even when GitHub's generic release badge does not say prerelease.

This edition was checked against source commit [ca4c607](https://github.com/dm17ryk/klogg/commit/ca4c6074fea48643810ff6d92182146c427f1b65) on **22 October 2026**. An installed build can differ from current source; use `cilogg --version` and its help output when following automation examples. The guide distinguishes implemented behavior from roadmap proposals. Source review does not imply that every platform or physical device was retested for this documentation release.

Repository: [dm17ryk/klogg](https://github.com/dm17ryk/klogg) · [Release notes](https://github.com/dm17ryk/klogg/releases) · [Discussions](https://github.com/dm17ryk/klogg/discussions) · [Issues](https://github.com/dm17ryk/klogg/issues)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
