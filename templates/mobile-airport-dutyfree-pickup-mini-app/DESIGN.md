---
name: "Mobile Airport DutyFree Pickup Mini-App"
rounded: "full"
colors:
  gallery_alabaster_silk: "#F7F4EF"
  warm_ivory_pedestal: "#FFFFFF"
  travertine_linen_well: "#EDE7DE"
  espresso_obsidian_ink: "#1C1714"
  warm_taupe_ink: "#6B6058"
  atelier_rosewood_burgundy: "#7A283B"
  brushed_champagne_brass: "#B8935A"
  customs_clearance_sage: "#2E6F56"
  linen_hairline_rule: "#DFD7CC"
typography:
  runway_editorial_titles_house_names: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  product_copy_notes_checkout_controls: { family: "Inter", weights: [400, 500, 600] }
  flight_cutoff_timers_tax_savings_order_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Editorial beauty breathing room on <=640px with 16px side gutters, 14px card grid rhythm, >=44px touch targets, and a 68px alabaster bottom tab bar. On desktop (>640px), centered two-column gallery alabaster showcase (max-w-1160px, 48px gap) balancing the 396px x 812px framed mobile viewport and 420px scenario deck cleanly within 1440x900."
radius: "Refined sculptural geometry: 18px for editorial hero and gift coffret cards, 14px for product pedestal cards and bottom sheets, 9999px for tax-savings pills and category tabs, and 36px for the unbranded desktop showcase viewport."
---

# Mobile Airport DutyFree Pickup Mini-App — Design System

## Overview
A mobile-first international terminal duty-free fragrance, skincare, and rare spirits preorder & departure-gate pickup mini-program for [BRAND] at [TERMINAL]. On mobile viewports (<=640px) the interface renders 100% edge-to-edge as a refined alabaster editorial mini-app with zero outer frame and zero horizontal overflow; on desktop (>640px) it presents a gallery-alabaster architectural mobile viewport beside an interactive quick-scenario showcase deck.

- Audience: International departures passengers, gift shoppers, and luxury travel-retail product teams looking for effortless airside preordering, crystal-clear duty-free tax savings, custom gift coffret personalization, and rapid gate-side QR pickup.
- Tone: Luminous, sculptural, editorial, understated, and tactile—like a Parisian alabaster perfumery lookbook engineered for effortless departure-gate collection.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Gallery Alabaster Silk** `#F7F4EF` — Primary mobile app canvas and sunlit editorial studio backdrop
- **Warm Ivory Pedestal** `#FFFFFF` — Elevated lookbook product cards, detail drawers, and optical QR card
- **Travertine Linen Well** `#EDE7DE` — Sculptural vessel display plinths, customs allowance wells, and filter chips
- **Espresso Obsidian Ink** `#1C1714` — High-contrast runway serif headings, primary reserve CTAs, and price anchors
- **Warm Taupe Ink** `#6B6058` — Olfactory notes, struck-through retail prices, and secondary counter guidance
- **Atelier Rosewood Burgundy** `#7A283B` — Signature editorial beauty accent, gift-box silk ribbons, and exclusive pills
- **Brushed Champagne Brass** `#B8935A` — Tax-savings comparison pills, foil monogram lettering, and active indicators
- **Customs Clearance Sage** `#2E6F56` — Duty-free verified checkmarks, STEB security seal badge, and ready-to-collect status
- **Linen Hairline Rule** `#DFD7CC` — Crisp 1px magazine editorial borders, hairline rules, and viewport frame edge

## Typography
- **Runway Editorial Titles & House Names** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Product Copy, Notes & Checkout Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Flight Cutoff Timers, Tax Savings & Order Codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Editorial beauty breathing room on <=640px with 16px side gutters, 14px card grid rhythm, >=44px touch targets, and a 68px alabaster bottom tab bar. On desktop (>640px), centered two-column gallery alabaster showcase (max-w-1160px, 48px gap) balancing the 396px x 812px framed mobile viewport and 420px scenario deck cleanly within 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn sculptural SVG artwork with zero external images: 6 distinct museum-grade SVG product vessels resting on warm travertine plinths (ribbed glass parfum flacon, frosted dropper elixir, twin travel atomizers, faceted amber spirits decanter, weighted porcelain cream jar, matte stone botanical balm duo), a live monogrammed ribboned SVG gift coffret preview, an airside gate-to-counter vector map SVG, deterministic optical SVG pickup QR code, and Lucide icons.

## Shapes
- Border radius: Refined sculptural geometry: 18px for editorial hero and gift coffret cards, 14px for product pedestal cards and bottom sheets, 9999px for tax-savings pills and category tabs, and 36px for the unbranded desktop showcase viewport. (token: `full`)

## Components
- Dual-Mode Responsive App Shell & Desktop Scenario Showcase (CSS breakpoint switch at 640px (`sm:`). Mobile uses full-bleed flex-col shell (`h-[100dvh] w-full overflow-hidden`). Desktop centers the two-column gallery showcase (`min-h-screen flex items-center justify-center px-8 py-5 gap-12`) cleanly inside 1440x900.)
- Editorial Boutique Header & Live Flight Preorder Cutoff Bar (52px sticky ivory header with 1px #DFD7CC bottom hairline paired with a compact 38px mono departure ticker bar.)
- Edit Tab — Runway Lookbook Hero, Category Filters & Tax-Savings Product Grid (16px side gutters, full-width editorial hero card, scrollable category pills, and clean 2-column product lookbook grid with 12px gaps and 1px #DFD7CC borders.)
- Gift Sets Tab — Curated Coffret Pairing & Live Foil Monogram Atelier (Live SVG coffret preview card above compact step selectors, monogram text field with brass preview chip, and full-width 48px primary CTA button.)
- Bag Tab — Tax-Savings Breakdown, Customs Liquid Meter & Express Reserve (Stacked tax-savings card and customs allowance meter bar above clean hairline-separated bag rows, counter selector pills, and docked summary CTA bar.)
- Pickup QR Tab — STEB Packing Tracker, Gate Vector Map & Persistent Tab Bar (Progress stepper card, compact vector gate map, optical QR voucher with 20px quiet zone, minimal past-orders list, and fixed 68px alabaster bottom tab bar with 1px #DFD7CC top border.)

## Do's and Don'ts
- Don't: No backend, external APIs, external product photography, stock photo hotlinks, or CDN font links; every vessel illustration, gift box, vector map, QR voucher, and font must be 100% local and code-drawn.
- Don't: No calendar dates, month names, or years anywhere on departure cutoff tickers, STEB bag tags, pickup vouchers, past preorders, or footers.
- Don't: No real duty-free operators, real airlines, real airports, real luxury beauty/fragrance/spirits brand names, or recognizable commercial smartphone hardware bezels/notches on the desktop showcase frame.
- Don't: Never render the desktop showcase frame or scenario panel on mobile viewports (<=640px); at 390x844 the app must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production output (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on load; pre-populate all 6 lookbook products, default monogrammed coffret preview, 2 items in Express Bag with live tax savings, and active Pickup Counter QR order immediately.
- Don't: Never start Web Audio before user interaction, and always expose a visible Mute/Unmute toggle.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; honor prefers-reduced-motion cleanly.
- Don't: No mention of VibeFather anywhere inside the mobile app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- 240ms cubic-bezier(0.22, 1, 0.36, 1) slide-up sheet for Product Atelier Detail drawer and Order Confirmation toast
- Subtle brass shimmer highlight across tax-savings pills and custom monogrammed coffret preview box when initials update
- Smooth customs liquid allowance bar expansion when adding/removing bottles in Express Bag
- Crisp burgundy laser scan sweep across the Pickup Counter QR voucher during simulated airside counter collection

## Imagery
100% original code-drawn sculptural SVG artwork with zero external images: 6 distinct museum-grade SVG product vessels resting on warm travertine plinths (ribbed glass parfum flacon, frosted dropper elixir, twin travel atomizers, faceted amber spirits decanter, weighted porcelain cream jar, matte stone botanical balm duo), a live monogrammed ribboned SVG gift coffret preview, an airside gate-to-counter vector map SVG, deterministic optical SVG pickup QR code, and Lucide icons.

## Tone
Luminous, sculptural, editorial, understated, and tactile—like a Parisian alabaster perfumery lookbook engineered for effortless departure-gate collection.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-airport-dutyfree-pickup-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
