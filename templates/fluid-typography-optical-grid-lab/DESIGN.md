---
name: "Fluid Typography & Optical Grid Lab"
rounded: "none"
colors:
  archival_paper: "#F6F2EA"
  drafting_card: "#FFFDF8"
  obsidian_ink: "#111318"
  signal_vermilion: "#E03A24"
  ultramarine_cobalt: "#1A4CE0"
  brass_ochre: "#B46B09"
  graphite_muted: "#525866"
  hairline_rule: "#D8D1C4"
typography:
  display_grotesque: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  editorial_specimen_serif: { family: "Fraunces", weights: [400, 500, 600, 700] }
  interface_sans: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
  technical_mono: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Strict 8px architectural baseline rhythm with 1px Hairline Rule dividers, max-width 1400px workbench grid, 24px desktop panel padding and 16px mobile padding."
radius: "Sharp 2px architectural instrument corners on cards and code panels, 4px on tactile keys and inputs, full pill (9999px) reserved only for active breakpoint and status badges."
---

# Fluid Typography & Optical Grid Lab — Design System

## Overview
A tactile Swiss editorial typography workbench for [BRAND] that calculates modular fluid CSS clamp() scales, simulates live viewport widths via a magnetic Vernier scrubber, overlays optical baseline/x-height/column grids on an editable specimen, grades line-measure readability and WCAG contrast pairs, and exports CSS, Tailwind CSS v4 @theme, JSON tokens, and downloadable SVG/print specimen sheets.

- Audience: Design engineers, frontend developers, design-system maintainers, and editorial UI designers who tune responsive type hierarchies and ship production CSS tokens.
- Tone: Swiss editorial precision: architectural, tactile, methodical, unhurried, and deeply functional without marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Paper** `#F6F2EA` — Primary drafting desk canvas background
- **Drafting Card** `#FFFDF8` — Elevated specimen sheet, control decks, and table surfaces
- **Obsidian Ink** `#111318` — Primary typography, crisp architectural rules, and tactile offset button shadows
- **Signal Vermilion** `#E03A24` — Primary hero Swiss accent for baseline/cap-height optical overlays, scrubber needle, and primary CTAs
- **Ultramarine Cobalt** `#1A4CE0` — Secondary hero Swiss accent for fluid clamp() interpolation curves, x-height metric bands, and active breakpoint pills
- **Brass Ochre** `#B46B09` — Readability caution brackets, measure warnings, and WCAG AA threshold markers
- **Graphite Muted** `#525866` — Secondary labels, ruler graduation numerals, and token annotations (WCAG AA on Paper)
- **Hairline Rule** `#D8D1C4` — 1px structural Swiss grid borders, dividers, and inactive track rails

## Typography
- **Display Grotesque** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **Editorial Specimen Serif** — Fraunces (OFL), weights 400/500/600/700. Self-host the font files.
- **Interface Sans** — IBM Plex Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Technical Mono** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Strict 8px architectural baseline rhythm with 1px Hairline Rule dividers, max-width 1400px workbench grid, 24px desktop panel padding and 16px mobile padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-drawn architectural SVG graphics: Vernier millimeter ruler scrubber, multi-step fluid clamp() slope graph with interactive playhead, live SVG optical typography grid (baseline, cap-height, x-height, column gutters), semicircular characters-per-line readability dial, and custom geometric caliper brand mark. Zero external photographs or raster bitmaps.

## Shapes
- Border radius: Sharp 2px architectural instrument corners on cards and code panels, 4px on tactile keys and inputs, full pill (9999px) reserved only for active breakpoint and status badges. (token: `none`)

## Components
- Tactile Top Instrument Bar (Sticky full-width 64px top bar on Drafting Card #FFFDF8 with a 1px Obsidian Ink bottom rule; desktop aligns brand left, pairing + ratio controls center, and audio/reset/export actions right. On 390px mobile, wraps cleanly into a compact 2-row header with >= 44px touch targets and zero horizontal overflow.)
- Hero Calibration Deck & Draggable Viewport Scrubber (12-column Swiss hero grid inside a framed Drafting Card panel with 1px architectural rules: 7 columns for the masthead telemetry and interactive Vernier scrubber track, 5 columns for the live Fluid Slope SVG Chart. Stacks cleanly vertically on < 1024px and 390px mobile with full pointer/touch drag support on the scrubber thumb.)
- Split Workbench: Parameter Control Deck & Live Optical Specimen Stage (Asymmetric 12-column workbench split (4 columns fixed-feel Parameter Deck on left, 8 columns spacious Optical Specimen Stage on right) separated by a 1px Obsidian Ink rule. Inside the Specimen Stage, a framed inner viewport sheet scales visually to reflect the active scrubbed viewport width (clamped gracefully to fit the stage container without overflowing), overlaid by pointer-events-none crisp SVG optical guide lines in Signal Vermilion and Ultramarine Cobalt. On 390px mobile, presents a clean segmented switcher ('Controls' / 'Live Specimen') or stacked accordion so both controls and specimen stay effortless to use with zero horizontal overflow.)
- Modular Fluid Scale Matrix & Live CSS clamp() Inspector (Structured Swiss table card with sticky column headers in IBM Plex Mono uppercase micro-type; collapses cleanly into scannable stacked spec cards on 390px mobile so long clamp() expressions wrap inside scrollable monospace pills without pushing page width.)
- Line-Measure Readability Grader & WCAG Contrast Pairing Matrix (Balanced 2-column 6/6 Swiss grid on desktop with 1px structural framing; stacks cleanly to 1 column on < 1024px and 390px mobile.)
- Token Export Studio, SVG Specimen Download & Architectural Footer (Full-width framed Export Studio card with top tab bar, action toolbar ('Copy Code', 'Download File', 'Print Specimen'), and syntax-colored monospace code viewport on Obsidian Ink #111318 surface for stark editorial contrast; followed by a crisp 3-column architectural footer collapsing cleanly to 1 column on 390px mobile.)

## Do's and Don'ts
- Don't: No backend, API routes, databases, external HTTP requests, or analytics scripts; all math, localStorage state, Web Audio synthesis, and file downloads run 100% locally in the browser.
- Don't: Never load fonts, icons, or scripts from any external CDN (no fonts.googleapis.com, fonts.gstatic.com, cdn.jsdelivr.net, unpkg.com, or cdnjs); bundle all Fontsource fonts and Lucide icons locally.
- Don't: Never emit source maps in production (build.sourcemap: false) and always configure Vite with base: './' so static hosting under a subpath works cleanly.
- Don't: Never use href='./' or bare directory links; use href='#' for non-navigational placeholder footer links and buttons for in-app actions.
- Don't: Never include calendar dates, copyright years, real company/foundry/tool brand names, or any mention of VibeFather inside the demo UI (except the optional [CREDIT] footer link).
- Don't: Never bundle external .mp3 or .wav audio files; synthesize all tactile clicks and chimes purely through the Web Audio API, start AudioContext only after a user gesture, keep volume soft, and always expose a visible mute/unmute toggle in the top bar.
- Don't: Never hide visible sections with clip-path or zero-height opacity traps waiting for IntersectionObserver; all workspace panels must render immediately visible on load.
- Don't: Ensure zero horizontal overflow and zero console errors at both 1440x900 desktop and 390x844 mobile viewports, and honor prefers-reduced-motion across every transition and spring animation.

## Motion
- Physical spring easing (cubic-bezier(0.22, 1.28, 0.36, 1), 240ms) on sliding segmented-control indicators, magnetic scrubber snap transitions, and drawer reveals.
- Tactile mechanical press detents: interactive keys carry a crisp 2px 2px 0px #111318 hard offset shadow that depresses cleanly to 0px 0px 0px with translate(2px, 2px) on active press.
- Synthesized Web Audio API micro-sounds (soft 18ms filtered mechanical click on knob/scrubber detents, crisp 12ms toggle pop on optical grid switches, gentle two-note harmonic chime on token copy/export) initialized strictly after first user gesture with an always-visible mute/unmute toggle in the top bar.
- Full prefers-reduced-motion compliance: collapses spring physics and transitions to instant crisp state switches with zero motion discomfort.

## Imagery
100% precision code-drawn architectural SVG graphics: Vernier millimeter ruler scrubber, multi-step fluid clamp() slope graph with interactive playhead, live SVG optical typography grid (baseline, cap-height, x-height, column gutters), semicircular characters-per-line readability dial, and custom geometric caliper brand mark. Zero external photographs or raster bitmaps.

## Tone
Swiss editorial precision: architectural, tactile, methodical, unhurried, and deeply functional without marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/fluid-typography-optical-grid-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
