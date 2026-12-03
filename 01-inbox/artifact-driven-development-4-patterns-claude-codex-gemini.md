---
title: "아티팩트 주도 개발 — 4가지 패턴으로 Claude Code·Codex·Gemini를 같은 방식으로 쓰기"
date: 2026-12-03
tags: [ai/agent, productivity/workflow]
description: "도구마다 프롬프트를 새로 짜는 대신 '아티팩트 패턴'을 만들어 두면 에이전트가 바뀌어도 같은 흐름으로 일할 수 있다는 개발 방법론. 원문은 읽지 못해 Threads 요약만 담았다."
source: "https://www.threads.com/share/BBgu6VUfRT"
---

# 아티팩트 주도 개발 (Artifact-Driven Development)

출처: [Threads @opcodey, 2026-12-03](https://www.threads.com/@opcodey/post/DgdywJNn65b) → 원문 [aitidbits.ai/p/artifact-driven-development](https://www.aitidbits.ai/p/artifact-driven-development)

> **읽은 범위**: Threads 요약 글만 읽었다. 원문 사이트(`www.aitidbits.ai`)는 이 환경에서 접근이 막혀 있어 읽지 못했다. 아래 내용은 모두 Threads 글에 있는 것이다. 4가지 패턴이 각각 무엇인지는 이 글에 나오지 않아 적지 않는다.

## 요지

- AI 도구마다 프롬프트를 새로 짜는 대신, **아티팩트 패턴 4가지**로 Claude Code, Codex, Gemini를 같은 방식으로 움직이는 개발 방법론.
- 비유: 레시피를 한 번 써두면 어느 요리사든 같은 요리를 만든다. 아티팩트 패턴을 만들어두면 에이전트가 바뀌어도 같은 흐름으로 작업할 수 있다.
- **기획 → 프로토타입 → 리뷰 → 배포** 단계별로 패턴을 재활용한다.
- 도구를 바꿀 때마다 처음부터 다시 적응할 필요가 없다.

## 메모

- 도구가 아니라 **산출물(아티팩트)** 을 작업의 기준 단위로 삼는 접근으로 읽힌다. 다만 원문을 읽지 못해 확정할 수 없다.
