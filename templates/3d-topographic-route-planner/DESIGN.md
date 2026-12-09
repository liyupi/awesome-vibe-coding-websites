---
name: "3D Topographic Route Planner"
colors:
  expedition_paper: "#F4F1E8"
  map_card_white: "#FFFFFF"
  alpine_pine_ink: "#132A22"
  survey_vermilion: "#E84A27"
  glacial_sky: "#2563EB"
  topo_ochre: "#C89B3C"
  cartographic_hairline: "#D8D2C3"
typography:
  region_titles_route_headlines_key_stats: { family: "Space Grotesk", weights: [500, 600, 700] }
  clean_cartographic_labels_controls: { family: "Inter", weights: [400, 500, 600] }
  elevation_meters_grade_coordinates_gpx_distance: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Crisp 1440x900 desktop cartographic cockpit (zero vertical clipping or horizontal overflow): 52px top survey header, expansive central 3D terrain canvas (~70% width × ~72% height) paired with a refined 340px right route & layer console and a razor-sharp 156px bottom interactive elevation profile dock. On mobile (390x844), stacks cleanly into Top 3D Terrain → Elevation Strip → Compact Controls with zero horizontal overflow."
radius: "Swiss cartography precision: 12px map stage & elevation card, 8px layer switches, 999px waypoint badges."
---

# 3D Topographic Route Planner — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Expedition Paper** `#F4F1E8` — Primary sunlit cartography workspace canvas
- **Map Card White** `#FFFFFF` — Elevated telemetry strip, elevation chart dock, and control drawer
- **Alpine Pine Ink** `#132A22` — Primary display typography, topographic contour ink, and strong rules
- **Survey Vermilion** `#E84A27` — 3D draped trail ribbon, active waypoint pins, and elevation profile highlight
- **Glacial Sky** `#2563EB` — Water/ridge accents, active terrain layer switch, and export CTA
- **Topo Ochre** `#C89B3C` — Golden-hour sun indicator, summit elevation markers, and slope-warning tint
- **Cartographic Hairline** `#D8D2C3` — 1px precision grid dividers, compass ticks, and panel borders

## Typography
- **Region titles, route headlines & key stats** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Clean cartographic labels & controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Elevation meters, grade %, coordinates & GPX distance** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Crisp 1440x900 desktop cartographic cockpit (zero vertical clipping or horizontal overflow): 52px top survey header, expansive central 3D terrain canvas (~70% width × ~72% height) paired with a refined 340px right route & layer console and a razor-sharp 156px bottom interactive elevation profile dock. On mobile (390x844), stacks cleanly into Top 3D Terrain → Elevation Strip → Compact Controls with zero horizontal overflow.
- Radius: Swiss cartography precision: 12px map stage & elevation card, 8px layer switches, 999px waypoint badges.

## Motion
- Smooth camera orbit damping and gentle animated morph transition when switching between the 4 procedural mountain massifs.
- Instant 1:1 synchronized 3D trail-beacon gliding along the draped vermilion route tube as the user hovers or scrubs the bottom SVG elevation profile.
- Real-time directional sunlight rotation and shadow lengthening as the user scrubs the Solar Time slider (05:30 → 21:00).

## Imagery
100% procedural Three.js cutaway 3D terrain block with stratified rock skirt sides, high-resolution shaded-relief + crisp Swiss contour lines, optional Slope-Grade Heatmap & Night Contour modes, glowing Survey Vermilion 3D tube route draped seamlessly over the heightfield, numbered peak/waypoint pins, and compass rose HUD.

## Tone
Swiss alpine cartography — crisp, authoritative, luminous, tactile, deeply engineered.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-topographic-route-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
