---
name: "Neo-Chinese Contemporary Tea House Salon"
rounded: "full"
colors:
  xuan_paper_ivory: "#F5F0E6"
  unbleached_silk: "#EAE2D3"
  sumi_ink_indigo: "#1A232E"
  cinnabar_seal_red: "#B33A2B"
  celadon_jade: "#4A6B5D"
  warm_kiln_ash: "#6E655A"
  paper_hairline: "#D5CCB9"
typography:
  editorial_serif_headings: { family: "Noto Serif", weights: [400, 500, 600, 700] }
  ui_navigation_and_prose: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  steeping_temperature_weight_and_timer: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Poetic gallery pacing with max-w-[1320px] container, 24px mobile / 52px desktop horizontal margins, generous 96px–124px vertical whitespace, and disciplined 1px Sumi/Paper rules."
radius: "Quiet architectural geometry: 2px razor edges on photography frames, seal stamps, and stoneware plinths; 6px subtle corners on interactive cards and drawers; 9999px pills only on filter chips and timer buttons."
---

# Neo-Chinese Contemporary Tea House Salon — Design System

## Overview
A Neo-Chinese contemporary tea house salon and wood-fired stoneware gallery website. Built on a Xuan-paper ivory ground with sumi ink-indigo typography, cinnabar-red seal accents, and celadon jade highlights, it features bespoke ceramic and tea photography, an interactive gongfu steeping calculator with live timer, a filterable stoneware gallery drawer, and private courtyard reservation.

- Audience: Specialty tea collectors, ceramic and craft lovers, architecture-minded locals, and guests booking serene private tea tastings.
- Tone: Poetic, restrained, scholarly, and warmly hospitable—honoring classical paper-and-ink rhythm with crisp modern clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Xuan-Paper Ivory** `#F5F0E6` — Primary warm rice-paper background canvas
- **Unbleached Silk** `#EAE2D3` — Elevated tasting panels, ceramic plinths, and invitation cards
- **Sumi Ink Indigo** `#1A232E` — Primary serif typography, fine structural rules, and dark footer ground
- **Cinnabar Seal Red** `#B33A2B` — Signature vermilion seal badge in hero, active infusion dot, and primary booking accent
- **Celadon Jade** `#4A6B5D` — Secondary mineral glaze accent in hero cultivar note, vessel pills, and timer ring
- **Warm Kiln Ash** `#6E655A` — Subtle ceramic telemetry, aroma notes, and captions
- **Paper Hairline** `#D5CCB9` — 1px grid lines separating editorial chapters

## Typography
- **Editorial serif headings** — Noto Serif (OFL), weights 400/500/600/700. Self-host the font files.
- **UI navigation and prose** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Steeping temperature, weight, and timer** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Poetic gallery pacing with max-w-[1320px] container, 24px mobile / 52px desktop horizontal margins, generous 96px–124px vertical whitespace, and disciplined 1px Sumi/Paper rules.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three unified Neo-Chinese editorial photographs downloaded locally to public/images/: hero.webp (16:9 amber oolong pouring from matte clay teapot into celadon cup with lattice pine shadow), vessels.webp (4:3 four wood-fired stoneware tea vessels on raw ivory linen), and courtyard.webp (4:3 modern timber-lattice tea alcove opening onto misty bamboo courtyard).

## Shapes
- Border radius: Quiet architectural geometry: 2px razor edges on photography frames, seal stamps, and stoneware plinths; 6px subtle corners on interactive cards and drawers; 9999px pills only on filter chips and timer buttons. (token: `full`)

## Components
- Minimal Ink-Rule Navigation (Sticky 76px bar in Xuan-Paper Ivory (#F5F0E6/94) with 1px bottom Paper Hairline (#D5CCB9).)
- Xuan-Paper Editorial Hero (Asymmetric 12-column editorial spread with deliberate negative space above the fold and the 16:9 tea-pour photograph anchoring the first viewport cleanly.)
- Interactive Gongfu Tea-Steeping Guide & Timer (12-column Unbleached Silk (#EAE2D3) workbench framed in 1px Paper Hairlines (7 cols cultivar telemetry & infusion strip / 5 cols live circular timer card).)
- Seasonal Tea Cellar Menu (Clean 2-column ledger table on Xuan-Paper Ivory separated by crisp 1px horizontal ink rules (single column on mobile).)
- Wood-Fired Stoneware Gallery (Top 12-column feature (7 cols vessels.webp at 4:3 / 5 cols gallery essay & filter bar) over a refined 3-column numbered stoneware catalogue grid.)
- Private Courtyard Pavilion Reservation (12-column editorial split (6 cols courtyard.webp at 4:3 with architectural specs / 6 cols interactive booking studio and live invitation card).)

## Do's and Don'ts
- Don't: Do not include any backend, database, external booking webhook, or server code; persist invitations and stoneware bookmarks strictly in localStorage.
- Don't: Do not load Google Fonts or hotlink stock photography from Unsplash, Pexels, or Pixabay; download the 3 bespoke .webp photographs locally into public/images/ and document them in ASSETS.md.
- Don't: Do not generate source maps or use root-relative paths (/images/...); always use relative paths (./images/hero.webp) and Vite base: './'.
- Don't: Do not place calendar dates or years anywhere on harvest labels, menus, or footers.
- Don't: Do not use cliché pagoda clipart, golden dragon motifs, pseudo-calligraphy novelty fonts, or any real Chinese tea house or domestic indie creator branding.
- Don't: Do not hide full sections with clip-path or opacity: 0 gated on IntersectionObserver; keep all content visible by default.
- Don't: Do not reference VibeFather in site copy other than the optional [CREDIT] footer link.

## Motion
- Gentle 400ms ink-settle fade transitions on scroll while keeping all blocks visible by default.
- Smooth SVG circular timer ring countdown (60fps requestAnimationFrame/interval) during active gongfu steeping sessions.
- Crisp 240ms slide-over drawer for stoneware vessel inspection and courtyard invitation confirmation.
- Respects prefers-reduced-motion across all transitions and timer indicators.

## Imagery
Three unified Neo-Chinese editorial photographs downloaded locally to public/images/: hero.webp (16:9 amber oolong pouring from matte clay teapot into celadon cup with lattice pine shadow), vessels.webp (4:3 four wood-fired stoneware tea vessels on raw ivory linen), and courtyard.webp (4:3 modern timber-lattice tea alcove opening onto misty bamboo courtyard).

## Tone
Poetic, restrained, scholarly, and warmly hospitable—honoring classical paper-and-ink rhythm with crisp modern clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/neo-chinese-contemporary-tea-house-salon · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
