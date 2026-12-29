# 3D Modular Synthesizer Eurorack Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], an interactive Three.js 3D bespoke Eurorack modular synthesizer case configurator and live Web Audio sound laboratory showcasing the [CHASSIS_SERIES] built in [WORKSHOP_CITY] (pricing in [CURRENCY_SYMBOL], delivery: [LEAD_TIME]). Visitors orbit a procedurally generated 3D machined-aluminum 84HP skiff case, switch chassis cheek finishes, swap original VCO/VCF/Delay/Sequencer/Envelope/Wavefolder modules across 5 live rack slots with real-time 3D geometry and HP/mA recalculation, route glowing drooping 3D silicone patch cables between 3.5mm jacks, and play real Web Audio API analog synth tones via an 8-step sequencer and audition keyboard pads with a live 60fps CRT oscilloscope readout and slide-over build quote drawer — all running 100% locally with zero external assets, zero backend APIs, and zero calendar dates.

- Audience: Electronic musicians, sound designers, hardware synth builders, bespoke audio storefronts, and creative developers looking for an interactive 3D hardware configurator with live Web Audio.
- Goal: Let visitors visually assemble a bespoke 84HP Eurorack skiff in interactive 3D, hear genuine analog-style synth patches shaped by their chosen modules and patch cables, inspect real HP and PSU milliamp specs, and export or reserve a custom build quote.
- Tone: Tactile industrial engineering and cassette-futurism studio laboratory: crisp silkscreen clarity, calibrated phosphor telemetry, authoritative hardware detail, zero gimmickry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and configure display, sans, and mono font families in tailwind.config.ts.
  - Centralize all brand variables ([BRAND], [CHASSIS_SERIES], [WORKSHOP_CITY], [CURRENCY_SYMBOL], [LEAD_TIME]), 3 skiff chassis finishes (Raw Brushed Aluminum, Stealth Anodized Carbon, Oiled Walnut Cheeks), 8 original fictional Eurorack modules (PG-101 Dual VCO 18HP, PG-204 Ladder VCF 16HP, PG-310 Analog Delay 16HP, PG-408 8-Step Sequencer 20HP, PG-502 Dual ADSR Env 14HP, PG-601 Sub-Harmonic Osc 18HP, PG-705 Stereo Wavefolder 16HP, PG-809 Clock & LFO Hub 14HP — each with HP width, +12V/-12V mA draw, price, faceplate theme, knob count, jack positions, and description), 4 preset patch routings, 4 toggleable silicone patch cable routes, and default 8-step musical sequence notes in src/content.ts.
  - Build the 3D skiff scene strictly with procedural Three.js meshes, procedural CanvasTexture silkscreen faceplates and brushed-metal roughness maps, OrbitControls with damping, raycasted click-to-select rack slots, TubeGeometry drooping catenary silicone patch cables with soft emissive glow, and crisp studio 3-point + rim lighting so the dark aluminum skiff and colored cables read brightly and sharply in WebGL without any external .glb or HDRI files.
  - Implement a dedicated local Web Audio API analog synth engine (src/audio/synthEngine.ts) featuring dual detuned oscillators (sawtooth/square/triangle), resonant lowpass BiquadFilter, feedback DelayNode, LFO modulation routed when the LFO cable is patched, AnalyserNode feeding a 60fps HTML Canvas CRT oscilloscope, and an 8-step clock scheduler. AudioContext initializes strictly on first user gesture and starts muted/stopped until tapped.
  - Persist current 5-slot module rack configuration, skiff cheek finish, active patch cables, synth parameter settings (waveform, cutoff, resonance, delay time, BPM, active sequencer steps), and quote accessories in localStorage keyed by [BRAND].

## Variables
- [BRAND] — Modular synth studio brand name (default: "PatchGrid Studio"). Fictional hardware studio name shown in the top bar, skiff nameplate silkscreen, and build quote sheet.
- [CHASSIS_SERIES] — Flagship Eurorack skiff model label (default: "Skiff-84 · 3U Machined Case"). Short hardware series label displayed in the header badge and quote summary.
- [WORKSHOP_CITY] — Fabrication workshop location (default: "Portland · Analog Assembly"). Fictional assembly studio subtitle shown on the spec drawer and footer credit.
- [CURRENCY_SYMBOL] — Currency symbol for modules and quotes (default: "$"). Currency symbol prefixed to skiff base price, module prices, and total quote.
- [LEAD_TIME] — Custom bench-build turnaround note (default: "Bench-tested in 4–6 business days"). Relative turnaround text shown inside the build quote drawer (zero calendar dates).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-modular-synthesizer-eurorack-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-modular-synthesizer-eurorack-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-synthesizer-eurorack-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
