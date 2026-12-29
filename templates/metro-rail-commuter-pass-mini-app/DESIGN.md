---
name: "Metro Rail Commuter Pass Mini-App"
rounded: "full"
colors:
  alpine_rail_porcelain: "#F3F5F7"
  frosted_ceramic_white: "#FFFFFF"
  swiss_signal_ink: "#11161D"
  platform_slate: "#586575"
  signal_vermilion: "#E5322D"
  harbor_cobalt: "#175CD3"
  ring_emerald: "#0E9F6E"
  peak_amber: "#D97706"
typography:
  swiss_station_signage_screen_titles_line_badges_and_pass_brand_wordmark: { family: "Space Grotesk", weights: [500, 600, 700] }
  route_instructions_transfer_steps_pass_settings_and_trip_summaries: { family: "Inter", weights: [400, 500, 600] }
  live_next_train_countdowns_platform_numbers_car_load_percentages_pass_balance_and_fare_cap_savings: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Strict 4px Swiss typographic grid inside the 390px mobile viewport: 16px side gutters, 10px–12px card rhythm, 14px card inner padding, crisp 1px structural divider rules, and >=44px touch targets on every station pill, train card, map node, brightness toggle, and bottom nav tab. On desktop (>640px), generous 36px viewport padding centering a 410px synchronized transit overview rail and a 390px minimalist architectural mobile viewport shell separated by 52px."
radius: "16px on frosted arrival cards and transfer summary panels, 12px on 6-car crowding boxes and quick top-up chips, 9999px on line pills, countdown badges, and direction toggles, 20px on the digital NFC/QR commuter pass card, and 36px crisp outer corner radius on the desktop architectural mobile shell."
---

# Metro Rail Commuter Pass Mini-App — Design System

## Overview
Build [BRAND], a mobile-first city metro and commuter rail live arrival, 6-car crowding meter, interactive interchange map, and digital NFC/QR commuter pass mini-app for [NETWORK_CITY], anchored at [HOME_STATION] with [PASS_TIER] fare-cap benefits and [BASE_FARE] standard trips. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it presents a clean minimalist architectural mobile viewport shell paired with a synchronized Swiss transit overview rail. Live countdown timers, pinned stations, transfer selections, Gate Brightness Boost, simulated gate taps, pass top-ups, and monthly fare-cap progress all persist in localStorage with zero backend calls.

- Audience: Daily city metro and rail commuters checking next-train crowding and gate QR passes, civic mobility teams prototyping transit mini-programs, and Swiss-grid UI designers.
- Tone: Swiss transit precision, bright frosted daylight, calm architectural clarity, razor-sharp typographic hierarchy, effortless under motion.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alpine Rail Porcelain** `#F3F5F7` — Primary frosted-daylight mobile canvas and Swiss architectural studio backdrop
- **Frosted Ceramic White** `#FFFFFF` — Translucent daylight frosted schedule cards, schematic frame, and ultra-bright QR gate pass surface
- **Swiss Signal Ink** `#11161D` — Primary headings, station names, tabular countdown numerals, and WCAG AAA body text
- **Platform Slate** `#586575` — Secondary platform numbers, headways, transfer walk hints, and inactive tab labels
- **Signal Vermilion** `#E5322D` — M1 Harbor Line identity, packed-car density indicator, live departure beacon, and Swiss graphic accent
- **Harbor Cobalt** `#175CD3` — M2 Commuter Rail Express line identity, primary interactive CTA buttons, and active station highlights
- **Ring Emerald** `#0E9F6E` — M3 Civic Loop line identity, open-seat train cars, on-time service indicator, and fare-cap savings bar
- **Peak Amber** `#D97706` — Moderate-crowding train car bars, transfer alert pills, and peak-hour headway tags

## Typography
- **Swiss station signage, screen titles, line badges, and pass brand wordmark** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Route instructions, transfer steps, pass settings, and trip summaries** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live next-train countdowns, platform numbers, car load percentages, pass balance, and fare-cap savings** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Strict 4px Swiss typographic grid inside the 390px mobile viewport: 16px side gutters, 10px–12px card rhythm, 14px card inner padding, crisp 1px structural divider rules, and >=44px touch targets on every station pill, train card, map node, brightness toggle, and bottom nav tab. On desktop (>640px), generous 36px viewport padding centering a 410px synchronized transit overview rail and a 390px minimalist architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn Swiss geometric vector SVG graphics and Lucide icons with zero external image fetches. Includes a crisp circular pulse-rail emblem for [BRAND], a 6-car schematic train crowding SVG diagram with color-coded cabin fill bars and escalator marker, an interactive 3-line octagonal SVG city metro interchange schematic with 10 clickable stations and double-ring transfer hubs, a deterministic high-contrast SVG gate QR matrix with animated NFC arcs, and a clean Swiss SVG weekday commute bar chart.

## Shapes
- Border radius: 16px on frosted arrival cards and transfer summary panels, 12px on 6-car crowding boxes and quick top-up chips, 9999px on line pills, countdown badges, and direction toggles, 20px on the digital NFC/QR commuter pass card, and 36px crisp outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with 58px sticky frosted top bar, independently scrollable view area, and 68px fixed frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably inside 1440x900.)
- Sticky Swiss Transit Top Bar & Service Pulse Pill (58px sticky frosted header (bg-white/90 backdrop-blur-md border-b border-[#11161D]/10) with razor-sharp alignment and zero wrap at 390px.)
- Live Next-Train Arrivals & 6-Car Crowding Meter (#/live) (Horizontal station pills, direction segmented control, featured Swiss next-train card with 6-car SVG bar diagram, and 10px-spaced tabular departure list.)
- Interactive Interchange Metro Line Map & Transfer Planner (#/map) (Compact From/To pill bar with Swap button, 265px interactive clickable SVG metro schematic with line legend, and structured Swiss transfer itinerary card.)
- Digital NFC / QR Commuter Pass with Gate Brightness Boost (#/pass) (High-contrast pass card with centered SVG QR + NFC rings, full-width Gate Brightness Boost toggle bar, simulate-tap CTA, and 3-column quick top-up strip.)
- Monthly Fare-Cap Savings & Commute Ledger (#/savings) (Fare-cap progress hero card, 2-column savings & CO2 stat row, compact 130px SVG weekday bar chart card, and crisp 1px-ruled commute ledger list.)

## Do's and Don'ts
- Don't: Do NOT use any real city names, transit authorities, official subway line colors/maps, or real transit smart-card trademarks; keep all lines, stations, and networks 100% fictional.
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, side buttons, or hardware brand logo on the desktop showcase shell; use a clean minimalist architectural viewport container on desktop and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (use only relative time labels like '01m 40s', 'Today 08:42', 'Yesterday 18:15', 'Mon–Sun').
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Live next-train countdown pills tick smoothly every second in tabular-nums JetBrains Mono with a subtle Signal Vermilion pulse when a train is arriving under 60 seconds.
- Selecting an arrival card smoothly expands its 6-car crowding schematic over 200ms cubic-bezier(0.22, 1, 0.36, 1) and animates each car load meter cleanly.
- Tapping Origin and Destination stations on the interactive SVG metro map traces the active route highlight along the geometric rail segments over 260ms.
- Toggling Gate Brightness Boost smoothly transitions the commuter pass into high-luminance scan mode with a crisp white spotlight halo over 220ms, while simulated gate taps trigger an emerald check ripple.
- All live ticks, NFC wave pulses, and route transitions honor prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn Swiss geometric vector SVG graphics and Lucide icons with zero external image fetches. Includes a crisp circular pulse-rail emblem for [BRAND], a 6-car schematic train crowding SVG diagram with color-coded cabin fill bars and escalator marker, an interactive 3-line octagonal SVG city metro interchange schematic with 10 clickable stations and double-ring transfer hubs, a deterministic high-contrast SVG gate QR matrix with animated NFC arcs, and a clean Swiss SVG weekday commute bar chart.

## Tone
Swiss transit precision, bright frosted daylight, calm architectural clarity, razor-sharp typographic hierarchy, effortless under motion.

---
— Prompt by VibeFather · https://vibefather.ai/t/metro-rail-commuter-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
