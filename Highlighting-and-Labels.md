# Highlighting and Labels

Highlighters give recurring message types a consistent appearance. Color labels let you quickly emphasize the literal identifiers you are investigating. They complement [Search and Filtering](https://github.com/dm17ryk/klogg/wiki/Search-and-Filtering): coloring a line does not make it a search result or a manual mark.

## Choose the right kind of emphasis

| Tool | Best for | What it changes |
|---|---|---|
| Highlighter sets | Reusable rules such as errors, warnings, device names, or structured fields | Foreground/background colors for a whole matching row or matching portions |
| Color labels | Quickly distinguishing selected request IDs, addresses, or other literal strings | All occurrences of each labeled string in the main and current filtered view |
| Main-search highlight | Seeing the text responsible for the active ordinary search | Matching text, when enabled in Preferences |
| QuickFind | Tracking the occurrence you are navigating to | QuickFind matching portions |
| Marks | Returning to selected source rows | Gutter indicators and optional inclusion in the filtered view |

## Create and activate a highlighter set

1. Open the top-level **Highlighters > Configure highlighters...** menu.
2. In the **Highlighters** tab, use the plus control under **Available sets** to add a set. Enter a useful **Set name:**, such as `Application severities`.
3. In the set's rule list, use its plus control to add a highlighter.
4. Enter **Matching Pattern:** and choose **Pattern type:**: **Extended Regexp** or **Fixed Strings**.
5. Set **Ignore case**, **Fore Color:**, and **Back Color:**. Leave **Highlight only match** off to color the whole row.
6. Add more rules, arrange them with the up/down controls, and accept the dialog.
7. In the **Highlighters** menu, check the set you want to apply. The log context menu also has a **Highlighters** submenu.

For example, create a red-background rule for `ERROR` and an amber-background rule for `WARN`, both using Fixed Strings. Use regex when messages have a varying shape, such as `status=[45][0-9][0-9]`.

More than one set can be active at once. Their menu entries are independent checkboxes; choosing **None** deactivates all sets. Active set selection is saved in the highlighter configuration. It is a shared collection, so do not treat the checked sets as private settings attached only to one file.

Older `DOCUMENTATION.md` text says that only one set can be active and places the selector under Tools. The current implementation supports multiple sets and has a top-level Highlighters menu.

## Highlight just a field

Enable **Highlight only match** when a whole-row color would hide too much information.

- Without capture groups, the matching portion is colored.
- With capture groups, the captured portions are colored instead of the entire regex match.
- Use noncapturing groups, `(?:...)`, for structure you do not intend to color.

For example, the regex `request=([A-Za-z0-9-]+)` with Highlight only match colors the captured request value. A pattern such as `(?:ERROR|WARN)` colors the matching word without introducing an extra capture.

**Variate colors** is available for match-only highlighting. It produces stable color variations based on the matched/captured text, helping distinct IDs stand apart while retaining the rule's base color. It does not assign a separately configurable palette to every value. The variance setting has no effect on a whole-line rule.

Highlighters accept regexes or literal strings. They do not interpret the Boolean expression language from the main filter bar. For a rule matching either ERROR or WARN, use regex alternation `ERROR|WARN` rather than `"ERROR" or "WARN"`.

## Resolve overlapping rules

Order matters at two levels: the order of sets in **Available sets**, and the order of rules within a set. Active sets are combined in their configured order, and the combined rules are applied **from bottom to top**. A rule nearer the top therefore has higher priority where it overlaps a lower rule.

A whole-line rule replaces the earlier rule ranges for that row. A higher-priority match-only rule can then color its matching portions over the line's base color. Place broad defaults lower and specific exceptions higher. Changing the order in which you check sets in the menu does not change their configured precedence.

The display also layers other effects over configured highlighters:

1. Configured active-set rules establish the base highlighting.
2. Main-search text highlighting, when eligible and enabled, is added.
3. Color labels are added over those rules.
4. QuickFind matches are added.
5. A partial-text selection is drawn over the other highlighted portions.

Whole-row multi-selection uses the selection palette and suppresses the normal rule/search/label layers for those rows; QuickFind highlighting can still be visible. If a color appears to disappear while selecting evidence, clear the selection before changing the rule.

The **Highlight matches** preference applies to ordinary non-inverse, non-Boolean main searches. The renderer deliberately does not paint a single main-search substring highlight for Boolean or inverse results. A matching row can still have its red gutter indicator and any configured highlighter colors.

## Add a color label while reading

1. Select the identifier or text portion you want to recognize elsewhere. Double-click selects a word; dragging selects a more precise portion.
2. Use **Color labels** in the log context menu, or press **Ctrl+Shift+1** through **Ctrl+Shift+9**.
3. Repeat for other strings. Any one label can contain several strings.
4. Use **Ctrl+D** for the next enabled color in the cycle when assigning labels to new strings.

Color labels are case-sensitive literal-string rules, so punctuation in a selected ID is not interpreted as regex syntax. They help track the same value wherever it appears in the view; they do not filter out unrelated rows.

Direct label assignment is a toggle. Assigning the same label to an already labeled string removes that label; assigning a different label moves the string to the chosen color. The next-color command is also a toggle for an already labeled string, so use an explicit numbered label when you want to recolor it.

### Remove labels and configure the palette

| Need | Action |
|---|---|
| Remove the selected string's label | Select the same string and choose **Color labels > None**, or toggle its numbered label |
| Remove all current color-label strings | **Ctrl+Shift+0**, or **Color labels > Clear all** |
| Rename a color or change its appearance | **Highlighters > Configure highlighters... > Color labels** |
| Skip a color when using Ctrl+D | Clear **Include into cycle** for that color |

There are nine configured color labels. Each has a name, foreground color, background color, and Include into cycle setting. All nine participate in the cycle by default. If no colors are included, Ctrl+D makes no change.

Color-label strings belong to the current file's working view. Reusable highlighter definitions and their palette are configuration; do not assume that temporary selected strings have been exported merely because you exported a highlighter set.

## Share reusable rules

The highlighter dialog has **Export** and **Import** controls. Export opens the configuration-export chooser for highlights; use it to select the groups and output form you need. Highlighter files use `.conf`; the current exporter adds that extension if it is missing.

Import can read more than one `.conf` file. In this dialog, an incoming set is skipped if **either its ID or its name** already exists. Import therefore adds new sets rather than overwriting an existing set in place. If an edited set appears not to import, check both identity and name before trying again.

See [Projects and Configuration](https://github.com/dm17ryk/klogg/wiki/Projects-and-Configuration) for the broader configuration/project workflow and export choices.

## Source references

- [Nonexclusive active-set selection](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/highlightersmenu.cpp)
- [Rule evaluation, capture handling, variance, set combination and defaults](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/highlighterset.cpp)
- [Rendered layer precedence and label context menu](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/abstractlogview.cpp)
- [Color-label toggle/cycle behavior](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/colorlabelsmanager.cpp) and [default shortcuts](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/settings/src/shortcuts.cpp)
- [Highlighter export/import and duplicate checks](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/highlightersdialog.cpp)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
