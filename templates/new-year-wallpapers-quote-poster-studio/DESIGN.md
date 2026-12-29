---
name: "New Year Wallpapers Quote Poster Studio"
rounded: "none"
colors:
  atelier_stone_ivory: "#F4EFE6"
  pressed_parchment_panel: "#ECE4D6"
  pressroom_obsidian: "#100F0D"
  letterpress_ink: "#1B1815"
  muted_graphite: "#5E564D"
  champagne_gold_foil: "#C49545"
  pale_burnished_gold: "#E8C97E"
  vermilion_lacquer: "#9E2A20"
  celestial_prussian_ink: "#0D1524"
  botanical_emerald_silk: "#0E2922"
typography:
  poster_annual_word_display_studio_wordmark_editorial_serif_headlines: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  poster_motto_quotes_curated_specimen_notes: { family: "Newsreader", weights: [400, 500, 600] }
  studio_controls_preset_names_swiss_poster_variant: { family: "DM Sans", weights: [400, 500, 600] }
  aspect_ratios_pixel_dimensions_poster_edition_stamps: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Crisp split studio workbench: max-w-[1440px] centered container with 60px top bar, 62%/38% desktop split between the framed live canvas preview stage and the scrollable inspector rail (24px outer padding, 16px internal card padding), collapsing gracefully on tablet/390px mobile to a full-width live canvas preview stage stacked above tabbed/grouped studio controls."
radius: "Fine-press architectural geometry: 2px-4px sharp corners on artwork mats, preset swatch tiles, input fields, and export panels; 9999px pill shape reserved solely for compact aspect-ratio tabs and quick annual-word chips."
---

# New Year Wallpapers Quote Poster Studio — Design System

## Overview
A warm-gold festive New Year mobile/desktop wallpaper and annual motto poster studio crafted for [BRAND] ([EDITION_BADGE]). Built like an archival fine-press print studio brought to the browser, it combines 12 museum-grade typographic and geometric foil presets (Champagne Obsidian, Vermilion Lacquer, Ivory Gold Foil, Editorial Swiss, Celestial Ink, Emerald Silk, Porcelain & Cinnabar, Espresso Brass, Rosewood & Champagne, Slate Archival Grid, Warm Sand Sunburst, and Midnight Gold Leaf), live editing of Annual Word, Motto Quote, Attribution, ornament frames, alignment, and procedural metallic foil grain, accurate live preview switching cleanly across 9:19.5 Phone Lockscreen, 16:9 Desktop Wallpaper, and 3:4 Social Cover aspect ratios, and genuine offline watermark-free 2x PNG download rendered via HTML Canvas using self-hosted fonts. All presets, curated word/quote banks, specimens, and copy live in one clean src/content.ts file.

- Audience: Designers, founders, writers, and creators making refined New Year phone lockscreens, desktop wallpapers, and printable annual motto posters.
- Tone: Tactile, fine-press, luminous, and composed — evoking hot-foil printmaking, warm cotton paper, and collector stationery with zero startup clichés or hardcoded calendar dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Atelier Stone Ivory** `#F4EFE6` — Default daylight studio workbench canvas and warm gallery backdrop
- **Pressed Parchment Panel** `#ECE4D6` — Control rail panels, swatch trays, and preview stage mat frame
- **Pressroom Obsidian** `#100F0D` — Hero preset Champagne Obsidian poster canvas and optional studio darkroom ground
- **Letterpress Ink** `#1B1815` — Primary studio headings, active tabs, and high-contrast daylight ink
- **Muted Graphite** `#5E564D` — Secondary labels, pixel readouts, slider captions, and colophon text
- **Champagne Gold Foil** `#C49545` — Hot-foil metallic display accents, active preset borders, and canvas gold base
- **Pale Burnished Gold** `#E8C97E` — Metallic foil highlight stops on dark poster presets and fine engraved ornaments
- **Vermilion Lacquer** `#9E2A20` — Primary Export 2x PNG press button, wax-seal stamp accent, and Vermilion Lacquer preset ground
- **Celestial Prussian Ink** `#0D1524` — Celestial Ink preset ground for nocturnal star-chart astrolabe wallpapers
- **Botanical Emerald Silk** `#0E2922` — Emerald Silk preset ground for Art Deco botanical arch compositions

## Typography
- **Poster Annual Word Display, Studio Wordmark & Editorial Serif Headlines** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Poster Motto Quotes & Curated Specimen Notes** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Studio Controls, Preset Names & Swiss Poster Variant** — DM Sans (OFL), weights 400/500/600. Self-host the font files.
- **Aspect Ratios, Pixel Dimensions & Poster Edition Stamps** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Crisp split studio workbench: max-w-[1440px] centered container with 60px top bar, 62%/38% desktop split between the framed live canvas preview stage and the scrollable inspector rail (24px outer padding, 16px internal card padding), collapsing gracefully on tablet/390px mobile to a full-width live canvas preview stage stacked above tabbed/grouped studio controls.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML Canvas artwork and bespoke inline SVG studio marks. Zero stock photography, zero external URLs, and zero hardware device bezels. Each of the 12 presets combines layered foil gradients, deterministic fine-grain paper/gold-leaf procedural noise tiles, bespoke geometric ornaments (celestial astrolabe rings, double-hairline notched corner frames, Art Deco arches, Swiss grid coordinates, lantern corner knots, sunburst horizon rays), and optional vermilion wax-seal crests directly on the canvas so what you preview is pixel-identical to the exported 2x PNG.

## Shapes
- Border radius: Fine-press architectural geometry: 2px-4px sharp corners on artwork mats, preset swatch tiles, input fields, and export panels; 9999px pill shape reserved solely for compact aspect-ratio tabs and quick annual-word chips. (token: `none`)

## Components
- Atelier Studio Header & Aspect-Ratio Bar (Full-width sticky bar (z-40) with clean single-row alignment on 1440px desktop and graceful 2-row compact bar on 390px mobile with zero horizontal overflow.)
- Live High-DPI Wallpaper & Poster Canvas Stage (62% width left/center gallery stage on desktop (min-h-[640px], centered artwork constrained cleanly within viewport height so the full poster is always visible without awkward vertical clipping), switching cleanly to a full-width framed preview stage at the top on 390px mobile.)
- 12 Curated Luxury Presets Swatch Gallery (3-column × 4-row tight architectural swatch grid inside the right inspector rail on desktop (3-column compact grid on 390px mobile) with gold active ring and clear preset finish subtitle.)
- Live Copy, Typography & Foil Craft Inspector (Clean archival inspector cards separated by 1px hairline rules with crisp monospace readouts for numeric sliders, generous >= 40px touch targets for all toggles and chips, and zero crowded clutter.)
- Offline 2x PNG Export & Print Press Dock (Full-width stacked action dock with clear visual hierarchy (primary vermilion-gold export button above secondary hairline outline buttons) and accessible live status toast.)
- Curated Edition Specimen Shelf & Studio Colophon (3-column balanced specimen grid (max-w-[1440px], mx-auto) collapsing cleanly to 1 column on 390px mobile, followed by a double-hairline archival colophon footer.)

## Do's and Don'ts
- Don't: Never write any hardcoded four-digit calendar years or specific month-day holiday dates anywhere in the 12 presets, curated words, mottos, edition stamps, filename prefixes, or studio UI — use evergreen phrases like New Year Edition, Issue No. 01, Chapter One, and Annual Folio.
- Don't: Never draw a recognizable commercial phone bezel, dynamic island notch, or branded monitor frame around the preview — present pure framed print-atelier aspect-ratio canvases with optional minimal dashed safe-zone guides.
- Don't: Never add any watermark or branding stamp onto exported PNG files — every 2x PNG download must be 100% watermark-free and crisp.
- Don't: Never use external CDN links, external images, or remote fonts that could fail offline or taint HTML Canvas export — await document.fonts.ready using bundled Fontsource fonts only.
- Don't: No backend, no API calls, no server code, no source maps in production dist/, and no external image hotlinking.
- Don't: Never reference any real wallpaper app, print shop, commercial brand, or VibeFather inside the studio UI or poster presets (only the optional [CREDIT] footer link may reference VibeFather).
- Don't: Never use generic AI clichés: no neon purple-blue gradients, no emoji icons, no crowded unstyled browser range inputs, and no placeholder lorem ipsum text.
- Don't: Never allow horizontal overflow on 390px mobile viewports; keep the live canvas preview cleanly scaled inside the viewport on both 1440x900 desktop and 390x844 mobile.
- Don't: Never scatter preset palettes or curated copy across components — keep all 12 presets, word/quote banks, specimens, and labels centralized in src/content.ts.

## Motion
- Switching aspect ratios (9:19.5 / 16:9 / 3:4) smoothly transitions the preview mat container proportions in 260ms cubic-bezier(0.22, 1, 0.36, 1) while immediately redrawing the high-DPI canvas at the exact ratio.
- Clicking any of the 12 preset swatches updates the live canvas within a single frame and slides a subtle champagne-gold selection border onto the active tile.
- Pressing Export 2x PNG shows a brief metallic press confirmation state with exact pixel dimensions and file size toast feedback for 3 seconds.
- All transitions respect prefers-reduced-motion cleanly and never delay initial artwork paint.

## Imagery
100% procedural high-DPI HTML Canvas artwork and bespoke inline SVG studio marks. Zero stock photography, zero external URLs, and zero hardware device bezels. Each of the 12 presets combines layered foil gradients, deterministic fine-grain paper/gold-leaf procedural noise tiles, bespoke geometric ornaments (celestial astrolabe rings, double-hairline notched corner frames, Art Deco arches, Swiss grid coordinates, lantern corner knots, sunburst horizon rays), and optional vermilion wax-seal crests directly on the canvas so what you preview is pixel-identical to the exported 2x PNG.

## Tone
Tactile, fine-press, luminous, and composed — evoking hot-foil printmaking, warm cotton paper, and collector stationery with zero startup clichés or hardcoded calendar dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-wallpapers-quote-poster-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
