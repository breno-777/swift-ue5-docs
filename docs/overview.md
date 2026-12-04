Swift is a family of editor-only plugins for **Unreal Engine 5.5-5.8**, with SwiftClean also validated on **5.7** and **5.8**. Each plugin solves a single, reusable problem inside the shared `SwiftDev` project. Plugins live under `SwiftDev/Plugins/Swift<Name>` and share the **Swift Suite** hub.

## Plugins

| Plugin | Role | Status |
| --- | --- | --- |
| [Swift Clean](/docs/swift/swiftclean) | Orphan asset scanner, recoverable trash, duplicate finder and path audit | Available |
| [Swift Pack](/docs/swift/swiftpack) | Asset and cook optimizer | Available |
| [Swift Perf](/docs/swift/swiftperf) | Live scene profiler for Lumen/VSM, Nanite, materials, idle Tick and collision | Available |
| [Swift Merge](/docs/swift/swiftmerge) | Non-destructive mesh & material baker, BC5/ORM calibration, HISM/Nanite router and runtime modular skeletal assembler (`Runtime + Editor`) | Available |
| [Swift Scheme](/docs/swift/swiftscheme) | Reusable node schemes with vector preview, insert/replace and drag-and-drop | Available |
| Swift Data | Bulk DataAsset and table editor | Planned |
| Swift Lock | Viewport source control overlay | Planned |

## Swift Suite

The hub opens from **Window > Swift Clean**, **Window > Swift Pack**, **Window > Swift Perf**, or **Window > Swift Merge** and exposes one fixed slot per official plugin:

1. **Swift Clean** — Project & Asset Cleaner.
2. **Swift Pack** — Asset & Cook Optimizer.
3. **Swift Perf** — Scene & Lumen Profiler.
4. **Swift Merge** — Non-Destructive Mesh & Material Baker.
5. **Swift Data** — Bulk DataAsset & Table Editor.
6. **Swift Lock** — Viewport Source Control Overlay.
7. **Swift Scheme** - Node Scheme Library.

Installed plugins are selectable. Missing plugins stay visible, greyed out, with a lock icon and a tooltip. The hub refreshes when a feature is registered or unregistered.

## Requirements

- Unreal Engine 5.5-5.8 (SwiftClean: 5.5, 5.7 and 5.8; Swift Scheme: 5.6, 5.7 and 5.8)
- Windows editor
- Visual Studio 2022 with the UE C++ toolchain
- Source control is optional; SVN, Perforce and Git are used through the engine provider API

## Build

```powershell
& "E:\Softwares\Engines\UE5\UE_5.5\Engine\Build\BatchFiles\Build.bat" `
  SwiftDevEditor Win64 Development `
  -Project="F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -WaitMutex -NoHotReloadFromIDE -NoUBA -NoUBALocal
```

## Tests

Open the editor and run `SwiftClean.*` or `SwiftPack.*` in the Session Frontend, or run them headless. For SwiftPack, replace `SwiftClean` with `SwiftPack` in the command below:

```powershell
UnrealEditor-Cmd.exe "F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -ExecCmds="Automation RunTests SwiftClean; Quit" `
  -unattended -nopause -nosplash -nullrhi -log
```

## Conventions

- Project code, comments, logs and UI are in English.
- Plugins are editor-only and live under `SwiftDev/Plugins/Swift<Name>`.
- Trash data stays outside `Content/`, in `SwiftDev/Saved/SwiftCleanTrash/`.
- New plugin test content goes under `SwiftDev/Content/Test/<Plugin>/`.

## Repository

Documentation, issues and releases: [github.com/breno-777/swift-ue5-docs](https://github.com/breno-777/swift-ue5-docs).
