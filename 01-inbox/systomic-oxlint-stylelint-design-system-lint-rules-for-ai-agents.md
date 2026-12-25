---
title: "systomic — 디자인 시스템을 문서가 아닌 린트 규칙으로 고정하는 Oxlint·Stylelint 플러그인 (v0.4.0, MIT)"
date: 2026-12-08
tags: [design/system, dev/frontend, ai/agent, dev/open-source]
description: "컴포넌트 위 주석(@systomic-allow 등)에 허용 props·클래스·필수 하위 파트를 계약으로 적으면 호출부가 어긋날 때 린터가 잡아낸다. AI 코딩 에이전트가 UI를 짤 때 디자인 시스템이 깨지는 문제를 겨냥한 도구로, README 기준 26개 규칙이 있다."
source: "https://www.threads.com/share/BAYF3t72mf"
---

# systomic

출처: [Threads @hoddukzoa, 2026-12-07](https://www.threads.com/@hoddukzoa/post/DgqDwKZEw9I) (본문 + 작성자 댓글 + 영상 첫 화면) → 저장소 [github.com/iduuck/systomic](https://github.com/iduuck/systomic), 문서 systomic.dev

> **읽은 범위**: Threads 본문·댓글을 읽었고, 영상은 첫 화면 한 장이 검은 화면이라 내용을 읽지 못했다. 저장소는 얕은 클론(2026-12-08 커밋 `ab38461`)으로 README, CHANGELOG 상단, 규칙 문서 목록, package.json을 읽었다. 설치·실행은 하지 않았고 개별 규칙 문서와 systomic.dev는 읽지 않았다.

## 무엇인가

- "Oxlint rules (JS plugin) that turn your design system into fixed rules." 규칙 이름은 `systomic/<rule>`, 설정은 `settings.systomic`. `.css`/`.scss`용으로 Stylelint 설정도 제공한다
- 라이선스 MIT, 버전 0.4.0(package.json). 규칙은 두 묶음: **recommended**(디자인 시스템 계약 위반, `error` 또는 `warn`)와 **suggestions**(모범 사례, 항상 `warn`이라 CI를 실패시키지 않음)
- 검사 범위: Tailwind 클래스, 인라인 스타일, StyleX, CSS 모듈과 import한 CSS, `@apply`. 클래스 문자열을 변수·`cva`/`tv`·import를 따라가며 추적한다
- 규칙 대부분은 X의 @n___vc가 올린 디자인 엔지니어링 노트에서 나왔다고 README가 밝힌다

## 핵심: 컴포넌트 계약 주석

- `component-overrides`(error): 컴포넌트에 달아 둔 `@systomic-allow` / `@systomic-disallow` 주석에 따라 허용되지 않는 props·클래스·스타일을 호출부에서 잡는다
- `required-parent`(`@systomic-inside`)와 `required-parts`(`@systomic-parts`): 필수 부모 안에 렌더링됐는지, 필수 하위 파트(Accordion, Dialog, Tabs 등)가 있는지 검사한다
- 즉 "허용 props·필수 하위 파트를 문서가 아니라 코드 옆 주석 계약으로" 적는 방식이다. 글의 설명과 README가 일치한다

## 규칙 수와 대표 규칙

- 글은 "25개 내장 규칙"이라 하지만 README 표(2026-12-08 시점)에는 recommended 22개 + suggestions 4개 = **26개**이고, `docs/rules`에도 26개 문서가 있다. CHANGELOG 0.4.0에 `letter-spacing`, `no-conditional-exit-content` 같은 규칙 추가가 적혀 있어, 글(12/7) 이후 규칙이 늘었는지는 확인하지 못했다
- 글 댓글이 든 예와 README 확인:
  - `concentric-radius`(warn): 중첩된 모서리가 동심원이 아닐 때. 안쪽 반지름은 바깥 반지름에서 패딩과 테두리를 뺀 값이어야 한다
  - `no-conditional-overlay`(error): 다이얼로그·시트·팝오버·메뉴를 `open` 대신 조건부 렌더링으로 열 때(닫힘 모션이 끊김)
  - `origin-aware-scale`(error): 드롭다운·팝오버 등이 트리거가 아닌 중앙에서 커질 때
  - `animation-duration`(warn): 요소별 허용 시간 초과(누름 160ms, 툴팁 200ms, 드롭다운 250ms, 기본 300ms, 토스트 400ms, 모달 500ms)
  - `focus-visible`(error, 자동 수정), `input-font-size`(16px 미만 입력창, iOS 자동 확대), `hit-slop`(24px 미만 클릭 영역), `tabular-nums`, `max-blur`(20px 초과 블러, suggestion)
- 그 밖: `no-hardcoded-values`, `enforce-skeleton`, `prefer-temporal`, `letter-spacing` 등

## 사용법 (README)

- `npm install --save-dev systomic oxlint` (CSS용은 `stylelint` 추가) 후 `.oxlintrc.json`에서 `configs/recommended.json`과 `configs/suggestions.json`을 extends하고 alias(`"@/": "src/"`)를 설정한다. 문서에 llms.txt와 Claude Code·Codex용 설정 프롬프트가 있다는 글 설명은 확인하지 못했다(문서 사이트를 읽지 않았다)

## 이 볼트와의 연결

- madi의 DESIGN.md는 디자인 규칙을 문서로 두는 방식이다. systomic은 그 규칙을 린터로 강제하는 쪽이라 비교 지점이 된다: [[design-md-ai-design-system]]
- 같은 작성자의 UI 개발 도구 소개: [[ui-diff-pr-before-after-screenshot-skill]]
