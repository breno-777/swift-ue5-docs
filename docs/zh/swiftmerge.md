# Swift Merge

**版本 1.0.0** · **许可证：** Fab Standard License（参见 `LICENSE.txt`）

> **客观定位：** Swift Merge 是一款面向 Unreal Engine 5.5+ 的确定性**非破坏性网格体/材质烘焙器、场景路由器和运行时模块化骨骼组装器**。它将每个合并配方（Recipe）作为唯一数据源（source of truth），在图集烘焙前自动拆分不兼容的着色器域，校准技术贴图通道（BC5 法线与线性 ORM），将重复道具路由至 HISM 并支持一键还原（Unmerge），同时通过真实的 `LeaderPose` 回退机制显式处理 `FSkeletalMeshMerge` 的限制（Morph Targets 与 Chaos Cloth），绝不静默丢弃。

Swift Merge 包含两个干净独立的模块——**`SwiftMergeRuntime`**（100% 无编辑器依赖，已通过 Shipping 构建验证）与 **`SwiftMergeEditor`**（`LoadingPhase: Default`），且对其他插件零依赖（`"Plugins": []`）。它既可通过 **`Window > Swift Merge`** 独立打开，与 Swift Clean、Swift Pack 或 Swift Perf 共同安装时也会自动接入共享的 **Swift Suite** 中心面板（`SortOrder = 4`）。

- **模块：** `SwiftMergeRuntime`（`Runtime`、`Default`）+ `SwiftMergeEditor`（`Editor`、`Default`）
- **插件依赖：** 无（`"Plugins": []`）
- **UI：** Swift Suite 中心面板（`SortOrder = 4`）+ `Window > Swift Merge`（可调整大小的分栏布局：*Recipe Baker*、*Scene Router* 和 *Runtime Assembler*）
- **CI Commandlet：** `-run=SwiftMergeBake`
- **数据：** `Saved/SwiftMergeBackups/`（覆盖前备份）、`Saved/SwiftMergeBakeReport.md`（CI 报告）

---

## 环境要求

- Unreal Engine **5.5+**（Win64 已通过 `RunUAT BuildPlugin -StrictIncludes` 验证，涵盖 `UnrealEditor Development`、`UnrealGame Development` 和 `UnrealGame Shipping`）。
- C++ 或蓝图项目（从源码编译时需安装 Visual Studio 2022 + UE C++ 工具链）。
- 源码管理为可选项；SVN、Perforce 和 Git 均通过 Unreal 当前启用的提供方 API 处理（失败关闭式预检，从不自动提交）。

---

## 安装

### 从 Fab 安装

1. 将 **Swift Merge** 添加到你的库中，并为 Unreal Engine 5.5 安装。
2. 在 **Edit > Plugins** 中启用 **Swift Merge**，然后重启编辑器。

### 从源码安装

1. 将 `SwiftMerge/` 文件夹解压复制到 `<YourProject>/Plugins/SwiftMerge/`。
2. 在 **Edit > Plugins** 中启用 **Swift Merge**，然后重启编辑器。
3. 如系统提示，请构建项目的编辑器和游戏目标。

---

## 非破坏性配方（`USwiftMergeRecipe`）

在 Swift Merge 中，**`USwiftMergeRecipe`**（`UPrimaryDataAsset`）是**唯一数据源**。烘焙生成的网格体、材质与图集贴图均属于可再生输出，随时可以在编辑器或无界面 CI 中重新生成。

### 创建配方

- **Content Browser：** 右键点击 → **Miscellaneous → Data Asset** → 选择 **`SwiftMerge Recipe`**。
- **从关卡选区创建：** 在视口中选中静态网格体 Actor，打开 **`Window > Swift Merge → Recipe Baker`**，然后点击 **Create from Selection**。Swift Merge 会围绕组枢轴居中变换并自动填充 `Sources`。

### 核心配方字段

| 分区 | 属性 | 用途 |
| --- | --- | --- |
| **Recipe** | `DisplayName` | 显示在 Recipes 标签页和 CI 报告中的友好名称。 |
| **Sources** | `StaticMesh` / `SkeletalMesh`、`RelativeTransform`、`MaterialSlotOverride`、`MaterialOverride`、`bInclude` | 用于烘焙或模块化装配的源部件。禁用项（`bInclude = false`）不参与校验、计数和烘焙。 |
| **Settings** | `Route`（`Auto` / `MeshMerge` / `Instancing`）、`OutputMode`（`NewAsset` / `ReplaceInPlace` / `PreviewOnly`） | 高层合并策略与输出模式。 |
| **Materials** | `bMergeMaterials`、`bGenerateAtlas`、`bSplitByDomain`、`NormalPolicy`（`NormalizeAndBC5` / `PreserveSource` / `Recompute`）、`TargetTexelDensity` | 控制图集生成、着色器域拆分与通道校准。 |
| **UV** | `AtlasSize`（64–8192，默认 `2048`）、`PaddingPixels`（默认 `4`）、`bGenerateLightmapUV`、`TargetUVChannel`、`bAllowRotation` | 图集分辨率、UV 间距填充以及可选的光照贴图 UV 生成。 |
| **Geometry** | `bAllowNanite`、`bMergePhysicsData`、`bCreateHISM`、`bRequireCompatibleSkeleton` | 几何体合并与 Nanite 规则。 |
| **Output** | `OutputPath`（`/Game/...`）、`AssetName`、`bOverwriteExisting`、`bSaveAssets`、`bCreateNanite` | 目标长包路径以及覆盖/保存行为。 |
| **MaterialRules** | `SourceSlot`、`TargetSlot`、`OverrideMaterial`、`Domain`、`bSRGB`、`bPreserveAlpha` | 显式的逐材质槽覆盖与域约束。 |
| **Skeletal** | `CommonSkeleton`、`PhysicsAssetOverride`、`AnimInstanceClass` | 骨骼组装使用的共享骨骼、物理资产覆盖与 AnimBP。 |

### 烘焙前校验（`ValidateRecipe`）

在烘焙或运行 CI 之前，`USwiftMergeRecipe::ValidateRecipe()` 会校验以下条件：
- 至少存在一个已启用（`bInclude = true`）的源，且仅指定了 `StaticMesh` 或 `SkeletalMesh` 之一。
- 当 `bRequireCompatibleSkeleton` 为 true 时，骨骼配方必须指定 `CommonSkeleton`。
- `OutputPath` 必须是合法的长包路径（`FPackageName::IsValidLongPackageName`），且 `AssetName` 仅包含安全字符。
- 在触碰任何资产之前，阻止相互冲突的配置（例如 `bCreateHISM = true` 与 `Route = MeshMerge` 同时设置）。

---

## 分域烘焙与通道校准（BC5 与线性 ORM）

### 自动着色器域拆分

当 `bSplitByDomain = true`（默认）时，Swift Merge 会检查每个 `UMaterialInterface`（`BlendMode`、`ShadingModels`、`TwoSided`、`MaterialUsesWorldPositionOffset_GameThread()` 及 Pixel Depth Offset），并将源资产划分到干净的域桶中：

| 域 | 后缀（多域时） | 是否兼容 Nanite？ |
| --- | --- | --- |
| `Opaque` | `_Opaque` | 是（除非受 WPO/PDO 规则限制） |
| `Masked` | `_Masked` | 按着色器标志评估 |
| `Translucent` | `_Translucent` | 否（自动保持非 Nanite） |
| `Cloth` | `_Cloth` | 否 |
| `Other`（Subsurface / TwoSided / WPO / PDO） | `_Other` | 按着色器标志评估 |

每个域都通过 Unreal 的 `IMeshMergeUtilities::MergeComponentsToStaticMesh` 生成确定性的输出包，并报告合并前后的 Draw Call、材质槽数量、已校准贴图、警告及耗时。

### 技术通道校准

每张烘焙生成的图集贴图都会经过 `SwiftMergeChannelCalibrator` 处理，并在保存前等待 `FTextureCompilingManager::Get().FinishCompilation()` 完成：

| 通道 | 压缩方式 | `SRGB` | 有损压缩 | 处理流程 |
| --- | --- | --- | --- | --- |
| **BaseColor / Emissive** | 平台颜色压缩（BC7/BC1/BC3） | `true` | Default | 按颜色数据保留；需要时保留 Alpha 通道。 |
| **Normal** | `TC_Normalmap`（BC5） | **`false`** | **`TLCA_None`** | 解码切线空间 RG → 重建 Z → 重新归一化为单位长度 → 结合 UV 边距扩张干净编码。 |
| **ORM / ARM**（`R=AO, G=Roughness, B=Metallic`） | `TC_Masks` | **`false`** | **`TLCA_None`** | 以零 sRGB Gamma 偏移打包线性遮罩通道，并应用 UV 边距扩张防止 Mip 渗色。 |
| **Opacity / OpacityMask** | `TC_Grayscale` | **`false`** | **`TLCA_None`** | 严格保持线性单通道遮罩。 |

### Dry Run、备份与源码管理

- **Dry Run：** 校验配方并预览分域计划，不修改或弄脏任何资产。
- **自动备份：** 覆盖现有包前，自动将其复制到 `Saved/SwiftMergeBackups/<Timestamp>/`。
- **失败关闭式源码管理：** 签出现有包（`FCheckOut`）、标记新包为添加（`MarkForAdd`）、阻止离线/过期/冲突/被锁定的文件以及处于活动状态的 PIE/GC/保存会话，且绝不自动提交。

---

## 场景路由器：HISM vs. Mesh Merge vs. Keep Nanite（+ 一键还原）

打开 **`Window > Swift Merge → Scene Router`**，在关卡编辑器中选中 Actor，然后点击 **Analyze Selection**。Swift Merge 会评估实例数量、Nanite 标志、顶点绘制颜色（`FStaticMeshComponentLODInfo::OverrideVertexColors`）以及材质域：

| 场景特征 | 推荐路由 | 原因 |
| --- | --- | --- |
| 重复的相同静态网格体（数量 ≥ 阈值，默认 `3`） | **HISM** | 转换为 `UHierarchicalInstancedStaticMeshComponent`，保留逐实例剔除与 Nanite 兼容性。 |
| 不同的非 Nanite 静态网格体 | **Mesh Merge** | 通过非破坏性 `USwiftMergeRecipe` 整合 Draw Call 与材质槽。 |
| 低数量的 Nanite 静态网格体 | **Keep Nanite** | 保留 Nanite 虚拟几何体，避免不必要的合并开销。 |
| 骨骼网格体 Actor | **Runtime Assembler** | 不适用静态合并/HISM；请改用 `USwiftModularMergeComponent`。 |
| 带顶点绘制颜色或特殊边界情况的 Actor | **Review** | 在应用更改前标记自定义的逐实例顶点色绘制。 |

### 非破坏性 HISM 与一键还原

1. **Preview HISM：** 通过 `IMeshMergeUtilities` 进行只读预览（绝不修改世界）。
2. **Apply HISM (Keep Originals)：** 在单个 `FScopedTransaction` 内执行（完整支持 **Ctrl+Z** 撤销/重做）。创建带有 `SwiftMerge_HISMGroup` 标签的 HISM Actor，并以 **`SwiftMerge_HiddenOriginal`** 标签隐藏原始 Actor，而不直接删除它们。
3. **一键还原（`UnmergeHiddenOriginals`）：** 在单个可撤销事务中恢复所有被隐藏的原始 Actor，并移除生成的 HISM Actor。
4. **Create from Selection *（位于 Recipe Baker 中）*：** 将选中的静态网格体 Actor 直接转换为以枢轴居中的 `USwiftMergeRecipe`。

---

## 运行时模块化组装器（`USwiftModularMergeComponent`）与多人联机

**`USwiftModularMergeComponent`**（`SwiftMergeRuntime`）支持在运行时组装模块化 `USkeletalMesh` 部件，具备服务器权威复制、世界共享 VRAM 缓存以及按帧预算重建能力：

```cpp
// 服务器权威槽位更新（通过 OnRep_Parts 复制到所有客户端）
ModularMerge->SetPartBySlot(TEXT("Body"), BaseBodyMesh, {});
ModularMerge->SetPartBySlot(TEXT("Helmet"), SteelHelmetMesh, { GoldTrimMaterial });
ModularMerge->SetPartBySlot(TEXT("Backpack"), PackMesh, {}, TEXT("spine_03"));

ModularMerge->RemovePartBySlot(TEXT("Helmet"));
ModularMerge->ApplySkeletalRecipe(KnightLoadoutRecipe);
ModularMerge->OnMergeCompleted.AddDynamic(this, &AMyCharacter::OnCharacterMerged);
```

### 运行时特性

- **世界共享 LRU 缓存（`USwiftMergeCacheSubsystem`）：** `bUseSharedCache = true`，`MaxCacheEntries = 64`。装备配置完全相同的多个 NPC 在 VRAM 中共享 **1 份合并后的 `USkeletalMesh`**。
- **逐帧重建预算：** `bUseFrameBudget = true`，`MaxRebuildsPerFrame = 2`。大批量生成 NPC 时会在 Game Thread 上跨帧平滑排空重建队列，避免卡顿掉帧。
- **网络复制加固：** 提供 `MaxReplicatedParts = 64` 数量上限钳制与 `FSwiftMergePart::operator==` 无变更去重。
- **专用服务器快速路径：** `bSkipMeshMergeOnDedicatedServer = true` 会跳过 GPU 网格体合并，同时保留基础骨骼与 `UPhysicsAsset`。
- **可扩展性与插槽挂件：** `StripTopLODs` 会依据已编译的 `LODRenderData` 安全钳制，并支持通过 `AttachSocket` + `RelativeTransform` 管理刚性挂件子组件。
- **安全销毁清理：** `EndPlay` / `OnUnregister` 会取消待执行计时器、将预算队列中的重建任务出队，并销毁托管子组件。

---

## 显式 Morph Target 与 Chaos Cloth 策略

Unreal 的 `FSkeletalMeshMerge` 不会保留 Morph Targets 或 Chaos Cloth。`USwiftModularMergeComponent` 会检查每个可合并部件（`GetMorphTargets()` 与 `HasActiveClothingAssets() || GetMeshClothingAssets()`），并执行明确的策略：

| 策略属性 | 选项 | 行为 |
| --- | --- | --- |
| `MorphPolicy` / `ClothPolicy` | **`RejectMerge`** *（默认）* | 明确报错失败，输出清晰的 `LastError` 并触发 `OnMergeCompleted(false, ...)`。 |
| `MorphPolicy` / `ClothPolicy` | **`FallbackToParts`** | **真实运行时回退：** 将 Part 0 设为 `TargetMeshComponent` 的姿态主控，并通过 **`SetLeaderPoseComponent(TargetMeshComponent)`** 生成托管跟随 `USkeletalMeshComponent`，完整保留 Morph Targets 与 Chaos Cloth（`RuntimeMode == FallbackParts`）。 |
| `MorphPolicy` / `ClothPolicy` | **`IgnoreMorphTargets`** / **`IgnoreClothing`** | 显式选择忽略并强制合并（记录警告，提示 Morph/布料将不会被保留）。 |

---

## 无界面 CI Commandlet（`-run=SwiftMergeBake`）

```powershell
# 在 CI 中校验所有配方，不修改资产
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -run=SwiftMergeBake -AllRecipes -DryRun -FailOnWarning `
  -Report="<Path>\Saved\SwiftMergeBakeReport.md" `
  -NullRHI -Unattended -NoSplash -NoSound

# 无界面重新烘焙指定的静态网格体配方
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -run=SwiftMergeBake -Recipe="/Game/Recipes/DA_Props_Courtyard.DA_Props_Courtyard" `
  -NullRHI -Unattended -NoSplash -NoSound
```

| 参数 | 说明 |
| --- | --- |
| `-Recipe=/Game/Path/To/Asset` | 指定单个 `USwiftMergeRecipe`。 |
| `-AllRecipes` | 扫描 Asset Registry 并处理全部 `USwiftMergeRecipe`。 |
| `-DryRun` | 仅校验并规划分域，不写入资产。 |
| `-FailOnWarning` | 只要任意烘焙产生警告，退出码即返回 `1`。 |
| `-Report=<Path>` | 写入 Markdown 报告（默认为 `Saved/SwiftMergeBakeReport.md`）。 |

校验/烘焙完全通过时返回 **`0`**；参数缺失、加载/校验/烘焙失败、报告写入失败或在 `-FailOnWarning` 模式下产生警告时返回 **`1`**。

---

## 自动化测试

Swift Merge 内置 **14 项 Unreal Automation 测试**（`SwiftMerge.*`，仅限编辑器——Shipping 构建中不包含任何测试类）：

```powershell
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -ExecCmds="Automation RunTests SwiftMerge;Quit" `
  -NullRHI -Unattended -NoSplash -NoSound -StdOut -FullStdOutLogOutput
```

---

## 已知限制（1.0.0）

- 多域静态网格体烘焙会按域分别输出静态网格体（`_Opaque`、`_Masked`、`_Translucent` 等），而不会强行将不兼容的混合模式塞入同一图集。
- 骨骼合并在 Game Thread 上配合 `USwiftMergeCacheSubsystem` 的共享 LRU 缓存与逐帧重建预算运行，而非采用不安全的后台 `UObject` 分配。
- 材质/图集烘焙仅在编辑器和 CI 中执行；运行时专注于骨骼组装与 `LeaderPose` 回退。
- 从不向源码管理自动提交。

---

## 支持

请使用 Fab 产品页面或 [amarante.dev](https://www.amarante.dev/) 报告问题。提交时请附上你的 Unreal Engine 版本、目标平台、源码管理提供方，以及导出的 `Saved/SwiftMergeBakeReport.md` 报告（如适用）。

## 许可证

Swift Merge 以 **Fab Standard License** 分发。请参见插件中的 `LICENSE.txt` 以及 <https://www.fab.com/legal> 上的完整条款。

## 隐私

Swift Merge 不收集遥测数据，也不会自行发起网络请求。所有烘焙、路由和运行时组装均在本地执行；源码管理操作仅通过你在 Unreal Engine 中配置的提供方执行。

## 更新日志

### 1.0.0

- 面向 Unreal Engine 5.5+ 的 Fab 首次发布（`SwiftMergeRuntime` + `SwiftMergeEditor`）。
- 非破坏性 `USwiftMergeRecipe` 管线，支持着色器域拆分、BC5 法线与线性 ORM 通道校准、Dry Run、备份以及失败关闭式源码管理。
- 场景路由器（`HISM` vs `MeshMerge` vs `KeepNanite` vs `RuntimeAssembler`），支持可撤销的 HISM 转换与一键 `Unmerge / Restore`。
- 支持网络复制的 `USwiftModularMergeComponent`，配备 `USwiftMergeCacheSubsystem` 共享 LRU 缓存、逐帧重建预算、显式 Morph/布料策略（基于 `LeaderPose` 的 `FallbackToParts`）以及无界面 `-run=SwiftMergeBake` CI commandlet。
