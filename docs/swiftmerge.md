# Swift Merge

**Version 1.0.0** · **License:** Fab Standard License (see `LICENSE.txt`)

> **Honest scope:** Swift Merge is a deterministic **non-destructive mesh/material baker, scene router, and runtime modular skeletal assembler** for Unreal Engine 5.5+. It keeps every merge recipe as your source of truth, splits incompatible shader domains before atlas baking, calibrates technical texture channels (BC5 normals & linear ORM), routes repeated props to HISM with 1-click Unmerge, and handles `FSkeletalMeshMerge` limitations (Morph Targets & Chaos Cloth) explicitly with a real `LeaderPose` fallback rather than silently stripping them.

Swift Merge ships as two clean modules — **`SwiftMergeRuntime`** (100% editor-free, validated for Shipping builds) and **`SwiftMergeEditor`** (`LoadingPhase: Default`) — with zero dependencies on other plugins (`"Plugins": []`). It opens standalone via **`Window > Swift Merge`** and automatically joins the shared **Swift Suite** hub (`SortOrder = 4`) when installed alongside Swift Clean, Swift Pack, or Swift Perf.

- **Modules:** `SwiftMergeRuntime` (`Runtime`, `Default`) + `SwiftMergeEditor` (`Editor`, `Default`)
- **Plugin dependencies:** None (`"Plugins": []`)
- **UI:** Swift Suite hub (`SortOrder = 4`) + `Window > Swift Merge` (resizable split layout: *Recipe Baker*, *Scene Router*, and *Runtime Assembler*)
- **CI Commandlet:** `-run=SwiftMergeBake`
- **Data:** `Saved/SwiftMergeBackups/` (pre-overwrite backups), `Saved/SwiftMergeBakeReport.md` (CI report)

---

## Requirements

- Unreal Engine **5.5+** (Win64 validated with `RunUAT BuildPlugin -StrictIncludes` across `UnrealEditor Development`, `UnrealGame Development`, and `UnrealGame Shipping`).
- C++ or Blueprint project (Visual Studio 2022 + UE C++ toolchain when compiling from source).
- Source control is optional; SVN, Perforce, and Git are handled through Unreal's active provider API (fail-closed preflight; never commits automatically).

---

## Installation

### From Fab

1. Add **Swift Merge** to your library and install it for Unreal Engine 5.5.
2. Enable **Swift Merge** in **Edit > Plugins** and restart the editor.

### From source

1. Extract the `SwiftMerge/` folder into `<YourProject>/Plugins/SwiftMerge/`.
2. Enable **Swift Merge** in **Edit > Plugins** and restart the editor.
3. Build your project's editor and game targets if prompted.

---

## Non-Destructive Recipes (`USwiftMergeRecipe`)

In Swift Merge, **`USwiftMergeRecipe`** (`UPrimaryDataAsset`) is the **single source of truth**. Baked meshes, materials, and atlas textures are disposable outputs that can be regenerated at any time in the editor or in headless CI.

### Creating a Recipe

- **Content Browser:** Right-click → **Miscellaneous → Data Asset** → choose **`SwiftMerge Recipe`**.
- **From a Level Selection:** Select Static Mesh actors in the viewport, open **`Window > Swift Merge → Recipe Baker`**, and click **Create from Selection**. Swift Merge centers transforms around the group pivot and populates `Sources` automatically.

### Key Recipe Fields

| Section | Property | Purpose |
| --- | --- | --- |
| **Recipe** | `DisplayName` | Friendly name shown in the Recipes tab and CI reports. |
| **Sources** | `StaticMesh` / `SkeletalMesh`, `RelativeTransform`, `MaterialSlotOverride`, `MaterialOverride`, `bInclude` | Source pieces for the bake or modular loadout. Disabled items (`bInclude = false`) are excluded from validation, counts, and baking. |
| **Settings** | `Route` (`Auto` / `MeshMerge` / `Instancing`), `OutputMode` (`NewAsset` / `ReplaceInPlace` / `PreviewOnly`) | High-level merge strategy and output mode. |
| **Materials** | `bMergeMaterials`, `bGenerateAtlas`, `bSplitByDomain`, `NormalPolicy` (`NormalizeAndBC5` / `PreserveSource` / `Recompute`), `TargetTexelDensity` | Controls atlas generation, domain partitioning, and channel calibration. |
| **UV** | `AtlasSize` (64–8192, default `2048`), `PaddingPixels` (default `4`), `bGenerateLightmapUV`, `TargetUVChannel`, `bAllowRotation` | Atlas resolution, UV gutter padding, and optional lightmap UV generation. |
| **Geometry** | `bAllowNanite`, `bMergePhysicsData`, `bCreateHISM`, `bRequireCompatibleSkeleton` | Geometry merge and Nanite rules. |
| **Output** | `OutputPath` (`/Game/...`), `AssetName`, `bOverwriteExisting`, `bSaveAssets`, `bCreateNanite` | Target long package path and overwrite/save behavior. |
| **MaterialRules** | `SourceSlot`, `TargetSlot`, `OverrideMaterial`, `Domain`, `bSRGB`, `bPreserveAlpha` | Explicit per-slot overrides and domain constraints. |
| **Skeletal** | `CommonSkeleton`, `PhysicsAssetOverride`, `AnimInstanceClass` | Shared skeleton, physics asset override, and AnimBP for skeletal assemblies. |

### Pre-Flight Validation (`ValidateRecipe`)

Before baking or running CI, `USwiftMergeRecipe::ValidateRecipe()` validates:
- At least one enabled (`bInclude = true`) source exists and specifies exclusively `StaticMesh` or `SkeletalMesh`.
- `CommonSkeleton` is assigned for skeletal recipes when `bRequireCompatibleSkeleton` is true.
- `OutputPath` is a valid long package path (`FPackageName::IsValidLongPackageName`) and `AssetName` contains only safe characters.
- Conflicting configurations (`bCreateHISM = true` paired with `Route = MeshMerge`) are blocked before touching assets.

---

## Domain-Split Baking & Channel Calibration (BC5 & Linear ORM)

### Automatic Shader Domain Splitting

When `bSplitByDomain = true` (default), Swift Merge inspects every `UMaterialInterface` (`BlendMode`, `ShadingModels`, `TwoSided`, `MaterialUsesWorldPositionOffset_GameThread()`, and Pixel Depth Offset) and partitions sources into clean domain buckets:

| Domain | Suffix (when multi-domain) | Nanite Compatible? |
| --- | --- | --- |
| `Opaque` | `_Opaque` | Yes (unless WPO/PDO rules forbid) |
| `Masked` | `_Masked` | Evaluated per shader flags |
| `Translucent` | `_Translucent` | No (kept non-Nanite automatically) |
| `Cloth` | `_Cloth` | No |
| `Other` (Subsurface / TwoSided / WPO / PDO) | `_Other` | Evaluated per shader flags |

Each domain produces a deterministic output package via Unreal's `IMeshMergeUtilities::MergeComponentsToStaticMesh` and reports before/after draw calls, material slots, calibrated textures, warnings, and duration.

### Technical Channel Calibration

Every baked atlas texture passes through `SwiftMergeChannelCalibrator` and waits for `FTextureCompilingManager::Get().FinishCompilation()` before saving:

| Channel | Compression | `SRGB` | Lossy Compression | Processing |
| --- | --- | --- | --- | --- |
| **BaseColor / Emissive** | Platform color (BC7/BC1/BC3) | `true` | Default | Preserved as color; alpha kept when required. |
| **Normal** | `TC_Normalmap` (BC5) | **`false`** | **`TLCA_None`** | Decodes tangent RG → reconstructs Z → renormalizes to unit length → encodes cleanly with UV gutter dilation. |
| **ORM / ARM** (`R=AO, G=Roughness, B=Metallic`) | `TC_Masks` | **`false`** | **`TLCA_None`** | Packs linear mask channels with zero sRGB gamma shift and applies UV gutter dilation to prevent mip bleeding. |
| **Opacity / OpacityMask** | `TC_Grayscale` | **`false`** | **`TLCA_None`** | Kept strictly linear as a single-channel mask. |

### Dry Run, Backups & Source Control

- **Dry Run:** Validates the recipe and previews domain splits without modifying or dirtying assets.
- **Automatic Backups:** Copies existing packages to `Saved/SwiftMergeBackups/<Timestamp>/` before overwriting.
- **Fail-Closed Source Control:** Checks out existing packages (`FCheckOut`), marks new packages (`MarkForAdd`), blocks offline/out-of-date/conflicted/locked files and active PIE/GC/Save sessions, and never auto-commits.

---

## Scene Router: HISM vs. Mesh Merge vs. Keep Nanite (+ 1-Click Unmerge)

Open **`Window > Swift Merge → Scene Router`**, select actors in the Level Editor, and click **Analyze Selection**. Swift Merge evaluates instance counts, Nanite flags, painted vertex colors (`FStaticMeshComponentLODInfo::OverrideVertexColors`), and material domains:

| Scene Pattern | Recommended Route | Why |
| --- | --- | --- |
| Repeated identical Static Meshes (count ≥ threshold, default `3`) | **HISM** | Converts into `UHierarchicalInstancedStaticMeshComponent`, preserving per-instance culling and Nanite compatibility. |
| Distinct non-Nanite Static Meshes | **Mesh Merge** | Consolidates draw calls and material slots via a non-destructive `USwiftMergeRecipe`. |
| Low-count Nanite Static Meshes | **Keep Nanite** | Preserves Nanite virtualized geometry without merging overhead. |
| Skeletal Mesh actors | **Runtime Assembler** | Static merge/HISM does not apply; use `USwiftModularMergeComponent`. |
| Actors with painted vertex colors or edge cases | **Review** | Flags custom per-instance vertex paint before applying changes. |

### Non-Destructive HISM & 1-Click Unmerge

1. **Preview HISM:** Read-only preview via `IMeshMergeUtilities` (never mutates the world).
2. **Apply HISM (Keep Originals):** Runs inside a single `FScopedTransaction` (full **Ctrl+Z** Undo/Redo). Creates a `SwiftMerge_HISMGroup`-tagged HISM actor and hides originals with the **`SwiftMerge_HiddenOriginal`** tag instead of deleting them.
3. **1-Click Unmerge (`UnmergeHiddenOriginals`):** Restores all hidden originals and removes generated HISM actors in one undoable transaction.
4. **Create from Selection *(in Recipe Baker)*:** Turns selected Static Mesh actors directly into a pivot-centered `USwiftMergeRecipe`.

---

## Runtime Modular Assembler (`USwiftModularMergeComponent`) & Multiplayer

**`USwiftModularMergeComponent`** (`SwiftMergeRuntime`) assembles modular `USkeletalMesh` parts at runtime with server-authoritative replication, shared world VRAM caching, and frame-budgeted rebuilds:

```cpp
// Server-authoritative slot updates (replicated to all clients via OnRep_Parts)
ModularMerge->SetPartBySlot(TEXT("Body"), BaseBodyMesh, {});
ModularMerge->SetPartBySlot(TEXT("Helmet"), SteelHelmetMesh, { GoldTrimMaterial });
ModularMerge->SetPartBySlot(TEXT("Backpack"), PackMesh, {}, TEXT("spine_03"));

ModularMerge->RemovePartBySlot(TEXT("Helmet"));
ModularMerge->ApplySkeletalRecipe(KnightLoadoutRecipe);
ModularMerge->OnMergeCompleted.AddDynamic(this, &AMyCharacter::OnCharacterMerged);
```

### Runtime Highlights

- **Shared World LRU Cache (`USwiftMergeCacheSubsystem`):** `bUseSharedCache = true`, `MaxCacheEntries = 64`. Identical loadouts across NPCs share **1 merged `USkeletalMesh` in VRAM**.
- **Per-Frame Rebuild Budget:** `bUseFrameBudget = true`, `MaxRebuildsPerFrame = 2`. Mass NPC spawns drain cleanly across ticks on the Game Thread without hitches.
- **Replication Hardening:** `MaxReplicatedParts = 64` clamp and `FSwiftMergePart::operator==` no-op deduplication.
- **Dedicated Server Fast Path:** `bSkipMeshMergeOnDedicatedServer = true` skips GPU mesh merging while keeping the base skeleton and `UPhysicsAsset`.
- **Scalability & Socketed Accessories:** `StripTopLODs` safely clamped against compiled `LODRenderData`, plus `AttachSocket` + `RelativeTransform` managed child components for rigid accessories.
- **Safe Teardown:** `EndPlay` / `OnUnregister` cancels pending timers, dequeues budgeted rebuilds, and destroys managed child components.

---

## Explicit Morph Target & Chaos Cloth Policies

Unreal's `FSkeletalMeshMerge` does not preserve Morph Targets or Chaos Cloth. `USwiftModularMergeComponent` inspects every mergeable part (`GetMorphTargets()` and `HasActiveClothingAssets() || GetMeshClothingAssets()`) and enforces explicit policies:

| Policy Property | Option | Behavior |
| --- | --- | --- |
| `MorphPolicy` / `ClothPolicy` | **`RejectMerge`** *(default)* | Fails loudly with a clear `LastError` and `OnMergeCompleted(false, ...)`. |
| `MorphPolicy` / `ClothPolicy` | **`FallbackToParts`** | **Real runtime fallback:** sets Part 0 as pose leader on `TargetMeshComponent` and spawns managed follower `USkeletalMeshComponent`s via **`SetLeaderPoseComponent(TargetMeshComponent)`**, preserving both Morph Targets and Chaos Cloth intact (`RuntimeMode == FallbackParts`). |
| `MorphPolicy` / `ClothPolicy` | **`IgnoreMorphTargets`** / **`IgnoreClothing`** | Explicit opt-in to merge anyway (logs a warning that morphs/cloth will not be preserved). |

---

## Headless CI Commandlet (`-run=SwiftMergeBake`)

```powershell
# Validate all recipes in CI without modifying assets
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -run=SwiftMergeBake -AllRecipes -DryRun -FailOnWarning `
  -Report="<Path>\Saved\SwiftMergeBakeReport.md" `
  -NullRHI -Unattended -NoSplash -NoSound

# Re-bake a specific Static Mesh recipe headlessly
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -run=SwiftMergeBake -Recipe="/Game/Recipes/DA_Props_Courtyard.DA_Props_Courtyard" `
  -NullRHI -Unattended -NoSplash -NoSound
```

| Flag | Description |
| --- | --- |
| `-Recipe=/Game/Path/To/Asset` | Targets one `USwiftMergeRecipe`. |
| `-AllRecipes` | Scans the Asset Registry and processes every `USwiftMergeRecipe`. |
| `-DryRun` | Validates and plans domains without writing assets. |
| `-FailOnWarning` | Exits with code `1` if any bake emits warnings. |
| `-Report=<Path>` | Writes Markdown report (defaults to `Saved/SwiftMergeBakeReport.md`). |

Returns **`0`** on clean validation/bake and **`1`** on missing arguments, load/validation/bake errors, report write failure, or warnings under `-FailOnWarning`.

---

## Automated Tests

Swift Merge includes **14 Unreal Automation tests** (`SwiftMerge.*`, Editor-only — zero test classes in Shipping):

```powershell
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -ExecCmds="Automation RunTests SwiftMerge;Quit" `
  -NullRHI -Unattended -NoSplash -NoSound -StdOut -FullStdOutLogOutput
```

---

## Known Limits (1.0.0)

- Multi-domain Static Mesh bakes emit one Static Mesh per domain (`_Opaque`, `_Masked`, `_Translucent`, etc.) instead of forcing incompatible blend modes into one atlas.
- Skeletal merges run on the Game Thread using `USwiftMergeCacheSubsystem`'s shared LRU cache and per-frame rebuild budget rather than unsafe background `UObject` allocation.
- Material/atlas baking is editor/CI-only; runtime focuses on skeletal assembly and `LeaderPose` fallback.
- Never auto-commits to source control.

---

## Support

Use the Fab product page or [amarante.dev](https://www.amarante.dev/) to report issues. Include your Unreal Engine version, target platform, source control provider, and the exported `Saved/SwiftMergeBakeReport.md` report if applicable.

## License

Swift Merge is distributed under the **Fab Standard License**. See `LICENSE.txt` inside the plugin and the full terms at <https://www.fab.com/legal>.

## Privacy

Swift Merge collects zero telemetry and makes no network requests of its own. All baking, routing, and runtime assembly run locally; source control operations go exclusively through your configured Unreal Engine provider.

## Changelog

### 1.0.0

- Initial Fab release for Unreal Engine 5.5+ (`SwiftMergeRuntime` + `SwiftMergeEditor`).
- Non-destructive `USwiftMergeRecipe` pipeline with shader domain splitting, BC5 normal & linear ORM channel calibration, Dry Run, backups, and fail-closed source control.
- Scene Router (`HISM` vs `MeshMerge` vs `KeepNanite` vs `RuntimeAssembler`) with undoable HISM and 1-click `Unmerge / Restore`.
- Replicated `USwiftModularMergeComponent` with shared `USwiftMergeCacheSubsystem` LRU cache, per-frame rebuild budget, explicit Morph/Cloth policies (`FallbackToParts` via `LeaderPose`), and headless `-run=SwiftMergeBake` CI commandlet.
