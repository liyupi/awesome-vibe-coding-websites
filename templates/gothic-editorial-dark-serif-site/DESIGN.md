---
name: "Gothic Editorial Dark Serif Site"
rounded: "none"
colors:
  pitch_velvet_obsidian: "#09080A"
  cloister_slate: "#131116"
  bone_parchment_ink: "#EAE4D7"
  deep_oxblood_crimson: "#8C1D2C"
  rubricated_wax_highlight: "#B82D40"
  pewter_silver_hairline: "#3A363D"
  weathered_limestone: "#B8B0A4"
  tarnished_pewter: "#9E98A4"
typography:
  monumental_gothic_display_serif: { family: "Cinzel", weights: [400, 500, 600, 700] }
  editorial_manuscript_italic_serif: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  archival_index_control_sans: { family: "Inter", weights: [400, 500, 600] }
spacing: "Cathedral editorial cadence inside a max-w-[1280px] container with generous nocturnal breathing room, 24px–36px lectern card padding, razor-sharp 1px pewter silver framing, and 72px–96px desktop vertical section rhythm (48px on 390px mobile)."
radius: "Austere architectural precision: sharp 2px manuscript plaques and lectern leaves, custom pointed lancet-arch SVG top silhouettes on hero vitrines and cabinet cards, and 9999px rose-window and wax-seal medallions."
---

# Gothic Editorial Dark Serif Site — Design System

## Overview
A dramatic neo-gothic rare-book press and nocturnal perfumery website for [BRAND] located at [PRESS_ADDRESS]. Built on pitch velvet obsidian (#09080A) and raised cloister slate (#131116) accented with bone parchment ink (#EAE4D7), deep oxblood crimson (#8C1D2C), rubricated wax crimson (#B82D40), pewter silver hairline borders (#3A363D), and weathered limestone secondary prose (#B8B0A4), the site weaves bespoke inline SVG pointed lancet-arch dividers and multi-ring cathedral rose-window geometry with stately high-contrast display serifs (Cinzel and Cormorant Garamond), a silky pointer-following candlelight radial vignette with selectable illumination modes, a hero Cathedral Rose-Window Lancet Vitrine, a centerpiece interactive Manuscript Folio & Nocturnal Perfume Explorer (4 double-page spreads with bespoke SVG woodcut plates, scent accord rings, toggleable marginalia, wax-seal selector, and localStorage collector bookmarking), a four-card Apothecary & Bindery Cabinet with expandable dossiers, a Gothic editorial design grammar section with click-to-copy material swatches, and a visible gesture-gated Web Audio pipe-organ chord chime toggle.

- Audience: Rare-book letterpress studios, niche nocturnal perfumery houses, literary imprints, dark luxury cultural venues, and frontend craftspeople exploring neo-gothic editorial design systems.
- Tone: Solemn, poetic, architectural, and tactile—steeped in rag-paper bookbinding, smoked myrrh resin, wrought-iron filigree, and hushed nocturnal ceremony, with strictly zero calendar years or dated events.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pitch Velvet Obsidian** `#09080A` — Primary nocturnal obsidian canvas giving museum-grade drama and stillness
- **Cloister Slate** `#131116` — Raised lancet-arch cards, open folio lectern desk, apothecary cabinets, and closing colophon surface
- **Bone Parchment Ink** `#EAE4D7` — High-contrast Cinzel display headlines, illuminated folio prose, and primary labels (WCAG AAA on #09080A and #131116)
- **Deep Oxblood Crimson** `#8C1D2C` — Signature wax-seal crimson accents, rubricated drop-caps, primary CTA fills (paired with #EAE4D7 ink), and stained-glass rose petals
- **Rubricated Wax Highlight** `#B82D40` — Active lancet tab highlights, hover CTA borders, wax-seal stamp rims, and scent accord emphasis
- **Pewter Silver Hairline** `#3A363D` — Architectural 1px borders, pointed arch frames, folio gutter rules, and cathedral tracery linework
- **Weathered Limestone** `#B8B0A4` — Secondary editorial paragraphs, binding specifications, and marginalia notes (WCAG AA+ on #09080A and #131116)
- **Tarnished Pewter** `#9E98A4` — Fine rose-window geometric filaments, small-caps edition numerals, and muted metadata indices

## Typography
- **Monumental Gothic Display Serif** — Cinzel (OFL), weights 400/500/600/700. Self-host the font files.
- **Editorial Manuscript & Italic Serif** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Archival Index & Control Sans** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Cathedral editorial cadence inside a max-w-[1280px] container with generous nocturnal breathing room, 24px–36px lectern card padding, razor-sharp 1px pewter silver framing, and 72px–96px desktop vertical section rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted neo-gothic artistry: intricate bespoke inline SVG Cathedral Rose Window inside a pointed lancet arch, symmetrical pointed lancet-arch section dividers, 4 unique woodcut-style SVG manuscript plates, interactive SVG scent accord wheel, wax-seal emblem badges, and 3 Gothic architectural grammar diagrams—zero external photos or paid raster generation.

## Shapes
- Border radius: Austere architectural precision: sharp 2px manuscript plaques and lectern leaves, custom pointed lancet-arch SVG top silhouettes on hero vitrines and cabinet cards, and 9999px rose-window and wax-seal medallions. (token: `none`)

## Components
- Cloister Bar & Organ Chime Header (Sticky 72px architectural header inside max-w-[1280px]; clean single-row mobile fit at 390px with brand, audio button, compact CTA, and drawer menu toggle—zero horizontal overflow.)
- Hero Scriptorium Frontispiece & Cathedral Rose-Window Lancet Vitrine (12-column architectural split (6 cols stately serif manifesto / 6 cols pointed lancet-arch rose-window vitrine) inside max-w-[1280px]; on 390px mobile caps rose-window height cleanly (~240px) so headline, CTAs, and gothic rose centerpiece fit cohesively above the fold.)
- Interactive Manuscript Folio & Nocturnal Perfume Explorer (Balanced 2-column header over a horizontal 4-folio selector bar and 12-column double-page lectern spread inside max-w-[1280px] sized to fit comfortably within desktop viewport height; stacks cleanly into a cohesive single-column lectern on 390px mobile with horizontally scrollable nowrap folio tabs.)
- Apothecary & Rare Bindery Cabinet (4-column desktop / 2-column tablet / 1-column mobile arched vitrine gallery inside max-w-[1280px] with aligned card footers and inline expandable colophon dossiers.)
- Gothic Editorial Design Grammar & Material Swatches (3-column balanced architectural study plaques over a 6-chip interactive HEX swatch bar inside max-w-[1280px]; wraps cleanly into 2x3 swatches on 390px mobile.)
- Scriptorium Colophon & Nocturnal Footer (3-column balanced colophon footer inside max-w-[1280px] separated by a 1px pewter silver top rule; stacks cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: No calendar years (no 1492, 1889, 2023, 2024, 2025, 2026) or founding dates anywhere in visible front-end copy, folio colophons, or footer.
- Don't: No external font CDNs, external audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No neon purple cyberpunk glows, cartoonish Halloween clip-art, skulls, blood-drip tropes, or low-contrast dark-red body copy; maintain museum-grade architectural neo-gothic restraint with #09080A, #131116, #EAE4D7, #8C1D2C, and #3A363D.
- Don't: No template-meta eyebrows such as 'GOTHIC SPECIMEN'; keep all visible copy authentic to [BRAND]'s fictional world.
- Don't: No real rare-book houses, luxury perfume brands, religious orders, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; all sections must render visible on initial paint and respect prefers-reduced-motion.
- Don't: No bare directory links (never href='./'); use #anchor links or ./index.html, set Vite base: './', and disable source maps (build.sourcemap: false).
- Don't: Centralize all folio texts, scent accords, apothecary items, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Silky pointer-following candlelight radial vignette illuminating obsidian surfaces softly via requestAnimationFrame lerp, settling into a centered tallow halo under prefers-reduced-motion.
- Dignified slow architectural trace rotation inside the hero Cathedral Rose Window with crisp 320ms stained-glass illumination transitions across the three lighting moods.
- Smooth 280ms double-page folio crossfade, rubricated marginalia glide-in, and wax-seal press detent when bookmarking an edition in the Manuscript Folio Explorer.
- Resonant Web Audio cathedral pipe-organ chime chords on audio activation and folio selection, with zero hidden opacity: 0 or clip-path IntersectionObserver traps so every section paints visibly immediately.

## Imagery
100% pure code-crafted neo-gothic artistry: intricate bespoke inline SVG Cathedral Rose Window inside a pointed lancet arch, symmetrical pointed lancet-arch section dividers, 4 unique woodcut-style SVG manuscript plates, interactive SVG scent accord wheel, wax-seal emblem badges, and 3 Gothic architectural grammar diagrams—zero external photos or paid raster generation.

## Tone
Solemn, poetic, architectural, and tactile—steeped in rag-paper bookbinding, smoked myrrh resin, wrought-iron filigree, and hushed nocturnal ceremony, with strictly zero calendar years or dated events.

---
— Prompt by VibeFather · https://vibefather.ai/t/gothic-editorial-dark-serif-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
