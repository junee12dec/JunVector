---
title: "Lucian UX/UI Prompt — 로그인·결제 없이 복사하는 UI 요소 480개와 에이전트 스킬 (MIT)"
date: 2026-12-04
tags: [design/ui, ai/skill, design/resources, dev/frontend]
description: "실제로 동작하는 UI 요소 480개(다크·라이트, 코드 포함)를 로그인 없이 보고, 카드에서 'Claude로 복사'나 Codex를 눌러 붙여넣는 사이트. 같은 라이브러리를 번호로 꺼내 쓰는 lucian-uxui 스킬이 있고 상업적 이용이 가능한 MIT다."
source: "https://www.threads.com/share/_lflRyyUr"
---

# Lucian UX/UI Prompt (lucianlabs.dev/uxui-prompt)

출처: [Threads @figma_tutor, 2026-12-03](https://www.threads.com/@figma_tutor/post/DggLhSXE-Td). 작성자 소개: "UI 프롬프트 복붙 사이트는 대부분 일부 무료거나 로그인이 필요한데, 여기는 그냥 들어가서 Codex나 Claude를 골라 복붙하면 되고 상업적 이용도 된다. 퀄도 좋다." 첨부 영상은 첫 화면 한 장만 읽을 수 있었다(영상 내용은 읽지 못함).

> **읽은 범위**: 사이트(`lucianlabs.dev/uxui-prompt/`)를 브라우저로 열어 화면 텍스트와 카테고리를 읽었고, 스킬 저장소 `Seokwoooo/lucian-uxui`(마지막 커밋 2026-11-23)의 README·라이선스를 읽었다. 요소 코드는 실제로 붙여 써 보지 않았다. 품질은 작성자 평가이고 확인하지 못했다.

## 사이트

- 실제로 돌아가는 UI 요소 **480개**. 다크·라이트 테마, 코드 포함. 카드마다 "Claude로 복사"와 "복사" 버튼이 있고, 눌러서 붙여넣으면 내 프로젝트에 맞게 만들어 준다
- 한국어·영어 전환. 요소 문구도 두 언어로 제공한다
- 카테고리(요소 수): 내비게이션 23, 히어로·배경 20, 버튼 18, 폼·입력 23, 입력·검색 20, 커머스·가격 24, 소셜 증명 10, 메뉴·탭 16, 알림·피드백 14, 로그인·가입 17, 카드·콘텐츠 17, 섹션·콘텐츠 24, 토글·선택 19, 앱 화면 20, 로딩·진행 14, 빈·오류 상태 7, 프로모션·보상 9, 텍스트 모션 18, 스크롤 모션 17, 커서·호버 8, 위젯·차트 8, 데이터 모션 18, 빌더 도구 16, 분석·데이터 25, 작업·시스템 25, 문서·데이터 편집 25, 공간·일정·디자인 도구 25
- 화면에 보인 예: 카카오·네이버·Apple·Google 로그인 버튼, 토스트, 삭제 확인 모달, 요금제 전환, 쿠키 배너, 모바일 헤더 메뉴, SaaS 히어로, FAQ 아코디언, 고객사 로고 띠, 후기 카드, 푸터, 이메일 로그인 폼, 회원가입 비밀번호
- 사이트에 쿠팡 파트너스 광고 카드가 섞여 있다(운영 수익 방식으로 보임). 로그인·결제는 없다

## lucian-uxui 스킬

- 설치: `npx skills add Seokwoooo/lucian-uxui` (Claude Code, Codex, Cursor 등 Agent Skills 지원 도구). Claude Code 플러그인으로도 설치 가능
- 사용: "이 페이지 만들어 줘, lucian-uxui 스킬을 써서"라고 말하거나 `/lucian-uxui …`(Codex는 `$lucian-uxui …`). 번호(`#056`)나 링크로 특정 요소를 지정할 수 있다
- 동작: 프로젝트(프레임워크·스타일·테마·사이트 언어)를 읽고 → 페이지를 UI 부품으로 나눠 라이브러리에서 검색 → 고른 요소만 내려받아 → React/Next, Vue, Svelte, Astro, 순수 HTML로 옮기고 `--ux-*` 색 토큰을 내 테마에 매핑 → 쓴 요소와 데모 링크를 보고
- 구성: SKILL.md, 포팅 가이드, 의존성 없는 CLI(`search`·`list`·`get`·`tokens`). 데이터는 `lucianlabs.dev/uxui-prompt/api/v1/`의 정적 파일이고, 실패하면 `raw.githubusercontent.com`으로 대체한다. 프로젝트 정보는 보내지 않고 요소 파일만 내려받는다고 밝힌다. 요구사항 Node 18+
- 요소 구성(README): 필수 80개(로그인 버튼·쿠키 배너·가격·프롬프트 입력창 같은 AI 패턴), 웹사이트 섹션·애니메이션 200개, 인터페이스 부품 200개. 새 요소는 스킬 업데이트 없이 반영된다

## 라이선스

저장소와 요소 모두 **MIT**(© 2026 Seokwoooo). 다만 옮긴 컴포넌트 파일 맨 위에 요소의 한 줄 라이선스 주석(`Lucian UX/UI Prompt #ID · MIT License …`)을 남겨야 한다. 작성자가 말한 "상업적 이용 가능"은 MIT 조건과 일치한다.

## 이 볼트와의 연결

- 같은 계열: 디자인 스킬 모음 [[impeccable-ai-design-skill-package]], [[mengto-ui-design-skills-emil-kowalski-solid-glass]]. 이쪽은 규칙·취향이 아니라 **완성된 요소 코드**를 번호로 꺼내 쓰는 방식이다
- 정확한 용어로 요청한다는 점에서 [[designinwords-ui-design-terms-97-ai-prompt]]와 함께 쓰면 좋다
