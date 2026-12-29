---
name: "Split Before-After Reveal Motion"
rounded: "full"
colors:
  studio_pure_white: "#FFFFFF"
  architectural_alabaster: "#F5F7FA"
  optical_slate_ink: "#0F172A"
  drafting_graphite: "#64748B"
  hairline_silver: "#E2E8F0"
  optical_cobalt: "#2563EB"
  refracted_cyan: "#06B6D4"
  prismatic_violet: "#7C3AED"
  signal_emerald: "#059669"
typography:
  display_visual_card_headlines: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  interface_controls_labels: { family: "Inter", weights: [400, 500, 600] }
  wireframe_specs_readouts_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh studio white stage with zero page scroll and zero permanent side/top/bottom chrome; the elevated before/after visual card occupies >= 75% of the centered viewport with balanced crisp white gallery margins (at least 6% inset on desktop and 5% on 390px mobile). Floating bottom-right pill sits 16px inset from bottom and right edges; popover uses 16px padding and 12px row spacing."
radius: "24px optical rounding on the main before/after comparison card, 999px full capsule on the floating action pill, lens handle ring, and Before/After corner badges, 16px on the floating glass Controls popover, and 10px on segmented switches and code tabs."
---

# Split Before-After Reveal Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed studio white (#FFFFFF) 60fps deterministic motion block showcasing an optical glass comparison wiper gliding smoothly across a crisp before/after visual card (Wireframe Spec -> Polished Optical UI default, plus Raw Log -> Graded Cinema preset) with velocity easing, glowing hairline lens handle, subtle refracted edge shimmer, and live interactive scrub override on hover or drag. On initial load, only the live looping 60fps comparison card and one tiny collapsed bottom-right translucent action pill appear; floating glass Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: Product designers, design engineers, SaaS launch teams, colorists, and motion creators showcasing visual upgrades, UI refactors, and look-development comparisons.
- Tone: Architectural, crisp, tactile, optical, and Swiss-minimal — pure studio white gallery precision where every hairline and glass refraction counts.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Pure White** `#FFFFFF` — Full-bleed 100dvh viewport surround and seamless gallery studio stage backdrop
- **Architectural Alabaster** `#F5F7FA` — Wireframe Spec blueprint surface, subtle drafting grid field, and light-glass pill fill
- **Optical Slate Ink** `#0F172A` — High-contrast typography, polished UI dark telemetry surfaces, and crisp popover headings
- **Drafting Graphite** `#64748B` — Wireframe technical dimension callouts, schematic skeleton lines, and secondary control text
- **Hairline Silver** `#E2E8F0` — 1px comparison card perimeter frame, schematic structural outlines, and frosted glass borders
- **Optical Cobalt** `#2563EB` — Primary luminous accent in the Polished Optical UI layer, glowing wiper halo, and active UI controls
- **Refracted Cyan** `#06B6D4` — Left prismatic dispersion shimmer along the optical glass blade and telemetry spline highlights
- **Prismatic Violet** `#7C3AED` — Right chromatic edge refraction fringe during high-velocity sweeps and graded-cinema accents
- **Signal Emerald** `#059669` — Verified live status pill inside the polished visual card and copy-confirmation indicator

## Typography
- **Display & Visual Card Headlines** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Interface Controls & Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Wireframe Specs, Readouts & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh studio white stage with zero page scroll and zero permanent side/top/bottom chrome; the elevated before/after visual card occupies >= 75% of the centered viewport with balanced crisp white gallery margins (at least 6% inset on desktop and 5% on 390px mobile). Floating bottom-right pill sits 16px inset from bottom and right edges; popover uses 16px padding and 12px row spacing.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D vector and optical artwork — pixel-registered Swiss wireframe blueprints transforming into frosted glass optical UI, plus an alternate procedural Raw Log to Graded Cinema twilight architectural vista. Zero bitmaps, zero external images, zero commercial device bezels or OS window traffic lights.

## Shapes
- Border radius: 24px optical rounding on the main before/after comparison card, 999px full capsule on the floating action pill, lens handle ring, and Before/After corner badges, 16px on the floating glass Controls popover, and 10px on segmented switches and code tabs. (token: `full`)

## Components
- Full-Bleed Studio White 60fps Split Stage (Fixed 100vw x 100dvh pure white (#FFFFFF) container (overflow-hidden) centering the high-DPI comparison canvas at >= 75% viewport occupancy across 16:9, 9:16, 1:1, and Alpha aspect modes (Alpha displays a faint studio checkerboard only in live preview while exporting true alpha=0 transparency).)
- Optical Glass Comparison Wiper & Live Scrub Engine (Full card height vertical optical splitter dynamically positioned between 5% and 95% of card width with responsive pointer-capture hit zone (minimum 44px touch target around the lens handle on 390px mobile).)
- Collapsed Bottom-Right Floating Action Pill (Fixed bottom-4 right-4 z-30 inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full; never exceeds 40px height or overflows 390x844 mobile.)
- On-Demand Glass Controls Popover & Multi-Engine Code Drawer (Floating glass popover positioned fixed bottom-16 right-4 z-40; slide-over Code drawer positioned fixed inset-y-0 right-0 z-40 with sticky tab header and scrollable JetBrains Mono code panel.)

## Do's and Don'ts
- Don't: NO permanent top toolbar, NO permanent right inspector sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the pure studio white (#FFFFFF) 100dvh motion stage must center the before/after visual card at >= 75% viewport occupancy with only ONE collapsed bottom-right translucent action pill (<= 40px tall).
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating pill, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this zero-chrome pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: No backend, remote asset endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no jsDelivr, unpkg, cdnjs, or Google Fonts links) anywhere in index.html, TypeScript source, or the copyable HTML+GSAP (HyperFrames), Remotion TSX, and React Motion code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never reference real design tools, SaaS apps, camera makers, or film stocks (no Figma, Framer, Linear, Stripe, Apple, Adobe, DaVinci, ARRI, Sony, Kodak), never draw recognizable commercial hardware bezels, laptop notches, or OS traffic-light window buttons, and never display real calendar dates or years anywhere.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Optical SFX toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) plus IntersectionObserver; the full-bleed studio white motion canvas must render immediately visible on load with zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Deterministic 60fps periodic wiper loop (360 frames / 6.0s base cycle, speed-scalable 0.5x–2.0x) traversing smoothly from 14% -> 86% -> 14% via a velocity-eased quintic-cosine kinematic curve with poised 0.6s golden-point rests at each turn.
- Dynamic refracted edge shimmer widens subtly from 14px at rest to 32px at peak sweep velocity, modulating cyan (#06B6D4) and violet (#7C3AED) chromatic dispersion fringe alpha strictly from instantaneous velocity.
- Interactive pointer hover and touch-drag scrub override drives the wiper with critically damped spring follow (smoothly computing real pointer velocity so refraction shimmer and optional audio glide react naturally), then blends cleanly back into the deterministic loop 450ms after pointer exit.
- Micro-animated background vitality inside the Polished Optical UI and Graded Cinema layers (subtle sweeping specular sheen on metric tiles, gently pulsing live emerald indicator, drifting data wave phase) keeps the card unmistakably alive at 60fps even while paused on a split position.
- Under prefers-reduced-motion: reduce, park the wiper cleanly at the iconic 50% center split showcasing both states equally while keeping pointer drag, scene switcher, popover controls, and WebM/PNG exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D vector and optical artwork — pixel-registered Swiss wireframe blueprints transforming into frosted glass optical UI, plus an alternate procedural Raw Log to Graded Cinema twilight architectural vista. Zero bitmaps, zero external images, zero commercial device bezels or OS window traffic lights.

## Tone
Architectural, crisp, tactile, optical, and Swiss-minimal — pure studio white gallery precision where every hairline and glass refraction counts.

---
— Prompt by VibeFather · https://vibefather.ai/t/split-before-after-reveal-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
