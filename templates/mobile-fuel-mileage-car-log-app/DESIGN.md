---
name: "Mobile Fuel Mileage Car Log App"
rounded: "full"
colors:
  machined_carbon_chassis: "#0A0C10"
  anodized_instrument_panel: "#131720"
  brushed_gunmetal_well: "#1C2230"
  hairline_bezel_steel: "#2A3244"
  instrument_cluster_white: "#F2F5FA"
  titanium_muted: "#8B96AB"
  tachometer_amber: "#F59E0B"
  telemetry_cyan: "#22D3EE"
  eco_signal_emerald: "#10B981"
  redline_alert_crimson: "#EF4444"
typography:
  app_wordmark_screen_headings_vehicle_titles_and_primary_cta_buttons: { family: "Space Grotesk", weights: [500, 600, 700] }
  service_descriptions_receipt_notes_driving_mix_labels_and_helper_captions: { family: "Inter", weights: [400, 500, 600] }
  mpg_and_l_100km_gauge_numerals_odometer_counters_keypad_keys_pump_prices_and_chart_axes: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Tight, disciplined 4px precision dark-SaaS rhythm inside the 390px viewport: 16px horizontal gutters, 12px vertical module spacing, 14px internal panel padding, and >=44px touch targets on every keypad digit, unit switch pill, fuel grade chip, service reset button, and bottom nav tab. On desktop (>640px), balanced 40px studio margins centering a 410px synchronized vehicle overview rail and a 390px minimalist dark architectural mobile viewport shell separated by 52px."
radius: "18px on primary anodized instrument cards and gauge cluster housings, 12px on numeric keypad buttons and receipt rows, 9999px on MPG/L-per-100km toggle pills, fuel grade chips, and delta badges, 22px top radius on add-interval drawers, and 34px crisp outer corner radius on the desktop architectural mobile shell."
---

# Mobile Fuel Mileage Car Log App — Design System

## Overview
Build [BRAND], a mobile-first personal car fuel efficiency, fill-up receipt, and maintenance interval tracker app configured for [VEHICLE_NAME] ([TANK_CAPACITY], [FUEL_GRADE], baseline [BASELINE_MPG]). At viewports <=640px it renders 100% edge-to-edge as a native mobile app with zero outer bezel; on desktop (>640px) it presents a clean minimalist architectural dark mobile viewport showcase beside a synchronized vehicle telemetry overview rail. Core workflows include an interactive SVG MPG / L-per-100km fuel economy gauge with instant global unit switching, a quick numeric keypad fill-up logger, oil/tire-rotation/brake SVG service countdown rings with resettable intervals, and a six-cycle monthly fuel cost breakdown chart — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Car owners tracking real-world mileage and fuel expenses, automotive tinkerers monitoring service intervals, and industrial dark-SaaS mobile UI builders.
- Tone: Precision industrial dark SaaS, tactile automotive instrument cluster, crisp technical clarity, high-contrast telemetry numerals.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Machined Carbon Chassis** `#0A0C10` — Primary pitch-dark industrial cockpit canvas for the mobile app and desktop stage
- **Anodized Instrument Panel** `#131720` — Elevated telemetry cards, SVG gauge housing, numeric logger deck, and service cards
- **Brushed Gunmetal Well** `#1C2230` — Recessed keypad keys, metric chip backgrounds, bar chart tracks, and segmented pill wells
- **Hairline Bezel Steel** `#2A3244` — Crisp 1px precision instrument dividers, gauge graduation ticks, and subtle button rims
- **Instrument Cluster White** `#F2F5FA` — Primary odometer readouts, MPG/L-per-100km numerals, headings, and WCAG AAA dark copy
- **Titanium Muted** `#8B96AB` — Secondary trip labels, receipt subtitles, axis captions, and inactive navigation labels
- **Tachometer Amber** `#F59E0B` — Primary Log Fill-Up CTAs, fuel needle accent, due-soon oil countdown ring, and active tab glow
- **Telemetry Cyan** `#22D3EE` — Live economy gauge sweep arc, tire-rotation ring, active chart bar highlight, and unit toggle
- **Eco Signal Emerald** `#10B981` — Positive efficiency delta pills, healthy brake service ring, and receipt saved confirmations
- **Redline Alert Crimson** `#EF4444` — Urgent overdue service alerts and high-consumption warning indicators

## Typography
- **App wordmark, screen headings, vehicle titles, and primary CTA buttons** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Service descriptions, receipt notes, driving mix labels, and helper captions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **MPG and L/100km gauge numerals, odometer counters, keypad keys, pump prices, and chart axes** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Tight, disciplined 4px precision dark-SaaS rhythm inside the 390px viewport: 16px horizontal gutters, 12px vertical module spacing, 14px internal panel padding, and >=44px touch targets on every keypad digit, unit switch pill, fuel grade chip, service reset button, and bottom nav tab. On desktop (>640px), balanced 40px studio margins centering a 410px synchronized vehicle overview rail and a 390px minimalist dark architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn precision dark-industrial SVG instruments and Lucide icons with zero external image fetches. Includes a bespoke geometric odometer-pulse SVG emblem for [BRAND], a precision 240-degree radial SVG MPG / L-per-100km fuel economy gauge with fine tick marks and glowing arc sweep, three concentric-style crisp SVG maintenance countdown rings (Oil Change, Tire Rotation, Brake Pads), an interactive 6-cycle SVG fuel spend bar-and-efficiency-line chart, and a minimal vector top-profile vehicle wireframe silhouette.

## Shapes
- Border radius: 18px on primary anodized instrument cards and gauge cluster housings, 12px on numeric keypad buttons and receipt rows, 9999px on MPG/L-per-100km toggle pills, fuel grade chips, and delta badges, 22px top radius on add-interval drawers, and 34px crisp outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Cockpit Showcase (Mobile <=640px: full-viewport flex column with sticky 58px anodized header, independently scrollable active screen, and fixed 68px industrial bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting inside 1440x900.)
- Sticky Instrument Header & Live Unit Toggle (58px sticky header (bg-[#0A0C10]/92 backdrop-blur-md border-b border-[#2A3244]) with strict single-line alignment and zero overflow at 390px.)
- Interactive MPG / L-per-100km Gauge & Fill-Up Snapshot (#/gauge) (Hero 232px anodized SVG radial gauge cluster card (rounded-[18px], border-[#2A3244]), 3-column compact mono telemetry tiles, full-width primary amber CTA, and sleek stacked receipt rows.)
- Quick Numeric Fill-Up Logger & Receipt Ledger (#/log) (3-cell mono input focus display strip, fuel grade pills, tactile 4-row machined numeric keypad with >=46px buttons, full-width save CTA, and collapsible receipt ledger.)
- Oil, Tire Rotation & Brake Service Countdown Rings (#/service) (Top 3-card SVG countdown ring showcase with crisp tabular distance counters, secondary maintenance rows, and a bottom drawer for adding custom intervals.)
- Monthly Fuel Cost Breakdown Chart & Garage Summary (#/spend) (Cycle inspector readout card, 196px interactive SVG bar + trend-line chart with >=44px tappable bar hit zones, horizontal category split bars, and compact vehicle summary card.)

## Do's and Don'ts
- Don't: Do NOT use any real automobile manufacturers, real car model names, fuel station brands, or commercial automotive hardware trademarks; keep every vehicle, receipt station, and maintenance item 100% fictional.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist dark architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, month-year stamps, or copyright years anywhere in the UI (use strictly relative labels like 'Just now', '2 days ago', 'M-5' through 'Current').
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Toggling between MPG and L/100km or switching drive modes (Combined / Highway / City) smoothly sweeps the SVG radial gauge arc and needle over 320ms cubic-bezier(0.22, 1, 0.36, 1).
- Tapping custom numeric keypad buttons provides a crisp 100ms machined detent compression and updates live receipt math instantaneously.
- Resetting a service countdown interval smoothly animates its SVG circular ring stroke back to 100% Fresh over 380ms and flashes an Eco Signal Emerald confirmation badge.
- Selecting a monthly cycle bar in the fuel cost breakdown chart elevates the active cyan/amber column and slides the floating inspection readout over 200ms.
- All needle sweeps, ring transitions, and micro-detents strictly respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn precision dark-industrial SVG instruments and Lucide icons with zero external image fetches. Includes a bespoke geometric odometer-pulse SVG emblem for [BRAND], a precision 240-degree radial SVG MPG / L-per-100km fuel economy gauge with fine tick marks and glowing arc sweep, three concentric-style crisp SVG maintenance countdown rings (Oil Change, Tire Rotation, Brake Pads), an interactive 6-cycle SVG fuel spend bar-and-efficiency-line chart, and a minimal vector top-profile vehicle wireframe silhouette.

## Tone
Precision industrial dark SaaS, tactile automotive instrument cluster, crisp technical clarity, high-contrast telemetry numerals.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-fuel-mileage-car-log-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
