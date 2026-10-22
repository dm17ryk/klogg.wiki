# Regex Lab

Regex Lab evaluates a pattern against a frozen set of physical log rows and shows the captures behind the result. Use it to develop a search, understand repeated matches, or check an optional group before applying the pattern to the viewer. For frequencies of captured values, use [Value Counts](https://github.com/dm17ryk/klogg/wiki/Value-Counts). For decoding one structured message, use [Message Previews](https://github.com/dm17ryk/klogg/wiki/Message-Previews).

This chapter describes the implementation at commit `ca4c6074fea48643810ff6d92182146c427f1b65`.

![Regex Lab dock with completed snapshot results](https://raw.githubusercontent.com/dm17ryk/klogg/ca4c6074fea48643810ff6d92182146c427f1b65/docs/images/regex-lab.png)

## Try a pattern without changing the viewer search

1. Open **Tools → Regex Lab**, use its toolbar button, or select rows in a viewer and choose **Analyze selected rows in Regex Lab** from the viewer menu.
2. Choose **Source**. **Current tab at Run** resolves the source when you start the job; selecting a particular tab makes that choice explicit.
3. Choose **Scope**. Start with **Sample (1000 lines / 4 MiB)** while developing a pattern, or **Pasted text** for an isolated example.
4. Enter the pattern and choose matching options. Click **Run**.
5. Select a result row to inspect every subpattern's captures and spans. Use **First page** and **Next page** to browse the retained output.
6. When the current draft has compiled successfully, click **Apply to current search** to use it in the viewer's search controls.

For a synthetic example, select **Pasted text**, paste:

```text
INFO request=17 status=OK
WARN request=18 status=RETRY
ERROR request=19 status=FAIL
```

Use this pattern:

```regex
(?<level>INFO|WARN|ERROR) request=(?<request>\d+) status=(?<status>\w+)
```

The named groups make it easy to check that the level, request number and status are captured separately. Turn on **Include nonmatching rows** if you also want to inspect rows that fail the combined condition.

Each main window has its own Regex Lab dock. You can move, float, close and reopen it. The window session saves its layout; patterns, pasted text and results remain in memory and are not a saved library of expressions.

## Choose the intended scope

| GUI scope | Request value | What is frozen at Run |
| --- | --- | --- |
| Sample (1000 lines / 4 MiB) | `sample` | A bounded sample, stopping at either 1,000 physical rows or 4 MiB of decoded text |
| Selected physical rows | `selection` | Selected physical rows, including discontiguous selections |
| Completed search matches | `matches` | Actual matching rows from a completed, current search |
| Whole file snapshot | `whole_file` | The file snapshot available when the run starts |
| Pasted text | `text` | The supplied text, independent of an open source tab |

A partial text selection includes its physical rows. Selections made in the filtered viewer map back to original physical rows. Context rows and marked rows do not become search matches merely because they are visible in that viewer. An empty selection or empty completed-match set is a valid empty scope.

The **Completed search matches** scope requires a finished search against the current source revision. If the file has grown since that search, refresh the search first. A search that stopped at its maximum-match limit can still be incomplete; its limits are recorded in the analysis source description. Analysis of those rows does not turn them into an exhaustive whole-file result.

Analysis reads raw decoded physical lines before tab expansion, ANSI stripping, annotations and other display transforms. LF separators are removed; CR from a CRLF record remains part of the subject. Pasted CRLF, CR and LF separators are preserved through editing and undo. Anchors and literal carriage returns can therefore behave differently from what a cleaned-up viewer display suggests.

For stateful encodings, the scanner decodes the required prefix, including skipped rows, to reach selected rows correctly. That work counts toward time and record budgets. A very large skipped-prefix record can stop a sparse selection run even though the selected row itself is short.

## Matching and capture results

The controls include **Case sensitive**, **Boolean**, **Literal text**, **Exclude**, **Include nonmatching rows**, and the match modes **Contains**, **Whole word**, and **Whole line**. Boolean mode uses CILogg's quoted-expression syntax, such as `"ERROR" or "WARN"`. Boolean plus whole-line mode is rejected.

Regex Lab uses a supervised Qt `QRegularExpression` capture worker, including in builds whose normal viewer search can use an accelerated backend. The status identifies the actual analysis backend. It evaluates each physical subject independently; this is not a multiline message assembler.

The result table shows **Source line**, **Combined**, **Occurrences**, and **Raw text**. Capture details preserve:

- The combined Boolean outcome and each subpattern's own outcome.
- Every repeated match occurrence and its numbered and named groups. Group `0` is the whole match.
- One-based physical source line numbers.
- Zero-based UTF-16 start offsets and lengths. These are not UTF-8 byte offsets or display columns.
- The difference between an unmatched optional group (`null`, offset `-1`) and a participating empty group (`""`, with a valid offset).

Boolean subpatterns retain separate capture namespaces. Do not assume that group `1` in one leaf is group `1` in another leaf. A non-BMP character can occupy two UTF-16 units, so a capture's span may differ from a count of visible characters.

## Completion, appends and historical output

**Completed** means the job stopped normally; it does not by itself mean the entire intended source was scanned. Read the completion flag and partial reason. A clipped sample, source/search limit, timeout or result cap can leave useful partial output. There is no implicit estimate of unseen matches.

The starting source generation, encoding, byte watermark and provisional final-line bytes are frozen. Appending to a live log sets **Newer data available** and does not extend or restart the active run. Click **Run** again to include the appended data.

If the source is closed, rewritten, replaced or otherwise no longer matches its provenance, output can remain visible as historical evidence. Activating a result validates the original source location before navigation. Inline-text results have no source-viewer location.

Editing the draft prevents a pending older run from replacing the draft's prior output. It also means that a previously compiled pattern is not proof that the edited draft is valid. Run the current draft before applying it. Applying uses the existing Search command and preserves context, limits, auto-refresh and keep-results settings; it does not edit saved filters or preview definitions.

## Resource limits

The GUI exposes a **Worker budget (ms)**, default `2000`, in the range `1..30000`, and a **Job budget (ms)**, default `60000`, in the range `1..600000`. The job budget includes queue and delivery-credit waits.

The shared service also bounds source reads and retained output. Relevant defaults are:

| Bound | Value |
| --- | --- |
| Inline text | 2 Mi UTF-16 code units, approximately 4 MiB |
| Pattern input | 64 KiB UTF-8; at most 64 Boolean leaves and 128 capture groups per leaf |
| Physical record | At most 1 MiB raw bytes |
| Worker batch output | 10,000 occurrences or 4 MiB serialized output |
| Retained results per job | 10,000 records or 16 MiB |
| Shared retained output | 64 MiB globally |
| Result pages | Default 200 records; requested size clamped to `1..1000`, with an 8 MiB envelope bound |
| Finished-job lifetime | Ten minutes, unless released or evicted earlier |

There may be two running jobs and eight additional admitted jobs. The registry retains at most 26 jobs, including empty jobs. The service can evict older finished work to remain bounded. Treat returned effective limits as authoritative for a particular run.

## Commander, CLI and native MCP

A running CILogg instance is required. These commands operate the receiving window's dock:

```console
cilogg command --action show_regex_lab --window-index 0
cilogg command --action set_regex_lab --json-file lab.json --window-index 0
cilogg command --action get_regex_lab --window-index 0
cilogg command --action apply_regex_lab_pattern --window-index 0
```

Save this complete synthetic request as `lab.json`:

```json
{
  "pattern": "(?<level>ERROR|WARN) (?<message>.*)",
  "scope": "text",
  "text": "ERROR example\r\nWARN another example",
  "options": {
    "caseSensitive": true,
    "includeUnmatched": true
  },
  "visible": true,
  "operation": "run"
}
```

`set_regex_lab` accepts draft keys `pattern`, `scope`, `text`, `sourceTabId`, `options`, `limits`, `visible` and `floating`. Semantic operations are `run`, `cancel`, `release`, `first_page` and `next_page`. A definition containing only `activateResultIndex` activates that zero-based index in the current page.

Use `--window-index`, `--tab-id`, or `--window-index` with `--tab-index` to target an existing window/tab. The selected tab supplies the source when configuring/running and the search destination when applying. It must belong to the receiving window. Paging and visibility changes do not silently create a new draft revision.

For direct analysis without changing the dock, save the example as `evaluation.json` with `visible` and `operation` removed, then start it with:

```console
cilogg command --action regex_evaluate --json-file evaluation.json
```

Direct requests can include `requestRevision` as a decimal string, matching options and lower resource limits. Use a decimal string for revisions that may exceed JSON's exact-number range. `--analysis-json` is an inline-object alternative to `--json-file`; files avoid OS command-line size limits and have a 16 MiB request-file bound. The smaller text/pattern limits still apply. Native MCP's `analysis_json` accepts an object or JSON string and must not be combined with `json_file`.

For exact machine-readable captures, use the returned job ID with the shared analysis commands:

```console
cilogg command --action get_analysis_job --job-id JOB_ID
cilogg command --action get_analysis_results --job-id JOB_ID --page-size 200
cilogg command --action get_analysis_results --job-id JOB_ID --cursor RETURNED_CURSOR --page-size 200
cilogg command --action cancel_analysis_job --job-id JOB_ID
cilogg command --action release_analysis_job --job-id JOB_ID
```

Pass each opaque cursor unchanged; it belongs to one job. Poll until `completed`, `failed` or `cancelled`, then inspect `complete` and `reason`. Cancellation is idempotent while the job remains retained. Release frees its retained work; expired, released or evicted jobs return `job_expired`.

Native MCP discovers these actions through `cilogg_commands` and invokes them through `cilogg_execute`. For `set_regex_lab`, supply the same JSON object as `analysis_json` or `definition`. `get_regex_lab` is a bounded dock-state view: its pasted-text preview is limited to 4,096 UTF-16 units and explicitly marked if truncated. Use analysis-result pages for exact capture data.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| A sample stops at 1,000 rows | Choose whole-file scope explicitly if you need a larger snapshot; inspect all other limits as well. |
| `stale_search` | Finish a new viewer search against the current source before using matches scope. |
| A pattern behaves differently from normal search | Inspect the reported Qt capture backend, Boolean mode, match mode and raw line endings. |
| Apply remains unavailable after editing | Run the current draft and allow compilation to succeed. |
| A visible old result cannot navigate | Its source may be closed or rewritten; reopen/rerun against the current source. |
| A job times out or becomes partial | Reduce the scope or simplify the expression; inspect the structured reason before raising a budget. |
| A returned state omits the end of pasted text | The dock state is a preview; retrieve the retained analysis records. |

## Source reference

Pinned implementation and behavior references:

- [Regex Lab guide](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/regex-lab.md)
- [Analysis command contract](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/analysis-commands.md)
- [Capture worker contract](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/regex-analysis-worker.md)
- [Bounded analysis lifecycle](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/analysis-scan-jobs.md)
- [Dock controls and draft operations](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/regexlabdock.cpp)
- [Public CLI action names](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/app/cli.h)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
