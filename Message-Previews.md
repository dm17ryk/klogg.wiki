# Message Previews

Message Previews decode one log line into a tree of named fields using declarative JSON. Use them for fixed-layout records, captured fields, hex/base64 payloads, enums, flags and nested decoding stages. Sending a line to Preview does not modify the log file.

The feature described here is current at commit `ca4c6074fea48643810ff6d92182146c427f1b65`. A Wireshark/TShark backend, a multiline protocol engine and a new scripted message-decoder capability are **planned**. They are separate from the existing single-line JSON preview language and from current [process plugins](https://github.com/dm17ryk/klogg/wiki/Plugins). See [Roadmap and Feature Status](https://github.com/dm17ryk/klogg/wiki/Roadmap-and-Feature-Status).

## Open a message

1. Load preview definitions through **Tools → Import previews…** as described below.
2. Right-click a log line and choose **Send to Preview → Auto**, or choose a particular enabled preview.
3. A non-modal Preview window opens a new tab for that message. Repeating the action creates another tab, allowing messages to be compared without replacing the previous one.
4. Use the tab's **Preview type** selector to choose another definition. Expand the optional **Raw line** area to compare the original text with the parsed tree.

The tree has **Field**, **Value**, **Raw**, **Offset** and **Width** columns. Decode errors are attached to the affected field with explanatory details. Manually choosing a profile still requires its outer regex to match the line.

**Auto uses the first enabled matching definition in list order.** Put a specific format above a broad fallback. There is no implemented numeric `priority` ordering. Disabled definitions are excluded from Auto and the send menu and appear disabled in the tab's type list.

## Import, reorder and export profiles

To import a JSON profile:

1. Choose **Tools → Import previews…** to open the preview manager.
2. Click **Import**, select the JSON file, and review any errors or warnings.
3. Use the table's Enabled checkbox to make a definition available.
4. Select a row and use the up/down buttons to change Auto selection order. The manager also has remove and clear-all controls.

Names identify imported definitions. Importing a definition with an existing name replaces that definition; new names are appended. Blocks merge by block name. If an incoming definition omits `enabled`, the runtime preserves an existing definition's enabled state, or enables a new one. For a schema-valid new profile, include `enabled` explicitly.

To export:

1. Choose **Tools → Export configurations → Export previews…**.
2. Check the definitions to include. Use the name filter and **Select all** / **Deselect all** to work with the visible subset.
3. Check the selection count: hidden checked items are still selected. Filtering does not uncheck them.
4. Click **Export…** and save the `.json` file.

The export includes the selected definitions and **all shared blocks**, so block dependencies travel with the profiles. The application saves its working `previews.json` beside its settings file. For a wider session/configuration handoff, see [Projects and Configuration](https://github.com/dm17ryk/klogg/wiki/Projects-and-Configuration).

## A minimal valid profile

Save the following as `demo-previews.json`. If you have a source checkout, the optional `$schema` value can be a local path to `schemas/klogg-previews.schema.json`; the pinned URL below is convenient for an editor with network access.

```json
{
  "$schema": "https://raw.githubusercontent.com/dm17ryk/klogg/ca4c6074fea48643810ff6d92182146c427f1b65/schemas/klogg-previews.schema.json",
  "version": 1,
  "previews": [
    {
      "name": "Demo raw line",
      "enabled": true,
      "regex": "^(?<line>.*)$",
      "bufferCapture": "line",
      "type": "string",
      "format": "fields",
      "fields": [
        {"name": "text", "type": "string", "format": "string"}
      ]
    }
  ]
}
```

This complete example meets the checked-in JSON schema and uses runtime-supported properties. Send a synthetic line such as `DEMO temperature=21 status=OK`; the `text` field displays that line. The final field omits `width`, so it consumes the remaining parsing buffer.

The schema requires a root object with `version` and a nonempty `previews` array. Each preview requires `name`, `enabled`, `regex` and a nonempty `fields` array. An empty `previews: []` starter is not a valid completed profile under this schema.

## How the parsing pipeline works

The outer `regex` is a Qt regular expression applied to the original raw line. `bufferCapture` selects a named capture for positional parsing. Use named captures for profiles that also need schema validation: the runtime additionally accepts numeric capture indexes, while the checked-in schema currently accepts strings only.

Specify `bufferCapture` explicitly when you want a matched payload. In the current implementation, omitting it uses the raw line as the top-level buffer. At a nested `match` stage, omitting it uses that stage's full match.

The preview's `type` decodes the chosen buffer. Buffer fields then consume it in array order. A field's `offset` skips forward relative to the current cursor; `width` selects the next slice. Omitting width takes the rest. A `source:"capture"` field reads its regex capture without advancing that buffer cursor.

Buffer slicing operates on bytes. For `type:"string"`, text enters the buffer as UTF-8, so byte widths can split a multibyte character. Capture positions originate from Qt text matching, and decoded/nested stages can have their own coordinate context. Treat the Preview Offset/Width columns as parsing diagnostics; do not assume they are original-file byte offsets or viewer columns. [Regex Lab](https://github.com/dm17ryk/klogg/wiki/Regex-Lab) explicitly labels its separate capture spans as UTF-16.

### Example: decode hex, then use a length field

For the synthetic line:

```text
DEMO 03414243
```

the payload decodes to byte `03` followed by ASCII `ABC`. This complete profile reads a one-byte length and uses it for the following field:

```json
{
  "version": 1,
  "previews": [
    {
      "name": "Demo length-prefixed packet",
      "enabled": true,
      "regex": "^DEMO (?<payload>[0-9A-Fa-f]+)$",
      "bufferCapture": "payload",
      "type": "hexString",
      "format": "fields",
      "fields": [
        {"name": "size", "width": 1, "type": "bytes", "format": "dig"},
        {"name": "data", "width": "{size}", "type": "string", "format": "string"}
      ]
    }
  ]
}
```

Here `size` is `3` and `data` is `ABC`. The root already decoded hex into bytes, so `size` uses `type:"bytes"`. Applying `hexString` again to that byte would attempt an additional text-hex decode.

### Types and formats

| `type` | Current interpretation |
| --- | --- |
| `string` | Text; UTF-8 is used when creating parsing bytes |
| `hexString` | Text hex digits, decoded for nested buffers or interpreted numerically for numeric formats |
| `base64` | Base64 text decoded before string/numeric/nested interpretation |
| `bytes` | Raw byte slice; useful for multibyte numeric fields with `endianness` |
| `bin` | Supported type; numeric formatting parses numeric text. The runtime also accepts the alias `binary`, which the schema does not list. |

Use `endianness:"little"` or `"big"` for multibyte byte values. Hex numeric input can contain an odd number of digits: `042` means hexadecimal `0x42`, decimal `66`. Byte decoding pads an odd-length hex string on the left with `0`. The hex decoder also permits whitespace, underscores and a leading `0x`; it rejects other non-hex characters. Capturing only the intended payload still produces clearer profiles.

| `format` | Purpose |
| --- | --- |
| `string` | Show decoded text |
| `dig` | Show a number in decimal |
| `hex` | Show a number in hexadecimal |
| `enum` | Map a raw/numeric value through `enumMap` |
| `fields` | Decode a slice into a nested sequential buffer |
| `match` | Decode a slice, run another regex, and parse child fields in its new capture/buffer context |
| `block` | Invoke a reusable named block |
| `flags`, `bitfield` | Runtime-supported numeric breakdowns; see the schema compatibility note below |

The runtime also supports formats `dec` and `bin`; those aliases/formats are absent from the current schema's format list. Older prose mentions `strlen`, `source:"literal"` and `value`, but these are not implemented by the pinned parser. Use a captured value or a supported field instead.

### Expressions and previous fields

`width` and `offset` accept integer values or simple expression strings, such as `"{size}"`, `"{size}-1"` and `"{header_size}+{payload_size}"`. Use previously parsed numeric field names. Nested fields also have qualified names such as `packet.size`; nested match scopes can expose short names.

The evaluator supports addition/subtraction of numeric terms and `{field}` references. It is not JavaScript or Python. Missing variables, nonnumeric values, negative widths/offsets and slices beyond the remaining buffer produce field errors. Put a length field before every field that uses it, and first verify the numeric value in the tree.

## Captures, enums and nested match stages

Use `source:"capture"` to pull a value from the current regex context. `capture` is required for that source. With a nested `format:"match"`, child capture fields refer to the nested regex, not the original line's groups.

The synthetic input below hex-decodes to `K=A D=XYZ`:

```text
DEMOHEX 4B3D4120443D58595A
```

This complete profile illustrates a decode → match → capture → enum pipeline:

```json
{
  "version": 1,
  "previews": [
    {
      "name": "Demo decoded fields",
      "enabled": true,
      "regex": "^DEMOHEX (?<hex>[0-9A-Fa-f]+)$",
      "bufferCapture": "hex",
      "type": "string",
      "format": "fields",
      "fields": [
        {
          "name": "packet",
          "type": "hexString",
          "format": "match",
          "regex": "^K=(?<kind>[A-Z]) D=(?<data>.*)$",
          "bufferCapture": "data",
          "fields": [
            {
              "name": "kind",
              "source": "capture",
              "capture": "kind",
              "type": "string",
              "format": "enum",
              "enumMap": {"A": "Telemetry", "B": "Command"}
            },
            {
              "name": "data",
              "source": "capture",
              "capture": "data",
              "type": "string",
              "format": "string"
            }
          ]
        }
      ]
    }
  ]
}
```

`enumMap` supports raw text keys and numeric keys. An unmapped value is shown as unknown/reserved with the raw value instead of inventing a label. The nested match can also be applied to a capture by adding `source:"capture"` and its `capture` to the match field.

For base64-wrapped text, the same pattern works with `type:"base64"` on the match field. For base64-wrapped binary data, use `format:"fields"` and parse the decoded children as `bytes` with explicit widths and endianness. Keep “encoded text length” and “decoded byte length” distinct when choosing the parent slice width.

## Reusable blocks

Define reusable field specifications in root `blocks[]`, then reference them by name. This complete schema-valid example groups the size byte and remaining payload through a block:

```json
{
  "version": 1,
  "blocks": [
    {
      "name": "DemoBody",
      "format": "fields",
      "fields": [
        {"name": "size", "width": 1, "type": "bytes", "format": "dig"},
        {"name": "data", "type": "string", "format": "string"}
      ]
    }
  ],
  "previews": [
    {
      "name": "Demo packet using a block",
      "enabled": true,
      "regex": "^DEMO (?<payload>[0-9A-Fa-f]+)$",
      "bufferCapture": "payload",
      "type": "hexString",
      "format": "fields",
      "fields": [
        {"name": "body", "format": "block", "block": "DemoBody"}
      ]
    }
  ]
}
```

The block's `data` consumes the remaining buffer; it does not enforce the displayed length byte. If a nested block needs a length expression, use the qualified parsed name appropriate to its invocation, such as `{body.size}`. A nested `match` stage also makes short field names available.

`source:"block"` is another supported invocation form. A block reference can contain placeholders, for example `"block":"payload_{kind}"`, resolved from raw previously parsed values. It uses the raw code, not the displayed enum label. The resolved block must exist. Missing blocks and cycles produce error nodes.

## Flags, bitfields and the schema mismatch

At this revision, the checked-in schema and runtime differ. This matters when editing established profiles:

| Area | Runtime parser | Checked-in schema |
| --- | --- | --- |
| Flags mapping | Reads/writes `flagMap` | Defines/requires `flagsMap` |
| Bitfield entries | Reads field specifications with `name`, `width`, `format`, etc. | Requires `name` and `mask` |
| Numeric capture references | Supports integers or names | String references only |
| Preview-level `offset` | Supported | Not allowed |
| `dec` / format `bin` / type `binary` | Supported | Not listed in the respective enums |

The complete tutorials above avoid these mismatches. The shipped `config/previews.example.json` is useful as historical syntax reference, but it is not a clean schema-validation template at this commit: it also omits required `enabled` fields.

For an existing runtime profile whose regex captures hex mask `03` as `bits`, this **field fragment** uses the actual runtime flags key:

```json
{
  "name": "permissions",
  "source": "capture",
  "capture": "bits",
  "type": "hexString",
  "format": "flags",
  "flagMap": {"0x1": "READ", "0x2": "WRITE", "0x4": "EXECUTE"}
}
```

The displayed names are the masks with at least one overlapping bit. Use single-bit masks when you want independent flags. This fragment is intentionally runtime syntax and does **not** validate against the current schema; changing it to `flagsMap` satisfies that schema key but does not populate the runtime map.

For bitfields, a runtime field fragment can split an eight-bit capture from most significant to least significant:

```json
{
  "name": "statusBits",
  "source": "capture",
  "capture": "bits",
  "type": "hexString",
  "format": "bitfield",
  "width": 8,
  "bitfieldMap": [
    {"name": "mode", "width": 2, "format": "dig"},
    {"name": "reserved", "width": 4, "format": "dig"},
    {"name": "ready", "width": 1, "format": "dig"},
    {"name": "alarm", "width": 1, "format": "dig"}
  ]
}
```

Here `width:8` is the total bitfield width for the capture. Keep subfield widths consistent with it. This is also a runtime-only fragment relative to the checked-in schema. Do not substitute the schema's mask objects and assume the parser implements them.

## Existing protocol profiles and future decoders

The repository includes `config/preview_AT.json`, `config/preview_EHCP.json` and `config/preview_EHCI.json`. They are profiles for the existing declarative engine and can be imported and assessed using the same single-line preview workflow. Their presence does not mean a new protocol-processing backend has shipped. Match their expected wrapper and capture structure to your own synthetic or sanitized input before relying on a decoded result.

Current process-plugin protocol capabilities are `datasource`, `converter` and `tool`. A plugin can produce a live text capture, a converted file or native panel output; it does not register a new message-decoder capability in this version. See [Plugin Development](https://github.com/dm17ryk/klogg/wiki/Plugin-Development#current-capabilities-and-boundaries).

## Troubleshooting

| Problem | Check |
| --- | --- |
| No definitions loaded | Import a complete root object with at least one valid preview. |
| Auto chooses the wrong profile | Move the specific profile above general patterns; check enabled states. |
| No match for selected preview | Compare its outer regex with **Raw line**; manual selection does not bypass matching. |
| Hex/base64 decode error | Extract only the intended encoded payload; check whether a parent has already decoded it. |
| Nested match fails | Display or independently inspect the decoded text and test the nested regex against it. |
| Width exceeds remaining buffer | Recheck byte widths, encoding stage, cursor offsets and length-field interpretation. |
| Missing expression variable | Parse a numeric field first; check its name and nesting. |
| Schema rejects a runtime flags profile | Use the compatibility table above; this revision has a known schema/runtime mismatch. |
| Import warnings mention unknown keys | Check exact spelling and supported properties. Warnings do not mean the property was implemented. |
| Preview errors expose snippets in diagnostics | Use synthetic/sanitized payloads when sharing profiles or diagnostic output. Decode diagnostics can include raw snippets. |

## Source reference

- [Original preview guide](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/doc/previews.md)
- [JSON schema](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/schemas/klogg-previews.schema.json)
- [Parser and recognized properties](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/previewconfigparser.cpp)
- [Rendering, capture contexts and runtime flags/bitfields](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/previewmessagetab.cpp)
- [Hex and expression helpers](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/previewdecodeutils.cpp)
- [Import/merge/order behavior](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/previewmanager.cpp)
- [Export menu](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/mainwindowproject.cpp) and [selected-profile serialization](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/configurationexport.cpp)
- [AT](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/config/preview_AT.json), [EHCP](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/config/preview_EHCP.json) and [EHCI](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/config/preview_EHCI.json) profiles


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
