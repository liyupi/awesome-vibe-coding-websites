---
name: "EV Charging Route Companion App"
colors:
  cockpit_slate_asphalt: "#0C1116"
  instrument_panel_charcoal: "#141B23"
  charge_pulse_emerald: "#10B981"
  ultra_fast_350kw_cyan: "#38BDF8"
  low_range_amber: "#F59E0B"
  grid_hairline: "#222D3A"
typography:
  app_title_station_names_and_oversized_soc_range_km_figures: { family: "Space Grotesk", weights: [500, 600, 700] }
  amenity_notes_route_steps_and_vehicle_settings: { family: "Inter", weights: [400, 500, 600] }
  kw_power_rates_wh_km_efficiency_kwh_tariffs_and_stall_counts: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Zero fake phone frame — full-viewport responsive PWA: 236px left rail + split corridor map & drawer at 1440x900; crisp mobile viewport + 64px fixed bottom 4-tab bar (>=44px tap targets) at 390x844."
radius: "Sleek 12px-16px automotive cockpit cards with 1px subtle borders."
---

# EV Charging Route Companion App — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Cockpit Slate Asphalt** `#0C1116` — Primary automotive dark canvas
- **Instrument Panel Charcoal** `#141B23` — Charger detail drawer, map container, and rail
- **Charge Pulse Emerald** `#10B981` — Available stalls, active SoC ring, and Start Charge CTA
- **Ultra-Fast 350kW Cyan** `#38BDF8` — 350kW corridor pins and kW power curve line
- **Low-Range Amber** `#F59E0B` — Busy stations and winter range warning indicators
- **Grid Hairline** `#222D3A` — 1px cockpit borders and highway map gridlines

## Typography
- **App title, station names, and oversized SoC % & range km figures** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Amenity notes, route steps, and vehicle settings** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **kW power rates, Wh/km efficiency, $/kWh tariffs, and stall counts** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Spacing & shape
- Spacing: Zero fake phone frame — full-viewport responsive PWA: 236px left rail + split corridor map & drawer at 1440x900; crisp mobile viewport + 64px fixed bottom 4-tab bar (>=44px tap targets) at 390x844.
- Radius: Sleek 12px-16px automotive cockpit cards with 1px subtle borders.

## Motion
- Smooth SoC ring animation while charging simulation runs, crisp pin selection highlight, honoring prefers-reduced-motion.

## Imagery
Pure code-drawn stylized SVG highway corridor charger map, circular SoC charging gauge, kW power tapering curve, and battery pack telemetry diagram.

## Tone
Automotive-crisp, serene, trustworthy, high-clarity — modern EV instrument cluster poise.

---
— Prompt by VibeFather · https://vibefather.ai/t/ev-charging-route-companion-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
