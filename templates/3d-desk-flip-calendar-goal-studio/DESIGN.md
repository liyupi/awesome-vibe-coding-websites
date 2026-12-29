---
name: "3D Desk Flip Calendar Goal Studio"
rounded: "full"
colors:
  sunlit_linen_canvas: "#F4EFE6"
  cotton_letterpress_sheet: "#FBF8F2"
  warm_walnut_well: "#E7DFD1"
  machined_hairline: "#D6CBB8"
  brushed_brass_accent: "#B8893E"
  vermilion_seal_accent: "#C84B31"
  botanical_pine_signal: "#2E5A4C"
  espresso_iron_ink: "#1F1C18"
  warm_umber_ink: "#5D5348"
  evening_lamp_charcoal: "#171512"
typography:
  letterpress_day_numerals_editorial_prompts: { family: "Fraunces", weights: [500, 600, 700] }
  tactile_studio_ui_goal_cards: { family: "DM Sans", weights: [400, 500, 600, 700] }
  tabular_day_fractions_pomodoro_clock: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Balanced two-zone tactile studio layout. On desktop (>= 1024px), a sleek 56px top brass-and-linen utility bar sits above a split main canvas: ~58% left interactive 3D Sunlit Desk Stage (minimum 540px height, generous breathing room around the brass easel) and ~42% right Focus Workstation column (max 480px width, 20px padding, 16px card gaps). On 390px mobile, stacks cleanly with a crisp 360px-tall interactive 3D stage on top, immediate Tear/Flip strip directly underneath, and tabbed Focus / Pomodoro / Log cards below with zero horizontal overflow."
radius: "Tactile stationery geometry: 16px for the 3D studio stage frame and primary panels, 10px for Must-Win goal cards and timer wells, 8px for tactile hardware buttons, and 9999px for lighting mood pills and day-streak indicators."
---

# 3D Desk Flip Calendar Goal Studio — Design System

## Overview
A flagship tactile Three.js 3D sunlit desk tear-off flip calendar and daily New Year focus studio for [BRAND] ([STUDIO_TITLE] — [EDITION_LABEL]). Features a live machined brushed-brass easel holding a thick cotton paper calendar stack with real-time curled-paper tear and flip physics, procedural Web Audio cotton paper-rip foley and soft brass Pomodoro bell chime (with mute toggle), evergreen 'Day 01 / 365' daily letterpress prompts, 3 daily Must-Win goals persisted to localStorage, an integrated Pomodoro focus timer, 3 studio lighting moods, real Markdown and JSON exports, and a 1-click Fullscreen Ambient Desk Clock mode.

- Audience: Designers, writers, indie hackers, researchers, and disciplined makers who want a calm, tactile daily focus ritual and ambient desktop clock without noisy SaaS clutter.
- Tone: Warm industrial craft, sunlit editorial calm, tactile physical precision — like fine stationery and machined brass on a quiet wooden studio desk, with zero hardcoded calendar years or dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Linen Canvas** `#F4EFE6` — Primary warm daylight studio shell and sunlit desktop backdrop
- **Cotton Letterpress Sheet** `#FBF8F2` — 320gsm calendar paper surface, Must-Win goal cards, and elevated drawer surfaces
- **Warm Walnut Well** `#E7DFD1` — Recessed studio controls, Pomodoro dial track, and segmented pill wells
- **Machined Hairline** `#D6CBB8` — 1px industrial card dividers, perforation guides, and form input borders
- **Brushed Brass Accent** `#B8893E` — 3D easel metallic finish, active Pomodoro progress arc, and subtle brass badges
- **Vermilion Seal Accent** `#C84B31` — Primary Tear Sheet CTA, signature Day numeral seal stamp, and active focus pulse
- **Botanical Pine Signal** `#2E5A4C` — Completed Must-Win checkmarks, break timer mode, and streak badges
- **Espresso Iron Ink** `#1F1C18` — High-contrast letterpress display numbers, headings, and Must-Win goal text
- **Warm Umber Ink** `#5D5348` — Secondary studio metadata, daily prompt attributions, and subtle helper copy
- **Evening Lamp Charcoal** `#171512` — Optional Evening Lamp lighting mood surface for Fullscreen Ambient Desk Clock mode

## Typography
- **Letterpress Day Numerals & Editorial Prompts** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Tactile Studio UI & Goal Cards** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular Day Fractions & Pomodoro Clock** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Balanced two-zone tactile studio layout. On desktop (>= 1024px), a sleek 56px top brass-and-linen utility bar sits above a split main canvas: ~58% left interactive 3D Sunlit Desk Stage (minimum 540px height, generous breathing room around the brass easel) and ~42% right Focus Workstation column (max 480px width, 20px padding, 16px card gaps). On 390px mobile, stacks cleanly with a crisp 360px-tall interactive 3D stage on top, immediate Tear/Flip strip directly underneath, and tabbed Focus / Pomodoro / Log cards below with zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D hardware + CanvasTexture craft: machined brushed-brass desk easel with chamfered bevels and knurled twin posts, layered cotton paper block with subtle deckled side edges, 1024x1320 letterpress CanvasTexture per sheet (fine cotton fiber noise, debossed borders, vermilion seal stamp, monumental day numeral, daily prompt, and live 3-dot Must-Win completion ledger), warm walnut desk grain with angled sunlit window shadow streaks, and crisp Lucide UI icons. Zero external images or HDRI CDN fetches.

## Shapes
- Border radius: Tactile stationery geometry: 16px for the 3D studio stage frame and primary panels, 10px for Must-Win goal cards and timer wells, 8px for tactile hardware buttons, and 9999px for lighting mood pills and day-streak indicators. (token: `full`)

## Components
- Top Studio Utility Bar & Lighting Controls (Full-width sticky 56px bar (#FBF8F2/92 backdrop-blur-md with 1px #D6CBB8 bottom border); collapses gracefully on 390px mobile with compact icon buttons and zero wrapping collisions.)
- Three.js 3D Sunlit Desk Flip Calendar Stage (Left ~58% stage frame on desktop (rounded 16px studio frame with subtle inset daylight border and floating bottom control capsule); responsive 360px-tall touch-draggable stage on 390px mobile.)
- Daily 3 Must-Win Goals & Focus Note Deck (Clean stacked cotton paper cards (#FBF8F2 with 1px #D6CBB8 border and subtle warm elevation) inside the right 42% workstation column on desktop; primary 'Must-Win 3' tab on 390px mobile.)
- Integrated Pomodoro Focus Timer & Bell Chime (Compact 2-column internal instrument layout on desktop (circular brass dial on left, controls and mode selector on right), stacking cleanly on 390px mobile.)
- Fullscreen Ambient Desk Clock Mode & Export Archive Drawer (Ambient mode occupies fixed inset-0 z-40 full-bleed stage with floating minimal edge HUD; Export/Archive opens as a clean 460px right slide-over drawer on desktop and bottom sheet on 390px mobile.)

## Do's and Don'ts
- Don't: NEVER include any hardcoded calendar years or calendar dates anywhere in the 3D calendar texture, UI chrome, daily prompts, sample goals, exports, or code (never write 2025, 2026, 2027, 2028, Jan 1, Dec 31, or calendar months/weekdays — strictly use evergreen 'Day 01 / 365', 'Q1 · Cycle Week 01', and '[EDITION_LABEL]').
- Don't: NEVER reference any real commercial stationery, watch, hardware, or productivity brand names, trademarks, or recognizable commercial hardware silhouettes.
- Don't: NEVER load external .mp3/.wav sound files, remote HDRI/texture images, or CDN fonts/scripts; synthesize all paper-rip foley, detent clicks, and Pomodoro bell chimes purely via Web Audio API with a visible mute toggle and lazy user-gesture unlock.
- Don't: NEVER leave WebGL unmanaged or crashing in headless contexts: cap devicePixelRatio <= 2, resize cleanly via ResizeObserver, dispose geometries/textures on unmount, and catch WebGL init failures gracefully with a styled 2.5D fallback.
- Don't: NEVER ship an empty first-load state or fake buttons: Day 01 must load immediately with preloaded realistic Must-Win goals, live tear-off physics, working Pomodoro timer, working Fullscreen Ambient Clock mode, localStorage persistence, and genuine .md / .json Blob downloads.
- Don't: NEVER include backend code, source maps in production dist/, broken relative paths (Vite base: './', build.sourcemap: false), scroll-hidden clip-path traps, or horizontal scroll overflow at 1440x900 desktop or 390x844 mobile.
- Don't: NEVER mention VibeFather inside the application UI or 3D calendar sheets except the optional subtle [CREDIT] footer link.

## Motion
- All UI panels and the 3D canvas render visible immediately on load with zero scroll-locked hidden states.
- Interactive 3D paper-corner hover lift: pointer hover over the top sheet gently curls the lower-right cotton corner up by ~10 degrees using real-time PlaneGeometry vertex displacement.
- Curled-paper tear physics (680ms): triggering Tear Sheet detaches progressively along the top perforation line, curls vertices along a smooth diagonal arc, drifts downward-left with gentle air-flutter tilt, and settles off-stage while revealing the crisp next-day sheet underneath.
- Smooth Flip-Back spring arc (520ms) restoring the prior sheet onto the twin brass binding posts, paired with 450ms lighting mood transitions between Morning Sunbeam, Golden Studio, and Evening Lamp.
- Respect prefers-reduced-motion: reduce by switching paper tear/flip animations to crisp 160ms crossfade/slide transitions and disabling idle camera sway.

## Imagery
100% procedural Three.js 3D hardware + CanvasTexture craft: machined brushed-brass desk easel with chamfered bevels and knurled twin posts, layered cotton paper block with subtle deckled side edges, 1024x1320 letterpress CanvasTexture per sheet (fine cotton fiber noise, debossed borders, vermilion seal stamp, monumental day numeral, daily prompt, and live 3-dot Must-Win completion ledger), warm walnut desk grain with angled sunlit window shadow streaks, and crisp Lucide UI icons. Zero external images or HDRI CDN fetches.

## Tone
Warm industrial craft, sunlit editorial calm, tactile physical precision — like fine stationery and machined brass on a quiet wooden studio desk, with zero hardcoded calendar years or dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-desk-flip-calendar-goal-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
