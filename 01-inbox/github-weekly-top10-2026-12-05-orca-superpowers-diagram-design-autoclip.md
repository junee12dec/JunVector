---
title: "이번 주 깃허브 TOP10 (2026-12-05 주간) — 1위 Orca, 2위 superpowers, 3위 diagram-design + 신인 forma"
date: 2026-12-08
tags: [dev/open-source, ai/agent, ai/claude-code]
description: "AI씬이 GitHub 주간 트렌딩(12/5)에서 고른 10곳과 신인 1곳 카드뉴스. 1위 Orca(14,211별)는 쓰던 Claude Code·Codex로 Slack 등에서 시킨 작업을 돌리는 오픈소스 앱이며, README로 기능과 MIT 라이선스를 확인했다."
source: "https://www.threads.com/share/BAcLCmgOoH"
---

# 이번 주 깃허브 TOP10 (2026-12-05 주간)

출처: [Threads @aiscene.kr(AI씬), 2026-12-07](https://www.threads.com/@aiscene.kr/post/DgpRejzkbXk). 카드는 "GitHub 주간 트렌딩(12/5) · 각 README"를 근거로 한다. 별 수는 **이번 주에 받은 별**이고, 신인은 11월 28일 이후 생긴 저장소 중 총 별 1위다.

> **읽은 범위**: Threads 본문과 카드 14장을 모두 읽었다. 영상으로 표시된 12장은 첫 화면 한 장씩만 읽었다. 1위 Orca는 저장소를 얕게 클론(2026-12-07 커밋 `6de45704`)해 README 위주로 읽었다. **나머지 9곳과 신인 forma는 카드의 한 줄 소개만 옮겼고 저장소를 열어 보지 않았다.** 별 수와 순위는 카드 값이며 GitHub에서 다시 확인하지 않았다. 카드는 글 본문에서 "4위는 클라우드 분석을 고르면 자료가 외부로 간다"고 경고하는데, 4위 오토클립의 해당 설정은 확인하지 못했다.

## 순위표 (카드 기준)

| 순위 | 이름 | 저장소 | 주간 별 | 카드 소개 |
|------|------|--------|--------:|-----------|
| 1 | Orca | stablyai/orca | 14,211 | 쓰던 클로드 구독으로 AI 봇 여럿을 돌린다. 슬랙에서 시키면 시험까지 마친 결과를 가져온다. 두 번째 소개 |
| 2 | Superpowers | obra/superpowers | 6,175 | 코딩 AI가 묻고 계획하고 서로 검사한다. 질문→설계→계획→검사, 스킬 15개. 다시 TOP10 |
| 3 | Diagram Design | cathrynlavery/diagram-design | 4,880 | "구조도 그려 줘" 한마디로 도표 54가지를 HTML 하나로 |
| 4 | AutoClip | zhouxiaoka/autoclip | 4,676 | 긴 영상에서 좋은 장면을 골라 세로로 자르고 자막까지 붙인다. 자르기는 내 컴퓨터에서 |
| 5 | last30days-skill | mvanhorn/last30days-skill | 4,550 | SNS 15곳의 최근 30일 글을 반응 순으로 정리. 2주 전에 이어 또 5위 |
| 6 | CLI-Anything | HKUDS/CLI-Anything | 4,236 | 블렌더·OBS 등 프로그램 62여 개를 AI가 명령어로 다루게 바꿔 준다 |
| 7 | awesome-design-md | VoltAgent/awesome-design-md | 3,289 | 스트라이프·리니어 등 130여 곳의 디자인 규칙을 글 파일로 |
| 8 | AFFiNE | toeverything/AFFiNE | 3,257 | 문서·표·메모를 한 캔버스에, 자료는 내 컴퓨터에 먼저 저장하는 노션 대체 |
| 9 | stitch-skills | google-labs-code/stitch-skills | 2,963 | 구글 Stitch 디자인→코드. Stitch API 키가 필요 |
| 10 | Cursor Plugins | cursor/plugins | 1,667 | 지메일·드라이브·깃허브를 Cursor의 AI에 잇는 공식 모음 |
| 신인 | forma | wrong-nebula/forma | 총 8,255 | 953MB 블렌더 대신 1.7MB 3D 엔진. 짧은 명령 줄로 AI가 3D 모양을 만들고 파일로 뽑는다. 12월 2일 생성, 사흘 만에 총 8,255별 |

카드의 주의: "쓰기 전에 각 저장소의 라이선스와 안내를 확인하세요."

## 1위 Orca — README로 확인한 것

- 한 줄 소개: "Bots inside your agent IDE." 오픈소스, **MIT 라이선스**(저작권 Lovecast Inc.), macOS·Windows·Linux 데스크톱과 iOS·Android 모바일 앱
- "Bring your own everything": 본인의 Claude Code나 Codex, 로컬·원격 머신, 도구를 그대로 쓴다. 지원 에이전트에 Claude Code, Codex, OpenClaude 등이 있다(목록 전체는 읽지 않음)
- 기능(README 섹션): **Orca Bots**(Slack·Linear·GitHub에서 버그 수정을 시키면 시험까지 마친 풀 리퀘스트로 돌아옴, 본인의 Claude Code·Codex에서 실행), Chat 또는 Terminal 전환, **에이전트 오케스트레이션**(큰 작업을 쪼개 워커 에이전트를 각자의 워크스페이스에서 실행), Run Anywhere(원격 서버·SSH·워크트리별 클라우드 VM), 모바일 앱, AI 결과 리뷰, Git 통합, 병렬 워크트리, Design Mode, GitHub·Linear 연동, Orca CLI, 플러그인
- 설치: macOS는 `brew install --cask stablyai/orca/orca`
- 익명 사용 통계를 수집하며 끄는 방법이 문서에 있다고 README가 안내한다(수집 항목은 읽지 않음)
- 카드의 "쓰던 클로드 구독으로"는 README의 "Bring your own Claude Code"와 맞다. 구독·요금이 어떻게 적용되는지는 확인하지 않았다

## 읽는 법

- 이 글은 순위 소개 카드라 설명이 한 줄씩이다. 동작이나 품질은 각 저장소에서 확인해야 한다
- 이미 볼트에 노트가 있는 항목: Superpowers, Diagram Design, CLI-Anything, awesome-design-md, stitch-skills. 노트 없는 항목: Orca, AutoClip, AFFiNE(다른 노트에 이름만 언급), Cursor Plugins, forma

## 이 볼트와의 연결

- [[10-github-repos-for-claude-code]] — Superpowers 소개
- [[diagram-design-editorial-brand-color-skill]] — Diagram Design 노트
- [[cli-anything-software-to-agent-cli-converter]] — CLI-Anything 노트
- [[design-md-ai-design-system]] — DESIGN.md 규칙 (madi의 DESIGN.md가 이 계열)
- [[google-stitch-skills-16-design-to-react-remotion]] — stitch-skills 노트
