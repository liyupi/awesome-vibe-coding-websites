# 3D Acoustic Recording Studio Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an interactive Three.js 3D music production and mastering room acoustic treatment simulator and kit storefront for [BRAND]. Visitors configure room dimensions and click or toggle [BASS_TRAP_SERIES] corner bass traps, side early-reflection broadband panels, [CLOUD_SERIES] suspended ceiling clouds, [DIFFUSER_SERIES] wood slatted QRD diffusers, and calibrated nearfield monitor geometry inside a 3D studio control room while watching live simulated RT60 decay curves, axial room-mode frequency response, optional Web Audio API impulse auditioning, and an itemized acoustic kit cart update in real time.

- Audience: Music producers, mixing and mastering engineers, podcast studio builders, and acoustic hardware brands needing a high-conversion interactive room configurator.
- Goal: Help audio creators diagnose room resonance and assemble a calibrated, complete acoustic treatment kit directly inside an interactive 3D studio before reserving their customized panel bundle.
- Tone: Industrial, calibrated, tactile, and deeply technical—like a boutique mastering studio rack paired with an architectural acoustics laboratory.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so static output deploys cleanly anywhere without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them to font-display, font-sans, and font-mono in tailwind.config.js.
  - Centralize all brand strings, acoustic absorption coefficients per octave band, panel SKUs, kit prices, finish presets, room presets, and FAQ content in src/content.ts; isolate the Sabine RT60 and axial room-mode calculation engine in src/lib/acoustics.ts.
  - Build the cutaway Three.js 3D studio control room, clickable acoustic panel zones, first-reflection ray visualizations, procedural walnut/fabric CanvasTextures, and nearfield monitors under src/scene/, with full WebGL cleanup on unmount and an interactive isometric SVG room fallback when WebGL is unavailable.
  - Implement the optional Dry vs. Treated Impulse Clapper purely with Web Audio API noise-burst + filtered Schroeder reverb synthesis in src/lib/audioDemo.ts (never external audio files, only triggered on explicit click, with a clear mute/stop indicator).
  - Use tabular-nums on all Hz, dB, RT60 seconds, dimensions, and prices; enforce overflow-x: clip on html/body and guarantee 0px overflow at 1440x900 desktop and 390x844 mobile.

## Variables
- [BRAND] — Acoustic studio lab brand name (default: "SonikRoom Lab"). Fictional acoustic treatment and studio engineering brand.
- [BASS_TRAP_SERIES] — Corner bass trap product line (default: "SubAnchor 180"). Fictional floor-to-ceiling corner bass trap column series.
- [DIFFUSER_SERIES] — Wood slatted QRD diffuser line (default: "TimberQRD 7-Well"). Fictional CNC stepped wood quadratic diffuser array name.
- [CLOUD_SERIES] — Overhead ceiling cloud line (default: "HaloAbsorb C3"). Fictional suspended mineral-wool ceiling cloud baffle name.
- [CONTACT_EMAIL] — Acoustic consultation email (default: "acoustics@sonikroom.example"). Fictional contact address shown in checkout modal and footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-acoustic-recording-studio-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-acoustic-recording-studio-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-acoustic-recording-studio-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
