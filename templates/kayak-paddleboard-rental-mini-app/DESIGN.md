---
name: "Kayak Paddleboard Rental Mini-App"
rounded: "full"
colors:
  sunlit_sea_salt_mist: "#EFF6FA"
  frosted_sailcloth_glass: "#FFFFFF"
  sheltered_lagoon_wash: "#DCEEF7"
  deep_harbor_navy: "#0C2340"
  maritime_slate_fog: "#486581"
  sunlit_cove_azure: "#0077B6"
  calm_tidewater_teal: "#0D9488"
  signal_buoy_orange: "#F26419"
typography:
  boatyard_wordmark_screen_headings_pier_names_and_rental_summary_totals: { family: "Space Grotesk", weights: [500, 600, 700] }
  route_descriptions_gear_options_safety_waiver_points_and_helper_notes: { family: "Inter", weights: [400, 500, 600] }
  wind_knots_water_temperature_live_paddle_stopwatch_digits_hourly_rates_and_locker_pins: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Crisp 4px maritime instrument rhythm inside the 390px viewport: 16px horizontal screen gutters, 12px vertical card spacing, 14px card internal padding, and >=44px tap targets on every harbor pier marker, craft card, vest size chip, waiver toggle, timer button, and bottom nav tab. On desktop (>640px), spacious 40px viewport padding centering a 410px harbor telemetry rail and a 390px minimalist mobile viewport shell separated by 52px."
radius: "20px on frosted telemetry cards and timer compass panel, 14px on craft picker tiles and gear chips, 9999px on wind/water safety badges, duration pills, and waiver switches, and 36px clean outer corner radius on the desktop architectural mobile container."
---

# Kayak Paddleboard Rental Mini-App — Design System

## Overview
Build [BRAND], a mobile-first waterfront kayak and stand-up paddleboard hourly rental mini-app operating at [HARBOR_ZONE] with harbor lead [DOCK_MASTER], offering [SOLO_RATE] single kayaks and [TANDEM_RATE] tandem kayaks. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer frame; on desktop (>640px) it presents a clean minimalist framed interactive mobile viewport alongside a synchronized harbor telemetry rail. All selected launch piers, hourly craft and drybag/life-vest gear configurations, signed digital safety waivers, and active paddle timer sessions persist to localStorage with zero external network calls.

- Audience: Weekend kayakers and paddleboarders renting gear right from the pier, coastal resort guests checking calm water conditions, and waterfront rental operators.
- Tone: Sunlit nautical, crisp frosted daylight, maritime clarity, reassuring safety craft and effortless coastal energy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Sea-Salt Mist** `#EFF6FA` — Primary airy frosted-daylight maritime background inside the mobile viewport
- **Frosted Sailcloth Glass** `#FFFFFF` — Translucent daylight frosted glass cards, telemetry strips, gear tiles, and pass overlays (86–95% opacity)
- **Sheltered Lagoon Wash** `#DCEEF7` — Desktop architectural studio backdrop, harbor chart water fill, and soft daylight pills
- **Deep Harbor Navy** `#0C2340` — Primary Space Grotesk headings, timer numerals, active navigation labels, and WCAG AAA body text
- **Maritime Slate Fog** `#486581` — Secondary route distances, gear descriptions, tide hints, and inactive tab labels
- **Sunlit Cove Azure** `#0077B6` — Primary craft selection rims, active harbor route polylines, timer progress arc, and main CTAs
- **Calm Tidewater Teal** `#0D9488` — Live Green-Flag Safe-to-Paddle safety badge, sheltered cove indicators, and signed waiver checkmarks
- **Signal Buoy Orange** `#F26419` — High-visibility life-vest badges, active launch pier marker, live timer beacon, and dock return alerts

## Typography
- **Boatyard wordmark, screen headings, pier names, and rental summary totals** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Route descriptions, gear options, safety waiver points, and helper notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Wind knots, water temperature, live paddle stopwatch digits, hourly rates, and locker PINs** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp 4px maritime instrument rhythm inside the 390px viewport: 16px horizontal screen gutters, 12px vertical card spacing, 14px card internal padding, and >=44px tap targets on every harbor pier marker, craft card, vest size chip, waiver toggle, timer button, and bottom nav tab. On desktop (>640px), spacious 40px viewport padding centering a 410px harbor telemetry rail and a 390px minimalist mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn nautical SVG vector charts, craft silhouettes, and Lucide icons with zero external image fetches. Includes a minimalist wave-and-cleat SVG emblem for [BRAND], a detailed interactive top-down SVG Harbor Launch Map with shoreline contours, depth rings, 3 clickable wooden piers, channel buoys, animated dashed paddle routes, and a live wind-direction vane, 4 crisp top-down SVG watercraft illustrations (Solo Touring Kayak, Tandem Harbor Kayak, Bamboo All-Round SUP, Clear-Hull Kayak), a vector cursive waiver signature stamp, a circular nautical compass SVG Paddle Timer dial, and a deterministic SVG Dock Return QR pass.

## Shapes
- Border radius: 20px on frosted telemetry cards and timer compass panel, 14px on craft picker tiles and gear chips, 9999px on wind/water safety badges, duration pills, and waiver switches, and 36px clean outer corner radius on the desktop architectural mobile container. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with sticky 58px frosted daylight header, independently scrollable screen area, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting inside 1440x900.)
- Sticky Nautical Top Bar & Live Wind/Water Badge (58px sticky frosted header (bg-white/86 backdrop-blur-md border-b border-[#0C2340]/8) with crisp JetBrains Mono telemetry and zero wrap at 390px.)
- Interactive Harbor Launch Map & Water Safety Telemetry (#/harbor) (Frosted telemetry banner, 220px interactive nautical SVG harbor chart with clickable pier pins, horizontal pier pills, and selected launch summary card.)
- Single/Tandem Kayak, SUP & Drybag/Life-Vest Gear Picker (#/fleet) (Duration pill bar, 4 selectable frosted craft cards with top-down SVG hulls, compact vest-size chips and drybag add-on grid, and sticky-feeling itemized total CTA.)
- Digital Safety Waiver & Dock Unlock Gate (#/waiver) (Booking recap strip, >=44px checklist toggle rows, prominent digital waiver switch, interactive signature stamp box, and high-contrast launch CTA.)
- Active Paddle Timer & Dock Return Pass (#/timer) (Centered 210px nautical SVG compass timer dial, crisp 2-button + full-width return control cluster, frosted QR Dock Pass card, and completed trips ledger above the bottom bar.)

## Do's and Don'ts
- Don't: Do NOT use any real kayak or SUP manufacturers, outdoor retail brands, harbor authorities, or commercial super-app names; keep every dock, pier, craft, and captain 100% fictional.
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, specific calendar dates, or copyright years anywhere in the UI (use strictly relative labels such as 'Now', '+2 hrs', 'Sunset Drift', 'Verified Today', '00:18:42 Elapsed').
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Clicking a launch pier on the interactive SVG Harbor Launch Map smoothly animates its dashed Cove Azure route line and pulses the Signal Buoy Orange pier pin over 220ms.
- Switching relative forecast windows (Now / +2 hrs / Sunset Drift) rotates the nautical SVG wind vane arrow and smoothly updates wind/tide numbers in 200ms.
- Toggling craft selection or drybag add-ons gives a crisp 150ms tactile border snap and updates the itemized total immediately.
- Signing the digital safety waiver draws a clean animated vector signature stroke over 350ms and flips the lock pill to Tidewater Teal.
- All transitions, compass pulses, and signature strokes respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn nautical SVG vector charts, craft silhouettes, and Lucide icons with zero external image fetches. Includes a minimalist wave-and-cleat SVG emblem for [BRAND], a detailed interactive top-down SVG Harbor Launch Map with shoreline contours, depth rings, 3 clickable wooden piers, channel buoys, animated dashed paddle routes, and a live wind-direction vane, 4 crisp top-down SVG watercraft illustrations (Solo Touring Kayak, Tandem Harbor Kayak, Bamboo All-Round SUP, Clear-Hull Kayak), a vector cursive waiver signature stamp, a circular nautical compass SVG Paddle Timer dial, and a deterministic SVG Dock Return QR pass.

## Tone
Sunlit nautical, crisp frosted daylight, maritime clarity, reassuring safety craft and effortless coastal energy.

---
— Prompt by VibeFather · https://vibefather.ai/t/kayak-paddleboard-rental-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
