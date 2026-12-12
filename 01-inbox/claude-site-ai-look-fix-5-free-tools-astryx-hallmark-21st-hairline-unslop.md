---
title: "클로드로 만든 사이트 AI 티 빼는 무료 도구 5개와 쓰는 순서 — Astryx·Hallmark·21st MCP·Hairline·Unslop"
date: 2026-12-12
tags: [design/ui, ai/claude-code, ai/skill, ai/mcp]
description: "클로드로 만든 사이트가 비슷해 보이는 이유를 부품·규칙·점검 부재로 보고, 그 빈칸을 채우는 무료 도구 5개와 설치 명령, 쓰는 순서(Hallmark로 첫 버전 → 21st·Hairline으로 보강 → Unslop으로 점검)를 정리한 릴스. Hairline(마우스에 반응하는 선 그림 33개)은 이 볼트에 없던 도구다."
source: "https://www.instagram.com/reel/Dg2l_Ziz-Ih/"
---

# 클로드로 만든 사이트 AI 티 빼는 무료 도구 5개

출처: Instagram @31brand, 2026-12-12 게시, 좋아요 88·댓글 48. 같은 계정의 이전 릴스 [[claude-code-design-setup-5-emil-impeccable-taste-figma-mcp-playwright-mcp]]와 같은 문제 설정(5개 세트)이고 도구 구성이 다르다.

> **읽은 범위**: 캡션 전문과 표지 이미지 한 장(제목 카드)을 읽었다. 릴스 영상은 읽지 못했다. "프로필 링크의 특별선물 105번" 자료는 열어 보지 못했다. 5개 중 Hairline은 저장소를 얕게 클론해 README를 읽었고, 나머지 4개는 캡션의 문구와 설치 명령만 확인했다(설치하거나 실행해 보지 않았다).

## 문제 설정

클로드로 만든 사이트가 비슷비슷한 것은 클로드가 못해서가 아니라 기준이 되는 **부품과 규칙, 점검**이 없어서라는 진단이다. 그 빈칸을 채우는 도구 5개를 소개한다.

## 5개와 설치 명령 (캡션 그대로)

| # | 도구 | 하는 일 | 설치 |
|---|------|---------|------|
| 1 | **Astryx** | Meta가 쓰는 디자인 시스템. React 프로젝트에서 사용 | `npx @astryxdesign/cli init` |
| 2 | **Hallmark** | 디자인 테마 50개로 AI 티를 막아 준다 | `npx skills add nutlope/hallmark -g` |
| 3 | **21st MCP** | 화면 부품을 검색해 바로 설치 | `npx @21st-dev/cli@latest init --client claude` |
| 4 | **Hairline** | 마우스에 반응하는 선 그림 33개와 만들기 스킬 | `npm i @lucasmarkes/hairline` |
| 5 | **Unslop** | 다 만든 화면의 AI 티를 찾아 9단계로 고친다 | `claude plugin install unslop --marketplace heydamir/unslop` |

## 쓰는 순서 (캡션)

1. **Hallmark**로 첫 버전을 만든다
2. **21st**와 **Hairline**으로 보강한다
3. 마지막에 **Unslop**으로 점검한다

즉 규칙(Hallmark) → 부품·장식(21st, Hairline) → 점검(Unslop) 순이고, Astryx는 React 프로젝트의 기반 디자인 시스템 자리다.

## Hairline 저장소에서 확인한 것

[lucasmarkes/hairline](https://github.com/lucasmarkes/hairline) (MIT, 읽은 시점 최신 커밋 `034f4bf`, 2026-11-13)
- README 첫 문장: 마우스 포인터에 반응하는 아이소메트릭 선 그림 33개. React와 DOM이 있는 모든 곳에서 쓴다
- 의존성 없음, ESM 전용, React 18 이상은 `@lucasmarkes/hairline/react`를 쓸 때만 필요한 선택 사항
- React는 `import { Terrain } from "@lucasmarkes/hairline/react"`처럼 컴포넌트로 쓰고, 그림은 부모 너비를 채우며 가로세로 5:4
- shadcn으로도 설치할 수 있고(`npx shadcn@latest add .../r/hairline.json`), 라이브 데모에 `intensity` 슬라이더가 있다고 한다
- 저장소에 `skills/` 폴더가 있다. 캡션의 "만들기 스킬"이 이것인지는 열어 보지 않았다

## 이 볼트와의 연결

- 각 도구의 기존 노트: Astryx [[meta-astryx-open-source-design-system-react19-cli-mcp-agents]], Hallmark [[hallmark-ai-web-design-skill-anti-pattern]], 21st [[woojinstartup-ai-frontend-design-tools-5]], Unslop [[ai-ui-slop-removal-skills-7-unslop-impeccable-taste-emil-dashboard]]. Hairline은 볼트에 없었다
- 같은 계정의 이전 5개 세트: [[claude-code-design-setup-5-emil-impeccable-taste-figma-mcp-playwright-mcp]]
- 규칙을 검증 가능하게 고정하는 방법: [[master-souls-10-master-skills-rams-tufte-mckinsey-jobs-verifiers]]
