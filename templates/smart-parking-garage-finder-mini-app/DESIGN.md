---
name: "Smart Parking Garage Finder Mini-App"
rounded: "full"
colors:
  daylight_mist: "#F1F5F9"
  frosted_glass_white: "#FFFFFF"
  cool_cloud_track: "#E8EFF7"
  nordic_signal_blue: "#1D63ED"
  ev_charger_emerald: "#10B981"
  validation_amber: "#D97706"
  architectural_slate: "#0F172A"
  muted_wayfinding_steel: "#475569"
  ice_hairline: "#D8E2EE"
typography:
  wayfinding_headings_floor_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_labels_coupons_sheet_controls: { family: "Inter", weights: [400, 500, 600] }
  license_plates_bay_ids_timers_fees: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Airy calm-workspace mobile spacing on <=640px with 16px horizontal padding, 12px vertical card spacing, >=44px touch targets on every floor toggle, bay button, and coupon switch, and a 68px sticky frosted bottom navigation bar. On desktop (>640px), centered two-column architectural showcase (max-w-1160px, 48px gap) framing the 396px x 812px unbranded mobile viewport beside a 420px Quick Scenario Deck inside 1440x900."
radius: "Crisp daylight geometry: 18px for vector garage map cards and bottom sheets, 12px for coupon rows and elevator chips, 9999px for floor switch pills and status badges, and 36px for the unbranded desktop viewport shell."
---

# Smart Parking Garage Finder Mini-App — Design System

## Overview
A mobile-first mall garage spot finder, reverse car locator, merchant coupon validator, and barrier-free license-plate exit pay mini-program for [BRAND] at [VENUE]. On mobile viewports (<=640px) the interface renders edge-to-edge as a calm native daylight mini-app with zero horizontal overflow; on desktop (>640px) it presents a clean unbranded architectural mobile viewport showcase alongside quick scenario controls.

- Audience: Mall shoppers, EV drivers, urban commuters, and smart-garage operators who want stress-free indoor parking discovery, clear walking directions back to their parked car, instant validation discounts, and drive-out license-plate payment.
- Tone: Calm workspace, frosted daylight clarity, reassuring, architectural, and effortless—turning underground garage wayfinding into a clean, stress-free visual flow.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Mist** `#F1F5F9` — Primary mobile app canvas and serene frosted daylight backdrop
- **Frosted Glass White** `#FFFFFF` — Elevated garage map surface, fee cards, and slide-up exit sheets
- **Cool Cloud Track** `#E8EFF7` — Map drive aisles, segmented switch tracks, and recessed pillar chips
- **Nordic Signal Blue** `#1D63ED` — Primary wayfinding accent for walking route path, active floor pills, and 1-tap pay CTA
- **EV Charger Emerald** `#10B981` — Open parking bays, EV fast-charge stalls, and barrier-free gate ready status
- **Validation Amber** `#D97706` — Parked vehicle highlight ring, coupon discount chips, and grace countdown alert
- **Architectural Slate** `#0F172A` — High-contrast headings, license plate typography, and fee totals
- **Muted Wayfinding Steel** `#475569` — Secondary distance metrics, bay coordinates, and receipt captions
- **Ice Hairline** `#D8E2EE` — Crisp 1px frosted borders, stall outlines, and unbranded desktop frame edge

## Typography
- **Wayfinding Headings & Floor Titles** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Body Labels, Coupons & Sheet Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **License Plates, Bay IDs, Timers & Fees** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Airy calm-workspace mobile spacing on <=640px with 16px horizontal padding, 12px vertical card spacing, >=44px touch targets on every floor toggle, bay button, and coupon switch, and a 68px sticky frosted bottom navigation bar. On desktop (>640px), centered two-column architectural showcase (max-w-1160px, 48px gap) framing the 396px x 812px unbranded mobile viewport beside a 420px Quick Scenario Deck inside 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn visuals with zero external image requests: bespoke architectural SVG vector floor plans for Garage B1 and B2 with aisles, color-coded Zone A/B/C/D pillars, elevator/escalator cores, open/occupied/EV bays, animated dashed walking navigation path, custom geometric signal-P brand emblem SVG, deterministic backup gate QR matrix, and Lucide vector iconography.

## Shapes
- Border radius: Crisp daylight geometry: 18px for vector garage map cards and bottom sheets, 12px for coupon rows and elevator chips, 9999px for floor switch pills and status badges, and 36px for the unbranded desktop viewport shell. (token: `full`)

## Components
- Dual-Mode Responsive App Shell & Garage Scenario Showcase (Responsive switch at 640px (`sm:`). Mobile uses edge-to-edge flex-col native shell; desktop uses centered `min-h-screen flex items-center justify-center px-8 py-6` two-column showcase (`gap-12`) cleanly framed inside 1440x900.)
- Frosted Daylight Top Bar & Live Stay Ticker (56px translucent frosted header (`bg-white/85 backdrop-blur-md`) with crisp 1px #D8E2EE bottom border.)
- Find Car Tab — Parked Pillar Summary & Interactive SVG Walking-Route Map (Full-width frosted telemetry card, bordered 18px rounded SVG map viewport with overlaid compact floor/legend chips, 3-pill elevator switcher, and dual quick-action buttons.)
- Garage Map Tab — Floor B1 / B2 Live Availability & EV Bay Explorer (Segmented floor tabs with occupancy meter, horizontal filter pill strip, crisp tappable SVG floor map, and live bay detail action card below.)
- Exit Pay Tab — Live Fee Ledger, Merchant Coupons & Barrier-Free 1-Tap Pay (Structured white receipt card with tabular-nums mono ledger, toggleable coupon cards with dashed validation edge badges, and docked primary CTA opening an in-frame bottom sheet.)
- Plates Tab — Saved License Plates, Reverse Lookup & Recent Exit Receipts (Compact search field, embossed license-plate cards, clean mono receipt rows, and fixed 68px frosted bottom tab bar pinned cleanly to the mobile shell.)

## Do's and Don'ts
- Don't: No backend, API calls, external network requests, external image URLs, stock photo hotlinks, or CDN font links; every visual and font must be 100% local and code-drawn.
- Don't: No calendar dates, month names, or years anywhere in the UI, stay timers, coupons, receipts, or footer.
- Don't: No real shopping malls, real parking networks, real payment brand marks, real car brands, or recognizable commercial smartphone hardware silhouettes/notches on the desktop showcase frame.
- Don't: Never show a desktop phone frame or outer showcase sidebar on mobile viewports (<=640px); at 390x844 the app must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on initial load; pre-populate the parked vehicle on Floor B2 Pillar C14, live stay duration timer, interactive walking route, B1/B2 bays, merchant coupons, and saved plates immediately.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; content must render immediately and respect prefers-reduced-motion.
- Don't: No mention of VibeFather anywhere inside the app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- Continuous animated SVG stroke-dashoffset walking route gliding from the selected elevator node to the parked vehicle pillar (pausing cleanly under prefers-reduced-motion)
- 180ms cubic-bezier(0.22, 1, 0.36, 1) sliding indicator across Floor B1 / B2 tabs, elevator selectors, and bottom navigation items
- 240ms frosted bottom-sheet slide-up with translucent slate backdrop when triggering 1-Tap Exit Pay or Add License Plate
- Soft expanding concentric radar pulse ring on the parked car marker when tapping 'Flash Spot Beacon'

## Imagery
100% crisp code-drawn visuals with zero external image requests: bespoke architectural SVG vector floor plans for Garage B1 and B2 with aisles, color-coded Zone A/B/C/D pillars, elevator/escalator cores, open/occupied/EV bays, animated dashed walking navigation path, custom geometric signal-P brand emblem SVG, deterministic backup gate QR matrix, and Lucide vector iconography.

## Tone
Calm workspace, frosted daylight clarity, reassuring, architectural, and effortless—turning underground garage wayfinding into a clean, stress-free visual flow.

---
— Prompt by VibeFather · https://vibefather.ai/t/smart-parking-garage-finder-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
