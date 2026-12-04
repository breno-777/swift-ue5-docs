Swift é uma família de plugins exclusivos do editor para o **Unreal Engine 5.5-5.8**, com o SwiftClean também validado no **5.7** e no **5.8**. Cada plugin resolve um único problema reutilizável dentro do projeto compartilhado `SwiftDev`. Os plugins ficam em `SwiftDev/Plugins/Swift<Name>` e compartilham o hub **Swift Suite**.

## Plugins

| Plugin | Função | Status |
| --- | --- | --- |
| [Swift Clean](/docs/swift/swiftclean) | Scanner de assets órfãos, lixeira recuperável, localizador de duplicatas e auditoria de caminhos | Disponível |
| [Swift Pack](/docs/swift/swiftpack) | Otimizador de assets e de cook | Disponível |
| [Swift Perf](/docs/swift/swiftperf) | Profiler de cena para Lumen/VSM, Nanite, materiais, Tick ocioso e colisão | Disponível |
| [Swift Merge](/docs/swift/swiftmerge) | Baker não-destrutivo de meshes e materiais, calibração BC5/ORM, Scene Router HISM/Nanite e montador modular skeletal em runtime (`Runtime + Editor`) | Disponível |
| [Swift Scheme](/docs/swift/swiftscheme) | Schemes de nós reutilizáveis com preview vetorial, insert/replace e drag-and-drop | Disponível |
| Swift Data | Editor de DataAsset e tabelas em massa | Planejado |
| Swift Lock | Overlay de controle de versão no viewport | Planejado |

## Swift Suite

O hub abre em **Window > Swift Clean**, **Window > Swift Pack**, **Window > Swift Perf** ou **Window > Swift Merge** e expõe um slot fixo por plugin oficial:

1. **Swift Clean** — Limpador de Projetos e Assets.
2. **Swift Pack** — Otimizador de Assets e Cook.
3. **Swift Perf** — Profiler de Cena e Lumen.
4. **Swift Merge** — Baker Não-Destrutivo de Meshes e Materiais.
5. **Swift Data** — Editor de DataAsset e Tabelas em Massa.
6. **Swift Lock** — Overlay de Controle de Versão no Viewport.
7. **Swift Scheme** - Biblioteca de Schemes de Nós.

Plugins instalados podem ser selecionados. Plugins ausentes continuam visíveis, esmaecidos, com um ícone de cadeado e um tooltip. O hub é atualizado quando um recurso é registrado ou cancelado.

## Requisitos

- Unreal Engine 5.5-5.8 (SwiftClean: 5.5, 5.7 e 5.8; Swift Scheme: 5.6, 5.7 e 5.8)
- Editor do Windows
- Visual Studio 2022 com a toolchain C++ da UE
- O controle de versão é opcional; SVN, Perforce e Git são usados pela API de provedores do engine

## Compilação

```powershell
& "E:\Softwares\Engines\UE5\UE_5.5\Engine\Build\BatchFiles\Build.bat" `
  SwiftDevEditor Win64 Development `
  -Project="F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -WaitMutex -NoHotReloadFromIDE -NoUBA -NoUBALocal
```

## Testes

Abra o editor e execute `SwiftClean.*` ou `SwiftPack.*` no Session Frontend, ou execute-os sem interface. Para o SwiftPack, substitua `SwiftClean` por `SwiftPack` no comando abaixo:

```powershell
UnrealEditor-Cmd.exe "F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -ExecCmds="Automation RunTests SwiftClean; Quit" `
  -unattended -nopause -nosplash -nullrhi -log
```

## Convenções

- O código, os comentários, os logs e a UI do projeto estão em inglês.
- Os plugins são exclusivos do editor e ficam em `SwiftDev/Plugins/Swift<Name>`.
- Os dados da lixeira permanecem fora de `Content/`, em `SwiftDev/Saved/SwiftCleanTrash/`.
- O conteúdo de teste de novos plugins fica em `SwiftDev/Content/Test/<Plugin>/`.

## Repositório

Documentação, issues e releases: [github.com/breno-777/swift-ue5-docs](https://github.com/breno-777/swift-ue5-docs).
