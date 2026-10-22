# Scratchpad

Scratchpad is a separate text workspace for decoding payloads, formatting JSON/XML, and inspecting numeric or time values copied from a log. Transformations change the scratchpad text and clipboard, not the source log.

## Bring text into a scratchpad tab

Open **Tools > Scratchpad**, or select text in the main/filtered log pane and use its context menu.

| From a log pane | Default shortcut | Effect |
|---|---|---|
| **Send to scratchpad** | **Ctrl+Z** | Append the selection to the active scratchpad tab |
| **Replace scratchpad** | **Ctrl+Shift+Z** | Replace that tab's text with the selection |

Both commands open/raise the Scratchpad window. They use the same text selection or whole-row selection as Copy, including discontiguous rows in source order. Sending whole rows is convenient for reading; selecting only the encoded/structured field is usually better for a transformation. An empty selection does not overwrite existing scratchpad content.

You can also type or paste directly into the scratchpad editor. The log-pane Ctrl+Z command is a special “send” shortcut; inside the text editor, normal editing/undo behavior applies.

## Transform a payload

1. Add the payload to Scratchpad. If it comes from a larger message, select only the relevant field.
2. In Scratchpad, select the portion to transform. With no text selected, the tool uses the entire tab.
3. Choose a toolbar operation from the table below.
4. Read the result in place. A successful nonempty transformation is also copied to the clipboard and the status says **Copied to clipboard**.
5. Copy the result into your notes or another file when you want to keep it.

| Toolbar label | Operation |
|---|---|
| **From base64** | Decode Base64 into text |
| **To base64** | Encode the text's UTF-8 bytes as Base64 |
| **From hex** | Decode hexadecimal bytes into text |
| **To hex** | Encode the text's UTF-8 bytes as lowercase hexadecimal |
| **Decode url** | Decode percent escapes such as `%20` |
| **Format json** | Parse and indent a JSON document |
| **Format xml** | Parse and indent XML, using a two-space indentation width |

Only the selected portion is replaced when there is a selection; otherwise the full document is replaced. If an operation produces no text, Scratchpad leaves the original text in place and reports **Empty transformation**. It does not provide a detailed validation report for every malformed input.

Use a clean JSON object/array or XML document for formatting. Log timestamps, prefixes, suffixes, or mixed payloads can prevent useful parsing; trim them by selecting the payload before formatting. Inspect the formatted output before treating it as a faithful parse of malformed data.

Base64/hex decoding is a **text** aid. It is not a binary-file export or a hex editor for arbitrary decoded bytes. Likewise, Decode url performs percent decoding; it is not a request parser or a general form-data decoder.

### Example: decode a JSON field

1. In the log, select the Base64 value without its surrounding quotes or field name.
2. Press Ctrl+Shift+Z to put it alone in the current scratchpad tab.
3. Click **From base64**.
4. If the decoded value is JSON, click in the editor and clear the selection if you want to process the entire decoded document, then click **Format json**.
5. Paste the clipboard result into your investigation notes.

Use a separate tab for the original encoded value when you want to compare before and after without relying on undo.

## Read live numeric and time conversions

The read-only fields beside the editor update as the text or selection changes. They use the selected text, or the whole tab when nothing is selected. They do not replace the editor text or copy themselves automatically.

| Field | Interpretation |
|---|---|
| **CRC32 hex** | CRC32 of the selected text's UTF-8 bytes, displayed with a `0x` prefix |
| **CRC32 dec** | The same CRC32 in decimal |
| **File time** | A decimal Windows FILETIME value, converted from 100-nanosecond ticks since the Windows epoch to UTC ISO date/time, at seconds precision |
| **Dec->Hex** | A decimal signed 64-bit integer converted to hexadecimal |
| **Hex->Dec** | A signed 64-bit hexadecimal integer converted to decimal |
| **Time** | A decimal Unix timestamp in **seconds**, rendered as ISO date/time |
| **TimeZone** | The UTC-related zone choices offered by this implementation for Time |

The time/numeric fields clear when their input cannot be parsed as the required integer. A 13-digit Unix **millisecond** timestamp must first be converted to seconds; Scratchpad does not infer the unit from its length. The TimeZone dropdown affects Time; File time is explicitly displayed in UTC.

For a checksum or decoded binary protocol field, [Message Previews](https://github.com/dm17ryk/klogg/wiki/Message-Previews) may be more suitable when you need a configured, repeatable field interpretation rather than ad hoc text work.

## Work with multiple tabs

Scratchpad starts with a working tab. Use the **+** control or **Ctrl+N** to add another. Incoming log selections go to the **active** scratchpad tab, so choose it before using Send or Replace.

| Scratchpad keys | Action |
|---|---|
| **Ctrl+N** | New tab |
| **Ctrl+Tab** or **Ctrl+PageDown** | Next tab |
| **Ctrl+Shift+Tab** or **Ctrl+PageUp** | Previous tab |
| **Ctrl+W** or **Ctrl+Q** | Close the current tab |

Tabs also have close controls. Keep important output outside the scratchpad before closing its tab. Scratchpad is a working text buffer with clipboard output; the toolbar does not offer a dedicated Save-to-file command.

## Source references

- [Toolbar operations, selection scope, clipboard effects and numeric/time fields](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/scratchpad.cpp)
- [Tab creation, current-tab targeting and tab shortcuts](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/tabbedscratchpad.cpp)
- [Verified log-pane Send/Replace shortcuts](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/settings/src/shortcuts.cpp)
- [Scratchpad menu and window integration](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/mainwindow.cpp)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
