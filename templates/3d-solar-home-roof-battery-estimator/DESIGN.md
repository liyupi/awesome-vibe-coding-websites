---
name: "3D Solar Home Roof Battery Estimator"
rounded: "full"
colors:
  alabaster_canvas: "#F3F5F7"
  frosted_glass_panel: "rgba(255, 255, 255, 0.80)"
  architectural_graphite: "#0E1726"
  slate_steel: "#475569"
  drafting_hairline: "#D8E0EA"
  solar_amber: "#E87A1E"
  photon_gold: "#F59E0B"
  grid_zero_emerald: "#059669"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_interface_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_specs_financial_figures: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max container width 1360px with 24px desktop horizontal padding (16px on mobile). Hero configurator occupies the top viewport cleanly under a 68px sticky frosted top bar; major content bands below use 88px desktop / 56px mobile vertical rhythm with crisp 1px architectural hairline separators and 16px–24px internal card padding."
radius: "Industrial precision geometry: 16px on primary configurator stage and cards, 10px on nested control modules and hardware blueprints, 8px on buttons and numeric inputs, and 9999px pills only for status telemetry tags and camera/season switchers."
---

# 3D Solar Home Roof Battery Estimator — Design System

## Overview
Build a high-conversion commercial residential rooftop solar panel and home battery savings configurator for [BRAND], serving homeowners across [REGION]. The centerpiece above the fold is a sunlit, interactive Three.js 3D architectural home model where visitors click roof planes to add or remove sleek matte-black [PANEL_MODEL] solar arrays, scrub a live sun-hour and season simulation that orbits the directional sun light and casts crisp real-time roof shadows, and stack modular [BATTERY_MODEL] wall-mounted storage packs while watching annual bill savings, utility offset percentage, backup autonomy hours, and estimated payback horizon recalculate live.

- Audience: Homeowners evaluating rooftop solar and home battery backup, residential clean-energy installers, and energy-tech founders launching direct-to-home configurators.
- Tone: Architectural, industrial-grade, transparent, and calm—like a precision clean-tech engineering instrument rather than hype-heavy sales copy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alabaster Canvas** `#F3F5F7` — Primary daylight page background and architectural studio base
- **Frosted Glass Panel** `rgba(255, 255, 255, 0.80)` — Translucent configurator dock, floating HUD pills, and elevated daylight cards with 18px backdrop blur
- **Architectural Graphite** `#0E1726` — Primary display typography, dark hardware showcase band, and structural roof/frame contrast
- **Slate Steel** `#475569` — Secondary technical copy, axis labels, and muted architectural metadata
- **Drafting Hairline** `#D8E0EA` — Crisp 1px grid rules, glass panel borders, and structural dividers
- **Solar Amber** `#E87A1E` — Signature hero accent for sun-path arc, active roof plane selection, solar generation telemetry, and primary conversion CTAs
- **Photon Gold** `#F59E0B` — Secondary warm irradiance highlight for live sun elevation indicator and peak production curves
- **Grid-Zero Emerald** `#059669` — Secondary hero accent for annual savings numbers, battery charge state, utility offset progress, and backup readiness badges

## Typography
- **Display & Section Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body & Interface Controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Telemetry, Specs & Financial Figures** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max container width 1360px with 24px desktop horizontal padding (16px on mobile). Hero configurator occupies the top viewport cleanly under a 68px sticky frosted top bar; major content bands below use 88px desktop / 56px mobile vertical rhythm with crisp 1px architectural hairline separators and 16px–24px internal card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn visuals: a sunlit interactive Three.js 3D modern residence with procedural canvas textures (matte-black monocrystalline cell grid with fine silver busbars, warm architectural cedar soffit grain, poured-concrete terrace plinth), bespoke technical SVG hardware cutaway blueprints, live animated SVG energy-flow schematics, and custom SVG/Canvas monthly generation charts. Zero external raster images or stock photos.

## Shapes
- Border radius: Industrial precision geometry: 16px on primary configurator stage and cards, 10px on nested control modules and hardware blueprints, 8px on buttons and numeric inputs, and 9999px pills only for status telemetry tags and camera/season switchers. (token: `full`)

## Components
- Sticky Frosted Navigation Bar (Fixed/sticky 68px full-width bar over translucent frosted alabaster surface (rgba(243,245,247,0.84) + backdrop-blur-md) with 1px bottom hairline border #D8E0EA.)
- Hero 3D Rooftop Solar & Battery Configurator Stage (12-column responsive architectural split grid (7 cols 3D stage + 5 cols frosted control dock on xl/lg; cleanly stacked on mobile with 380px 3D canvas height, explicit 'Orbit 3D' interaction hint, and generous touch-friendly pill buttons >= 40px height).)
- Live Energy Flow & Monthly Production Model (Two-column 50/50 split on desktop inside a frosted alabaster-and-white drafted container with 1px #D8E0EA borders; single-column stack on mobile with horizontally safe SVG viewBox scaling.)
- Engineered Hardware & Blackout Resilience Studio (Full-bleed dark #0E1726 band containing a 3-column hardware blueprint card grid (1 column on mobile) above a sleek 2-column interactive Outage Backup Simulator workbench.)
- Architectural Installation Roadmap & Homeowner Specs FAQ (4-column horizontal step grid (2x2 tablet, 1-column mobile) followed by a 5/7 split grid for Guarantees + interactive Accordion FAQ.)
- Closing Conversion Ribbon, Proposal Modal & Grounded Footer (Centered architectural CTA ribbon above a crisp 4-column footer (1-column stack on mobile) separated by a 1px #D8E0EA hairline rule; modal overlays cleanly with keyboard Escape close and backdrop click dismissal.)

## Do's and Don'ts
- Don't: No backend code, API calls, external network requests, third-party map tiles, or CDN script/stylesheet links; every asset, font, icon, and 3D texture must be bundled locally.
- Don't: Never mention real solar, battery, inverter, or EV brand names (no Tesla, Powerwall, Enphase, Sunrun, SunPower, Generac, SolarEdge, etc.) and never copy recognizable commercial wall-battery silhouettes.
- Don't: Never display calendar dates, copyright years, or specific years (such as 2024, 2025, 2026) anywhere in the UI, charts, quotes, or footer; use duration labels like '25-Year Output' or 'Yr 1–Yr 25' instead.
- Don't: Do not emit source maps in production (build.sourcemap: false) and keep total dist/ output well under 20 MB with Vite base: './'.
- Don't: Never allow horizontal overflow at 1440x900 desktop or 390x844 mobile; ensure mobile visitors can scroll cleanly past the 3D viewport without pointer-capture traps.
- Don't: Never hide sections behind opacity: 0 or clip-path waiting on IntersectionObserver triggers; keep all sections visible by default and honor prefers-reduced-motion.
- Don't: Never mention VibeFather or any competitor anywhere in the built site except the optional [CREDIT] footer link.
- Don't: Keep all editable brand copy, hardware specs, rates, and FAQs centralized in src/content.ts and list all open-source libraries and fonts in ASSETS.md at the project root.

## Motion
- Smooth damped Three.js orbital camera interpolation when switching presets (Isometric, Roof Plan, Battery Wall, Reset) and gentle hover elevation/outline glow when pointing at clickable roof planes.
- Snappy 240ms spring-eased panel array deploy/retract scale transition in 3D when a roof plane is toggled on or off, plus continuous real-time shadow rotation as the visitor drags the sun-hour scrubber or runs the optional Play Day Cycle loop.
- Animated SVG power-flow directional dashes whose speed and stroke brightness scale proportionally to live solar production kW, battery charging/discharging state, and home consumption.
- Smooth tabular numeric transitions on savings, payback horizon, and kW output, with full prefers-reduced-motion support disabling auto-cycling and non-essential motion.

## Imagery
100% procedural code-drawn visuals: a sunlit interactive Three.js 3D modern residence with procedural canvas textures (matte-black monocrystalline cell grid with fine silver busbars, warm architectural cedar soffit grain, poured-concrete terrace plinth), bespoke technical SVG hardware cutaway blueprints, live animated SVG energy-flow schematics, and custom SVG/Canvas monthly generation charts. Zero external raster images or stock photos.

## Tone
Architectural, industrial-grade, transparent, and calm—like a precision clean-tech engineering instrument rather than hype-heavy sales copy.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-solar-home-roof-battery-estimator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
