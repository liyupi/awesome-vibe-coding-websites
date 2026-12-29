---
name: "Cyberpunk HUD Glitch Title Motion"
rounded: "none"
colors:
  deep_carbon_void: "#07080D"
  tactical_visor_slate: "#0D111C"
  reticle_grid_navy: "#162033"
  tactical_cyan: "#00F0FF"
  signal_magenta: "#FF2A85"
  plasma_white: "#F1F7FF"
  telemetry_steel: "#7D93B2"
  system_lock_lime: "#39FF88"
typography:
  primary_tactical_cyberpunk_title_core: { family: "Space Grotesk", weights: [600, 700] }
  slash_status_tag_rolling_coordinates_bracket_codes_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 700] }
  controls_popover_inputs_palettes_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep carbon (#07080D) stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the chamfered 45-degree tactical HUD visor sits dead-center occupying ~82% width x ~68% height: clean corner cyan/magenta L-brackets with 45-degree bevels enclose the spacious dark slate title chamber ('NEURAL CORE // ONLINE' centered horizontally with generous breathing margin), while compact single-line telemetry coordinate rails sit cleanly along the top-left, top-right, bottom-left, and bottom-right outer chamfer tracks with zero overlap. On 9:16 and 390x844 portrait mobile, the HUD visor reflows into a crisp centered vertical tactical reticle (~90% width x ~66% height, vertically balanced with >= 72px bottom safe clearance above the collapsed capsule) stacking '[TITLE_MAIN]' above '[STATUS_TAG]' cleanly with >= 12px monospace telemetry rails and zero horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "0px hard chamfered 45-degree octagonal cuts on the tactical HUD visor frame, targeting brackets, and inner telemetry bars (signature cyberpunk beveled geometry); 999px full-pill corners on the bottom-right floating action capsule; 14px crisp corners on the dark carbon Controls/Export popover; 8px on palette swatches, inputs, and code tabs."
---

# Cyberpunk HUD Glitch Title Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep carbon (#07080D) 60fps deterministic Cyberpunk HUD glitch title sting featuring chamfered 45-degree tactical cyan (#00F0FF) and signal magenta (#FF2A85) targeting brackets framing a razor-sharp grotesque and monospace title ('[TITLE_MAIN] [STATUS_TAG]', default 'NEURAL CORE // ONLINE'). At t = 0.00s, the tactical HUD targeting frame, corner 45-degree chamfer brackets, crisp Plasma White title lettering, faint background reticle grid, and live coordinate telemetry rails are ALREADY locked, balanced, and unmistakably legible—never blank, unlit, or scrambled beyond recognition. Over a seamless 7.2-second deterministic loop exposed via window.__vfSeek(t), luminous horizontal cyan laser scan-beam sweeps glide across the visor, controlled deterministic chromatic RGB split pulses kick brief crisp cyan/magenta micro-slices while keeping the core white title effortlessly readable, and live rolling azimuth/vector telemetry counters stay 100% consistent with the active lock-on state. On initial load, only the live 60fps Cyberpunk HUD stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: AI launch marketers, sci-fi creators, game studios, cybersecurity keynotes, and developer tool founders building high-impact tech title stings.
- Tone: High-craft tactical sci-fi precision — deep carbon black void, surgical neon cyan and signal magenta edge lighting, disciplined chromatic glitch micro-pulses, and military-grade telemetry clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Carbon Void** `#07080D` — Full-bleed 100dvh darkroom carbon stage with subtle depth vignette
- **Tactical Visor Slate** `#0D111C` — Chamfered 45-degree central HUD backing plate creating crisp separation behind typography
- **Reticle Grid Navy** `#162033` — Precision 1px background crosshair matrix, subtle scanline pitch, and framing tick rules
- **Tactical Cyan** `#00F0FF` — Primary 45-degree chamfered corner targeting brackets, horizontal laser scan beam, status tag, and left RGB split channel
- **Signal Magenta** `#FF2A85` — Secondary perimeter lock accents, right RGB chromatic pulse channel, and active popover highlight
- **Plasma White** `#F1F7FF` — High-contrast razor-sharp core lettering for the primary HUD title guaranteeing effortless readability
- **Telemetry Steel** `#7D93B2` — Secondary azimuth coordinates, vector scale ticks, and technical bracket labels
- **System Lock Lime** `#39FF88` — Crisp live HUD lock indicator dot and Code Drawer copied check confirmation

## Typography
- **Primary Tactical Cyberpunk Title Core** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Slash Status Tag, Rolling Coordinates, Bracket Codes & Code Drawer** — JetBrains Mono (OFL), weights 400/500/700. Self-host the font files.
- **Controls Popover Inputs, Palettes & Capsule Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep carbon (#07080D) stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the chamfered 45-degree tactical HUD visor sits dead-center occupying ~82% width x ~68% height: clean corner cyan/magenta L-brackets with 45-degree bevels enclose the spacious dark slate title chamber ('NEURAL CORE // ONLINE' centered horizontally with generous breathing margin), while compact single-line telemetry coordinate rails sit cleanly along the top-left, top-right, bottom-left, and bottom-right outer chamfer tracks with zero overlap. On 9:16 and 390x844 portrait mobile, the HUD visor reflows into a crisp centered vertical tactical reticle (~90% width x ~66% height, vertically balanced with >= 72px bottom safe clearance above the collapsed capsule) stacking '[TITLE_MAIN]' above '[STATUS_TAG]' cleanly with >= 12px monospace telemetry rails and zero horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D deep-carbon (#07080D) tactical cyberpunk HUD interface: 45-degree chamfered neon cyan (#00F0FF) and signal magenta (#FF2A85) corner targeting brackets, hairline reticle grid, subtle fine CRT scanline texture, bounded RGB chromatic split ghost passes, glowing laser scan beam, and live rolling monospace coordinate readouts. Zero external glitch overlays, stock footage, or real game trademarks.

## Shapes
- Border radius: 0px hard chamfered 45-degree octagonal cuts on the tactical HUD visor frame, targeting brackets, and inner telemetry bars (signature cyberpunk beveled geometry); 999px full-pill corners on the bottom-right floating action capsule; 14px crisp corners on the dark carbon Controls/Export popover; 8px on palette swatches, inputs, and code tabs. (token: `none`)

## Components
- Full-Bleed Deep Carbon Cyberpunk HUD Glitch Stage (Fixed 100vw x 100dvh deep carbon (#07080D) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 portrait mobile (centered vertical chamfer visor with stacked title/status, >= 12px telemetry, and >= 72px bottom safe clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Cyber Palette, HUD Title & Export Popover (Fixed bottom-16 right-4 z-40 dark tactical glass panel (bg-[#0D111C]/96 backdrop-blur-2xl border border-[#00F0FF]/20 rounded-2xl p-4 shadow-2xl text-[#F1F7FF]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#080B12]/97 backdrop-blur-2xl border-l border-[#00F0FF]/18 text-[#F1F7FF] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep carbon (#07080D) 100dvh stage must center the chamfered Cyberpunk HUD visor at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an unlit dark canvas or unreadable scrambled frame during t = 0.00s–0.80s: the chamfered 45-degree cyan/magenta targeting brackets, bold 'NEURAL CORE // ONLINE' title, and telemetry rails MUST already be locked, bright, and razor-sharp right from frame 0.
- Don't: NEVER let RGB glitch slices, scan beams, or telemetry text obscure or collide with the central title lettering on either 1440x900 desktop or 390x844 mobile—keep chromatic offset pulses bounded (<= 6px) and brief so every single frame in the 7.2s loop looks crisp and readable.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never mention real sci-fi games, movies, hardware makers, or trademarked cyberpunk properties, and never display any calendar dates or years anywhere in telemetry or HUD headers.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, centered portrait visor geometry on 390x844 mobile with >= 12px telemetry and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 7.2-second cycle (432 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderCyberHudFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t), ensuring every chamfer bracket micro-shift, RGB pulse slice, scan beam, and coordinate counter is 100% reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.85s): NEVER open on an unlit or scrambled screen! At t = 0.00s, the chamfered 45-degree Tactical Cyan (#00F0FF) and Signal Magenta (#FF2A85) targeting brackets ALREADY lock crisply around the fully illuminated 'NEURAL CORE // ONLINE' title in Plasma White (#F1F7FF) over the dark Tactical Visor Slate (#0D111C) plate, accompanied by crisp reticle ticks, a subtle 1.5px cyan/magenta chromatic edge sheen, and live telemetry coordinates.
- Scan-Beam Sweep 1 & Controlled RGB Micro-Pulse (0.85s–2.60s): A razor-thin 2px Tactical Cyan laser beam with a soft 24px trailing light gradient sweeps smoothly top-to-bottom across the HUD chamber (0.95s–2.10s), triggering a disciplined 260ms deterministic chromatic RGB split pulse at t = 1.50s (bounded <= 6px horizontal cyan/magenta ghost offsets plus 2 subtle razor-thin horizontal scan-slices that snap back cleanly so lettering remains 100% legible at every frame).
- Bracket Detent Breathe & Telemetry Tracking (2.60s–4.80s): The outer 45-degree chamfer brackets subtly contract inward by 8px and lock with a crisp Signal Magenta corner node flash at t = 3.60s, paired with a second short 240ms RGB glitch pulse at t = 3.85s while the rolling azimuth scale (`AZ 000.0° -> 360.0°`) and vector coordinates glide seamlessly in sync.
- Counter Scan-Beam Sweep & Loop Lock (4.80s–7.20s): A softer Signal Magenta/Cyan telemetry sweep travels upward from bottom to top (4.95s–6.10s) followed by a brief 180ms precision micro-glitch confirmation at t = 5.95s, easing smoothly back to exact t = 0.00s bracket spacing and azimuth wrap at t = 7.20s for an invisible seamless loop. Under prefers-reduced-motion: reduce, pause deterministically at t = 0.00s (locked crisp HUD visor with subtle chromatic edge sheen) while scrubber, inputs, and exports stay fully functional.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D deep-carbon (#07080D) tactical cyberpunk HUD interface: 45-degree chamfered neon cyan (#00F0FF) and signal magenta (#FF2A85) corner targeting brackets, hairline reticle grid, subtle fine CRT scanline texture, bounded RGB chromatic split ghost passes, glowing laser scan beam, and live rolling monospace coordinate readouts. Zero external glitch overlays, stock footage, or real game trademarks.

## Tone
High-craft tactical sci-fi precision — deep carbon black void, surgical neon cyan and signal magenta edge lighting, disciplined chromatic glitch micro-pulses, and military-grade telemetry clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/cyberpunk-hud-glitch-title-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
