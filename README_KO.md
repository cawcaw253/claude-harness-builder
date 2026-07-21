<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-brightgreen.svg" alt="Version">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/Claude_Code-Plugin-purple.svg" alt="Claude Code Plugin">
  <img src="https://img.shields.io/badge/Mode-Interactive_Wizard-green.svg" alt="Interactive Wizard">
</p>

# claude-harness-builder

[English](README.md) | **한국어**

Claude Code에게 이렇게 요청해 보세요.

```
이 프로젝트에 harness 구성해줘
.env와 인증서 파일은 Claude가 절대 읽지도 쓰지도 못하게 막아줘
테스트가 통과하기 전에는 작업을 끝내지 못하게 해줘
Claude가 실행한 모든 파일 수정을 감사 로그로 남겨줘
```

claude-harness-builder는 이런 요청에 대해 **단순 프롬프트가 아닌 Claude Code의 기능을 활용한** Harness를 구성하는 대화형 위저드 플러그인입니다.

CLAUDE.md나 skill에 "하지 마세요"라고 적는 것은 모델이 기억하고 따라주기를
기대하는 것일 뿐입니다 — 컨텍스트가 길어지면 잊히고, 어떤 것도 강제되지 않습니다.
이 위저드는 Claude Code가 제공하는 네이티브 메커니즘을 적극 활용합니다:

- **hooks** — 모든 도구 호출을 결정적 스크립트로 검사·차단·기록 (모델의 의지와 무관)
- **permissions** — 설정 계층의 하드 `allow`/`ask`/`deny` 벽 (hook이 뚫려도 유지)
- **custom commands** — 부작용 있는 절차를 사용자 전용으로 잠그는 슬래시 커맨드
- **CLAUDE.md 규칙** — 위 강제 계층과 짝을 이루는 유도 계층

그 결과 규칙이 아니라 **구조로 강제되는** harness가 만들어집니다. 6단계 위저드가
각 계층을 안내하고, 여러분이 자연어로 설명한 정책을 실제 hook 스크립트와 설정으로
변환하며, 모든 쓰기는 diff 확인 후에만 적용됩니다.

## 주요 기능

- **대화형 6단계 위저드** — 범위 선택 → 권한 → 규칙 → hooks → 커맨드 → 요약,
  매 단계 체크박스/선택지로 진행하고 모든 쓰기는 diff 확인 후 적용
- **7개 hook 이벤트 커버** — SessionStart, UserPromptSubmit, PermissionRequest,
  PreToolUse, PostToolUse, Stop/StopFailure, SessionEnd — 이벤트별 검증된
  템플릿과 2~3개 기본 정책 제공
- **자연어 → hook 변환** — 원하는 정책을 말로 설명하면 안전 스캐폴딩(킬스위치,
  재진입 가드, fail-open/closed)을 유지한 채 스크립트로 변환
- **병합 우선, 재개 가능** — 기존 settings.json/CLAUDE.md는 절대 덮어쓰지 않고
  병합; 진행 상태를 저장해 중단된 실행도 이어서 진행, 재실행은 멱등

## 워크플로우

```
Step 0: 인트로 — agentic loop 다이어그램과 개입 지점
    ↓
Step 1: 범위 선택 (project / local / user)
    ↓
Step 2: settings.json — 권한 프리셋 병합
    ↓
Step 3: CLAUDE.md — 규칙 스켈레톤 생성
    ↓
Step 4: Hooks — 체크박스 선택 후 hook별 step-by-step 구성
    ↓
Step 5: 커맨드 — 예시로 배우고 서술로 생성
    ↓
Step 6: 요약 — 검증 체크리스트 · 킬스위치 · 롤백
```

| 단계 | 페이즈 | 하는 일 |
|------|--------|---------|
| 0 | 인트로 | agentic loop 다이어그램과 각 hook 이벤트의 개입 지점을 설명 |
| 1 | 범위 | harness를 둘 위치 선택 (project / local / user) |
| 2 | 설정 | 권한 프리셋(시크릿 차단, 파괴적 bash 차단, 개발 명령 허용, 네트워크 사전 확인)을 settings.json에 병합 |
| 3 | CLAUDE.md | repo 근거 기반으로 생성한 규칙 스켈레톤을 마커 아래에 append |
| 4 | Hooks | 7개 hook 이벤트 체크박스 선택 후, hook별 step-by-step: 설명 → 예시 → 정책 선택/서술 → 확인 → 적용 |
| 5 | 커맨드 | `/commit` 류 예시로 커스텀 커맨드 개념을 설명하고, 사용자의 서술로부터 커맨드 생성 |
| 6 | 요약 | 적용 파일 표, 검증 체크리스트, 킬스위치, 롤백 안내 |

### agentic loop과 개입 지점

위저드는 Claude Code가 개입을 허용하는 지점을 중심으로 구성되어 있습니다.

- **SessionStart / UserPromptSubmit** — loop 실행 전에 컨텍스트 주입
- **PermissionRequest / PreToolUse / PostToolUse** — 모든 도구 호출을 검사·차단·감사
- **Stop / StopFailure** — 턴 종료 게이트 ("테스트가 정말 통과했나?")
- **SessionEnd** — 세션 종료 시 정리

여기에 이벤트가 아닌 두 개의 공통 계층이 더해집니다: **permissions**
(`allow`/`ask`/`deny` — 하드 fail-safe 벽)과 **CLAUDE.md 규칙**(hooks가 나서기 전에
모델을 유도). 위저드가 규칙 → 권한 → hooks 순서로 구축하는 것은 의도된 설계입니다:
규칙은 유도하고, 권한은 걸러내고, hooks는 강제합니다.

## 설치

### 마켓플레이스로 설치

```shell
/plugin marketplace add cawcaw253/claude-harness-builder
/plugin install claude-harness-builder@cawcaw253
```

### 전역 skill로 직접 설치

skill은 자체 완결형이라 플러그인 설치 없이 복사해서 쓸 수도 있습니다.

```shell
# 특정 프로젝트에서만 → /harness-builder
cp -r skills/wizard /path/to/project/.claude/skills/harness-builder

# 모든 프로젝트에서 → /harness-builder
cp -r skills/wizard ~/.claude/skills/harness-builder
```

커맨드 이름은 디렉토리 이름에서 오므로, 위 복사본은 `/harness-builder`로 호출됩니다.

## 사용법

Claude Code에서 다음과 같은 프롬프트로 트리거합니다.

```
/claude-harness-builder:wizard
이 프로젝트에 harness 구성해줘
이 repo에 가드레일 추가해줘
settings.json 권한이랑 hooks 설정해줘
```

특정 단계로 바로 이동할 수도 있습니다.

```
/claude-harness-builder:wizard hooks       # hooks 단계로 바로 이동
/claude-harness-builder:wizard settings    # 권한 설정만
```

## 이런 프롬프트를 시도해 보세요

설치 후 아래 프롬프트를 복사해 붙여넣으면 됩니다.

**팀 공유 가드레일 구성**
```
이 프로젝트에 harness를 구성해줘. 팀원 모두가 공유해야 하니 project 범위로,
시크릿 파일 보호와 파괴적 명령 차단을 기본으로 넣어줘.
```

**시크릿 보호만 빠르게**
```
/claude-harness-builder:wizard hooks
.env와 인증서 파일을 Claude가 절대 못 읽고 못 쓰게 막아줘.
쉘 리다이렉트로 우회하는 것도 막아야 해.
```

**테스트 게이트**
```
Claude가 작업을 끝냈다고 할 때 테스트가 실제로 통과했는지 검증하는
Stop 게이트를 만들어줘. 테스트가 깨져 있으면 턴을 못 끝내게.
```

**감사 로그**
```
Claude가 실행하는 모든 파일 수정과 git 명령을 JSONL 감사 로그로
남기고 싶어. PostToolUse hook으로 구성해줘.
```

## 안전 원칙

위저드가 생성하는 모든 산출물은 고정된 규칙을 따릅니다
([`skills/wizard/references/artifact-rules.md`](skills/wizard/references/artifact-rules.md) 참고):

- **쓰기 전 확인** — 정확한 내용/diff를 먼저 보여주지 않고는 아무것도 쓰지 않음
- **병합, 절대 덮어쓰지 않음** — 기존 settings.json / CLAUDE.md 내용은 보존
- **킬스위치** — 생성된 모든 hook에 `HARNESS_DISABLE_*` 환경변수 탈출구 제공
- **fail-open vs fail-closed** — 편의 hook은 조용히 저하되고, 강제 hook은 절대 조용히 허용하지 않음
- **Stop hook 재진입 가드** — 생성된 Stop 게이트는 세션 데드락 불가; StopFailure는 경고만
- **쉘 우회 차단** — 파일 보호 규칙은 동등한 쉘 리다이렉트도 함께 차단
- **강제 페어링** — 모든 hook 레드라인은 `permissions.deny` 백스톱과 함께 제안
- **재개 가능** — 진행 상태를 `.claude/.harness-builder-state.json`에 저장; 중단된 실행은 이어서 진행, 재실행은 멱등

## 구조

```
claude-harness-builder/
├── .claude-plugin/
│   ├── plugin.json               # 플러그인 매니페스트
│   └── marketplace.json          # 마켓플레이스 카탈로그 (이 repo 자체가 마켓플레이스)
├── README.md                     # 영어 문서 (기본)
├── README_KO.md                  # 한국어 문서
└── skills/
    └── wizard/                   # /claude-harness-builder:wizard
        ├── SKILL.md              # 위저드 오케스트레이터: 계약, 상태 프로토콜, 단계 디스패치
        ├── references/           # 단계 진입 시에만 로드되는 단계별 플레이북
        │   ├── agentic-loop.md   # Step 0: loop 다이어그램 + 3계층 개입 설명
        │   ├── phase-settings.md # Step 2: 권한 프리셋 + 병합 알고리즘
        │   ├── phase-claude-md.md# Step 3: CLAUDE.md 스켈레톤 + 마커 append 전략
        │   ├── phase-hooks.md    # Step 4: 체크박스 호출 형태 + hook별 프로토콜
        │   ├── hooks-catalog.md  # 7개 hook 이벤트: 역할, 기본 정책, 안전 테스트, 함정
        │   ├── artifact-rules.md # 모든 스크립트가 지켜야 할 12개 생성 규칙
        │   └── phase-commands.md # Step 5: 예시 기반 교육 + 서술로부터 생성
        └── templates/
            └── hooks/            # {{PLACEHOLDER}} 치환 방식 스크립트 템플릿
                ├── session-start-context.sh
                ├── prompt-keyword-trigger.sh
                ├── pretooluse-guard.sh
                ├── pretooluse-rules.json
                ├── posttooluse-audit.sh
                └── stop-gate.sh  # Stop + StopFailure를 스크립트 하나로
```

## 생성 결과물

위저드가 호스트 프로젝트에 생성하는 파일:

```
your-project/
├── .claude/
│   ├── settings.json             # 권한 프리셋 + hooks 등록 (병합)
│   ├── hooks/                    # 생성된 hook 스크립트 (chmod +x)
│   │   ├── pretooluse-guard.sh
│   │   ├── pretooluse-rules.json
│   │   └── stop-gate.sh
│   ├── commands/                 # 서술로부터 생성된 커스텀 커맨드
│   │   └── <your-command>.md
│   └── .harness-builder-state.json   # 위저드 진행 상태 (재개용)
└── CLAUDE.md                     # 마커 아래에 append된 규칙 스켈레톤
```

## 로컬 테스트 / 검증

```shell
claude plugin validate .
/plugin marketplace add ./claude-harness-builder
```

main으로의 push/PR마다 CI가 JSON 매니페스트, semver 버전, hook 템플릿
(문법 + shellcheck), 플러그인 구조(`claude plugin validate`)를 검증합니다.

## 업데이트

플러그인은 `.claude-plugin/plugin.json`의 `version` 필드(semver)로 버저닝됩니다.
버전 범프 없이 푸시된 커밋은 사용자에게 배포되지 않으며 — version 문자열이 바뀔 때
릴리스가 일어납니다. `/plugin marketplace update cawcaw253`으로 새로 고칩니다.

## FAQ

<details>
<summary><b>Q1. 이미 settings.json과 CLAUDE.md가 있는데 덮어쓰지 않나요?</b></summary>

**A.** 덮어쓰지 않습니다. 위저드의 핵심 규칙이 "병합, 절대 clobber 금지"입니다.
permissions 배열은 기존 항목을 보존한 채 합집합으로 병합되고, CLAUDE.md는
`<!-- harness-builder -->` 마커 블록 안에만 append합니다. 모든 쓰기는 diff를
먼저 보여주고 승인을 받으며, 유효하지 않은 JSON을 만나면 수정 없이 멈춥니다.
</details>

<details>
<summary><b>Q2. 생성된 hook이 세션을 망가뜨리면 어떻게 끄나요?</b></summary>

**A.** 세 가지 층위의 탈출구가 있습니다: ① hook마다 `HARNESS_DISABLE_*`
환경변수 킬스위치, ② `settings.local.json`의 `disableAllHooks: true`로 전체
비활성화, ③ Step 6 요약이 출력하는 파일별 롤백 명령. 또한 Stop 게이트는
`stop_hook_active` 재진입 가드를 강제로 포함해 데드락이 원천적으로 불가능합니다.
</details>

<details>
<summary><b>Q3. hook만으로 보안이 보장되나요?</b></summary>

**A.** 아닙니다. hook 매칭은 best-effort라 위저드는 모든 강제(enforcement)
정책을 `permissions.deny` 규칙과 **쌍으로** 제안합니다 — hook이 뚫려도 권한
계층이 막습니다. 파일 보호 규칙은 쉘 리다이렉트 우회(`echo x > .env`)까지 함께
차단하도록 생성됩니다. 이 다층 설계가 Step 2(권한)가 Step 4(hooks)보다 먼저
오는 이유입니다.
</details>

## 참고

- Hooks: https://code.claude.com/docs/en/hooks
- Settings: https://code.claude.com/docs/en/settings
- Skills: https://code.claude.com/docs/en/skills
- Plugins: https://code.claude.com/docs/en/plugins
- Marketplaces: https://code.claude.com/docs/en/plugin-marketplaces

## 라이선스

MIT
