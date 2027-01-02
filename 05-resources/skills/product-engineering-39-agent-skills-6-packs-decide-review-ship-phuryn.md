---
title: "Product Engineering — 결정부터 출시·운영까지 맡기는 에이전트 스킬 39개 6팩 (phuryn, MIT)"
date: 2027-01-01
tags: [ai/skill, ai/claude-code, ai/agent, productivity/pm]
description: "코딩만이 아니라 무엇을 만들지 조사·결정하고, 다른 모델이 리뷰하고, 결제·법률·모니터링까지 출시 게이트에 넣는 스킬 모음. 실서비스 4개에서 뽑았고 Claude Code·Codex·Cursor 등에서 동작한다. /product:start-here 하나로 시작."
source: "https://www.threads.com/share/BpHUOMDPZr"
---

# Product Engineering — 스킬 39개로 제품 출시까지

@toris.kr의 Threads 카드뉴스(7장, 2027-01-01)가 소개한 저장소 [phuryn/product-engineering](https://github.com/phuryn/product-engineering)이다. 카드 7장과 저장소 README·LICENSE를 읽었다. 스킬 본문(SKILL.md)과 소스는 읽지 않았고 아무것도 설치·실행하지 않았다.

## 무엇인가 (README 확인)

- 작성자 Pawel Huryn(MIT, 마지막 커밋 2026-12-29). "실서비스 4개를 만들며 얻은 스킬 39개": 무엇을 만들지 정하고 → 코딩 에이전트로 만들고 → 다른 모델이 리뷰하고 → 릴리스한다. 대상은 코딩 에이전트로 제품을 내는 PM·창업자·디자이너와, 코드뿐 아니라 제품을 운영하는 엔지니어.
- 동작: Claude Code, Codex, Cursor, Gemini CLI, OpenCode, GitHub Copilot 등 `SKILL.md`를 읽는 에이전트. README는 스킬 두 개가 제3자 작업을 개작했고 각 `NOTICE.md`에 고지가 있다고 밝힌다.
- 6개 팩:
  - **product**(무엇을 만들지 결정): `start-here`, `propose`(조사·핵심 화면·열린 결정을 한 문서로), 경쟁사 분석, 시장 세그먼트, 교두보 세그먼트, 가치 곡선, 가치 제안, `newcomer-check`, 성장 루프.
  - **ai-shipping**(서명할 수 있게 출시): `ship-check`, `code-review`, `independent-review`(새 리뷰어가 반복 검수), `release-gate`, `test-harness`, `document-app`, `derive-tests`, `static-audit`(보안·성능·법률 주장 점검) 등.
  - **agent-teams**: 다른 에이전트(Codex·Claude Code·Grok·Gemini 등)에게 위임하는 방법.
  - **agent-harness**: `handover`, `retro`, `agent-instructions`, `guardrail-hooks`, `flight-deck`, `windows-agent-shell`.
  - **app-stack**: Next.js·Supabase·Clerk·Netlify 기반 SaaS용(권한, 환경 분리, UI 디자인, 메일, 법적 페이지, 분석, 모니터링, MCP 서버, 임베디드 에이전트).
  - **work-humanizer**: 사실을 유지한 채 AI 티 나는 업무 글을 다시 쓴다.
- 핵심 원칙(README): 코드를 줄 단위로 보지 않고 **결정과 제품을 본다**. 작성한 세션은 자기 코드를 승인하지 않으며(문구·라벨·링크만 바뀐 변경은 사용자 동의로 생략 가능), 새 리뷰어(기본 Codex)가 검수한다. 1분 안에 확인할 수 있는 작은 변경은 계획 없이 바로 빌드·검수로 간다. 중간 규모 앱 클릭 확인은 15~20분이 권장이다.

## 시작법 (카드 4·README)

1. `claude plugin marketplace add phuryn/product-engineering`
2. 필요한 팩 설치: `claude plugin install product@product-engineering` 등
3. `/product:start-here` + 아이디어·버그·릴리스 (Codex는 `$product:start-here`)
4. 제안 → 계획 → 빌드 → 독립 리뷰 → 클릭 확인 → 출시
- 다른 에이전트는 `npx skills add phuryn/product-engineering`(Node.js 22.20 이상). 설치 후 `agent-instructions` 스킬을 한 번 적용해 AGENTS.md/CLAUDE.md에 연결하라고 안내한다. 기본 경로는 사용자 전체 설치이고 프로젝트 한정은 `--scope project`.

## 카드뉴스의 수치와 주의 (카드 2·5·7)

- 39개 스킬, 6개 팩, 실서비스 4개(AFK Pilot·AskOne·Staygreen·Inwitness, 모두 작성자 운영), 자동 스킬 설명 약 2,500토큰 상시(자동 실행 35개 기준). 이 2,500토큰은 README에도 있다.
- 카드의 GitHub 수치는 2026-12-31 확인 기준 별 1,330·포크 149·릴리스 101·커밋 508. **나는 이 수치를 확인하지 않았다.**
- 카드가 적은 주의 4가지: 토큰 비용(상시 약 2,500), Node 22.20+(`npx skills`), 일부 스킬은 Python 3.9+, `code-review`를 `~/.claude/skills`에 복사하면 내장 스킬을 대체한다.
- 카드 6의 "기존 모음과 비교"(아이디어 인터뷰 vs 근거 조사, 작성 세션 검수 vs 새 리뷰어, PR·배포에서 종료 vs 운영까지)는 README의 자기 비교표와 같은 내용이다. 경쟁 모음을 제3자가 평가한 것이 아니다.

## 읽지 못한 것

- 스킬 본문·CASE-STUDIES·WALKTHROUGH, 작성자의 유료 뉴스레터 글(productcompass.pm)은 읽지 않았다. 효과(출시까지 걸리는 시간·품질)에 대한 독립 검증은 없다.
- 4개 실서비스는 모두 작성자 본인 제품이라 사례는 자기 보고다.

## 메모 (내 해석)

- 같은 작성자의 PM 스킬 모음(65개)과 달리 "결정 → 독립 리뷰 → 출시 게이트"를 한 흐름으로 묶은 점이 다르다. 유료 사용자·결제·법률까지 다루는 범위가 넓은 만큼, 상시 토큰 비용과 기본이 "사용자 전체 설치"라는 점은 설치 전에 확인할 부분이다.
