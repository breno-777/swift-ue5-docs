# Swift Pack

**Version 1.0** · **License:** Fab Standard License (see `LICENSE.txt`)

> **첫 최적화 전에:** 프로젝트를 백업하거나 소스 컨트롤에 포함되어 있는지
> 확인하십시오. Swift Pack은 변경하는 모든 에셋을 백업하고 복원 항목을
> 기록하지만, 1차 안전망은 여전히 소스 컨트롤입니다.

Swift Pack은 Unreal Engine 5.5용 **에디터 전용** 플러그인으로, 에셋 크기, VRAM,
쿡 용량을 감사하고 되돌릴 수 있는 에셋별 최적화를 적용합니다. 스캔은 읽기
전용이며, 에셋을 선택하고 **Apply Selected**를 누를 때만 변경이 적용됩니다.

- Plugin type: Editor
- Module: `SwiftPack`
- UI: Swift Suite hub > Swift Pack
- Data: `Saved/SwiftPackChanges.json`, `Saved/SwiftPackBackups/`,
  `Saved/SwiftPackSnapshots/`, `Saved/SwiftPackReports/`

---

## 요구 사항

- Unreal Engine 5.5
- Windows 에디터 (플러그인은 에디터 전용입니다)
- 애니메이션 압축을 위한 ACL Plugin 활성화
- 소스 컨트롤은 선택 사항입니다. 검증된 프로바이더는 SVN과 Perforce이며,
  체크아웃, 백업, 복원은 엔진의 소스 컨트롤 API를 사용합니다.

## 설치

### Fab에서

1. Fab에서 Swift Pack을 받아 라이브러리에 추가합니다.
2. Epic Games Launcher에서 Unreal Engine 5.5용으로 설치하거나, 에디터 내부의
   Fab 플러그인에서 프로젝트에 추가합니다.
3. 프로젝트를 열고 **Edit > Plugins**에서 **Swift Pack**을 활성화합니다.
4. 에디터를 재시작합니다.

### 소스에서 설치

1. `SwiftPack` 폴더를 `<YourProject>/Plugins/`로 복사합니다.
2. **Edit > Plugins**에서 **Swift Pack**을 활성화하고 에디터를 재시작합니다.
3. 에디터가 플러그인 컴파일을 요청하면 에디터 타깃을 빌드합니다.

## 빠른 시작

1. 프로젝트를 백업하거나 커밋합니다.
2. **Window > Swift Pack**을 엽니다(또는 Swift Suite 허브의 **Swift Pack** 탭).
3. 첫 확인이라면 **Entire Content**를 체크된 상태로 두거나,
   `/Game/Environment, /Game/UI` 같은 폴더를 입력합니다.
4. **Scan**을 클릭합니다. 스캔은 Asset Registry 태그와 디스크 크기를 읽으며
   에셋을 로드하거나 수정하지 않습니다.
5. 행을 선택하고 오른쪽의 미리보기를 검토합니다.
6. 필요할 때 **Analyze Textures** 또는 **Analyze Animations**로 상세 데이터를
   읽습니다.
7. 원하는 에셋을 선택하고 **Apply Selected**를 클릭합니다. 변경을 확인합니다.
8. **Changes**에서 결과를 검토하거나 필요하면 **Restore Last**를 사용합니다.
9. 소스 컨트롤 클라이언트에서 변경 사항을 검토하고 커밋합니다.

## 워크스페이스

창은 Swift Suite 레이아웃을 따릅니다.

- **Header:** `SWIFT PACK` 브랜드, 부제목, 그리고 **Changes**, **Build
  Simulator**, **Filter** 액션.
- **KPI 카드 (왼쪽 열):** Assets, Disk scanned, VRAM analyzed, Source
  candidates, Needs review.
- **테이블 (왼쪽 열):** 스캔된 에셋.
- **미리보기 (오른쪽 열):** **Asset**, **Details**, **Risk & Plan**, **Flags**
  섹션을 담은 스크롤 패널.
- **Footer:** 왼쪽에 스캔 상태, 오른쪽에 스캔 소요 시간.

## 스캔

- 스캔은 **읽기 전용**입니다. Asset Registry와 파일 크기를 사용하며 UObject를
  로드한 채로 두지 않습니다.
- **Entire Content**는 프로젝트 전체를 스캔합니다. 끄면 쉼표로 구분한 폴더
  목록을 스캔합니다.
- 스캔 중에는 **Cancel**을 사용하거나 탭을 닫으십시오.
- **Filter** 메뉴는 테이블을 All, Textures, Meshes, Audio 또는 Animations으로
  제한합니다.
- 검색 상자는 공백으로 구분한 토큰을 받으며, 토큰 앞에 `-`를 붙이면
  제외합니다.

## 테이블 열

| 열 | 의미 |
|---|---|
| Name | 에셋 이름 |
| Type | Texture, Static Mesh, Audio 또는 Animation |
| Role | 최적화 규칙이 사용하는 텍스처 또는 오디오 역할 |
| Flags | `NeverStream`, `No mips`, `>30 FPS` 같은 종류별 경고 |
| Disk | 디스크 상의 패키지 및 사이드카 크기 |
| VRAM | 사용 가능한 경우 분석된 텍스처 메모리 |
| Risk | `Safe`, `Review` 또는 `Blocked` |
| Plan | 해당 에셋에 대한 제안 동작 |

### 위험 수준

- **Safe** — 제안된 변경이 보수적이며 차단 조건이 발견되지 않았습니다.
- **Review** — 에셋을 변경할 수 있지만 사유를 먼저 확인하십시오. 예: 큰
  텍스처, 특이한 역할, 의존성.
- **Blocked** — 변경이 허용되지 않습니다. 예: 다른 사용자가 파일을
  체크아웃함, 에셋이 dirty 상태임, 형식이 지원되지 않음.

**Risk & Plan** 미리보기 섹션에 정확한 사유와 제안이 표시됩니다.

## 텍스처

**Analyze Textures**는 실제 데이터를 읽기 위해 최대 200개의 가장 큰 텍스처를
로드합니다. 스캔 자체는 태그만 읽습니다.

텍스처 상세 정보에는 다음이 포함됩니다.

- 해상도, 밉, 가상 텍스처 상태;
- 소스 형식, 소스 압축, 소스 페이로드;
- sRGB, 압축 설정, RDO, 텍스처 그룹;
- `MaxTextureSize`와 제안된 상한;
- 상한 적용 전후의 VRAM 및 예상 쿡 크기;
- `NeverStream`과 스트리밍 경고.

동작:

- **Apply Selected**는 분석된 텍스처에 제안된 상한과 안전한 압축 변경을
  적용합니다. 각 에셋을 체크아웃, 백업, 수정, 저장하며 아무것도 커밋하지
  않습니다.
- **Fix Streaming**은 스트리밍 경고가 있는 선택된 분석 텍스처에서
  `NeverStream`을 해제하고 제안된 텍스처 그룹을 설정합니다.
- **Pack Channels**는 선택한 2–3개의 그레이스케일 텍스처를 하나의 선형
  `TC_Masks` 텍스처로 패킹합니다. R, G, B 소스와 출력 경로를 선택하십시오.
- **Restore Last**는 마지막 배치의 원본 파일을 복원합니다.

**Source candidates**는 소스 데이터가 압축되지 않았거나 분석된 소스가 압축
후보인 텍스처를 셉니다.

## 스태틱 메시

스캔은 Nanite 상태, 삼각형 수, LOD 수, 예상 쿡 크기를 보고합니다.
**Apply Selected**는 조건을 충족하는 비 Nanite 단일 소스 메시에 LOD를
생성합니다. 유효한 LOD 계획이 없는 에셋은 **Review** 또는 **Blocked**로
남습니다.

## 오디오

스캔은 오디오 역할, 코덱, 품질, 샘플 레이트, 채널, 길이를 보고합니다.
**Apply Selected**는 선택한 역할에 안전한 품질/샘플 레이트 프로파일을
적용합니다. 음악과 앰비언트 오디오는 자동으로 변경되지 않습니다.

## 애니메이션

선택한 AnimSequence에 **Analyze Animations**를 사용해 프레임 레이트, 프레임
수, 길이, 압축, ACL 상태를 읽습니다. **Apply Selected**는 조건을 충족하는
애니메이션에 ACL 본 압축 프리셋을 지정합니다. 30 FPS를 넘는 애니메이션은
검토 대상으로 표시됩니다.

## 적용, 복원, 변경 사항

- **Apply Selected**는 적용해도 안전한 에셋만 처리합니다. 각 에셋은 체크아웃,
  백업, 수정, 저장됩니다.
- **Restore Last**는 가장 최근 변경 기록에서 원본 패키지 파일을 복원합니다.
- **Changes**는 전체 기록을 엽니다. 항목을 선택해 검사한 뒤 개별적으로
  복원하십시오.

Swift Pack은 절대 커밋하지 않습니다. 결과 변경 사항은 평소 사용하는 소스
컨트롤 클라이언트에서 검토하십시오.

## Build Simulator

헤더에서 **Build Simulator**를 엽니다. 현재 스캔을 요약합니다.

- 총 디스크, 분석된 VRAM, 쿡 예상치, 절감 가능량;
- 카테고리 및 폴더별 분석;
- 용량 기준 상위 에셋.

**Export MD + CSV**는 보고서를 `Saved/SwiftPackReports/`에 기록합니다.
**Save Snapshot**은 JSON 스냅샷을 `Saved/SwiftPackSnapshots/`에 기록합니다.
**Compare Snapshot**은 이전 스냅샷을 불러와 폴더별 디스크 및 쿡 차이를
보여줍니다.

## 생성되는 파일

| 경로 | 용도 |
|---|---|
| `Saved/SwiftPackChanges.json` | 변경 기록 및 복원 기록 |
| `Saved/SwiftPackChanges.json.bak` | 매니페스트 백업 |
| `Saved/SwiftPackBackups/<id>/` | 변경 전에 복사한 원본 파일 |
| `Saved/SwiftPackSnapshots/` | Build Simulator 스냅샷 |
| `Saved/SwiftPackReports/` | 내보낸 Markdown/CSV 보고서 |

## 명령줄 (CI)

`SwiftPackAudit` 커맨들릿으로 감사를 헤드리스로 실행할 수 있습니다.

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

| 매개변수 | 의미 |
|---|---|
| `-ExportReport=<path>` | JSON 보고서 경로; 기본값은 `Saved/SwiftPackReports/SwiftPackAudit.json` |
| `-Folders=/Game/A,/Game/B` | 스캔 범위; 생략하면 전체 콘텐츠 |
| `-EntireContent` | 전체 콘텐츠를 강제 |
| `-AnalyzeTextures` | 스트리밍 검사를 위해 텍스처 데이터를 로드 |
| `-AnalyzeAnimations` | FPS 검사를 위해 애니메이션 데이터를 로드 |
| `-FailOnBlocked` | 차단된 에셋이 있으면 종료 코드 `2` |
| `-FailOnReview` | 검토 대상 에셋이 있으면 종료 코드 `2` |
| `-FailOnStreaming` | 스트리밍 문제가 있으면 종료 코드 `2` |
| `-FailOnHighFps` | 30 FPS를 넘는 애니메이션이 있으면 종료 코드 `2` |

종료 코드: `0` 성공, `1` 보고서 기록 실패, `2` 정책 실패.

## 소스 컨트롤 동작

Swift Pack은 필요할 때 활성 프로바이더를 통해 파일을 체크아웃하고, 다른
사용자가 체크아웃한 파일을 차단하며, 원본 패키지 파일을 백업하고 새 파일을
추가 표시합니다. 절대 커밋하지 않습니다. 커밋 전에 변경 사항을 검토하십시오.

검증된 프로바이더는 SVN과 Perforce입니다. 다른 엔진 프로바이더도 같은 API를
통해 동작할 수 있지만 같은 깊이로 검증되지는 않았습니다.

## 문제 해결

### 메뉴에 플러그인이 나타나지 않음

- **Edit > Plugins**에서 **Swift Pack**을 활성화하고 에디터를 재시작합니다.
- 프로젝트가 UE 5.5를 사용하며 해당 엔진 버전용 플러그인이 설치되어 있는지
  확인합니다.
- 시작 중 `LogSwiftPack` 오류가 있는지 출력 로그를 확인합니다.

### 스캔이 아무것도 찾지 못함

- 스캔 범위를 확인합니다: **Entire Content** 또는 폴더 목록.
- 검색 상자와 Type 필터를 비웁니다.
- 프로젝트를 연 뒤 Asset Registry 로딩이 끝날 때까지 기다립니다.

### Apply Selected가 비활성화됨

에셋이 분석되지 않았거나, 차단되었거나, 다른 사용자가 체크아웃했거나, dirty
상태이거나, 선택한 최적화에 적합하지 않을 수 있습니다. **Risk & Plan**
섹션을 읽으십시오.

### 적용 또는 복원 실패

오류 대화상자나 출력 로그(`LogSwiftPack`)를 읽으십시오. 백업 디렉터리가
없거나, 다른 사용자가 파일을 체크아웃했거나, 패키지를 다시 로드할 수 없으면
복원이 실패할 수 있습니다. 조건을 해결하고 다시 시도하십시오.

### 소스 컨트롤이 연결되지 않음

**Project Settings > Source Control**에서 프로바이더를 활성화하고 에디터를
재시작합니다. Swift Pack은 커밋하지 않습니다.

### 디스크 가득 참

백업과 보고서는 `Saved/` 아래에 기록됩니다. 큰 배치를 적용하기 전에 해당
드라이브의 공간을 확보하십시오.

### 전체 로그를 보는 방법

**Window > Output Log**를 열고 `LogSwiftPack`으로 필터링합니다.

## 제한 사항

- Windows 에디터의 Unreal Engine 5.5에서 테스트되었습니다.
- 텍스처 분석은 실행당 가장 큰 텍스처 200개로 제한됩니다.
- 음악과 앰비언트 오디오는 자동으로 변경되지 않습니다.
- 메시 LOD 생성은 조건을 충족하는 비 Nanite 단일 소스 메시에만 적용됩니다.
- 쿡 및 VRAM 값은 예상치이며 최종 패키징 크기가 아닙니다.
- Swift Pack은 절대 커밋하지 않습니다. 소스 컨트롤에서 변경 사항을
  검토하십시오.

## 라이선스

Swift Pack은 **Fab Standard License**로 배포됩니다. 플러그인의 `LICENSE.txt`와
<https://www.fab.com/legal>의 전체 약관을 참조하십시오.

## 개인정보

Swift Pack은 텔레메트리를 수집하지 않으며 자체적인 네트워크 요청을 하지
않습니다. 에디터에서 로컬로 실행됩니다. 소스 컨트롤 작업은 프로젝트에 설정된
서버에 대해 엔진의 프로바이더가 실행합니다.

## 지원

문제 보고와 질문에는 Fab 제품 페이지를 사용하십시오. Unreal Engine 버전,
에셋 타입, 정확한 대화상자 텍스트, 관련 `LogSwiftPack` 행을 포함하십시오.

## 변경 이력

### 1.0

- 최초 릴리스.
- 텍스처, 스태틱 메시, 오디오, 애니메이션의 읽기 전용 스캔.
- 텍스처 분석, 안전한 에셋별 적용, 스트리밍 수정, 채널 패킹.
- 메시 LOD 생성, 오디오 프로파일, 애니메이션 ACL 압축.
- 변경 기록, 백업, 항목별 복원.
- 보고서와 스냅샷을 지원하는 Build Simulator.
- `SwiftPackAudit` CI 커맨들릿.
