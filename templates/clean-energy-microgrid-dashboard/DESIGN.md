---
name: "Clean Energy Microgrid Dashboard"
colors:
  control_obsidian: "#090E14"
  telemetry_steel: "#121923"
  scada_hairline: "#233044"
  solar_amber: "#F59E0B"
  storage_emerald: "#10B981"
  grid_cobalt: "#38BDF8"
  island_coral: "#F43F5E"
  instrument_chalk: "#F1F5F9"
typography:
  site_header_module_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  control_labels_alerts_descriptions: { family: "Inter", weights: [400, 500, 600] }
  kw_power_readings_hz_frequency_soc_timestamps: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "High-clarity SCADA operations cockpit on 1440x900 desktop: top Status & Scenario Header + 4 KPI Strip + 8/4 split (Interactive Live Power-Flow SVG Topology on left, Sub-Feeder Breaker & Simulation Rack on right) + lower 24h Curve & BESS Inverter Matrix; crisp vertical telemetry stack on 390x844 mobile."
radius: "Precision industrial 6px instrument modules, 4px breaker rocker switches, and crisp glowing LED pills."
---

# Clean Energy Microgrid Dashboard — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Control Obsidian** `#090E14` — Primary SCADA control-room background canvas
- **Telemetry Steel** `#121923` — Elevated instrument cards, topology housing, and breaker rack
- **SCADA Hairline** `#233044` — 1px instrument bezels and coordinate ticks
- **Solar Amber** `#F59E0B` — Photovoltaic generation paths, active kW irradiance curves, and solar KPIs
- **Storage Emerald** `#10B981` — LFP battery SoC gauge, charge/discharge lines, and net savings deltas
- **Grid Cobalt** `#38BDF8` — Utility grid intertie flow, frequency stability badge (60.00 Hz), and EV load lines
- **Island Coral** `#F43F5E` — Grid-outage island warning banner, tripped breaker indicator, and peak-load alerts
- **Instrument Chalk** `#F1F5F9` — High-contrast primary monospace readings

## Typography
- **Site header & module titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Control labels, alerts & descriptions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **kW power readings, Hz frequency, SoC % & timestamps** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: High-clarity SCADA operations cockpit on 1440x900 desktop: top Status & Scenario Header + 4 KPI Strip + 8/4 split (Interactive Live Power-Flow SVG Topology on left, Sub-Feeder Breaker & Simulation Rack on right) + lower 24h Curve & BESS Inverter Matrix; crisp vertical telemetry stack on 390x844 mobile.
- Radius: Precision industrial 6px instrument modules, 4px breaker rocker switches, and crisp glowing LED pills.

## Motion
- Animated SVG stroke-dashoffset energy flow pulses moving along power lines whose speed and direction adapt live to kW wattage (static directional arrows under prefers-reduced-motion)
- Instantaneous recalculation of all kW balances, battery runtime hours, and grid import/export states when toggling scenarios or shedding sub-feeder breakers

## Imagery
100% custom SCADA precision vector graphics: interactive 5-node animated power-flow bus topology, 24-hour multi-layer SVG generation/load area chart, and 8-rack LFP thermal/voltage health matrix.

## Tone
Control-room precision — high-contrast dark obsidian instruments, crisp monospace kW/MWh telemetry, unmistakable color semantics.

---
— Prompt by VibeFather · https://vibefather.ai/t/clean-energy-microgrid-dashboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
