---
title: "SQLite 원본 로그 검색이 Mem0보다 낫다? — DolphinBench 에이전트 메모리 벤치 (85.7%·$4.73 vs 70.7%·$96.21)"
date: 2026-12-07
tags: [ai/agent, ai/research, dev/data]
description: "대화를 SQLite에 통째로 저장하고 SQL로 검색하는 에이전트가 DolphinBench에서 85.7%($4.73)로 Mem0(70.7%, $96.21)를 앞섰다는 주장. Mem0 수치와 벤치마크는 논문에서 확인했지만, SQLite 수치의 출처는 찾지 못했다."
source: "https://www.threads.com/share/BCSZRU4nCh"
---

# SQLite 로그 검색 vs Mem0 (DolphinBench)

출처: [Threads @bitcoin_aii, 2026-12-05](https://www.threads.com/@bitcoin_aii/post/DglUCNtE-Ch) (본문만, 이미지·링크·댓글 없음)

> **읽은 범위**: Threads 본문과, 그 글이 언급한 벤치마크 논문 [DolphinBench (arXiv 2609.24971)](https://arxiv.org/abs/2609.24971)의 HTML 본문(초록, 구성, 채점, 결과, 한계)을 읽었다. 후속 논문 [Evaluating Memanto on DolphinBench (2611.28231)](https://arxiv.org/abs/2611.28231)는 초록과 목차만 확인했고 SQLite 언급이 없었다. **"SQLite 검색 에이전트 85.7%·$4.73"의 출처는 찾지 못했다.** 논문의 표에도 없다.

## Threads 글의 주장

- AI 에이전트 메모리에 100불씩 쓸 필요 없다. 모든 대화를 SQLite에 통째로 저장하고 필요할 때 SQL로 직접 검색하면 된다
- DolphinBench 결과: SQLite 검색 에이전트 **85.7% ($4.73)** vs Mem0 **70.7% ($96.21)**
- 결론: 복잡한 벡터 DB나 비싼 서비스보다 단순한 원본 로그 검색이 더 강할 수 있다

## 논문에서 확인한 것

- **DolphinBench**(2026-09-21, Mem0 소속 저자 3명): 메모리를 질문-응답이 아니라 **에이전트의 과제 수행**으로 평가한다. 지식노동 페르소나 3개, 페르소나당 약 50만 토큰의 사용자 메시지, 페르소나당 200개 과제. 각 과제는 해당 이력이 있을 때 성공하고 없을 때 실패하도록 검증했다. **정확도와 함께 총비용·지연시간 보고를 의무화**한다
- Mem0의 70.67%와 $96.21은 논문 표 2의 **Hermes 하네스 + GPT-5.6-Luna** 설정과 일치한다. 같은 설정에서 내장 메모리는 65.67%, $61.48이고 Mem0 지연시간은 중앙값 37.69초(내장 44.35초)다
- 같은 설정의 다른 시스템: Honcho 68.50%($142.85), Hindsight 69.50%($84.65), Supermemory 59.17%($345.64)
- 논문 결론은 "더 정확하다고 더 느리지 않고, 더 비싸다고 더 정확하지 않다"이며, 설정(하네스·모델·메모리)에 따라 순위가 바뀐다. Mem0은 Hermes 두 모델에서 최고였지만 Claude Code + Claude Sonnet 5에서는 Honcho가 최고였다

## 해석 주의

- Threads의 Mem0 수치는 논문의 **특정 설정 하나**(Hermes + GPT-5.6-Luna) 값이다. 같은 설정에서 SQLite 에이전트가 측정됐는지 확인하지 못했다. 설정이 다르면 정확도와 비용을 비교할 수 없다
- 벤치마크는 합성 대화이고 페르소나 3개, 과제당 1~4개 행동이라 범용 결론으로 일반화하기 어렵다(논문 한계 절). 이력 전체를 먼저 처리한 뒤 테스트하는 방식이라 계속 쌓이는 대화는 검증하지 않았다
- 벤치마크 작성자가 Mem0 쪽이라는 점도 알아둔다
- 원본 로그를 통째로 저장하는 접근은 이력이 컨텍스트보다 훨씬 길어지면 어떨지가 열린 질문이다. 논문도 다음 단계로 "컨텍스트 창을 넘는 이력"을 꼽았다

## 이 볼트와의 연결

- 원본을 남기고 검색하는 단순 메모리라는 점에서 madi의 raw 보존·위키 구조 논의와 닿는다: [[agent-harness-architecture-report-madi-upgrade]]
- 메모리 방식 비교: [[agentmemory-long-term-memory-for-coding-agents]], [[stark-dual-graph-agent-memory-episodes-insights]], [[sodam-o-brain-local-ai-memory-claude-code-codex]]
- Mem0은 [[business-ai-app-5-tools-mastra-composio-mem0-langfuse-promptfoo]]에서도 다룬다
