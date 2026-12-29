---
name: "Swiss Typographic Scale Tester"
rounded: "none"
colors:
  swiss_alabaster_canvas: "#F5F4F0"
  drafting_paper_white: "#FDFCF9"
  muted_grid_well: "#ECEAE3"
  architectural_ink: "#141413"
  graphite_metadata: "#57554F"
  rule_hairline: "#D4D1C7"
  signal_vermilion: "#E03C28"
  vermilion_paper_wash: "#FCEAE7"
typography:
  card_title_modular_scale_labels_all_live_grotesque_specimens_display_h1_h2_body_caption: { family: "Inter", weights: [400, 500, 600, 700, 800] }
  vermilion_px_rem_badges_ratio_numbers_1_125_1_618_css_custom_properties_tsx_code: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE sharp-cornered Swiss typography hierarchy inspector card over generous #F5F4F0 alabaster whitespace. Desktop card width clamp(620px, 56vw, 760px) with strict 0-2px architectural border, 24px internal frame padding, split control header (Base Font Size 14px-20px slider + 4-button Modular Scale selector), 5 cleanly hairlined specimen rows with 168px left spec rail and fluid right specimen column, and crisp bottom Copy CSS Custom Properties action bar with >=44px button height. Mobile 390x844 spans calc(100vw - 24px) with stacked spec badges above each specimen line and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "Strict International Typographic Style 0px–2px crisp architectural corners across card shell (2px), ratio selector buttons (2px), vermilion px/rem badges (2px), range slider thumb (0px square block), Copy CSS button (2px), and corner chrome bar (2px)."
---

# Swiss Typographic Scale Tester — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure Swiss alabaster solid canvas (#F5F4F0) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE sharp-cornered (0–2px) Swiss typography hierarchy inspector card featuring an interactive Base Font Size slider ('14px'–'20px', default '16px') and a 4-option Modular Scale ratio selector ('1.125 Minor', '1.250 Major', '1.333 Fourth', '1.618 Golden', default '1.250 Major'), live stacked Display / H1 / H2 / Body / Caption specimens styled in high-contrast grotesque Swiss typography with signal-vermilion (#E03C28) tabular pixel/rem badges and calculated line-heights, plus a crisp 1-click 'Copy CSS' button exporting `:root` CSS Custom Properties (`--text-display` through `--text-caption`) with instant copied confirmation. Controls popover (Font Weight preset, Root Rem Base 16px/10px, Live Specimen Text toggle, Reset) and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Designers, design-systems engineers, and typography-obsessed frontend developers inspecting modular type ratios and generating CSS Custom Properties in React and Tailwind CSS.
- Tone: International Typographic Style discipline, austere hairline grids, sharp 0–2px architectural geometry, and signal-vermilion mathematical clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Swiss Alabaster Canvas** `#F5F4F0` — Default uniform 100dvh pure solid studio stage canvas
- **Drafting Paper White** `#FDFCF9` — Sharp-cornered Swiss inspector card shell and corner chrome bar
- **Muted Grid Well** `#ECEAE3` — Segmented modular scale selector tray and slider track recess
- **Architectural Ink** `#141413` — All specimen typography, card heading, active scale button, and Copy CSS CTA (>16:1 contrast)
- **Graphite Metadata** `#57554F` — Line-height metrics, ratio descriptions, and inactive scale buttons (>6.5:1 contrast)
- **Rule Hairline** `#D4D1C7` — 1px Swiss architectural grid borders and horizontal specimen dividers
- **Signal Vermilion** `#E03C28` — Signature Swiss px/rem badges, slider active fill/thumb, active step marker, and CTA hover accent
- **Vermilion Paper Wash** `#FCEAE7` — Soft architectural badge background tint behind high-contrast vermilion px/rem pills

## Typography
- **Card title, modular scale labels & all live grotesque specimens (Display/H1/H2/Body/Caption)** — Inter (OFL), weights 400/500/600/700/800. Self-host the font files.
- **Vermilion px/rem badges, ratio numbers (1.125-1.618), CSS Custom Properties & TSX code** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE sharp-cornered Swiss typography hierarchy inspector card over generous #F5F4F0 alabaster whitespace. Desktop card width clamp(620px, 56vw, 760px) with strict 0-2px architectural border, 24px internal frame padding, split control header (Base Font Size 14px-20px slider + 4-button Modular Scale selector), 5 cleanly hairlined specimen rows with 168px left spec rail and fluid right specimen column, and crisp bottom Copy CSS Custom Properties action bar with >=44px button height. Mobile 390x844 spans calc(100vw - 24px) with stacked spec badges above each specimen line and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code Swiss typographic grid, crisp hairline rules, live mathematical scale specimens, and Lucide vector icons — zero external images or CDN requests.

## Shapes
- Border radius: Strict International Typographic Style 0px–2px crisp architectural corners across card shell (2px), ratio selector buttons (2px), vermilion px/rem badges (2px), range slider thumb (0px square block), Copy CSS button (2px), and corner chrome bar (2px). (token: `none`)

## Components
- Swiss Alabaster Pure Studio Stage (min-h-[100dvh] w-full bg-[#F5F4F0] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Swiss Grid Header & Modular Ratio Control Strip (pb-5 border-b border-[#141413]/20 flex flex-col gap-4.)
- Stacked Display to Caption Live Specimen Matrix (divide-y divide-[#D4D1C7] w-full overflow-hidden.)
- One-Click Copy CSS Custom Properties Bar (pt-4 mt-2 border-t border-[#141413]/20 flex items-center justify-between gap-3 flex-wrap.)
- Corner Stage Chrome Bar, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, marketing hero copy, sidebar, or page footer outside the centered Swiss Typographic Scale Tester card.
- Don't: Do NOT paint viewport-wide grid lines, noise borders, or vignette gradients touching the perimeter of the #F5F4F0 Swiss alabaster canvas; keep the outer viewport strictly uniform solid #F5F4F0.
- Don't: Do NOT use soft pill or rounded-2xl SaaS styling on this Swiss component; enforce crisp 0px–2px architectural corners throughout.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or dates anywhere in specimen lines or metadata.
- Don't: Do NOT allow 1.618 Golden at 20px base font size to cause horizontal overflow or broken wrapping at 1440x900 desktop or 390x844 mobile (always clip/contain extreme display specimen widths cleanly while keeping mathematical px/rem badges exact).
- Don't: Do NOT load external fonts, images, or CDN scripts; self-host all fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT import demo chrome inside SwissTypeScaleCard.tsx or the exported Copy TSX snippet.

## Motion
- Live scale recalibration: scrubbing the 14px–20px Base Font Size slider updates every specimen size, line-height, and signal-vermilion px/rem readout smoothly with zero jitter.
- Ratio step transition: switching across 1.125 Minor, 1.250 Major, 1.333 Fourth, and 1.618 Golden animates specimen font-size over 180ms cubic-bezier(0.2, 0, 0, 1) with crisp architectural precision.
- Copy CSS confirmation: clicking Copy CSS flips sharply to a vermilion-accented 'Copied :root CSS' confirmation state for 2.2s.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, ratio transitions apply instantaneously with zero animation delay.

## Imagery
100% pure code Swiss typographic grid, crisp hairline rules, live mathematical scale specimens, and Lucide vector icons — zero external images or CDN requests.

## Tone
International Typographic Style discipline, austere hairline grids, sharp 0–2px architectural geometry, and signal-vermilion mathematical clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/swiss-typographic-scale-tester · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
