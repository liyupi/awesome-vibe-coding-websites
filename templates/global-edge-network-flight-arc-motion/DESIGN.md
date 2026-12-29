---
name: "Global Edge Network Flight Arc Motion"
rounded: "full"
colors:
  deep_midnight_stage: "#060A12"
  aurora_horizon_glow: "#0B1A2A"
  continent_matrix_slate: "#273A57"
  active_corridor_blue: "#456B9B"
  luminous_emerald_arc: "#10B981"
  electric_cyan_beam: "#22D3EE"
  photon_core_white: "#E6FFFA"
  midnight_glass_hud: "#0C1422"
  technical_graticule_border: "#1D2D44"
  crisp_cloud_ink: "#F1F5F9"
typography:
  executive_keynote_lockup_region_callout_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  popover_controls_presets_secondary_labels: { family: "Inter", weights: [400, 500, 600] }
  tabular_p99_latency_readouts_coordinates_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep midnight (#060A12) stage with zero page scroll and zero permanent top/side/bottom navigation bars. On 1440x900 desktop, the dot-matrix world map with sweeping emerald and cyan Bezier arcs spans ~88% width centered inside crisp keynote framing, anchored by a subtle top-left brand/headline lockup, a subtle top-right live packet throughput badge, and 3 balanced glassmorphic regional p99 latency cards cleanly aligned along the bottom rail; on 9:16 and 390x844 mobile, the dot-matrix map fits edge-to-edge cleanly in the upper focal area while the 3 latency cards sit neatly below with >= 72px bottom safe clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "12px precision corners on the three glassmorphic regional latency cards and subtle corner HUD pills; 999px full circular glowing hub beacons, sonar ping rings, and bottom-right floating action capsule; 16px on the Controls/Export popover; 10px on segmented switches, inputs, and code tabs."
---

# Global Edge Network Flight Arc Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep midnight (#060A12) 60fps deterministic executive keynote motion block showcasing a crisp procedural dot-matrix world map with luminous emerald (#10B981) and electric cyan (#22D3EE) animated quadratic Bezier traffic flight arcs pulsing across five fictional edge PoP hubs (Zurich, Tokyo, Austin, Singapore, Stockholm). Crucially, the entire crisp dot-matrix world map, all five illuminated hub beacons, active mid-flight Bezier arcs with incandescent comet packets, concentric arrival sonar ping ripples, and three sleek tabular regional p99 latency cards ([CARD_1] 'ZURICH · 11ms', [CARD_2] 'TOKYO · 16ms', [CARD_3] 'AUSTIN · 21ms') are ALREADY fully visible, crisp, balanced, and luminous right from t = 0.00s across a seamless 8.0-second loop driven by window.__vfSeek(t). Paired with gesture-gated procedural Web Audio sonar ping chimes (with mute toggle), live network customization, offline 60fps WebM and 2x PNG export, and live multi-engine code export. On initial load, only the live 60fps global infrastructure stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Cloud infrastructure founders, DevRel teams, fintech network architects, and keynote presentation producers creating authoritative low-latency global routing loops and launch visuals.
- Tone: Sleek, executive-keynote, luminous, technical, and authoritative — deep midnight slate illuminated by crisp dot-matrix cartography, emerald and electric cyan packet arcs, and surgical tabular latency metrics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Midnight Stage** `#060A12` — Full-bleed 100dvh keynote canvas backdrop and deep obsidian outer framing
- **Aurora Horizon Glow** `#0B1A2A` — Soft radial deep-teal aurora atmospheric wash illuminating behind the global dot-matrix landmass
- **Continent Matrix Slate** `#273A57` — Crisp high-legibility procedural world map landmass dots visible across all continents from frame 0
- **Active Corridor Blue** `#456B9B` — Subtly brightened continent dots surrounding active regional hubs and live routing corridors
- **Luminous Emerald Arc** `#10B981` — Primary animated quadratic Bezier global flight arcs, hub beacons, and healthy p99 latency status dots
- **Electric Cyan Beam** `#22D3EE` — Secondary counter-flowing Bezier routing arcs, luminous packet comet tails, and sonar ping ripple rings
- **Photon Core White** `#E6FFFA` — Incandescent flying packet comet heads and inner glowing city pin cores
- **Midnight Glass HUD** `#0C1422` — Translucent glassmorphic regional latency telemetry cards, collapsed bottom-right capsule, Controls popover, and Code drawer
- **Technical Graticule Border** `#1D2D44` — Fine 1px coordinate graticule hairlines, subtle map frame brackets, and glass telemetry card borders
- **Crisp Cloud Ink** `#F1F5F9` — High-contrast keynote headline, region names, and crisp tabular p99 millisecond figures

## Typography
- **Executive Keynote Lockup & Region Callout Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Popover Controls, Presets & Secondary Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular p99 Latency Readouts, Coordinates & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep midnight (#060A12) stage with zero page scroll and zero permanent top/side/bottom navigation bars. On 1440x900 desktop, the dot-matrix world map with sweeping emerald and cyan Bezier arcs spans ~88% width centered inside crisp keynote framing, anchored by a subtle top-left brand/headline lockup, a subtle top-right live packet throughput badge, and 3 balanced glassmorphic regional p99 latency cards cleanly aligned along the bottom rail; on 9:16 and 390x844 mobile, the dot-matrix map fits edge-to-edge cleanly in the upper focal area while the 3 latency cards sit neatly below with >= 72px bottom safe clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D executive cartographic telemetry visualization on deep midnight (#060A12): accurate ~96x46 dot-matrix world landmass projection, faint technical latitude/longitude graticule lines, five illuminated edge PoP hub pins with clean non-overlapping city label badges (Zurich, Tokyo, Austin, Singapore, Stockholm), elevated quadratic Bezier flight curves with glowing emerald and electric cyan comet heads, concentric sonar ping waves, and three frosted midnight-glass regional p99 latency cards. Zero external map tiles, zero GeoJSON fetches, zero bitmaps, and zero real vendor logos.

## Shapes
- Border radius: 12px precision corners on the three glassmorphic regional latency cards and subtle corner HUD pills; 999px full circular glowing hub beacons, sonar ping rings, and bottom-right floating action capsule; 16px on the Controls/Export popover; 10px on segmented switches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Midnight 60fps Global Edge Flight Arc Stage (Fixed 100vw x 100dvh deep midnight (#060A12) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 mobile (with >= 72px bottom safe clearance above the compact floating capsule on mobile) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px tall and compact icon-only width on 390x844 mobile with zero horizontal overflow.)
- On-Demand Network Controls & Export Popover (Fixed bottom-16 right-4 z-40 midnight glass panel (bg-[#0C1422]/96 backdrop-blur-2xl border border-[#1D2D44] rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#080E19]/96 backdrop-blur-2xl border-l border-[#1D2D44] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep midnight (#060A12) 100dvh stage must center the global edge map and latency cards at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER start on a blank, dark, or empty map frame during t = 0.00s–0.80s: the crisp dot-matrix world map, all 5 glowing edge hubs, active emerald/cyan Bezier flight arcs, and 3 regional p99 latency cards MUST already be fully rendered and luminous right at t = 0.00s.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real cloud provider or CDN trademarks or competitors (no Cloudflare, AWS, Vercel, Fastly, Akamai, Fly.io, Google Cloud, Azure), and never display any calendar dates or years anywhere.
- Don't: No backend, remote GeoJSON fetches, map tile APIs, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, zero overlapping city pin labels, and >= 72px bottom safe clearance above the compact floating capsule on 390x844 mobile.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderEdgeNetworkFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every Bezier packet position, comet trail tail, concentric ping ring, and subtle tabular p99 jitter is 100% reproducible.
- IMMEDIATE FULL-BEAUTY HERO OPENING AT FRAME 0: At t = 0.00s, the entire procedural dot-matrix world map, subtle coordinate graticule, all 5 glowing edge PoP beacons (Zurich, Tokyo, Austin, Singapore, Stockholm), 3 crisp regional p99 latency cards, and staggered mid-flight Bezier traffic arcs with luminous comet packets are ALREADY 100% visible and active—zero black fade-in, zero empty map state.
- Continuous staggered Bezier flight arc choreography: 7 global bidirectional corridors (Austin <-> Zurich, Zurich <-> Stockholm, Zurich <-> Singapore, Singapore <-> Tokyo, Tokyo <-> Austin, Austin <-> Singapore, Stockholm <-> Tokyo) launch smooth quadratic Bezier packet streams on deterministic modular phases so 3–4 glowing emerald (#10B981) and electric cyan (#22D3EE) comet heads with tapered additive trails are always gliding gracefully across the globe at any instant t.
- Expanding concentric sonar ping ripples and hub heartbeat: whenever a flying photon packet reaches its destination edge hub (e.g. Zurich, Tokyo, Singapore, Austin, Stockholm), 2 concentric circular radar rings expand smoothly outward over 1.2s with quadratic alpha fade while the hub pin flares gently and the matching bottom latency card highlights its emerald edge rim with subtle deterministic tabular variance (e.g. 11.2ms -> 10.9ms -> 11.1ms).
- Subtle atmospheric aurora drift: a slow breathing radial teal-cyan aurora bloom drifts gently across the midnight horizon behind the dot-matrix continents to add rich depth without washing out contrast; under prefers-reduced-motion: reduce, pause deterministically at peak balanced mid-flight showcase frame (t = 1.40s) with active arcs and ripples frozen cleanly while scrubbing, presets, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D executive cartographic telemetry visualization on deep midnight (#060A12): accurate ~96x46 dot-matrix world landmass projection, faint technical latitude/longitude graticule lines, five illuminated edge PoP hub pins with clean non-overlapping city label badges (Zurich, Tokyo, Austin, Singapore, Stockholm), elevated quadratic Bezier flight curves with glowing emerald and electric cyan comet heads, concentric sonar ping waves, and three frosted midnight-glass regional p99 latency cards. Zero external map tiles, zero GeoJSON fetches, zero bitmaps, and zero real vendor logos.

## Tone
Sleek, executive-keynote, luminous, technical, and authoritative — deep midnight slate illuminated by crisp dot-matrix cartography, emerald and electric cyan packet arcs, and surgical tabular latency metrics.

---
— Prompt by VibeFather · https://vibefather.ai/t/global-edge-network-flight-arc-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
