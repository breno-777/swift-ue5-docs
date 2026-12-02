# Swift Pack

**Version 1.0** · **License:** Fab Standard License (see `LICENSE.txt`)

> **Before your first optimization:** back up the project or make sure it is
> under source control. Swift Pack backs up every asset it changes and records a
> restore entry, but source control remains the primary safety net.

Swift Pack is an **editor-only** plugin for Unreal Engine 5.5 that audits asset
size, VRAM and cook footprint and applies reversible, per-asset optimizations.
The scan is read-only; changes are applied only when you select assets and press
**Apply Selected**.

- Plugin type: Editor
- Module: `SwiftPack`
- UI: Swift Suite hub > Swift Pack
- Data: `Saved/SwiftPackChanges.json`, `Saved/SwiftPackBackups/`,
  `Saved/SwiftPackSnapshots/`, `Saved/SwiftPackReports/`

---

## Requirements

- Unreal Engine 5.5
- Windows editor (the plugin is editor-only)
- ACL Plugin enabled for animation compression
- Source control is optional. SVN and Perforce are the validated providers;
  checkout, backup and restore use the engine's source control API.

## Installation

### From Fab

1. Get Swift Pack from Fab and add it to your library.
2. Install it for Unreal Engine 5.5 from the Epic Games Launcher, or add it to
   your project from the Fab plugin inside the editor.
3. Open your project and enable **Swift Pack** in **Edit > Plugins**.
4. Restart the editor.

### From source

1. Copy the `SwiftPack` folder into `<YourProject>/Plugins/`.
2. Enable **Swift Pack** in **Edit > Plugins** and restart the editor.
3. Build the editor target if the editor asks to compile the plugin.

## Quick start

1. Back up the project or commit it.
2. Open **Window > Swift Pack** (or the **Swift Pack** tab in the Swift Suite
   hub).
3. Keep **Entire Content** checked for a first pass, or type folders such as
   `/Game/Environment, /Game/UI`.
4. Click **Scan**. The scan reads Asset Registry tags and disk sizes; it does
   not load or modify assets.
5. Select a row and review the preview on the right.
6. Use **Analyze Textures** or **Analyze Animations** for on-demand data.
7. Select the assets you want and click **Apply Selected**. Confirm the change.
8. Review the result in **Changes** or use **Restore Last** if needed.
9. Review and commit the changes in your source control client.

## Workspace

The window follows the Swift Suite layout:

- **Header:** `SWIFT PACK` brand, subtitle, and the **Changes**, **Build
  Simulator** and **Filter** actions.
- **KPI cards (left column):** Assets, Disk scanned, VRAM analyzed, Source
  candidates and Needs review.
- **Table (left column):** the scanned assets.
- **Preview (right column):** a scrollable panel with the **Asset**,
  **Details**, **Risk & Plan** and **Flags** sections.
- **Footer:** scan status on the left and the scan duration on the right.

## Scanning

- The scan is **read-only**. It uses the Asset Registry and file sizes and does
  not keep UObjects loaded.
- **Entire Content** scans the whole project; turn it off to scan a
  comma-separated folder list.
- Use **Cancel** while a scan is running, or close the tab.
- The **Filter** menu limits the table to All, Textures, Meshes, Audio or
  Animations.
- The search box accepts space-separated tokens; prefix a token with `-` to
  exclude it.

## Table columns

| Column | Meaning |
|---|---|
| Name | Asset name |
| Type | Texture, Static Mesh, Audio or Animation |
| Role | Texture or audio role used by the optimization rules |
| Flags | Kind-specific warning such as `NeverStream`, `No mips` or `>30 FPS` |
| Disk | Package and sidecar size on disk |
| VRAM | Analyzed texture memory, when available |
| Risk | `Safe`, `Review` or `Blocked` |
| Plan | Suggested action for that asset |

### Risk levels

- **Safe** — the suggested change is conservative and no blocking condition was
  found.
- **Review** — the asset can be changed, but inspect the reason first; for
  example a large texture, an unusual role or a dependency.
- **Blocked** — the change is not allowed, for example another user has the file
  checked out, the asset is dirty, or the format is not supported.

The **Risk & Plan** preview section shows the exact reason and suggestion.

## Textures

**Analyze Textures** loads up to the 200 largest textures to read real data.
The scan itself only reads tags.

The texture detail includes:

- resolution, mips and virtual-texture state;
- source format, source compression and source payload;
- sRGB, compression settings, RDO and texture group;
- `MaxTextureSize` and the proposed cap;
- VRAM and estimated cook size before and after the cap;
- `NeverStream` and the streaming alert.

Actions:

- **Apply Selected** applies the proposed cap and safe compression changes to
  analyzed textures. It checks out, backs up, modifies and saves each asset;
  nothing is committed.
- **Fix Streaming** clears `NeverStream` and sets the suggested texture group on
  selected analyzed textures with a streaming alert.
- **Pack Channels** packs 2–3 selected grayscale textures into one linear
  `TC_Masks` texture. Choose the R, G and B sources and the output path.
- **Restore Last** restores the original files from the last batch.

**Source candidates** counts textures whose source data is uncompressed or whose
analyzed source is a compression candidate.

## Static meshes

The scan reports Nanite state, triangle count, LOD count and estimated cook
size. **Apply Selected** generates LODs for eligible non-Nanite, single-source
meshes. Assets without a valid LOD plan remain in **Review** or **Blocked**.

## Audio

The scan reports the audio role, codec, quality, sample rate, channels and
duration. **Apply Selected** applies the safe quality/sample-rate profile for the
selected role. Music and ambient audio are never changed automatically.

## Animations

Use **Analyze Animations** on selected AnimSequences to read frame rate, frame
count, length, compression and ACL state. **Apply Selected** assigns the ACL bone
compression preset to eligible animations. Animations above 30 FPS are flagged
for review.

## Apply, restore and changes

- **Apply Selected** processes only assets that are safe to apply. Each asset is
  checked out, backed up, modified and saved.
- **Restore Last** restores the original package files from the most recent
  change record.
- **Changes** opens the full history. Select an entry to inspect it, then restore
  it individually.

Swift Pack never commits. Review the resulting changes in your normal source
control client.

## Build Simulator

Open **Build Simulator** from the header. It summarizes the current scan:

- total disk, analyzed VRAM, cook estimate and potential saving;
- category and folder breakdowns;
- top assets by footprint.

**Export MD + CSV** writes a report to `Saved/SwiftPackReports/`.
**Save Snapshot** writes a JSON snapshot to `Saved/SwiftPackSnapshots/`.
**Compare Snapshot** loads an older snapshot and shows the disk and cook diff per
folder.

## Files created

| Path | Purpose |
|---|---|
| `Saved/SwiftPackChanges.json` | Change history and restore records |
| `Saved/SwiftPackChanges.json.bak` | Manifest backup |
| `Saved/SwiftPackBackups/<id>/` | Original files copied before a change |
| `Saved/SwiftPackSnapshots/` | Build Simulator snapshots |
| `Saved/SwiftPackReports/` | Exported Markdown/CSV reports |

## Command line (CI)

The audit runs headless with the `SwiftPackAudit` commandlet:

```bash
UnrealEditor-Cmd.exe <YourProject>.uproject -run=SwiftPackAudit \
  -ExportReport=Saved/SwiftPackReports/Audit.json \
  -Folders=/Game/Environment,/Game/UI \
  -AnalyzeTextures \
  -AnalyzeAnimations \
  -FailOnBlocked \
  -FailOnReview \
  -FailOnStreaming \
  -FailOnHighFps
```

| Parameter | Meaning |
|---|---|
| `-ExportReport=<path>` | JSON report path; defaults to `Saved/SwiftPackReports/SwiftPackAudit.json` |
| `-Folders=/Game/A,/Game/B` | Scan scope; omitted means entire content |
| `-EntireContent` | Force the entire content |
| `-AnalyzeTextures` | Load texture data for streaming checks |
| `-AnalyzeAnimations` | Load animation data for FPS checks |
| `-FailOnBlocked` | Exit code `2` when blocked assets exist |
| `-FailOnReview` | Exit code `2` when review assets exist |
| `-FailOnStreaming` | Exit code `2` when streaming issues exist |
| `-FailOnHighFps` | Exit code `2` when animations above 30 FPS exist |

Exit codes: `0` success, `1` report write failure, `2` policy failure.

## Source control behavior

Swift Pack checks out files through the active provider when needed, blocks files
checked out by another user, backs up the original package files and marks new
files for add. It never commits. Review the changes before committing.

SVN and Perforce are the validated providers. Other engine providers may work
through the same API but were not validated with the same depth.

## Troubleshooting

### The plugin does not appear in the menu

- Enable **Swift Pack** in **Edit > Plugins** and restart the editor.
- Confirm the project uses UE 5.5 and the plugin is installed for that engine
  version.
- Check the Output Log for `LogSwiftPack` errors during startup.

### The scan finds nothing

- Check the scan scope: **Entire Content** or the folder list.
- Clear the search box and the Type filter.
- Wait for the Asset Registry to finish loading after opening the project.

### Apply Selected is disabled

The asset may be unanalyzed, blocked, checked out by another user, dirty, or not
eligible for the selected optimization. Read the **Risk & Plan** section.

### Apply or restore failed

Read the error dialog or the Output Log (`LogSwiftPack`). A restore can fail if
the backup directory is missing, another user has the file checked out, or the
package could not be reloaded. Fix the condition and try again.

### Source control is not connected

Enable the provider in **Project Settings > Source Control** and restart the
editor. Swift Pack does not commit.

### Disk full

Backups and reports are written under `Saved/`. Free space on that drive before
applying a large batch.

### How to see the full log

Open **Window > Output Log** and filter by `LogSwiftPack`.

## Limitations

- Tested with Unreal Engine 5.5 on the Windows editor.
- Texture analysis is limited to the 200 largest textures per run.
- Music and ambient audio are never auto-changed.
- Mesh LOD generation only applies to eligible non-Nanite, single-source meshes.
- Cook and VRAM values are estimates, not the final packaged size.
- Swift Pack never commits; review changes in source control.

## License

Swift Pack is distributed under the **Fab Standard License**. See `LICENSE.txt`
in the plugin and the full terms at <https://www.fab.com/legal>.

## Privacy

Swift Pack does not collect telemetry and does not make network requests of its
own. It runs locally in the editor. Source control operations are executed by the
engine's provider against the server configured in your project.

## Support

Use the Fab product page to report issues and ask questions. Include the Unreal
Engine version, the asset type, the exact dialog text and the relevant
`LogSwiftPack` lines.

## Changelog

### 1.0

- Initial release.
- Read-only scan of textures, static meshes, audio and animations.
- Texture analysis, safe per-asset apply, streaming fixes and channel packing.
- Mesh LOD generation, audio profiles and animation ACL compression.
- Change history, backups and per-entry restore.
- Build Simulator with reports and snapshots.
- `SwiftPackAudit` CI commandlet.
