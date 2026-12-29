---
name: "Bike-Scooter Dock Rental Mini-App"
rounded: "full"
colors:
  frosted_daylight_canvas: "#ECF2F5"
  porcelain_frost_surface: "#FFFFFF"
  asphalt_obsidian_ink: "#0F1722"
  steel_slate_ink: "#4B5B6E"
  electric_volt_lime: "#B8F52E"
  geofence_emerald: "#059669"
  commuter_cobalt: "#2563EB"
  reserve_amber: "#D97706"
typography:
  display_headings_and_brand_title: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_copy_filter_chips_and_card_body: { family: "Inter", weights: [400, 500, 600] }
  speedometer_hud_battery_vehicle_ids_fares_and_co2_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 4px mobile spacing inside the 390px viewport: 14px screen gutters, 12px card gaps, 14px card internal padding, and >=44px tap targets on all map pins, filter pills, ring/unlock buttons, and bottom tab items. On desktop (>640px), balanced 40px viewport padding centering a 410px architectural telemetry rail and 390px framed mobile shell separated by 52px."
radius: "20px on frosted vehicle sheets and HUD cards, 14px on telemetry tiles and pass cards, 9999px on filter chips, unlock pills, and map badges, 26px top corners on slide-up QR unlock modal, and 36px clean outer corner radius on the desktop showcase shell."
---

# Bike-Scooter Dock Rental Mini-App — Design System

## Overview
Build [BRAND], a mobile-first shared city e-bike and dockless commuter scooter unlock mini-app operating across [DISTRICT] at [UNLOCK_RATE] with docked eco-return zones centered around [PRIMARY_HUB]. At viewports <=640px it fills the screen edge-to-edge as a native mobile shell; on desktop (>640px) it presents a clean minimalist framed mobile showcase beside a synchronized architectural control rail. Key workflows include a custom vector neighborhood street map with clickable battery-range pins, tap-to-ring vehicle finder with radar pulse and Web Audio bell chime, a simulated QR unlock progress ring, a live ride speedometer and CO2-saved HUD with interactive return-zone geofence verification, commuter passes, and persistent trip receipts — all stored locally in localStorage with zero external network calls.

- Audience: Urban daily commuters, micromobility startups, city transit designers, and product teams prototyping high-craft mobile fleet unlock experiences.
- Tone: Energetic, crisp, precision-engineered, high-contrast outdoor utility with calm frosted surfaces.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Canvas** `#ECF2F5` — Primary daylight backdrop for the map stage and desktop showcase canvas
- **Porcelain Frost Surface** `#FFFFFF` — Translucent elevated frosted cards, vehicle sheets, and bottom navigation bar (84-94% opacity with blur)
- **Asphalt Obsidian Ink** `#0F1722` — Primary headings, tabular telemetry numbers, dark action cards, and high-contrast ink on electric volt buttons
- **Steel Slate Ink** `#4B5B6E` — Secondary labels, street captions, inactive tab icons, and pricing footnotes
- **Electric Volt Lime** `#B8F52E` — Signature volt-fintech primary CTA fill, active battery highlights, QR unlock ring accent, and ride throttle highlight (always paired with #0F1722 ink)
- **Geofence Emerald** `#059669` — Approved return-zone dock boundaries, eco-credit pills, and verified parked status
- **Commuter Cobalt** `#2563EB` — Scooter map markers, live GPS route arc, and rider location pulse
- **Reserve Amber** `#D97706` — Mid-battery markers (40-60%), outside-geofence advisory banners, and reservation countdowns

## Typography
- **Display headings and brand title** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI copy, filter chips, and card body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Speedometer HUD, battery %, vehicle IDs, fares, and CO2 readouts** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp 4px mobile spacing inside the 390px viewport: 14px screen gutters, 12px card gaps, 14px card internal padding, and >=44px tap targets on all map pins, filter pills, ring/unlock buttons, and bottom tab items. On desktop (>640px), balanced 40px viewport padding centering a 410px architectural telemetry rail and 390px framed mobile shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn vector graphics and Lucide iconography with zero external image requests. Includes a bespoke geometric lightning-wheel SVG emblem for [BRAND], a rich multi-layer SVG neighborhood street map (avenues, canal waterway, park blocks, dashed emerald geofence parking polygons, user location radar dot, and selectable battery-coded vehicle pins), custom minimalist side-profile SVG silhouettes for E-Bike and Commuter Scooter cards, a vector QR viewfinder decal, and a precision radial SVG speedometer gauge.

## Shapes
- Border radius: 20px on frosted vehicle sheets and HUD cards, 14px on telemetry tiles and pass cards, 9999px on filter chips, unlock pills, and map badges, 26px top corners on slide-up QR unlock modal, and 36px clean outer corner radius on the desktop showcase shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Showcase Stage (Mobile <=640px: full-viewport flex column with sticky frosted 56px top bar, scrollable/interactive main viewport, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 so both columns fit cleanly inside 1440x900 without vertical clipping.)
- Mini-App Top Capsule Bar & Fleet Filter Strip (56px frosted bar (bg-white/85 backdrop-blur-md border-b border-slate-900/5) plus 44px horizontal filter chip row with hidden scrollbars and 8px chip gaps.)
- Interactive Vector Neighborhood Street Map & Vehicle Sheet (Upper 54% holds the crisp SVG interactive map container with subtle zoom/re-center floating icon buttons and a compact legend pill ('Volt = E-Bike · Blue = Scooter · Dashed = Return Dock'); lower section docks the frosted Vehicle Detail Sheet cleanly above the 68px bottom tab bar.)
- Simulated QR Unlock Progress Ring Sheet (Contained cleanly inside the 390px mobile viewport shell as an absolute inset overlay with a frosted drag handle, 180px circular progress ring centerpiece, pricing summary row, and close button.)
- Live Ride Speed, CO2-Saved HUD & Return-Zone Geofence (#/ride) (Stacked compact cards inside scrollable mobile viewport: 230px obsidian speedometer HUD card, frosted 3-tile impact strip, geofence radar card with zone toggle, and sticky dual-button lock controls.)
- Commuter Passes & Eco Wallet View (#/passes) (Single-column stacked cards with crisp 14px vertical gaps, clear tabular price tags, and high-contrast volt active badges.)

## Do's and Don'ts
- Don't: Do NOT use any real micromobility company names, fleet logos, map providers, or third-party super-app branding; keep every brand, street, hub, and vehicle ID 100% fictional.
- Don't: Do NOT make any external network requests, external map tile fetches, CDN font/script links, camera permission prompts, or backend API calls; keep everything self-hosted and localStorage-driven.
- Don't: Do NOT render a fake commercial smartphone hardware silhouette, notch, Dynamic Island, or hardware brand mark on the desktop showcase frame; keep the desktop container a clean minimalist architectural viewport shell, and render 100% edge-to-edge with zero outer frame at <=640px.
- Don't: Do NOT place white text on Electric Volt Lime (#B8F52E) surfaces; always pair volt fills with Asphalt Obsidian (#0F1722) ink for crisp WCAG AAA readability.
- Don't: Do NOT display any calendar years, full calendar dates, or copyright years anywhere in the UI (use relative duration/session labels like '14 min ride', 'Morning Hop', 'Mon–Sun').
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Tapping 'Ring Bell' emits three concentric expanding volt-emerald radar waves from the selected vehicle pin on the vector map over 1.2s accompanied by a crisp synthesized bicycle bell chime.
- Simulated QR unlock modal sweeps a circular SVG stroke-dashoffset progress ring smoothly from 0% to 100% over 1.1s, morphing into an unlocked checkmark burst before transitioning to the live Ride HUD.
- Live Ride HUD smoothly interpolates the SVG radial speedometer arc and ticks elapsed ride seconds, distance, fare, and grams of CO2 saved when active.
- Switching tabs slides the active bottom-bar indicator pill in 220ms cubic-bezier(0.22, 1, 0.36, 1) and cross-fades views in 160ms.
- All continuous pulses and animated strokes cleanly respect prefers-reduced-motion: reduce.

## Imagery
100% crisp code-drawn vector graphics and Lucide iconography with zero external image requests. Includes a bespoke geometric lightning-wheel SVG emblem for [BRAND], a rich multi-layer SVG neighborhood street map (avenues, canal waterway, park blocks, dashed emerald geofence parking polygons, user location radar dot, and selectable battery-coded vehicle pins), custom minimalist side-profile SVG silhouettes for E-Bike and Commuter Scooter cards, a vector QR viewfinder decal, and a precision radial SVG speedometer gauge.

## Tone
Energetic, crisp, precision-engineered, high-contrast outdoor utility with calm frosted surfaces.

---
— Prompt by VibeFather · https://vibefather.ai/t/bike-scooter-dock-rental-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
