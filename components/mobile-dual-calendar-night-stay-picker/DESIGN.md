---
name: "Mobile Dual Calendar Night Stay Picker"
rounded: "full"
colors:
  warm_stone_stage: "#F5F2EA"
  vellum_paper: "#FDFBF6"
  linen_hairline: "#E3DCCE"
  espresso_ink: "#1F1C18"
  stone_taupe: "#6E6659"
  kiln_terracotta: "#B34B2E"
  soft_clay_wash: "#F2DDD4"
  pine_sage: "#2F6A52"
typography:
  editorial_display: { family: "Fraunces", weights: [400, 500, 600] }
  ui_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  numerals_rates_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100svh flex-centered warm stone stage with 24px desktop padding and 16px mobile margin; picker container capped at max-w-[680px] on desktop (two 7-column month grids side-by-side with 28px column gutter) and max-w-[358px] stacked dual-month sheet on 390px mobile, with 44px touch-friendly day cells."
radius: "24px outer vellum picker shell, 999px continuous start/end capsule range pills (rounded-l-full on check-in, rounded-r-full on check-out, flush rectangular inner range bridge), 999px quick-preset chips, and 999px corner Controls/Code pill."
---

# Mobile Dual Calendar Night Stay Picker — Design System

## Overview
A pure zero-chrome warm stone studio stage (#F5F2EA) centering one standalone Mobile Boutique Hotel Dual-Calendar Night Stay Picker component. The picker displays two consecutive months labeled strictly with Month names and day numbers 1–30/31 (never any calendar year), supports tap-to-select Check-In and Check-Out dates with a continuous capsule range fill, renders per-day nightly rate micro-labels and sold-out blackout cells, calculates live total nights and stay pricing in an integrated summary bar with Clear and Reserve actions, and houses optional settings plus copyable React/TSX code inside a compact floating pill strictly pinned at fixed bottom-4 right-4.

- Audience: Product designers, hospitality startups, and frontend engineers building refined mobile and responsive stay reservation pickers.
- Tone: Warm architectural paper, quiet editorial hospitality, precise and unhurried.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Stone Stage** `#F5F2EA` — Pure zero-chrome studio background canvas with subtle paper warmth.
- **Vellum Paper** `#FDFBF6` — Elevated standalone picker card surface with crisp editorial contrast.
- **Linen Hairline** `#E3DCCE` — Fine 1px structural borders, weekday header dividers, and pill outlines.
- **Espresso Ink** `#1F1C18` — Primary high-contrast typography for Month headings, day numerals, and totals.
- **Stone Taupe** `#6E6659` — Weekday abbreviations, secondary captions, nightly rate micro-labels, and helper copy.
- **Kiln Terracotta** `#B34B2E` — Signature active Check-In and Check-Out endpoint capsule fills, Reserve CTA, and active selection accent.
- **Soft Clay Wash** `#F2DDD4` — Continuous horizontal range connector fill linking start and end days across rows.
- **Pine Sage** `#2F6A52` — Off-peak best-rate indicator dot, lowest nightly rate accent, and booking confirmation status.

## Typography
- **Editorial Display** — Fraunces (OFL), weights 400/500/600. Self-host the font files.
- **UI Sans** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Numerals & Rates Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100svh flex-centered warm stone stage with 24px desktop padding and 16px mobile margin; picker container capped at max-w-[680px] on desktop (two 7-column month grids side-by-side with 28px column gutter) and max-w-[358px] stacked dual-month sheet on 390px mobile, with 44px touch-friendly day cells.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted editorial typography, geometric hairline borders, subtle radial paper grain (2% SVG data noise), and Lucide 1.5px stroke icons. Zero external photos or images.

## Shapes
- Border radius: 24px outer vellum picker shell, 999px continuous start/end capsule range pills (rounded-l-full on check-in, rounded-r-full on check-out, flush rectangular inner range bridge), 999px quick-preset chips, and 999px corner Controls/Code pill. (token: `full`)

## Components
- Zero-Chrome Warm Stone Studio Stage (min-h-svh w-full flex items-center justify-center p-4 sm:p-8 bg-[#F5F2EA] relative overflow-x-clip.)
- Standalone Dual-Calendar Night Stay Picker (Centered w-full max-w-[680px] on desktop and max-w-[358px] on 390px mobile; desktop renders the two months in a 2-column grid (grid-cols-1 md:grid-cols-2 gap-7); mobile keeps header and footer visible while the stacked dual-month area fits comfortably (max-h-[380px] overflow-y-auto on <768px so the entire picker sits cleanly inside 390x844 without awkward page clipping).)
- Corner Controls & Code Studio Chrome (Floating bottom-right wrapper `fixed bottom-4 right-4 z-40` with `data-vf-stage-chrome`; popover drawers anchored `fixed bottom-16 right-4` with max-width `min(350px, calc(100vw - 32px))` for Controls and `min(520px, calc(100vw - 32px))` for Code, max-height `72vh` scrollable, warm ivory translucent surface (#FDFBF6/95) with #E3DCCE border.)

## Do's and Don'ts
- Don't: NEVER display any four-digit calendar year anywhere on the frontend UI—neither in month headers, check-in/check-out pills, tooltips, summary text, nor ARIA labels; display Month names (e.g. May, June) and day numbers 1–30/31 ONLY.
- Don't: Never draw a fake phone bezel, notch, device frame, or mobile OS status bar around the calendar picker.
- Don't: Never surround the component with permanent top navigation bars, marketing hero headings, feature sections, or visible page footers; keep the [CREDIT] link strictly inside the collapsible Controls drawer.
- Don't: Always include the attribute data-vf-stage-chrome on the fixed bottom-4 right-4 floating Controls/Code corner wrapper so automated thumbnail and preview capture hides the corner chrome cleanly.
- Don't: Never use any real lodging marketplace, hotel chain, travel booking platform, or competitor brand names anywhere in UI copy, identifiers, or code.
- Don't: Never allow a selected stay range to silently span over sold-out blackout days; handle blocked nights explicitly with graceful feedback.
- Don't: No backend, no external APIs, no CDN scripts or remote fonts, no source maps in dist/, and zero console errors at 1440x900 desktop and 390x844 mobile.
- Don't: Respect prefers-reduced-motion by disabling micro-shake and sliding transitions in favor of crisp instant updates.

## Motion
- Continuous capsule range fill (200ms cubic-bezier(0.22, 1, 0.36, 1)): tapping start day pops a terracotta pill with subtle 0.94 -> 1.0 spring settle; hovering any valid later day projects a soft translucent clay wash (#F7EAE3) bridge and live projected nights count before the second tap locks Check-Out.
- Smooth month-pair paging transition (260ms ease-out) sliding subtly across seasonal pairs (April/May, May/June, June/July, July/August) with month-name-only headers.
- Live total price & night-count micro-transition (180ms ease-out) updating tabular-nums figures cleanly whenever range, preset chip, or currency changes; attempting to bridge across sold-out blackout days triggers a gentle 240ms horizontal micro-shake and concise inline note.
- Optional Web Audio API synthesizes a muted warm paper/woodblock click on day tap, a soft two-note harmonic chime on range completion, and a crisp detent tick on Clear.

## Imagery
100% pure code-crafted editorial typography, geometric hairline borders, subtle radial paper grain (2% SVG data noise), and Lucide 1.5px stroke icons. Zero external photos or images.

## Tone
Warm architectural paper, quiet editorial hospitality, precise and unhurried.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-dual-calendar-night-stay-picker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
