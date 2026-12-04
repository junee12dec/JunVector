---
title: "Impeccable — AI 에이전트에 디자인 판단 기준을 주입하는 스킬 패키지"
date: 2026-03-23
tags: [ai/agent, dev/frontend, design/ui]
description: "Claude Code·Codex 같은 AI 에이전트에 타이포그래피·색상·간격 등 7개 영역의 디자인 규칙을 내장시켜, '예쁘게 만들어줘' 반복 없이 일관된 시각적 완성도를 확보하는 오픈소스 스킬 패키지."
source: "https://www.threads.com/@bizmentor_kr/post/DWOV0sQlM2q"
---

# Impeccable — AI 에이전트에 디자인 판단 기준을 주입하는 스킬 패키지

AI로 UI를 만들면 기능은 동작하지만 간격, 폰트 크기, 색상 조합이 어설픈 경우가 많다. 감각적 판단을 AI가 일관되게 내리기 어렵기 때문이다. **Impeccable**은 이 문제를 "프롬프트 반복" 대신 "스킬에 기준 내장"으로 해결한다.

GitHub: https://github.com/pbakaus/impeccable

---

## 핵심 개념

프롬프트에 "예쁘게 만들어줘"를 반복하는 대신, 스킬 자체에 디자인 규칙을 정의해두는 방식이다. Anthropic의 `frontend-design` 스킬을 기반으로 확장한 오픈소스라 직접 수정도 가능하다.

---

## 7개 디자인 영역

| 영역 | 내용 |
|------|------|
| 타이포그래피 | 폰트 시스템, 글자 짝짓기, 모듈식 스케일 |
| 색상과 명도대비 | OKLCH, 접근성, 다크모드 |
| 공간 설계 | 간격 시스템, 그리드, 시각 계층 |
| 모션 설계 | 이징 곡선, 스태거링 |
| 상호작용 설계 | 폼, 포커스 상태, 로딩 패턴 |
| 반응형 설계 | 모바일 우선, 유동적 레이아웃 |
| UX 라이팅 | 버튼 레이블, 에러 메시지 |

---

## 사용 방법

20개의 슬래시 명령어로 제어한다:

- `/audit` — 디자인 문제 점검
- `/normalize` — 디자인 시스템 정렬
- `/polish` — 최종 시각 검수

**지원 도구**: Cursor, Claude Code, OpenCode 등

---

## 왜 유용한가

AI 코딩 도구를 쓰면서 결과물의 시각적 완성도가 아쉬웠다면, 매번 프롬프트로 설명하는 대신 이 스킬을 한 번 설치해두면 된다. 디자인 어휘와 판단 기준을 AI에게 미리 알려주는 구조다.

---

## "Figma 대신 Claude에 던질 디자인 스킬 5종" (2026-12-03 추가)

출처: [Threads @hyup_oh, 2026-12-02](https://www.threads.com/share/_pUHW9GYN). 본문은 "피그마를 지우고 클로드에게 이걸 던지라"는 말과 링크 5개가 전부이며, 설명은 없다.

1. Uizze (start here) — uizze.com. 이 세션에서 응답이 없어 무엇인지 확인하지 못했다
2. Anthropic Frontend Design — github.com/anthropics/skills
3. Impeccable — impeccable.style (이 노트)
4. Hallmark — github.com/Nutlope/hallmark → [[hallmark-ai-web-design-skill-anti-pattern]]
5. Stageshow — github.com/benjitaylor/skills → [[stageshow-faux-product-ui-agent-skill]]

Hallmark와 Stageshow 저장소는 이번에 읽지 못했고, 위 두 노트의 내용을 따른다.
