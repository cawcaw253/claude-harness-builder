[English](../en/README.md) | [한국어](../ko/README.md)

# claude-harness-builder

프로젝트에 **harness를 구축해 주는** [Claude Code](https://code.claude.com) 대화형
위저드 플러그인입니다: settings.json 권한 프리셋, CLAUDE.md 규칙 스켈레톤, 준비된
템플릿으로 생성하는 강제(enforcement) hooks, 그리고 사용자의 설명으로부터 만들어지는
커스텀 슬래시 커맨드까지.

`/claude-harness-builder:wizard`를 호출하거나 — 그냥 *"이 프로젝트에 harness 구성해줘"*
라고 요청하면 — 6단계 위저드가 매 쓰기 전 확인을 거치며 각 계층을 안내합니다.

## 무엇을 구축하나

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

## 안전 원칙

위저드가 생성하는 모든 산출물은 고정된 규칙을 따릅니다
([`skills/wizard/references/artifact-rules.md`](../../skills/wizard/references/artifact-rules.md) 참고):

- **쓰기 전 확인** — 정확한 내용/diff를 먼저 보여주지 않고는 아무것도 쓰지 않음
- **병합, 절대 덮어쓰지 않음** — 기존 settings.json / CLAUDE.md 내용은 보존
- **킬스위치** — 생성된 모든 hook에 `HARNESS_DISABLE_*` 환경변수 탈출구 제공
- **fail-open vs fail-closed** — 편의 hook은 조용히 저하되고, 강제 hook은 절대 조용히 허용하지 않음
- **Stop hook 재진입 가드** — 생성된 Stop 게이트는 세션 데드락 불가; StopFailure는 경고만
- **쉘 우회 차단** — 파일 보호 규칙은 동등한 쉘 리다이렉트도 함께 차단
- **강제 페어링** — 모든 hook 레드라인은 `permissions.deny` 백스톱과 함께 제안
- **재개 가능** — 진행 상태를 `.claude/.harness-builder-state.json`에 저장; 중단된 실행은 이어서 진행, 재실행은 멱등

## 설치

```shell
/plugin marketplace add cawcaw253/claude-harness-builder
/plugin install claude-harness-builder@cawcaw253
```

그다음 실행:

```shell
/claude-harness-builder:wizard
```

### 플러그인 설치 없이 사용하기

skill은 자체 완결형이라 프로젝트(또는 홈 디렉토리)에 바로 복사해서 쓸 수도 있습니다.

```shell
# 특정 프로젝트에서만 → /harness-builder
cp -r skills/wizard /path/to/project/.claude/skills/harness-builder

# 모든 프로젝트에서 → /harness-builder
cp -r skills/wizard ~/.claude/skills/harness-builder
```

커맨드 이름은 디렉토리 이름에서 오므로, 위 복사본은 `/harness-builder`로 호출됩니다.

## 구조

```
claude-harness-builder/
├── .claude-plugin/
│   ├── plugin.json               # 플러그인 매니페스트
│   └── marketplace.json          # 마켓플레이스 카탈로그 (이 repo 자체가 마켓플레이스)
├── docs/
│   ├── en/                       # 영어 문서
│   │   └── README.md
│   └── ko/                       # 한국어 문서
│       └── README.md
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

## 로컬 테스트 / 검증

```shell
claude plugin validate .
/plugin marketplace add ./claude-harness-builder
```

## 업데이트

플러그인은 `.claude-plugin/plugin.json`의 `version` 필드(semver)로 버저닝됩니다.
버전 범프 없이 푸시된 커밋은 사용자에게 배포되지 않으며 — version 문자열이 바뀔 때
릴리스가 일어납니다. `/plugin marketplace update cawcaw253`으로 새로 고칩니다.

## 관련 프로젝트

- [cawcaw253/claude-plugins](https://github.com/cawcaw253/claude-plugins) — 그쪽의
  `harness-plugin`은 harness를 *설명*합니다(agentic loop, 설정 범위, hooks, 규칙,
  커맨드, 워크플로우, 메모리); 이 플러그인은 harness를 *구축*합니다. 둘은 독립적이며
  서로를 필요로 하지 않습니다.

## 참고

- Hooks: https://code.claude.com/docs/en/hooks
- Settings: https://code.claude.com/docs/en/settings
- Skills: https://code.claude.com/docs/en/skills
- Plugins: https://code.claude.com/docs/en/plugins
- Marketplaces: https://code.claude.com/docs/en/plugin-marketplaces

## 라이선스

MIT
