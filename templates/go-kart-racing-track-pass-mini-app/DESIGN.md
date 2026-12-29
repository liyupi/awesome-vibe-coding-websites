---
name: "Go-Kart Racing Track Pass Mini-App"
rounded: "full"
colors:
  carbon_pit_obsidian: "#07090D"
  tactical_chassis: "#10141C"
  pitwall_slate: "#19202D"
  carbon_hairline: "#273245"
  telemetry_white: "#F4F7FA"
  pit_comms_steel: "#8E9BB0"
  electric_volt_lime: "#C6FF00"
  boost_telemetry_cyan: "#00E5FF"
  braking_delta_crimson: "#FF3B5C"
typography:
  brand_mark_screen_titles_kart_class_headers_and_primary_action_cta_buttons: { family: "Space Grotesk", weights: [500, 600, 700] }
  corner_coaching_hints_heat_rules_pass_perks_and_safety_pit_briefing_copy: { family: "Inter", weights: [400, 500, 600] }
  live_lap_stopwatch_34_812s_corner_speeds_62_km_h_lateral_g_force_sector_deltas_and_pass_ids: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Crisp 4px tactical grid inside the 390px viewport: 16px horizontal padding, 12px vertical card cadence, 14px internal telemetry card padding, and >=44px touch targets on every corner hotspot, class toggle, heat slot tile, helmet size button, driver stepper, and bottom tab. On desktop (>640px), generous 40px breathing room centering a 410px synchronized race-control overview rail and a 390px clean dark architectural mobile viewport shell separated by 52px."
radius: "18px on tactical telemetry cards and the digital group race pass, 12px on heat slot buttons, leaderboard rows, and helmet preset tiles, 9999px on volt status chips, sector tags, and class capsules, and 34px clean outer corner radius on the desktop architectural mobile shell."
---

# Go-Kart Racing Track Pass Mini-App — Design System

## Overview
Build [BRAND], a mobile-first indoor electric go-kart track heat booking and live telemetry lap-timer mini-program at [ARENA_BAY], featuring [KART_CLASS] karts from [HEAT_PRICE] per 12-lap heat and a benchmark [TRACK_RECORD] circuit record. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist dark architectural mobile viewport showcase beside a synchronized pitwall telemetry overview rail. Core workflows include an interactive vector SVG circuit map with tappable corner speed telemetry and live simulated lap timer, a relative heat session slot picker with grid seat availability, a personal-best vs track-record sector delta leaderboard, and a helmet-size preset & group race pass builder generating a deterministic SVG QR check-in ticket — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Weekend racers and friend groups booking indoor electric kart heats, motorsport venues modernizing mobile pit check-in, and dark tactical-esports UI builders.
- Tone: Tactical esports race control meets electric volt fintech: carbon-obsidian precision, razor-sharp tabular telemetry, neon lime speed signals, zero clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Carbon Pit Obsidian** `#07090D` — Primary dark tactical-esports background for the mobile canvas and desktop stage
- **Tactical Chassis** `#10141C` — Elevated surface for the SVG circuit module, heat slot cards, leaderboard rows, and pass card
- **Pitwall Slate** `#19202D` — Secondary interactive cells, helmet size buttons, recessed telemetry bars, and inactive chips
- **Carbon Hairline** `#273245` — Crisp 1px tactical panel borders, corner crosshair ticks, and sector split dividers
- **Telemetry White** `#F4F7FA` — Primary headlines, lap times, corner speeds, and WCAG AAA dark-mode body text
- **Pit Comms Steel** `#8E9BB0` — Secondary metadata, kart specs, sector legends, and inactive bottom-nav labels
- **Electric Volt Lime** `#C6FF00` — Primary race CTAs, active navigation highlight, fastest sector indicator, and live kart telemetry beacon
- **Boost Telemetry Cyan** `#00E5FF` — Torque boost straightaways, 48V class chips, open grid counters, and active corner trajectory glow
- **Braking Delta Crimson** `#FF3B5C` — Heavy braking markers, positive slower lap deltas (+0.622s), and sold-out heat warning badges

## Typography
- **Brand mark, screen titles, kart class headers, and primary action CTA buttons** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Corner coaching hints, heat rules, pass perks, and safety pit briefing copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live lap stopwatch (34.812s), corner speeds (62 km/h), lateral G-force, sector deltas, and pass IDs** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp 4px tactical grid inside the 390px viewport: 16px horizontal padding, 12px vertical card cadence, 14px internal telemetry card padding, and >=44px touch targets on every corner hotspot, class toggle, heat slot tile, helmet size button, driver stepper, and bottom tab. On desktop (>640px), generous 40px breathing room centering a 410px synchronized race-control overview rail and a 390px clean dark architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn tactical dark-mode SVG vector art and Lucide icons with zero external image fetches. Includes a geometric chevron-lightning emblem for [BRAND], a precision multi-sector SVG indoor electric go-kart circuit map with color-coded S1/S2/S3 track ribbon, torque boost zones, start/finish gantry line, 7 interactive corner speed markers, and animated hot-lap telemetry dot, horizontal sector-delta comparison bars, minimalist vector helmet-fit silhouettes, and a deterministic SVG pit-gate check-in QR matrix.

## Shapes
- Border radius: 18px on tactical telemetry cards and the digital group race pass, 12px on heat slot buttons, leaderboard rows, and helmet preset tiles, 9999px on volt status chips, sector tags, and class capsules, and 34px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Pitwall Showcase (Mobile <=640px: full-viewport flex column with sticky 58px dark telemetry header, independently scrollable main pane, and fixed 68px bottom navigation dock. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting within 1440x900.)
- Sticky Pitwall Header & Live Track Record Chip (58px sticky header (bg-[#07090D]/92 backdrop-blur-md border-b border-[#273245]) with crisp monospace record badge and zero text wrapping at 390px.)
- Interactive Vector Circuit Map & Corner Telemetry (#/track) (Compact 248px dark technical SVG circuit stage with sector legend pills, 4-tile monospace telemetry grid, interactive hot-lap timer strip, and volt CTA.)
- Heat Session Slot Picker & Electric Kart Class (#/heats) (2-pill kart class switcher, 2-column >=56px heat slot cards with tabular seat bars, inline driver quantity stepper, and high-contrast volt action button.)
- Personal Best vs Track-Record Delta Leaderboard (#/timing) (Top dual-KPI comparison banner, 3-bar horizontal sector delta telemetry chart, class filter capsules, and dense tabular leaderboard rows with zero wrapping at 390px.)
- Helmet-Size Preset & Digital Group Race Pass (#/pass) (5-button helmet-size tactile strip, 2 toggleable gear add-on pills, 3-tier pass pack cards, confirm button, and high-contrast carbon/volt QR pass ticket.)

## Do's and Don'ts
- Don't: Do NOT use any real go-kart franchises, motorsport series trademarks, Formula branding, or real helmet/kart hardware brands; keep every circuit, kart class, and driver 100% fictional.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand silhouette on the desktop showcase container; keep desktop framing a clean minimalist dark architectural viewport shell, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (use strictly relative labels like 'Next Heat · In 15m', 'Today 18:30', 'Tomorrow 14:00').
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Tapping any of the 7 apex corner markers on the SVG circuit map pulses a sharp Electric Volt Lime beacon in 180ms and slides the corner speed/G-force readout smoothly.
- Running the Live Hot-Lap Simulator animates a glowing volt telemetry dot continuously around the SVG circuit spline while incrementing a tabular JetBrains Mono stopwatch and updating live sector S1/S2/S3 splits.
- Switching between 48V Volt Pro and 36V Sprint kart classes smoothly updates heat speeds, available grid bars, and pass totals in 200ms.
- Selecting a helmet size preset or group pass tier flashes a crisp Volt Lime active border and updates the pass preview card in 180ms.
- All animated kart telemetry beacons and stopwatch pulses strictly respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn tactical dark-mode SVG vector art and Lucide icons with zero external image fetches. Includes a geometric chevron-lightning emblem for [BRAND], a precision multi-sector SVG indoor electric go-kart circuit map with color-coded S1/S2/S3 track ribbon, torque boost zones, start/finish gantry line, 7 interactive corner speed markers, and animated hot-lap telemetry dot, horizontal sector-delta comparison bars, minimalist vector helmet-fit silhouettes, and a deterministic SVG pit-gate check-in QR matrix.

## Tone
Tactical esports race control meets electric volt fintech: carbon-obsidian precision, razor-sharp tabular telemetry, neon lime speed signals, zero clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/go-kart-racing-track-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
