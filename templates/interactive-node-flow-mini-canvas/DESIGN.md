---
name: "Interactive Node Flow Mini Canvas"
rounded: "full"
colors:
  studio_obsidian: "#0A0B0F"
  frame_graphite: "#0E1118"
  node_slate: "#141923"
  metallic_edge: "#242C3D"
  pulse_emerald: "#10B981"
  telemetry_cyan: "#22D3EE"
  signal_amber: "#F59E0B"
  ink_primary: "#F1F5F9"
  ink_muted: "#94A3B8"
typography:
  component_node_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_status_badges: { family: "Inter", weights: [400, 500, 600] }
  endpoints_latencies_json_inspector_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport flex-centered stage (min-h-screen w-full p-4 md:p-8) with zero page header or footer. Desktop canvas frame fills min(94vw, 1080px) wide by min(82vh, 650px) tall; internal toolbar is 48px high; interactive graph arena takes ~440px height with 20px dot-grid; docked payload inspector strip sits neatly at the bottom inside the frame (156px height, collapsible). Mobile (< 768px) renders a single clean responsive frame (w-full max-w-[366px], zero horizontal overflow) with stacked vertical nodes spaced 52px apart."
radius: "Outer studio frame 20px, draggable node cards 14px, docked inspector container 12px, toolbar buttons and status pills 9999px (full pill), port sockets 9999px (10px circles)."
---

# Interactive Node Flow Mini Canvas — Design System

## Overview
Build a standalone, zero-chrome Interactive Node Flow Mini Canvas UI component for [BRAND] centered on a pure dark dot-grid studio backdrop (#0A0B0F). Inside a precision metallic dark frame, four connected automation nodes—Event Trigger, Intent Router, Vector Search, and Action Webhook—can be dragged freely while pure SVG cubic Bezier wires dynamically re-route at 60fps with animated glowing emerald/cyan data-packet pulses. Users can click Run Pipeline to watch sequential step-by-step execution status rings and millisecond latency badges, click any node to inspect its structured JSON payload, and open a compact bottom-right floating Controls & Code pill to tweak simulation settings or copy the standalone TSX component.

- Audience: Frontend engineers, design engineers, AI tooling founders, and product designers seeking a lightweight, zero-dependency interactive node-graph component.
- Tone: Precision technical instrument — crisp, tactile, luminous on obsidian, restrained and legible.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Obsidian** `#0A0B0F` — Full-viewport zero-chrome studio stage background with architectural dot-grid
- **Frame Graphite** `#0E1118` — Main mini-canvas enclosure background with subtle radial center illumination
- **Node Slate** `#141923` — Draggable node card surface and docked payload inspector panel
- **Metallic Edge** `#242C3D` — Crisp 1px metallic node borders, port socket rings, and inactive Bezier wire tracks
- **Pulse Emerald** `#10B981` — Primary Run Pipeline action, completed node status rings, and outgoing signal beams
- **Telemetry Cyan** `#22D3EE` — Glowing data-packet cores, selected node rim glow, active Bezier trace, and JSON keys
- **Signal Amber** `#F59E0B` — Fault simulation badge, JSON numeric tokens, and warning indicator state
- **Ink Primary** `#F1F5F9` — Node headings, primary button text contrast, and active toolbar copy
- **Ink Muted** `#94A3B8` — Monospace node subtitles, latency units, and secondary metadata

## Typography
- **Component & node headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI controls & status badges** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Endpoints, latencies, JSON inspector & code drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport flex-centered stage (min-h-screen w-full p-4 md:p-8) with zero page header or footer. Desktop canvas frame fills min(94vw, 1080px) wide by min(82vh, 650px) tall; internal toolbar is 48px high; interactive graph arena takes ~440px height with 20px dot-grid; docked payload inspector strip sits neatly at the bottom inside the frame (156px height, collapsible). Mobile (< 768px) renders a single clean responsive frame (w-full max-w-[366px], zero horizontal overflow) with stacked vertical nodes spaced 52px apart.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector UI: crisp 1px metallic borders, inline SVG cubic Bezier wires with luminous gradients and subtle glow filters, geometric dot-grid backdrop, and Lucide vector icons. Zero external images or photography.

## Shapes
- Border radius: Outer studio frame 20px, draggable node cards 14px, docked inspector container 12px, toolbar buttons and status pills 9999px (full pill), port sockets 9999px (10px circles). (token: `full`)

## Components
- Zero-Chrome Dark Studio Stage (Full-viewport container (min-h-screen w-full flex items-center justify-center overflow-x-hidden p-3 md:p-8) that centers the NodeFlowCanvas cleanly at both 1440x900 desktop and 390x844 mobile without clipping or horizontal scrollbar.)
- Mini Canvas Enclosure & Telemetry Toolbar (Horizontal flex bar with clean hairline divider (rgba(255,255,255,0.07)) separating it from the interactive graph arena below. On mobile (< 768px), wraps cleanly into a compact two-row header keeping 'Run Pipeline' immediately reachable with >= 40px touch target.)
- Draggable 4-Node Graph Arena & Live SVG Bezier Engine (Relative overflow-hidden graph arena (~420px tall on desktop) with a full-bleed pointer-events-none SVG layer underneath the 4 absolutely positioned draggable node cards. Pointer capture allows fluid drag bounded within 16px frame margins. On mobile (< 768px), switches to a responsive vertical flow layout (nodes centered at full width up to 310px, connected top-to-bottom via vertical cubic Bezier SVG paths) where nodes remain draggable vertically/horizontally within bounds and tappable for inspection with zero horizontal overflow.)
- Docked Node Payload Inspector (Full-width bottom strip inside the canvas frame (148px expanded, 38px collapsed) separated by a 1px metallic top hairline, with clean 2-column split on desktop (syntax-highlighted JSON left, compact execution metrics right) and vertical compact view on mobile.)
- Floating Bottom-Right Controls & Code Pill (Fixed bottom-4 right-4 z-50 flex items-center gap-2 container tagged with data-vf-stage-chrome; popovers and modals open cleanly above the viewport edge without causing page scroll.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, marketing hero title, description paragraph, navigation bar, sidebar, or page footer around the standalone component—keep the #0A0B0F dot-grid studio stage 100% pure and zero-chrome.
- Don't: Do NOT forget the exact attribute data-vf-stage-chrome on the fixed bottom-4 right-4 floating Controls/Code/Credit wrapper so automated thumbnail and hover-video capture cleanly frames only the component.
- Don't: Do NOT use any real brand, workflow vendor, cloud provider, or AI model names in code, UI labels, or sample JSON payloads—invent 100% original fictional names.
- Don't: Do NOT display any calendar dates, timestamps with years, or copyright years anywhere in the UI or sample JSON payloads (use relative latencies like '118 ms' and opaque trace IDs like 'tr_89f2a1' instead).
- Don't: Do NOT install heavyweight third-party node graph libraries—implement dragging and cubic Bezier wires cleanly in React + native Pointer Events + pure inline SVG.
- Don't: Do NOT load external CDN fonts, scripts, images, or make any network requests; bundle all fonts via Fontsource and keep dist/ self-contained with base: './' and sourcemap: false.
- Don't: Do NOT allow horizontal overflow on 390x844 mobile viewports; switch gracefully to the vertical node cascade with zero clipped edges.
- Don't: List every third-party font and icon package license in ASSETS.md at the project root.

## Motion
- Continuous 60fps SVG cubic Bezier wire recalculation driven directly by node drag coordinates with zero transition lag during drag.
- Animated luminous data-packet orbs with soft radial glow filters and trailing gradient dashes travel continuously along Bezier equations via requestAnimationFrame (3.0s idle cycle, 0.45s high-intensity burst during pipeline runs).
- Sequential pipeline playback ignites nodes 1 -> 2 -> 3 -> 4 in cascade with spinning cyan/emerald conic border highlight while active, crisp scale-bounce checkmark transition (220ms cubic-bezier(0.22, 1, 0.36, 1)) on completion, and animated millisecond counter.
- Auto-Layout reset smoothly interpolates dragged nodes back to canonical staggered coordinates over 360ms cubic-bezier(0.22, 1, 0.36, 1).
- All motion respects prefers-reduced-motion by disabling continuous ambient packet travel and switching execution highlights to crisp instant state changes.

## Imagery
100% code-drawn vector UI: crisp 1px metallic borders, inline SVG cubic Bezier wires with luminous gradients and subtle glow filters, geometric dot-grid backdrop, and Lucide vector icons. Zero external images or photography.

## Tone
Precision technical instrument — crisp, tactile, luminous on obsidian, restrained and legible.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-node-flow-mini-canvas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
