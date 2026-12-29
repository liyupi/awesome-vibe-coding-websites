---
name: "Documentary Map Route Tracker FX"
rounded: "none"
colors:
  archival_parchment_sea: "#E6DBC5"
  parchment_land_relief: "#F4EDE0"
  archival_contour_ink: "#1F2320"
  vermilion_route_ink: "#C93B2B"
  nautical_teal_secondary: "#1E5C63"
  tactical_blueprint_sea: "#0B1320"
  blueprint_land_plate: "#142338"
  signal_amber_telemetry: "#F59E0B"
  radar_cyan_graticule: "#38BDF8"
typography:
  map_cartouche_headline_region_labels_and_waypoint_serif_titles: { family: "Fraunces", weights: [400, 600, 700] }
  floating_studio_controls_inspector_drawer_inputs_and_modal_tabs: { family: "Inter", weights: [400, 500, 600] }
  coordinates_bearing_degrees_elevation_meters_distance_km_timecode_and_code_snippets: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport 100vw x 100vh stage with zero outer margins; map cartouche inset 28px top-left inside the canvas itself; floating studio dock inset 16px from bottom edge with 8px gap between compact pill controls."
radius: "Sharp cartographic 2px-4px chamfered HUD callouts inside the canvas; 9999px capsule pills and 14px frosted floating inspector drawer in the bottom stage chrome."
---

# Documentary Map Route Tracker FX — Design System

## Overview
A pure-stage 60fps 2.5D cartographic route tracker motion studio for [BRAND]. It presents an unobstructed full-viewport procedural topographic map where an animated dashed geodesic corridor glides between [ORIGIN_LABEL], [MIDPOINT_LABEL], and [DESTINATION_LABEL] with radar pulse rings, smooth camera tracking, elevation/distance HUD tags, dual archival parchment and dark tactical blueprint themes, transparent alpha compositing, synthesized Web Audio sonar ticks, real 60fps WebM & 2x PNG export, and copyable Web / HyperFrames / Remotion code.

- Audience: Documentary filmmakers, investigative journalists, motion designers, and educational video creators needing broadcast-ready map animations locally in the browser.
- Tone: Authoritative cartographic editorial, crisp archival print craft paired with calm tactical instrument precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Parchment Sea** `#E6DBC5` — Primary warm cartographic ocean ground in Archival Parchment theme
- **Parchment Land Relief** `#F4EDE0` — Elevated vector landmass fill with nested sepia contour rings
- **Archival Contour Ink** `#1F2320` — Primary serif typography, coastlines, compass ticks, and crisp HUD ink
- **Vermilion Route Ink** `#C93B2B` — Primary animated dashed route arc, radar pulse core, and active waypoint beacon
- **Nautical Teal Secondary** `#1E5C63` — Bathymetric depth contour lines, bearing vector accents, and secondary HUD tags
- **Tactical Blueprint Sea** `#0B1320` — Primary deep slate ocean ground in Tactical Blueprint theme
- **Blueprint Land Plate** `#142338` — Vector landmass silhouette with illuminated contour elevation steps in Tactical Blueprint theme
- **Signal Amber Telemetry** `#F59E0B` — High-contrast glowing route line, moving beacon, and active telemetry highlights in Tactical Blueprint theme
- **Radar Cyan Graticule** `#38BDF8` — Coordinate grid ticks, pulse halo rings, and altitude profile trace in Tactical Blueprint theme

## Typography
- **Map cartouche headline, region labels, and waypoint serif titles** — Fraunces (OFL), weights 400/600/700. Self-host the font files.
- **Floating studio controls, inspector drawer inputs, and modal tabs** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Coordinates, bearing degrees, elevation meters, distance km, timecode, and code snippets** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100vh stage with zero outer margins; map cartouche inset 28px top-left inside the canvas itself; floating studio dock inset 16px from bottom edge with 8px gap between compact pill controls.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original procedural vector cartography drawn on HTML5 Canvas 2D: multi-island and coastal peninsula polygon contours with 4 nested topographic elevation terraces, subtle hatched sea bathymetry, precision lat/lon graticule grid with edge degree ticks, compass rose dial, procedural offscreen archival paper-grain noise pattern, and crisp geometric HUD leader lines. Zero external images or map tiles.

## Shapes
- Border radius: Sharp cartographic 2px-4px chamfered HUD callouts inside the canvas; 9999px capsule pills and 14px frosted floating inspector drawer in the bottom stage chrome. (token: `none`)

## Components
- Full-Viewport 2.5D Cartographic Motion Stage (Fixed 100vw x 100vh stage container occupying 100% of the viewport with crisp devicePixelRatio scaling (capped at 2x for performance and 2x high-DPI PNG snapshots). On-canvas editorial cartouche ('[BRAND] // CORRIDOR BRIEF' and '[ROUTE_TITLE]') sits cleanly in the top-left corner at 28px inset, and a minimal compass rose + live scale bar ('0 — 250 — 500 KM') sits in the top-right corner. On 390x844 mobile viewports, the camera framing automatically widens zoom and scales typography proportionally so all three waypoints and HUD tags stay inside the safe frame without clipping or overflow.)
- Floating Bottom Stage Chrome & Transport Pill (Centered or bottom-right anchored floating frosted pill bar (max-width fit-content, 16px inset from bottom, wrapping cleanly into a compact two-row floating dock on 390px mobile without horizontal scrolling). High-contrast legible buttons with clear tooltips and 40px+ touch targets.)
- Collapsible Live Customization Drawer (Compact 340px-wide floating glass/paper panel anchored directly above the bottom chrome dock on the right (or full-width bottom sheet on mobile < 640px) with scrollable body so the live canvas stays clearly visible beside it.)
- Collapsible Web / HyperFrames / Remotion Code Drawer (Clean 560px-wide floating modal/drawer anchored above the bottom dock (responsive sheet on mobile) with dark high-contrast JetBrains Mono code viewport, tab switcher, and copy confirmation pill.)

## Do's and Don'ts
- Don't: Do not fetch external map tiles, GeoJSON APIs, CDN fonts, CDN scripts, or external images; zero network requests at runtime.
- Don't: Do not mention real video platforms, documentary channels, cartography plugins, mapping apps, or software brands anywhere in titles, copy, comments, or UI.
- Don't: Do not display any calendar dates, publication timestamps, or copyright years anywhere on the rendered UI or canvas.
- Don't: Do not surround the studio stage with permanent sidebars, top marketing navbars, pricing blocks, hero paragraphs, or footers.
- Don't: Do not forget the data-vf-stage-chrome='true' attribute on the outer container wrapping all floating controls, transport pills, customization drawer, and code drawer.
- Don't: Do not auto-start Web Audio before a user interaction; keep audio muted by default with a clear one-click toggle.
- Don't: Do not ship source maps or absolute root paths; keep Vite base set to './' and sourcemap disabled.
- Don't: Do not leave WebM or 2x PNG export mocked; implement genuine browser Canvas toBlob (2x resolution) and MediaRecorder captureStream(60) downloads that cleanly reflect transparent or solid backdrop settings.

## Motion
- Deterministic 8.0-second seamless loop driven purely by elapsed time t in renderMapFrame(t), using cubic-bezier easing for smooth waypoint acceleration and deceleration.
- 2.5D tilted perspective projection (26-degree subtle foreshortening and orthographic relief shadow offset) with smooth damped camera pan-and-zoom following the active route head before pulling back to frame the complete corridor.
- Animated dashed geodesic Bézier route stroke with dual glow pass, crisp trailing progress line, directional arrow chevrons, and an oriented vessel/aircraft vector marker aligned to the curve tangent.
- Expanding concentric sonar radar rings pulsing from each reached waypoint and the live moving marker, synced optionally with a gentle synthesized Web Audio sonar tick.
- Staggered mechanical reveal of floating leader-line HUD callout boxes displaying live interpolated distance (km), elevation/altitude profile sparkline, heading degrees, and leg indicator.

## Imagery
100% original procedural vector cartography drawn on HTML5 Canvas 2D: multi-island and coastal peninsula polygon contours with 4 nested topographic elevation terraces, subtle hatched sea bathymetry, precision lat/lon graticule grid with edge degree ticks, compass rose dial, procedural offscreen archival paper-grain noise pattern, and crisp geometric HUD leader lines. Zero external images or map tiles.

## Tone
Authoritative cartographic editorial, crisp archival print craft paired with calm tactical instrument precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/documentary-map-route-tracker-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
