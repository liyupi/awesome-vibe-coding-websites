---
name: "Woodblock Ukiyo-e Print Press"
rounded: "none"
colors:
  warm_mulberry_washi: "#F4EDE0"
  aged_kozo_stock: "#EAE0CE"
  woodblock_sumi_ink: "#1A1815"
  smoked_charcoal_ink: "#4A453D"
  prussian_indigo: "#1B3B5F"
  vermilion_seal_red: "#C84B31"
  pine_needle_teal: "#3B695B"
  warm_mineral_ochre: "#C99A4E"
  washi_fiber_hairline: "#D5C8B2"
typography:
  woodblock_editorial_display_serif: { family: "Shippori Mincho", weights: [400, 500, 600, 700, 800] }
  printmaker_monograph_body_serif: { family: "Lora", weights: [400, 500, 600] }
  registration_plate_index_mono: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Disciplined 12-column Japanese gallery layout inside max-w-[1280px] with crisp double-ink framed print mounts, 24px–32px studio card padding, and unhurried 72px–96px vertical section rhythm (48px on 390px mobile)."
radius: "Crisp hand-cut paper geometry: sharp 0px–2px print frames, cherrywood block panels, and square vermilion hanko seals; subtle 2px tactile press buttons with zero bubbly pill rounding."
---

# Woodblock Ukiyo-e Print Press — Design System

## Overview
A museum-grade Japanese woodblock printmaking workshop, exhibition folio, and live color-registration atelier for [BRAND] located at [WORKSHOP_ADDRESS]. Grounded on warm mulberry washi paper (#F4EDE0), aged kozo mounting stock (#EAE0CE), woodblock sumi ink (#1A1815), Prussian indigo (#1B3B5F), vermilion hanko seal red (#C84B31), pine needle teal (#3B695B), and mineral ochre (#C99A4E), the site showcases four bespoke, multi-layered pure inline SVG woodblock landscape plates (Crest of the Indigo Swell, Cedar Ridge Under Crimson Dawn, Pine Promontory in Morning Mist, and Lantern Pier at High Tide), a centerpiece Interactive 4-Block Color-Registration Explorer (toggle Keyblock Sumi, Prussian Indigo, Mineral Ochre & Pine, and Vermilion Seal woodblocks independently, step progressively from Pass 1 to Pass 4, shift X/Y kentō registration offsets live, swap washi paper stocks, persist state in localStorage, and export crisp offline PNG print proofs), a four-plate edition gallery with expandable carving notes, a three-part Ukiyo-e design grammar guide with click-to-copy mineral pigment swatches, and a gentle wooden koto pluck and bamboo baren Web Audio toggle.

- Audience: Fine-art printmakers, Japanese editorial art directors, illustration educators, museum exhibition designers, and frontend developers exploring tactile paper-and-ink typography and layered SVG art.
- Tone: Serene, disciplined, artisan-crafted, and tactile—honoring cherrywood block carving, bamboo baren pressure, mineral pigments, and kentō alignment precision with strictly zero calendar years or real artist names.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Mulberry Washi** `#F4EDE0` — Primary handmade kozo paper canvas providing warm tactile fiber ground across the site
- **Aged Kozo Stock** `#EAE0CE` — Secondary registration workbench surface, edition folio trays, and studio colophon footer band
- **Woodblock Sumi Ink** `#1A1815` — Primary carved keyblock lines, authoritative Shippori Mincho headings, double print borders, and high-contrast ink (WCAG AAA on #F4EDE0)
- **Smoked Charcoal Ink** `#4A453D` — Readable Lora craft essays, block-carving notes, and pigment recipes (WCAG AA+ on #F4EDE0)
- **Prussian Indigo** `#1B3B5F` — Signature berorin-ai woodblock pigment, primary CTA button fill (with #F4EDE0 washi text), layered sea swells, and active block indicators
- **Vermilion Seal Red** `#C84B31` — Carved square hanko maker seals, solar horizon discs, registration markers, and active fourth-pass woodblock highlights
- **Pine Needle Teal** `#3B695B` — Coastal headland foliage pigment, mountain terrace midtones, and third-pass botanical woodblock badge
- **Warm Mineral Ochre** `#C99A4E` — Bokashi sky washes, cherrywood block tone, lantern glow, and sunlit paper warmth
- **Washi Fiber Hairline** `#D5C8B2` — Delicate 1px structural framing dividers, kentō guide borders, and card edges

## Typography
- **Woodblock Editorial Display Serif** — Shippori Mincho (OFL), weights 400/500/600/700/800. Self-host the font files.
- **Printmaker Monograph Body Serif** — Lora (OFL), weights 400/500/600. Self-host the font files.
- **Registration & Plate Index Mono** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Disciplined 12-column Japanese gallery layout inside max-w-[1280px] with crisp double-ink framed print mounts, 24px–32px studio card padding, and unhurried 72px–96px vertical section rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted woodblock printmaking artwork: 4 bespoke multi-layered inline SVG woodblock wave, mountain, pine headland, and lantern pier plates separated into 4 independently toggleable and shiftable color-registration passes, complete with bokashi gradients, carved sumi keylines, vertical title cartouches, square vermilion hanko seals, offline Print Proof PNG export, and 3 Ukiyo-e craft diagrams—zero external photos or paid image generation.

## Shapes
- Border radius: Crisp hand-cut paper geometry: sharp 0px–2px print frames, cherrywood block panels, and square vermilion hanko seals; subtle 2px tactile press buttons with zero bubbly pill rounding. (token: `none`)

## Components
- Sumi-Ink Header & Wooden Koto Audio Bar (Sticky 72px gallery bar inside max-w-[1280px]; cleanly collapses on 390px mobile with hanko seal, workshop name, compact audio button, and mobile drawer toggle aligned with zero horizontal overflow.)
- Hero Woodblock Frontispiece & Four-Plate Switcher (12-column museum print gallery split (5 cols Mincho display authority / 7 cols double-framed woodblock plate mount) inside max-w-[1280px]; stacks smoothly on 390px mobile with full-bleed framed SVG plate.)
- Interactive 4-Block Color-Registration Explorer (4-plate selector over a 12-column press workbench (7 cols live multi-pass SVG bed with kentō marks / 5 cols 4-block rack & X/Y offset console) inside max-w-[1280px]; stacks cleanly on 390px mobile with large touch-friendly sliders and block toggles.)
- Carved Cherrywood Folio Gallery & Edition Notes (2×2 desktop / 1-column mobile gallery grid inside max-w-[1280px] with crisp double-sumi framing and inline expandable carving notes.)
- Ukiyo-e Design Grammar & Mineral Pigment Swatch Strip (3-column sumi-ruled craft grammar panels over a 6-swatch mineral pigment bar inside max-w-[1280px]; wraps cleanly to 2×3 swatches and 1-column panels on 390px mobile.)
- Workshop Colophon, Hanko Seal & Archival Footer (3-column colophon footer inside max-w-[1280px]; stacks gracefully on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: STRICT ZERO CALENDAR YEARS OR ERA DATES: Never include any calendar years (no 1831, 1850, 2024, 2025, 2026) or dated publication stamps anywhere in visible text, edition labels, cartouches, or footer—use undated edition codes like 'PLATE I · ED. 48/100' and 'FOUR-BLOCK PROOF'.
- Don't: STRICT ZERO REAL ARTISTS OR MUSEUMS: Never name Hokusai, Hiroshige, Utamaro, Sharaku, or any real historical/living artist, museum, or iconic named series; all 4 plates and workshop personas are 100% fictional originals.
- Don't: No external font CDNs, remote woodblock scan images, stock photos, third-party APIs, or paid raster image generation.
- Don't: No simplistic single-stroke clip-art waves—each of the 4 woodblock SVG plates must feature rich layered woodblock composition with genuine independent Keyblock, Indigo, Ochre & Pine, and Vermilion <g> groups that visibly separate and shift cleanly when toggled or offset in the Registration Explorer.
- Don't: No modern dark-mode neon gradients, heavy CSS blur glassmorphism, or rounded SaaS pills; remain faithful to mulberry washi paper (#F4EDE0), sumi ink (#1A1815), Prussian indigo (#1B3B5F), pine teal (#3B695B), ochre (#C99A4E), and vermilion seal red (#C84B31).
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on initial paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all 4 plate records, pigment notes, and editorial copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Measured 240ms cubic-bezier(0.22, 1, 0.36, 1) ink-layer impression fades and smooth live GPU transform shifts when adjusting X/Y kentō registration offsets.
- Crisp sequential 4-pass impression stepping (Keyblock → Indigo → Ochre & Pine → Vermilion) with subtle paper-press settle, switching instantaneously under prefers-reduced-motion.
- Optional gentle wooden koto pentatonic pluck and bamboo baren burnish audio via Web Audio API when Koto Audio is enabled in the top bar.
- Every section renders completely visible on initial paint with zero opacity: 0 or clip-path IntersectionObserver traps.

## Imagery
100% pure code-crafted woodblock printmaking artwork: 4 bespoke multi-layered inline SVG woodblock wave, mountain, pine headland, and lantern pier plates separated into 4 independently toggleable and shiftable color-registration passes, complete with bokashi gradients, carved sumi keylines, vertical title cartouches, square vermilion hanko seals, offline Print Proof PNG export, and 3 Ukiyo-e craft diagrams—zero external photos or paid image generation.

## Tone
Serene, disciplined, artisan-crafted, and tactile—honoring cherrywood block carving, bamboo baren pressure, mineral pigments, and kentō alignment precision with strictly zero calendar years or real artist names.

---
— Prompt by VibeFather · https://vibefather.ai/t/woodblock-ukiyo-e-print-press · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
