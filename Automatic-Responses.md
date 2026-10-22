# Automatic responses

Automatic responses match complete lines received by a [communication session](https://github.com/dm17ryk/klogg/wiki/Communication-Streams) and can send actions, insert capture comments, or stop communication. Rules are shared definitions, but matching, counters, and outgoing replies belong to the session that received the line. A manual selection in **Action tabs** does not redirect an automatic reply.

Use [Actions and parameters](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters) to define outgoing commands first. The examples here describe a synthetic protocol; replace them with commands your device understands.

## Enable the right switches

An automatic reply requires all of the following:

1. The receiving communication session is connected.
2. **Actions enabled** is checked for that tab.
3. **Automatic responses enabled** is checked for that tab.
4. The global **Auto response enabled** checkbox is on in the Responses panel.
5. The matching response row's **Enabled** checkbox is on.

Find the two per-tab switches in the tab's right-click menu or **File > COM port > connection**. Choose **Tools > Show responses** for the global switch and rule checkboxes; **Tools > Show actions** opens the separate manual action sender. `com.autoResponsesActive` in status output combines the connection and global/per-tab switches; it does not promise that a particular rule is enabled or that its pattern matches.

The per-tab switches obey these dependencies:

| Change | Actions afterward | Automatic responses afterward |
| --- | --- | --- |
| Disable Actions | Off | Off |
| Enable Actions | On | Previous automatic-response choice unchanged |
| Enable automatic responses | On | On |
| Disable automatic responses | Previous Actions choice unchanged | Off |

New sessions opened with **Use this COM for actions** start with both per-tab switches enabled; other new sessions start with both disabled. Existing saved sessions lacking a separate automatic-response choice inherit their Actions setting. An explicitly saved automatic-response disable survives restoration. Invalid saved combinations with Actions off are normalized to both off.

The per-tab choice is saved with capture settings for sessions and projects. The global switch is also saved in settings. Rules' Enabled states are shared across sessions: disabling a rule affects automatic matching wherever that definition is used. Per-tab switches are the way to keep one device available for manual commands while preventing its automatic replies.

## Create a simple READY/ACK rule

This walkthrough sends ASCII `ACK` plus CRLF whenever a received line contains `READY`:

1. Open **Tools > Show responses**. Temporarily clear the global **Auto response enabled** checkbox while preparing the definitions.
2. Open **Tools > Show actions** and add an action named `Acknowledge ready`. Choose **Hex String** and enter `41 43 4B 0D 0A`. Save it.
3. Return to the Responses window and click **Add**. Enter `Reply to READY` as **Name**.
4. Choose **Match type: String** and enter `READY` in **Match value**.
5. Under **Linked actions**, click **Add**, select `Acknowledge ready`, leave **Delay** at 0 ms, and save the step.
6. Optionally add `READY observed` as **Comment** and check **Prefix timestamp**. Save the response.
7. Confirm the row's **Enabled** checkbox is checked. Enable both per-tab switches only for the intended receiving tab, then restore the global switch.
8. Cause the device to emit `READY` followed by a newline. Check the capture and that tab's response counter.

Every matching completed line may trigger another reply. The String matcher is a case-insensitive substring search, so `already ready now` also matches this rule. Use a Regex pattern such as `^READY$` when the complete line must equal that token.

The Responses panel provides **Filter responses...**, **Edit**, **Duplicate**, **Delete**, **Move Up**, and **Move Down**. Several enabled rules can match the same line and execute in their configured order. A rule requesting Stop communication ends that line's rule scan. Hiding a rule removes its row from the main list; it does not disable matching.

## Understand line matching

Response processing receives raw serial data before timestamp or `[RX]` prefixes are written into the log file. Bytes are collected until LF (`0A`); that LF is removed, and a preceding CR (`0D`) is removed. Empty completed lines are ignored. A partial line without LF can be captured on disk but will not trigger a response yet.

| Match type | Behavior |
| --- | --- |
| **String** | Case-insensitive substring match against a Latin-1 decoding of the line. |
| **Hex String** | Searches the completed line's raw bytes for the decoded byte sequence. |
| **Regex** | Uses a Qt regular expression against Latin-1 text. Default matching is case-sensitive; use explicit regex options when needed. Anchors constrain the whole line. |
| **Wildcard** | Converts a wildcard pattern to a Qt regular expression and matches case-insensitively. This is wildcard syntax, not regex syntax. |

Hex String matching still runs on these newline-delimited lines. It is not an arbitrary binary packet/framing engine: a protocol payload containing LF is split at that byte, and an unfinished binary packet is not matched simply because bytes arrived.

Changing the log tab's **Encoding** setting does not change response decoding. An ASCII pattern is the most portable starting point. For byte-specific matching, use Hex String; for UTF-8-aware application behavior, account for the current Latin-1 matching path rather than assuming the viewer's encoding applies.

## Capture values and bind them to action parameters

A Regex rule can produce named captures, such as:

```text
^REQUEST:(?<level>[0-9]{1,3})$
```

For `REQUEST:25`, the capture `level` is `25`. Numeric captures are also available: `0` is the complete match and `1` is the first captured group. Named captures are clearer when a pattern changes.

In a **Linked Action Step**, choose an action with typed fields. Its **Parameter bindings** table offers these sources:

| Source | Value entered | Meaning |
| --- | --- | --- |
| **Literal** | A value such as numeric `25` or text `manual` | Use that value directly. |
| **Capture** | A capture name such as `level`, or a numeric group such as `1` | Resolve the capture from the matching line. |
| **Expression** | `clamp(int(level), 0, 100)` | Evaluate an expression with capture values and previously resolved bindings. |

Literal choice and multiple-choice fields have corresponding choice controls. **Advanced parameter JSON > Apply JSON** supports the same binding objects and legacy scalar/template forms.

When a step has no explicit bindings, typed fields are populated from captures with the same names; defaults apply where available. Missing required fields still fail validation. Legacy actions without typed fields receive the capture map for template substitution. With explicit bindings, configure the required fields deliberately; a missing capture in a binding is an error.

Resolved values go through the linked action's normal type, bounds, and expression handling. The response example below references action 101, `Set level`, from [the action tutorial](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters#manage-definitions-and-send-from-the-cli):

```json
{
  "id": 201,
  "enabled": true,
  "hidden": false,
  "name": "Set requested level",
  "match": {"type": "regex", "value": "^REQUEST:(?<level>[0-9]{1,3})$"},
  "response": {
    "steps": [
      {"action_id": 101, "delay_ms": 50,
       "parameters": {
         "level": {"source": "expression", "value": "clamp(int(level), 0, 100)"}
       }}
    ],
    "comment": "Serviced requested level ${level}",
    "timestamp": true,
    "linebreak": false,
    "snapshot": false,
    "stop_communication": false
  }
}
```

`REQUEST:125` schedules action 101 with level 100 after the step's 50 ms delay. Its comment uses the original captured value `125`. A response comment or legacy template can use `${level}`; `{level}` remains accepted. Typed bindings make the distinction between incoming text and outgoing validated values explicit.

## Link steps, comments, and stop behavior

Linked steps each choose an action, delay, and parameter bindings. Step delays accumulate: delays of 100 ms and 200 ms schedule the two steps at 100 ms and 300 ms after the response match. Each linked action's own initial delay and repeats apply after its step is invoked.

This is timed scheduling, not an acknowledgement-driven sequence. CILogg does not wait for the first command's device response before starting the next step. Use explicit response waits or a script/scenario when later work must depend on a verified result.

**Use inline action** supplies a String or Hex String payload directly instead of a separately managed action. In JSON, an inline String can be represented as `"action":{"type":"string","value":"ACK\r\n"}`. Do not combine the legacy `action_id` field with an inline `action` in a schema-conforming definition. Prefer linked steps for typed fields, reusable payloads, and action timing.

**Comment** appends text to the capture; **Insert line break** adds a blank line; **Prefix timestamp** prefixes a comment/line-break operation with an ISO timestamp. A timestamp option alone does not currently append a standalone timestamp. These writes do not send comment text to the device.

**Stop communication** closes the connection at response finalization. Finalization is scheduled after the cumulative step delay, not after all linked actions' own delays and repeats finish. Closing invalidates pending sends, so do not use this option as a “wait until every repeat completes” mechanism.

**Request snapshot** currently records a snapshot request in CILogg's own diagnostic log. It does not produce a screenshot, capture export, or other snapshot artifact in this implementation.

## What happens when a tab changes state

Disabling **Automatic responses enabled** preserves capture, manual Actions availability, and existing counters. It cancels that session's previously scheduled automatic timers, linked steps, and finalization. Re-enabling does not revive the cancelled work. Already queued manual sends use separate state and continue.

Changing **Actions enabled**, pausing, disconnecting, or reopening invalidates pending work for that session. Other sessions remain independent. A line partly received while automatic responses were ineligible cannot become a trigger after re-enabling them: every received fragment must belong to the same eligible state. The completed line remains observable by explicit waits and scripts.

The global switch suppresses automatic processing across sessions. The per-tab automatic-response toggle is the documented cancellation operation when you need to discard that tab's outstanding automatic sequence before enabling it again.

## Counters and explicit waits

Each session counts enabled rules that actually match while automatic processing is eligible. Counters increment when a match is observed, before its action executes; a count is not proof that bytes were written successfully or accepted by the device. Turning a switch off retains counts, but lines observed while ineligible do not increment them.

Counts survive Pause/Play and capture-file rotation in the same session. A newly started session resets them. Query and reset them for a specific tab:

```powershell
$tab = 'replace-with-tab-id'
cilogg command --action get_response_counter --tab-id $tab --all --pretty --require-running
cilogg command --action get_response_counter --tab-id $tab --id 201 --pretty --require-running
cilogg command --action reset_response_counter --tab-id $tab --id 201 --require-running
```

Use `--name 'Set requested level'` instead of `--id 201`, or `--all` to reset all counters. Names are matched case-insensitively; IDs avoid ambiguity between similarly named rules.

`wait_response` is a separate observation operation:

```powershell
cilogg command --action wait_response --tab-id $tab --id 201 --timeout-ms 5000 --pretty --require-running
```

It waits for a future complete line matching the named definition and returns `responseId`, `responseName`, `matchedLine`, and available `captures`. It requires a connected session and a positive timeout. It works even when automatic responses, Actions, or the rule's Enabled state are off, because it observes incoming lines directly. It does not itself execute the response or increment its automatic-response counter. Start the wait before generating the expected input; it does not search historical capture lines.

## CLI setup and troubleshooting

Save the response object above as `requested-level.response.json`, create it once after action 101 exists, and inspect the definitions:

```powershell
cilogg command --action create_response --json-file .\requested-level.response.json --require-running
cilogg command --action get_responses --pretty --require-running
cilogg command --action set_auto_responses_enabled --tab-id $tab --enabled --require-running
cilogg command --action get_comm_status --tab-id $tab --pretty --require-running
```

Use `update_response --id 201 --json-file ...` to replace a definition, and `delete_response --id 201` to remove it. `set_auto_responses_enabled` accepts an explicit `--enabled` or `--disabled`, with a stable tab ID or window/tab indexes; without selectors it targets the current communication tab. This is a per-tab operation; the global checkbox still applies.

| Symptom | Check |
| --- | --- |
| No automatic reply | All five gates, correct receiving tab, and a terminating LF. |
| Counter increases but no device result | Linked action ID, typed binding validation, timing, connection errors, and actual device acknowledgement. |
| More than one reply | Multiple enabled rules can match the same line; inspect order and broad substring patterns. |
| Regex matches visible log text but not input | Match the raw line without capture-file timestamp/TX/RX prefixes; check Latin-1 decoding and regex case options. |
| Reply does not resume after toggling Actions | Enabling Actions leaves automatic responses off; enable the per-tab automatic-response switch explicitly. |
| A parameter binding fails | Check capture names, binding source, required fields, and action validation. |
| No snapshot file is created | Request snapshot currently logs a request only. |

## Source references

Checked against commit `ca4c6074fea48643810ff6d92182146c427f1b65`; examples were checked against source definitions and command parsing, without a serial-device run.

- [Per-tab automatic-response contract](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/automatic-responses.md)
- [Line assembly, gates, and counters](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/streamsession.cpp)
- [Matchers, bindings, step timing, and finalization](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/actionruntime.cpp)
- [Response editor and binding controls](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/responseeditdialog.cpp)
- [Enabled checkbox behavior](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/responsestablemodel.cpp)
- [Configuration schema](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/schemas/actions.schema.json)
- [Status and explicit wait operations](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/mainwindow.cpp)
- [CLI parser](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/cli.h)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
