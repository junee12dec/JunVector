---
title: "Meta Astryx — 8년·13,000개 앱에서 쓴 디자인 시스템을 MIT로 공개, 사람과 AI 에이전트가 같은 규칙을 본다"
date: 2026-12-07
tags: [design/system, ai/agent, dev/frontend, dev/open-source]
description: "Meta가 사내에서 키운 React 19+ UI 시스템 Astryx를 MIT로 공개했다. 컴포넌트 150개+, 공식 테마 7종, 4단계 커스터마이징(swizzle), 에이전트용 CLI·MCP·AGENTS.md 생성이 한 묶음이다. 저장소 기준 현재 베타."
source: "https://www.threads.com/share/BAY7Fb2_K2"
---

# Meta Astryx

출처: [Threads @hatdi_letterbox, 2026-12-07](https://www.threads.com/@hatdi_letterbox/post/DgoHAyQlR1B) (카드뉴스 7장) → 저장소 [github.com/meta/astryx](https://github.com/meta/astryx), 문서 astryx.atmeta.com

> **읽은 범위**: Threads 본문과 이미지 7장을 모두 읽었다. 저장소는 얕은 클론(2026-12-06 커밋 `08c8090`)으로 README, LICENSE, CLI README의 해당 부분만 읽었다. 패키지를 설치하거나 실행하지 않았고, 컴포넌트 소스·docs 사이트·astryx.atmeta.com은 읽지 못했다. 카드의 `astryx.atmeta.com/mcp` 주소는 확인하지 못했다.

## 무엇인가

- 사내에서 8년간 자라 Meta에서 가장 많이 쓰이고 가장 큰 디자인 시스템이고 13,000개+ 앱에 쓰인다고 README가 밝힌다. 카드는 "13,000개 앱에서 검증"이라고 요약한다
- React 19 이상 + [StyleX](https://stylexjs.com) 기반이다. 사용자는 미리 컴파일된 CSS를 불러오면 되고 빌드 플러그인이나 스타일 라이브러리가 필요 없다. 스타일은 `className`으로 Tailwind·CSS Modules·일반 CSS로 덮어쓴다
- 라이선스는 MIT(저작권 Meta Platforms, 2026)이다. **README에 "Currently in Beta"라고 적혀 있고** 코어 버전은 0.7.20이다. 카드에는 베타 언급이 없다
- 컴포넌트 150개+, 접근성·키보드 탐색, 다크 모드, 폼 위저드·테이블 페이지·상세 화면 같은 패턴 템플릿을 갖췄다

## 테마 7종

`neutral`(기본), `butter`, `chocolate`, `matcha`, `stone`, `gothic`(다크 전용), `y2k`. 저장소 `packages/themes`에 7개 디렉터리가 있다. 테마는 CSS 변수 덮어쓰기라 컴포넌트 구조를 건드리지 않고 색·폰트·모서리를 바꾼다. 카드는 `defineTheme()`으로 자기 브랜드 테마를 정의할 수 있다고 한다(이 함수는 저장소에서 확인하지 않았다).

## 4단계 커스터마이징

1. Props 조합 (크기·상태·변형)
2. 테마 토큰 조정 (전역 스타일)
3. 컴포넌트 오버라이드 (CSS·CSS Modules·Tailwind 클래스)
4. `npx astryx swizzle Button` — 컴포넌트 원본 소스를 내 프로젝트로 복사해 직접 소유. CLI README에 `swizzle` 명령이 있고, 복사 영수증(파일 수·StyleX 사용 여부)을 돌려준다고 적혀 있다

## 에이전트 쪽 (이 자료의 핵심)

- "사람과 AI가 같은 참조로 같은 방식으로 만든다"가 README의 원칙이다. API·문서·CLI를 함께 설계했다고 한다
- 설치: `@astryxdesign/core`, `@astryxdesign/theme-neutral`, `@stylexjs/stylex` + 개발 의존성 `@astryxdesign/cli`
- `npx @astryxdesign/cli init`은 질문 없이 시작 단계를 안내하고 Astryx 가이드를 `AGENTS.md`/`CLAUDE.md`에 저장한다. 카드는 `--features agents` 옵션을 쓰는 형태로 소개한다(CLI README에 `--features` 오류 코드는 있으나 옵션 값 목록은 읽지 않았다)
- `astryx component <이름>`, `astryx docs <주제>`에 `--dense`를 붙이면 토큰 절약형 문서가 나온다(CLI README 확인)
- 명령을 못 돌리는 AI 도구용으로 **`astryx mcp`가 모든 명령을 stdio MCP 도구로 제공**한다(CLI README 확인). 카드가 말하는 원격 주소 `astryx.atmeta.com/mcp`는 README에서 찾지 못해 미확인이다
- 카드는 Claude Code·Cursor·Codex와 바로 연동된다고 소개한다 (연동 절차는 읽지 않았다)

## 도입 전 확인 (카드 + README)

- React 19 이상이 필요하다. 구버전 프로젝트는 업그레이드가 먼저다
- StyleX를 몰라도 쓸 수 있다(CSS 한 줄 import)
- 베타라 API가 바뀔 수 있다. 차트 패키지(`vega`, `charts`)는 npm에 canary 태그로만 있고 안정 버전이 없다(README)
- 이 노트는 실제 설치·렌더링을 해보지 않았다

## 이 볼트와의 연결

- 에이전트가 읽도록 설계한 UI 카탈로그라는 점에서 [[lucian-uxui-prompt-480-ui-elements-copy-paste-agent-skill]]과 같은 계열이다. Astryx는 컴포넌트 코드와 CLI·MCP까지 갖춘 쪽이다
- 디자인 시스템을 에이전트에게 먹이는 흐름은 [[ai-design-skills-top-10-github-640k-stars]]와 [[google-stitch-skills-16-design-to-react-remotion]]에서도 이어진다
