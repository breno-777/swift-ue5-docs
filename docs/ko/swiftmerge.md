# Swift Merge

**Version 1.0.0** · **License:** Fab Standard License (see `LICENSE.txt`)

> **명확한 기능 범위:** Swift Merge는 Unreal Engine 5.5+용 결정론적 **비파괴 메시/머티리얼 베이커, 씬 라우터, 런타임 모듈러 스켈레탈 어셈블러**입니다. 모든 병합 레시피를 단일 진실 공급원(source of truth)으로 유지하고, 아틀라스 베이크 전에 호환되지 않는 셰이더 도메인을 분리하며, 기술 텍스처 채널(BC5 노멀 및 선형 ORM)을 보정하고, 반복되는 프롭을 원클릭 Unmerge가 가능한 HISM으로 라우팅합니다. 또한 `FSkeletalMeshMerge`의 제한 사항(Morph Targets 및 Chaos Cloth)을 임의로 제거하지 않고 실제 `LeaderPose` 폴백으로 명시적으로 처리합니다.

Swift Merge는 두 개의 깔끔한 모듈 — **`SwiftMergeRuntime`**(100% 에디터 비의존, Shipping 빌드 검증 완료)과 **`SwiftMergeEditor`**(`LoadingPhase: Default`) — 으로 제공되며 다른 플러그인에 대한 의존성이 전혀 없습니다(`"Plugins": []`). **`Window > Swift Merge`**로 독립 실행할 수 있으며, Swift Clean, Swift Pack 또는 Swift Perf와 함께 설치된 경우 공유 **Swift Suite** 허브(`SortOrder = 4`)에 자동으로 통합됩니다.

- **Modules:** `SwiftMergeRuntime` (`Runtime`, `Default`) + `SwiftMergeEditor` (`Editor`, `Default`)
- **Plugin dependencies:** 없음 (`"Plugins": []`)
- **UI:** Swift Suite hub (`SortOrder = 4`) + `Window > Swift Merge` (크기 조절 가능한 분할 레이아웃: *Recipe Baker*, *Scene Router*, *Runtime Assembler*)
- **CI Commandlet:** `-run=SwiftMergeBake`
- **Data:** `Saved/SwiftMergeBackups/` (덮어쓰기 전 백업), `Saved/SwiftMergeBakeReport.md` (CI 보고서)

---

## 요구 사항

- Unreal Engine **5.5+** (`UnrealEditor Development`, `UnrealGame Development`, `UnrealGame Shipping` 전반에서 `RunUAT BuildPlugin -StrictIncludes`로 Win64 검증 완료).
- C++ 또는 Blueprint 프로젝트 (소스에서 컴파일할 경우 Visual Studio 2022 + UE C++ 툴체인 필요).
- 소스 컨트롤은 선택 사항입니다. SVN, Perforce, Git은 Unreal의 활성 프로바이더 API를 통해 처리됩니다(안전 차단 사전 검사; 자동 커밋 없음).

---

## 설치

### Fab에서

1. **Swift Merge**를 라이브러리에 추가하고 Unreal Engine 5.5용으로 설치합니다.
2. **Edit > Plugins**에서 **Swift Merge**를 활성화하고 에디터를 재시작합니다.

### 소스에서 설치

1. `SwiftMerge/` 폴더를 `<YourProject>/Plugins/SwiftMerge/`로 압축 해제합니다.
2. **Edit > Plugins**에서 **Swift Merge**를 활성화하고 에디터를 재시작합니다.
3. 요청 시 프로젝트의 에디터 및 게임 타깃을 빌드합니다.

---

## 비파괴 레시피 (`USwiftMergeRecipe`)

Swift Merge에서는 **`USwiftMergeRecipe`**(`UPrimaryDataAsset`)가 **단일 진실 공급원(single source of truth)**입니다. 베이크된 메시, 머티리얼, 아틀라스 텍스처는 언제든 에디터나 헤드리스 CI에서 다시 생성할 수 있는 일회성 출력물입니다.

### 레시피 생성

- **Content Browser:** 우클릭 → **Miscellaneous → Data Asset** → **`SwiftMerge Recipe`** 선택.
- **레벨 선택 항목에서 생성:** 뷰포트에서 Static Mesh 액터를 선택한 뒤 **`Window > Swift Merge → Recipe Baker`**를 열고 **Create from Selection**을 클릭합니다. Swift Merge가 그룹 피벗을 중심으로 트랜스폼을 정렬하고 `Sources`를 자동으로 채웁니다.

### 주요 레시피 필드

| 섹션 | 프로퍼티 | 용도 |
| --- | --- | --- |
| **Recipe** | `DisplayName` | Recipes 탭과 CI 보고서에 표시되는 친숙한 이름. |
| **Sources** | `StaticMesh` / `SkeletalMesh`, `RelativeTransform`, `MaterialSlotOverride`, `MaterialOverride`, `bInclude` | 베이크 또는 모듈러 로드아웃의 소스 파츠. 비활성화된 항목(`bInclude = false`)은 검증, 카운트, 베이크에서 제외됩니다. |
| **Settings** | `Route` (`Auto` / `MeshMerge` / `Instancing`), `OutputMode` (`NewAsset` / `ReplaceInPlace` / `PreviewOnly`) | 상위 수준의 병합 전략 및 출력 모드. |
| **Materials** | `bMergeMaterials`, `bGenerateAtlas`, `bSplitByDomain`, `NormalPolicy` (`NormalizeAndBC5` / `PreserveSource` / `Recompute`), `TargetTexelDensity` | 아틀라스 생성, 도메인 분할, 채널 보정을 제어합니다. |
| **UV** | `AtlasSize` (64–8192, 기본값 `2048`), `PaddingPixels` (기본값 `4`), `bGenerateLightmapUV`, `TargetUVChannel`, `bAllowRotation` | 아틀라스 해상도, UV 거터 패딩, 선택적 라이트맵 UV 생성. |
| **Geometry** | `bAllowNanite`, `bMergePhysicsData`, `bCreateHISM`, `bRequireCompatibleSkeleton` | 지오메트리 병합 및 Nanite 규칙. |
| **Output** | `OutputPath` (`/Game/...`), `AssetName`, `bOverwriteExisting`, `bSaveAssets`, `bCreateNanite` | 대상 롱 패키지 경로 및 덮어쓰기/저장 동작. |
| **MaterialRules** | `SourceSlot`, `TargetSlot`, `OverrideMaterial`, `Domain`, `bSRGB`, `bPreserveAlpha` | 명시적 슬롯별 오버라이드 및 도메인 제약. |
| **Skeletal** | `CommonSkeleton`, `PhysicsAssetOverride`, `AnimInstanceClass` | 스켈레탈 어셈블리용 공유 스켈레톤, 피직스 에셋 오버라이드, AnimBP. |

### 사전 검증 (`ValidateRecipe`)

베이크 또는 CI 실행 전에 `USwiftMergeRecipe::ValidateRecipe()`가 다음 사항을 검증합니다.
- 활성화된(`bInclude = true`) 소스가 하나 이상 존재하며, 각 소스가 `StaticMesh` 또는 `SkeletalMesh` 중 하나만 지정되어 있는지 확인합니다.
- `bRequireCompatibleSkeleton`이 true인 스켈레탈 레시피에 `CommonSkeleton`이 지정되어 있는지 확인합니다.
- `OutputPath`가 유효한 롱 패키지 경로(`FPackageName::IsValidLongPackageName`)이며 `AssetName`에 안전한 문자만 포함되어 있는지 확인합니다.
- 충돌하는 설정(`bCreateHISM = true`와 `Route = MeshMerge`의 조합)은 에셋을 건드리기 전에 차단합니다.

---

## 도메인 분할 베이크 및 채널 보정 (BC5 & 선형 ORM)

### 자동 셰이더 도메인 분할

`bSplitByDomain = true`(기본값)일 때, Swift Merge는 모든 `UMaterialInterface`(`BlendMode`, `ShadingModels`, `TwoSided`, `MaterialUsesWorldPositionOffset_GameThread()`, Pixel Depth Offset)를 검사하여 소스를 깔끔한 도메인 버킷으로 분리합니다.

| 도메인 | 접미사 (다중 도메인 시) | Nanite 호환 여부 |
| --- | --- | --- |
| `Opaque` | `_Opaque` | 가능 (WPO/PDO 규칙에서 금지하지 않는 한) |
| `Masked` | `_Masked` | 셰이더 플래그에 따라 평가 |
| `Translucent` | `_Translucent` | 불가 (자동으로 비 Nanite 유지) |
| `Cloth` | `_Cloth` | 불가 |
| `Other` (Subsurface / TwoSided / WPO / PDO) | `_Other` | 셰이더 플래그에 따라 평가 |

각 도메인은 Unreal의 `IMeshMergeUtilities::MergeComponentsToStaticMesh`를 통해 결정론적 출력 패키지를 생성하고, 전후 드로우 콜, 머티리얼 슬롯, 보정된 텍스처, 경고, 소요 시간을 보고합니다.

### 기술 채널 보정

베이크된 모든 아틀라스 텍스처는 `SwiftMergeChannelCalibrator`를 거치며, 저장 전에 `FTextureCompilingManager::Get().FinishCompilation()` 완료를 대기합니다.

| 채널 | 압축 | `SRGB` | 손실 압축 | 처리 방식 |
| --- | --- | --- | --- | --- |
| **BaseColor / Emissive** | 플랫폼 컬러 (BC7/BC1/BC3) | `true` | 기본값 | 컬러로 유지하며, 필요 시 알파 채널을 보존합니다. |
| **Normal** | `TC_Normalmap` (BC5) | **`false`** | **`TLCA_None`** | 탄젠트 RG 디코딩 → Z 재구성 → 단위 길이로 재정규화 → UV 거터 확장(dilation)과 함께 깔끔하게 인코딩합니다. |
| **ORM / ARM** (`R=AO, G=Roughness, B=Metallic`) | `TC_Masks` | **`false`** | **`TLCA_None`** | sRGB 감마 왜곡 없이 선형 마스크 채널을 패킹하고 밉 블리딩 방지를 위해 UV 거터 확장을 적용합니다. |
| **Opacity / OpacityMask** | `TC_Grayscale` | **`false`** | **`TLCA_None`** | 단일 채널 마스크로 엄격하게 선형 상태를 유지합니다. |

### 드라이 런, 백업 및 소스 컨트롤

- **Dry Run:** 에셋을 수정하거나 dirty 상태로 만들지 않고 레시피를 검증하고 도메인 분할 결과를 미리 봅니다.
- **자동 백업:** 덮어쓰기 전에 기존 패키지를 `Saved/SwiftMergeBackups/<Timestamp>/`로 복사합니다.
- **안전 차단(Fail-Closed) 소스 컨트롤:** 기존 패키지를 체크아웃(`FCheckOut`)하고 새 패키지를 추가 표시(`MarkForAdd`)하며, 오프라인/구버전/충돌/잠금 파일과 활성 PIE/GC/저장 세션 중에는 작업을 차단하고 절대 자동 커밋하지 않습니다.

---

## Scene Router: HISM vs. Mesh Merge vs. Keep Nanite (+ 원클릭 Unmerge)

**`Window > Swift Merge → Scene Router`**를 열고 레벨 에디터에서 액터를 선택한 뒤 **Analyze Selection**을 클릭합니다. Swift Merge는 인스턴스 수, Nanite 플래그, 페인팅된 버텍스 컬러(`FStaticMeshComponentLODInfo::OverrideVertexColors`), 머티리얼 도메인을 평가합니다.

| 씬 패턴 | 권장 라우트 | 이유 |
| --- | --- | --- |
| 반복되는 동일 Static Mesh (개수 ≥ 임계값, 기본값 `3`) | **HISM** | `UHierarchicalInstancedStaticMeshComponent`로 변환하여 인스턴스별 컬링과 Nanite 호환성을 유지합니다. |
| 서로 다른 비 Nanite Static Mesh | **Mesh Merge** | 비파괴 `USwiftMergeRecipe`를 통해 드로우 콜과 머티리얼 슬롯을 통합합니다. |
| 소수의 Nanite Static Mesh | **Keep Nanite** | 병합 오버헤드 없이 Nanite 가상화 지오메트리를 그대로 유지합니다. |
| Skeletal Mesh 액터 | **Runtime Assembler** | 정적 병합/HISM을 적용할 수 없으므로 `USwiftModularMergeComponent`를 사용합니다. |
| 페인팅된 버텍스 컬러가 있거나 예외적인 액터 | **Review** | 변경 적용 전에 인스턴스별 커스텀 버텍스 페인트를 검토 대상으로 표시합니다. |

### 비파괴 HISM 및 원클릭 Unmerge

1. **Preview HISM:** `IMeshMergeUtilities`를 통한 읽기 전용 미리보기(월드를 절대 변경하지 않음).
2. **Apply HISM (Keep Originals):** 단일 `FScopedTransaction` 내에서 실행됩니다(완전한 **Ctrl+Z** 실행 취소/다시 실행 지원). `SwiftMerge_HISMGroup` 태그가 지정된 HISM 액터를 생성하고 원본을 삭제하는 대신 **`SwiftMerge_HiddenOriginal`** 태그로 숨깁니다.
3. **1-Click Unmerge (`UnmergeHiddenOriginals`):** 숨겨진 모든 원본을 복원하고 생성된 HISM 액터를 단일 실행 취소 가능한 트랜잭션으로 제거합니다.
4. **Create from Selection *(Recipe Baker 내)*:** 선택한 Static Mesh 액터를 피벗 중심의 `USwiftMergeRecipe`로 바로 변환합니다.

---

## 런타임 모듈러 어셈블러 (`USwiftModularMergeComponent`) 및 멀티플레이어

**`USwiftModularMergeComponent`**(`SwiftMergeRuntime`)는 서버 권한 리플리케이션, 공유 월드 VRAM 캐싱, 프레임 예산 기반 리빌드를 통해 런타임에 모듈러 `USkeletalMesh` 파츠를 조립합니다.

```cpp
// Server-authoritative slot updates (replicated to all clients via OnRep_Parts)
ModularMerge->SetPartBySlot(TEXT("Body"), BaseBodyMesh, {});
ModularMerge->SetPartBySlot(TEXT("Helmet"), SteelHelmetMesh, { GoldTrimMaterial });
ModularMerge->SetPartBySlot(TEXT("Backpack"), PackMesh, {}, TEXT("spine_03"));

ModularMerge->RemovePartBySlot(TEXT("Helmet"));
ModularMerge->ApplySkeletalRecipe(KnightLoadoutRecipe);
ModularMerge->OnMergeCompleted.AddDynamic(this, &AMyCharacter::OnCharacterMerged);
```

### 런타임 주요 기능

- **공유 월드 LRU 캐시 (`USwiftMergeCacheSubsystem`):** `bUseSharedCache = true`, `MaxCacheEntries = 64`. 여러 NPC의 로드아웃이 동일하면 **VRAM에 병합된 `USkeletalMesh` 1개를 공유**합니다.
- **프레임당 리빌드 예산:** `bUseFrameBudget = true`, `MaxRebuildsPerFrame = 2`. 대량 NPC 스폰 시에도 Game Thread에서 히치(hitch) 없이 여러 틱에 걸쳐 깔끔하게 처리됩니다.
- **리플리케이션 보안 강화:** `MaxReplicatedParts = 64` 상한 클램핑 및 `FSwiftMergePart::operator==` 무변경(no-op) 중복 제거.
- **전용 서버 고속 경로:** `bSkipMeshMergeOnDedicatedServer = true` 설정 시 기본 스켈레톤과 `UPhysicsAsset`은 유지하면서 GPU 메시 병합을 건너뜁니다.
- **확장성 및 소켓 부착 액세서리:** 컴파일된 `LODRenderData`에 맞춰 안전하게 클램핑되는 `StripTopLODs`와 리지드 액세서리용 `AttachSocket` + `RelativeTransform` 관리형 자식 컴포넌트를 지원합니다.
- **안전한 정리(Teardown):** `EndPlay` / `OnUnregister`에서 대기 중인 타이머를 취소하고, 예산 대기열의 리빌드를 제거하며, 관리형 자식 컴포넌트를 파괴합니다.

---

## 명시적 Morph Target 및 Chaos Cloth 정책

Unreal의 `FSkeletalMeshMerge`는 Morph Target이나 Chaos Cloth를 보존하지 못합니다. `USwiftModularMergeComponent`는 병합 가능한 모든 파츠(`GetMorphTargets()` 및 `HasActiveClothingAssets() || GetMeshClothingAssets()`)를 검사하고 명시적 정책을 적용합니다.

| 정책 프로퍼티 | 옵션 | 동작 |
| --- | --- | --- |
| `MorphPolicy` / `ClothPolicy` | **`RejectMerge`** *(기본값)* | 명확한 `LastError` 및 `OnMergeCompleted(false, ...)`와 함께 명시적으로 실패합니다. |
| `MorphPolicy` / `ClothPolicy` | **`FallbackToParts`** | **실제 런타임 폴백:** Part 0을 `TargetMeshComponent`의 포즈 리더로 설정하고 **`SetLeaderPoseComponent(TargetMeshComponent)`**를 통해 관리형 팔로워 `USkeletalMeshComponent`들을 생성하여 Morph Target과 Chaos Cloth를 모두 손상 없이 보존합니다(`RuntimeMode == FallbackParts`). |
| `MorphPolicy` / `ClothPolicy` | **`IgnoreMorphTargets`** / **`IgnoreClothing`** | 병합을 강행하는 명시적 선택 옵션(모프/클로스가 보존되지 않는다는 경고를 로그에 기록합니다). |

---

## 헤드리스 CI 커맨들릿 (`-run=SwiftMergeBake`)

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

| 플래그 | 설명 |
| --- | --- |
| `-Recipe=/Game/Path/To/Asset` | 단일 `USwiftMergeRecipe`를 대상으로 지정합니다. |
| `-AllRecipes` | Asset Registry를 스캔하여 모든 `USwiftMergeRecipe`를 처리합니다. |
| `-DryRun` | 에셋을 기록하지 않고 검증 및 도메인 계획만 수행합니다. |
| `-FailOnWarning` | 베이크 중 경고가 하나라도 발생하면 종료 코드 `1`로 종료합니다. |
| `-Report=<Path>` | Markdown 보고서를 기록합니다(기본값: `Saved/SwiftMergeBakeReport.md`). |

검증/베이크가 깨끗하게 완료되면 **`0`**을 반환하며, 필수 인자 누락, 로드/검증/베이크 오류, 보고서 기록 실패, 또는 `-FailOnWarning`에서의 경고 발생 시 **`1`**을 반환합니다.

---

## 자동화 테스트

Swift Merge에는 **14개의 Unreal Automation 테스트**(`SwiftMerge.*`, 에디터 전용 — Shipping 빌드에는 테스트 클래스가 포함되지 않음)가 포함되어 있습니다.

```powershell
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -ExecCmds="Automation RunTests SwiftMerge;Quit" `
  -NullRHI -Unattended -NoSplash -NoSound -StdOut -FullStdOutLogOutput
```

---

## 알려진 제한 사항 (1.0.0)

- 다중 도메인 Static Mesh 베이크는 호환되지 않는 블렌드 모드를 하나의 아틀라스에 강제로 합치는 대신 도메인별로 Static Mesh를 하나씩 출력합니다(`_Opaque`, `_Masked`, `_Translucent` 등).
- 스켈레탈 병합은 안전하지 않은 백그라운드 `UObject` 할당 대신 `USwiftMergeCacheSubsystem`의 공유 LRU 캐시와 프레임당 리빌드 예산을 사용하여 Game Thread에서 실행됩니다.
- 머티리얼/아틀라스 베이크는 에디터 및 CI 전용이며, 런타임은 스켈레탈 어셈블리와 `LeaderPose` 폴백에 집중합니다.
- 소스 컨트롤에 자동으로 커밋하지 않습니다.

---

## 지원

문제 보고와 질문에는 Fab 제품 페이지 또는 [amarante.dev](https://www.amarante.dev/)를 사용하십시오. Unreal Engine 버전, 타깃 플랫폼, 소스 컨트롤 프로바이더, 그리고 해당되는 경우 내보낸 `Saved/SwiftMergeBakeReport.md` 보고서를 함께 포함하십시오.

## 라이선스

Swift Merge는 **Fab Standard License**로 배포됩니다. 플러그인 내부의 `LICENSE.txt`와 <https://www.fab.com/legal>의 전체 약관을 참조하십시오.

## 개인정보

Swift Merge는 텔레메트리를 수집하지 않으며 자체적인 네트워크 요청을 하지 않습니다. 모든 베이크, 라우팅, 런타임 어셈블리는 로컬에서 실행되며, 소스 컨트롤 작업은 프로젝트에 설정된 Unreal Engine 프로바이더를 통해서만 수행됩니다.

## 변경 이력

### 1.0.0

- Unreal Engine 5.5+용 최초 Fab 릴리스 (`SwiftMergeRuntime` + `SwiftMergeEditor`).
- 셰이더 도메인 분할, BC5 노멀 및 선형 ORM 채널 보정, Dry Run, 백업, 안전 차단(fail-closed) 소스 컨트롤을 지원하는 비파괴 `USwiftMergeRecipe` 파이프라인.
- 실행 취소 가능한 HISM 및 원클릭 `Unmerge / Restore`를 지원하는 Scene Router (`HISM` vs `MeshMerge` vs `KeepNanite` vs `RuntimeAssembler`).
- 공유 `USwiftMergeCacheSubsystem` LRU 캐시, 프레임당 리빌드 예산, 명시적 Morph/Cloth 정책(`LeaderPose`를 통한 `FallbackToParts`), 헤드리스 `-run=SwiftMergeBake` CI 커맨들릿을 갖춘 리플리케이션 지원 `USwiftModularMergeComponent`.
