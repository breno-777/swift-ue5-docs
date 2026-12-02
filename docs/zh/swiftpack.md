# Swift Pack

**版本 1.0** · **许可证：** Fab Standard License（参见 `LICENSE.txt`）

> **首次优化之前：** 请备份项目，或确保项目已纳入源码管理。Swift Pack 会备份它
> 更改的每个资产并记录还原条目，但源码管理仍是首要的安全网。

Swift Pack 是一款面向 Unreal Engine 5.5 的**仅限编辑器**插件，用于审计资产的
大小、VRAM 和 Cook 占用，并应用可逆的逐资产优化。扫描是只读的；只有当你选择资产
并按下 **Apply Selected** 时才会应用更改。

- 插件类型：Editor
- 模块：`SwiftPack`
- UI：Swift Suite 中心面板 > Swift Pack
- 数据：`Saved/SwiftPackChanges.json`、`Saved/SwiftPackBackups/`、
  `Saved/SwiftPackSnapshots/`、`Saved/SwiftPackReports/`

---

## 环境要求

- Unreal Engine 5.5
- Windows 编辑器（该插件仅限编辑器）
- 用于动画压缩的 ACL Plugin 已启用
- 源码管理为可选项。经过验证的提供方是 SVN 和 Perforce；
  签出、备份和还原均使用引擎的源码管理 API。

## 安装

### 从 Fab 安装

1. 在 Fab 获取 Swift Pack 并添加到你的库中。
2. 通过 Epic Games Launcher 为 Unreal Engine 5.5 安装，或在编辑器内通过 Fab
   插件将其添加到项目。
3. 打开项目，在 **Edit > Plugins** 中启用 **Swift Pack**。
4. 重启编辑器。

### 从源码安装

1. 将 `SwiftPack` 文件夹复制到 `<YourProject>/Plugins/`。
2. 在 **Edit > Plugins** 中启用 **Swift Pack**，然后重启编辑器。
3. 如果编辑器提示需要编译插件，请构建编辑器目标。

## 快速上手

1. 备份项目或提交一次。
2. 打开 **Window > Swift Pack**（或 Swift Suite 中心面板中的 **Swift Pack**
   标签页）。
3. 首轮检查时保持勾选 **Entire Content**，或输入文件夹，例如
   `/Game/Environment, /Game/UI`。
4. 点击 **Scan**。扫描会读取 Asset Registry 标签和磁盘大小；它不会加载或修改
   资产。
5. 选中一行并查看右侧的预览。
6. 使用 **Analyze Textures** 或 **Analyze Animations** 获取按需数据。
7. 选择要处理的资产并点击 **Apply Selected**。确认更改。
8. 在 **Changes** 中检查结果，必要时使用 **Restore Last**。
9. 在你的源码管理客户端中检查并提交更改。

## 工作区

窗口遵循 Swift Suite 布局：

- **Header：** `SWIFT PACK` 品牌标识、副标题，以及 **Changes**、**Build
  Simulator** 和 **Filter** 操作。
- **KPI 卡片（左侧列）：** Assets、Disk scanned、VRAM analyzed、Source
  candidates 和 Needs review。
- **表格（左侧列）：** 已扫描的资产。
- **预览（右侧列）：** 可滚动的面板，包含 **Asset**、
  **Details**、**Risk & Plan** 和 **Flags** 区块。
- **页脚：** 左侧为扫描状态，右侧为扫描耗时。

## 扫描

- 扫描是**只读的**。它使用 Asset Registry 和文件大小，不会让 UObject 保持加载。
- **Entire Content** 会扫描整个项目；关闭它可扫描以逗号分隔的文件夹列表。
- 扫描运行期间可使用 **Cancel**，或关闭标签页。
- **Filter** 菜单会将表格限制为 All、Textures、Meshes、Audio 或 Animations。
- 搜索框接受以空格分隔的标记；在标记前加 `-` 可将其排除。

## 表格列

| 列 | 含义 |
|---|---|
| 名称 | 资产名称 |
| 类型 | Texture、Static Mesh、Audio 或 Animation |
| 角色 | 优化规则使用的贴图或音频角色 |
| 标记 | 特定类型的警告，例如 `NeverStream`、`No mips` 或 `>30 FPS` |
| 磁盘 | 包及其附属文件在磁盘上的大小 |
| VRAM | 分析得到的贴图显存（若可用） |
| 风险 | `Safe`、`Review` 或 `Blocked` |
| 方案 | 针对该资产的建议操作 |

### 风险等级

- **Safe** — 建议的更改较为保守，且未发现阻止条件。
- **Review** — 资产可以更改，但请先检查原因；例如过大的贴图、不寻常的角色
  或某个依赖项。
- **Blocked** — 不允许更改，例如文件已被其他用户签出、资产处于未保存状态，
  或格式不受支持。

**Risk & Plan** 预览区块会显示确切原因和建议。

## 贴图

**Analyze Textures** 会加载最多 200 张最大的贴图以读取真实数据。扫描本身只读取标签。

贴图详情包括：

- 分辨率、Mip 和虚拟贴图状态；
- 源格式、源压缩和源数据载荷；
- sRGB、压缩设置、RDO 和贴图组；
- `MaxTextureSize` 和建议的上限；
- 上限应用前后的 VRAM 和估算 Cook 大小；
- `NeverStream` 和流送警报。

操作：

- **Apply Selected** 对已分析的贴图应用建议的上限和安全压缩更改。它会签出、
  备份、修改并保存每个资产；不会提交任何内容。
- **Fix Streaming** 会清除 `NeverStream`，并为存在流送警报的所选已分析贴图设置
  建议的贴图组。
- **Pack Channels** 将 2–3 张选中的灰度贴图打包为一张线性的 `TC_Masks` 贴图。
  选择 R、G、B 来源和输出路径。
- **Restore Last** 从上一批次还原原始文件。

**Source candidates** 统计源数据未压缩、或分析后源数据属于压缩候选的贴图数量。

## 静态网格体

扫描会报告 Nanite 状态、三角形数量、LOD 数量和估算 Cook 大小。**Apply Selected**
会为符合条件的非 Nanite、单一来源网格体生成 LOD。没有有效 LOD 方案的资产
会保持为 **Review** 或 **Blocked**。

## 音频

扫描会报告音频角色、编解码器、质量、采样率、声道数和时长。**Apply Selected**
会为所选角色应用安全的质量/采样率配置。音乐和环境音效永远不会被自动更改。

## 动画

对选中的 AnimSequence 使用 **Analyze Animations**，可读取帧率、帧数、时长、
压缩和 ACL 状态。**Apply Selected** 会为符合条件的动画分配 ACL 骨骼压缩预设。
帧率高于 30 FPS 的动画会被标记为需要检查。

## 应用、还原与更改

- **Apply Selected** 只处理可以安全应用的资产。每个资产都会被签出、备份、
  修改并保存。
- **Restore Last** 从最近的更改记录中还原原始包文件。
- **Changes** 打开完整历史。选择一个条目进行检查，然后单独还原它。

Swift Pack 从不提交。请在你的常规源码管理客户端中检查产生的更改。

## Build Simulator

从页眉打开 **Build Simulator**。它会汇总当前扫描：

- 总磁盘大小、已分析的 VRAM、Cook 估算和潜在节省；
- 按分类和文件夹的明细；
- 占用最大的资产。

**Export MD + CSV** 会将报告写入 `Saved/SwiftPackReports/`。
**Save Snapshot** 会将 JSON 快照写入 `Saved/SwiftPackSnapshots/`。
**Compare Snapshot** 会加载较早的快照，并显示每个文件夹的磁盘和 Cook 差异。

## 创建的文件

| 路径 | 用途 |
|---|---|
| `Saved/SwiftPackChanges.json` | 更改历史和还原记录 |
| `Saved/SwiftPackChanges.json.bak` | 清单备份 |
| `Saved/SwiftPackBackups/<id>/` | 更改前复制的原始文件 |
| `Saved/SwiftPackSnapshots/` | Build Simulator 快照 |
| `Saved/SwiftPackReports/` | 导出的 Markdown/CSV 报告 |

## 命令行（CI）

审计可通过 `SwiftPackAudit` commandlet 无界面运行：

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

| 参数 | 含义 |
|---|---|
| `-ExportReport=<path>` | JSON 报告路径；默认为 `Saved/SwiftPackReports/SwiftPackAudit.json` |
| `-Folders=/Game/A,/Game/B` | 扫描范围；省略表示全部内容 |
| `-EntireContent` | 强制扫描全部内容 |
| `-AnalyzeTextures` | 加载贴图数据以进行流送检查 |
| `-AnalyzeAnimations` | 加载动画数据以进行帧率检查 |
| `-FailOnBlocked` | 存在被阻止的资产时退出码为 `2` |
| `-FailOnReview` | 存在需检查的资产时退出码为 `2` |
| `-FailOnStreaming` | 存在流送问题时退出码为 `2` |
| `-FailOnHighFps` | 存在高于 30 FPS 的动画时退出码为 `2` |

退出码：`0` 成功，`1` 报告写入失败，`2` 策略检查失败。

## 源码管理行为

Swift Pack 在需要时通过当前提供方签出文件，阻止已被其他用户签出的文件，备份
原始包文件，并将新文件标记为添加。它从不提交。提交前请检查更改。

经过验证的提供方是 SVN 和 Perforce。其他引擎提供方可能通过相同 API 工作，
但未经过同等深度的验证。

## 故障排查

### 菜单中不显示插件

- 在 **Edit > Plugins** 中启用 **Swift Pack** 并重启编辑器。
- 确认项目使用 UE 5.5，且插件已针对该引擎版本安装。
- 检查 Output Log 中启动期间的 `LogSwiftPack` 错误。

### 扫描找不到任何内容

- 检查扫描范围：**Entire Content** 或文件夹列表。
- 清空搜索框和 Type 筛选器。
- 等待打开项目后 Asset Registry 完成加载。

### Apply Selected 处于禁用状态

资产可能尚未分析、被阻止、已被其他用户签出、处于未保存状态，或不符合所选优化
的条件。请阅读 **Risk & Plan** 区块。

### 应用或还原失败

阅读错误对话框或 Output Log（`LogSwiftPack`）。如果备份目录缺失、文件已被
其他用户签出，或包无法重新加载，还原可能会失败。修正条件后重试。

### 源码管理未连接

在 **Project Settings > Source Control** 中启用提供方并重启编辑器。
Swift Pack 不会提交。

### 磁盘已满

备份和报告写入 `Saved/` 下。在应用大批量更改前，请先释放该驱动器的空间。

### 如何查看完整日志

打开 **Window > Output Log** 并按 `LogSwiftPack` 筛选。

## 限制

- 已在 Windows 编辑器上使用 Unreal Engine 5.5 测试。
- 每次运行的贴图分析最多处理 200 张最大的贴图。
- 音乐和环境音效永远不会被自动更改。
- 网格体 LOD 生成仅适用于符合条件的非 Nanite、单一来源网格体。
- Cook 和 VRAM 数值是估算值，并非最终打包大小。
- Swift Pack 从不提交；请在源码管理中检查更改。

## 许可证

Swift Pack 以 **Fab Standard License** 分发。请参见插件中的 `LICENSE.txt`
以及 <https://www.fab.com/legal> 上的完整条款。

## 隐私

Swift Pack 不收集遥测数据，也不会自行发起网络请求。它在编辑器中本地运行。
源码管理操作由引擎的提供方针对你项目中配置的服务器执行。

## 支持

请使用 Fab 产品页面报告问题并提问。请附上 Unreal Engine 版本、资产类型、确切的
对话框文本，以及相关的 `LogSwiftPack` 行。

## 更新日志

### 1.0

- 首次发布。
- 对贴图、静态网格体、音频和动画的只读扫描。
- 贴图分析、安全的逐资产应用、流送修复和通道打包。
- 网格体 LOD 生成、音频配置文件和动画 ACL 压缩。
- 更改历史、备份和逐条目还原。
- 带报告和快照的 Build Simulator。
- `SwiftPackAudit` CI commandlet。
