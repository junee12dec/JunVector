---
title: "Granite Docling V2 2B — 페이지 이미지를 DocLang(구조화 마크업)으로 바꾸는 IBM 문서 파싱 모델 (Apache-2.0)"
date: 2026-12-06
tags: [ai/rag, ai/llm, dev/self-hosted]
description: "IBM Docling 팀의 2B 비전-언어 모델. 페이지 이미지 한 장을 제목·표(병합 셀)·LaTeX 수식·그림 설명·읽기 순서·좌표가 담긴 DocLang으로 변환하고 Markdown·HTML·JSON으로 내보낸다. 한국어 포함 다국어, 로컬 실행(Transformers·vLLM·MLX)."
source: "https://www.threads.com/share/BActgZA5Jp"
---

# Granite Docling V2 2B (ibm-granite/granite-docling-v2-2b)

출처: [Threads @ashutosh.s.ai, 2026-12-06](https://www.threads.com/@ashutosh.s.ai/post/DgndzvHnQzb) → Hugging Face [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b). 작성자 소개: RAG나 PDF 파싱 파이프라인을 만든다면 써 볼 만하다. 복잡한 페이지를 구조화된 DocLang(좌표, 병합 표, LaTeX 수식, 그림 속 글자)으로 바꾸고 Markdown·HTML·JSON으로 내보낸다. 표나 수식만 따로 프롬프트할 수도 있다. 20,502페이지에서 정확도 95.8%, H100에서 초당 약 10페이지, Transformers·vLLM·MLX로 로컬 실행(약 4~6GB).

> **읽은 범위**: Threads 본문, 첨부 이미지 1장(모델 소개 카드와 DocLang 예시), Hugging Face 모델 카드 README 앞부분(요약·DocLang 설명·실행 방법), 기술 보고서 초록을 읽었다. 모델을 직접 실행해 보지는 않았다. 아래 정확도와 속도는 모델 카드의 자기 보고이고 검증하지 못했다. 작성자가 쓴 숫자는 모델 카드와 일치한다.

## 무엇인가

- Granite 4.0 1B를 기반으로 한 **2B 비전-언어 모델**. 페이지 이미지를 **DocLang**으로 바꾼다. IBM의 Docling 팀이 만들었고 SmolDocling과 Granite-Docling 258M의 후속이다. 형제 모델로 **500M**(94.0%, 약 18.5페이지/초)이 있다
- 모델 파일 생성 2026-11-23, 마지막 수정 2026-12-04. 라이선스 Apache-2.0. 기술 보고서: [arXiv 2611.37727](https://arxiv.org/abs/2611.37727)
- 기술 보고서 초록: "문서 표현은 텍스트만큼 구조를 보존해야 한다"는 원칙으로 설계. 비전-언어 정렬(캡셔닝) → 문서 사전학습 → 지도 미세조정 → DocLang 출력에서 검증 가능한 보상을 계산하는 강화학습의 4단계로 학습한다

## DocLang

- 문서를 위한 XML 어휘. 각 요소가 **종류, 좌표(512×512 격자의 x0 y0 x1 y1, 위치 토큰 4개), 내용**을 순서대로 담고 번호가 읽기 순서를 나타낸다
- 표는 OTSL 셀 토큰(`<ched/>` 헤더, `<fcel/>` 채운 셀, `<nl/>` 줄바꿈, 병합 토큰)을 쓰고, 수식은 LaTeX, 아래·위 첨자와 손글씨는 본문 안에서 표시한다. 캡션은 표·그림·코드·수식 안에 들어간다
- 태그와 좌표가 각각 토큰 1개라서 같은 구조를 HTML보다 훨씬 적은 토큰으로 표현하고, 형식이 엄격해 기계로 검증할 수 있다. 결과는 `docling-core`로 `DoclingDocument`를 거쳐 Markdown·HTML·JSON으로 무손실 변환된다. 사양은 [DocLang 0.9](https://doclang.ai/)
- 이미지 예시 카드에서 확인한 요소: page_header, heading level, text, list(ordered), formula, picture(caption+description), table, footnote, page_footer

## 성능 주장 (모델 카드 기준)

- 10개 벤치마크 20,502페이지에서 콘텐츠 1−NED **95.8%**로 비교한 모든 시스템보다 높다고 한다(2배 넘는 크기의 모델 포함). 편집 거리는 Granite-Docling 258M의 23.3%에서 4.2%로 줄었다
- 속도: H100 한 장에서 vLLM과 MTP 투기적 디코딩으로 약 10페이지/초, MTP 없이 약 7페이지/초
- **필요한 것만 프롬프트**: 표만, 수식만, 좌표 있는 텍스트만 요청하면 나머지는 디코딩하지 않는다. 그림은 `[<detailed>]` 프롬프트로 설명을 더한다
- **다국어**: 영어, 중국어, 일본어, **한국어**, 아랍어, 독일어, 스페인어, 프랑스어, 이탈리아어, 네덜란드어, 폴란드어, 포르투갈어. 258M보다 비영어에서 크게 나아졌다고 한다. 손글씨도 읽지만 인쇄체가 더 정확하다

## 실행

- Transformers(`transformers>=5.23.0`): 프롬프트 `<doclang>`, 디코딩할 때 **`skip_special_tokens=False`**가 필수(DocLang 태그가 특수 토큰이라 빼면 글자만 남는다)
- vLLM: `vllm serve ibm-granite/granite-docling-v2-2b --model-impl transformers ...`. 한 페이지씩 요청해 64개 이상을 동시에 보내라고 하고, 서버에 CPU 약 32코어를 권한다. 현재는 vLLM 야간 빌드 필요
- MLX(Apple 실리콘): `mlx-vlm>=0.8.1`. bfloat16은 약 6GB, 8비트는 약 4GB
- PDF는 페이지를 이미지로 렌더링해서 넣는다(예: pypdfium2, 144 DPI)

## 주의

- 입력은 **페이지 이미지**라서 PDF를 직접 읽지 않는다. 페이지마다 이미지를 만들어야 한다
- 속도 수치는 H100 + vLLM + MTP 기준이다. 사내 PC나 CPU 환경에서의 속도는 모델 카드에 없다
- 모델 카드는 `Flash` 변형(약 12페이지/초)이 IBM watsonx의 Docling 에디션에서만 제공된다고 적는다. 공개 가중치는 2B와 500M이다

## 이 볼트와의 연결

- RAG의 입구에 해당하는 문서 파싱 도구다. [[lightrag-knowledge-graph-vector-dual-retrieval-rag]]가 MinerU·Docling 서비스로 멀티모달 파싱을 붙인다고 했던 그 Docling 계열이다
- 로컬 실행과 한국어 지원은 사내 문서를 밖으로 내보내지 못하는 환경의 후보가 될 수 있으나, 사내 PC에서 돌릴 수 있는지(GPU, 설치 허용)는 확인되지 않았다
- 표·수식 중심의 PDF 처리라는 점에서 [[pdfmathtranslate-bilingual-paper-pdf-translator]]와 같은 문제 영역이다
