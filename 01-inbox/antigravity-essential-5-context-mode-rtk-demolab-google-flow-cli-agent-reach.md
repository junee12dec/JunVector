---
title: "안티그래비티 필수 세팅 5가지 — 컨텍스트모드·RTK·DemoLab·구글플로우 CLI·에이전트리치"
date: 2026-12-09
tags: [ai/mcp, ai/tools, dev/cli]
description: "구글 안티그래비티에서 필수로 쓴다는 도구 5가지를 용도별로 정리한 글. 토큰 절감(컨텍스트모드·RTK), 디자인·리서치 도구팩(DemoLab), 터미널 이미지·영상 생성(구글플로우 CLI), API 비용 없는 리서치(에이전트리치)로 나뉜다."
source: "https://www.threads.com/share/BAXbr47jiz"
---

# 안티그래비티 필수 세팅 5가지

출처: [Threads @itemcurator_threads, 2026-12-09](https://www.threads.com/@itemcurator_threads/post/Dgt2q5Ik5Po)

> **읽은 범위**: 본문과 작성자 댓글 1개를 읽었다. 첨부 이미지·영상·원문 링크는 없었다. 아래 설명과 숫자(98%, 60~90%)는 작성자의 주장이고, 각 도구의 저장소나 사이트는 글에 나오지 않아 직접 확인하지 못했다.

## 5가지

| # | 도구 | 용도 | 글의 설명 |
|---|------|------|-----------|
| 1 | 안티그래비티용 컨텍스트모드 | 토큰 절감 | 대용량 도구 출력을 샌드박스로 격리해 컨텍스트 오염을 막고 토큰을 최대 98% 줄인다 |
| 2 | RTK | 토큰 절감 | git·빌드·테스트 같은 터미널 로그를 핵심만 압축해 토큰 60~90% 절약 |
| 3 | DemoLab | 리서치·디자인 | 딥리서치부터 고퀄 UI·디자인 기능까지 달아 주는 "구글 공식 도구팩" |
| 4 | 구글플로우 CLI | 에셋 생성 | 브라우저 없이 터미널에서 이미지·영상 에셋을 뽑는 자동화 툴. 작성자가 개조해 나노바나나3까지 탑재 |
| 5 | 에이전트리치 | 리서치 | 유튜브·X·레딧·깃허브·웹을 API 비용 없이 읽어 실시간 리서치 |

## 읽는 법

- 5개 중 2개(1·2)는 토큰 절감, 1개(5)는 리서치, 나머지는 생성·디자인 쪽이다
- 4번은 작성자가 개조한 버전이라 공개된 것을 그대로 설치하는 도구가 아닐 수 있다
- 작성자는 이 5가지만 기본이고 나머지 스킬·플러그인은 작업 스타일에 맞춰 알아서 고르라고 한다
- 댓글은 좋아요·리포스트 없이 공유만 하는 이들에 대한 불만이다. 내용 정보는 없다

## 이 볼트와의 연결

- 5번은 같은 이름의 도구 노트가 있다: [[agent-reach-internet-access-no-api-key]]
- 2번 RTK(Rust Token Killer)는 한 줄 표에 나온다: [[claude-code-team-automation-wikidocs-guide]]
- 1번은 context-mode라는 이름으로 목록에 한 줄 나온다: [[10-github-repos-passive-income-ai]]

## 추가: DemoLab의 research-visuals 스킬 (Threads @choi.openai, 2026-12-24)

출처: [Threads 글](https://www.threads.com/share/GMBCmrPq5)이 소개한 저장소 [google-gemini/demolab](https://github.com/google-gemini/demolab). 위 3번 DemoLab이 구체적으로 무엇인지 보여 주는 자료다.

**DemoLab 스킬 4개(README)**: `deep-research`(병렬 서브에이전트로 출처를 검증해 인용 보고서 작성), `gemini-frontend-design`, `nano-banana-parallax`(Nano Banana 3의 투명 배경으로 2.5D 패럴랙스 사이트), `research-visuals`. Gemini 팀이 만든 에이전트 스킬 모음이다.

**research-visuals** (Apache-2.0, v1.0.0, SKILL.md를 읽음)
- `deep-research`의 짝 스킬. 검증된 근거를 차트·다이어그램·하드웨어 단면도·삽화·지도로 바꾼다.
- 정확한 데이터 시각화와 순서도는 **HTML/SVG**로 직접 쓰고, 단면도·과학 삽화·지도는 **Nano Banana 3**(투명 배경 컷아웃 포함)로 만든다. 표는 이미지가 아니라 마크다운/HTML로 쓴다.
- 절제 규칙: 텍스트만 요구한 질문에는 시각 자료 0개, 글 중심 주제는 0~2개, 그 외 2~4개. 흰 배경에 군더더기를 빼는 "subtractive" 마감과 점검 단계가 있다.
- 구성: `SKILL.md`, `references/nano-banana-3.md`, `scripts/nb3.py`.
- 글과 README의 성능 주장: 40개 주제 맹검 평가에서 `deep-research`에 이 스킬을 붙인 쪽이 Mermaid 다이어그램만 붙인 쪽을 80회 중 78회 이겼다(승률 97.5%). 글의 "97.5% 선호도"는 사람이 아니라 **AI 판정자**(멀티모달) 결과이고, 텍스트 전용 요청에는 시각 자료를 만들지 않았다고 한다. 직접 실행해 확인하지는 않았다.
- 첨부 영상은 첫 화면 한 장(홀로그램 질감의 "V")만 읽혔고 내용은 읽지 못했다. `references/`와 `scripts/` 본문은 읽지 않았다.
