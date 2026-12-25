---
title: "Docs SDK — 한 번 빌드로 사람용 웹 문서와 에이전트용 마크다운·llms.txt·manifest.json을 같이 내는 문서 툴킷 (MIT)"
date: 2026-12-11
tags: [dev/tools, dev/open-source, ai/agent, ai/skill]
description: "마크다운과 코드 소스를 한 번 빌드해 사람용 HTML 문서와 에이전트용 원본 마크다운·llms.txt·manifest.json을 같은 리비전으로 배포하는 오픈소스. 문서 사이트, 기존 앱 임베딩, 코드에서 읽는 SDK의 세 층위로 쓰고, product-docs 스킬이 들어 있다. 작성자가 초기 단계 개인 프로젝트라고 밝힌다."
source: "https://www.threads.com/share/BAXtuR3rEC"
---

# Docs SDK — 사람용 문서와 에이전트용 컨텍스트를 한 파이프라인으로

출처: [Threads @hoddukzoa, 2026-12-10](https://www.threads.com/@hoddukzoa/post/DgwxoDcE3pw) · 저장소 [LioRael/docs-sdk](https://github.com/LioRael/docs-sdk) (MIT, 읽은 시점 최신 커밋 `6c37d7e`, 2026-12-11) · 공식 사이트 docs-sdk.dev

> **읽은 범위**: 글 본문, 작성자 댓글 1개, 영상 첫 화면 한 장(어두운 녹색 그라데이션뿐이라 정보 없음)을 읽었다. 저장소는 얕게 클론해 README, 패키지·예제 구성, `skills/product-docs/SKILL.md` 앞부분, `packages/node/docs/sdk/publication.md` 앞부분을 읽었다. 코드를 실행하거나 빌드해 보지는 않았다. 공식 사이트는 열지 않았다. 클론은 커밋 1개짜리 얕은 사본이라 변경 이력은 보지 못했다.

## 한 줄 요약

마크다운과 코드 소스를 한 번 빌드해서, 사람이 읽는 웹 문서(HTML)와 코딩 에이전트·도구가 읽는 원본 마크다운, `llms.txt`, `manifest.json`을 같은 리비전으로 함께 배포한다. 사람용 사이트와 에이전트용 컨텍스트를 따로 관리하던 일을 한 파이프라인으로 묶는다는 점이 핵심이다 (글의 설명).

## 쓰는 세 층위 (글·README 일치)

| 층위 | 용도 |
|------|------|
| Docs Site | 독립 문서 사이트(정적 또는 서버 렌더링) |
| Docs Framework | 기존 앱 안에 페이지·사이드 패널·다이얼로그 형태로 문서를 렌더링 |
| Docs SDK | 다른 도구에서 문서를 컴파일하거나 읽는 코드 라이브러리 |

## 글에는 있고 저장소에서도 확인한 것

- **MIT, Node.js 22.12 이상**: LICENSE는 MIT(`Lenso contributors`), `create-docs-sdk` 패키지의 `engines`가 `>=22.12.0`이다
- **시작 명령**: `npm create docs-sdk@latest handbook` → `npm install` → `npm run dev`, 문서는 `content/` 아래 마크다운 페이지로 추가하고 `npm run build`로 생성한다
- **product-docs 스킬 포함**: `skills/product-docs/SKILL.md`가 있다. 제품 문서를 새로 쓰거나 점검·유지할 때 쓰는 스킬이며, 제품 근거를 먼저 읽고 → 계획 → 작성 → 검증 → 보완 → 전달의 6단계를 따른다
- **여러 출력 대상**: 발행 문서(`publication.md`)에서 `publish.markdown()`, `publish.semantic()`, `publish.search()` 등 대상을 고르고, 산출물 목록(inventory)과 manifest, 의존성 기록이 내용과 함께 이동한다고 설명한다. 전체 사이트 빌드는 HTML과 웹 자산도 낸다
- **패키지로 문서 배포**: 웹사이트 없이 문서 인터페이스만 패키지로 낼 수 있고(`docs module publish`), 소비하는 쪽에서 `docs context --package <이름> --export <항목>`으로 읽는다
- **패키지 구성**: `core`, `node`, `cli`, `openapi`, `typescript`, `react`, `next`, `astro`, `vite`, `solid` 등. 예제 폴더에 Next·Astro·Fumadocs·Storybook·OpenAPI 등이 있다

## 글에는 있지만 확인하지 못한 것

- OpenAPI 스펙·TypeScript 선언·CLI 레지스트리에서 템플릿을 조합해 레퍼런스 문서를 자동 생성한다는 설명, 문서마다 안정적 ID와 언어·프레임워크·버전별 컨텍스트 분기가 있다는 설명은 패키지 이름(`openapi`, `typescript`)이 있다는 것까지만 보았다. 실제 동작은 실행하지 않았다
- `llms.txt`는 저장소의 `starter/README.md`와 `product-docs` 스킬에 언급되어 있으나, 생성 결과 형식은 보지 않았다

## 한계 (글의 표현)

작성자는 "아직 초기 단계의 개인 오픈소스 프로젝트"라고 밝힌다. 클론한 저장소는 커밋이 1개뿐이고 `create-docs-sdk`는 0.6.0이다.

## 이 볼트와의 연결

- 이 볼트의 노트에서 `llms.txt`를 다룬 노트들: [[systomic-oxlint-stylelint-design-system-lint-rules-for-ai-agents]], [[doksam-ui-shadcn-korean-ui-standard-catalog]], [[open-slide-vgpu-agent-slide-framework-webgpu]]
- madi는 위키(`content/`)를 사람용 뷰어(`index.html`)와 에이전트용 마크다운으로 함께 쓰는 구조라, "같은 리비전으로 두 형태를 내보낸다"는 발상이 비슷하다
