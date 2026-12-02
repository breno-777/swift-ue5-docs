# Swift Clean

**Version 1.0** · **License:** Fab Standard License (see `LICENSE.txt`)

> **Before your first cleanup:** back up the project or make sure it is under
> source control. "Safe to clean" is a suggestion based on the Asset Registry,
> not a guarantee: Swift Clean cannot see assets loaded dynamically at runtime.
> The 30-day Trash is a second safety net, not a backup.

Swift Clean is an **editor-only** plugin for Unreal Engine 5.5, 5.7 and 5.8. It
finds unused assets, moves them to a recoverable 30-day trash, restores them
safely, detects duplicates and audits long paths and hidden redirectors.

- Plugin type: Editor
- Loading phase: `Default` (needed for `-run=SwiftCleanAudit`)
- Module: `SwiftClean`
- UI: Swift Suite hub + Swift Clean sub-tabs (Cleanup, Trash, Duplicates, Audit)
- Data: `Saved/SwiftCleanTrash/`, `Saved/SwiftCleanReports/`

---

## Requirements

- Unreal Engine 5.5, 5.7 or 5.8 (tested on the Windows editor; 5.6 was not
  tested).
- Windows editor (the plugin is editor-only).
- Source control is optional. If enabled, the active engine provider is used:
  SVN, Perforce or Git.

## Installation

### From Fab

1. Get Swift Clean from Fab and add it to your library.
2. Install it for Unreal Engine 5.5, 5.7 or 5.8 from the Epic Games Launcher,
   or add it to your project from the Fab plugin inside the editor.
3. Open your project and enable **Swift Clean** in **Edit > Plugins**.
4. Restart the editor.

### From source

1. Copy the `SwiftClean` folder into `<YourProject>/Plugins/`.
2. Enable **Swift Clean** in **Edit > Plugins** and restart the editor.
3. Build the editor target if the editor asks to compile the plugin.

## Quick start (5 minutes)

1. Back up the project or commit it before the first cleanup.
2. Open **Window > Swift Clean**.
3. Keep **Entire Content** checked for a first look.
4. Click **Scan**. Use **Cancel** while it runs, or close the tab to cancel it.
5. Sort by **Disk** and inspect the largest rows. The right panel shows the
   thumbnail, path, dates and the direct references.
6. Select only a **closed group** of clearly unused assets. If the warning icon
   appears, hover it and read the reason before deleting.
7. Click the trash button, confirm, and check the **Trash** tab.
8. Nothing is lost immediately: files stay 30 days in
   `Saved/SwiftCleanTrash/`. Restore from the Trash tab if needed.
9. Review the result in your source control client and commit.

If you only want to audit long paths or redirectors, go directly to
**Audit Max Path** and click **Scan**.

## How to read the result

- **Orphan** means the Asset Registry found no active referencer inside the
  selected scope. It is a suggestion, not an order: an asset can be loaded
  dynamically from a string, a data table or a console command.
- **Build Reachability** answers a different question: "does this asset reach a
  map that will be cooked?" Use it before packaging to find whole islands that
  reference each other but never reach a shipped map.
- **Safe to clean** means no Asset Registry referencer, no `Source/`/`Config/`
  name match and no other-user checkout was found at scan time. It is a
  suggestion, not a guarantee.
- **Ref in C++/INI** means the asset name appears in `Source/` or `Config/`;
  Swift Clean blocks it because renaming or deleting it could break code.
- **Locked: user** means another person has the file checked out in the active
  source control provider; wait for them.
- **Disk** is the sum of the package and its sidecar files.
- **Warning** is a triangle with the exact reason a delete may fail today.

## What the scan cannot see

The scan uses the Asset Registry graph plus a name search in `Source/` and
`Config/`. It cannot see:

- assets loaded dynamically by string, console command, data table, or
  `LoadObject` calls in Blueprint/C++;
- assets registered at runtime by the Asset Manager, Game Features, or a custom
  asset manager when the reference is not stored in the Asset Registry;
- content in other plugin mount points unless you add that mount point to the
  scan folders (the default scope is `/Game`);
- references created by code that does not contain the asset name.

The `Source/`/`Config/` check is a name/token match with a substring pass, not a
full C++ reference graph. A common asset name can therefore be reported as used
even when it is not, and a dynamic reference can be missed.

`__ExternalActors__` and `__ExternalObjects__` packages are always skipped.

## Project compatibility

- **World Partition / One File Per Actor:** external actor and object packages
  are skipped; the main level packages are scanned normally.
- **Level Instances:** references are visible through the owning level packages,
  but runtime instancing can still hide dynamic references. Review the warning
  before deleting.
- **Plugin content:** only scanned when its mount point is added to the folder
  scope. The default scope is `/Game`.
- **Blueprint-only projects:** supported; the plugin is editor-only and does not
  require a game C++ module.
- **Projects without `Source/`:** supported; the code/config name check simply
  has no source files to inspect.
- **Source control:** SVN is validated in depth; Perforce and Git use the same
  provider API. See [Source control providers](#source-control-providers).

## Common workflows

| Goal | Steps |
|---|---|
| Clean a folder after importing a Fab pack | Set **Entire Content** off, type the folder, **Scan**, select the junk, trash |
| Find unused assets that still reference each other | Enable **Build Reachability** in Settings, **Scan** |
| Prepare a package that fails on Windows | **Audit Max Path**, **Scan**, fix paths over 260 characters |
| Remove invisible redirectors | **Audit Max Path**, **Fix All** |
| Recover a deleted asset | **Trash**, select the row, right-click **Restore** |
| Find repeated assets | **Duplicates**, **Scan**, **Consolidate** |
| Produce a cleanup report | Click the **document icon**, choose the path, attach the `.md`/`.csv` |


## Opening Swift Clean

Use one of these:

- **Window > Swift Clean**
- The **Swift Clean** button in the Level Editor **Assets** toolbar
- The **Swift Clean** submenu in the Content Browser context menus
- The nomad tab remains dockable like any other editor tab.

### Swift Suite hub

The window opens on the **SWIFT SUITE** bar. Each official plugin of the family
has a fixed slot:

| Order | Plugin | Role |
|---:|---|---|
| 1 | Swift Clean | Project & Asset Cleaner |
| 2 | Swift Pack | Asset & Cook Optimizer |
| 3 | Swift Perf | Scene & Lumen Profiler |
| 4 | Swift Data | Bulk DataAsset & Table Editor |
| 5 | Swift Lock | Viewport Source Control Overlay |

> **Only Swift Clean is included in this product.** Swift Pack, Swift Perf,
> Swift Data and Swift Lock are placeholders for future, separately sold tools.
> They are disabled and locked, and nothing in Swift Clean depends on them.

Tabs are provided by `ISwiftSuiteTabFeature` implementations registered through
`IModularFeatures` (`"SwiftSuiteTab"`). Installed plugins are enabled and
selectable; missing plugins stay visible with a lock icon, greyed out, and a
tooltip explaining what the plugin does. The hub refreshes when a feature is
registered or unregistered. Swift Clean content starts selected by default.

### Layout

The window uses three full-width rows: **header**, **content** and **footer**.

1. **Header:** `SWIFT CLEAN` (the `CLEAN` part is cyan), a divider, and the
   `Safe Project Cleaner` subtitle on the left; **Export**, **Filters** and
   **Settings** on the right.
2. **Tabs:** **Cleanup**, **Duplicates**, **Audit Max Path**, **Trash**.
3. **Content:** two resizable columns.
   - **Left (70%)**: KPI cards, scan controls, filters and result tables.
   - **Right (30%)**: a single vertical scroll area with the thumbnail, the
     summary, and the expandable **Feature Group**, **Group Information**,
     **Group Packages** and **Dependencies** sections.
4. **Footer:** the scan result on the left and the scan duration on the right.

Drag the divider between the columns to change the ratio. The preview scales
with its panel, and 3D meshes are framed by the editor thumbnail renderer, so
small props remain visible. Tab buttons wrap to a new row when the window
becomes narrow.

### Content Browser shortcuts

Right-click assets in the Content Browser and open the **Swift Clean** submenu:

| Entry | Action |
|---|---|
| **Move to Safe Trash (30 days)** | Confirms and copies the selected assets to the trash before deleting them |
| **Add to Team Whitelist** | Protects the folders of the selected assets in `Config/DefaultSwiftClean.ini` |

Right-click folders in the folder tree (or several folders) and open the
**Swift Clean** submenu:

| Entry | Action |
|---|---|
| **Audit this Folder** | Opens Swift Clean and starts a scan on that folder |
| **Add to Team Whitelist** | Protects the selected folders for the whole team |

These entries use the same safety pipeline as the window: whitelist/main
maps still block, and source control is respected.

### KPI cards

The top of the left column shows four live cards:

| Card | Meaning |
|---|---|
| Recoverable Disk | Total disk size of the current orphan results, in `B`, `KB`, `MB` or `GB` |
| Orphan Assets | Number of assets currently considered unused |
| Trash Items | Number of entries currently in the 30-day trash |
| SVN / Redirectors | Source control state (`SVN ON`/`SVN OFF`) and how many redirectors the last audit found |

They update after scans, moves, restores and path audits.

### Inspection panel

The right column (30% by default) scrolls as a whole and shows the selected
asset:

- a thumbnail that scales with the panel (`FAssetThumbnailPool`);
- path, class, friendly type, disk size and last modified date;
- **Status**, **Risk** and **Confidence**;
- four expandable sections, collapsed by default:
  - **Feature Group** — group name and group ID;
  - **Group Information** — group size, members and type breakdown;
  - **Group Packages** — the first linked packages in that group;
  - **Dependencies** — the direct **Used by** and **Depends on** lists.

For Trash entries the same panel shows the recorded metadata, `In Trash`
status and the packages recorded at deletion time.

This avoids leaving the window to identify names such as `MI_Wall_04_Inst`.

---

## Cleanup

### Running a scan

1. Choose **Entire Content** or type one or more folders such as
   `/Game/Props, /Game/Maps`.
2. Click **Scan**. The **Cancel** button is enabled while the scan runs; closing
   the Swift Clean tab also cancels it.
3. The scan runs in the background. The progress bar is at the bottom and is
   hidden while idle; the footer shows the result and the scan duration.
4. Use the filter box (rounded, editor search style) to search by asset name or
   package path.

A scan collects on-disk assets and evaluates:

- hard and soft package referencers;
- source control checkout state;
- code/config references in `Source/` and `Config/`;
- protected maps and Ignored Folders;
- disk size, including `.uasset`/`.umap`, `.uexp`, `.ubulk` and `.uptnl`.

### Results table

| Column | Meaning |
|---|---|
| Preview | Type icon, tinted with the category color |
| Name | Asset name |
| Type | Friendly type: Static Mesh, Blueprint, Texture, Material, ... |
| Path | Long package path, e.g. `/Game/Props/Crate` |
| Disk | Total package + sidecar size on disk (`B`, `KB`, `MB` or `GB`) |
| Source Control | Filled badge: `Safe to clean`, `Ref in C++/INI` or `Locked: user` |
| Warning | Triangle icon with the reason deletion may fail, including a path near or over `MAX_PATH` |

Rows use the same column fractions as the header, including the type-icon
slot, so resizing keeps names, types, paths and badges aligned.

Columns are draggable: grab the divider between two headers. Click a header to
cycle sorting: ascending, descending, then the original order. Sorting is
available for **Name**, **Path**, **Disk** and **Source Control**.

### Filtering any table

Every table (Cleanup, Trash, Duplicates, Audit) has a native-style search box.
Type words separated by spaces to require all of them; add `-` to exclude:

```text
texture /game/props -anim
```

The funnel icon in the navigation row opens **Filters** with a checkbox per
asset type (`Static Mesh`, `Texture`, `Blueprint`, `Material`, ...). Uncheck a
type to hide it from every table; **Reset Filters** brings all types back.

The search checks every visible field: name, path, class, friendly type, SVN
status, warning text, size and, in Audit, the redirector/length text. This makes
it possible to filter by "all textures under /Game/Props that are not locked"
without leaving the table.

### Multi-select

Every Cleanup row starts with a checkbox, and the header has a tri-state
checkbox:

- **checked** — every visible row is selected;
- **dash** — some visible rows are selected;
- **empty** — no visible rows are selected.

Clicking the header selects or clears every row currently visible (after filters
and sorting). Ctrl/Shift multi-selection with the list also works.

### Status badges

- 🟢 **Safe to clean** — no active references found.
- 🟡 **Ref in C++/INI** — the name was found in `Source/` or `Config/`.
- 🔴 **Locked: user** — another user has the file checked out in the active provider.

Badges are filled rectangles using the status color, with automatic black/white
text contrast. The list is a virtualized `SListView`; it is designed for very
large projects.

### Build Reachability mode

Enable **Build Reachability (packaging maps)** in **Settings** (gear icon) to scan
from the maps configured in **Project Settings > Packaging** (`MapsToCook`,
`DirectoriesToAlwaysCook`, `bCookAll`) plus the default maps.

Assets not reachable from those roots are reported as orphans even when they
reference each other. This finds isolated islands such as an old Blueprint that
references a Material and four Textures but is never used by any shipped map.

### Empty folder cleanup

Enable **Remove empty folders after cleanup** in **Settings** (gear icon) to
remove empty directories under `Content/` after a move. The cleanup respects
source control: a controlled directory is deleted through `FDelete`;
uncontrolled empty directories are removed locally. `__ExternalActors__`,
`__ExternalObjects__` and `.svn` are skipped.

### Warning icon

A yellow warning triangle appears when Swift Clean already knows deletion may
be blocked. Hover it to read the reason. Examples:

- asset checked out by another user;
- asset name found in `Source/` or `Config/`;
- live UObject referencer found, e.g. `In use by NewMap`;
- a previous deletion attempt failed.

For small selections (up to 10 assets), selecting an item performs a live
referencer check and updates the warning tooltip. Large selections skip that
extra check to avoid freezing the editor.

### Context menu

Right-click selected assets:

| Action | Description |
|---|---|
| Move to Trash | Same flow as the trash button |
| Locate in Content Browser | Selects the asset in the Content Browser |
| Open File Location | Opens the asset folder in Explorer |
| Edit | Opens the selected assets in their normal editors |
| Reference Viewer | Opens the reference graph for the selection |
| Size Map | Opens the Size Map for the selection |
| Audit Asset | Opens the Asset Audit window for the selection |
| Copy File Path | Copies the full disk path |
| Copy Relative File Path | Copies the path from `Content/` onward |
| Copy Asset Name | Copies the asset name |
| Always Ignore in Swift Clean | Adds the folder to the shared ignored-folder list |

### Keyboard

| Key | Action |
|---|---|
| `Del` | Move the selected assets to Trash, when the results list has focus |

The shortcut is ignored while typing in the search box.

### Moving assets to Trash

1. Select one or more assets.
2. Click the trash button at the top, press `Del`, or use the context menu.
3. Confirm with **Yes**.

> **Editor side effects:** before the batch starts, Swift Clean closes the editor
> tabs for the selected assets, clears the undo/redo history and runs a garbage
> collection. Save your work first; the Trash is recoverable, but the editor
> undo history is not preserved.

The action label shows the impact before you commit, for example
`12 item(s) (4.80 GB)`. If every asset moves correctly, no second
dialog appears. A summary is shown only when something is blocked or fails,
and it lists each package with the exact reason (checked out by a user,
referenced outside the selection, found in `Source/` or `Config/`, unsaved
changes, missing file, not enough disk space, or a copy failure). The warning
triangle on the row shows the same reason.

Safety rules:

- Assets checked out by another user are blocked.
- Assets whose names appear in `Source/` or `Config/` are blocked by default.
- Main maps from `GameMapsSettings` and Ignored Folders are protected.
- Assets referenced by anything outside the selected set are blocked.
- `__ExternalActors__` and `__ExternalObjects__` packages are never scanned.
- `ObjectTools::DeleteAssets` performs the final deletion, including live
  reference checks and source control `FDelete` on versioned files.

Swift Clean copies files to Trash **before** deleting them. The manifest is
written before deletion and rolled back if deletion fails.

### Batch hardening

Before touching files on disk, Swift Clean:

- closes editor tabs for the target assets (`CloseAllEditorsForAsset`);
- resets the undo/redo buffer (`ResetTransaction`);
- runs `CollectGarbage` to release stale handles;
- blocks assets whose package has unsaved changes;
- checks free space on the Trash drive (total size + **500 MB** margin).

A package is handled as an indivisible group: `.uasset`/`.umap`, `.uexp`,
`.ubulk`, `.uptnl`, `.m.ubulk` and, for levels, `<Map>_BuiltData`. Every copy is
size-verified; a missing sibling or a size mismatch deletes that asset's partial
copy and aborts the rest of the batch with a clear log entry.

Each copied asset is appended to `TrashJournal.wal` before deletion. The
manifest is written atomically (`.tmp` then rename, keeping `.bak`) before the
objects are removed. If the editor starts with a leftover journal, the entries
are replayed into the manifest, so a crash mid-batch does not lose the record of
assets already copied.

Deletion stays a **single** `ObjectTools::DeleteAssets` call: it batches source
control `FDelete` and registry removal internally and preserves the closed-set
referencer check. Splitting that call would break references across batches, so
the plugin copies and reports progress one asset at a time.

---

## Trash

Every successful move creates an entry in:

```text
Saved/SwiftCleanTrash/TrashManifest.json
```

Files are copied under:

```text
Saved/SwiftCleanTrash/<EntryId>/Game/...
```

### Columns

| Column | Meaning |
|---|---|
| Preview | Type icon, tinted with the asset category color |
| Name | Asset name |
| Type | Friendly asset type |
| Relative Path | Disk path from `Content/` onward |
| Deleted | Deletion date and time |
| Days | Days left before this entry expires |
| Size | Total stored file size |

The Trash search box filters the same fields (name, path, type, size). Every
row has a checkbox, and the header checkbox selects every visible entry;
Ctrl/Shift multi-selection also works. Selecting a row fills the right panel
with the original path, class, stored size, deletion date, days left and the
referencers/dependencies recorded at deletion time. Right-clicking shows
**Restore** (with a refresh icon) and **Delete Permanently** for every selected
entry.

### Retention and storage

- Each entry has its own **30-day** deadline. The retention is fixed in 1.0 and
  is not configurable.
- Expired entries are removed on **editor startup**; they are not purged while
  the editor keeps running.
- The Trash lives in `Saved/SwiftCleanTrash/`, which is **local to the machine**
  and normally **not under source control**. Deleting `Saved/` deletes the Trash.
- There is no separate Trash size limit. Before copying, Swift Clean checks free
  disk space and requires the batch size plus a **500 MB** margin.
- The manifest is written atomically through a temporary file and keeps a `.bak`
  copy. Before purging, Swift Clean replays `TrashJournal.wal` when a previous
  batch crashed; only entries whose Trash files still exist are restored to the
  manifest.

### Restore

Right-click an entry and choose **Restore**.

- If linked entries exist in Trash, Swift Clean asks whether to restore only the
  selected item or the full cascade. The cascade prompt is offered only for a
  single target; multi-select restores exactly the selected entries.
- Cascade restore follows dependencies (upstream) and dependents (downstream).
- Restore validates the destination and refuses to overwrite unrelated files.
- If source control reports a scheduled delete, Swift Clean runs `FRevert`
  before copying the backup back.
- Files that are not versioned are marked for add with `FMarkForAdd`.
- The Asset Registry rescans restored packages immediately.
- When an entry stays in Trash, the result dialog lists the package and the
  exact reason: missing Trash file, destination outside `Content`, checked out
  by another user, destination already exists, copy failure, or a manifest
  update failure.

### Delete permanently

Right-click one or more entries and choose **Delete Permanently** to remove
their manifest entries and trash files immediately. This cannot be undone.

### Source control

Swift Clean does not commit anything. It relies on the active provider:

- delete: `FDelete`;
- restore: `FRevert` + `FMarkForAdd` for unversioned files.

Review and commit the resulting changes in your normal source control client.

### Source control providers

- **SVN:** delete uses `svn delete`, restore uses `svn revert`. Validated with
  SVN 1.9 against local `file://` and `svn://` repositories.
- **Perforce and Git:** handled through the engine's provider with the same
  delete/revert/mark-for-add flow. They were not validated with the same depth
  as SVN.
- Assets checked out by another user are blocked before the batch starts.
- Swift Clean never commits. Review and commit the changes in your own client.
- After a successful restore the Trash entry folder is deleted as well.

Deep SVN 1.9 behavior and internal design notes are in `TechnicalNotes.md` in
the source repository.

---

## Duplicates

The **Duplicates** tab finds assets with identical binary content.

- Files are grouped by total size first, then by MD5 of the package and
  sidecars; only same-size candidates are hashed.
- The table shows the keeper path, its friendly type, duplicate count, size,
  wasted bytes and a **Consolidate** button.
- Use the Duplicates search box to filter by path, type or size.
- **Consolidate** replaces live references with the keeper
  (`ObjectTools::ForceReplaceReferences`) and moves the copies to the 30-day
  Trash.
- Review the move in source control before committing.
- Only **identical binary content** is detected. Two assets that look the same
  but have different metadata, import settings or cooked data may not match.
  This is not a semantic duplicate finder.
- References are replaced before the copies are moved. If a copy cannot be
  moved, the references may already point to the keeper; read the result dialog
  and review the change in source control.

This is useful after importing several Fab packs that contain the same
textures or meshes under different names.

## Audit Max Path

The **Audit Max Path** tab finds two problems that only surface during
**Package Project**:

- Windows `MAX_PATH` failures: assets whose physical filename is at or above
  **260 characters** (listed from 240 as "near limit");
- hidden `ObjectRedirector` assets left behind by moves and renames.

1. Type folders or leave the box empty for `/Game`.
2. Click **Scan**. The list shows redirectors and long paths with their
   exact filename length.
3. Use the search box to filter by path, redirector, "long path" or length.
4. Click **Fix All** to fix references and remove every redirector in scope.

> **Fix All runs immediately.** It modifies assets and may prompt the engine's
> source control provider to check out files. There is no per-redirector
> confirmation; review the changes in source control before committing.

The main scan also flags long paths in the warning tooltip, so a normal orphan
scan surfaces them as well. Shorten the folder/asset names (or move assets to a
shallower folder) before packaging; Swift Clean does not rename assets.

## Settings and ignored folders

Click the **gear** icon at the top-right of the Swift Clean workspace. The window
opens as a non-modal floating window on top of the editor, so you can keep using
the Content Browser and return to the window to apply a folder. It contains:

- **Build Reachability (packaging maps)**;
- **Remove empty folders after cleanup**;
- the team **Ignored Folders** list.

> **Terminology:** the Content Browser menu calls this **Team Whitelist**. The
> Settings window calls it **Ignored Folders**, and the shared config key is
> `WhitelistFolders` in `Config/DefaultSwiftClean.ini`. They are the same list.

Each list row has a folder path, a type, and three actions:

| Action | Meaning |
|---|---|
| Arrow icon | **Use Selected Asset from Content Browser** — takes the selected asset's folder (or the selected folder) |
| Folder icon | **Browse to Asset in Content Browser** — focuses the Content Browser on that folder |
| X icon | **Clear** — removes the row |

Use **+ Add Folder** for a new row and **Clear All** to empty the list; Clear All
asks for confirmation. **Save** writes the shared config; **Cancel** discards the
changes. The window stays above the editor, so selecting an asset and pressing
the arrow works without closing it.

### Folder types

Types exist to make long lists readable: `Auto`, `Assets`, `Textures`,
`Materials`, `Blueprints`, `Meshes`, `Animations`, `Audio`, `UI`, `Levels`,
`Data`, `Mixed`, `Empty`.

When a path is entered (or selected), Swift Clean counts the assets under it and
suggests the dominant category. If there are more textures than Blueprints, the
type becomes `Textures`; if the folder has no assets, it becomes `Empty`. The
type is only a label for the list; changing it never changes what is ignored.
Hover a row to see a short asset count summary.

### Shared storage

The list is stored in `Config/DefaultSwiftClean.ini` so the team inherits it:

```ini
[SwiftClean]
+WhitelistFolders=/Game/Props/KeepMe
+WhitelistFolderTypes=Materials
```

`WhitelistFolders` is the list the scanner reads; `WhitelistFolderTypes` is the
parallel display list. Four ways to add a folder:

1. The **+ Add Folder** button in Settings.
2. The arrow button on a row, which copies the folder selected in the Content
   Browser tree, the path view, or the folder of the selected asset.
3. **Swift Clean > Add to Team Whitelist** on an asset.
4. **Swift Clean > Add to Team Whitelist** on a folder.

The context-menu routes write directly to the same list shown in **Settings >
Ignored folders** and classify the folder automatically. Clearing the list keeps
`DefaultSwiftClean.ini` present with an empty `[SwiftClean]` section, so the
tracked file does not disappear from source control. Commit
`DefaultSwiftClean.ini` so every team member gets the same protection. Assets
under ignored folders are never reported as orphans.

Advanced users can still use the C++ API:

```cpp
TArray<FString> Folders;
FSwiftCleanScanner::GetWhitelistFolders(Folders);
FSwiftCleanScanner::SetWhitelistFolders({ TEXT("/Game/Props/KeepMe") });
```

## Reports

Click the **document icon** in the navigation row to open the native save
dialog. The current folder is `Saved/SwiftCleanReports/` and the default file is
`SwiftClean_<date>_<time>.md`; type another path or browse to a folder, and the
matching `.csv` is written next to it.

The report lists moved assets, disk freed and the current trash count. Attach it
to a commit or hand it to a lead.

## Command line (CI/CD)

The same scanner runs without the editor UI through a commandlet:

```bash
UnrealEditor-Cmd.exe <YourProject>.uproject -run=SwiftCleanAudit \
  -ExportReport=Saved/Audit.json \
  -Folders=/Game/Props,/Game/Environment \
  -BuildReachability \
  -FailOnOrphans
```

| Parameter | Meaning |
|---|---|
| `-ExportReport=<path>` | Writes a JSON report (`.json` is added when missing) |
| `-Folders=/Game/A,/Game/B` | Scope; omitted means entire `/Game` |
| `-BuildReachability` | Use packaging maps/always-cook roots as reachability roots |
| `-FixRedirectors` | Fix and remove redirectors before auditing |
| `-FailOnOrphans` | Exit code `2` when orphans are found |

Exit codes: `0` success, `1` Asset Registry unavailable, `2` orphans found with
`-FailOnOrphans`.

The JSON contains `summary` (`orphanCount`, `orphanBytes`, `longPathCount`,
`redirectorCount`), `orphans` (package, class, disk bytes, path length) and
`pathIssues` (long paths and redirectors). Use it as a Jenkins/GitHub
Actions/TeamCity gate or as a build artifact.

## Files created

| Path | Purpose |
|---|---|
| `Saved/SwiftCleanTrash/TrashManifest.json` | Trash entries and deadlines |
| `Saved/SwiftCleanTrash/TrashManifest.json.bak` | Manifest backup |
| `Saved/SwiftCleanTrash/TrashJournal.wal` | Write-ahead log for the current batch (removed on success) |
| `Saved/SwiftCleanTrash/<EntryId>/` | Copied asset files |
| `Saved/SwiftCleanReports/` | Exported Markdown/CSV reports |
| `Saved/Audit.json` | Example CI JSON report (path chosen by `-ExportReport`) |
| `Config/DefaultSwiftClean.ini` | Shared ignored folders and their types |

Swift Clean only creates files in `Content/` when restoring; deleted packages are
removed from `Content/` by `ObjectTools::DeleteAssets`.

---

## Troubleshooting

### "Deletion failed" or the asset is still listed

- The asset may be open in an editor or referenced by a loaded map.
- Hover the warning icon for the live referencer name.
- Close the referencing asset and try again.
- Check the Output Log for the blocked reason.

### The asset is blocked by "referenced by X outside selection"

Select the referencing asset too. Swift Clean only deletes a closed set.

### The scan finds nothing

- Check the scan scope: **Entire Content** or the folder text box.
- Clear the search box and the type filters.
- Make sure the Asset Registry finished loading after opening the project.
- Assets under Ignored Folders are skipped by design.

### Swift Clean does not appear in the menu

- Enable **Swift Clean** in **Edit > Plugins** and restart the editor.
- Confirm the project uses UE 5.5, 5.7 or 5.8 and the plugin is installed for
  that engine version.
- Check the Output Log for `LogSwiftClean` errors during startup.

### Disk full or the Trash copy fails

- Swift Clean needs the batch size plus a 500 MB margin on the `Saved/` drive.
- Free space or move the project to a larger drive.
- The Trash lives in `Saved/SwiftCleanTrash/`; deleting `Saved/` deletes it.

### Restore fails

The restore dialog names the exact reason: missing Trash file, destination
outside `Content`, checked out by another user, destination already exists, copy
failure, or a manifest update failure. Read the reason, fix the condition and
try again.

### Source control is not connected

- Enable the provider in **Project Settings > Source Control**.
- Restart the editor after changing the provider.
- Swift Clean does not commit; review and commit in your own client.

### Files are read-only

- Check out the files in your source control client, or clear the read-only flag.
- Swift Clean clears read-only on files it is about to delete, but a locked
  checkout by another user still blocks the batch.

### The scan shows World Partition external actors

`__ExternalActors__` and `__ExternalObjects__` packages are skipped by design. If
they appear, rescan the folder and check that the plugin is enabled.

### How to see the full log

Open **Window > Output Log** and filter by `LogSwiftClean`. Blocked and failed
items include the package path and the exact reason.

## Build from source

Replace `<UE_5.x>` and `<YourProject>` with your local paths.

```powershell
& "<UE_5.x>/Engine/Build/BatchFiles/Build.bat" `
  <YourProject>Editor Win64 Development `
  -Project="<YourProject>/<YourProject>.uproject" `
  -WaitMutex -NoHotReloadFromIDE -NoUBA -NoUBALocal
```

Automation tests:

```powershell
UnrealEditor-Cmd.exe "<YourProject>/<YourProject>.uproject" `
  -ExecCmds="Automation RunTests SwiftClean; Quit" `
  -unattended -nopause -nosplash -nullrhi -log
```

## Support

Use the Fab product page to report issues and ask questions. Include the Unreal
Engine version, the exact dialog or warning text, and the relevant Output Log
lines.

## License

Swift Clean is distributed under the **Fab Standard License**. See `LICENSE.txt`
in the plugin and the full terms at <https://www.fab.com/legal>.

## Privacy

Swift Clean does not collect telemetry and does not make network requests of its
own. It runs locally in the editor. Source control operations are executed by
the engine's provider against the server configured in your project.

## Changelog

### 1.0

- Initial release.
- Orphan asset scanner, Build Reachability, duplicate finder, long-path and
  redirector audit.
- Recoverable 30-day Trash with multi-select restore and permanent delete.
- Exact blocked/failed reasons in the dialogs, warning tooltips and status
  badges.
- Team Ignored Folders, Markdown/CSV reports and the `SwiftCleanAudit`
  commandlet.
- Tested with Unreal Engine 5.5, 5.7 and 5.8 on Windows.

## Limitations

- Editor-only; not packaged in shipping builds.
- Tested on the Windows editor with UE 5.5, 5.7 and 5.8. UE 5.6 and Linux/macOS
  were not tested.
- The scanner is conservative: assets referenced by anything outside the
  selection are blocked.
- Dynamic loads, Asset Manager labels and Game Features are not visible to the
  scan; see [What the scan cannot see](#what-the-scan-cannot-see).
- Live referencer checks run only for small selections.
- Texture optimization is not part of Swift Clean.
- The 30-day Trash retention is fixed in 1.0 and is not configurable.
- No performance benchmark is published for 1.0; scan time depends on the Asset
  Registry, disk speed and project size.
- Duplicate consolidation replaces live references and moves copies to Trash;
  review the result before committing.
- Build Reachability depends on the maps and always-cook directories configured
  in Project Settings > Packaging.
- Long paths are reported, not renamed; shorten folder/asset names manually.
- Ignored-folder Type is only a label/help for the list; it does not change what
  the scanner protects.
- The type classifier counts assets by class; a mixed folder may be labelled
  with its most common category instead of every category.
- A crash between copying an asset and appending its journal entry can leave
  unreferenced files under `Saved/SwiftCleanTrash/`; the assets are still in
  `Content/` and nothing is deleted.
