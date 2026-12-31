# Browser Motion Timeline Keyframe Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a flagship zero-backend browser motion-graphics keyframe timeline and animation studio SaaS for [BRAND]. The application delivers a real working motion editor in pure client-side TypeScript and HTML5 Canvas: a live 60fps composition viewport with interactive transform gizmos (drag to move, scale, and rotate layers directly on stage), a full multi-track keyframe timeline scrubber with draggable Bezier keyframe diamonds across X, Y, Scale, Rotation, and Opacity tracks, an interactive SVG cubic-bezier easing curve editor with draggable control handles and velocity preview, a multi-type layer stack supporting glowing shapes, kinetic typography, radial glow orbs, stat counters, and gradient glass badges, four one-click preloaded professional starter motion presets (Logo Sting, SaaS Hero, Social Lower-Third, and Kinetic Stat), and genuine local 60fps MediaRecorder WebM video plus 2x PNG still and JSON project import/export.

- Audience: Motion designers, indie founders, developer marketers, social content creators, and front-end creative teams producing product launch clips, logo stingers, lower-thirds, and kinetic metric callouts directly in the browser.
- Goal: Provide an immediately playable, deeply responsive pro-grade keyframe animation workstation that opens on an expressive live composition, lets users drag keyframes and easing handles smoothly at 60fps, switch between four polished starter templates in one click, and render real offline WebM videos locally.
- Tone: High-precision dark-glass creative IDE: tactile, crisp, futuristic, deeply technical yet instantly approachable, with luminous cyan and violet optical accents on deep obsidian glass and zero marketing filler.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and standard React plugin so the built app runs cleanly from any static subpath.
  - Import self-hosted Fontsource fonts in src/main.tsx: @fontsource/space-grotesk (400, 500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600); register them in tailwind.config.ts as font-display, font-sans, and font-mono.
  - Keep all brand identity, default composition names, starter motion presets (Logo Sting, SaaS Hero, Social Lower-Third, Kinetic Stat) with their full layer definitions and keyframes, easing presets, and UI strings centralized inside a single src/content.ts file.
  - Build a deterministic pure-TypeScript keyframe interpolation engine in src/engine/interpolate.ts: evaluate any composition at any timestamp t in [0, duration] by binary-searching surrounding keyframes per property (x, y, scale, rotation, opacity), solving exact cubic-bezier easing cubicBezier(t, x1, y1, x2, y2) via Newton-Raphson / bisection, and exposing clean helpers to insert, move, delete, and re-ease keyframes.
  - Build a crisp high-DPI 60fps HTML5 2D Canvas renderer in src/engine/renderStage.ts that renders background radial atmospheric lighting, subtle optional composition grid, and all layer types cleanly (glowing geometric shapes with crisp stroke/gradient/shadowBlur, multi-line kinetic typography with letter-spacing and reveal clipping, frosted-glass pill badges with icons/dots, glowing plasma aura orbs, and smoothly interpolating animated stat counters). Never rely on WebGL or external images so canvas rendering and MediaRecorder capture stay 100% crisp and reliable in every browser.
  - Ensure the studio opens immediately on the Logo Sting starter preset positioned at a rich peak visual frame (around t = 1.45s) and smoothly playing in a continuous loop (respecting prefers-reduced-motion by pausing cleanly on the iconic peak frame t = 1.45s) so the canvas is vibrant and unmistakable from the very first millisecond.
  - Implement genuine offline 60fps WebM video export in src/engine/exporter.ts using canvas.captureStream(60) and MediaRecorder with progressive MIME fallback (video/webm;codecs=vp9 -> video/webm;codecs=vp8 -> video/webm), stepping cleanly through the composition from t=0 to duration while updating a live glass render progress modal and automatically triggering a .webm file download when finished; also provide instant 2x PNG frame snapshot export and full JSON project download/import.
  - Persist current composition edits safely to localStorage with a one-click Reset Preset button and clean Undo/Redo history stack (up to 30 snapshots).

## Variables
- [BRAND] — Motion studio brand name (default: "Kinetix Cut"). Fictional browser motion-graphics editor brand displayed in the studio header and default exports
- [DEFAULT_PROJECT] — Default composition title (default: "Helios Launch Sting"). Editable project name displayed in the top workspace bar on first load
- [STUDIO_BADGE] — Top status pill label (default: "60FPS MOTION ENGINE"). Short technical mono label shown beside the brand mark
- [HERO_KINETIC_TITLE] — Default starter canvas headline (default: "DESIGN IN MOTION"). Primary kinetic typography string rendered on the default Logo Sting starter preset
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/browser-motion-timeline-keyframe-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-motion-timeline-keyframe-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-motion-timeline-keyframe-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
