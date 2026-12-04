# Swift Scheme

**버전 1.0** - **라이선스:** Fab Standard License (`LICENSE.txt` 참조)

> **계속 다시 만드는 노드를 저장하세요.** Swift Scheme은 그래프 선택 영역을 재사용 가능하고 버전 관리 가능한 scheme으로 저장하고, 삽입 전에 미리 보여 주며, 클릭 한 번이나 드래그 한 번으로 다시 배치합니다.

Swift Scheme은 **Unreal Engine 5.6, 5.7, 5.8**(Windows)용 **에디터 전용** 플러그인입니다. 노드 선택을 메타데이터와 벡터 미리보기가 포함된 T3D payload로 저장하고, 엔진 자체의 가져오기 경로로 Blueprint 그래프에 삽입합니다.

- 플러그인 유형: Editor
- 로드 단계: `Default`
- 모듈: `SwiftScheme`
- UI: Swift Suite 허브(`SortOrder = 7`) + `Window > Swift Scheme` + `Window > Graph Editor > Swift Scheme Palette` + 노드/핀 컨텍스트 메뉴 + Blueprint 액션 메뉴
- 데이터: `Saved/SwiftScheme/Library/`(개인) 및 설정 가능한 팀 `.swiftscheme` ZIP 폴더

---

## 요구 사항

- Unreal Engine **5.6**, **5.7**, **5.8**(Windows 에디터).
- 에디터 전용: Shipping 빌드에 포함되지 않습니다.
- 소스 컨트롤은 선택 사항이며 Lotes 1-3에는 필요하지 않습니다.

## 설치

### Fab에서

1. Fab에서 Swift Scheme을 받아 라이브러리에 추가합니다.
2. 엔진 버전에 맞게 설치하거나 에디터의 Fab 플러그인에서 프로젝트에 추가합니다.
3. 프로젝트를 열고 **Edit > Plugins**에서 **Swift Scheme**을 활성화합니다.
4. 에디터를 재시작합니다.

### 소스에서

1. `SwiftScheme` 폴더를 `<YourProject>/Plugins/`에 복사합니다.
2. **Edit > Plugins**에서 **Swift Scheme**을 활성화하고 에디터를 재시작합니다.
3. 필요하면 에디터 target을 빌드합니다.

## Swift Scheme 열기

- **Window > Swift Scheme**은 전체 라이브러리를 엽니다.
- **Window > Graph Editor > Swift Scheme Palette**는 검색과 드래그 전용의 작은 팔레트를 엽니다.
- 노드나 핀을 마우스 오른쪽 버튼으로 클릭하고 **Swift Scheme**을 엽니다.
- Blueprint 그래프에서 **Actions for this Blueprint**를 열면 **Swift Scheme** 아래에 저장된 scheme별 항목이 있습니다.

## 빠른 시작

1. Blueprint 그래프에서 재사용할 노드를 선택합니다.
2. 마우스 오른쪽 버튼 > **Swift Scheme > Save Selected Nodes as Scheme...**.
3. 이름, 설명, 태그, 작성자를 입력하고 **Personal** 또는 **Team**을 선택합니다.
4. 다음 중 하나로 삽입합니다:
   - 라이브러리에서 선택하고 **Insert into Active Blueprint** 클릭.
   - 노드/핀을 마우스 오른쪽 버튼으로 클릭 > **Swift Scheme > Insert Scheme**.
   - 라이브러리나 팔레트의 행을 그래프로 드래그.
   - **Actions for this Blueprint > Swift Scheme**에서 선택.
5. 메타데이터를 바꾸려면 scheme을 선택하고 **Edit...**를 클릭합니다. ID와 payload는 그대로 유지됩니다.
6. 기존 scheme을 다시 쓰려면 새 노드를 선택하고 **Swift Scheme > Replace Existing Scheme...**을 사용합니다. 이름, 설명, 태그, 작성자는 보존됩니다.

## 라이브러리 탭

70/30 레이아웃으로 왼쪽에는 scheme 목록, 오른쪽에는 미리보기와 메타데이터를 표시합니다.

- **KPI:** 전체 항목, 팀 항목, 변수 수, 마지막 캡처 날짜.
- **필터:** 개인/팀, 그래프 종류, 변수 포함만.
- **검색:** 이름, 설명, 태그, 소스 에셋.
- **작업:** 캡처, 삽입, 가져오기, 내보내기, 새로 고침, 편집, 삭제.
- **미리보기:** 노드, 코멘트, 핀, 와이어, 제목, 색상을 Unreal의 그래프 브러시로 그립니다.

Lote 4 전까지 팀 컨테이너는 UI에서 읽기 전용입니다. Source Control 사전 검사와 팀 게시는 해당 Lote에서 계획되어 있습니다.

## 팔레트

**Window > Graph Editor > Swift Scheme Palette**는 검색 상자와 목록만 있는 작은 패널입니다. 그래프 옆에 도킹해 두고 사용합니다:

- 입력하여 이름, 설명, 태그, 소스 에셋으로 필터링합니다.
- 행을 열린 그래프 패널로 드래그하면 드롭 위치에 삽입됩니다.
- 행 tooltip에 전체 설명과 그래프 종류가 표시됩니다.
- 저장, 가져오기, 편집, 삭제 후 자동으로 새로 고칩니다.

드래그하는 동안 scheme 이름과 그래프 종류를 보여 주는 떠 있는 카드가 마우스를 따라갑니다.

## 삽입 동작

삽입은 단순한 텍스트 붙여넣기가 아닙니다:

- 사전 검사가 PIE, 읽기 전용 그래프, 잘못된 payload, 호환되지 않는 schema를 변경 전에 차단합니다.
- T3D 가져오기 전에 변수를 합성합니다.
- 가져온 노드에는 고유 GUID가 부여됩니다.
- 중복 이벤트는 제거되고, 활성화된 기존 이벤트는 유지됩니다.
- 경계 핀은 일치가 명확하고 대상 입력이 비어 있을 때만 자동 연결됩니다.
- 전체 작업은 하나의 undo 트랜잭션입니다.
- 직접 삽입은 Blueprint만 지원합니다. Material, Animation, Niagara, Sound Cue, Behavior Tree, PCG, (5.8+) State Tree 그래프는 **Copy T3D Payload**와 에디터의 붙여넣기 명령을 사용합니다.

## 저장 및 컨테이너

개인 scheme은 `Saved/SwiftScheme/Library/<guid>/` 폴더입니다:

- `entry.json` - 메타데이터, 변수, 체크섬, 요약.
- `payload.t3d` - 캡처한 그래프 텍스트.
- `preview.json` - 노드 사각형, 제목, 색상, 핀, 와이어.

팀 scheme은 루트에 정확히 이 세 파일만 있는 `.swiftscheme` ZIP입니다. 컨테이너는 경로 traversal, 중복 항목, 3개 초과 항목, 8 MB 초과 파일을 거부합니다.

팀 폴더는 **Project Settings > Plugins > Swift Scheme**에서 설정합니다. 프로젝트 상대 또는 절대 경로를 사용할 수 있습니다.

## 미리보기

미리보기는 **개략적**이며 실시간 그래프 렌더링이 아닙니다. 캡처 시 한 번 생성되고 그릴 때 UObject에 접근하지 않습니다:

- 노드 본체, 타이틀, 광택, 핀 소켓은 Unreal 자체 그래프 브러시를 사용합니다.
- 글꼴은 미리보기 줌에 맞춰 조정됩니다.
- 와이어에는 어두운 밑선과 색상 코어가 있습니다.
- 코멘트, 제목, 은은한 그래프 그리드가 포함됩니다.

엔진이 아직 측정하지 않은 경우 노드 크기와 핀 행은 근사값입니다.

## 제한

- 빈 캔버스 오른쪽 클릭은 엔진에서 확장할 수 없습니다. Blueprint 액션 메뉴, 노드/핀 메뉴, 라이브러리, 팔레트, 드래그 앤 드롭을 사용하세요.
- 직접 삽입은 Blueprint 전용입니다. 다른 그래프 종류는 위의 클립보드 경로를 사용합니다.
- Source Control 사전 검사와 팀 게시는 아직 연결되지 않았습니다(Lote 4).
- 미리보기 그리기 예산은 수동 검증 목표이며 CI 게이트가 아닙니다.

| Engine | Fab source package |
| --- | --- |
| 5.6 | `SwiftScheme_1.0.0_UE5.6_Fab.zip` |
| 5.7 | `SwiftScheme_1.0.0_UE5.7_Fab.zip` |
| 5.8 | `SwiftScheme_1.0.0_UE5.8_Fab.zip` |

## 지원 엔진 및 패키징

- 소스 빌드와 `RunUAT BuildPlugin -StrictIncludes -Rocket`이 UE **5.5**, **5.6**, **5.7**, **5.8**에서 통과합니다.
- Fab 소스 패키지는 최신 세 버전 **5.6**, **5.7**, **5.8**용으로 생성되며 각각 해당 `EngineVersion`을 가집니다.
- 각 ZIP에는 `Source/`, `Config/FilterPlugin.ini`, `Resources/`, `Docs/`, `README.md`, `CHANGELOG.md`, `LICENSE.txt`, `SwiftScheme.uplugin`이 포함됩니다.
- `Binaries`, `Intermediate`, `Saved` 폴더는 포함되지 않습니다.

## 지원

- 문서 및 issues: [github.com/breno-777/swift-ue5-docs](https://github.com/breno-777/swift-ue5-docs)
- Fab 판매자 페이지: [fab.com/sellers/Breno Amarante](https://www.fab.com/sellers/Breno%20Amarante)
- 퍼블리셔: [amarante.dev](https://www.amarante.dev/)
