---
title: "HEELO — 검증된 '에이전트 기본 부품'을 MCP로 끼워 넣어 실무 과제 46개 중 9개만 풀던 Claude·GPT를 39개·35개로 올린 하네스 엔지니어링 (arXiv 2611.07461)"
date: 2026-11-30
tags: [ai/research, ai/agent, ai/mcp]
description: "자원에 닿는 것과 그것을 실제로 쓰는 것 사이의 '마지막 한 걸음'을 메우기 위해, LLM이 상주하는 재사용 부품(agent-native primitives)을 과제마다 그래프로 조합하고, 환경 증거로 검증해 실패에 관여한 부품만 고쳐 쓰는 프레임워크. 20여 개 벤치마크 수치는 논문 초록에 있고, 대부분 저자 자체 플랫폼과 부품 기준이다."
source: "https://www.threads.com/@ax_central/post/DgSYdSzID7E"
---

# HEELO — 에이전트 기본 부품(primitives)으로 마지막 한 걸음 메우기

- 논문: *The Last Mile to the Real World: Agent-Native Primitives as Reusable Building Blocks for Solving Real-World Tasks*, arXiv:2611.07461 (2026-11-05). https://arxiv.org/abs/2611.07461
- 저자 14명 (Haibo Jin, Peng Kuang, ..., Haohan Wang). Hugging Face Papers 추천 30.
- 프로젝트: https://www.heelo.dev/ (이 환경의 네트워크 제한으로 열어 보지 못했다)
- 소개 글: @ax_central (Threads, 2026-11-28) + 작성자 댓글 2개. 글의 수치는 모두 초록과 일치했다.

## 문제: "마지막 한 걸음"

프런티어 모델과 자체 하네스도 실무형 벤치마크에서는 부족하다. 초록의 예: Terminal-Bench 4.0에서 Codex + GPT-5.6 Sol은 37.3%, Claude Code + Claude Opus 5는 51.8%를 푼다. 과제는 **자원에 닿는 단계에서가 아니라, 그 자원을 실제로 적용하는 단계에서** 실패한다. 이 간격을 논문은 "last mile to the real world"라고 부른다. 기존 접근은 자원을 손 닿는 곳에 두기만 하고 **적용하는 능력은 호출하는 쪽에 남겨** 하네스마다 같은 능력을 다시 만든다는 것이 문제의식이다.

## 아이디어

- **Agent-native primitives**: 자원에 **상주하는 LLM**을 붙여, 그 자원을 맥락 안에서 적용하고 다른 부품과 소통하게 만든 재사용 단위.
- **HEELO**(Harness Engineering around Evolving Agent-Native Primitives for the Last Mile to Real-WOrld Tasks): 부품 라이브러리에서 **과제별 하네스**를 만드는 프레임워크.
  1. 과제에 필요한 부품을 **과제별 그래프로 조합**
  2. 결과를 **환경에서 나온 증거로 검증**
  3. 실패에 **관여한 부품만 수정**
  4. 새 부품이나 개선 부품은 **검증을 통과해야 라이브러리에 편입** (글의 댓글: "아무나 등록하지 못하고, 실제로 성능이 나아진 부품만")
- 여덟 가지 부품군(primitive families)을 만들었다. 글은 개발·하네스·도구·탐색을 언급했고, 나머지 네 가지는 초록에 이름이 없다.

## 수치 (초록 그대로)

| 부품군 | 벤치마크 | 전 → 후 |
|---|---|---|
| Dev-Primitives | Terminal-Bench 4.0 (Codex, 같은 백본) | 37.3% → 55.5% |
| Harness Primitives (과제별 조합) | Terminal-Bench 2.0 Pass@1 | 60.0%(시드 하네스) → 72.2% |
| Tool Primitives | ToolBench 통과율 | 55.8% → 75.1% |
| Navigation Primitives | GAIA-Text-103 정확도 | 45.6% → 58.3% |
| 전체 | heelo.dev 플랫폼의 실무 과제 46개 | Claude Opus 5.5 + Claude Code: 9개 → **39개**, GPT-6.1 Sol + Codex: 9개 → **35개** (MCP 서버로 HEELO 연결) |

과제 하나를 끝내는 시간은 1.9배·2.3배 줄고, 완료당 비용은 1.55배 낮아졌다.

## 읽을 때 주의

- **실무 과제 46개는 저자의 heelo.dev 플랫폼 과제**다. 독립 벤치마크가 아니며 과제 구성과 난이도, 부품 개발에 쓰인 자원은 초록만으로는 알 수 없다.
- "모델을 바꾸는 것보다 검증된 부품을 MCP로 끼우는 쪽이 성공률을 훨씬 크게 바꾼다"는 글의 결론은 글쓴이의 정리다. 초록의 비교는 같은 모델에 부품을 붙인 전후 비교이며, 모델을 바꾸는 경우와의 비교는 아니다.
- 글의 "Claude Opus 5.5"와 "GPT-6.1 Sol"은 초록의 표기를 따른 것이고, 같은 초록의 Terminal-Bench 4.0 비교에는 다른 버전(Opus 5, GPT-5.6 Sol)이 나온다.
- 논문 본문(부품 구조, 검증 방식, 비용 산정)은 읽지 않았다.

## 이 볼트와 이어지는 점

- 구조(환경 증거로 검증 → 실패한 부품만 수정 → 검증 통과한 것만 편입)는 madi의 `draft → approved`, `lint`, "근거가 바뀌면 `stale`"과 같은 방향이다. 부품 단위로 고친다는 점은 위키 페이지 단위로 갱신하는 madi와 닮았다. 이 연결은 내 해석이다.
- MCP 서버로 붙이는 방식이라 [[mcp-vs-api-who-decides-which-call|MCP vs API]]에서 정리한 "모델이 실행 중에 도구를 고른다"는 구조의 응용 사례로도 읽을 수 있다.

## 참고

- 초록과 Hugging Face 메타데이터만 확인했다. 프로젝트 사이트(heelo.dev)는 네트워크 정책에 막혀 읽지 못했다.
