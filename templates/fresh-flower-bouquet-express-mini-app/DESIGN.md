---
name: "Fresh Flower Bouquet Express Mini-App"
rounded: "full"
colors:
  alabaster_linen: "#FAF6F0"
  warm_parchment: "#F3ECE2"
  chalk_porcelain: "#FFFDF9"
  petal_terracotta: "#B84A39"
  eucalyptus_sage: "#3F624D"
  antique_wax_gold: "#A67C3B"
  espresso_ink: "#221B17"
  warm_umber: "#5E534A"
  linen_hairline: "#DFD5C7"
typography:
  editorial_display_serif_handwritten_card_preview: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  sculptural_ui_interactive_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  stem_counts_express_windows_prices: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Editorial warm-paper mobile cadence on <=640px with 16px horizontal gutters, 14px vertical section rhythm, >=44px tap targets, and a 68px pinned linen bottom navigation bar. On desktop (>640px), centered two-column sunlit alabaster showcase (max-w-1160px, 48px gap) balancing the 396px x 812px framed mobile viewport beside a 420px scenario studio panel."
radius: "Soft sculptural geometry: 22px for the arched bouquet stage and bottom sheets, 16px for editorial stationery and stem cards, 9999px for preset pills and swatch circles, and 36px for the unbranded desktop viewport frame."
---

# Fresh Flower Bouquet Express Mini-App — Design System

## Overview
A mobile-first same-day artisan bouquet builder, handwritten gift-card studio, and chilled floral express delivery mini-program for [BRAND] in [ATELIER_DISTRICT]. On mobile viewports (<=640px) the interface renders edge-to-edge as a native mini-app with zero horizontal overflow; on desktop (>640px) it presents a warm alabaster architectural framed mobile viewport alongside an interactive quick-scenario showcase deck.

- Audience: Thoughtful gift-givers, design-conscious shoppers, and boutique floral atelier operators who want bespoke stem composition, tactile handwritten gift notes, transparent 2-hour express windows, and live chilled courier tracking.
- Tone: Sculptural, tactile, sunlit, poetic, and quietly luxurious—like a linen-bound botanical print atelier turned into a joyful pocket gifting ritual.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alabaster Linen** `#FAF6F0` — Primary warm-paper mobile canvas and sunlit editorial studio backdrop
- **Warm Parchment** `#F3ECE2` — Sculptural elevated cards, bouquet arch alcove, and desktop showcase deck
- **Chalk Porcelain** `#FFFDF9` — Crisp inner stationery card, checkout sheet surface, and stem counter rows
- **Petal Terracotta** `#B84A39` — Signature primary sculptural accent for focal roses, wax seals, active totals, and primary CTAs
- **Eucalyptus Sage** `#3F624D` — Secondary botanical accent for foliage sprigs, express courier pills, and freshness verification
- **Antique Wax Gold** `#A67C3B` — Delicate editorial brass accent for signature badges, serif dividers, and satin ribbon trim
- **Espresso Ink** `#221B17` — Deep high-contrast editorial serif headings, stem titles, and primary pricing
- **Warm Umber** `#5E534A` — Secondary scent notes, botanical metadata, and delivery subtitles
- **Linen Hairline** `#DFD5C7` — Fine 1px warm-paper card borders, stationery dividers, and architectural frame seams

## Typography
- **Editorial Display Serif & Handwritten Card Preview** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Sculptural UI & Interactive Controls** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Stem Counts, Express Windows & Prices** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Editorial warm-paper mobile cadence on <=640px with 16px horizontal gutters, 14px vertical section rhythm, >=44px tap targets, and a 68px pinned linen bottom navigation bar. On desktop (>640px), centered two-column sunlit alabaster showcase (max-w-1160px, 48px gap) balancing the 396px x 812px framed mobile viewport beside a 420px scenario studio panel.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn botanical visuals with zero external requests: a live multi-layered pure SVG custom bouquet visualizer (layered Garden Roses, ruffled Silk Peonies, spiral Amber Ranunculus, arching Silver Eucalyptus sprigs, Field Chamomile clusters, folded textured wrap cone, and tied satin bow), embossed dimensional SVG wax seal medallions, minimal warm-paper SVG courier route map, gentle HTML5 Canvas sunlit dapple backdrop, and Lucide vector iconography.

## Shapes
- Border radius: Soft sculptural geometry: 22px for the arched bouquet stage and bottom sheets, 16px for editorial stationery and stem cards, 9999px for preset pills and swatch circles, and 36px for the unbranded desktop viewport frame. (token: `full`)

## Components
- Dual-Mode Alabaster Shell & Desktop Scenario Showcase (CSS responsive switch at 640px (`sm:`). Mobile uses single full-bleed flex-col shell with scrollable main container and fixed bottom tab bar. Desktop uses centered `min-h-screen flex items-center justify-center px-8 py-6` two-column showcase (`gap-12`) keeping both framed mobile viewport and editorial showcase panel cleanly visible within 1440x900.)
- Editorial Atelier Top Bar & Bouquet Size Toggle (56px warm-paper sticky header (`bg-[#FAF6F0]/90 backdrop-blur-md`) with 1px #DFD5C7 bottom hairline and horizontal editorial preset pills underneath.)
- Compose Tab — Interactive Live SVG Bouquet & Wrap Visualizer (Full-width rounded-[22px] parchment arch viewport inside 16px side gutters, inline wrap & ribbon swatch selectors, and compact ivory stem cards with tabular mono quantities and prices.)
- Compose Tab — 2-Hour Delivery Window Picker & Express Checkout Sheet (2-column express delivery window grid (`min-h-[48px]`), docked bottom checkout bar with tabular totals, and modal bottom sheet strictly bounded inside the mobile viewport shell.)
- Gift Card Tab — Handwritten Stationery Preview & Wax Seal Studio (Centered tactile 5:3 stationery card with delicate paper shadow, quick-note pill row, clean warm-paper inputs, and horizontal wax-seal swatch selector.)
- Track Tab — Chilled Courier Route Map & Atelier Fulfillment Stepper (Full-width rounded SVG route map card, 2-pill cold-chain status strip, clean vertical editorial timeline stepper, and compact preference toggle rows.)

## Do's and Don'ts
- Don't: No backend, API calls, external network requests, stock photos, remote image URLs, or CDN font links; every botanical graphic and font must be 100% local and code-drawn.
- Don't: No calendar dates, month names, or years anywhere in the UI, delivery windows, gift cards, past bouquets archive, or footer.
- Don't: No real flower delivery chains, real luxury perfume/fashion houses, or recognizable commercial smartphone hardware silhouettes/notches on the desktop showcase frame.
- Don't: Never render a desktop phone bezel or side showcase panel on mobile viewports (<=640px); at 390x844 the interface must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on initial load; pre-populate a lush multi-stem signature bouquet, handwritten gift card preview, 2-hour delivery window, active chilled delivery tracker, and saved recipients immediately.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; content renders immediately and respects prefers-reduced-motion.
- Don't: No mention of VibeFather anywhere inside the mobile app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- 200ms cubic-bezier(0.22, 1, 0.36, 1) gentle botanical spring scale when adding or removing stems inside the live SVG bouquet composition
- 240ms damped slide-up bottom sheet with warm umber backdrop dim for Express Checkout and Add Recipient drawers
- Smooth wrap-paper fold tint cross-fade and satin ribbon bow color morph when switching paper or ribbon swatches
- Subtle 60fps HTML5 Canvas sunlit dust-mote & dapple shimmer inside the arched bouquet alcove, pausing cleanly under prefers-reduced-motion

## Imagery
100% crisp code-drawn botanical visuals with zero external requests: a live multi-layered pure SVG custom bouquet visualizer (layered Garden Roses, ruffled Silk Peonies, spiral Amber Ranunculus, arching Silver Eucalyptus sprigs, Field Chamomile clusters, folded textured wrap cone, and tied satin bow), embossed dimensional SVG wax seal medallions, minimal warm-paper SVG courier route map, gentle HTML5 Canvas sunlit dapple backdrop, and Lucide vector iconography.

## Tone
Sculptural, tactile, sunlit, poetic, and quietly luxurious—like a linen-bound botanical print atelier turned into a joyful pocket gifting ritual.

---
— Prompt by VibeFather · https://vibefather.ai/t/fresh-flower-bouquet-express-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
