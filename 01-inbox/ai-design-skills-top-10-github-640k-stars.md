---
title: "GitHub 별 64만 개 넘는 AI 디자인 스킬 10개 — Hallmark·UI/UX Pro Max·Taste Skill 외"
date: 2026-12-05
tags: [ai/skill, design/ui, design/resources]
description: "AI로 만든 웹사이트가 촌스러운 이유를 프롬프트가 아니라 디자이너의 지식과 작업 방식을 직접 주는 스킬로 푸는 10개 목록. 별 수와 저장소 주소가 함께 있고, 볼트에 없던 Scroll World·Frontend Slides·AI Website Cloner는 저장소 README로 보강했다."
source: "https://www.threads.com/share/BAU-ggJ21j"
---

# GitHub 별 64만 개 넘게 받은 AI 디자인 스킬 10개

출처: [Threads @miki__7018, 2026-12-04](https://www.threads.com/@miki__7018/post/DgiIa4OH7eI). 작성자 소개: "AI로 만든 웹사이트, 왜 늘 촌스러울까? 프롬프트만 계속 고치는 대신 디자이너의 지식과 작업 방식을 AI에 직접 준다. 레이아웃·애니메이션·인터랙션까지 다 있다." 글의 출처로 X 게시물(@Nona_xai)을 밝혔다.

> **읽은 범위**: 본문, 작성자 댓글 4개, 첨부 이미지 1장(웹사이트 히어로 예시 시안)을 읽었다. 별 수(K)는 모두 작성자가 쓴 값이며 확인하지 못했다. 목록 10개 중 볼트에 없던 3개(Scroll World, Frontend Slides, AI Website Cloner)는 저장소를 얕게 내려받아 README를 읽었고, 나머지는 기존 노트를 따른다. 스킬을 실행해 보지는 않았다.

## 목록 (작성자 기준, 별 수는 작성자 표기)

| # | 이름 | 별 | 작성자 한 줄 | 저장소 | 볼트 |
|---|------|----|--------------|--------|------|
| 1 | Hallmark | 64.6K | 뻔한 AI 디자인 탈피 | Nutlope/hallmark | [[hallmark-ai-web-design-skill-anti-pattern]] |
| 2 | UI/UX Pro Max | 157.1K | 색상·폰트·인터랙션 모음 | nextlevelbuilder/ui-ux-pro-max-skill | [[claude-designer-skills-6-ui-design]]에 언급 |
| 3 | Taste Skill | 124.3K | 아트 디렉션·구도·디테일 | Leonxlnx/taste-skill | [[taste-skill-ai-frontend-design]] |
| 4 | Scroll World | 11.2K | 랜딩페이지를 3D 스크롤로 | oso95/scroll-world | 아래 |
| 5 | Jakub's Skills | 13.2K | 타이포·간격·그림자 다듬기 | jakubkrehel/skills | [[9-free-claude-skills-vibe-coding-design-look]]에 언급 |
| 6 | Frontend Slides | 33.4K | HTML 발표자료 제작 | zarazhangrui/frontend-slides | 아래 |
| 7 | Diagram Design | 77.2K | 다이어그램 54종(HTML·SVG) | cathrynlavery/diagram-design | [[diagram-design-editorial-brand-color-skill]] |
| 8 | Archify | 102.2K | 복잡한 구조를 인터랙티브 도식으로 | tt-a1i/archify | [[archify-diagram-agent-skill]] |
| 9 | AI Website Cloner | 40.2K | URL 넣으면 구조·스타일 재현 | JCodesMore/ai-website-cloner-template | 아래 |
| 10 | Google Stitch Skills | 15.4K | 구글 공식, Stitch MCP로 화면 설계 | google-labs-code/stitch-skills | [[google-stitch-skills-16-design-to-react-remotion]] |

## 새로 읽은 3개 (각 저장소 README 기준)

**Scroll World** (`oso95/scroll-world`, MIT, 마지막 커밋 2026-07-28)
- 스크롤에 맞춰 카메라가 장면 밖에서 안으로 날아 들어가고 컷 없이 다음 장면으로 이어지는 "세계를 날아다니는" 랜딩 페이지를 만드는 에이전트 스킬. Claude Code, Codex, SKILL.md를 읽는 에이전트용
- 설치: `/plugin marketplace add oso95/scroll-world` → `/plugin install scroll-world@scroll-world`, 또는 `npx skills add oso95/scroll-world`

**Frontend Slides** (`zarazhangrui/frontend-slides`, MIT, 2026-06-23)
- HTML 발표자료를 처음부터 만들거나 PowerPoint를 변환하는 스킬. 비디자이너를 위해 말로 취향을 설명하게 하지 않고 시각 미리보기를 보여 주고 고르게 한다
- 의존성 없는 단일 HTML(인라인 CSS/JS), 고정 16:9, 보라색 그라데이션 같은 흔한 AI 미감을 피하는 스타일 모음. Claude Code 플러그인으로 패키징
- 설치: `/plugin marketplace add https://github.com/zarazhangrui/frontend-slides` 후 별도 메시지로 `/plugin install frontend-slides@frontend-slides`

**AI Website Cloner Template** (`JCodesMore/ai-website-cloner-template`, MIT, 2026-11-25)
- URL을 주면 에이전트가 사이트를 깔끔한 Next.js 앱으로 재현하는 템플릿. Claude Code + Opus 5.5에서 결과가 가장 좋다고 하고 Codex, Cursor, OpenCode도 지원한다
- README에 후원사 배너가 있다. 사이트를 복제하는 도구라서, 남의 사이트를 그대로 재현해 쓰면 저작권·상표 문제가 생길 수 있다는 점은 사용자가 따로 판단해야 한다(README의 라이선스 항목은 읽지 않았다)

## 메모

- 대부분 이 볼트에 이미 있는 계열이다. 3개(Scroll World, Frontend Slides, AI Website Cloner)가 새로 보이고, 나머지는 해당 노트에 있다
- 표의 별 수를 더하면 약 63.9만으로, 제목의 "64만 개 넘게"와 조금 어긋난다(반올림 차이일 수 있다). 별 수 자체를 확인하지 못했다
