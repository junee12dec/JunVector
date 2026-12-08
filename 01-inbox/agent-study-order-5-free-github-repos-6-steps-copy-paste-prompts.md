---
title: "에이전트 공부 순서 — 무료 깃허브 레포 5개로 6단계 (입문 강의→예제 앱→MCP 서버→공식 스킬→직접 만들기) + 복붙 프롬프트"
date: 2026-12-08
tags: [ai/agent, learning/resources, ai/mcp]
description: "Microsoft ai-agents-for-beginners, awesome-llm-apps, mcp-for-beginners, anthropics/skills 등 무료 레포로 에이전트를 공부하는 6단계 순서와 단계별 복붙 프롬프트·명령어. 실습에는 Azure 계정·API 키가 필요한 곳이 있다."
source: "https://www.threads.com/share/BAWVeI5Rrf"
---

# 에이전트 공부 순서 — 무료 레포 5개, 6단계

출처: [Threads @s.ha_min, 2026-12-07](https://www.threads.com/@s.ha_min/post/Dgo_ZZ9iY4N). 카드 9장 + 작성자 댓글. 읽고 따라 보는 것은 무료지만 **실습에는 Azure 계정, 모델 API 키, 클로드 코드가 필요한 곳이 있다**고 작성자가 밝힌다. 레포별 준비물과 상세 정리본은 팔로우+댓글 후 메시지로 보내준다고 한다(받지 않음).

> **읽은 범위**: 본문, 작성자 댓글, 카드 9장을 모두 읽었다. 2번째 카드는 영상으로 표시돼 첫 화면(ai-agents-for-beginners 레포 캡처)만 읽었다. **레포를 직접 열어 보지 않았다.** 카드의 복붙 프롬프트 일부는 글자가 잘려 끝까지 보이지 않는다(STEP 3, 4). 6단계(직접 만들어 보기)의 레포 이름은 카드에 적혀 있지 않다.

## 6단계 (카드 순서)

| 단계 | 하는 일 | 대상 | 준비물·메모(카드 기준) |
|------|---------|------|------------------------|
| 1 | 내 상황에 맞는 순서 정하기 | 5개 레포 전체 | 복붙 프롬프트: "너는 AI 에이전트 학습 코치야. 아래 깃허브 레포 5개 중 내 상황에 맞는 공부 순서를 짜 줘." (작성자 댓글 예: "나는 파이썬 초보야, 5개 레포 중 어디부터 볼지 순서를 짜 줘") |
| 2 | 입문 강의로 큰 그림 잡기 | `microsoft/ai-agents-for-beginners` | 레포 화면 캡처상 "18 Lessons to Get Started Building AI Agents", MIT. 목차(01~18강)에서 처음 배우는 사람이 볼 5개 강의를 고르게 하고, 강의별 한 줄 설명·글/영상만 봐도 되는지·실습 코드에 Azure 계정이 필요한지를 표로 정리하게 한다. 확실하지 않으면 "확인 필요"로 표시하게 하는 것이 포인트 |
| 3 | 예제 에이전트 앱 하나 돌려 보기 | `Shubhamsaboo/awesome-llm-apps`의 `starter_ai_agents` 폴더 | 관심 주제(데이터 분석/여행 계획/블로그 요약)와 가까운 앱을 골라 README를 읽고 ①필요한 API 키·어느 회사 모델인지 ②설치·실행 명령 ③예상 순서를 알려 달라고 한다 |
| 4 | MCP 첫 서버 만들어 보기 | `microsoft/mcp-for-beginners`의 `03-GettingStarted/01-first-server` | 타입스크립트 예제로 첫 MCP 서버를 만드는 순서: 필요한 도구(Node.js 버전 등) → 설치·실행 명령 → Inspector로 서버 확인. 언어는 선택 |
| 5 | 공식 스킬 설치해 보기 | `anthropics/skills` | 클로드 코드 안에서 `/plugin marketplace add anthropics/skills` 입력 후 "Browse and install plugins"에서 `document-skills`나 `example-skills` 선택 |
| 6 | 작은 클로드 코드 직접 만들어 보기 | 카드에 레포명 없음 | `pip install -r requirements.txt` → `cp .env.example .env` → `python s01_agent_loop/code.py`. `.env`에 `ANTHROPIC_API_KEY`를 넣어야 하고 **API 사용료가 따로 나온다** |

## 핵심 패턴

- 학습용 레포를 읽는 것에서 멈추지 않고, 각 단계마다 **레포의 특정 경로를 지정한 프롬프트**를 AI에게 주어 읽을 부분·준비물·순서를 표로 뽑게 한다
- 비용 안내가 명시된 곳: 2단계(Azure 계정 필요 여부 확인), 3단계(API 키와 모델 회사), 6단계(API 사용료)
- 신뢰성 장치: 확실하지 않은 항목은 "확인 필요"로 표시하게 시키는 프롬프트 문장

## 확인하지 않은 것

- 각 레포의 현재 구조가 카드와 같은지(경로 `starter_ai_agents`, `03-GettingStarted/01-first-server`, `s01_agent_loop/code.py` 포함)
- 6단계 레포가 무엇인지. 카드의 명령 경로만으로 레포를 단정하지 않는다
- `anthropics/skills`의 플러그인 이름(`document-skills`, `example-skills`)이 지금도 같은지

## 이 볼트와의 연결

- 같은 레포가 소개된 노트: [[top10-ai-github-repos-expert-mindset-2026]] (ai-agents-for-beginners, awesome-llm-apps)
- 공식 스킬 저장소 관련: [[skill-creator-anthropic-official-skill-making-skill]]
