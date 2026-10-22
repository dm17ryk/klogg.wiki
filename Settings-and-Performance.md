# Settings and Performance

Open **File > Preferences...** to configure CILogg. **Apply** saves and applies changes while leaving the dialog open; **OK** also closes it. Options that require a reload or restart say so. Existing sessions and projects can restore per-view choices, so a new-view default is not necessarily the setting of every tab already open.

## Find the relevant preference

| Tab | Use it for |
|---|---|
| **General** | Default search types, QuickFind behavior, search history, session restoration, follow on load, and multiple windows |
| **View** | Font, wrapping on open, language, widget style, High DPI settings, ANSI-code hiding, and the tabs bar |
| **File** | Filesystem monitoring, polling, modification detection, default encoding, recent files, archives, and HTTPS certificate verification |
| **Shortcuts** | Primary/secondary key bindings and restoring shortcut defaults |
| **Advanced** | Regex engine, index/search buffers, file-handle policy, compressed index, parallel search, caching, and diagnostic logging |
| **Update** | Update channel, check frequency, and notification/download behavior |
| **COM Port** | Defaults for communication captures; see [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams) |

For reusable workspaces and configuration files, see [Projects and Configuration](https://github.com/dm17ryk/klogg/wiki/Projects-and-Configuration). For supported opening methods, see [Opening Files](https://github.com/dm17ryk/klogg/wiki/Opening-Files).

## Search defaults and text highlighting

In **General > Search options**, **Main search type:** and **QuickFind search type:** are independent:

| Preference | Source default | Effect |
|---|---|---|
| **Main search type** | **Extended Regexp** | Default regex/literal choice for new main-filter views |
| **QuickFind search type** | **Fixed Strings** | Literal or regex interpretation in QuickFind |
| **Incremental** | On | Restart QuickFind as its text changes |
| **Case sensitive** | On | Default case matching for new main searches |
| **Logical combining** | Off | Default Boolean-combination mode for new main searches |
| **Auto refresh** | Off | Default automatic search refresh for new views |
| **Highlight matches** | Off | Paint the text matched by an ordinary main search |
| **Variate highlight** | Off | Vary the ordinary main-search highlight by matching text |
| **Run search on add or replace pattern** | Off | Run a pattern inserted through selection/predefined-filter operations immediately |

Search-bar buttons still let you choose settings for the current file. QuickFind has its own **Ignore case** checkbox, initially off. Editing the main search field is not incremental filtering, even when Incremental is enabled for QuickFind.

**Search history size:** controls how many recent main-search patterns are retained for completion. The field's context menu can edit or clear those patterns. Main-search Highlight matches is not applied as a substring layer for Boolean or inverse searches; [Highlighting and Labels](https://github.com/dm17ryk/klogg/wiki/Highlighting-and-Labels) explains the other color layers.

## Fix encoding before investigating the text

CILogg attempts to detect a file's encoding. Check the status bar: it distinguishes **Detected as ...** from an explicitly chosen **Displayed as ...** encoding.

1. If text is garbled, choose the correct encoding from the top-level **Encoding** menu.
2. Check a known non-ASCII message or identifier in the main pane.
3. Rerun the relevant search after correcting the decoding, rather than treating a result produced under the wrong interpretation as final evidence.
4. If all new logs use a known encoding, set **File > Encoding for new files** to it. Leave **Auto** selected when sources vary.

Choosing an encoding changes how bytes are interpreted for display and search; it does not transcode the original file. Exported selected rows are reconstructed using the display encoding, so preserve an original file separately when byte identity matters.

**Advanced > Optimize search for non-latin encodings** changes the search strategy for multibyte/non-Latin sources. It is off by default; the default path is optimized for UTF-8 and single-byte encodings. Try it against representative files if those other encodings dominate your workload. It is a performance option, not a way to fix a wrongly selected encoding.

## Understand regex-engine choices

Where the build includes the accelerated backend, **Advanced > Regular expressions engine:** offers **Hyperscan** and **Qt**. The configured default is Hyperscan. The engine selector is hidden in builds without that support.

The accelerated path attempts direct compilation first. If needed, it can use a broader prefilter and verify candidate matches with Qt. It falls back to Qt matching when acceleration is unavailable, compilation cannot produce a usable accelerated database, or required scratch allocation fails. Patterns are validated as Qt regular expressions before this process; an invalid expression is still an error.

This is why an expression using features such as lookarounds can work even when direct accelerated matching does not support them, while requiring more work than a simpler pattern. The older documentation's statement that unsupported patterns simply switch engines omits the current prefilter-and-verification path.

QuickFind uses Qt regular-expression matching and is not accelerated by the parallel main-search setting. The **Use Hyperscan combination bit directly** option is off by default and concerns the Boolean search implementation. Leave it at the default unless you have a reason to evaluate that optimization; it is not an additional search language or a requirement for Boolean filters.

## Tune work rather than assuming a faster setting

Start with a representative log, one repeated query, and the same machine/storage location. Change one setting at a time. Indexing, searching, rendering long rows, watching a slow share, and copying a huge selection can have different bottlenecks.

| Advanced option | Source default | Practical tradeoff |
|---|---|---|
| **Use parallel search** | On | Uses several CPU cores for main filtering; does not parallelize QuickFind |
| **Use compressed index (file reload required)** | On | Stores the line index compactly; reload to change the index representation |
| **Index file read buffer (Mib):** | 16 | Controls indexing read-buffer size; larger buffers require more working memory |
| **Search read buffer (lines):** | 10,000 | Controls search batches in rows; long rows make a row-count batch much larger than short rows |
| **Enable search results cache** | On | Reuses completed matching-row results for repeated searches, using memory |
| **Search cache size (lines):** | 1,000,000 | Bounds cached matched-row counts; it is a line-count budget, not a byte-sized memory cap |
| **Keep file closed (file reload required)** | Off | Windows-only control that keeps the file closed as much as possible; close and reopen the tab after changing it |

The results cache stores matching line information, not full copies of every matching text line. It can make revisiting a completed query cheaper, but a result with more matches than the configured budget is not placed in the cache. Cache capacity is not a guarantee about total process memory.

The Keep file closed control's wording says reload, but its tooltip and implementation scope it to newly opened file-data objects. Closing and reopening the tab applies the new policy reliably; an ordinary Reload reuses the existing object.

Use the filter's **Advanced > Maximum matches** when you deliberately need only an initial sample. Keep its capped status with any conclusion: it changes result completeness. Lower context counts also reduce how much surrounding text must be displayed. See [Search and Filtering](https://github.com/dm17ryk/klogg/wiki/Search-and-Filtering).

Large selections are compact during row selection, but Copy and Scratchpad require actual text. **Save selected to file** exports ranges in chunks and is often more appropriate than assembling a very large clipboard value. It still reads and encodes the selected data.

## Display choices that affect readability and work

**View > Text** selects font family and size, **Force font anti-aliasing**, **Use bold font**, and **Enable text wrap on file open**. A clear monospace font makes columns and identifiers easier to compare. **Ctrl+mouse wheel** changes log font size; **W** toggles wrapping in the current file view.

Wrapping changes how many visual rows a source line occupies. It does not change physical line numbers, matching-row counts, or export selection identity. Very long wrapped records can require more layout work than short lines, so turn wrapping off when horizontal scrolling suits the investigation better.

**Hide ANSI Colors (search performance will be reduced)** removes supported terminal color sequences from the displayed/searchable text. It is off by default. Turn it on when escape codes obscure messages, and account for the extra processing when comparing search performance. A text export from the view follows its decoded/prefiltered text; keep the original if those sequences are evidence.

The **Style** control selects among styles available to that build. **High DPI** includes **Enable Qt High DPI support** and **Scale rounding:**. The dialog states that these settings require restart. Adjust them when display scaling is wrong, then restart before assessing the result.

## Sessions, windows, and files

**Load last session** is on by default. Session restoration can reopen files with their saved view configuration, marks, search expression, and Follow state. **Follow file on load** is off by default and applies to newly opened files when monitoring is available.

**Enable multiple windows** is off by default. Enable it to use **File > New window**. Exiting through **File > Exit** saves the windows together; closing windows individually leaves the last closed window's session as described in the session workflow. **Minimize to tray** is off by default and is hidden on macOS. When enabled, use the tray menu or File > Exit to quit instead of merely hiding the window.

Under **File**, filesystem monitoring defaults on. Polling defaults on for Windows and off elsewhere, with a **2000 ms** interval. **Use fast modification detection** defaults off; enabling it checks first/last portions and can miss middle-only changes. These options affect freshness as well as performance; see [Live Logs and Rotation](https://github.com/dm17ryk/klogg/wiki/Live-Logs-and-Rotation).

**Extract archives** defaults on and **Extract archives without confirmation** defaults off. **Verify certificates for https connections** defaults on. These controls affect the archive/download opening workflow described in [Opening Files](https://github.com/dm17ryk/klogg/wiki/Opening-Files).

## Customize shortcuts

1. Open **Shortcuts** in Preferences.
2. Locate the action and edit its **Primary shortcut** or **Secondary shortcut**.
3. Resolve conflicting bindings shown in the table.
4. Apply the configuration and try the action in its intended pane/window.

**Restore defaults** restores the shortcut configuration. Several standard operations use Qt's platform bindings, so the key displayed by the installed build is authoritative. Explicit shortcuts such as Ctrl+L and Ctrl+Shift+O are defined separately in source.

## Updates and diagnostic logging

The **Update** tab controls **Automatically check for new versions**, **Update channel:**, **Check frequency:**, and what to do when a version is available. The default configuration enables weekly stable-channel checks with **Notify only (show dialog with link)**. Download and installer-on-quit options are separate explicit choices; consult [Installation](https://github.com/dm17ryk/klogg/wiki/Installation) for release/channel guidance.

For a reproducible problem, enable **Advanced > Enable logging** and choose **Verbosity**. Logging defaults off; the default level is 4. The existing product documentation recommends level 4 or 5 for ordinary diagnosis and places logs in a temporary directory. Verbose logging can slow search, so compare performance with it disabled and turn it off after collecting the evidence you need.

For a useful report, record the CILogg version, source size and encoding, pattern/mode, storage type, monitoring settings, and whether results were capped. Continue with [Troubleshooting](https://github.com/dm17ryk/klogg/wiki/Troubleshooting) or [Support and Reporting Issues](https://github.com/dm17ryk/klogg/wiki/Support-and-Reporting-Issues).

## Source references

- [Preference tabs, labels, and reload/restart notices](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/include/optionsdialog.ui)
- [Applying preferences, platform visibility, encoding and engine selectors](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/optionsdialog.cpp)
- [Current configuration defaults](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/settings/include/configuration.h)
- [Accelerated compilation, prefilter verification and Qt fallback](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/regex/src/hsregularexpression.cpp)
- [Result-cache behavior](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/logdata/src/logfiltereddata.cpp), [file-handle policy captured at object creation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/logdata/src/logdata.cpp), [encoding application and ANSI prefilter](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/src/ui/src/crawlerwidget.cpp), and [session/logging prose](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/DOCUMENTATION.md#settings)


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
