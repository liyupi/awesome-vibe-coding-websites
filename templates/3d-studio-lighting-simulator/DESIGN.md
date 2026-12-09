---
name: "3D Studio Lighting Simulator"
colors:
  darkroom_obsidian: "#0A0B0F"
  control_graphite: "#12151C"
  alabaster_ink: "#F2F4F8"
  tungsten_key_amber: "#FF9B3D"
  ice_cyan_rim: "#3FE4F2"
  cinema_gel_magenta: "#FF3B8D"
  console_hairline: "#242A36"
typography:
  instrument_titles_preset_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  compact_inspector_ui_labels: { family: "Inter", weights: [400, 500, 600] }
  kelvin_f_stop_focal_length_azimuth_ratio_readouts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport desktop cinema workbench at 1440x900 (zero vertical clipping or overflow): top 52px telemetry bar, central expansive 3D stage viewport (~68% width) framed cleanly beside a refined 380px right-hand lighting console and a compact bottom preset & camera dock. On mobile (390x844), stacks cleanly with a generous top 3D stage above tabbed Light / Plot / Camera controls with zero horizontal overflow."
radius: "Precision cinema hardware radii: 12px stage frame & cards, 8px tactile switches, 999px gel swatch dots."
---

# 3D Studio Lighting Simulator — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Darkroom Obsidian** `#0A0B0F` — Primary outer cinema console canvas
- **Control Graphite** `#12151C` — Docked lighting inspector and top-down plot panel
- **Alabaster Ink** `#F2F4F8` — Primary display titles and crisp telemetry numerals
- **Tungsten Key Amber** `#FF9B3D` — Key light indicator, warm Kelvin accent, and primary CTA
- **Ice Cyan Rim** `#3FE4F2` — Rim light indicator, daylight spectrum accent, and active wireframe guides
- **Cinema Gel Magenta** `#FF3B8D` — Creative gel highlight, fill accent, and histogram peak marker
- **Console Hairline** `#242A36` — 1px precision panel dividers, slider tracks, and reticle borders

## Typography
- **Instrument titles & preset labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Compact inspector UI labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Kelvin, f-stop, focal length, azimuth & ratio readouts** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Full-viewport desktop cinema workbench at 1440x900 (zero vertical clipping or overflow): top 52px telemetry bar, central expansive 3D stage viewport (~68% width) framed cleanly beside a refined 380px right-hand lighting console and a compact bottom preset & camera dock. On mobile (390x844), stacks cleanly with a generous top 3D stage above tabbed Light / Plot / Camera controls with zero horizontal overflow.
- Radius: Precision cinema hardware radii: 12px stage frame & cards, 8px tactile switches, 999px gel swatch dots.

## Motion
- Smooth cubic-bezier damped interpolation when switching lighting presets so Key, Fill, Rim, and Softbox rigs glide visibly across the 3D stage and 2D lighting plot simultaneously.
- Smooth orbital camera damping, visible softbox light-fixture cones that dim/tint live with Kelvin and gel selection, and subtle viewfinder frame reticle cues.
- Full prefers-reduced-motion compliance snapping preset transitions cleanly without idle camera drift.

## Imagery
100% procedural Three.js 3D curved seamless cyclorama stage, matte plaster plinth, 4 richly modeled procedural subjects (Classical Faceted Portrait Bust, Fluted Ceramic Vessel, Machined Studio Monolith Speaker, Cut-Crystal Perfume Flacon with clearcoat refraction), visible 3D softbox/barn-door light fixtures with glowing emitter faces and directional stands, plus crisp inline SVG 2D top-down lighting plot.

## Tone
Technical, cinematic, tactile, precision-calibrated, zero clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-studio-lighting-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
