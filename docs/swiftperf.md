# Swift Perf

**Version 1.0** · **License:** Fab Standard License (see `LICENSE.txt`)

> **Read-only by default, with honest impact labels.** Swift Perf scans the loaded editor world and explains likely GPU and CPU costs in plain English. It never fabricates "+X FPS" promises: always verify final frame time in the viewport, `stat unit`, `ProfileGPU`, or Unreal Insights.

Swift Perf is an **editor-only** scene profiler for **Unreal Engine 5.5+**. While Swift Clean removes unused assets and Swift Pack shrinks the assets you keep, Swift Perf audits the open level to answer: *which actor, mesh, light, or material is likely costing frames right now, and what is the smallest safe fix?*

- Plugin type: Editor
- Loading phase: `Default`
- Module: `SwiftPerf`
- UI: Swift Suite hub (`SortOrder = 3`) + `Window > Swift Perf`
- Data: `Saved/SwiftPerfReports/` (Markdown + CSV), `EditorPerProjectUserSettings` (presets and ignored keys)

---

## Requirements

- Unreal Engine **5.5** (Windows editor; validated with `BuildPlugin -StrictIncludes`).
- Editor-only: zero runtime modules are cooked into shipping builds.
- Source control is optional. When enabled, Swift Perf uses the active engine provider (SVN, Perforce, or Git), operates fail-closed when offline or locked, and never commits.

## Installation

### From Fab

1. Get Swift Perf from Fab and add it to your library.
2. Install it for Unreal Engine 5.5 from the Epic Games Launcher, or add it to your project from the Fab plugin inside the editor.
3. Open your project and enable **Swift Perf** in **Edit > Plugins**.
4. Restart the editor.

### From source

1. Copy the `SwiftPerf` folder into `<YourProject>/Plugins/`.
2. Enable **Swift Perf** in **Edit > Plugins** and restart the editor.
3. Build the editor target if prompted.

## Opening Swift Perf

- **Window > Swift Perf**
- The **Swift Suite** hub, **Swift Perf** tab

## Quick start

1. Open the level you want to inspect and position the viewport on the area you care about.
2. Click **Scan Scene**. Swift Perf scans the loaded editor world in time-sliced chunks (max 512 actors per tick within `FrameBudgetMs`) without freezing the editor or forcing unloaded World Partition cells open.
3. Narrow findings by **Category** (`Lighting`, `Geometry`, `Materials`, `Tick`, `Collision`), **Severity** (`Critical`, `Warning`, `Info`), or search text (rule ID, actor, mesh, or material name).
4. Select any row to read **why it matters**, captured evidence, and the exact target actors or components.
5. Click **Focus in viewport** to select and frame all targets, or **Focus next** to step through multiple targets one actor at a time.
6. Use the **VIEWPORT** buttons (`Lit`, `Shader`, `Light`, `Overdraw`) to inspect debug visualization buffers and return to normal shading in one click.
7. Apply individual fixes or click **Apply safe (N)** to apply all batch-safe instance fixes in a single undoable transaction (`Ctrl+Z`).
8. Run **Deep materials** only when you need pixel shader instruction and texture sampler counts; it can compile shaders and can be cancelled safely without discarding previous results.
9. Export Markdown + CSV snapshots with **Export** or copy Markdown directly with **Copy report**.

## Live frame header

The top banner samples live editor metrics at 5 Hz:

| Chip | Meaning |
| --- | --- |
| `FRAME` | Total frame time in ms and FPS |
| `GAME` | Game Thread time in ms |
| `RENDER` | Render Thread time in ms |
| `GPU` | GPU frame time in ms (`N/A` when unavailable, e.g. NullRHI) |
| `BOTTLENECK` | Likely frame limiter (`Game`, `Render`, `GPU`, or `Balanced`) |

It also displays live project rendering flags: **Lumen**, **Virtual Shadow Maps (VSM)**, and **Nanite** (`ON` / `OFF`).

## What it finds

### Lighting, Lumen, and Virtual Shadow Maps

| Rule | Finding | Suggested Fix |
| --- | --- | --- |
| `LGT-001` | Overlapping local shadow-casting lights (direct local overlap clusters without transitive streetlamp chaining; unit-safe weakest-light selection across `ELightUnits`) | Disable shadows on weakest light |
| `LGT-002` | Small local lights (`< SmallLightRadiusCm`) casting dynamic shadows | Disable shadow |
| `LGT-003` | Stationary lights casting dynamic shadows when static lighting is enabled | Review light mobility |
| `LGT-004` | Large visible `UStaticMeshComponent` primitives feeding Lumen Surface Cache (only when Lumen GI is enabled) | Disable dynamic indirect lighting |
| `LGT-005` | Local lights casting Volumetric Fog shadows (`bCastVolumetricShadow`) | Disable volumetric shadow |

### Geometry and Nanite

| Rule | Finding | Suggested Fix |
| --- | --- | --- |
| `GEO-001` | High-poly meshes without Nanite or LODs | Enable Nanite (when compatible & writable) or Open mesh editor |
| `GEO-002` | Small/heavily instanced meshes without Cull Distance (evaluated per unculled component in world-space bounds) | Set Cull Distance (supports ISM/HISM) |
| `GEO-003` | Nanite blocked by incompatible material blend mode, domain, or shading model (UE 5.5 `Nanite::IsSupported*`) | Review material / keep LODs |
| `GEO-004` | Nanite enabled on very small meshes | Review Nanite usage |
| `GEO-005` | Components locked to a fixed LOD (`ForcedLodModel > 0`; does not falsely flag `MinLOD`) | Review forced LOD |
| `GEO-006` | World Position Offset evaluated at all distances (live `MaterialUsesWorldPositionOffset_GameThread()`) | Set WPO disable distance |
| `GEO-007` | Nanite conflicting with static lighting + Shadow Maps | Review lighting pipeline |

### Materials and shaders

| Rule | Finding | Mode |
| --- | --- | --- |
| `MAT-001` | High pixel shader instruction count | Opt-in **Deep materials** |
| `MAT-002` | High texture sampler count | Opt-in **Deep materials** |
| `MAT-003` | Overlapping translucent materials (bounded overlap detection) | Quick scan |
| `MAT-004` | Pixel Depth Offset (PDO) usage | Quick scan |
| `MAT-005` | Subsurface shading usage | Quick scan |

**Deep materials** runs `UMaterialEditingLibrary::GetStatistics` with a per-material progress bar and cancellation support. Cancelling preserves previous material findings intact.

### Idle Tick and collision

| Rule | Finding | Suggested Fix |
| --- | --- | --- |
| `CPU-001` | Blueprint classes inheriting directly from `AActor` whose entire Blueprint hierarchy has no connected `ReceiveTick` logic (gameplay-critical classes such as `APawn`, `APlayerController`, `AGameModeBase` are never batch-disabled) | Disable Tick (`bSafeForBatch` on non-critical actors) |
| `CPU-002` | Non-gameplay-critical Blueprint actors with `TickInterval == 0` | Set Tick Interval |
| `CPU-003` | Heavy meshes using `CTF_UseComplexAsSimple` collision with active colliding components (skips `NoCollision` components) | Open mesh editor |
| `CPU-004` | `GenerateOverlapEvents` enabled with `NoCollision` or on HISM components with >100 instances | Disable overlap events |

## Filtering, viewport focus, and view modes

- **Category bar:** `All`, `Lighting`, `Geometry`, `Materials`, `Tick`, `Collision` with `O(1)` cached counters excluding ignored findings.
- **Severity filter:** `Any severity`, `Critical`, `Warning`, `Info`.
- **Preview rows:** Sample findings for UI inspection — toggling Preview off restores your real scan results automatically.
- **Focus in viewport / Focus next:** Frame every actor in a finding at once, or step through them one by one.
- **View modes:** Safely resolves the active `FLevelEditorViewportClient` via `GEditor->GetLevelViewportClients()` to toggle **Lit**, **Shader**, **Light**, and **Overdraw**.

## Fixes, presets, and safety

- **Instance fixes:** Use `FScopedTransaction` + `Modify()` for dynamic shadows, volumetric shadows, actor Tick, Tick interval, Cull Distance, overlap events, Lumen dynamic indirect lighting, and WPO disable distance.
- **Single-transaction batch apply:** **Apply safe (N)** skips ignored findings, runs one batched source-control preflight, and wraps all eligible fixes in a single `FScopedTransaction` so one `Ctrl+Z` reverts the entire batch.
- **Nanite compatibility gate (asset-level):** Checks `Renderer->bNanite`, blocks read-only `/Engine/`, `/Script/`, and transient assets, checks UE 5.5 `Nanite::IsSupported*` material rules, and checks static lighting + Shadow Maps **before** requesting source-control checkout. Displays an explicit confirmation warning that every instance is affected.
- **Non-destructive inspection:** `OpenMeshEditor` opens the Static Mesh Editor for collision or read-only mesh findings without mutating assets or dismissing the finding.
- **Editor safety guards:** Scans, deep material scans, and fixes are blocked automatically during PIE/SIE, package saving, or garbage collection. Opening a new level or entering PIE cancels active scans and invalidates stale scene references automatically.
- **Source control:** Fail-closed on Game Thread with normalized full paths (`FPackageName::DoesPackageExist`). Blocks offline providers, unknown or out-of-date states, conflicts, other-user checkouts, and read-only files. Never commits.
- **Presets:** Cycle **Conservative**, **Balanced**, and **Aggressive** threshold bundles in the toolbar or customize every threshold in **Project Settings > Plugins > SwiftPerf**.

## Reports and ignored findings

- **Ignore / Clear ignored (N):** Ignored diagnostic keys persist in `EditorPerProjectUserSettings` and are excluded from counts, filters, reports, and **Apply safe**. Click **Clear ignored (N)** at any time to restore hidden rows immediately without rescanning.
- **Copy report / Export:** Copies Markdown to the clipboard or exports matching `.md` and `.csv` files under `Saved/SwiftPerfReports/`.

## Files created

| Path | Purpose |
| --- | --- |
| `Saved/SwiftPerfReports/SwiftPerf_<timestamp>.md` | Exported Markdown scene report |
| `Saved/SwiftPerfReports/SwiftPerf_<timestamp>.csv` | Exported CSV table for spreadsheets and triage |

## Troubleshooting

### Scan or Fix says the editor is busy

Stop Play In Editor / Simulate In Editor and wait for package saving or garbage collection to finish before scanning or applying fixes.

### Enable Nanite shows "Open mesh editor" instead

Nanite is either disabled in **Project Settings > Rendering**, or the target mesh is a read-only `/Engine/` asset that cannot be modified in place. Duplicate the mesh into `/Game/` or configure standard LODs in the Static Mesh Editor.

### Deep materials takes a long time

Reading shader statistics can trigger shader compilation for uncached materials. Click **Cancel** on the progress dialog at any time; previous results remain intact.

## What Swift Perf does not do

- Does not guarantee FPS gains or fabricate millisecond savings.
- Does not parse Unreal Insights `.utrace` files in 1.0.
- Does not measure per-actor GPU or CPU timings.
- Does not force-load unloaded World Partition cells.
- Does not rewrite materials, collision assets, or `/Engine/` meshes automatically.
- Does not replace Unreal Insights, `stat unit`, or `ProfileGPU`.

## Support

Use the Fab product page or [amarante.dev](https://www.amarante.dev/) to report issues. Include your Unreal Engine version, map name, source control provider, and the exported Markdown/CSV report.

## License

Swift Perf is distributed under the **Fab Standard License**. See `LICENSE.txt` inside the plugin and the full terms at <https://www.fab.com/legal>.

## Privacy

Swift Perf collects zero telemetry and makes no network requests of its own. All analysis runs locally; source control operations go exclusively through your configured Unreal Engine provider.

## Changelog

### 1.0

- Initial Fab release for Unreal Engine 5.5+.
- Live Frame/Game/Render/GPU header with bottleneck and Lumen/VSM/Nanite project flags.
- GC-safe time-sliced scene scanner with 21 rules across lighting (`LGT-001..005`), geometry/Nanite (`GEO-001..007`), materials (`MAT-001..005`), and CPU Tick/collision (`CPU-001..004`).
- Category, severity, and text filtering, `Focus in viewport` + `Focus next`, safe `Lit`/`Shader`/`Light`/`Overdraw` view modes, `Clear ignored`, presets, and Markdown/CSV exports.
- Transactional instance fixes, single-transaction batch **Apply safe**, UE 5.5 Nanite compatibility matrix, and fail-closed source-control preflight.
