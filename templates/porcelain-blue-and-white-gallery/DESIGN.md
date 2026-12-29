---
name: "Porcelain Blue-and-White Gallery"
rounded: "full"
colors:
  translucent_bone_china: "#FAFBFD"
  kiln_cobalt_glaze: "#1D4ED8"
  deep_sapphire_ink: "#1E3A8A"
  hairline_celadon_border: "#E2E8F0"
  glaze_mist_porcelain: "#F1F5FA"
  azure_wash: "#60A5FA"
  slate_ceramic_ink: "#334155"
  pale_celadon_trim: "#CBD5E1"
typography:
  exhibition_capitals_kiln_marks: { family: "Cinzel", weights: [400, 500, 600, 700] }
  gallery_display_curatorial_italics: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  archival_essays_glaze_notes: { family: "Lora", weights: [400, 500, 600] }
spacing: "Contemplative museum-gallery pacing inside a max-w-[1280px] centered layout, generous white margins, 1px hairline celadon frames, 28px–40px vitrine padding, and 76px–104px desktop vertical rhythm (48px on 390px mobile)."
radius: "Refined ceramic restraint: crisp 2px museum vitrine plates framed with delicate inline SVG cobalt cloud-scroll corners, gentle 12px glaze-mist plinth insets, and 9999px circular cobalt seal medallions."
---

# Porcelain Blue-and-White Gallery — Design System

## Overview
A museum-grade contemporary fine cobalt-on-porcelain ceramics and design exhibition for [BRAND] at [GALLERY_ADDRESS]. Grounded on luminous translucent bone-china (#FAFBFD) with kiln cobalt glaze (#1D4ED8), deep sapphire ink (#1E3A8A), hairline celadon borders (#E2E8F0), glaze-mist plinths (#F1F5FA), and azure wash accents (#60A5FA), the gallery weaves bespoke inline SVG cobalt botanical lotus and cloud-scroll border motifs with classical Cinzel, Cormorant Garamond, and Lora typography, a centerpiece Ceramic Vessel Profile & Glaze-Cobalt Density Inspector featuring live SVG glaze shimmer, cross-section mode, cobalt oxide modulation, and real-time kiln firing curves persisted in localStorage, four archival vessel plates with curatorial drawers, a Porcelain design grammar showcase, and a serene gesture-gated Web Audio porcelain-bowl chime toggle.

- Audience: Contemporary ceramic ateliers, fine craft museums, luxury homeware galleries, editorial art directors, and frontend craftspeople exploring luminous blue-and-white porcelain aesthetics.
- Tone: Serene, archival, refined, and materially grounded—rooted in kaolin clay translucency, reduction-kiln temperatures, mineral cobalt wash ratios, and quiet gallery whitespace with strictly zero calendar years or historical dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Translucent Bone China** `#FAFBFD` — Primary luminous porcelain canvas offering airy gallery clarity and cool ceramic translucency
- **Kiln Cobalt Glaze** `#1D4ED8` — Signature mineral cobalt brushwork, botanical scroll borders, primary CTA fills, and active kiln indicators
- **Deep Sapphire Ink** `#1E3A8A` — High-contrast classical serif display headlines, kiln-seal monograms, and deep fired cobalt shadows (WCAG AAA on #FAFBFD)
- **Hairline Celadon Border** `#E2E8F0` — Fine museum vitrine borders, architectural card rules, and firing-chart gridlines
- **Glaze Mist Porcelain** `#F1F5FA` — Elevated gallery plinth surfaces, inspector stage insets, and closing exhibition colophon
- **Azure Wash** `#60A5FA` — Diluted cobalt petal shading, specular glaze reflection accents, and cooling-phase curve tints
- **Slate Ceramic Ink** `#334155` — Calm, authoritative museum wall-label prose and technical firing notes (WCAG AAA on #FAFBFD)
- **Pale Celadon Trim** `#CBD5E1` — Outer museum frame double-rules, subtle slider tracks, and archival metadata dividers

## Typography
- **Exhibition Capitals & Kiln Marks** — Cinzel (OFL), weights 400/500/600/700. Self-host the font files.
- **Gallery Display & Curatorial Italics** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Archival Essays & Glaze Notes** — Lora (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Contemplative museum-gallery pacing inside a max-w-[1280px] centered layout, generous white margins, 1px hairline celadon frames, 28px–40px vitrine padding, and 76px–104px desktop vertical rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted ceramic gallery artwork: exquisite bespoke inline SVG cobalt botanical lotus, peony-vine, and cloud-scroll border motifs, 4 museum-grade interactive porcelain vessel SVG illustrations with exterior and clay-wall cross-section views, live SVG 18-hour kiln firing curve graph, and 3 Porcelain grammar diagrams—zero external photos or paid raster generation.

## Shapes
- Border radius: Refined ceramic restraint: crisp 2px museum vitrine plates framed with delicate inline SVG cobalt cloud-scroll corners, gentle 12px glaze-mist plinth insets, and 9999px circular cobalt seal medallions. (token: `full`)

## Components
- Bone-China Vitrine & Porcelain Chime Header (Sticky 76px gallery bar inside max-w-[1280px]; collapses cleanly on 390px mobile keeping the kiln seal, brand title, Porcelain Chime toggle, and menu trigger aligned in one balanced row with zero overflow.)
- Hero Exhibition Frontispiece & Illuminated Vessel Vitrine (12-column museum editorial split (5 cols classical serif presentation / 7 cols framed SVG porcelain vitrine plinth) inside max-w-[1280px]; stacks harmoniously on 390px mobile with the framed vessel centered cleanly.)
- Interactive Ceramic Vessel Profile & Glaze-Cobalt Density Inspector (12-column museum inspection table inside a fine-bordered #FAFBFD and #F1F5FA container (max-w-[1280px]); collapses cleanly to a single stacked column on 390px mobile with full-width sliders and readable firing chart.)
- Permanent Archival Collection & Curatorial Notes (4-column desktop / 2-column tablet / 1-column mobile museum plate gallery inside max-w-[1280px] with an accessible inline curatorial dossier panel.)
- Porcelain Blue-and-White Design Grammar & Glaze Swatches (3-column symmetrical gallery plates (28px gutters) over a responsive 6-chip glaze swatch strip inside max-w-[1280px]; stacks cleanly to 1 column on 390px mobile.)
- Atelier Exhibition Colophon & Footer (3-column balanced editorial footer inside max-w-[1280px] framed by hairline celadon rules; stacks cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: No calendar years (no 1368, 1403, 1644, 2024, 2025, 2026) or historical dynasty dates anywhere in visible front-end copy, vessel plaques, or footer.
- Don't: No external font CDNs, remote audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No murky beige grunge or harsh neon blue; maintain the luminous translucent bone-china ground (#FAFBFD), authentic kiln cobalt (#1D4ED8), deep sapphire ink (#1E3A8A), and hairline celadon borders (#E2E8F0) throughout.
- Don't: No low-contrast pale azure body copy on white bone china; keep all display text and paragraphs in deep sapphire #1E3A8A or slate ceramic #334155 (WCAG AAA on #FAFBFD).
- Don't: No real museums, auction houses, trademarked ceramic kilns, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all vessels, glaze recipes, kiln firing phases, curatorial notes, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Serene gallery transitions (400ms cubic-bezier(0.22, 1, 0.36, 1)) for vessel silhouette crossfades, cobalt opacity blooms, and kiln firing curve updates.
- Smooth directional specular glaze shimmer gliding across the inline SVG porcelain vessel shoulder as the visitor adjusts Shimmer Angle or Peak Firing Temperature, resting peacefully under prefers-reduced-motion.
- Pure Web Audio porcelain-bowl harmonic ring tones pitched to each vessel's firing temperature when Porcelain Chime Audio is enabled.
- Every section renders completely visible on initial paint (zero opacity: 0 or clip-path IntersectionObserver reveal traps) and honors prefers-reduced-motion.

## Imagery
100% pure code-crafted ceramic gallery artwork: exquisite bespoke inline SVG cobalt botanical lotus, peony-vine, and cloud-scroll border motifs, 4 museum-grade interactive porcelain vessel SVG illustrations with exterior and clay-wall cross-section views, live SVG 18-hour kiln firing curve graph, and 3 Porcelain grammar diagrams—zero external photos or paid raster generation.

## Tone
Serene, archival, refined, and materially grounded—rooted in kaolin clay translucency, reduction-kiln temperatures, mineral cobalt wash ratios, and quiet gallery whitespace with strictly zero calendar years or historical dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/porcelain-blue-and-white-gallery · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
