---
title: "Utopia — 시간성과 온톨로지를 바닥에 둔 오픈소스 지식 시스템 (Rust, 오프라인 배포, MCP)"
date: 2026-12-04
tags: [ai/rag, dev/self-hosted, dev/open-source, ai/mcp]
description: "문서에서 엔티티·사실을 뽑아 '언제 참이었나'와 '언제 알게 됐나' 두 시간축으로 쌓는 이중시간 지식 그래프. 온톨로지 기반 충돌 감지·추론·결정 장부, 에어갭 배포, MCP 서버를 한 바이너리와 Postgres로 제공한다 (Apache-2.0, v0.1)."
source: "https://www.threads.com/share/BCQNVxuLVW"
---

# Utopia (deeplethe/utopia)

출처: [Threads @tmoon79, 2026-12-03](https://www.threads.com/@tmoon79/post/Dgev6NJGe8b) → 저장소 [github.com/deeplethe/utopia](https://github.com/deeplethe/utopia). 작성자 소개: "회사나 개인이 직접 온톨로지를 구축할 수 있는 오픈소스. 시간성과 온톨로지를 기반 계층에 두고 지식이 어떻게 축적·수정·추론됐는지 추적하며, 온프레미스·에어갭에서도 구동. Apache-2.0, Rust로 만들어 매우 빠르다."

> **읽은 범위**: 저장소를 얕게 내려받아(마지막 커밋 2026-12-03) README와 구성을 읽었다. 코드를 실행해 보지 않았고 별 수는 확인하지 못했다. 성능("매우 빠르다")은 작성자 주장이며 벤치마크를 확인하지 못했다. 아래는 README의 자기 설명이다.

## 한 줄 정의

README는 "엔터프라이즈 월드 모델 — 수동적으로 학습하고 스스로 통제하는 지식공학용 오픈 기반"이라고 소개한다. 지식 그래프·벡터 저장소가 *현재 지식*을 맞게 담는 데 집중한다면, Utopia는 시간 인식과 온톨로지를 바닥 층에 두고, 충돌 감지·추론·의사결정이 모두 그 온톨로지 위에서 돈다. 개발사는 Palantir의 오픈소스판으로 보지 말아 달라고 덧붙였다.

## 핵심 개념: 이중시간(bitemporal) 그래프

- 모든 사실에 "언제 참이었나"와 "어디서 나왔나"가 붙는다
- 사실을 고치면 덮어쓰지 않고 옛 버전을 닫고 새 버전을 연결한다. 그래서 두 시간축이 남는다: 세계에서 참이던 시간, 시스템이 그렇게 믿게 된 시간
- 예: 계약 변경 이력에서 "2024-03-15에 유효했던 결제 조건과 그 출처 문장", HR 기록에서 "2023년 2분기 프로젝트 X 담당자와 당시 우리가 믿던 것"
- 철학: 프톨레마이오스 천동설이 코페르니쿠스·케플러·갈릴레오·뉴턴을 거치며 반증된 *과정*까지 기록하는 것이 목표

## 기능 (README 기준)

| 영역 | 내용 |
|------|------|
| 구성 | Rust 바이너리 1개 + Postgres 1개. 전문 검색은 바이너리에 내장(Tantivy), 벡터는 pgvector, 작업 큐는 테이블 |
| 수집 | PDF·DOCX·PPTX·XLSX·CSV·Markdown·HTML 등, 스캔은 MinerU 또는 Volcengine Ark 비전, 녹음은 화자 구분 전사. 웹·RSS·GitHub·Jira·Notion·WebDAV·S3는 스케줄 동기화 |
| 검색·채팅 | 전문 검색과 벡터를 RRF로 결합, 인용이 달린 스트리밍 답변. OpenAI 호환 엔드포인트면 모두 가능(DeepSeek, Qwen, GLM, Ollama, vLLM)해서 에어갭 운용 가능 |
| 온톨로지 | schema.org, W3C Org, PROV-O, FOAF, IOF Core 5개 팩이 바이너리에 포함. 팩에 없는 용어는 빈도를 세다가 사람이 확정하면 온톨로지에 편입 |
| 개체 해소·검토 | 이름·별칭 일치 → 임베딩 유사도 → 모델 판단의 3단계. 모든 병합은 되돌릴 수 있고, 불확실한 건 검토 큐로 |
| 추론 | 온톨로지 공리(추이성, 대칭성, 역관계, 관계 계층)를 규칙으로 컴파일해 정방향 추론. **기본값은 꺼짐**(잘못된 공리는 잘못된 사실을 만든다). 도출된 사실은 표시되고, 단언된 사실과 충돌하면 단언이 이긴다 |
| 충돌 감지 | 세 종류: 새 사실이 옛 사실과 충돌, 공리 위반(자기 루프·비대칭·추이 순환·카디널리티), 온톨로지 자체의 모순(이걸 먼저 검사) |
| 온톨로지 기반 질의 | Postgres·MySQL·ClickHouse·Trino·Databricks·Snowflake 등을 붙여 문서와 함께 질의. 방법론 [Ontology2SQL](https://github.com/deeplethe/ontology2sql)은 BIRD Mini-Dev(SQLite·PostgreSQL)에서 최고 성능이라고 주장 |
| 에이전트 | 내장 에이전트가 문서 검색·그래프 탐색·DB 질의. 같은 읽기 도구를 **MCP 서버**로 노출(Claude Desktop, Cursor 등). 쓰기는 사람에게 가는 제안 |
| 결정 장부 | 확정·거부·병합·되돌리기 등을 누가·언제·당시 모습과 함께 append-only로 기록. 대상이 사라져도 기록은 남는다 |
| 권한 | 지식베이스별 owner·admin·editor·viewer. 첫 가입자가 시스템 관리자 |

## 설치 (README)

Docker가 필요하다. `git clone` 후 `docker compose --profile app up -d`, `http://localhost:1516`에서 가입하면 첫 계정이 관리자가 된다. 사업 문서를 추출하기 전에 관리 → 모델에서 채팅·임베딩 모델 엔드포인트를 설정해야 한다. 이미지는 linux/amd64와 arm64를 제공한다(rc7까지는 amd64만).

## 상태와 주의

- **v0.1**: DB 스키마가 버전 사이에 바뀌고 마이그레이션은 앞으로만 간다(롤백 없음). 운영에서는 버전을 고정하고, 업그레이드 전에 DB와 `data` 디렉터리를 백업하라고 한다
- 공개 인터넷에 노출하기 전에 `SECURITY.md`를 읽을 것
- 로드맵(미완): 의사결정 추론, 비즈니스 규칙, **실행 게이트(에이전트 호출을 온톨로지 규칙과 기호 논리로 검사)**, 에이전트 메모리(MCP), OIDC SSO, 10만 문서 벤치마크
- 라이선스 Apache-2.0

## 이 볼트와의 연결

- 로드맵의 "실행 게이트"는 [[ontology-neurosymbolic-guardrails-ai-agent-reliability-berkeley-talk]]의 "원장 앞 온톨로지 검증" 개념과 같은 방향이다. 다만 아직 구현 전이다
- 사실이 바뀌어도 이전 버전을 닫아 두는 방식은 madi의 "근거 변경 감지"(stale) 문제와 닿는다. 지식의 수정 이력을 시스템이 직접 들고 있는 설계다
