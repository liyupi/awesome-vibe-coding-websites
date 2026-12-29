# Film Strip Contact Sheet Reel FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps tactile analog 35mm film-strip contact sheet opener motion studio featuring sprocket-perforated celluloid strips in horizontal or vertical orientation, subtle mechanical gate weave, amber edge frame numbers, six procedural monochrome vector frames, an expressive red grease-pencil hero selection circle, smooth camera zoom-in title reveal, synthesized Web Audio projector clack foley, Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Documentary editors, editorial photographers, architecture monographs, fashion lookbook teams, and independent film directors crafting high-taste reel openers.
- Goal: Deliver an unmistakably tactile, full-viewport 60fps analog 35mm contact sheet opener occupying 85%+ of the viewport with live editorial typography customization, orientation switching, deterministic scrubbing, genuine transparent WebM/PNG export, and zero external images or audio.
- Tone: Refined darkroom monochrome editorial craft: velvety silver-halide contrast, warm amber celluloid edge stamps, raw wax grease-pencil spontaneity, and serene museum-grade serif typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static paths resolve cleanly and zero source maps ship.
  - Import @fontsource/cormorant-garamond (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 500, 600) locally in src/main.tsx and await document.fonts.ready before initial canvas draw.
  - Centralize default studio brand, reel title, subtitle, fictional film stock code, marker hue presets, orientation options, and backdrop themes in a single src/content.ts file.
  - Build a deterministic HTML5 Canvas 2D renderer in src/engine/renderContactReelFx.ts exposing renderAt(ctx, width, height, tSeconds, config) — including deterministic procedural monochrome editorial illustrations for all 6 frames, organic sprocket perforations, amber rebate numbering, procedural multi-stroke grease-pencil animation, and deterministic 24fps-stepped silver grain so live playback, scrubbing, 2x PNG snapshots, and 60fps WebM export stay 100% frame-consistent.
  - Synthesize mechanical projector advance clacks, subtle waxy grease-pencil scratch noise, and a crisp optical shutter lock click in src/engine/sound.ts via Web Audio API unlocked strictly on user interaction.
  - Build live parameter-synced code snippet generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Studio or archive name (default: "HALIDE ARCHIVE"). Fictional photography studio, publisher, or cinema collective stamped on the hero editorial title lockup.
- [REEL_TITLE] — Main editorial reel title (default: "QUIET MONOLITHS"). Bold display serif title revealed as the camera zooms into the circled hero film frame.
- [SUBTITLE] — Tracked reel subtitle (default: "ARCHITECTURAL MONOGRAPH · REEL 04"). Concise monospace or tracked uppercase descriptor beneath the hero title (no calendar years).
- [FILM_STOCK] — Fictional celluloid rebate code (default: "SILVER-400 SAFETY"). Fictional monochrome film stock label printed in amber along the sprocket margin (never a real film trademark).
- [MARKER_COLOR] — Grease-pencil highlight hex (default: "#E11D48"). Vibrant wax chinagraph color used to circle and select the hero frame on the contact sheet.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/film-strip-contact-sheet-reel-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/film-strip-contact-sheet-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/film-strip-contact-sheet-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
