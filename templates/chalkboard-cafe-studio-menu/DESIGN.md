---
name: "Chalkboard Cafe & Studio Menu"
rounded: "full"
colors:
  chalkboard_slate: "#1B211E"
  deep_slate_well: "#141917"
  dusty_chalk_white: "#F4F2EA"
  soft_slate_dust: "#B8C0BA"
  butter_pastel_chalk: "#FDE68A"
  coral_pastel_chalk: "#FCA5A5"
  sky_pastel_chalk: "#93C5FD"
  warm_oak_ledge: "#6B4C35"
typography:
  sketched_chalkboard_display: { family: "Fredericka the Great", weights: [400] }
  hand_lettered_menu_accents_callouts: { family: "Kalam", weights: [400, 700] }
  clean_cafe_descriptions_notes: { family: "Nunito", weights: [400, 600, 700] }
  prices_ratios_grind_weights: { family: "Space Mono", weights: [400, 700] }
spacing: "Hand-balanced café menu layout inside max-w-[1320px] separated by bespoke inline SVG chalk botanical garlands and dashed chalk rules, with 22px–28px board padding and 64px–84px desktop section rhythm (44px on 390px mobile)."
radius: "Organic hand-cut cafe framing: 14px–18px softly beveled oak-trimmed chalkboard plaques, sketchy hand-drawn pill tabs, and rounded physical chalk-stick buttons."
---

# Chalkboard Cafe & Studio Menu — Design System

## Overview
A tactile matte slate blackboard artisan bakery and espresso house website for [BRAND] in [CAFE_NEIGHBORHOOD]. Crafted on deep chalkboard slate (#1B211E) textured with procedural chalk dust and framed with warm oak ledges (#6B4C35), it combines dusty chalk white (#F4F2EA), butter pastel chalk (#FDE68A), coral chalk (#FCA5A5), and sky chalk (#93C5FD), hand-drawn SVG chalk botanical dividers and coffee illustrations, a filterable interactive daily pastry and pour-over menu board with live café order slip, a single-origin brew bar guide, and an interactive mini chalk-doodle canvas corner where visitors draw with white, yellow, pink, and sky chalk sticks and export their drawing as PNG.

- Audience: Independent coffee roasters, neighborhood bakeries, artisan cafes, pop-up studio kitchens, and designers seeking a joyful, tactile hand-drawn chalkboard web experience.
- Tone: Warm, neighborly, tactile, and handmade—specific pastry fillings, single-origin tasting notes, brew ratios, and inviting café charm with zero corporate filler and zero calendar years.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Chalkboard Slate** `#1B211E` — Primary tactile matte green-charcoal blackboard canvas softly dusted with procedural chalk grain
- **Deep Slate Well** `#141917` — Recessed menu panels, interactive chalk-doodle board surface, and closing cafe footer
- **Dusty Chalk White** `#F4F2EA` — Primary hand-lettered headings, menu items, chalk borders, and white drawing stick (WCAG AAA on #1B211E)
- **Soft Slate Dust** `#B8C0BA` — Readable ingredient tasting notes, brew timings, and subtle chalk divider strokes (WCAG AA on #1B211E)
- **Butter Pastel Chalk** `#FDE68A` — Morning viennoiserie badges, highlighted chalkboard prices, daily specials, and yellow chalk stick
- **Coral Pastel Chalk** `#FCA5A5` — Seasonal fruit tarts, house signature espresso tags, botanical berries, and pink chalk stick
- **Sky Pastel Chalk** `#93C5FD` — Single-origin pour-over & iced coffee badges, origin notes, and sky-blue chalk stick
- **Warm Oak Ledge** `#6B4C35` — Wooden cafe chalkboard trim, A-frame plaque bezel, and physical chalk-tray shelf beneath the canvas

## Typography
- **Sketched Chalkboard Display** — Fredericka the Great (OFL), weights 400. Self-host the font files.
- **Hand-Lettered Menu Accents & Callouts** — Kalam (OFL), weights 400/700. Self-host the font files.
- **Clean Cafe Descriptions & Notes** — Nunito (OFL), weights 400/600/700. Self-host the font files.
- **Prices, Ratios & Grind Weights** — Space Mono (OFL), weights 400/700. Self-host the font files.

## Layout
- Spacing system: Hand-balanced café menu layout inside max-w-[1320px] separated by bespoke inline SVG chalk botanical garlands and dashed chalk rules, with 22px–28px board padding and 64px–84px desktop section rhythm (44px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-crafted chalkboard artwork: procedural matte slate dust surface texture, hand-drawn inline SVG chalk botanical dividers (rosemary sprigs, coffee cherries, wheat stalks), chalk line-art pour-over carafe and croissant illustrations, and a live interactive HTML5 Canvas dry-chalk doodle wall with PNG export—zero external images or paid raster generation.

## Shapes
- Border radius: Organic hand-cut cafe framing: 14px–18px softly beveled oak-trimmed chalkboard plaques, sketchy hand-drawn pill tabs, and rounded physical chalk-stick buttons. (token: `full`)

## Components
- Chalk-Lettered Cafe Header (Sticky 74px matte-slate navigation bar inside max-w-[1320px]; collapses gracefully into a slate mobile drawer at 390px while keeping brand and Tray count immediately visible with zero horizontal overflow.)
- Hero Cafe Blackboard & Daily Special Plaque (12-column cozy cafe split (7 cols expressive chalk typography / 5 cols oak-trimmed interactive chalk special plaque) inside max-w-[1320px]; stacks cleanly at 390px mobile with full-width framed plaque.)
- Interactive Daily Pastry & Pour-Over Menu Board (12-column chalkboard workbench (8 cols filterable two-column menu board / 4 cols oak-pinned Chalk Café Order Slip) inside max-w-[1320px]; stacks cleanly to single-column menu above compact order slip on 390px mobile.)
- Single-Origin Brew Bar & Pastel Chalk Tasting Guide (3-column balanced brew cards (24px gutters) above a wrap-friendly pastel chalk chip row inside max-w-[1320px]; stacks cleanly on 390px mobile.)
- Interactive Mini Chalk-Doodle Canvas Corner (12-column interactive studio corner (4 cols invitation & chalk hex guide / 8 cols oak-framed Canvas chalk wall with tactile bottom chalk tray) inside max-w-[1320px]; stacks smoothly on 390px mobile with touch-action: none canvas drawing and zero page scroll interference.)
- Oak-Ledge Cafe Colophon & Blackboard Footer (3-column balanced blackboard footer inside max-w-[1320px]; collapses gracefully on 390px mobile.)

## Do's and Don'ts
- Don't: No calendar years (no 2024, 2025, 2026) or copyright dates anywhere on the front end.
- Don't: No external font CDNs, third-party APIs, stock photo hotlinks, or paid raster image generation.
- Don't: No real coffee roasters, cafe chains, bakery brands, or competitor names anywhere in code or copy.
- Don't: No pure-black #000000 cyber-neon styling or hard-to-read script body text; preserve tactile matte chalkboard slate (#1B211E) with crisp Nunito descriptions in #F4F2EA and #B8C0BA.
- Don't: Ensure the interactive chalk canvas sets touch-action: none and never breaks mobile page scrolling outside the canvas frame.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; all sections must render visible on initial paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all cafe menu items, brew guides, daily specials, and starter doodle presets in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Gentle chalk-dust hover glow and slight hand-drawn tilt (-1deg to +1deg) on café special badges and chalk-stick selectors.
- Smooth live dry-chalk particle rendering at 60fps on the interactive doodle canvas across mouse and touch pointer input.
- Crisp category filter transitions on the daily chalkboard menu and tactile item bounce when pinning drinks or pastries onto the Café Order Slip.
- All sections render visible on initial paint (never gated on opacity: 0 or clip-path reveal traps), and prefers-reduced-motion removes steam-curl loops and hover tilts while keeping every menu filter and chalk brush responsive.

## Imagery
100% bespoke code-crafted chalkboard artwork: procedural matte slate dust surface texture, hand-drawn inline SVG chalk botanical dividers (rosemary sprigs, coffee cherries, wheat stalks), chalk line-art pour-over carafe and croissant illustrations, and a live interactive HTML5 Canvas dry-chalk doodle wall with PNG export—zero external images or paid raster generation.

## Tone
Warm, neighborly, tactile, and handmade—specific pastry fillings, single-origin tasting notes, brew ratios, and inviting café charm with zero corporate filler and zero calendar years.

---
— Prompt by VibeFather · https://vibefather.ai/t/chalkboard-cafe-studio-menu · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
