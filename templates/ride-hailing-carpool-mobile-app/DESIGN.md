---
name: "Ride-Hailing & Carpool Mobile App"
rounded: "full"
colors:
  obsidian_utility: "#0B0E11"
  porcelain_white: "#FFFFFF"
  cool_concrete_map: "#F2F4F7"
  block_slate: "#E4E8EE"
  canal_mist: "#D9E6F2"
  electric_emerald: "#10B981"
  deep_emerald_ink: "#047857"
  signal_cobalt: "#2563EB"
  steel_slate: "#596370"
  stark_grid_hairline: "#DCE1E8"
typography:
  display_route_headers_fare_figures: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_cards_driver_details: { family: "Inter", weights: [400, 500, 600, 700] }
  etas_plates_pins_coordinates: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Mobile inner horizontal padding 16px, compact 12px card stacking, bottom nav bar height 64px, minimum interactive touch target 44px x 44px. On desktop (>=1024px), a 1220px centered architectural showcase pairs a 380px live scenario dispatch rail beside a 402px x 820px crisp bordered mobile viewport separated by 40px gap."
radius: "Disciplined architectural geometry: 24px desktop viewport frame and top corners of expandable bottom sheets, 16px route and driver cards, 12px fare rows and carpool tiles, 999px map control pills and status badges."
---

# Ride-Hailing & Carpool Mobile App — Design System

## Overview
An interactive mobile-first urban ride-hailing and shared carpool app for [BRAND] operating across [CITY_ZONE]. Renders edge-to-edge on mobile (<=640px) with zero horizontal overflow and inside a sleek architectural framed mobile stage with live scenario dispatch controls on desktop (1440x900). Features a 100% code-drawn interactive SVG city street map with animated nearby vehicles and glowing electric emerald route polyline, pickup/dropoff quick presets, an expandable bottom sheet comparing Eco / Comfort / Carpool fares and ETAs, a live driver-matched tracking state with animated approaching vehicle, and an interactive trip safety share toggle.

- Audience: Daily city commuters, transit riders, and eco-conscious passengers comparing instant solo EV rides and shared neighborhood carpools on mobile.
- Tone: Ultra-clear, calm, disciplined monochrome utility with razor-sharp typography, tactile physics, and trustworthy safety ergonomics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Utility** `#0B0E11` — Primary headings, active tier selection border/fill, primary CTA button, and boarding PIN banner
- **Porcelain White** `#FFFFFF` — Bottom sheet deck, route input card, fare rows, driver card, and desktop scenario card surfaces
- **Cool Concrete Map** `#F2F4F7` — Crisp architectural street map canvas and subtle desktop showcase ground
- **Block Slate** `#E4E8EE` — Architectural city block footprints and secondary surface pills
- **Canal Mist** `#D9E6F2` — Stylized harbor canal waterway geometry on the vector city map
- **Electric Emerald** `#10B981` — Signature animated route polyline, live approaching vehicle beacon, active safety badge, and Eco savings highlight
- **Deep Emerald Ink** `#047857` — WCAG AA emerald text on white/light surfaces for ETAs, savings percentages, and status pills
- **Signal Cobalt** `#2563EB` — Carpool co-rider pickup waypoint marker, transit station pins, and verified safety shield accent
- **Steel Slate** `#596370` — Secondary labels, distances, vehicle plate metadata, and quiet helper copy
- **Stark Grid Hairline** `#DCE1E8` — Crisp 1px structural dividers, map road edges, and bottom sheet borders

## Typography
- **Display, Route Headers & Fare Figures** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls, Cards & Driver Details** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **ETAs, Plates, PINs & Coordinates** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Mobile inner horizontal padding 16px, compact 12px card stacking, bottom nav bar height 64px, minimum interactive touch target 44px x 44px. On desktop (>=1024px), a 1220px centered architectural showcase pairs a 380px live scenario dispatch rail beside a 402px x 820px crisp bordered mobile viewport separated by 40px gap.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn crisp vector graphics with zero external map tile or stock image calls: full interactive multi-layer architectural SVG city street map (major avenues, block footprints, canal waterway, green park parcels, 5 clickable fictional landmarks, animated top-down geometric EV silhouettes with directional headlights, pickup circle and dropoff square markers, and glowing Electric Emerald route polyline), custom geometric EV side-profile icons for Eco / Comfort / Carpool tiers, and clean geometric illustrated avatar medallions for matched drivers and carpool co-riders.

## Shapes
- Border radius: Disciplined architectural geometry: 24px desktop viewport frame and top corners of expandable bottom sheets, 16px route and driver cards, 12px fare rows and carpool tiles, 999px map control pills and status badges. (token: `full`)

## Components
- Dual-Stage Mobile Shell & Desktop Dispatch Rail (On <=640px: block w-full min-h-dvh bg-[#F2F4F7] overflow-x-hidden. On >=1024px: min-h-screen w-full bg-[#ECEFF3] subtle architectural grid pattern, centered flex container (max-w-[1160px] mx-auto px-8 py-6 items-center justify-center gap-10) holding the left 380px scenario panel and right 402px x 820px interactive mobile viewport.)
- Interactive Vector City Street Map Canvas (Top 48%–62% of the mobile viewport height (expands smoothly when the bottom sheet toggles to Peek mode), full-width crisp interactive SVG with pan/zoom transform controls and clickable landmark nodes.)
- Floating Pickup & Dropoff Preset Bar (Floating rounded-[16px] white card (mx-3 mt-3 p-3, 1px #DCE1E8 border, subtle shadow) with stacked origin/destination rows, right-aligned swap button (44px tap target), and a clean horizontal preset chip strip below.)
- Expandable Eco, Comfort & Carpool Fare Bottom Sheet (Anchored bottom sheet rounded-t-[24px] bg-white border-t border-[#DCE1E8] with scrollable tier stack, sticky payment + obsidian CTA bar, and persistent 64px 4-tab bottom navigation bar.)
- Approaching Driver Vector Map Stage (Upper 50% of the mobile viewport showing focused vector street grid, emerald route line, animated EV beacon with pulsing arrival ring, and floating phase simulator chip.)
- Matched Driver, Vehicle & Boarding PIN Card (Structured monochrome card inside the bottom tracking sheet with 1px stark-grid hairline dividers, clear two-column vehicle/plate lockup, and wrapping quick-message pills.)

## Do's and Don'ts
- Don't: Never mention or display any real ride-hailing, carpool, mapping, navigation, or automotive brand names or logos (no real mobility platforms, no real map providers, no real car manufacturers).
- Don't: Never draw a recognizable commercial smartphone hardware bezel, camera notch, dynamic island, side buttons, or branded OS signal/battery bar around the desktop showcase frame — use a clean architectural rounded viewport frame only.
- Don't: Never allow horizontal overflow at 390x844 mobile or leave desktop framing visible on <=640px screens; <=640px must be 100% edge-to-edge native mobile app layout.
- Don't: Never display calendar dates, months, or years anywhere on the frontend UI — use relative time labels only (Now, Today, Yesterday, In 8 min, Earlier This Week).
- Don't: Never load external map tiles, third-party APIs, stock images, or CDN font/script tags; keep 100% of map geometry, vehicles, icons, and fonts bundled locally.
- Don't: Never emit source maps in production build (build.sourcemap: false) or use absolute root asset URLs (always set base: './').
- Don't: Never hide visible page content with opacity: 0 or clip-path waiting for IntersectionObserver triggers; every visible section must render immediately by default.
- Don't: Never use VibeFather inside app copy or variable defaults (only the subtle optional [CREDIT] link in the drawer footer).

## Motion
- Continuous smooth SVG vehicle gliding along street vectors for 5 nearby idle cars and deterministic progress interpolation along the Electric Emerald route polyline when a driver is matched (gracefully paused under prefers-reduced-motion).
- Animated flowing dash pulse along the Electric Emerald SVG route polyline (stroke-dashoffset glide, 1.8s linear infinite) highlighting active travel direction from pickup to dropoff.
- Smooth bottom-sheet height expansion/collapse (260ms cubic-bezier(0.16, 1, 0.3, 1)) between peek view (map dominant) and expanded fare breakdown view.
- Crisp 150ms active press detent (scale 0.98) on fare tier cards, route preset chips, and dispatch buttons.

## Imagery
100% pure code-drawn crisp vector graphics with zero external map tile or stock image calls: full interactive multi-layer architectural SVG city street map (major avenues, block footprints, canal waterway, green park parcels, 5 clickable fictional landmarks, animated top-down geometric EV silhouettes with directional headlights, pickup circle and dropoff square markers, and glowing Electric Emerald route polyline), custom geometric EV side-profile icons for Eco / Comfort / Carpool tiers, and clean geometric illustrated avatar medallions for matched drivers and carpool co-riders.

## Tone
Ultra-clear, calm, disciplined monochrome utility with razor-sharp typography, tactile physics, and trustworthy safety ergonomics.

---
— Prompt by VibeFather · https://vibefather.ai/t/ride-hailing-carpool-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
