---
name: "Tactile Stepper Quantity Cart"
rounded: "full"
colors:
  warm_stone_paper: "#F4F2ED"
  alabaster_card_sheet: "#FCFBF8"
  recessed_clay_tray: "#EFECE4"
  pressed_paper_hairline: "#E1DBD0"
  espresso_charcoal_ink: "#1C1917"
  warm_umber_secondary: "#6B645A"
  kiln_terracotta_accent: "#B55D3C"
  botanical_sage_discount: "#2E6F52"
typography:
  product_item_title_editorial_checkout_total_accent: { family: "Newsreader", weights: [400, 500, 600] }
  size_finish_pills_promo_labels_summary_lines_cta_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  vertical_rolling_odometer_digits_craft20_code_chip_prices_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage displaying ONE compact tactile checkout cart card (width clamp(360px, 34vw, 456px), padding 22px–24px) centered over generous #F4F2ED warm stone paper whitespace. Clear 16px–18px vertical rhythm separates the bespoke vector object row, clickable size/finish pills, vertical rolling odometer stepper row, collapsible inline promo code pill, and animated subtotal/total checkout footer, with >=40px comfortable touch targets. Mobile 390x844 spans calc(100vw - 24px) cleanly with 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "24px warm alabaster outer card shell with 1px pressed-paper border and soft studio shadow; 16px recessed vector object badge frame; 12px expanded inline promo tray; 9999px size/finish pills, circular stepper buttons, odometer capsule, CRAFT20 active savings pill, primary CTA, and bottom-right corner chrome capsule."
---

# Tactile Stepper Quantity Cart — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm stone paper solid canvas (#F4F2ED) with zero permanent headers, navbars, storefront chrome, marketing hero copy, sidebars, or footers. Presents ONE tactile e-commerce mini item & checkout summary card featuring a bespoke custom-drawn vector studio object badge, clickable size/finish pills ('Small', 'Studio', 'Grand'), a smooth vertical rolling odometer quantity stepper ('− / 2 / +'), a collapsible inline promo code pill ('[PROMO_CODE]' applying '-20%' smoothly), live animated subtotal & total update, and physical gesture-gated Web Audio mechanical click acoustics. Audio mute, Controls popover (Pre-Apply CRAFT20 toggle, Reset Cart to Qty 2, Currency Format), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Direct-to-consumer craft brands, design-led e-commerce teams, and frontend engineers building tactile mini-cart and checkout summary widgets in React and Tailwind CSS.
- Tone: Warm stone-paper minimalism, physical craft tactility, calm editorial restraint, and mechanical precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Stone Paper** `#F4F2ED` — Uniform 100dvh pure solid studio stage canvas
- **Alabaster Card Sheet** `#FCFBF8` — Centered tactile checkout card shell and corner chrome capsule
- **Recessed Clay Tray** `#EFECE4` — Vector object badge tile, stepper pill track, and inactive size pills
- **Pressed Paper Hairline** `#E1DBD0` — 1px outer card border, divider rules, and promo input outline
- **Espresso Charcoal Ink** `#1C1917` — Product title, active size pill fill, odometer digits, and primary CTA (>15:1 contrast)
- **Warm Umber Secondary** `#6B645A` — Studio eyebrow, finish captions, subtotal labels, and promo prompt (>5.4:1 contrast)
- **Kiln Terracotta Accent** `#B55D3C` — Bespoke vector vessel glaze highlight, micro accent dot, and gentle validation note
- **Botanical Sage Discount** `#2E6F52` — Applied CRAFT20 promo pill text, −20% savings line, and order confirmation check

## Typography
- **Product item title & editorial checkout total accent** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Size/finish pills, promo labels, summary lines, CTA & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Vertical rolling odometer digits, CRAFT20 code chip, prices & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage displaying ONE compact tactile checkout cart card (width clamp(360px, 34vw, 456px), padding 22px–24px) centered over generous #F4F2ED warm stone paper whitespace. Clear 16px–18px vertical rhythm separates the bespoke vector object row, clickable size/finish pills, vertical rolling odometer stepper row, collapsible inline promo code pill, and animated subtotal/total checkout footer, with >=40px comfortable touch targets. Mobile 390x844 spans calc(100vw - 24px) cleanly with 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code bespoke inline SVG studio stoneware vessel object badge, crisp Lucide vector icons, and zero external images or CDN assets.

## Shapes
- Border radius: 24px warm alabaster outer card shell with 1px pressed-paper border and soft studio shadow; 16px recessed vector object badge frame; 12px expanded inline promo tray; 9999px size/finish pills, circular stepper buttons, odometer capsule, CRAFT20 active savings pill, primary CTA, and bottom-right corner chrome capsule. (token: `full`)

## Components
- Warm Stone Paper Pure Studio Stage (min-h-[100dvh] w-full bg-[#F4F2ED] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Bespoke Vector Object Header & Size/Finish Pill Selector (flex flex-col gap-4; header flex items-center gap-3.5; size pills grid grid-cols-3 gap-2.)
- Vertical Rolling Odometer Quantity Stepper & Collapsible Promo Pill (mt-4 pt-4 border-t border-[#E1DBD0] flex flex-col gap-3.5.)
- Live Animated Subtotal, Discount Breakdown & Confirm Footer (mt-4 pt-4 border-t border-[#E1DBD0] flex flex-col gap-2.5.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, e-commerce storefront header, marketing hero copy, sidebar, or page footer outside the centered quantity cart card.
- Don't: Do NOT paint viewport-wide radial gradients, textured noise edges, or dark vignettes touching the perimeter of the #F4F2ED warm stone paper stage; keep the outer viewport strictly uniform solid #F4F2ED.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute delivery dates anywhere in shipping or receipt copy.
- Don't: Do NOT draw recognizable commercial hardware or branded product silhouettes in the studio object badge; draw an original fluted stoneware carafe.
- Don't: Do NOT make external network requests, load external product photos or CDN fonts, or import external audio files; render the vector object in inline SVG, synthesize mechanical clicks via gesture-gated Web Audio API, and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow jumpy digit widths or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside QuantityCartCard.tsx or the exported Copy TSX snippet.

## Motion
- Vertical rolling odometer stepper: 260ms cubic-bezier(0.22, 1, 0.36, 1) per-digit vertical reel slide animating both quantity (− / 2 / +) and currency totals smoothly without width jump.
- Tactile mechanical press detents: 120ms physical scale(0.95) + 1px downward press feedback on stepper buttons and Small/Studio/Grand size pills paired with synthesized Web Audio mechanical clicks.
- Collapsible promo code tray: 240ms smooth height/opacity inline reveal expanding the CRAFT20 input and morphing cleanly into a botanical sage −20% badge on apply.
- Object badge proportion shift: 280ms smooth scale & glaze accent interpolation on the bespoke SVG studio vessel when changing sizes.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, odometer rolls and promo transitions update crisply without continuous motion.

## Imagery
100% pure code bespoke inline SVG studio stoneware vessel object badge, crisp Lucide vector icons, and zero external images or CDN assets.

## Tone
Warm stone-paper minimalism, physical craft tactility, calm editorial restraint, and mechanical precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-stepper-quantity-cart · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
