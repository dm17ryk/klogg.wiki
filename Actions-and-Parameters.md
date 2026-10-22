# Actions and parameters

An Action is a reusable outgoing command: a fixed String or Hex String, a template filled from named parameters, or an expression that constructs a complete payload. Actions can be sent manually or linked to an [automatic response](https://github.com/dm17ryk/klogg/wiki/Automatic-Responses). Definitions are shared; each [communication session](https://github.com/dm17ryk/klogg/wiki/Communication-Streams) has its own connection and enablement state.

The examples below use an invented ASCII protocol. `SET LEVEL:25;` followed by CRLF is an example payload, not a built-in device command.

## Send your first action

1. Open a serial capture with **File > Open COM port...**, using serial settings required by your device.
2. Enable **Use this COM for actions**, or right-click its tab and enable **Actions enabled**.
3. Choose **Tools > Show actions**.
4. In **Action tabs**, select the connected capture that should receive manual commands.
5. Click **Add**. In the **Sequence** tab, enter a name such as `Read status` and choose **String**.
6. Enter your device's complete command in **String value**, including its terminator. **Enter inserts** lets you choose CRLF, LF, or CR. The String editor also understands displayed escapes such as `\r`, `\n`, `\t`, `\0`, and `\xHH`.
7. Save with **OK**, then press the action row's **Send** button.

For an unambiguous byte-oriented example, choose **Hex String** and enter `50 49 4E 47 0D 0A`. It sends the bytes for `PING` followed by CRLF. No automatic terminator is implied by a name or sequence type; include the bytes required by the device.

The window provides **Filter actions...**, **Edit**, **Duplicate**, **Delete**, **Move Up**, and **Move Down**. Filtering changes which rows you see; it does not disable definitions. Duplicate creates a separately named definition with its own ID. IDs, not row positions, identify actions in CLI requests and response steps.

## Choose among several communication tabs

You may enable Actions on several tabs at once. The **Action tabs** combobox lists connected, enabled sessions in the same CILogg window. Its selection receives manual sends even while you view another log tab. Selecting a log tab alone does not change this destination.

CILogg remembers the last explicit destination selection or successful manual send during the window's lifetime. If that session temporarily becomes unavailable, another eligible session can be selected automatically. When the remembered session returns, it is selected again unless you explicitly used another destination in the meantime. Opening a never-used Actions tab preserves an existing valid choice. This destination history is not saved across application restarts.

Paused, disconnected, and Actions-disabled sessions disappear from the picker. Send is unavailable when none remain. Automatic responses stay with the session that received the matching line; changing **Action tabs** does not reroute them.

For a modal parameter send, CILogg captures the action and destination before showing the dialog. If that destination changes, disconnects, or changes its Actions state while the dialog is open, the send is cancelled. Switching away and back still counts as a change: retry from the final intended destination.

## Build a command with a typed parameter

Suppose your device accepts a level from 0 through 100:

1. Add an action named `Set level`, with **Sequence type: String**.
2. Set **String value** to `SET LEVEL:${level};\r\n` using the editor's displayed escapes.
3. In **Parameters**, click **Add** to open **Parameter Definition**.
4. Set **Name** to `level`, **Label** to `Level`, **Type** to **Integer**, **Required** on, **Default** to `25`, **Minimum** to `0`, and **Maximum** to `100`.
5. Save the parameter, then the action.
6. Select its row. **Selected action parameters** expands below the table. Choose a value and click the row's **Send** or **Send selected action**; both use the values currently shown.

The value `25` produces `SET LEVEL:25;` followed by CRLF. Typed fields define the controls and validation. They are not the current values to transmit: choose those in the selected-action panel or, on a send path that opens one, the **Send action** parameter dialog.

Parameter names must be unique identifiers beginning with a letter or underscore, followed by letters, digits, or underscores. Use `${level}` in a sequence; the older `{level}` spelling remains accepted. Keep the name in the definition, payload, response binding, and CLI values identical.

## Choose parameter controls

| Type or option | Typical use |
| --- | --- |
| Text, Integer, Decimal, Boolean | Free text, signed integer values, finite decimal values, and on/off data. |
| Choice | One labelled option with an underlying value; use a combo box or radio buttons. |
| Multiple choices | Several values, usually displayed as check boxes. Reduce them with **Bitwise OR**, **Comma separated**, or a **Custom separator**. |
| Date, Time, Date/time | Calendar/time entry, normalized with an optional Qt date/time format. |
| IP address, MAC address, Phone number | Text with the implemented syntax checks. |
| Hex bytes | Hexadecimal byte text, optionally converted to binary with an expression. |
| Presentation | **Automatic**, **Text box**, **Combo box**, **Radio buttons**, or **Check boxes**. Check boxes require Multiple choices. |

Choice labels are for people; choice values are what the action receives. For example, `{"label":"Fast","value":2}` passes numeric `2`. For a bitmask parameter, selecting values `1` and `4` produces `5`. For a comma-separated parameter, the same selections produce `1,4`.

The structured editor lets you add, edit, delete, and reorder parameters and choices. **Advanced JSON > Apply JSON** is a compatibility route for replacing the parameter definitions with a JSON array. It is not the place to paste a values object such as `{"level":25}`.

## Validate and remember parameters

Before scheduling a typed action, CILogg checks missing required inputs, numeric conversion and bounds, choice membership for single-choice fields, configured regular expressions, and supported date/time and address formats. Unknown supplied names are rejected unless declared as legacy template variables. Definitions also reject duplicate names, malformed validation expressions, and choice fields without choices.

**Required** requires a supplied value or a default; use a validation preset such as **Any non-empty text** when an empty string must also be rejected. Custom patterns use Qt regular expressions. Anchor a whole-field constraint, for example `^[A-Z]{3}$`, when partial matches should not pass. **Step** configures supported numeric controls; it is not a general protocol rule enforcing divisibility in CLI inputs.

The IP type's base check accepts address-like characters; it does not fully validate every IPv4 octet or IPv6 address. Add an appropriate validation pattern or expression for stricter device requirements. Likewise, packing a number into a byte width does not enforce that your protocol's range is sensible: declare bounds on the input.

**Remember last value** saves non-sensitive values, with up to ten recent parameter sets available through **History**. **Sensitive** fields are excluded from that history and cause the complete outgoing action payload to be redacted in action/TX observations and transmit logging. Sensitive values still go to the device, and device echoes are ordinary incoming capture data.

A field's **Value expression** transforms its normalized input using the variable `value`. For example, `hex(value, 2)` converts `5` to `05`. Later fields can refer to earlier normalized fields. Reordering therefore matters when one field depends on another.

## Construct output with expressions

**Parameters > Output expression (advanced)** builds the complete result instead of substituting into the stored sequence. This is a small expression language, with literals, named values, lists, function calls, arithmetic, comparisons, boolean/bitwise operators, and `condition ? a : b`. It does not execute Python or a shell.

Examples entered directly in the expression editor:

```text
concat("SET LEVEL:", str(level), ";\r\n")
utf8(concat("LABEL:", label, "\r\n"))
bytes(hex_bytes("AA 55"), u16le(level), u8(0))
```

The first returns text, encoded according to the sequence type; a String sequence uses Latin-1. `utf8(...)` returns explicit UTF-8 bytes. The third returns bytes: with `level = 258`, it produces `AA 55 02 01 00`, provided the field permits 258.

| Helpers | Result or purpose |
| --- | --- |
| `concat`, `str`, `int`, `hex` | Text assembly and conversion; `hex(n, width)` uses uppercase hexadecimal digits. |
| `utf8`, `latin1`, `hex_bytes`, `bytes` | Explicit text encoding, hex decoding, and byte concatenation. |
| `u8`, `u16le`, `u16be`, `u32le`, `u32be`, `u64le`, `u64be` | Integer packing in a named width and byte order. |
| `sum8`, `xor8`, `crc16_modbus`, `crc16_ccitt`, `crc32` | Numeric checksum results; pack the result to control its wire representation. |
| `join`, `split`, `replace`, `upper`, `lower`, `trim`, `len` | Text/list transformations. |
| `slice`, `reverse`, `unique`, `sort`, `contains`, `lookup` | Data selection and mapping. |
| `ipv4_bytes`, `mac_bytes`, `bcd` | Common protocol representations. |
| `date_format`, `time_format`, `datetime_format` | Explicit temporal formatting. |
| `abs`, `round`, `floor`, `ceil`, `min`, `max`, `clamp` | Numeric transformations. |

For a fixed payload with a Modbus CRC in little-endian order, leave the separate checksum checkbox off and use:

```text
bytes(hex_bytes("01 03 00 00 00 01"), u16le(crc16_modbus(hex_bytes("01 03 00 00 00 01"))))
```

This produces `01 03 00 00 00 01 84 0A` by the implemented CRC algorithm and pack order. Expression strings support `\r`, `\n`, `\t`, quotes, and backslashes; use `hex_bytes` for arbitrary byte constants. JSON representations need the additional JSON escaping layer.

## Use the checksum controls

**Advanced** also provides **Enable checksum**, **Checksum algorithm**, and **Checksum placeholder**. This compatibility mechanism supports `sum8` and `crc16_ccitt`; it is separate from the expression helpers.

For a Hex String sequence `01 02 ${CHECKSUM}`, enabling `sum8` with placeholder `${CHECKSUM}` computes the checksum after removing the marker and inserts byte `03`. CCITT uses initial `FFFF`, polynomial `1021`, and inserts high byte first. String sequences insert uppercase hexadecimal text, and their checksum calculation includes the original String sequence containing its marker. For precise coverage or binary checksums, construct the payload and checksum explicitly with expressions. A byte-returning expression cannot use the nonempty checksum placeholder required by the editor; keep the compatibility checkbox off for that workflow.

## Repeat and cancel sends

**Advanced** offers **Initial delay** and **Repeat interval** in milliseconds, plus **Repeat count**. For count 3, delay 100, and interval 250, sends are scheduled at 100, 350, and 600 ms after invocation. A zero interval schedules the repeats together; it is not a request for unlimited repetition. Legacy JSON `repeat: true` ensures at least two sends, with the effective count being the larger of that minimum and `repeat_count`.

The GUI permits counts 1–1000 and delay/interval values up to 3,600,000 ms. Disconnecting/pausing a target or changing its **Actions enabled** state invalidates its pending sends. Re-enabling does not restart them. Changing only **Automatic responses enabled** cancels automatic work while preserving already queued manual sends. There is no dedicated per-action cancel command; choose timing and repeat count before sending.

## Manage definitions and send from the CLI

Save this single action object as `set-level.action.json`:

```json
{
  "id": 101,
  "enabled": true,
  "hidden": false,
  "name": "Set level",
  "sequence": {"type": "string", "value": "SET LEVEL:${level};\r\n"},
  "parameters": {
    "fields": [
      {"name": "level", "label": "Level", "type": "integer",
       "required": true, "default": 25, "minimum": 0, "maximum": 100}
    ],
    "delay": 0,
    "repeat_count": 1,
    "repeat_interval": 0
  }
}
```

With a running GUI, create it once and discover its stored ID:

```powershell
cilogg command --action create_action --json-file .\set-level.action.json --require-running
cilogg command --action get_actions --pretty --require-running
```

Save `{"level":25}` as `level.values.json`, then select a connected destination:

```powershell
$tab = 'replace-with-tab-id'
cilogg command --action set_actions_enabled --tab-id $tab --enabled --require-running
cilogg command --action select_actions_tab --tab-id $tab --require-running
cilogg command --action send_action --id 101 --params-json-file .\level.values.json --require-running
```

A selector-free `send_action` follows **Action tabs**. An explicit `--tab-id $tab` directly targets that connected session, including one whose automatic responses are disabled; direct targeting also bypasses the picker requirement for Actions-enabled sessions. Do not infer the intended target from whichever log tab is visible.

`update_action --id 101 --json-file ...` replaces an action's definition; `delete_action --id 101` removes it and removes its linked steps from responses. A full import file instead has top-level `version`, `actions`, and `responses` members. Versions 1, 3, and 4 are supported; current saves use version 4. **Tools > Import actions... > Import** replaces the current sets and persists immediately, so preserve an export before replacement.

The action-level JSON `enabled` flag is stored but is not currently a runtime send gate. `hidden` removes a definition from the main window's list. Neither is a substitute for the session's **Actions enabled** or automatic-response controls.

## Troubleshooting

| Symptom | Resolution |
| --- | --- |
| No connected Actions tab | Open/Play a capture, enable Actions, and choose it in **Action tabs**. |
| Missing required or unknown parameter | Check exact field names, defaults, and the values JSON object. |
| Values are shown but nothing is sent | Resolve the validation warning; values are validated before scheduling. |
| Command lacks its terminator | Include CR/LF bytes in the String, hex sequence, or expression. |
| Unexpected Unicode bytes | Use `utf8(...)` explicitly instead of the basic Latin-1 String path. |
| A delayed action disappears after reconnect | The old session generation was invalidated; invoke a new send. |
| Hidden or disabled-looking definitions still execute | Hiding affects the list, and action-level `enabled` is not a send gate. Review linked responses and per-tab switches. |

## Source references

Checked against commit `ca4c6074fea48643810ff6d92182146c427f1b65`; byte examples were derived from the source algorithms, not a device run.

- [Actions JSON schema](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/schemas/actions.schema.json)
- [Action editor](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/actioneditdialog.cpp)
- [Parameter definition controls](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/actionparameterdefinitiondialog.cpp)
- [Inline controls and history](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/actionparametersdialog.cpp)
- [Payload encoding, validation, and compatibility checksums](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/actionsconfig.cpp)
- [Expression language and helpers](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/actionexpression.cpp)
- [Send scheduling and generation checks](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/actionruntime.cpp)
- [Destination routing and modal safety](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/mainwindow.cpp)
- [Multiple Actions tabs](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/multiple-action-tabs.md)
- [CLI parser](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/cli.h)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
