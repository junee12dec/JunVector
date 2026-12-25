---
title: "homelab-diagram — 스위치 포트·VLAN·Proxmox를 아는 홈랩 네트워크 구성도 편집기 (MCP·Docker, MIT)"
date: 2026-12-18
tags: [dev/self-hosted, dev/open-source, ai/mcp, dev/tools]
description: "홈랩의 장비·케이블·VLAN을 SVG·PNG 구성도로 그려 주는 오픈소스. 손으로 끌어 놓거나, Claude Code에 MCP로 연결해 대화로 그리게 하거나, 기존 목록을 가져와서 만들 수 있고 브라우저·Docker에서 돈다."
source: "https://www.threads.com/share/F1Q9fXF0r"
---

# homelab-diagram

@githubprojects의 Threads 글(2026-12-17)이 소개한 GitHub 저장소(Goblinmine/homelab-diagram). 글은 "YAML 파일 하나로 홈 네트워크를 그린다: 장비, 케이블, VLAN을 SVG·PNG로"라고 짧게 적었다. 저장소 README·구성은 직접 읽어 보강했다.

## 글과 저장소가 다른 점

글의 "YAML 한 파일로 그린다"는 이 프로젝트의 **초기 모양**이다. README에 따르면 처음엔 r/homelab에 올린 본인 홈랩 구성도를 만든 파이썬 스크립트(`build.py` + `inventory.yaml`, Claude Code와 같이 만듦)였고, 반응이 커서 **브라우저 편집기**로 바뀌었다. 옛 스크립트는 `legacy` 브랜치에 남아 있고, 편집기에서 옛 `inventory.yaml`을 열 수 있다. 현재 상태는 "early preview"(README 배지).

## 저장소에서 확인한 것

- **한 줄**: 스위치 포트, VLAN, Proxmox 컨테이너가 뭔지 아는 홈랩 네트워크 구성도. 브라우저에서 돌고 데이터는 내 쪽에만 남는다(저장은 브라우저와 `.homelab.json` 파일).
- **그리는 방법 3가지**: ① 손으로 팔레트에서 끌어 놓고 포트를 잇는다(케이블은 알아서 경로를 잡음). ② AI에게 맡긴다: AI가 내 랩을 인터뷰해 프로젝트 파일을 쓰게 하거나(`CLAUDE.md`가 쓰는 법을 알려 줌), MCP로 연결해 내 탭에서 만드는 것을 지켜본다. ③ 가진 것에서 가져온다: 옛 `inventory.yaml`, 또는 스캔·DHCP 임대·스프레드시트의 CSV/JSON 장비 목록.
- **네트워크용 표현**: 스위치에 실제 포트 줄과 포트별 네트워크, 링크 속도는 선 굵기, 트렁크와 액세스 링크는 모양이 다르고, 카드 색은 소속 네트워크를 따른다. 장비 안에 하드웨어·VM·컨테이너·앱·스토리지 풀·DMZ 같은 구역을 담는다.
- **랩 전체 문서화**: Wi-Fi 클라이언트, WireGuard 터널, Tailscale, UPS 전원, 파워라인, LACP 본드, 포트 포워딩, 백업 작업을 각각 선 종류로 그린다. 클러스터·방·랙·사이트도 있고, 카드마다 메모·링크·태그·시리얼·보증 만료일을 적는다. 인벤토리 뷰는 IP·네트워크·위치로 묶어 보고 CSV·Markdown으로 내보낸다.
- **공유해도 안전**: PNG·SVG로 내보낼 때 실제 도메인과 Wi-Fi 이름을 바꿔 준다(기본 켜짐).
- **쓰는 법**: ① 온라인(goblinmine.github.io/homelab-diagram, 설치 없음, Chrome·Edge 137 등). ② 정적 사이트 zip을 내 웹 서버에. ③ Windows·macOS·Linux zip을 풀어 시작 스크립트 실행(.NET 불필요, 로컬 `127.0.0.1:4780`). ④ Docker: `docker run -d --name homelab-diagram -p 8080:8080 --restart unless-stopped ghcr.io/goblinmine/homelab-diagram:latest`(amd64·arm64, 라즈베리 파이 가능, 저장은 안 하고 계정도 없음).
- **MCP**: `claude mcp add --transport http homelab-diagram http://127.0.0.1:4780/mcp`. 편집기 탭이 "AI 어시스턴트를 허용할까요?"를 묻고 허용해야 접근한다. 온라인판에는 서버가 없어 MCP가 없다. 호스팅·Docker에서는 `HOMELAB_MCP_TOKEN`(16자 이상)을 정해야 MCP가 켜진다.
- **개인정보**: 외부 요청은 서비스 아이콘을 dashboard-icons CDN에서 받아 올 때뿐. MCP로 연결한 AI는 허용 뒤 실제 이름·주소가 든 다이어그램을 읽고 그 내용이 AI 제공자에게 간다고 README가 밝힌다.
- **라이선스·기술**: 코드와 내장 아이콘 MIT. .NET 기반(`dotnet run --project src/HomelabDiagram.Server`). 로드맵은 라이트 테마, 호스팅판, Docker 하위 경로 지원. 영어·베트남어 README.

## 읽지 못한 것

- **첨부 영상**: 첫 화면 한 장만 읽었다. 저장소 README 화면(별 2.5k 표시, 어두운 테마의 구성도 그림)이고 영상 내용은 읽지 못했다(호스트 `fbcdn` 막힘). 별 수는 영상 속 값이다.
- 온라인 편집기와 Docker 이미지를 실제로 실행해 보지 않았다. `docs/usage.md`와 예제(`examples/`), `schema/`는 열지 않았다.
