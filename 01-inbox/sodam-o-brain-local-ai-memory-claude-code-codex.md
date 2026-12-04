---
title: "SoDam O-Brain — Claude Code·Codex 대화에서 결정을 자동 저장하는 완전 로컬 기억 도구"
date: 2026-12-03
tags: [ai/agent, ai/claude-code, ai/mcp, dev/open-source]
description: "대화 끝에 확정된 결정·선호를 내 PC의 SQLite에 저장하고 다음 세션에 다시 불러주는 로컬 메모리 플러그인. Claude Code용과 Codex용 저장소가 따로 있고, 지식 그래프 대시보드와 MCP 도구 7개를 제공한다."
source: "https://www.threads.com/share/_o6k54cYi"
---

# SoDam O-Brain (소담 오브레인)

출처: [Threads @sodam_ai, 2026-12-03](https://www.threads.com/@sodam_ai/post/DgeZWpYEcyV). 글은 링크 두 개뿐이고 설명은 없다. 아래 내용은 두 저장소의 README와 코드 구성을 읽은 것이다.

| 대상 | 저장소 | 마지막 커밋 |
|------|--------|-------------|
| Claude Code용 | [sodam-ai/SoDam_O-Brain](https://github.com/sodam-ai/SoDam_O-Brain) | 2026-11-03 |
| Codex용 | [sodam-ai/SoDam_O-Brain-Codex](https://github.com/sodam-ai/SoDam_O-Brain-Codex) | 2026-09-23 |

> **읽은 범위**: 두 저장소를 얕게 내려받아 README, 훅 설정, 파일 구성을 읽었다. 코드를 실행해 보지는 않았고, 별 수는 확인하지 못했다. 성능·보안 항목은 모두 README의 자기 설명이다.

## 하는 일

AI는 대화가 끝나면 잊는다. O-Brain은 그 옆에 두는 자동 메모장이다. 사용자가 "하기로 정했다", "반드시" 같은 확정 신호를 쓴 문장을 규칙으로 골라 저장하고, 다음 세션 시작 때 관련 기억을 소량 다시 넣어 준다. 질문·잡담·AI 답변은 저장하지 않는다.

- **훅 두 개**: 세션 시작 시 기억 주입(`SessionStart`), 세션 종료 시 추출·저장(Claude Code판은 `SessionEnd`, Codex판은 `Stop`)
- **MCP 도구 7개**: `save_memory`, `search_memory`, `get_memory`, `get_related`, `get_timeline`, `add_relation`, `list_categories`
- **슬래시 명령(Claude Code 플러그인)**: `/o-brain:status`, `selftest`, `remember`, `link`, `backup`, `open`
- **검색**: SQLite FTS5 키워드 + 로컬 임베딩(384차원, all-MiniLM-L6-v2) 하이브리드. 사람이 확인한 기억이 자동 추출 노이즈보다 위로 오도록 순위를 매긴다
- **대시보드**: `http://127.0.0.1:7740`. 2D/3D 지식 그래프, 최단경로, 타임라인(날짜 기준 시간여행), 중복 정리, 관계 제안 큐
- **신뢰도 감쇠**: AI가 추출한 기억은 30일 반감기로 신뢰도가 줄어든다
- **데이터 관리**: 자동 백업, 내보내기 6종(JSON·JSONL·CSV·마크다운·텍스트·HTML), 가져오기(미리보기 → 백업 → 30분 안 되돌리기)

## 설치 요약 (Claude Code판)

1. 저장소를 받고 `app` 폴더에서 `npm install`, `npm start`
2. 첫 실행 때 임베딩 모델(약 90MB) 자동 다운로드
3. 플러그인으로 쓰려면 `npm run plugin:pin`으로 위치를 등록한 뒤 `/plugin marketplace add <경로>\plugin`, `/plugin install o-brain@o-brain-local`
4. 또는 MCP 서버(`app/src/mcp-server.mjs`)를 `settings.json`에 절대 경로로 등록

요구 사항: Windows 10/11, Node.js 26.7.x, 저장 공간 500MB 이상, RAM 4GB 이상. README는 Windows를 기준으로 쓰여 있고, Codex판은 macOS/Linux 흐름이 "미확인"이라고 밝힌다.

## 보안·개인정보 (README 기준)

- 서버는 `127.0.0.1`에만 바인딩하고, 실행마다 로컬 API 토큰을 만들며, 허용 주소가 아니면 거절한다(DNS 리바인딩 방어)
- 저장 전에 API 키·비밀번호를 가린다(`[REDACTED]`). 다만 모든 비밀번호를 막지는 못한다고 README가 직접 밝힌다
- 외부 클라우드 통신이 없고 임베딩도 로컬 실행. 설치·의존성·최초 모델 다운로드에만 네트워크가 필요하다
- **한계로 적힌 것**: AI가 `save_memory`로 저장한 기억은 신뢰도 0.8로 다음 대화에 자동 주입된다. 대화 중 AI가 속아 이상한 문장을 저장하면 이후 대화에도 보일 수 있다. 가져온 파일의 기억은 "검토 필요"로 들어와 자동 주입에서만 빠진다

## 라이선스

Apache-2.0 (© SoDam AI Studio, 2026). 상업적 사용 가능. 설치되는 외부 패키지 213개 중 GPL·AGPL은 없다고 README에 적혀 있으나, Windows용 이미지 도구(sharp) 바이너리에 LGPL·MPL 구성요소가 있어 `node_modules`를 묶어 재배포·납품하기 전에는 확인을 권한다.

## 메모

- 이 볼트의 관심사와 닿는 지점: 에이전트 메모리(결정을 파일이 아닌 DB에 쌓는 방식), 신뢰도·근거를 기억에 붙이는 설계, "AI가 저장한 기억이 이후 지시처럼 작용할 수 있다"는 점을 한계로 명시한 것
- 사내 환경에서 쓰려면 대화에 코드·접속 정보가 섞여 기억 DB에 남을 수 있어, 먼저 보안 정책 확인이 필요하다
