---
title: "google-labs-code/stitch-skills — 시안·기준서·React 변환·데모 영상을 잇는 구글 랩스 스킬 16개 (Apache-2.0)"
date: 2026-12-04
tags: [ai/skill, design/system, dev/frontend, ai/mcp]
description: "구글 랩스가 공개한 Google Stitch용 에이전트 스킬 모음. 프롬프트 보강, DESIGN.md 추출, 토큰 검증을 거친 React 컴포넌트 변환, 멀티 페이지 루프, Remotion 데모 영상까지 16개 스킬을 3개 플러그인으로 묶었고 Stitch MCP와 API 키가 필요하다."
source: "https://www.threads.com/share/_yJl2rNCs"
---

# google-labs-code/stitch-skills

출처: [Threads @hatdi_letterbox, 2026-12-04](https://www.threads.com/@hatdi_letterbox/post/DgggNJsDa7Y) (카드뉴스 7장) → 저장소 [github.com/google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills). 작성자 소개: "AI로 시안만 뽑고 끝내면 다음 페이지마다 톤이 어긋나고 코드로 옮길 때 손이 많이 간다. stitch-skills를 붙이면 설계부터 영상까지 한 흐름으로 이어진다."

> **읽은 범위**: 카드뉴스 7장 전부와 저장소(얕게 내려받음, 마지막 커밋 2026-12-03)의 README·플러그인 구성·일부 SKILL.md를 읽었다. 스킬을 실제로 실행해 보지는 않았다. 카드뉴스 속 예시(색상값, 시안 이름 등)는 작성자의 설명용 도식이고 저장소의 출력 결과가 아니다.

## 한 흐름 (카드뉴스 기준)

| 단계 | 스킬 | 하는 일 |
|------|------|---------|
| 1. 시안과 기준 | `enhance-prompt` | 짧은 요청("깔끔한 대시보드")을 UX 키워드(여백 기준, 핵심 지표 배치, 컴포넌트 구조)로 보강 |
| | `design-md` | 색·서체·반경·간격 규칙을 `.stitch/DESIGN.md`로 추출. 다음 화면 생성 때 에이전트가 이 기준서를 먼저 읽는다 → 새 화면을 여러 장 뽑아도 톤이 흔들리지 않는다 |
| 2. 컴포넌트 변환 | `react-components`, `shadcn-ui` | Stitch 프로젝트 자료(HTML 시안·디자인 토큰·스크린샷) 수집 → 재사용 단위로 분리 → 모듈형 컴포넌트 출력. React Native 포함 |
| 3. 루프 확장과 영상 | `stitch-loop` | 첫 화면 기준을 유지하며 다음 페이지를 이어서 제작(메인 → 상세 → 설정) |
| | `remotion` | 시안 캡처에 줌·화면 전환·설명 자막을 입힌 소개 영상 코드 |

## 저장소 구성 (확인한 것)

16개 스킬이 3개 스킬 전용 플러그인에 들어 있다.

- **stitch-design** (6): `generate-design`, `manage-design-system`, `extract-design-md`, `extract-static-html`, `upload-to-stitch`, `code-to-design`
- **stitch-build** (5): `react-components`, `react-vite-dashboard`, `shadcn-ui`, `react-native`, `remotion`
- **stitch-utilities** (5): `design-md`, `enhance-prompt`, `stitch-loop`, `site-md`, `taste-design`

`code-to-design`은 반대 방향이다. 기존 웹 앱·컴포넌트(Vite, React, Angular, Vue)를 정적 HTML 추출 → 디자인 시스템 추출 → 업로드로 이어 Stitch 디자인으로 옮긴다. 스킬끼리 의존하므로 일부만 설치하면 필요한 것을 함께 넣어야 한다고 README가 경고한다.

**`react-components`의 검증 장치**: SKILL.md는 컴포넌트가 규칙을 모두 만족해야 하고 위반하면 `npm run validate`가 실패한다고 명시한다. `src/components/`와 `src/pages/`의 모든 `.tsx`에 이 검증을 돌리게 하고, `.stitch/metadata.json`의 `Last Sync Time`을 갱신하라고 한다. 카드뉴스의 "토큰 일관성 검증·AST 구문 검사"가 이 부분이다.

**`taste-design`**: 반(反)제네릭 UI 기준(엄격한 타이포, 보정된 색, 비대칭 레이아웃 등)을 강제하는 DESIGN.md를 생성하는 스킬이다. 이 볼트의 Taste Skill 계열과 이름이 겹치지만 같은 프로젝트인지는 확인하지 못했다.

## 설치와 전제

- **전제**: Stitch MCP 서버(`https://stitch.googleapis.com/mcp`)와 Stitch API 키(stitch.withgoogle.com → Settings → API Keys). 키는 전역 설정이나 환경 변수에 두고 git에 올리지 말라고 한다
- 지원 에이전트: Antigravity, Claude Code, Codex, Cursor, GitHub Copilot, OpenCode (카드뉴스는 Claude Code·Cursor·Gemini CLI·Codex)
- 설치: `npx skills add google-labs-code/stitch-skills` (전체는 `--skill '*'`), 또는 플러그인 번들 `npx plugins add google-labs-code/stitch-skills --target claude-code`. 에이전트에게 "이 저장소의 모든 스킬을 설치해 줘"라고 시키는 프롬프트도 README에 있다
- 카드뉴스의 `npx @_davideast/stitch-mcp init`은 README에서 찾지 못했다(제3자 패키지로 보인다). 저장소가 안내하는 MCP 등록은 `claude mcp add --transport http stitch https://stitch.googleapis.com/mcp --header "X-Goog-Api-Key: ..."`이다
- 라이선스 Apache-2.0. 카드뉴스는 "Stitch 웹은 구글 계정 로그인만으로 카드 등록 없이 쓸 수 있다"고 하지만 이는 작성자 설명이고 확인하지 못했다

## 이 볼트와의 연결

- 기준서를 먼저 고정하고 모든 화면이 그것을 읽게 하는 구조는 [[design-md-google-ai-design-system-standard]]의 DESIGN.md 표준을 실제 작업 흐름에 붙인 것이다
- Stitch + Claude Code 흐름은 [[google-stitch-claude-code-design-workflow]]와 같은 주제이고, 이쪽은 스킬 묶음이라는 점이 다르다
- 디자인 → 코드 변환 후 검증 스크립트가 통과해야 끝나는 방식은 [[um-ui-catalog-concept]]의 "검사 규칙" 층과 같은 발상이다
