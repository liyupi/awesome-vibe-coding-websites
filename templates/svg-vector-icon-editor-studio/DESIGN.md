---
name: "SVG Vector Icon Editor Studio"
colors:
  carbon_canvas: "#0E1013"
  graphite_panel: "#16191E"
  crisp_white_ink: "#F3F5F8"
  vector_cyan: "#38BDF8"
  bezier_coral: "#FB7185"
  drafting_hairline: "#272C35"
typography:
  brand_wordmark_modal_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  tool_labels_layer_names_inspector_controls: { family: "Inter", weights: [400, 500, 600] }
  coordinates_x_y_w_h_zoom_hex_colors_svg_code_output: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "True desktop creative-app layout at 1440x900: 48px top bar (Brand, Artwork Preset switcher, Tool selector V/A/P/R/O/S/L, Undo/Redo, Zoom, Export menu), left 230px Layers & Artboard Tree, central full-height zoomable SVG Canvas with rulers & floating bottom quick-toggle bar (Grid, Keylines, Snap, Artboard BG), right 300px Properties Inspector + live 16/24/48/128px Optical Preview Matrix. On mobile (390x844), clean top artboard (44vh) + compact tool strip + tabbed Layers / Style / Export panels below."
radius: "Instrument precision: 4px numeric inputs & swatches, 6px toolbar buttons, 10px floating canvas pills."
---

# SVG Vector Icon Editor Studio — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Carbon Canvas** `#0E1013` — Infinite artboard surround behind the pixel-grid frame
- **Graphite Panel** `#16191E` — Tool rail, layers panel, and right properties inspector
- **Crisp White Ink** `#F3F5F8` — Primary labels, icons, and active numeric inputs
- **Vector Cyan** `#38BDF8` — Selection bounding boxes, snap alignment guides, and active tool highlight
- **Bezier Coral** `#FB7185` — Cubic Bezier tangent handles, anchor points, and keyline guide accents
- **Drafting Hairline** `#272C35` — 1px panel frames, ruler ticks, and subtle pixel grid lines

## Typography
- **Brand wordmark & modal titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Tool labels, layer names & inspector controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Coordinates X/Y/W/H, zoom %, hex colors & SVG code output** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: True desktop creative-app layout at 1440x900: 48px top bar (Brand, Artwork Preset switcher, Tool selector V/A/P/R/O/S/L, Undo/Redo, Zoom, Export menu), left 230px Layers & Artboard Tree, central full-height zoomable SVG Canvas with rulers & floating bottom quick-toggle bar (Grid, Keylines, Snap, Artboard BG), right 300px Properties Inspector + live 16/24/48/128px Optical Preview Matrix. On mobile (390x844), clean top artboard (44vh) + compact tool strip + tabbed Layers / Style / Export panels below.
- Radius: Instrument precision: 4px numeric inputs & swatches, 6px toolbar buttons, 10px floating canvas pills.

## Motion
- Crisp 60fps direct-manipulation drag, resize, rotate, and Bezier handle feedback with live magenta/cyan snap alignment lines.
- Instant synchronized updates across the live 16/24/48/128px Light/Dark optical preview matrix as any vertex or stroke changes.
- Smooth drawer reveal for the Live SVG / React TSX Code Inspector.

## Imagery
100% code-drawn interactive SVG vector artwork, rulers, keyline overlays, and live optical size previews.

## Tone
Razor-sharp geometric instrument, dark-room drafting precision, crisp mono geometry metrics.

---
— Prompt by VibeFather · https://vibefather.ai/t/svg-vector-icon-editor-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
