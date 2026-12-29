---
name: "Baby Growth Parenting Log App"
rounded: "full"
colors:
  sunlit_linen: "#FAF6F0"
  warm_parchment: "#F1E9DD"
  pure_cotton: "#FFFFFF"
  linen_hairline: "#E4D9C9"
  deep_espresso: "#241D18"
  warm_taupe: "#685B52"
  botanical_sage: "#2A6B58"
  sage_mist: "#E3F1EC"
  terracotta_peach: "#D9663D"
  soft_apricot: "#FDECE4"
  honey_ochre: "#C48423"
typography:
  display_section_headings: { family: "Fraunces", weights: [500, 600, 700] }
  ui_body_navigation: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  timers_metrics_percentiles: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "8px tactile base grid; 16px outer padding on 390px mobile with 84px bottom clearance above the fixed tab bar; 24px–32px generous breathing room inside desktop split panels with 20px card padding and max content container 1240px."
radius: "Soft tactile pebble corners: 22px on primary workspace cards and bottom sheets, 14px on timer buttons and quick-log tiles, 999px full pills on status chips, caregiver avatars, and segmented switches."
---

# Baby Growth Parenting Log App — Design System

## Overview
Build [BRAND], a warm, tactile, responsive mobile-first infant care and growth tracking web app for logging live feeding and sleep timers, diaper changes, WHO-style illustrative weight/length percentile curves, milestone journal entries, and caregiver handoff summaries—all persisted locally in localStorage with subtle gesture-gated Web Audio feedback and zero backend.

- Audience: New parents, co-parents, and family caregivers tracking daily infant feeding, naps, growth trends, and early milestones across phone and desktop.
- Tone: Warm, reassuring, tactile, and unhurried—like a sunlit linen nursery notebook engineered with crisp modern clarity; strictly an illustrative personal wellness log, never medical advice.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Linen** `#FAF6F0` — Primary warm daylight application canvas across all views
- **Warm Parchment** `#F1E9DD` — Recessed well surface for segmented toggles, chart framing, and desktop rail backdrop
- **Pure Cotton** `#FFFFFF` — Elevated tactile workspace cards, bottom sheets, and mobile tab bar surface
- **Linen Hairline** `#E4D9C9` — Crisp 1px structural card borders, divider rules, and chart grid lines
- **Deep Espresso** `#241D18` — High-contrast primary headings, timer digits, and primary body ink
- **Warm Taupe** `#685B52` — Secondary labels, elapsed captions, chart axes, and wellness disclaimer copy
- **Botanical Sage** `#2A6B58` — Primary strong accent for sleep timer ring, active navigation pill, growth median curve, and confirm CTAs
- **Sage Mist** `#E3F1EC` — Soft botanical tint behind sleep chips, active rail indicator, and percentile inner band
- **Terracotta Peach** `#D9663D` — Secondary strong accent appearing directly in the top hero summary, live feeding timer ring, and quick-log feed action
- **Soft Apricot** `#FDECE4` — Warm peach chip fill for feeding badges, milestone moments, and handoff alerts
- **Honey Ochre** `#C48423` — Diaper summary accent, milestone completion stars, and sound chime active indicator

## Typography
- **Display & Section Headings** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **UI Body & Navigation** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Timers, Metrics & Percentiles** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: 8px tactile base grid; 16px outer padding on 390px mobile with 84px bottom clearance above the fixed tab bar; 24px–32px generous breathing room inside desktop split panels with 20px card padding and max content container 1240px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn visuals: custom warm botanical SVG logo emblem (nested leaf cradle), bespoke SVG infant profile botanical illustration badge, circular radial SVG timer gauges, interactive SVG daily stacked rhythm bar chart, interactive multi-band SVG WHO-style growth percentile chart, and delicate line-art SVG milestone emblems. Zero photographs, zero stock images, zero external URLs.

## Shapes
- Border radius: Soft tactile pebble corners: 22px on primary workspace cards and bottom sheets, 14px on timer buttons and quick-log tiles, 999px full pills on status chips, caregiver avatars, and segmented switches. (token: `full`)

## Components
- Responsive PWA Shell & Top Studio Bar (Full-viewport CSS grid on desktop (240px fixed left rail + fluid scrollable main canvas up to 1240px) collapsing to a single-column vertical flow with sticky 60px top header and fixed 68px bottom tab bar on mobile.)
- Caregiver Handoff Summary Hero (Two-column split bento banner inside a rounded 22px card featuring a subtle warm sage-to-apricot duotone radial wash on Pure Cotton with a crisp 1px Linen Hairline border and three tabular-numeral stat tiles underneath.)
- One-Tap Live Feeding & Sleep Timer Studio (Equal 2-column grid on desktop (gap 20px) stacking cleanly into full-width tactile cards on 390px mobile with >= 48px primary pill buttons.)
- Quick Diaper Chips & Daily Rhythm Chart (5-column / 7-column asymmetric desktop split (gap 20px), stacking vertically on mobile with full-width responsive SVG viewBox scaling.)
- Timeline Filter Strip & Shift Totals (Horizontal wrap toolbar with 3 KPI summary cards above and scrollable pill filters with >= 44px height on mobile.)
- Chronological Care Activity Stream (Clean vertical timeline rail on Pure Cotton cards connected by a subtle 1.5px Linen Hairline vertical thread; single-column readable list up to 920px centered inside the workspace.)

## Do's and Don'ts
- Don't: Never draw a fake phone bezel, iPhone notch, status bar mockup, or device frame around the interface—the browser viewport itself IS the responsive PWA.
- Don't: Never include any external CDN script, stylesheet, font link, audio file, or remote image URL.
- Don't: Never include any backend, API fetch, login screen, or empty initial state—the first screen must immediately show pre-populated fictional data persisted in localStorage.
- Don't: Never display four-digit calendar years or specific calendar dates anywhere in logs, charts, milestones, or metadata; use relative durations ('48m ago', 'Today', 'Yesterday', 'Month 5') exclusively.
- Don't: Never make medical claims, diagnose conditions, or use real hospital, clinic, pediatrician, or baby-app brand names.
- Don't: Never render any third-party template credit badge, generator watermark, or external attribution link anywhere inside the application UI chrome, cards, or footer—keep the interface 100% branded to [BRAND].
- Don't: Use href='#' only on any decorative anchor tags and <button type='button'> with hash synchronization for view switching—never use external links or bare directory paths.
- Don't: Never autoplay Web Audio before an explicit user interaction, and always expose a clearly labeled mute/unmute toggle in the top bar.
- Don't: Never emit source maps in production builds or hide primary sections with clip-path/zero-opacity IntersectionObserver traps.

## Motion
- Physical press detent on every one-tap logger and chip: active scale(0.97) with 120ms cubic-bezier(0.22, 1, 0.36, 1) spring rebound and tactile border shift
- Active timer progress ring animates smoothly around the circular SVG track with a gentle 2.4s breathing halo while running
- Bottom sheet / slide-over drawer glides into place over 260ms cubic-bezier(0.16, 1, 0.3, 1) with soft translucent linen backdrop blur
- View transitions between Log, Timeline, Growth, and Milestones use subtle 180ms opacity and 6px vertical settle with content always visible by default
- Web Audio API synthesizes a soft wooden marimba click (520Hz→380Hz, 45ms) on quick logs and a gentle two-note sage chime (523Hz + 659Hz, 180ms) on timer completion, strictly unlocked on first user gesture and controlled by a visible top-bar Sound On/Off pill

## Imagery
100% crisp code-drawn visuals: custom warm botanical SVG logo emblem (nested leaf cradle), bespoke SVG infant profile botanical illustration badge, circular radial SVG timer gauges, interactive SVG daily stacked rhythm bar chart, interactive multi-band SVG WHO-style growth percentile chart, and delicate line-art SVG milestone emblems. Zero photographs, zero stock images, zero external URLs.

## Tone
Warm, reassuring, tactile, and unhurried—like a sunlit linen nursery notebook engineered with crisp modern clarity; strictly an illustrative personal wellness log, never medical advice.

---
— Prompt by VibeFather · https://vibefather.ai/t/baby-growth-parenting-log-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
