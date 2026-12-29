---
name: "Pixel 16-Bit Arcade Intro Banner Motion"
rounded: "none"
colors:
  indigo_twilight_stage: "#120D24"
  deep_violet_horizon: "#1E153E"
  sunlit_arcade_gold: "#FFD93D"
  hot_arcade_magenta: "#FF4D94"
  electric_sky_cyan: "#38BDF8"
  pixel_mint_power: "#4ADE80"
  cream_bitmap_ink: "#FFF8E7"
  plum_pixel_shadow: "#2A194D"
  midnight_console_surface: "#191233"
  arcade_border_lavender: "#4C3B82"
typography:
  chunky_16_bit_intro_banner_headline: { family: "Silkscreen", weights: [400, 700] }
  arcade_subtitle_pill_1p_hud_power_bar_counter: { family: "Press Start 2P", weights: [400] }
  popover_controls_presets_accessibility_labels: { family: "Inter", weights: [400, 500, 600] }
  multi_engine_code_drawer_export_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep indigo twilight (#120D24) stage with zero page scroll and zero permanent website headers, sidebars, or footers. On 1440x900 desktop, the crisp pixel-framed arcade stage occupies ~88% width with a bold diagonal stepped ribbon sweeping behind the centered mascot emblem, chunky bitmap headline ('NEW CHAPTER'), 'READY PLAYER' pixel pill, and 16-segment charging power bar; on 9:16 and 390x844 mobile, the layout dynamically measures all bitmap strings via ctx.measureText() to wrap or scale cleanly inside the pixel border, centering the mascot above the stacked headline and power bar with >= 72px bottom safe clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "0px authentic crisp stepped pixel corners across the canvas banner, mascot emblem, subtitle pill, and 16-segment power bar; 999px sleek pill on the collapsed bottom-right floating action capsule; 14px on the Controls/Export popover; 8px on popover controls, inputs, and code tabs."
---

# Pixel 16-Bit Arcade Intro Banner Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep indigo twilight (#120D24) 60fps deterministic 16-bit pixel arcade intro banner motion block. Rendered cleanly on an integer-snapped pixel grid in HTML5 Canvas 2D, the stage opens ALREADY bright, bold, crisp, and shimmering right from t = 0.00s: a multi-stripe stepped diagonal pixel ribbon (sunlit gold #FFD93D, hot magenta #FF4D94, electric sky cyan #38BDF8), layered parallax pixel starfield and retro speed lines, an original 16x16 pixel rocket-star mascot emblem with animated thruster sparks, chunky bitmap display typography ([HEADLINE] 'NEW CHAPTER' + [SUBTITLE] 'READY PLAYER') with stepped drop shadow and diagonal shimmer sweep, and a segmented charging pixel power bar ([POWER_LABEL] 'POWER CHARGE') climbing smoothly to MAX across a seamless 7.0s loop wired to window.__vfSeek(t). Paired with gesture-gated procedural Web Audio chiptune square-wave arpeggios (with mute toggle), 3 playful presets, live text editing, real offline 60fps WebM and 2x PNG export, and live multi-engine code export. On initial load, only the live 60fps 16-bit arcade intro stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over Code drawer open strictly on demand.

- Audience: Indie game developers, streaming creators, retro devlog hosts, and playful SaaS builders needing punchy 16-bit arcade chapter bumpers, channel intros, and joyful launch stingers.
- Tone: Joyful, punchy, nostalgic 16-bit arcade, vibrant, and razor-crisp — stepped pixel geometry, sunlit gold and magenta energy over indigo twilight, and buoyant retro console charm.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Indigo Twilight Stage** `#120D24` — Full-bleed 100dvh 16-bit retro night sky canvas backdrop
- **Deep Violet Horizon** `#1E153E` — Stepped pixel twilight gradient bands, subtle scanline depth, and inner arcade badge backing
- **Sunlit Arcade Gold** `#FFD93D` — Primary stepped ribbon accent stripe, mascot crown pixels, title shimmer sweep, and MAX power burst
- **Hot Arcade Magenta** `#FF4D94` — Signature diagonal stepped pixel ribbon stripe, kinetic speed-line streaks, and active Controls pill highlight
- **Electric Sky Cyan** `#38BDF8` — Lower stepped diagonal ribbon band, twinkling starfield highlights, and thruster spark glow
- **Pixel Mint Power** `#4ADE80` — Charging segmented pixel power bar cells, READY status indicator pip, and Code Drawer copied check
- **Cream Bitmap Ink** `#FFF8E7` — High-contrast chunky uppercase bitmap display title ('NEW CHAPTER') and pixel star cores
- **Plum Pixel Shadow** `#2A194D` — Razor-sharp integer-stepped pixel drop shadows behind the headline, mascot emblem, and ribbon edges
- **Midnight Console Surface** `#191233` — Collapsed bottom-right floating action capsule, Controls/Export popover, and Code drawer surface
- **Arcade Border Lavender** `#4C3B82` — Crisp stepped pixel HUD frame outline, popover borders, segmented buttons, and code drawer seam

## Typography
- **Chunky 16-Bit Intro Banner Headline** — Silkscreen (OFL), weights 400/700. Self-host the font files.
- **Arcade Subtitle Pill, 1P HUD & Power Bar Counter** — Press Start 2P (OFL), weights 400. Self-host the font files.
- **Popover Controls, Presets & Accessibility Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Multi-Engine Code Drawer & Export Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep indigo twilight (#120D24) stage with zero page scroll and zero permanent website headers, sidebars, or footers. On 1440x900 desktop, the crisp pixel-framed arcade stage occupies ~88% width with a bold diagonal stepped ribbon sweeping behind the centered mascot emblem, chunky bitmap headline ('NEW CHAPTER'), 'READY PLAYER' pixel pill, and 16-segment charging power bar; on 9:16 and 390x844 mobile, the layout dynamically measures all bitmap strings via ctx.measureText() to wrap or scale cleanly inside the pixel border, centering the mascot above the stacked headline and power bar with >= 72px bottom safe clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D integer-pixel-snapped 16-bit arcade intro art on deep indigo twilight (#120D24): stepped diagonal multi-stripe ribbon (gold, magenta, sky cyan) with pixel checkerboard dither trims, 3-layer parallax pixel starfield and speed lines, original 16x16 crowned pixel rocket-star mascot sprite with animated flame sparks, bold chunky Silkscreen & Press Start 2P title lockup with stepped Plum drop shadow, retro top corner 1P / STAGE 01 pixel HUD ticks, and a 16-segment charging pixel power meter. Zero external sprite sheets, bitmaps, or copyrighted game characters.

## Shapes
- Border radius: 0px authentic crisp stepped pixel corners across the canvas banner, mascot emblem, subtitle pill, and 16-segment power bar; 999px sleek pill on the collapsed bottom-right floating action capsule; 14px on the Controls/Export popover; 8px on popover controls, inputs, and code tabs. (token: `none`)

## Components
- Full-Bleed Twilight 60fps 16-Bit Pixel Arcade Stage (Fixed 100vw x 100dvh deep indigo twilight (#120D24) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 mobile (with >= 72px bottom safe clearance above the compact floating capsule on mobile) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px tall and compact icon-only width on 390x844 mobile with zero horizontal overflow.)
- On-Demand Arcade Controls & Export Popover (Fixed bottom-16 right-4 z-40 midnight console panel (bg-[#191233]/96 backdrop-blur-2xl border border-[#4C3B82] rounded-[14px] p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#140E2A]/96 backdrop-blur-2xl border-l border-[#4C3B82] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed indigo twilight (#120D24) 100dvh stage must center the 16-bit pixel arcade intro banner at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER start on a dark blank screen or unlit title during t = 0.00s–0.80s: the stepped diagonal ribbon, parallax pixel starfield, animated 16x16 pixel mascot emblem, bold shimmering 'NEW CHAPTER' + 'READY PLAYER' bitmap title, and charging pixel power bar MUST all be vibrant and completely legible right at t = 0.00s.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use copyrighted game characters, console trademarks, or competitors (no Mario, Sonic, Zelda, Nintendo, Sega, PlayStation, Xbox, Twitch), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp integer pixel alignment, zero clipped bitmap text, and >= 72px bottom safe clearance above the compact floating capsule on 390x844 mobile.

## Motion
- Pure deterministic 60fps seamless 7.0-second arcade loop (420 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderPixelArcadeFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every parallax star coordinate, mascot thruster frame, diagonal gold highlight sweep, and power bar segment is 100% reproducible.
- IMMEDIATE VIBRANT OPENING AT FRAME 0: NEVER start on a dark blank screen! At t = 0.00s, the stepped diagonal gold/magenta/cyan pixel ribbon, parallax pixel starfield, animated rocket-star pixel mascot emblem, bold shimmering 'NEW CHAPTER' + 'READY PLAYER' bitmap title lockup, and charging pixel power bar (already briskly lit past 65% and actively climbing toward MAX) are ALL 100% sharp, legible, and alive right from frame 0.
- Multi-layer parallax starfield & arcade speed lines: 3 deterministic depth layers of integer-snapped pixel stars (far violet dots, mid cyan crosses, near bright cream-gold twinkling diamonds) plus occasional horizontal Hot Magenta and Sky Cyan 2px pixel speed lines streak smoothly across the indigo twilight sky on exact modular wrap loops (seamless from t = 7.00s back to t = 0.00s).
- Stepped title shimmer & mascot bob choreography: the 16x16 crowned rocket-star mascot emblem hovers with a playful integer-snapped sine bob (+/- 6px) while alternating a crisp 3-frame pixel thruster exhaust every 80ms; every 2.33s, a razor-sharp diagonal Sunlit Arcade Gold (#FFD93D) highlight bar glides smoothly across the uppercase Silkscreen headline accompanied by popping 5x5 corner sparkle sprites.
- Charging 16-segment pixel power bar choreography: beveled Mint Power (#4ADE80) and Sunlit Gold (#FFD93D) segments light up sequentially along the stepped pixel meter frame, hitting 100% 'MAX READY!' flash bursts at t = 2.40s and t = 5.60s with joyful twinkling confetti pixels; under prefers-reduced-motion: reduce, pause deterministically at the crisp peak MAX shimmer hero frame (t = 2.50s) while keeping scrubbing, presets, and exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D integer-pixel-snapped 16-bit arcade intro art on deep indigo twilight (#120D24): stepped diagonal multi-stripe ribbon (gold, magenta, sky cyan) with pixel checkerboard dither trims, 3-layer parallax pixel starfield and speed lines, original 16x16 crowned pixel rocket-star mascot sprite with animated flame sparks, bold chunky Silkscreen & Press Start 2P title lockup with stepped Plum drop shadow, retro top corner 1P / STAGE 01 pixel HUD ticks, and a 16-segment charging pixel power meter. Zero external sprite sheets, bitmaps, or copyrighted game characters.

## Tone
Joyful, punchy, nostalgic 16-bit arcade, vibrant, and razor-crisp — stepped pixel geometry, sunlit gold and magenta energy over indigo twilight, and buoyant retro console charm.

---
— Prompt by VibeFather · https://vibefather.ai/t/pixel-16bit-arcade-intro-banner-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
