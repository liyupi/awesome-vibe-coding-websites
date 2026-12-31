# 3D Acoustic Vinyl Listening Room Sim

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an atmospheric museum-grade Three.js 3D mid-century audiophile vinyl listening room and live Web Audio room acoustics simulator for [BRAND] featuring the [SYSTEM_NAME] inside a [ROOM_DIMENSIONS] sanctuary designed by [STUDIO_LOCATION]. Visitors inspect a procedural walnut-slat chamber with glowing vacuum tubes, a spinning turntable with cued tonearm playing [VINYL_PRESSING], twin horn floorstanding speakers, and a movable sculpted walnut-and-leather lounge chair. Toggling 3D acoustic treatment panels (quadratic wood diffusers, corner bass traps, heavy velvet drapes, wool floor rug) and dragging the chair position audibly transforms synthesized Web Audio audiophile test tracks via live room-mode BiquadFilters, stereo sweet-spot panning, and RT60 reverberation while updating warm-paper analog VU meters, parametric EQ response curves, 3D acoustic wave rays, and an exportable PNG/PDF Acoustic Room Report.

- Audience: Audiophiles, acoustic architects, interior designers, studio engineers, and creative technologists exploring room acoustics and hi-fi spatial staging.
- Goal: Let visitors hear and see real-time room acoustics physics inside a tactile, cinematic 3D listening sanctuary and export a calibrated acoustic treatment report offline.
- Tone: Nocturnal, intimate mid-century listening sanctuary paired with crisp warm-paper acoustic laboratory instrumentation—tactile, atmospheric, and technically credible.

## Stack
- Framework: Vite 6 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and clean production minification so the site loads cleanly from any static subpath with zero source maps.
  - Import self-hosted Fontsource faces in src/main.tsx: @fontsource/fraunces (weights 500, 600, 700), @fontsource/plus-jakarta-sans (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 400, 500); register them in tailwind.config.ts under fontFamily display, sans, and mono.
  - Centralize all brand variables, listening room dimensions, acoustic treatment specs, synthesized track presets, lighting moods, and UI copy inside a single src/content.ts module so updating [BRAND], [SYSTEM_NAME], [STUDIO_LOCATION], [ROOM_DIMENSIONS], and [VINYL_PRESSING] propagates across the entire site cleanly.
  - Initialize the Three.js WebGLRenderer with { antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true }, THREE.ACESFilmicToneMapping (exposure 1.15), THREE.SRGBColorSpace, and THREE.PCFSoftShadowMap; clamp devicePixelRatio to Math.min(window.devicePixelRatio, 2).
  - Generate a safe procedural 1024x512 CanvasTexture nocturnal studio reflection environment map (warm tungsten lamp pools, muted walnut bounce, subtle cool window rim highlights) with mapping = THREE.EquirectangularReflectionMapping and colorSpace = THREE.SRGBColorSpace assigned directly to scene.environment—never use fragile HalfFloatType or PMREMGenerator pipelines that can crash or render black under headless software WebGL.
  - Build all material surface maps procedurally via HTML5 Canvas in src/three/textures.ts: oiled walnut wood grain, herringbone oak floor planks, tufted saddle-leather grain, woven wool acoustic rug pattern, heavy pleated crimson velvet bump map, concentric vinyl record micro-grooves with custom center label ([VINYL_PRESSING]), brushed bronze amplifier fascia, and warm-paper illuminated VU meter dial scales.
  - Build the complete real-time synthesized audio & room-acoustics DSP chain in src/audio/acousticsEngine.ts using pure Web Audio API (zero external .mp3/.wav audio files): multi-track synthesizer (Nocturne Jazz Quartet with tine electric piano + upright bass + brushed shimmer, Analog Warmth Pad, Acoustic Reference Pink Noise, Sub-to-Air Harmonic Sweep) + optional gentle vinyl surface crackle routed through live axial room-mode BiquadFilterNodes (58 Hz, 116 Hz, 520 Hz, 2.4 kHz, 6.5 kHz), user 3-band parametric trim EQ, stereo sweet-spot StereoPannerNode, procedurally generated stereo impulse-response ConvolverNode reverb scaled dynamically to live RT60, and an AnalyserNode feeding 60fps FFT & dual VU telemetry. Strictly unlock AudioContext only after a user gesture and keep master output smooth and non-clipping via a DynamicsCompressorNode.
  - Include a dedicated @media print stylesheet in src/index.css that hides the interactive 3D chrome and formats the Warm-Paper Acoustic Room Measurement Report onto one crisp portrait A4/Letter page.

## Variables
- [BRAND] — Listening Studio Brand (default: "Sonora Chamber"). Fictional acoustic listening sanctuary brand shown in the header, amplifier badge, and exported room report.
- [SYSTEM_NAME] — Hi-Fi Reference System (default: "Series IV Triode & Horn"). Fictional vacuum-tube and folded-horn audio rig name.
- [STUDIO_LOCATION] — Acoustic Lab City (default: "Kyoto Acoustic Lab"). Fictional studio location stamped on the measurement dossier.
- [ROOM_DIMENSIONS] — Room Dimensions (default: "5.8 × 4.4 × 2.9 m"). Architectural listening room dimensions used in acoustic mode readouts.
- [VINYL_PRESSING] — Featured Vinyl Record (default: "Velvet Nocturne · Side A"). Fictional vinyl LP title printed on the spinning turntable record label and transport bar.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-acoustic-vinyl-listening-room-sim in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-acoustic-vinyl-listening-room-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-acoustic-vinyl-listening-room-sim · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
