# No More Skills — Game (`nmsg`)

[English](README.md) | **한국어**

게임 개발 스킬 50~60개를 매 대화창 시스템 프롬프트에 다 올려두지 마세요.

**`nmsg`**는 **3개의 핵심 스킬로 구성된 엔진 중립 게임 개발 메타 스킬 묶음**입니다 (Antigravity, Claude Code, Cursor, Codex 등 표준 `SKILL.md` 지원 에이전트 공용). 사용자가 진행할 단계를 부르면, 그 작업에 맞는 외부 게임 개발 스킬을 찾아 반드시 불러와 따릅니다. 내장 체크리스트는 단계 관리와 완료 검증에 쓰고, 맞는 외부 스킬이 없을 때만 작업 절차로 사용합니다. 기본은 단일 실행이며 병렬 작업은 별도 요청이나 규모가 큰 독립 작업에만 적용합니다.

**Godot, Unity, Unreal, Web(Phaser/Three/Pixi), Roblox, Bevy, GameMaker, LÖVE** 등 어떤 게임 엔진에서도 동작합니다.

---

## 왜 딱 3개 스킬인가요?

```mermaid
flowchart LR
    U["사용자"] -->|"선택 0단계"| SK["nmsg-skills"]
    U -->|"상태 진단 · 1~8단계"| SP["nmsg-step"]
    U -->|"슬라이스 반복"| LP["nmsg-loop"]

    SK -->|"격리 보관 · 인덱싱"| K[".tools/skills/<단계>/INDEX.md"]
    SP & LP --> S[".tools/nmsg-state.md"]
    SP & LP --> D[".tools/design/ + slices/"]
    SP & LP -->|"적합한 스킬은 반드시 로드"| K
```

| 스킬명 | 역할 | 호출 예시 |
|---|---|---|
| `nmsg-skills` | **0단계(선택).** 로컬 증분 검사와 단계별 분류·인덱싱. 웹 수집과 전체 재분류는 승인 후 진행 | `nmsg-skills` / `nmsg-skills local` |
| `nmsg-step` | **상태 진단 + 도움말 + 1~8단계 실행기.** 인자 없이(`state`) 부르면 상태 진단(최초 실행 시 1~8단계 요약 포함), `help`로 언제든 전체 단계 조회, `1`~`8` 또는 단계명(`setup`..`ship`)으로 해당 단계 실행 | `nmsg-step` / `nmsg-step help` / `nmsg-step qa` |
| `nmsg-loop` | **수직 슬라이스 반복 루프.** 선행 조건이 끝난 다음 슬라이스를 잡아 `4 구현 → (필요 시) 5 에셋 → 미니 QA` 수행, 독립 슬라이스 병렬 지원, 1사이클마다 체크포인트 정지 | `nmsg-loop` / `nmsg-loop parallel` |

---

## 8단계 개발 흐름 (`nmsg-step`)

| 번호 | 별칭 | 다루는 내용 | 병렬 실행 |
|---|---|---|---|
| `1` | `setup` | 엔진 프로젝트 초기화, 버전 고정, 린터, 에디터/MCP/CLI 도구 기록 | 순차 |
| `2` | `plan` | 아이디어 브레인스토밍, 코어 루프 확정, `.tools/design/` 번호별 기획서 작성 | 순차 |
| `3` | `slice` | 기획을 플레이 가능한 5~10개 수직 슬라이스 파일(`.tools/design/slices/`)로 분해 | 순차 |
| `4` | `build` | 최초 1회 코어 아키텍처(`04_architecture.md`) + 슬라이스 기능 구현 | 뼈대: 순차 / 슬라이스: 병렬 가능 |
| `5` | `asset` | 2D/3D 에셋, UI/HUD, 사운드, 연출(Juice) 생성·고도화 | 병렬 가능 |
| `6` | `polish` | 게임성·조작감, 맵/레벨 동선, 밸런스, UX, (해당 시) 경제·보안 세부 점검 | 병렬 가능 |
| `7` | `qa` | 자동 테스트, 플레이테스트 QA, 원인 기반 버그 수정, 측정 기반 최적화 | 병렬 가능 |
| `8` | `ship` | 라이선스/정책 점검, 플랫폼별 릴리스 빌드, 스토어 준비, 스모크 테스트, 롤백 | 병렬 가능 |

> **프로필 조건부 적용**: `.tools/nmsg-state.md`에 `engine`, `dimension`, `network`, `platform`, `monetization`을 기록해두면, 싱글 2D 무료/유료 게임에서는 멀티플레이 넷코드·인앱결제·3D 리깅 점검을 자동으로 건너뜁니다.

---

## 1분 설치

[`skills/`](skills/) 안의 3개 폴더를 하위 파일까지 함께 복사해 같은 상위 경로에 둡니다. 사용 중인 에이전트의 글로벌(또는 워크스페이스) 스킬 폴더 예시는 다음과 같습니다.

- **Antigravity**: `~/.gemini/config/skills/` (또는 워크스페이스 `.agents/skills/`)
- **Claude Code**: `~/.claude/skills/` (또는 프로젝트 `.claude/skills/`)
- **Cursor**: `~/.cursor/skills/` (또는 프로젝트 `.cursor/skills/`)
- **Codex / 기타 공용 에이전트**: `~/.agents/skills/` 또는 호환 스킬 CLI(`npx skills add <저장소-URL>`)

글로벌에 딱 1번만 설치해두면, 각 게임 프로젝트 폴더 안에 독립된 `.tools/skills/`와 `.tools/design/`이 생성되어 프로젝트 간 엔진 스킬이 절대 섞이지 않습니다.

---

## 게임 프로젝트 내부에 생성되는 구조

```text
my-game-project/
└── .tools/
    ├── nmsg-state.md              # 엔진 프로필, 보유 MCP/CLI 도구, 단계 진행 상태
    ├── design/                    # 독립적인 번호별 설계 문서 (ICM 방식)
    │   ├── CONTEXT.md             # 파일 카탈로그 (포인터만 기록)
    │   ├── 01_overview.md         # 코어 루프 & MVP 범위
    │   ├── 02_mechanics.md        # 필요할 때만 생성
    │   ├── 03_world_assets.md     # 필요할 때만 생성
    │   ├── 04_architecture.md     # 4단계 최초 1회 생성
    │   └── slices/
    │       ├── _index.md          # 슬라이스 대기열 & 상태 요약표
    │       └── 01_core_loop.md    # 1슬라이스 = 1파일 (status, depends_on, needs_assets, Check)
    └── skills/                    # 선택적 엔진별 격리 스킬 (기본 프롬프트 토큰 낭비 없음)
        ├── INDEX.md               # 전체 요약 + 출처/라이선스 + 보안 스캔 상태
        ├── 01-setup/ .. 08-ship/  # 단계별 INDEX.md + 세부 스킬
        └── shared/                # 다단계 공통 스킬
```

- **0단계 없이도 사용 가능**: `nmsg-skills`를 생략하고 `.tools/skills/`에 직접 스킬을 넣거나, 에이전트에 설치된 스킬을 쓸 수 있습니다. 맞는 외부 스킬이 없으면 `nmsg-step`의 내장 범용 체크리스트로 진행합니다.
- **외부 스킬 선택**은 작업에 포함된 전문 영역마다 가장 맞는 스킬을 고르고, 관련 없는 스킬은 불러오지 않습니다. 로드에 실패하면 내장 절차로 조용히 넘어가지 않고 그 영역을 보류한 뒤 사용자에게 묻습니다. 모든 응답 끝에는 실행한 `nmsg` 스킬명과 적용한 외부 스킬명을 `Skills used: ...` 한 줄로 출력하며, 단계·루프 보고에는 내장 절차 사용 사유와 로드 실패도 함께 표시합니다. 적합성이 같으면 단계별 목록의 `Chars`가 작은 스킬을 우선합니다. 기존 목록에 이 열이 없어도 동작합니다.
- **슬라이스 실행**은 `nmsg-loop 02`처럼 지정하거나 `Checkpoint`의 `Next`, 진행 중, 대기 순으로 고릅니다. `## References`에 `../02_mechanics.md#movement`처럼 절을 지정할 수 있습니다. 헤더와 인덱스가 다르면 실제 슬라이스의 헤더를 따릅니다. 구현, 에셋, 검증마다 맞는 외부 스킬을 먼저 적용하고 상태 파일은 종료 시 묶어 갱신합니다. 기본 순서와 다른 슬라이스를 지정했을 때만 시작하면서 `Next`를 먼저 기록해, 중단돼도 그 슬라이스부터 재개합니다. `04_architecture.md`는 슬라이스에 링크가 있으면 해당 절만, 없으면 한 번만 읽습니다. `nmsg-step` 폴더에 접근할 수 없어도 독립 실행할 수 있습니다.
- **증분 검사**는 `node "<nmsg-skills 절대경로>/scripts/scan_skills.mjs" "<프로젝트 .tools/skills 절대경로>" --unclassified`로 실행합니다. Python은 `python`과 `scan_skills.py`를 사용합니다. 기본 `local`은 단계별 `INDEX.md`에 등록된 스킬을 건너뛰고, 분류 폴더에 직접 넣은 미등록 스킬은 검사합니다. 등록됐지만 파일이 없으면 `MISSING`으로 표시합니다. 승인 기록이 없는 등록 스킬의 내용 변경은 전체 검사로 확인합니다. 모든 모드에서 `_quarantine/`을 제외합니다.
- **검사 도구**는 `skills/nmsg-skills/scripts/`의 Python 또는 Node 스크립트 하나로 실행합니다. 의존성 설치 없이 지원하는 텍스트 파일의 패턴을 검사하며, 설명은 최대 280자로 표시합니다. `Chars`는 원문 문자 수입니다. 스크립트 실행은 모델을 호출하지 않으며 결과를 읽을 때는 토큰이 듭니다.
- **검사 결과**에서 `OK`는 검사 범위 내 경고 없음, `WARN`은 경고 발견, `INCOMPLETE`는 512 KiB 초과, 실행 파일, 압축 파일, 링크, 읽기 실패 등으로 검사가 누락된 경우입니다. 경고와 누락이 함께 있으면 `WARN`으로 표시하고 누락 경로도 남깁니다. 표에는 종류별로 3개까지만 표시하고 `--json`은 전체를 출력합니다. `WARN`은 기본적으로 격리합니다. 둘 다 사용자가 해당 파일과 사유를 확인하고 명시적으로 승인한 경우에만 활성화하며, 경로·폴더 해시·사유를 `.tools/skills/INDEX.md`에 기록합니다. 승인 후 폴더 내용이 바뀌면 다음 검사에서 `approval=stale`로 표시되어 다시 검토합니다. 실행 환경이 없으면 수동으로 설명만 추리고 검토가 끝날 때까지 활성화를 보류합니다.

---

## 라이선스

[MIT](LICENSE)
