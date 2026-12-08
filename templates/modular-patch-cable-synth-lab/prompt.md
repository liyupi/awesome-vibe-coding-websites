# Modular Patch Cable Synth Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile Web Audio Eurorack modular synthesizer rack ([BRAND], initial preset '[DEFAULT_PATCH]', tempo '[DEFAULT_BPM]') featuring draggable glowing SVG catenary patch cables connecting 6 hardware modules, live AnalyserNode CRT oscilloscope, 8-step CV sequencer, rotary drag knobs, and 1-octave playable keys.

- Audience: Electronic musicians, sound designers, creative coders, synth enthusiasts, and product designers who love tactile digital instruments.
- Goal: Deliver an immediately playable, jaw-droppingly authentic modular synth experience where pulling and plugging a single patch cable audibly transforms the sound and oscilloscope in real time.
- Tone: Anodized brushed-aluminum studio hardware — warm walnut wooden side cheeks, recessed hex-nut patch jacks, glowing amber/emerald LEDs, drooping braided patch cords, and crisp silk-screened faceplate legends.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a genuine click-to-unlock Web Audio API modular routing engine (`src/lib/modularAudio.ts`) where actual AudioNode connections (VCO1/VCO2 oscillators -> BiquadFilterNode VCF -> GainNode VCA -> Stereo DelayNode -> Master Limiter -> AnalyserNode) and LFO/ADSR CV modulation depths dynamically reflect the user's active patch cable list.
  - Render drooping catenary SVG patch cables in an overlay layer bound to live jack DOM coordinates (`getBoundingClientRect` + ResizeObserver), supporting both click-source-then-click-dest AND drag-from-jack-to-jack patching, click-cable-to-unplug, cable opacity toggle, rotary knob vertical pointer drag, and real 60fps HTML5 Canvas CRT oscilloscope waveform rendering.

## Variables
- [BRAND] — Modular synthesizer skiff brand (default: "PatchSkiff"). Invented boutique Eurorack synthesizer name
- [DEFAULT_PATCH] — Initial loaded preset name (default: "Berlin Arpeggio"). Starter patch pre-cabled on frame 1
- [DEFAULT_BPM] — Initial sequencer clock display (default: "118 BPM"). Initial sequencer tempo label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/modular-patch-cable-synth-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/modular-patch-cable-synth-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
