# WebGL Mesh Gradient Shader Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a designer-loved, zero-backend browser 60fps WebGL animated aurora mesh-gradient and generative background shader studio for [TARGET_AUDIENCE]. It opens directly onto an edge-to-edge custom GLSL fragment shader stage initialized with the [DEFAULT_PRESET] harmony preset, featuring 6 draggable optical color control nodes right on the live canvas, frosted-glass dark studio panels with sliders for fluid turbulence, warp scale, color blend, film grain, bloom sheen, and motion tempo, 12 curated museum-grade color-harmony presets with smooth liquid interpolation, an instant Live UI Overlay Preview toggle with real-time WCAG contrast telemetry, and one-click client-side export to 4K PNG, 60fps seamlessly looping WebM video, pure CSS fallback, and standalone GLSL/React code with localStorage persistence.

- Audience: Product designers, brand teams, visual directors, and creative front-end engineers designing luminous hero shaders, wallpapers, and kinetic backgrounds.
- Goal: Provide tactile real-time mesh gradient sculpting and production-grade asset/code export entirely in the browser with cinematic visual depth and zero server setup.
- Tone: Cinematic frosted-glass creative studio: gallery-grade chromatic poise, translucent obsidian chrome, tactile precision, zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so relative paths work under any static host subpath and no source maps ship in dist/.
  - Import self-hosted @fontsource/syne (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: display ('Syne'), sans ('Inter'), and mono ('JetBrains Mono'), plus translucent dark glass utilities and hairline light-refraction borders.
  - Keep all editable copy, brand metadata, 12 curated color-harmony presets, UI overlay sample texts, and labels centralized in a single src/content.ts file so swapping [BRAND] or presets requires editing only that file.
  - Organize shader and export logic cleanly under src/lib/: shaderTypes.ts (nodes, uniforms, preset definitions), webglEngine.ts (custom WebGL2/WebGL1 renderer with preserveDrawingBuffer: true, periodic seamless-loop simplex domain warping, silk bloom sheen, analog grain, and automatic Canvas 2D gradient-mesh fallback if WebGL is unavailable), harmony.ts (color-theory palette generator and WCAG relative luminance contrast calculator), and exporters.ts (offscreen 4K PNG renderer, 60fps looping WebM MediaRecorder exporter, pure CSS multi-radial fallback generator, and standalone GLSL + React TSX code generator).
  - Persist studio state to localStorage under a key derived from [BRAND_SLUG] (e.g. <BRAND_SLUG>:studio:v1) with full undo/redo history (up to 30 snapshots) and one-click reset.
  - Respect prefers-reduced-motion by defaulting initial motion tempo to a gentle paused or ultra-calm state when reduced motion is enabled while keeping all dragging, presets, and exports 100% functional.

## Variables
- [BRAND] — Studio brand name (default: "ChromaMesh Lab"). Fictional creative studio name shown in the floating glass top bar and page title.
- [BRAND_SLUG] — URL and export filename slug (default: "chromamesh-lab"). Lowercase hyphenated identifier used in exported filenames and localStorage keys.
- [DEFAULT_PRESET] — Default color-harmony preset (default: "Midnight Aurora"). Name of the curated preset active on first load.
- [TARGET_AUDIENCE] — Primary creative audience (default: "product designers and creative engineers"). Audience served by the shader studio.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/webgl-mesh-gradient-shader-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-svg-mesh-gradient-shader-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-svg-mesh-gradient-shader-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
