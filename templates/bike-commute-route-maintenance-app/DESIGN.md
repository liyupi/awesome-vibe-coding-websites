---
name: "Bike Commute & Maintenance Tracker App"
rounded: "full"
colors:
  anodized_carbon: "#0B0D10"
  machined_slate: "#14181F"
  recessed_graphite: "#1C222C"
  hairline_steel: "#27303E"
  signal_lime: "#B8FF2C"
  cyan_mist: "#38D9F5"
  safety_amber: "#FF9F1C"
  brake_crimson: "#FF4D5A"
  titanium_ink: "#F2F5F9"
  alloy_muted: "#93A0B4"
typography:
  display_headings_route_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_labels_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_readouts_psi_km_axis_ticks: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "8px base rhythm; mobile viewports use 16px outer padding with 16px vertical card gaps and 80px bottom clearance above the fixed tab bar; tablet and desktop viewports pair a fixed 248px left navigation rail with a 24px–32px padded max-w-[1280px] fluid main workspace and 20px grid gutters."
radius: "16px on primary instrument cards and drawers, 12px on nested metric tiles and buttons, 8px on segmented control buttons, and 9999px pill caps on route chips, status dots, and sliders."
---

# Bike Commute & Maintenance Tracker App — Design System

## Overview
A dark, tactile, precision-instrument mobile utility web app for urban bicycle commuters built for [BRAND]. It unifies an interactive SVG commute elevation profile and speed-zone telemetry chart, circular component wear lifecycle rings linked to live ride logging, a front-and-rear tire-pressure PSI/BAR calculator, and a weekly CO2 and transit-fare savings dashboard. Delivered as a true responsive three-breakpoint web application with a mobile bottom tab bar and an adaptive tablet/desktop left rail and split workspace — never wrapped inside a fake phone frame — with full localStorage persistence and optional synthesized Web Audio tactile feedback.

- Audience: Daily urban cyclists, bike commuters, mechanics, and e-bike riders who want fast, offline-ready route telemetry, drivetrain maintenance tracking, and accurate tire pressure guidance on mobile and desktop.
- Tone: Technical, calm, tactile, and utilitarian — crisp instrument labels, tabular numeric precision, zero social-feed clutter, and zero hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Anodized Carbon** `#0B0D10` — Primary full-viewport app canvas background
- **Machined Slate** `#14181F` — Elevated instrument cards, left navigation rail, and bottom tab bar surface
- **Recessed Graphite** `#1C222C` — Inset control wells, segmented switches, slider tracks, and hover surfaces
- **Hairline Steel** `#27303E` — 1px machined card borders, dividers, SVG gridlines, and inactive wear-ring tracks
- **Signal Lime** `#B8FF2C` — Primary telemetry stroke, active navigation highlight, healthy wear rings (<70%), and primary Log Commute button fill (paired with #0B0D10 dark ink)
- **Cyan Mist** `#38D9F5` — Elevation area gradient fill, cruise speed zone, wet-weather grip badge, and CO2 avoided telemetry accent
- **Safety Amber** `#FF9F1C` — Caution component wear ring (70%-89%), high-speed zone peaks, and transit-fare savings accent
- **Brake Crimson** `#FF4D5A` — Service-due wear ring (>=90%), steep climb grade markers (>5%), and pinch-flat floor warnings
- **Titanium Ink** `#F2F5F9` — Primary headings, active labels, and large tabular telemetry figures (WCAG AAA contrast on dark surfaces)
- **Alloy Muted** `#93A0B4` — Secondary captions, unit labels, axis ticks, and inactive tab icons (WCAG AA contrast >= 6.5:1)

## Typography
- **Display headings & route titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body copy, labels & controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Telemetry readouts, PSI, km & axis ticks** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: 8px base rhythm; mobile viewports use 16px outer padding with 16px vertical card gaps and 80px bottom clearance above the fixed tab bar; tablet and desktop viewports pair a fixed 248px left navigation rail with a 24px–32px padded max-w-[1280px] fluid main workspace and 20px grid gutters.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn precision SVG instrument graphics and Lucide iconography — no photographs, no stock bitmaps, and no fake hardware bezels. Key visual anchors include the interactive multi-layer SVG commute elevation and speed-zone chart with gradient area fills, four glowing circular SVG wear lifecycle rings, a clean technical SVG line-art commuter bicycle schematic with interactive component hotspots, dual semicircular SVG tire-pressure PSI/BAR gauges, and a 7-day SVG CO2 and fare-savings chart.

## Shapes
- Border radius: 16px on primary instrument cards and drawers, 12px on nested metric tiles and buttons, 8px on segmented control buttons, and 9999px pill caps on route chips, status dots, and sliders. (token: `full`)

## Components
- Adaptive Three-Breakpoint App Shell & Persistent Controls (Full-bleed viewport layout (100% width, min-h-screen on #0B0D10) with ZERO fake phone frame or bezel mockup. Mobile (< 768px): compact sticky 56px top bar (#11151B/95 with backdrop blur and 1px #27303E bottom border) containing brand emblem, bike badge, sound toggle, and '+ Log' pill, plus a fixed 68px bottom tab bar with 4 equal columns (>= 48px touch targets, safe-area bottom padding) and Signal Lime active pill indicator. Tablet & Desktop (>= 768px): persistent 248px left navigation rail (#11151B) with brand lockup, bike switcher card, vertical tab stack with active left-edge Signal Lime bar, full-width '+ Log Commute' CTA, unit toggle, and audio toggle; right side is a scrollable fluid workspace with 24px–32px padding and zero horizontal overflow at both 390px and 1440px.)
- Interactive Commute Elevation Profile & Speed Zone Chart (Hero Anchor) (Spans full width on mobile and 8 of 12 columns in the top split row on desktop (>= 1024px) inside a Machined Slate (#14181F) card with 1px Hairline Steel (#27303E) border, 20px padding, and a responsive SVG canvas (viewBox 800x260, minimum rendered height 210px on mobile and 270px on desktop). A persistent telemetry HUD readout bar directly above the SVG updates live as the user hovers, clicks, or touch-drags across the chart, showing exact Distance Mark, Elevation, Instant Speed, Road Grade %, and Segment Landmark (e.g., 'East Lock Bridge', 'North Wharf Climb').)
- At-a-Glance Component Wear Rings & Weekly Impact Rail (4 of 12 columns on desktop (>= 1024px) stacked vertically with 20px gap; full-width stacked cards on mobile (< 768px) with a clean 2x2 grid for the four wear rings so labels never wrap awkwardly at 390px.)
- Recent Commute Log & Quick Log Commute Drawer (Full-width Machined Slate card below the telemetry hero split; displays cleanly as a dense 6-column grid row on desktop and clean 2-line tactile mobile cards with zero horizontal scrolling on 390px viewports. Includes a subtle bottom footer line containing '[BRAND] Urban Cycling Instrument' and optional [CREDIT] link with generous clearance above the mobile tab bar.)
- Interactive Bicycle Component Schematic & Active Bike Banner (Full-width Machined Slate header card with a 2-column split on desktop (left: bike telemetry summary and quick bulk mileage test buttons '+15 km Commute' / '+100 km Week'; right: crisp horizontal SVG bicycle schematic viewBox 520x220). On mobile, stacks vertically with the SVG schematic scaling cleanly inside 100% card width.)
- Four Precision Component Wear Lifecycle Ring Cards (Responsive 2-column grid on tablet/desktop (20px gap) and full-width vertical stack on mobile, each card styled in Machined Slate (#14181F) with a recessed control footer bar (#1C222C) and >= 44px touch targets for every button.)

## Do's and Don'ts
- Don't: NEVER draw a fake phone frame, smartphone bezel, notch, status bar clock, or device mockup around the app — the browser viewport itself IS the responsive application.
- Don't: NEVER include hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or specific calendar dates anywhere in the UI, charts, ride logs, or service history; use relative recency ('Today · Morning', 'Yesterday', '2 days ago'), weekday names ('Mon'–'Sun'), rolling week numbers ('Wk 1'–'Wk 4'), and odometer readings only.
- Don't: NEVER use real bicycle manufacturer, cycling computer, drivetrain, tire, or GPS app brand names or trademarks anywhere in copy, bike profiles, or component lists.
- Don't: No backend, API calls, authentication, or external network requests of any kind; all mutations persist locally to localStorage with realistic pre-populated data on initial load.
- Don't: No CDN font links, no external script tags, no external hotlinked images, and no placeholder-image services; bundle all Fontsource fonts and Lucide icons locally.
- Don't: No source maps in production output (build.sourcemap = false), and keep relative asset paths via Vite base: './'.
- Don't: Every internal link must use hash routes (#/, #/maintenance, #/psi, #/impact) or relative file links (./index.html), never bare root paths that break under subpath hosting.
- Don't: Never hide visible sections with clip-path or zero opacity awaiting an IntersectionObserver; render the entire first screen immediately visible and honor prefers-reduced-motion.
- Don't: Never trigger Web Audio sound before the first user gesture, and always expose an accessible mute/unmute toggle in the persistent app header/rail.
- Don't: Ensure zero horizontal overflow and >= 44px touch targets across 390x844 mobile, 768x1024 tablet, and 1440x900 desktop viewports, with zero console errors.
- Don't: No mention of VibeFather or any competitor product anywhere in the built application except the optional [CREDIT] footer link.

## Motion
- Tactile press detent on all primary buttons and segmented toggles (scale(0.98) on pointer down with 120ms cubic-bezier(0.2, 0.8, 0.2, 1) recovery).
- Smooth SVG stroke-dashoffset transitions (480ms cubic-bezier(0.22, 1, 0.36, 1)) on the four component wear lifecycle rings and dual PSI semicircular pressure gauges whenever mileage logs or slider inputs change.
- Zero-lag pointer and touch scrubbing on the SVG elevation and speed-zone chart with a vertical laser hairline and synchronized floating telemetry badge.
- Slide-up bottom sheet on mobile and smooth right-side slide-over drawer on desktop (240ms ease-out) for the Log Commute composer and Add Component modal.
- All entrance and data transitions stay visible by default (never clip-path hidden) and collapse to instant state swaps under prefers-reduced-motion: reduce.

## Imagery
100% crisp code-drawn precision SVG instrument graphics and Lucide iconography — no photographs, no stock bitmaps, and no fake hardware bezels. Key visual anchors include the interactive multi-layer SVG commute elevation and speed-zone chart with gradient area fills, four glowing circular SVG wear lifecycle rings, a clean technical SVG line-art commuter bicycle schematic with interactive component hotspots, dual semicircular SVG tire-pressure PSI/BAR gauges, and a 7-day SVG CO2 and fare-savings chart.

## Tone
Technical, calm, tactile, and utilitarian — crisp instrument labels, tabular numeric precision, zero social-feed clutter, and zero hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/bike-commute-maintenance-tracker-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
