---
title: "LightRAG — 지식 그래프와 벡터를 함께 검색해 여러 문서에 걸친 질문에 답하는 RAG 서버 (EMNLP 2025, MIT)"
date: 2026-11-29
tags: [ai/rag, dev/self-hosted, dev/open-source]
description: "문서에서 엔터티와 관계를 뽑아 지식 그래프를 만들고 벡터 검색과 합쳐 답한다. 쿼리 모드 5가지(기본 mix), 근거 인용, 문서 삭제 시 그래프 자동 재구성, 폐쇄망 배포 가이드, 웹UI를 갖췄다. 서버를 공유 네트워크에 띄울 때는 인증이 기본 꺼져 있어 반드시 설정해야 한다."
source: "https://www.threads.com/@goraebab0109/post/DgTqvrCkp0m"
---

# LightRAG — 그래프 + 벡터 이중 검색 RAG

- 저장소: https://github.com/HKUDS/LightRAG (MIT, 저장 시점 약 4만 900⭐, 2026-11-29에도 갱신됨)
- 논문: EMNLP 2025, *LightRAG: Simple and Fast Retrieval-Augmented Generation*
- 소개 글: @goraebab0109 (Threads, 2026-11-29) — "논문 수십 편이 쌓여도 핵심 개념끼리 엮어 답하는 지식 그래프 RAG". 활용: 선행연구 교차 비교, 연구실 문서 아카이브 Q&A.
- 같은 HKUDS 팀 프로젝트: RAG-Anything(멀티모달 RAG, 2026-05에 LightRAG로 합쳐짐), MiniRAG, VideoRAG

## 동작 원리

1. 문서를 청크로 나누고 **청크마다 LLM으로 엔터티·관계를 추출**해 지식 그래프와 벡터 색인을 함께 만든다.
2. 질문하면 키워드를 뽑아 그래프와 벡터에서 모두 찾고, 합친 문맥으로 답한다.
3. 그래프 구조 덕에 문서 조각에 흩어진 의미 의존 관계를 잡는다는 것이 README의 설명이다.

**쿼리 모드 5가지** (기본은 `mix`, 대체로 가장 좋은 결과)

| 모드 | 하는 일 |
|------|---------|
| local | 구체적 엔터티와 직접 연결된 속성을 정확히 찾는다 |
| global | 큰 주제와 문서 간 관계 사슬을 찾는다 |
| hybrid | local + global |
| naive | 그래프 없이 청크 벡터 검색만 (기존 RAG) |
| mix | local + global + naive 합침 |

## 글의 5가지 + README 확인

| 글의 주장 | README |
|---|---|
| 그래프+벡터 이중 검색 | 맞다 (모드 5가지 참고) |
| MinerU·Docling으로 PDF·표·수식·이미지 파싱 | 맞다. 2026-05에 RAG-Anything을 합쳐 MinerU/Docling 서비스로 멀티모달 파싱. 클라우드 MinerU는 용량·페이지 제한이 있어 로컬 MinerU를 권장 |
| 답변마다 근거 문서·출처 제시 | 인용(citation) 기능이 2025-03부터 있고, API가 검색된 컨텍스트를 함께 돌려준다 |
| WebUI 대시보드 | 맞다. 지식 그래프 시각화·질의 테스트. `http://localhost:9621/webui` |
| uv/pip·Docker, 역할별 LLM 분리 | 맞다. 역할은 EXTRACT·QUERY·KEYWORDS·VLM 4가지이고 각각 LLM 설정이 따로다 |

## 설치 (README)

```bash
uv tool install "lightrag-hku[api]"
curl -O https://raw.githubusercontent.com/HKUDS/LightRAG/main/env.example
cp env.example .env       # LLM·임베딩 키 설정
lightrag-server           # WebUI: http://localhost:9621/webui
```

- Docker: `docker compose up` (`.env` 먼저 편집)
- `make env-base` 등 설정 마법사와 `make env-security-check`(`.env` 보안 점검)가 있다.
- 기본 저장소 4종은 파일로 보존되는 메모리 방식이라 **소규모 테스트용**이다. 운영에는 PostgreSQL, Neo4j, MongoDB, OpenSearch, Milvus 등을 쓰라고 안내한다(2025-01 PostgreSQL 통합 저장, 2026-03 OpenSearch).

## 쓸 때 알아 둘 점 (README 기준)

- **보안**: `lightrag-server`는 `HOST=0.0.0.0`으로 열리고 **인증이 기본 꺼져 있다.** 클라우드에서는 모든 엔드포인트가 공개되고 내 LLM 쿼터가 소모된다. 글도 "공유 서버에 띄울 때는 `.env`에서 API 키 인증과 접근 제어를 꼭 설정하라"고 경고한다.
- **임베딩 모델은 첫 업로드 전에 정한다.** 바꾸면 청크·엔터티·관계를 전부 다시 임베딩해야 한다.
- **추출 비용**: 청크마다 LLM 호출이 한 번씩 든다. 추출용 LLM은 빠르고 싼 비추론(non-thinking) 모델을 권한다. 분당 50토큰보다 느린 모델은 타임아웃이 날 수 있다.
- **리랭커**를 켜면 품질이 오르지만 질의에 1~2초 지연이 생긴다.
- **문서 삭제**(2025-08)는 지식 그래프를 자동으로 다시 만들고, 증분 추가·선택 삭제를 지원한다고 README가 설명한다.
- **폐쇄망**: 오프라인 배포 가이드(`docs/OfflineDeployment.md`)가 있다.

## 이 볼트와 이어지는 점

- [[madi-rag-index-sync|madi RAG 계획]]의 A안(벡터 DB 도입)을 고른다면 후보 중 하나다. 근거가 바뀌는 상황에 맞는 부분은 **문서 삭제 시 그래프 자동 재구성**과 **인용(출처)**이지만, madi의 `sources`·`status`(stale) 개념과 맞물리는지는 직접 확인하지 않았다.
- 폐쇄망 배포 가이드와 로컬 MinerU·로컬 LLM 구성이 가능하다는 점은 사내 보안 환경(문서 파일은 에이전트가 못 읽고 DB만 접근)과 관련 있다. 단 파일을 읽지 못하는 제약은 그대로이므로 문서 파싱 단계는 별도 문제다.

## 참고

- README(2026-11-29 기준)를 읽었다. 직접 설치해 돌려 보거나 논문 수치를 확인하지는 않았다. "일반 벡터 RAG보다 탄탄하다"는 글의 비교는 논문 성능 주장에 근거하며 이 노트에서 검증하지 않았다.
