---
name: "Vaporwave Horizon Title Opener"
rounded: "none"
colors:
  dusk_indigo_void: "#110826"
  deep_twilight_plum: "#240D48"
  radiant_tangerine_sun: "#FF9E2C"
  electric_sunset_magenta: "#FF2AA4"
  laser_horizon_cyan: "#22E4FF"
  iridescent_chrome_ice: "#F4FAFF"
  ultraviolet_grid_mist: "#6B21A8"
  neon_mint_confirm: "#34D399"
typography:
  hero_iridescent_beveled_chrome_display_title_midnight_signal: { family: "Orbitron", weights: [700, 800, 900] }
  electric_tracked_subtitle_presets_capsule_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  broadcast_signal_callsign_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh dusk indigo (#110826) stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the horizon line sits cleanly at ~57% viewport height: the glowing striped tangerine-to-magenta sun (~340px diameter) rises right behind the horizon framed by symmetric low-poly cyan-rimmed wireframe peaks; below the horizon, the infinite perspective neon magenta-cyan grid expands cleanly to the bottom viewport corners; centered heroically across the upper-middle field (42%–54% viewport height) floats the large gleaming chrome display title 'MIDNIGHT SIGNAL' (~78px–92px Orbitron 900, wide tracking, backed by subtle deep-violet atmospheric contrast halo so letters pop cleanly over the glowing sun) with tracked electric cyan subtitle below it. On 9:16 and 390x844 mobile portrait, the horizon lowers gracefully to ~62% height with a centered radiant striped sun, crisp two-line stacked chrome title ('MIDNIGHT' / 'SIGNAL' >= 42px Orbitron 900), clean glowing perspective grid extending downward, and >= 72px bottom safe clearance above the compact collapsed floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "0px razor-sharp laser horizon geometry and crisp angular low-poly wireframe mountains; 999px full circular solar disc and bottom-right floating action capsule; 14px crisp corners on the twilight-glass Controls/Export popover; 8px on inputs, preset buttons, and palette swatches."
---

# Vaporwave Horizon Title Opener — Design System

## Overview
A pure-stage, zero-chrome full-bleed dusk indigo (#110826) 60fps deterministic vaporwave and retrowave synth title opener for fictional audio label [BRAND] ('Vesper Wave'). Right from t = 0.00s, the iconic full-bleed Canvas 2D horizon scene is ALREADY ablaze and razor-sharp—never dim or empty—featuring a twinkling dusk-indigo starfield, glowing distant wireframe mountain peaks, a massive radiant striped tangerine-to-magenta retro sun (#FF9E2C -> #FF4D79 -> #D91E85) anchored on the horizon, an infinite luminous perspective neon grid scrolling smoothly toward the viewer, and bold iridescent beveled chrome display lettering ('[TITLE_MAIN]', default 'MIDNIGHT SIGNAL') with animated four-point specular star glints and crisp '[SUBTITLE_TAG]' tagline. Across a seamless 7.2-second deterministic loop exposed via window.__vfSeek(t), the perspective grid travels forward with integer-periodic smoothness, horizon sun slices drift downward in rhythmic harmony, metallic reflection gradients sweep across the chrome letter bevels, and bright star glints twinkle sharply on key letter vertices. On initial load, only the full-bleed 60fps vaporwave horizon stage occupying >= 86% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Synthwave musicians, game trailer directors, stream producers, indie creators, and retro-futuristic brand designers producing instant vaporwave title sequences.
- Tone: Iconic analog retrowave cinema — deep dusk indigo twilight, electric magenta and cyan laser perspective geometry, molten tangerine sunset warmth, and mirror-bright iridescent chrome lettering.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Dusk Indigo Void** `#110826` — Full-bleed 100dvh twilight sky zenith transitioning smoothly into violet horizon mist
- **Deep Twilight Plum** `#240D48` — Mid-sky atmospheric gradient, wireframe mountain silhouette fill, and dark chrome horizon band
- **Radiant Tangerine Sun** `#FF9E2C` — Upper solar disc zenith glow and warm molten reflection along the chrome lettering lower bevel
- **Electric Sunset Magenta** `#FF2AA4` — Lower striped sunset disc gradient, primary perspective grid laser lines, and horizon bloom
- **Laser Horizon Cyan** `#22E4FF` — Secondary wireframe mountain crests, tracked subtitle illumination, chrome upper sky reflection, and active controls highlight
- **Iridescent Chrome Ice** `#F4FAFF` — Mirror-bright chrome lettering highlight crest, 4-point specular star glints, and crisp rim bevels
- **Ultraviolet Grid Mist** `#6B21A8` — Soft ambient horizon haze fog blending the infinite perspective floor cleanly into the skyline
- **Neon Mint Confirm** `#34D399` — Crisp live broadcast lock dot and Code Drawer copied check confirmation

## Typography
- **Hero Iridescent Beveled Chrome Display Title ('MIDNIGHT SIGNAL')** — Orbitron (OFL), weights 700/800/900. Self-host the font files.
- **Electric Tracked Subtitle, Presets & Capsule Labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Broadcast Signal Callsign, Timecode & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh dusk indigo (#110826) stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the horizon line sits cleanly at ~57% viewport height: the glowing striped tangerine-to-magenta sun (~340px diameter) rises right behind the horizon framed by symmetric low-poly cyan-rimmed wireframe peaks; below the horizon, the infinite perspective neon magenta-cyan grid expands cleanly to the bottom viewport corners; centered heroically across the upper-middle field (42%–54% viewport height) floats the large gleaming chrome display title 'MIDNIGHT SIGNAL' (~78px–92px Orbitron 900, wide tracking, backed by subtle deep-violet atmospheric contrast halo so letters pop cleanly over the glowing sun) with tracked electric cyan subtitle below it. On 9:16 and 390x844 mobile portrait, the horizon lowers gracefully to ~62% height with a centered radiant striped sun, crisp two-line stacked chrome title ('MIDNIGHT' / 'SIGNAL' >= 42px Orbitron 900), clean glowing perspective grid extending downward, and >= 72px bottom safe clearance above the compact collapsed floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D vaporwave dusk-indigo (#110826) horizon opener: twinkling starfield, cyan-edged low-poly wireframe mountain ridge, radiant striped tangerine-to-magenta sunset disc, infinite perspective neon magenta-cyan scrolling grid with floor reflection bloom, iridescent multi-stop metallic beveled chrome lettering, rotating 4-point specular star glints, and ultra-fine analog scanlines. Zero external photos, stock footage, vehicles, or trademarks.

## Shapes
- Border radius: 0px razor-sharp laser horizon geometry and crisp angular low-poly wireframe mountains; 999px full circular solar disc and bottom-right floating action capsule; 14px crisp corners on the twilight-glass Controls/Export popover; 8px on inputs, preset buttons, and palette swatches. (token: `none`)

## Components
- Full-Bleed Dusk-Indigo 60fps Vaporwave Horizon Stage (Fixed 100vw x 100dvh dusk indigo (#110826) container (overflow-hidden) running the full-bleed DPR-scaled HTML5 Canvas across 1440x900 desktop and 390x844 portrait mobile (centered stacked 2-line chrome title >= 42px, glowing sun, scrolling perspective grid, and >= 72px bottom safe clearance above the collapsed capsule) with zero page scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Retrowave Title, Palette & Export Popover (Fixed bottom-16 right-4 z-40 frosted dusk-violet glass panel (bg-[#160B30]/96 backdrop-blur-2xl border border-[#FF2AA4]/25 rounded-2xl p-4 shadow-2xl text-[#F4FAFF]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0F0722]/97 backdrop-blur-2xl border-l border-[#22E4FF]/20 text-[#F4FAFF] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed dusk indigo (#110826) 100dvh stage must fill the frame with the vaporwave horizon, striped sun, scrolling neon grid, and gleaming chrome title with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty dark sky, static broken grid, or faded title during t = 0.00s–1.00s: right from t = 0.00s, the perspective neon grid, radiant striped tangerine-to-magenta sun, and iridescent chrome 'MIDNIGHT SIGNAL' lettering with specular star glints MUST already be crisp and luminous.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never include copyrighted retro movie titles, music albums, video game marks, or recognizable commercial car/hardware silhouettes, and never display any calendar years (no 1984, 1985, 2024, 2025, 2026) anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, bold readable stacked chrome title on 390x844 mobile with >= 72px bottom safe clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 7.2-second cycle (432 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderVaporwaveFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every perspective grid line, sun slice offset, chrome reflection sheen, and 4-point star glint is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.00s): NEVER open on a dark empty sky or faded title! Right at t = 0.00s, the glowing infinite perspective neon grid is ALREADY scrolling smoothly toward the radiant striped tangerine-to-magenta sun, wireframe peaks glow along the horizon, and 'MIDNIGHT SIGNAL' gleams in full-contrast iridescent chrome with crisp specular star glints.
- Infinite Perspective Neon Grid Scroll: True perspective Z-projection (`y = horizonY + cameraH / z`) renders 18 converging radial laser lines and 16 advancing horizontal depth bars whose `z` coordinates march continuously forward across exactly 12 grid cells per 7.2s loop, enhanced by a radiant magenta-tangerine solar reflection path shimmering across the central grid floor.
- Radiant Striped Sun & Wireframe Horizon Breathing: Horizontal dusk-indigo cutout scan-stripes widen exponentially toward the sun's bottom edge and drift smoothly downward in integer-periodic phase while the horizon magenta haze softly pulses with subtle analog warmth.
- Iridescent Chrome Sheen Sweep & Specular Star Glints: A bright diagonal mirror-light highlight sweeps smoothly across the beveled chrome gradient of 'MIDNIGHT SIGNAL' twice per 7.2s loop (peaking cleanly at t = 1.6s and t = 5.2s), igniting 5 deterministic rotating 4-point diamond star glints on crisp letter corners while ultra-subtle 3.5% opacity analog scanlines add crisp retro finish without reducing contrast. Clicking the stage triggers an immediate chrome glint burst and cycles across the 3 retrowave presets; Spacebar toggles Play/Pause. Under prefers-reduced-motion: reduce, pause deterministically at t = 1.60s (radiant sun, crisp grid, and gleaming peak specular glint on 'MIDNIGHT SIGNAL') while live editing, scrubbing, and exports stay functional.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D vaporwave dusk-indigo (#110826) horizon opener: twinkling starfield, cyan-edged low-poly wireframe mountain ridge, radiant striped tangerine-to-magenta sunset disc, infinite perspective neon magenta-cyan scrolling grid with floor reflection bloom, iridescent multi-stop metallic beveled chrome lettering, rotating 4-point specular star glints, and ultra-fine analog scanlines. Zero external photos, stock footage, vehicles, or trademarks.

## Tone
Iconic analog retrowave cinema — deep dusk indigo twilight, electric magenta and cyan laser perspective geometry, molten tangerine sunset warmth, and mirror-bright iridescent chrome lettering.

---
— Prompt by VibeFather · https://vibefather.ai/t/vaporwave-horizon-title-opener · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
