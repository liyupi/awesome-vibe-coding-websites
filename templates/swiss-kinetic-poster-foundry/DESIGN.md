---
name: "Swiss Kinetic Poster Foundry"
rounded: "none"
colors:
  stark_gallery_white: "#FAFAFA"
  exhibition_paper_mist: "#F0F0EE"
  carbon_black_ink: "#0A0A0A"
  klein_cobalt: "#1D4ED8"
  electric_vermilion_orange: "#FF4F00"
  modular_hairline_concrete: "#D4D4D8"
  curatorial_graphite: "#4A4A52"
typography:
  monumental_kinetic_poster_grotesque: { family: "Space Grotesk", weights: [500, 600, 700] }
  swiss_international_grid_headings_body: { family: "Inter", weights: [400, 500, 600, 700, 800, 900] }
  grid_coordinates_schedule_telemetry_mono: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Exposed strict 12-column Swiss modular grid inside max-w-[1320px] separated by razor-sharp 1px #0A0A0A and #D4D4D8 rules, disciplined 20px–32px cell padding, and structured 64px–88px section bands (44px on 390px mobile)."
radius: "Absolute 0px Swiss International geometry across every poster frame, grid cell, schedule row, color swatch, and button—zero rounded bubbles or decorative blurs."
---

# Swiss Kinetic Poster Foundry — Design System

## Overview
A contemporary Zurich cultural exhibition hall and dynamic kinetic-typography poster platform for [BRAND] located at [HALL_ADDRESS]. Built on stark gallery white (#FAFAFA), carbon black (#0A0A0A), Klein cobalt (#1D4ED8), and electric vermilion-orange (#FF4F00), the site opens with an oversized kinetic modular poster grid whose bold typographic strips shift and stretch smoothly with pointer velocity and scroll rhythm, continues into a centerpiece Interactive Live Poster-Grid Composer (editable exhibition poster copy, 4 Swiss colorways, 4 modular grid ratios, 3 aspect formats, live velocity reactivity / strip stretch / wave tempo controls, localStorage persistence, and offline high-DPI PNG poster export), presents a filterable Swiss tabular exhibition hall program schedule with one-click loading into the composer, articulates a 3-part Swiss Kinetic Poster design grammar with click-to-copy color swatches, and offers an optional crisp mechanical gallery-metronome Web Audio toggle.

- Audience: Contemporary cultural exhibition halls, graphic design festivals, independent type foundries, editorial art directors, and frontend engineers building expressive kinetic Swiss typography on the web.
- Tone: Bold, razor-sharp, architectural, and culturally contemporary—grounded in Zurich International Typographic Style clarity, kinetic spatial rhythm, and unpretentious gallery precision with strictly zero calendar years.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Stark Gallery White** `#FAFAFA` — Primary bright architectural gallery canvas maximizing kinetic chromatic punch and grid legibility
- **Exhibition Paper Mist** `#F0F0EE` — Subtle alternating schedule row surfaces, composer control desk trays, and footer band
- **Carbon Black Ink** `#0A0A0A` — Monumental grotesque poster lettering, 1px exposed Swiss grid dividers, primary structural blocks, and WCAG AAA body headlines
- **Klein Cobalt** `#1D4ED8` — Signature Swiss cultural exhibition blue anchoring primary poster strips, active grid modules, and focus badges
- **Electric Vermilion-Orange** `#FF4F00` — High-energy kinetic accent driving active poster contrast strips, velocity meter spikes, and primary interactive CTA blocks
- **Modular Hairline Concrete** `#D4D4D8` — Subtle inner 12-column Swiss guide lines, poster cell separators, and hairline table rows
- **Curatorial Graphite** `#4A4A52` — Readable secondary curatorial essays, gallery hall schedules, and tabular metadata (WCAG AA+ on #FAFAFA)

## Typography
- **Monumental Kinetic Poster Grotesque** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Swiss International Grid Headings & Body** — Inter (OFL), weights 400/500/600/700/800/900. Self-host the font files.
- **Grid Coordinates & Schedule Telemetry Mono** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Exposed strict 12-column Swiss modular grid inside max-w-[1320px] separated by razor-sharp 1px #0A0A0A and #D4D4D8 rules, disciplined 20px–32px cell padding, and structured 64px–88px section bands (44px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted Swiss kinetic graphic design: oversized 6-strip velocity-responsive hero modular poster grid, interactive live multi-format Poster-Grid Composer with 2x offline Canvas PNG export, Swiss corner registration crop marks, and 3 crisp Swiss Kinetic design-grammar SVG diagrams—zero external photographs or paid imagery.

## Shapes
- Border radius: Absolute 0px Swiss International geometry across every poster frame, grid cell, schedule row, color swatch, and button—zero rounded bubbles or decorative blurs. (token: `none`)

## Components
- Exposed Swiss Grid Navigation & Kinetic Audio Bar (Sticky 68px 12-column hairline-divided header inside max-w-[1320px]; collapses cleanly on 390px mobile with emblem, brand, audio toggle, and drawer button aligned on one row with zero overflow.)
- Hero Oversized Kinetic Modular Poster Grid (Full-width max-w-[1320px] exposed 1px-ruled Swiss poster installation spanning 6 stacked kinetic strips over a 12-column action strip; scales cleanly with responsive clamp() typography on 390px mobile without horizontal overflow.)
- Interactive Live Poster-Grid Composer & Offline PNG Export (12-column 1px-ruled workshop (7 cols interactive kinetic poster stage / 5 cols live typography inputs, colorway grid, ratio selectors, and physics sliders) inside max-w-[1320px]; stacks cleanly on 390px mobile.)
- Exhibition Hall Program & Modular Gallery Schedule (Filter bar over a stark 1px-ruled Swiss tabular schedule inside max-w-[1320px]; adapts cleanly into stacked bordered index cards on 390px mobile with zero horizontal scrolling.)
- Swiss Kinetic Design Grammar & Chromatic System (3-column 1px-ruled design grammar grid over a 6-swatch horizontal chromatic bar inside max-w-[1320px]; collapses to 1-col essays and 2x3 swatches on 390px mobile.)
- Zurich Exhibition Hall Colophon & Swiss Grid Footer (3-column strict Swiss 0px-radius footer inside max-w-[1320px]; stacks cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: No real Swiss museums, Zurich exhibition halls, famous graphic designers, or real type foundries anywhere in code or copy.
- Don't: No calendar years (no 1958, 2024, 2025, 2026) or specific calendar dates anywhere in exhibition schedules, poster defaults, or footer.
- Don't: No external font CDNs, commercial Helvetica/Neue Haas font files, remote images, third-party APIs, or paid raster image generation.
- Don't: No rounded pill cards, blurred glassmorphism, pastel gradients, or soft drop shadows—enforce absolute 0px Swiss International geometry and stark #FAFAFA / #0A0A0A / #1D4ED8 / #FF4F00 high-chroma discipline.
- Don't: No horizontal page overflow caused by kinetic strip shifts—every moving typographic strip must be strictly clipped inside an overflow-hidden modular cell and work cleanly at 1440x900 desktop and 390x844 mobile.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must render immediately visible on first paint and degrade cleanly under prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all exhibition program items, default poster presets, colorway definitions, and Swiss grammar essays in src/content.ts.

## Motion
- Continuous damped pointer-velocity and scroll-rhythm kinetic strip translation and horizontal scaleX letter-block stretching inside clipped modular grid tracks.
- Crisp 180ms cubic-bezier(0.2, 0, 0, 1) colorway swaps and modular grid-split snaps in the Poster Composer.
- Optional crisp Web Audio mechanical typesetter click when Kinetic Audio is enabled in the top bar.
- Every section renders completely visible on initial load (zero opacity: 0 or clip-path reveal traps) and locks cleanly into an iconic static Swiss poster layout under prefers-reduced-motion.

## Imagery
100% pure code-crafted Swiss kinetic graphic design: oversized 6-strip velocity-responsive hero modular poster grid, interactive live multi-format Poster-Grid Composer with 2x offline Canvas PNG export, Swiss corner registration crop marks, and 3 crisp Swiss Kinetic design-grammar SVG diagrams—zero external photographs or paid imagery.

## Tone
Bold, razor-sharp, architectural, and culturally contemporary—grounded in Zurich International Typographic Style clarity, kinetic spatial rhythm, and unpretentious gallery precision with strictly zero calendar years.

---
— Prompt by VibeFather · https://vibefather.ai/t/swiss-kinetic-poster-foundry · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
