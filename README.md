<div align="center">

# Awesome 3D AI Websites [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**A community-curated list of live 60fps 3D & WebGL/WebGPU websites, open-source 3D engines, GLSL shader libraries, AI coding agent skills (Three.js + HTML-to-MP4), and free MIT starter blocks.**

[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-2563eb.svg)](CONTRIBUTING.md)
[![Free MIT Starters](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmotion3d.dev%2Fstats.json&query=%24.free_total&suffix=%20Live&label=Free%20MIT%20Starters&color=16a34a)](#free-mit-3d--video-starters-maintainer-showcase)
[![Road to 50+50 Vote](https://img.shields.io/badge/Vote-Road%20to%2050%2B50-ea580c)](https://github.com/maomyu/awesome-3d-ai-websites/issues/1)

[Live 3D Showcases](#award-winning-live-3d--webgl-websites) · [3D Engines](#core-3d-web-engines--framework-bindings) · [Shaders & Motion](#shaders-scroll--kinetic-motion) · [AI Agent 3D & Video Skills](#ai-coding-agent-3d--video-skills) · [Free MIT Starters](#free-mit-3d--video-starters-maintainer-showcase) · [中文速览](#-中文速览)

</div>

---

> **Transparency Note:** This community list is maintained by [Motion3D](https://motion3d.dev). Maintainer-authored free MIT starters and tools are explicitly tagged `(Maintainer · Free MIT)` and kept strictly balanced alongside independent community benchmarks and open-source infrastructure. Community PRs for high-craft live 3D sites and OSS tools are warmly welcomed — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Award-Winning Live 3D & WebGL Websites](#award-winning-live-3d--webgl-websites)
- [Core 3D Web Engines & Framework Bindings](#core-3d-web-engines--framework-bindings)
- [Shaders, Scroll & Kinetic Motion](#shaders-scroll--kinetic-motion)
- [AI Coding Agent 3D & Video Skills](#ai-coding-agent-3d--video-skills)
- [Free MIT 3D & Video Starters (Maintainer Showcase)](#free-mit-3d--video-starters-maintainer-showcase)
- [Performance, Profiling & Asset Pipelines](#performance-profiling--asset-pipelines)
- [Road to 50+50 Community Unlock Vote](#road-to-5050-community-unlock-vote)
- [中文速览](#-中文速览)

---

## Award-Winning Live 3D & WebGL Websites

Real, publicly accessible interactive 3D websites and creative-coding showcases worth studying for lighting, physics, camera choreography, and 60fps performance:

- [Bruno Simon Portfolio](https://bruno-simon.com) — Iconic interactive Three.js + Cannon.js portfolio where visitors drive a physics-simulated 3D jeep through a playable world.
- [Lusion](https://lusion.co) — Creative studio pushing custom WebGL soft-body physics, real-time cloth simulation, and fluid page transitions.
- [Active Theory](https://activetheory.net) — Custom Hydra WebGL engine powering tactile spatial brand worlds and interactive stories.
- [Igloo Inc.](https://www.igloo.inc) — Brutalist crystalline WebGL2/Three.js experience featuring frosted-glass refractive cubes and precision spatial audio.
- [Stripe Globe Engineering](https://stripe.com/blog/globe) — Deep technical breakdown of Stripe's iconic 60fps WebGL interactive world globe and custom shader arcs.
- [Slow Roads](https://slowroads.io) — Procedural endless Three.js scenic driving simulator generating infinite terrain and weather directly in the browser.
- [Coastal World](https://coastalworld.com) — Stylized low-poly Three.js island exploration experience with smooth camera rails and crisp lighting.
- [Neal.fun](https://neal.fun) — Collection of viral interactive web physics playgrounds and playful browser-native experiments.
- [Patrick Heng](https://patrickheng.com) — High-craft creative developer portfolio demonstrating smooth WebGL mesh distortion and restrained typography.
- [Studio Freight](https://studiofreight.com) — Creators of Lenis showcasing tactile scroll-choreographed brand sites and WebGL micro-interactions.
- [Three.js Official Examples](https://threejs.org/examples/) — 400+ official WebGL2 and WebGPU reference scenes covering PBR materials, instancing, shadows, and post-processing.
- [React Three Fiber Examples](https://r3f.docs.pmnd.rs/getting-started/examples) — Curated Poimandres gallery of declarative Three.js scenes, physics rigs, and glass shaders in React.
- [Codrops WebGL Archive](https://tympanus.net/codrops/tag/webgl/) — Long-running editorial archive of production WebGL, GLSL, and kinetic UI tutorials with live demos and source code.
- [Shadertoy](https://www.shadertoy.com) — The world's largest live community gallery of real-time procedural GLSL fragment shaders and raymarching studies.

---

## Core 3D Web Engines & Framework Bindings

Battle-tested open-source engines, declarative framework bindings, and real-time physics libraries powering modern 3D websites:

- [Three.js](https://github.com/mrdoob/three.js) — The foundational JavaScript 3D library supporting WebGL2 and WebGPU with the largest ecosystem on the web.
- [React Three Fiber](https://github.com/pmndrs/react-three-fiber) — Declarative React renderer for Three.js with zero runtime overhead and full React ecosystem compatibility.
- [Drei](https://github.com/pmndrs/drei) — Essential helper collection for React Three Fiber (camera rigs, environment maps, transmission glass, HTML overlays, text).
- [uikit](https://github.com/pmndrs/uikit) — Flexbox-based 3D user interfaces rendered natively inside Three.js and React Three Fiber scenes.
- [TresJS](https://github.com/Tresjs/tres) — Declarative Three.js component framework built natively for Vue 3 and Nuxt.
- [Threlte](https://github.com/threlte/threlte) — Reactive 3D component framework bringing Three.js and Rapier physics cleanly into Svelte.
- [Babylon.js](https://github.com/BabylonJS/Babylon.js) — Batteries-included TypeScript WebGL2/WebGPU engine with built-in inspector, PBR pipeline, and node material editor.
- [PlayCanvas Engine](https://github.com/playcanvas/engine) — Lightweight, production-hardened WebGL2/WebGPU engine engineered for fast initial loads and mobile 60fps.
- [OGL](https://github.com/oframe/ogl) — Minimal ~30 KB WebGL library with thin abstractions favored by creative agencies for ultra-fast bespoke shader sites.
- [PixiJS](https://github.com/pixijs/pixijs) — High-throughput 2D WebGL/WebGPU rendering engine ideal for interactive canvases, particle typography, and editorial media.
- [Spline React Runtime](https://github.com/splinetool/react-spline) — Lightweight runtime for embedding interactive 3D scenes authored visually in Spline.
- [Rapier Physics](https://github.com/dimforge/rapier) — High-performance deterministic Rust/WASM 3D & 2D physics engine for interactive web scenes.
- [cannon-es](https://github.com/pmndrs/cannon-es) — Lightweight pure-JavaScript 3D rigid-body physics engine widely paired with Three.js.
- [ThreeNative](https://github.com/ThreeNativeHQ/threenative-engine) — MIT Three.js + TypeScript game framework for AI coding agents, with MCP servers, playtests and native desktop/Android builds.

---

## Shaders, Scroll & Kinetic Motion

Libraries and handbooks for fluid typography, smooth scroll choreography, custom GLSL/WGSL materials, and 3D asset tooling:

- [GSAP](https://gsap.com) — Industry-standard JavaScript animation engine and `ScrollTrigger` for synchronized 3D camera timelines.
- [Lenis](https://github.com/darkroomengineering/lenis) — Lightweight smooth-scroll library designed specifically to stay frame-locked with WebGL render loops.
- [Theatre.js](https://github.com/theatre-js/theatre) — Visual keyframe timeline and motion studio that drives Three.js cameras, lights, and uniforms in-browser.
- [Postprocessing](https://github.com/pmndrs/postprocessing) — High-performance multi-pass post-processing composer (bloom, DOF, chromatic aberration, SSAO) for Three.js.
- [Lygia](https://github.com/patriciogonzalezvivo/lygia) — Reusable, granular shader library supporting GLSL, HLSL, WGSL, and Metal for noise, SDFs, and lighting.
- [Three.js Shading Language (TSL)](https://github.com/mrdoob/three.js/wiki/Three.js-Shading-Language) — Official JavaScript node-based shader language compiling seamlessly to both WebGPU WGSL and WebGL2 GLSL.
- [Lamina](https://github.com/pmndrs/lamina) — Extensible layer-based shader material system for stacking noise, Fresnel, and lighting effects in Three.js.
- [gltfjsx](https://github.com/pmndrs/gltfjsx) — CLI that converts `.glb`/`.gltf` models into clean, declarative React Three Fiber JSX components.
- [glTF-Transform](https://github.com/donmccurdy/glTF-Transform) — Industry-standard CLI and SDK for Draco/Meshopt geometry compression and KTX2 GPU texture optimization.
- [The Book of Shaders](https://thebookofshaders.com) — Interactive step-by-step handbook to procedural GLSL fragment shaders, noise fields, and signed distance functions.
- [WebGL2 Fundamentals](https://webglfundamentals.org) — Ground-up engineering guide to how WebGL2 buffers, shaders, matrices, and framebuffers work under the hood.
- [WebGPU Fundamentals](https://webgpufundamentals.org) — Comprehensive guide to modern WebGPU compute shaders, WGSL, and next-generation browser 3D pipelines.
- [Three.js Journey](https://threejs-journey.com) — Bruno Simon's flagship curriculum covering Three.js, custom GLSL shaders, R3F, and production optimization.

---

## AI Coding Agent 3D & Video Skills

Open-source MCP servers, agent skill packs, and programmatic video engines built for **Claude Code, Cursor, Codex, Antigravity, and OpenClaw**:

- [Remotion](https://github.com/remotion-dev/remotion) — Create programmatic 1080p/4K MP4 videos using React components and headless rendering.
- [HyperFrames](https://github.com/heygen-com/hyperframes) — Deterministic HTML-to-video composition engine designed specifically for AI coding agents.
- [Awesome Claude Video Skills](https://github.com/zhuyansen/awesome-claude-video-skills) — Security-graded index of open-source Claude Code and Codex video-generation skills and benchmarks.
- [Awesome 3D Skills](https://github.com/zhuyansen/awesome-3d-skills) — Security-graded directory of MCP servers and skills for Blender, Unity, Godot, Unreal, CAD, and Three.js.
- [BlenderMCP](https://github.com/ahujasid/blender-mcp) — Two-way MCP bridge enabling Claude and AI coding agents to build, light, and script 3D scenes directly inside Blender.
- [Three.js Resources](https://threejsresources.com) — Community-curated hub of Three.js libraries, shaders, demos, and educational guides.
- [24fps Agent Skills](https://24fps.dev/skills) — Curated directory of agent skills for motion graphics, product launch videos, and programmatic animation.
- [motion3d-skills](https://github.com/maomyu/motion3d-skills) — *(Maintainer · Free MIT)* Self-contained offline starter skills (2 HTML-to-MP4 video skills + 1 WebGL2 shader) and thin router to 35 free MIT assets.
- [motion3d-mcp](https://github.com/maomyu/motion3d-mcp) — *(Maintainer · Free MIT)* Official MCP server for live catalog search and zero-key install of 35 free MIT 3D & video assets (plus 281+ live catalog).
- [Motion3D Shadcn Registry](https://motion3d.dev/r/registry.json) — *(Maintainer · Free MIT)* Zero-MCP `npx shadcn@latest add` registry serving 9 standalone 60fps 3D/WebGL starter blocks.

---

## Free MIT 3D & Video Starters (Maintainer Showcase)

Curated **permanently free MIT commercial starters** maintained by [Motion3D](https://motion3d.dev) — every demo runs live at 60fps in the browser and installs anonymously with zero login or API key.

<table>
  <tr>
    <td align="center" width="25%">
      <a href="https://motion3d.dev/preview/stratum-echo/index.html"><img src="https://motion3d.dev/media/stratum-echo/cover.webp" width="210" alt="Stratum Echo" /></a><br />
      <b>Stratum Echo</b><br />
      <sub>Free MIT · Three.js 3D Hero</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://motion3d.dev/preview/dither-tide/index.html"><img src="https://motion3d.dev/media/dither-tide/cover.webp" width="210" alt="Dither Tide" /></a><br />
      <b>Dither Tide</b><br />
      <sub>Free MIT · WebGL2 Bayer Shader</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://motion3d.dev/preview/pelagic-glass/index.html"><img src="https://motion3d.dev/media/pelagic-glass/cover.webp" width="210" alt="Pelagic Glass" /></a><br />
      <b>Pelagic Glass</b><br />
      <sub>Free MIT · Optical Caustics</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://motion3d.dev/skills/code-diff-devtool-launch/"><img src="https://motion3d.dev/media/skills/code-diff-devtool-launch/cover.webp" width="210" alt="Code Diff Devtool Launch" /></a><br />
      <b>Code Diff Launch</b><br />
      <sub>Free MIT · 16:9 Video Skill</sub>
    </td>
  </tr>
</table>

### 9 Free MIT 3D & WebGL Blocks (`npx shadcn@latest add`)

- [Stratum Echo](https://motion3d.dev/preview/stratum-echo/index.html) *(Maintainer · Free MIT)* — Abyssal dark-teal Three.js hero pairing a damped faceted glass crystal core with a live 20fps wireframe sonar card (`Three.js`, `GLSL`).
- [Dither Tide](https://motion3d.dev/preview/dither-tide/index.html) *(Maintainer · Free MIT)* — Full-screen WebGL2 domain-warped FBM fluid shader quantized through a screen-locked 4×4 Bayer dithering matrix (`WebGL2`, `GLSL`).
- [Pelagic Glass](https://motion3d.dev/preview/pelagic-glass/index.html) *(Maintainer · Free MIT)* — Seamless 10-second WebGL2 subsurface water caustics and optical refraction shader with spring-damped cursor ripples (`WebGL2`, `GLSL`).
- [Halftone Swell](https://motion3d.dev/preview/halftone-swell/index.html) *(Maintainer · Free MIT)* — Zero-dependency 45° lithographic halftone fluid wave shader with pointer gravity ripples and light/dark polarity toggle (`WebGL2`, `GLSL`).
- [Noctis Loom](https://motion3d.dev/preview/noctis-loom/index.html) *(Maintainer · Free MIT)* — Seamless 10-second WebGL2 harmonic silk shader weaving 40 anti-aliased pearlescent filaments across deep obsidian (`WebGL2`, `GLSL`).
- [Nocturne Veil](https://motion3d.dev/preview/nocturne-veil/index.html) *(Maintainer · Free MIT)* — 35mm analog film-grain aurora mesh shader orbiting four warm Gaussian light fields with zero banding (`WebGL2`, `GLSL`).
- [Solaia Louvre](https://motion3d.dev/preview/solaia-louvre/index.html) *(Maintainer · Free MIT)* — Tactile architectural louvre dimmer where dragging a ceramic toggle rotates 9 blinds and sweeps atrium sunlight to dusk (`WebGL`, `HTML5`).
- [Cairn Seal](https://motion3d.dev/preview/cairn-seal/index.html) *(Maintainer · Free MIT)* — Soft-skeuomorphic celadon vault pill control with a 5-stage directional spring state machine and recessed progress sweep (`Vanilla JS`, `CSS3`).
- [Maren Desk](https://motion3d.dev/preview/maren-desk/index.html) *(Maintainer · Free MIT)* — Swiss minimalist Bento treasury dashboard with warm alabaster surfaces and tactile 2px elevation micro-interactions (`Vanilla JS`, `CSS3`).

### Highlighted Free MIT HTML-to-MP4 Video Skills (6 of 26)

- [Code Diff Devtool Launch](https://motion3d.dev/skills/code-diff-devtool-launch/) *(Maintainer · Free MIT)* — 20s 16:9 architectural developer-tool launch film with floating charcoal terminal, live code-diff morph, and proof cards.
- [Vertical Velocity Sting](https://motion3d.dev/skills/vertical-velocity-sting/) *(Maintainer · Free MIT)* — 12s 9:16 high-key vertical UI micro-choreography sting for Reels, Shorts, and TikTok with macro card push-ins.
- [3D Turbine Cutaway & Exploded Hardware](https://motion3d.dev/skills/turbine-cutaway-exploded-view/) *(Maintainer · Free MIT)* — 18s 16:9 technical launch film with coaxial dual-spool shafts and axial exploded hardware choreography.
- [Acoustic Waveform Reveal](https://motion3d.dev/skills/acoustic-waveform-reveal/) *(Maintainer · Free MIT)* — 20s 16:9 warm-cream and charcoal brand ident pairing a reactive terracotta waveform disc with editorial serif lockups.
- [Satellite Trilateration Explainer](https://motion3d.dev/skills/satellite-trilateration-explainer/) *(Maintainer · Free MIT)* — 15s 16:9 precision orbital-mechanics explainer built with deterministic Canvas2D vector choreography.
- [3D Voxel Terrain Wave & Particle Galaxy](https://motion3d.dev/skills/voxel-terrain-galaxy-reel/) *(Maintainer · Free MIT)* — 15s 16:9 procedural motion-craft reel combining voxel terrain shockwaves, orbital rings, and a 3,200-particle galaxy lockup.

> Want to explore all **26 free MIT video skills** or the broader **86+ live 3D showcase catalog**? Browse [motion3d.dev/free](https://motion3d.dev/free/) and [motion3d.dev/skills/free](https://motion3d.dev/skills/free/), or install via `npx skills add maomyu/motion3d-skills` and `claude mcp add motion3d -- npx -y motion3d-mcp`.

---

## Performance, Profiling & Asset Pipelines

Essential tools for keeping real-time WebGL2/WebGPU sites locked at 60fps across desktop and mobile:

- [Spector.js](https://github.com/BabylonJS/Spector.js) — Browser extension and library for capturing single WebGL frames, inspecting draw calls, uniforms, and bound textures.
- [r3f-perf](https://github.com/utsuboco/r3f-perf) — Real-time performance HUD monitoring GPU time, FPS, shader programs, geometries, and draw calls in React Three Fiber.
- [stats-gl](https://github.com/RenaudRohlinger/stats-gl) — Lightweight FPS, CPU, and GPU timing monitor supporting both WebGL2 and WebGPU canvases.
- [KTX-Software](https://github.com/KhronosGroup/KTX-Software) — Official Khronos tooling for creating GPU-compressed KTX2/Basis Universal textures that drastically reduce VRAM usage.

---

## Road to 50+50 Community Unlock Vote

As community adoption grows, we permanently unlock additional MIT-licensed 3D websites and Video Skills at each milestone (`35 / 100` live today):

| Milestone | Star Target | Free 3D Sites | Free Video Skills | Total Free (MIT) | Status |
|---|---|---:|---:|---:|---|
| **Baseline (Live Now)** | Launch (`86 + 195 = 281` live) | **9** | **26** | **35** | **Live** |
| **Milestone 1** | `300 ★` | **15** | **32** | **47** | Next |
| **Milestone 2** | `1,000 ★` | **25** | **40** | **65** | Planned |
| **Milestone 3** | `2,500 ★` | **50** | **50** | **100** | Goal |

Vote on which works unlock next in the pinned issue: **[#1 Road to 50+50 Unlock Vote](https://github.com/maomyu/awesome-3d-ai-websites/issues/1)**.

---

## 中文速览

**`awesome-3d-ai-websites`** 是一份面向 3D Web 开发者与 AI 编程智能体（Claude Code、Cursor、Codex、Antigravity、OpenClaw）的社区精选清单：

- **精选全球顶级 3D/WebGL 交互标杆与开源生态**：完整收录 Bruno Simon、Lusion、Active Theory、Igloo Inc.、Codrops、Shadertoy、Three.js、React Three Fiber、Drei、TresJS、OGL、GSAP、Lenis、Lygia、Remotion、HyperFrames、BlenderMCP 等 48+ 社区高星项目与性能剖析工具。
- **附带维护方（[Motion3D](https://motion3d.dev/zh/)）永久免费 MIT 起步包**：所有 9 款免费 3D/WebGL 区块均支持实时 60fps 预览与 `npx shadcn@latest add` 一键安装，另含 26 款免费 HTML-to-MP4 视频技能（通过 [`motion3d-skills`](https://github.com/maomyu/motion3d-skills) 与 [`motion3d-mcp`](https://github.com/maomyu/motion3d-mcp) 零 Key 安装）。
- **欢迎提交 PR 与社区投票**：欢迎补充优质 3D 开源网站/工具（见 [CONTRIBUTING.md](CONTRIBUTING.md)），也欢迎到置顶 [Issue #1](https://github.com/maomyu/awesome-3d-ai-websites/issues/1) 为下一批 MIT 免费解锁作品投票。

---

## License

Licensed under the [MIT License](LICENSE).
