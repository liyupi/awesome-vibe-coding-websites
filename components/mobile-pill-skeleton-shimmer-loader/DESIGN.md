---
name: "Mobile Pill Skeleton Shimmer Loader"
rounded: "full"
colors:
  daylight_mist: "#F5F7FA"
  porcelain_glass: "#FFFFFF"
  cool_bone_track: "#E8EDF4"
  pearl_sweep_sheen: "#F9FBFF"
  hairline_frost: "#E2E8F0"
  deep_slate_ink: "#0F172A"
  cobalt_focus: "#2563EB"
  mint_verified: "#10B981"
  muted_slate: "#64748B"
typography:
  card_headline_workspace_micro_title_segmented_toggle: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  feed_excerpt_author_name_companion_copy_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  speed_readouts_token_counts_phase_labels_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered zero-chrome studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone component stack width w-full max-w-[396px] with compact vertical height (~540px–590px total) so the entire feed card + companion activity row stays centered with generous breathing room and zero clipping on both 1440x900 desktop and 390x844 mobile."
radius: "Outer feed card chassis 24px (rounded-[24px]), companion activity pill card 20px (rounded-[20px]), vector cover tile 16px (rounded-[16px]), skeleton pill bars & category badges full pill (9999px), segmented mode control 12px (rounded-[12px]), corner Controls/Code pill full pill (9999px)."
---

# Mobile Pill Skeleton Shimmer Loader — Design System

## Overview
A standalone, zero-chrome mobile high-craft shimmer skeleton loader with smooth content crossfade for [BRAND], centered on a clean frosted-daylight (#F5F7FA) studio canvas. Displays a sleek mobile feed card and companion activity row seamlessly toggling or auto-cycling between silky diagonal light-sweep shimmer skeletons and populated crisp UI content with staggered opacity-blur reveal, inline Skeleton / Auto / Content toggle & Reload trigger, optional Web Audio glass chime, and compact fixed bottom-4 right-4 Controls & Code pill featuring Reload Demo and Speed controls.

- Audience: Frontend engineers, design-system teams, and mobile product designers crafting zero-CLS shimmer skeleton placeholders and tactile content reveal transitions.
- Tone: Calm workspace clarity, frosted daylight precision, airy minimalism, and silky optical motion.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Mist** `#F5F7FA` — Pure zero-chrome studio canvas backdrop with airy calm neutrality
- **Porcelain Glass** `#FFFFFF` — Primary elevated mobile feed card and companion activity row surface
- **Cool Bone Track** `#E8EDF4` — Base pill skeleton fill tone calibrated for crisp daytime legibility without harsh grey weight
- **Pearl Sweep Sheen** `#F9FBFF` — Silky diagonal light-sweep shimmer specular band gliding across bone pills
- **Hairline Frost** `#E2E8F0` — 1px architectural card borders, segmented pill container strokes, and subtle dividers
- **Deep Slate Ink** `#0F172A` — High-contrast populated headline, active toggle label, and crisp primary icons
- **Cobalt Focus** `#2563EB` — Calm workspace primary accent for category pill, vector banner highlight, active progress beam, and interactive bookmark state
- **Mint Verified** `#10B981` — Ready-state live status indicator dot and companion audit check badge
- **Muted Slate** `#64748B` — Secondary excerpt text, author role metadata, and inactive toggle labels

## Typography
- **Card headline, workspace micro-title & segmented toggle** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Feed excerpt, author name, companion copy & drawer controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Speed readouts, token counts, phase labels & code snippets** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone component stack width w-full max-w-[396px] with compact vertical height (~540px–590px total) so the entire feed card + companion activity row stays centered with generous breathing room and zero clipping on both 1440x900 desktop and 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn frosted-daylight UI surfaces, GPU-accelerated CSS diagonal shimmer pills, and a bespoke procedural inline SVG editorial geometric art banner inside the populated feed card (soft layered translucent cobalt/sky optical grids, concentric lens rings, and precision coordinate ticks). Zero raster photos or external URLs.

## Shapes
- Border radius: Outer feed card chassis 24px (rounded-[24px]), companion activity pill card 20px (rounded-[20px]), vector cover tile 16px (rounded-[16px]), skeleton pill bars & category badges full pill (9999px), segmented mode control 12px (rounded-[12px]), corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Frosted Daylight Studio Stage (Full-viewport centered flex canvas (`min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8`) displaying ONLY the standalone centered Mobile Pill Skeleton Shimmer Loader component (`w-full max-w-[396px]`, 0px horizontal overflow at 390x844 and 1440x900).)
- Inline Feed Micro-Header & Mode Switcher (Horizontal flex row (`items-center justify-between gap-2 mb-3`) directly above the primary card inside the `max-w-[396px]` container, staying compact on 390px mobile without wrapping.)
- Primary Shimmer-to-Content Feed Card & Companion Pill Row (Vertical flex stack (`gap-3 w-full`) inside the centered `max-w-[396px]` component container; strict pixel-matched skeleton and content heights ensuring 0px vertical jump during crossfade.)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening frosted popover drawers (`w-[320px]` for Controls, `w-[450px]` for Code, `max-w-[calc(100vw-32px)]`) with Escape and outside-click dismiss.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero description, marketing paragraphs, or page footer outside the centered standalone shimmer feed card component.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the #F5F7FA studio canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware frame, bezel, notch, Dynamic Island, or mobile OS status bar around the component.
- Don't: Do NOT allow any vertical layout jump (CLS) when transitioning between shimmer skeletons and populated UI content.
- Don't: Do NOT mention any real social apps, workspace SaaS products, news outlets, or competitor names anywhere in copy, comments, or code.
- Don't: Do NOT display any calendar dates, years, or clock timestamps anywhere on the card or UI.
- Don't: Do NOT load external fonts, images, CDN scripts, remote audio files, or backend APIs — bundle fonts via Fontsource, draw the cover art inline in SVG, and synthesize optional audio locally with Web Audio API.
- Don't: Do NOT emit source maps (`build.sourcemap: false`) and ensure strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Silky diagonal light-sweep shimmer animates a tilted 28-degree multi-stop translucent pearl gradient (#E8EDF4 -> #F9FBFF -> #E8EDF4) smoothly across every pill bone in phase-locked synchronization using GPU-accelerated transform translateX so all bones share one cohesive traveling beam of light
- Auto-Cycle default mode opens smoothly on a live shimmer sweep (~0.95s) before crossfading seamlessly into populated UI content via a 6-stage staggered opacity-blur reveal (opacity 0 -> 1, filter blur(6px) -> blur(0px), translateY 4px -> 0px with 55ms slot stagger across author bar, vector banner, headline, excerpt lines, footer chips, and companion row), holds populated content cleanly for 3.2s, and loops smoothly with a subtle hairline phase bar
- Every skeleton slot and populated slot occupies the exact same CSS grid cell (col-start-1 row-start-1) so transitioning between Shimmer and Content produces strictly 0px layout shift (CLS = 0)
- Segmented toggle inside the card header ('Skeleton' / 'Auto' / 'Content') uses a shared-layout Motion spring indicator (stiffness 520, damping 36) and clicking the inline Reload button spins its refresh icon 360deg while triggering an immediate fresh shimmer-to-reveal crossfade
- All shimmer sweeps, blur crossfades, and icon spins respect prefers-reduced-motion by using subtle static opacity breathing and crisp 120ms crossfades with zero blur filter thrash or translate movement

## Imagery
100% pure code-drawn frosted-daylight UI surfaces, GPU-accelerated CSS diagonal shimmer pills, and a bespoke procedural inline SVG editorial geometric art banner inside the populated feed card (soft layered translucent cobalt/sky optical grids, concentric lens rings, and precision coordinate ticks). Zero raster photos or external URLs.

## Tone
Calm workspace clarity, frosted daylight precision, airy minimalism, and silky optical motion.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-pill-skeleton-shimmer-loader · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
