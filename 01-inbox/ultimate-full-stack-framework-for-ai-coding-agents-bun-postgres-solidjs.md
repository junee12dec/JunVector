---
title: "Ultimate — AI 코딩 에이전트가 코드를 쓰는 앱을 위한 풀스택 프레임워크 (Bun·Postgres·SolidJS, MIT)"
date: 2026-12-29
tags: [dev/backend, dev/architecture, ai/agent, ai/mcp]
description: "액션 하나를 선언하면 HTTP 라우트·OpenAPI·타입드 클라이언트·잡·MCP 툴·계약 테스트가 한 번에 생기고 하나의 policy가 전부를 지키는 Bun 기반 프레임워크. 에러마다 안정된 코드와 고치는 명령(fix)이 붙는다. 젊은 프로젝트이며 README가 쓰지 말아야 할 경우를 직접 적는다."
source: "https://www.threads.com/share/FdA1cFXHL"
---

# Ultimate — AI 에이전트가 쓰는 앱용 풀스택 프레임워크

@opcodey의 Threads 글(2026-12-29)이 dev.to 글을 출처로 소개했다. 글 요지: "이케아 조립 설명서처럼 나사 구멍 위치가 하나뿐이라 에이전트가 '어떤 라우터? 어떤 검증기?'를 고민하지 않는다", Bun+Postgres+SolidJS, 액션 하나로 라우트·타입드 클라이언트·백그라운드 잡·MCP 툴이 생성되고, Rails의 "설정보다 관습"을 AI 에이전트 환경에 적용했다. 글쓴이는 "실제 프로젝트에 붙여봐야 한계가 보일 듯"이라 덧붙였다. 글의 출처인 dev.to는 이 환경에서 막혀 읽지 못했고, 대신 저장소 [developerz-ai/ultimate](https://github.com/developerz-ai/ultimate)(MIT, developerz.ai 유지, 마지막 커밋 2026-12-31)의 README를 읽었다.

## README에서 확인한 것

- **핵심 아이디어**: 액션을 한 번 선언하면 HTTP 라우트(`POST /api/...`), OpenAPI 오퍼레이션, 브라우저 타입드 클라이언트, 잡 핸들, MCP 툴, 계약 테스트가 나오고 **같은 `policy` 하나가 모든 진입로**(HTTP·실시간 쿼리·잡·MCP·관리자)를 지킨다. README의 예시는 `action({ input, output, policy, idempotent, mcp: { expose: true, ... }, handle })` 형태이고, 예시 코드는 스크립트가 README와 실제 코드의 일치를 검사한다고 한다.
- **에이전트에게 맞춘 점**: 작업마다 방법이 하나, 모든 명령에 `--json`, 모든 에러에 **안정된 코드·원인·`fix:` 명령**이 붙는다(예: `X_DB_DRIFT`). 에러 코드 1,400개 이상. 에이전트는 `llms.txt`(문서 링크 지도)부터 읽으라고 안내한다.
- **상자 안에 든 것**: 잡, 실시간, 인증, 메일, 스토리지, i18n, SEO, 관리자, MCP. 출하 가능 여부를 말해 주는 명령 `x verify`(21단계 게이트).
- **시작**: `bunx create-ultimate myapp && cd myapp && bun run setup && bun run dev`. Bun 1.5 이상과 git만 있으면 되고 Docker·계정·env 파일이 필요 없다. README 측정치로 8코어 노트북에서 빈 캐시부터 `localhost:3000`까지 24초(부하 상태 63~80초).
- **규모·상태**: 패키지 32개를 한 버전으로 발행, npm 첫 공개 2026-08-11 이후 메이저 33회(앞으로는 90일에 최대 1회라고 선언), 테스트 파일 5,800개 이상. 외부 앱 9개가 쓰고 그중 최소 1개가 운영 중이라고 "소유자 보고"로 적었다(이름은 공개하지 않음).
- **쓰지 말아야 할 때(README 자신)**: Node·Deno가 필요, Postgres가 아닌 DB, React·Vue·Svelte UI, Vercel 함수·Lambda·Workers 배포, 플러그인이 필요(플러그인 API 없음), 여러 노드에 걸친 소켓 용량 실측이 필요, 제3자 보안 감사가 정책상 필요(감사 없었음), 팀이 뒤에 있는 벤더가 필요(유지 조직이 하나).
- **README의 수치 확인 방식**: "숫자는 커밋마다 낡으니 명령을 돌려 확인하라"며 표마다 재현 명령을 붙인다. 이 노트는 그 명령을 실행하지 않았다.

## 읽지 못한 것

- dev.to 원문, 문서 사이트, 라이브 데모, `wiki/`, `docs/`, 소스는 읽지 않았고 실행하지도 않았다. 수치는 README의 자기 보고다.
- 글의 "자동 생성" 범위는 README와 같지만, 글이 말하지 않은 부분(OpenAPI·계약 테스트·단일 policy)은 README에서 보강했다.

## 메모 (내 해석)

- 글쓴이의 "붙여봐야 한계가 보일 듯"과 같은 결로, README가 스스로 "젊은 프로젝트, 단일 유지 조직, 감사 없음"을 적어 두었다. 선택 폭을 의도적으로 좁히는(Bun·Postgres·SolidJS만) 대신 에이전트가 틀리기 어렵게 만든 설계로 읽힌다.
