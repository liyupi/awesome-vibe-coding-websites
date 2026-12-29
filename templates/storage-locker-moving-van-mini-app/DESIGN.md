---
name: "Storage Locker Moving Van Mini-App"
rounded: "full"
colors:
  drafting_daylight_gray: "#F2F4F7"
  frosted_steel_sheet: "#FFFFFF"
  swiss_charcoal_ink: "#14171D"
  industrial_slate: "#586272"
  blueprint_hairline: "#D5DBE5"
  safety_signal_orange: "#FF5416"
  corridor_signal_blue: "#1D5CE5"
  dispatch_clear_emerald: "#109662"
typography:
  brand_wordmark_vehicle_class_headers_section_titles_and_primary_cta_buttons: { family: "Space Grotesk", weights: [500, 600, 700] }
  building_access_rules_helper_descriptions_gear_checklists_and_dispatch_notes: { family: "Inter", weights: [400, 500, 600] }
  cargo_dimensions_3_4m_x_1_9m_payload_kg_distance_km_floor_levels_and_itemized_fare_math: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Strict Swiss 4px grid inside the 390px viewport: 16px horizontal screen gutters, 12px vertical card gaps, 14px card internal padding, hairline 1px borders throughout, and >=44px tap targets on every vehicle card, elevator/stairs switch, helper stepper button, route preset, and bottom nav tab. On desktop (>640px), balanced 40px padding centering a 410px synchronized dispatch rail and a 390px minimalist mobile viewport shell separated by 52px."
radius: "16px on primary industrial frosted cards and vehicle blueprints, 10px on dimension callouts, floor chips, and add-on toggles, 9999px on status tags and distance badges, and 32px clean architectural outer radius on the desktop showcase shell."
---

# Storage Locker Moving Van Mini-App — Design System

## Overview
Build [BRAND], a mobile-first Swiss-industrial frosted-daylight on-demand urban moving van, cargo delivery, storage locker, and helper crew booking mini-app operating across [METRO_HUB], dispatched with crew captain [LEAD_DRIVER], starting at [VAN_BASE] for compact vans with optional [LOCKER_HUB] drop-off storage. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it presents a clean minimalist framed interactive mobile showcase beside a synchronized dispatch overview rail. Core workflows include a visual vehicle load-size selector (Compact Van / Box Truck / XL Cargo) with live SVG cargo blueprints, an elevator-vs-stairs access toggle with floor picker, a helper count stepper (0–3), a live distance fare breakdown map, and an itemized booking confirmation pass — all persisted to localStorage with zero external network calls.

- Audience: Urban renters moving studios or apartments, small businesses hauling furniture and event crates, self-storage locker customers, and logistics product teams.
- Tone: Swiss-industrial precision, frosted daylight clarity, utilitarian honesty, crisp tabular metrics, and high-visibility safety-orange confidence.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Drafting Daylight Gray** `#F2F4F7` — Primary Swiss-industrial frosted daylight backdrop for the mobile canvas and desktop studio stage
- **Frosted Steel Sheet** `#FFFFFF` — Crisp frosted daylight cards, ledger sheets, and vehicle blueprint frames (92-96% opacity)
- **Swiss Charcoal Ink** `#14171D` — Primary headings, cargo dimensions, itemized fare totals, and high-contrast WCAG AAA text
- **Industrial Slate** `#586272` — Secondary payload labels, distance captions, street names, and inactive tab icons
- **Blueprint Hairline** `#D5DBE5` — 1px architectural grid lines, technical dimension rules, and tabular fare dividers
- **Safety Signal Orange** `#FF5416` — High-visibility industrial CTA buttons, active cargo fill gauge, stair-carry badge, and live ETA beacon
- **Corridor Signal Blue** `#1D5CE5` — Urban SVG route polyline, freight-elevator active state, and distance km telemetry pills
- **Dispatch Clear Emerald** `#109662` — Confirmed dispatch stamp, van availability dot, and storage locker security PIN badge

## Typography
- **Brand wordmark, vehicle class headers, section titles, and primary CTA buttons** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Building access rules, helper descriptions, gear checklists, and dispatch notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Cargo dimensions (3.4m x 1.9m), payload kg, distance km, floor levels, and itemized fare math** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Strict Swiss 4px grid inside the 390px viewport: 16px horizontal screen gutters, 12px vertical card gaps, 14px card internal padding, hairline 1px borders throughout, and >=44px tap targets on every vehicle card, elevator/stairs switch, helper stepper button, route preset, and bottom nav tab. On desktop (>640px), balanced 40px padding centering a 410px synchronized dispatch rail and a 390px minimalist mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn Swiss-industrial technical SVG artwork and Lucide icons with zero external images. Features a crisp geometric chevron-crate emblem for [BRAND], 3 distinct architectural side-profile SVG cargo vehicle blueprints (Compact Van, Box Truck, XL Cargo) with live metric dimension lines and orange cargo fill gauges, helper crew pictogram badges, a Swiss drafting-grid SVG urban corridor route map with pickup/drop-off beacons and animated dashed transit line, and a deterministic SVG dispatch manifest barcode.

## Shapes
- Border radius: 16px on primary industrial frosted cards and vehicle blueprints, 10px on dimension callouts, floor chips, and add-on toggles, 9999px on status tags and distance badges, and 32px clean architectural outer radius on the desktop showcase shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with sticky 58px frosted header, independently scrollable screen, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 cleanly fitting inside 1440x900.)
- Sticky Industrial Top Bar & Live Guaranteed Quote Pill (58px sticky frosted header (bg-white/90 backdrop-blur-md border-b border-[#D5DBE5]) with sharp tabular figures and zero wrapping at 390px.)
- Visual Vehicle Load-Size Selector & SVG Cargo Blueprint (#/fleet) (3-column compact tier selector strip, elevated 188px Swiss SVG blueprint card with hairline rule specs, wrap-friendly quick-pack toggle chips, relative time slots, and full-width CTA.)
- Elevator vs. Stairs Toggle, Helper Stepper & Storage Add-Ons (#/crew) (Three crisp hairline-bordered frosted Swiss cards (rounded-[16px], p-4) with high-contrast tabular JetBrains Mono surcharge deltas and >=44px controls.)
- Live Distance Fare Breakdown Map & Itemized Checkout (#/route) (Framed 205px crisp SVG route map card, 4 compact route preset pills, labeled distance range slider, tabular Swiss ledger card with 1px rules, and bold dispatch confirm CTA.)
- Itemized Booking Confirmation & Live Dispatch Pass (#/dispatch) (Elevated Swiss industrial manifest card with top green confirmed strip, 3-step horizontal progress rail, itemized mono ledger, SVG manifest barcode, and utility actions.)

## Do's and Don'ts
- Don't: Do NOT use any real moving van rental chains, commercial truck brands, freight couriers, or storage franchise names; keep every vehicle class, street, hub, driver, and locker 100% fictional.
- Don't: Do NOT make any external network requests, external map tile fetches, CDN font links, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist Swiss architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (use only relative time labels like 'Dispatch Now · 14m', 'Today 15:00', 'Tomorrow 09:00', '22 min drive').
- Don't: Do NOT emit source maps in dist/ or cause horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Switching between Compact Van, Box Truck, and XL Cargo smoothly morphs the SVG cargo-bay blueprint proportions, dimension readouts, and orange load-fill bar in 240ms cubic-bezier(0.22, 1, 0.36, 1).
- Toggling Walk-Up Stairs reveals the inline Floor Count selector (2F–5F+) smoothly over 200ms and pulses the recalculated fare subtotal.
- Dragging the live route distance slider or tapping a city corridor preset immediately updates the SVG route highlight arc, ETA minutes, and itemized km fare line.
- Advancing the live dispatch status tracker animates the horizontal progress rail smoothly across Assigned, En Route, and Loading Bay in 260ms.
- All route beacons and transitions strictly honor prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn Swiss-industrial technical SVG artwork and Lucide icons with zero external images. Features a crisp geometric chevron-crate emblem for [BRAND], 3 distinct architectural side-profile SVG cargo vehicle blueprints (Compact Van, Box Truck, XL Cargo) with live metric dimension lines and orange cargo fill gauges, helper crew pictogram badges, a Swiss drafting-grid SVG urban corridor route map with pickup/drop-off beacons and animated dashed transit line, and a deterministic SVG dispatch manifest barcode.

## Tone
Swiss-industrial precision, frosted daylight clarity, utilitarian honesty, crisp tabular metrics, and high-visibility safety-orange confidence.

---
— Prompt by VibeFather · https://vibefather.ai/t/storage-locker-moving-van-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
