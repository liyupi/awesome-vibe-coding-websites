---
name: "Vintage Aviation Flight Manual"
rounded: "full"
colors:
  aged_cockpit_chart_ivory: "#F2ECD9"
  linen_flight_sheet: "#FAF6EA"
  instrument_panel_slate: "#1E242B"
  deep_gauge_dial: "#13181E"
  international_rescue_orange: "#E04F16"
  flight_suit_olive: "#4F5D46"
  chart_ink_charcoal: "#20252B"
  sectional_grid_rule: "#C8BFA6"
typography:
  industrial_cockpit_stencil_display: { family: "Barlow Condensed", weights: [600, 700] }
  technical_flight_manual_prose: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  navigation_tables_gauge_numerals: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Crisp aeronautical binder discipline inside a max-w-[1280px] container with clean 24px–32px sheet padding, 1px sectional grid hairlines, riveted slate instrument panels, and 72px–88px desktop vertical rhythm (44px on 390px mobile)."
radius: "Precision instrument tooling: crisp 3px technical manual cards and tabular sheets, 8px chamfered instrument-panel slate housings, and full 9999px circular cockpit dial bezels."
---

# Vintage Aviation Flight Manual — Design System

## Overview
A golden-age transoceanic cockpit flight manual and horology aviation club website for [BRAND] at [AIRFIELD_CODE]. Built on aged cockpit chart ivory (#F2ECD9) and warm linen flight sheets (#FAF6EA) contrasted with instrument-panel slate (#1E242B), deep gauge dial black (#13181E), international rescue orange (#E04F16), flight-suit olive (#4F5D46), and blueprint sectional grid rules (#C8BFA6), the experience combines Barlow Condensed industrial headings, IBM Plex Sans technical instructions, and tabular IBM Plex Mono navigation tables with a hero Recessed Chronometer & Route Elevation Plate, a centerpiece Interactive Cockpit Attitude & Magnetic Compass Flight Deck (real HTML5 Canvas artificial-horizon pitch/roll attitude indicator + interactive rotatable magnetic compass heading dial synchronized with live dead-reckoning navigation tables and localStorage preflight checklist stamps), four aircraft schematic & navigation reference plates with live KT/KM unit switching, an Aviation Manual design grammar section with click-to-copy HEX tokens, and a visible gesture-gated Web Audio mechanical altimeter click toggle—with strictly zero calendar years anywhere.

- Audience: Aviation heritage clubs, horology and mechanical watchmakers, aerospace museums, flight-instrumentation enthusiasts, and frontend designers building technical retro-industrial web experiences.
- Tone: Disciplined, crisp, authoritative, and mechanically tactile—grounded in aeronautical dead-reckoning, cockpit ergonomics, and archival print typography with strictly zero calendar years or dated logs.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Aged Cockpit Chart Ivory** `#F2ECD9` — Primary archival aeronautical chart ground evoking sunlit vellum flight manuals
- **Linen Flight Sheet** `#FAF6EA` — Elevated manual tables, technical plate cards, preflight checklist panels, and grammar plaques
- **Instrument-Panel Slate** `#1E242B` — Recessed cockpit instrument housing, hero chronometer plate, dark technical footer, and high-contrast header accents
- **Deep Gauge Dial** `#13181E` — Inner chronograph dial face, compass well, and high-contrast attitude indicator housing
- **International Rescue Orange** `#E04F16` — Critical cockpit lubber lines, artificial-horizon wing bars, primary CTA buttons (paired with #FAF6EA ink), and active telemetry readouts
- **Flight-Suit Olive** `#4F5D46` — Secondary aeronautical insignia, verified checklist stamps, upper attitude horizon tint, and corridor elevation fill
- **Chart Ink Charcoal** `#20252B` — Crisp primary headlines, manual specifications, and tabular navigation numbers (WCAG AAA on #F2ECD9 and #FAF6EA)
- **Sectional Grid Rule** `#C8BFA6` — 1px blueprint coordinate rules, table dividers, binder index tabs, and schematic framing

## Typography
- **Industrial Cockpit Stencil Display** — Barlow Condensed (OFL), weights 600/700. Self-host the font files.
- **Technical Flight Manual Prose** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Navigation Tables & Gauge Numerals** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp aeronautical binder discipline inside a max-w-[1280px] container with clean 24px–32px sheet padding, 1px sectional grid hairlines, riveted slate instrument panels, and 72px–88px desktop vertical rhythm (44px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted aeronautical instrumentation: real HTML5 Canvas artificial-horizon attitude indicator, interactive rotatable SVG magnetic compass dial, bespoke SVG golden-age GMT pilot chronometer with oceanic altitude profile, 4 technical manual schematic SVG line drawings, and 3 Aviation design grammar diagrams—zero external photos or paid raster generation.

## Shapes
- Border radius: Precision instrument tooling: crisp 3px technical manual cards and tabular sheets, 8px chamfered instrument-panel slate housings, and full 9999px circular cockpit dial bezels. (token: `full`)

## Components
- Flight Operations Binder Bar & Mechanical Audio Header (Sticky 72px technical header inside max-w-[1280px]; clean single-row fit at 390px mobile with emblem, brand, audio toggle, compact CTA, and menu button—zero horizontal overflow.)
- Hero Flight Manual Frontispiece & Recessed Chronometer Plate (12-column balanced technical split (5 cols manual frontispiece / 7 cols recessed slate chronometer & corridor plate) inside max-w-[1280px]; stacks cleanly on 390px mobile with compact chronometer height so visual anchor and CTAs remain immediately visible.)
- Interactive Cockpit Attitude Indicator & Magnetic Compass Flight Deck (3-bay 12-column instrument console (4 cols Canvas Horizon / 4 cols Rotatable Compass / 4 cols Live Monospace Nav Ledger & Preflight Checklist) inside max-w-[1280px], fitting cleanly on desktop so dials and telemetry sit side-by-side; stacks cleanly into 1 column on 390px mobile with touch-friendly sliders and detent buttons.)
- Precision Monospace Navigation Tables & Aircraft Technical Plates (Full-width responsive monospace navigation table (clean card/scroll handling with zero page overflow on 390px) above a 4-column desktop / 2-column tablet / 1-column mobile technical plate grid inside max-w-[1280px].)
- Aviation Manual Design Grammar & Instrument Swatches (3-column technical grammar plaques over a 6-chip interactive HEX swatch strip inside max-w-[1280px]; collapses to 1 column and 2x3 swatch grid on 390px mobile.)
- Hangar Colophon & Technical Binder Footer (3-column balanced technical footer inside max-w-[1280px]; stacks cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: No calendar years (no 1927, 1938, 1945, 1954, 2024, 2025, 2026) anywhere in visible front-end copy, manual codes, chronometer engravings, or footer.
- Don't: No external font CDNs, external audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No neon sci-fi HUD glows or modern glossy SaaS gradients; stay 100% faithful to aged cockpit chart ivory (#F2ECD9), instrument-panel slate (#1E242B), international rescue orange (#E04F16), and flight-suit olive (#4F5D46).
- Don't: No template-meta eyebrow labels such as 'AVIATION SPECIMEN'; write authentic flight-operations manual headings.
- Don't: No real airlines, aircraft manufacturers, watchmakers, military emblems, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must paint visibly immediately and respect prefers-reduced-motion.
- Don't: No bare directory links (never href='./'); use #anchor links or ./index.html, configure Vite with base: './', and set build.sourcemap: false.
- Don't: Ensure live Canvas horizon geometry, compass dial angle, and monospace navigation readouts always stay 100% mathematically synchronized, with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Real-time 60fps HTML5 Canvas artificial-horizon pitch translation and roll rotation with damped needle settling (instant crisp snap under prefers-reduced-motion).
- Smooth rotatable SVG magnetic compass card with tactile 15° detent snapping and synchronized live navigation readout updates.
- Tactile Web Audio mechanical altimeter brass-ratchet click on dial rotation, maneuver preset activation, unit flips, and checklist stamps.
- Every section renders completely visible on initial paint (zero opacity: 0 or clip-path IntersectionObserver traps) and gracefully honors prefers-reduced-motion.

## Imagery
100% pure code-crafted aeronautical instrumentation: real HTML5 Canvas artificial-horizon attitude indicator, interactive rotatable SVG magnetic compass dial, bespoke SVG golden-age GMT pilot chronometer with oceanic altitude profile, 4 technical manual schematic SVG line drawings, and 3 Aviation design grammar diagrams—zero external photos or paid raster generation.

## Tone
Disciplined, crisp, authoritative, and mechanically tactile—grounded in aeronautical dead-reckoning, cockpit ergonomics, and archival print typography with strictly zero calendar years or dated logs.

---
— Prompt by VibeFather · https://vibefather.ai/t/vintage-aviation-flight-manual · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
