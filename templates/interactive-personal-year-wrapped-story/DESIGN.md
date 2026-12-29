---
name: "Interactive Personal Year Wrapped Story"
rounded: "full"
colors:
  warm_obsidian: "#0B0A09"
  smoked_espresso: "#151210"
  dark_bronze_surface: "#211B16"
  champagne_gold: "#E6C687"
  burnished_amber: "#C4954F"
  burgundy_ember: "#9B3340"
  warm_ivory_linen: "#F6EFE2"
  muted_parchment: "#B7AA96"
  gilded_hairline: "#3A3025"
typography:
  display_headings_chapter_numerals_annual_keyword_pull_quotes: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  body_copy_studio_form_controls_navigation_labels_milestone_narratives: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  odometer_counters_city_coordinates_telemetry_badges_chapter_indices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport screening room (`min-h-[100dvh]`) with disciplined editorial framing: 24px–40px outer margins on desktop (16px on mobile), max content width 1160px centered inside the stage, 1px gilded hairline dividers, generous negative space around monumental serif numerals and data art so nothing crowds at 1440x900 or 390x844."
radius: "Architectural precision: 2px–4px crisp editorial corners on archival frames and dossier cards, 12px on elevated studio panels, and 9999px pill controls for playback, sound, share, and chapter badges."
---

# Interactive Personal Year Wrapped Story — Design System

## Overview
Build [BRAND], an interactive luxury editorial personal Year-in-Review H5 story studio featuring a 7-chapter full-screen cinematic story engine, a live slide-over customization studio drawer with localStorage persistence, #wrapped= URL hash sharing so friends replay the exact custom story, a procedural Web Audio ambient chord progression with mute toggle, and offline 2x PNG vertical poster plus 60fps WebM highlight reel exports.

- Audience: Creators, designers, founders, writers, and independent makers who want to personalize, replay, and share an elevated visual Year Wrapped story with friends or audiences without relying on a backend or third-party platform.
- Tone: Warm, literary, unhurried, editorial luxury — tactile print monograph meets intimate cinema screening room, never loud arcade neon or generic corporate dashboard copy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian** `#0B0A09` — Primary full-screen canvas ground
- **Smoked Espresso** `#151210` — Elevated story cards, studio drawer, and modal surfaces
- **Dark Bronze Surface** `#211B16` — Interactive control pills, hovered book spines, and nested metric tiles
- **Champagne Gold** `#E6C687` — Primary accent, active progress bars, display shimmer, and SVG chart lines
- **Burnished Amber** `#C4954F` — Secondary metallic accent, radar fills, and travel route arc highlights
- **Burgundy Ember** `#9B3340` — Secondary signature color for wax seal, milestone ribbon, and warm dramatic glow
- **Warm Ivory Linen** `#F6EFE2` — Primary high-contrast display and body text (WCAG AAA on obsidian)
- **Muted Parchment** `#B7AA96` — Secondary captions, axis labels, and metadata copy (WCAG AA on espresso)
- **Gilded Hairline** `#3A3025` — Crisp 1px editorial borders, grid dividers, and framed rules

## Typography
- **Display headings, chapter numerals, annual keyword, pull quotes** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Body copy, studio form controls, navigation labels, milestone narratives** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Odometer counters, city coordinates, telemetry badges, chapter indices** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport screening room (`min-h-[100dvh]`) with disciplined editorial framing: 24px–40px outer margins on desktop (16px on mobile), max content width 1160px centered inside the stage, 1px gilded hairline dividers, generous negative space around monumental serif numerals and data art so nothing crowds at 1440x900 or 390x844.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn editorial visual art: procedural HTML5 Canvas gold-dust & burgundy-champagne light field, geometric SVG astrolabe cover crest, custom SVG seasonal cadence chart, minimalist dark-gold vector world atlas with geodesic flight arcs, embossed typographic book spines, glowing 6-axis radar diagram, wax-seal SVG crest, and offscreen Canvas high-DPI poster & video renderer. Zero external photos, stock libraries, or third-party assets.

## Shapes
- Border radius: Architectural precision: 2px–4px crisp editorial corners on archival frames and dossier cards, 12px on elevated studio panels, and 9999px pill controls for playback, sound, share, and chapter badges. (token: `full`)

## Components
- Global Screening-Room Chrome & Top Segmented Story Rail (Full-viewport layered layout (`min-h-[100dvh]`, `overflow-x-hidden`) over the fixed procedural `<canvas>` AmbientBackdrop. Header stays sleek (<= 64px), main stage fills the center comfortably with vertical centering on desktop and natural vertical scroll fallback on compact mobile screens, and bottom chapter rail anchors cleanly without overlapping primary chapter artwork.)
- Chapter I — The Overture (Editorial Cover & Orbital Crest) (Asymmetric 12-column editorial spread framed by thin 1px gilded corner brackets inside the 1160px stage. Stacks cleanly on mobile with the headline and compact astrolabe crest visible above the fold.)
- Chapter II — Hours of Craft (Kinetic Odometer & Seasonal Cadence) (Two-tier editorial dashboard inside the framed stage: top row splits odometer centerpiece (6 cols) and 3 stacked/grid KPI cards (6 cols); bottom row houses the interactive SVG cadence canvas with crisp hover/tap tooltip strip.)
- Chapter III — Atlas of Places (Interactive World Route Arc Map) (Wide gallery split: interactive SVG Atlas takes 8 columns on desktop (full-width 16:10 aspect on mobile) paired with a 4-column Field Dispatch dossier panel and horizontal scrollable city selector rail.)
- Chapter IV — Works & Library (Shipped Projects & Book Spines) (Balanced 2-column 6/6 split on desktop; tabbed toggle (`Projects` / `Reading Shelf`) or clean stacked sections on mobile so 390px remains spacious and legible.)
- Chapter V — Craft Compass (6-Axis Glowing SVG Radar & Archetype) (7/5 editorial split with the glowing radar SVG centered inside a subtle bronze reticle frame on the left and the archetype monograph plaque on the right.)

## Do's and Don'ts
- Don't: NEVER write hardcoded calendar years or fixed holiday dates (never include 2025, 2026, 2027, 2028, Jan 1, or Dec 31 anywhere in titles, slides, charts, posters, URLs, or copy); keep all phrasing evergreen ('Year Wrapped', 'This Year', 'Early Season', 'New Chapter').
- Don't: NEVER mention or imitate real music streaming apps, commercial brands, trademarks, or bright neon-green/magenta streaming-widget aesthetics.
- Don't: NEVER draw a fake phone bezel or device mockup frame around the web app; the viewport itself is the full-screen screening room.
- Don't: NEVER load Google Fonts CDN, external images, external audio files, or third-party scripts; all fonts must be bundled via @fontsource and all audio synthesized via Web Audio API.
- Don't: NEVER ship source maps (`build.sourcemap: false`), backend endpoints, or broken relative asset paths (`base: './'`).
- Don't: NEVER hide sections permanently with `clip-path` or zero-opacity IntersectionObserver traps; Chapter I and every subsequent chapter must render immediately visible on load.
- Don't: NEVER break 390x844 mobile usability: zero horizontal overflow, >= 44px touch targets, readable contrast on all gilded and muted parchment text.

## Motion
- Filmic chapter transitions combining opacity cross-dissolve (420ms cubic-bezier(0.22, 1, 0.36, 1)), subtle 14px vertical editorial rise, and a horizontal champagne-gold hairline wipe across the stage.
- Rolling mechanical odometer digits that smoothly spin through intermediate numerals whenever entering Chapters I, II, III, or IV or when metrics are edited in the studio.
- Continuous procedural HTML5 Canvas atmospheric backdrop rendering warm gold-dust motes, subtle radial ember lighting tailored per chapter, and organic fine film grain at 60fps.
- SVG stroke-dashoffset drawing animations for the Seasonal Cadence spline curve, World Atlas great-circle flight arcs, and 6-axis Craft Radar polygon expansion.
- Complete prefers-reduced-motion support that disables continuous particle drift, pauses auto-advance by default, and snaps counters/transitions cleanly to final states.

## Imagery
100% bespoke code-drawn editorial visual art: procedural HTML5 Canvas gold-dust & burgundy-champagne light field, geometric SVG astrolabe cover crest, custom SVG seasonal cadence chart, minimalist dark-gold vector world atlas with geodesic flight arcs, embossed typographic book spines, glowing 6-axis radar diagram, wax-seal SVG crest, and offscreen Canvas high-DPI poster & video renderer. Zero external photos, stock libraries, or third-party assets.

## Tone
Warm, literary, unhurried, editorial luxury — tactile print monograph meets intimate cinema screening room, never loud arcade neon or generic corporate dashboard copy.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-personal-year-wrapped-story · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
