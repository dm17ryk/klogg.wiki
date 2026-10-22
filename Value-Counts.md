# Value Counts

Value Counts answers questions such as “which status occurs most often?” or “how many times does each device ID appear?” It extracts a selected regex capture and aggregates every accepted occurrence into an exact frequency table for the chosen scope. Use [Regex Lab](https://github.com/dm17ryk/klogg/wiki/Regex-Lab) first when you need to understand the captures themselves.

This chapter describes the implementation at commit `ca4c6074fea48643810ff6d92182146c427f1b65`. Counts can be exact for a bounded or partial scan without being exhaustive for the whole live file. Always read the scope and completion status with the numbers.

![Value Counts dock beside the log viewer](https://raw.githubusercontent.com/dm17ryk/klogg/ca4c6074fea48643810ff6d92182146c427f1b65/docs/images/value-counts.png)

## Count a captured value in the GUI

1. Open **Tools → Value Counts** or click the frequency-bars toolbar button.
2. Enter a pattern that captures the value you want. In **Capture (0 = whole match)**, enter its group number or exact name.
3. Choose the source and scope. The default **Sample (1000 lines / 4 MiB)** keeps exploratory work bounded.
4. If using a Boolean expression, select its **Boolean subpattern (0-based)**. Captures remain separate for each subpattern.
5. Choose the missing-value policy, case options and maximum unique values. Click **Run**.
6. Inspect the status and the **Value**, **Count**, **Percent** and **First line** columns. Use **First page** and **Next page** for additional rows.

To try it without an open log, choose **Pasted text** and paste this synthetic input:

```text
level=INFO level=ERROR
level=INFO
```

Use pattern `level=(?<level>\w+)` and capture `level`. With case-sensitive aggregation and missing values skipped, the accepted occurrences are `INFO`, `ERROR`, `INFO`. The table therefore has `INFO = 2`, `ERROR = 1`, and a denominator of `3`. Two occurrences on one physical row both count.

The dock can float or dock in its main window. Its layout is saved with the window; the pattern, pasted text and results stay in memory. Export useful results before closing the application or before retained jobs expire.

## Understand what contributes to a count

An occurrence of the selected subpattern contributes the selected capture. Capture number `0` means the whole match. In requests, an integer capture selector means a numbered group; a string means an exact group name, even the string `"0"`. Typing numeric text into the GUI capture field is interpreted as a group number.

For Boolean patterns, the combined expression first decides whether the physical row qualifies. Only the chosen leaf's captures are aggregated. Selecting a leaf that has no match on a qualifying row follows the missing-capture policy. Captures in other leaves are not substituted.

The two case choices solve different problems:

| Control | Effect |
| --- | --- |
| Case-sensitive pattern | Changes which text the pattern matches |
| Combine case variants | Folds extracted values with Qt `QString::toCaseFolded()` before grouping and displays the folded key |

For example, case-insensitive matching can accept `level=INFO` and `LEVEL=Info`, while case-sensitive aggregation can still keep `INFO` and `Info` as separate values. Turning on **Combine case variants** combines them.

Missing and empty values are distinct:

- **Skip missing captures** excludes optional captures that did not participate and absent matches of the selected subpattern.
- **Count missing captures separately** creates a separate missing record.
- A matched empty string remains a text value; it is not converted to missing.
- Rows that fail the combined pattern contribute only if **Include nonmatching rows** is explicitly enabled; their contribution still follows the missing policy.

Percentages use **accepted counted occurrences**, excluding skipped missing captures. They do not divide by physical lines or all input rows. JSON exposes counts and denominators as decimal strings to preserve large integers. The output sorts by count descending, then ordinal UTF-16 text ascending; missing sorts after text when counts tie.

## Choose a scope and preserve its meaning

The same scopes are available as in [Regex Lab](https://github.com/dm17ryk/klogg/wiki/Regex-Lab): bounded sample, selected physical rows, completed search matches, whole-file snapshot and pasted text.

Selection includes discontiguous physical rows and the physical rows touched by partial text selections. Filtered-view selections map to the original file. Matches scope contains actual matches from a finished, current search, excluding context rows and marks. Refresh a stale viewer search before running this scope. A maximum-match limit on the original search remains part of the analysis provenance.

Whole-file scope explicitly freezes the starting file snapshot. It is not automatic live aggregation. Generation, encoding, byte watermark and provisional final-line bytes remain fixed. Appends produce **Newer data available**; rerun to include them. Rewrites and source closure make output historical and prevent navigation to an unverified old location.

As with capture analysis, subjects are raw decoded physical rows before display transformations. LF separators are removed; CR from CRLF remains. Stateful decoding may require reading the skipped prefix before a selected row, and that prefix work consumes resource budgets.

## Apply a value, navigate, or export

Select a retained row and click **Apply selected value** to create an escaped literal regex in the current search tab. Characters such as `.`, `[`, `*` and `(` are escaped, so the filter looks for the value itself. The command disables Boolean and inverse modes while preserving search context and limits. Missing and empty values do not have a literal filter.

Click **Go to first occurrence** to navigate to the first retained source location. This validates source provenance. A pasted-text job has no viewer location. Editing the draft prevents Apply/Open from using an older result as if it belonged to the new draft.

Click **Export CSV** to write the retained aggregate table. Export is atomic UTF-8, bounded, quoted and includes source identity plus completion/reason information. It rejects the source log as a destination. Incomplete output requires the explicit **Allow partial export** checkbox.

CSV preserves values verbatim, including formula-looking strings. When opening the CSV in a spreadsheet application, import value columns as text if they can contain strings such as `=example` or `+example`.

## Limits and partial results

The default unique-value maximum is `10000`; the GUI permits `1..10000`. The reducer also uses a conservative aggregate-byte budget within the smaller pending/result byte cap, normally 4 MiB. It stops exactly before the first occurrence rejected by a unique-value, memory, execution or result limit. It does not silently switch to estimates or a sampled approximation.

Read `complete` and `reason`, even when the terminal state is `completed`. A partial count is an exact count of accepted occurrences up to its stopping point. It cannot establish the ranking in unseen data. Cancelled jobs discard unpublished aggregates.

The shared analysis service also applies source-read bounds, a worker deadline, an overall job deadline, 64 MiB global retained output, a bounded job registry and ten-minute expiry for finished jobs. A default sample is limited to 1,000 rows / 4 MiB decoded text. See [Regex Lab](https://github.com/dm17ryk/klogg/wiki/Regex-Lab#resource-limits) for the common limits. Release finished work when you no longer need it.

## CLI and native MCP

A running CILogg instance is required. Save this complete request as `counts.json`:

```json
{
  "scope": "text",
  "text": "level=INFO level=ERROR\nlevel=INFO",
  "pattern": "level=(?<level>\\w+)",
  "counts": {
    "capture": "level",
    "subpattern": 0,
    "caseSensitive": true,
    "missing": "skip",
    "maxValues": 10000
  }
}
```

Start and inspect the job:

```console
cilogg command --action value_counts --json-file counts.json
cilogg command --action get_analysis_job --job-id JOB_ID
cilogg command --action get_analysis_results --job-id JOB_ID --page-size 200
cilogg command --action get_analysis_results --job-id JOB_ID --cursor RETURNED_CURSOR --page-size 200
```

Replace `JOB_ID` with the returned identifier and pass opaque `nextCursor` values unchanged. Wait for `completed`, `failed` or `cancelled` before interpreting final counts. A result page includes job/revision, provenance, completion/reason and its next cursor. Each aggregate row has a stable zero-based `rowIndex`, `value` or `null`, `missing`, count, percentage, denominator, first one-based `lineNumber` and zero-based UTF-16 spans.

The retained-row commands accept the same JSON shape. Save `row.json` as:

```json
{"jobId":"JOB_ID","rowIndex":0}
```

Then use:

```console
cilogg command --action get_value_count --json-file row.json
cilogg command --action apply_value_count --json-file row.json
cilogg command --action open_value_count --json-file row.json
```

`rowIndex` is the global retained-row index, not a page-relative position. Apply targets the selected/current search tab. Open navigates the retained source tab; an explicit selector must belong to that source's window. Use `--tab-id`, or `--window-index` with `--tab-index`, when targeting matters.

For export, save `export-counts.json`, replacing the path with an absolute local destination:

```json
{"jobId":"JOB_ID","filePath":"/absolute/path/counts.csv","allowPartial":false}
```

```console
cilogg command --action export_value_counts --json-file export-counts.json
cilogg command --action cancel_analysis_job --job-id JOB_ID
cilogg command --action release_analysis_job --job-id JOB_ID
```

On Windows, use an absolute Windows path with JSON-escaped backslashes, such as `C:\\Logs\\counts.csv`. `allowPartial:true` explicitly permits incomplete export. Cancellation is idempotent while retained; release frees the job. Expired or evicted jobs return `job_expired`.

Dock actions are `show_value_counts`, `get_value_counts` and `set_value_counts`. Set accepts a definition with pattern, scope, text, `sourceTabId`, options, counts, limits, visible/floating state and operation `run`, `cancel`, `release`, `first_page`, `next_page`, `apply`, `open` or `export`. Apply/Open take global `rowIndex`; export takes `filePath` and `allowPartial`.

Native MCP discovers the same actions through `cilogg_commands`. Invoke `cilogg_execute` with action `value_counts` and arguments `{"analysis_json":REQUEST}`. The shared Commander implementation serves both transports; see [MCP and AI Clients](https://github.com/dm17ryk/klogg/wiki/MCP-and-AI-Clients) and [Command Line Interface](https://github.com/dm17ryk/klogg/wiki/Command-Line-Interface).

## Troubleshooting

| Symptom | Likely explanation and next step |
| --- | --- |
| Counts exceed the number of input lines | Every match occurrence counts; one row can contain several values. |
| Percentages do not use the line total | The denominator is accepted counted occurrences. Check missing and nonmatching-row policies. |
| One missing record dominates | Check the selected capture and Boolean subpattern; skip missing values if they are outside the question. |
| Capitalization appears changed | Combine case variants displays the case-folded grouping key. |
| Apply/Open rejects a visible row | The draft changed, the source is historical, the value is empty/missing, or the job expired. Rerun the current draft. |
| Export rejects partial output | Inspect the reason; explicitly allow partial export only if its scope is appropriate. |
| The unique-value cap is reached | Narrow the extraction or scope; a high-cardinality field such as a timestamp may not be a useful grouping key. |

## Source reference

- [Value Counts guide](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/value-counts.md)
- [Analysis command and scope contract](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/analysis-commands.md)
- [Reducer options and counting semantics](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/logdata/src/valuecountjob.cpp)
- [Dock controls and operations](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/valuecountdock.cpp)
- [Public CLI action names](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/cli.h)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
