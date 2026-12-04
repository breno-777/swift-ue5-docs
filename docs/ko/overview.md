Swift는 **Unreal Engine 5.5**용 에디터 전용 플러그인 제품군이며, SwiftClean은 **5.7**과 **5.8**에서도 검증되었습니다. 각 플러그인은 공용 `SwiftDev` 프로젝트 안에서 재사용 가능한 단일 문제를 해결합니다. 플러그인은 `SwiftDev/Plugins/Swift<Name>` 아래에 위치하며 **Swift Suite** 허브를 공유합니다.

## 플러그인

| 플러그인 | 역할 | 상태 |
| --- | --- | --- |
| [Swift Clean](/docs/swift/swiftclean) | 미사용 에셋 스캐너, 복구 가능한 휴지통, 중복 탐색기 및 경로 감사 | 사용 가능 |
| [Swift Pack](/docs/swift/swiftpack) | 에셋 및 쿡 최적화 도구 | 사용 가능 |
| [Swift Perf](/docs/swift/swiftperf) | Lumen/VSM, Nanite, 머티리얼, 유휴 Tick 및 콜리전용 실시간 씬 프로파일러 | 사용 가능 |
| [Swift Merge](/docs/swift/swiftmerge) | 비파괴 메시·머티리얼 베이크, BC5/ORM 캘리브레이션, HISM/Nanite 라우터 및 런타임 모듈형 스켈레탈 어셈블러 (`Runtime + Editor`) | 사용 가능 |
| [Swift Scheme](/docs/swift/swiftscheme) | 벡터 미리보기, 삽입/교체, 드래그 앤 드롭을 지원하는 재사용 가능한 노드 scheme | 사용 가능 |
| Swift Data | 대량 DataAsset 및 테이블 편집기 | 예정 |
| Swift Lock | 뷰포트 소스 컨트롤 오버레이 | 예정 |

## Swift Suite

허브는 **Window > Swift Clean**, **Window > Swift Pack**, **Window > Swift Perf** 또는 **Window > Swift Merge**에서 열리며, 공식 플러그인마다 고정된 슬롯 하나를 제공합니다.

1. **Swift Clean** — 프로젝트 및 에셋 정리 도구.
2. **Swift Pack** — 에셋 및 쿡 최적화 도구.
3. **Swift Perf** — 씬 및 Lumen 프로파일러.
4. **Swift Merge** — 비파괴 메시 및 머티리얼 베이커.
5. **Swift Data** — 대량 DataAsset 및 테이블 편집기.
6. **Swift Lock** — 뷰포트 소스 컨트롤 오버레이.
7. **Swift Scheme** - 노드 scheme 라이브러리.

설치된 플러그인은 선택할 수 있습니다. 설치되지 않은 플러그인은 자물쇠 아이콘과 툴팁과 함께 회색으로 표시된 채 남아 있습니다. 기능이 등록되거나 해제되면 허브가 새로 고쳐집니다.

## 요구 사항

- Unreal Engine 5.5-5.8 (SwiftClean: 5.5, 5.7, 5.8; Swift Scheme: 5.6, 5.7, 5.8)
- Windows 에디터
- UE C++ 툴체인이 설치된 Visual Studio 2022
- 소스 컨트롤은 선택 사항이며, SVN, Perforce, Git은 엔진 프로바이더 API를 통해 사용됩니다

## 빌드

```powershell
& "E:\Softwares\Engines\UE5\UE_5.5\Engine\Build\BatchFiles\Build.bat" `
  SwiftDevEditor Win64 Development `
  -Project="F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -WaitMutex -NoHotReloadFromIDE -NoUBA -NoUBALocal
```

## 테스트

에디터를 열고 Session Frontend에서 `SwiftClean.*` 또는 `SwiftPack.*`을 실행하거나, 헤드리스로 실행하십시오. SwiftPack의 경우 아래 명령에서 `SwiftClean`을 `SwiftPack`으로 바꾸면 됩니다.

```powershell
UnrealEditor-Cmd.exe "F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -ExecCmds="Automation RunTests SwiftClean; Quit" `
  -unattended -nopause -nosplash -nullrhi -log
```

## 규칙

- 프로젝트 코드, 주석, 로그, UI는 영어로 작성합니다.
- 플러그인은 에디터 전용이며 `SwiftDev/Plugins/Swift<Name>` 아래에 위치합니다.
- 휴지통 데이터는 `Content/` 외부인 `SwiftDev/Saved/SwiftCleanTrash/`에 보관합니다.
- 새 플러그인의 테스트 콘텐츠는 `SwiftDev/Content/Test/<Plugin>/` 아래에 둡니다.

## 저장소

문서, 이슈, 릴리스: [github.com/breno-777/swift-ue5-docs](https://github.com/breno-777/swift-ue5-docs).
