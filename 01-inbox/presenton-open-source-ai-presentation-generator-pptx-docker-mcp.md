---
title: "Presenton — 프롬프트·문서로 슬라이드를 만들고 편집 가능한 PPTX로 내보내는 오픈소스 AI 프레젠테이션 생성기"
date: 2026-12-17
tags: [ai/tools, dev/open-source, dev/self-hosted]
description: "프롬프트나 문서, 내가 만든 PPT 디자인으로 발표자료를 만들고 편집 가능한 PPTX·PDF로 내보내는 Apache 2.0 오픈소스. Docker 자체 호스팅·데스크톱 앱·MCP 서버·여러 모델 연결을 지원한다."
source: "https://www.threads.com/share/IByv_q2Gl"
---

# Presenton — 오픈소스 AI 프레젠테이션 생성기

@aaron_place_h의 Threads 글(2026-12-16)이 소개한 도구. 글 본문은 티스토리 블로그(digitalbourgeois) 글을 요약한 것이다. 블로그 원문(2026-12-17, 앞 절반 이상)과 **GitHub 저장소(presenton/presenton)의 README·문서를 직접 읽어** 확인했다.

## 글이 말한 것

- 프롬프트와 문서로 프레젠테이션을 만든다. 기존 PowerPoint 디자인이나 직접 만든 템플릿을 적용할 수 있다.
- Docker 자체 호스팅과 데스크톱 앱을 지원한다.
- Ollama부터 OpenAI, Gemini, Anthropic까지 다양한 모델을 연결한다.
- 결과물을 편집 가능한 PPTX로 내보낸다.

## 저장소에서 확인한 것

- **기본 템플릿 5종(블로그)**: Momentum Business(비즈니스 발표), Dynamic Creative(창의적 디자인), Executive(경영진 보고), General(일반 발표), Modern Pitch Deck(피치덱).
- **데스크톱 설치 파일(블로그)**: macOS(Apple Silicon·Intel DMG), Windows x64 EXE, Linux x64 DEB. 직접 빌드하려면 Node.js LTS·npm·Python 3.11·uv가 필요하다.
- **엔터프라이즈 판(블로그)**: Helm 차트, 감사 로그, 중앙 관리 콘솔, SSO(OAuth·OIDC), SCIM 자동 사용자 등록. 관리자가 공용 API 키를 관리하고 일반 사용자에게는 민감한 설정을 가린다.
- **라이선스**: Apache 2.0. Gamma·Canva·Beautiful AI 등을 대신하는 오픈소스라고 소개한다.
- **만드는 방법**: 프롬프트, 업로드한 문서, 내 PowerPoint 디자인에서 시작. 끌어서 놓는 편집기로 다듬는다.
- **템플릿**: 내장 템플릿(비즈니스 보고서, 크리에이티브 등)을 쓰거나 "Copy to custom"으로 복사해 고친다. 직접 만드는 템플릿은 HTML과 Tailwind CSS로 쓰고, 기존 PowerPoint 문서에서 AI가 템플릿을 뽑아 주기도 한다.
- **생성 모드 2가지**: Standard는 정해진 레이아웃과 개요 검토 단계를 거친다. Smart는 내용에 맞춰 레이아웃을 바꾸며 바로 편집기로 흘려 준다. `PRESENTATION_GENERATION_MODE`(`both` 기본 / `standard` / `smart`)로 정한다.
- **내보내기**: 편집 가능한 PPTX와 PDF.
- **모델 연결(자기 키 사용)**: OpenAI, Gemini, Vertex AI, Azure OpenAI, Bedrock, Anthropic, Fireworks, Together, OpenRouter, Ollama, LM Studio, OpenAI 호환 엔드포인트 등. ChatGPT 계정으로 로그인해 키 없이 쓰는 기능도 있다.
- **이미지**: GPT Image 2, Gemini Flash, Pexels, Pixabay 중 선택.
- **내장 MCP 서버**: MCP로 발표자료 생성을 부를 수 있다(모드에 따라 노출 도구가 달라진다). 생성 API도 있어 팀용 API 서비스로 띄울 수 있다.
- **팀용**: 멀티 유저 워크스페이스와 관리자 패널.
- **실행**: Docker는 `docker run -it --name presenton -p 5001:80 -v "./app_data:/app_data" ghcr.io/presenton/presenton:latest`. 데스크톱 앱(Mac·Windows·Linux)도 있다. 인터넷이 막힌 환경용 설정(`PRESENTON_COMMUNITY_ENABLED=false` 등)도 문서에 있다.
- 유료 클라우드와 엔터프라이즈 버전도 따로 있다고 README에 적혀 있다.

## 읽지 못한 것

- 블로그 원문 중 환경변수·프레젠테이션 메모리(Mem0) 절 이후는 읽지 않았다.
- Docker나 앱을 실제로 돌려 보지 않았다. 위 내용은 README·문서 기준이고, 출력 품질은 확인하지 못했다.
- Threads 첨부 이미지·영상이 있는지는 스크립트에 나오지 않았다(호스트 `fbcdn`는 막혀 있음).
