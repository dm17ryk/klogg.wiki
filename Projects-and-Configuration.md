# Projects and Configuration

A project saves the workspace and configuration needed to resume an investigation. Configuration exports let you reuse selected definitions independently of that workspace.

## Choose the right format

| Need | Use |
|---|---|
| Share a set of actions or responses | Actions JSON export |
| Share message decoding definitions and reusable blocks | Preview JSON export |
| Share highlight groups or predefined filters | Their existing settings-format exports |
| Transfer application preferences and shortcuts | Preferences export |
| Resume windows, tabs, view contexts, and configurations together | `.cilogproj` project plus its referenced snapshot folder |
| Share the original evidence | Copy/package the log files separately |

Project and configuration exports contain executable-workflow definitions and possibly operational settings. Review what you are importing, especially action destinations, automatic responses, script references, and external-tool paths.

## Export selected definitions

1. Choose **Tools → Export configurations**.
2. Choose actions, highlights, previews, predefined filters, or preferences.
3. Select the definitions you want to include.
4. Use the name filter where offered, then review the total selected count.
5. Choose the destination and export.

Actions, highlights, and previews support a case-insensitive name filter. Predefined filters support selection without that name filter. **Select all** and **Deselect all** act on visible rows. Items hidden by a filter retain their checked state, and the selected count includes those hidden rows. Clear unwanted selections before sharing a filtered export. Export is disabled when nothing is selected.

## Actions and responses

Actions retain IDs, parameter definitions, expressions, checksums, order, and enabled/hidden state. A response is included only when all actions it depends on are selected. If a response is missing from an export, inspect its referenced actions before assuming the configuration was lost.

Use the current action import workflow described in [Actions and Parameters](https://github.com/dm17ryk/klogg/wiki/Actions-and-Parameters). Import behavior matters: replacing a definition set can affect other windows and subsequent runs. Re-check enabled state and destinations after importing.

## Previews

Preview exports retain enabled state and include the reusable block library. A block can be a dependency of a visible preview, so sharing only the preview's field list by hand is not equivalent to exporting the definition.

See [Message Previews](https://github.com/dm17ryk/klogg/wiki/Message-Previews) for schema examples, import, matching, and current compatibility limitations.

## Highlight groups and filters

Highlight groups can be saved in one `.conf` file or as separate files in a chosen directory. Separate filenames include a number and a sanitized name so duplicate group names and characters forbidden on Windows do not overwrite one another accidentally.

The highlight editor's Export command uses the same selection dialog and includes the editor's current definitions. Preserve the `.conf` extension when moving settings-format exports. IDs affect import/deduplication; do not remove or regenerate them merely to rename a group.

See [Highlighting and Labels](https://github.com/dm17ryk/klogg/wiki/Highlighting-and-Labels) and [Search and Filtering](https://github.com/dm17ryk/klogg/wiki/Search-and-Filtering).

## Save a project

1. Open the source files and arrange the windows/tabs for the investigation.
2. Configure the views and any relevant communication or script contexts.
3. Choose **File → Save project…**.
4. Choose a `.cilogproj` destination in a directory you can retain.
5. Keep the manifest together with its referenced configuration snapshot folder.

The project records current main windows, tab order, view contexts, COM stream and script contexts, geometry, active tabs, the five configuration exports, and configuration-export files registered through the existing main-window/highlight-export commands.

Every save writes a new snapshot directory and commits the manifest last. If saving fails, the previous manifest is preserved. Earlier snapshot directories may remain; remove one only after confirming that no retained manifest references it.

## Load a project

Use **File → Load project…** and choose the manifest. CILogg validates configuration references before replacing open tabs. Invalid or missing configuration references are reported. Missing log files are skipped with diagnostic messages. Additional saved windows are recreated through the existing window-management behavior.

A project reuses existing file, COM, and script restoration behavior. It is not a guarantee that a device is present, that a COM port can be acquired, or that an external script dependency is installed. Review the restored state before starting any communication or test.

## Move or share a project

Keep the manifest and its referenced configuration folder together. Configuration references are relative. Original logs remain at their current paths and are not copied into the project. Relative session log paths resolve from the manifest's directory.

A practical handoff includes the manifest, its referenced configuration snapshot, the required log files, and a short note listing the expected CILogg build and any device/tool requirements. Avoid assuming another computer has the same drive letters or external tool locations.

## Troubleshooting

| Symptom | Check |
|---|---|
| Project will not load | Missing or invalid configuration references; keep manifest and snapshot folder together |
| A tab does not return | Original log path unavailable; inspect diagnostics and reopen the intended log |
| A response is absent from an actions export | Not all action dependencies were selected |
| A filtered export contains more definitions than expected | Hidden rows can remain checked |
| A preview is incomplete after manual copying | Reusable block definitions were omitted |
| Old snapshot directories accumulate | Each save makes a new snapshot; retain every folder still referenced by a project |

Source reference: [configuration exports and project semantics](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/CONFIGURATION_EXPORTS.md).


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
