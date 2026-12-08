# Swiss Kinetic Typography Poster Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A bold International Typographic Style kinetic poster & exhibition graphic studio for [BRAND] preloaded with '[DEFAULT_HEADLINE]' at '[DEFAULT_VENUE]' ('[EXPORT_SPEC]'). Pairs 6 Swiss geometric poster grids with live 60fps kinetic animation, phase freeze-frame scrubbing, and authentic offline 2x PNG + standalone SVG export.

- Audience: Graphic designers, typography enthusiasts, exhibition curators, independent music labels, and creative developers.
- Goal: Deliver an unmistakably authentic Swiss modernist graphic studio where every grid ratio, geometric form, kinetic wave, and Risograph ink pairing renders cleanly and exports at print-sharp 2x PNG and pure vector SVG.
- Tone: Mid-century Zurich exhibition workshop — fearless primary ink contrast, razor-sharp mathematical grids, zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700, 800, 900), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Render the live poster stage cleanly via deterministic parameterized SVG (animated smoothly at 60fps when kinetic motion is active or paused at any user-scrubbed phase 0.00–1.00) so BOTH Export Standalone SVG (direct clean .svg download) AND Export 2x PNG (offscreen HTML5 Canvas rasterization at 2x resolution) work 100% identically offline.

## Variables
- [BRAND] — Poster studio tool name (default: "RasterGrid 64"). Invented Swiss graphic studio name
- [BRAND_SLUG] — Export filename prefix (default: "rastergrid"). Used for downloaded .png and .svg filenames
- [DEFAULT_HEADLINE] — Preloaded main poster title (default: "MODULAR SOUND FORM"). Uppercase Swiss exhibition headline
- [DEFAULT_VENUE] — Preloaded exhibition metadata (default: "HALL 04 · 14 OCT — 28 NOV"). No calendar years; crisp Swiss date line
- [EXPORT_SPEC] — Header output spec badge (default: "2x Retina PNG + Clean SVG"). Studio toolbar capability pill
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/swiss-kinetic-typography-poster-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/swiss-kinetic-typography-poster-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/swiss-kinetic-typography-poster-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
