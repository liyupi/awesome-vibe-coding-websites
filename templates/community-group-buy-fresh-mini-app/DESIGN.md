---
name: "Community Group Buy Fresh Mini App"
rounded: "full"
colors:
  warm_alabaster_canvas: "#F6F5F0"
  crisp_market_white: "#FFFFFF"
  orchard_green: "#1E6B45"
  orchard_leaf_tint: "#E6F3EC"
  sunlit_citrus: "#E8651A"
  citrus_zest_tint: "#FFF1E6"
  deep_soil_ink: "#1A241E"
  sage_stone_muted: "#58665D"
typography:
  expressive_humanist_headings_flash_banners_and_deal_titles: { family: "Bricolage Grotesque", weights: [500, 600, 700] }
  dense_scannable_produce_copy_filters_and_basket_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  wholesale_prices_flash_countdowns_pool_ratios_and_pickup_claim_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp, high-clarity mobile commerce density: 14px horizontal viewport gutter, 12px vertical card spacing, 14px internal produce card padding, >= 44px touch targets on all add/join buttons and tabs, and 136px bottom scroll clearance on browse screens so the floating cart bar never obscures the last item. On desktop (>= 641px), centered 2-column architectural stage (max-width 1120px, 48px gap) fitting cleanly within 1440x900."
radius: "22px on flash-sale hero banner and QR pickup pass, 16px on produce group-buy cards and basket panels, 9999px pill radius on category chips, neighbor counters, and floating basket bar, and 36px on the neutral desktop architectural mobile stage frame."
---

# Community Group Buy Fresh Mini App — Design System

## Overview
A vibrant, mobile-first neighborhood farm-fresh group-buy and pickup co-op mini-app for the fictional collective [BRAND]. Built in a warm humanist, tonal-expressive style using fresh orchard green and sunlit citrus accents on crisp white cards, it renders full-bleed edge to edge on mobile (<= 640px) and inside a sleek neutral architectural mobile showcase stage paired with live scenario controls on desktop (>= 641px).

- Audience: Local farm co-ops, neighborhood produce hubs, specialty grocers, and founders building community group-buying mobile apps.
- Tone: Warm, neighborly, fresh, energetic, and trustworthy — combining sunlit farmers-market vitality with crisp modern mobile commerce clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster Canvas** `#F6F5F0` — Primary warm neutral canvas behind crisp produce cards and desktop showcase backdrop
- **Crisp Market White** `#FFFFFF` — Elevated produce deal cards, pickup hub selector, basket rows, and QR verification pass
- **Orchard Green** `#1E6B45` — Primary farm-fresh accent for active tabs, wholesale-unlocked badges, free-delivery bar completion, and primary CTAs
- **Orchard Leaf Tint** `#E6F3EC` — Soft tonal expressive background for unlocked tier pills, pickup station chips, and active category highlights
- **Sunlit Citrus** `#E8651A` — Vibrant secondary citrus accent for live flash-sale timer bar, neighbors-needed urgency pills, and discount callouts
- **Citrus Zest Tint** `#FFF1E6` — Warm tonal container tint for flash-sale badges and in-progress neighbor pool tracks
- **Deep Soil Ink** `#1A241E` — High-contrast primary display and body text on white and alabaster cards (WCAG AAA)
- **Sage Stone Muted** `#58665D` — Secondary farm origin labels, unit weights, inactive tab icons, and metadata captions (WCAG AA)

## Typography
- **Expressive humanist headings, flash banners, and deal titles** — Bricolage Grotesque (OFL), weights 500/600/700. Self-host the font files.
- **Dense scannable produce copy, filters, and basket UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Wholesale prices, flash countdowns, pool ratios, and pickup claim codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp, high-clarity mobile commerce density: 14px horizontal viewport gutter, 12px vertical card spacing, 14px internal produce card padding, >= 44px touch targets on all add/join buttons and tabs, and 136px bottom scroll clearance on browse screens so the floating cart bar never obscures the last item. On desktop (>= 641px), centered 2-column architectural stage (max-width 1120px, 48px gap) fitting cleanly within 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn SVG and CSS produce & commerce art: bespoke minimalist flat-tonal SVG illustrations for every produce item (Honeycrisp apples, Valencia oranges, cherry tomato vine box, pasture eggs carton, organic baby bok choy, wildflower honey jar, sourdough boule, white peaches crate), overlapping neighbor initial avatar stacks, precision deterministic SVG 2D pickup QR matrix, and Orchard Green / Sunlit Citrus tonal ribbons. Zero external image requests.

## Shapes
- Border radius: 22px on flash-sale hero banner and QR pickup pass, 16px on produce group-buy cards and basket panels, 9999px pill radius on category chips, neighbor counters, and floating basket bar, and 36px on the neutral desktop architectural mobile stage frame. (token: `full`)

## Components
- Responsive Mini-App Shell & Desktop Architectural Stage (Full-bleed mobile shell <= 640px; centered max-w-[1120px] two-column architectural stage >= 641px fitting comfortably inside 1440x900.)
- Pickup Station Selector Bar & Live Flash-Sale Timer Banner (Sticky 54px white pickup station header followed by a rounded-[22px] sunlit citrus flash banner and horizontal scrollable/wrapped filter chips (zero outer overflow).)
- Group-Deal Produce Cards with Wholesale Tier Progress (Vertical stack of 16px-rounded crisp white produce cards with 72px tinted SVG produce artwork thumbnail on the left and pricing/progress/action cluster on the right.)
- Floating Basket Bar with Free-Delivery Threshold Meter & 4-Tab Nav (Floating rounded-full dark-soil or orchard-green pill cart bar anchored cleanly above a 4-column >= 44px touch-target white bottom navigation bar.)
- Almost-Full Pool Board & Live Neighbor Boost (Tonal Orchard/Citrus summary pill header above a clean vertical stack of social pool cards.)
- Free-Delivery Threshold Card & Quick Add Upsell (Rounded 16px tonal card at the top of the basket view.)

## Do's and Don'ts
- Don't: Do not include any backend code, API calls, external network requests, or CDN links for fonts, icons, or images.
- Don't: Do not display any calendar dates, months, days of the week, or years anywhere in flash deals, pickup windows, baskets, or QR tickets (use strictly relative phrasing such as 'Next morning · 08:00–11:00', 'Ends in 01:18:42', 'Harvested at Dawn').
- Don't: Do not use any real grocery, delivery, social commerce, messaging, or smartphone brand names or logos — keep all farms, hubs, and produce labels 100% fictional.
- Don't: Do not draw recognizable commercial smartphone hardware silhouettes such as screen notches, camera cutouts, carrier status bars, or physical side buttons around the desktop showcase stage — use a neutral architectural frame on desktop and edge-to-edge full viewport layout on mobile (<= 640px).
- Don't: Do not allow any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do not hide initial content with clip-path or opacity 0 waiting on IntersectionObserver triggers; keep everything visible immediately on load.
- Don't: Do not emit source maps in production (build.sourcemap must be false) and keep Vite base set to './'.
- Don't: Do not mention VibeFather (except an optional subtle [CREDIT] link) or any third-party template platform anywhere inside the app.

## Motion
- Smooth animated width fill and color transition (Sunlit Citrus -> Orchard Green) on both neighbor group-buy progress bars and the free co-op drop-off threshold meter (280ms cubic-bezier(0.22, 1, 0.36, 1)).
- Crisp spring pop (scale 0.96 -> 1.04 -> 1.0) on the floating basket count pill and wholesale-unlocked badge whenever a shopper joins a pool or adds a crate.
- Slide-up frosted/white bottom sheets for the neighborhood pickup station selector with smooth backdrop fade.
- Animated Orchard Green verification scan line across the deterministic SVG pickup QR matrix when simulating station pickup.
- Respect prefers-reduced-motion by replacing bounce and scan animations with immediate crisp state changes.

## Imagery
100% code-drawn SVG and CSS produce & commerce art: bespoke minimalist flat-tonal SVG illustrations for every produce item (Honeycrisp apples, Valencia oranges, cherry tomato vine box, pasture eggs carton, organic baby bok choy, wildflower honey jar, sourdough boule, white peaches crate), overlapping neighbor initial avatar stacks, precision deterministic SVG 2D pickup QR matrix, and Orchard Green / Sunlit Citrus tonal ribbons. Zero external image requests.

## Tone
Warm, neighborly, fresh, energetic, and trustworthy — combining sunlit farmers-market vitality with crisp modern mobile commerce clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/community-group-buy-fresh-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
