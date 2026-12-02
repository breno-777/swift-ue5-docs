# Swift Perf

**版本 1.0** · **许可证：** Fab Standard License（参见 `LICENSE.txt`）

> **默认只读，并提供客观的影响说明。** Swift Perf 会扫描当前已加载的编辑器世界，以通俗易懂的语言解释可能存在的 GPU 和 CPU 开销。它绝不编造“+X FPS”式的承诺：请务必在视口、`stat unit`、`ProfileGPU` 或 Unreal Insights 中验证最终帧时间。

Swift Perf 是一款面向 **Unreal Engine 5.5+** 的**仅限编辑器**场景性能分析工具。Swift Clean 负责清理未使用的资产，Swift Pack 负责缩减保留资产的体积，而 Swift Perf 则用于审计当前打开的关卡，回答这一核心问题：*当前究竟是哪个 Actor、网格体、光源或材质在消耗帧率，最小的安全修复方案是什么？*

- 插件类型：Editor
- 加载阶段：`Default`
- 模块：`SwiftPerf`
- UI：Swift Suite 中心面板（`SortOrder = 3`）+ `Window > Swift Perf`
- 数据：`Saved/SwiftPerfReports/`（Markdown + CSV）、`EditorPerProjectUserSettings`（预设与已忽略项的键）

---

## 环境要求

- Unreal Engine **5.5**（Windows 编辑器；已通过 `BuildPlugin -StrictIncludes` 验证）。
- 仅限编辑器：Shipping 构建中不会 Cook 任何运行时模块。
- 源码管理为可选项。启用时，Swift Perf 会使用引擎当前的提供方（SVN、Perforce 或 Git），在离线或文件被锁定时采用失败关闭策略（fail-closed），且从不自动提交。

## 安装

### 从 Fab 安装

1. 在 Fab 获取 Swift Perf 并添加到你的库中。
2. 通过 Epic Games Launcher 为 Unreal Engine 5.5 安装，或在编辑器内通过 Fab 插件将其添加到项目。
3. 打开项目，在 **Edit > Plugins** 中启用 **Swift Perf**。
4. 重启编辑器。

### 从源码安装

1. 将 `SwiftPerf` 文件夹复制到 `<YourProject>/Plugins/`。
2. 在 **Edit > Plugins** 中启用 **Swift Perf**，然后重启编辑器。
3. 如果编辑器提示需要编译插件，请构建编辑器目标。

## 打开 Swift Perf

- **Window > Swift Perf**
- **Swift Suite** 中心面板中的 **Swift Perf** 标签页

## 快速上手

1. 打开需要检查的关卡，并将视口定位到你关注的区域。
2. 点击 **Scan Scene**。Swift Perf 会以时间分片的方式扫描已加载的编辑器世界（在 `FrameBudgetMs` 预算内每帧最多扫描 512 个 Actor），不会卡死编辑器，也不会强制加载未加载的 World Partition 单元格。
3. 通过 **Category**（`Lighting`、`Geometry`、`Materials`、`Tick`、`Collision`）、**Severity**（`Critical`、`Warning`、`Info`）或搜索文本（规则 ID、Actor、网格体或材质名称）缩小排查范围。
4. 选中任意一行，查看**影响原因**、采集到的依据以及确切的目标 Actor 或组件。
5. 点击 **Focus in viewport** 选中并聚焦所有目标，或点击 **Focus next** 逐个定位多个目标 Actor。
6. 使用 **VIEWPORT** 按钮（`Lit`、`Shader`、`Light`、`Overdraw`）检查调试可视化缓冲区，并一键切回正常着色视图。
7. 单独应用修复，或点击 **Apply safe (N)** 在单个可撤销事务（`Ctrl+Z`）中批量应用所有安全的实例修复。
8. 仅在需要像素着色器指令数与贴图采样器数量时再运行 **Deep materials**；该操作可能触发着色器编译，且可随时安全取消，不会丢弃此前的扫描结果。
9. 使用 **Export** 导出 Markdown + CSV 快照，或使用 **Copy report** 直接复制 Markdown 报告。

## 实时帧率页眉

顶部横幅以 5 Hz 的频率采样编辑器实时性能指标：

| 指标标签 | 含义 |
| --- | --- |
| `FRAME` | 总帧时间（ms）及 FPS |
| `GAME` | Game Thread 耗时（ms） |
| `RENDER` | Render Thread 耗时（ms） |
| `GPU` | GPU 帧时间（ms，不可用时显示 `N/A`，例如 NullRHI） |
| `BOTTLENECK` | 可能的帧率瓶颈（`Game`、`Render`、`GPU` 或 `Balanced`） |

横幅同时实时显示项目渲染开关状态：**Lumen**、**Virtual Shadow Maps (VSM)** 和 **Nanite**（`ON` / `OFF`）。

## 检测项一览

### 光照、Lumen 与 Virtual Shadow Maps

| 规则 | 发现项 | 建议修复 |
| --- | --- | --- |
| `LGT-001` | 相互重叠的局部投射阴影光源（直接局部重叠簇，避免路灯式链式传递；跨 `ELightUnits` 单位安全地选出最弱光源） | 禁用最弱光源的阴影 |
| `LGT-002` | 投射动态阴影的小型局部光源（`< SmallLightRadiusCm`） | 禁用阴影 |
| `LGT-003` | 启用静态光照时投射动态阴影的 Stationary 光源 | 检查光源移动性 |
| `LGT-004` | 向 Lumen Surface Cache 贡献数据的大型可见 `UStaticMeshComponent` 图元（仅在启用 Lumen GI 时检测） | 禁用动态间接光照 |
| `LGT-005` | 投射体积雾阴影（`bCastVolumetricShadow`）的局部光源 | 禁用体积雾阴影 |

### 几何体与 Nanite

| 规则 | 发现项 | 建议修复 |
| --- | --- | --- |
| `GEO-001` | 未启用 Nanite 且缺少 LOD 的高面数网格体 | 启用 Nanite（兼容且可写时）或打开网格体编辑器 |
| `GEO-002` | 未设置 Cull Distance 的小型或大量实例化网格体（基于世界空间包围盒逐个未剔除组件评估） | 设置 Cull Distance（支持 ISM/HISM） |
| `GEO-003` | 因材质混合模式、材质域或着色模型不兼容而被阻止启用 Nanite（UE 5.5 `Nanite::IsSupported*`） | 检查材质 / 保留 LOD |
| `GEO-004` | 在极小网格体上启用了 Nanite | 检查 Nanite 使用情况 |
| `GEO-005` | 锁定在固定 LOD 的组件（`ForcedLodModel > 0`；不会误报 `MinLOD`） | 检查强制 LOD |
| `GEO-006` | 在所有距离上均求值的 World Position Offset（实时调用 `MaterialUsesWorldPositionOffset_GameThread()`） | 设置 WPO 禁用距离 |
| `GEO-007` | Nanite 与静态光照 + Shadow Maps 存在冲突 | 检查光照管线 |

### 材质与着色器

| 规则 | 发现项 | 模式 |
| --- | --- | --- |
| `MAT-001` | 像素着色器指令数过高 | 按需启用 **Deep materials** |
| `MAT-002` | 贴图采样器数量过高 | 按需启用 **Deep materials** |
| `MAT-003` | 重叠的半透明材质（有界重叠检测） | 快速扫描 |
| `MAT-004` | 使用了 Pixel Depth Offset (PDO) | 快速扫描 |
| `MAT-005` | 使用了 Subsurface 着色 | 快速扫描 |

**Deep materials** 会调用 `UMaterialEditingLibrary::GetStatistics`，并提供逐材质进度条与取消支持。取消操作会完整保留此前的材质检测结果。

### 空闲 Tick 与碰撞

| 规则 | 发现项 | 建议修复 |
| --- | --- | --- |
| `CPU-001` | 直接继承自 `AActor` 且整个蓝图继承链中均未连接 `ReceiveTick` 逻辑的蓝图类（绝不会批量禁用 `APawn`、`APlayerController`、`AGameModeBase` 等核心玩法类） | 禁用 Tick（非核心 Actor 标记为 `bSafeForBatch`） |
| `CPU-002` | `TickInterval == 0` 的非核心玩法蓝图 Actor | 设置 Tick Interval |
| `CPU-003` | 使用 `CTF_UseComplexAsSimple` 碰撞且存在启用碰撞组件的高面数网格体（跳过 `NoCollision` 组件） | 打开网格体编辑器 |
| `CPU-004` | 在 `NoCollision` 组件或实例数 >100 的 HISM 组件上启用了 `GenerateOverlapEvents` | 禁用重叠事件 |

## 筛选、视口聚焦与视图模式

- **分类栏：** `All`、`Lighting`、`Geometry`、`Materials`、`Tick`、`Collision`，配备排除已忽略项的 `O(1)` 缓存计数器。
- **严重级别筛选：** `Any severity`、`Critical`、`Warning`、`Info`。
- **预览行：** 用于检查界面的示例发现项——关闭预览后会自动恢复你的真实扫描结果。
- **Focus in viewport / Focus next：** 一次性在视口中框选某条发现项关联的所有 Actor，或逐个步进查看。
- **视图模式：** 通过 `GEditor->GetLevelViewportClients()` 安全解析当前活动的 `FLevelEditorViewportClient`，一键切换 **Lit**、**Shader**、**Light** 和 **Overdraw**。

## 修复、预设与安全机制

- **实例修复：** 使用 `FScopedTransaction` + `Modify()` 修改动态阴影、体积雾阴影、Actor Tick、Tick 间隔、Cull Distance、重叠事件、Lumen 动态间接光照以及 WPO 禁用距离。
- **单事务批量应用：** **Apply safe (N)** 会跳过已忽略的发现项，执行一次批量源码管理预检，并将所有符合条件的修复包装在单个 `FScopedTransaction` 中，只需按一次 `Ctrl+Z` 即可撤销整批更改。
- **Nanite 兼容性闸门（资产级）：** 在请求源码管理签出**之前**，会先检查 `Renderer->bNanite`，阻止修改只读的 `/Engine/`、`/Script/` 及临时资产，校验 UE 5.5 `Nanite::IsSupported*` 材质规则，并检查静态光照 + Shadow Maps 冲突。同时会弹出明确确认警告，提示该操作将影响所有实例。
- **非破坏性检查：** `OpenMeshEditor` 会针对碰撞或只读网格体问题打开 Static Mesh Editor，不会修改资产或消除该条发现项。
- **编辑器安全守卫：** 在 PIE/SIE、包保存或垃圾回收期间自动阻止扫描、深度材质扫描与修复操作。打开新关卡或进入 PIE 时会自动取消正在运行的扫描并使过期的场景引用失效。
- **源码管理：** 在 Game Thread 上使用规范化完整路径（`FPackageName::DoesPackageExist`）执行失败关闭检查。阻止离线提供方、未知或过期状态、冲突、他人签出及只读文件。从不提交。
- **预设：** 可在工具栏中切换 **Conservative**、**Balanced** 和 **Aggressive** 阈值预设，或在 **Project Settings > Plugins > SwiftPerf** 中自定义每一项阈值。

## 报告与已忽略项

- **Ignore / Clear ignored (N)：** 已忽略的诊断键会持久化保存在 `EditorPerProjectUserSettings` 中，并从计数、筛选、报告和 **Apply safe** 中排除。随时点击 **Clear ignored (N)** 即可立即恢复被隐藏的行，无需重新扫描。
- **Copy report / Export：** 将 Markdown 报告复制到剪贴板，或在 `Saved/SwiftPerfReports/` 下导出成对的 `.md` 和 `.csv` 文件。

## 创建的文件

| 路径 | 用途 |
| --- | --- |
| `Saved/SwiftPerfReports/SwiftPerf_<timestamp>.md` | 导出的 Markdown 场景分析报告 |
| `Saved/SwiftPerfReports/SwiftPerf_<timestamp>.csv` | 用于电子表格和问题分诊的导出 CSV 表格 |

## 故障排查

### 扫描或修复提示编辑器正忙

请先停止 Play In Editor / Simulate In Editor，并等待包保存或垃圾回收完成后，再执行扫描或应用修复。

### 启用 Nanite 显示为“Open mesh editor”

可能是在 **Project Settings > Rendering** 中禁用了 Nanite，或者目标网格体属于不可原地修改的只读 `/Engine/` 资产。请将该网格体复制到 `/Game/` 下，或在 Static Mesh Editor 中配置标准 LOD。

### Deep materials 耗时较长

读取着色器统计信息可能会触发未缓存材质的着色器编译。你可以随时点击进度对话框上的 **Cancel**，此前的扫描结果会完整保留。

## Swift Perf 不做什么

- 不保证具体的 FPS 提升，也不编造毫秒级节省数据。
- 1.0 版本不解析 Unreal Insights 的 `.utrace` 文件。
- 不测量单个 Actor 的 GPU 或 CPU 耗时。
- 不强制加载未加载的 World Partition 单元格。
- 不自动重写材质、碰撞资产或 `/Engine/` 网格体。
- 不替代 Unreal Insights、`stat unit` 或 `ProfileGPU`。

## 支持

请使用 Fab 产品页面或 [amarante.dev](https://www.amarante.dev/) 报告问题。提交时请附上你的 Unreal Engine 版本、地图名称、源码管理提供方，以及导出的 Markdown/CSV 报告。

## 许可证

Swift Perf 以 **Fab Standard License** 分发。请参见插件中的 `LICENSE.txt` 以及 <https://www.fab.com/legal> 上的完整条款。

## 隐私

Swift Perf 不收集遥测数据，也不会自行发起网络请求。所有分析均在本地运行；源码管理操作仅通过你在 Unreal Engine 中配置的提供方执行。

## 更新日志

### 1.0

- 面向 Unreal Engine 5.5+ 的 Fab 首次发布。
- 实时 Frame/Game/Render/GPU 指标页眉，显示瓶颈分析及 Lumen/VSM/Nanite 项目开关状态。
- GC 安全的时间分片场景扫描器，内置 21 条规则，覆盖光照（`LGT-001..005`）、几何体/Nanite（`GEO-001..007`）、材质（`MAT-001..005`）和 CPU Tick/碰撞（`CPU-001..004`）。
- 支持按分类、严重级别和文本筛选，`Focus in viewport` + `Focus next`、安全的 `Lit`/`Shader`/`Light`/`Overdraw` 视图模式、`Clear ignored`、预设以及 Markdown/CSV 导出。
- 事务化实例修复、单事务批量 **Apply safe**、UE 5.5 Nanite 兼容性矩阵以及失败关闭式源码管理预检。
