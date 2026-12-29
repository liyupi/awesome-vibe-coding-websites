---
name: "EV Smart Car Remote-Key Mobile App"
rounded: "none"
colors:
  cockpit_void: "#07090D"
  matte_graphite: "#0D1017"
  machined_carbon: "#141923"
  anodized_seam: "#232B3A"
  charge_emerald: "#10B981"
  arctic_airflow: "#38BDF8"
  thermal_amber: "#F59E0B"
  sentry_crimson: "#F43F5E"
  brushed_silver: "#F1F5F9"
  titanium_muted: "#8B97AB"
typography:
  display: { family: "Space Grotesk", weights: [500, 600, 700] }
  body: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Precision mobile cockpit grid inside the app (16px horizontal padding, 12px card rhythm, >=44px touch targets for every hardware button, stepper, and tab); 32px desktop showcase spacing between the framed mobile viewport and the companion scenario panel."
radius: "36px minimalist anodized desktop frame corners (0px edge-to-edge full-bleed on mobile <=640px), 20px for major vehicle stage and telemetry panels, 14px for hardware action buttons, 9999px for status pills and arc handles."
---

# EV Smart Car Remote-Key Mobile App — Design System

## Overview
An interactive mobile-first electric vehicle remote key, climate pre-conditioning, charging dial, and sentry telemetry companion app for [BRAND] ([VEHICLE_MODEL], nicknamed [VEHICLE_NICKNAME] for driver [DRIVER_NAME]). Renders edge-to-edge on mobile screens and inside a sleek matte-graphite framed showcase stage with live scenario presets on desktop.

- Audience: Electric vehicle owners controlling their car remotely from a phone, and automotive UX teams or developers building connected-vehicle mobile apps.
- Tone: Machined industrial precision, calm matte cockpit control, crisp tabular telemetry; terse hardware labels, zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cockpit Void** `#07090D` — Desktop studio showcase background
- **Matte Graphite** `#0D1017` — Primary mobile app canvas surface
- **Machined Carbon** `#141923` — Elevated hardware control cards, telemetry tiles, and bottom sheets
- **Anodized Seam** `#232B3A` — 1px hairline dividers, inactive dial tracks, and desktop frame rim
- **Charge Emerald** `#10B981` — Battery state-of-charge arc, BLE key active dot, and power flow highlights
- **Arctic Airflow** `#38BDF8` — Cooling cabin airflow streams, vent glow, and defrost cues
- **Thermal Amber** `#F59E0B` — Heated cabin airflow, seat warmer bars, and ajar lid caution indicators
- **Sentry Crimson** `#F43F5E` — Perimeter alert pulse, security recording badge, and urgent indicator
- **Brushed Silver** `#F1F5F9` — Primary typography, numeric readouts, and active icon fills
- **Titanium Muted** `#8B97AB` — Secondary labels, pressure units, and inactive navigation captions

## Typography
- **display** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **body** — IBM Plex Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Precision mobile cockpit grid inside the app (16px horizontal padding, 12px card rhythm, >=44px touch targets for every hardware button, stepper, and tab); 32px desktop showcase spacing between the framed mobile viewport and the companion scenario panel.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn multi-layered SVG graphics: abstract faceted top-down electric concept fastback silhouette (not resembling any patented real-world car), animated cabin HVAC cutaway with dynamic airflow paths, interactive radial charge-limit arc dial, trip efficiency telemetry sparkline chart, and a 4-camera top-down sentry perimeter radar HUD. Zero external images or network requests.

## Shapes
- Border radius: 36px minimalist anodized desktop frame corners (0px edge-to-edge full-bleed on mobile <=640px), 20px for major vehicle stage and telemetry panels, 14px for hardware action buttons, 9999px for status pills and arc handles. (token: `none`)

## Components
- Responsive Dual-Stage Cockpit Shell (Mobile <=640px: flex column h-[100dvh] w-full overflow-x-hidden bg-[#0D1017] with sticky 58px cockpit top bar, scrollable main area, and fixed 68px bottom tab bar. Desktop >640px: centered flex showcase min-h-screen items-center justify-center gap-10 px-8 py-6.)
- Sculptural Top-Down Vehicle Stage & Remote Key (Controls Tab — Default) (Vertical cockpit flow inside mobile viewport: live location & battery bar, 300px tall interactive SVG vehicle stage with floating corner PSI badges and status toast pill, 4-column anodized icon button row (>=52px height), 2x2 tactile hardware toggle grid, and compact digital-key status card.)
- Dual-Zone Climate Pre-Conditioning & Airflow Deck (Climate Tab) (220px tall SVG cabin airflow cutaway card at top, master power + sync strip, 2-column Driver/Passenger temperature control decks, 4-seat warmer bar, and 3-pill cabin preset selector.)
- Radial Charge Limit Arc Dial & Trip Efficiency Telemetry (Charge Tab) (Full-width radial dial hero card (~265px tall), compact power-action & amp slider control panel, off-peak toggle card, and bottom SVG trip telemetry chart card.)
- Sentry Perimeter Monitor & Alert Feed (Sentry Tab) (220px SVG perimeter radar HUD card with 4 camera selector pills, armed toggles row, stacked event cards (>=56px touch rows), and a spring slide-up Incident Inspector sheet inside the mobile shell.)

## Do's and Don'ts
- Don't: Never mention or imitate any real automaker, EV brand, model name, badge, or patented vehicle body silhouette anywhere in code, copy, or SVG paths.
- Don't: No trademarked commercial smartphone hardware frames, camera islands, side buttons, or fake proprietary OS status bars on desktop — keep the desktop frame a sleek minimalist anodized studio viewport enclosure.
- Don't: No outer frame, bezel, or padding on mobile viewports (<=640px): mobile must render edge-to-edge native full-bleed with zero horizontal overflow at 390x844.
- Don't: No calendar dates or years anywhere in visible UI copy (use timeless relative phrases such as '12 min ago', 'Today 09:15', 'Ready by 07:30', or 'Last Trip').
- Don't: No backend, no external API calls, no remote video/image URLs, and no CDN fonts.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty initial states: pre-populate realistic parked telemetry, active battery SoC, climate presets, trip efficiency series, and 3 sentry events on first load.
- Don't: Never hide visible sections with clip-path or opacity:0 waiting on IntersectionObserver; all content renders immediately visible and respects prefers-reduced-motion.
- Don't: No mention of VibeFather or any competitor product inside the site copy except the optional [CREDIT] footer link.

## Motion
- Animated LED headlight and taillight dual-bar light sweeps directly on the top-down SVG vehicle whenever locking, unlocking, or triggering Flash Lights.
- Continuous curved SVG stroke-dashoffset cabin airflow streamlines that dynamically shift color from Arctic Airflow (#38BDF8) to Thermal Amber (#F59E0B) and adjust velocity with climate state.
- Smooth interactive pointer/touch dragging on the radial SVG charge-limit arc dial with live numeric interpolation for projected range and completion ETA.
- Gentle rotating emerald/crimson sentry perimeter radar sweep and 260ms spring-eased bottom sheet drawers for incident clip inspection.
- All continuous loops and glow sweeps settle cleanly to static precision states under prefers-reduced-motion: reduce.

## Imagery
100% original code-drawn multi-layered SVG graphics: abstract faceted top-down electric concept fastback silhouette (not resembling any patented real-world car), animated cabin HVAC cutaway with dynamic airflow paths, interactive radial charge-limit arc dial, trip efficiency telemetry sparkline chart, and a 4-camera top-down sentry perimeter radar HUD. Zero external images or network requests.

## Tone
Machined industrial precision, calm matte cockpit control, crisp tabular telemetry; terse hardware labels, zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/ev-smart-car-remote-key-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
