---
title: "오늘의 GitHub AI 에이전트 스킬 6선 (12/30) — Sprite Forge·drawio-skill·트레이딩 스킬·미니게임 퍼블리셔·gamedev·better-microcopy"
date: 2026-12-30
tags: [ai/skill, design/diagram, dev/open-source]
description: "@gpt_park이 고른 인기 3·신규 3 스킬 저장소를 README·LICENSE까지 직접 열어 확인한 노트. 2D 게임 아트, draw.io 다이어그램, 투자 스킬, 미니게임 배포, 게임 개선, UX 문구. drawio-skill은 Claude(Anthropic)를 사용 허락에서 제외하는 'NO CLAUDE' 라이선스라 주의."
source: "https://www.threads.com/share/GJCe1X4Je"
---

# 오늘의 GitHub AI 에이전트 스킬 6선 (12/30)

@gpt_park의 Threads 글(2026-12-30)이 고른 6개 저장소다. 별 개수는 글 기준이며 직접 확인하지 않았다. 저장소 6개를 모두 받아 README를 읽었고, 소스 코드와 스킬 본문 대부분은 읽지 않았다. 아무것도 실행하지 않았다. 글 링크의 draw.io(http://draw.io/)는 도구 사이트일 뿐 별도로 읽지 않았다.

## 🔥 인기 TOP 3

### 1. 0x0funky/agent-sprite-forge (글: ⭐12,954)
- **글의 설명**: 2D 게임 아트·모션·HTML 게임 제작 스킬.
- **확인한 것**: MIT, 마지막 커밋 2026-12-30. 요청을 2D 게임 아트(캐릭터·동작·맵·브라우저에서 하는 게임)로 바꿔 주는 에이전트 스킬 모음이며 Claude Code, Codex, Grok, Antigravity용이다. README는 "AI 구독 하나면 되고 API 키가 필요 없다"고 적는다. 스킬 5개: `codeart2d`(이미지 모델 없이 코드로 그리는 도트·SVG), `generate2dmap`(맵·장면), `generate2dmedia`(이미지·영상 생성 경로, 설정된 제공사의 유료 API를 쓸 수 있다고 스킬 설명에 있음), `generate2dsprite`(캐릭터·보스·FX 스프라이트), `video2dsprite`(승인한 스틸 한 장에서 동작별 스프라이트 세트). 영상 속 게임 HUNDRED BONES는 이 저장소·라이선스에 포함되지 않는다고 명시. 한국어 README(`README.ko.md`)도 있다.

### 2. Agents365-ai/drawio-skill (글: ⭐11,536)
- **글의 설명**: 코드·자연어·사진 → draw.io 다이어그램 변환.
- **확인한 것**: 마지막 커밋 2026-12-29. 자연어와 실제 소스를 편집 가능한 `.drawio`로 만든다. 프롬프트 생성 후 PNG 자체 점검·자동 수정, Mermaid→drawio, 화이트보드 사진→다이어그램, 11개 다이어그램 프리셋, 코드베이스 import 그래프, Terraform·Kubernetes·docker-compose·SQL·OpenAPI·Protobuf 변환, 수동 레이아웃을 보존하는 증분 동기화(`diagramctl sync`), CI용 규칙 검사, 공식 도형 10,000개+·AI 로고 311개. 설치에는 draw.io 데스크톱 CLI가 필요하다.
- ⚠️ **라이선스가 일반 MIT가 아니다**: `LICENSE`는 "MIT + NO CLAUDE License (MITNC-1.0)". 허가 대상에서 **Anthropic, 그 계열사·직원·대리인, 그리고 Anthropic이 운영하는 Claude·Claude Code·크롤러 등을 "제외 당사자"로 명시**하고, 이들이 이 저장소를 읽거나 학습·평가·수정·사용하는 것에 대한 모든 권리를 유보한다. 같은 조항(c)은 제3자 사용자가 자기 도구로 자기 목적에 쓰는 것은 막지 않는다고 적지만, 이 자료를 Claude Code로 쓰는 것이 어디까지 괜찮은지는 법적 해석이므로 확신할 수 없다. 쓰기 전에 `LICENSE` 전문을 직접 확인할 것. 나는 이 저장소의 README와 LICENSE만 읽었고 스킬 본문은 읽지 않았다.

### 3. tradermonty/claude-trading-skills (글: ⭐11,431)
- **글의 설명**: 시장 점검·포트폴리오·백테스트 투자 스킬 킷.
- **확인한 것**: MIT, 마지막 커밋 2026-12-30. `skills/` 아래 폴더가 97개. 개인 투자자용으로 ① 투자·재량 매매(장기·ETF·배당 중심) ② 퀀트·전략 연구(가설→데이터 확인→비용 반영 백테스트→감사) 두 축. 15분 일일 시장 점검 같은 워크플로 매니페스트(`workflows/`)와 6개 스킬셋, 4개 테마 플러그인을 제공한다. README가 스스로 못 박은 점: 교육·연구용이고 **투자 자문·신호 서비스·주문 실행 플랫폼이 아니며**, 실거래 자동매매 봇이나 단타용이 아니다. 일부 경로는 시장 데이터 API 키가 필요하고 기본 경로는 키 없이 가능.

## 🆕 신규 TOP 3 (최근 14일)

### 4. paipiange2/ai-minigame-publisher (글: ⭐436)
- **글의 설명**: AI 미니게임 17개 플랫폼 패키징·배포 스킬.
- **확인한 것**: MIT, 마지막 커밋 2026-12-31. 글과 다른 점: v2.2.0부터 **`拍片哥EasyGame`(저장소·스킬명 `easygame`, paipiange2/easygame)으로 이름이 바뀌었고**, README는 **18개 플랫폼**이라 적는다. README는 중국어(영문 `README.en.md` 있음). 로컬 시각 작업대(`127.0.0.1:4173`)에서 템플릿을 고르고 플랫폼을 체크해 한 번에 패키징·업로드한다. 일부(Douyin·B站·TapTap 등)는 QR/OAuth 로그인 후 직접 발행, 일부는 ZIP을 만들어 공식 콘솔에 올리게 한다. 설치는 `curl … | bash` / `irm … | iex` 한 줄 방식이라 실행 전에 스크립트를 읽어야 한다(나는 읽지 않았다).

### 5. Serion89/gamedev (글: ⭐245)
- **글의 설명**: Godot·Unity 그래픽·사운드·프레임 최적화.
- **확인한 것**: MIT, 마지막 커밋 2026-12-26. Claude Code용 스킬. "숲이 싸구려 같다", "40fps밖에 안 나온다" 같은 말을 하면 게임을 실행하고 고정 카메라로 캡처하고, 문제를 짚고, 한 번에 하나씩 바꾸며, 전후 비교(프레임 시간·삼각형 수)를 보여 주고, 비용이 크면 다시 최적화한다. 그래픽 4단계(low~extreme) 예산, 라이트 베이킹, DLSS/FSR/XeSS 설정, 실제 녹음 효과음 찾기 등. Unity·Godot·Unreal·자체 엔진용으로 쓰였고 **Godot과 Unity에서 테스트**했다고 한다. README가 "할 수 있는 만큼이지 최선은 아니다, 소리·조작감·재미는 사람이 판단, 결과를 확인하고 백업하라"고 스스로 한계를 적었다.

### 6. rileycx/better-microcopy (글: ⭐242)
- **글의 설명**: 코드 동작 기반 버튼·에러 문구 개선 UX 스킬.
- **확인한 것**: 마지막 커밋 2026-12-28. 스킬 본문은 Markdown 파일 하나(`skills/better-microcopy/SKILL.md`). 설치는 `npx skills add rileycx/better-microcopy`. 버튼·대화상자·에러 문구에서 불필요한 글을 줄이되 결정에 필요한 정보는 남긴다. 핵심은 에이전트가 문구만 보지 않고 **핸들러가 실제로 무엇을 보내는지 코드를 확인**한 뒤 쓰는 것(예: Export가 아니라 "Export all 280 customers"). Mobbin 화면 200개를 검토해 규칙을 만들었고, 24개 영어 작성 과제로 3개 모델을 스킬 유무로 비교한 결과 총 61/72 → 71/72(AI 평가자 2명이 합의해야 통과). README가 스스로 밝힌 한계: 같은 과제로 스킬을 고쳤고 평가자도 AI이며, 사람이 편집된 화면을 더 잘 이해하는지는 검증하지 않았다. 한 문장짜리 프롬프트도 별도 비교에서 69/72를 받았다. 라이선스 파일은 저작권 표기로 시작해 종류를 확인하지 못했다.

## 읽지 못한 것

- 별 개수·"최근 14일 신규" 분류는 글의 주장이며 확인하지 않았다.
- 6개 모두 스킬 본문(`SKILL.md`)과 소스, 설치 스크립트는 읽지 않았고 실행도 하지 않았다. README에 적힌 성능·기능은 저장소의 자기 설명이다.
- 글에 첨부된 영상이나 이미지는 없었다(CDN 접속 실패 로그만 있었음).
