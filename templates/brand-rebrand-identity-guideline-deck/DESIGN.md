---
name: "Brand Rebrand Identity Guideline Deck"
rounded: "none"
colors:
  linen_stage: "#EAE4D9"
  warm_archival_paper: "#F5F1E8"
  soft_cotton_surface: "#EDE7DA"
  warm_graphite_rule: "#D4CCBC"
  foundry_charcoal: "#151412"
  editorial_slate: "#5B564D"
  international_vermilion: "#D9381E"
  architectural_cobalt: "#1D4ED8"
  mineral_ochre: "#B87D28"
typography:
  editorial_display_headlines_and_specimen_pull_quotes: { family: "Fraunces", weights: [400, 600, 700] }
  swiss_neo_grotesk_subheads_ui_controls_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  hex_tokens_grid_coordinates_modular_ratios_and_slide_counters: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Desktop (>= 768px) renders a crisp viewport-fitted 16:9 slide frame inside 100vh with 24px outer stage margin, 36px–44px internal Swiss slide padding, and 20px–24px modular column gutters. Mobile (< 768px) renders all 12 slides vertically stacked in normal document flow with 20px horizontal page padding and 16px vertical gaps between framed editorial cards so every slide is immediately scrollable and readable."
radius: "Crisp Swiss editorial geometry: 8px outer 16:9 slide canvas frame, 6px specimen cards and interactive tool trays, 4px buttons, segmented switches, and WCAG pass/fail chips, 0px architectural poster mockups and grid rulers."
---

# Brand Rebrand Identity Guideline Deck — Design System

## Overview
A 12-slide 16:9 Swiss-editorial global brand identity and rebrand guideline presentation deck for [BRAND], prepared by [STUDIO_NAME] as [EDITION_TAG]. Combines warm archival paper minimalism and bold vermilion-cobalt typographic discipline with a live global Light/Dark brand polarity switch, full keynote controls (arrows, overview grid, speaker notes + timer, fullscreen, 12-page 16:9 print-to-PDF), and four embedded interactive design-system sandboxes (logo clear-space grid inspector, modular type-scale editor, WCAG contrast tester, and motion easing signature previewer).

- Audience: Executive brand committees, CMOs, creative directors, product design leads, and global marketing teams reviewing and approving a complete corporate identity system.
- Tone: Editorial, architectural, authoritative, calm, and meticulously structured — Swiss typographic clarity with concrete design metrics and zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Linen Stage** `#EAE4D9` — Outer presentation viewport backdrop in Light Archival mode
- **Warm Archival Paper** `#F5F1E8` — Primary 16:9 slide canvas surface in Light Archival mode
- **Soft Cotton Surface** `#EDE7DA` — Elevated specimen cards, interactive sandbox trays, and specification tables
- **Warm Graphite Rule** `#D4CCBC` — 1px precision Swiss gridlines, hairlines, and card frames
- **Foundry Charcoal** `#151412` — Primary display/body ink in Light mode and primary slide surface in Dark Foundry mode (#141413)
- **Editorial Slate** `#5B564D` — Secondary captions, annotations, axis labels, and metadata
- **International Vermilion** `#D9381E` — Primary bold brand accent: hero monolith geometry, active rule lines, clear-space annotations, progress bar
- **Architectural Cobalt** `#1D4ED8` — Secondary bold brand accent: construction grid geometry, WCAG AAA badges, motion handles, secondary specimen highlights
- **Mineral Ochre** `#B87D28` — Warm archival tertiary accent for edition markers, print registration stamps, and packaging foil accents

## Typography
- **Editorial display headlines and specimen pull-quotes** — Fraunces (OFL), weights 400/600/700. Self-host the font files.
- **Swiss neo-grotesk subheads, UI controls, and body copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Hex tokens, grid coordinates, modular ratios, and slide counters** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Desktop (>= 768px) renders a crisp viewport-fitted 16:9 slide frame inside 100vh with 24px outer stage margin, 36px–44px internal Swiss slide padding, and 20px–24px modular column gutters. Mobile (< 768px) renders all 12 slides vertically stacked in normal document flow with 20px horizontal page padding and 16px vertical gaps between framed editorial cards so every slide is immediately scrollable and readable.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn Swiss editorial SVG specimens: geometric [BRAND] monolith emblem and construction grid overlays, modular type scale specimens, real-time WCAG contrast preview cards, cubic-bezier mathematical curve diagrams, and architectural packaging, monograph, wayfinding signage, and digital UI mockups — zero stock photos, zero third-party hotlinks, zero emoji icons.

## Shapes
- Border radius: Crisp Swiss editorial geometry: 8px outer 16:9 slide canvas frame, 6px specimen cards and interactive tool trays, 4px buttons, segmented switches, and WCAG pass/fail chips, 0px architectural poster mockups and grid rulers. (token: `none`)

## Components
- Presentation Stage, Dual-Polarity Dock & Print Shell (Desktop (>= 768px): h-screen w-screen overflow-hidden flex flex-col items-center justify-between py-3 px-6; centered 16:9 stage sized strictly to viewport (width: min(94vw, calc((100vh - 84px) * 16 / 9)); aspect-ratio: 16 / 9) with 1px hairline border so every slide fits 1440x900 with zero clipping or inner scrollbars. Mobile (< 768px): render ALL 12 slides stacked vertically in normal document flow with 20px horizontal page padding and 16px gaps between framed slide cards, with IntersectionObserver syncing the sticky bottom dock counter/progress bar to scroll position and Prev/Next smoothly scrolling to the adjacent card, zero horizontal overflow.)
- Slide 01 — Cover & Kinetic Swiss Monolith Brand Specimen (Desktop: 12-column asymmetric Swiss editorial split (7 columns left typography + 3-column spec strip; 5 columns right framed geometric poster specimen). Mobile (< 768px): headline, subtitle, and the 3 spec tiles render FIRST above the fold, followed by the Swiss poster specimen capped at ~240px height so the full brand thesis and key specs are visible immediately at 390x844.)
- Slide 02 — Brand Audit & Strategic Rebrand Shift (5/7 Swiss two-column split: left vertical stack of 3 hairline audit metric blocks; right framed interactive comparator with top toggle and bottom telemetry bars.)
- Slide 03 — Core Identity Principles & Editorial Voice Matrix (Top 3-column balanced card row with 1px hairline dividers above a full-width interactive Voice & Tone calibration band.)
- Slide 04 — Live Logo Clear-Space & Construction Grid Inspector (Top horizontal toolbar over a 7.5/4.5 split: left framed SVG blueprint drafting mat; right specification table above the 2x2 misuse grid.)
- Slide 05 — Brand Palette & Real-Time WCAG Color Contrast Tester (5.5/6.5 split: left 2x3 interactive swatch grid; right live WCAG score banner, 4 compliance pills, and rendered specimen preview card.)

## Do's and Don'ts
- Don't: Do not include ANY hardcoded four-digit calendar years or calendar dates anywhere on any slide, colophon, rollout phase, mockup, or speaker note — use strictly relative edition numbers and week ranges (Edition 04, Phase 01 Weeks 1–3, etc.)
- Don't: Do not mention any real design agency, type foundry, luxury house, proprietary color-matching trademark, software vendor, or competitor brand name anywhere in copy, mockups, or comments
- Don't: Do not use generic stock photography, clipart, neon purple-blue gradients, glassmorphism blur cards, or emoji icons anywhere in the deck
- Don't: Do not load external CDN fonts, CDN scripts, external images, or analytics; all Fontsource fonts and vector assets must bundle locally into dist/
- Don't: Do not include backend code, API calls, form submissions, or production source maps (set build.sourcemap: false and base: './' in vite.config.ts)
- Don't: Do not clip or vertically overflow content inside the 16:9 slide frame at 1440x900 desktop, and do not hide Slides 02–12 behind a single-slide pager on mobile (< 768px) — stack all 12 slides cleanly in document flow on mobile with zero horizontal overflow
- Don't: Do not place the subtle [CREDIT] link inside Slide 01's 16:9 canvas or let it appear in printed PDF output — keep it subtle in the outer dock / below Slide 12 and hide it in @media print
- Don't: Do not hijack Space, Arrow, G, N, F, or T keyboard shortcuts when keyboard focus is inside the Slide 06 editable text input, range sliders, or interactive controls
- Don't: Do not leave mobile dock buttons as unlabeled icons — pair crisp compact labels (Grid, Notes, Theme, PDF, Full) cleanly in a <= 56px mobile dock
- Don't: Do not mention VibeFather anywhere in the rendered deck except the optional subtle [CREDIT] link, and never hide visible slide content behind clip-path or zero-opacity IntersectionObserver triggers; respect prefers-reduced-motion throughout

## Motion
- Measured directional slide transition with subtle 14px horizontal shift and opacity cross-fade (240ms cubic-bezier(0.22, 1, 0.36, 1)), cleanly disabled under prefers-reduced-motion
- Smooth 220ms color-token interpolation across all 12 slides when toggling between Warm Archival Light mode and Carbon Foundry Dark mode
- Interactive live SVG cubic-bezier playhead and 3-track motion signature demonstrator on Slide 08 with normal 1.0x and 0.5x slow-motion replay
- Crisp 150ms hairline border and vermilion/cobalt indicator transitions on logo grid toggles, swatch selectors, overview thumbnails, and bottom dock controls

## Imagery
100% crisp code-drawn Swiss editorial SVG specimens: geometric [BRAND] monolith emblem and construction grid overlays, modular type scale specimens, real-time WCAG contrast preview cards, cubic-bezier mathematical curve diagrams, and architectural packaging, monograph, wayfinding signage, and digital UI mockups — zero stock photos, zero third-party hotlinks, zero emoji icons.

## Tone
Editorial, architectural, authoritative, calm, and meticulously structured — Swiss typographic clarity with concrete design metrics and zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/brand-rebrand-identity-guideline-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
