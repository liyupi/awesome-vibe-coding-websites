---
name: "Browser Vector Canvas Design IDE"
colors:
  canvas_obsidian: "#1E1E22"
  panel_charcoal: "#26262B"
  hairline_graphite: "#34343B"
  ui_crisp_white: "#F3F4F6"
  vector_selection_blue: "#0D99FF"
  redline_measure: "#FF4D6D"
typography:
  ide_chrome_layer_tree_inspector_controls_artboard_text: { family: "Inter", weights: [400, 500, 600, 700] }
  coordinates_x_y_w_h_hex_tokens_zoom_dev_mode_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport 1440x900 native IDE shell: 44px top toolbar, 248px left Layers/Tokens rail, fluid infinite SVG canvas center, 272px right Design/Dev-Code inspector, and 26px subtle status strip (`Zoom`, `Coords`, `Snap`, `Shortcut Hints`). Mobile 390x844 displays full-width touch-zoomable canvas with slide-up Layers & Inspector sheets."
radius: "Tight precision IDE geometry: 6px tool buttons, 5px numeric scrubber inputs, 2px resize handles."
---

# Browser Vector Canvas Design IDE — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Canvas Obsidian** `#1E1E22` — Infinite workspace viewport background
- **Panel Charcoal** `#26262B` — Top toolbar, left layer tree, and right inspector panels
- **Hairline Graphite** `#34343B` — Crisp 1px IDE panel dividers and inputs
- **UI Crisp White** `#F3F4F6` — Primary labels, icons, and active tab ink
- **Vector Selection Blue** `#0D99FF` — Selection bounding boxes, resize handles, and active tool pill
- **Redline Measure** `#FF4D6D` — Smart alignment guides and spacing distance badges

## Typography
- **IDE chrome, layer tree, inspector controls & artboard text** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Coordinates (X/Y/W/H), HEX tokens, zoom % & Dev-Mode code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Full-viewport 1440x900 native IDE shell: 44px top toolbar, 248px left Layers/Tokens rail, fluid infinite SVG canvas center, 272px right Design/Dev-Code inspector, and 26px subtle status strip (`Zoom`, `Coords`, `Snap`, `Shortcut Hints`). Mobile 390x844 displays full-width touch-zoomable canvas with slide-up Layers & Inspector sheets.
- Radius: Tight precision IDE geometry: 6px tool buttons, 5px numeric scrubber inputs, 2px resize handles.

## Motion
- Zero-latency 60fps SVG pan, zoom, drag, and 8-handle corner resizing with snapping redlines.
- Instant live canvas re-theming when adjusting any color or radius token in the Tokens panel.
- Smooth prototype modal transition previewing linked artboard screens.

## Imagery
100% live vector SVG artboards, icons, and crisp geometric design components.

## Tone
Pro dark CAD/UI-editor craftsmanship: pixel-crisp 1px hairlines, `#0D99FF` vector handles, zero visual bloat, and silky 60fps canvas manipulation.

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-vector-canvas-design-ide · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
