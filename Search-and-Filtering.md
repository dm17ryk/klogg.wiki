# Search and Filtering

Use the search bar between the two log panes to collect relevant rows in the **filtered view**. Use **QuickFind** to move between individual occurrences in the pane you are reading. Neither operation changes the source file.

For a first investigation, open a log, search for an error or request identifier, add surrounding context, and select a result to inspect its location in the main view. See [Navigation and Selection](https://github.com/dm17ryk/klogg/wiki/Navigation-and-Selection) for marking and exporting the evidence you find.

## Run a filter

1. Focus the search field with **Ctrl+S** or **Ctrl+Shift+F**, or click it.
2. Set **Use regex**, **Match case**, **Inverse match**, and **Boolean search** as needed. These are icon buttons; their tooltips identify them.
3. Enter the pattern and press **Enter**, or click **Search**.
4. Read the match count and inspect the lower pane. Results remain in source-file order. Selecting a filtered row also locates it in the main view.
5. Edit the expression and run **Search** again when you want a different result set. The stop button can interrupt an active search.

Typing into the main filter field does not itself run a new filter. The preference **Run search on add or replace pattern** applies to patterns inserted through selection/predefined-filter operations; it is not a main-filter “search on every keystroke” setting.

Fresh views default to regular expressions, case-sensitive matching, Boolean search off, and Auto-refresh off. Restored views and saved preferences can have different values. A blank expression clears the search matches; marked rows can still be visible.

## Choose a matching mode

| Need | Controls | Example |
|---|---|---|
| Find ordinary literal text | Turn **Use regex** off | `request.id=42` |
| Match a family of messages | Turn **Use regex** on | `Entering (Open\|Close)Connection` |
| Find alternatives | Regex alternation | `timeout\|connection refused` |
| Remove lines that satisfy an expression | Enable **Inverse match** | Search `heartbeat` to retain other rows |
| Require several conditions on the same row | Enable **Boolean search** | `"ERROR" and "request=42"` |
| Jump to one occurrence without rebuilding the lower pane | QuickFind | Find the next `request=42` |

Regular expressions are evaluated against individual source lines. `.*` spans characters within a line; it does not combine several log rows into one multiline message. For example, `Created a .* connection` finds a line containing that phrase with any intervening text.

With regex off, punctuation such as `.` and `[` is intended as literal text. There is a current source caveat for a top-level `|`: the main matcher splits it into alternatives before literal escaping. To search for a literal pipe reliably in this snapshot, enable regex and escape it, for example `A\|B`, or use QuickFind with **Fixed Strings**. Do not use `A|B` in the main fixed-string filter when you need the exact pipe character.

### Contains, whole word, and whole line

Open **Advanced** beside the search controls and choose **Match mode:**.

| Mode | Meaning |
|---|---|
| **Contains** | The pattern can match anywhere in the row. This is the default. |
| **Whole word** | The match must have no word character immediately before or after it. For example, `error` does not match the word `errors`. |
| **Whole line** | The expression must match the entire physical source line. |

These modes work with literal patterns and regex patterns. Whole word is not a separate “split on spaces” operation: word boundaries use the regex engine's word-character rules. Whole line and Boolean search cannot be combined. Enabling Boolean search while Whole line is selected returns the mode to Contains; the incompatible control is disabled.

### Logical combinations

In **Boolean search**, put each subpattern in double quotes. **Use regex** determines whether those quoted subpatterns are regexes or literal strings. The logical operators combine their yes/no results for the same source row.

| Expression | Keeps rows where… |
|---|---|
| `"ERROR" and "request=42"` | Both patterns match |
| `"ERROR" or "WARN"` | Either pattern matches |
| `"request=42" and not("heartbeat")` | The request matches and the heartbeat pattern does not |
| `("ERROR" or "WARN") and "service=api"` | Either severity matches, together with the service pattern |

`&` and `|` are also accepted as logical combination operators. The parser additionally accepts `nand`, `nor`, `xor`, `xnor`, and `!`. Parentheses make grouping explicit; use the word forms and `not("pattern")` for expressions that are easy to review. Escape a double quote inside a subpattern as `\"`.

**Inverse match** negates the result of the complete expression. It differs from placing `not(...)` around just one Boolean subpattern.

If compilation fails, the search status displays **Error in expression** with details when available. Correct the pattern before treating the lower pane as a completed result.

## Add context without changing what counts as a match

1. Open **Advanced**.
2. Set **Before:** and **After:** to the number of source rows you want around each true match.
3. Leave **Link Before and After** checked to change both counts together, or clear it for asymmetric context.
4. Run the search again.

Both context counts start at zero. Context stays within the file boundaries. Overlapping windows are merged, so a row is not repeated simply because it surrounds two matches. A dashed separator marks a gap between nonadjacent context groups.

The match count counts matching **rows**, not occurrences, context rows, or manual marks. A row with three matching words contributes one match. Context rows help explain a match but do not acquire a match indicator unless they independently satisfy the expression.

### Limit a broad search

Under **Advanced**, check **Limit** beside **Maximum matches:** and choose a count. The unchecked default is unlimited; the inactive count field initially shows `1000`.

The limit retains the first matching rows in source order. Context and marked rows can make the displayed row count larger than that number. A limit of zero permits no true matches, although Marks and matches mode can still show marks.

When the limit is reached, the status reports **match limit reached; auto-refresh suspended**. This is a capped result, not evidence that no later matches exist. Increase or remove the limit and run the search again to inspect more of the file. For growing logs, restart/rearm the search after changing the limit; see [Live Logs and Rotation](https://github.com/dm17ryk/klogg/wiki/Live-Logs-and-Rotation).

## Decide what the lower pane shows

The visibility selector at the left of the search bar offers:

| Mode | Visible rows |
|---|---|
| **Marks and matches** | Search matches with their requested context, plus marked rows; this is the default |
| **Marks** | Manual marks |
| **Matches** | Search matches with their requested context |

Use **1**, **2**, or **3** while a log pane has focus to choose these modes directly. **V** cycles forward and **Shift+V** cycles backward. Starting a search from Marks mode switches back to Marks and matches so its results are visible.

Red circles identify matches. Blue arrows identify marked rows; a marked match uses a violet arrow. The overview at the right of the main pane shows the distribution of matches and marks. Marking is independent of changing the expression.

## Keep and compare searches

1. Run a search whose results you want to retain.
2. Enable **Keep Results** (the lock button; default shortcut **9** while a log pane has focus).
3. Enter the next expression and run **Search**.

The previous result stays in a tab in the lower pane, and the new search gets another tab. The Keep Results button resets after this operation. Despite its older tooltip mentioning a “new window,” the implementation creates a **filtered-view tab** inside the current file view.

Select a retained tab to restore its expression, matching controls, context, and maximum-match settings. The main pane's match indicators follow the selected result tab. A retained result is useful for comparison during the investigation; export it when you need a separate evidence file. Do not treat retained tabs as a permanent archive of a changing source.

## Reuse patterns

Recent search expressions are available from the search field's dropdown and completion list. Its context menu includes **Edit search history**, **Clear search history**, and **Save as Filter**. Completion follows the Match case setting; history size is configurable in [Settings and Performance](https://github.com/dm17ryk/klogg/wiki/Settings-and-Performance).

For named reusable patterns, open **Tools > Predefined filters...**. Each filter has a name, a pattern, and a regex/literal setting. Select filters from the dropdown beside the search field. Multiple chosen patterns are combined using regex alternation or Boolean `or` when those modes are enabled. Inspect the resulting expression before running it, particularly in fixed-string mode.

You can also select a text portion in a log pane and use its context menu:

| Command | Default shortcut | Effect |
|---|---|---|
| **Replace search** | **Shift+R** | Use the selected text as the search pattern |
| **Add to search** | **Shift+A** | Add it as another alternative in regex/Boolean mode |
| **Exclude from search** | **Shift+E** | Add a negated condition, enabling Boolean search |

Run Search after editing unless **Run search on add or replace pattern** is enabled. Use [Regex Lab](https://github.com/dm17ryk/klogg/wiki/Regex-Lab) when you need to inspect captures or test an expression against a deliberate sample before applying it.

## QuickFind: move within the active pane

1. Click the main pane or the filtered pane you want to search.
2. Use the platform **Find** shortcut, normally **Ctrl+F** on Windows/Linux, or the forward/backward shortcuts **'** and **"**.
3. Enter text, set **Ignore case**, and choose **Next** or **Previous**. Enter confirms a forward search.
4. In the log pane, use **N** / **Shift+N** or **Ctrl+G** / **Ctrl+Shift+G** to repeat forward/backward. The platform Find Next/Previous bindings are also registered.

QuickFind searches the active pane's data. In the filtered pane it visits displayed rows, which may include marks and context. It does not replace the filter expression or create a new filtered result.

With a text portion selected, **\*** or **.** finds its next occurrence, and **/** or **,** finds its previous occurrence. Selection-derived text is escaped as literal text when QuickFind is configured for regexes.

QuickFind defaults to **Fixed Strings** and incremental searching, independently of the main filter's **Extended Regexp** default. Set **QuickFind search type** and **Incremental** in **File > Preferences... > General**. Closing the QuickFind bar cancels an incremental search; boundary notifications explain when no occurrence is found before the end or beginning.

## Source references

This chapter follows source snapshot [ca4c607](https://github.com/dm17ryk/klogg/commit/ca4c6074fea48643810ff6d92182146c427f1b65). Current controls and behavior take precedence over older prose in `DOCUMENTATION.md`.

- [Search controls, retained tabs, context and limits](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/crawlerwidget.cpp)
- [Displayed rows, match limits and context groups](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/logdata/src/logfiltereddata.cpp)
- [Matching modes](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/regex/include/regularexpressionpattern.h), [logical parser](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/regex/src/booleanparser.cpp), and [main matcher, including literal-pipe caveat](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/regex/src/regularexpression.cpp)
- [QuickFind controls](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/quickfindwidget.cpp), [literal selection handling](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/quickfindpattern.cpp), and [default shortcuts](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/settings/src/shortcuts.cpp)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
