---
name: "Mobile Floating Cart Morph Bar"
rounded: "full"
colors:
  pure_gallery_white: "#FFFFFF"
  obsidian_lacquer_chassis: "#111113"
  smoked_graphite_well: "#191A1F"
  anodized_hairline_edge: "#2A2B32"
  warm_alabaster_ivory: "#F7F4EE"
  cashmere_stone_muted: "#9A958C"
  satin_champagne_brass: "#D4AF72"
  deep_espresso_cta_ink: "#15120D"
  atelier_emerald_seal: "#34D399"
typography:
  luxury_brand_atelier_wordmark_and_refined_sheet_subtitle_accents: { family: "Cormorant Garamond", weights: [500, 600] }
  cart_header_label_object_names_variant_descriptors_shipping_progress_text_and_express_checkout_cta: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  rolling_vertical_tabular_odometer_prices_line_subtotals_quantity_stepper_counters_and_copyable_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Optically centered zero-chrome pure-white studio stage (min-h-[100dvh] w-full flex flex-col items-center justify-center p-4 py-8 pb-20 sm:pb-8 overflow-x-hidden) with zero outer navbar, hero headline, storefront page, or visible footer. Expanded morphed order sheet measures w-[min(404px,calc(100vw-32px))] with 20px internal lacquer padding, 12px vertical rhythm across 3 sleek item cards, quick-add shelf, shipping meter, and anchored checkout dock; compact floating pill measures w-[min(348px,calc(100vw-32px))] and 64px tall with >=44px touch targets and strict 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop."
radius: "30px sculpted obsidian lacquer sheet (rounded-[30px]) morphing smoothly into a 9999px full-pill compact floating cart bar, 16px recessed item row cards and thumbnail vessels, full pill (9999px) +/- quantity steppers, count badge, quick-add pill, Express Checkout CTA, and bottom-right Controls/Code floating trigger, and 18px upward popovers."
---

# Mobile Floating Cart Morph Bar — Design System

## Overview
A pure zero-chrome standalone Mobile Floating Checkout Cart Bar component for [BRAND] ('[CART_LABEL]', currency '[CURRENCY_SYMBOL]', complimentary courier above [CURRENCY_SYMBOL][FREE_SHIP_THRESHOLD], primary CTA '[CHECKOUT_CTA]') centered cleanly on a pure white minimalist studio canvas (#FFFFFF). Fluidly morphs with spring layout choreography between a compact pill-shaped floating cart bar and an expandable itemized order summary sheet with live +/- quantity steppers, a rolling vertical digit odometer price counter, parabolic flying-badge micro-pop on item add, complimentary courier progress meter, and animated Express Checkout confirmation — paired with ONE compact collapsed floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Design engineers, luxury e-commerce interaction designers, and frontend developers building morphing mobile checkout docks, rolling price odometers, and tactile cart micro-interactions in React, TypeScript, and Tailwind CSS.
- Tone: Minimalist luxury atelier craft — sculpted matte obsidian lacquer against pure gallery white, satin champagne brass accents, editorial serif-and-mono contrast, tactile mechanical detents, and zero clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Gallery White** `#FFFFFF` — Pure uniform zero-chrome full-viewport minimalist studio canvas
- **Obsidian Lacquer Chassis** `#111113` — Signature sculpted dark luxury morphing cart bar and expanded summary sheet enclosure
- **Smoked Graphite Well** `#191A1F` — Recessed item rows, tactile +/- stepper tracks, and quick-add companion shelf inside the obsidian sheet
- **Anodized Hairline Edge** `#2A2B32` — 1px refined borders, item dividers, and stepper button outlines
- **Warm Alabaster Ivory** `#F7F4EE` — Primary item titles, atelier header wordmark, odometer numerals, and high-contrast ink
- **Cashmere Stone Muted** `#9A958C` — Variant captions ('180ml · Amber Glass'), courier summary sub-labels, and secondary controls
- **Satin Champagne Brass** `#D4AF72` — Signature Express Checkout CTA button, flying-badge micro-pop orb, progress meter fill, and active count accent
- **Deep Espresso CTA Ink** `#15120D` — High-contrast WCAG AAA text rendered directly over the Satin Champagne Brass button
- **Atelier Emerald Seal** `#34D399` — Complimentary courier unlocked state and confirmed Express Checkout receipt seal

## Typography
- **Luxury [BRAND] atelier wordmark and refined sheet subtitle accents** — Cormorant Garamond (OFL), weights 500/600. Self-host the font files.
- **Cart header label, object names, variant descriptors, shipping progress text, and Express Checkout CTA** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Rolling vertical tabular odometer prices, line subtotals, quantity stepper counters, and copyable TSX/CSS code viewer** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Optically centered zero-chrome pure-white studio stage (min-h-[100dvh] w-full flex flex-col items-center justify-center p-4 py-8 pb-20 sm:pb-8 overflow-x-hidden) with zero outer navbar, hero headline, storefront page, or visible footer. Expanded morphed order sheet measures w-[min(404px,calc(100vw-32px))] with 20px internal lacquer padding, 12px vertical rhythm across 3 sleek item cards, quick-add shelf, shipping meter, and anchored checkout dock; compact floating pill measures w-[min(348px,calc(100vw-32px))] and 64px tall with >=44px touch targets and strict 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn minimal luxury object thumbnails and vector UI craft with zero external image requests. Includes bespoke miniature SVG object silhouettes inside warm smoked-glass squares (minimal apothecary amber dropper bottle, brushed brass catchall dish, matte ceramic balm tin, woven linen travel pouch) plus crisp Lucide 1.75px stroke icons.

## Shapes
- Border radius: 30px sculpted obsidian lacquer sheet (rounded-[30px]) morphing smoothly into a 9999px full-pill compact floating cart bar, 16px recessed item row cards and thumbnail vessels, full pill (9999px) +/- quantity steppers, count badge, quick-add pill, Express Checkout CTA, and bottom-right Controls/Code floating trigger, and 18px upward popovers. (token: `full`)

## Components
- Zero-Chrome Pure White Studio Stage (min-h-[100dvh] w-full overflow-x-hidden bg-[#FFFFFF] flex flex-col items-center justify-center p-4 py-8 pb-20 sm:pb-8 relative.)
- Morphing Luxury Floating Cart Bar & Expandable Summary Sheet (w-[min(404px,calc(100vw-32px))] (expanded) <-> w-[min(348px,calc(100vw-32px))] (compact pill) bg-[#111113] border border-[#2A2B32] shadow-[0_32px_80px_-24px_rgba(17,17,19,0.34),0_8px_24px_-8px_rgba(17,17,19,0.18),inset_0_1px_0_rgba(255,255,255,0.08)] overflow-hidden transition-all.)
- Collapsed Bottom-Right Controls & Code Corner Pill (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome. Popovers constrain to min(344px, calc(100vw - 32px)) for Controls and min(440px, calc(100vw - 32px)) for Code, max-h-[72dvh] overflow-y-auto, strict 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero headline, marketing description, full e-commerce catalog grid, left/right sidebar, or visible page footer outside the standalone morphing cart component on the #FFFFFF canvas.
- Don't: Do NOT open the Controls or Code drawer by default on initial load; keep them collapsed inside the compact bottom-4 right-4 floating pill, and ALWAYS place the data-vf-stage-chrome attribute on that floating wrapper and its open popovers, keeping [CREDIT] ('Template by VibeFather') tucked strictly at the bottom of the Controls drawer.
- Don't: Do NOT draw a commercial smartphone bezel, hardware frame, notch, Dynamic Island, or mobile OS status bar around the component.
- Don't: Do NOT render calendar years (e.g. 2024, 2025, 2026, 2027), full calendar dates, or month/day delivery estimates anywhere in the interface — use only relative shipping labels like 'Complimentary Express Courier' or 'Express Dispatch'.
- Don't: Do NOT use any real luxury, retail, or payment brand names (no Apple Pay, Stripe, Shopify, Aesop, Hermes, Le Labo, Diptyque, Prada, Gucci, Byredo, etc.).
- Don't: Do NOT allow any subtotal, courier fee, shipping-threshold delta, or total math discrepancy — verify exact integer/cent arithmetic across every item line, courier fee, progress percentage, and odometer readout.
- Don't: Do NOT make external network requests, load CDN fonts or scripts, emit source maps in dist/, or leave any horizontal overflow at 390x844 mobile or 1440x900 desktop.

## Motion
- Toggling between Compact Floating Pill and Expanded Itemized Summary Sheet runs a silky 420ms spring layout morph (cubic-bezier(0.22, 1, 0.36, 1)) smoothly interpolating container width, max-height, border-radius (9999px <-> 30px), and staggered 40ms opacity/translateY reveals of the itemized object rows.
- Every price or subtotal change smoothly rolls only the affected tabular digits vertically inside the PriceOdometer reel (280ms cubic-bezier(0.16, 1, 0.3, 1)), rolling up on increases and down on decreases.
- Clicking any + stepper or the quick-add companion button spawns a gleaming Satin Champagne Brass (+1) flying badge that arcs along a smooth 440ms parabolic trajectory directly into the cart count badge, triggering a 240ms spring pop (scale 1.0 -> 1.38 -> 1.0) upon impact.
- Crossing the [CURRENCY_SYMBOL][FREE_SHIP_THRESHOLD] subtotal threshold smoothly animates the champagne courier progress bar to 100% and crossfades the badge into Atelier Emerald (#34D399) with a crisp check micro-pop.
- Pressing [CHECKOUT_CTA] runs a 900ms champagne authorizing shimmer sweep before morphing cleanly into an animated SVG checkmark confirmation state with an instant Reset Bag action.
- All morph transitions, odometer rolls, flying badges, and shimmer loops respect prefers-reduced-motion: reduce with clean immediate visual states.

## Imagery
100% pure code-drawn minimal luxury object thumbnails and vector UI craft with zero external image requests. Includes bespoke miniature SVG object silhouettes inside warm smoked-glass squares (minimal apothecary amber dropper bottle, brushed brass catchall dish, matte ceramic balm tin, woven linen travel pouch) plus crisp Lucide 1.75px stroke icons.

## Tone
Minimalist luxury atelier craft — sculpted matte obsidian lacquer against pure gallery white, satin champagne brass accents, editorial serif-and-mono contrast, tactile mechanical detents, and zero clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-floating-cart-morph-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
