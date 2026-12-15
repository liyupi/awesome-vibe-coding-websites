---
name: "Node-Based WebGL Shader Graph Lab"
colors:
  optical_void: "#0B0D12"
  node_slate: "#151923"
  port_hairline: "#272F40"
  studio_ink: "#F1F5F9"
  float_cyan: "#38BDF8"
  color_magenta: "#F472B6"
typography:
  studio_brand_mark_preset_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  node_controls_palette_inspector_ui: { family: "Inter", weights: [400, 500, 600] }
  generated_glsl_code_uniform_values_fps_node_counts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 1440x900 dark IDE: 48px top command bar, 220px left collapsible Node Library Palette, central 55% Interactive Bezier Node Graph Canvas, and 45% right Split Stack (top: prominent Three.js 3D Live Material Preview with mesh/lighting pills; bottom: Selected Node Inspector + tabbed Generated GLSL Code view). Mobile 390x844 stacks a bold 44vh live 3D shader preview over tabbed Graph / Nodes / GLSL Code panels."
radius: "Precision node IDE: 6px node cards, 4px code blocks & sliders, 999px port sockets & mesh pills."
---

# Node-Based WebGL Shader Graph Lab — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Optical Void** `#0B0D12` — Graph canvas and 3D shader viewport backdrop
- **Node Slate** `#151923` — Shader node bodies, sidebars, and GLSL code drawer
- **Port Hairline** `#272F40` — 1px node frames, grid dots, and panel borders
- **Studio Ink** `#F1F5F9` — Node titles, code tokens, and high-contrast labels
- **Float Cyan** `#38BDF8` — Scalar port wires, active selections, and compile OK accent
- **Color Magenta** `#F472B6` — Vec3/Color ports and gradient ramp highlights

## Typography
- **Studio brand mark & preset headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Node controls, palette & inspector UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Generated GLSL code, uniform values, FPS & node counts** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Full-bleed 1440x900 dark IDE: 48px top command bar, 220px left collapsible Node Library Palette, central 55% Interactive Bezier Node Graph Canvas, and 45% right Split Stack (top: prominent Three.js 3D Live Material Preview with mesh/lighting pills; bottom: Selected Node Inspector + tabbed Generated GLSL Code view). Mobile 390x844 stacks a bold 44vh live 3D shader preview over tabbed Graph / Nodes / GLSL Code panels.
- Radius: Precision node IDE: 6px node cards, 4px code blocks & sliders, 999px port sockets & mesh pills.

## Motion
- Continuous 60fps procedural shader animation & smooth damped 3D orbit (respecting prefers-reduced-motion pause default).
- Elastic Bezier cable curves following dragged nodes and magnetic socket snap glow.
- Zero-flicker live uniform updates on slider drag.

## Imagery
100% live-compiled WebGL2 procedural 3D shaders and crisp SVG Bezier node-graph cables.

## Tone
Optical dark-room precision, technical craft, radiant procedural 3D showcase, zero fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/node-based-webgl-shader-graph-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
