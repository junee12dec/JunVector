---
title: "AutoRAG 2.0 / Dazzi — 내 컴퓨터의 파일·메일·카톡을 로컬에서 색인해 근거와 함께 답하는 에이전트형 RAG (해커톤 후기, Apache-2.0)"
date: 2026-12-13
tags: [ai/rag, ai/agent, ai/mcp, dev/open-source]
description: "AutoRAG 해커톤 참가자의 후기를 옮긴 스레드와 저장소 조사. 지금의 AutoRAG는 예전 RAG AutoML이 아니라, 로컬 색인·하이브리드 검색·두 단계 검증 답변을 하는 'AutoRAG Agent'이며, 데스크톱 앱 Dazzi와 CLI·MCP·SDK로 쓴다."
source: "https://www.threads.com/share/BAajWuJBLR"
---

# AutoRAG Agent(2.0)와 Dazzi

출처: [Threads @bunniesossdev, 2026-12-12](https://www.threads.com/@bunniesossdev/post/Dg2kwuHkUzu) — 12월 10일 코엑스 "Build with Qwen: AutoRAG Hackathon 2026" 참가자(이정한 님)의 링크드인 글을 발췌한 스레드 + 댓글 2개 · 저장소 [Marker-Inc-Korea/AutoRAG](https://github.com/Marker-Inc-Korea/AutoRAG) (Apache-2.0, 읽은 시점 최신 커밋 `d1254fd`, 2026-12-13) · 앱 dazziapp.com

> **읽은 범위**: 본문과 댓글 2개를 읽었다. 링크드인 원문(lnkd.in 링크)과 앱 사이트, 첨부 미디어는 열지 못했다. 저장소는 얕게 클론해 README 전문을 읽었다. 설치하거나 실행해 보지는 않았다. 후기의 "가장 뛰어난 오픈소스"는 참가자의 평가이고 검증하지 않았다.

## 후기의 핵심 (스레드)

- 처음엔 "이게 맞나?" 싶었는데 개발에 붙여 보니 감탄으로 바뀌었다고 한다
- 메일(EML)·PDF·엑셀·카톡 대화를 따로 손보지 않아도 **로컬에서 바로 색인**된다
- 키워드 검색과 의미 검색을 섞은 **하이브리드 검색이 기본**이다
- **빠르게 먼저 답한 뒤 에이전트가 근거를 다시 검증해 고쳐 준다**
- 보통 며칠 걸리는 파싱·청킹·검색 튜닝에 신경 쓰지 않고 풀려는 문제에 집중할 수 있었다고 한다
- 스레드 작성자는 코딩 에이전트에 익숙하지 않으면 AI 파일 탐색기 **Dazzi**를 쓰라고 권한다(AutoRAG Agent의 기능 전부 + 편의 기능을 앱으로 탑재)

## 주의: 예전 AutoRAG와 다르다

README에 따르면 이 저장소는 이제 **AutoRAG 2.0**, 곧 "개인 사서 에이전트이자 에이전트형 RAG 하니스"다. 예전 Python 기반 AutoRAG(RAG 파이프라인을 자동으로 최적화하는 AutoML)는 `legacy/`로 옮겨 유지보수 모드로 계속 관리하며 `pip install AutoRAG`로 설치할 수 있다고 한다. 이름만 보고 예전 AutoML 도구로 생각하면 안 된다.

## 저장소에서 확인한 것 (README 기준, 실행 안 함)

- **정체**: "내 컴퓨터의 무엇이든 찾고, 읽고, 검증하고, 인용하는" 로컬 우선 에이전트형 RAG 하니스. 오픈소스 엔진은 `@autorag/librarian`(Node 24 이상, 8GB RAM 이상 권장, macOS·Linux·Windows)
- **검색**: 증분 청킹, SPLADE 희소 검색, 로컬 `EmbeddingGemma 2` 벡터(MinSync가 설치·실행), 리랭커. 파일 이름 즉시 검색
- **두 단계 검증 답변**: 먼저 빠른 답을 스트리밍한 뒤 `revise_answer`로 검색된 청크에 비춰 주장을 고친다(`EvidenceLedger`). 답변마다 근거 문단 링크
- **검색 기록과 순위 학습**: 후보 풀·채널 순위·노출 위치를 `ranking.db`에 남겨 LightGBM·XGBoost 랭커로 내보낼 수 있다고 한다
- **소스**: 로컬 문서, 클라우드 드라이브(동기화 폴더 경유), 슬랙·카카오톡·디스코드·텔레그램·왓츠앱, 메일, GitHub, Obsidian, 코딩 에이전트 세션(Claude Code·Codex 외 18개) 등을 함께 검색. HWP/HWPX도 미리보기
- **표면 여섯 가지**: 데스크톱 앱(Dazzi, Mac·Windows), 터미널 UI(`autorag tui`), 메신저, CLI, **MCP 서버**(Claude Code·Codex·Cursor 등에 모델 없는 검색 제공), TypeScript API
- **프라이버시**: 임베딩은 내 컴퓨터에서 실행, 키는 시스템 암호 저장소에 보관, 모델은 호스팅 요금제 또는 내 키 선택
- **에이전트로 설치**: 프롬프트 한 덩어리로 코딩 에이전트에게 `skills/autorag-setup`, `autorag-lite-setup`, `autorag-doctor` 스킬을 따라 설치·진단하게 한다. "문서를 옮기거나 지우지 말 것" 조건이 붙어 있다

```bash
npm install -g @autorag/librarian
autorag lite init --search-paths "$HOME/Documents" --workspace "$HOME/.autorag/workspace"
autorag lite retrieve "질문" --top-k 5 --json
```

## 이 볼트와의 연결

- 볼트·위키를 에이전트가 검색하는 구조와 직결되는 주제다. madi의 `query`가 위키(`content/`)를 근거로 답하는 방식과 "근거 문단 링크 + 답한 뒤 검증"이 같은 방향이다
- 같은 계열의 RAG·검색 노트: [[pageindex-reasoning-rag-no-vectordb]], [[xerj-local-ai-search-engine-agent-token-saving]], [[semble-code-search-mcp-server-for-agents]], [[cocoindex-realtime-incremental-rag-pipeline]]
- 지식 계층 설계: [[knowledge-layer-trends-report-2026-rag-ontology]]
