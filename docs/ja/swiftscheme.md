# Swift Scheme

**バージョン 1.0** - **ライセンス:** Fab Standard License（`LICENSE.txt` を参照）

> **何度も組み直しているノードを保存。** Swift Scheme はグラフの選択範囲を再利用可能でバージョン管理できる scheme として保存し、挿入前にプレビューし、ワンクリックまたはドラッグでグラフへ戻します。

Swift Scheme は **Unreal Engine 5.6、5.7、5.8**（Windows）向けの**エディタ専用**プラグインです。ノード選択をメタデータとベクタープレビュー付きの T3D payload として保存し、エンジン自身のインポート経路で Blueprint グラフへ挿入します。

- プラグイン種別: Editor
- ロードフェーズ: `Default`
- モジュール: `SwiftScheme`
- UI: Swift Suite ハブ（`SortOrder = 7`）+ `Window > Swift Scheme` + `Window > Graph Editor > Swift Scheme Palette` + ノード/ピンのコンテキストメニュー + Blueprint アクションメニュー
- データ: `Saved/SwiftScheme/Library/`（個人）と設定可能なチーム用 `.swiftscheme` ZIP フォルダ

---

## 要件

- Unreal Engine **5.6**、**5.7**、**5.8**（Windows エディタ）。
- エディタ専用: Shipping ビルドには含まれません。
- ソース管理は任意で、Lotes 1-3 では必須ではありません。

## インストール

### Fab から

1. Fab で Swift Scheme を取得し、ライブラリに追加します。
2. エンジンバージョンに合わせてインストールするか、エディタ内の Fab プラグインからプロジェクトへ追加します。
3. プロジェクトを開き、**Edit > Plugins** で **Swift Scheme** を有効にします。
4. エディタを再起動します。

### ソースから

1. `SwiftScheme` フォルダを `<YourProject>/Plugins/` にコピーします。
2. **Edit > Plugins** で **Swift Scheme** を有効にし、エディタを再起動します。
3. 必要ならエディタ target をビルドします。

## Swift Scheme を開く

- **Window > Swift Scheme** で完全なライブラリを開きます。
- **Window > Graph Editor > Swift Scheme Palette** で検索とドラッグ専用の小さなパレットを開きます。
- ノードまたはピンを右クリックして **Swift Scheme** を開きます。
- Blueprint グラフで **Actions for this Blueprint** を開くと、**Swift Scheme** の下に保存済み scheme ごとの項目があります。

## クイックスタート

1. Blueprint グラフで再利用したいノードを選択します。
2. 右クリック > **Swift Scheme > Save Selected Nodes as Scheme...**。
3. 名前、説明、タグ、作者を入力し、**Personal** または **Team** を選択します。
4. 次のいずれかで挿入します:
   - ライブラリで選択し **Insert into Active Blueprint** をクリック。
   - ノード/ピンを右クリック > **Swift Scheme > Insert Scheme**。
   - ライブラリまたはパレットの行をグラフへドラッグ。
   - **Actions for this Blueprint > Swift Scheme** から選択。
5. メタデータを変更するには scheme を選択して **Edit...**。ID と payload は変わりません。
6. 既存 scheme を書き換えるには、新しいノードを選択して **Swift Scheme > Replace Existing Scheme...**。名前、説明、タグ、作者は保持されます。

## ライブラリタブ

70/30 レイアウトで、左に scheme 一覧、右にプレビューとメタデータを表示します。

- **KPI:** 総数、チーム数、変数数、最終キャプチャ日。
- **フィルタ:** 個人/チーム、グラフ種別、変数ありのみ。
- **検索:** 名前、説明、タグ、ソースアセット。
- **操作:** キャプチャ、挿入、インポート、エクスポート、更新、編集、削除。
- **プレビュー:** ノード、コメント、ピン、ワイヤ、タイトル、色を Unreal のグラフブラシで描画。

Lote 4 まで、チームコンテナは UI 上で読み取り専用です。Source Control プリフライトとチーム公開はその Lote で計画されています。

## パレット

**Window > Graph Editor > Swift Scheme Palette** は検索ボックスと一覧だけの小さなパネルです。グラフの隣にドックして使います:

- 入力して名前、説明、タグ、ソースアセットで絞り込みます。
- 行を開いているグラフパネルへドラッグすると、ドロップ位置に挿入されます。
- 行の tooltip に完全な説明とグラフ種別を表示します。
- 保存、インポート、編集、削除の後に自動更新されます。

ドラッグ中は scheme 名とグラフ種別を表示するフローティングカードがマウスに追従します。

## 挿入の動作

挿入は単なるテキスト貼り付けではありません:

- プリフライトが PIE、読み取り専用グラフ、無効な payload、非互換 schema を変更前にブロックします。
- T3D インポート前に変数を合成します。
- インポートされたノードには一意の GUID が付きます。
- 重複イベントは削除され、有効な既存イベントは保持されます。
- 境界ピンは一致が一意で、接続先入力が空いている場合のみ自動接続されます。
- 操作全体が 1 つの undo トランザクションです。
- 直接挿入は Blueprint のみです。Material、Animation、Niagara、Sound Cue、Behavior Tree、PCG、（5.8+）State Tree は **Copy T3D Payload** とエディタの貼り付けコマンドを使います。

## 保存とコンテナ

個人 scheme は `Saved/SwiftScheme/Library/<guid>/` のフォルダです:

- `entry.json` - メタデータ、変数、チェックサム、要約。
- `payload.t3d` - キャプチャしたグラフテキスト。
- `preview.json` - ノード矩形、タイトル、色、ピン、ワイヤ。

チーム scheme はルートにこの 3 ファイルだけを持つ `.swiftscheme` ZIP です。コンテナはパストラバーサル、重複エントリ、3 件超、8 MB 超を拒否します。

チームフォルダは **Project Settings > Plugins > Swift Scheme** で設定します。プロジェクト相対または絶対パスが使えます。

## プレビュー

プレビューは**模式的**なもので、ライブのグラフ描画ではありません。キャプチャ時に一度構築され、描画時に UObject へアクセスしません:

- ノード本体、タイトル、光沢、ピンソケットは Unreal 自身のグラフブラシを使用。
- フォントはプレビューのズームに合わせて拡大縮小。
- ワイヤは暗い下描きと色付きの芯を持ちます。
- コメント、タイトル、薄いグラフグリッドを含みます。

エンジンがまだ測定していない場合、ノードサイズとピン行は近似値です。

## 制限

- 空キャンバスの右クリックはエンジン側で拡張できません。Blueprint アクションメニュー、ノード/ピンメニュー、ライブラリ、パレット、ドラッグ＆ドロップを使ってください。
- 直接挿入は Blueprint のみです。他のグラフ種別は上記のクリップボード経路を使います。
- Source Control プリフライトとチーム公開は未接続です（Lote 4）。
- プレビュー描画予算は手動検証の目標で、CI ゲートではありません。

## 対応エンジンとパッケージ

- ソースビルドと `RunUAT BuildPlugin -StrictIncludes -Rocket` は UE **5.5**、**5.6**、**5.7**、**5.8** で成功。
- Fab ソースパッケージは最新 3 バージョン **5.6**、**5.7**、**5.8** 用に生成され、それぞれ対応する `EngineVersion` を持ちます。
- 各 ZIP には `Source/`、`Config/FilterPlugin.ini`、`Resources/`、`Docs/`、`README.md`、`CHANGELOG.md`、`LICENSE.txt`、`SwiftScheme.uplugin` が含まれます。
- `Binaries`、`Intermediate`、`Saved` は含まれません。

| Engine | Fab source package |
| --- | --- |
| 5.6 | `SwiftScheme_1.0.0_UE5.6_Fab.zip` |
| 5.7 | `SwiftScheme_1.0.0_UE5.7_Fab.zip` |
| 5.8 | `SwiftScheme_1.0.0_UE5.8_Fab.zip` |

## サポート

- ドキュメントと issues: [github.com/breno-777/swift-ue5-docs](https://github.com/breno-777/swift-ue5-docs)
- Fab 販売者ページ: [fab.com/sellers/Breno Amarante](https://www.fab.com/sellers/Breno%20Amarante)
- 発行元: [amarante.dev](https://www.amarante.dev/)
