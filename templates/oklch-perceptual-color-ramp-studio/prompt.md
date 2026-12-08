# OKLCH Perceptual Color Ramp Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A color-neutral daylight Swiss perceptual OKLCH color ramp & design-token studio ([BRAND], default ramp '[TOKEN_NAME]', '[DEFAULT_HUE]', '[ENGINE_BADGE]'). Plots an authentic 2D Lightness×Chroma sRGB/P3 gamut Canvas, builds perceptually balanced 11-step `50–950` ramps with hue-drift & chroma-bell curves, computes live WCAG contrast badges on every step, and exports Tailwind v4 `@theme` / CSS / JSON tokens in one click.

- Audience: Design-system engineers, product designers, frontend developers migrating to Tailwind v4 OKLCH tokens, and accessibility auditors.
- Goal: Make building accessible, perceptually even 50–950 brand color scales effortless while visibly showing where vivid chroma exits sRGB into Display-P3.
- Tone: Neutral Swiss optical laboratory — pure neutral white/slate proofing frame so the user's color scale commands 100% visual clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement authentic Bjorn Ottosson OKLab / OKLCH to linear sRGB & Display-P3 matrix transforms (`src/lib/oklchMath.ts`), binary-search maximum in-gamut chroma per `(L, H)` so clamping preserves exact perceived Lightness and Hue, and true WCAG 2.1 relative luminance contrast ratios.
  - Render the interactive 2D Lightness (X) × Chroma (Y) Canvas gamut envelope at crisp resolution with all 11 plotted shade dots (`50..950`) draggable/clickable directly on the gamut curve, and persist saved ramps in localStorage.

## Variables
- [BRAND] — OKLCH color studio name (default: "ChromaLoom"). Invented Swiss color engineering tool
- [BRAND_SLUG] — Lowercase domain handle (default: "chromaloom"). Used in exported CSS comment header
- [TOKEN_NAME] — Default CSS token prefix (default: "emerald"). Editable token slug e.g. --color-emerald-500
- [DEFAULT_HUE] — Initial starter preset label (default: "162° · Alpine Emerald Ramp"). Loaded color ramp preset
- [ENGINE_BADGE] — Color space accuracy badge (default: "True OKLab Matrix · sRGB / P3 Boundary"). Top bar descriptor
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/oklch-perceptual-color-ramp-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/oklch-perceptual-color-ramp-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
