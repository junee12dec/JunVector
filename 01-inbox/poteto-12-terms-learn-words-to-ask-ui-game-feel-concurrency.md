---
title: "새로운 단어를 배워라 — 상상할 수 있는 것만 요구할 수 있다 (@poteto의 용어 12개)"
date: 2026-12-03
tags: [design/ui, design/resources, dev/architecture]
description: "UI·게임 필·동시성에서 AI에게 정확히 요구하기 위해 알아 둘 용어 12개의 목록. 원 트윗은 코요테 타임부터 공허하게 참인 명제까지 이름만 나열하고, 뜻 설명은 이 노트에서 따로 붙였다."
source: "https://www.threads.com/share/BAjm405L76"
---

# 새로운 단어를 배워라. 상상할 수 있는 것만 요구할 수 있다

출처: [Threads @appcast, 2026-12-03](https://www.threads.com/@appcast/post/DgdqL3HEngA) — 글은 한 줄("스페이스X 포테토 누님의 팁")과 X(트위터) 캡처 이미지 한 장이다. 캡처는 @poteto(lauren)의 트윗이고, 한국어 번역판이다. 영어 원문은 첫 줄 "learn new words. you can only ask for what you can imagine"이다.

> **읽은 범위**: 캡처 이미지를 전부 읽었다. 스크립트가 본문을 찾지 못해(글이 이미지뿐) 브라우저로 직접 열어 이미지를 받았다. 트윗 원본 링크와 댓글, 용어 설명은 없다. 아래 "뜻" 칸은 트윗에 없고 **내가 일반 지식으로 덧붙인 것**이다.

## 용어 12개 (트윗 순서)

| # | 번역 | 영어 | 뜻 (덧붙인 설명) |
|---|------|------|------------------|
| 1 | 코요테 타임 | coyote time | 플랫폼 끝에서 떨어진 직후에도 잠깐 점프를 허용해 주는 게임 조작 유예 시간 |
| 2 | 히트스톱 | hitstop | 타격 순간 화면·캐릭터를 아주 잠깐 멈춰 타격감을 키우는 연출 |
| 3 | 임팩트 프레임 | impact frame | 타격 순간에 한두 프레임만 끼우는 강조 컷 |
| 4 | 체감 지연 시간 | perceived latency | 실제 처리 시간이 아니라 사용자가 느끼는 기다림 |
| 5 | 낙관적 UI | optimistic UI | 서버 응답을 기다리지 않고 성공했다고 가정해 먼저 화면을 바꾸는 방식 |
| 6 | 우아한 성능 저하 | graceful degradation | 일부 기능이 실패해도 전체가 멈추지 않고 줄어든 기능으로 동작 |
| 7 | 점진적 정보 공개 | progressive disclosure | 필요할 때 단계적으로 정보·옵션을 보여 주는 설계 |
| 8 | 정보 단서 | information scent | 링크·라벨이 목적지에 대해 주는 힌트. 사용자가 길을 찾는 근거 |
| 9 | 활성성 | liveness | 시스템이 결국 무언가 좋은 일을 한다는 성질(멈추지 않음) |
| 10 | 교착 상태 부재 | deadlock freedom | 서로 기다리며 영원히 멈추는 상태가 없다는 성질 |
| 11 | 선형 가능성 | linearizability (*) | 동시 연산이 하나의 순서로 실행된 것처럼 보이는 일관성 모델 |
| 12 | 공허하게 참인 명제 | vacuous truth (*) | 조건을 만족하는 대상이 없어서 자동으로 참이 되는 명제 |

(*) 로그인 창에 가린 일부 화면에서 영어는 "lin…", "va…"까지만 보였고, 11·12의 영어 철자는 한국어 번역을 보고 추정한 것이다.

## 메모

- 묶음의 성격: 1~3은 게임 필, 4~8은 UI·UX, 9~12는 분산·동시성과 형식 검증 용어다. 분야를 가로질러 "AI에게 정확히 요구할 어휘"를 늘리라는 취지로 읽힌다.
- 이 볼트의 연결: 어휘가 요구의 상한을 정한다는 점은 [[designinwords-ui-design-terms-97-ai-prompt]]와 같은 주제다. 9~12는 [[ontology-neurosymbolic-guardrails-ai-agent-reliability-berkeley-talk]]의 제약·검증 어휘와 이어진다.
