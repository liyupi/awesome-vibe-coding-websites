---
name: "Ski Lift-Pass & Trail-Map Mobile App"
rounded: "full"
colors:
  glacial_snow_canvas: "#EEF3F8"
  stark_ice_surface: "#FFFFFF"
  obsidian_alpine_ink: "#0B1520"
  steel_ridge_slate: "#4B6073"
  alpine_safety_orange: "#FF4F17"
  glacial_signal_cyan: "#0284C7"
  piste_meadow_green: "#16A34A"
  piste_alpine_red: "#DC2626"
typography:
  tactical_display_headings_mountain_sectors_and_lift_names: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_labels_filter_controls_and_run_notes: { family: "Inter", weights: [400, 500, 600] }
  vertical_meters_wait_minutes_powder_cm_rfid_serials_and_coordinates: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Crisp 4px stark-grid system inside the 390px mobile shell: 14px horizontal gutters, tight 1px structural borders dividing telemetry matrices, 12px vertical module spacing, and >=44px glove-friendly tap targets on all difficulty filters, map selectors, lift rows, and bottom navigation tabs. On desktop (>640px), 48px stage margin framing a 420px tactical telemetry showcase rail and 390px minimalist architectural mobile viewport shell separated by 56px."
radius: "Stark geometric discipline: 8px on structural grid tiles and filter bars, 14px on the vector trail map card and NFC lift pass card, 9999px only on live status dots and slope difficulty badges, and 28px crisp architectural outer corner radius on the desktop mobile viewport frame."
---

# Ski Lift-Pass & Trail-Map Mobile App — Design System

## Overview
Build [BRAND], a mobile-first alpine ski resort lift pass wallet, live gondola queue wait-time monitor, and interactive vector piste trail map app for [RESORT_NAME] ([SUMMIT_ELEVATION]). On viewports <=640px it runs as a full-bleed edge-to-edge native mobile app shell; on desktop (>640px) it presents a crisp framed interactive mobile showcase beside a synchronized tactical telemetry rail. Core modules include an interactive SVG mountain piste map filtering Green/Blue/Red/Black runs with live open and wind-hold status indicators, gondola queue wait meters, powder depth telemetry, a vertical-meters day tracker with lap logging, and an interactive NFC lift pass wallet card persisted in localStorage.

- Audience: Alpine skiers, snowboarders, mountain guides, and ski resort digital product teams building daylight-legible on-mountain companion apps.
- Tone: Razor-sharp, tactical, snow-glare legible, engineered like precision alpine instrumentation without dark-mode clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Glacial Snow Canvas** `#EEF3F8` — Primary frosted daylight alpine background and crisp snow-bright viewport base
- **Stark Ice Surface** `#FFFFFF` — Crisp frosted grid panels, lift queue cards, and high-legibility telemetry cells
- **Obsidian Alpine Ink** `#0B1520` — Primary headings, tactical telemetry figures, black-run badges, and NFC pass card surface
- **Steel Ridge Slate** `#4B6073` — Secondary elevation labels, grid coordinates, inactive tabs, and technical captions
- **Alpine Safety Orange** `#FF4F17` — High-visibility primary CTA, active lift indicator, NFC contactless highlight, and alert tags
- **Glacial Signal Cyan** `#0284C7` — Blue intermediate ski runs, fresh powder depth gauges, and elevation chart strokes
- **Piste Meadow Green** `#16A34A` — Green beginner trails, open lift/run status dots, and short queue wait indicators
- **Piste Alpine Red** `#DC2626` — Red advanced ski runs, wind-hold closure badges, and steep gradient tags

## Typography
- **Tactical display headings, mountain sectors, and lift names** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI labels, filter controls, and run notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Vertical meters, wait minutes, powder cm, RFID serials, and coordinates** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp 4px stark-grid system inside the 390px mobile shell: 14px horizontal gutters, tight 1px structural borders dividing telemetry matrices, 12px vertical module spacing, and >=44px glove-friendly tap targets on all difficulty filters, map selectors, lift rows, and bottom navigation tabs. On desktop (>640px), 48px stage margin framing a 420px tactical telemetry showcase rail and 390px minimalist architectural mobile viewport shell separated by 56px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-drawn vector mountain cartography and tactical instrumentation with zero external image requests. The interactive SVG alpine piste map renders layered shaded ridgelines, elevation markers (3,180m Summit to 1,640m Base), dashed gondola lift lines with tower ticks, and 8 interactive color-coded ski run splines (Green, Blue, Red, Black) with open/wind-hold markers. The Vertical Tracker renders a custom SVG altitude-drop area sparkline, and the NFC Lift Pass card features geometric mountain contour lines, animated contactless SVG waves, and a deterministic high-contrast gate barcode.

## Shapes
- Border radius: Stark geometric discipline: 8px on structural grid tiles and filter bars, 14px on the vector trail map card and NFC lift pass card, 9999px only on live status dots and slope difficulty badges, and 28px crisp architectural outer corner radius on the desktop mobile viewport frame. (token: `full`)

## Components
- Responsive Shell & Desktop Tactical Alpine Showcase (Mobile <=640px: full-viewport flex column with sticky 58px tactical header, independently scrollable content region, and fixed 68px stark-grid bottom navigation bar. Desktop >640px: centered max-w-[1040px] min-h-screen two-column stage fitting 1440x900 with zero overflow.)
- Tactical Alpine Top Bar & Powder Telemetry Ribbon (Sticky frosted top bar (bg-white/88 backdrop-blur-md border-b border-[#C8D6E4]) at 58px height; 3-column 1px-bordered stark grid strip directly below.)
- Interactive Vector Piste Trail Map & Run Inspector (#/map) (Full-width stark-bordered SVG map viewport with top-left sector elevation readout and top-right legend pill; compact horizontal selectable run pills and grounded Run Inspector grid card right below.)
- Live Gondola & Lift Queue Wait Times (#/lifts) (Clean 1px-ruled stark-grid lift cards stacked with 10px spacing and tabular JetBrains Mono wait minutes right-aligned for instant scanning.)
- Vertical-Meters Day Tracker & Snow Telemetry (#/stats) (Obsidian tactical hero gauge card paired with crisp white 1px-bordered snow telemetry cells and structured tabular session log rows.)
- Digital NFC Lift Pass Wallet Card (#/pass) (Prominent 1.58:1 aspect-ratio digital pass card centered at top, followed by full-width 48px Safety Orange gate-scan button, compact scan counter strip, and 1px-ruled add-on cards.)

## Do's and Don'ts
- Don't: Do not include any backend, remote API calls, weather feeds, analytics, CDN scripts, Google Fonts links, or external image URLs — bundle every font, icon, and vector graphic locally.
- Don't: Do not reference any real ski resorts, commercial multi-resort ski passes, lift manufacturers, or winter gear brand trademarks; keep every resort, trail, lift, and pass holder 100% fictional.
- Don't: Do not render a commercial smartphone hardware bezel, notch, Dynamic Island, or hardware brand silhouette on the desktop showcase frame; keep the desktop container a stark minimalist architectural viewport shell, and render completely edge-to-edge with zero outer frame at viewports <=640px.
- Don't: Do not display any calendar years, calendar dates, ski season years, or copyright years anywhere in the UI (use relative labels like Today, 24h Fresh +28 cm, Run #07, 4 Days Ready).
- Don't: Do not cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do not emit source maps or external asset references in dist/.
- Don't: Do not mention VibeFather inside the app content other than the optional [CREDIT] variable.

## Motion
- Filtering piste difficulties (Green/Blue/Red/Black) smoothly transitions vector trail stroke opacity and highlights matching mountain paths in 220ms.
- Logging a ski run animates the SVG vertical-meters elevation profile curve and ticks up the daily vertical readout cleanly in 320ms.
- Refreshing gondola queue wait times plays a crisp 240ms bar-width interpolation and subtle signal-dot pulse.
- Tapping 'Simulate Gate Scan' on the NFC Lift Pass card pulses concentric contactless SVG wave arcs outward and flashes a crisp emerald 'GATE ACCESS GRANTED' confirmation strip.
- All motion respects prefers-reduced-motion cleanly.

## Imagery
100% precision code-drawn vector mountain cartography and tactical instrumentation with zero external image requests. The interactive SVG alpine piste map renders layered shaded ridgelines, elevation markers (3,180m Summit to 1,640m Base), dashed gondola lift lines with tower ticks, and 8 interactive color-coded ski run splines (Green, Blue, Red, Black) with open/wind-hold markers. The Vertical Tracker renders a custom SVG altitude-drop area sparkline, and the NFC Lift Pass card features geometric mountain contour lines, animated contactless SVG waves, and a deterministic high-contrast gate barcode.

## Tone
Razor-sharp, tactical, snow-glare legible, engineered like precision alpine instrumentation without dark-mode clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/ski-lift-pass-trail-map-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
