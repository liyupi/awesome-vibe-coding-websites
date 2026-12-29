---
name: "Developer Year in Code Wrapped Studio"
rounded: "none"
colors:
  obsidian_void: "#06090F"
  telemetry_slate: "#0D131F"
  graphite_well: "#141D2E"
  electric_volt: "#C8FF2E"
  signal_cyan: "#22E4FF"
  emerald_pulse: "#10E896"
  amber_surge: "#FFB020"
  telemetry_ink: "#F3F7FF"
  muted_slate_ink: "#94A3B8"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_story_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_numerals_coordinates_handles: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Precision 8px spatial rhythm; 56px sticky top studio header; main hero viewport occupies ~calc(100vh - 56px) (min 640px on desktop) with a 1fr fluid interactive stage + collapsible 360px right live-editor drawer; below-the-fold breakdown sections capped at max-w-[1380px] with 24px desktop / 16px mobile gutter and 48px vertical cadence."
radius: "Sharp technical geometry: 16px for hero stage container and flex card frames, 12px for bento telemetry panels and drawers, 8px for controls and input wells, 9999px for segmented mode switches and status chips, paired with 1px rgba(148, 163, 184, 0.16) hairline borders."
---

# Developer Year in Code Wrapped Studio — Design System

## Overview
[BRAND] is a browser-native developer annual coding and open-source Wrapped generator studio for [DEV_NAME] ([DEV_HANDLE]). Visitors explore a rotatable Three.js 3D luminous isometric 52-week contribution city, step through a six-slide kinetic Year in Code story, live-edit commits, shipped repositories, programming language mix, longest streak, peak late-night coding hour, and AI coding workflow ([AI_WORKFLOW]), share exact states via #wrapped= URL hashes, record 60fps WebM orbit clips, and export crisp 2x PNG social flex cards in 16:9 and 4:5 formats.

- Audience: Software engineers, open-source maintainers, systems programmers, and indie developers celebrating a 52-week shipping cycle and sharing visual coding recaps on social feeds.
- Tone: Precision engineering telemetry meets luminous dark-mode celebration: razor-sharp, data-dense yet breathable, playful without gimmickry, zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Void** `#06090F` — Primary full-bleed viewport background and 3D WebGL stage sky
- **Telemetry Slate** `#0D131F` — Elevated panels, editor drawer, stat bento cards, and modal surfaces
- **Graphite Well** `#141D2E` — Interactive control pills, segmented tabs, slider tracks, and hover highlights
- **Electric Volt** `#C8FF2E` — Primary focal accent, peak contribution skyscraper caps, primary CTA buttons, and odometer highlights
- **Signal Cyan** `#22E4FF` — Secondary energetic accent, isometric telemetry grid lines, TypeScript arcs, and hero atmospheric rim glow
- **Emerald Pulse** `#10E896` — Mid-elevation contribution towers, active streak ridge indicator, and positive velocity delta
- **Amber Surge** `#FFB020` — Peak late-night coding radar needle, Rust language accent, and record sprint callout
- **Telemetry Ink** `#F3F7FF` — High-contrast primary typography and tabular numerals
- **Muted Slate Ink** `#94A3B8` — Secondary telemetry captions, axis ticks, and helper labels at WCAG AA contrast

## Typography
- **Display & Section Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Interface & Story Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Telemetry Numerals, Coordinates & Handles** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Precision 8px spatial rhythm; 56px sticky top studio header; main hero viewport occupies ~calc(100vh - 56px) (min 640px on desktop) with a 1fr fluid interactive stage + collapsible 360px right live-editor drawer; below-the-fold breakdown sections capped at max-w-[1380px] with 24px desktop / 16px mobile gutter and 48px vertical cadence.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn visuals: Three.js WebGL 3D isometric contribution city with beveled instanced skyscrapers, glowing emissive crown planes, calibrated grid plinth, atmospheric rim lights, plus procedural HTML5 Canvas 2D flex card compositor and precision SVG sparklines, radar clock, and geometric studio mark. Zero external images or bitmap stock photos.

## Shapes
- Border radius: Sharp technical geometry: 16px for hero stage container and flex card frames, 12px for bento telemetry panels and drawers, 8px for controls and input wells, 9999px for segmented mode switches and status chips, paired with 1px rgba(148, 163, 184, 0.16) hairline borders. (token: `none`)

## Components
- Top Precision Studio Bar (Sticky 56px full-width header (z-40) over frosted Obsidian Void (rgba(6, 9, 15, 0.86) with backdrop-blur-md) and 1px bottom hairline border. On 390px mobile, left keeps emblem + [BRAND], right keeps Share, Audio, and Customize icon buttons, while the 3-way mode switcher docks cleanly into a compact second-row segmented strip with >= 44px touch targets and zero horizontal overflow.)
- Interactive 3D City, Story & Flex Card Primary Stage + Live Editor Drawer (Two-column desktop workspace grid (minmax(0, 1fr) 360px when drawer open, 1fr when collapsed) with min-height 680px inside a max-w-[1440px] centered container with 16px padding. The 3D WebGL / Story / Flex Card stage fills the main rounded-2xl viewport with subtle volt-cyan top rim border and corner telemetry ticks; HUD overlays stay compact along outer edges so the central 3D skyline stays completely unobstructed. On mobile (< 1024px), the stage takes full width (aspect 4/5 or min-h-[500px]) and the Live Editor opens as a clean slide-up drawer overlay with scrollable tabs and sticky Export bar.)
- Synchronized 52-Week Telemetry Grid & Coding Rhythm Breakdown (Centered max-w-[1380px] section with 24px gap: full-width precision heatmap card on top (horizontally scrollable cleanly inside its own subtle frame on 390px mobile with fixed week headers W01–W52) followed by a 4-column desktop / 2-column tablet / 1-column mobile telemetry bento grid.)
- Shipped Repositories & Annual Milestone Ledger (Centered max-w-[1380px] container with 4-column responsive grid (lg:grid-cols-4 md:grid-cols-2 grid-cols-1, gap-4), Telemetry Slate (#0D131F) cards with 1px hairline border and subtle top gradient accent line matching each repo's primary language color.)
- Precision Studio Footer (Full-width top-bordered footer inside max-w-[1380px] centered container with clean flex-wrap alignment and generous 28px vertical padding.)

## Do's and Don'ts
- Don't: Never include hardcoded calendar years (four-digit year numbers) or fixed calendar month/day dates anywhere in the UI, cards, sample data, or exported artwork; always use evergreen phrases such as 'Year in Code', 'This Cycle', '52 Weeks', and 'W01–W52'.
- Don't: Never mention or render logos, names, or trademarks of real commercial developer platforms, music apps, social networks, or AI model vendors; use generic terms such as 'Git Forge', 'Package Registry', 'Social Feed', and 'AI Coding Assistant'.
- Don't: Never require a backend, external API, external CDN script/stylesheet, or remote image URL; all rendering, URL hash sharing (#wrapped=), Web Audio synthesis, 60fps WebM recording, and 2x PNG card export must work 100% offline inside static dist/.
- Don't: Never leave the hero viewport blank if WebGL is unavailable; always provide a clean automatic 2.5D isometric HTML5 Canvas skyline fallback.
- Don't: Never load external audio files (.mp3/.wav) or autoplay sound before the user's first gesture; synthesize all subtle UI sound effects via Web Audio API and expose an always-visible mute/unmute toggle in the top header.
- Don't: Never hide page sections behind clip-path inset or opacity:0 scroll observers that fail to trigger; keep every section visible by default and layer entrance motion purely as enhancement.
- Don't: Never produce source maps in dist/ (build.sourcemap: false) or exceed 20 MB total dist/ size; ensure zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.
- Don't: Never scatter editable copy or stats across components; keep all default developer metrics, presets, repo items, themes, and copy cleanly centralized in src/content.ts.
- Don't: Never mention VibeFather inside the site copy or variable defaults except the optional [CREDIT] footer link.

## Motion
- Continuous damped Three.js camera orbit and smooth 420ms cubic-bezier(0.22, 1, 0.36, 1) transitions between Isometric, Low Skyline, Top Heatmap, and Streak Ridge camera presets.
- Spring height interpolation on all 364 extruded contribution towers whenever sliders, presets, or streak values change inside the live editor drawer.
- Smooth 480ms tabular odometer count-up transitions on primary KPI numbers and story slide changes.
- Subtle luminous pulse traveling along the longest-streak ridge towers and radial sweep glow on the 24-hour late-night coding clock.
- Tactile 150ms micro-press detent (scale 0.98) on buttons and segmented tabs paired with optional Web Audio mechanical keyclicks.
- Full prefers-reduced-motion compliance: pauses automatic camera spin, disables particle drift, and snaps tower heights and slide transitions instantaneously.

## Imagery
100% procedural code-drawn visuals: Three.js WebGL 3D isometric contribution city with beveled instanced skyscrapers, glowing emissive crown planes, calibrated grid plinth, atmospheric rim lights, plus procedural HTML5 Canvas 2D flex card compositor and precision SVG sparklines, radar clock, and geometric studio mark. Zero external images or bitmap stock photos.

## Tone
Precision engineering telemetry meets luminous dark-mode celebration: razor-sharp, data-dense yet breathable, playful without gimmickry, zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/developer-year-in-code-wrapped-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
