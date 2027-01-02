---
title: "firecrawl-blood (fcb) — Firecrawl Local을 Blood 언어로 다시 쓴 실험 스크레이퍼, 저장된 HTML 기준 Rust 버전보다 11배 빠름"
date: 2026-12-31
tags: [ai/tools, dev/tools, dev/open-source]
description: "Firecrawl Local(Rust)을 Blood 언어로 재작성한 개인 실험 `fcb`. 저장된 HTML 기준 초당 10,993페이지(Rust 980), 실행 파일 3.0MB, 부하 후 메모리 약 1/18이지만 실제 웹 크롤링은 거의 비슷하다. README가 공식 릴리스가 아닌 pre-alpha 실험이라고 밝힌다."
source: "https://www.threads.com/share/GkBUfcWzC"
---

# firecrawl-blood (`fcb`)

@choi.openai의 Threads 글(2026-12-31)이 소개한 [firecrawl/firecrawl-blood](https://github.com/firecrawl/firecrawl-blood)다. 글은 "Rust 버전보다 11배 빠른 웹 스크래핑 도구, Firecrawl이 Blood 언어로 개발한 실험적 Firecrawl Local을 오픈소스로 공개"라고 소개하고, 로컬 HTML 처리 기준 성능이라는 단서를 붙였다. 첨부 영상은 첫 화면 한 장(거의 빈 흰 화면)만 읽혔고 내용은 읽지 못했다.

## 저장소를 읽고 확인한 것 (README·BENCHMARKS·CHANGELOG)

- **정체**: Firecrawl Local(Rust 공식 도구)을 [Blood 언어](https://blood-lang.org/)로 다시 쓴 것. `scrape`, `crawl`, `map`, Firecrawl v2 API(`serve`), AI 에이전트용 MCP(`mcp`)를 제공하는 단일 실행 파일 `fcb`다.
- **공식 여부(주의)**: README가 "개인 실험이며 공식 릴리스가 아니다, 지원되는 Rust CLI는 Firecrawl Local을 설치하라"고 명시한다. 릴리스 링크는 `kllymx/firecrawl-blood`를 가리킨다. 글의 "Firecrawl이 공개"라는 표현과 달리 README는 작성자 개인 프로젝트로 소개한다. 작성자는 Kit Langton의 "May 2027 be the year of the Blood rewrite" 트윗에 "못 기다렸다"며 만들었다고 한다.
- **성능(자체 벤치마크, 0.3.0, M5 Max)**
  - 저장된 문서 페이지 1,478개(HTML 490MB)를 메모리에서 서빙해 Scrape API가 **초당 10,993페이지**, Rust Local은 980. 글의 수치와 일치한다. 동시 요청 64개 기준이다.
  - 로컬 크롤 8 워커: fcb 0.26초 vs Rust 2.84초. 32 워커에서는 0.25초 vs 1.53초로 격차가 줄어든다.
  - 메모리: 서버 부하 후 RSS 51.5 vs 940.7 MiB(약 1/18, 글의 "18분의 1"과 일치), 8 워커 크롤 피크 53 vs 273 MiB. 4코어 Linux VM에서는 92.5 vs 250.0 MiB로 격차가 훨씬 작았다.
  - 바이너리 3.0MB vs 19.9MB(릴리스 파일 자체는 README에 8.8MB로 적힘). 깨끗한 빌드 4.37초 vs 188.65초.
  - **실제 웹**: 라이브 사이트 전체 문서 크롤은 5.1초 vs 5.9초로 0.8초 차이, 100페이지는 Rust가 1.34초 vs 1.38초로 근소하게 앞섰다. README도 "두 구현의 비교이지 두 언어의 비교가 아니다, fcb는 자바스크립트를 렌더링하지 않는다"고 밝힌다.
- **클라우드 의존**: 스크래핑·크롤·맵·PDF/오피스 파싱은 로컬에서 하지만, 웹 검색·차단된 페이지·스캔 PDF 재시도·Alexandria 데이터 제공자는 **Firecrawl Cloud가 기본으로 켜져 있다**(`FIRECRAWL_CLOUD=off`로 끌 수 있고, 로컬/사설 주소는 보내지 않는다고 한다).
- **상태·라이선스**: Blood는 pre-alpha이고 TLS 스택은 감사되지 않았으니 공개 페이지에만 쓰라고 한다. AGPL-3.0. v0.6.0, 마지막 커밋 2026-12-30. 플랫폼은 macOS arm64, Linux x86-64·arm64 바이너리(Windows·Intel Mac 다운로드 없음, 소스 빌드는 가능). `./fcb init`으로 Claude 등에 MCP 도구를 추가한다.

## 읽지 못한 것

- 소스(`.blood` 파일), GUIDE.md, 벤치마크 스크립트와 결과 원본은 읽지 않았고 실행해 확인하지도 않았다. 수치는 README·BENCHMARKS의 저자 측정값이다.
- 글이 말한 "프로그래밍 언어 Blood"의 성숙도는 README의 pre-alpha 표기가 전부다.

## 메모 (내 해석)

- "11배"는 저장된 HTML을 메모리에서 서빙할 때의 처리량이고, 병목이 네트워크인 실제 크롤에서는 사실상 같다. 이점은 속도보다 작은 바이너리와 낮은 메모리에 가깝다.
