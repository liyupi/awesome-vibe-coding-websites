---
name: "Tactile Dual-Thumb Price Range"
rounded: "full"
colors:
  warm_archival_linen: "#F7F4EE"
  matte_ceramic_surface: "#FDFBF7"
  recessed_instrument_well: "#EFEAE0"
  brushed_sand_hairline: "#DDD5C7"
  machined_obsidian_ink: "#1F1D1A"
  warm_graphite_ink: "#6E685E"
  kiln_terracotta_accent: "#C85A32"
  sunlit_clay_highlight: "#E27A53"
  anodized_aluminum_cap: "#EAE4D9"
  botanical_verdigris_dot: "#2E7D5B"
typography:
  widget_title_budget_preset_pills_drawer_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  collection_subtitle_tooltip_details_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  tabular_120_640_currency_inputs_histogram_counts_ticks_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage placing ONE compact tactile filter card dead-center over generous #F7F4EE archival linen whitespace. Desktop card width clamp(440px, 38vw, 504px) with 24px internal padding, 112px histogram canvas height directly meeting the track rail, 16px vertical rhythm across histogram/track/inputs/presets, and >=44px accessible touch targets for thumbs, inputs, and presets. Mobile 390x844 spans calc(100vw - 24px) with 18px padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "22px matte ceramic outer card shell with 1px hairline border; 14px inset histogram & currency input wells; 10px floating bucket tooltip; 9999px full circular machined tactile handles, preset pills, inventory count badge, and bottom-right corner chrome pill."
---

# Tactile Dual-Thumb Price Range — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm archival linen solid canvas (#F7F4EE) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE industrial-precision dual-thumb price range filter widget featuring a 28-bar live distribution histogram seated directly above the slider track (bars smoothly highlight inside the selected min-max bracket and reveal exact bucket tooltips on hover), draggable dual machined tactile handles with radial knurling and magnetic snap ticks, bidirectionally synchronized currency input pills opening at [CURRENCY_SYMBOL]120 to [CURRENCY_SYMBOL]640, quick budget presets ('Starter', 'Studio', 'Flagship'), live matched inventory count, and crisp gesture-gated Web Audio mechanical detent ticks. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, e-commerce teams, and frontend craftspeople building tactile precision price filters and interactive range histograms in React and Tailwind CSS.
- Tone: Warm archival linen, machined industrial minimalism, tactile analog precision, and calm editorial clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Linen** `#F7F4EE` — Default uniform 100dvh pure solid studio backdrop
- **Matte Ceramic Surface** `#FDFBF7` — Centered tactile filter card enclosure and editable currency pills
- **Recessed Instrument Well** `#EFEAE0` — Slider channel groove, recessed histogram base, and inactive preset pills
- **Brushed Sand Hairline** `#DDD5C7` — 1px card border, inactive histogram bars, and magnetic scale tick marks
- **Machined Obsidian Ink** `#1F1D1A` — Widget title, currency figures, active preset pill, machined thumb rim (>14:1 contrast)
- **Warm Graphite Ink** `#6E685E` — Collection caption, Min/Max labels, scale ticks, and bucket metadata (>5.1:1 contrast)
- **Kiln Terracotta Accent** `#C85A32` — Selected slider range fill, illuminated in-range histogram bars, and active focus ring
- **Sunlit Clay Highlight** `#E27A53` — Hovered histogram bar peak highlight and active range top sheen
- **Anodized Aluminum Cap** `#EAE4D9` — Machined dual tactile handle face with subtle chamfered light reflection
- **Botanical Verdigris Dot** `#2E7D5B` — Live matched-item inventory status dot and copy-confirmed feedback

## Typography
- **Widget title, budget preset pills & drawer headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Collection subtitle, tooltip details & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular $120-$640 currency inputs, histogram counts, ticks & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage placing ONE compact tactile filter card dead-center over generous #F7F4EE archival linen whitespace. Desktop card width clamp(440px, 38vw, 504px) with 24px internal padding, 112px histogram canvas height directly meeting the track rail, 16px vertical rhythm across histogram/track/inputs/presets, and >=44px accessible touch targets for thumbs, inputs, and presets. Mobile 390x844 spans calc(100vw - 24px) with 18px padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code sculpted machined tactile handles, 28-bar interactive SVG/CSS histogram, recessed mechanical tick scale, and Lucide vector icons — zero raster images, external fonts, or remote URLs.

## Shapes
- Border radius: 22px matte ceramic outer card shell with 1px hairline border; 14px inset histogram & currency input wells; 10px floating bucket tooltip; 9999px full circular machined tactile handles, preset pills, inventory count badge, and bottom-right corner chrome pill. (token: `full`)

## Components
- Warm Archival Linen Studio Stage (min-h-[100dvh] w-full bg-[#F7F4EE] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Header & Live Matched Inventory Pill (flex items-start justify-between gap-3 pb-4.)
- 28-Bar Live Distribution Histogram & Dual Machined Track (relative pt-6 pb-2; 28-bar flex/grid histogram h-[104px] items-end gap-[3px]; dual-thumb slider rail directly aligned beneath bars with 44px hit targets and ruler tick labels.)
- Synchronized Currency Input Pills & Quick Budget Presets (mt-4 grid grid-cols-[1fr_auto_1fr] items-center gap-2.5; preset row mt-3.5 grid grid-cols-3 gap-2 pt-3.5 border-t border-[#DDD5C7]/70.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing copy, full e-commerce product grid, sidebar, or page footer outside the centered price range card.
- Don't: Do NOT paint viewport-wide radial gradients, textured noise borders, or colored vignettes touching the edges of the #F7F4EE warm archival linen stage; keep the outer viewport perimeter strictly uniform solid #F7F4EE.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years or absolute calendar dates anywhere in UI copy or tooltips.
- Don't: Do NOT use real e-commerce brand names, marketplace trademarks, or patentable commercial hardware silhouettes.
- Don't: Do NOT load external audio files, CDN fonts, or external network requests; synthesize mechanical detent ticks purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow the min and max handles to cross each other or allow horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside TactilePriceRange.tsx or the exported Copy TSX snippet.

## Motion
- 28-bar histogram bracket highlight: 160ms crisp color and subtle luminance lift as bars cross into or out of the active [min, max] range.
- Machined dual-thumb drag & magnetic snap: fluid pointer-captured horizontal tracking with crisp snap-tick alignment, 120ms tactile press compression (scale 0.95) and soft terracotta focus halo.
- Quick preset spring glide: 280ms cubic-bezier(0.22, 1, 0.36, 1) synchronized transition of both thumbs, active track span, and histogram highlight when clicking Starter, Studio, or Flagship.
- Bucket hover tooltip: 130ms smooth horizontal glide and fade-in directly above the inspected bar.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, preset switches and bar highlights update instantaneously without spring overshoot.

## Imagery
100% pure code sculpted machined tactile handles, 28-bar interactive SVG/CSS histogram, recessed mechanical tick scale, and Lucide vector icons — zero raster images, external fonts, or remote URLs.

## Tone
Warm archival linen, machined industrial minimalism, tactile analog precision, and calm editorial clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-dual-thumb-price-range · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
