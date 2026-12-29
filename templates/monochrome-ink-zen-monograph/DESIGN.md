---
name: "Monochrome Ink Zen Monograph"
rounded: "none"
colors:
  zone_x_pure_gallery_white: "#FFFFFF"
  zone_ix_archival_mist: "#F4F4F4"
  zone_viii_hairline_silver: "#E5E5E5"
  zone_v_calibrated_mid_gray: "#737373"
  zone_iii_graphite_ink: "#525252"
  zone_ii_deep_charcoal: "#262626"
  zone_0_obsidian_ink: "#0A0A0A"
  zone_viii_platinum_mat: "#EBEBEB"
typography:
  editorial_monograph_display_serif: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  swiss_grid_headings_body_copy: { family: "Inter", weights: [400, 500, 600, 700] }
  zone_telemetry_plate_indices: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Strict Swiss-editorial 12-column mathematical grid inside a max-w-[1280px] container separated by crisp 1px #E5E5E5 hairline rules, disciplined 24px–36px plate padding, and 72px–96px desktop section rhythm (48px on 390px mobile)."
radius: "Pure architectural zero-to-minimal geometry: sharp 0px exhibition plates and hairline grid frames, crisp 2px control buttons and print-edition tabs, with strictly no bubbly pillows or soft drop shadows."
---

# Monochrome Ink Zen Monograph — Design System

## Overview
A disciplined zero-hue achromatic photography and architectural monograph press website for [BRAND] at [PRESS_ADDRESS]. Built strictly on pure neutral luminance values (#FFFFFF, #F4F4F4, #EBEBEB, #E5E5E5, #737373, #525252, #262626, #0A0A0A) with ZERO color hues anywhere, the monograph relies entirely on Swiss-editorial grid discipline, 1px hairline rules, refined Cormorant Garamond / Inter / IBM Plex Mono typographic contrast, bespoke generative monochrome architectural light-and-shadow HTML5 Canvas plates, a centerpiece Interactive 10-Step Zone System Tonal Curve Explorer & Print-Edition Switcher (interactive Zones 0–X pixel luminance inspector overlay, live Exposure EV, Contrast Grade, Shadow/Highlight curve shaping, Silver-Gelatin Grain, live SVG transfer curve + 10-zone histogram, Fiber-Base vs. Rag Matte print-edition comparison persisted in localStorage, and offline PNG proof export), four monochrome architectural folio editions, a Monochrome design grammar guide with pure grayscale swatches, and an optional crisp mechanical shutter-click Web Audio toggle.

- Audience: Fine-art monochrome photographers, architectural monograph publishers, minimalist exhibition curators, Swiss-grid editorial designers, and frontend engineers mastering pure luminance hierarchy without color crutches.
- Tone: Austere, meditative, optically exact, and museum-calm—grounded in darkroom sensitometry, Zone 0–X luminance precision, architectural light geometry, and Swiss typographic stillness with strictly zero calendar years or dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Zone X Pure Gallery White** `#FFFFFF` — Primary stark paper-base gallery canvas maximizing negative space and crisp optical contrast
- **Zone IX Archival Mist** `#F4F4F4` — Elevated darkroom workbench surfaces, folio plate mats, and closing monograph colophon band
- **Zone VIII Hairline Silver** `#E5E5E5` — Precision 1px Swiss architectural grid lines, plate frames, and histogram axes
- **Zone V Calibrated Mid-Gray** `#737373` — 18% middle-gray optical markers, zone-scale metadata, and muted architectural captions
- **Zone III Graphite Ink** `#525252` — Readable secondary editorial essays, darkroom exposure notes, and print descriptions (WCAG AA+ on #FFFFFF)
- **Zone II Deep Charcoal** `#262626` — Secondary button fills, recessed tonal curve stage, and sub-headline ink
- **Zone 0 Obsidian Ink** `#0A0A0A` — Maximum-contrast display typography, primary solid CTA fills, active zone indicators, and crisp D-max shadows (WCAG AAA on #FFFFFF)
- **Zone VIII+ Platinum Mat** `#EBEBEB` — Subtle hover surface elevation and print-edition switcher wells

## Typography
- **Editorial Monograph Display Serif** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Swiss Grid Headings & Body Copy** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Zone Telemetry & Plate Indices** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Strict Swiss-editorial 12-column mathematical grid inside a max-w-[1280px] container separated by crisp 1px #E5E5E5 hairline rules, disciplined 24px–36px plate padding, and 72px–96px desktop section rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted zero-hue architectural photography: 4 generative HTML5 Canvas monochrome light-and-shadow plates (Cantilevered Light Well, Monolithic Colonnade, Helical Stairwell Chiaroscuro, Zen Shoji Courtyard) with pixel-accurate Zone System luminance remapping, deterministic silver-gelatin film grain, live SVG sensitometric transfer curve + histogram, and 3 Monochrome Swiss-grid design diagrams—zero external photos, zero color pixels, zero paid generation.

## Shapes
- Border radius: Pure architectural zero-to-minimal geometry: sharp 0px exhibition plates and hairline grid frames, crisp 2px control buttons and print-edition tabs, with strictly no bubbly pillows or soft drop shadows. (token: `none`)

## Components
- Swiss Hairline Index & Shutter Audio Header (Sticky 72px Swiss index bar inside max-w-[1280px]; collapses cleanly on 390px mobile keeping the tonal-bar mark, brand title, Shutter Audio toggle, and menu trigger aligned in one crisp row with zero horizontal overflow.)
- Hero Achromatic Frontispiece & Generative Chiaroscuro Plate (12-column Swiss architectural split (5 cols pure typographic authority / 7 cols gallery-matted generative Canvas plate) inside max-w-[1280px]; stacks cleanly on 390px mobile with the monochrome plate framed prominently.)
- Interactive 10-Step Zone System Tonal Curve Explorer & Print-Edition Switcher (Full-width 11-step Zone Strip over a 12-column hairline-divided darkroom studio (7 cols Canvas plate stage / 5 cols SVG curve, histogram, and darkroom sliders) inside max-w-[1280px]; collapses seamlessly to a clean vertical column on 390px mobile.)
- Monograph Print Editions & Architectural Plate Archive (4-column desktop / 2-column tablet / 1-column mobile hairline-ruled archive grid inside max-w-[1280px] with an accessible inline expandable monograph colophon panel.)
- Monochrome Design Grammar & Pure Grayscale Luminance Scale (3-column hairline-divided grammar plates over a 6-step full-width achromatic swatch bar inside max-w-[1280px]; stacks cleanly to 1 column on 390px mobile.)
- Monograph Press Colophon & Achromatic Footer (3-column Swiss-grid editorial footer inside max-w-[1280px]; stacks cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: STRICT ZERO-HUE DISCIPLINE: Never use ANY colored hue anywhere in CSS, SVG, Canvas, icons, badges, hover states, focus rings, or browser default form accents—every single color on the page must be strictly achromatic neutral grayscale (R === G === B such as #FFFFFF, #F4F4F4, #EBEBEB, #E5E5E5, #737373, #525252, #262626, #0A0A0A).
- Don't: No calendar years (no 1941, 2023, 2024, 2025, 2026) or publication dates anywhere in visible front-end copy, plate captions, or footer.
- Don't: No external font CDNs, remote audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No low-contrast light gray body paragraphs on white; keep all primary text in #0A0A0A and secondary readable copy in #525252 (WCAG AA+/AAA on #FFFFFF).
- Don't: No real publishers, museums, camera brands, famous photographers' names, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all architectural plate definitions, Zone 0–X labels, print-edition profiles, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Precise, restrained 240ms cubic-bezier(0.2, 0, 0, 1) tonal transitions for Zone strip selection, print-edition surface swaps, and plate switching.
- Real-time Canvas tonal remapping and crisp SVG Bezier transfer-curve + 10-zone histogram updates as visitors modulate Exposure EV, Paper Contrast Grade, and Silver-Gelatin Grain.
- Optional hushed mechanical rangefinder shutter click via Web Audio API on plate switches or proof exports when Shutter Audio is enabled.
- Every section renders completely visible on initial paint (zero opacity: 0 or clip-path IntersectionObserver traps) and honors prefers-reduced-motion.

## Imagery
100% pure code-crafted zero-hue architectural photography: 4 generative HTML5 Canvas monochrome light-and-shadow plates (Cantilevered Light Well, Monolithic Colonnade, Helical Stairwell Chiaroscuro, Zen Shoji Courtyard) with pixel-accurate Zone System luminance remapping, deterministic silver-gelatin film grain, live SVG sensitometric transfer curve + histogram, and 3 Monochrome Swiss-grid design diagrams—zero external photos, zero color pixels, zero paid generation.

## Tone
Austere, meditative, optically exact, and museum-calm—grounded in darkroom sensitometry, Zone 0–X luminance precision, architectural light geometry, and Swiss typographic stillness with strictly zero calendar years or dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/monochrome-ink-zen-monograph · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
