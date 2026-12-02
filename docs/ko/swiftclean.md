# Swift Clean

**Version 1.0** · **License:** Fab Standard License (see `LICENSE.txt`)

> **첫 정리 작업 전에:** 프로젝트를 백업하거나 소스 컨트롤에 포함되어 있는지 확인하십시오.
> "Safe to clean"은 Asset Registry를 근거로 한 제안일 뿐 보장이 아닙니다.
> Swift Clean은 런타임에 동적으로 로드되는 에셋을 볼 수 없습니다.
> 30일 휴지통은 두 번째 안전망이며 백업이 아닙니다.

Swift Clean은 Unreal Engine 5.5, 5.7, 5.8용 **에디터 전용** 플러그인입니다.
사용되지 않는 에셋을 찾아 복구 가능한 30일 휴지통으로 옮기고, 안전하게 복원하며,
중복을 탐지하고 긴 경로와 숨겨진 리다이렉터를 감사합니다.

- Plugin type: Editor
- Loading phase: `Default` (needed for `-run=SwiftCleanAudit`)
- Module: `SwiftClean`
- UI: Swift Suite hub + Swift Clean sub-tabs (Cleanup, Trash, Duplicates, Audit)
- Data: `Saved/SwiftCleanTrash/`, `Saved/SwiftCleanReports/`

---

## 요구 사항

- Unreal Engine 5.5, 5.7 또는 5.8 (Windows 에디터에서 테스트되었으며 5.6은
  테스트하지 않았습니다).
- Windows 에디터 (플러그인은 에디터 전용입니다).
- 소스 컨트롤은 선택 사항입니다. 활성화하면 엔진의 활성 프로바이더인
  SVN, Perforce 또는 Git이 사용됩니다.

## 설치

### Fab에서

1. Fab에서 Swift Clean을 받아 라이브러리에 추가합니다.
2. Epic Games Launcher에서 Unreal Engine 5.5, 5.7 또는 5.8용으로 설치하거나,
   에디터 내부의 Fab 플러그인에서 프로젝트에 추가합니다.
3. 프로젝트를 열고 **Edit > Plugins**에서 **Swift Clean**을 활성화합니다.
4. 에디터를 재시작합니다.

### 소스에서 설치

1. `SwiftClean` 폴더를 `<YourProject>/Plugins/`로 복사합니다.
2. **Edit > Plugins**에서 **Swift Clean**을 활성화하고 에디터를 재시작합니다.
3. 에디터가 플러그인 컴파일을 요청하면 에디터 타깃을 빌드합니다.

## 빠른 시작 (5분)

1. 첫 정리 작업 전에 프로젝트를 백업하거나 커밋합니다.
2. **Window > Swift Clean**을 엽니다.
3. 첫 확인이라면 **Entire Content**를 체크된 상태로 둡니다.
4. **Scan**을 클릭합니다. 실행 중에는 **Cancel**을 사용하거나 탭을 닫아 취소할 수 있습니다.
5. **Disk** 기준으로 정렬해 가장 큰 행들을 살펴봅니다. 오른쪽 패널에
   썸네일, 경로, 날짜, 직접 참조가 표시됩니다.
6. 명백히 사용되지 않는 **closed group**만 선택합니다. 경고 아이콘이
   나타나면 마우스를 올려 사유를 읽은 뒤 삭제하십시오.
7. 휴지통 버튼을 클릭하고 확인한 뒤 **Trash** 탭을 확인합니다.
8. 즉시 손실되는 것은 없습니다. 파일은 `Saved/SwiftCleanTrash/`에 30일 동안
   남습니다. 필요하면 Trash 탭에서 복원하십시오.
9. 소스 컨트롤 클라이언트에서 결과를 검토하고 커밋합니다.

긴 경로나 리다이렉터만 감사하려면 **Audit Max Path**로 바로 이동해 **Scan**을
클릭하십시오.

## 결과 읽는 방법

- **Orphan**은 Asset Registry가 선택한 범위 안에서 활성 참조자를 찾지 못했다는
  뜻입니다. 명령이 아니라 제안입니다. 에셋은 문자열, 데이터 테이블, 콘솔 명령으로
  동적으로 로드될 수 있습니다.
- **Build Reachability**는 다른 질문에 답합니다. "이 에셋이 쿡될 맵에 도달하는가?"
  패키징 전에 사용하면 서로를 참조하지만 출시되는 맵에는 도달하지 않는 고립된
  섬 전체를 찾을 수 있습니다.
- **Safe to clean**은 스캔 시점에 Asset Registry 참조자, `Source/`/`Config/`
  이름 일치, 다른 사용자의 체크아웃이 모두 발견되지 않았다는 뜻입니다.
  제안일 뿐 보장은 아닙니다.
- **Ref in C++/INI**는 에셋 이름이 `Source/` 또는 `Config/`에 나타난다는
  뜻입니다. 이름 변경이나 삭제가 코드를 망가뜨릴 수 있어 Swift Clean이 차단합니다.
- **Locked: user**는 다른 사람이 활성 소스 컨트롤 프로바이더에서 해당 파일을
  체크아웃했다는 뜻입니다. 그 사람을 기다리십시오.
- **Disk**는 패키지와 사이드카 파일의 합계입니다.
- **Warning**은 오늘 삭제가 실패할 수 있는 정확한 사유를 담은 삼각형 아이콘입니다.

## 스캔이 볼 수 없는 것

스캔은 Asset Registry 그래프와 `Source/`, `Config/`의 이름 검색을 사용합니다.
다음은 볼 수 없습니다.

- 문자열, 콘솔 명령, 데이터 테이블, Blueprint/C++의 `LoadObject` 호출로
  동적으로 로드되는 에셋;
- Asset Manager, Game Features 또는 커스텀 에셋 매니저가 런타임에 등록하며
  참조가 Asset Registry에 저장되지 않는 에셋;
- 스캔 폴더에 해당 마운트 지점을 추가하지 않은 다른 플러그인 마운트 지점의
  콘텐츠 (기본 범위는 `/Game`입니다);
- 에셋 이름을 포함하지 않는 코드가 만든 참조.

`Source/`/`Config/` 검사는 부분 문자열 검사를 포함한 이름/토큰 일치이며 전체
C++ 참조 그래프가 아닙니다. 따라서 흔한 에셋 이름은 실제로 사용되지 않아도
사용 중으로 보고될 수 있고, 동적 참조는 놓칠 수 있습니다.

`__ExternalActors__`와 `__ExternalObjects__` 패키지는 항상 건너뜁니다.

## 프로젝트 호환성

- **World Partition / One File Per Actor:** 외부 액터 및 오브젝트 패키지는
  건너뛰고, 메인 레벨 패키지는 정상적으로 스캔합니다.
- **Level Instances:** 참조는 소유 레벨 패키지를 통해 보이지만, 런타임 인스턴싱은
  여전히 동적 참조를 숨길 수 있습니다. 삭제 전에 경고를 검토하십시오.
- **플러그인 콘텐츠:** 해당 마운트 지점을 폴더 범위에 추가한 경우에만
  스캔합니다. 기본 범위는 `/Game`입니다.
- **Blueprint 전용 프로젝트:** 지원합니다. 플러그인은 에디터 전용이며 게임 C++
  모듈이 필요하지 않습니다.
- **`Source/`가 없는 프로젝트:** 지원합니다. 코드/설정 이름 검사는 검사할 소스
  파일이 없을 뿐입니다.
- **소스 컨트롤:** SVN은 심층적으로 검증되었고, Perforce와 Git은 같은
  프로바이더 API를 사용합니다. [소스 컨트롤 프로바이더](#소스-컨트롤-프로바이더)를
  참조하십시오.

## 일반적인 워크플로

| 목표 | 단계 |
|---|---|
| Fab 팩을 임포트한 뒤 폴더 정리 | **Entire Content**를 끄고 폴더를 입력한 뒤 **Scan**, 불필요한 항목을 선택하고 휴지통으로 이동 |
| 서로를 참조하는 미사용 에셋 찾기 | Settings에서 **Build Reachability**를 켜고 **Scan** |
| Windows에서 실패하는 패키지 준비 | **Audit Max Path**, **Scan**, 260자를 넘는 경로 수정 |
| 보이지 않는 리다이렉터 제거 | **Audit Max Path**, **Fix All** |
| 삭제한 에셋 복구 | **Trash**에서 행을 선택하고 우클릭 후 **Restore** |
| 중복 에셋 찾기 | **Duplicates**, **Scan**, **Consolidate** |
| 정리 보고서 생성 | **document icon**을 클릭하고 경로를 선택한 뒤 `.md`/`.csv` 첨부 |


## Swift Clean 열기

다음 중 하나를 사용하십시오.

- **Window > Swift Clean**
- Level Editor **Assets** 툴바의 **Swift Clean** 버튼
- Content Browser 컨텍스트 메뉴의 **Swift Clean** 서브메뉴
- 노마드 탭은 다른 에디터 탭처럼 도킹할 수 있습니다.

### Swift Suite 허브

창은 **SWIFT SUITE** 바에서 열립니다. 제품군의 공식 플러그인마다 고정된
슬롯이 있습니다.

| 순서 | 플러그인 | 역할 |
|---:|---|---|
| 1 | Swift Clean | 프로젝트 및 에셋 정리 도구 |
| 2 | Swift Pack | 에셋 및 쿡 최적화 도구 |
| 3 | Swift Perf | 씬 및 Lumen 프로파일러 |
| 4 | Swift Data | 대량 DataAsset 및 테이블 편집기 |
| 5 | Swift Lock | 뷰포트 소스 컨트롤 오버레이 |

> **이 제품에는 Swift Clean만 포함되어 있습니다.** Swift Pack, Swift Perf,
> Swift Data, Swift Lock은 향후 별도로 판매될 도구의 자리 표시자입니다.
> 비활성화 및 잠금 상태이며, Swift Clean의 어떤 부분도 이들에 의존하지 않습니다.

탭은 `IModularFeatures`(`"SwiftSuiteTab"`)를 통해 등록된 `ISwiftSuiteTabFeature`
구현이 제공합니다. 설치된 플러그인은 활성화되어 선택할 수 있고, 설치되지 않은
플러그인은 자물쇠 아이콘과 함께 회색으로 표시되며 해당 플러그인의 역할을
설명하는 툴팁이 붙습니다. 기능이 등록되거나 해제되면 허브가 새로 고쳐집니다.
기본적으로 Swift Clean 콘텐츠가 선택된 상태로 시작합니다.

### 레이아웃

창은 전체 너비의 세 행, 즉 **header**, **content**, **footer**를 사용합니다.

1. **Header:** `SWIFT CLEAN`(에서 `CLEAN` 부분은 청록색), 구분선, 왼쪽의
   `Safe Project Cleaner` 부제목, 오른쪽의 **Export**, **Filters**,
   **Settings**.
2. **Tabs:** **Cleanup**, **Duplicates**, **Audit Max Path**, **Trash**.
3. **Content:** 크기 조절 가능한 두 개의 열.
   - **왼쪽 (70%)**: KPI 카드, 스캔 컨트롤, 필터, 결과 테이블.
   - **오른쪽 (30%)**: 썸네일, 요약, 그리고 펼칠 수 있는 **Feature Group**,
     **Group Information**, **Group Packages**, **Dependencies** 섹션을 담은
     단일 세로 스크롤 영역.
4. **Footer:** 왼쪽에 스캔 결과, 오른쪽에 스캔 소요 시간.

열 사이의 구분선을 드래그하면 비율이 바뀝니다. 미리보기는 패널에 맞춰
크기가 조정되고, 3D 메시는 에디터 썸네일 렌더러가 프레이밍하므로 작은 소품도
잘 보입니다. 창이 좁아지면 탭 버튼이 다음 행으로 넘어갑니다.

### Content Browser 단축 기능

Content Browser에서 에셋을 우클릭하고 **Swift Clean** 서브메뉴를 엽니다.

| 항목 | 동작 |
|---|---|
| **Move to Safe Trash (30 days)** | 선택한 에셋을 삭제하기 전에 휴지통으로 복사하는 것을 확인 후 수행 |
| **Add to Team Whitelist** | 선택한 에셋의 폴더를 `Config/DefaultSwiftClean.ini`에서 보호 |

폴더 트리에서 폴더(또는 여러 폴더)를 우클릭하고 **Swift Clean** 서브메뉴를
엽니다.

| 항목 | 동작 |
|---|---|
| **Audit this Folder** | Swift Clean을 열고 해당 폴더에 대한 스캔을 시작 |
| **Add to Team Whitelist** | 선택한 폴더를 팀 전체에 대해 보호 |

이 항목들은 창과 동일한 안전 파이프라인을 사용합니다. 화이트리스트/메인 맵은
여전히 차단되며 소스 컨트롤도 존중됩니다.

### KPI 카드

왼쪽 열 상단에는 네 개의 실시간 카드가 표시됩니다.

| 카드 | 의미 |
|---|---|
| Recoverable Disk | 현재 미사용 결과의 총 디스크 크기 (`B`, `KB`, `MB`, `GB`) |
| Orphan Assets | 현재 사용되지 않는 것으로 판단된 에셋 수 |
| Trash Items | 현재 30일 휴지통에 있는 항목 수 |
| SVN / Redirectors | 소스 컨트롤 상태(`SVN ON`/`SVN OFF`)와 마지막 감사에서 발견된 리다이렉터 수 |

이 카드들은 스캔, 이동, 복원, 경로 감사 후에 갱신됩니다.

### 검사 패널

오른쪽 열(기본 30%)은 전체가 스크롤되며 선택한 에셋을 표시합니다.

- 패널 크기에 맞춰 조정되는 썸네일 (`FAssetThumbnailPool`);
- 경로, 클래스, 표시용 타입, 디스크 크기, 최종 수정 날짜;
- **Status**, **Risk**, **Confidence**;
- 기본적으로 접혀 있는 네 개의 펼침 섹션:
  - **Feature Group** — 그룹 이름과 그룹 ID;
  - **Group Information** — 그룹 크기, 구성원, 타입 구성;
  - **Group Packages** — 해당 그룹의 처음 연결된 패키지들;
  - **Dependencies** — 직접 **Used by** 및 **Depends on** 목록.

휴지통 항목의 경우 같은 패널에 기록된 메타데이터, `In Trash` 상태, 삭제 시점에
기록된 패키지가 표시됩니다.

덕분에 `MI_Wall_04_Inst` 같은 이름을 확인하려고 창을 나갈 필요가 없습니다.

---

## 정리(Cleanup)

### 스캔 실행

1. **Entire Content**를 선택하거나 `/Game/Props, /Game/Maps`처럼 폴더를 하나
   이상 입력합니다.
2. **Scan**을 클릭합니다. 스캔 중에는 **Cancel** 버튼이 활성화되며, Swift Clean
   탭을 닫아도 취소됩니다.
3. 스캔은 백그라운드에서 실행됩니다. 진행 바는 하단에 있고 유휴 상태에서는
   숨겨지며, 푸터에 결과와 스캔 소요 시간이 표시됩니다.
4. 둥근 에디터 검색 스타일의 필터 상자로 에셋 이름이나 패키지 경로를
   검색합니다.

스캔은 디스크의 에셋을 수집하고 다음을 평가합니다.

- 하드 및 소프트 패키지 참조자;
- 소스 컨트롤 체크아웃 상태;
- `Source/`와 `Config/`의 코드/설정 참조;
- 보호된 맵과 Ignored Folders;
- `.uasset`/`.umap`, `.uexp`, `.ubulk`, `.uptnl`을 포함한 디스크 크기.

### 결과 테이블

| 열 | 의미 |
|---|---|
| Preview | 타입 아이콘, 카테고리 색으로 착색 |
| Name | 에셋 이름 |
| Type | 표시용 타입: Static Mesh, Blueprint, Texture, Material, ... |
| Path | 긴 패키지 경로, 예: `/Game/Props/Crate` |
| Disk | 디스크 상의 패키지 + 사이드카 총 크기 (`B`, `KB`, `MB`, `GB`) |
| Source Control | 채워진 배지: `Safe to clean`, `Ref in C++/INI`, `Locked: user` |
| Warning | 삭제가 실패할 수 있는 사유를 담은 삼각형 아이콘, `MAX_PATH`에 근접하거나 초과한 경로 포함 |

행은 타입 아이콘 슬롯을 포함해 헤더와 동일한 열 비율을 사용하므로 크기를
조절해도 이름, 타입, 경로, 배지가 정렬된 상태로 유지됩니다.

열은 드래그할 수 있습니다. 두 헤더 사이의 구분선을 잡으면 됩니다. 헤더를
클릭하면 정렬이 순환합니다. 오름차순, 내림차순, 원래 순서. 정렬은 **Name**,
**Path**, **Disk**, **Source Control**에서 사용할 수 있습니다.

### 모든 테이블 필터링

모든 테이블(Cleanup, Trash, Duplicates, Audit)에는 네이티브 스타일 검색 상자가
있습니다. 공백으로 구분한 단어를 입력하면 모두 포함해야 하며, `-`를 붙이면
제외합니다.

```text
texture /game/props -anim
```

탐색 행의 깔때기 아이콘은 에셋 타입별 체크박스가 있는 **Filters**를 엽니다
(`Static Mesh`, `Texture`, `Blueprint`, `Material`, ...). 타입을 해제하면 모든
테이블에서 숨겨지고, **Reset Filters**로 모든 타입이 돌아옵니다.

검색은 표시되는 모든 필드를 확인합니다. 이름, 경로, 클래스, 표시용 타입,
SVN 상태, 경고 텍스트, 크기, 그리고 Audit에서는 리다이렉터/길이 텍스트.
따라서 테이블을 벗어나지 않고 "잠기지 않은 /Game/Props 아래의 모든 텍스처"처럼
필터링할 수 있습니다.

### 다중 선택

모든 Cleanup 행은 체크박스로 시작하며, 헤더에는 삼상 체크박스가 있습니다.

- **checked** — 표시된 모든 행이 선택됨;
- **dash** — 일부 표시된 행이 선택됨;
- **empty** — 표시된 행이 선택되지 않음.

헤더를 클릭하면 현재 표시된(필터와 정렬이 적용된) 모든 행을 선택하거나
해제합니다. 목록에서 Ctrl/Shift 다중 선택도 동작합니다.

### 상태 배지

- 🟢 **Safe to clean** — 활성 참조가 발견되지 않음.
- 🟡 **Ref in C++/INI** — 이름이 `Source/` 또는 `Config/`에서 발견됨.
- 🔴 **Locked: user** — 다른 사용자가 활성 프로바이더에서 파일을 체크아웃함.

배지는 상태 색을 사용하는 채워진 사각형이며 흑/백 텍스트 대비가 자동으로
적용됩니다. 목록은 가상화된 `SListView`로, 매우 큰 프로젝트를 염두에 두고
설계되었습니다.

### Build Reachability 모드

**Settings**(톱니바퀴 아이콘)에서 **Build Reachability (packaging maps)**를
활성화하면 **Project Settings > Packaging**에 설정된 맵(`MapsToCook`,
`DirectoriesToAlwaysCook`, `bCookAll`)과 기본 맵에서 스캔을 시작합니다.

이 루트들에서 도달할 수 없는 에셋은 서로를 참조하더라도 미사용으로
보고됩니다. 이로써 Material과 네 개의 Texture를 참조하지만 어떤 출시 맵에서도
사용되지 않는 오래된 Blueprint 같은 고립된 섬을 찾을 수 있습니다.

### 빈 폴더 정리

**Settings**(톱니바퀴 아이콘)에서 **Remove empty folders after cleanup**을
활성화하면 이동 후 `Content/` 아래의 빈 디렉터리를 제거합니다. 이 정리는 소스
컨트롤을 존중합니다. 관리 중인 디렉터리는 `FDelete`로 삭제하고, 관리되지 않는
빈 디렉터리는 로컬에서 제거합니다. `__ExternalActors__`, `__ExternalObjects__`,
`.svn`은 건너뜁니다.

### 경고 아이콘

Swift Clean이 이미 삭제가 차단될 수 있음을 알고 있을 때 노란 경고 삼각형이
표시됩니다. 마우스를 올려 사유를 읽으십시오. 예:

- 다른 사용자가 에셋을 체크아웃함;
- 에셋 이름이 `Source/` 또는 `Config/`에서 발견됨;
- 활성 UObject 참조자가 발견됨, 예: `In use by NewMap`;
- 이전 삭제 시도가 실패함.

소규모 선택(최대 10개 에셋)에서는 항목을 선택하면 실시간 참조자 검사가
수행되고 경고 툴팁이 갱신됩니다. 대규모 선택에서는 에디터가 멈추지 않도록
이 추가 검사를 건너뜁니다.

### 컨텍스트 메뉴

선택한 에셋을 우클릭합니다.

| 동작 | 설명 |
|---|---|
| Move to Trash | 휴지통 버튼과 동일한 흐름 |
| Locate in Content Browser | Content Browser에서 해당 에셋을 선택 |
| Open File Location | 탐색기에서 에셋 폴더를 염 |
| Edit | 선택한 에셋을 각자의 일반 에디터에서 염 |
| Reference Viewer | 선택 항목의 참조 그래프를 염 |
| Size Map | 선택 항목의 Size Map을 염 |
| Audit Asset | 선택 항목의 Asset Audit 창을 염 |
| Copy File Path | 전체 디스크 경로를 복사 |
| Copy Relative File Path | `Content/`부터의 경로를 복사 |
| Copy Asset Name | 에셋 이름을 복사 |
| Always Ignore in Swift Clean | 해당 폴더를 공유 무시 폴더 목록에 추가 |

### 키보드

| 키 | 동작 |
|---|---|
| `Del` | 결과 목록에 포커스가 있을 때 선택한 에셋을 휴지통으로 이동 |

검색 상자에 입력하는 동안에는 이 단축키가 무시됩니다.

### 에셋을 휴지통으로 이동

1. 에셋을 하나 이상 선택합니다.
2. 상단의 휴지통 버튼을 클릭하거나 `Del`을 누르거나 컨텍스트 메뉴를 사용합니다.
3. **Yes**로 확인합니다.

> **에디터 부작용:** 배치가 시작되기 전에 Swift Clean은 선택한 에셋의 에디터
> 탭을 닫고, 실행 취소/다시 실행 기록을 지우며, 가비지 컬렉션을 실행합니다.
> 먼저 작업을 저장하십시오. 휴지통은 복구할 수 있지만 에디터 실행 취소 기록은
> 보존되지 않습니다.

작업 레이블은 커밋 전에 영향을 보여줍니다. 예: `12 item(s) (4.80 GB)`.
모든 에셋이 정상적으로 이동하면 두 번째 대화상자는 나타나지 않습니다. 요약은
무언가 차단되거나 실패했을 때만 표시되며, 각 패키지와 정확한 사유를 나열합니다
(사용자가 체크아웃함, 선택 범위 밖에서 참조됨, `Source/` 또는 `Config/`에서
발견됨, 저장되지 않은 변경 사항, 파일 없음, 디스크 공간 부족, 복사 실패). 행의
경고 삼각형에도 같은 사유가 표시됩니다.

안전 규칙:

- 다른 사용자가 체크아웃한 에셋은 차단됩니다.
- 이름이 `Source/` 또는 `Config/`에 나타나는 에셋은 기본적으로 차단됩니다.
- `GameMapsSettings`의 메인 맵과 Ignored Folders는 보호됩니다.
- 선택 집합 외부의 무언가가 참조하는 에셋은 차단됩니다.
- `__ExternalActors__`와 `__ExternalObjects__` 패키지는 절대 스캔하지 않습니다.
- `ObjectTools::DeleteAssets`가 최종 삭제를 수행하며, 실시간 참조 검사와 버전
  관리 파일에 대한 소스 컨트롤 `FDelete`를 포함합니다.

Swift Clean은 삭제하기 **전에** 파일을 휴지통으로 복사합니다. 매니페스트는
삭제 전에 기록되며 삭제가 실패하면 롤백됩니다.

### 배치 강화

디스크의 파일을 건드리기 전에 Swift Clean은:

- 대상 에셋의 에디터 탭을 닫고 (`CloseAllEditorsForAsset`);
- 실행 취소/다시 실행 버퍼를 초기화하며 (`ResetTransaction`);
- 오래된 핸들을 해제하기 위해 `CollectGarbage`를 실행하고;
- 저장되지 않은 변경 사항이 있는 패키지의 에셋을 차단하며;
- 휴지통 드라이브의 여유 공간을 확인합니다 (총 크기 + **500 MB** 여유).

패키지는 나눌 수 없는 그룹으로 처리됩니다. `.uasset`/`.umap`, `.uexp`,
`.ubulk`, `.uptnl`, `.m.ubulk`, 그리고 레벨의 경우 `<Map>_BuiltData`. 모든
복사본은 크기가 검증되며, 형제 파일이 없거나 크기가 맞지 않으면 해당 에셋의
부분 복사본을 삭제하고 명확한 로그 항목과 함께 배치의 나머지를 중단합니다.

복사된 각 에셋은 삭제 전에 `TrashJournal.wal`에 추가됩니다. 매니페스트는
오브젝트가 제거되기 전에 원자적으로 기록됩니다(`.tmp` 후 이름 변경, `.bak`
유지). 에디터가 남은 저널과 함께 시작되면 항목이 매니페스트로 재생되므로
배치 도중 크래시가 나도 이미 복사된 에셋 기록을 잃지 않습니다.

삭제는 **단일** `ObjectTools::DeleteAssets` 호출로 유지됩니다. 이 호출은 소스
컨트롤 `FDelete`와 레지스트리 제거를 내부에서 배치 처리하고 폐쇄 집합 참조자
검사를 보존합니다. 이 호출을 나누면 배치 간 참조가 깨지므로, 플러그인은 한 번에
에셋 하나씩 복사하고 진행 상황을 보고합니다.

---

## 휴지통(Trash)

성공한 모든 이동은 다음에 항목을 만듭니다.

```text
Saved/SwiftCleanTrash/TrashManifest.json
```

파일은 다음 아래에 복사됩니다.

```text
Saved/SwiftCleanTrash/<EntryId>/Game/...
```

### 열

| 열 | 의미 |
|---|---|
| Preview | 타입 아이콘, 에셋 카테고리 색으로 착색 |
| Name | 에셋 이름 |
| Type | 표시용 에셋 타입 |
| Relative Path | `Content/`부터의 디스크 경로 |
| Deleted | 삭제 날짜와 시간 |
| Days | 이 항목이 만료되기까지 남은 일수 |
| Size | 저장된 파일 총 크기 |

휴지통 검색 상자는 같은 필드(이름, 경로, 타입, 크기)를 필터링합니다. 모든
행에는 체크박스가 있고, 헤더 체크박스는 표시된 모든 항목을 선택하며, Ctrl/Shift
다중 선택도 동작합니다. 행을 선택하면 오른쪽 패널에 원래 경로, 클래스, 저장된
크기, 삭제 날짜, 남은 일수, 삭제 시점에 기록된 참조자/의존성이 채워집니다.
우클릭하면 선택한 항목마다 **Restore**(새로 고침 아이콘 포함)와
**Delete Permanently**가 표시됩니다.

### 보존 기간 및 저장소

- 각 항목은 자체 **30일** 기한을 가집니다. 보존 기간은 1.0에서 고정되어
  있으며 설정할 수 없습니다.
- 만료된 항목은 **에디터 시작 시** 제거되며, 에디터가 계속 실행되는 동안에는
  정리되지 않습니다.
- 휴지통은 `Saved/SwiftCleanTrash/`에 있으며 **해당 머신에 로컬**이고
  일반적으로 **소스 컨트롤 대상이 아닙니다**. `Saved/`를 삭제하면 휴지통도
  삭제됩니다.
- 별도의 휴지통 크기 제한은 없습니다. 복사 전에 Swift Clean은 여유 디스크
  공간을 확인하고 배치 크기에 **500 MB** 여유를 더한 값을 요구합니다.
- 매니페스트는 임시 파일을 통해 원자적으로 기록되며 `.bak` 사본을 유지합니다.
  정리 전에 이전 배치가 크래시했다면 Swift Clean은 `TrashJournal.wal`을 재생하며,
  휴지통 파일이 여전히 존재하는 항목만 매니페스트로 복원합니다.

### 복원

항목을 우클릭하고 **Restore**를 선택합니다.

- 휴지통에 연결된 항목이 있으면 Swift Clean은 선택한 항목만 복원할지 전체
  캐스케이드를 복원할지 묻습니다. 캐스케이드 확인은 단일 대상에만 제공되며,
  다중 선택은 선택한 항목만 정확히 복원합니다.
- 캐스케이드 복원은 의존성(업스트림)과 피의존성(다운스트림)을 따릅니다.
- 복원은 대상을 검증하고 관련 없는 파일을 덮어쓰기를 거부합니다.
- 소스 컨트롤이 삭제 예약을 보고하면 Swift Clean은 백업을 다시 복사하기 전에
  `FRevert`를 실행합니다.
- 버전 관리되지 않는 파일은 `FMarkForAdd`로 추가 표시됩니다.
- Asset Registry는 복원된 패키지를 즉시 재스캔합니다.
- 항목이 휴지통에 남는 경우 결과 대화상자에 패키지와 정확한 사유가 나열됩니다.
  휴지통 파일 없음, 대상이 `Content` 밖임, 다른 사용자가 체크아웃함, 대상이 이미
  존재함, 복사 실패, 매니페스트 갱신 실패.

### 영구 삭제

항목을 하나 이상 우클릭하고 **Delete Permanently**를 선택하면 매니페스트 항목과
휴지통 파일이 즉시 제거됩니다. 이 작업은 되돌릴 수 없습니다.

### 소스 컨트롤

Swift Clean은 아무것도 커밋하지 않습니다. 활성 프로바이더에 의존합니다.

- 삭제: `FDelete`;
- 복원: 버전 관리되지 않는 파일의 경우 `FRevert` + `FMarkForAdd`.

결과 변경 사항은 평소 사용하는 소스 컨트롤 클라이언트에서 검토하고 커밋하십시오.

### 소스 컨트롤 프로바이더

- **SVN:** 삭제는 `svn delete`, 복원은 `svn revert`를 사용합니다. 로컬
  `file://` 및 `svn://` 저장소에 대해 SVN 1.9로 검증되었습니다.
- **Perforce 및 Git:** 엔진 프로바이더를 통해 동일한 삭제/되돌리기/추가 표시
  흐름으로 처리됩니다. SVN과 같은 깊이로 검증되지는 않았습니다.
- 다른 사용자가 체크아웃한 에셋은 배치 시작 전에 차단됩니다.
- Swift Clean은 절대 커밋하지 않습니다. 변경 사항은 사용 중인 클라이언트에서
  검토하고 커밋하십시오.
- 복원이 성공하면 휴지통 항목 폴더도 함께 삭제됩니다.

SVN 1.9의 심층 동작과 내부 설계 노트는 소스 저장소의 `TechnicalNotes.md`에
있습니다.

---

## 중복(Duplicates)

**Duplicates** 탭은 이진 콘텐츠가 동일한 에셋을 찾습니다.

- 파일은 먼저 총 크기로 그룹화되고, 다음으로 패키지와 사이드카의 MD5로
  그룹화됩니다. 같은 크기의 후보만 해시합니다.
- 테이블에는 유지 대상 경로, 표시용 타입, 중복 수, 크기, 낭비된 바이트,
  그리고 **Consolidate** 버튼이 표시됩니다.
- Duplicates 검색 상자로 경로, 타입, 크기를 필터링합니다.
- **Consolidate**는 실시간 참조를 유지 대상으로 교체하고
  (`ObjectTools::ForceReplaceReferences`) 사본을 30일 휴지통으로 옮깁니다.
- 커밋 전에 소스 컨트롤에서 이동을 검토하십시오.
- **이진 콘텐츠가 동일한** 경우만 탐지합니다. 겉보기에는 같지만 메타데이터,
  임포트 설정, 쿡 데이터가 다른 두 에셋은 일치하지 않을 수 있습니다. 이는
  의미 기반 중복 탐색기가 아닙니다.
- 사본을 옮기기 전에 참조가 교체됩니다. 사본을 옮길 수 없으면 참조가 이미
  유지 대상을 가리키고 있을 수 있으므로 결과 대화상자를 읽고 소스 컨트롤에서
  변경 사항을 검토하십시오.

서로 다른 이름으로 같은 텍스처나 메시를 담은 Fab 팩을 여러 개 임포트한 뒤
유용합니다.

## Audit Max Path

**Audit Max Path** 탭은 **Package Project** 중에만 드러나는 두 가지 문제를
찾습니다.

- Windows `MAX_PATH` 실패: 실제 파일 이름이 **260자** 이상인 에셋
  (240자부터 "한계 근접"으로 나열);
- 이동과 이름 변경으로 남은 숨겨진 `ObjectRedirector` 에셋.

1. 폴더를 입력하거나 상자를 비워 `/Game`을 사용합니다.
2. **Scan**을 클릭합니다. 목록에 리다이렉터와 긴 경로가 정확한 파일 이름
   길이와 함께 표시됩니다.
3. 검색 상자로 경로, 리다이렉터, "long path", 길이를 필터링합니다.
4. **Fix All**을 클릭해 범위 내 모든 리다이렉터의 참조를 수정하고 제거합니다.

> **Fix All은 즉시 실행됩니다.** 에셋을 수정하며 엔진의 소스 컨트롤
> 프로바이더가 파일을 체크아웃하도록 요청할 수 있습니다. 리다이렉터별 확인은
> 없으므로 커밋 전에 소스 컨트롤에서 변경 사항을 검토하십시오.

메인 스캔도 경고 툴팁에 긴 경로를 표시하므로 일반 미사용 스캔에서도 드러납니다.
패키징 전에 폴더/에셋 이름을 줄이거나(또는 에셋을 더 얕은 폴더로 옮기십시오).
Swift Clean은 에셋 이름을 변경하지 않습니다.

## 설정 및 무시 폴더

Swift Clean 워크스페이스 오른쪽 위의 **gear** 아이콘을 클릭합니다. 창은
에디터 위에 비모달 부동 창으로 열리므로 계속 Content Browser를 사용하다가
창으로 돌아와 폴더를 적용할 수 있습니다. 창에는 다음이 있습니다.

- **Build Reachability (packaging maps)**;
- **Remove empty folders after cleanup**;
- 팀 **Ignored Folders** 목록.

> **용어:** Content Browser 메뉴에서는 **Team Whitelist**라고 부릅니다.
> Settings 창에서는 **Ignored Folders**라고 부르며, 공유 설정 키는
> `Config/DefaultSwiftClean.ini`의 `WhitelistFolders`입니다. 같은 목록입니다.

각 목록 행에는 폴더 경로, 타입, 세 가지 동작이 있습니다.

| 동작 | 의미 |
|---|---|
| Arrow icon | **Use Selected Asset from Content Browser** — 선택한 에셋의 폴더(또는 선택한 폴더)를 가져옴 |
| Folder icon | **Browse to Asset in Content Browser** — Content Browser를 해당 폴더로 이동 |
| X icon | **Clear** — 행을 제거 |

새 행에는 **+ Add Folder**를, 목록을 비우려면 **Clear All**을 사용합니다.
Clear All은 확인을 요청합니다. **Save**는 공유 설정을 기록하고 **Cancel**은
변경 사항을 버립니다. 창이 에디터 위에 떠 있으므로 닫지 않고도 에셋을 선택하고
화살표를 눌러 적용할 수 있습니다.

### 폴더 타입

타입은 긴 목록을 읽기 쉽게 만들기 위해 존재합니다. `Auto`, `Assets`, `Textures`,
`Materials`, `Blueprints`, `Meshes`, `Animations`, `Audio`, `UI`, `Levels`,
`Data`, `Mixed`, `Empty`.

경로를 입력하거나 선택하면 Swift Clean은 그 아래의 에셋을 세고 지배적인
카테고리를 제안합니다. Blueprint보다 텍스처가 많으면 타입은 `Textures`가 되고,
폴더에 에셋이 없으면 `Empty`가 됩니다. 타입은 목록용 레이블일 뿐이며, 이를
바꿔도 무시 대상이 달라지지 않습니다. 행에 마우스를 올리면 간단한 에셋 수
요약을 볼 수 있습니다.

### 공유 저장

목록은 `Config/DefaultSwiftClean.ini`에 저장되어 팀이 함께 상속합니다.

```ini
[SwiftClean]
+WhitelistFolders=/Game/Props/KeepMe
+WhitelistFolderTypes=Materials
```

`WhitelistFolders`는 스캐너가 읽는 목록이고, `WhitelistFolderTypes`는 이에 대응하는
표시용 목록입니다. 폴더를 추가하는 방법은 네 가지입니다.

1. Settings의 **+ Add Folder** 버튼.
2. 행의 화살표 버튼. Content Browser 트리, 경로 뷰에서 선택한 폴더 또는 선택한
   에셋의 폴더를 복사합니다.
3. 에셋에서 **Swift Clean > Add to Team Whitelist**.
4. 폴더에서 **Swift Clean > Add to Team Whitelist**.

컨텍스트 메뉴 경로는 **Settings > Ignored folders**에 표시되는 같은 목록에
직접 기록하며 폴더를 자동으로 분류합니다. 목록을 비워도
`DefaultSwiftClean.ini`는 빈 `[SwiftClean]` 섹션과 함께 유지되므로 추적 중인
파일이 소스 컨트롤에서 사라지지 않습니다. 모든 팀원이 같은 보호를 받도록
`DefaultSwiftClean.ini`를 커밋하십시오. 무시 폴더 아래의 에셋은 미사용으로
보고되지 않습니다.

고급 사용자는 여전히 C++ API를 사용할 수 있습니다.

```cpp
TArray<FString> Folders;
FSwiftCleanScanner::GetWhitelistFolders(Folders);
FSwiftCleanScanner::SetWhitelistFolders({ TEXT("/Game/Props/KeepMe") });
```

## 보고서

탐색 행의 **document icon**을 클릭하면 네이티브 저장 대화상자가 열립니다. 현재
폴더는 `Saved/SwiftCleanReports/`이고 기본 파일은
`SwiftClean_<date>_<time>.md`입니다. 다른 경로를 입력하거나 폴더를 찾아가면 그
옆에 대응하는 `.csv`가 기록됩니다.

보고서에는 이동된 에셋, 확보된 디스크 공간, 현재 휴지통 항목 수가 나열됩니다.
커밋에 첨부하거나 리드에게 전달하십시오.

## 명령줄 (CI/CD)

같은 스캐너를 커맨들릿을 통해 에디터 UI 없이 실행할 수 있습니다.

```bash
UnrealEditor-Cmd.exe <YourProject>.uproject -run=SwiftCleanAudit \
  -ExportReport=Saved/Audit.json \
  -Folders=/Game/Props,/Game/Environment \
  -BuildReachability \
  -FailOnOrphans
```

| 매개변수 | 의미 |
|---|---|
| `-ExportReport=<path>` | JSON 보고서를 기록 (`.json`이 없으면 추가됨) |
| `-Folders=/Game/A,/Game/B` | 범위; 생략하면 전체 `/Game` |
| `-BuildReachability` | 패키징 맵/항상 쿡 루트를 도달성 루트로 사용 |
| `-FixRedirectors` | 감사 전에 리다이렉터를 수정하고 제거 |
| `-FailOnOrphans` | 미사용 에셋이 발견되면 종료 코드 `2` |

종료 코드: `0` 성공, `1` Asset Registry 사용 불가, `2` `-FailOnOrphans`와 함께
미사용 에셋 발견.

JSON에는 `summary`(`orphanCount`, `orphanBytes`, `longPathCount`,
`redirectorCount`), `orphans`(패키지, 클래스, 디스크 바이트, 경로 길이),
`pathIssues`(긴 경로 및 리다이렉터)가 포함됩니다. Jenkins/GitHub
Actions/TeamCity 게이트나 빌드 아티팩트로 사용하십시오.

## 생성되는 파일

| 경로 | 용도 |
|---|---|
| `Saved/SwiftCleanTrash/TrashManifest.json` | 휴지통 항목 및 기한 |
| `Saved/SwiftCleanTrash/TrashManifest.json.bak` | 매니페스트 백업 |
| `Saved/SwiftCleanTrash/TrashJournal.wal` | 현재 배치의 선행 기록 로그 (성공 시 제거) |
| `Saved/SwiftCleanTrash/<EntryId>/` | 복사된 에셋 파일 |
| `Saved/SwiftCleanReports/` | 내보낸 Markdown/CSV 보고서 |
| `Saved/Audit.json` | 예시 CI JSON 보고서 (`-ExportReport`로 경로 선택) |
| `Config/DefaultSwiftClean.ini` | 공유 무시 폴더와 그 타입 |

Swift Clean은 복원할 때만 `Content/`에 파일을 만듭니다. 삭제된 패키지는
`ObjectTools::DeleteAssets`에 의해 `Content/`에서 제거됩니다.

---

## 문제 해결

### "Deletion failed"가 나오거나 에셋이 여전히 나열됨

- 에셋이 에디터에서 열려 있거나 로드된 맵이 참조하고 있을 수 있습니다.
- 경고 아이콘에 마우스를 올려 실시간 참조자 이름을 확인합니다.
- 참조하는 에셋을 닫고 다시 시도합니다.
- 출력 로그에서 차단 사유를 확인합니다.

### "referenced by X outside selection"으로 에셋이 차단됨

참조하는 에셋도 함께 선택하십시오. Swift Clean은 폐쇄 집합만 삭제합니다.

### 스캔이 아무것도 찾지 못함

- 스캔 범위를 확인합니다: **Entire Content** 또는 폴더 텍스트 상자.
- 검색 상자와 타입 필터를 비웁니다.
- 프로젝트를 연 뒤 Asset Registry 로딩이 끝났는지 확인합니다.
- Ignored Folders 아래의 에셋은 설계상 건너뜁니다.

### 메뉴에 Swift Clean이 나타나지 않음

- **Edit > Plugins**에서 **Swift Clean**을 활성화하고 에디터를 재시작합니다.
- 프로젝트가 UE 5.5, 5.7, 5.8을 사용하며 해당 엔진 버전용 플러그인이 설치되어
  있는지 확인합니다.
- 시작 중 `LogSwiftClean` 오류가 있는지 출력 로그를 확인합니다.

### 디스크가 가득 찼거나 휴지통 복사 실패

- Swift Clean은 `Saved/` 드라이브에 배치 크기 + 500 MB 여유가 필요합니다.
- 공간을 확보하거나 프로젝트를 더 큰 드라이브로 옮깁니다.
- 휴지통은 `Saved/SwiftCleanTrash/`에 있습니다. `Saved/`를 삭제하면 함께
  삭제됩니다.

### 복원 실패

복원 대화상자에 정확한 사유가 나옵니다. 휴지통 파일 없음, 대상이 `Content`
밖임, 다른 사용자가 체크아웃함, 대상이 이미 존재함, 복사 실패, 매니페스트 갱신
실패. 사유를 읽고 조건을 해결한 뒤 다시 시도하십시오.

### 소스 컨트롤이 연결되지 않음

- **Project Settings > Source Control**에서 프로바이더를 활성화합니다.
- 프로바이더를 변경한 뒤 에디터를 재시작합니다.
- Swift Clean은 커밋하지 않습니다. 사용 중인 클라이언트에서 검토하고
  커밋하십시오.

### 파일이 읽기 전용임

- 소스 컨트롤 클라이언트에서 파일을 체크아웃하거나 읽기 전용 플래그를
  해제하십시오.
- Swift Clean은 삭제할 파일의 읽기 전용 플래그를 해제하지만, 다른 사용자가
  잠근 체크아웃은 여전히 배치를 차단합니다.

### 스캔에 World Partition 외부 액터가 표시됨

`__ExternalActors__`와 `__ExternalObjects__` 패키지는 설계상 건너뜁니다.
표시된다면 폴더를 다시 스캔하고 플러그인이 활성화되어 있는지 확인하십시오.

### 전체 로그를 보는 방법

**Window > Output Log**를 열고 `LogSwiftClean`으로 필터링합니다. 차단되거나
실패한 항목에는 패키지 경로와 정확한 사유가 포함됩니다.

## 소스에서 빌드

`<UE_5.x>`와 `<YourProject>`를 로컬 경로로 바꾸십시오.

```powershell
& "<UE_5.x>/Engine/Build/BatchFiles/Build.bat" `
  <YourProject>Editor Win64 Development `
  -Project="<YourProject>/<YourProject>.uproject" `
  -WaitMutex -NoHotReloadFromIDE -NoUBA -NoUBALocal
```

자동화 테스트:

```powershell
UnrealEditor-Cmd.exe "<YourProject>/<YourProject>.uproject" `
  -ExecCmds="Automation RunTests SwiftClean; Quit" `
  -unattended -nopause -nosplash -nullrhi -log
```

## 지원

문제 보고와 질문에는 Fab 제품 페이지를 사용하십시오. Unreal Engine 버전,
정확한 대화상자 또는 경고 텍스트, 관련 출력 로그 행을 포함하십시오.

## 라이선스

Swift Clean은 **Fab Standard License**로 배포됩니다. 플러그인의 `LICENSE.txt`와
<https://www.fab.com/legal>의 전체 약관을 참조하십시오.

## 개인정보

Swift Clean은 텔레메트리를 수집하지 않으며 자체적인 네트워크 요청을 하지
않습니다. 에디터에서 로컬로 실행됩니다. 소스 컨트롤 작업은 프로젝트에 설정된
서버에 대해 엔진의 프로바이더가 실행합니다.

## 변경 이력

### 1.0

- 최초 릴리스.
- 미사용 에셋 스캐너, Build Reachability, 중복 탐색기, 긴 경로 및 리다이렉터
  감사.
- 다중 선택 복원과 영구 삭제를 지원하는 복구 가능한 30일 휴지통.
- 대화상자, 경고 툴팁, 상태 배지에 정확한 차단/실패 사유 표시.
- 팀 Ignored Folders, Markdown/CSV 보고서, `SwiftCleanAudit` 커맨들릿.
- Windows의 Unreal Engine 5.5, 5.7, 5.8에서 테스트됨.

## 제한 사항

- 에디터 전용이며 출시 빌드에는 패키징되지 않습니다.
- UE 5.5, 5.7, 5.8의 Windows 에디터에서 테스트되었습니다. UE 5.6과
  Linux/macOS는 테스트하지 않았습니다.
- 스캐너는 보수적입니다. 선택 범위 외부의 무언가가 참조하는 에셋은 차단됩니다.
- 동적 로드, Asset Manager 레이블, Game Features는 스캔에서 보이지 않습니다.
  [스캔이 볼 수 없는 것](#스캔이-볼-수-없는-것)을 참조하십시오.
- 실시간 참조자 검사는 소규모 선택에서만 실행됩니다.
- 텍스처 최적화는 Swift Clean의 범위가 아닙니다.
- 30일 휴지통 보존 기간은 1.0에서 고정되어 있으며 설정할 수 없습니다.
- 1.0에 대한 성능 벤치마크는 공개되지 않았습니다. 스캔 시간은 Asset
  Registry, 디스크 속도, 프로젝트 크기에 따라 달라집니다.
- 중복 통합은 실시간 참조를 교체하고 사본을 휴지통으로 옮깁니다. 커밋 전에
  결과를 검토하십시오.
- Build Reachability는 Project Settings > Packaging에 설정된 맵과 항상 쿡
  디렉터리에 의존합니다.
- 긴 경로는 보고만 되고 이름이 변경되지 않습니다. 폴더/에셋 이름을 수동으로
  줄이십시오.
- 무시 폴더의 Type은 목록용 레이블/도움말일 뿐이며 스캐너가 보호하는 대상을
  바꾸지 않습니다.
- 타입 분류기는 클래스별로 에셋을 세므로, 혼합 폴더는 모든 카테고리가 아니라
  가장 흔한 카테고리로 레이블될 수 있습니다.
- 에셋 복사와 저널 항목 추가 사이에 크래시가 나면 `Saved/SwiftCleanTrash/`
  아래에 참조되지 않는 파일이 남을 수 있습니다. 에셋은 여전히 `Content/`에
  있으며 삭제된 것은 없습니다.
