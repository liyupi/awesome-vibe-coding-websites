---
name: "Art Nouveau Botanical Poster Site"
rounded: "full"
colors:
  warm_ivory_parchment: "#F7F1E3"
  antique_sage: "#4D6B59"
  burnished_ochre_gold: "#C5963E"
  deep_plum_umber: "#2C1E24"
  pressed_linen_surface: "#EDE3CE"
  smoked_sage_ink: "#3B4F43"
  iris_amethyst: "#6E4B6B"
  amber_verbena: "#B86F35"
typography:
  art_nouveau_display_monogram: { family: "Cinzel Decorative", weights: [400, 700] }
  editorial_headings_italic_quotes: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  botanical_narrative_ledger_copy: { family: "Lora", weights: [400, 500, 600] }
spacing: "Balanced poster-plate rhythm inside a max-w-[1280px] centered layout framed by thin gilded outer rules, 24px–36px cartouche card padding, symmetrical inline SVG floral vine section dividers, and 72px–96px desktop vertical cadence (48px on 390px mobile)."
radius: "Organic arched geometry: domed keyhole and lancet arch tops (rounded-t-[160px] on poster frames and cards), delicate 12px scalloped/beveled panels, and circular gilded wax-seal medallions (9999px)."
---

# Art Nouveau Botanical Poster Site — Design System

## Overview
An ornate, museum-grade Belle Epoque Art Nouveau botanical perfumery showcase for [BRAND] at [ATELIER_ADDRESS]. Built on warm ivory parchment (#F7F1E3) with antique sage (#4D6B59), burnished ochre gold (#C5963E), deep plum-umber ink (#2C1E24), pressed linen surfaces (#EDE3CE), and iris amethyst (#6E4B6B) accents, the site pairs sinuous bespoke inline SVG whiplash vine arches and stained-glass iris framing with Cinzel Decorative and Cormorant Garamond typography, an interactive Top/Heart/Base Fragrance Note Pyramid Blender that dynamically shifts the live stained-glass poster tint and exports crisp 2x PNG botanical posters offline, curated perfume monographs with olfactory notes drawers, an Art Nouveau ornament grammar specimen, and a gentle gesture-gated Web Audio harp-chord toggle.

- Audience: Luxury perfumery founders, botanical apothecaries, art directors, packaging designers, and frontend developers seeking an authentic, code-crafted Art Nouveau design system.
- Tone: Poetic, refined, tactile, and unhurried—evocative botanical nomenclature, maceration ratios, gilded apothecary craft, and sunlit conservatory warmth with strictly zero calendar years or dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Ivory Parchment** `#F7F1E3` — Primary lithographic rag-paper ground giving warm museum softness and crisp legibility
- **Antique Sage** `#4D6B59` — Signature botanical vine foliage, primary apothecary buttons, top-note accents, and arch shading
- **Burnished Ochre Gold** `#C5963E` — Gilded filigree linework, whiplash border frames, cartouche medallions, and active focus trim
- **Deep Plum-Umber** `#2C1E24` — High-contrast primary display headlines, leaded stained-glass outlines, and editorial body ink (WCAG AAA on #F7F1E3)
- **Pressed Linen Surface** `#EDE3CE` — Elevated botanical specimen cards, olfactory ledger insets, and footer parchment band
- **Smoked Sage Ink** `#3B4F43` — Readable secondary botanical descriptions, distillation notes, and metadata captions (WCAG AA on #F7F1E3)
- **Iris Amethyst** `#6E4B6B` — Stained-glass iris petal highlights, floral heart-note indicators, and poster halo tint
- **Amber Verbena** `#B86F35` — Warm resinous base-note bars, citrus zest accents, and backlit stained-glass amber warmth

## Typography
- **Art Nouveau Display & Monogram** — Cinzel Decorative (OFL), weights 400/700. Self-host the font files.
- **Editorial Headings & Italic Quotes** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Botanical Narrative & Ledger Copy** — Lora (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Balanced poster-plate rhythm inside a max-w-[1280px] centered layout framed by thin gilded outer rules, 24px–36px cartouche card padding, symmetrical inline SVG floral vine section dividers, and 72px–96px desktop vertical cadence (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-crafted Belle Epoque botanical poster artwork: intricate multi-layered inline SVG whiplash vine arches, symmetrical stained-glass iris halos with leaded #2C1E24 outlines, gilded apothecary perfume flacon illustrations, botanical note sigils, and offline 2x PNG Canvas poster export—zero external images or paid raster generation.

## Shapes
- Border radius: Organic arched geometry: domed keyhole and lancet arch tops (rounded-t-[160px] on poster frames and cards), delicate 12px scalloped/beveled panels, and circular gilded wax-seal medallions (9999px). (token: `full`)

## Components
- Gilded Filigree & Harp Audio Header (Sticky 76px ornamental bar inside max-w-[1280px]; collapses cleanly on 390px mobile into a single-line header keeping the monogram, brand title, Harp Audio toggle, and menu button neatly aligned with zero overflow.)
- Hero Poster Plate & Live Stained-Glass Iris Arch (12-column editorial split (5 cols classical typography / 7 cols tall arched SVG lithographic poster plate) inside max-w-[1280px]; stacks harmoniously on 390px mobile with the full arched SVG poster centered above controls.)
- Interactive Fragrance Note Pyramid Blender & Poster Studio (12-column arched studio workbench (7 cols 3-tier essence controls / 5 cols sticky live pyramid + apothecary label + export card) inside max-w-[1280px]; collapses to a clean single column on 390px mobile.)
- Curated Botanical Parfum Monographs & Tasting Ledger (4-column desktop / 2-column tablet / 1-column mobile gallery of domed-arch cartouche cards inside max-w-[1280px] with an expandable dossier panel directly beneath or as an accessible modal sheet.)
- Art Nouveau Ornament Grammar & Mineral Pigment Swatches (3-column symmetrical specimen plates (28px gutters) over a responsive 6-swatch horizontal bar inside max-w-[1280px]; stacks cleanly to 1 column on 390px mobile.)
- Conservatory Colophon & Apothecary Footer (3-column balanced editorial footer inside max-w-[1280px] framed by double ochre-gold top and bottom hairlines; stacks cleanly on 390px mobile.)

## Do's and Don'ts
- Don't: No calendar years (no 1890, 1895, 1900, 2024, 2025, 2026) or dates anywhere in visible front-end copy or footer.
- Don't: No external font CDNs, remote audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No low-contrast pale gold body text on ivory parchment; keep all body paragraphs in deep plum-umber #2C1E24 or smoked sage #3B4F43 (WCAG AA/AAA on #F7F1E3).
- Don't: No real perfumery houses, historical artist trademarks, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must be immediately visible on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all botanical essences, perfume monographs, ornament grammar items, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Unhurried organic ease (360ms cubic-bezier(0.22, 1, 0.36, 1)) for arch-frame tint shifts, pyramid bar swells, and olfactory ledger transitions.
- Live stained-glass iris halo smoothly interpolates hue and luminance as the visitor adjusts Top, Heart, and Base botanical essences in the pyramid blender.
- Subtle gentle vine-shimmer and gilded cartouche hover glow that pause cleanly under prefers-reduced-motion.
- Every section renders fully visible on first paint (zero opacity: 0 or clip-path IntersectionObserver reveal traps) and honors prefers-reduced-motion.

## Imagery
100% bespoke code-crafted Belle Epoque botanical poster artwork: intricate multi-layered inline SVG whiplash vine arches, symmetrical stained-glass iris halos with leaded #2C1E24 outlines, gilded apothecary perfume flacon illustrations, botanical note sigils, and offline 2x PNG Canvas poster export—zero external images or paid raster generation.

## Tone
Poetic, refined, tactile, and unhurried—evocative botanical nomenclature, maceration ratios, gilded apothecary craft, and sunlit conservatory warmth with strictly zero calendar years or dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/art-nouveau-botanical-poster-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
