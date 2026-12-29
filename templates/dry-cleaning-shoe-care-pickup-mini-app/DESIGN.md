---
name: "Dry Cleaning Shoe Care Pickup Mini-App"
rounded: "full"
colors:
  linen_daylight_mist: "#F4F7FA"
  frosted_ceramic_white: "#FFFFFF"
  tailored_slate_ink: "#162330"
  weave_ash_grey: "#5A6A7A"
  steam_cerulean: "#2463EB"
  eucalyptus_fresh_mint: "#159A7E"
  suede_terracotta_pin: "#D96B43"
  vapor_sky_tint: "#EAF1FD"
typography:
  studio_wordmark_screen_headings_item_names_and_primary_ctas: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  care_descriptions_stain_pin_instructions_pickup_preferences_and_tracker_details: { family: "Inter", weights: [400, 500, 600] }
  itemized_prices_bag_counters_pickup_window_clocks_rfid_claim_tags_and_stain_pin_numbers: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Crisp 4px calm-workspace grid inside the 390px viewport: 16px horizontal gutters, 12px card rhythm, 14px card inner padding, and >=44px touch targets on every category pill, quantity stepper, stain hotspot, pickup window tile, and bottom nav item. On desktop (>640px), generous 36px viewport padding centering a 410px synchronized studio overview rail and a 390px minimalist architectural mobile viewport shell separated by 52px."
radius: "20px on frosted care cards, SVG stain canvas card, and tracker panels, 14px on pickup window slots and QC rows, 9999px on fabric filter capsules, stain pin badges, and turnaround chips, 24px top radius on stain-note sheets, and 36px crisp outer corner radius on the desktop architectural mobile shell."
---

# Dry Cleaning Shoe Care Pickup Mini-App — Design System

## Overview
Build [BRAND], a mobile-first doorstep dry-cleaning, tailored garment pressing, and suede sneaker restoration mini-app serving [DISTRICT] with [TURNAROUND] turnaround, courier lead [COURIER_LEAD], and [MIN_ORDER] doorstep pickup. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it pairs a clean minimalist architectural mobile viewport shell with a synchronized live studio overview rail. Itemized care selections, interactive SVG stain-tag pin notes, pickup window bookings, and live wash-to-delivery tracking all persist to localStorage with zero external API calls.

- Audience: Urban professionals booking doorstep dry cleaning and sneaker care, boutique garment ateliers digitizing intake and stain notes, and local-service product founders.
- Tone: Serene, airy frosted daylight, calm workspace clarity, tactile fabric-atelier warmth, minimal and reassuring.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Linen Daylight Mist** `#F4F7FA` — Primary frosted-daylight mobile canvas and serene desktop studio backdrop
- **Frosted Ceramic White** `#FFFFFF` — Translucent frosted cards, care matrix rows, stain inspector sheets, and sticky bars (88-96% opacity)
- **Tailored Slate Ink** `#162330` — Primary headings, garment titles, tabular prices, and WCAG AAA body text
- **Weave Ash Grey** `#5A6A7A` — Secondary fabric treatment specs, care notes, courier captions, and inactive tab labels
- **Steam Cerulean** `#2463EB` — Primary interactive action buttons, selected pickup slots, active stage rail, and progress fills
- **Eucalyptus Fresh Mint** `#159A7E` — Eco-solvent verified badges, free-pickup unlocked pills, completed QC checks, and active tracker pulse
- **Suede Terracotta Pin** `#D96B43` — Interactive stain-tag markers on SVG silhouettes, delicate care alerts, and sneaker suede accents
- **Vapor Sky Tint** `#EAF1FD` — Soft airy blue wash for active category pills, SVG garment blueprints, and selected bag highlights

## Typography
- **Studio wordmark, screen headings, item names, and primary CTAs** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Care descriptions, stain pin instructions, pickup preferences, and tracker details** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Itemized prices, bag counters, pickup window clocks, RFID claim tags, and stain pin numbers** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp 4px calm-workspace grid inside the 390px viewport: 16px horizontal gutters, 12px card rhythm, 14px card inner padding, and >=44px touch targets on every category pill, quantity stepper, stain hotspot, pickup window tile, and bottom nav item. On desktop (>640px), generous 36px viewport padding centering a 410px synchronized studio overview rail and a 390px minimalist architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn vector SVG graphics and Lucide icons with zero external image fetches. Includes a minimalist garment-hanger & steam-loop emblem for [BRAND], clean blueprint vector icons for tailored coat, suit, silk blouse, cashmere knit, suede sneaker, and leather trainer, three full interactive tap-to-pin SVG care silhouettes (Tailored Overcoat, Silk Dress Shirt, Suede Low-Top Sneaker) with panel seam lines and numbered terracotta pins, and a deterministic SVG textile RFID claim pass.

## Shapes
- Border radius: 20px on frosted care cards, SVG stain canvas card, and tracker panels, 14px on pickup window slots and QC rows, 9999px on fabric filter capsules, stain pin badges, and turnaround chips, 24px top radius on stain-note sheets, and 36px crisp outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with 58px sticky frosted top bar, independently scrollable main content area, and 68px fixed frosted bottom navigation bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 fitting cleanly within 1440x900.)
- Sticky Studio Top Bar & Live Care Status Pill (58px sticky frosted header (bg-white/88 backdrop-blur-md border-b border-[#162330]/8) with zero text wrap at 390px.)
- Itemized Garment & Sneaker Care Matrix (#/care) (Progress pill + Express switch, scrollable category filter row, 12px-spaced frosted service cards (rounded-[20px], p-3.5), and compact sticky bag dock.)
- Interactive SVG Stain-Tag Pinning Studio (#/stains) (3-way garment switcher pill, 230px interactive tap-to-pin SVG blueprint card with legend, active pin editor card, and compact pinned-notes list.)
- Doorstep Pickup Window Slot Picker & Checkout (#/pickup) (Mode segmented toggle, compact address card, 2-column >=48px slot tiles, preferences checklist card, and itemized checkout CTA card.)
- Live Wash-to-Delivery Tracker & RFID Claim Pass (#/track) (Active order status hero card with 5-step progress rail, inspection checklist card, frosted RFID SVG pass card, and compact history strip.)

## Do's and Don'ts
- Don't: Do NOT use any real dry-cleaning chains, sneaker manufacturers, luxury apparel brands, or delivery super-app names; keep every studio, garment, courier, and address 100% fictional.
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, side buttons, or hardware brand logo on the desktop showcase shell; use a clean minimalist architectural viewport container on desktop and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (use only relative time labels like 'Today 18:00–19:30', 'Tomorrow 07:30–09:00', '3 days ago').
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Switching care categories (All / Coats / Silk / Sneakers) smoothly slides the active frosted pill over 200ms cubic-bezier(0.22, 1, 0.36, 1) without vertical jump.
- Dropping a new stain-tag pin on the SVG garment or sneaker canvas triggers a gentle 200ms terracotta ripple ring and expands the stain-note editor card smoothly.
- Adjusting item quantity steppers pops the tabular mono bag total and animates the free-pickup threshold meter smoothly over 180ms.
- Advancing the 5-stage wash-to-delivery tracker glides the Steam Cerulean progress spine and flips completed QC checkmarks with a crisp 220ms transition.
- All animations, ripples, and tracker pulses honor prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn vector SVG graphics and Lucide icons with zero external image fetches. Includes a minimalist garment-hanger & steam-loop emblem for [BRAND], clean blueprint vector icons for tailored coat, suit, silk blouse, cashmere knit, suede sneaker, and leather trainer, three full interactive tap-to-pin SVG care silhouettes (Tailored Overcoat, Silk Dress Shirt, Suede Low-Top Sneaker) with panel seam lines and numbered terracotta pins, and a deterministic SVG textile RFID claim pass.

## Tone
Serene, airy frosted daylight, calm workspace clarity, tactile fabric-atelier warmth, minimal and reassuring.

---
— Prompt by VibeFather · https://vibefather.ai/t/dry-cleaning-shoe-care-pickup-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
