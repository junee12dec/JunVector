---
title: "LLM Architecture Gallery (Sebastian Raschka) — 모델 152개의 구조도와 요약 카드를 한곳에서 비교"
date: 2026-12-29
tags: [ai/llm, ai/research]
description: "Sebastian Raschka가 만든 LLM 구조도 모음. 152개 모델의 구조도·요약 카드를 모아 활성 파라미터 비율, 컨텍스트 길이, 어텐션 방식, 라이선스를 비교할 수 있고 GPT-2부터 시작하는 읽기 목록도 있다."
source: "https://www.threads.com/share/E9EOYVycN"
---

# LLM Architecture Gallery

@lucas_flatwhite의 Threads 글(2026-12-29)이 소개한 [sebastianraschka.com/llm-architecture-gallery](https://sebastianraschka.com/llm-architecture-gallery/)다. 글쓴이는 이걸 북마크해 두고 틈틈이 참고한다고 한다.

## 글과 첨부 이미지에서 읽은 것

- **규모**: 모델 152개의 구조도와 요약 카드. 이미지 화면에는 "152 models · Updated Dec 26, 2026"이 보이고, 2026년 이전 모델 39개는 "Load 39 older models"로 따로 불러온다. 글은 "올해 나온 오픈 웨이트 LLM 102개"라고 적었다.
- **비교 항목(글)**: 총 파라미터 중 실제 쓰이는 비율, 컨텍스트 길이, 어텐션 방식, 라이선스를 한눈에 비교. 겉보기엔 다 달라 보여도 구조도를 한 장씩 놓고 보면 생각보다 비슷하다는 것이 글쓴이의 인상이다.
- **입문 경로(글)**: LLM 구조가 처음이면 GPT-2부터 시작하는 읽기 목록이 같이 있다.
- **화면 구성(이미지)**: 검색창, "Newest first" 정렬, Filters, 모델 전체 알파벳 목록. 상단에 Resources for Understanding LLM Architectures, Implement a GPT Model From Scratch 링크와 Compare models, Memory calculator, Open-weight gap, Report issues, 다이어그램·메타데이터 다운로드 메뉴가 있다.
- **카드 예시(이미지)**: Ling 3.3 Flash(560B, InclusionAI)와 Tencent Hy4.1-flash(220B-A12B)가 맨 위에 있고, 카드마다 구조도 한 장과 영어 요약 문단이 붙는다. 예컨대 Ling 3.3은 텍스트·이미지·영상을 받고 여덟 번째 레이어마다 압축 희소 어텐션(CSA)을 쓴다는 설명이다.
- 오른쪽의 작은 격자 이미지는 구조도 수십 장을 한 화면에 모은 전체 모습이다.

## 읽지 못한 것

- 이 환경에서 사이트가 막혀 있어 직접 열지 못했다. 위 내용은 글 본문과 첨부 스크린샷에 보이는 것뿐이다. 읽기 목록의 구체적 항목, 비교·메모리 계산기의 동작, 라이선스 표기 방식은 확인하지 못했다.
- 이미지 속 카드 설명은 영어 원문을 읽은 것으로, 구조도 내부의 작은 글자는 판독하지 않았다.
