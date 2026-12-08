---
name: "Autonomous Warehouse Robotics Deck"
colors:
  factory_graphite: "#0B0E11"
  machined_steel: "#141920"
  hairline_grid: "#242C37"
  safety_amber: "#F59E0B"
  lidar_cyan: "#06B6D4"
  signal_emerald: "#10B981"
  chalk_titanium: "#F1F5F9"
  slate_muted: "#94A3B8"
typography:
  display_headings_big_metrics: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_narrative_bullets: { family: "Inter", weights: [400, 500, 600] }
  telemetry_readouts_cad_coordinates_slide_counter: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Viewport-locked 16:9 presentation stage (aspect-video max-w-[1360px] centered on desktop; clean scrollable 16:9 frame with accessible swipe controls on 390px mobile) with generous 40px-56px internal slide margins and crisp 1px CAD coordinate borders."
radius: "Precision industrial geometry: 4px corners on telemetry panels, 2px sharp badges, and crisp 1px amber/cyan focus rings."
---

# Autonomous Warehouse Robotics Deck — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Factory Graphite** `#0B0E11` — Primary 16:9 canvas background
- **Machined Steel** `#141920` — Elevated telemetry cards, diagram panels, and table surfaces
- **Hairline Grid** `#242C37` — 1px architectural borders, CAD hairlines, and coordinate ticks
- **Safety Amber** `#F59E0B` — Primary brand accent, active AMR markers, CTA highlights, and progress rail
- **LiDAR Cyan** `#06B6D4` — Secondary telemetry accent, sensor sweep cones, and optimal routing vectors
- **Signal Emerald** `#10B981` — Positive ROI metrics, uptime SLAs, and safety-verified states
- **Chalk Titanium** `#F1F5F9` — High-contrast primary display and body ink
- **Slate Muted** `#94A3B8` — Secondary labels, axis annotations, and technical metadata

## Typography
- **Display headings & big metrics** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body copy & narrative bullets** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry readouts, CAD coordinates & slide counter** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Viewport-locked 16:9 presentation stage (aspect-video max-w-[1360px] centered on desktop; clean scrollable 16:9 frame with accessible swipe controls on 390px mobile) with generous 40px-56px internal slide margins and crisp 1px CAD coordinate borders.
- Radius: Precision industrial geometry: 4px corners on telemetry panels, 2px sharp badges, and crisp 1px amber/cyan focus rings.

## Motion
- Smooth 220ms cubic-bezier(0.22,1,0.36,1) slide transitions with subtle horizontal translate; instant cut under prefers-reduced-motion
- Continuous requestAnimationFrame SVG animation in Slide 4 showing 12 autonomous bots gliding along aisle tracks with pulsing LiDAR rings and dynamic rerouting when toggling dispatch presets
- Smooth numeric readout interpolation when adjusting RaaS Payback Calculator sliders on Slide 8

## Imagery
100% crisp precision-engineered vector CAD schematics, isometric SVG hardware cutaways of [BOT_MODEL], live animated floorplan telemetry maps, and custom SVG charts — zero stock photos or external bitmaps.

## Tone
Precision industrial engineering — disciplined, data-dense without clutter, authoritative, and unmistakable.

---
— Prompt by VibeFather · https://vibefather.ai/t/autonomous-warehouse-robotics-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
