---
title: "콘텐츠 자동화 하네스 — Codex × Aside × Figma로 조사부터 카드뉴스 제작·검수까지 (contents-harness-codex)"
date: 2026-12-05
tags: [ai/agent, ai/skill, productivity/automation, productivity/content]
description: "AGENTS.md·brand.md·content-design.md 3개 기준 문서와 스킬 2개로 인스타 경쟁사 조사 → 기획 승인 → 프리뷰 승인 → Figma·PNG 전달까지 자동화한 Codex 하네스. 승인 digest 기록과 단계별 검사 스크립트가 핵심이다."
source: "https://www.threads.com/share/EIOnAHmM_"
---

# contents-harness-codex (Highstand)

출처: [Threads @figma_tutor, 2026-10-16](https://www.threads.com/@figma_tutor/post/DejmiJ3k3a8). 작성자 소개: 카드뉴스를 만들 때마다 리서치·기획·디자인을 따로 요청하는 게 귀찮아서 Codex × Aside × Figma 파이프라인으로 정리했다. 링크는 YouTube 영상, Figma 커뮤니티 수업자료, GitHub 하네스 폴더([Highstand/contents-harness-codex](https://github.com/Highstand/contents-harness-codex)).

> **읽은 범위**: Threads 본문과 댓글, 저장소(얕게 내려받음, 마지막 커밋 2026-09-30)의 README·AGENTS.md·`ig-content-maker` 스킬·산출물 계약·검사 스크립트의 구성을 읽었다. 영상은 oEmbed 메타데이터(제목 "저는 이제 콘텐츠 기획 직접 안 해요 (Codex + Aside + Figma 자동화)", 채널 피튜브)만 확인했고 내용은 읽지 못했다. Figma 수업자료와 `ig-competitor-scout` 스킬 본문은 읽지 않았다. 하네스를 실행해 보지는 않았다. **Aside**가 무엇인지는 저장소 설명만 보고 판단했고(브라우저 화면·DOM을 에이전트가 직접 조사하는 도구로 쓰임) 제품 정보는 확인하지 못했다.

## 작성자가 말한 파이프라인 6단계

1. Aside로 경쟁사 콘텐츠 조사·분석
2. `AGENTS.md`로 AI 작업 규칙 설정
3. `brand.md`로 브랜드 가이드 정의
4. `content-design.md`로 디자인 기준 정리
5. 스킬로 리서치부터 기획·제작까지 자동화
6. HTML → Figma로 가져와 최종 검수

한 번 구축하면 "○○ 주제로 카드뉴스 만들어줘" 한마디로 리서치부터 디자인까지 진행된다.

## 저장소 구조 (확인한 것)

- 기준 문서: `AGENTS.md`(작업 지침), `brand.md`(브랜드), `content-design.md`(디자인), `assets/reference/`(로고·장식 SVG와 매니페스트)
- 스킬 2개(`.agents/skills/`): `ig-competitor-scout`(조사, research.md·research.pptx), `ig-content-maker`(기획·제작)
- 검사: `scripts/validate_run.py`(Python 표준 라이브러리만, 단계별 검사), `scripts/contract.md`(산출물 계약), 단위 테스트
- 실행 기록: `runs/<실행ID>/`에 조사 근거, 기획, 프리뷰, 최종 PNG·캡션·ZIP, 검사 기록을 보관. 예시 실행은 2026-09-30의 러닝 커뮤니티("런메이트", 가상 브랜드) 주제

## 설계에서 눈에 띄는 점 (AGENTS.md·스킬·계약 기준)

- **기준을 한 곳에만 둔다**: 브랜드 사실·디자인 값을 AGENTS.md나 스킬에 복제하지 않고 두 기준 문서를 읽게 한다
- **사실의 등급 구분**: 확인값·관찰·추정·미확인을 구분하고, 모르는 브랜드 사실은 채우지 않는다. brand.md도 "확정 / 원본 표현 / 운영 제안"을 나눠 쓴다
- **승인 게이트 2개**: 기획(plan.md) 승인 전에는 신규 사진을 만들지 않고, 프리뷰(HTML) 승인 전에는 Figma에 쓰지 않는다. 승인 대상의 **digest, 사용자 답변 원문, 시각을 state.json에 기록**한다. 자동 검사 통과나 침묵을 승인으로 기록하지 않는다
- **변경 시 재승인**: 의미·문구·사진·구성이 바뀌면 해당 승인과 후속 승인을 다시 받는다. 경로만 바뀌면 내용 동일성을 검사해 기존 승인을 보존한다
- **실패의 되돌아가는 곳을 정해 둔다**: 근거 부족은 조사, 문구 문제는 기획, 사진·배치는 프리뷰, 변환·PNG는 제작 단계로. 도구 접근 실패는 `blocked`, 미실행은 `not_run`으로 기록하고 성공으로 대체하지 않는다
- **재개 가능**: "이어서 진행해줘"는 state.json과 실제 산출물을 대조해 마지막 유효 단계부터 다시 시작한다
- **검사의 한계를 명시**: 자동 검사는 파일·규격·순서·문구·출처 필드·승인 버전의 일치만 본다. 사실의 진위, 사진 재사용, 가독성·완성도는 보장하지 않고 `review.md`에 사람이 판단할 항목을 남긴다
- **실행 범위 제한**: 게시·예약·좋아요·댓글·팔로우·메시지는 실행하지 않고, 하네스 수정·검사 요청은 콘텐츠 제작 요청으로 보지 않는다
- 에이전트는 따로 만들지 않고 현재 Codex가 스킬 2개를 순서대로 쓴다

## 주의

- `runs/`에 경쟁사 인스타 게시물의 캡처 이미지와 문구가 증거로 들어 있다. 저장소 README도 조사 출처 확인용이며 권리는 원 게시물에 있다고 밝힌다. 가져다 쓸 때는 저작권·개인정보를 따로 판단해야 한다
- 브랜드와 계정은 모두 예시용 가상 브랜드 기준이다

## 이 볼트와의 연결

- 승인 digest 기록, 단계별 검사, `blocked`/`not_run` 구분, 재개는 madi가 쓰는 draft/approved/stale·근거 추적과 같은 문제를 푼 사례다. [[agent-harness-architecture-report-madi-upgrade]]의 업그레이드 후보(중간 상태 파일, Plan/Build 규칙 명시)와 직접 겹친다
- 기준 문서를 한 곳에 두고 스킬은 참조만 하게 하는 구조는 [[um-ui-catalog-concept]]의 "규칙은 한 곳에만" 층과 같다
- 같은 작성자의 다른 글: [[lucian-uxui-prompt-480-ui-elements-copy-paste-agent-skill]]
