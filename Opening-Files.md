# Opening Files

CILogg can investigate local text logs, extracted archives, downloaded files, and clipboard text. Each source opens into the viewer so you can search, mark, select, and analyze it using the same tools.

## Local files and multiple documents

Choose **File → Open**, drag files from a file manager, or supply paths on the command line:

```text
cilogg application.log
cilogg frontend.log backend.log
```

Quote paths containing spaces in your shell. In PowerShell, invoke a quoted executable with `&`. When a file is passed on startup, the default is a new session; when no file is passed, the application normally uses saved-session behavior. Explicit `--new-session` or `--load-session` makes the intent clear in repeatable launches.

Use **View → Opened files** or the configured file-switching shortcut to choose among open documents. The documented default shortcut is Ctrl+Shift+O. Multiple windows and session restore are settings; see [Settings and Performance](https://github.com/dm17ryk/klogg/wiki/Settings-and-Performance).

Opening the same logical source in a session does not create a trustworthy duplicate evidence copy. If your investigation needs an immutable snapshot, save/copy the source explicitly and record when it was captured.

## Archives and compressed logs

Archive support includes ZIP, 7z, and TAR. CILogg extracts an archive into a temporary directory and lets you choose files to open. Single compressed files such as gzip, bzip2, xz, and lzma are decompressed into temporary storage and then opened.

Archive extraction can require confirmation, depending on settings. Check that temporary storage has room for the expanded content. A small compressed download can expand into a much larger log. Close and reopen the source if you need to inspect a changed archive; an extracted temporary file is a separate artifact from a subsequently replaced archive.

If you need to retain a log beyond a temporary-file lifecycle, copy/save the content to a durable path and open that copy. Saving a project does not make an archive extraction or downloaded temporary file permanent automatically.

## Remote URLs

Use the open-URL command in the File menu to download a log into temporary storage and view it locally. This is a download workflow, not a persistent remote tail or a live connection to the originating server.

If a download fails, check the URL, network access, certificate trust, and whether the link serves the log itself rather than a sign-in page or HTML error. A successful HTTP transfer can still produce the wrong content type. Inspect the opened file before interpreting search results.

Preserve normal HTTPS certificate verification. In development environments, install the appropriate trusted certificate or obtain the file through an approved route. The existence of an ignore-SSL-errors setting does not make it the default fix for a download problem.

## Clipboard text

Pasting text into CILogg's open-from-clipboard workflow creates a temporary text file and opens it for exploration. This is useful for a short diagnostic excerpt, a copied console session, or sample data when developing a preview.

Clipboard content may have changed line endings, omitted invisible bytes, or lost binary values. Treat it as the supplied text representation. For byte-sensitive communication diagnosis, retain the original capture when available.

## Encoding

CILogg attempts to detect the source encoding. If the result contains replacement characters, incorrect punctuation, or unreadable non-Latin text, choose the appropriate encoding from the **Encoding** menu before evaluating the log.

Encoding affects what a character or regex match means. It also matters for captured-text spans and exports. An analysis result made under an older encoding may no longer support navigation after you change source interpretation. Re-run the analysis after such a change.

The display encoding is not a universal wire-encoding setting for communication actions; see [Communication Streams](https://github.com/dm17ryk/klogg/wiki/Communication-Streams) and [Actions and Parameters](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters).

## Recent files and favorites

The File menu provides recent files. Add a source you revisit often using **Favorites → Add to Favorites** or the associated toolbar command. Favorites are convenient shortcuts to paths; they do not copy log content or guarantee that the same bytes remain at that path.

If a recent or favorite entry no longer opens, check whether the file moved, a network share is disconnected, or an archive/download used temporary storage.

## Growing and replaced files

CILogg can monitor append activity, follow the end, and refresh searches. Replacing/truncating a file changes the evidence represented by its earlier locations and results. Understand [Live Logs and Rotation](https://github.com/dm17ryk/klogg/wiki/Live-Logs-and-Rotation) before relying on results from an active log.

## Preserve an investigation

Use [Projects and Configuration](https://github.com/dm17ryk/klogg/wiki/Projects-and-Configuration) for session layout and definitions. Keep the underlying logs separately. Use [Navigation and Selection](https://github.com/dm17ryk/klogg/wiki/Navigation-and-Selection) to export a focused excerpt, and record the original source path/version when sharing the excerpt with someone else.

Source reference: [viewer file workflows](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/DOCUMENTATION.md#opening-files).


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
