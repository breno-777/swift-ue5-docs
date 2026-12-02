# Swift Perf

**Version 1.0** · **License:** Fab Standard License（`LICENSE.txt` を参照）

> **既定で読み取り専用、誠実な影響ラベルを提示。** Swift Perf はロード済みのエディタワールドをスキャンし、GPU と CPU で発生している可能性のあるコストをわかりやすい言葉で説明します。根拠のない「+X FPS」といった約束は決して行いません。最終的なフレーム時間は必ずビューポート、`stat unit`、`ProfileGPU`、または Unreal Insights で検証してください。

Swift Perf は **Unreal Engine 5.5+** 向けの**エディタ専用**シーンプロファイラです。Swift Clean が未使用アセットを削除し、Swift Pack が残すアセットのサイズを削減するのに対し、Swift Perf は開いているレベルを監査し、*現在フレーム時間を消費している可能性が高いアクタ、メッシュ、ライト、マテリアルはどれか、そして最も小さく安全な修正方法は何か*を明らかにします。

- プラグイン種別: Editor
- ロードフェーズ: `Default`
- モジュール: `SwiftPerf`
- UI: Swift Suite ハブ（`SortOrder = 3`）+ `Window > Swift Perf`
- データ: `Saved/SwiftPerfReports/`（Markdown + CSV）、`EditorPerProjectUserSettings`（プリセットと無視キー）

---

## 要件

- Unreal Engine **5.5**（Windows エディタ、`BuildPlugin -StrictIncludes` で検証済み）。
- エディタ専用: Shipping ビルドにランタイムモジュールは一切クックされません。
- ソース管理は任意。有効な場合、Swift Perf はアクティブなエンジンプロバイダ（SVN、Perforce、または Git）を使用し、オフラインやロック時はフェイルクローズで動作し、決してコミットしません。

## インストール

### Fab から

1. Fab から Swift Perf を取得し、ライブラリに追加します。
2. Epic Games Launcher から Unreal Engine 5.5 向けにインストールするか、エディタ内の Fab プラグインからプロジェクトに追加します。
3. プロジェクトを開き、**Edit > Plugins** で **Swift Perf** を有効にします。
4. エディタを再起動します。

### ソースから

1. `SwiftPerf` フォルダを `<YourProject>/Plugins/` にコピーします。
2. **Edit > Plugins** で **Swift Perf** を有効にし、エディタを再起動します。
3. エディタからプラグインのコンパイルを求められた場合は、エディタターゲットをビルドします。

## Swift Perf を開く

- **Window > Swift Perf**
- **Swift Suite** ハブの **Swift Perf** タブ

## クイックスタート

1. 調査したいレベルを開き、気になるエリアにビューポートを合わせます。
2. **Scan Scene** をクリックします。Swift Perf はロード済みのエディタワールドをタイムスライスされたチャンク単位（`FrameBudgetMs` 内で 1 ティックあたり最大 512 アクタ）でスキャンするため、エディタをフリーズさせず、アンロード済みの World Partition セルを強制的に開くこともありません。
3. **Category**（`Lighting`、`Geometry`、`Materials`、`Tick`、`Collision`）、**Severity**（`Critical`、`Warning`、`Info`）、または検索テキスト（ルール ID、アクタ、メッシュ、マテリアル名）で検出結果を絞り込みます。
4. 任意の行を選択し、**重要な理由**、収集された根拠、および対象となる具体的なアクタやコンポーネントを確認します。
5. **Focus in viewport** をクリックしてすべての対象を選択してフレームに収めるか、**Focus next** で複数対象を 1 アクタずつ順に確認します。
6. **VIEWPORT** ボタン（`Lit`、`Shader`、`Light`、`Overdraw`）を使ってデバッグ用ビジュアライゼーションバッファを確認し、ワンクリックで通常のシェーディングに戻します。
7. 個別に修正を適用するか、**Apply safe (N)** をクリックしてバッチ適用可能なインスタンス修正を単一の元に戻せるトランザクション（`Ctrl+Z`）で一括適用します。
8. ピクセルシェーダの命令数やテクスチャサンプラ数が必要な場合にのみ **Deep materials** を実行してください。シェーダのコンパイルが発生する場合がありますが、以前の結果を破棄せずに安全にキャンセルできます。
9. **Export** で Markdown + CSV スナップショットを書き出すか、**Copy report** で Markdown を直接コピーします。

## ライブフレームヘッダー

上部バナーはエディタのライブメトリクスを 5 Hz でサンプリングします。

| チップ | 意味 |
| --- | --- |
| `FRAME` | 総フレーム時間（ms）と FPS |
| `GAME` | ゲームスレッド時間（ms） |
| `RENDER` | レンダースレッド時間（ms） |
| `GPU` | GPU フレーム時間（ms）（NullRHI など利用不可の場合は `N/A`） |
| `BOTTLENECK` | フレームのボトルネック候補（`Game`、`Render`、`GPU`、または `Balanced`） |

さらにプロジェクトのレンダリングフラグである **Lumen**、**Virtual Shadow Maps (VSM)**、**Nanite**（`ON` / `OFF`）もリアルタイムで表示します。

## 検出項目

### ライティング、Lumen、Virtual Shadow Maps

| ルール | 検出内容 | 推奨される修正 |
| --- | --- | --- |
| `LGT-001` | 重複するローカルシャドウ投影ライト（街灯などの推移的な連鎖を起こさない直接的なローカル重複クラスタ、`ELightUnits` をまたぐ単位安全な最弱ライト選定） | 最も弱いライトのシャドウを無効化 |
| `LGT-002` | 動的シャドウを投影している小さなローカルライト（`< SmallLightRadiusCm`） | シャドウを無効化 |
| `LGT-003` | 静的ライティング有効時に動的シャドウを投影している Stationary ライト | ライトのモビリティを確認 |
| `LGT-004` | Lumen Surface Cache に供給されている大きく可視状態の `UStaticMeshComponent` プリミティブ（Lumen GI が有効な場合のみ） | 動的間接ライティングを無効化 |
| `LGT-005` | Volumetric Fog シャドウを投影しているローカルライト（`bCastVolumetricShadow`） | ボリュメトリックシャドウを無効化 |

### ジオメトリと Nanite

| ルール | 検出内容 | 推奨される修正 |
| --- | --- | --- |
| `GEO-001` | Nanite も LOD も設定されていないハイポリゴンメッシュ | Nanite を有効化（互換性があり書き込み可能な場合）またはメッシュエディタを開く |
| `GEO-002` | Cull Distance が設定されていない小型／大量インスタンス化メッシュ（ワールド空間バウンズでカリングされていないコンポーネント単位で評価） | Cull Distance を設定（ISM/HISM 対応） |
| `GEO-003` | 非互換なマテリアルのブレンドモード、ドメイン、またはシェーディングモデルにより Nanite がブロックされている（UE 5.5 `Nanite::IsSupported*`） | マテリアルを確認／LOD を維持 |
| `GEO-004` | 非常に小さなメッシュで Nanite が有効化されている | Nanite の使用を確認 |
| `GEO-005` | 固定 LOD にロックされているコンポーネント（`ForcedLodModel > 0`、`MinLOD` は誤検出しない） | 強制 LOD を確認 |
| `GEO-006` | すべての距離で World Position Offset が評価されている（ライブの `MaterialUsesWorldPositionOffset_GameThread()`） | WPO 無効化距離を設定 |
| `GEO-007` | 静的ライティング + Shadow Maps と競合している Nanite | ライティングパイプラインを確認 |

### マテリアルとシェーダ

| ルール | 検出内容 | モード |
| --- | --- | --- |
| `MAT-001` | ピクセルシェーダ命令数が多い | オプトイン **Deep materials** |
| `MAT-002` | テクスチャサンプラ数が多い | オプトイン **Deep materials** |
| `MAT-003` | 重複する半透明（Translucent）マテリアル（上限付きの重複検出） | クイックスキャン |
| `MAT-004` | Pixel Depth Offset（PDO）の使用 | クイックスキャン |
| `MAT-005` | Subsurface シェーディングの使用 | クイックスキャン |

**Deep materials** はマテリアル単位のプログレスバーとキャンセル機能付きで `UMaterialEditingLibrary::GetStatistics` を実行します。キャンセルしても以前のマテリアル検出結果はそのまま保持されます。

### アイドル Tick とコリジョン

| ルール | 検出内容 | 推奨される修正 |
| --- | --- | --- |
| `CPU-001` | `AActor` を直接継承し、ブループリント階層全体で接続された `ReceiveTick` ロジックを持たないブループリントクラス（`APawn`、`APlayerController`、`AGameModeBase` などのゲームプレイ上重要なクラスはバッチ無効化されない） | Tick を無効化（非重要アクタで `bSafeForBatch`） |
| `CPU-002` | `TickInterval == 0` の非ゲームプレイ重要ブループリントアクタ | Tick Interval を設定 |
| `CPU-003` | 有効な衝突コンポーネントを持つメッシュでの `CTF_UseComplexAsSimple` コリジョン使用（`NoCollision` コンポーネントはスキップ） | メッシュエディタを開く |
| `CPU-004` | `NoCollision` のコンポーネント、または 100 インスタンス超の HISM コンポーネントで有効になっている `GenerateOverlapEvents` | オーバーラップイベントを無効化 |

## フィルタリング、ビューポートフォーカス、ビューモード

- **Category バー:** `All`、`Lighting`、`Geometry`、`Materials`、`Tick`、`Collision`。無視した検出結果を除いた `O(1)` キャッシュ済みカウンタを表示します。
- **Severity フィルタ:** `Any severity`、`Critical`、`Warning`、`Info`。
- **Preview 行:** UI 確認用のサンプル検出結果。Preview をオフにすると、実際のスキャン結果が自動的に復元されます。
- **Focus in viewport / Focus next:** 検出結果に含まれるすべてのアクタを一度にフレームインするか、1 つずつ順に移動します。
- **ビューモード:** `GEditor->GetLevelViewportClients()` を通じてアクティブな `FLevelEditorViewportClient` を安全に解決し、**Lit**、**Shader**、**Light**、**Overdraw** を切り替えます。

## 修正、プリセット、安全性

- **インスタンス修正:** 動的シャドウ、ボリュメトリックシャドウ、アクタ Tick、Tick 間隔、Cull Distance、オーバーラップイベント、Lumen 動的間接ライティング、WPO 無効化距離に対して `FScopedTransaction` + `Modify()` を使用します。
- **単一トランザクションの一括適用:** **Apply safe (N)** は無視した検出結果をスキップし、一括でソース管理の事前チェックを実行したうえで、対象となるすべての修正を単一の `FScopedTransaction` でラップするため、1 回の `Ctrl+Z` でバッチ全体を元に戻せます。
- **Nanite 互換性ゲート（アセットレベル）:** ソース管理のチェックアウトを要求する**前に**、`Renderer->bNanite` を確認し、読み取り専用の `/Engine/`、`/Script/`、および一時アセットをブロックし、UE 5.5 `Nanite::IsSupported*` マテリアルルールと静的ライティング + Shadow Maps の競合を確認します。すべてのインスタンスに影響する旨の明示的な確認警告を表示します。
- **非破壊インスペクション:** `OpenMeshEditor` はコリジョンや読み取り専用メッシュの検出結果に対して Static Mesh Editor を開くだけで、アセットを変更したり検出結果を閉じたりしません。
- **エディタ安全ガード:** PIE/SIE 中、パッケージ保存中、またはガベージコレクション中は、スキャン、ディープマテリアルスキャン、修正が自動的にブロックされます。新しいレベルを開くか PIE に入ると、実行中のスキャンはキャンセルされ、古いシーン参照は自動的に無効化されます。
- **ソース管理:** 正規化されたフルパス（`FPackageName::DoesPackageExist`）を用いてゲームスレッド上でフェイルクローズ動作します。オフラインプロバイダ、不明または古い状態、競合、他ユーザーによるチェックアウト、読み取り専用ファイルをブロックします。決してコミットしません。
- **プリセット:** ツールバーで **Conservative**、**Balanced**、**Aggressive** のしきい値バンドルを切り替えるか、**Project Settings > Plugins > SwiftPerf** ですべてのしきい値をカスタマイズできます。

## レポートと無視リスト

- **Ignore / Clear ignored (N):** 無視した診断キーは `EditorPerProjectUserSettings` に永続化され、件数、フィルタ、レポート、**Apply safe** から除外されます。いつでも **Clear ignored (N)** をクリックすれば、再スキャンなしで非表示の行を即座に復元できます。
- **Copy report / Export:** Markdown をクリップボードにコピーするか、対応する `.md` と `.csv` ファイルを `Saved/SwiftPerfReports/` 以下にエクスポートします。

## 作成されるファイル

| パス | 目的 |
| --- | --- |
| `Saved/SwiftPerfReports/SwiftPerf_<timestamp>.md` | エクスポートされた Markdown シーンレポート |
| `Saved/SwiftPerfReports/SwiftPerf_<timestamp>.csv` | スプレッドシートやトリアージ用のエクスポートされた CSV テーブル |

## トラブルシューティング

### スキャンまたは修正でエディタがビジーと表示される

Play In Editor / Simulate In Editor を停止し、パッケージ保存またはガベージコレクションが完了するのを待ってから、スキャンや修正を実行してください。

### Enable Nanite の代わりに「Open mesh editor」と表示される

**Project Settings > Rendering** で Nanite が無効になっているか、対象メッシュがその場で変更できない読み取り専用の `/Engine/` アセットです。メッシュを `/Game/` に複製するか、Static Mesh Editor で標準の LOD を設定してください。

### Deep materials に時間がかかる

シェーダ統計の読み取りは、未キャッシュのマテリアルに対してシェーダコンパイルをトリガーする場合があります。進行状況ダイアログの **Cancel** をいつでもクリックでき、以前の結果はそのまま保持されます。

## Swift Perf が行わないこと

- FPS の向上を保証したり、ミリ秒単位の削減量を捏造したりしません。
- 1.0 では Unreal Insights の `.utrace` ファイルを解析しません。
- アクタ単位の GPU または CPU タイミングは計測しません。
- アンロード済みの World Partition セルを強制ロードしません。
- マテリアル、コリジョンアセット、`/Engine/` メッシュを自動で書き換えません。
- Unreal Insights、`stat unit`、`ProfileGPU` の代替にはなりません。

## サポート

問題の報告や質問は Fab の製品ページまたは [amarante.dev](https://www.amarante.dev/) を使用してください。Unreal Engine のバージョン、マップ名、ソース管理プロバイダ、およびエクスポートした Markdown/CSV レポートを含めてください。

## ライセンス

Swift Perf は **Fab Standard License** の下で配布されています。プラグイン内の `LICENSE.txt` と、<https://www.fab.com/legal> にある完全な条項を参照してください。

## プライバシー

Swift Perf はテレメトリを収集せず、独自のネットワークリクエストも行いません。すべての解析はローカルで実行され、ソース管理の操作は設定済みの Unreal Engine プロバイダのみを通じて行われます。

## 変更履歴

### 1.0

- Unreal Engine 5.5+ 向け Fab 初回リリース。
- ボトルネック表示と Lumen/VSM/Nanite プロジェクトフラグを備えたライブ Frame/Game/Render/GPU ヘッダー。
- ライティング（`LGT-001..005`）、ジオメトリ／Nanite（`GEO-001..007`）、マテリアル（`MAT-001..005`）、CPU Tick／コリジョン（`CPU-001..004`）の 21 ルールを備えた GC 安全なタイムスライス・シーンスキャナ。
- カテゴリ・重要度・テキストによるフィルタリング、`Focus in viewport` + `Focus next`、安全な `Lit`/`Shader`/`Light`/`Overdraw` ビューモード、`Clear ignored`、プリセット、Markdown/CSV エクスポート。
- トランザクション対応インスタンス修正、単一トランザクションの一括 **Apply safe**、UE 5.5 Nanite 互換性マトリクス、フェイルクローズなソース管理事前チェック。
