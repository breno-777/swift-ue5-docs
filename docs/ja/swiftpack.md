# Swift Pack

**Version 1.0** · **License:** Fab Standard License（`LICENSE.txt` を参照）

> **初めて最適化を行う前に:** プロジェクトをバックアップするか、ソース管理下にあることを確認してください。Swift Pack は変更するすべてのアセットをバックアップし、復元エントリを記録しますが、主要な安全網は依然としてソース管理です。

Swift Pack は Unreal Engine 5.5 向けの**エディタ専用**プラグインで、アセットのサイズ、VRAM、クック時のフットプリントを監査し、アセット単位で元に戻せる最適化を適用します。スキャンは読み取り専用で、変更はアセットを選択して **Apply Selected** を押したときにのみ適用されます。

- プラグイン種別: Editor
- モジュール: `SwiftPack`
- UI: Swift Suite ハブ > Swift Pack
- データ: `Saved/SwiftPackChanges.json`、`Saved/SwiftPackBackups/`、`Saved/SwiftPackSnapshots/`、`Saved/SwiftPackReports/`

---

## 要件

- Unreal Engine 5.5
- Windows エディタ（プラグインはエディタ専用）
- アニメーション圧縮のために ACL Plugin が有効
- ソース管理は任意。検証済みのプロバイダは SVN と Perforce で、チェックアウト、バックアップ、復元はエンジンのソース管理 API を使用します。

## インストール

### Fab から

1. Fab から Swift Pack を取得し、ライブラリに追加します。
2. Epic Games Launcher から Unreal Engine 5.5 向けにインストールするか、エディタ内の Fab プラグインからプロジェクトに追加します。
3. プロジェクトを開き、**Edit > Plugins** で **Swift Pack** を有効にします。
4. エディタを再起動します。

### ソースから

1. `SwiftPack` フォルダを `<YourProject>/Plugins/` にコピーします。
2. **Edit > Plugins** で **Swift Pack** を有効にし、エディタを再起動します。
3. エディタからプラグインのコンパイルを求められた場合は、エディタターゲットをビルドします。

## クイックスタート

1. プロジェクトをバックアップするか、コミットします。
2. **Window > Swift Pack**（または Swift Suite ハブの **Swift Pack** タブ）を開きます。
3. 最初のパスでは **Entire Content** をチェックしたままにするか、`/Game/Environment, /Game/UI` のようなフォルダを入力します。
4. **Scan** をクリックします。スキャンは Asset Registry のタグとディスクサイズを読み取るだけで、アセットのロードや変更は行いません。
5. 行を選択し、右側のプレビューを確認します。
6. 必要に応じて **Analyze Textures** または **Analyze Animations** を使い、オンデマンドでデータを取得します。
7. 対象のアセットを選択し、**Apply Selected** をクリックします。変更を確認します。
8. **Changes** で結果を確認するか、必要なら **Restore Last** を使用します。
9. ソース管理クライアントで変更を確認し、コミットします。

## ワークスペース

ウィンドウは Swift Suite のレイアウトに従います。

- **Header:** `SWIFT PACK` のブランド、サブタイトル、**Changes**、**Build Simulator**、**Filter** のアクション。
- **KPI cards (left column):** Assets、Disk scanned、VRAM analyzed、Source candidates、Needs review。
- **Table (left column):** スキャンしたアセット。
- **Preview (right column):** **Asset**、**Details**、**Risk & Plan**、**Flags** セクションを含むスクロール可能なパネル。
- **Footer:** 左側にスキャン状態、右側にスキャン時間。

## スキャン

- スキャンは**読み取り専用**です。Asset Registry とファイルサイズを使用し、UObject をロードしたままにはしません。
- **Entire Content** はプロジェクト全体をスキャンします。オフにすると、カンマ区切りのフォルダリストをスキャンします。
- スキャン中は **Cancel** を使うか、タブを閉じます。
- **Filter** メニューはテーブルを All、Textures、Meshes、Audio、Animations に絞り込みます。
- 検索ボックスはスペース区切りのトークンを受け付け、トークンの先頭に `-` を付けると除外されます。

## テーブルの列

| 列 | 意味 |
|---|---|
| Name | アセット名 |
| Type | Texture、Static Mesh、Audio、Animation |
| Role | 最適化ルールが使用するテクスチャまたはオーディオのロール |
| Flags | `NeverStream`、`No mips`、`>30 FPS` など、種類固有の警告 |
| Disk | パッケージとサイドカーのディスク上のサイズ |
| VRAM | 解析済みのテクスチャメモリ（利用可能な場合） |
| Risk | `Safe`、`Review`、`Blocked` |
| Plan | そのアセットに対する推奨アクション |

### リスクレベル

- **Safe** — 推奨される変更は控えめで、ブロック条件は見つかりませんでした。
- **Review** — アセットは変更できますが、理由を先に確認してください。例として、大きなテクスチャ、珍しいロール、依存関係があります。
- **Blocked** — 変更は許可されません。例として、他のユーザーがファイルをチェックアウトしている、アセットがダーティ、または形式がサポートされていない場合です。

**Risk & Plan** プレビューセクションに正確な理由と提案が表示されます。

## テクスチャ

**Analyze Textures** は最大 200 個の最も大きなテクスチャをロードし、実際のデータを読み取ります。スキャン自体はタグを読むだけです。

テクスチャの詳細には次が含まれます。

- 解像度、ミップ、仮想テクスチャの状態。
- ソース形式、ソース圧縮、ソースペイロード。
- sRGB、圧縮設定、RDO、テクスチャグループ。
- `MaxTextureSize` と提案される上限。
- 上限適用前後の VRAM と推定クックサイズ。
- `NeverStream` とストリーミングの警告。

アクション:

- **Apply Selected** は、解析済みテクスチャに提案された上限と安全な圧縮の変更を適用します。各アセットをチェックアウト、バックアップ、変更、保存しますが、何もコミットしません。
- **Fix Streaming** は、ストリーミング警告のある選択済みの解析済みテクスチャに対して `NeverStream` を解除し、推奨されるテクスチャグループを設定します。
- **Pack Channels** は、選択した 2〜3 個のグレースケールテクスチャを 1 つのリニアな `TC_Masks` テクスチャにパックします。R、G、B のソースと出力パスを選択します。
- **Restore Last** は、最後のバッチから元のファイルを復元します。

**Source candidates** は、ソースデータが非圧縮のテクスチャ、または解析済みのソースが圧縮候補であるテクスチャを数えます。

## スタティックメッシュ

スキャンは Nanite の状態、三角形数、LOD 数、推定クックサイズを報告します。**Apply Selected** は、対象となる非 Nanite かつ単一ソースのメッシュに対して LOD を生成します。有効な LOD プランがないアセットは **Review** または **Blocked** のまま残ります。

## オーディオ

スキャンはオーディオのロール、コーデック、品質、サンプルレート、チャンネル、長さを報告します。**Apply Selected** は、選択したロールに対する安全な品質／サンプルレートのプロファイルを適用します。音楽と環境音は自動的には変更されません。

## アニメーション

選択した AnimSequence に対して **Analyze Animations** を使い、フレームレート、フレーム数、長さ、圧縮、ACL の状態を読み取ります。**Apply Selected** は、対象となるアニメーションに ACL のボーン圧縮プリセットを割り当てます。30 FPS を超えるアニメーションはレビュー対象としてフラグが立ちます。

## 適用・復元・変更

- **Apply Selected** は、適用しても安全なアセットのみを処理します。各アセットはチェックアウト、バックアップ、変更、保存されます。
- **Restore Last** は、最新の変更レコードから元のパッケージファイルを復元します。
- **Changes** は履歴全体を開きます。エントリを選択して確認し、個別に復元できます。

Swift Pack は決してコミットしません。結果として生じた変更は、通常のソース管理クライアントで確認してください。

## Build Simulator

ヘッダーから **Build Simulator** を開きます。現在のスキャンを要約します。

- 合計ディスク、解析済み VRAM、クック推定、削減可能量。
- カテゴリとフォルダの内訳。
- フットプリントの大きい上位アセット。

**Export MD + CSV** は `Saved/SwiftPackReports/` にレポートを書き出します。**Save Snapshot** は `Saved/SwiftPackSnapshots/` に JSON スナップショットを書き出します。**Compare Snapshot** は古いスナップショットを読み込み、フォルダごとのディスクとクックの差分を表示します。

## 作成されるファイル

| パス | 目的 |
|---|---|
| `Saved/SwiftPackChanges.json` | 変更履歴と復元レコード |
| `Saved/SwiftPackChanges.json.bak` | マニフェストのバックアップ |
| `Saved/SwiftPackBackups/<id>/` | 変更前にコピーされた元のファイル |
| `Saved/SwiftPackSnapshots/` | Build Simulator のスナップショット |
| `Saved/SwiftPackReports/` | エクスポートされた Markdown/CSV レポート |

## コマンドライン（CI）

監査は `SwiftPackAudit` コマンドレットでヘッドレス実行できます。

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

| パラメータ | 意味 |
|---|---|
| `-ExportReport=<path>` | JSON レポートのパス。既定は `Saved/SwiftPackReports/SwiftPackAudit.json` |
| `-Folders=/Game/A,/Game/B` | スキャンスコープ。省略するとコンテンツ全体 |
| `-EntireContent` | コンテンツ全体を強制します |
| `-AnalyzeTextures` | ストリーミングチェックのためにテクスチャデータをロードします |
| `-AnalyzeAnimations` | FPS チェックのためにアニメーションデータをロードします |
| `-FailOnBlocked` | ブロックされたアセットがある場合に終了コード `2` |
| `-FailOnReview` | レビュー対象のアセットがある場合に終了コード `2` |
| `-FailOnStreaming` | ストリーミングの問題がある場合に終了コード `2` |
| `-FailOnHighFps` | 30 FPS を超えるアニメーションがある場合に終了コード `2` |

終了コード: `0` 成功、`1` レポートの書き込み失敗、`2` ポリシー違反。

## ソース管理の動作

Swift Pack は必要に応じてアクティブなプロバイダを通じてファイルをチェックアウトし、他のユーザーがチェックアウトしているファイルをブロックし、元のパッケージファイルをバックアップし、新しいファイルを追加対象としてマークします。決してコミットしません。コミットする前に変更を確認してください。

検証済みのプロバイダは SVN と Perforce です。他のエンジンプロバイダは同じ API を通じて動作する可能性がありますが、同じ深さでは検証されていません。

## トラブルシューティング

### メニューにプラグインが表示されない

- **Edit > Plugins** で **Swift Pack** を有効にし、エディタを再起動します。
- プロジェクトが UE 5.5 を使用しており、そのエンジンバージョン向けにプラグインがインストールされていることを確認します。
- 起動時の `LogSwiftPack` エラーを Output Log で確認します。

### スキャンで何も見つからない

- スキャンスコープを確認します。**Entire Content** またはフォルダリストです。
- 検索ボックスと Type フィルタをクリアします。
- プロジェクトを開いた後、Asset Registry の読み込みが完了するまで待ちます。

### Apply Selected が無効になっている

アセットが未解析、ブロック済み、他のユーザーによるチェックアウト中、ダーティ、または選択した最適化の対象外である可能性があります。**Risk & Plan** セクションを確認してください。

### Apply または復元が失敗した

エラーダイアログまたは Output Log（`LogSwiftPack`）を確認してください。バックアップディレクトリが存在しない、他のユーザーがファイルをチェックアウトしている、またはパッケージを再ロードできなかった場合に復元が失敗することがあります。条件を修正して再試行してください。

### ソース管理が接続されていない

**Project Settings > Source Control** でプロバイダを有効にし、エディタを再起動します。Swift Pack はコミットしません。

### ディスクがいっぱい

バックアップとレポートは `Saved/` 以下に書き込まれます。大きなバッチを適用する前に、そのドライブの空き容量を確保してください。

### ログ全体を確認する方法

**Window > Output Log** を開き、`LogSwiftPack` で絞り込みます。

## 制限事項

- Windows エディタ上の Unreal Engine 5.5 でテスト済み。
- テクスチャ解析は 1 回の実行あたり最大 200 個の最も大きなテクスチャに限られます。
- 音楽と環境音は自動的には変更されません。
- メッシュの LOD 生成は、対象となる非 Nanite かつ単一ソースのメッシュにのみ適用されます。
- クックと VRAM の値は推定値であり、最終的なパッケージサイズではありません。
- Swift Pack は決してコミットしません。変更はソース管理で確認してください。

## ライセンス

Swift Pack は **Fab Standard License** の下で配布されています。プラグイン内の `LICENSE.txt` と、<https://www.fab.com/legal> にある完全な条項を参照してください。

## プライバシー

Swift Pack はテレメトリを収集せず、独自のネットワークリクエストも行いません。エディタ内でローカルに動作します。ソース管理の操作は、プロジェクトで設定されたサーバーに対してエンジンのプロバイダが実行します。

## サポート

問題の報告や質問は Fab の製品ページを使用してください。Unreal Engine のバージョン、アセットの種類、ダイアログの正確な文言、関連する `LogSwiftPack` の行を含めてください。

## 変更履歴

### 1.0

- 初回リリース。
- テクスチャ、スタティックメッシュ、オーディオ、アニメーションの読み取り専用スキャン。
- テクスチャ解析、安全なアセット単位の適用、ストリーミング修正、チャンネルパック。
- メッシュ LOD 生成、オーディオプロファイル、アニメーションの ACL 圧縮。
- 変更履歴、バックアップ、エントリ単位の復元。
- レポートとスナップショットを備えた Build Simulator。
- `SwiftPackAudit` の CI コマンドレット。
