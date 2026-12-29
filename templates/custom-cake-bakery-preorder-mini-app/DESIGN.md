---
name: "Custom Cake Bakery Preorder Mini-App"
rounded: "full"
colors:
  whipped_alabaster: "#FAF6F0"
  chantilly_white: "#FFFFFF"
  blush_marzipan: "#F2E6DC"
  velvet_berry: "#9E3B4F"
  roasted_espresso: "#2C1D18"
  caramel_ganache: "#78584B"
  pistachio_matcha: "#5C7A52"
  satin_champagne: "#C99D5B"
  biscuit_hairline: "#E6D9CC"
typography:
  patisserie_headings_cake_names_plaque_script: { family: "Fraunces", weights: [500, 600, 700] }
  body_copy_flavor_tags_interactive_controls: { family: "DM Sans", weights: [400, 500, 600] }
  prices_inch_sizes_pickup_windows_order_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Soft, inviting mobile rhythm on <=640px with 16px horizontal padding, 14px vertical section gaps, >=44px tap targets on all flavor/frosting swatches and buttons, and a 68px sticky bottom tab bar. On desktop (>640px), centered two-column patisserie showcase (max-w-1160px, 48px gap) framing the 396px x 812px unbranded mobile viewport beside a 420px Quick Scenario Deck inside 1440x900."
radius: "Soft organic bakery geometry: 20px for the Cake Studio preview pedestal and bottom sheets, 14px for signature cake cards and add-on tiles, 9999px for frosting swatches and dietary chips, and 36px for the unbranded desktop viewport shell."
---

# Custom Cake Bakery Preorder Mini-App — Design System

## Overview
A mobile-first patisserie custom celebration cake builder and chilled store pickup mini-program for [BRAND] in [NEIGHBORHOOD]. On mobile viewports (<=640px) it runs edge-to-edge as a native mobile bakery app with zero horizontal overflow; on desktop (>640px) it presents a refined unbranded architectural mobile viewport paired with an interactive quick-scenario showcase panel.

- Audience: Celebration shoppers, gift buyers, and boutique patisserie owners who want a joyful visual cake customizer with instant size/flavor/plaque preview and frictionless chilled counter pickup scheduling.
- Tone: Warm humanist, artisan patisserie elegance, appetizing, tactile, and calm—evoking whipped meringue, linen bakery boxes, and thoughtful hand-piped craftsmanship.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Whipped Alabaster** `#FAF6F0` — Primary warm porcelain app canvas and bakery studio backdrop
- **Chantilly White** `#FFFFFF` — Elevated cake preview pedestal, selector cards, and slide-up sheets
- **Blush Marzipan** `#F2E6DC` — Soft secondary chip surface, frosting wells, and warm callout bands
- **Velvet Berry** `#9E3B4F` — Primary patisserie accent for active CTAs, selected rings, and berry compote accents
- **Roasted Espresso** `#2C1D18` — High-contrast primary display ink, plaque lettering, and body typography
- **Caramel Ganache** `#78584B` — Secondary tasting notes, serving counts, and subtle captions
- **Pistachio Matcha** `#5C7A52` — Chilled vault ready status, botanical garnish dots, and dietary badges
- **Satin Champagne** `#C99D5B` — Candle flame warmth, gold plaque borders, and ribbon gift accents
- **Biscuit Hairline** `#E6D9CC` — Delicate 1px borders, card dividers, and unbranded desktop viewport rim

## Typography
- **Patisserie Headings, Cake Names & Plaque Script** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Body Copy, Flavor Tags & Interactive Controls** — DM Sans (OFL), weights 400/500/600. Self-host the font files.
- **Prices, Inch Sizes, Pickup Windows & Order Codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Soft, inviting mobile rhythm on <=640px with 16px horizontal padding, 14px vertical section gaps, >=44px tap targets on all flavor/frosting swatches and buttons, and a 68px sticky bottom tab bar. On desktop (>640px), centered two-column patisserie showcase (max-w-1160px, 48px gap) framing the 396px x 812px unbranded mobile viewport beside a 420px Quick Scenario Deck inside 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn visuals with zero external image requests: bespoke multi-layer interactive SVG Celebration Cake Studio supporting Full Cake and Slice Cutaway modes with dynamic buttercream tints, piped border motifs, live curved plaque text, animated spiral candles, and berry/pistachio garnishes; miniature custom SVG cake illustrations for the signature menu; geometric bakery whisk-and-ribbon emblem SVG; deterministic SVG pickup QR matrix; and Lucide vector icons.

## Shapes
- Border radius: Soft organic bakery geometry: 20px for the Cake Studio preview pedestal and bottom sheets, 14px for signature cake cards and add-on tiles, 9999px for frosting swatches and dietary chips, and 36px for the unbranded desktop viewport shell. (token: `full`)

## Components
- Dual-Mode Responsive App Shell & Patisserie Scenario Showcase (CSS responsive breakpoint at 640px (`sm:`). Mobile uses edge-to-edge flex-col native shell; desktop uses centered `min-h-screen flex items-center justify-center px-8 py-6` two-column showcase (`gap-12`) cleanly framed inside 1440x900.)
- Patisserie Top Bar & Live Bag Counter (58px sticky alabaster header with subtle blur and 1px #E6D9CC bottom seam.)
- Build Cake Tab — Live Interactive SVG Cake Studio & Cutaway Preview (Full-width rounded 20px alabaster pedestal card with centered SVG artwork, floating top-right Full/Cutaway pill, and bottom compact mono spec strip.)
- Build Cake Tab — Size, Sponge, Frosting Swatches, Plaque & Candle Add-Ons (Clean 16px side gutters, 3-column size pills, scrollable horizontal flavor chips or compact 2-column grid, 6-swatch circular palette bar (>=44px tap rings), and docked summary bar.)
- Signature Tab — Boutique Cake Menu & Allergen Filters (Horizontal dietary filter bar above full-width patisserie cards with left 76x76px SVG cake thumbnail and right details + dual action pills.)
- Pickup & Orders Tabs — Chilled Window Picker, Checkout Sheet & QR Vault Pass (Clean 2-column pickup slot grid, structured box summary card, 3-step horizontal kitchen tracker, centered high-contrast QR ticket card, and 68px fixed warm-alabaster bottom tab bar.)

## Do's and Don'ts
- Don't: No backend, API calls, external network requests, external image URLs, stock photo hotlinks, or CDN font links; every visual and font must be 100% local and code-drawn.
- Don't: No calendar dates, month names, or years anywhere in the UI, pickup slots, order tickets, or footer.
- Don't: No real bakery chains, real chocolate/ingredient trademarks, or recognizable commercial smartphone hardware silhouettes/notches on the desktop showcase frame.
- Don't: Never show a desktop phone frame or outer showcase sidebar on mobile viewports (<=640px); at 390x844 the app must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on initial load; pre-populate the custom cake builder, signature menu, active box item, pickup windows, and one confirmed pickup order immediately.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; content must render immediately and respect prefers-reduced-motion.
- Don't: No mention of VibeFather anywhere inside the app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- 200ms cubic-bezier(0.22, 1, 0.36, 1) smooth scale and fill interpolation on the SVG celebration cake whenever size (4"/6"/8"), sponge flavor, frosting swatch, or piping style changes
- 240ms slide-up bottom sheet with warm espresso veil when opening Order Checkout, Box Summary, or Allergen Info
- Subtle organic candle flame flicker and gentle shimmer on gold plaque accents (disabled automatically under prefers-reduced-motion)
- Crisp 180ms pill crossfade toggling between Full Cake pedestal view and Layered Slice Cutaway view

## Imagery
100% crisp code-drawn visuals with zero external image requests: bespoke multi-layer interactive SVG Celebration Cake Studio supporting Full Cake and Slice Cutaway modes with dynamic buttercream tints, piped border motifs, live curved plaque text, animated spiral candles, and berry/pistachio garnishes; miniature custom SVG cake illustrations for the signature menu; geometric bakery whisk-and-ribbon emblem SVG; deterministic SVG pickup QR matrix; and Lucide vector icons.

## Tone
Warm humanist, artisan patisserie elegance, appetizing, tactile, and calm—evoking whipped meringue, linen bakery boxes, and thoughtful hand-piped craftsmanship.

---
— Prompt by VibeFather · https://vibefather.ai/t/custom-cake-bakery-preorder-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
