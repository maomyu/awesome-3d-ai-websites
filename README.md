<div align="center">

# Awesome 3D AI Websites [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**A community-curated list of live 60fps 3D & WebGL/WebGPU websites, open-source 3D engines, GLSL shader libraries, AI coding agent skills (Three.js + HTML-to-MP4), and free MIT starter blocks.**

[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-2563eb.svg)](CONTRIBUTING.md)
[![Free MIT Starters](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmotion3d.dev%2Fstats.json&query=%24.free_total&suffix=%20Live&label=Free%20MIT%20Starters&color=16a34a)](#motion3d-5-pillar-showcase--free-mit-starters)
[![Live Catalog](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmotion3d.dev%2Fstats.json&query=%24.all_total&suffix=%20Assets&label=Motion3D%20Catalog&color=7c3aed)](docs/motion3d-directory.md)
[![Road to 50+50 Vote](https://img.shields.io/badge/Vote-Road%20to%2050%2B50-ea580c)](docs/pinned-issue-road-to-50-50.md)

[Live 3D Showcases](#award-winning-live-3d--webgl-websites) · [3D Engines](#core-3d-web-engines--framework-bindings) · [Shaders & Motion](#shaders-scroll--kinetic-motion) · [AI Agent Skills](#ai-coding-agent-3d--video-skills) · [5-Pillar Starters](#motion3d-5-pillar-showcase--free-mit-starters) · [Browser AI 3D Builder (`Motion3D Create`)](https://motion3d.dev/create/) · [3D Website Guide](https://motion3d.dev/learn/how-to-build-a-3d-website/) · [Full Directory](docs/motion3d-directory.md) · [中文速览](#中文速览)

</div>

---

> **Transparency Note:** This community list is maintained by **[Motion3D (motion3d.dev)](https://motion3d.dev)** — a browser AI 3D website builder ([`/create/`](https://motion3d.dev/create/), ~40s live `*.motion3d.site` sandbox + clean Three.js source ZIP export + WebCodecs 1080p MP4) and 60fps 3D/video asset library (`119+` open-preview 3D blueprints & `309+` video skills). Independent community showcases and open-source projects make up **60%+** of this curated list (`53` third-party resources vs. `34` curated maintainer items). Maintainer-authored starters, tools, and showcases are explicitly tagged `(Maintainer · ...)` and organized by Motion3D's 5 Pillars; the complete catalog lives separately in [`docs/motion3d-directory.md`](docs/motion3d-directory.md). Community PRs for high-craft live 3D sites and OSS tools are warmly welcomed — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Award-Winning Live 3D & WebGL Websites](#award-winning-live-3d--webgl-websites)
- [Core 3D Web Engines & Framework Bindings](#core-3d-web-engines--framework-bindings)
- [Shaders, Scroll & Kinetic Motion](#shaders-scroll--kinetic-motion)
- [AI Coding Agent 3D & Video Skills](#ai-coding-agent-3d--video-skills)
- [Motion3D 5-Pillar Showcase & Free MIT Starters](#motion3d-5-pillar-showcase--free-mit-starters)
  - [1. 3D Websites (`/templates/` — 40 Works)](#1-3d-websites-templates--40-works)
  - [2. Sections (`/sections/` — 35 Works)](#2-sections-sections--35-works)
  - [3. Components (`/components/` — 16 Works)](#3-components-components--16-works)
  - [4. Scenes & Shaders (`/scenes-shaders/` — 23 Works)](#4-scenes--shaders-scenes-shaders--23-works)
  - [5. Video Skills, MIT Design Skills & Browser Tools (`/skills/` 309 + `/tools/` 11 + `/assets/agent-skills/` 8)](#5-video-skills-mit-design-skills--browser-tools-skills-309--tools-11--assetsagent-skills-8)
- [Performance, Profiling & Asset Pipelines](#performance-profiling--asset-pipelines)
- [Road to 50+50 Community Unlock Vote](#road-to-5050-community-unlock-vote)
- [中文速览](#中文速览)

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
- [Egor Galiy Portfolio](https://egor.digital) — Design engineer portfolio of Egor Galiy that opens on a live Three.js/WebGL portrait you can drag to rotate, followed by selected cases.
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
- [claude-motion-mcp-starter](https://github.com/tengbot/claude-motion-mcp-starter) — MIT MCP server and Claude skill for planning 60fps HTML-to-MP4 motion graphics with a live preview at [nene.video/claude-motion](https://nene.video/claude-motion).
- [motion3d-skills](https://github.com/maomyu/motion3d-skills) *(Maintainer · Free MIT · `v3.3.0`)* — Offline starter skills (3 HTML-to-MP4 video skills + 1 WebGL2 shader + 8 MIT design & 3D craft skills) and Taxonomy v2.1 router to 53 free MIT assets.
- [motion3d-mcp](https://github.com/maomyu/motion3d-mcp) *(Maintainer · Free MIT · `v2.4.0`)* — Official MCP server (`motion3d-mcp@2.4.0`, 16 composable tools + OAuth 2.1 `login` + local BT.709 Video MCP `/video-mcp/`) for catalog search, granular file reads, cross-framework integration plans, and zero-key install of 53 free MIT assets across 424 live works & skills.
- [Motion3D Official Shadcn Registry (`@motion3d`)](https://ui.shadcn.com/r/registries.json) *(Maintainer · Free MIT)* — Official Shadcn registry namespace (`npx shadcn@latest add @motion3d/<slug>` · [catalog](https://motion3d.dev/r/registry.json)) serving 26 standalone 60fps 3D/WebGL2 & WebGPU/TSL starter blocks (12 works + 14 TSL shaders).

---

## Motion3D 5-Pillar Showcase & Free MIT Starters

Curated highlights maintained by [Motion3D](https://motion3d.dev) (`v3.3.0`) organized across its **5+1 Taxonomy v2.1 Pillars** (`424` verified assets = `115` 3D works [12 Free MIT + 103 Pro; 39 open watermark-free previews] + `309` Video Skills [41 Free MIT + 268 Pro] = `53` Free MIT, plus `26` Free `@motion3d` Shadcn blocks, `8` Free MIT Design & 3D Craft Skills, and `11` free zero-login browser 3D tools). Every free MIT block installs anonymously via `npx shadcn@latest add @motion3d/<slug>` or `motion3d-mcp@2.4.0`. Browse all 115 works and 41 free video skills in [`docs/motion3d-directory.md`](docs/motion3d-directory.md), or explore [3D E-Commerce Hubs](https://motion3d.dev/ecommerce/), [Stack Comparisons](https://motion3d.dev/compare/), and the [2026 3D E-Commerce Performance Benchmark](https://motion3d.dev/benchmarks/3d-ecommerce-performance-2026/).

<table>
  <tr>
    <td align="center" width="25%">
      <a href="https://motion3d.dev/works/stratum-echo/"><img src="https://motion3d.dev/media/stratum-echo/cover.webp" width="210" alt="Stratum Echo" /></a><br />
      <b>Stratum Echo</b><br />
      <sub>Free MIT · Sections / Hero</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://motion3d.dev/works/dither-tide/"><img src="https://motion3d.dev/media/dither-tide/cover.webp" width="210" alt="Dither Tide" /></a><br />
      <b>Dither Tide</b><br />
      <sub>Free MIT · Scenes & Shaders</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://motion3d.dev/works/solaia-louvre/"><img src="https://motion3d.dev/media/solaia-louvre/cover.webp" width="210" alt="Solaia Louvre" /></a><br />
      <b>Solaia Louvre</b><br />
      <sub>Free MIT · Components</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://motion3d.dev/skills/code-diff-devtool-launch/"><img src="https://motion3d.dev/media/skills/code-diff-devtool-launch/cover.webp" width="210" alt="Code Diff Devtool Launch" /></a><br />
      <b>Code Diff Launch</b><br />
      <sub>Free MIT · 16:9 Video Skill</sub>
    </td>
  </tr>
</table>

### 1. 3D Websites (`/templates/` — 40 Works)

Full multi-section 3D flagship websites across `full-website` (9), `ecommerce-store` (18), `portfolio-studio` (5), and `scroll-film` (8) — [Browse Hub](https://motion3d.dev/templates/) · [3D E-Commerce Hub](https://motion3d.dev/ecommerce/) · [All Works](docs/motion3d-directory.md):

- [Heliomesh — Photonic Stream Compute AI Flagship](https://motion3d.dev/works/heliomesh/) ([Live](https://motion3d.dev/preview/heliomesh/index.html)) *(Maintainer · Showcase · `full-website`)* — Dark obsidian AI photonic compute website uniting a WebGL amber volumetric light beam, isometric 3D wireframe nodes, and enterprise bento.
- [Bréva — Alpine Botanical Extrait Flagship Store](https://motion3d.dev/works/breva/) ([Live](https://motion3d.dev/preview/breva/index.html)) *(Maintainer · Showcase · `ecommerce-store`)* — Luxury 3D glass fragrance flagship pairing refractive amber extrait rendering, interactive scent notes, and a 60fps zero-fee cart experience.
- [Cyclorama Pavilion — 360° 3D Rotunda Digital Gallery](https://motion3d.dev/works/cyclorama-hall/) ([Live](https://motion3d.dev/preview/cyclorama-hall/index.html)) *(Maintainer · Showcase · `portfolio-studio`)* — 360-degree cylindrical 3D digital gallery descending from an overhead screen well to an eye-level rotunda with 6 interactive screens.
- [KINETA K-01 — Dual-Output 4K Cinema & 3D Compute Monolith](https://motion3d.dev/works/monolith-cinema-launch/) ([Live](https://motion3d.dev/preview/monolith-cinema-launch/index.html)) *(Maintainer · Showcase · `scroll-film`)* — Dual-output Three.js scroll-film flagship with deterministic `seek(t)` camera choreography, interactive orbit Take Control, and 4K MP4 cinema export.

### 2. Sections (`/sections/` — 35 Works)

Drop-in 3D heroes, scroll acts, product stages, and WebGL footers across `hero-section` (21), `scroll-section` (4), `product-stage` (8), and `interactive-footer` (2) — [Browse Hub](https://motion3d.dev/sections/) · [All Works](docs/motion3d-directory.md):

- [Stratum — Abyssal 3D Bathymetric Crystal Hero](https://motion3d.dev/works/stratum-echo/) ([Live](https://motion3d.dev/preview/stratum-echo/index.html)) *(Maintainer · Free MIT · `hero-section`)* — Abyssal dark-teal Three.js hero pairing a damped faceted glass crystal core over a crosshair grid with a live 20fps wireframe sonar card.
- [VELOUR SILK — Real-Time WebGPU Neural Cloth Hero](https://motion3d.dev/works/neural-silk-hero/) ([Live](https://motion3d.dev/preview/neural-silk-hero/index.html)) *(Maintainer · Free MIT · `hero-section`)* — Dual WebGPU WGSL Compute + WebGL2 XPBD hanging silk hero with cursor collision physics and zero-dependency MIT source.
- [Bronze Vault — 160K Point-Cloud Museum Exhibition](https://motion3d.dev/works/bronze-vault/) *(Maintainer · Showcase · `scroll-section`)* — Nocturnal museum hero rendering a 160,000-particle bronze bust with elastic cursor dispersion, dual-color nebula breakup, and rotation.
- [Korvik C-09 — Interactive 3D Exploded Chronometer UI](https://motion3d.dev/works/korvik-c09/) *(Maintainer · Showcase · `product-stage`)* — 9-layer coaxial 3D exploded optical lens and chronometer stage in Three.js with damped scroll disassembly, SVG callouts, and orbit view.

### 3. Components (`/components/` — 16 Works)

Modular 3D UI cards, tactile micro-interactions, spatial showcases, and telemetry consoles across `3d-ui` (4), `micro-interaction` (3), `navigation-layout` (3), and `data-hud` (6) — [Browse Hub](https://motion3d.dev/components/) · [All 16 Works](docs/motion3d-directory.md):

- [Solaia — Architectural Louvre Dimmer](https://motion3d.dev/works/solaia-louvre/) ([Live](https://motion3d.dev/preview/solaia-louvre/index.html)) *(Maintainer · Free MIT · `micro-interaction`)* — Tactile architectural louvre dimmer where dragging a ceramic toggle rotates 9 blinds and sweeps diagonal atrium sunlight to dusk.
- [Cairn — Tactile Celadon Vault Seal Pill](https://motion3d.dev/works/cairn-seal/) ([Live](https://motion3d.dev/preview/cairn-seal/index.html)) *(Maintainer · Free MIT · `micro-interaction`)* — Celadon-ceramic soft-skeuomorphic pill control featuring a 5-stage directional spring state machine and recessed progress sweep.
- [Maren — Architectural Practice Treasury Desk](https://motion3d.dev/works/maren-desk/) ([Live](https://motion3d.dev/preview/maren-desk/index.html)) *(Maintainer · Free MIT · `data-hud`)* — Swiss minimalist Bento treasury dashboard with warm alabaster floating surfaces, vermilion accents, and tactile 2px elevation physics.
- [TACTILE DOCK — Spatial 3D Gaussian Instrument Shelf](https://motion3d.dev/works/tactile-3d-dock/) ([Live](https://motion3d.dev/preview/tactile-3d-dock/index.html)) *(Maintainer · Free MIT · `navigation-layout`)* — Spatial 3D glass dock with spring magnification physics and tactile micro-interactions, installable via `@motion3d` Shadcn CLI.
- [Solstice Prism — 3D Holographic Foil Collector Card](https://motion3d.dev/works/solstice-prism/) *(Maintainer · Showcase · `3d-ui`)* — Interactive 3D holographic metallic foil collector card with a thin-film diffraction shader, damped pointer tilt, and 180-degree flip.

### 4. Scenes & Shaders (`/scenes-shaders/` — 23 Works)

Standalone interactive 3D worlds, WebGL2/GLSL & WebGPU/TSL shaders, and 10–12s ambient loops across `3d-scene` (10), `webgl-shader` (8), and `ambient-background` (5) — [Browse Hub](https://motion3d.dev/scenes-shaders/) · [WebGPU & TSL Lab (14 Free MIT Blocks)](https://motion3d.dev/tech/webgpu-tsl/) · [All Works](docs/motion3d-directory.md):

- [Dither Tide — 4-Color Ordered Dither Fluid Shader](https://motion3d.dev/works/dither-tide/) ([Live](https://motion3d.dev/preview/dither-tide/index.html)) *(Maintainer · Free MIT · `webgl-shader`)* — Full-screen WebGL2 domain-warped FBM fluid shader quantized through a screen-locked 4x4 Bayer matrix in a 4-color thermal palette.
- [Swell Optics — Halftone Swell 45° Fluid WebGL2 Shader](https://motion3d.dev/works/halftone-swell/) ([Live](https://motion3d.dev/preview/halftone-swell/index.html)) *(Maintainer · Free MIT · `webgl-shader`)* — Zero-dependency 45-degree lithographic halftone fluid wave WebGL2 shader with pointer gravity ripples and light/dark polarity toggle.
- [Pelagic Glass — Subsurface Caustics WebGL2 Shader](https://motion3d.dev/works/pelagic-glass/) ([Live](https://motion3d.dev/preview/pelagic-glass/index.html)) *(Maintainer · Free MIT · `ambient-background`)* — Seamless 10-second WebGL2 subsurface water caustics and optical refraction shader with liquid ridges and spring-damped pointer ripples.
- [Noctis Loom — Harmonic Silk Ribbon WebGL2 Shader](https://motion3d.dev/works/noctis-loom/) ([Live](https://motion3d.dev/preview/noctis-loom/index.html)) *(Maintainer · Free MIT · `ambient-background`)* — Seamless 10-second WebGL2 harmonic silk shader weaving 40 anti-aliased pearlescent violet-to-amber filaments across deep obsidian.
- [Nocturne Veil — 35mm Film-Grain Aurora Mesh Shader](https://motion3d.dev/works/nocturne-veil/) ([Live](https://motion3d.dev/preview/nocturne-veil/index.html)) *(Maintainer · Free MIT · `ambient-background`)* — Seamless 12-second WebGL2 35mm film-grain aurora mesh shader orbiting four warm Gaussian light fields across obsidian with zero banding.
- [Chroma Nocturne — Iridescent Liquid Obsidian WebGL Orb](https://motion3d.dev/works/chroma-nocturne/) *(Maintainer · Showcase · `3d-scene`)* — Fullscreen WebGL2 liquid-obsidian iridescent orb with 10s periodic 4D noise morphing, thin-film Fresnel rims, and cursor attraction.

### 5. Video Skills, MIT Design Skills & Browser Tools (`/skills/` 309 + `/tools/` 11 + `/assets/agent-skills/` 8)

Deterministic HTML-to-MP4 Agent Skills across `commercial` (208: `launch-film` 63, `ui-demo` 64, `brand-ident` 38, `social-short` 43) and `editorial-craft` (101: `explainer` 46, `motion-craft` 37, `shot-pack` 18), plus 11 free zero-login browser 3D generators and 8 free MIT Design & 3D Craft Skills — [Video Skills Hub](https://motion3d.dev/skills/) · [41 Free MIT Skills](https://motion3d.dev/skills/free/) · [11 Browser Tools](https://motion3d.dev/tools/) · [8 MIT Design Skills](https://motion3d.dev/assets/agent-skills/):

- [Code Diff Devtool Launch](https://motion3d.dev/skills/code-diff-devtool-launch/) *(Maintainer · Free MIT · `commercial` / `ui-demo`)* — 20s 16:9 architectural devtool launch film with floating charcoal terminal morph, live code-diff workbench, and minimalist proof cards.
- [Vertical Velocity Sting](https://motion3d.dev/skills/vertical-velocity-sting/) *(Maintainer · Free MIT · `commercial` / `social-short`)* — 12s 9:16 high-key vertical UI micro-choreography sting with macro card push-ins, kinetic counters, aligned navs, and cursor popovers.
- [3D Turbine Cutaway & Exploded Hardware](https://motion3d.dev/skills/turbine-cutaway-exploded-view/) *(Maintainer · Free MIT · `commercial` / `launch-film`)* — 18s 16:9 3D aerospace propulsion film moving from wing nacelle cutaway through coaxial dual-spool shafts to full axial disassembly.
- [Acoustic Waveform Reveal](https://motion3d.dev/skills/acoustic-waveform-reveal/) *(Maintainer · Free MIT · `commercial` / `brand-ident`)* — 20s 16:9 warm-cream and charcoal brand ident pairing a reactive terracotta waveform disc with crisp editorial serif confirmations.
- [Satellite Atomic Clock & Trilateration Explainer](https://motion3d.dev/skills/satellite-trilateration-explainer/) *(Maintainer · Free MIT · `editorial-craft` / `explainer`)* — 15s 16:9 science explainer alternating deep-space and archival paper scenes across atomic clock ticks and three-sphere trilateration.
- [3D Voxel Terrain Wave & Particle Galaxy](https://motion3d.dev/skills/voxel-terrain-galaxy-reel/) *(Maintainer · Free MIT · `editorial-craft` / `motion-craft`)* — 15s 16:9 procedural 3D motion-craft reel combining extruded kinetic type, crimson voxel shockwaves, orbital rings, and particle galaxy.
- [3D Camera Pre-vis Generator](https://motion3d.dev/tools/3d-camera-previs/) *(Maintainer · Free Tool)* — Zero-login 24fps Clean Clay, Linear Depth & View Normal H.264 MP4 generator + 18 ComfyUI r180+ scripts for Seedance, ComfyUI & Kling.
- [AI 3D to 1MB WebGPU Studio (GLB)](https://motion3d.dev/tools/glb-viewer-and-compressor/) *(Maintainer · Free Tool)* — Compress 15–40 MB Tripo/Meshy/Hunyuan3D GLBs under 1 MB WebP with `.bake` studio radiosity and 6s turntable MP4 export.
- [4K Cinema Recorder & 9 More Local 3D Tools](https://motion3d.dev/tools/) *(Maintainer · 11 Free Tools)* — WebCodecs 4K H.264 MP4 recorder, Neural Cloth Hero Lab, 3DGS Bubble Portal Builder, WebGL Hero Generator, 3D Showcase Mockup, VFX Flipbook, Shopify Embed, Configurator & TCO Calculator.
- [8 Free MIT Design & 3D Craft Agent Skills](https://motion3d.dev/assets/agent-skills/) *(Maintainer · Free MIT)* — `threejs-60fps-craft`, `threejs-dual-cinema`, `webgpu-tsl-blocks`, `ai-glb-to-webgpu`, `neural-cloth-physics`, `extract-design-md`, `web-taste-100-audit`, and `image-to-3d-hero` for Claude Code, Cursor & Codex.

> Explore all **115 live 3D works** and **41 free MIT video skills** in [`docs/motion3d-directory.md`](docs/motion3d-directory.md), or install free MIT starters via `npx skills add maomyu/motion3d-skills` and `claude mcp add motion3d -- npx -y motion3d-mcp` (`motion3d-mcp@2.4.0`, 16 tools + OAuth 2.1 + local Video MCP `/video-mcp/`).

---

## Performance, Profiling & Asset Pipelines

Essential tools for keeping real-time WebGL2/WebGPU sites locked at 60fps across desktop and mobile:

- [Spector.js](https://github.com/BabylonJS/Spector.js) — Browser extension and library for capturing single WebGL frames, inspecting draw calls, uniforms, and bound textures.
- [r3f-perf](https://github.com/utsuboco/r3f-perf) — Real-time performance HUD monitoring GPU time, FPS, shader programs, geometries, and draw calls in React Three Fiber.
- [stats-gl](https://github.com/RenaudRohlinger/stats-gl) — Lightweight FPS, CPU, and GPU timing monitor supporting both WebGL2 and WebGPU canvases.
- [KTX-Software](https://github.com/KhronosGroup/KTX-Software) — Official Khronos tooling for creating GPU-compressed KTX2/Basis Universal textures that drastically reduce VRAM usage.
- [Motion3D GLB Viewer & Compressor](https://motion3d.dev/tools/glb-viewer-and-compressor/) *(Maintainer · Free Tool)* — Zero-upload browser `.glb` performance grader (triangle/draw-call/VRAM budgets) with WebP/JPEG texture compression.
- [2026 3D E-Commerce Performance & TCO Lab Benchmark](https://motion3d.dev/benchmarks/3d-ecommerce-performance-2026/) *(Maintainer · Open Data)* — Reproducible Playwright Mobile 4G telemetry comparing self-hosted Three.js storefronts against `<model-viewer>` and SaaS configurators ([JSON dataset](https://motion3d.dev/benchmarks/3d-ecommerce-performance-2026/dataset.json)).

---

## Road to 50+50 Community Unlock Vote

As community adoption grows, Motion3D permanently unlocks additional MIT-licensed 3D works and Video Skills across all 5 Pillars at each milestone (`53 / 100` live today):

| Milestone | Star Target | Free 3D Works | Free Video Skills | Total Free (MIT) | Status |
|---|---|---:|---:|---:|---|
| **Stage 2 (Live Now)** | Current (`115 + 309 = 424` live + `26` Shadcn + `11` tools + `8` craft skills) | **12** | **41** | **53** | **Live** |
| **Milestone 1** | `300 ★` | **18** | **42** | **60** | Next |
| **Milestone 2** | `1,000 ★` | **30** | **45** | **75** | Planned |
| **Milestone 3** | `2,500 ★` | **50** | **50** | **100** | Goal |

Review the 5-Pillar candidate nominations and voting guide in [`docs/pinned-issue-road-to-50-50.md`](docs/pinned-issue-road-to-50-50.md) and vote in [GitHub Issues](https://github.com/maomyu/awesome-3d-ai-websites/issues).

---

## 中文速览

**`awesome-3d-ai-websites`** 是一份面向 3D Web 开发者与 AI 编程智能体（Claude Code、Cursor、Codex、Antigravity、OpenClaw）的社区精选清单：

- **坚持社区生态平衡（60.9% 独立开源与顶级标杆）**：收录 Bruno Simon、Lusion、Active Theory、Igloo Inc.、Codrops、Shadertoy、Three.js、React Three Fiber、Drei、TresJS、OGL、GSAP、Lenis、Lygia、Remotion、HyperFrames、BlenderMCP 等 **53 项** 独立社区标杆、引擎、着色器与性能工具。
- **按五大支柱重组的维护方（[Motion3D](https://motion3d.dev/zh/) `v3.3.0`）免费起步包**：按 **3D 整站（40）** · **首屏与区块（35）** · **交互组件（16）** · **场景与着色器（24）** · **视频 Skills（309）、8 套免费 MIT 设计与 3D 工艺 Skills 与 11 款免费在线 3D 工具** 清晰呈现，含 12 款永久免费 MIT 3D 源码 + 26 套官方 `@motion3d` Shadcn/TSL 区块（含 14 套 WebGPU+TSL）与 41 款免费 HTML-to-MP4 视频技能（合计 53 款永久免费 MIT 核心商用资产，适配 `motion3d-mcp@2.4.0` 16 工具 + OAuth 2.1 + 本地 Video MCP `/video-mcp/`）；完整 115 套 3D 作品与 41 套免费视频技能目录见 [`docs/motion3d-directory.md`](docs/motion3d-directory.md)。
- **欢迎提交 PR 与社区投票**：欢迎补充优质 3D 开源网站/工具（见 [CONTRIBUTING.md](CONTRIBUTING.md)），也欢迎参考 [`docs/pinned-issue-road-to-50-50.md`](docs/pinned-issue-road-to-50-50.md) 为下一批 MIT 免费解锁作品投票。

---

## License

Licensed under the [MIT License](LICENSE).
