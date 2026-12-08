# Tactile Film Color Grading LUT Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An authentic darkroom cinema color-grading and 3D LUT studio desk for [BRAND] ([CONSOLE_MODEL], '[PIPELINE_BADGE]', default stock '[DEFAULT_STOCK]'). Performs genuine real-time HTML5 Canvas pixel grading, live RGB parade/histogram scopes, draggable Before/After split comparison, and authentic .cube 3D LUT + 2x graded PNG export.

- Audience: Colorists, indie filmmakers, photographers, creative technologists, and UI craft enthusiasts.
- Goal: Deliver an unmistakably tactile, zero-latency hardware grading surface where every color wheel, film-stock toggle, and fader visibly transforms real Canvas pixels and live technical scopes.
- Tone: Broadcast DI grading suite — precision anodized aluminum hardware, phosphor scopes, quiet mastery.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1), @fontsource/space-grotesk (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx.
  - Implement all image grading, procedural cinema test plate synthesis, RGB Parade / Waveform / Luminance Histogram scope calculation, .cube 3D LUT text generation (valid 17x17x17 Adobe/Iridas .cube format), and 2x graded PNG export 100% client-side with HTML5 Canvas.

## Variables
- [BRAND] — Grading studio tool name (default: "ChromaDeck 35"). Invented cinema grading console name
- [BRAND_SLUG] — Lowercase export file prefix (default: "chromadeck"). Used for downloaded .cube and .png filenames
- [CONSOLE_MODEL] — Hardware faceplate model label (default: "CD-350 Broadcast DI Console"). Engraved top-bar model code
- [DEFAULT_STOCK] — Default active film emulsion (default: "Amber Daylight 250D"). Initial active stock preset
- [PIPELINE_BADGE] — Color pipeline status badge (default: "Rec.709 / D65 · 17pt .CUBE"). Monospace telemetry readout
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-film-color-grading-lut-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/tactile-film-color-grading-lut-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tactile-film-color-grading-lut-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
