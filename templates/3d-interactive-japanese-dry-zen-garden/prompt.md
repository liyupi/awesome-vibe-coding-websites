# 3D Interactive Japanese Dry Zen Garden

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A meditative, tactile Three.js 3D Japanese karesansui dry rock-and-sand Zen garden studio for [BRAND], presenting the [GARDEN_NAME]. Visitors rake real-time 3D multi-tine grooves and concentric rock ripples directly into a dynamic heightmap gravel bed, arrange and rotate procedural weathered basalt boulders, velvet moss islands, and a Yukimi stone lantern, switch four seasonal atmospheres, toggle a procedural Web Audio bamboo shishi-odoshi and gravel soundscape, and export 2x high-DPI washi-framed PNG Zen postcards offline.

- Audience: Designers, creative technologists, mindfulness seekers, and architectural enthusiasts looking for a calm, tactile 3D interactive sanctuary and visual postcard studio.
- Goal: Deliver an immediately playable, physically convincing 3D sand-raking and rock-arranging meditation studio with silky 60fps heightmap deformation, sculptural raking-light shadows, soothing procedural acoustics, and crisp offline 2x PNG postcard creation.
- Tone: Contemplative, hushed, wabi-sabi tactile craftsmanship — warm handmade washi paper, charred cedar and stone ink contrast, understated moss and vermilion seal accents, generous quiet space.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/shippori-mincho (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } for clean static subpath hosting with zero source maps.
  - Import self-hosted OFL fonts from @fontsource/shippori-mincho (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx; map them in tailwind.config.js to font-display, font-sans, and font-mono.
  - Centralize all studio labels, default haiku verses, alternate postcard poems, atmosphere presets, rake tool metadata, garden object specs, and brand variables inside a single src/content.ts file.
  - Configure Three.js WebGLRenderer with { antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, outputColorSpace = THREE.SRGBColorSpace, toneMapping = THREE.ACESFilmicToneMapping, toneMappingExposure = 1.05, and PCFSoftShadowMap. Never use HalfFloatType, PMREMGenerator, RoomEnvironment, or external HDRI files so headless Chromium and every desktop/mobile browser render crisp sunlit frames without black-screen WebGL issues.
  - Structure the real-time 3D architecture cleanly into src/three/sandEngine.ts (240x180 vertex dynamic Float32Array heightmap plane spanning 12.0m x 8.8m, real-time pointer/touch directional multi-tine sinusoidal carving with shoulder sand conservation, concentric stone ripple generator, Gaussian flat-board smoothing, localized dirty-rect analytic finite-difference normal updates, vertex-color furrow ambient-occlusion shading, undo/redo heightmap snapshots, procedural pre-raked ceremonial presets, and 3D wooden rake cursor mesh), src/three/gardenObjects.ts (procedural multi-octave noise-displaced weathered basalt spire and horizon boulders with lichen flecks, undulating velvet moss island mounds, carved multi-part Yukimi stone lantern with glowing firebox PointLight, and flat slate stepping stones), src/three/courtyard.ts (weathered hinoki cedar engawa veranda boards, low white shikkui plaster wall with scalloped dark kawara roof tiles, overhanging gnarled Japanese maple branch with seasonal crimson/snow foliage, animated tilting bamboo shishi-odoshi fountain with stone water basin, and subtle seasonal mist/petal/snow particles), src/audio/zenAudio.ts (pure Web Audio API velocity-modulated dry-gravel bandpass noise friction plus periodic hollow bamboo shishi-odoshi knock and soft water-drop resonance synced to the 3D bamboo animation), and src/utils/postcardExport.ts (offline 2400x1680 2x high-DPI HTML5 Canvas postcard renderer combining the live WebGL snapshot, textured washi paper mat, editable haiku typography, and procedural vermilion hanko seal stamp).

## Variables
- [BRAND] — Zen garden studio name (default: "Karesansui Atelier"). Fictional Japanese garden studio title displayed in the top bar and postcard footer.
- [GARDEN_NAME] — Courtyard garden title (default: "Quiet Stone Courtyard"). Name of this dry rock-and-sand courtyard displayed in the header subtitle and postcard caption.
- [HAIKU_LINE_1] — Default postcard haiku line 1 (default: "Pale gravel holds light"). First line of the meditative haiku pre-filled inside the 2x PNG Zen postcard composer.
- [HAIKU_LINE_2] — Default postcard haiku line 2 (default: "Wood tines trace still ocean waves"). Second line of the meditative haiku pre-filled inside the 2x PNG Zen postcard composer.
- [HAIKU_LINE_3] — Default postcard haiku line 3 (default: "Bamboo marks the breeze"). Third line of the meditative haiku pre-filled inside the 2x PNG Zen postcard composer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-interactive-japanese-dry-zen-garden in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-interactive-japanese-dry-zen-garden?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-interactive-japanese-dry-zen-garden · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
