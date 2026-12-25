---
title: "Cinetic v3 — 코딩 에이전트가 브리프로 모션 그래픽 영상과 수정 가능한 소스코드를 만드는 MIT 스킬 (Leonxlnx)"
date: 2026-12-18
tags: [ai/skill, ai/video, design/motion, dev/open-source]
description: "Claude Code·Codex에 브리프를 주면 대본·애니메이션·음악 맞춤·내보내기 점검까지 도와 영상과 편집 가능한 소스를 만들어 주는 오픈소스 스킬. 색이나 글자를 바꿀 때 영상을 처음부터 다시 만들지 않고 코드 한 값만 고치면 된다."
source: "https://www.threads.com/share/CSMZcsaEuR"
---

# Cinetic v3 — 모션 디자인 스킬

@ahnafudean의 Threads 글(인도네시아어, 2026-12-17)을 한국어로 옮겼다. Leon Lin(GitHub: Leonxlnx)이 2026-12-16에 Cinetic v3를 냈다는 소개다. 저장소(Leonxlnx/cinetic) README·CHANGELOG는 직접 읽어 확인했다.

## 글이 말한 것

- Claude Code와 Codex로 웹사이트뿐 아니라 모션 그래픽도 만들 수 있다. 오픈소스 스킬이 코딩 에이전트에게 브리프를 영상과 **수정 가능한 소스코드**로 바꾸게 돕는다.
- 색이나 글자가 안 맞아도 영상 전체를 다시 만들 필요가 없다. 데모 46초에서 코드의 값 하나를 바꾸자 잉크 색이 코발트 블루에서 코랄로 바뀐다.
- 스튜디오는 장면 구성, 애니메이션과 오디오 맞추기, 내보내기 결과 점검도 돕는다.
- 새 text-to-video 모델도, 클릭 한 번짜리 영상 편집기 대체재도 아니다. MIT 라이선스 스킬이고 개발자가 고른 렌더러를 지원하며, 로컬 도구는 Python 3.10+와 FFmpeg가 필요하다. 데모 영상 속 UI 예시는 설명용이라 모든 기능의 증거가 아니다.
- 작성자의 의견: 설명 영상·제품 출시 영상에서는 "멋진 영상"보다 "고칠 수 있는 소스코드"가 가치다. 수정이 여러 번이면 코드 기반 애니메이션과 타임라인 편집기 중 무엇을 고르겠느냐고 묻는다.

## 저장소에서 확인한 것

- **정체**: 코딩 에이전트용 모션 디자인 스킬. 출시·기능 데모·제품 업데이트·설명용 브리프를 주면 대본 → 아트워크 애니메이션 → 음악에 맞춘 컷 → 내보내기 점검까지 돕는다. 기본 포맷은 1920×1080, 60fps.
- **설치**: `npx skills add Leonxlnx/cinetic --skill cinetic-studio`. Codex는 `codex plugin marketplace add Leonxlnx/cinetic` → `codex plugin add cinetic@cinetic`, Claude Code는 `/plugin marketplace add Leonxlnx/cinetic` → `/plugin install cinetic@cinetic`. 플러그인에는 Studio와 Cinetic 2의 Remotion 키트가 같이 들어 있다. 에이전트에게는 `$cinetic-studio`를 쓰라고 말한다.
- **로컬 렌더링**: Python 3.10+, FFmpeg(libx264·ffprobe). 전체 도구는 `pip install numpy scipy skia-python uharfbuzz opencv-python-headless`.
- **v3가 주는 것**: 합성 효과 8종(윤곽선으로 전환 구동, 픽셀 격자로 두 샷 맞추기, 모양 사이로 잉크 옮기기, 컷 너머로 빛 넘기기 등), 움직이는 글자(기준선·외곽선·간격 측정), 소리와 화면의 결합(두 곡을 같은 음량으로 비교, 녹음의 어택으로 화면을 움직이기), 대본 리허설·속도 점검(`tempo.py`)·나란히 재생·내보내기 점검 도구.
- **예제**: `examples/jump`(46초의 `ink = "Cobalt"` → `"Coral"`), `examples/launch`(편집 지도), `examples/loop`(4초 반복).
- **브리프 예**: "번역기의 20초 기능 영상, 친구에게 쓸 때와 새 고객에게 쓸 때 같은 초대문이 어떻게 달라지는지", "일식이 매달 안 보이는 이유를 소리 없이도 이해되게". 참고 영상이 있으면 어느 순간을 연구할지 알려 주면 로컬 파일의 타이밍·움직임을 비교하되 아트워크는 새로 만든다.
- **라이선스**: MIT. 단 효과음 카탈로그는 녹음마다 따로 약관이 있고, 출시 영상과 서드파티 자산은 별도다.
- 테스트는 `python evals/studio.py`.

## 읽지 못한 것

- **첨부 영상**: 첫 화면 한 장(검은 배경의 오렌지~핑크 재생 모양 로고)만 읽었다. 영상 내용은 읽지 못했다(호스트 `fbcdn` 막힘).
- 저장소의 `SKILL.md`와 참고 문서(launch·effects·tools 등)는 열지 않았다. 스킬이 실제로 만드는 영상 품질은 확인하지 못했다.
- 글의 "2026-12-16 22:27 WIB 출시"는 글 쪽 정보이고, CHANGELOG는 3.0.0 항목만 확인했다.

## 메모

- 같은 작성자가 만든 Taste Skill(Leonxlnx/taste-skill)이 볼트에 이미 있다.
