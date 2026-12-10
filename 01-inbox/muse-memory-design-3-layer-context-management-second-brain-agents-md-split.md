---
title: "Muse는 왜 기억을 안 까먹을까 — 3층 기억 구조와 세컨드 브레인에 옮기는 법 (CONTEXT.md·AGENTS.md 분리)"
date: 2026-12-10
tags: [ai/agent, productivity/pkm, ai/rag]
description: "Muse의 context management를 뜯어본 스레드. 기억을 외우지 않고 쓸 때마다 검색한다는 점, 워킹·에피소드·정리된 기억 3층 구조, 기록 규칙, 이를 세컨드 브레인 폴더 구조와 CONTEXT.md·AGENTS.md 분리로 옮기는 방법을 댓글 6개로 정리했다."
source: "https://www.threads.com/share/BBc14aCIzd"
---

# Muse는 왜 기억을 안 까먹을까

출처: [Threads @ai.at.open, 2026-12-10](https://www.threads.com/@ai.at.open/post/Dgwk3OMjx20) — 본문 + 작성자 댓글 6개

> **읽은 범위**: 본문과 작성자 댓글 6개를 모두 읽었다. 첨부 미디어는 받지 못했다(이미지 서버 접근이 막혀 있었다). 글에 나온 레포 3곳과 Karpathy gist는 열어 보지 않았다. Muse가 무엇인지, `agy`가 어떤 도구인지는 글이 설명하지 않아 확인하지 못했다. 아래는 작성자가 분석한 내용 그대로이고 Muse의 실제 구현과 맞는지는 검증하지 않았다.

## 핵심 주장

"외우는 게 아니라 안 까먹게 설계돼 있다." 같은 말을 AI에게 계속 반복하고 있다면 이 구조를 보라는 글이다.

## 3층 구조 (댓글 1)

| 층 | 담는 것 | 방식 |
|----|---------|------|
| 1. 워킹 | 지금 대화만 | 오래된 부분은 요약으로 줄이고 필요하면 원본을 다시 연다. 작성자는 `agy /compact`와 같은 원리라고 한다 |
| 2. 에피소드 | 날짜별 노트 | 날것 그대로, 누가·언제·출처와 함께 |
| 3. 정리된 기억 | 사실·선호·약속 | 다음에 바로 쓸 결론만 짧게 |

## 기억을 쓰는 방식 (댓글 2)

- 기억을 외우지 않고, 쓸 때마다 검색해서 필요한 것만 다시 읽는다
- 같은 주제를 2~3가지 표현으로 검색하고, 결과가 충돌하면 원본을 비교한다
- 요약은 단서로만 쓴다. "다 외우려다 망한다"

## 기록 규칙 (댓글 3)

- 미래의 나를 위해 쓴다
- 사실 / 추론 / 불확실을 구분하고 누가 말했는지 적는다
- 정정은 제자리에서 하고, 제안은 완료로 적지 않는다
- 주기: 매일 5분 기록 → 주 1회 승격 → 월 1회 정리. "쌓기만 하면 쓰레기"

## 세컨드 브레인으로 옮기면 (댓글 4)

- 구조: `inbox / daily / memory.md / people / projects/CONTEXT.md / areas / playbooks / llm-wiki`
- 프로젝트마다 `CONTEXT.md`를 두고, 에이전트(글에서는 agy)를 켤 때 그 파일만 읽게 한다. 프롬프트에 다 넣으면 컨텍스트가 금방 찬다

## AGENTS.md는 쪼개라 (댓글 6)

- 커지면 한 파일에 다 쓰지 말고, index로 목차를 만든 뒤 역할·주제별로 파일을 나눠 필요한 파일만 읽게 한다
- 이유: 한 파일이 커지면 검색이 안 되고, 고칠 때마다 전체를 건드리게 된다

## 관련 레포 (댓글 5, 열어 보지 않음)

- Karpathy 원본 gist: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- [atomicstrata/llm-wiki-compiler](https://github.com/atomicstrata/llm-wiki-compiler)
- [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian)
- [jessepinkman9900/claude-second-brain](https://github.com/jessepinkman9900/claude-second-brain)

## 이 볼트와의 연결

- 이 볼트에는 Karpathy gist 노트가 이미 있다: [[karpathy-knowledge-base-llm-wiki]], [[karpathy-llm-wiki-obsidian-auto-system]]. 위 레포 3곳은 볼트에서 찾지 못했다
- 코딩 에이전트의 장기 기억: [[agentmemory-long-term-memory-for-coding-agents]]
- Claude Code용 볼트 템플릿: [[obsidian-mind-vault-template-claude-code]]
- 이 볼트도 폴더별 `MOC.md`로 필요한 곳만 읽게 하는 구조다. madi의 AGENTS.md가 진입점만 두고 `core/rules.md`와 스킬 파일로 나눈 것도 댓글 6과 같은 방향이다
