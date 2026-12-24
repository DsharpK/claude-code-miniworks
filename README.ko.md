# Claude Code 작업 모음

> 2026년 3월부터 12월까지 Claude Code(Anthropic의 코딩 에이전트)에 자연어로 지시해 만든 개인용 도구·스크립트의 목록이다. 저장소 11개(공개 6개, 비공개 5개), 코드 파일 400개, 약 64,000줄.
>
> An index of personal tools and scripts built with Claude Code between March and December 2026: 11 repositories (6 public, 5 private), 400 source files, about 64,000 lines.

모두 내 생활과 취미 작업에 필요해서 만든 것이다. 무엇이 필요한지, 어떤 조건을 지켜야 하는지, 결과가 맞는지는 내가 정하고 확인했다. 설계, 구현, 테스트, 문서 작성은 Claude Code가 했다. 각 저장소의 README에 그 구분을 적어 두었다.

## 저장소

| 저장소 | 무엇 | 언어·환경 | 규모 | 작업 시기 |
|---|---|---|---|---|
| [card2vrc](https://github.com/DsharpK/card2vrc) | 캐릭터 카드의 의상·헤어를 VRChat 아바타용 `.unitypackage`로 바꾸는 변환 파이프라인. 체형 피팅, 자세·흔들림 자동 검증, Unity 빌드까지 한 번에 돈다 | Python, Blender, Unity(C#) | 97개 / 약 27,000줄 | 2026-12 |
| manga-translator | 만화 쪽의 글자 검출 → OCR → 번역 → 원문 지우기 → 한글 식자. Windows 프로그램과 Android 앱이 같은 규칙으로 동작한다 (개인연구활용 목적으로 비공개되었음) | Python, Kotlin(Android) | 32개 / 약 8,500줄 | 2026-12 |
| vrc-ballcarry-testbed | VRChat 6대6 볼 운반 대전 테스트 환경의 UdonSharp 스크립트, 씬 빌더, 텍스처·사운드 생성 도구 (개인연구활용 목적으로 비공개되었음) | C#(UdonSharp), Python | 36개 / 약 8,300줄 | 2026-11, 12 |
| [unreal-stage-fx-automation](https://github.com/DsharpK/unreal-stage-fx-automation) | Unreal Engine 무대 연출(불, LED 볼 쇼, 큐브, HUD)을 MCP와 에디터 Python으로 한 단계씩 만들고 고친 작업 기록 | Python(Unreal), PowerShell, Houdini | 116개 / 약 4,600줄 | 2026-11 ~ 12 |
| [sd-lora-automation-scripts](https://github.com/DsharpK/sd-lora-automation-scripts) | LoRA 학습 준비·실행 UI, 연속 학습 감시 스크립트, 학습 절차 문서와 같은 시드 비교 실험 기록. 배치 생성·비교 실험·태그 추출 스크립트는 넣지 않았다 (개인연구활용 목적으로 비공개되었음) | Python, kohya_ss | 3개 / 약 1,000줄 | 2026-04 ~ 05 |
| vn-kr-localization-tools | 일본어 전용 비주얼 노벨 엔진에 한국어를 표시하기 위한 아카이브 재패킹, 폰트 리매핑, 적용·복구·확인 스크립트 (개인연구활용 목적으로 비공개되었음) | Python | 49개 / 약 3,100줄 | 2026-11 |
| rpgmaker-kr-localization-tools | RPG Maker MZ 문자열 추출, 번역 메모리 관리, 사본 빌드, 구조 검사, 버전 간 재매핑 (개인연구활용 목적으로 비공개되었음) | Python, JavaScript | 10개 / 약 2,100줄 | 2026-11 ~ 12 |
| [ontroller-mapper](https://github.com/DsharpK/ontroller-mapper) | 아케이드 컨트롤러를 WinUSB로 읽어 키보드·마우스 입력으로 바꾸는 프로그램. 지연을 실측해 기준을 판정했다 | Python(표준 라이브러리, ctypes) | 20개 / 약 2,300줄 | 2026-12 |
| gfl2-event-macro | 화면 캡처와 템플릿 매칭으로 상태를 판별해 반복 진행하는 매크로. 게임 없이 도는 상태 머신 셀프테스트 포함 (개인연구활용 목적으로 비공개되었음) | Python(OpenCV) | 12개 / 약 2,300줄 | 2026-11 |
| [vrc-avatar-editor-tools](https://github.com/DsharpK/vrc-avatar-editor-tools) | 셰이더 일괄 변환 창과 의상 파츠 등록 도구 | C#(Unity Editor) | 6개 / 약 1,800줄 | 2026-03, 12 |
| [claude-code-small-tools](https://github.com/DsharpK/claude-code-small-tools) | PDF·PNG 변환기, 영상 내려받기, 전원 모드 바로가기, 유저스크립트, Ghidra 보조 스크립트 | Python, PowerShell, JavaScript, Java | 19개 / 약 3,400줄 | 2026-06 ~ 12 |

규모는 코드 파일(`.py .kt .kts .cs .js .ps1 .bat .shader .java`) 수와 줄 수다. 문서와 설정 파일은 세지 않았다. 이름에 링크가 없는 저장소 5개는 비공개이고, 머리말의 합계에는 포함했다.

## 어떻게 일했나

저장소마다 남아 있는 자료로 확인할 수 있는 것만 적는다.

**계획을 먼저 세우고 승인한 뒤 구현했다.** Claude Code의 plan 모드에서 쓴 계획 문서를 그대로 실었다.

- `card2vrc/docs/PLAN.md`: 확인된 사실, 도구 설계, 위험과 대응, 자리를 비운 동안의 진행 규칙, 검증 항목, 미확인 사항
- `ontroller-mapper/docs/PLAN.md`: 펌웨어 수정과 PC 프로그램 방식을 비교해 후자를 고른 이유, 지연 판정 기준(추가 지연 99%가 1ms 미만)과 미달 시의 대안
- `vrc-ballcarry-testbed/docs/PLAN.md`(비공개): 확정된 범위와 우선순위, 당시 프로젝트 상태, 작업 순서, 미리 알아 둘 제약, 검증 항목
- `unreal-stage-fx-automation/docs/`: 연출 전체 계획, 자리를 비운 동안 이어서 진행하기 위한 자동화 계획, Houdini MCP 연결 계획

**분석과 디버깅 과정을 기록으로 남겼다.**

- `card2vrc/docs/notes/`: 작업 단위별 노트 5건. 무엇을 시도했고 무엇이 틀렸는지, 어떤 수치로 판정했는지가 적혀 있다
- `vrc-ballcarry-testbed/docs/PROGRESS.md`(비공개): 단계별 진행 기록
- `vn-kr-localization-tools/09_notes/`(비공개): 엔진 분석과 번역 적용 진행 기록. `02_work/`에는 실패한 실험 스크립트도 그대로 두었다
- `sd-lora-automation-scripts/docs/hand_fix_log.md`: 같은 시드로 조건 하나씩 바꿔 비교한 실험 기록
- `unreal-stage-fx-automation`: 조사 스크립트(`dump`, `scout`, `chk`) 뒤에 변경 스크립트(`build`, `fix`, `apply`)가 오는 순서가 파일 이름으로 남아 있다

**결과를 숫자나 테스트로 확인했다.**

- `ontroller-mapper`: 단위 테스트 21개, 실제 장치에서의 지연 실측값
- `gfl2-event-macro`(비공개): 게임 없이 도는 상태 머신 셀프테스트
- `card2vrc`: 자세별 관통 검사와 흔들림 시뮬레이션 리포트
- `rpgmaker-kr-localization-tools`(비공개): 빌드 뒤 구조 검사(`qa.py`)
- `unreal-stage-fx-automation`: 렌더 설정별 픽셀 차이 측정, 렌더 프레임의 조각 수 비교

**에디터와 도구를 자동으로 조작했다.** Unreal Editor, Houdini, Unity를 MCP로 연결해 Claude Code가 직접 조회하고 변경하게 했고, MCP로 안 되는 조작은 화면 캡처와 OS 입력으로 우회했다(`unreal-stage-fx-automation`, `vrc-ballcarry-testbed/Tools/unity-mcp.ps1`(비공개), `card2vrc/scripts/`).

## 읽을 때 알아 둘 점

- **커밋 날짜는 정리해서 올린 날이다.** 그동안 저장소 없이 작업 폴더에서만 만들어 왔기 때문에 커밋 이력이 실제 작업 과정을 보여 주지 않는다. 실제 작업 시기는 각 README의 "작업 기간"에 파일 수정 시각 기준으로 적었다.
- **공개용으로 정리한 사본이다.** 개인 PC의 경로, 계정, 키는 자리표시(`<WORK_DIR>` 등)로 바꿨다. 그래서 일부 스크립트는 경로를 채워야 실행된다.
- **넣지 않은 것이 있다.** 다른 사람이 권리를 가진 것은 올리지 않았다. 상용 게임과 유료 에셋의 데이터·이미지·번역문, 타사 프로그램과 라이브러리의 소스, 학습용 이미지와 모델 파일이 여기에 해당한다. 그런 자료에 묶여 있어 떼어 낼 수 없는 작업은 통째로 뺐다. 저장소마다 "저장소에 없는 것" 절에 무엇을 뺐는지 적었다.
- **일부 저장소는 비공개다.** 표에 "(개인연구활용 목적으로 비공개되었음)"이라고 적은 저장소 5개는 목록에만 올려 두었고 내용은 공개하지 않았다. `sd-lora-automation-scripts`는 학습 쪽 도구와 작업 기록만 공개했다.
- **대부분 한 번 쓰고 끝난 개인 도구다.** 범용 제품이 아니며, 각 README의 "한계" 절에 확인하지 못한 것과 알려진 문제를 적었다.
