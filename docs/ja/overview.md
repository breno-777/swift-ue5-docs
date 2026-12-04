Swift は **Unreal Engine 5.5-5.8** 向けのエディタ専用プラグイン群です。SwiftClean はさらに **5.7** と **5.8** でも検証済みです。各プラグインは、共有プロジェクト `SwiftDev` の中にある単一の再利用可能な課題を解決します。プラグインは `SwiftDev/Plugins/Swift<Name>` に置かれ、**Swift Suite** ハブを共有します。

## プラグイン

| プラグイン | 役割 | 状態 |
| --- | --- | --- |
| [Swift Clean](/docs/swift/swiftclean) | 孤立アセットのスキャン、復元可能なゴミ箱、重複検出、パス監査 | 利用可能 |
| [Swift Pack](/docs/swift/swiftpack) | アセットとクックの最適化 | 利用可能 |
| [Swift Perf](/docs/swift/swiftperf) | Lumen/VSM、Nanite、マテリアル、アイドル Tick、コリジョンのリアルタイムシーンプロファイラー | 利用可能 |
| [Swift Merge](/docs/swift/swiftmerge) | 非破壊メッシュ・マテリアルベイク、BC5/ORM 較正、HISM/Nanite ルーター、ランタイム用モジュラースケルタル統合（`Runtime + Editor`） | 利用可能 |
| [Swift Scheme](/docs/swift/swiftscheme) | ベクタープレビュー、挿入/置換、ドラッグ＆ドロップ付きの再利用可能なノードスキーム | 利用可能 |
| Swift Data | DataAsset とテーブルの一括編集 | 予定 |
| Swift Lock | ビューポートのソース管理オーバーレイ | 予定 |

## Swift Suite

ハブは **Window > Swift Clean**、**Window > Swift Pack**、**Window > Swift Perf**、または **Window > Swift Merge** から開き、公式プラグインごとに固定のスロットを表示します。

1. **Swift Clean** — プロジェクトとアセットのクリーナー。
2. **Swift Pack** — アセットとクックのオプティマイザー。
3. **Swift Perf** — シーンと Lumen のプロファイラー。
4. **Swift Merge** — 非破壊メッシュ＆マテリアルベイカー。
5. **Swift Data** — DataAsset とテーブルの一括エディタ。
6. **Swift Lock** — ビューポートのソース管理オーバーレイ。
7. **Swift Scheme** - ノードスキームライブラリ。

インストール済みのプラグインは選択できます。未インストールのプラグインも表示されたままで、ロックアイコンとツールチップ付きのグレー表示になります。機能が登録または登録解除されると、ハブが更新されます。

## 要件

- Unreal Engine 5.5-5.8（SwiftClean: 5.5、5.7、5.8、Swift Scheme: 5.6、5.7、5.8）
- Windows エディタ
- UE C++ ツールチェーンを含む Visual Studio 2022
- ソース管理は任意。SVN、Perforce、Git はエンジンのプロバイダ API 経由で使用します

## ビルド

```powershell
& "E:\Softwares\Engines\UE5\UE_5.5\Engine\Build\BatchFiles\Build.bat" `
  SwiftDevEditor Win64 Development `
  -Project="F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -WaitMutex -NoHotReloadFromIDE -NoUBA -NoUBALocal
```

## テスト

エディタを開き、Session Frontend で `SwiftClean.*` または `SwiftPack.*` を実行するか、ヘッドレスで実行します。SwiftPack の場合は、以下のコマンドの `SwiftClean` を `SwiftPack` に置き換えてください。

```powershell
UnrealEditor-Cmd.exe "F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -ExecCmds="Automation RunTests SwiftClean; Quit" `
  -unattended -nopause -nosplash -nullrhi -log
```

## 規約

- プロジェクトのコード、コメント、ログ、UI は英語です。
- プラグインはエディタ専用で、`SwiftDev/Plugins/Swift<Name>` に置かれます。
- ゴミ箱のデータは `Content/` の外、`SwiftDev/Saved/SwiftCleanTrash/` に保持されます。
- 新しいプラグインのテスト用コンテンツは `SwiftDev/Content/Test/<Plugin>/` に置かれます。

## リポジトリ

ドキュメント、Issue、リリース: [github.com/breno-777/swift-ue5-docs](https://github.com/breno-777/swift-ue5-docs)。
