---
title: "Pinterest MCP — 에이전트가 핀터레스트를 검색·열람하고 원본까지 받는 MCP 서버 (로그인·API 키 없음)"
date: 2026-12-23
tags: [ai/mcp, design/resources]
description: "Claude Code·Codex·Cursor 같은 MCP 클라이언트가 Pinterest를 직접 검색하고 썸네일을 보고, 비슷한 핀·보드를 따라가며 원본 이미지와 MP4를 저장하게 해 주는 MIT 오픈소스. 레퍼런스 수집을 말로 시키는 용도다."
source: "https://www.threads.com/share/GqopJXp6f"
---

# Pinterest MCP

@do.aiworks의 Threads 글(2026-12-23)이 소개한 저장소 [sunkimk/pinterest-mcp](https://github.com/sunkimk/pinterest-mcp)다. 글의 요지: 로그인·API 키·브라우저 없이 에이전트가 Pinterest를 검색하고 이미지를 보고 비슷한 핀과 보드를 따라가며 원본·MP4를 내려받는다. 다운로드는 레퍼런스용으로만 쓰라고 당부한다. 첨부 카드뉴스 4장(한글 2 + 영어 2)은 같은 내용이다.

## 읽은 것 (저장소 README·CHANGELOG, 카드뉴스 4장)

- **방식**: Pinterest 웹이 쓰는 JSON 엔드포인트를 직접 호출한다(공식 API 아님). 20핀에 2~3초, Chrome을 띄우지 않는다. 익명 세션을 유지하고 피드가 "가짜로 끝나는" 경우 재시도한다.
- **모델이 본다**: `previews: N`을 주면 앞 N개 결과의 썸네일을 이미지로 돌려줘 스타일·구도·색을 판단한다.
- **메타데이터**: 제목·설명·원본 URL·크기(작은 핀은 `low_res`), 대표 색, 출처 사이트, 보드, 제작자, 날짜. 광고는 걸러낸다.
- **영상**: `media: "video"`로 영상 핀만 골라 MP4 `video_url`을 받는다(모션·인터랙션 레퍼런스용).
- **다운로드**: 원본 이미지(실패 시 736px 대체)와 MP4, `*.pinimg.com`에서만 받는다.

| 도구 | 하는 일 |
|------|---------|
| `pinterest_search` | 키워드 검색(모든 언어), 페이지 넘김, 썸네일 옵션 |
| `pinterest_get_pin` | 핀 하나의 상세(핀 URL·pin.it·숫자 id) |
| `pinterest_related_pins` | "비슷한 핀" |
| `pinterest_board_pins` | 공개 보드의 핀 |
| `pinterest_preview_images` | 이미지 URL을 모델이 볼 썸네일로 |
| `pinterest_download` | 원본 이미지·MP4를 디스크에 저장 |

- **설치**: Node 20.18 이상. Claude Code는 `claude mcp add pinterest --scope user -- npx -y @sunkimkk/pinterest-mcp`, Codex는 `~/.codex/config.toml`, Claude Desktop은 릴리스의 `.mcpb`를 더블클릭. 다운로드 폴더는 `MCP_PINTEREST_DOWNLOAD_DIR`(기본 `~/Downloads/pinterest-mcp`)로 바꾼다.
- **예시 프롬프트**: "다크한 대시보드 UI 20개를 찾고 앞의 8개를 직접 보고 색이 가장 절제된 3개를 골라 다운로드해줘". 영어 키워드가 결과가 훨씬 많고 `ui`·`dribbble`·`moodboard` 같은 단어로 스타일을 좁히라고 한다.
- **라이선스·버전**: MIT. 최신 변경 기록은 1.2.0(2026-10-21).
- **주의(README 자체 설명)**: 공식 API가 아니라 웹 엔드포인트라 Pinterest가 개편하면 깨질 수 있다. 로그아웃 상태 검색 결과의 일부 id는 `get_pin`이 못 풀 수 있어 실제 핀 링크가 필요하다. Pinterest와 무관한 비공식 도구이고 이용약관·저작권을 지켜야 하며 받은 이미지는 참고용이다.

## 읽지 못한 것

- 소스 코드(`src/`)와 테스트는 열어 보지 않았다. 위 동작은 README 설명이며 직접 실행해 확인하지 않았다.
- 이 환경에서 pinterest.com 접근 여부를 시험하지 않았다.
