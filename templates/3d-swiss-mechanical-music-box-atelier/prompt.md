# 3D Swiss Mechanical Music Box Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade interactive Three.js 3D Swiss cylinder mechanical music box and live melody pin composer for [BRAND], a fictional horological sound workshop in [WORKSHOP_CITY]. Visitors inspect and orbit an heirloom inlaid hardwood cabinet with a hinged beveled-crystal viewing lid, watch a rotating pinned brass cylinder pluck eighteen individually vibrating brushed-steel comb teeth alongside a spinning governor fan and brass winding key, compose or edit melodies on an interactive 18-by-32 pin-drum piano roll synced 1-to-1 with real Web Audio metallic bell synthesis, customize wood and velvet finishes with custom brass lid engraving, export an offline keepsake PNG card, and copy a shareable #melody= URL.

- Audience: Designers, creative developers, music enthusiasts, and collectors exploring interactive 3D craft and tactile Web Audio toys.
- Goal: Deliver an immediately alive, tactile, museum-quality 3D horological centerpiece paired with a responsive, playable pin-cylinder composer that works effortlessly on both desktop and mobile with zero external assets.
- Tone: Refined horological craft, warm parchment editorial precision, calm sensory delight — never cluttered or gimmicky.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and minify: 'esbuild'.
  - Keep all editable atelier copy, variable values, 4 built-in 18x32 melody presets, wood/velvet finish descriptors, camera preset metadata, and engraving defaults in a single src/content.ts module.
  - Import self-hosted Fontsource CSS weights in src/main.tsx: Cormorant Garamond (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600).
  - Initialize Three.js WebGLRenderer with { antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, DPR clamped to Math.min(window.devicePixelRatio, 2), THREE.SRGBColorSpace, THREE.ACESFilmicToneMapping (exposure 1.15), and THREE.PCFSoftShadowMap.
  - CRITICAL WebGL compatibility rule: Do NOT use PMREMGenerator, HalfFloatType/FloatType render targets, EffectComposer post-processing, or MeshPhysicalMaterial.transmission render passes (which can produce black screens under software WebGL/SwiftShader). Achieve museum-grade brass, brushed steel, wood grain, and beveled crystal glass strictly through procedural CanvasTexture albedo/bump/roughness maps, multi-light studio rigs, clearcoat/env-free specular highlights, and clean alpha-blended physical glass.
  - Synthesize all metallic comb tones, pin transients, walnut body resonance, winding ratchet clicks, and lid foley purely via the Web Audio API in a dedicated src/audio/musicBoxAudio.ts module; lazily create or resume AudioContext only after a user gesture so load produces zero console warnings.
  - Encode and decode the 18x32 boolean pin grid, active BPM, selected wood finish, velvet lining, and lid inscription in the URL hash (#melody=<base64url-payload>) so shared links restore the exact custom creation.
  - Ensure all interactive Three.js objects cleanly dispose geometries, materials, textures, ResizeObserver, and requestAnimationFrame loops on unmount, and respect prefers-reduced-motion.

## Variables
- [BRAND] — Atelier name (default: "Atelier Carillon"). Fictional music box workshop name shown in the header, lid plaque engraving, and keepsake export.
- [WORKSHOP_CITY] — Workshop region (default: "Sainte-Croix Valley"). Fictional or geographic alpine valley engraved on the movement plaque and subtitle.
- [MOVEMENT_NAME] — Movement calibre (default: "Calibre No. 18 Cylinder"). Mechanical movement designation without any calendar year.
- [DEFAULT_MELODY] — Opening melody title (default: "Nocturne in G Major"). Title of the preloaded first melody preset.
- [PLAQUE_INSCRIPTION] — Inner lid engraving (default: "Hand-pinned gilt brass movement with eighteen tuned steel teeth"). Short horological motto engraved on the brass plaque inside the open lid.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-swiss-mechanical-music-box-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-swiss-mechanical-music-box-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-swiss-mechanical-music-box-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
