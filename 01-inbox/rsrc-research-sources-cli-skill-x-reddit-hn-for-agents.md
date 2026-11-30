---
title: "rsrc (research-sources) — API 키 없이 AI 에이전트가 X·Reddit·Hacker News·YouTube 등 웹 검색이 놓치는 7개 사이트를 읽게 하는 CLI + 스킬 (MIT)"
date: 2026-11-30
tags: [ai/skill, dev/cli, dev/open-source]
description: "공개 서비스나 내 브라우저 로그인 세션을 이용해 X·Reddit·Hacker News·YouTube·LinkedIn·Instagram·App Store를 읽고, 항목마다 JSON을 출력하는 읽기 전용 CLI. 비공식 경로라 X·Reddit 검색은 내 계정이 쓰이며 정책 변경과 계정 제한 위험이 있다."
source: "https://www.threads.com/@choi.openai/post/DgWOlZKAHYd"
---

# rsrc — 웹 검색이 놓치는 사이트를 에이전트가 읽게 한다

- 저장소: https://github.com/SamuelZ12/research-sources (MIT, 저장 시점 약 545⭐, 2026-11-29에도 갱신됨). 명령 이름은 `rsrc`.
- 소개 글: @choi.openai (Threads, 2026-11-30). 작성자는 Samuel Zhang이 공개한 무료 오픈소스 도구라고 소개했고, GitHub 링크는 댓글에 있다.
- 첨부는 영상이다. 첫 화면만 읽을 수 있었고 Claude Code 터미널에서 "what are people saying about"까지 입력한 장면이다. 영상 내용은 읽지 못했다.

## 글의 주장과 README 확인

| 글 | README |
|---|---|
| 공식 API 키 없이 쓴다 | 맞다. "No API keys". 다만 X 검색과 Reddit 검색만 내 세션이 필요하다 |
| X·Reddit 등 7개 사이트 | 맞다. X, Reddit, Hacker News, YouTube, LinkedIn, Instagram, App Store |
| CLI + Agent Skill | 맞다. `uv tool install research-sources` 후 `npx skills add SamuelZ12/research-sources`. Claude Code·Codex 플러그인으로도 설치 가능 |
| 비공식 접근이라 정책 변경·계정 정지 주의 | README도 같은 경고. 내 계정을 쓰는 경로(X 검색·타임라인, Reddit 검색·실시간 스레드)에서만 계정 위험이 있고 X·Reddit·LinkedIn은 약관상 자동 접근을 제한한다고 밝힌다 |

## 사이트별 데이터 출처 (README)

| 사이트 | 명령 | 데이터 출처 | 내 계정 사용 |
|---|---|---|---|
| X | read, thread, replies, timeline, search | 게시물·스레드·답글은 FxTwitter(X 게시물을 JSON으로 주는 공개 서비스). 검색·타임라인은 X 자체 | 검색·타임라인만 사용 |
| Reddit | read, search | 검색·실시간 스레드는 Ego Lite의 백그라운드 탭. Ego Lite 없이 `read`는 공개 아카이브 Arctic Shift | Ego Lite로 로그인했을 때만 |
| Hacker News | search, read | 공개 Algolia HN API | 아니오 |
| YouTube | search, read(상세와 자막) | 내 컴퓨터의 `yt-dlp` (`read`에는 `deno`도 필요) | 아니오 |
| LinkedIn | read, profile | 공개 게시물·프로필 페이지 한 번 요청 | 아니오 |
| Instagram | read | 공개 메타데이터 + FastDL, Ego Lite 필요 | 인스타 계정은 안 씀 |
| App Store | search, read | Apple 공개 스토어프런트와 리뷰 피드 | 아니오 |

## 사용법

```sh
uv tool install research-sources     # Python 3.11+, uv 필요
rsrc check hn appstore               # 소스별 동작 확인
rsrc x read https://x.com/karpathy/status/1886192184808149383
rsrc hn search "vibe coding"
rsrc youtube read https://youtu.be/7xTGNNLPyMI
```

- 명령마다 **JSON 객체 하나**(본문·작성자·날짜·반응 수)를 출력한다. 종료 코드: 0 결과 있음, 66 결과 없음, 2 인자·설정 오류, 1 런타임 실패.
- 로그인 벽, CAPTCHA, 엉뚱한 게시물은 결과가 아니라 **오류**로 돌려준다고 한다. README는 6개 소스에서 테스트 264회 중 거짓 성공이 없었다고 밝혔다 (자체 측정, 직접 확인하지 않음).
- 스킬(`SKILL.md`)이 "어떤 질문에 어떤 명령을 쓰고 오류가 나면 어떻게 하는지"를 에이전트에게 알려 준다.

## 한계 (README)

- **읽기 전용**: 글쓰기·좋아요·팔로우 없음.
- **검색이 아니다**: 순위·병합·캐시 없이 각 사이트 결과를 그 사이트 순서로 매번 새로 가져온다. 웹 검색과 같이 쓰는 도구다.
- GitHub는 `gh`를 쓰라고 안내한다.
- **초기 소프트웨어**: 메인테이너 한 명, 실제 사이트 테스트는 macOS에서만 했다.
- 비교: 완성된 브리핑이 필요하면 last30days, 중국 플랫폼이 필요하면 Agent-Reach를 권한다. 자체 비교 측정으로는 X·Reddit에서 Agent-Reach보다 2~12배 빠르다고 주장한다.

## 이 볼트와 이어지는 점 (내 판단)

- `/scout`는 지금 Threads와 논문에서 최근 글을 걸러 추천한다. rsrc의 Hacker News·Reddit·X 읽기는 소스를 넓히는 후보다. 다만 이 세션 같은 클라우드 환경은 네트워크 허용 호스트가 제한돼 있어 해당 호스트를 허용해야 하고, X·Reddit 경로는 계정 위험이 있어 맞는지는 따로 판단해야 한다. 직접 시험하지 않았다.

## 참고

- README(2026-11-30 기준)만 읽었다. 설치해서 돌려 보거나 성능·정확도 수치를 확인하지는 않았다.
