---
name: "Herbarium Botanical Field Atlas"
rounded: "none"
colors:
  aged_archival_mounting_board: "#F4EFE2"
  pressed_folio_cream: "#EDE5D1"
  botanical_sepia_ink: "#2B251D"
  herbarium_umber_ink: "#594D3E"
  pressed_fern_olive: "#4A6345"
  dried_ochre_linen_tape: "#C7A46B"
  alpine_gentian_slate: "#3E5A78"
  folio_rule_parchment: "#D4C7AD"
typography:
  classical_binomial_display_serif: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  botanical_field_notes_body_serif: { family: "Lora", weights: [400, 500, 600] }
  accession_index_scale_mono: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Balanced 12-column museum folio layout inside max-w-[1280px] with generous archival margins, double-hairline framed specimen plates, 24px–32px sheet padding, and unhurried 68px–92px vertical section rhythm (48px on 390px mobile)."
radius: "Crisp cut-paper archival geometry: sharp 0px–2px specimen mounting boards, 2px stitched taxonomy label cards, circular 9999px optical magnifying loupe lens and oval accession stamps."
---

# Herbarium Botanical Field Atlas — Design System

## Overview
A museum natural-history pressed-flora archive and botanical taxonomy atlas for [BRAND] housed at [CABINET_LOCATION]. Built on aged archival mounting board (#F4EFE2), warm folio cream (#EDE5D1), botanical sepia ink (#2B251D), pressed-fern olive (#4A6345), dried-ochre linen mounting tape strips (#C7A46B), and alpine gentian slate-blue (#3E5A78), the atlas features double-hairline specimen sheet frames, calibrated millimeter scale bars, oval botanical accession stamps, four exquisite multi-layered inline SVG pressed flora specimens (Dryopteris filix-mas fern frond, Gentiana acaulis alpine gentian, Ginkgo biloba fan leaf, Iris sibirica wild iris), a centerpiece Interactive Optical Magnifying-Loupe Specimen Inspector & Latin Taxonomy Card Switcher (live circular brass-rimmed 2.0x/3.0x/4.0x vector magnifying lens tracking pointer or touch/keyboard controls, anatomical hotspot callouts, paper-tone switcher, localStorage persistence, and offline archival PNG plate export), a 4-drawer morphological specimen index, a 3-part Herbarium design grammar guide with click-to-copy pigment swatches, and a subtle optional archival paper-turn / brass loupe Web Audio toggle.

- Audience: Natural-history curators, botanical illustrators, science educators, archival editorial designers, and frontend developers exploring tactile paper-and-ink museum typography and SVG botanical illustration.
- Tone: Scholarly, unhurried, botanical, and museum-archival—rooted in field-collection precision, binomial nomenclature, leaf venation morphology, and warm rag paper with strictly zero calendar years or collection dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Aged Archival Mounting Board** `#F4EFE2` — Primary cotton-rag herbarium sheet background evoking century-old acid-free museum mounting paper
- **Pressed Folio Cream** `#EDE5D1` — Secondary cabinet drawer surfaces, taxonomy card trays, and archival colophon footer band
- **Botanical Sepia Ink** `#2B251D` — Primary high-contrast display headings, binomial titles, double-hairline specimen borders, and specimen ink outlines (WCAG AAA on #F4EFE2)
- **Herbarium Umber Ink** `#594D3E` — Readable botanical field notes, morphological prose, and habitat annotations (WCAG AA+ on #F4EFE2)
- **Pressed-Fern Olive** `#4A6345` — Signature botanical accent, primary action buttons (with #F4EFE2 paper ink), pressed foliage tones, and circular herbarium accession stamps
- **Dried-Ochre Linen Tape** `#C7A46B` — Translucent gummed archival mounting strips securing pressed stems to board, brass loupe rim detail, and autumn ginkgo venation
- **Alpine Gentian Slate** `#3E5A78` — Pressed floral pigment accent for alpine gentian and wild iris petals plus active anatomical hotspot markers
- **Folio Rule Parchment** `#D4C7AD` — 1px hairline folio dividers, calibrated millimeter ruler markings, and card hairline borders

## Typography
- **Classical Binomial Display Serif** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Botanical Field Notes Body Serif** — Lora (OFL), weights 400/500/600. Self-host the font files.
- **Accession Index & Scale Mono** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Balanced 12-column museum folio layout inside max-w-[1280px] with generous archival margins, double-hairline framed specimen plates, 24px–32px sheet padding, and unhurried 68px–92px vertical section rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted botanical illustration: 4 museum-grade multi-layered inline SVG pressed flora plates (Woodland Shield Fern frond, Stemless Alpine Gentian, Maidenhair Ginkgo fan leaf cluster, Siberian Wild Iris) complete with translucent dried-ochre linen tape strips, calibrated millimeter rulers, oval ink accession stamps, interactive 2x–4x vector magnifying-loupe view, offline PNG plate export, and 3 Herbarium design grammar diagrams—zero external photos or paid images.

## Shapes
- Border radius: Crisp cut-paper archival geometry: sharp 0px–2px specimen mounting boards, 2px stitched taxonomy label cards, circular 9999px optical magnifying loupe lens and oval accession stamps. (token: `none`)

## Components
- Archival Index & Loupe Audio Header (Sticky 72px museum index bar inside max-w-[1280px]; collapses cleanly on 390px mobile with seal mark, title, audio toggle, and drawer button aligned cleanly with zero horizontal overflow.)
- Hero Mounted Specimen Frontispiece & Quick Flora Switcher (12-column museum monograph split (5 cols classical serif authority / 7 cols double-bordered archival mounting sheet) inside max-w-[1280px]; stacks cleanly on 390px mobile with the pressed specimen crisp and full-width.)
- Interactive Magnifying-Loupe Specimen Inspector & Latin Taxonomy Card Switcher (4-card taxonomy switcher bar over a 12-column museum examination desk (7 cols interactive magnifying-loupe SVG mounting sheet / 5 cols stitched Latin taxonomy card & live microscopic inspector notes) inside max-w-[1280px]; stacks effortlessly on 390px mobile with tap-to-inspect hotspot buttons so mobile visitors inspect every detail easily.)
- Pressed Flora Cabinet Drawers & Morphological Reference Key (2x2 desktop / 1-column mobile museum drawer grid inside max-w-[1280px] with clean inline expandable morphological essays.)
- Herbarium Design Grammar & Archival Pigment Swatch Strip (3-column hairline-ruled archival essays over a 6-swatch pigment strip inside max-w-[1280px]; wraps cleanly to 2x3 swatches and 1-column essays on 390px mobile.)
- Curatorial Cabinet Colophon & Archival Footer (3-column archival colophon footer inside max-w-[1280px]; collapses gracefully on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: STRICT ZERO CALENDAR YEARS OR DATES: Never include any calendar years (no 1753, 1884, 1920, 2024, 2025, 2026) or dated collection timestamps anywhere in accession stamps, collector labels, field notes, or footer—use non-dated seasonal/elevation/accession codes like 'ACC. LINN-A014' and 'Late Spring · 1,850 m'.
- Don't: No real botanical gardens, museums, universities, or real historical/living botanists' names anywhere in code or copy.
- Don't: No external font CDNs, remote botanical scans, stock photographs, third-party APIs, or paid raster image generation.
- Don't: No crude single-path generic leaf icons for specimens—every one of the 4 SVG botanical plates must render intricate botanical anatomy (rachis, pinnae, sori, dichotomous veins, petals, calyx, roots, and angled translucent linen mounting tape strips).
- Don't: No modern dark-mode neon accents, rounded bubbly SaaS pills, or purple gradients; stay faithful to aged rag paper (#F4EFE2), sepia ink (#2B251D), pressed-fern olive (#4A6345), and dried-ochre linen (#C7A46B).
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on initial paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all 4 botanical specimen taxonomy cards, anatomical hotspot descriptions, and editorial copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Unhurried 260ms cubic-bezier(0.22, 1, 0.36, 1) transitions when swapping pressed herbarium specimens and opening morphological field drawers.
- Smooth 60fps pointer- and touch-driven circular magnifying-loupe tracking with crisp vector magnification and zero jitter, providing click-to-inspect preset hotspots under prefers-reduced-motion.
- Optional whisper-quiet Web Audio parchment rustle and brass loupe click when Archival Audio is toggled on in the top bar.
- Every section renders completely visible on initial paint with zero opacity: 0 or clip-path IntersectionObserver traps.

## Imagery
100% pure code-crafted botanical illustration: 4 museum-grade multi-layered inline SVG pressed flora plates (Woodland Shield Fern frond, Stemless Alpine Gentian, Maidenhair Ginkgo fan leaf cluster, Siberian Wild Iris) complete with translucent dried-ochre linen tape strips, calibrated millimeter rulers, oval ink accession stamps, interactive 2x–4x vector magnifying-loupe view, offline PNG plate export, and 3 Herbarium design grammar diagrams—zero external photos or paid images.

## Tone
Scholarly, unhurried, botanical, and museum-archival—rooted in field-collection precision, binomial nomenclature, leaf venation morphology, and warm rag paper with strictly zero calendar years or collection dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/herbarium-botanical-field-atlas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
