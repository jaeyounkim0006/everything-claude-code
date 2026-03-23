---
name: Claude Code 유용 도구 레퍼런스
description: Claude Code 확장 도구, 플러그인, MCP 서버, 스킬 참조 목록
type: reference
---

## 설치된 도구
- find-skills 스킬: .claude/skills/find-skills/ (키워드로 스킬 탐색)
- MCP: context7, playwright, filesystem

## 유용한 외부 리소스
- **awesome-claude-code-toolkit**: github.com/rohitg00/awesome-claude-code-toolkit — 150+ 플러그인, 135 에이전트, 35 스킬
- **VibeIndex**: vibeindex.ai — 119,531개 도구 디렉토리 (스킬/플러그인/MCP/마켓플레이스)
- **CC101**: cc101.axwith.com/ko — Claude Code 한국어 입문 가이드 (20섹션)
- **gptaku_plugins**: github.com/fivetaku/gptaku_plugins — 스킬러들의수다, deep-research, 끼리끼리 등

## 추천 플러그인 (미설치, 필요시)
- skillers-suda: 자연어로 스킬 자동 생성 (/plugin marketplace add https://github.com/fivetaku/gptaku_plugins.git)
- deep-research: 멀티에이전트 7단계 리서치
- database-optimizer: SQLite 쿼리 최적화
- test-writer: 테스트 자동 생성
- code-guardian: 코드 리뷰/보안 스캔

## 권한 설정 참고
- Shift+Tab: 모드 전환 (Default→Auto-Accept→Plan)
- settings.json의 defaultMode: "bypassPermissions" (현재 적용됨)
- CLI: claude --dangerously-skip-permissions (완전 자동화용)
