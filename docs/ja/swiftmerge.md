# Swift Merge

**Version 1.0.0** · **License:** Fab Standard License（`LICENSE.txt` を参照）

> **誠実なスコープ:** Swift Merge は Unreal Engine 5.5+ 向けの決定論的な**非破壊メッシュ／マテリアルベーカー、シーンルーター、ランタイムモジュラースケルタルアセンブラ**です。すべてのマージレシピを単一の信頼できる情報源（Source of Truth）として保持し、アトラスベイク前に非互換なシェーダドメインを分割し、テクニカルテクスチャチャンネル（BC5 ノーマルおよびリニア ORM）をキャリブレーションします。さらに、繰り返し配置されたプロップをワンクリック Unmerge 対応の HISM へルーティングし、`FSkeletalMeshMerge` の制限（Morph Targets と Chaos Cloth）を黙って破棄するのではなく、実際の `LeaderPose` フォールバックで明示的に処理します。

Swift Merge は 2 つのクリーンなモジュール — **`SwiftMergeRuntime`**（エディタ依存ゼロ、Shipping ビルド検証済み）と **`SwiftMergeEditor`**（`LoadingPhase: Default`）— で構成され、他プラグインへの依存はありません（`"Plugins": []`）。**`Window > Swift Merge`** から単体で開けるほか、Swift Clean、Swift Pack、Swift Perf と併用すると共有の **Swift Suite** ハブ（`SortOrder = 4`）に自動で統合されます。

- **モジュール:** `SwiftMergeRuntime`（`Runtime`、`Default`）+ `SwiftMergeEditor`（`Editor`、`Default`）
- **プラグイン依存関係:** なし（`"Plugins": []`）
- **UI:** Swift Suite ハブ（`SortOrder = 4`）+ `Window > Swift Merge`（リサイズ可能な分割レイアウト: *Recipe Baker*、*Scene Router*、*Runtime Assembler*）
- **CI コマンドレット:** `-run=SwiftMergeBake`
- **データ:** `Saved/SwiftMergeBackups/`（上書き前バックアップ）、`Saved/SwiftMergeBakeReport.md`（CI レポート）

---

## 要件

- Unreal Engine **5.5+**（`UnrealEditor Development`、`UnrealGame Development`、`UnrealGame Shipping` の各構成で `RunUAT BuildPlugin -StrictIncludes` により Win64 検証済み）。
- C++ またはブループリントプロジェクト（ソースからコンパイルする場合は Visual Studio 2022 + UE C++ ツールチェーン）。
- ソース管理は任意。SVN、Perforce、Git は Unreal のアクティブなプロバイダ API を通じて処理されます（フェイルクローズな事前チェック、自動コミットは行いません）。

---

## インストール

### Fab から

1. **Swift Merge** をライブラリに追加し、Unreal Engine 5.5 向けにインストールします。
2. **Edit > Plugins** で **Swift Merge** を有効にし、エディタを再起動します。

### ソースから

1. `SwiftMerge/` フォルダを `<YourProject>/Plugins/SwiftMerge/` に展開します。
2. **Edit > Plugins** で **Swift Merge** を有効にし、エディタを再起動します。
3. 求められた場合は、プロジェクトのエディタおよびゲームターゲットをビルドします。

---

## 非破壊レシピ（`USwiftMergeRecipe`）

Swift Merge では、**`USwiftMergeRecipe`**（`UPrimaryDataAsset`）が**単一の信頼できる情報源（Single Source of Truth）**となります。ベイクされたメッシュ、マテリアル、アトラステクスチャは使い捨ての出力であり、エディタまたはヘッドレス CI でいつでも再生成できます。

### レシピの作成

- **Content Browser:** 右クリック → **Miscellaneous → Data Asset** → **`SwiftMerge Recipe`** を選択します。
- **レベルの選択から作成:** ビューポートでスタティックメッシュアクタを選択し、**`Window > Swift Merge → Recipe Baker`** を開いて **Create from Selection** をクリックします。Swift Merge がグループピボットを中心にトランスフォームを揃え、`Sources` を自動入力します。

### 主なレシピフィールド

| セクション | プロパティ | 目的 |
| --- | --- | --- |
| **Recipe** | `DisplayName` | Recipes タブや CI レポートに表示されるわかりやすい名前。 |
| **Sources** | `StaticMesh` / `SkeletalMesh`、`RelativeTransform`、`MaterialSlotOverride`、`MaterialOverride`、`bInclude` | ベイクまたはモジュラー装備のソースパーツ。無効化された項目（`bInclude = false`）は検証、カウント、ベイクから除外されます。 |
| **Settings** | `Route`（`Auto` / `MeshMerge` / `Instancing`）、`OutputMode`（`NewAsset` / `ReplaceInPlace` / `PreviewOnly`） | 高レベルのマージ戦略と出力モード。 |
| **Materials** | `bMergeMaterials`、`bGenerateAtlas`、`bSplitByDomain`、`NormalPolicy`（`NormalizeAndBC5` / `PreserveSource` / `Recompute`）、`TargetTexelDensity` | アトラス生成、ドメイン分割、チャンネルキャリブレーションを制御します。 |
| **UV** | `AtlasSize`（64〜8192、既定 `2048`）、`PaddingPixels`（既定 `4`）、`bGenerateLightmapUV`、`TargetUVChannel`、`bAllowRotation` | アトラス解像度、UV ガターパディング、および任意のライトマップ UV 生成。 |
| **Geometry** | `bAllowNanite`、`bMergePhysicsData`、`bCreateHISM`、`bRequireCompatibleSkeleton` | ジオメトリマージと Nanite のルール。 |
| **Output** | `OutputPath`（`/Game/...`）、`AssetName`、`bOverwriteExisting`、`bSaveAssets`、`bCreateNanite` | 出力先のロングパッケージパスおよび上書き／保存の動作。 |
| **MaterialRules** | `SourceSlot`、`TargetSlot`、`OverrideMaterial`、`Domain`、`bSRGB`、`bPreserveAlpha` | スロット単位の明示的なオーバーライドとドメイン制約。 |
| **Skeletal** | `CommonSkeleton`、`PhysicsAssetOverride`、`AnimInstanceClass` | スケルタルアセンブリ用の共有スケルトン、物理アセットオーバーライド、および AnimBP。 |

### 事前検証（`ValidateRecipe`）

ベイクや CI 実行の前に、`USwiftMergeRecipe::ValidateRecipe()` は以下を検証します。
- 有効化された（`bInclude = true`）ソースが少なくとも 1 つ存在し、`StaticMesh` または `SkeletalMesh` のいずれか一方のみが指定されていること。
- `bRequireCompatibleSkeleton` が true の場合、スケルタルレシピに `CommonSkeleton` が割り当てられていること。
- `OutputPath` が有効なロングパッケージパス（`FPackageName::IsValidLongPackageName`）であり、`AssetName` に安全な文字のみが含まれていること。
- 競合する設定（`bCreateHISM = true` と `Route = MeshMerge` の組み合わせ）がアセットに触れる前にブロックされること。

---

## ドメイン分割ベイクとチャンネルキャリブレーション（BC5 & リニア ORM）

### 自動シェーダドメイン分割

`bSplitByDomain = true`（既定）の場合、Swift Merge はすべての `UMaterialInterface`（`BlendMode`、`ShadingModels`、`TwoSided`、`MaterialUsesWorldPositionOffset_GameThread()`、Pixel Depth Offset）を検査し、ソースをクリーンなドメインバケットに分割します。

| ドメイン | サフィックス（マルチドメイン時） | Nanite 互換 |
| --- | --- | --- |
| `Opaque` | `_Opaque` | 可（WPO/PDO ルールで禁止されない限り） |
| `Masked` | `_Masked` | シェーダフラグに応じて評価 |
| `Translucent` | `_Translucent` | 不可（自動で非 Nanite を維持） |
| `Cloth` | `_Cloth` | 不可 |
| `Other`（Subsurface / TwoSided / WPO / PDO） | `_Other` | シェーダフラグに応じて評価 |

各ドメインは Unreal の `IMeshMergeUtilities::MergeComponentsToStaticMesh` によって決定論的な出力パッケージを生成し、変更前後のドローコール数、マテリアルスロット数、キャリブレーション済みテクスチャ、警告、処理時間を報告します。

### テクニカルチャンネルキャリブレーション

ベイクされたすべてのアトラステクスチャは `SwiftMergeChannelCalibrator` を通過し、保存前に `FTextureCompilingManager::Get().FinishCompilation()` の完了を待機します。

| チャンネル | 圧縮 | `SRGB` | 非可逆圧縮 | 処理内容 |
| --- | --- | --- | --- | --- |
| **BaseColor / Emissive** | プラットフォームカラー（BC7/BC1/BC3） | `true` | 既定 | カラーとして保持し、必要に応じてアルファも維持。 |
| **Normal** | `TC_Normalmap`（BC5） | **`false`** | **`TLCA_None`** | タンジェント RG をデコード → Z を再構築 → 単位長へ再正規化 → UV ガター拡張（ダイレーション）を適用してクリーンにエンコード。 |
| **ORM / ARM**（`R=AO, G=Roughness, B=Metallic`） | `TC_Masks` | **`false`** | **`TLCA_None`** | sRGB ガンマシフトなしでリニアマスクチャンネルをパックし、ミップのにじみを防ぐ UV ガター拡張を適用。 |
| **Opacity / OpacityMask** | `TC_Grayscale` | **`false`** | **`TLCA_None`** | シングルチャンネルマスクとして厳密にリニアを維持。 |

### Dry Run、バックアップ、ソース管理

- **Dry Run:** アセットを変更・ダーティ化せずにレシピを検証し、ドメイン分割をプレビューします。
- **自動バックアップ:** 上書き前に既存のパッケージを `Saved/SwiftMergeBackups/<Timestamp>/` にコピーします。
- **フェイルクローズなソース管理:** 既存パッケージをチェックアウト（`FCheckOut`）し、新規パッケージを追加対象としてマーク（`MarkForAdd`）します。オフライン／古い状態／競合／ロックされたファイルや、実行中の PIE/GC/保存セッションをブロックし、自動コミットは決して行いません。

---

## Scene Router: HISM vs. Mesh Merge vs. Keep Nanite（+ ワンクリック Unmerge）

**`Window > Swift Merge → Scene Router`** を開き、Level Editor でアクタを選択して **Analyze Selection** をクリックします。Swift Merge はインスタンス数、Nanite フラグ、ペイント済み頂点カラー（`FStaticMeshComponentLODInfo::OverrideVertexColors`）、マテリアルドメインを評価します。

| シーンパターン | 推奨ルート | 理由 |
| --- | --- | --- |
| 同一スタティックメッシュの繰り返し（個数 ≥ しきい値、既定 `3`） | **HISM** | `UHierarchicalInstancedStaticMeshComponent` に変換し、インスタンス単位のカリングと Nanite 互換性を維持。 |
| 異なる非 Nanite スタティックメッシュ | **Mesh Merge** | 非破壊の `USwiftMergeRecipe` によりドローコールとマテリアルスロットを集約。 |
| 少数の Nanite スタティックメッシュ | **Keep Nanite** | マージのオーバーヘッドをかけずに Nanite 仮想化ジオメトリを維持。 |
| スケルタルメッシュアクタ | **Runtime Assembler** | 静的マージ／HISM は適用できないため、`USwiftModularMergeComponent` を使用。 |
| 頂点カラーペイント済みアクタやエッジケース | **Review** | 変更を適用する前にインスタンス固有の頂点ペイントを警告表示。 |

### 非破壊 HISM とワンクリック Unmerge

1. **Preview HISM:** `IMeshMergeUtilities` による読み取り専用プレビュー（ワールドを変更しません）。
2. **Apply HISM (Keep Originals):** 単一の `FScopedTransaction` 内で実行されます（完全な **Ctrl+Z** Undo/Redo 対応）。`SwiftMerge_HISMGroup` タグ付きの HISM アクタを作成し、元のアクタを削除せず **`SwiftMerge_HiddenOriginal`** タグを付けて非表示にします。
3. **ワンクリック Unmerge（`UnmergeHiddenOriginals`）:** 非表示にした元のアクタをすべて復元し、生成された HISM アクタを 1 つの元に戻せるトランザクションで削除します。
4. **Create from Selection *（Recipe Baker 内）*:** 選択したスタティックメッシュアクタをピボット中心の `USwiftMergeRecipe` に直接変換します。

---

## ランタイムモジュラーアセンブラ（`USwiftModularMergeComponent`）とマルチプレイヤー

**`USwiftModularMergeComponent`**（`SwiftMergeRuntime`）は、サーバー権威レプリケーション、ワールド共有 VRAM キャッシュ、フレーム予算付きリビルドを備え、モジュラーな `USkeletalMesh` パーツをランタイムで組み立てます。

```cpp
// Server-authoritative slot updates (replicated to all clients via OnRep_Parts)
ModularMerge->SetPartBySlot(TEXT("Body"), BaseBodyMesh, {});
ModularMerge->SetPartBySlot(TEXT("Helmet"), SteelHelmetMesh, { GoldTrimMaterial });
ModularMerge->SetPartBySlot(TEXT("Backpack"), PackMesh, {}, TEXT("spine_03"));

ModularMerge->RemovePartBySlot(TEXT("Helmet"));
ModularMerge->ApplySkeletalRecipe(KnightLoadoutRecipe);
ModularMerge->OnMergeCompleted.AddDynamic(this, &AMyCharacter::OnCharacterMerged);
```

### ランタイムの主な機能

- **ワールド共有 LRU キャッシュ（`USwiftMergeCacheSubsystem`）:** `bUseSharedCache = true`、`MaxCacheEntries = 64`。複数 NPC 間で同一の装備構成は **VRAM 上の 1 つのマージ済み `USkeletalMesh`** を共有します。
- **フレームごとのリビルド予算:** `bUseFrameBudget = true`、`MaxRebuildsPerFrame = 2`。大量の NPC スポーンもゲームスレッド上の複数ティックに分散してヒッチなく処理されます。
- **レプリケーションの堅牢化:** `MaxReplicatedParts = 64` による上限クランプと、`FSwiftMergePart::operator==` による無変更時の重複排除。
- **Dedicated Server 高速パス:** `bSkipMeshMergeOnDedicatedServer = true` により、ベーススケルトンと `UPhysicsAsset` を維持したまま GPU メッシュマージをスキップします。
- **スケーラビリティとソケット装着アクセサリ:** コンパイル済み `LODRenderData` に対して安全にクランプされる `StripTopLODs` に加え、剛体アクセサリ向けの `AttachSocket` + `RelativeTransform` 管理子コンポーネントを備えます。
- **安全な破棄処理:** `EndPlay` / `OnUnregister` で保留中タイマーのキャンセル、予算キューからのリビルド解除、管理子コンポーネントの破棄を行います。

---

## 明示的な Morph Target および Chaos Cloth ポリシー

Unreal の `FSkeletalMeshMerge` は Morph Targets や Chaos Cloth を保持しません。`USwiftModularMergeComponent` はマージ可能なすべてのパーツ（`GetMorphTargets()` および `HasActiveClothingAssets() || GetMeshClothingAssets()`）を検査し、明示的なポリシーを適用します。

| ポリシープロパティ | オプション | 動作 |
| --- | --- | --- |
| `MorphPolicy` / `ClothPolicy` | **`RejectMerge`** *（既定）* | 明確な `LastError` と `OnMergeCompleted(false, ...)` を返して明示的に失敗します。 |
| `MorphPolicy` / `ClothPolicy` | **`FallbackToParts`** | **実際のランタイムフォールバック:** Part 0 を `TargetMeshComponent` のポーズリーダーに設定し、**`SetLeaderPoseComponent(TargetMeshComponent)`** 経由で管理フォロワー `USkeletalMeshComponent` をスポーンすることで、Morph Targets と Chaos Cloth の両方をそのまま保持します（`RuntimeMode == FallbackParts`）。 |
| `MorphPolicy` / `ClothPolicy` | **`IgnoreMorphTargets`** / **`IgnoreClothing`** | モーフ／クロスが保持されない旨の警告をログ出力しつつ、明示的なオプトインでそのままマージを実行します。 |

---

## ヘッドレス CI コマンドレット（`-run=SwiftMergeBake`）

```powershell
# Validate all recipes in CI without modifying assets
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -run=SwiftMergeBake -AllRecipes -DryRun -FailOnWarning `
  -Report="<Path>\Saved\SwiftMergeBakeReport.md" `
  -NullRHI -Unattended -NoSplash -NoSound

# Re-bake a specific Static Mesh recipe headlessly
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -run=SwiftMergeBake -Recipe="/Game/Recipes/DA_Props_Courtyard.DA_Props_Courtyard" `
  -NullRHI -Unattended -NoSplash -NoSound
```

| フラグ | 説明 |
| --- | --- |
| `-Recipe=/Game/Path/To/Asset` | 単一の `USwiftMergeRecipe` を対象にします。 |
| `-AllRecipes` | Asset Registry をスキャンし、すべての `USwiftMergeRecipe` を処理します。 |
| `-DryRun` | アセットを書き込まずに検証とドメイン計画を行います。 |
| `-FailOnWarning` | いずれかのベイクで警告が出た場合に終了コード `1` で終了します。 |
| `-Report=<Path>` | Markdown レポートを書き出します（既定は `Saved/SwiftMergeBakeReport.md`）。 |

検証／ベイクが問題なく完了した場合は **`0`** を返し、引数不足、ロード／検証／ベイクエラー、レポート書き込み失敗、または `-FailOnWarning` 指定時の警告発生で **`1`** を返します。

---

## 自動テスト

Swift Merge には **14 個の Unreal Automation テスト**（`SwiftMerge.*`、エディタ専用 — Shipping ビルドにテストクラスは一切含まれません）が含まれています。

```powershell
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -ExecCmds="Automation RunTests SwiftMerge;Quit" `
  -NullRHI -Unattended -NoSplash -NoSound -StdOut -FullStdOutLogOutput
```

---

## 既知の制限事項（1.0.0）

- マルチドメインのスタティックメッシュベイクでは、非互換なブレンドモードを 1 つのアトラスに無理にまとめず、ドメインごとに 1 つのスタティックメッシュ（`_Opaque`、`_Masked`、`_Translucent` など）を出力します。
- スケルタルマージは、安全でないバックグラウンドの `UObject` 割り当てを避け、`USwiftMergeCacheSubsystem` の共有 LRU キャッシュとフレームごとのリビルド予算を用いてゲームスレッド上で実行されます。
- マテリアル／アトラスベイクはエディタ／CI 専用です。ランタイムはスケルタルアセンブリと `LeaderPose` フォールバックに特化しています。
- ソース管理への自動コミットは決して行いません。

---

## サポート

問題の報告や質問は Fab の製品ページまたは [amarante.dev](https://www.amarante.dev/) を使用してください。Unreal Engine のバージョン、対象プラットフォーム、ソース管理プロバイダ、および該当する場合はエクスポートした `Saved/SwiftMergeBakeReport.md` レポートを含めてください。

## ライセンス

Swift Merge は **Fab Standard License** の下で配布されています。プラグイン内の `LICENSE.txt` と、<https://www.fab.com/legal> にある完全な条項を参照してください。

## プライバシー

Swift Merge はテレメトリを収集せず、独自のネットワークリクエストも行いません。すべてのベイク、ルーティング、ランタイムアセンブリはローカルで実行され、ソース管理の操作は設定済みの Unreal Engine プロバイダのみを通じて行われます。

## 変更履歴

### 1.0.0

- Unreal Engine 5.5+ 向け Fab 初回リリース（`SwiftMergeRuntime` + `SwiftMergeEditor`）。
- シェーダドメイン分割、BC5 ノーマルおよびリニア ORM チャンネルキャリブレーション、Dry Run、バックアップ、フェイルクローズなソース管理を備えた非破壊 `USwiftMergeRecipe` パイプライン。
- Undo 対応 HISM とワンクリック `Unmerge / Restore` を備えた Scene Router（`HISM` vs `MeshMerge` vs `KeepNanite` vs `RuntimeAssembler`）。
- 共有 `USwiftMergeCacheSubsystem` LRU キャッシュ、フレームごとのリビルド予算、明示的な Morph/Cloth ポリシー（`LeaderPose` による `FallbackToParts`）、およびヘッドレス `-run=SwiftMergeBake` CI コマンドレットを備えたレプリケーション対応 `USwiftModularMergeComponent`。
