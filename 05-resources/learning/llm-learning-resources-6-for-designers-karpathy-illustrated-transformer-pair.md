---
title: "디자이너를 위한 LLM 학습 자료 6개 — Karpathy·Illustrated Transformer·OpenAI Cookbook·Anthropic 에이전트·Google PAIR·Hugging Face"
date: 2026-12-23
tags: [ai/agent, design/ui, ai/prompt]
description: "디자이너가 LLM을 이해하는 순서대로 모은 학습 자료 6개: 작동 원리 → 모델 구조 → 구현 실습 → 에이전트 설계 → AI UX 설계 → 토큰화·파인튜닝. 그중 Anthropic 글·Hugging Face 강의·Illustrated Transformer는 직접 열어 확인했다."
source: "https://www.threads.com/share/Bpswz_1gSX"
---

# 디자이너를 위한 LLM 학습 자료 6개

@prodjours의 Threads 글(2026-12-23, 한국어). 번호는 글의 순서다. 6번은 작성자 댓글에서 덧붙인 것이다.

| # | 자료 | 글의 한 줄 | 링크 |
|---|------|-----------|------|
| 1 | Karpathy 영상 | LLM 작동 원리 | https://youtu.be/7xTGNNLPyMI |
| 2 | Illustrated Transformer | 모델 구조 | https://jalammar.github.io/illustrated-transformer/ |
| 3 | OpenAI Cookbook | LLM 구현 실습 | https://cookbook.openai.com/ |
| 4 | Anthropic: Building effective agents | 에이전트 설계 | https://www.anthropic.com/research/building-effective-agents |
| 5 | Google PAIR Guidebook | AI UX 설계 | https://pair.withgoogle.com/guidebook/ |
| 6 | Hugging Face LLM Course | 토큰화, 파인튜닝 | https://huggingface.co/learn/llm-course/ |

## 직접 확인한 것

**4. Building effective AI agents (Anthropic)** — 페이지를 열어 읽었다.
- 수십 개 팀과 일해 보니 가장 성공한 구현은 복잡한 프레임워크가 아니라 **단순하고 조합 가능한 패턴**을 썼다는 글이다.
- 정의: 워크플로는 LLM과 도구를 **정해진 코드 경로**로 엮은 시스템, 에이전트는 LLM이 **스스로 과정과 도구 사용을 정하는** 시스템. 둘을 묶어 agentic system이라 부른다.
- 가장 단순한 해법부터 찾고 필요할 때만 복잡도를 올리라고 권한다. 에이전트는 지연·비용을 내고 성능을 사는 거래라는 설명도 있다. 부록에 실제 사용 분야 두 가지가 있다(본문 뒤쪽은 읽지 않음).

**2. The Illustrated Transformer (Jay Alammar)** — 페이지 앞부분을 읽었다.
- 이전 글(Attention)에 이어, 어텐션으로 학습 속도를 높인 Transformer 모델을 그림으로 풀어 설명하는 글. 논문 "Attention is All You Need"에서 나온 모델이고, 병렬화에 유리하다는 점이 가장 큰 이점이라고 소개한다.
- 스탠퍼드·하버드·MIT·프린스턴·CMU 등의 강의에 실렸고 한국어 번역(Korean)을 포함해 여러 언어판이 링크돼 있다. 글이 책(LLM-book.com)이 되어 3장에 최신 Transformer(Multi-Query Attention, RoPE 등)를 더한 확장판이 있다고 적혀 있다.

**6. Hugging Face LLM Course** — 1장 첫 페이지를 읽었다.
- 🤗 Transformers·Datasets·Tokenizers·Accelerate와 Hub로 LLM과 NLP를 배우는 무료·광고 없는 강좌. 원래 NLP 중심이었다가 LLM 중심으로 바뀌었다고 한다. NLP는 더 넓은 분야, LLM은 그 부분집합이라는 설명으로 시작한다.

## 읽지 못한 것

- **1번 Karpathy 영상**: 제목·자막을 못 읽었다(YouTube는 제목이 안 나오는 동의 화면이 나옴). 영상 ID(`7xTGNNLPyMI`)가 Karpathy의 "Deep Dive into LLMs like ChatGPT"로 기억하지만 확인은 못 했다.
- **3번 OpenAI Cookbook**: `cookbook.openai.com`이 `developers.openai.com`으로 넘어가는데 그 호스트가 막혀 열지 못했다. 표의 한 줄은 글에 적힌 설명뿐이다.
- **5번 Google PAIR Guidebook**: 사이트는 열렸지만 본문이 자바스크립트로 그려져 내용을 읽지 못했다(제목만 확인).
- 2번 글의 본문 중반 이후(인코더·디코더·셀프 어텐션 상세)는 읽지 않았다.
- 4번 글의 뒷부분(패턴 5종 이후)과 6번 강좌의 2장 이후는 읽지 않았다.
- 학습 순서의 효과나 "디자이너용"이라는 구성은 작성자의 판단이다. Threads 첨부는 스크립트 출력에 없었다.

## 메모

- 순서는 "원리(1) → 구조(2) → 실습(3) → 에이전트(4) → UX(5) → 심화(6)"로 읽힌다. 디자이너에게 5번(PAIR)이 가장 직접적인 일감으로 이어질 것이다(추정).
