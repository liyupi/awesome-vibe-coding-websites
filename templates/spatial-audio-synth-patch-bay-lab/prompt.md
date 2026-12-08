# Spatial Audio Synth Patch Bay Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A playable dark-aluminum modular Eurorack synthesizer and spatial stereo-panning lab named [BRAND] ([CHASSIS_CODE]). Powered purely by real client-side Web Audio API nodes (zero external sample files), allowing musicians and curious visitors to tweak dual oscillators, filter cutoff/resonance, patch real SVG catenary modulation cables, drag a sound source across an XY stereo field radar, play a 13-key synth strip (click or computer keyboard), and watch a live Phosphor Amber Canvas oscilloscope.

- Audience: Sound designers, synth enthusiasts, creative developers, and music producers exploring tactile browser instruments.
- Goal: Deliver an unforgettable, immediately playable hardware-grade modular synth experience in the browser with genuine audio synthesis and zero friction.
- Tone: Studio hardware precision — tactile anodized aluminum, glowing amber CRT trace, crisp silk-screened legends, and authentic Web Audio responsiveness.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Build a clean, crash-proof Web Audio API synthesis engine in src/synthEngine.ts (Osc A + Osc B -> BiquadFilter lowpass -> StereoPanner + Delay/Feedback spatial width -> Master Gain -> AnalyserNode) initialized strictly upon first user gesture, with real dynamic gain connections controlled by active patch-bay cables and an unmistakable Master Power / Mute switch
  - Keep 6 factory presets, note frequencies, patch definitions, and labels in src/content.ts keyed off [BRAND], [CHASSIS_CODE], [DEFAULT_PRESET], [DEFAULT_ROOT], and [RACK_TAGLINE], saving active preset and custom patches to localStorage

## Variables
- [BRAND] — Modular synth unit name (default: "VektorRack-04"). Invented hardware synth model name
- [CHASSIS_CODE] — Silk-screened faceplate serial (default: "MODULAR SPATIAL SYNTH · 84HP"). Micro-label on top aluminum bezel
- [DEFAULT_PRESET] — Initial loaded patch preset (default: "Amber Blade Lead"). Default active preset name
- [DEFAULT_ROOT] — Displayed reference pitch badge (default: "C4 · 261.6 Hz"). Displayed on oscillator monitor
- [RACK_TAGLINE] — Subtitle under unit name (default: "Dual-Oscillator Web Audio Patch Bay & Stereo Field Lab"). Compact hardware descriptor
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spatial-audio-synth-patch-bay-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/spatial-audio-synth-patch-bay-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/spatial-audio-synth-patch-bay-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
