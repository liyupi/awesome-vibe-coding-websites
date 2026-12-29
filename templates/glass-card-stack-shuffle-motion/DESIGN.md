---
name: "Glass Card Stack Shuffle Motion"
rounded: "full"
colors:
  pure_studio_white: "#FFFFFF"
  frosted_alabaster_glass: "#F6F8FC"
  refracted_rim_silver: "#DCE4F0"
  optical_slate_ink: "#0F172A"
  architectural_graphite: "#64748B"
  optical_cobalt: "#2563EB"
  prism_cyan: "#06B6D4"
  spectral_violet: "#7C3AED"
  signal_emerald: "#059669"
typography:
  glass_card_headlines_key_metrics: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  card_descriptions_popover_controls: { family: "Inter", weights: [400, 500, 600] }
  card_index_tags_telemetry_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh pure crisp studio white stage with zero page scroll and zero permanent top/side/bottom chrome; the sculpted 3D optical-glass card stack and its soft studio floor shadows occupy >= 75% focal dominance dead-center with balanced gallery white margins (minimum 6% inset on desktop 1440x900 and 5% on mobile 390x844). Bottom-right floating action pill sits 16px inset from viewport edges; Controls popover uses 16px internal padding and 12px row spacing."
radius: "28px optical corner radius on the sculpted 3D frosted-glass cards, 16px on embedded procedural micro-visual frames and the floating glass Controls popover, 999px full capsule on the floating action pill, card category pills, and deck indicator dots, and 10px on segmented switches and code tabs."
---

# Glass Card Stack Shuffle Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed crisp studio white (#FFFFFF) 60fps deterministic motion block showcasing a silky 3D frosted optical-glass feature card stack automatically peeling, tilting, and shuffling cleanly through 4 crisp product-highlight cards with layered architectural depth shadows, diagonal specular sheen sweeps, and procedural card micro-diagrams driven by a pure t in [0, 1] Canvas 2D engine. On initial load, only the live looping 60fps motion stage occupying 75%+ dead-center and ONE collapsed bottom-right translucent corner pill (<= 40px tall) appear; Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: Product designers, design engineers, SaaS launch marketers, and creative developers crafting crisp light-mode feature reels and gallery-clean product showcase loops.
- Tone: Architectural, airy, optical, silky, and Swiss-minimal — pure studio white daylight clarity with refractive glass depth and crisp kinetic poise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Studio White** `#FFFFFF` — Full-bleed 100dvh viewport surround, gallery studio stage floor, and specular glass highlight cores
- **Frosted Alabaster Glass** `#F6F8FC` — Translucent optical-glass card body fill, soft layered card depth tint, and light-glass popover substrate
- **Refracted Rim Silver** `#DCE4F0` — 1px beveled optical card edge border, stacked deck divider hairlines, and collapsed action pill outline
- **Optical Slate Ink** `#0F172A` — High-contrast card display headlines, metric readouts, and primary popover headings
- **Architectural Graphite** `#64748B` — Card index labels ('01 / 04'), concise feature descriptions, and secondary control captions
- **Optical Cobalt** `#2563EB` — Card 01 luminous orbital mesh accent, primary active UI control tint, and glass edge prism dispersion
- **Prism Cyan** `#06B6D4` — Card 02 flowing harmonic spline glow and cool chromatic edge sheen along tilting glass cards
- **Spectral Violet** `#7C3AED` — Card 02–04 gradient depth aura, soft optical refraction fringe, and active deck indicator bloom
- **Signal Emerald** `#059669` — Card 03 verified shield pulse ring and instant code-copied confirmation state

## Typography
- **Glass Card Headlines & Key Metrics** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Card Descriptions & Popover Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Card Index Tags, Telemetry & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh pure crisp studio white stage with zero page scroll and zero permanent top/side/bottom chrome; the sculpted 3D optical-glass card stack and its soft studio floor shadows occupy >= 75% focal dominance dead-center with balanced gallery white margins (minimum 6% inset on desktop 1440x900 and 5% on mobile 390x844). Bottom-right floating action pill sits 16px inset from viewport edges; Controls popover uses 16px internal padding and 12px row spacing.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D optical glass surfaces, translucent layered frost tints, 1px specular bevel highlights, chromatic dispersion edges, soft multi-pass floor shadows, and four bespoke vector micro-diagrams (orbital mesh, harmonic Bezier spline, geometric prism shield, radiating edge matrix) on pure studio white (#FFFFFF). Zero external photographs, zero bitmaps, and zero hardware frames.

## Shapes
- Border radius: 28px optical corner radius on the sculpted 3D frosted-glass cards, 16px on embedded procedural micro-visual frames and the floating glass Controls popover, 999px full capsule on the floating action pill, card category pills, and deck indicator dots, and 10px on segmented switches and code tabs. (token: `full`)

## Components
- Full-Bleed Studio White 60fps 3D Glass Card Stage (Fixed 100vw x 100dvh pure crisp studio white (#FFFFFF) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 75% viewport dominance across 1440x900 desktop and 390x844 mobile with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Floating Action Pill (Fixed bottom-4 right-4 z-30 inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full; strictly <= 40px height and zero horizontal overflow on 390x844 mobile.)
- On-Demand Light-Glass Controls & Export Popover (Fixed bottom-16 right-4 z-40 frosted white glass panel (bg-white/92 backdrop-blur-2xl border border-[#DCE4F0] rounded-2xl p-4 shadow-xl) with crisp spacing and >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-white/95 backdrop-blur-2xl border-l border-[#DCE4F0] with sticky tab switcher header and independently scrollable JetBrains Mono code panel.)

## Do's and Don'ts
- Don't: NO permanent top toolbar, NO permanent right inspector sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the pure crisp studio white (#FFFFFF) 100dvh motion stage must center the 3D optical-glass card stack at >= 75% focal dominance with only ONE collapsed bottom-right translucent pill (<= 40px tall).
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating pill, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no jsDelivr, unpkg, cdnjs, or Google Fonts links) anywhere in index.html, TypeScript source, or the copyable HTML+GSAP (HyperFrames), Remotion TSX, and React Motion code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never reference real software brands, operating systems, or design tools (no Apple, Linear, Stripe, Notion, Figma, Framer, Raycast, Arc, Vercel), never draw recognizable commercial device bezels, phone notches, or OS traffic-light window controls, and never show real calendar dates or years anywhere.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Card SFX toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) plus IntersectionObserver; the full-bleed studio white motion canvas must paint immediately visible on load with zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Deterministic 60fps seamless periodic loop driven strictly by normalized time t in [0, 1] (default 480 frames = 8.0s base cycle = 4 equal 2.0s beats, speed-scalable 0.5x–2.0x) cycling cleanly through all 4 cards and wrapping identically at frame 0.
- Four-phase per-card shuffle kinematics (local beat u in [0, 1]): [0.00–0.44] front optical hold with delicate vertical levitation (±3px), alive 60fps procedural card diagram motion, and diagonal specular sheen sweep across the glass pane; [0.44–0.68] silky 3D peel-lift upward-right along a smooth cubic Bezier arc with 3D yaw foreshortening (up to 22deg) and subtle roll tilt (up to 9deg) as the sheen flares along the beveled edge; [0.68–0.88] clean depth-handoff swing smoothly behind the rear stack slot with zero Z-clipping while cards 1–3 glide forward one depth rank with elastic spring ease; [0.88–1.00] poised settle and deck dot sync.
- Multi-layered studio floor shadow responds dynamically to each card's altitude and lateral peel displacement, expanding softly and lightening as the peeling card lifts off the stack.
- Subtle interactive pointer tilt parallax gently shifts the stack's optical reflection angle on desktop hover, and clicking the stage smoothly advances to the next card beat without disturbing deterministic WebM/PNG export parity.
- Under prefers-reduced-motion: reduce, pause cleanly on the hero composition frame (t = 0.06, Card 01 crisp dead-center with staggered optical-glass depth cards 02–04 fanning neatly behind it) while keeping manual card stepping, scrubbing, popover editing, and WebM/PNG exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D optical glass surfaces, translucent layered frost tints, 1px specular bevel highlights, chromatic dispersion edges, soft multi-pass floor shadows, and four bespoke vector micro-diagrams (orbital mesh, harmonic Bezier spline, geometric prism shield, radiating edge matrix) on pure studio white (#FFFFFF). Zero external photographs, zero bitmaps, and zero hardware frames.

## Tone
Architectural, airy, optical, silky, and Swiss-minimal — pure studio white daylight clarity with refractive glass depth and crisp kinetic poise.

---
— Prompt by VibeFather · https://vibefather.ai/t/glass-card-stack-shuffle-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
