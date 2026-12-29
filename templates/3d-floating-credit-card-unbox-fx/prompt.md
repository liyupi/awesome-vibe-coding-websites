# 3D Floating Credit Card Unbox FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps 3D floating brushed-titanium fintech card unboxing and holographic light-sweep motion studio for [BRAND]. Features a dark minimalist monolith slit igniting with a volumetric light beam, a true 3D perspective-projected metallic card rising smoothly out of the slit and spinning cleanly to reveal extruded glowing metallic edges, precision EMV chip, holographic sheen sweep, customizable [CARDHOLDER] and [TIER_TITLE] engravings (zero real payment network marks or calendar expiry dates), optional Web Audio cinematic synth swell, solid/transparent backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Fintech founders, neobank brand teams, motion designers, and creative developers needing cinematic, trademark-free 60fps 3D metal card reveal videos and transparent overlay exports.
- Goal: Open directly into an unmistakable, deterministic 60fps dark-obsidian 3D metal card unboxing stage occupying 85%+ of the viewport, showcasing crisp perspective geometry, volumetric slit illumination, and one-click WebM, 2x PNG, and code exports.
- Tone: Precision dark SaaS, luminous fintech luxury, sculptural titanium, cinematic, and razor-sharp.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false for clean relative static deployment with no source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and await document.fonts.ready before baking high-DPI card face textures.
  - Centralize all default editable copy, variable bindings ([BRAND], [TIER_TITLE], [CARDHOLDER], [CARD_SERIES], [CAPTION]), metallic surface presets, and parameterized code export builders inside src/content.ts.
  - Implement the deterministic 60fps 3D projective renderer in src/engine/cardUnboxRenderer.ts exporting renderAt(ctx, width, height, elapsedSec, state): pre-bake crisp offscreen high-DPI front and back brushed-titanium card canvases (anisotropic metal grain, micro-guilloche arc, beveled metallic EMV chip, contactless wave glyph, invented geometric vault mark, and engraved typography), render true 3D perspective projection via subdivided affine-textured mesh quads with 12-layer extruded glowing metallic rim thickness, clip emergence cleanly at the glowing monolith slit plane, and overlay dynamic angle-reactive holographic foil light sweeps and seeded drifting light motes (zero Math.random() per frame).
  - Implement client-side 60fps WebM video recording (deterministic 60fps canvas capture via captureStream(60) + MediaRecorder with vp9/vp8 fallback) and 2x PNG snapshot download (preserving genuine alpha transparency when transparent backdrop mode is active) in src/engine/exporter.ts.
  - Implement a procedural Web Audio cinematic synth engine in src/engine/cardAudio.ts synthesizing a deep filtered sub-bass swell as the monolith slit ignites, a rising metallic harmonic shimmer pad during card emergence, and a delicate iridescent chime across the holographic light sweep — strictly initialized inside the user's explicit audio toggle click handler.
  - Expose window.__MOTION_STUDIO__ with renderAt(tNorm), setPlaying(bool), and getState() for deterministic frame scrubbing and verification.

## Variables
- [BRAND] — Fintech issuer or vault name (default: "Kestrel Vault"). Invented fintech brand laser-etched onto the upper-left card face
- [TIER_TITLE] — Card membership tier label (default: "TITANIUM RESERVE"). Short uppercase tier badge etched along the top-right metal rim
- [CARDHOLDER] — Cardholder engraved name (default: "ELENA VANCE"). Fictional cardholder name displayed cleanly on the lower-left card face
- [CARD_SERIES] — Abstract non-date series code (default: "SERIES IX · INFINITE"). Non-date membership edition label replacing expiry dates (never put calendar months or years)
- [CAPTION] — Subtle floating subtitle below monolith (default: "PRECISION MILLED METAL · HOLOGRAPHIC CORE"). Concise single-line launch caption beneath the dark monolith podium
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-floating-credit-card-unbox-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-floating-credit-card-unbox-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-floating-credit-card-unbox-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
