# Fluid Typography Scale & Grid Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Swiss daylight typography scale & optical grid workbench for [BRAND] ('[SYSTEM_TAG]', default '[DEFAULT_RATIO]', specimen '[SPECIMEN_TITLE]'). Computes production CSS `clamp()` fluid tokens, overlays live baseline and 12-column Swiss grids while scrubbing viewport widths, checks WCAG contrast, and exports copy-ready CSS/Tailwind/JSON.

- Audience: Design engineers, design-system architects, editorial web designers, and frontend developers building polished responsive typography.
- Goal: Replace guesswork pixel breakpoints with harmonious, mathematically fluid responsive typography you can visually scrub, inspect against a real baseline grid, and paste straight into CSS or Tailwind.
- Tone: International Typographic Style (Swiss Bauhaus) — warm archival paper, bold vermilion drafting accents, crisp grid geometry, and effortless copy-code utility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/instrument-serif (400), @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement exact CSS linear-interpolation `clamp(minRem, interceptRem + slopeVw, maxRem)` generation, WCAG 2.1 relative luminance contrast calculation, and real-time CSS/Tailwind/W3C JSON token exporters in pure TypeScript.

## Variables
- [BRAND] — Typography lab brand name (default: "GridType Lab"). Invented Swiss typography tool name
- [SYSTEM_TAG] — Header technical spec badge (default: "SWISS FLUID TYPE · CSS CLAMP ENGINE"). Subtle monospace badge in top bar
- [DEFAULT_RATIO] — Default desktop modular ratio label (default: "1.333 Perfect Fourth"). Initial modular scale ratio
- [SPECIMEN_TITLE] — Default live editorial specimen headline (default: "Clarity Through Proportion & Rhythm"). Starter headline rendered in live specimen stage
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/fluid-typography-scale-grid-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/fluid-typography-scale-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/fluid-typography-scale-grid-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
