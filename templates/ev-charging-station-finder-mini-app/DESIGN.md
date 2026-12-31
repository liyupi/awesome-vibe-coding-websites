---
name: "EV Charging Station Finder Mini-App"
rounded: "full"
colors:
  obsidian_void: "#070A0F"
  graphite_panel: "#0E131C"
  slate_chamber: "#151D2A"
  carbon_hairline: "#222E42"
  ice_white: "#F1F5FB"
  steel_mist: "#8D9DB5"
  volt_cyan: "#00D8FF"
  kinetic_lime: "#52F296"
  peak_amber: "#FFB020"
  fault_coral: "#FF5A6E"
typography:
  display_headings_station_names_hero_telemetry_headers_and_route_corridor_titles: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  body_ui_controls_stall_status_descriptions_filter_pills_and_receipt_line_items: { family: "Inter", weights: [400, 500, 600, 700] }
  soc_percentages_kw_power_voltage_amperage_temperatures_tariff_rates_timers_and_bay_ids_tabular_nums: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 4px/8px precision instrument grid: 16px mobile viewport gutter, 16px–20px card padding, 24px desktop split-pane gap, minimum 44px×44px interactive touch targets everywhere, hairline 1px borders with subtle top inner specular edge (`rgba(255,255,255,0.05)`)."
radius: "Sleek automotive HUD geometry: 20px for primary map container and SOC gauge module, 16px for hub inspector and route cards, 12px for stall tiles and buttons, 9999px for power-tier pills, tariff badges, and active navigation capsules."
---

# EV Charging Station Finder Mini-App — Design System

## Overview
Build a production-ready, dark futuristic EV fast-charging station finder, stall reservation, and live charging telemetry mini-app for [BRAND] in [CITY]. The browser viewport itself is the responsive app across all breakpoints (mobile bottom tab bar, tablet/desktop adaptive left rail + full-height split map and cockpit panels — NEVER draw a fake phone bezel). Ship 100% procedural SVG/Canvas cartography and telemetry instrumentation (zero external images or map tiles): an interactive vector city charging map with clickable 350kW and 150kW stall availability pins, a stall-by-stall bay reservation matrix, a 24-hour off-peak vs peak tariff cost estimator, a simulated scan-to-charge live cockpit with an animated radial SVG SOC battery arc gauge and real-time kW power taper curve, a corridor range-anxiety stop planner with vehicle physics, persistent session receipt history, optional Web Audio instrument tones with an obvious mute toggle, and single-file src/content.ts configuration with full localStorage persistence.

- Audience: Daily EV drivers, intercity road-trippers managing range margins, and mobility startups or charging network operators needing a sleek mobile-first driver web app.
- Tone: Calm, hyper-legible, precision-engineered automotive instrumentation — uncluttered dark obsidian glass with luminous electric cyan and kinetic lime telemetry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Void** `#070A0F` — Primary full-viewport dark cockpit background canvas
- **Graphite Panel** `#0E131C` — Elevated station inspector cards, left navigation rail, vector map frame, and telemetry modules
- **Slate Chamber** `#151D2A` — Recessed stall bay tiles, filter pill wells, tariff chart background, and interactive slider tracks
- **Carbon Hairline** `#222E42` — Precision 1px structural borders, map coordinate gridlines, and telemetry dividers
- **Ice White** `#F1F5FB` — Primary telemetry numerals, station titles, headlines, and active tab labels (WCAG AAA contrast)
- **Steel Mist** `#8D9DB5` — Secondary station metadata, distance tags, axis ticks, and sub-labels (WCAG AA compliant on Obsidian and Graphite)
- **Volt Cyan** `#00D8FF` — Signature strong accent #1: 350kW hyper-fast hub pins, live kW curve stroke, active stall hold halo, and primary charge CTAs
- **Kinetic Lime** `#52F296` — Signature strong accent #2: open stall indicators, live radial SOC battery arc fill, off-peak savings badges, and safe arrival margin
- **Peak Amber** `#FFB020` — Peak-hour tariff bars, busy hub occupancy indicators, and low-SOC corridor range alerts
- **Fault Coral** `#FF5A6E` — Occupied/maintenance bay indicators and end-charging session stop trigger

## Typography
- **Display headings, station names, hero telemetry headers, and route corridor titles** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **Body UI controls, stall status descriptions, filter pills, and receipt line items** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **SOC percentages, kW power, voltage, amperage, temperatures, tariff rates, timers, and bay IDs (tabular-nums)** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp 4px/8px precision instrument grid: 16px mobile viewport gutter, 16px–20px card padding, 24px desktop split-pane gap, minimum 44px×44px interactive touch targets everywhere, hairline 1px borders with subtle top inner specular edge (`rgba(255,255,255,0.05)`).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp procedural SVG and HTML5 Canvas graphics — ZERO stock photos or external raster bitmaps. Features a custom dark futuristic vector city charging map (waterfront shoreline, geometric highway grid, district contours, glowing range radius ring, interactive hub pins with power/stall callouts), a precision dual-ring SVG SOC radial arc gauge, a live Canvas/SVG kW charging power taper curve, an interactive SVG highway elevation & SOC corridor ribbon, and minimalist geometric EV profile wireframes paired with Lucide icons.

## Shapes
- Border radius: Sleek automotive HUD geometry: 20px for primary map container and SOC gauge module, 16px for hub inspector and route cards, 12px for stall tiles and buttons, 9999px for power-tier pills, tariff badges, and active navigation capsules. (token: `full`)

## Components
- Adaptive EV Cockpit Shell & Persistent Navigation (Mobile (`< 768px`): edge-to-edge full-width viewport (`zero horizontal overflow`) with sticky 56px top cockpit bar and sleek fixed 64px dark frosted bottom tab bar (4 evenly spaced `>= 48px` touch targets); never stack a second floating bar over the bottom tab bar so content stays 100% unobstructed. Tablet (`768px–1199px`): fixed 84px left navigation rail + spacious stacked/split workspace. Desktop (`>= 1200px`): fixed `228px` left cockpit rail (brand emblem, 4 view links, compact live vehicle battery status card with SOC progress bar & estimated range, quick hub status counter `18/26 stalls open`, Web Audio toggle, subtle [CREDIT] link at rail foot) + full-bleed fluid main workspace (`minmax(0, 1fr)`).)
- Interactive Procedural Vector City Charging Map (Desktop (`>= 1024px`): left column of a balanced 2-column split (`minmax(0, 1.25fr)` left map / `420px` right hub inspector & list), with the map card pinned sticky (`sticky top-6`, height `calc(100vh - 116px)`, `min-h-[580px]`) so it aligns flush with the right column with zero empty vertical gap underneath. Mobile & Tablet (`< 1024px`): full-width interactive vector map card (`340px–420px` tall) right above the selected hub drawer/card and hub list.)
- Selected Hub Stall Bay Matrix & Instant Reservation (Compact dark Graphite Panel card at the top of the right split column on desktop (and immediately beneath the map on mobile) with a crisp 2-column or 3-column grid of tactile bay tiles, followed below by a scannable `Nearby Hubs` quick-switch list.)
- Interactive Off-Peak vs Peak Tariff Cost Estimator (Clean structured sub-panel inside the Hub Inspector with tabular `JetBrains Mono` rate figures, interactive bar columns, and dual comparison summary cells.)
- Live Radial SVG SOC Battery Arc Gauge & Telemetry Strip (Desktop: balanced 2-column cockpit hero (left radial SOC gauge & charge controls card / right real-time kW Power Taper Curve & session telemetry card); Mobile: full-width radial gauge centered cleanly above the kW curve and controls.)
- Real-Time Procedural kW Power Taper Curve & Session Controls (Matched-height Graphite Panel beside the radial SOC gauge on desktop; stacked cleanly below on mobile with generous 16px touch spacing.)

## Do's and Don'ts
- Don't: NEVER wrap the application in a fake phone bezel, device mockup frame, notch, or narrow centered mobile wrapper on desktop — the browser viewport itself IS the responsive EV cockpit across 390px, 820px, and 1440px.
- Don't: NEVER stack a second floating bar over the mobile bottom tab bar that obstructs maps, gauges, buttons, or receipts — keep active session indicators compact inside the top cockpit strip.
- Don't: NEVER hardcode calendar years (e.g. 2024, 2025, 2026, 2027) or calendar dates anywhere in receipts, timestamps, map headers, or footers — use timeless relative labels like 'Earlier today', 'Yesterday evening', '3 days ago', or 'Session #VG-904'.
- Don't: NEVER use real EV automaker names, real supercharger network names, trademarked connector branding visuals, or recognizable commercial car hardware silhouettes — keep all brands, hubs, and vehicles 100% fictional.
- Don't: NEVER load external map tiles, external font CDNs, external images, third-party analytics, or backend APIs — every map, gauge, curve, font, icon, and Web Audio tone must work 100% locally inside `dist/`.
- Don't: NEVER leave the map selection, live charge session, route planner, or receipt history empty on initial load — always seed realistic pre-populated data in `localStorage` defaults.
- Don't: NEVER ship source maps (`build.sourcemap` must be `false`) or non-relative asset paths (`base` must be `'./'`); keep total `dist/` size well under 20 MB.
- Don't: NEVER leave large empty vertical voids under the desktop vector map — pin the map column cleanly (`sticky` and height-matched to the viewport) alongside the hub inspector.
- Don't: NEVER trigger Web Audio before a user gesture or omit an always-visible mute/unmute toggle in the top bar / left rail.
- Don't: NEVER hide elements permanently behind `clip-path: inset(0 0 100% 0)` or `opacity: 0` waiting on scroll observers — every instrument panel must render immediately visible.
- Don't: NEVER mention VibeFather inside the app UI except the optional subtle [CREDIT] link.

## Motion
- Smooth animated SVG `stroke-dashoffset` radial arc fill (`300ms cubic-bezier(0.22, 1, 0.36, 1)`) and flowing luminous charge pulse along the live SOC battery gauge when charging is active.
- Real-time updating kW power curve dot with subtle concentric pulse halo and smooth tooltip tracking across SOC percentages.
- Crisp map pin expansion, radar range-ring morphing when switching vehicle SOC, and clean hub-selection focus highlight.
- Tactile `scale(0.975)` press detent on bay reservation tiles, power filters, and cockpit toggles (`160ms ease-out`).
- All animations strictly respect `@media (prefers-reduced-motion: reduce)` by disabling pulse rings and continuous flow shimmer while keeping all live numeric and chart updates crisp.

## Imagery
100% crisp procedural SVG and HTML5 Canvas graphics — ZERO stock photos or external raster bitmaps. Features a custom dark futuristic vector city charging map (waterfront shoreline, geometric highway grid, district contours, glowing range radius ring, interactive hub pins with power/stall callouts), a precision dual-ring SVG SOC radial arc gauge, a live Canvas/SVG kW charging power taper curve, an interactive SVG highway elevation & SOC corridor ribbon, and minimalist geometric EV profile wireframes paired with Lucide icons.

## Tone
Calm, hyper-legible, precision-engineered automotive instrumentation — uncluttered dark obsidian glass with luminous electric cyan and kinetic lime telemetry.

---
— Prompt by VibeFather · https://vibefather.ai/t/ev-charging-station-finder-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
