# Roadmap and Feature Status

This page separates available capabilities from future Workbench work. A proposal, task card, milestone, or example configuration is not proof that a feature is available in a released application.

## Available in the inspected source

The current source includes log exploration, searches and marks, discontiguous selection, live-file following, JSON message previews, actions/automatic responses, communication and scripting foundations, process plugins, native Commander/CLI/MCP operations, scenarios/lab tooling, Regex Lab, and exact Value Counts. Their workflows and limitations are described throughout this wiki.

Regex Lab and Value Counts use the existing bounded analysis lifecycle. Value Counts was merged through [PR #45](https://github.com/dm17ryk/klogg/pull/45). These are existing foundations, not items that need to be rebuilt as part of the broader plan.

## Planned Workbench development

The [canonical implementation package](https://github.com/dm17ryk/klogg/tree/master/plans/cilogg-workbench-2026-10-21) includes:

- Linked chart types, analytical panels, dashboards, and usable drilldown.
- Broader structured fields, format profiles, timestamp handling, and query/dataset workflows.
- Pattern discovery, comparisons, correlation, reports, and investigation workspaces.
- Expanded automation, assertions, replay, and CI workflows.
- Docklight-inspired protocol/communication testing and Protocol Lab capabilities.
- Additional developer-source integrations, reusable packs, accessibility, and release validation.

At the documented reconciliation, G01 records source/plan integration; G02 and G03 remain the next foundational tasks. Future typed dataset/chart contracts are proposed interfaces. The plan's imported task count does not measure delivered product functionality.

## Wireshark-backed message decoding

The requested decoder extension covers plain EHCP log lines, EHCI messages split across timestamped/interleaved records, AT conversations, and SRING notifications carrying hexadecimal EHCP. Its architectural direction is to reuse real Wireshark/TShark dissectors and add CILogg's log-source/provenance integration and inspector views.

That integration is proposed work. The current JSON preview system and repository AT/EHCP/EHCI JSON definitions are separate existing mechanisms. Importing a Wireshark `.lua` file is not advertised as a current capability in this edition.

For now, use [Message Previews](https://github.com/dm17ryk/klogg/wiki/Message-Previews) for the actual supported declarative preview workflow. Do not assume multiline assembly, AT correlation, or a TShark backend exists because the design describes it.

## Downloads, source, and evidence

Use [Releases](https://github.com/dm17ryk/klogg/releases) for built artifacts and their notes, [milestones](https://github.com/dm17ryk/klogg/milestones) for tracked goals, and the plan's progress ledger for implementation evidence. A source file being present is different from a fresh packaged-platform or hardware pass.

If your installed binary lacks a documented command, compare its version with this edition's source commit and use its local help output. When reporting a feature request, identify the workflow and desired result rather than treating a future task ID as existing behavior.

Source references: [execution baseline](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/workbench/baseline.md), [integration decisions](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/workbench/decisions.md), [canonical plan](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65/plans/cilogg-workbench-2026-10-21).


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
