---
title: "모션 오픈소스 4개 — GSAP·React Bits·Paper Shaders·ShaderGradient"
date: 2026-12-17
tags: [design/motion, dev/frontend, dev/open-source]
description: "웹 모션을 코드로 넣을 때 쓰는 저장소 4개: 애니메이션 엔진 GSAP, 애니메이션 React 컴포넌트 React Bits, 의존성 없는 셰이더 Paper Shaders, 코드 없이 조절하는 3D 그라디언트 ShaderGradient. 저장소를 직접 읽고 라이선스까지 확인했다."
source: "https://www.threads.com/share/ELG4WQfZ6"
---

# 모션 오픈소스 4개

@adrien.ninet의 Threads 글(2026-12-16). "나중에 저장해 둘 모션 오픈소스 4개"라며 저장소 링크와 한 줄 설명만 적었다. 4개 모두 저장소 README를 직접 읽어 보강했다.

| # | 저장소 | 글의 한 줄 | 라이선스 (저장소 기준) |
|---|--------|------------|----------------------|
| 1 | greensock/GSAP | 수많은 수상작 사이트 뒤의 애니메이션 엔진 | 별도 "Standard no charge license" |
| 2 | DavidHDev/react-bits | 애니메이션 React 컴포넌트, 텍스트 효과, 배경 | MIT + Commons Clause |
| 3 | paper-design/shaders | 의존성 없는 셰이더: 메시 그라디언트, 리퀴드 메탈, 디더링 | Apache-2.0 |
| 4 | ruucm/shadergradient | 코드 없이 조절하는 애니메이션 그라디언트 | MIT |

## 저장소에서 확인한 것

**1. GSAP** (v3.15.1)
- 프레임워크에 묶이지 않는 JS 애니메이션 라이브러리. CSS·SVG·캔버스 등을 애니메이션한다. 의존성 0.
- README에 "Webflow 덕분에 SplitText·MorphSVG 같은 보너스 플러그인까지 전부 무료"라고 적혀 있다. 라이선스는 MIT가 아니라 자체 "표준 무료 라이선스"이므로 쓰기 전에 조건을 읽어야 한다.
- 설치: `npm install gsap`. 플러그인은 `gsap/ScrollTrigger`처럼 가져온다.

**2. React Bits**
- 무료 애니메이션 React 컴포넌트 220개 이상. 분류: 텍스트 애니메이션 33, 애니메이션 39, 컴포넌트 48, 마이크로 34, 배경 67.
- 컴포넌트마다 JS/TS × CSS/Tailwind 네 가지 버전이 있다. 설치: `npx shadcn@latest add @react-bits/SplitText-TS-TW`처럼 접미사로 고른다.
- MCP가 있어 에이전트에게 넘겨 쓸 수 있다. 유료 "Pro"(블록·템플릿·Next.js/Astro)는 따로 있고 무료판은 그대로 둔다고 한다.
- 라이선스는 "MIT + Commons Clause"라서 제품·웹사이트의 일부로 쓰는 것은 되지만 소프트웨어 자체를 파는 등은 제한된다. 전문은 읽지 못했으니 쓰기 전에 확인.

**3. Paper Shaders** (v0.0.84)
- 의존성 없는 셰이더 모음. React용 `@paper-design/shaders-react`, 바닐라용 `@paper-design/shaders`. `0.0.x` 버전이라 깨지는 변경이 나올 수 있으니 버전을 고정하라고 README가 안내한다.
- 셰이더 30종(소스 폴더 기준): mesh-gradient, liquid-metal, dithering, image-dithering, halftone-dots, halftone-cmyk, grain-gradient, god-rays, metaballs, neuro-noise, perlin·simplex-noise, smoke-ring, swirl, voronoi, warp, water, waves, paper-texture, lens-distortion, fluted-glass, gem-smoke, heatmap, pulsing-border, spiral, color-panels, dot-grid, dot-orbit, static-mesh-gradient, static-radial-gradient.
- 사용 예: `<MeshGradient colors={[…]} distortion={1} swirl={0.8} speed={0.2} />`.

**4. ShaderGradient v2**
- React용 3D 움직이는 그라디언트. `@shadergradient/react`에 `@react-three/fiber`·`three` 등 피어 의존성이 필요하다.
- Figma 플러그인과 Framer 컴포넌트가 있어서 코드 없이도 조절해 쓸 수 있다. Vue 패키지와 UI 패키지(`@shadergradient/ui`)도 있다.

## 읽지 못한 것

- 저장소 코드를 돌려 보거나 성능을 재지 않았다. 위 내용은 README와 폴더 구성 기준이다.
- React Bits의 Commons Clause 전문과 GSAP 표준 무료 라이선스 전문은 읽지 않았다.
- Threads 첨부(이미지·영상)가 있는지는 스크립트 출력에 나오지 않았다.

## 메모

- 용도별로 나뉜다: 움직임 엔진(GSAP), 바로 붙이는 컴포넌트(React Bits), 배경·질감 셰이더(Paper Shaders, ShaderGradient).
