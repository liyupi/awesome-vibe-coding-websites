# 3D PCB Circuit Board Inspector

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive Three.js 4-layer 3D PCB hardware inspector and thermal lab for [BRAND] showcasing [BOARD_MODEL] ([BOARD_SPEC], engineered in [CITY]). Staged on a matte obsidian ESD bench accented with 24k immersion gold, brushed copper planes, and signal cyan telemetry, users orbit a richly detailed procedural 3D circuit board with sculpted QFN SoC, PMIC regulator, USB-C connector, power inductors, shielded RF module, SMD passives, gold vias, silkscreen legends, and flowing animated signal pulses. Users scrub a 0-100% 4-Layer Stackup Explode slider, toggle live Thermal Heatmap Mode (driven by a real-time Compute Load 1W–18W slider showing 28°C–78°C infrared hotspots), click any IC directly in 3D to inspect reference designator, pinout diagram, thermal readout, and BOM unit cost, swap 5 solder-mask colors (Classic Emerald, Matte Obsidian, Royal Cobalt, Signal Red, Arctic White), and export a high-DPI 3D + BOM Fabrication Card PNG offline.

- Audience: Hardware startups, embedded engineers, robotics/IoT teams, devtool companies, and hardware investor/product showcases.
- Goal: Deliver an awe-inspiring, technically authentic 3D electronics inspection studio with genuine interactive multi-layer stackup, thermal physics, and BOM export.
- Tone: Precision hardware engineering — dark ESD bench elegance, surgical telemetry, luminous gold/copper craft, zero sci-fi clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative asset URLs resolve cleanly from any subdirectory.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Initialize WebGLRenderer with antialias: true, preserveDrawingBuffer: true, PCFSoftShadowMap, ACESFilmicToneMapping, and a crisp Canvas2D board-layout fallback if WebGL fails — zero console errors.
  - Generate high-resolution procedural CanvasTextures for Top Solder Mask + Immersion-Gold Copper Traces + Crisp White Silkscreen (with [BRAND] and [BOARD_MODEL] legend), Internal L2 Ground Copper Pour, Internal L3 Split Power Rails, Bottom Copper L4, and a dynamic Infrared Thermal Heatmap CanvasTexture computed from component wattage and the live Compute Load slider.
  - Centralize brand variables, 10 inspectable BOM components (U1 Main Neural SoC, U2 PMIC Buck Controller, U3 LPDDR5 Memory, U4 Wireless RF Shield, J1 USB-C PD 3.1 Port, J2 20-Pin GPIO Header, L1/L2 Shielded Power Inductors, Y1 48MHz Quartz Crystal, D1 Status RGB LED) with pinout metadata, thermal resistance, and volume BOM pricing in src/content.ts.
  - Implement offline 2400x1350 Fabrication Spec & BOM Card PNG export combining the captured 3D PCB render, layer stackup callout, thermal peak readout, and structured BOM table.

## Variables
- [BRAND] — Hardware company name (default: "TraceCore"). Invented embedded/robotics hardware brand
- [BOARD_MODEL] — Circuit board model code (default: "EdgeCore R4"). PCB model identifier printed on silkscreen and header
- [BOARD_SPEC] — Stackup & finish summary (default: "4-Layer FR-4 · ENIG Gold · 1.6mm"). Fabrication summary shown in telemetry bar
- [CITY] — Hardware engineering city (default: "Austin"). Engineering lab credit on silkscreen and exported spec sheet
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-pcb-circuit-board-inspector in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-pcb-circuit-board-inspector · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
