---
name: "3D Isometric Smart Factory Digital Twin"
rounded: "sm"
colors:
  carbon_graphite: "#090C11"
  machined_slate: "#111722"
  titanium_panel: "#17202E"
  hairline_steel: "#263449"
  crisp_ice_white: "#EEF3F9"
  technical_cool_slate: "#8EA0B8"
  electric_cyan_telemetry: "#00D4FF"
  industrial_signal_amber: "#F59E0B"
  nominal_emerald: "#10B981"
  fault_crimson: "#EF4444"
typography:
  command_display_cell_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  operations_ui_control_labels: { family: "Inter", weights: [400, 500, 600] }
  oee_cycle_time_ppm_kwh_telemetry_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 8px technical CAD grid. Sticky 56px top command bar; primary desktop split stage occupies calc(100vh - 56px) (min-height 760px) with 62% left full-bleed 3D isometric factory viewport and 38% (min 410px, max 500px) right telemetry inspector structured so the selected cell's OEE ring, cycle time sparkline, and PPM/kWh telemetry charts are ALL cleanly visible within 900px desktop height without hidden scroll clipping. Below-the-fold AGV & Crane Operations Ledger uses max-w-[1440px] mx-auto px-6 py-10."
radius: "Precision machined chamfer language: 6px crisp corners on telemetry cards and buttons, 4px tight radius on mono metric pills and status badges, 10px on floating glass command bars."
---

# 3D Isometric Smart Factory Digital Twin — Design System

## Overview
A high-value B2B Three.js 3D isometric smart factory digital twin and real-time shop-floor telemetry command center for [BRAND] monitoring [PLANT_NAME] ([SHIFT_CODE]). Features a procedural animated automated manufacturing floor with articulated 6-axis robotic arms, moving assembly conveyors, an autonomous AGV fleet, an overhead gantry crane, glowing status beacons, instant Standard / Thermal Heatmap / Wireframe X-Ray view modes, clickable production cell drill-down charts (OEE, cycle time, defect PPM, kWh energy), interactive fault injection with live AGV auto-rerouting, synthesized Web Audio cues, and offline JSON/CSV shift telemetry export.

- Audience: Industrial IoT SaaS founders, smart manufacturing operations directors, robotics automation teams, and frontend architects showcasing real-time 3D telemetry products.
- Tone: Precision dark-industrial engineering command center — calm, high-signal, disciplined futuristic minimalism with crisp tabular telemetry and zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Carbon Graphite** `#090C11` — Primary deep command canvas and WebGL backdrop behind the illuminated isometric factory slab.
- **Machined Slate** `#111722` — Telemetry inspector panels, KPI strips, and elevated command dock surfaces.
- **Titanium Panel** `#17202E` — Interactive control cards, active cell badges, and recessed chart containers.
- **Hairline Steel** `#263449` — 1px precision grid dividers, panel borders, and subtle blueprint frame lines.
- **Crisp Ice White** `#EEF3F9` — Primary telemetry readouts, cell names, and high-contrast headings.
- **Technical Cool Slate** `#8EA0B8` — Axis labels, unit captions, inactive control states, and secondary telemetry descriptions.
- **Electric Cyan Telemetry** `#00D4FF` — Primary active accent for X-Ray wireframes, AGV laser guide tracks, optical metrology scans, and selected cell borders.
- **Industrial Signal Amber** `#F59E0B` — Secondary accent for articulated robot arms, overhead gantry crane trolley, thermal mid-heat zones, and AGV detour bypass routes.
- **Nominal Emerald** `#10B981` — Healthy production cell beacons, target-exceeding OEE rings, and active online status dots.
- **Fault Crimson** `#EF4444` — Simulated fault alarm beacons, thermal peak hotspots, halted cell hazard rings, and incident feed badges.

## Typography
- **Command Display & Cell Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Operations UI & Control Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **OEE, Cycle Time, PPM & kWh Telemetry Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp 8px technical CAD grid. Sticky 56px top command bar; primary desktop split stage occupies calc(100vh - 56px) (min-height 760px) with 62% left full-bleed 3D isometric factory viewport and 38% (min 410px, max 500px) right telemetry inspector structured so the selected cell's OEE ring, cycle time sparkline, and PPM/kWh telemetry charts are ALL cleanly visible within 900px desktop height without hidden scroll clipping. Below-the-fold AGV & Crane Operations Ledger uses max-w-[1440px] mx-auto px-6 py-10.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL Three.js industrial machinery geometry, custom CanvasTexture floor safety grids, hazard stripes, and sky-bay reflection maps, crisp live-updating SVG telemetry charts (OEE radial gauge, rolling cycle time sparkline, hourly kWh & defect PPM bars), and client-side JSON/CSV report generation. Zero external images, zero remote GLTF models, zero external HDRIs.

## Shapes
- Border radius: Precision machined chamfer language: 6px crisp corners on telemetry cards and buttons, 4px tight radius on mono metric pills and status badges, 10px on floating glass command bars. (token: `sm`)

## Components
- Industrial Command Top Bar & Plant KPI Strip (Sticky 56px top bar (`bg-[#090C11]/92 backdrop-blur-md border-b border-[#263449]`) + slim 44px plant KPI strip on desktop (`grid-cols-4` or `flex justify-between`). On mobile (<768px), top bar keeps Brand, Sound toggle with icon+short text, and Export button cleanly with zero horizontal overflow, while the 4 KPIs wrap neatly into a 2x2 compact grid.)
- Interactive 3D Isometric Smart Factory Floor (Left 62% column on desktop (`height: calc(100vh - 100px)`, `min-height: 680px`); on mobile (<1024px), displays a generous 48vh (min 360px) 3D canvas with the view-mode switcher and camera bar placed cleanly in a solid docked strip directly BELOW the canvas (`bg-[#111722] border-y border-[#263449] py-2.5 px-3`) so controls never overlap the 3D factory floor or crowd the viewport edges.)
- Live Production Cell Telemetry Inspector (Right 38% (`min-w-[400px] max-w-[500px]`) dark-slate column on desktop (`bg-[#111722] border-l border-[#263449] p-4 flex flex-col gap-3`) engineered to keep OEE ring, Cycle Time chart, and PPM/kWh chart visible above the fold at 1440×900; stacks cleanly full-width below the 3D canvas dock on mobile with single-column charts below 640px.)
- AGV Fleet, Overhead Crane & Shift Export Ledger (Centered technical strip (`max-w-[1440px] mx-auto px-5 lg:px-8 py-10 border-t border-[#263449] bg-[#090C11]`) with a 4-column responsive fleet grid (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4`) above a horizontal export ledger banner and single-row footer.)

## Do's and Don'ts
- Don't: Do not use any real industrial automation, robotics, PLC, semiconductor, or factory brand names, logos, or trademarks anywhere in copy, geometry, or defaults.
- Don't: Do not include any hardcoded four-digit calendar years, copyright years, or calendar dates anywhere in the UI, shift logs, chart axes, footer, or exported JSON/CSV telemetry reports (use timeless shift codes like SHIFT-ALPHA and elapsed shift timers like T+04:12:19).
- Don't: Do not load external CDN scripts, Google Fonts links, remote HDRI/EXR environment maps, remote GLTF/GLB 3D models, or external telemetry APIs.
- Don't: Do not use Three.js PMREMGenerator, HalfFloatType render targets, RoomEnvironment, or EffectComposer post-processing passes that can trigger black-screen crashes under headless Chromium or software WebGL.
- Don't: Do not bury the selected cell's OEE ring and live telemetry charts inside an overflowing scroll container on 1440×900 desktop; size cards cleanly so the primary charts remain visible above the fold.
- Don't: Do not overlap mobile camera or render-mode controls over the 3D factory slab or squeeze charts side-by-side below 640px; place mobile stage controls cleanly in a dedicated strip below the canvas and stack charts to one column on small viewports.
- Don't: Do not auto-play Web Audio prior to a user gesture, and always expose a visible Sound toggle with clear text/aria-label in the top bar.
- Don't: Do not hide any content section behind opacity: 0 or clip-path IntersectionObserver reveals; all sections must be visible by default.
- Don't: Do not include backend code, source maps in dist/, or mention VibeFather (except optional [CREDIT]) or any third-party template competitors.

## Motion
- Continuous 60fps Shop-Floor Kinematics: dual 6-axis robotic arms articulate through multi-joint pick-weld-retract cycles with brief micro-spark glow flashes; slat conveyor continuously advances 8 machined chassis workpieces; optical metrology laser plane sweeps smoothly back and forth; 3 autonomous AGVs patrol floor guide rails with rotating LiDAR turrets; overhead gantry crane bridge and trolley glide continuously across the bay ceiling.
- Live Render-Mode Morphing (Instant clean material swap with 220ms HUD badge transition): switching between Standard Industrial PBR, Thermal Heatmap (dynamic temperature-to-color infrared shading mapped per cell), and Wireframe X-Ray (translucent cyan shells with crisp EdgesGeometry structural skeletons).
- Interactive Fault & AGV Auto-Rerouting Animation: injecting a fault immediately halts the targeted cell's actuator smoothly, strobes its 3D crimson andon beacon and floor hazard ring at 2 Hz, illuminates the glowing amber-cyan bypass corridor on the shop floor, and smoothly steers AGVs onto the detour spline around the stalled bay.
- Camera Focus & Isometric Reset Damping (680ms exponential smoothing): clicking any 3D cell or cell selector smoothly dollies the camera toward that production bay while keeping full orbital control; clicking 'Isometric Overview' returns smoothly to the full-plant vantage.
- Respect prefers-reduced-motion: slows continuous shop-floor motion to gentle stepped telemetry frames and disables beacon strobing while preserving all interactive 3D inspection and mode toggles.

## Imagery
100% procedural WebGL Three.js industrial machinery geometry, custom CanvasTexture floor safety grids, hazard stripes, and sky-bay reflection maps, crisp live-updating SVG telemetry charts (OEE radial gauge, rolling cycle time sparkline, hourly kWh & defect PPM bars), and client-side JSON/CSV report generation. Zero external images, zero remote GLTF models, zero external HDRIs.

## Tone
Precision dark-industrial engineering command center — calm, high-signal, disciplined futuristic minimalism with crisp tabular telemetry and zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-isometric-smart-factory-digital-twin · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
