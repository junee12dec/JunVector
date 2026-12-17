---
title: "arXivisual — arXiv 논문 링크를 Manim 애니메이션과 음성 해설로 바꿔 보는 서비스"
date: 2026-12-17
tags: [ai/tools, ai/agent, ai/video]
description: "arXiv 논문 주소의 'arxiv'를 'arxivisual'로 바꾸면 에이전트가 논문을 절로 나눠 핵심 개념마다 Manim 애니메이션과 음성 해설을 붙여, 읽는 대신 보게 해 주는 서비스."
source: "https://www.threads.com/share/FWxmh3X-J"
---

# arXivisual — 논문을 읽지 않고 보기

@hasantoxr의 Threads 글(2026-12-17)이 소개한 서비스. 주소는 https://arxivisual.org.

## 글이 말한 것

- 논문 링크에서 `arxiv`를 `arxivisual`로 바꾸면 된다.
- 에이전트 파이프라인이 논문을 절로 나누고, 애니메이션으로 만들 만한 아이디어를 고르고, 아이디어마다 Manim 코드를 쓰고, 음성 해설을 붙인다.
- 스크롤하면 설명하는 문단 바로 옆에서 애니메이션이 재생된다.
- 예: "Attention Is All You Need"가 4분 만에 애니메이션 5개가 된다.

## 첨부 영상의 첫 화면에서 읽은 것

- 입력창에 `arxiv.org/abs/…` 형태의 논문 주소를 넣는 화면이고, 예시로 `1706.03762`(Transformer), `2005.14165`(GPT-3), `2303.08774`(GPT-4)가 보인다.
- "Pro Tip: 링크가 `arxiv.org`로 시작하면 `arxiv` 뒤에 `isual`만 붙이면 된다." 예: `arxiv.org/abs/1706.03762` → `arxivisual.org/abs/1706.03762`.
- 하단에 "Visualizing mathematics, one paper at a time"과 arXiv·Manim·3Blue1Brown 로고 표시가 있다. 3Blue1Brown 스타일(Manim) 영상이라는 뜻으로 읽힌다.

## 읽지 못한 것

- **서비스 사이트(arxivisual.org)**: 접근을 허용한 뒤 열어 봤지만(2026-12-17) "Payment required / DEPLOYMENT_DISABLED"만 나온다(호스팅 배포가 꺼진 상태로 보임). 기능·요금·제한·오픈소스 여부는 확인하지 못했다. 나중에 다시 확인할 필요가 있다.
- **첨부 영상**: 첫 화면 한 장만 읽었고 내용은 읽지 못했다(호스트 `fbcdn` 막힘). 글의 "5개, 4분"은 영상이 아니라 글 본문 값이다.
- 결과 품질(수식·개념 설명이 맞는지)은 확인하지 못했다. 에이전트가 만든 애니메이션이므로 틀릴 수 있다.
