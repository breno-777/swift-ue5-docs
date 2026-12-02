# Swift Clean

**版本 1.0** · **许可证：** Fab Standard License（参见 `LICENSE.txt`）

> **首次清理之前：** 请备份项目，或确保项目已纳入源码管理。
> “可安全清理”只是基于 Asset Registry 给出的建议，并非保证：
> Swift Clean 无法看到在运行时动态加载的资产。
> 30 天回收站是第二道安全网，不是备份。

Swift Clean 是一款**仅限编辑器**的插件，支持 Unreal Engine 5.5、5.7 和 5.8。它可以
找出未使用的资产、将其移入可恢复的 30 天回收站、安全地还原、检测重复项，并审计长路径和隐藏的重定向器。

- 插件类型：Editor
- 加载阶段：`Default`（`-run=SwiftCleanAudit` 需要）
- 模块：`SwiftClean`
- UI：Swift Suite 中心面板 + Swift Clean 子标签页（Cleanup、Trash、Duplicates、Audit）
- 数据：`Saved/SwiftCleanTrash/`、`Saved/SwiftCleanReports/`

---

## 环境要求

- Unreal Engine 5.5、5.7 或 5.8（已在 Windows 编辑器上测试；5.6 未测试）。
- Windows 编辑器（该插件仅限编辑器）。
- 源码管理为可选项。若已启用，则使用当前引擎提供方：SVN、Perforce 或 Git。

## 安装

### 从 Fab 安装

1. 在 Fab 获取 Swift Clean 并添加到你的库中。
2. 通过 Epic Games Launcher 为 Unreal Engine 5.5、5.7 或 5.8 安装，
   或在编辑器内通过 Fab 插件将其添加到项目。
3. 打开项目，在 **Edit > Plugins** 中启用 **Swift Clean**。
4. 重启编辑器。

### 从源码安装

1. 将 `SwiftClean` 文件夹复制到 `<YourProject>/Plugins/`。
2. 在 **Edit > Plugins** 中启用 **Swift Clean**，然后重启编辑器。
3. 如果编辑器提示需要编译插件，请构建编辑器目标。

## 快速上手（5 分钟）

1. 首次清理之前，备份项目或提交一次。
2. 打开 **Window > Swift Clean**。
3. 首次查看时保持勾选 **Entire Content**。
4. 点击 **Scan**。扫描过程中可用 **Cancel** 取消，或关闭标签页来取消。
5. 按 **Disk** 排序，检查体积最大的行。右侧面板会显示缩略图、路径、日期和直接引用。
6. 只选择一组明确未使用、且引用关系**闭合**的资产。如果出现警告图标，
   请在删除前将鼠标悬停其上并阅读原因。
7. 点击回收站按钮，确认，然后查看 **Trash** 标签页。
8. 不会立即丢失任何内容：文件会在 `Saved/SwiftCleanTrash/` 中保留 30 天。
   如有需要，可从 Trash 标签页还原。
9. 在你的源码管理客户端中检查结果并提交。

如果你只想审计长路径或重定向器，可直接进入 **Audit Max Path** 并点击 **Scan**。

## 如何理解扫描结果

- **Orphan**（孤立）表示 Asset Registry 在所选范围内没有找到任何活跃的引用者。
  这是建议，不是命令：资产可能通过字符串、数据表或控制台命令被动态加载。
- **Build Reachability** 回答的是另一个问题：“该资产是否能到达一个会被 Cook 的
  地图？”请在打包前使用它，以找出彼此互相引用、但永远到不了已发布地图的整片孤岛。
- **Safe to clean** 表示扫描时既没有 Asset Registry 引用者，也没有 `Source/`/`Config/`
  名称匹配，且没有其他用户签出。这是建议，不是保证。
- **Ref in C++/INI** 表示资产名称出现在 `Source/` 或 `Config/` 中；
  Swift Clean 会阻止删除，因为重命名或删除可能破坏代码。
- **Locked: user** 表示在当前的源码管理提供方中，文件已被其他人签出；请等待对方处理。
- **Disk** 是包文件及其附属文件的总和。
- **Warning** 是一个三角形图标，标明今天删除可能失败的确切原因。

## 扫描看不到的内容

扫描使用 Asset Registry 图，加上对 `Source/` 和 `Config/` 的名称搜索。它看不到：

- 通过字符串、控制台命令、数据表，或蓝图/C++ 中的 `LoadObject` 调用动态加载的资产；
- 由 Asset Manager、Game Features 或自定义资产管理器在运行时注册、且引用未存入
  Asset Registry 的资产；
- 其他插件挂载点中的内容，除非你将该挂载点加入扫描文件夹（默认范围是 `/Game`）；
- 由不包含资产名称的代码创建的引用。

`Source/`/`Config/` 检查是基于子串匹配的名称/标记检查，而不是完整的 C++ 引用图。
因此，一个常见的资产名称可能即便未被使用也被报告为已使用，而动态引用则可能被漏掉。

`__ExternalActors__` 和 `__ExternalObjects__` 包始终会被跳过。

## 项目兼容性

- **World Partition / One File Per Actor：** 外部 Actor 和对象包会被跳过；
  主关卡包会正常扫描。
- **Level Instances：** 引用可通过所属关卡包看到，但运行时实例化仍可能隐藏
  动态引用。删除前请阅读警告。
- **插件内容：** 仅当其挂载点被加入文件夹范围时才会扫描。默认范围是 `/Game`。
- **纯蓝图项目：** 支持；插件仅限编辑器，不需要游戏 C++ 模块。
- **没有 `Source/` 的项目：** 支持；代码/配置名称检查只是没有可检查的源文件。
- **源码管理：** SVN 经过深入验证；Perforce 和 Git 使用相同的提供方 API。
  参见 [源码管理提供方](#源码管理提供方)。

## 常见工作流

| 目标 | 步骤 |
|---|---|
| 导入 Fab 资源包后清理文件夹 | 关闭 **Entire Content**，输入文件夹，**Scan**，选中无用内容，移入回收站 |
| 找出仍互相引用但未使用的资产 | 在 Settings 中启用 **Build Reachability**，**Scan** |
| 为在 Windows 上失败的打包做准备 | **Audit Max Path**，**Scan**，修复超过 260 个字符的路径 |
| 移除不可见的重定向器 | **Audit Max Path**，**Fix All** |
| 恢复已删除的资产 | **Trash**，选中该行，右键 **Restore** |
| 查找重复资产 | **Duplicates**，**Scan**，**Consolidate** |
| 生成清理报告 | 点击**文档图标**，选择路径，附上 `.md`/`.csv` |


## 打开 Swift Clean

使用以下任一方式：

- **Window > Swift Clean**
- Level Editor 的 **Assets** 工具栏中的 **Swift Clean** 按钮
- Content Browser 右键菜单中的 **Swift Clean** 子菜单
- 该浮动标签页与其他编辑器标签页一样可以停靠。

### Swift Suite 中心面板

窗口打开后显示 **SWIFT SUITE** 栏。该系列的每个官方插件都有一个固定槽位：

| 序号 | 插件 | 作用 |
|---:|---|---|
| 1 | Swift Clean | 项目与资产清理器 |
| 2 | Swift Pack | 资产与 Cook 优化器 |
| 3 | Swift Perf | 场景与 Lumen 分析器 |
| 4 | Swift Data | 批量 DataAsset 与表格编辑器 |
| 5 | Swift Lock | 视口源码管理叠加层 |

> **本产品仅包含 Swift Clean。** Swift Pack、Swift Perf、
> Swift Data 和 Swift Lock 是未来单独销售工具的占位项。
> 它们处于禁用和锁定状态，Swift Clean 中没有任何功能依赖它们。

标签页由通过 `IModularFeatures`（`"SwiftSuiteTab"`）注册的
`ISwiftSuiteTabFeature` 实现提供。已安装的插件会被启用并可选中；未安装的插件
仍然可见，带锁图标、呈灰色，并带有说明该插件用途的提示信息。当有功能被注册或
注销时，中心面板会刷新。默认选中 Swift Clean 内容。

### 布局

窗口使用三行全宽区域：**header**、**content** 和 **footer**。

1. **Header：** 左侧为 `SWIFT CLEAN`（`CLEAN` 部分为青色）、一条分隔线和
   `Safe Project Cleaner` 副标题；右侧为 **Export**、**Filters** 和
   **Settings**。
2. **标签页：** **Cleanup**、**Duplicates**、**Audit Max Path**、**Trash**。
3. **内容区：** 两个可调整大小的列。
   - **左侧（70%）：** KPI 卡片、扫描控件、筛选器和结果表格。
   - **右侧（30%）：** 一个单一的垂直滚动区域，包含缩略图、摘要，以及可展开的
     **Feature Group**、**Group Information**、**Group Packages** 和
     **Dependencies** 区块。
4. **页脚：** 左侧为扫描结果，右侧为扫描耗时。

拖动列之间的分隔条可更改比例。预览会随面板缩放，3D 网格由编辑器的缩略图
渲染器取景，因此小道具也能看清。窗口变窄时，标签按钮会换行到新的一行。

### Content Browser 快捷操作

在 Content Browser 中右键资产并打开 **Swift Clean** 子菜单：

| 条目 | 操作 |
|---|---|
| **Move to Safe Trash (30 days)** | 确认后将所选资产复制到回收站，再删除它们 |
| **Add to Team Whitelist** | 在 `Config/DefaultSwiftClean.ini` 中保护所选资产所在的文件夹 |

在文件夹树中右键文件夹（或同时选中多个文件夹）并打开
**Swift Clean** 子菜单：

| 条目 | 操作 |
|---|---|
| **Audit this Folder** | 打开 Swift Clean 并对该文件夹启动扫描 |
| **Add to Team Whitelist** | 为整个团队保护所选文件夹 |

这些条目使用与窗口相同的安全流程：白名单/主地图仍会阻止操作，源码管理也会被遵守。

### KPI 卡片

左侧列顶部显示四张实时卡片：

| 卡片 | 含义 |
|---|---|
| Recoverable Disk | 当前孤立结果的总磁盘大小，以 `B`、`KB`、`MB` 或 `GB` 显示 |
| Orphan Assets | 当前被视为未使用的资产数量 |
| Trash Items | 当前 30 天回收站中的条目数 |
| SVN / Redirectors | 源码管理状态（`SVN ON`/`SVN OFF`）以及上次审计发现的重定向器数量 |

它们会在扫描、移动、还原和路径审计后更新。

### 检查面板

右侧列（默认占 30%）整体滚动，显示所选资产的信息：

- 随面板缩放的缩略图（`FAssetThumbnailPool`）；
- 路径、类、友好类型、磁盘大小和最后修改日期；
- **Status**、**Risk** 和 **Confidence**；
- 四个默认折叠的可展开区块：
  - **Feature Group** — 组名称和组 ID；
  - **Group Information** — 组大小、成员和类型构成；
  - **Group Packages** — 该组中前几个关联的包；
  - **Dependencies** — 直接的 **Used by** 和 **Depends on** 列表。

对于回收站条目，同一面板会显示记录的元数据、`In Trash` 状态以及删除时记录的包。

这样无需离开窗口就能识别 `MI_Wall_04_Inst` 这类名称。

---

## 清理

### 执行扫描

1. 选择 **Entire Content**，或输入一个或多个文件夹，例如
   `/Game/Props, /Game/Maps`。
2. 点击 **Scan**。扫描运行期间 **Cancel** 按钮可用；关闭 Swift Clean 标签页
   也会取消扫描。
3. 扫描在后台运行。进度条位于底部，空闲时隐藏；页脚显示结果和扫描耗时。
4. 使用筛选框（圆角，编辑器搜索样式）按资产名称或包路径搜索。

扫描会收集磁盘上的资产，并评估：

- 硬引用和软引用包的引用者；
- 源码管理签出状态；
- `Source/` 和 `Config/` 中的代码/配置引用；
- 受保护的地图和 Ignored Folders；
- 磁盘大小，包括 `.uasset`/`.umap`、`.uexp`、`.ubulk` 和 `.uptnl`。

### 结果表格

| 列 | 含义 |
|---|---|
| 预览 | 类型图标，使用分类颜色着色 |
| 名称 | 资产名称 |
| 类型 | 友好类型：Static Mesh、Blueprint、Texture、Material 等 |
| 路径 | 长包路径，例如 `/Game/Props/Crate` |
| 磁盘 | 包文件 + 附属文件在磁盘上的总大小（`B`、`KB`、`MB` 或 `GB`） |
| 源码管理 | 填充徽标：`Safe to clean`、`Ref in C++/INI` 或 `Locked: user` |
| 警告 | 三角形图标，标明删除可能失败的原因，包括接近或超过 `MAX_PATH` 的路径 |

各行使用与表头相同的列宽比例（包括类型图标槽位），因此调整大小时名称、类型、
路径和徽标仍保持对齐。

列可以拖动：抓住两个表头之间的分隔条即可。点击表头可循环切换排序：升序、
降序，然后恢复原始顺序。**Name**、**Path**、**Disk** 和 **Source Control** 支持排序。

### 筛选任意表格

每个表格（Cleanup、Trash、Duplicates、Audit）都有一个原生风格的搜索框。
输入以空格分隔的词表示必须全部匹配；在词前加 `-` 表示排除：

```text
texture /game/props -anim
```

导航行中的漏斗图标会打开 **Filters**，其中每种资产类型都有一个复选框
（`Static Mesh`、`Texture`、`Blueprint`、`Material` 等）。取消勾选某种类型即可
在所有表格中隐藏它；**Reset Filters** 会恢复所有类型。

搜索会检查每个可见字段：名称、路径、类、友好类型、SVN 状态、警告文本、大小，
以及在 Audit 中的重定向器/长度文本。这样就能在不离开表格的情况下筛选出
“/Game/Props 下所有未锁定的纹理”。

### 多选

每个 Cleanup 行开头都有一个复选框，表头有一个三态复选框：

- **checked** — 所有可见行均被选中；
- **dash** — 部分可见行被选中；
- **empty** — 没有可见行被选中。

点击表头会选中或清除当前所有可见行（经过筛选和排序后）。也可以使用
Ctrl/Shift 与列表进行多选。

### 状态徽标

- 🟢 **Safe to clean** — 未找到活跃引用。
- 🟡 **Ref in C++/INI** — 名称在 `Source/` 或 `Config/` 中被找到。
- 🔴 **Locked: user** — 在当前提供方中，文件已被其他用户签出。

徽标是使用状态颜色填充的矩形，并自动采用黑/白文字对比度。列表是虚拟化的
`SListView`，专为超大型项目设计。

### Build Reachability 模式

在 **Settings**（齿轮图标）中启用 **Build Reachability (packaging maps)**，即可从
**Project Settings > Packaging** 中配置的地图（`MapsToCook`、
`DirectoriesToAlwaysCook`、`bCookAll`）以及默认地图开始扫描。

从这些根节点无法到达的资产会被报告为孤立资产，即使它们彼此引用。这样就能找出
孤立的岛屿，例如一个引用了材质和四张贴图、但从未被任何已发布地图使用的旧蓝图。

### 空文件夹清理

在 **Settings**（齿轮图标）中启用 **Remove empty folders after cleanup**，即可在移动后
删除 `Content/` 下的空目录。清理会遵守源码管理：受控目录通过 `FDelete` 删除；
不受控的空目录在本地删除。`__ExternalActors__`、`__ExternalObjects__` 和 `.svn`
会被跳过。

### 警告图标

当 Swift Clean 已知道删除可能被阻止时，会出现一个黄色警告三角形。将鼠标悬停
其上即可阅读原因。例如：

- 资产已被其他用户签出；
- 资产名称在 `Source/` 或 `Config/` 中被找到；
- 找到活跃的 UObject 引用者，例如 `In use by NewMap`；
- 之前的删除尝试失败。

对于较小的选择（最多 10 个资产），选中条目时会执行实时引用者检查并更新警告
提示。较大的选择会跳过这项额外检查，以免编辑器卡死。

### 上下文菜单

右键所选资产：

| 操作 | 说明 |
|---|---|
| Move to Trash | 与回收站按钮相同的流程 |
| Locate in Content Browser | 在 Content Browser 中选中该资产 |
| Open File Location | 在资源管理器中打开资产文件夹 |
| Edit | 在各自的常规编辑器中打开所选资产 |
| Reference Viewer | 打开所选内容的引用图 |
| Size Map | 打开所选内容的 Size Map |
| Audit Asset | 为所选内容打开 Asset Audit 窗口 |
| Copy File Path | 复制完整磁盘路径 |
| Copy Relative File Path | 复制从 `Content/` 开始的路径 |
| Copy Asset Name | 复制资产名称 |
| Always Ignore in Swift Clean | 将文件夹加入共享的忽略文件夹列表 |

### 键盘操作

| 按键 | 操作 |
|---|---|
| `Del` | 当结果列表获得焦点时，将所选资产移入回收站 |

在搜索框中输入时该快捷键会被忽略。

### 将资产移入回收站

1. 选择一个或多个资产。
2. 点击顶部的回收站按钮、按 `Del`，或使用上下文菜单。
3. 点击 **Yes** 确认。

> **编辑器副作用：** 批量操作开始前，Swift Clean 会关闭所选资产的编辑器
> 标签页、清空撤销/重做历史并执行垃圾回收。请先保存工作；回收站可恢复，
> 但编辑器的撤销历史不会被保留。

操作按钮标签会在你确认前显示影响范围，例如 `12 item(s) (4.80 GB)`。如果所有资产
都正确移动，不会出现第二个对话框。只有当某些内容被阻止或失败时才会显示摘要，
并逐条列出每个包及其确切原因（被某用户签出、被选择范围之外的资产引用、在
`Source/` 或 `Config/` 中被找到、存在未保存的更改、文件缺失、磁盘空间不足，或
复制失败）。行上的警告三角形会显示相同的原因。

安全规则：

- 已被其他用户签出的资产会被阻止。
- 名称出现在 `Source/` 或 `Config/` 中的资产默认被阻止。
- `GameMapsSettings` 中的主地图和 Ignored Folders 受保护。
- 被所选集合之外的任何内容引用的资产会被阻止。
- `__ExternalActors__` 和 `__ExternalObjects__` 包永远不会被扫描。
- `ObjectTools::DeleteAssets` 执行最终删除，包括实时引用检查和针对受版本控制
  文件的源码管理 `FDelete`。

Swift Clean 在删除之前**先**将文件复制到回收站。清单在删除前写入，如果删除
失败则会回滚。

### 批量加固

在触碰磁盘上的文件之前，Swift Clean 会：

- 关闭目标资产的编辑器标签页（`CloseAllEditorsForAsset`）；
- 重置撤销/重做缓冲区（`ResetTransaction`）；
- 运行 `CollectGarbage` 以释放过期的句柄；
- 阻止包存在未保存更改的资产；
- 检查回收站所在驱动器的可用空间（总大小 + **500 MB** 余量）。

一个包会作为不可分割的整体处理：`.uasset`/`.umap`、`.uexp`、`.ubulk`、
`.uptnl`、`.m.ubulk`，以及关卡对应的 `<Map>_BuiltData`。每次复制都会校验大小；
缺失的附属文件或大小不匹配会删除该资产的部分副本，并以清晰的日志条目中止
剩余的批量操作。

每个已复制的资产都会在删除前追加到 `TrashJournal.wal`。清单会在对象移除前
以原子方式写入（先写 `.tmp` 再重命名，并保留 `.bak`）。如果编辑器启动时存在
遗留的日志，其中的条目会被重放进清单，因此批量中途崩溃也不会丢失已复制资产的记录。

删除仍然是**单次** `ObjectTools::DeleteAssets` 调用：它在内部批量处理源码管理的
`FDelete` 和注册表移除，并保留闭集引用者检查。拆分该调用会破坏跨批次的引用，
因此插件会逐个资产复制并报告进度。

---

## 回收站

每次成功移动都会在以下位置创建一个条目：

```text
Saved/SwiftCleanTrash/TrashManifest.json
```

文件会复制到：

```text
Saved/SwiftCleanTrash/<EntryId>/Game/...
```

### 列

| 列 | 含义 |
|---|---|
| 预览 | 类型图标，使用资产分类颜色着色 |
| 名称 | 资产名称 |
| 类型 | 友好资产类型 |
| 相对路径 | 从 `Content/` 开始的磁盘路径 |
| 删除时间 | 删除日期和时间 |
| 天数 | 该条目过期前的剩余天数 |
| 大小 | 存储文件的总大小 |

回收站搜索框会筛选相同的字段（名称、路径、类型、大小）。每行都有一个复选框，
表头复选框会选中所有可见条目；也支持 Ctrl/Shift 多选。选中某行会在右侧面板中
填入原始路径、类、存储大小、删除日期、剩余天数，以及删除时记录的引用者/依赖项。
右键会显示 **Restore**（带刷新图标）和 **Delete Permanently**，作用于所有选中条目。

### 保留期与存储

- 每个条目都有自己的 **30 天**截止期限。保留期在 1.0 中固定，不可配置。
- 过期条目会在**编辑器启动时**移除；编辑器持续运行时不会清除它们。
- 回收站位于 `Saved/SwiftCleanTrash/`，它**仅存在于本机**，通常**不受源码管理**。
  删除 `Saved/` 就会删除回收站。
- 回收站没有单独的大小限制。复制前，Swift Clean 会检查可用磁盘空间，并要求
  批量大小加上 **500 MB** 余量。
- 清单通过临时文件以原子方式写入，并保留 `.bak` 副本。清除前，如果上一批次
  崩溃，Swift Clean 会重放 `TrashJournal.wal`；只有回收站文件仍存在的条目才会被
  恢复到清单中。

### 还原

右键某个条目并选择 **Restore**。

- 如果回收站中存在关联条目，Swift Clean 会询问是仅还原所选项目还是完整级联。
  级联提示只对单一目标提供；多选时仅还原所选的条目。
- 级联还原会沿依赖项（上游）和被依赖项（下游）进行。
- 还原会验证目标位置，并拒绝覆盖无关文件。
- 如果源码管理报告存在待删除，Swift Clean 会在复制备份回来之前运行 `FRevert`。
- 未受版本控制的文件会用 `FMarkForAdd` 标记为添加。
- Asset Registry 会立即重新扫描已还原的包。
- 当条目仍留在回收站时，结果对话框会列出该包及确切原因：回收站文件缺失、
  目标位置在 `Content` 之外、被其他用户签出、目标已存在、复制失败，或清单
  更新失败。

### 永久删除

右键一个或多个条目并选择 **Delete Permanently**，即可立即移除其清单条目和
回收站文件。此操作无法撤销。

### 源码管理

Swift Clean 不会提交任何内容。它依赖当前提供方：

- 删除：`FDelete`；
- 还原：`FRevert` + 对未受版本控制的文件使用 `FMarkForAdd`。

请在你的常规源码管理客户端中检查并提交产生的更改。

### 源码管理提供方

- **SVN：** 删除使用 `svn delete`，还原使用 `svn revert`。已使用 SVN 1.9 针对
  本地 `file://` 和 `svn://` 仓库进行验证。
- **Perforce 和 Git：** 通过引擎的提供方处理，使用相同的删除/还原/标记添加流程。
  它们没有经过与 SVN 同等深度的验证。
- 已被其他用户签出的资产会在批量开始前被阻止。
- Swift Clean 从不提交。请在你自己的客户端中检查并提交更改。
- 还原成功后，回收站条目文件夹也会被删除。

SVN 1.9 的深入行为与内部设计说明见源代码仓库中的 `TechnicalNotes.md`。

---

## 重复项

**Duplicates** 标签页会查找二进制内容完全相同的资产。

- 文件先按总大小分组，再按包及其附属文件的 MD5 分组；只有大小相同的候选才会
  计算哈希。
- 表格显示保留项的路径、友好类型、重复数量、大小、浪费的字节数，以及一个
  **Consolidate** 按钮。
- 使用 Duplicates 搜索框按路径、类型或大小筛选。
- **Consolidate** 会用保留项替换活跃引用（`ObjectTools::ForceReplaceReferences`），
  并将副本移入 30 天回收站。
- 提交前请在源码管理中检查此次移动。
- 只检测**二进制内容完全相同**的资产。两个看起来相同但元数据、导入设置或
  Cook 数据不同的资产可能不会匹配。这不是语义级的重复项查找器。
- 引用会在副本被移动之前替换。如果某个副本无法移动，引用可能已经指向保留项；
  请阅读结果对话框并在源码管理中检查更改。

在导入多个包含相同贴图或网格、但名称不同的 Fab 资源包之后，这非常有用。

## Audit Max Path

**Audit Max Path** 标签页会找出两个只在 **Package Project** 期间才会暴露的问题：

- Windows `MAX_PATH` 失败：物理文件名达到或超过 **260 个字符**的资产
  （从 240 个字符起列为“接近上限”）；
- 由移动和重命名遗留的隐藏 `ObjectRedirector` 资产。

1. 输入文件夹，或留空以使用 `/Game`。
2. 点击 **Scan**。列表会显示重定向器和长路径及其确切的文件名长度。
3. 使用搜索框按路径、重定向器、“long path”或长度筛选。
4. 点击 **Fix All** 修复引用并移除范围内所有重定向器。

> **Fix All 会立即执行。** 它会修改资产，并可能提示引擎的源码管理提供方
> 签出文件。没有逐个重定向器的确认；提交前请在源码管理中检查更改。

主扫描也会在警告提示中标记长路径，因此普通的孤立扫描同样会暴露它们。请在打包前
缩短文件夹/资产名称（或将资产移到更浅的文件夹）；Swift Clean 不会重命名资产。

## 设置与忽略文件夹

点击 Swift Clean 工作区右上角的**齿轮**图标。窗口会以非模态浮动窗口的形式
显示在编辑器之上，因此你可以继续使用 Content Browser，然后再回到窗口应用文件夹。
其中包含：

- **Build Reachability (packaging maps)**；
- **Remove empty folders after cleanup**；
- 团队的 **Ignored Folders** 列表。

> **术语说明：** Content Browser 菜单称之为 **Team Whitelist**。设置窗口
> 称之为 **Ignored Folders**，共享配置键是 `Config/DefaultSwiftClean.ini` 中的
> `WhitelistFolders`。它们是同一个列表。

每个列表行包含一个文件夹路径、一个类型和三个操作：

| 操作 | 含义 |
|---|---|
| 箭头图标 | **Use Selected Asset from Content Browser** — 采用所选资产的文件夹（或所选文件夹） |
| 文件夹图标 | **Browse to Asset in Content Browser** — 将 Content Browser 定位到该文件夹 |
| X 图标 | **Clear** — 移除该行 |

使用 **+ Add Folder** 新增一行，使用 **Clear All** 清空列表；Clear All 会请求确认。
**Save** 写入共享配置；**Cancel** 放弃更改。窗口会保持在编辑器之上，因此无需关闭
窗口即可选择资产并按下箭头按钮。

### 文件夹类型

类型的存在是为了让长列表更易读：`Auto`、`Assets`、`Textures`、
`Materials`、`Blueprints`、`Meshes`、`Animations`、`Audio`、`UI`、`Levels`、
`Data`、`Mixed`、`Empty`。

当输入（或选择）一个路径时，Swift Clean 会统计其下的资产并建议占主导的分类。
如果贴图数量多于蓝图，类型会变为 `Textures`；如果文件夹中没有资产，则变为 `Empty`。
类型只是列表的标签；更改它不会改变被忽略的内容。将鼠标悬停在某行上可看到简短的
资产数量摘要。

### 共享存储

该列表存储在 `Config/DefaultSwiftClean.ini` 中，以便团队继承：

```ini
[SwiftClean]
+WhitelistFolders=/Game/Props/KeepMe
+WhitelistFolderTypes=Materials
```

`WhitelistFolders` 是扫描器读取的列表；`WhitelistFolderTypes` 是与之平行的显示
列表。添加文件夹有四种方式：

1. Settings 中的 **+ Add Folder** 按钮。
2. 行上的箭头按钮，它会复制 Content Browser 树中选中的文件夹、路径视图中选中的
   文件夹，或所选资产所在的文件夹。
3. 在资产上使用 **Swift Clean > Add to Team Whitelist**。
4. 在文件夹上使用 **Swift Clean > Add to Team Whitelist**。

上下文菜单路径会直接写入 **Settings > Ignored folders** 中显示的同一列表，并自动
对文件夹进行分类。清空列表后 `DefaultSwiftClean.ini` 仍会保留，`[SwiftClean]`
区块为空，因此受跟踪的文件不会从源码管理中消失。请提交
`DefaultSwiftClean.ini`，让每位团队成员都获得相同的保护。忽略文件夹下的资产
永远不会被报告为孤立资产。

高级用户仍可使用 C++ API：

```cpp
TArray<FString> Folders;
FSwiftCleanScanner::GetWhitelistFolders(Folders);
FSwiftCleanScanner::SetWhitelistFolders({ TEXT("/Game/Props/KeepMe") });
```

## 报告

点击导航行中的**文档图标**可打开原生保存对话框。当前文件夹为
`Saved/SwiftCleanReports/`，默认文件名为 `SwiftClean_<date>_<time>.md`；
输入其他路径或浏览到某个文件夹，对应的 `.csv` 会写在其旁边。

报告会列出已移动的资产、释放的磁盘空间和当前回收站数量。可以将其附到提交中，
或交给负责人。

## 命令行（CI/CD）

同一个扫描器可以通过 commandlet 在没有编辑器 UI 的情况下运行：

```bash
UnrealEditor-Cmd.exe <YourProject>.uproject -run=SwiftCleanAudit \
  -ExportReport=Saved/Audit.json \
  -Folders=/Game/Props,/Game/Environment \
  -BuildReachability \
  -FailOnOrphans
```

| 参数 | 含义 |
|---|---|
| `-ExportReport=<path>` | 写入 JSON 报告（缺失时自动添加 `.json`） |
| `-Folders=/Game/A,/Game/B` | 范围；省略表示整个 `/Game` |
| `-BuildReachability` | 使用打包地图/始终 Cook 根目录作为可达性根 |
| `-FixRedirectors` | 审计前修复并移除重定向器 |
| `-FailOnOrphans` | 发现孤立资产时退出码为 `2` |

退出码：`0` 成功，`1` Asset Registry 不可用，`2` 在 `-FailOnOrphans` 下发现孤立资产。

JSON 包含 `summary`（`orphanCount`、`orphanBytes`、`longPathCount`、
`redirectorCount`）、`orphans`（包、类、磁盘字节数、路径长度）和
`pathIssues`（长路径和重定向器）。可将其用作 Jenkins/GitHub Actions/TeamCity 的
门禁，或作为构建产物。

## 创建的文件

| 路径 | 用途 |
|---|---|
| `Saved/SwiftCleanTrash/TrashManifest.json` | 回收站条目及截止期限 |
| `Saved/SwiftCleanTrash/TrashManifest.json.bak` | 清单备份 |
| `Saved/SwiftCleanTrash/TrashJournal.wal` | 当前批次的预写日志（成功后移除） |
| `Saved/SwiftCleanTrash/<EntryId>/` | 复制的资产文件 |
| `Saved/SwiftCleanReports/` | 导出的 Markdown/CSV 报告 |
| `Saved/Audit.json` | 示例 CI JSON 报告（路径由 `-ExportReport` 决定） |
| `Config/DefaultSwiftClean.ini` | 共享的忽略文件夹及其类型 |

Swift Clean 仅在还原时在 `Content/` 中创建文件；已删除的包由
`ObjectTools::DeleteAssets` 从 `Content/` 中移除。

---

## 故障排查

### “Deletion failed”或资产仍显示在列表中

- 资产可能已在某个编辑器中打开，或被已加载的地图引用。
- 将鼠标悬停在警告图标上可查看活跃引用者的名称。
- 关闭引用该资产的资产后重试。
- 检查 Output Log 中的阻止原因。

### 资产被“referenced by X outside selection”阻止

同时选中引用它的资产。Swift Clean 只会删除闭合集合。

### 扫描找不到任何内容

- 检查扫描范围：**Entire Content** 或文件夹文本框。
- 清空搜索框和类型筛选器。
- 确保打开项目后 Asset Registry 已完成加载。
- Ignored Folders 下的资产按设计会被跳过。

### 菜单中不显示 Swift Clean

- 在 **Edit > Plugins** 中启用 **Swift Clean** 并重启编辑器。
- 确认项目使用 UE 5.5、5.7 或 5.8，且插件已针对该引擎版本安装。
- 检查 Output Log 中启动期间的 `LogSwiftClean` 错误。

### 磁盘已满或回收站复制失败

- Swift Clean 需要在 `Saved/` 所在驱动器上有批量大小加上 500 MB 的余量。
- 释放空间或将项目移到更大的驱动器。
- 回收站位于 `Saved/SwiftCleanTrash/`；删除 `Saved/` 会将其删除。

### 还原失败

还原对话框会说明确切原因：回收站文件缺失、目标位置在 `Content` 之外、被其他
用户签出、目标已存在、复制失败，或清单更新失败。请阅读原因，修正条件后重试。

### 源码管理未连接

- 在 **Project Settings > Source Control** 中启用提供方。
- 更改提供方后重启编辑器。
- Swift Clean 不会提交；请在你自己的客户端中检查并提交。

### 文件为只读

- 在源码管理客户端中签出文件，或清除只读标志。
- Swift Clean 会清除即将删除文件的只读属性，但被其他用户锁定的签出仍会阻止
  批量操作。

### 扫描显示 World Partition 外部 Actor

`__ExternalActors__` 和 `__ExternalObjects__` 包按设计会被跳过。如果它们出现，
请重新扫描该文件夹并确认插件已启用。

### 如何查看完整日志

打开 **Window > Output Log** 并按 `LogSwiftClean` 筛选。被阻止和失败的条目会
包含包路径和确切原因。

## 从源码构建

将 `<UE_5.x>` 和 `<YourProject>` 替换为你的本地路径。

```powershell
& "<UE_5.x>/Engine/Build/BatchFiles/Build.bat" `
  <YourProject>Editor Win64 Development `
  -Project="<YourProject>/<YourProject>.uproject" `
  -WaitMutex -NoHotReloadFromIDE -NoUBA -NoUBALocal
```

自动化测试：

```powershell
UnrealEditor-Cmd.exe "<YourProject>/<YourProject>.uproject" `
  -ExecCmds="Automation RunTests SwiftClean; Quit" `
  -unattended -nopause -nosplash -nullrhi -log
```

## 支持

请使用 Fab 产品页面报告问题并提问。请附上 Unreal Engine 版本、确切的对话框或
警告文本，以及相关的 Output Log 行。

## 许可证

Swift Clean 以 **Fab Standard License** 分发。请参见插件中的 `LICENSE.txt`
以及 <https://www.fab.com/legal> 上的完整条款。

## 隐私

Swift Clean 不收集遥测数据，也不会自行发起网络请求。它在编辑器中本地运行。
源码管理操作由引擎的提供方针对你项目中配置的服务器执行。

## 更新日志

### 1.0

- 首次发布。
- 孤立资产扫描器、Build Reachability、重复项查找器、长路径和重定向器审计。
- 可恢复的 30 天回收站，支持多选还原和永久删除。
- 对话框、警告提示和状态徽标中显示确切的阻止/失败原因。
- 团队 Ignored Folders、Markdown/CSV 报告和 `SwiftCleanAudit` commandlet。
- 已在 Windows 上使用 Unreal Engine 5.5、5.7 和 5.8 测试。

## 限制

- 仅限编辑器；不会打包进发行版本。
- 已在 Windows 编辑器上使用 UE 5.5、5.7 和 5.8 测试。UE 5.6 和 Linux/macOS
  未测试。
- 扫描器偏保守：被所选范围之外任何内容引用的资产都会被阻止。
- 动态加载、Asset Manager 标签和 Game Features 对扫描不可见；
  参见 [扫描看不到的内容](#扫描看不到的内容)。
- 实时引用者检查仅对较小的选择执行。
- 贴图优化不属于 Swift Clean 的功能。
- 30 天回收站保留期在 1.0 中固定，不可配置。
- 1.0 未发布性能基准；扫描时间取决于 Asset Registry、磁盘速度和项目大小。
- 重复项合并会替换活跃引用并将副本移入回收站；提交前请检查结果。
- Build Reachability 依赖 Project Settings > Packaging 中配置的地图和始终 Cook 目录。
- 长路径只会被报告，不会被重命名；请手动缩短文件夹/资产名称。
- 忽略文件夹的 Type 只是列表的标签/辅助信息；它不会改变扫描器保护的内容。
- 类型分类器按类统计资产；混合文件夹可能被标记为最常见的分类，而不是列出所有分类。
- 在复制资产与追加其日志条目之间发生崩溃，可能会在
  `Saved/SwiftCleanTrash/` 下留下未被引用的文件；资产仍在 `Content/` 中，且没有
  任何内容被删除。
