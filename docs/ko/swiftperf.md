# Swift Perf

**Version 1.0** · **License:** Fab Standard License (see `LICENSE.txt`)

> **기본 읽기 전용이며 정직한 영향 라벨을 제공합니다.** Swift Perf는 로드된 에디터 월드를 스캔해 GPU 및 CPU 비용 원인을 이해하기 쉬운 설명으로 보여줍니다. 근거 없는 "+X FPS" 보장을 만들어내지 않습니다. 최종 프레임 타임은 항상 뷰포트, `stat unit`, `ProfileGPU`, 또는 Unreal Insights에서 확인하십시오.

Swift Perf는 **Unreal Engine 5.5+**용 **에디터 전용** 씬 프로파일러입니다. Swift Clean이 미사용 에셋을 제거하고 Swift Pack이 유지할 에셋의 크기를 줄인다면, Swift Perf는 열려 있는 레벨을 감사하여 *지금 당장 프레임을 소모하고 있을 가능성이 높은 액터, 메시, 라이트 또는 머티리얼이 무엇이며, 가장 작고 안전한 수정 방법이 무엇인지*에 답합니다.

- Plugin type: Editor
- Loading phase: `Default`
- Module: `SwiftPerf`
- UI: Swift Suite hub (`SortOrder = 3`) + `Window > Swift Perf`
- Data: `Saved/SwiftPerfReports/` (Markdown + CSV), `EditorPerProjectUserSettings` (프리셋 및 무시된 키)

---

## 요구 사항

- Unreal Engine **5.5** (Windows 에디터; `BuildPlugin -StrictIncludes`로 검증됨).
- 에디터 전용: Shipping 빌드에는 런타임 모듈이 전혀 쿡되지 않습니다.
- 소스 컨트롤은 선택 사항입니다. 활성화되어 있으면 Swift Perf는 활성 엔진 프로바이더(SVN, Perforce 또는 Git)를 사용하며, 오프라인이거나 잠겨 있을 때는 안전 차단(fail-closed) 방식으로 동작하고 절대 커밋하지 않습니다.

## 설치

### Fab에서

1. Fab에서 Swift Perf를 받아 라이브러리에 추가합니다.
2. Epic Games Launcher에서 Unreal Engine 5.5용으로 설치하거나, 에디터 내부의 Fab 플러그인에서 프로젝트에 추가합니다.
3. 프로젝트를 열고 **Edit > Plugins**에서 **Swift Perf**를 활성화합니다.
4. 에디터를 재시작합니다.

### 소스에서 설치

1. `SwiftPerf` 폴더를 `<YourProject>/Plugins/`로 복사합니다.
2. **Edit > Plugins**에서 **Swift Perf**를 활성화하고 에디터를 재시작합니다.
3. 에디터가 플러그인 컴파일을 요청하면 에디터 타깃을 빌드합니다.

## Swift Perf 열기

- **Window > Swift Perf**
- **Swift Suite** 허브의 **Swift Perf** 탭

## 빠른 시작

1. 검사하려는 레벨을 열고 관심 영역으로 뷰포트를 이동합니다.
2. **Scan Scene**을 클릭합니다. Swift Perf는 에디터를 멈추거나 언로드된 World Partition 셀을 강제로 열지 않고, 로드된 에디터 월드를 시간 분할 청크(틱당 최대 512개 액터, `FrameBudgetMs` 이내)로 스캔합니다.
3. **Category**(`Lighting`, `Geometry`, `Materials`, `Tick`, `Collision`), **Severity**(`Critical`, `Warning`, `Info`), 또는 검색어(규칙 ID, 액터, 메시, 머티리얼 이름)로 진단 항목을 좁힙니다.
4. 아무 행이나 선택해 **문제가 되는 이유**, 수집된 근거, 정확한 대상 액터 또는 컴포넌트를 확인합니다.
5. **Focus in viewport**를 클릭해 모든 대상을 선택하고 프레이밍하거나, **Focus next**로 여러 대상을 액터 하나씩 순회합니다.
6. **VIEWPORT** 버튼(`Lit`, `Shader`, `Light`, `Overdraw`)으로 디버그 시각화 버퍼를 검사하고 한 번의 클릭으로 일반 셰이딩으로 돌아갑니다.
7. 개별 수정을 적용하거나 **Apply safe (N)**을 클릭해 배치 적용이 안전한 모든 인스턴스 수정을 단일 실행 취소 가능한 트랜잭션(`Ctrl+Z`)으로 적용합니다.
8. 픽셀 셰이더 명령 수와 텍스처 샘플러 수가 필요할 때만 **Deep materials**를 실행하십시오. 셰이더 컴파일이 발생할 수 있으며, 취소해도 이전 결과는 그대로 유지됩니다.
9. **Export**로 Markdown + CSV 스냅샷을 내보내거나 **Copy report**로 Markdown을 클립보드에 바로 복사합니다.

## 실시간 프레임 헤더

상단 배너는 5 Hz 주기로 실시간 에디터 지표를 샘플링합니다.

| 칩 | 의미 |
| --- | --- |
| `FRAME` | 총 프레임 타임(ms) 및 FPS |
| `GAME` | Game Thread 시간(ms) |
| `RENDER` | Render Thread 시간(ms) |
| `GPU` | GPU 프레임 타임(ms) (사용 불가 시 `N/A`, 예: NullRHI) |
| `BOTTLENECK` | 예상 프레임 병목 구간(`Game`, `Render`, `GPU`, 또는 `Balanced`) |

또한 실시간 프로젝트 렌더링 플래그인 **Lumen**, **Virtual Shadow Maps (VSM)**, **Nanite**(`ON` / `OFF`)도 함께 표시합니다.

## 진단 항목

### 라이팅, Lumen, Virtual Shadow Maps

| 규칙 | 진단 내용 | 제안 수정 |
| --- | --- | --- |
| `LGT-001` | 겹치는 로컬 그림자 투사 라이트 (가로등 연쇄 체이닝 없이 직접적인 로컬 중첩 클러스터만 감지하며, `ELightUnits` 간 단위 안전 비교로 가장 약한 라이트 선택) | 가장 약한 라이트의 그림자 비활성화 |
| `LGT-002` | 동적 그림자를 투사하는 소형 로컬 라이트 (`< SmallLightRadiusCm`) | 그림자 비활성화 |
| `LGT-003` | 정적 라이팅이 활성화된 상태에서 동적 그림자를 투사하는 Stationary 라이트 | 라이트 모빌리티 검토 |
| `LGT-004` | Lumen Surface Cache에 반영되는 대형 가시 `UStaticMeshComponent` 프리미티브 (Lumen GI가 활성화된 경우에만 검사) | 동적 간접 라이팅 비활성화 |
| `LGT-005` | Volumetric Fog 그림자를 투사하는 로컬 라이트 (`bCastVolumetricShadow`) | 볼류메트릭 그림자 비활성화 |

### 지오메트리 및 Nanite

| 규칙 | 진단 내용 | 제안 수정 |
| --- | --- | --- |
| `GEO-001` | Nanite나 LOD가 없는 하이폴리 메시 | Nanite 활성화 (호환 및 쓰기 가능 시) 또는 메시 에디터 열기 |
| `GEO-002` | Cull Distance가 없는 소형/대량 인스턴싱 메시 (월드 공간 바운드 기준 컬링되지 않은 컴포넌트별 평가) | Cull Distance 설정 (ISM/HISM 지원) |
| `GEO-003` | 호환되지 않는 머티리얼 블렌드 모드, 도메인 또는 셰이딩 모델로 인해 차단된 Nanite (UE 5.5 `Nanite::IsSupported*`) | 머티리얼 검토 / LOD 유지 |
| `GEO-004` | 매우 작은 메시에 활성화된 Nanite | Nanite 사용 검토 |
| `GEO-005` | 고정 LOD에 잠긴 컴포넌트 (`ForcedLodModel > 0`; `MinLOD`는 오탐하지 않음) | 강제 LOD 검토 |
| `GEO-006` | 모든 거리에서 평가되는 World Position Offset (실시간 `MaterialUsesWorldPositionOffset_GameThread()`) | WPO 비활성화 거리 설정 |
| `GEO-007` | 정적 라이팅 + Shadow Maps와 충돌하는 Nanite | 라이팅 파이프라인 검토 |

### 머티리얼 및 셰이더

| 규칙 | 진단 내용 | 모드 |
| --- | --- | --- |
| `MAT-001` | 높은 픽셀 셰이더 명령 수 | 선택 실행 **Deep materials** |
| `MAT-002` | 높은 텍스처 샘플러 수 | 선택 실행 **Deep materials** |
| `MAT-003` | 겹치는 반투명(Translucent) 머티리얼 (바운드 기반 중첩 감지) | 빠른 스캔 |
| `MAT-004` | Pixel Depth Offset (PDO) 사용 | 빠른 스캔 |
| `MAT-005` | Subsurface 셰이딩 사용 | 빠른 스캔 |

**Deep materials**는 머티리얼별 진행률 표시줄과 취소 지원을 포함하여 `UMaterialEditingLibrary::GetStatistics`를 실행합니다. 취소하더라도 이전 머티리얼 진단 결과는 손상 없이 유지됩니다.

### 유휴 Tick 및 콜리전

| 규칙 | 진단 내용 | 제안 수정 |
| --- | --- | --- |
| `CPU-001` | `AActor`를 직접 상속하며 전체 Blueprint 계층에 연결된 `ReceiveTick` 로직이 없는 Blueprint 클래스 (`APawn`, `APlayerController`, `AGameModeBase` 같은 게임플레이 핵심 클래스는 절대 배치 비활성화하지 않음) | Tick 비활성화 (비핵심 액터에 `bSafeForBatch`) |
| `CPU-002` | `TickInterval == 0`인 비핵심 게임플레이 Blueprint 액터 | Tick Interval 설정 |
| `CPU-003` | 활성 충돌 컴포넌트가 있는 상태에서 `CTF_UseComplexAsSimple` 콜리전을 사용하는 무거운 메시 (`NoCollision` 컴포넌트는 건너뜀) | 메시 에디터 열기 |
| `CPU-004` | `NoCollision` 상태이거나 인스턴스가 100개를 초과하는 HISM 컴포넌트에서 활성화된 `GenerateOverlapEvents` | 오버랩 이벤트 비활성화 |

## 필터링, 뷰포트 포커스 및 뷰 모드

- **카테고리 바:** `All`, `Lighting`, `Geometry`, `Materials`, `Tick`, `Collision` — 무시된 항목을 제외한 `O(1)` 캐시 카운터를 제공합니다.
- **심각도 필터:** `Any severity`, `Critical`, `Warning`, `Info`.
- **미리보기 행:** UI 검사를 위한 샘플 진단 항목입니다. Preview를 끄면 실제 스캔 결과가 자동으로 복원됩니다.
- **Focus in viewport / Focus next:** 진단 항목의 모든 액터를 한 번에 프레이밍하거나 하나씩 순회합니다.
- **뷰 모드:** `GEditor->GetLevelViewportClients()`로 활성 `FLevelEditorViewportClient`를 안전하게 찾아 **Lit**, **Shader**, **Light**, **Overdraw**를 전환합니다.

## 수정, 프리셋 및 안전 장치

- **인스턴스 수정:** 동적 그림자, 볼류메트릭 그림자, 액터 Tick, Tick 간격, Cull Distance, 오버랩 이벤트, Lumen 동적 간접 라이팅, WPO 비활성화 거리에 `FScopedTransaction` + `Modify()`를 사용합니다.
- **단일 트랜잭션 배치 적용:** **Apply safe (N)**은 무시된 항목을 건너뛰고, 소스 컨트롤 사전 검사를 일괄 1회 수행한 뒤, 적용 가능한 모든 수정을 단일 `FScopedTransaction`으로 감싸 한 번의 `Ctrl+Z`로 전체 배치를 되돌릴 수 있게 합니다.
- **Nanite 호환성 게이트 (에셋 레벨):** 소스 컨트롤 체크아웃을 요청하기 **전에** `Renderer->bNanite`를 확인하고, 읽기 전용 `/Engine/`, `/Script/` 및 일시(transient) 에셋을 차단하며, UE 5.5 `Nanite::IsSupported*` 머티리얼 규칙과 정적 라이팅 + Shadow Maps 충돌 여부를 검사합니다. 또한 모든 인스턴스에 영향을 미친다는 명시적 확인 경고를 표시합니다.
- **비파괴 검사:** `OpenMeshEditor`는 콜리전 또는 읽기 전용 메시 진단 항목에 대해 에셋을 변경하거나 항목을 숨기지 않고 Static Mesh Editor를 엽니다.
- **에디터 안전 가드:** PIE/SIE 실행 중, 패키지 저장 중 또는 가비지 컬렉션 중에는 스캔, Deep materials 스캔, 수정 적용이 자동으로 차단됩니다. 새 레벨을 열거나 PIE에 진입하면 진행 중인 스캔이 취소되고 오래된 씬 참조가 자동으로 무효화됩니다.
- **소스 컨트롤:** Game Thread에서 정규화된 전체 경로(`FPackageName::DoesPackageExist`)로 안전 차단(fail-closed) 검사를 수행합니다. 오프라인 프로바이더, 알 수 없거나 최신이 아닌 상태, 충돌, 다른 사용자의 체크아웃, 읽기 전용 파일을 차단하며 절대 커밋하지 않습니다.
- **프리셋:** 툴바에서 **Conservative**, **Balanced**, **Aggressive** 임계값 프리셋을 순환하거나 **Project Settings > Plugins > SwiftPerf**에서 모든 임계값을 직접 조정할 수 있습니다.

## 보고서 및 무시된 항목

- **Ignore / Clear ignored (N):** 무시된 진단 키는 `EditorPerProjectUserSettings`에 영구 저장되며 카운트, 필터, 보고서, **Apply safe**에서 제외됩니다. 언제든 **Clear ignored (N)**을 클릭하면 다시 스캔하지 않고도 숨겨진 행을 즉시 복원할 수 있습니다.
- **Copy report / Export:** Markdown을 클립보드에 복사하거나 `Saved/SwiftPerfReports/` 아래에 동일한 내용의 `.md` 및 `.csv` 파일을 내보냅니다.

## 생성되는 파일

| 경로 | 용도 |
| --- | --- |
| `Saved/SwiftPerfReports/SwiftPerf_<timestamp>.md` | 내보낸 Markdown 씬 보고서 |
| `Saved/SwiftPerfReports/SwiftPerf_<timestamp>.csv` | 스프레드시트 및 분류 작업용으로 내보낸 CSV 테이블 |

## 문제 해결

### 스캔 또는 수정 시 에디터가 사용 중(busy)이라고 표시됨

스캔이나 수정 적용 전에 Play In Editor / Simulate In Editor를 중지하고 패키지 저장이나 가비지 컬렉션이 끝날 때까지 기다리십시오.

### Enable Nanite 대신 "Open mesh editor"가 표시됨

**Project Settings > Rendering**에서 Nanite가 비활성화되어 있거나, 대상 메시가 제자리에서 수정할 수 없는 읽기 전용 `/Engine/` 에셋일 수 있습니다. 메시를 `/Game/`으로 복제하거나 Static Mesh Editor에서 표준 LOD를 구성하십시오.

### Deep materials 실행이 오래 걸림

셰이더 통계를 읽을 때 캐시되지 않은 머티리얼의 셰이더 컴파일이 트리거될 수 있습니다. 진행률 대화상자에서 언제든 **Cancel**을 클릭할 수 있으며, 이전 결과는 그대로 유지됩니다.

## Swift Perf가 하지 않는 것

- FPS 상승을 보장하거나 근거 없는 밀리초 절감치를 만들어내지 않습니다.
- 1.0에서는 Unreal Insights `.utrace` 파일을 파싱하지 않습니다.
- 액터별 GPU 또는 CPU 타이밍을 측정하지 않습니다.
- 언로드된 World Partition 셀을 강제로 로드하지 않습니다.
- 머티리얼, 콜리전 에셋 또는 `/Engine/` 메시를 자동으로 재작성하지 않습니다.
- Unreal Insights, `stat unit`, `ProfileGPU`를 대체하지 않습니다.

## 지원

문제 보고와 질문에는 Fab 제품 페이지 또는 [amarante.dev](https://www.amarante.dev/)를 사용하십시오. Unreal Engine 버전, 맵 이름, 소스 컨트롤 프로바이더, 그리고 내보낸 Markdown/CSV 보고서를 함께 포함하십시오.

## 라이선스

Swift Perf는 **Fab Standard License**로 배포됩니다. 플러그인 내부의 `LICENSE.txt`와 <https://www.fab.com/legal>의 전체 약관을 참조하십시오.

## 개인정보

Swift Perf는 텔레메트리를 수집하지 않으며 자체적인 네트워크 요청을 하지 않습니다. 모든 분석은 로컬에서 실행되며, 소스 컨트롤 작업은 프로젝트에 설정된 Unreal Engine 프로바이더를 통해서만 수행됩니다.

## 변경 이력

### 1.0

- Unreal Engine 5.5+용 최초 Fab 릴리스.
- 병목 구간 및 Lumen/VSM/Nanite 프로젝트 플래그를 표시하는 실시간 Frame/Game/Render/GPU 헤더.
- 라이팅(`LGT-001..005`), 지오메트리/Nanite(`GEO-001..007`), 머티리얼(`MAT-001..005`), CPU Tick/콜리전(`CPU-001..004`) 전반의 21개 규칙을 갖춘 GC 안전 시간 분할 씬 스캐너.
- 카테고리, 심각도, 텍스트 필터링, `Focus in viewport` + `Focus next`, 안전한 `Lit`/`Shader`/`Light`/`Overdraw` 뷰 모드, `Clear ignored`, 프리셋, Markdown/CSV 내보내기.
- 트랜잭션 기반 인스턴스 수정, 단일 트랜잭션 배치 **Apply safe**, UE 5.5 Nanite 호환성 매트릭스, 안전 차단(fail-closed) 소스 컨트롤 사전 검사.
