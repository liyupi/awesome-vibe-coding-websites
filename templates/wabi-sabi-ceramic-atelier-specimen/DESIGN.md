---
name: "Wabi-Sabi Ceramic Atelier Specimen"
rounded: "full"
colors:
  washi_paper: "#F3EFE6"
  kiln_ash_charcoal: "#23201D"
  warm_stone_surface: "#EBE5D9"
  iron_glaze_rust: "#9A5B3E"
  moss_lichen: "#5C6B57"
  weathered_driftwood: "#615A52"
  raw_linen_border: "#D8D0C2"
  deep_tenmoku: "#181512"
typography:
  display: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  body: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  mono: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Generous Ma (poetic negative space) layout inside a 1360px container with intentional asymmetric column offsets, 1px #D8D0C2 hairline dividers, and unhurried 96px–128px vertical section breath on desktop (56px on 390px mobile)."
radius: "Quiet 3px subtle tactile corners on vessel cards, drawers, and buttons (rounded-sm), preserving calm handcrafted restraint without pill-heavy SaaS bloat."
---

# Wabi-Sabi Ceramic Atelier Specimen — Design System

## Overview
A tranquil, museum-grade Japanese Wabi-Sabi stoneware and tea-vessel atelier website for [BRAND] in [REGION]. Built on a raw unbleached washi paper ground (#F3EFE6) overlaid with subtle procedural SVG paper fiber grain, anchored by kiln ash charcoal (#23201D) typography, moss lichen (#5C6B57), and iron glaze rust (#9A5B3E). Combines asymmetric poetic negative space, cohesive studio stoneware photography, an interactive HTML5 Canvas firing-temperature and glaze chemistry explorer (Wood Ash, Pale Celadon, Felspathic Shino, Iron Tenmoku), a filterable seasonal tea-ceremony vessel catalog with a persistent warm-stone reservation drawer, a three-pillar craft philosophy study, and delicate gesture-gated Web Audio ceramic chimes with a top-bar mute toggle.

- Audience: Tea practitioners, collectors of handcrafted stoneware, interior architects, gallery curators, and designers seeking an authentic Wabi-Sabi digital craft system.
- Tone: Quiet, contemplative, precise, and unhurried—tactile clay origins, firing temperatures, and vessel gram weights with poetic restraint and zero commercial hype or calendar years.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Washi Paper** `#F3EFE6` — Primary raw unbleached page canvas background
- **Kiln Ash Charcoal** `#23201D` — Primary dark foreground, serif headings, and high-contrast body text
- **Warm Stone Surface** `#EBE5D9` — Elevated card surface, glaze control panel, and reservation drawer tray
- **Iron Glaze Rust** `#9A5B3E` — Primary kiln accent, active reservation CTA, temperature marker, and subtle focus highlight
- **Moss Lichen** `#5C6B57` — Secondary organic accent, available-firing indicator, and active glaze badge
- **Weathered Driftwood** `#615A52` — Muted secondary text, vessel gram weights, and kiln annotations (WCAG AA on #F3EFE6)
- **Raw Linen Border** `#D8D0C2` — Delicate 1px hairline dividers, card frames, and understated form strokes
- **Deep Tenmoku** `#181512` — Dark kiln chamber stage backdrop for the interactive glaze-firing vessel visualizer

## Typography
- **Display** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Body** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Mono** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Generous Ma (poetic negative space) layout inside a 1360px container with intentional asymmetric column offsets, 1px #D8D0C2 hairline dividers, and unhurried 96px–128px vertical section breath on desktop (56px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Cohesive gallery-grade studio ceramic photography shot in soft diffused north-window daylight on raw unbleached linen and matte travertine stone, paired with a dark-chamber procedural HTML5 Canvas ceramic glaze light-sheen study and subtle inline SVG washi paper fiber texture.

## Shapes
- Border radius: Quiet 3px subtle tactile corners on vessel cards, drawers, and buttons (rounded-sm), preserving calm handcrafted restraint without pill-heavy SaaS bloat. (token: `full`)

## Components
- Quiet Atelier Header (Full-width 72px sticky header with 1px #D8D0C2 bottom hairline rule; spacious left brand lockup, centered links, right sound + reservation tray actions. Collapses navigation links gracefully into a clean menu drawer on 390px mobile while keeping Chime and Tray controls visible.)
- Asymmetric Wabi-Sabi Hero (12-column asymmetric split with deliberate vertical offset (left text block gently lowered for breathing room, right photograph tall and commanding); stacks photograph cleanly below headline on 390px mobile with generous margins.)
- Interactive Firing-Temperature & Glaze Explorer (12-column asymmetric bench: 7-column dark #181512 interactive Canvas stage with temperature badge and light-angle hint on left, 5-column #EBE5D9 recipe & temperature control panel on right; stacks cleanly on 390px mobile with touch-friendly slider.)
- Seasonal Tea Ceremony Vessel Catalog (Quiet filter strip above a spacious 3-column × 2-row asymmetric gallery grid with generous 32px–40px gutters and 1px #D8D0C2 card frames on #EBE5D9/#F3EFE6; cleanly adapts to 1-column gallery flow on 390px mobile.)
- Philosophy of Ma, Clay & Four-Day Wood Firing (12-column editorial split (6 cols poetic pillars / 6 cols clay swatches & firing sequence) separated by generous horizontal space and delicate 1px #D8D0C2 hairline rules; stacks calmly on 390px mobile.)
- Tactile Reservation & Viewing Drawer (420px right slide-over drawer (100% width on 390px mobile) with soft translucent ash backdrop scrim, clear close button, and scrollable vessel list above sticky subtotal/request footer.)

## Do's and Don'ts
- Don't: No calendar years (no 2024, 2025, 2026) or copyright year strings anywhere on the site.
- Don't: No hotlinked remote images at runtime: download all six WebP files into public/images/, list them in ASSETS.md, and load them via relative ./images/... paths.
- Don't: No external font CDNs, third-party APIs, analytics scripts, or backend form submissions.
- Don't: No loud e-commerce sale badges, star ratings, countdown timers, neon gradients, or heavy drop shadows that break Wabi-Sabi stillness.
- Don't: No real Japanese kiln names, living ceramicists, or competitor mentions anywhere in code or copy.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure base: './' in vite.config.ts.
- Don't: Never hide elements behind opacity: 0 or clip-path waiting for scroll observers; all content must be visible on initial paint and respect prefers-reduced-motion.
- Don't: Never auto-play Web Audio before a user click or keypress; always provide an immediately accessible top-bar mute toggle.
- Don't: Zero console errors and zero horizontal overflow on both 1440x900 desktop and 390x844 mobile viewports.

## Motion
- Unhurried organic transitions (380ms–550ms cubic-bezier(0.22, 1, 0.36, 1)) evoking slow cooling ceramic and still water.
- Interactive HTML5 Canvas ceramic vessel visualizer responds gently to cursor light-angle tilt, smoothly interpolating glaze specular sheen, ash flecks, crackle network density, and iron-rust rim break as firing temperature shifts.
- Subtle scale-102 slow hover zoom on studio stoneware photographs inside clipped 3:4 museum frames without jarring bounces.
- All sections are visible by default on first paint (never gated on opacity: 0 or clip-path); honor prefers-reduced-motion globally.

## Imagery
Cohesive gallery-grade studio ceramic photography shot in soft diffused north-window daylight on raw unbleached linen and matte travertine stone, paired with a dark-chamber procedural HTML5 Canvas ceramic glaze light-sheen study and subtle inline SVG washi paper fiber texture.

## Tone
Quiet, contemplative, precise, and unhurried—tactile clay origins, firing temperatures, and vessel gram weights with poetic restraint and zero commercial hype or calendar years.

---
— Prompt by VibeFather · https://vibefather.ai/t/wabi-sabi-ceramic-atelier-specimen · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
