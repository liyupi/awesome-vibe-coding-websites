# 3D Classical Violin Luthier Anatomy Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade interactive Three.js 3D Cremonese master-luthier violin acoustic anatomy, X-Ray cutaway, and live bowed-string resonance studio for [BRAND], highlighting the [MODEL_NAME] concert violin crafted by [MASTER_LUTHIER]. On a serene warm-paper luxury editorial canvas, visitors inspect a procedurally sculpted 3D flamed-maple and spruce violin with toggleable Concert Solid, X-Ray Cutaway, and Exploded Layers revealing the internal bass bar, soundpost, and corner blocks, play individual G/D/A/E strings with real harmonic Web Audio bowed-string and pizzicato synthesis, tune spruce plate graduation thickness and oil varnish finishes (Amber Cremona, Venetian Crimson, Antique Honey) while observing live Chladni nodal patterns and tap-tone frequency response curves, and export a printable archival luthier bench certificate.

- Audience: Conservatory string players, luthiers, acoustic physicists, classical instrument collectors, and editorial design enthusiasts exploring how carved wood architecture creates violin resonance.
- Goal: Fuse physical 3D anatomical clarity with authentic playable string acoustics and interactive Chladni modal science, culminating in an exportable archival luthier certificate sheet.
- Tone: Museum monograph, warm archival Italian craft, lucid acoustic science — refined editorial restraint with crisp physical figures, zero clichés, and zero calendar dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works cleanly from any relative path with zero source maps.
  - Import @fontsource/cormorant-garamond (400, 500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; map fontFamily.display, fontFamily.sans, and fontFamily.mono in tailwind.config.js.
  - Centralize all workshop branding, instrument copy, varnish recipe definitions, spruce graduation acoustic models, Chladni eigenmode parameters, sequential anatomy plate notes, and archival certificate fields inside a single src/content.ts module.
  - Create a dedicated src/scene/ViolinScene.ts class using pure Three.js (WebGLRenderer with antialias: true, preserveDrawingBuffer: true, ACESFilmicToneMapping, exposure 1.04, SRGBColorSpace, DPR capped at 2) so studio renders and resize events are deterministic.
  - CRITICAL headless-WebGL stability rule: NEVER use PMREMGenerator, HalfFloatType/FloatType render targets, EffectComposer post-processing, or external HDRI/GLTF/texture files. Sculpt warm gallery realism purely via softbox-balanced multi-directional lighting (warm north-window DirectionalLight with 2048x2048 PCFSoftShadowMap, warm parchment HemisphereLight, soft amber bounce DirectionalLight, and gentle back rim light) and calibrated satin oil-varnish roughness (0.28-0.38 so curved plates glow warmly without blown-out white glare spots), paired with high-resolution procedural CanvasTexture maps for straight-grain alpine spruce, bookmatched tiger-flame maple, hand-inlaid double purfling, ebony grain, and aged interior parchment maker label.
  - Implement authentic real-time Web Audio bowed-string, pizzicato pluck, and wooden tap-tone modal impulse synthesis purely in code inside src/audio/ViolinSynth.ts (zero external audio files; AudioContext initialized strictly after explicit user click/press): combine rich sawtooth/pulse harmonic excitation, gentle rosin friction filtered noise, subtle pitch vibrato LFO, and a 5-band resonant violin body formant BiquadFilter bank whose center frequencies (A0, B1-, B1+, Bridge Hill) and damping respond dynamically to the user's current spruce thickness and varnish finish.
  - Implement a procedural 2D Canvas Chladni sand-pattern solver in src/components/ChladniCanvas.tsx rendering real standing-wave nodal contours (cos(n*pi*x)*cos(m*pi*y) +/- cos(m*pi*x)*cos(n*pi*y) masked inside the classical violin outline) where fine golden-ochre sand grains settle cleanly along zero-amplitude nodal lines for each selectable plate mode.
  - Include a dedicated @media print stylesheet in src/index.css formatting the Archival Luthier Bench Certificate for clean A4/US Letter PDF export with deep walnut ink on ivory paper, embedded studio violin snapshot, full acoustic measurements, and hidden interactive chrome.

## Variables
- [BRAND] — Luthier Workshop Name (default: "Bottega Cremona"). Fictional classical violin-making atelier name
- [MODEL_NAME] — Instrument Pattern Name (default: "Modello Corona"). Fictional signature concert violin model
- [MASTER_LUTHIER] — Master Luthier Name (default: "Lorenzo Bellini"). Fictional master craftsman credited on bench certificate
- [TAGLINE] — Editorial Subtitle (default: "Carved spruce, flamed maple, and internal acoustic architecture"). Concise museum-monograph positioning phrase
- [WORKSHOP_LOCATION] — Workshop Street Address (default: "Vicolo San Michele 12, Cremona"). Fictional Italian luthier bench address
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-classical-violin-luthier-anatomy-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-classical-violin-luthier-anatomy-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-classical-violin-luthier-anatomy-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
