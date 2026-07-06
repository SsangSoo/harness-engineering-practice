# Claude Code 사용 팁

## 기본 명령어

| 명령어 | 설명 |
|---|---|
| `/help` | 전체 명령어 및 단축키 목록 |
| `/config` | 모델, 테마, effort 설정 |
| `/clear` | 관련 없는 작업 사이에 컨텍스트 초기화 (긴 세션에서 중요) |
| `/resume` (`--continue`) | 이전 세션 이어가기 |
| `/plan` | 실제 편집 없이 변경안만 제안받는 플랜 모드 |
| `/code-review` | 현재 diff에 대한 버그·개선점 리뷰 |
| `/memory` | CLAUDE.md 및 자동 메모리 확인/편집 |
| `/compact` | 컨텍스트가 꽉 찼을 때 수동으로 대화 압축 |
| `/permissions` | 권한 규칙 확인 |
| `/mcp` | 연결된 MCP 서버 및 토큰 비용 확인 |
| `/hooks` | 설정된 훅 확인 |

## 키보드 단축키

- **`Shift+Tab`** — 권한 모드 순환 전환 (`default` → `acceptEdits` → `plan`)
- **`Esc`** — 작업 중 중단 (컨텍스트는 유지된 채 방향 재설정 가능)
- **`Esc` 두 번 또는 `/rewind`** — 코드/대화를 특정 체크포인트로 되돌리기
- **`Ctrl+G`** — 제안된 플랜을 기본 텍스트 에디터에서 직접 수정
- **`@파일명`** — 프롬프트에서 파일 직접 참조
- **이미지 드래그/붙여넣기** — 스크린샷, 목업 등 시각 자료 활용

## CLAUDE.md (프로젝트 메모리)

- 매 세션 자동 로드되는 지속 컨텍스트 — 코딩 컨벤션, 빌드 명령어, "항상 이렇게 해줘" 규칙 등을 기록
- **200줄 이내**로 유지 권장, 참고자료는 skills나 `.claude/rules/`로 분리
- `/init`으로 프로젝트 기반 초안 자동 생성
- `@path/to/file` 문법으로 다른 파일 import 가능
- `~/.claude/`(전역), 프로젝트 루트, 하위 디렉터리 등 계층적으로 배치 가능
- `.claude/rules/` — 특정 경로 파일에만 적용되는 규칙 (컨텍스트 절약)

## 커스텀 Skills

- `.claude/skills/스킬명/SKILL.md`로 생성
- `/스킬명`으로 수동 호출하거나, 관련성이 있으면 자동 로드
- 부작용이 있는 스킬은 frontmatter에 `disable-model-invocation: true`로 수동 호출만 허용
- 설명(description)은 시작 시 항상 로드되고, 본문은 실제 사용 시에만 로드되어 비용 절감

## 훅(Hooks) — 결정적 자동화

- CLAUDE.md는 권고적(advisory)이지만 훅은 **매번 반드시 실행**됨
- 대표적인 활용: 편집 후 자동 포맷팅, 위험한 명령 차단, 알림 전송, 변경사항 검증
- 주요 이벤트: `SessionStart`, `PostFileEdit`, `PreToolUse`, `PermissionRequest`, `SessionEnd`
- `.claude/settings.json`(프로젝트) 또는 managed settings에서 설정

## MCP 서버 — 외부 연동

- Model Context Protocol을 통해 Slack, DB, GitHub, Figma, 브라우저 등 외부 서비스와 연결
- `claude mcp add` 명령 또는 `.mcp.json` 편집으로 설정
- 스코프 3가지: local(현재 디렉터리), project(git에 커밋), user(전체 프로젝트 공통)
- `/mcp`로 연결 상태와 토큰 비용 확인

## 권한 모드 & 플랜 모드

| 모드 | 설명 |
|---|---|
| `default` | 읽기 전용, 편집/명령 실행 시 확인 요청 |
| `acceptEdits` | 파일 편집 및 일반 파일시스템 명령 자동 승인 |
| `plan` | 리서치만 수행, 승인 전까지 편집 없음 (`Ctrl+G`로 플랜 수정 가능) |
| `auto` | 백그라운드 안전성 분류기가 액션 검토 (Opus/Sonnet 4.6+ 필요) |
| `dontAsk` | 사전 승인된 도구만 실행 (CI/스크립트용) |

기본 모드는 `.claude/settings.json`에서 지정 가능:
```json
{"permissions": {"defaultMode": "plan"}}
```

## 서브에이전트 & 병렬 작업

- 조사 작업을 별도 컨텍스트로 위임해 메인 대화를 깔끔하게 유지
- 내장 에이전트: Explore(리서치), Plan(변경안 제안), Verify(검증)
- `.claude/agents/에이전트명.md`로 커스텀 에이전트 정의 가능
- `claude --worktree 브랜치명`으로 격리된 브랜치에서 병렬 세션 실행

## Git 워크플로우

- 커밋 메시지 자동 작성
- `gh` CLI 설치 시 PR 생성·관리 가능
- 세션이 PR과 자동 연결됨 (`--from-pr <번호>`로 재개 가능)
- 모든 프롬프트마다 체크포인트 생성 → `/rewind`로 복원

## 효과적으로 협업하는 법

1. 테스트, 빌드 명령어, 스크린샷 등 **검증 수단**을 제공해 피드백 루프를 닫기
2. **탐색 → 계획 → 코딩** 순서로 진행 (plan 모드 활용)
3. 파일과 제약사항을 구체적으로 명시
4. 관련 없는 작업 사이엔 `/clear`로 컨텍스트 적극 관리
5. 잘못된 방향이면 `Esc`로 빠르게 중단·수정
6. `@파일`로 직접 참조해 설명 대신 지시

---
*`/help`를 실행하면 언제든 전체 명령어를 볼 수 있고, `/powerup`으로 인터랙티브 튜토리얼도 제공됩니다.*
