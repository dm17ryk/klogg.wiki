# Navigation and Selection

The main pane shows the source log. The filtered pane shows the rows chosen by [Search and Filtering](https://github.com/dm17ryk/klogg/wiki/Search-and-Filtering). Physical source line numbers connect the two views, including when filtering hides the intervening rows or text wrapping adds visual continuations.

## Move between a result and its source

1. Run a search and select a row in the filtered pane.
2. Read that row in the main pane, where the surrounding source remains available.
3. Use the right-hand overview to see where other matches and marks occur in the whole file.
4. Enable **View > Line numbers in main view** or **View > Line numbers in filtered view** when you need explicit locations.

Line numbers are one-based. Filtered-view numbers refer to the **original source**, not a new consecutive numbering of results. The default is to show line numbers in the filtered pane and hide them in the main pane.

Use **Edit > Go to line...**, or **Ctrl+L**, to jump to a known source line. Switch files with **View > Opened files**, file tabs, or the **Ctrl+Shift+O** file chooser.

### Useful default navigation keys

These defaults apply while a log pane has focus. The **Shortcuts** tab of Preferences can override them. Platform bindings such as Copy and Find can differ by operating system.

| Keys | Action |
|---|---|
| **Up / K**, **Down / J** | Move the selected row up or down |
| **Ctrl+Up**, **Ctrl+Down** | Scroll by a page vertically |
| **Left / H**, **Right / L** | Scroll horizontally |
| **Home**, **^**, or bare **0** | Move to the start of the current line |
| **$** | Move to the end of the current line |
| **End** | Move to the right of the text |
| **Ctrl+Home** | Select and display the first row |
| **Ctrl+End**, **Shift+G** | Select/display the bottom; repeating when already at the bottom can enter Follow mode |
| **Ctrl+L** | Open Go to line |
| **Space** | Move focus between the main and filtered panes |
| **W** | Toggle text wrapping |
| **+**, **-** | Increase/decrease the main pane's share of the split view |
| **Ctrl+mouse wheel** | Increase/decrease the log font size |

Do not rely on older documentation's `g`, `G`, or `Alt+G` descriptions as default bindings: the current default shortcut table does not assign the numeric “jump to line number” action, and numeric keys also have default filter-control bindings. Ctrl+L is the verified dialog shortcut.

Dragging the divider between panes changes their sizes. The log context menu's **Save splitter position** command saves the current split for reuse.

## Select text or whole rows

CILogg has two selection modes: a text portion within a row, and a set of whole rows. A new gesture can replace the current mode.

| Gesture in either log pane | Result |
|---|---|
| Click a row | Replace the selection with that whole row |
| Double-click text | Select the word at that position |
| Drag text | Replace the selection with a text portion or a continuous row range |
| **Ctrl+click** | Add an unselected row, or remove a selected row |
| **Shift+click** | Replace the selection with the range from the anchor to the clicked row |
| **Ctrl+Shift+click** | Add the anchored range while retaining other selected rows |
| **Shift+Up / Shift+Down** | Extend the range using the existing anchor |
| **Ctrl+A** | Select all rows in the active pane |

An ordinary click or Ctrl+click sets the anchor, including a Ctrl+click that removes a row. Repeated Shift operations keep that anchor. QuickFind also establishes an anchor so a following Shift gesture can extend from the found occurrence.

Ctrl+click during partial-text selection starts a whole-row selection. Partial text and discontiguous row sets are not combined in one selection. Clicking any wrapped continuation selects its physical source row; it does not create a duplicate row.

The gutter with circles/arrows is reserved for marking. Click the text area when you intend to select rows. Adding Ctrl or Shift to a gutter click retains the marking behavior.

### Collect nonadjacent evidence

For example, to export the start of a request, a warning, and its completion:

1. Click the request's first relevant row in the text area.
2. Ctrl+click the warning and completion rows to add them.
3. Ctrl+click a selected row again to remove an accidental choice.
4. Use Ctrl+Shift+click if you also need to add a contiguous block around one of the events.
5. Right-click **inside the selected text/rows** and choose the copy, mark, scratchpad, or export command.

Right-clicking an unselected row can replace the selection with that row before opening the menu. Keep the context-menu click within your selection when working with a carefully chosen set.

Whole-row selections are stored as ranges rather than one item per row. Large ranges do not need selected text to be assembled during Ctrl/Shift gestures. The status bar reports selected row counts; explicit Copy, Save, and Scratchpad operations materialize the requested content and can require more time and memory.

## Copy and export: choose the right scope

| Command | What it produces |
|---|---|
| **Copy** / platform Copy shortcut | Selected text, or the selected whole rows |
| **Copy with line numbers** | The same selection with physical source line numbers, formatted as `number: text` |
| **Save selected to file** | Complete selected rows, including only the selected ranges |
| **Save to file** | All rows in the pane's current data view |
| **Send to scratchpad** | Append selected text/rows to the active scratchpad tab |
| **Replace scratchpad** | Replace the active scratchpad tab with selected text/rows |

For a single selected row, the context menu uses **Copy this line** and **Copy this line with line number**. Copy is normally Ctrl+C on Windows/Linux; it uses the platform Copy binding.

Discontiguous rows are copied once each, in source-file order, regardless of the order in which you selected them. Empty rows are preserved. Copy uses platform line separators between rows. With line numbers, filtered-view selection still uses physical source numbers.

**Save selected to file is row-based.** If you select only a word, Copy copies that word, while Save selected exports its complete row. For a discontiguous selection, export omits the unselected gaps. In the filtered pane it exports the selected displayed rows, not every source row between their numbers.

**Save to file follows the active pane's data.** In the main pane it exports the source view; in the filtered pane it exports the current displayed result, including context and/or marks allowed by its visibility mode. It does not mean “only true matches” unless you have chosen Matches with context counts set to zero.

Saved exports are text reconstructed using the current display encoding, with row terminators added by the exporter. They are not byte-for-byte copies of the original file. Use an operating-system file copy when you need an untouched original, and enable source line numbers in a clipboard copy when locations are part of the evidence.

## Mark rows you want to return to

1. Click a row's gutter indicator, or select one or more rows and press **M**.
2. Look for the blue arrow. A row that is both marked and a search match uses a violet arrow.
3. Choose **Marks** in the filtered visibility selector to read your marked evidence together. Choose **Marks and matches** to keep marks alongside the current search.
4. In the **main pane**, use **[** for the previous mark and **]** for the next mark.

For a mixed selection, M marks every unmarked selected row and leaves existing marks in place. If every selected row is already marked, M removes their marks. The context menu indicates **Mark** or **Unmark** accordingly.

Marks apply to the same selection used by copying and Scratchpad commands. Changing the expression does not itself remove marks. Detected truncation or replacement of a source clears them because the previous line locations no longer describe the same content. See [Live Logs and Rotation](https://github.com/dm17ryk/klogg/wiki/Live-Logs-and-Rotation).

Current-source caveat: the filtered pane's handlers for the bracket shortcuts are reversed relative to the main pane. Use the main pane for predictable previous/next mark navigation in this snapshot.

## Keep source lines distinct from visual rows

Text wrapping changes presentation. It does not change physical line numbers, matching scope, selected-row identity, or export counts. A very long log line can occupy many visible rows while remaining one match and one selected source row.

Likewise, adjacent rows in a filtered pane can have widely separated source numbers. Shift selection there means a range of **displayed rows**. It does not silently include source rows hidden by the filter. Add context through the search controls when you need surrounding source data included in the lower pane.

For ad hoc identifier colors, see [Highlighting and Labels](https://github.com/dm17ryk/klogg/wiki/Highlighting-and-Labels). For decoding copied payloads, see [Scratchpad](https://github.com/dm17ryk/klogg/wiki/Scratchpad).

## Source references

- [Discontiguous selection behavior and regression coverage](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/discontiguous-selection.md)
- [Mouse/keyboard gestures, copy, row-based saving and rendering](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/abstractlogview.cpp)
- [Selection text, source order and line-number formatting](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/selection.cpp)
- [Main-pane mark navigation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/logmainview.cpp), [filtered-pane numbering and current bracket behavior](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/filteredview.cpp), and [mark toggling](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/crawlerwidget.cpp)
- [Default shortcuts](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/settings/src/shortcuts.cpp)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
