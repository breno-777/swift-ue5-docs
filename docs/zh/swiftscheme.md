# Swift Scheme

**版本 1.0** - **许可证：** Fab Standard License（见 `LICENSE.txt`）

> **保存那些你反复搭建的节点。** Swift Scheme 可以把任意图表选区保存为可复用、可版本化的 scheme，在插入前预览，并通过一次点击或一次拖拽放回图表。

Swift Scheme 是面向 **Unreal Engine 5.6、5.7 和 5.8**（Windows）的**编辑器专用**插件。它把节点选区保存为带元数据和矢量预览的 T3D payload，并通过引擎自身的导入路径把节点插入 Blueprint 图表。

- 插件类型：Editor
- 加载阶段：`Default`
- 模块：`SwiftScheme`
- UI：Swift Suite hub（`SortOrder = 7`）+ `Window > Swift Scheme` + `Window > Graph Editor > Swift Scheme Palette` + 节点/引脚右键菜单 + Blueprint 动作菜单
- 数据：`Saved/SwiftScheme/Library/`（个人）和可配置的团队 `.swiftscheme` ZIP 容器目录

---

## 要求

- Unreal Engine **5.6**、**5.7** 或 **5.8**（Windows 编辑器）。
- 仅编辑器使用：不会打包进 Shipping。
- 源码管理可选，Lotes 1-3 不依赖它。

## 安装

### 从 Fab 安装

1. 在 Fab 获取 Swift Scheme 并加入库。
2. 为你的引擎版本安装，或在编辑器内通过 Fab 插件添加到项目。
3. 打开项目，在 **Edit > Plugins** 中启用 **Swift Scheme**。
4. 重启编辑器。

### 从源码安装

1. 把 `SwiftScheme` 文件夹复制到 `<你的项目>/Plugins/`。
2. 在 **Edit > Plugins** 中启用 **Swift Scheme** 并重启编辑器。
3. 如提示，编译编辑器 target。

## 打开 Swift Scheme

- **Window > Swift Scheme** 打开完整库。
- **Window > Graph Editor > Swift Scheme Palette** 打开紧凑的搜索与拖拽面板。
- 右键节点或引脚，打开 **Swift Scheme**。
- 在 Blueprint 图表中打开 **Actions for this Blueprint**，在 **Swift Scheme** 下可以看到每个已保存 scheme 的条目。

## 快速开始

1. 在 Blueprint 图表中选择要复用的节点。
2. 右键 > **Swift Scheme > Save Selected Nodes as Scheme...**。
3. 填写名称、描述、标签和作者；选择 **Personal** 或 **Team**。
4. 用以下任一方式插入：
   - 在库中选择后点击 **Insert into Active Blueprint**。
   - 右键节点或引脚 > **Swift Scheme > Insert Scheme**。
   - 从库或面板把一行拖进图表。
   - 从 **Actions for this Blueprint > Swift Scheme** 选择。
5. 修改元数据：选择 scheme 后点击 **Edit...**。ID 和 payload 保持不变。
6. 重写已有 scheme：选择新节点，使用 **Swift Scheme > Replace Existing Scheme...**。名称、描述、标签和作者会保留。

## 库面板

采用 70/30 布局：左侧 scheme 列表，右侧预览和元数据。

- **KPI：** 条目总数、团队条目、变量数、最后捕获日期。
- **筛选：** 个人/团队、图表类型、仅含变量。
- **搜索：** 名称、描述、标签和来源资产。
- **操作：** 捕获、插入、导入、导出、刷新、编辑、删除。
- **预览：** 节点、注释、引脚、连线、标题和颜色，使用 Unreal 自身的图表画刷绘制。

在 Lote 4 之前，团队容器在 UI 中为只读。Source Control 预检和团队发布计划在该 Lote 完成。

## 面板

**Window > Graph Editor > Swift Scheme Palette** 打开一个只有搜索框的小列表，适合停靠在图表旁边：

- 输入文字按名称、描述、标签或来源资产过滤。
- 把任意一行拖到打开的图表面板，在落点插入。
- 行 tooltip 显示完整描述和图表类型。
- 保存、导入、编辑或删除后列表自动刷新。

拖拽时鼠标旁会跟随一张浮动卡片，显示 scheme 名称和图表类型。

## 插入行为

插入不只是粘贴文本：

- 预检会在任何修改前阻止 PIE、只读图表、无效 payload 和不兼容 schema。
- 在 T3D 导入前合成变量。
- 导入的节点获得唯一 GUID。
- 删除重复事件；已启用的现有事件会保留。
- 只有匹配唯一且目标输入为空时才自动连接边界引脚。
- 整个操作是一个 undo 事务。
- 只有 Blueprint 图表支持直接插入。Material、Animation、Niagara、Sound Cue、Behavior Tree、PCG 和（5.8+）State Tree 图表使用 **Copy T3D Payload** 加编辑器自带的粘贴命令。

## 存储与容器

个人 scheme 是 `Saved/SwiftScheme/Library/<guid>/` 下的文件夹，包含：

- `entry.json` - 元数据、变量、校验和与摘要。
- `payload.t3d` - 捕获的图表文本。
- `preview.json` - 节点矩形、标题、颜色、引脚和连线。

团队 scheme 是 `.swiftscheme` ZIP，根目录必须恰好包含这三个文件。容器会拒绝路径穿越、重复条目、超过三个条目和超过 8 MB 的文件。

团队目录在 **Project Settings > Plugins > Swift Scheme** 中配置，可以是项目相对路径或绝对路径。

## 预览

预览是**示意性的**，不是实时图表渲染。它在捕获时构建一次，绘制时不访问 UObject：

- 节点主体、标题色、光泽和引脚插槽使用 Unreal 自身的图表画刷。
- 字体会随预览缩放。
- 连线有深色底描边和彩色核心。
- 包含注释、标题和细微的图表网格。

当引擎尚未测量节点时，节点尺寸和引脚行位置是近似值。

## 限制

- 空白画布右键无法被引擎扩展。请使用 Blueprint 动作菜单、节点/引脚菜单、库面板、Palette 或拖拽。
- 直接插入仅限 Blueprint。其他图表类型使用上述剪贴板路径。
- Source Control 预检和团队发布尚未接入（Lote 4）。
- 预览绘制预算只是手动验证目标，不是 CI 门槛。

| Engine | Fab source package |
| --- | --- |
| 5.6 | `SwiftScheme_1.0.0_UE5.6_Fab.zip` |
| 5.7 | `SwiftScheme_1.0.0_UE5.7_Fab.zip` |
| 5.8 | `SwiftScheme_1.0.0_UE5.8_Fab.zip` |

## 支持的引擎与打包

- 源码构建和 `RunUAT BuildPlugin -StrictIncludes -Rocket` 在 UE **5.5**、**5.6**、**5.7** 和 **5.8** 上通过。
- Fab 源码包面向最近三个版本：**5.6**、**5.7** 和 **5.8**，每个包使用对应的 `EngineVersion`。
- 每个 ZIP 包含 `Source/`、`Config/FilterPlugin.ini`、`Resources/`、`Docs/`、`README.md`、`CHANGELOG.md`、`LICENSE.txt` 和 `SwiftScheme.uplugin`。
- 不包含 `Binaries`、`Intermediate` 或 `Saved` 文件夹。

## 支持

- 文档与 issues：[github.com/breno-777/swift-ue5-docs](https://github.com/breno-777/swift-ue5-docs)
- Fab 卖家页面：[fab.com/sellers/Breno Amarante](https://www.fab.com/sellers/Breno%20Amarante)
- 发布者：[amarante.dev](https://www.amarante.dev/)
