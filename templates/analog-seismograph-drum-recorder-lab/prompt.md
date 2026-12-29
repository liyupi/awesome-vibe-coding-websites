# Analog Seismograph Drum Recorder Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade tactile analog rotating-drum seismograph studio crafted for [BRAND] ([MODEL_NO], station [STATION_CODE]), featuring a real-time Canvas2D moving archival-paper ink stylus tracing live damped P-wave, S-wave, and surface-wave tremors, knurled brass rotary dials for gain, damping, drum speed, magnitude, and focal depth, a click-to-trigger micro-quake impulse hammer, an interactive crustal epicenter cross-section, a live Modified Mercalli Intensity ledger, procedural Web Audio mechanical sound synthesis, and offline high-DPI seismogram strip PNG export.

- Audience: Design engineers, tactile UI enthusiasts, earth-science educators, students, and lovers of analog laboratory instrumentation.
- Goal: Deliver an immediately playable, physically believable browser instrument where every brass dial, mechanical toggle, ink trace, sound cue, and exported archival strip feels tactile and mathematically grounded.
- Tone: Museum-grade electromechanical precision, tactile warmth, archival clarity, and scientific authority.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve cleanly from any subpath with no source maps.
  - Import @fontsource/playfair-display (600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx and map them to Tailwind font families serif, sans, and mono.
  - Isolate the damped harmonic oscillator physics and P-wave/S-wave/Surface-wave packet generator in src/seismoEngine.ts, Web Audio procedural synthesis in src/audioEngine.ts, high-DPI archival PNG export in src/exportStrip.ts, and all station copy, fault presets, and Mercalli definitions in src/content.ts.
  - Gate Web Audio AudioContext creation strictly behind the first user gesture, default audio output to soft comfortable gain, and provide an always-visible mute/unmute brass switch in the top faceplate.
  - Pre-seed the drum ring buffer on mount with realistic historical wrapped trace lines and an initial calibration wave packet so the hero drum looks alive and authentic on the very first frame.
  - Respect prefers-reduced-motion by disabling continuous subtle vibration jitter and rendering stepped clean waveform ticks while preserving full interactive triggering and PNG export.

## Variables
- [BRAND] — Instrument maker or observatory name (default: "Alder & Vance Geophysical"). Engraved onto the riveted brushed-brass nameplate plaque and PNG strip header.
- [MODEL_NO] — Instrument model designation (default: "Model MK-IV Drum Recorder"). Displayed next to the brand plaque and inside the calibration metadata.
- [STATION_CODE] — Seismic vault callsign and location (default: "AV-04 · CALDERA RIDGE"). Stamped onto the live drum paper margin, telemetry bezel, and exported PNG chart.
- [DEFAULT_FAULT] — Default preloaded seismic fault scenario (default: "Shallow Strike-Slip (M 4.8)"). Highlighted default impulse preset on the console.
- [CALIBRATION_NOTE] — Instrument calibration inscription (default: "Pendulum Period 1.0s · Paper 60 mm/min"). Printed on the bottom brass plinth and exported archival seismogram footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/analog-seismograph-drum-recorder-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/analog-seismograph-drum-recorder-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/analog-seismograph-drum-recorder-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
