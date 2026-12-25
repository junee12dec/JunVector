---
title: "Master Souls — 거장 10명의 원칙을 스킬로 묶은 오픈소스 (디터 람스·터프티·맥킨지·잡스 외, MIT)"
date: 2026-12-09
tags: [ai/skill, design/ui, ai/claude-code, dev/open-source]
description: "UI·발표자료·차트·기획서·카피·영상 대본에서 AI 티 나는 결과물을 줄이려고, 거장 10명의 원칙을 스킬로 만든 저장소. 스킬마다 시각 레퍼런스 시트, HTML 템플릿, 자동 검증 스크립트가 묶여 있고 npx skills add 한 줄로 설치한다."
source: "https://www.threads.com/share/BAX3X6HraR"
---

# Master Souls — 거장 10명의 원칙을 스킬로 묶은 오픈소스

출처: [Threads @needsbuilder, 2026-12-09](https://www.threads.com/@needsbuilder/post/DguS-Rsk71C) · 저장소 [needsbuilder/master-souls](https://github.com/needsbuilder/master-souls) (MIT, 읽은 시점 최신 커밋 `cb9b4d9`, 2026-12-09) · [라이브 데모](https://needsbuilder.github.io/master-souls/)

> **읽은 범위**: 글 본문, 작성자 댓글 1개, 첨부 이미지 1장(3-way 비교)을 읽었다. 저장소는 얕게 클론해 README 전문과 `dieter-rams-ui/SKILL.md` 앞부분, 파일 구성을 읽었다. 나머지 9개 스킬 본문, 검증 스크립트 실행, 라이브 데모는 열어 보지 않았다. "Baseline FAIL 10/10 → PASS 10/10"은 저장소가 자체 검증 스크립트로 낸 결과라는 README의 주장이다.

## 문제와 접근

- 글의 문제 설정: AI에게 UI·기획서·PPT를 맡기면 알록달록한 카드와 뻔한 문구가 나온다. 말로만 지시하면 AI 기본 스타일에서 못 벗어난다
- 접근: 텍스트 지침만 넣지 않고, 스킬 하나에 네 가지를 묶는다 (README 기준)
  1. 1600×1000 시각 레퍼런스 시트(`assets/reference-sheet.png`)
  2. CDN 없는 HTML/SVG 템플릿(`assets/*.html`)
  3. Node.js 검증 스크립트(`scripts/check-*.mjs`, 의존성 없음)
  4. 검증을 통과해야 PDF로 내보내는 CLI(`npm run export:pdf`)

## 스킬 10개

| 분야 | 스킬 | 모티프(비공식) | 검증 스크립트 |
|------|------|----------------|---------------|
| 디자인·데이터 | `dieter-rams-ui` | 디터 람스 10원칙 | `check-ui-restraint.mjs` |
| 디자인·데이터 | `edward-tufte-charts` | 에드워드 터프티 | `check-svg-chartjunk.mjs` |
| 발표 | `steve-jobs-keynote` | 스티브 잡스 키노트 | `check-slide-overflow.mjs` |
| 발표 | `mckinsey-deck` | 맥킨지 | `check-deck-structure.mjs` |
| 기획·글 | `amazon-6pager` | 아마존 워킹 백워즈 | `check-narrative-density.mjs` |
| 기획·글 | `paul-graham-essay` | 폴 그레이엄 | `check-pg-essay.mjs` |
| 마케팅·카피 | `david-ogilvy-copy` | 오길비 | `check-ogilvy-copy.mjs` |
| 마케팅·카피 | `april-dunford-positioning` | 에이프릴 던포드 | `check-positioning-canvas.mjs` |
| 영상·스토리 | `mrbeast-retention-script` | 미스터비스트 | `check-retention-script.mjs` |
| 영상·스토리 | `pixar-story-spine` | 픽사 22규칙 | `check-story-spine.mjs` |

## 첨부 이미지가 보여 주는 것

같은 한 줄 프롬프트("NotePulse 투자자 발표자료 5장 HTML")로 세 갈래를 비교한 카드다.
- 스킬 없이: 보라색 카드와 글 벽, 검증 7건 실패, 175단어
- `steve-jobs-keynote`: 35단어, 어두운 베젤 안에 노드 3개 다이어그램, 오류 0
- `mckinsey-deck`: 행동 제목과 WER 막대·폭포 차트, 118단어, 오류 0

## 설치와 사용

```bash
npx skills add needsbuilder/master-souls                      # 10개 전부
npx skills add needsbuilder/master-souls --skill dieter-rams-ui   # 하나만
```

- 저장소 도구: `npm run validate`, `npm run benchmark:verify`(10개 A/B 재현), `npm run export:pdf`, `npm run scaffold`(새 스킬 틀). Node 18 이상
- Claude Code, Cursor, Codex, Windsurf, Gemini CLI 등 Agent Skills 호환 도구에서 쓴다고 한다
- 모든 스킬은 비공식 해석이고 해당 인물·회사와 무관하다고 저장소가 밝힌다
- `dieter-rams-ui`는 SKILL.md에서 "더하기보다 빼기"를 핵심으로 두고, 강조색은 주요 행동 하나에만, 8px 간격 격자, 숫자는 `tabular-nums`로 맞추라고 쓴다

## 이 볼트와의 연결

- 같은 문제(AI 티 제거)를 다룬 스킬 목록: [[ai-ui-slop-removal-skills-7-unslop-impeccable-taste-emil-dashboard]], [[claude-code-design-setup-5-emil-impeccable-taste-figma-mcp-playwright-mcp]]
- 터프티 차트: [[tufte-ai-ascii-charts]]
- madi의 DESIGN.md처럼 규칙을 문서가 아니라 검증 가능한 형태로 고정하려는 방향: [[systomic-oxlint-stylelint-design-system-lint-rules-for-ai-agents]]
