# 3D Acoustic Headphone Exploded Story

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade scroll-driven Three.js product launch website for [BRAND] unveiling [PRODUCT_MODEL], a 100% original planar-magnetic reference studio headphone engineered in [BRAND_CITY]. The site opens immediately onto a bright frosted-daylight WebGL2 studio canvas showcasing an original sculptural industrial silhouette (hexagonal open-back brushed titanium lattice earcups, twin-rail carbon-titanium floating headband, chamfered billet gimbal forks, walnut acoustic collar, and polygonal micro-suede cushions—never resembling any real commercial headphones). Scrolling or dragging the explode scrubber smoothly separates 7 internal acoustic layers, finish swatches update PBR materials live, and a pure Web Audio API acoustic lab lets visitors audition and compare ANC frequency attenuation live.

- Audience: Mastering engineers, audiophiles, industrial design enthusiasts, and boutique hardware collectors evaluating high-craft studio acoustics.
- Goal: Demonstrate internal planar-magnetic engineering transparency through real-time 3D exploded storytelling and live synthesized acoustic verification, converting visitors into custom-finished unit reservations.
- Tone: Swiss precision industrial craft — calm, exacting, acoustically authoritative, tactile and restrained without superlative hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static output serves reliably from any subpath.
  - Configure Tailwind CSS 3.4 with custom tokens: alabaster (#F2F5F9), frost (#FFFFFF), slate-ink (#101723), cobalt (#1D5EF2), copper (#C96A34), titanium-mist (#DCE3EE), graphite (#4B586B), and fonts (display: Space Grotesk, sans: Inter, mono: JetBrains Mono).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Initialize Three.js WebGLRenderer with { antialias: true, alpha: true, powerPreference: 'default', preserveDrawingBuffer: true } (NEVER set failIfMajorPerformanceCaveat: true), enable ACESFilmicToneMapping and PCFSoftShadowMap, generate procedural studio softbox reflections via THREE.PMREMGenerator + RoomEnvironment (from three/examples/jsm/environments/RoomEnvironment.js — zero external HDRI downloads), and cap devicePixelRatio at Math.min(window.devicePixelRatio, 2).
  - Build a clean procedural Web Audio engine in src/audioEngine.ts synthesizing ambient noise beds (Cabin 120Hz Rumble, Street Transit, Studio Pink Reference, Harmonic Sweep) routed through live BiquadFilterNode attenuation chains for Open-Back Reference, Passive Seal, and Adaptive Hybrid ANC modes feeding a real-time AnalyserNode FFT buffer — creating AudioContext ONLY after explicit user click.
  - Centralize all copy, chapter narratives, 7 acoustic layer technical callouts, finish material presets, audio profiles, specs, and reservation options in src/content.ts.

## Variables
- [BRAND] — Acoustic brand name (default: "Kestrel Acoustics"). Fictional acoustic engineering brand name.
- [PRODUCT_MODEL] — Flagship headphone model name (default: "Kestrel Planar-01"). Invented studio planar headphone model designation.
- [BRAND_CITY] — Engineering workshop city (default: "Zurich, Switzerland"). Origin workshop location printed in telemetry headers and footer.
- [STUDIO_EMAIL] — Workshop contact email (default: "studio@kestrelacoustics.example"). Fictional studio inquiry address.
- [PRIMARY_CTA] — Primary reservation CTA label (default: "Reserve Build Slot"). Primary action button in the top navigation bar and finish configurator.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-acoustic-headphone-exploded-story in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-acoustic-headphone-exploded-story?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-acoustic-headphone-exploded-story · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
