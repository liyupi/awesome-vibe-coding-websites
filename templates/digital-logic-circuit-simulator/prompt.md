# Digital Logic Circuit Simulator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A precision dark-slate Digital Logic Circuit Simulator & Multi-Channel Timing Analyzer for [BRAND] (opening with '[CIRCUIT_NAME]', clock '[CLOCK_HZ]', '[VOLTAGE]' logic probe telemetry). Styled like a matte-black hardware laboratory oscilloscope (deep obsidian-slate dot-grid bench, crisp phosphor emerald HIGH traces, dim slate LOW traces, warm gold probe/clock indicators, clean IEC/ANSI vector gate symbols), it combines: (1) Left Component Library (Inputs & Clocks, Basic Gates, Combinational MSI, Sequential Flip-Flops, Displays & Probes — click or drag to place), (2) Dominant Zoomable/Pannable Schematic Canvas where users drag components, click pins to wire orthogonal/curved signal buses, click Input Switches to toggle 0/1 live, pause/step/run the Master Clock (0.5–10 Hz + single-step edge trigger), and inspect glowing 7-segment hex displays and LEDs, (3) Docked Multi-Channel Logic Analyzer Waveform Oscilloscope plotting real-time digital HIGH/LOW square-wave traces for probed signals and clock edges, and (4) Right Inspector & Auto Truth Table Drawer showing live Boolean expression / evaluated Truth Table rows (highlighted for the current active input state!), propagation delay ticks, 6 one-click pre-built circuits, Undo/Redo + localStorage, and offline Schematic SVG, high-DPI PNG, and Netlist JSON export.

- Audience: Computer science students, electrical engineering learners, hardware hobbyists, educators, and developer-tool makers.
- Goal: Make digital logic and computer architecture immediately tactile, visually luminous, and genuinely interactive on frame 1.
- Tone: Laboratory oscilloscope precision, tactile hardware engineering craft, luminous dark-bench clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Bundle @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Build a genuine discrete-event digital circuit simulation engine (src/engine/simulator.ts) supporting multi-tick propagation, rising-edge D-Flip-Flop clocking, SR latches, 4-bit binary addition, 2:1 MUX, all 7 standard logic gates, interactive Input switches, adjustable Clock oscillator, LEDs, 7-segment Hex display decoder, and automatic Truth Table enumeration (for circuits with <= 5 inputs) plus circular buffer waveform history for the Logic Analyzer.
  - Author 6 complete, neatly routed, non-overlapping schematic presets in src/content.ts: (1) 4-Bit Counter & 7-Seg Hex Display (default running live on load), (2) Full Adder with Carry, (3) 4-Bit Ripple Carry Adder, (4) SR & D-Latch Memory Cell, (5) 4-Bit Multiplexed Logic Unit, (6) 3-Phase Traffic Light State Machine.
  - Render crisp ANSI/IEEE vector logic gate symbols, clickable pin terminals with hover snap rings, orthogonal/rounded wire routing that glows bright phosphor emerald (#10B981) on HIGH (1) and slate (#334155) on LOW (0), animated signal pulse dots on clock edges, drag-to-move nodes, delete/select tools, and 50-step Undo/Redo + localStorage persistence.
  - Build a real-time Canvas2D Multi-Channel Logic Analyzer oscilloscope docked beneath the schematic plotting crisp digital square waves with rising-edge markers and pause/zoom controls.
  - Include true offline exports: crisp Schematic `.svg` download, high-DPI `.png` render, and Netlist `.json` save/load. Respect prefers-reduced-motion and guarantee zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Logic lab brand name (default: "GateLab"). Invented digital hardware workbench name
- [CIRCUIT_NAME] — Default circuit title (default: "4-Bit Counter & Hex Display"). Initial live running schematic preset
- [CLOCK_HZ] — Default clock rate label (default: "2.0 Hz"). Initial oscillator frequency indicator
- [VOLTAGE] — Logic family badge (default: "3.3V CMOS"). Hardware specification badge in header
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/digital-logic-circuit-simulator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/digital-logic-circuit-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/digital-logic-circuit-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
