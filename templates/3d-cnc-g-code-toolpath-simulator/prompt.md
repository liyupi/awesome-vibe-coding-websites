# 3D CNC G-Code Toolpath Simulator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-complex, industrial-grade Three.js 3D CNC & Additive G-Code Toolpath Simulator for [BRAND] preloaded with '[PART_NAME]' ('[MACHINE_MODE]', '[UNITS_LABEL]'). Styled in precision machine-shop obsidian (`#0D1015`), anodized gunmetal panels (`#161B24`), rapid-move amber (`#F59E0B`), cutting-feed cyan (`#22D3EE`), finishing emerald (`#10B981`), and plunge-warning coral (`#FB7185`), it pairs a genuine real-time **RS-274 G-Code Parser & Arc Interpolator** with a high-craft Three.js 3D CAM viewport. Features: (1) Real Editable Syntax-Highlighted G-Code Console (left/right docked) supporting `G00`, `G01`, `G02`, `G03` (both `I/J` center-offset and `R` radius arcs subdivided into smooth 3D curves!), `G90/G91`, `F` feedrate, `S` spindle RPM, and comments; clicking any line jumps the animated 3D spindle straight to that exact XYZ coordinate, and typing edits live-recomputes the entire 3D toolpath & cycle time with instant syntax diagnostics!; (2) Interactive Three.js 3D Toolpath & Animated Machine Viewport showing a precision T-slot machine bed grid, translucent brushed-aluminum stock billet box with work-coordinate origin triad (`G54`), crisp multi-color toolpath segments (Color Modes: `Move Type` Rapid/Cut/Arc/Plunge OR `Feedrate Heatmap`), completed-vs-remaining path dimming as the live spinning Collet + Carbide Endmill (or Heated Extruder Nozzle in Additive Preset!) glides smoothly along the programmed path; (3) Dual **Layer / Z-Pass Scrubber** & **Segment Progress Timeline** with Play/Pause/Step/Speed (`0.5x–20x`) transport controls; (4) **5 Rich Real Multi-Pass CAM Programs** generated procedurally in crisp, valid G-code (1. 5-Blade Billet Impeller Pocket with spiral adaptive clearing & finishing arcs; 2. Precision Bolt-Circle Servo Flange with counterbores & circular pockets; 3. 3D Sine-Wave Architectural Relief Surface; 4. Involute Gear Blank Contour & Hub; 5. Additive Spiral Vase Mode with 48 Z-layers); (5) Live Machinist Telemetry HUD (Est. Cycle Time `mm:ss`, Cutting vs Rapid Distance `mm`, Rapid Ratio %, Max Depth `Z`, Stock Bounding Envelope `X×Y×Z`, Live XYZ DRO Digital Readout, Active `F/S/T` modal states, and Material Removal Rate `cm³/min`); and (6) True Offline Exports (verified `.gcode` download, 2x High-DPI Studio Toolpath `.png`, CSV Move Telemetry, and `@media print` Machinist Setup & Tooling Sheet PDF).

- Audience: CNC machinists, CAM engineers, hardware startup teams, 3D-printing makers, and mechanical engineering students.
- Goal: Deliver a razor-sharp, authentically parsed 3D CAM G-code verification workbench that looks like flagship desktop manufacturing software on frame 1.
- Tone: Machined industrial precision: high-contrast dark optical viewport, crisp DRO digital readouts, zero bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 13+ modular TypeScript files across src/engine/ (gcodeParser.ts parsing real G0/G1/G2/G3/G90/G91/F/S/M/T commands with exact circular/helical arc interpolation, bounds calculation, per-Z-layer indexing & accurate acceleration-aware cycle-time estimation, camGenerators.ts procedurally emitting clean authentic RS-274 G-code programs for all 5 complex multi-pass parts so every program has 250–800 real executable lines!, scene3d.ts Three.js 3D toolpath BufferGeometry renderer with vertex-color move-type/feedrate shading, translucent stock billet, T-slot vise/table grid, G54 origin axes, spinning animated collet + fluted endmill, and smooth camera presets Isometric/Top/Front/Side), src/store/ (camStore.ts), src/components/ (TopBar.tsx, GCodeEditorPane.tsx, Viewport3D.tsx, TransportScrubber.tsx, DroTelemetryPanel.tsx, SetupSheetView.tsx), and src/exporters/ (exportGcode.ts).
  - Open pre-positioned at ~62% progress along the Billet Impeller Pocket program so frame 1 immediately showcases BOTH vibrant completed cyan/emerald machined arcs AND ghostly upcoming preview toolpath lines with the spinning carbide endmill engaged right on the active cut!
  - Synchronize clicking any line in GCodeEditorPane with jumping the 3D spindle to that line, and highlight the active executing G-code line smoothly during playback.
  - Implement full offline exports: `.gcode` text file download, 2x studio PNG capture, move-log CSV, and `@media print` Machinist Setup & Tool Sheet PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 5 parts, editing G-code live, toggling Rapids/Stock/Feedrate-Heat, scrubbing Z-layers, and exports with zero console errors.

## Variables
- [BRAND] — CAM simulator name (default: "MillTrace CAM"). Invented CNC/CAM tool name
- [PART_NAME] — Default machined part (default: "Billet Impeller Pocket"). Initial loaded G-code part program
- [MACHINE_MODE] — Machine profile badge (default: "3-Axis VMC · 6061-T6"). Machine & stock material badge
- [UNITS_LABEL] — Units & feedrate label (default: "mm · mm/min"). Machining units badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-cnc-g-code-toolpath-simulator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-cnc-g-code-toolpath-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
