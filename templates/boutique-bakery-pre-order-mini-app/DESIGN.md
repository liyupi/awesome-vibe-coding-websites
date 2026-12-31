---
name: "Boutique Bakery Pre-Order Mini-App"
rounded: "full"
colors:
  warm_paper_canvas: "#F6F0E4"
  buttercream_surface: "#FDF9F1"
  roasted_crust_espresso: "#231710"
  kiln_terracotta: "#B84A27"
  caramelized_amber: "#C87D28"
  wild_thyme_sage: "#3B5E47"
  muted_rye_ink: "#5E4E42"
  linen_hairline: "#DFD2BC"
typography:
  editorial_display_headings_bakery_title: { family: "Fraunces", weights: [500, 600, 700] }
  ui_controls_descriptions_buttons_tags: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  oven_countdown_timer_hydration_fermentation_hours_prices_qr_order_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "True mobile-first adaptive shell: 16px outer mobile gutters with 12px card gaps and 88px bottom safe-area clearance above the fixed tab bar; tablet (>=768px) shifts to an 80px-to-220px left rail with 24px content padding; desktop (>=1200px) uses a 3-zone workspace (248px left navigation rail, fluid 2-column central catalog max 960px, and docked 340px right bag & pickup panel) with 24px vertical rhythm."
radius: "Soft tactile paper geometry: 16px on major editorial cards and hero frame, 12px on menu tiles and pickup window buttons, 10px on pastry box slots, and full-pill 999px on scarcity badges, filter chips, and tab indicators."
---

# Boutique Bakery Pre-Order Mini-App — Design System

## Overview
Build a tactile, warm-editorial mobile-first pre-order mini-app for [BRAND], an independent neighborhood bakery in [CITY_DISTRICT] led by head baker [HEAD_BAKER], specializing in [SPECIALTY]. Guests browse live daily oven batches with a ticking countdown timer and dynamically updating loaf scarcity counters, assemble custom mix-and-match pastry boxes (4, 6, or 12 pieces), reserve timed walk-up pickup windows at [STREET_ADDRESS], and receive a persistent localStorage-backed perforated QR pickup slip.

- Audience: Neighborhood regulars, morning coffee commuters, weekend brunch hosts, and specialty bread enthusiasts pre-ordering limited-batch sourdough loaves and flaky morning pastries before sell-out.
- Tone: Warm, tactile, unhurried editorial craft — grounded in flour-dusted specificity (hydration percentages, fermentation hours, stone-milled grains, oven pull times) with zero corporate jargon or generic delivery-app clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Paper Canvas** `#F6F0E4` — Primary viewport background with subtle 2% SVG tactile cotton-paper grain overlay
- **Buttercream Surface** `#FDF9F1` — Elevated cards, pastry tray slots, bottom sheet drawers, and perforated receipt paper
- **Roasted Crust Espresso** `#231710` — Primary headings, editorial ink, dark oven-ticker banner background, and QR matrix ink
- **Kiln Terracotta** `#B84A27` — Signature brick-oven action accent for primary CTAs, active nav indicator, countdown badge, and low-stock urgency pills
- **Caramelized Amber** `#C87D28` — Warm golden pastry accent for fermentation tags, box progress meter, and baker's choice highlights
- **Wild Thyme Sage** `#3B5E47` — Botanical confirmation accent for open pickup slots, oven-ready indicators, and dietary badges
- **Muted Rye Ink** `#5E4E42` — Secondary tasting notes, flour percentages, and metadata with >= 5.5:1 WCAG AA contrast on warm paper
- **Linen Hairline** `#DFD2BC` — Crisp 1px borders, dashed receipt perforations, and unoccupied box slot outlines

## Typography
- **Editorial display headings & bakery title** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **UI controls, descriptions, buttons & tags** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Oven countdown timer, hydration %, fermentation hours, prices & QR order codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: True mobile-first adaptive shell: 16px outer mobile gutters with 12px card gaps and 88px bottom safe-area clearance above the fixed tab bar; tablet (>=768px) shifts to an 80px-to-220px left rail with 24px content padding; desktop (>=1200px) uses a 3-zone workspace (248px left navigation rail, fluid 2-column central catalog max 960px, and docked 340px right bag & pickup panel) with 24px vertical rhythm.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three bespoke warm editorial bakery photographs shot in consistent sunlit morning window lighting over unbleached oatmeal linen, weathered walnut peels, and pale limestone counters — anchored prominently in the Today's Bake hero showcase, the Viennoiserie section feature card, and the Box Builder open-box preview header. Supplemented by crisp Lucide line icons and custom procedural SVG accents (stamped baker's wheat emblem, deck-oven temperature gauge, perforated receipt tear teeth, and deterministic SVG QR matrix).

## Shapes
- Border radius: Soft tactile paper geometry: 16px on major editorial cards and hero frame, 12px on menu tiles and pickup window buttons, 10px on pastry box slots, and full-pill 999px on scarcity badges, filter chips, and tab indicators. (token: `full`)

## Components
- Adaptive App Shell (Top Bar, Left Rail & Mobile Bottom Tab Bar) (Zero fake phone frame — full-bleed responsive viewport (`min-h-dvh bg-[#F6F0E4]`). Below 768px: sticky 60px top header + single-column fluid content + fixed bottom tab bar (`h-[68px]`, 4 equal columns, >= 48px touch targets, frosted warm buttercream backdrop `bg-[#FDF9F1]/95 backdrop-blur-md border-t border-[#DFD2BC]`). Between 768px and 1199px: persistent left rail (`212px`) + fluid 2-column main area + slide-over bag drawer. At >=1200px: 3-column app grid (`248px` left rail | `minmax(0, 1fr)` center workspace | `340px` sticky right bag panel).)
- Hero Oven-Drop Banner & Editorial Storefront Visual (Asymmetric 12-column editorial split on tablet/desktop (7-column 16:9 framed hero photograph with subtle warm inner border + 5-column espresso oven-drop telemetry & batch selector panel); vertically stacked tight card pair on mobile (<768px) so both the crisp sourdough photograph and ticking oven countdown sit cleanly above the fold on 390x844.)
- Category Tabs, Allergen & Fermentation Filter Bar (Sticky sub-header strip (`bg-[#F6F0E4]/95 backdrop-blur-sm`) below the hero with 44px minimum touch targets, zero horizontal page overflow (chip row uses internal horizontal scroll with subtle fade mask on mobile).)
- Live Daily Bake Menu Grid & Viennoiserie Editorial Feature (1-column generous editorial cards on mobile (<640px), 2-column balanced card grid on tablet and desktop (`grid-cols-1 sm:grid-cols-2 gap-4`), preceded by a horizontal editorial feature banner card highlighting `./images/laminated-viennoiserie-tray.webp` ('Laminated Morning Tray · 27 Layers of Cultured Butter · Mix & Match Any 4, 6, or 12') with direct link to `#/box`.)
- Box Size Tier Selector & Editorial Box Preview (2-column split on tablet/desktop (editorial open pastry box photo card on left, 3 clickable box-tier cards + live savings summary on right); compact stacked card on mobile.)
- Interactive Kraft Compartment Tray & Flavor Balance Bar (Warm tactile kraft-linen container (`bg-[#EFE5D2]` with dashed inner wax-paper border `#C8B598`) holding responsive square/landscape compartment tiles with crisp SVG pastry silhouettes, flavor titles, and one-tap `×` remove buttons.)

## Do's and Don'ts
- Don't: NEVER wrap the application inside a fake smartphone bezel, device frame mockup, notch, or simulated iOS/Android status bar — the viewport itself must be the full responsive mini-app.
- Don't: NEVER include hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or fixed calendar dates anywhere in the UI, receipts, order slips, or footer — use strictly relative service labels ('Today', 'Tomorrow', 'Daily 07:00–15:00', 'Batch #02').
- Don't: NEVER use real bakery chains, commercial chocolate/flour trademarks, celebrity pastry chefs, or competitor names anywhere in code, copy, or sample data.
- Don't: NEVER load Google Fonts, external CDN scripts, external image URLs at runtime, or third-party stock photos (no Unsplash, Pexels, or Pixabay) — download the 3 listed VibeFather WebP images locally into public/images/ and reference them with relative paths (./images/...).
- Don't: NEVER build a backend, mock external fetch calls, or require login/payment credentials — persist all cart, box, pickup slot, alert, and order slip state locally in localStorage.
- Don't: NEVER ship source maps in dist/ (set build.sourcemap: false) or leave unreferenced src/ files in dist/, and always keep Vite base: './' with hash routing (#/, #/box, #/pickup, #/pass).
- Don't: NEVER hide sections behind opacity: 0 or clip-path reveal traps that can stall headless screenshots — all content must render visible by default.
- Don't: NEVER leave empty initial states on Today's Bake, Box Builder, Pickup Bag, or Order Slip — pre-populate realistic daily inventory, starter box slots, starter bag items, and a seeded active QR pickup slip in src/content.ts.
- Don't: NEVER mention VibeFather anywhere inside the bakery UI except the optional subtle [CREDIT] footer attribution link when provided.

## Motion
- Tactile press detent on all primary buttons, pastry slots, and tab pills (scale 0.97 on active press with cubic-bezier(0.22, 1, 0.36, 1) 180ms spring return).
- Smooth tab indicator glide and subtle fade-lift (12px translateY, 220ms) when switching between Today's Bake, Box Builder, Pickup, and Order Slip views; content always visible by default with zero hidden clip-path masks.
- Live 1-second tabular countdown tick in the deck-oven banner with gentle terracotta ember pulse dot and micro-bounce on cart counter badge whenever a loaf or custom box is added.
- Slide-up tactile sheet transition for item tasting details on mobile (<768px) and right-anchored drawer on tablet/desktop.
- All transitions and ambient pulses honor @media (prefers-reduced-motion: reduce) by switching immediately to crisp instant state transitions.

## Imagery
Three bespoke warm editorial bakery photographs shot in consistent sunlit morning window lighting over unbleached oatmeal linen, weathered walnut peels, and pale limestone counters — anchored prominently in the Today's Bake hero showcase, the Viennoiserie section feature card, and the Box Builder open-box preview header. Supplemented by crisp Lucide line icons and custom procedural SVG accents (stamped baker's wheat emblem, deck-oven temperature gauge, perforated receipt tear teeth, and deterministic SVG QR matrix).

## Tone
Warm, tactile, unhurried editorial craft — grounded in flour-dusted specificity (hydration percentages, fermentation hours, stone-milled grains, oven pull times) with zero corporate jargon or generic delivery-app clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/boutique-bakery-pre-order-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
