# 3D Alpine Model Railway Diorama

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an enchanting, museum-grade interactive Three.js 3D tabletop Swiss-Alpine model railway diorama and live brass dispatch throttle desk for [BRAND], showcasing the fictional [LINE_NAME] railway. Visitors explore a walnut-plinth miniature mountainside featuring snow-dusted terraced crags, tiered spruce groves, a glacial stream gorge spanned by a multi-arch masonry stone viaduct, a granite tunnel portal, and the illuminated timber village station of [STATION_NAME]. An articulated vintage steam locomotive ([LOCOMOTIVE_NAME]) pulling three coupled passenger coaches glides smoothly along a curved track loop with a switchable passing siding and rising procedural steam puffs. From the warm-paper tactile dispatch desk, visitors command a live brass throttle lever (Forward / Neutral / Reverse and Speed), throw the track turnout and semaphore signal, pull a brass steam whistle, toggle Alpine Dawn / Golden Sun / Starry Lantern Night lighting (complete with glowing train headlamp and warm chalet windows), jump between Viaduct Hero, Conductor Cab POV, Village Station, and Free Orbit cameras, listen to pure Web Audio steam chug and whistle foley, customize the station signboard, and export a high-DPI offline diorama postcard PNG.

- Audience: Designers, creative developers, miniature railway enthusiasts, and curious visitors seeking tactile 3D storytelling and kinetic Web Audio craft.
- Goal: Present a breathtaking, instantly moving tabletop alpine railway centerpiece framed with generous breathing room and controlled by a crisp, intuitive dispatch console with zero overlapping chrome and zero external assets.
- Tone: Warm heirloom craftsmanship, nostalgic Swiss alpine travel-poster charm, crisp dispatch-desk precision — playful yet refined.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and minify: 'esbuild'.
  - Centralize all editable railway names, station signboard text, locomotive details, atmosphere lighting descriptors, camera preset metadata, and postcard captions inside a single src/content.ts file.
  - Import self-hosted Fontsource CSS weights in src/main.tsx: Fraunces (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600).
  - Initialize Three.js WebGLRenderer with { antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, DPR clamped to Math.min(window.devicePixelRatio, 2), THREE.SRGBColorSpace, THREE.ACESFilmicToneMapping (exposure 1.12), and THREE.PCFSoftShadowMap.
  - CRITICAL WebGL compatibility rule: Do NOT use PMREMGenerator, HalfFloatType/FloatType render targets, EffectComposer post-processing, or MeshPhysicalMaterial.transmission passes (which risk black screens in software WebGL / SwiftShader). Craft rich stone masonry, timber siding, brushed brass, painted crimson lacquer, snow shimmer, glacial stream motion, and warm glowing night windows purely via procedural CanvasTexture maps, emissive night intensity, soft additive volumetric light cones, and multi-light studio rigs.
  - Build deterministic CatmullRomCurve3 spline tracks (main loop + smooth branching village passing siding) with arc-length parameterization so the locomotive and all 3 coupled coaches articulate cleanly around curves, over the viaduct, through the tunnel portal, and across the turnout junction without derailing or clipping.
  - Synthesize all speed-synced steam chug rhythm, idle boiler hiss, rail-joint clacks, turnout switch clicks, and dual-tone brass steam whistle purely via the Web Audio API in src/audio/railwayAudio.ts; lazily create or resume AudioContext strictly on first user gesture so initial load has zero console errors or autoplay warnings.
  - Properly dispose all Three.js geometries, materials, procedural textures, ResizeObserver, and animation frames on unmount, and respect prefers-reduced-motion.

## Variables
- [BRAND] — Workshop name (default: "Alpenbahn Miniatures"). Fictional model railway workshop displayed in the header, walnut plinth nameplate, and postcard export.
- [LINE_NAME] — Railway route name (default: "Kammhorn Narrow-Gauge Pass"). Fictional alpine railway line shown in the dispatch header and schematic.
- [STATION_NAME] — Village station name (default: "Birkental Dorf"). Fictional alpine village painted on the 3D timber station signboard and track diagram.
- [LOCOMOTIVE_NAME] — Locomotive name (default: "No. 7 Edelweiss Steam"). Fictional vintage steam engine designation without any calendar year.
- [POSTCARD_CAPTION] — Postcard subtitle (default: "Tabletop Alpine Railway & Masonry Viaduct — Scale 1:87"). Subtitle printed on the exported keepsake postcard.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-alpine-model-railway-diorama in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-miniature-alpine-model-railway-diorama?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-miniature-alpine-model-railway-diorama · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
