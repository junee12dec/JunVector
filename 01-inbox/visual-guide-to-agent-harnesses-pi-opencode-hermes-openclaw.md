---
title: "A Visual Guide to Agent Harnesses — Pi·OpenCode·Hermes·OpenClaw가 같은 ReAct 루프 위에서 메모리와 도구 설계로 갈라지는 방식 (Maarten Grootendorst)"
date: 2026-12-01
tags: [ai/agent, ai/research, learning/resources]
description: "30개 이상의 시각 자료로 에이전트 하네스를 해설한 가이드. 같은 ReAct 루프를 쓰면서도 Pi(최소·커스터마이징), OpenCode(클라이언트-서버·DB 세션), Hermes(자가 개선), OpenClaw(상시 가동·올인원)가 메모리, 도구, 멀티 에이전트, 인터페이스에서 다르게 설계한 점을 비교한다. 2026-12-01에 원문 전문을 읽어 정정했고, 상세 분석은 별도 보고서에 있다."
source: "https://www.threads.com/@feelfree_ai/post/DgZohrtElVa"
---

# A Visual Guide to Agent Harnesses

- 원문: https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses (뉴스레터, 2026-11-30). **2026-12-01에 전문을 읽었다. 부품별 분석과 madi 업그레이드 후보는 [[agent-harness-architecture-report-madi-upgrade|보고서]]에 있다.**
- **정정**: 아래 "표지 이미지에서 읽은 것"의 도구 개수(OpenCode 약 12, Hermes 약 51, OpenClaw 약 67)는 이미지 글자를 잘못 읽었을 수 있다. 원문은 Hermes 도구 50개 초과(기본 21개), OpenClaw 핵심 도구 7개, Pi 기본 4개라고 쓴다. OpenCode의 도구 수는 본문에 없다. 저자 소속(딥마인드)과 책 확장판이라는 글의 소개도 원문 본문에서는 확인되지 않았고, 책 *An Illustrated Guide to AI Agents*(Jay Alammar 공저로 보이는 "my co-author and I")를 언급한다.
- 소개 글: @feelfree_ai (Threads, 2026-12-01). 첨부 이미지는 가이드의 표지 콜라주다.
- 글의 소개(글쓴이 주장이며 직접 확인하지 못했다): Maarten Grootendorst(딥마인드 소속이라고 소개)가 Jay Alammar와 쓴 AI 에이전트 도서의 확장판으로 시각 자료가 30개 이상이다.

## 글이 말하는 핵심

네 하네스는 **같은 ReAct 루프**를 쓰지만 메모리와 도구 설계 철학이 다르다.

| 하네스 | 글이 붙인 특징 |
|---|---|
| Pi | 커스터마이징 |
| OpenCode | DB 세션 저장 |
| Hermes | 자가 개선 |
| OpenClaw | 올인원 |

## 표지 이미지에서 읽은 것

이미지는 해설 도판의 모음이라 글자가 작다. 읽을 수 있었던 범위만 적는다.

- **하네스의 구조**: LLM(추론) 둘레에 **Memory · Tools · Planning** 세 부품이 있고, 사용자의 질의가 들어오면 행동(Action)이 환경에 나가고 피드백이 돌아온다. 이 구조에 장(Ch) 번호가 붙어 있다: 메모리 Ch 4(세션·압축·스킬), 도구 Ch 5(편집·절단·정책), 계획 Ch 6(조향·Plan/Build), 멀티 에이전트 Ch 8, 인터페이스 Ch 10(게이트웨이).
- **TinyAgent의 루프**: 컨텍스트 구성 → LLM → 추론 → 도구 호출(`bash("pytest")`) → 관찰 → 메모리에 추가. 이것이 가장 단순한 ReAct 루프다.
- **네 하네스의 위치(그림 속 표기)**:
  - Pi — "minimal", 터미널 하나, 기본 도구가 read·write·edit·bash로 보인다.
  - OpenCode — "client-server", 터미널·데스크톱·웹 클라이언트가 서버 하나에 붙고 도구는 약 12개로 표기됐다.
  - Hermes — "self-improving", 터미널과 채팅 채널, 게이트웨이, 스킬 저장소가 있고 도구는 약 51개로 표기됐다.
  - OpenClaw — "always on", 30개가 넘는 채팅 채널과 게이트웨이, 도구는 약 67개로 표기됐다.
- **세션 저장 방식 비교**: TinyAgent는 메모리 안의 리스트라서 프로세스가 끝나면 사라진다. Pi는 추가 전용 JSONL **세션 트리**(`session.jsonl`, 노드마다 부모 id)를 디스크에 두고 `/tree`로 되감아 갈래를 둘 다 보존한다.
- **OpenCode의 서브에이전트**: 부모가 "Find bug"를 위임하면 탐색 서브에이전트가 **격리된 컨텍스트 창**에서 파일 25개를 읽고(약 4만 토큰) 요약 약 200토큰만 부모에게 돌려준다. 4만 토큰의 탐색 잡음이 부모 컨텍스트에는 들어가지 않는다.
- **Hermes의 위임**: `delegate_task`로 최대 10개의 병렬 작업자에게 일을 나누고, 각 작업자는 격리된 도구 호출을 하며 요약을 돌려준다(깊이 제한이 그림에 보인다).
- **OpenClaw의 상시 동작**: `HEARTBEAT.md`를 30분마다 확인하고, 처리할 것이 없으면 조용히 있다가 긴급 메일이 오면 사용자에게 알린다.

## 읽을 때 주의

- 위 도판 해석은 표지 이미지 한 장에서 읽은 것이다. 숫자(도구 개수 등)는 작은 글자라 틀릴 수 있고, 본문 설명은 확인하지 못했다.
- 가이드의 결론이나 권고는 알 수 없다. 글은 "에이전트 아키텍처 설계를 고민 중이라면 보라"고만 한다.

## 이 볼트와 이어지는 점

- madi의 구조(`core/rules.md`, op, 스킬, OpenCode 환경)와 비교해 볼 수 있다: 서브에이전트로 컨텍스트를 격리하는 방식, 세션을 파일로 남기는 방식, 스킬을 쌓는 방식은 madi와 이 볼트의 스킬 구조가 하는 일과 닿는다.
- OpenCode는 [[opencode-everything-developer-guide|OpenCode 설정 프로젝트]]에서 쓰는 도구다.

## 참고

- 원문 본문 기준 정리는 [[agent-harness-architecture-report-madi-upgrade|에이전트 하네스 아키텍처 보고서]]를 본다.
