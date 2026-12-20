# Fusion templates — install locations, discovery, thumbnails, `.drfx` packaging, script menus

> [Back to GUIDE.md](../GUIDE.md) | [Capability index](INDEX.md) | Authoring: [fusion-macro-authoring.md](fusion-macro-authoring.md) | Traps: [known-traps.md](known-traps.md#fusion-authoring-and-api-findings-2026) | Evidence: [fusion-authoring-2026.md](../evidence/fusion-authoring-2026.md)

Environment unless stated otherwise: Windows, DaVinci Resolve **Studio** 21.x/21.2.x, 2026. Linux and Workflow Integration details come from a shipped third-party panel's support documentation and its Linux acceptance plan. Labels as in [CONTRIBUTING.md](../CONTRIBUTING.md).

## 1. Where Resolve looks

User support root on Windows: `%APPDATA%\Blackmagic Design\DaVinci Resolve\Support\Fusion\`. On Linux the user scripts live under `~/.local/share/DaVinciResolve/Fusion/`.

| Folder under the support root | Appears in Resolve as | Status |
|---|---|---|
| `Templates\Edit\Titles\<Category>\` | Edit → Effects → Titles → *Category* | locally tested |
| `Templates\Edit\Transitions\<Category>\` | Edit → Effects → Video Transitions → *Category* | locally tested |
| `Templates\Edit\Effects\<Category>\` | Edit → Effects → Effects; controls in Inspector → Effects | locally tested (folder had to be created by hand) |
| `Templates\Fusion\<Category>\` | Fusion page → Effects → Templates → Fusion → *Category*. **Not** found by `Ctrl+Space`. | locally tested |
| `Macros\<Category>\` | Fusion page → `Ctrl+Space` (Select Tool) and Effects → Tools → Macros | locally tested |
| `Scripts\Comp\` | Fusion page → Workspace → Scripts (comp scripts) | locally tested |
| `Scripts\Utility\` | Workspace → Scripts on **all** pages | locally tested (Linux launcher path) |
| `%PROGRAMDATA%\Blackmagic Design\DaVinci Resolve\Support\Workflow Integration Plugins\` | Workspace → Workflow Integrations (Windows, Studio) | locally tested (third-party panel); writing there may need elevation |

Missing subfolders can be created. Categories are just folder names.

**Refresh.** Changes to an existing `.setting` in `Templates\Edit\Transitions` showed up in the effects list straight away, with no restart (user-observed, 21.2.x). A **new** Title installed from a `.drfx` was found only after restarting and waiting a little. Before concluding that installation failed, restart Resolve and search again.

## 2. Thumbnails

| Template type | Convention used | Status |
|---|---|---|
| Edit Titles (`.setting`) | `Name.wide.png` (52×29) and `Name.wide@2x.png` (104×58) next to `Name.setting`; base name must match exactly | externally documented; used in a distributed package |
| Edit Transitions (this project) | `Name.png` next to `Name.setting` | local convention; display not separately verified |
| Macro Editor | Macro Editor → ⋯ → *Choose Thumbnail…* when saving a macro as a template | externally documented, not used |

Thumbnails must be installed together with the `.setting`. Copying only the `.setting` gives the generic icon. Avoid re-saving a hand-tuned macro through Macro Editor just to add a thumbnail, because it can rewrite page order and published controls.

## 3. `.drfx` bundles

- A `.drfx` is a zip whose **internal folders** decide where content appears: `Edit/Titles/...`, `Edit/Transitions/...`, `Edit/Effects/...`, `Fusion/<Category>/...`. *Locally tested.*
- Double-clicking a `.drfx` installs it into `Support\Fusion\Templates\` as a **single file**. Resolve reads the templates from inside the archive and does not unpack them. Deleting the `.drfx` removes all its templates. *Locally tested, consistent with documentation.*
- A bundle can carry several templates. For example, one package held a Title and a Fusion template, which then appear in **different** places. The package name itself is not shown anywhere in Resolve, which confused users. Document where each part appears.
- The standard bundle layout has no branch for `Macros`. Content that must be found by `Ctrl+Space` was shipped as a separate `.setting` with instructions to copy it into `Support\Fusion\Macros\<Category>\`. *Locally tested.*
- Files put into a `.drfx` that Resolve does not use, such as a PDF manual, are not unpacked for the user. Ship them next to the `.drfx` in an ordinary `.zip`. *Externally documented reasoning; adopted.*
- Re-installing a bundle with the same name replaces it. When versions coexist, put the version in visible labels inside the template too, because the installed file name is not visible in Resolve.

## 4. Script menus and external scripting

- **Windows Workflow Integration panels** (Electron, `WorkflowIntegration.node`) appear under Workspace → Workflow Integrations and require **Studio**. Close Resolve before installing, updating or removing a panel. *Locally tested.*
- **Linux:** a Python launcher in `~/.local/share/DaVinciResolve/Fusion/Scripts/Utility/` appears under Workspace → Scripts. Install it as the user who runs Resolve, without sudo. `Utility` is a disk folder, not a menu level. Some Resolve versions need a configured Python interpreter for menu scripts. *Locally tested in the panel's acceptance work; native Linux success is recorded only where stated in that project's tests.*
- **External scripting** (Preferences → System → General → External scripting = *Local*) only matters for scripts connecting from outside Resolve. It does not restore a missing Scripts menu item, and defaults differ between installations. *Externally documented in shipped support material.*
- Linux scripting API locations used by that panel: `/opt/resolve/Developer/Scripting/Modules/DaVinciResolveScript.py` and `/opt/resolve/libs/Fusion/fusionscript.so`. Custom installs can be pointed to with `RESOLVE_SCRIPT_API` and `RESOLVE_SCRIPT_LIB`. Starting Resolve does not prove the edition: check the running product name before Studio-only operations.
- Media Pool imports from such panels into a dedicated bin (for example `Master / <PanelName>`). Restoring the previously selected bin afterwards is a courtesy, not a Resolve default. Formats Resolve cannot import directly were converted to 24-bit PCM WAV in a writable project media folder and kept as permanent media.

## 5. Distribution checklist

1. One folder or bundle per product. Visible name and version go inside the template (the Inspector header), not only in the file name.
2. Thumbnails named per section 2.
3. `.drfx` for Edit/Fusion templates. A separate `.setting` plus instructions for `Macros`. Wrap everything in a `.zip` together with a manual.
4. Tell users where each part appears, and that Resolve may need a restart and a moment to index new titles.
5. Test the installed bundle on a clean user profile or after removing previous copies, so that an older unpacked `.setting` does not hide problems.
