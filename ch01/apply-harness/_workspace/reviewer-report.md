## 판정
PASS

## 사유
1. 제목 `feat(harness): add commit message author/reviewer agents and skill`은 `type(scope): subject` 형식을 준수하며 길이 66자로 72자 제한 내이고, 명령형 현재시제(add)를 사용했다.
2. 검토 범위인 apply-harness 경로 4개 파일(`.claude/agents/commit-msg-author.md`, `.claude/agents/commit-msg-reviewer.md`, `.claude/skills/commit-message/SKILL.md`, `CLAUDE.md`)이 모두 신규 생성이며, scope `harness`와 subject("커밋 메시지 author/reviewer 에이전트 및 스킬 추가")가 이 변경 내용과 일치한다.
3. 본문 3줄이 각각 diff와 부합한다: (1) author/reviewer 에이전트와 commit-message 스킬 정의, (2) 위 세 파일의 구체 내용(에이전트 2개 + 스킬 1개), (3) `CLAUDE.md`에 `_workspace` 산출물 경로 및 `.claude/agents`/`.claude/skills` 위치 규칙 명시. diff에 없는 내용은 포함되지 않았다.

## 수정 지시
해당 없음 (PASS).
