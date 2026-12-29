---
title: "Higgsfield 공식 스킬 9개 (MIT) — 제품 사진·브랜드킷·썸네일·광고 영상·웹사이트를 에이전트가 만드는 작업 구조"
date: 2026-12-29
tags: [ai/skill, ai/video, ai/image]
description: "Higgsfield가 공개한 에이전트 스킬 9개 저장소(MIT). 프롬프트 몇 줄이 아니라 무엇을 먼저 고정하고 어떤 순서로 만들고 어디서 검수하는지 담았다. Claude Code·Codex·Cursor에서 쓰며, 실제 생성에는 Higgsfield 계정과 크레딧이 필요하다."
source: "https://www.threads.com/share/LE8htS4af"
---

# Higgsfield 공식 스킬 9개

@do.aiworks의 Threads 글(2026-12-29)이 소개한 저장소 [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills)다. 글의 요지: "결제 안 해도 작업 노하우는 가져갈 수 있다", 프롬프트가 아니라 **제작 시스템**이라 클링·씨댄스·미드저니 사용자도 구조를 가져가 자기 도구에 맞게 바꾸면 된다. 단, 직접 생성하려면 계정과 크레딧이 필요하다고 글도 밝힌다. 글에는 첫 댓글에 링크를 둔다고 했지만 스크립트가 댓글을 가져오지 못해, 저장소는 직접 찾았다(공식 조직 `higgsfield-ai`의 `skills`, README 배지 "skills 9", 글의 9개와 일치). 첨부 카드 1장은 "HIGGSFIELD SKILLS · OPEN SOURCE · 09", 제품 사진·브랜드·썸네일·광고 영상·얼굴 캐릭터·웹사이트 6개 항목, "프롬프트가 아니라 제작 시스템"이라는 문구였다.

## 읽은 것 (저장소 README·LICENSE, product-photoshoot SKILL.md)

- MIT, 버전 0.14.0, 마지막 커밋 2026-11-05. Claude Code·Cursor·Codex 등 에이전트에서 동작.
- **설치**: `npx skills add higgsfield-ai/skills`(권장), `gh skill install higgsfield-ai/skills`, Claude Code `/plugin marketplace add higgsfield-ai/skills` 후 `/plugin install higgsfield@higgsfield`, 또는 clone 후 `./setup`. 설치 과정에서 Higgsfield CLI 설치와 로그인(`higgsfield auth login`)을 처리한다.

| 스킬 | 하는 일 (README 요약) |
|------|----------------------|
| higgsfield-generate | 30개 이상 모델로 이미지·영상·3D·오디오 생성. 마케팅 스튜디오 9모드(UGC·언박싱·TV 스팟·가상 착용 등), 영상 Virality Predictor 점수 |
| higgsfield-soul-id | 사진 5~20장으로 얼굴 일관 캐릭터(Soul Character) 학습, `reference_id` 반환 |
| higgsfield-product-photoshoot | 제품 사진 10모드(스튜디오·라이프스타일·핀터레스트·히어로 배너·캐러셀·광고 팩·가상 모델 등). 백엔드가 모드별 프롬프트를 조립하며 직접 쓰지 말라고 명시 |
| higgsfield-brandkit | 팔레트·편집 가능한 SVG 로고·타이포·목업·소셜 그래픽·패키징 등 시각 정체성 전체. 승인 단계를 둔다 |
| higgsfield-marketplace-cards | 마켓플레이스 상품 카드(메인·보조 이미지·A+ 모듈) |
| higgsfield-websites | React 19 + TanStack Start를 Cloudflare Worker로 배포하는 풀스택 사이트·게임 |
| higgsfield-faceless-video | 얼굴 없는 설명·스토리·다큐·어린이 뮤직비디오를 장면·내레이션 생성 후 로컬 조립 |
| higgsfield-video-explainer | 위 faceless 스킬로 가는 호환용 진입점 |
| higgsfield-youtube-thumbnail | 사실에 맞는 유튜브 썸네일·쇼츠 커버. 얼굴·로고 참조 보존, 변형 제어 |

- 연결 순서의 예: Soul 학습 → 그 id를 generate에 사용. brandkit은 여러 이미지 모델과 로컬 도구를 한 정체성 시스템으로 묶는다.
- 구조적 특징: SKILL.md 안에 Step 0 부트스트랩(CLI 설치·로그인 확인), UX 규칙, `NOT for`(다른 스킬로 보낼 경우)가 들어 있다. 저장소에는 `evals`, `COOKBOOK.md`, `INSTALL_FOR_AGENTS.md`도 있다.

## 읽지 못한 것

- 나머지 8개 SKILL.md의 본문, `COOKBOOK.md`, `evals/`는 읽지 않았다. 위 표는 README 설명이다. 직접 실행하지 않았고 계정·크레딧이 필요한 부분은 확인할 수 없다.
- 글의 "클링·씨댄스·미드저니에도 적용 가능"은 글쓴이 주장이다. 스킬은 Higgsfield CLI·백엔드 프롬프트 조립에 의존한다(product-photoshoot 기준)고 README에 적혀 있어, 다른 도구로 옮기려면 구조(고정→순서→검수)만 참고하는 쪽에 가깝다는 것이 내 해석이다.
