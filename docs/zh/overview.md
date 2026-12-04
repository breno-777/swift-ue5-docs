Swift 是一系列专为 **Unreal Engine 5.5-5.8** 打造的仅限编辑器的插件，其中 SwiftClean 还通过了 **5.7** 和 **5.8** 的验证。每个插件都解决共享 `SwiftDev` 项目中的某一个可复用问题。插件位于 `SwiftDev/Plugins/Swift<Name>` 下，并共用 **Swift Suite** 中心面板。

## 插件

| 插件 | 作用 | 状态 |
| --- | --- | --- |
| [Swift Clean](/docs/swift/swiftclean) | 孤立资产扫描、可恢复回收站、重复项查找与路径审计 | 可用 |
| [Swift Pack](/docs/swift/swiftpack) | 资产与 Cook 优化器 | 可用 |
| [Swift Perf](/docs/swift/swiftperf) | 实时场景分析器：Lumen/VSM、Nanite、材质、空闲 Tick 与碰撞 | 可用 |
| [Swift Merge](/docs/swift/swiftmerge) | 非破坏性网格与材质烘焙、BC5/ORM 校准、HISM/Nanite 路由与运行时模块化骨骼组装（`Runtime + Editor`） | 可用 |
| [Swift Scheme](/docs/swift/swiftscheme) | 可复用节点方案，带矢量预览、插入/替换和拖放 | 可用 |
| Swift Data | 批量 DataAsset 与表格编辑器 | 计划中 |
| Swift Lock | 视口源码管理叠加层 | 计划中 |

## Swift Suite

该中心面板可通过 **Window > Swift Clean**、**Window > Swift Pack**、**Window > Swift Perf** 或 **Window > Swift Merge** 打开，并为每个官方插件预留一个固定槽位：

1. **Swift Clean** — 项目与资产清理器。
2. **Swift Pack** — 资产与 Cook 优化器。
3. **Swift Perf** — 场景与 Lumen 分析器。
4. **Swift Merge** — 非破坏性网格与材质烘焙器。
5. **Swift Data** — 批量 DataAsset 与表格编辑器。
6. **Swift Lock** — 视口源码管理叠加层。
7. **Swift Scheme** - 节点方案库。

已安装的插件可以选中。未安装的插件仍然可见，但呈灰色并带有一个锁图标和提示信息。当有功能被注册或注销时，中心面板会刷新。

## 环境要求

- Unreal Engine 5.5-5.8（SwiftClean：5.5、5.7、5.8；Swift Scheme：5.6、5.7、5.8）
- Windows 编辑器
- 带有 UE C++ 工具链的 Visual Studio 2022
- 源码管理为可选项；SVN、Perforce 和 Git 均通过引擎的提供方 API 使用

## 构建

```powershell
& "E:\Softwares\Engines\UE5\UE_5.5\Engine\Build\BatchFiles\Build.bat" `
  SwiftDevEditor Win64 Development `
  -Project="F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -WaitMutex -NoHotReloadFromIDE -NoUBA -NoUBALocal
```

## 测试

打开编辑器，在 Session Frontend 中运行 `SwiftClean.*` 或 `SwiftPack.*`，也可以无界面运行。对于 SwiftPack，请将下面命令中的 `SwiftClean` 替换为 `SwiftPack`：

```powershell
UnrealEditor-Cmd.exe "F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -ExecCmds="Automation RunTests SwiftClean; Quit" `
  -unattended -nopause -nosplash -nullrhi -log
```

## 约定

- 项目代码、注释、日志和 UI 均使用英文。
- 插件均为仅限编辑器，位于 `SwiftDev/Plugins/Swift<Name>`。
- 回收站数据保存在 `Content/` 之外，即 `SwiftDev/Saved/SwiftCleanTrash/`。
- 新插件的测试内容放在 `SwiftDev/Content/Test/<Plugin>/` 下。

## 代码仓库

文档、问题追踪与发行版本：[github.com/breno-777/swift-ue5-docs](https://github.com/breno-777/swift-ue5-docs)。
