# 3D Studio Lighting Simulator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A precision Three.js 3D photography and cinematography lighting simulator for [BRAND] ([STUDIO_NAME], [CITY]). Set inside an obsidian darkroom cyclorama stage lit by Tungsten Key Amber, Ice Cyan Rim, and Cinema Magenta gels, users orbit a real-time 3D stage with 4 selectable sculpted subjects (default [DEFAULT_SUBJECT]), drag or dial 4 independent studio lights (Key, Fill, Rim, Overhead Softbox), tune Kelvin color temperature (2700K-7500K), gels, intensity, beam angle, and camera focal length (24mm-135mm), toggle 5 classic lighting presets, read a live RGB exposure histogram + synchronized 2D top-down lighting diagram, trigger subtle opt-in Web Audio shutter/detent clicks, and export a crisp high-DPI studio lighting plot PNG offline.

- Audience: Photographers, filmmakers, gaffers, lighting directors, product studios, and 3D artists planning shoots or teaching lighting craft.
- Goal: Provide a tactile, physically legible 3D lighting workbench that looks like a flagship cinema instrument on first frame and exports genuinely usable lighting plots.
- Tone: Technical, cinematic, tactile, precision-calibrated, zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all bundled assets work from any subdirectory.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Initialize WebGLRenderer with antialias: true, preserveDrawingBuffer: true, PCFSoftShadowMap, ACESFilmicToneMapping, and a clean Canvas2D fallback if WebGL is unavailable — zero console errors.
  - Centralize brand variables, lighting presets (Rembrandt, Butterfly, Split Noir, Neon Rim, High-Key Commercial), subject definitions, gel swatches, and camera specs in src/content.ts.
  - Implement subtle opt-in mechanical dial ticks and camera shutter sounds purely in src/audio.ts via Web Audio API (initialized after first gesture, controlled by a visible top-bar Sound toggle).
  - Compute the live RGB Exposure Histogram from the actual rendered canvas (throttled cleanly to ~8fps or on control change) and implement true offline 2x PNG export combining the 3D render frame + annotated 2D top-down lighting plot + Kelvin/distance/ratio spec sheet.

## Variables
- [BRAND] — Studio software brand (default: "LumenRig"). Invented cinema lighting software name
- [STUDIO_NAME] — Stage identifier (default: "Stage 04"). Soundstage badge in the top telemetry bar
- [DEFAULT_SUBJECT] — Default hero studio subject (default: "Sculpted Bust"). Initial 3D subject loaded on the plinth
- [CITY] — Studio city mark (default: "Los Angeles"). City credit on exported lighting plot sheet
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-studio-lighting-simulator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-studio-lighting-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-studio-lighting-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
