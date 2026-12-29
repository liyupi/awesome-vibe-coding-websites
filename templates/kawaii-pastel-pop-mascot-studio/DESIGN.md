---
name: "Kawaii Pastel Pop Mascot Studio"
rounded: "full"
colors:
  creamy_milk_white: "#FFFDF9"
  soft_peach_cream: "#FFF4EA"
  strawberry_milk_pink: "#FF8FAB"
  buttercup_yellow: "#FFE066"
  mint_soda: "#80ED99"
  blueberry_sky_pastel: "#A2D2FF"
  cozy_espresso_ink: "#432818"
  warm_cocoa_prose: "#6B442E"
typography:
  bouncy_rounded_kawaii_display: { family: "Fredoka", weights: [500, 600, 700] }
  friendly_stationery_body_ui: { family: "Nunito", weights: [500, 600, 700, 800] }
  sticker_sku_stamp_coordinates: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Cozy, breathable storybook craft spacing inside a max-w-[1260px] container with generous 24px–32px rounded card padding, 2.5px espresso-brown outlines, 4px–5px offset pastel shadows, and joyful 72px–88px desktop vertical pacing (44px on 390px mobile)."
radius: "Generous kawaii pillow curves: 24px–28px rounded stationery sheets and shop cards, 16px mascot stamp tiles, and full 9999px chunky pill buttons and snack badges."
---

# Kawaii Pastel Pop Mascot Studio — Design System

## Overview
A joyful kawaii pastel cute-pop digital stationery and sticker craft studio website for [BRAND] at [SHOP_CORNER]. Grounded on creamy milk white (#FFFDF9) and soft peach cream (#FFF4EA) painted with strawberry milk pink (#FF8FAB), buttercup yellow (#FFE066), mint soda (#80ED99), blueberry sky pastel (#A2D2FF), and cozy 2.5px espresso-brown rounded borders and text (#432818) with offset hard pastel shadows, the studio pairs bouncy Fredoka display typography and friendly Nunito copy with 100% original bespoke inline SVG cloud/mochi/star/froglet/pudding mascot stickers (zero third-party character likeness), an interactive Hero Kawaii Sticker Blister-Pack Showcase with 3 stationery theme moods, a centerpiece Interactive Drag-and-Stamp Sticker Sheet Designer (stamp from 8 bespoke SVG mascots, drag placed stickers via pointer events, customize paper backing pattern, title, sticker scale & tilt, save to localStorage, and export a genuine offline 2x high-DPI PNG via HTML5 Canvas), four tactile stationery craft kit cards with an interactive Craft Basket counter, a Kawaii Pastel Pop design grammar section with copyable candy swatches, and a visible gesture-gated Web Audio xylophone pop sound toggle.

- Audience: Indie sticker shops, stationery and journal makers, playful consumer apps, character illustrators, and frontend makers crafting joyful pastel-pop interactive web toys.
- Tone: Joyful, cozy, bouncy, and lovingly hand-crafted—full of sweet stationery charm, crisp die-cut polish, and tactile playfulness with strictly zero calendar years or copyrighted character references.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Creamy Milk White** `#FFFDF9` — Primary cozy milk-paper stationery canvas and die-cut sticker outer border rim
- **Soft Peach Cream** `#FFF4EA` — Warm recessed sticker trays, stationery preview frames, and playful footer surface
- **Strawberry Milk Pink** `#FF8FAB` — Signature pastel pop primary CTA fill (paired with #432818 espresso ink for crisp WCAG AA+ legibility), rosy mascot cheeks, and offset card shadows
- **Buttercup Yellow** `#FFE066` — Sunny star mascot fill, active tool pills, featured pack ribbons, and cheerful offset badge shadows
- **Mint Soda** `#80ED99` — Fresh mint froglet accent, PNG export confirmation button (paired with #432818 espresso ink), and stationery checker tint
- **Blueberry Sky Pastel** `#A2D2FF` — Soft sky cloud accents, secondary sticker selection tags, and playful stationery ribbon borders
- **Cozy Espresso Ink** `#432818` — Signature 2.5px rounded storybook borders, hard offset drop shadows, headlines, and button text (WCAG AAA on #FFFDF9 and pastel fills)
- **Warm Cocoa Prose** `#6B442E` — Friendly body descriptions, craft kit specs, and studio notes (WCAG AA+ on #FFFDF9 and #FFF4EA)

## Typography
- **Bouncy Rounded Kawaii Display** — Fredoka (OFL), weights 500/600/700. Self-host the font files.
- **Friendly Stationery Body & UI** — Nunito (OFL), weights 500/600/700/800. Self-host the font files.
- **Sticker SKU & Stamp Coordinates** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Cozy, breathable storybook craft spacing inside a max-w-[1260px] container with generous 24px–32px rounded card padding, 2.5px espresso-brown outlines, 4px–5px offset pastel shadows, and joyful 72px–88px desktop vertical pacing (44px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted kawaii illustration artistry: 8 original die-cut bespoke SVG pastel mascots with thick milk-white borders and espresso linework, interactive hero sticker blister-pack showcase, drag-and-stamp stationery sheet designer with 4 SVG/Canvas paper patterns and real 2x PNG export, 4 stationery pack SVG previews, and 3 Kawaii grammar diagrams—zero external photos or copyrighted character art.

## Shapes
- Border radius: Generous kawaii pillow curves: 24px–28px rounded stationery sheets and shop cards, 16px mascot stamp tiles, and full 9999px chunky pill buttons and snack badges. (token: `full`)

## Components
- Pastel Ribbon Bar & Xylophone Audio Header (Sticky 76px joyful bar inside max-w-[1260px]; clean single-row mobile fit at 390px with mascot mark, brand, audio toggle, compact CTA, and menu button—zero horizontal overflow.)
- Hero Craft Counter Frontispiece & Interactive Blister-Pack Showcase (12-column joyful studio split (6 cols rounded copy & pills / 6 cols die-cut mascot blister-pack showcase) inside max-w-[1260px]; stacks cleanly on 390px mobile with balanced compact blister-pack sizing.)
- Interactive Drag-and-Stamp Sticker Sheet Designer & PNG Exporter (12-column interactive craft workbench (7 cols drag-and-stamp sticker sheet / 5 cols 8-mascot tray, inspector & PNG exporter) inside max-w-[1260px] comfortably fitting in one desktop viewport; stacks cleanly on 390px mobile with touch-action drag safety so page scrolling never locks.)
- Craft Shop Stationery Kits & Interactive Basket (4-column desktop / 2-column tablet / 1-column mobile chunky pastel card grid inside max-w-[1260px] with crisp offset shadows and aligned bottom buttons.)
- Kawaii Pastel Pop Design Grammar & Candy Swatches (3-column chunky study plaques over a 6-chip interactive HEX swatch strip inside max-w-[1260px]; wraps cleanly into 2x3 candy chips on 390px mobile.)
- Stationery Shop Colophon & Pastel Footer (3-column balanced cozy footer inside max-w-[1260px]; stacks cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: No calendar years (no 2022, 2023, 2024, 2025, 2026) anywhere in visible front-end copy, sheet titles, pack SKUs, or footer.
- Don't: No external font CDNs, external audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No recognizable real-world cute character franchises, Sanrio/Nintendo/anime silhouettes, or third-party mascots; every SVG mascot must be 100% original geometric kawaii art.
- Don't: No harsh pure black (#000000) outlines or muddy gray blurred shadows; keep cozy espresso-brown (#432818) 2.5px rounded borders and crisp offset pastel/espresso shadows authentic throughout.
- Don't: No low-contrast white text on light pastel yellow (#FFE066) or mint (#80ED99) buttons; always pair pastel buttons with high-contrast espresso-brown (#432818) ink for WCAG AA+/AAA readability.
- Don't: No template-meta eyebrow labels such as 'KAWAII SPECIMEN'; keep all visible text authentic to [BRAND]'s fictional craft shop.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must paint visibly on load and respect prefers-reduced-motion.
- Don't: No bare directory links (never href='./'); use #anchor links or ./index.html, configure Vite with base: './', set build.sourcemap: false, and ensure offline 2x Canvas PNG export works cleanly with zero tainted-canvas errors and zero horizontal overflow at 1440x900 and 390x844.

## Motion
- Playful spring-bounce micro-wiggle on die-cut SVG mascots when hovered or tapped (smooth instant state under prefers-reduced-motion).
- Tactile 2px press-down offset-shadow detent on every chunky espresso-bordered pill button and craft card.
- Smooth pointer-driven sticker stamping and freeform drag placement across the stationery sheet canvas with live tilt and scale controls.
- Cheerful pentatonic Web Audio xylophone pop notes on mascot taps, sticker stamps, drag drops, and PNG export completion, with zero opacity: 0 or clip-path IntersectionObserver reveal traps.

## Imagery
100% pure code-crafted kawaii illustration artistry: 8 original die-cut bespoke SVG pastel mascots with thick milk-white borders and espresso linework, interactive hero sticker blister-pack showcase, drag-and-stamp stationery sheet designer with 4 SVG/Canvas paper patterns and real 2x PNG export, 4 stationery pack SVG previews, and 3 Kawaii grammar diagrams—zero external photos or copyrighted character art.

## Tone
Joyful, cozy, bouncy, and lovingly hand-crafted—full of sweet stationery charm, crisp die-cut polish, and tactile playfulness with strictly zero calendar years or copyrighted character references.

---
— Prompt by VibeFather · https://vibefather.ai/t/kawaii-pastel-pop-mascot-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
