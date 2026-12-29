# 3D Modular Glass Sunroom Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship interactive Three.js 3D glass sunroom and botanical conservatory planner for [BRAND]. Visitors customize bay layout, structural framing materials, glazing performance, seasonal solar lighting, sliding doors, and interior furniture presets directly in real-time 3D, with live thermal telemetry and an itemized turnkey quote drawer.

- Audience: Homeowners planning a glass sunroom addition, residential architects, landscape studios, and custom conservatory fabricators.
- Goal: Deliver an immediate, high-craft 3D architectural studio experience above the fold that converts visitors into confident build inquiries via tactile live customization and transparent itemized pricing.
- Tone: Warm humanist, architectural, tactile, clear, and deeply grounded in physical craft and daylight.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, outDir: 'dist' } so all assets resolve cleanly from any static subpath.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx.
  - Centralize brand metadata, material swatches, glazing thermal specs, pricing formulas, room presets, and engineering highlights in src/content.ts so changing variables updates all copy cleanly.
  - Initialize THREE.WebGLRenderer with antialias: true, alpha: false, powerPreference: 'default' (NEVER set failIfMajorPerformanceCaveat: true), ACESFilmicToneMapping, and PCFSoftShadowMap so hardware and software WebGL both render crisp geometry on frame 1.
  - Synthesize all PBR woodgrain, bluestone paver, herringbone oak, terracotta tile, and architectural stucco textures procedurally via offscreen HTMLCanvasElement CanvasTexture generators with zero external image requests.
  - Implement a subtle Web Audio API synthesizer module (src/audio.ts) creating soft mechanical ticks and chimes only after the first user gesture, controlled by a visible mute/unmute toggle in the top bar.
  - Provide a graceful Canvas2D architectural elevation fallback only if WebGL context creation returns null, ensuring the viewport is never blank.
  - Respect prefers-reduced-motion across CSS spring transitions, camera presets, and solar animation loops.

## Variables
- [BRAND] — Studio brand name (default: "Solhaven Conservatories"). Fictional conservatory or architectural glazing studio name.
- [TAGLINE] — Short brand positioning line (default: "Architectural glass sunrooms engineered for four-season light."). Displayed in the architectural specs header and footer.
- [SHOWROOM_CITY] — Studio showroom location (default: "Burlington, Vermont"). City and region shown in the specification quote and showroom footer.
- [PRIMARY_CTA] — Primary quote button label (default: "Export Spec Quote"). Action button opening the itemized BOM and quote summary modal.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-modular-glass-sunroom-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-modular-glass-sunroom-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-glass-sunroom-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
