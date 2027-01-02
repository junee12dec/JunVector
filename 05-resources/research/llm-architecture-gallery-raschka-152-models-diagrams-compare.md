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

## 사이트에서 직접 확인한 것 (페이지 텍스트)

- 화면에 "152 models · Updated Dec 26, 2026"이 있다. 정렬은 최신순·오래된순·A-Z·회사·국가·크기와 Artificial Analysis 지수 점수(v5.1, v5.0.2, v4.3.2)순이다.
- **필터**: 출시 시기(최근 6·12개월, 2026, 2025, 2024 이전), 총 파라미터(3B 미만 ~ 500B 이상 6구간), 구조(Dense·MoE·Hybrid·Recurrent), 회사. 보기는 Detailed/Compact.
- **읽기 목록("Resources for Understanding LLM Architectures")**: ① 책 *Build a Large Language Model (From Scratch)* — 처음이면 모든 구조의 토대인 GPT-2부터 시작하라고 권한다. ② The Big LLM Architecture Comparison — DeepSeek V3의 MoE "전문가"는 사실 피드포워드 네트워크이고 토큰마다 일부만 쓴다는 예로 "생각보다 비슷하다"를 설명. ③ A Visual Guide to Attention Variants in Modern LLMs — 어텐션 설계 방향 정리. ④ My Workflow for Understanding LLM Architectures — 구조도를 그리는 작업 흐름. 멀티모달은 텍스트 디코더만 그리고 별도 글이 있다.
- 알파벳 목록에는 DeepSeek V3·V3.2·V4, Gemma 4(E2B~31B), GLM-4.5~5.3, Command A+ 등이 보인다. 목록은 3,500자까지만 읽었다.

## 읽지 못한 것

- 페이지 텍스트의 앞부분만 읽었다. 개별 모델 카드 내용, 비교·메모리 계산기·Open-weight gap의 동작, 카드의 라이선스 표기, 읽기 목록 링크 4건의 본문은 읽지 않았다.
- 이미지 속 카드 설명은 영어 원문을 읽은 것으로, 구조도 내부의 작은 글자는 판독하지 않았다.
