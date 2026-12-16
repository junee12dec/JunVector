---
title: "모션 디자인 에이전트 스킬 8개 — Emil Skills·Video Use·Manim Skill 등"
date: 2026-12-16
tags: [ai/skill, design/motion, ai/video, dev/open-source]
description: "코딩 에이전트에 모션 디자인·영상 편집·수학 애니메이션 능력을 붙여 주는 무료 깃허브 스킬 8개 목록. 그중 Emil Skills, Video Use, Manim Skill은 저장소를 직접 읽어 확인했다."
source: "https://www.threads.com/share/BCRqACw_rg"
---

# 모션 디자인 에이전트 스킬 8개

@joyus22의 Threads 글(2026-12-15). "AI 코딩 에이전트를 모션 디자인 스튜디오로 바꿔 주는 무료 깃허브 에이전트 스킬 8개"라며 분야별로 묶어 적었다. 본문과 댓글 3개에 나뉘어 있다.

## 목록

| 분야 | # | 스킬 | 글의 한 줄 | 저장소 |
|------|---|------|------------|--------|
| MOTION | 1 | Emil Skills | 스프링과 고급스러운 이징 | emilkowalski/skills |
| VIDEO | 2 | Video Use | 실제 촬영분을 에이전트로 편집 | browser-use/video-use |
| VIDEO | 3 | Motion Graphics | 영상 애니메이션·자막·사운드 디자인 | mattypark/Motion-Graphics |
| CODEX | 4 | OpenAI Skills | 공식 Codex 스킬 카탈로그 | openai/skills |
| 3D | 5 | Animation Skills | 로우폴리 애니메이션 릴 | artemnovitckii/animation-skills |
| 3D | 6 | Cool Particles | 3D 파티클·애니메이션 아이소메트릭 아이콘 | kelvinkn17/skills |
| MATH | 7 | Manim Skill | 3Blue1Brown 스타일 애니메이션 | Yusuke710/manim-skill |
| BRANDING | 8 | Motion Graphics Skills | 브랜드 필름·키네틱 타이포그래피 | imMamdouhaboam/motion-graphics-skills |

모두 `https://github.com/<저장소>`다. 3번과 8번은 이름이 비슷하지만 서로 다른 저장소다.

## 직접 읽은 3개

**1. Emil Skills** (emilkowalski/skills, 디자이너·엔지니어용 스킬 모음)
- 제작자가 Vercel·Linear에서 쌓은 경험을 바탕으로 했다고 README에 적혀 있다. 에이전트가 애니메이션 재료를 잘못 고르는 일(예: 등장 애니메이션에 `ease-in`)을 막는 것이 목적이다.
- 스킬 폴더 22개: animate, animate-expo, animation-performance, animation-vocabulary, apple-design, ask-emil, ask-sonner, break-ui, choreograph, emil-design-eng, find-animation-opportunities, fix-layout-shift, gestures, improve-animations, interrupt-ui, learn-taste, mobile-native, pick-ui-library, prototype, remove-animations, review-animations, write-swift. 이 외에 `performance-cheatsheet.md`, `ui-cheatsheet.md`가 있다.
- 설치: `npx skills@latest add emilkowalski/skills`, 또는 Claude Code에서 `/plugin marketplace add emilkowalski/skills` → `/plugin install emil@emilkowalski`. 플러그인으로 깔면 `/emil:animate`처럼 이름 앞에 `emil:`이 붙는다.

**2. Video Use** (browser-use/video-use, 100% 오픈소스)
- 폴더에 원본 영상을 넣고 Claude Code와 대화하면 `final.mp4`를 돌려준다. README가 적은 기능: 군말(음, 어)·빈 구간 컷, 구간별 자동 색 보정, 컷마다 30ms 오디오 페이드, 자막 입히기(기본은 대문자 2단어씩), HyperFrames·Remotion·Manim·PIL로 애니메이션 오버레이 생성(애니메이션마다 하위 에이전트를 병렬로), 렌더 결과를 컷 경계마다 스스로 점검, `project.md`에 세션 기억 보존.
- 설치할 때 ElevenLabs API 키를 한 번 입력해야 한다고 한다. 클라우드 버전은 대기자 명단 단계.

**7. Manim Skill** (Yusuke710/manim-skill)
- 코딩 에이전트가 3Blue1Brown 스타일 영상을 "나레이션 → TTS → 코드 → 렌더 → 합성 → 보기" 순서로 스스로 만든다. 내레이션과 시간 맞춘 자막이 기본이다.
- 음성은 API 키 없이 로컬 Kokoro TTS를 쓴다. LaTeX가 필요하다(macOS 기준 cairo·ffmpeg·mactex 설치 안내).
- 영상 뷰어에서 메모를 남기고 그 피드백을 Claude Code에 붙여넣어 다듬는 방식이다.

## 읽지 못한 것

- **저장소 5개는 읽지 못했다.** mattypark/Motion-Graphics, openai/skills, artemnovitckii/animation-skills, kelvinkn17/skills는 열어 보지 않았다. imMamdouhaboam/motion-graphics-skills는 이 세션에서 접근이 안 됐다("찾을 수 없거나 권한 없음"). 위 표의 해당 줄은 글에 적힌 한 줄뿐이다.
- **첨부 영상**: 첫 화면 한 장만 읽었다(내용은 읽지 못함). 첫 화면은 "Astra 6.3 · motion studio" 화면 1/8 장으로, Motion 분야 emil skills에 "65.1K ★"와 `npx skills add emilkowalski/skills` 명령이 적혀 있다. 별 수와 "Astra 6.3"은 영상 속 문구라서 확인하지 않았다. 영상 호스트(`fbcdn`)는 이 환경에서 막혀 있다.
