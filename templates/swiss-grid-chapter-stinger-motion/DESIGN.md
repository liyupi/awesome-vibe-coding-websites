---
name: "Swiss Grid Chapter Stinger Motion"
rounded: "none"
colors:
  archival_alabaster: "#F5F4F0"
  warm_rag_paper: "#EAE8E1"
  graphite_grid_hairline: "#D2CFC6"
  swiss_signal_vermilion: "#E03C28"
  archival_carbon_ink: "#111111"
  editorial_graphite: "#5C5B56"
  precision_slate_rule: "#2A2A27"
typography:
  oversized_chapter_index_two_line_grotesque_title: { family: "Archivo", weights: [600, 700, 800, 900] }
  popover_controls_action_capsule: { family: "Inter", weights: [400, 500, 600] }
  column_indices_running_telemetry_coordinates_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh Swiss archival alabaster canvas (#F5F4F0) with zero page scroll and zero permanent headers/sidebars/footers; the exposed 12-column hairline grid spans the viewport inside crisp 6% desktop (5% mobile) print-poster margins, with the monumental chapter index '01', vermilion anchor geometry, two-line section title, and running telemetry coordinates commanding >= 75% focal authority. Bottom-right floating capsule sits 16px inset from viewport edges; Controls popover uses 16px padding and 12px row spacing."
radius: "0px razor-sharp architectural corners on all on-canvas Swiss geometric wipes, vermilion anchor blocks, structural rules, and index frames; 999px refined capsule on the bottom-right floating action pill; 12px subtle framing on the floating Controls popover and 8px on segmented switches and code tabs."
---

# Swiss Grid Chapter Stinger Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed Swiss archival alabaster (#F5F4F0) 60fps deterministic editorial video chapter divider stinger: exposed hairline 12-column architectural grid lines draw in with crisp mechanical precision, a bold signal vermilion (#E03C28) geometric wipe reveals an oversized grotesque chapter index ('01') paired with a crisp two-line section title and subtle running tabular telemetry coordinates, holds poised for clear editorial pacing, and exits cleanly in a pure t in [0, 1] Canvas 2D loop. On initial load, only the full-bleed 60fps Swiss motion stage and ONE collapsed bottom-right floating capsule tagged with data-vf-stage-chrome (<= 40px tall) appear; Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: Video essayists, editorial filmmakers, design studios, technical educators, and motion designers creating sharp International Typographic Style chapter dividers and section stingers.
- Tone: Architectural, mechanical, editorial, authoritative, and Swiss-minimal — crisp archival paper contrast, razor-sharp 0px geometry, and surgical vermilion discipline.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Alabaster** `#F5F4F0` — Full-bleed 100dvh Swiss editorial paper canvas, studio stage floor, and crisp alabaster popover surface
- **Warm Rag Paper** `#EAE8E1` — Subtle active column band tint, inset control panel contrast fill, and code drawer secondary surface
- **Graphite Grid Hairline** `#D2CFC6` — Exposed 1px 12-column vertical/horizontal architectural grid lines and margin framing hairlines
- **Swiss Signal Vermilion** `#E03C28` — Signature geometric wipe block, chapter index marker rule, registration pulse square, and active pill accent
- **Archival Carbon Ink** `#111111` — Oversized grotesque chapter index '01', bold two-line section title, registration crosshairs, and primary UI text
- **Editorial Graphite** `#5C5B56` — Running tabular telemetry coordinates, column index numerals (01–12), series caption, and secondary control labels
- **Precision Slate Rule** `#2A2A27` — Heavy 2px structural horizontal anchor rule anchoring the chapter index and title lockup

## Typography
- **Oversized Chapter Index & Two-Line Grotesque Title** — Archivo (OFL), weights 600/700/800/900. Self-host the font files.
- **Popover Controls & Action Capsule** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Column Indices, Running Telemetry Coordinates & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh Swiss archival alabaster canvas (#F5F4F0) with zero page scroll and zero permanent headers/sidebars/footers; the exposed 12-column hairline grid spans the viewport inside crisp 6% desktop (5% mobile) print-poster margins, with the monumental chapter index '01', vermilion anchor geometry, two-line section title, and running telemetry coordinates commanding >= 75% focal authority. Bottom-right floating capsule sits 16px inset from viewport edges; Controls popover uses 16px padding and 12px row spacing.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D Swiss International graphic architecture: subtle procedural archival rag-paper grain, exposed 12-column hairline drafting grid with registration crosshairs, sharp 0px signal vermilion geometric wipes, monumental grotesque typography, and crisp tabular telemetry readouts on archival alabaster (#F5F4F0). Zero photographs, zero bitmaps, and zero commercial hardware or broadcast network logos.

## Shapes
- Border radius: 0px razor-sharp architectural corners on all on-canvas Swiss geometric wipes, vermilion anchor blocks, structural rules, and index frames; 999px refined capsule on the bottom-right floating action pill; 12px subtle framing on the floating Controls popover and 8px on segmented switches and code tabs. (token: `none`)

## Components
- Full-Bleed Swiss Alabaster 60fps Editorial Stinger Stage (Fixed 100vw x 100dvh archival alabaster container (overflow-hidden, bg-[#F5F4F0]) centering the DPR-scaled HTML5 Canvas across 1440x900 desktop and 390x844 mobile with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full with data-vf-stage-chrome attribute; strictly <= 40px height and zero horizontal overflow on 390x844 mobile.)
- On-Demand Swiss Controls & Export Popover (Fixed bottom-16 right-4 z-40 archival alabaster panel (bg-[#F5F4F0]/95 backdrop-blur-2xl border border-[#111111]/15 rounded-xl p-4 shadow-xl) with sharp architectural alignment and >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#F5F4F0]/97 backdrop-blur-2xl border-l border-[#111111]/15 with sticky tab header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed Swiss archival alabaster (#F5F4F0) 100dvh motion stage must present the exposed 12-column grid, vermilion wipe, oversized chapter index, and two-line title cleanly with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no jsDelivr, unpkg, cdnjs, or Google Fonts links) anywhere in index.html, TypeScript source, or the copyable HyperFrames (HTML+GSAP), Remotion TSX, and Web (React Motion) code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never reference real publishing houses, broadcasters, design brands, or software companies (no Monocle, Braun, Vitra, Swissair, Apple, Adobe, Figma, Linear, Vercel), never draw recognizable commercial hardware silhouettes, and never display real calendar dates or years anywhere.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Shutter SFX toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) plus IntersectionObserver; the full-bleed alabaster Swiss canvas must paint immediately visible from t = 0.00 with zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Deterministic 60fps seamless periodic loop driven strictly by normalized time t in [0, 1] (default 360 frames = 6.0s base cycle, speed-scalable 0.5x–2.0x) engineered for broadcast editorial timing with zero blank frames.
- Phase 1 — Mechanical 12-Column Grid Draw-In (t = 0.00 to 0.22): exposed 1px vertical 12-column hairlines, 6 horizontal modular baseline divisions, corner print registration crosshairs (+), and top-rail column numbers (01–12) rule themselves across the alabaster canvas in tight staggered mechanical cadence (cubic-bezier(0.22, 1, 0.36, 1)), with the outer archival frame and initial grid verticals already drawing at t = 0.00.
- Phase 2 — Vermilion Geometric Wipe & Typographic Reveal (t = 0.14 to 0.38): a razor-sharp Swiss Signal Vermilion (#E03C28) geometric block sweeps left-to-right across columns 1–12 along a fast exponential-out curve, then retracts horizontally to uncover the monumental Archivo 900 chapter index ('01') on columns 1–5 and the flush-left two-line grotesque section title ([TITLE_LINE_1] / [TITLE_LINE_2]) on columns 6–12, accompanied by a crisp vermilion vertical bar and sliding baseline anchor rule.
- Phase 3 — Poised Editorial Hold & Live Telemetry (t = 0.38 to 0.84): the complete Swiss chapter poster locks in crisp museum stillness for unambiguous legibility while subtle running tabular telemetry coordinates, real-time frame/phase readout ('GRID 12×6 · 60.00 FPS · PH 0.52'), and a delicate micro-vermilion column scanner tick smoothly along the bottom hairline rule.
- Phase 4 — Choreographed Shutter Exit (t = 0.84 to 1.00): a crisp vermilion exit slice sweeps cleanly across the typographic lockup as the text masks out along column seams and grid lines retract with mechanical discipline to seamlessly rejoin t = 0.00. Under prefers-reduced-motion: reduce, park cleanly at the iconic editorial hold frame (t = 0.56) while keeping scrubbing, live editing, and WebM/PNG exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D Swiss International graphic architecture: subtle procedural archival rag-paper grain, exposed 12-column hairline drafting grid with registration crosshairs, sharp 0px signal vermilion geometric wipes, monumental grotesque typography, and crisp tabular telemetry readouts on archival alabaster (#F5F4F0). Zero photographs, zero bitmaps, and zero commercial hardware or broadcast network logos.

## Tone
Architectural, mechanical, editorial, authoritative, and Swiss-minimal — crisp archival paper contrast, razor-sharp 0px geometry, and surgical vermilion discipline.

---
— Prompt by VibeFather · https://vibefather.ai/t/swiss-grid-chapter-stinger-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
