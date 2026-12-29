---
name: "New Year Commerce Gift Bundle Store"
rounded: "full"
colors:
  warm_parchment: "#F6EFE4"
  alabaster_linen: "#FBF8F2"
  lacquer_espresso: "#1C1512"
  ceremonial_vermilion: "#B83227"
  champagne_gold: "#B98B3E"
  warm_umber_ink: "#574B43"
  botanical_sage: "#3A5442"
  stone_rule: "#DFD3C0"
typography:
  display_headings_and_editorial_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_controls_product_cards_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_digits_sku_codes_prices_and_receipt_ledger: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max container width 1280px with 24px mobile / 40px desktop side gutters, 72px-96px vertical rhythm between editorial sections, 24px card internal padding, and crisp 1px horizontal stone rules dividing major bands."
radius: "Refined editorial geometry: 4px on keepsake box trays, product frames, and buttons; 8px on summary cards and receipt paper; 999px only for compact tier badges and silk ribbon swatches."
---

# New Year Commerce Gift Bundle Store — Design System

## Overview
Build a luxury New Year curated gift-box and seasonal bundle e-commerce flagship for [BRAND], showcasing [COLLECTION_NAME] crafted in [CITY]. Combine warm parchment editorial craft with an interactive visual 5-slot Build-Your-Gift-Box configurator, a live tiered savings progress meter ([TIER_ONE_RULE] and [TIER_TWO_RULE]), a dynamic rolling courier countdown banner computed strictly from the visitor's live clock (zero hardcoded calendar years or fixed calendar dates), curated ready-to-ship bundle cards, an espresso-toned atelier provenance band, and a localStorage-persisted slide-out cart drawer with promo code tester, silk gift-wrap toggle, and instant order receipt preview. Centralize all copy, catalog SKUs, bundle presets, discount thresholds, promo codes, reviews, and FAQ answers in one clean src/content.ts file.

- Audience: Discerning seasonal gift buyers, hospitality hosts, and boutique corporate gifting leads looking for tactile, presentation-ready keepsake gift boxes.
- Tone: Warm, tactile, ceremonial luxury editorial — crisp specific provenance details, sensory notes, and restrained confidence without loud discount hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Parchment** `#F6EFE4` — Primary editorial page canvas and warm paper ground
- **Alabaster Linen** `#FBF8F2` — Raised product cards, gift-box tray cells, FAQ rows, and slide-out cart drawer surface
- **Lacquer Espresso** `#1C1512` — Primary headings, display numerals, high-contrast buttons, and dark atelier provenance band
- **Ceremonial Vermilion** `#B83227` — Signature New Year ribbon accent, primary action buttons, active slot border, wax seal emblem, and editorial announcement bar
- **Champagne Gold** `#B98B3E` — Hairline keepsake box dividers, tier milestone markers, brass detail badges, and foil accents
- **Warm Umber Ink** `#574B43` — Body copy, sensory tasting notes, metadata labels, and secondary captions with WCAG AA contrast
- **Botanical Sage** `#3A5442` — Unlocked savings confirmation pills, promo applied state, and small-batch dispatch badges
- **Stone Rule** `#DFD3C0` — Crisp 1px structural borders, ledger dividers, and subtle card framing

## Typography
- **Display headings and editorial titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **UI controls, product cards, and body copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Countdown digits, SKU codes, prices, and receipt ledger** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max container width 1280px with 24px mobile / 40px desktop side gutters, 72px-96px vertical rhythm between editorial sections, 24px card internal padding, and crisp 1px horizontal stone rules dividing major bands.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Cohesive warm-sunlit studio editorial still-life photography of the luxury keepsake gift box and each individual artisan provision (oolong tea caddy, amber smoked-glass cedar candle, champagne-gold wrapped single-origin cacao, hand-stitched oatmeal linen notebook, and vermilion silk ribbon with solid brass wax seal) shot on warm travertine limestone, accented with crisp inline SVG botanical seal emblems and brass compartment filigree.

## Shapes
- Border radius: Refined editorial geometry: 4px on keepsake box trays, product frames, and buttons; 8px on summary cards and receipt paper; 999px only for compact tier badges and silk ribbon swatches. (token: `full`)

## Components
- Dynamic Rolling Dispatch Ribbon & Sticky Editorial Header (Full-width 36px announcement ribbon above a sticky 72px flex header inside a 1280px container.)
- Editorial Storefront Hero (12-column asymmetric split grid (5 columns editorial copy left, 7 columns framed studio photograph right) with 48px gap, stacking cleanly on mobile with hero image right below the primary CTAs.)
- Interactive Build-Your-Gift-Box Visual Slot Configurator (#builder) (12-column split (7 columns visual box tray + live correspondence card preview on left; 5 columns sticky picker + live tiered savings meter on right). On mobile, a sticky compact tier-progress & subtotal summary bar anchors neatly during customization.)
- Curated Ready-to-Ship Seasonal Editions (#collections) (Responsive 2x2 editorial grid on desktop (single column on mobile) with 1px stone borders, generous 28px padding, and crisp 4:3 photography headers.)
- Atelier Provenance & Material Craft Band (#atelier) (Full-bleed dark espresso band with 1280px inner container, 4-column craft grid separated by hairline champagne-gold vertical rules, and a horizontal concierge strip beneath.)
- Recipient Stories & Verified Gifting Notes (#reviews) (3-column editorial card strip on warm parchment with alabaster cards, fine top champagne-gold rule, and monospace edition tags.)

## Do's and Don'ts
- Don't: Never write any four-digit calendar year or fixed month-and-day calendar date anywhere in UI copy, countdown banners, edition numbers, testimonials, FAQs, or order receipts; compute countdowns dynamically from new Date().
- Don't: Never mention real commercial luxury brands, retail houses, payment providers, or trademarked product names.
- Don't: No backend calls, no external API requests, no checkout redirects, no CDN font or script tags, and no hotlinked external image URLs — download every listed image asset into public/images/ and reference via relative paths.
- Don't: No source maps in production build (sourcemap: false) and keep dist/ cleanly under 20 MB.
- Don't: Never use generic AI clichés: no blue-purple gradients, no neon button glows, no emoji icons in UI controls, no placeholder lorem ipsum text.
- Don't: Never hide full sections with clip-path or opacity: 0 gated on IntersectionObserver; keep all content immediately readable and respect prefers-reduced-motion.
- Don't: Ensure zero horizontal overflow and >= 44px touch targets on 390px mobile viewports and crisp editorial proportions at 1440x900 desktop.
- Don't: List every downloaded asset and license cleanly in ASSETS.md at the project root.

## Motion
- Dynamic rolling countdown ticks every 1000ms with tabular-nums alignment and smooth opacity pulse on separators.
- Build-Your-Gift-Box slot cards animate smoothly (220ms cubic-bezier(0.22, 1, 0.36, 1)) when inserting or swapping an artisan item, accompanied by a gentle gold hairline flash and Web Audio tactile click.
- Tiered savings progress bar fills fluidly with milestone rings illuminating in Botanical Sage and Champagne Gold when crossing $120 and $200.
- Slide-out cart drawer and Order Receipt modal glide in over a soft warm-espresso backdrop scrim (260ms ease-out) with ESC-key and click-outside dismissal.
- All transitions respect prefers-reduced-motion: reduce by disabling transforms and keeping instant crisp visual states.

## Imagery
Cohesive warm-sunlit studio editorial still-life photography of the luxury keepsake gift box and each individual artisan provision (oolong tea caddy, amber smoked-glass cedar candle, champagne-gold wrapped single-origin cacao, hand-stitched oatmeal linen notebook, and vermilion silk ribbon with solid brass wax seal) shot on warm travertine limestone, accented with crisp inline SVG botanical seal emblems and brass compartment filigree.

## Tone
Warm, tactile, ceremonial luxury editorial — crisp specific provenance details, sensory notes, and restrained confidence without loud discount hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-commerce-gift-bundle-store · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
