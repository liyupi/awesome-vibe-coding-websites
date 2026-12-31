---
name: "Craft Boba & Tea Customizer App"
rounded: "full"
colors:
  rice_paper_canvas: "#FBF5EA"
  toasted_linen: "#F3E7D3"
  card_cream: "#FFFDF8"
  roasted_espresso_ink: "#2A1A14"
  warm_cocoa_muted: "#6B5144"
  burnt_caramel_oolong: "#C96A2B"
  ceremonial_matcha: "#2F6F4E"
  taro_velvet: "#7E4FA8"
  honey_yuzu: "#E5A024"
  kraft_paper_hairline: "#DFCBB1"
typography:
  display_headings_drink_titles_and_cup_stage_price_callouts: { family: "Fraunces", weights: [600, 700, 800] }
  ui_controls_descriptions_navigation_tabs_and_cart_line_items: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_kcal_readouts_currency_prices_queue_ticket_numbers_and_ready_timers: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Compact tactile rhythm built on an 8px grid: 12px–16px card padding on mobile with 12px vertical gaps and >= 44px touch targets; 24px–32px spacious padding on desktop inside a max-w-[1380px] responsive app workspace with sticky split-column Cup Studio."
radius: "Generous craft-card corners: 24px for main studio stage and loyalty card, 16px for menu cards and option trays, 9999px pill buttons and selector chips, with crisp 1.5px Espresso Ink or Kraft Hairline borders and subtle tactile 2px–3px bottom press-detent shadows."
---

# Craft Boba & Tea Customizer App — Design System

## Overview
A boutique hand-crafted boba and fresh fruit tea ordering mini-app for [BRAND] in [CITY_DISTRICT], centered around an interactive procedural layered SVG cup studio that fills dynamically with selected tea base, milk style, toppings, ice level, and sweetness while computing real-time kcal, caffeine, and pricing alongside a house menu, pickup queue tracker, eight-stamp loyalty card, and persistent localStorage cart checkout.

- Audience: Neighborhood boba and specialty tea drinkers ordering quick mobile pickup, plus boutique beverage founders and product teams needing a tactile ordering PWA.
- Tone: Warm, handcrafted, playful yet disciplined — like a sunlit neighborhood tea counter with stamped kraft-paper menus and crisp tactile detents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Rice Paper Canvas** `#FBF5EA` — Primary page background with ultra-subtle procedural paper grain
- **Toasted Linen** `#F3E7D3` — Elevated option trays, cup stage backdrop, and tactile control pills
- **Card Cream** `#FFFDF8` — Active tactile cards, checkout sheet surface, and stamp card stock
- **Roasted Espresso Ink** `#2A1A14` — Primary display headings, body ink, tactile hard-shadow borders (>= 12:1 contrast)
- **Warm Cocoa Muted** `#6B5144` — Secondary descriptions, kcal labels, and metadata (>= 6:1 contrast on #FBF5EA)
- **Burnt Caramel Oolong** `#C96A2B` — Primary brand accent, Add-to-Bag CTA, active tab pill, and sweetness slider fill
- **Ceremonial Matcha** `#2F6F4E` — Strong secondary hero accent for open-store pulse, matcha badges, and stamp confirmation
- **Taro Velvet** `#7E4FA8` — Playful accent for topping highlights, loyalty milestones, and dietary tags
- **Honey Yuzu** `#E5A024` — Warm golden highlight for honey boba pearls, star ratings, and reward badges
- **Kraft Paper Hairline** `#DFCBB1` — Card borders, perforated ticket dividers, and inactive option chip outlines

## Typography
- **Display headings, drink titles, and cup stage price callouts** — Fraunces (OFL), weights 600/700/800. Self-host the font files.
- **UI controls, descriptions, navigation tabs, and cart line items** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular kcal readouts, currency prices, queue ticket numbers, and ready timers** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Compact tactile rhythm built on an 8px grid: 12px–16px card padding on mobile with 12px vertical gaps and >= 44px touch targets; 24px–32px spacious padding on desktop inside a max-w-[1380px] responsive app workspace with sticky split-column Cup Studio.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn procedural SVG artwork and icons — zero external photos or stock images. The centerpiece is a richly detailed layered SVG boba cup with glass highlights, coaster shadows, custom thermal sticker label, dynamic liquid gradients, tiger-stripe sugar drips, floating citrus wheels, animated ice cubes, steam wisps for hot mode, glossy boba pearls, taro waves, tea jelly cubes, and whipped cheese-foam cap. Menu cards reuse a compact miniature mode of the same procedural SVG cup renderer.

## Shapes
- Border radius: Generous craft-card corners: 24px for main studio stage and loyalty card, 16px for menu cards and option trays, 9999px pill buttons and selector chips, with crisp 1.5px Espresso Ink or Kraft Hairline borders and subtle tactile 2px–3px bottom press-detent shadows. (token: `full`)

## Components
- True Responsive App Shell (Mobile Bottom Tabs + Tablet/Desktop Left Rail + Top Bar) (Full-viewport CSS Grid / Flex workspace on Rice Paper Canvas (#FBF5EA) with subtle SVG noise texture. Desktop splits into fixed left rail + fluid scrollable main workspace + slide-over Order Bag drawer. Mobile stacks sticky top bar + scrollable content with bottom padding clearing the fixed bottom tab bar + slide-up Cart & Store Picker bottom sheets.)
- Signature Barista Quick-Presets Strip (Horizontally scrollable snap row on mobile with 10px gap; clean 3-column or 6-pill compact shelf on desktop above the two-column Cup Studio. Active preset displays Burnt Caramel Oolong (#C96A2B) border, Card Cream fill, and a miniature color-layer swatch dot.)
- Interactive Live Layered Cup SVG Stage & Telemetry Strip (Card Cream / Toasted Linen framed stage with 24px radius, 2px Espresso Ink border, and subtle 4px offset craft drop shadow. Live telemetry bar uses a 3-metric grid (Price, Energy kcal, Caffeine) above the full-width primary Add-to-Bag button.)
- Tactile Multi-Layer Customizer Panel (Vertical stack of Toasted Linen (#F3E7D3) and Card Cream (#FFFDF8) rounded-2xl panels with 16px internal padding and 16px gap. Option chips use 2-column or 3-column responsive grids with clear active Burnt Caramel / Matcha borders and check badges.)
- Persistent Order Bag & Simulated Pickup Checkout Drawer (Right-hand 420px slide-over drawer on desktop/tablet and 88vh rounded-top bottom sheet with drag handle on mobile, backed by a warm espresso translucent scrim.)
- Menu Filter Bar & Live Search (Sticky horizontal filter strip inside the main content area with clean pill wrap on desktop and horizontal touch scroll on mobile.)

## Do's and Don'ts
- Don't: NEVER wrap the application in a fake phone bezel, iPhone notch mockup, simulated battery/clock status bar, or narrow centered mobile frame on desktop — the browser viewport itself IS the responsive app with mobile bottom tabs (< 768px) and tablet/desktop left rail + split workspace (>= 768px).
- Don't: NEVER include hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or calendar dates anywhere in the UI, order receipts, stamp cards, or footer; use only relative time labels like 'Just now', '4 min ago', or 'Earlier today'.
- Don't: NEVER use any real-world bubble tea chain names, trademarked drink names, real street addresses, or third-party logos.
- Don't: NEVER load Google Fonts from fonts.googleapis.com or any external CDN scripts, stylesheets, audio files, or remote stock images (no Unsplash, Pexels, or Pixabay).
- Don't: NEVER ship backend code, external API calls, or production source maps (build.sourcemap must be false, base must be './').
- Don't: NEVER hide sections permanently behind zero-opacity or clip-path scroll observers — every tab and section must be visible immediately on load and work cleanly with prefers-reduced-motion.
- Don't: NEVER mention VibeFather anywhere inside the app UI other than the optional [CREDIT] footer slot.
- Don't: NEVER leave the Cup Lab, Cart, Queue, or Stamp Card empty on first load — seed realistic fictional defaults in src/content.ts and persist user edits via localStorage in src/storage.ts.

## Motion
- Spring-damped tactile press detents (translateY(2px) with shadow collapse on active click) on option chips, preset cards, and CTA buttons.
- Continuous gentle sinusoidal meniscus wave along the top of the liquid layer inside the procedural SVG cup plus subtle buoyancy drift on translucent floating ice cubes.
- Triggered physics-inspired Shake Cup animation (damped lateral tilt + liquid slosh + pearl bounce) and settling transition whenever toppings or tea bases change.
- Animated ink-stamp seal drop on the 8-stamp loyalty card when placing an order or redeeming a reward, with full prefers-reduced-motion fallback to crisp instant states.

## Imagery
100% code-drawn procedural SVG artwork and icons — zero external photos or stock images. The centerpiece is a richly detailed layered SVG boba cup with glass highlights, coaster shadows, custom thermal sticker label, dynamic liquid gradients, tiger-stripe sugar drips, floating citrus wheels, animated ice cubes, steam wisps for hot mode, glossy boba pearls, taro waves, tea jelly cubes, and whipped cheese-foam cap. Menu cards reuse a compact miniature mode of the same procedural SVG cup renderer.

## Tone
Warm, handcrafted, playful yet disciplined — like a sunlit neighborhood tea counter with stamped kraft-paper menus and crisp tactile detents.

---
— Prompt by VibeFather · https://vibefather.ai/t/craft-boba-tea-customizer-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
