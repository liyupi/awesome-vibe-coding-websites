# 3D Cathedral Pipe Organ Acoustics Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade, full-viewport Three.js 3D grand architectural pipe organ facade and live multi-stop Web Audio acoustic concert laboratory for [BRAND], featuring the monumental [ORGAN_OPUS] instrument. Procedurally sculpt a gleaming 64+ pipe brushed-tin, brass, and gilded-oak facade with vaulted cathedral hall lighting, an illuminated carved console with a clickable 2-octave playable keyboard, 5 physically animated mechanical stop drawknobs (Principal 8', Flute 4', Bourdon 16', Trumpet 8', Mixture IV), pulsing mechanical wedge bellows, real polyphonic Web Audio additive pipe synthesis + procedural stereo cathedral convolution reverb, luminous rising air-column visualization inside every sounding 3D pipe, live harmonic spectrum and RT60 acoustic decay charts, built-in auto-play classical recitals, and offline acoustic registration poster PNG and print PDF export.

- Audience: Acoustic engineers, conservatory musicians, interactive audio designers, creative technologists, and luxury cultural venues building unforgettable interactive 3D sound showcases.
- Goal: Deliver an awe-inspiring, responsive, zero-dependency 3D musical instrument and acoustics laboratory where visitors immediately feel the architectural monumentality of a cathedral pipe organ, pull mechanical stops, play real polyphonic chords or launch an auto-play recital to see 3D pipes glow with rising air columns, explore reverb spaces and historical temperaments, and export a bespoke acoustic registration dossier offline.
- Tone: Monumental, liturgical-concert luxury, acoustically precise — warm gilded craftsmanship balanced against crisp laboratory telemetry, never kitschy or cluttered.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cinzel (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and clean production bundling so dist/ remains well under 20 MB and runs reliably from any static subpath.
  - Centralize every hall name, opus title, city location, pitch standard, stop definition (foot pitch, harmonic ratios, color glow, pipe material), registration preset, built-in recital MIDI-like note sequence, acoustic hall RT60 preset, temperament cent-offset table, camera preset, and 3D hotspot annotation inside a single file: src/content.ts.
  - Self-host all fonts strictly through @fontsource/cinzel (weights 500, 600, 700), @fontsource/plus-jakarta-sans (weights 400, 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500, 600) imported in src/main.tsx — zero external Google Fonts links.
  - Initialize Three.js WebGLRenderer with { antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, pixel ratio clamped to Math.min(window.devicePixelRatio, 2), THREE.ACESFilmicToneMapping with toneMappingExposure = 1.22, THREE.SRGBColorSpace, and PCFSoftShadowMap.
  - NEVER use PMREMGenerator with HalfFloatType/FloatType render targets, external .hdr/.exr files, or fragile post-processing bloom passes that risk rendering a black screen in headless Chromium/SwiftShader. Achieve luminous brushed-tin specular sheen and warm gilded-oak highlights through a safe procedural 8-bit UnsignedByte CanvasTexture reflection map (THREE.EquirectangularReflectionMapping) combined with calibrated warm-amber cathedral uplights, crisp cool-clerestory directional rim lights (so dark oak casework and tin pipes separate dramatically from the midnight nave backdrop), a soft overhead rose-window fill, and warm console music-desk lighting.
  - Generate all surface micro-textures procedurally onto offscreen HTML canvases as THREE.CanvasTexture: vertical brushed spotted-tin pipe grain, rich quarter-sawn dark oak wood grain, gilded carved filigree trim, engraved ivory stop-knob medallions, parchment sheet music on the console desk, and cathedral limestone floor tiles — zero external image downloads.
  - Build a modular polyphonic Web Audio organ engine in src/audio/organSynth.ts using purely native AudioContext: per-voice additive harmonic oscillators mapped to the 5 stops (Principal 8', Flute 4', Bourdon 16', Trumpet 8', Mixture IV), subtle wind-chiff bandpass noise attack burst, Swell Expression lowpass shutter filter, selectable historical temperaments (Equal 12-TET, Werckmeister III, Quarter-Comma Meantone), procedural stereo cathedral ConvolverNode impulse response generator supporting 4 acoustic decay times (1.4s to 7.5s RT60), and a real-time AnalyserNode feeding the spectrum display. Audio unlocks cleanly on the first user gesture and never throws errors when muted or suspended.
  - Include both an offline high-DPI HTML Canvas Acoustic Dossier PNG exporter (compositing renderer.domElement + active stop drawknob badges, harmonic spectrum plot, RT60 readout, and architectural specs into a 1600×1000 gallery poster) and a clean white-paper @media print conservatory specification layout.

## Variables
- [BRAND] — Concert hall name (default: "Orgelwerk Hall"). Fictional acoustic hall or organ builder name shown in the top bar, console crest, and exported dossier.
- [ORGAN_OPUS] — Organ opus designation (default: "OPUS IV — GRANDE SYMPHONIQUE"). Monumental opus inscription for the hero pipe organ.
- [TAGLINE] — Hall subtitle (default: "Architectural pipe organ synthesis and live cathedral acoustics."). Short single-line description shown on the hall title plaque and exported poster.
- [HALL_CITY] — Conservatory location (default: "Basel Acoustic Conservatory"). Fictional hall location displayed prominently beneath the hall name and on the printed acoustic dossier.
- [PITCH_STANDARD] — Concert tuning pitch (default: "A4 = 440 Hz"). Reference tuning pitch label shown in console telemetry and the acoustic specification sheet.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-cathedral-pipe-organ-acoustics-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-pipe-organ-cathedral-acoustics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-pipe-organ-cathedral-acoustics-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
