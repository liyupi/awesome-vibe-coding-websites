# Fluid Typography & Optical Grid Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile Swiss editorial typography workbench for [BRAND] that calculates modular fluid CSS clamp() scales, simulates live viewport widths via a magnetic Vernier scrubber, overlays optical baseline/x-height/column grids on an editable specimen, grades line-measure readability and WCAG contrast pairs, and exports CSS, Tailwind CSS v4 @theme, JSON tokens, and downloadable SVG/print specimen sheets.

- Audience: Design engineers, frontend developers, design-system maintainers, and editorial UI designers who tune responsive type hierarchies and ship production CSS tokens.
- Goal: Let visitors calibrate an entire fluid typographic scale hands-on—feeling physical breakpoint detents, inspecting optical alignment on real prose, verifying contrast and line length, and copying production-ready CSS or Tailwind v4 tokens in one click.
- Tone: Swiss editorial precision: architectural, tactile, methodical, unhurried, and deeply functional without marketing fluff.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted Fontsource weights (Space Grotesk 400/500/600/700, Fraunces 400/500/600/700, IBM Plex Sans 400/500/600/700, IBM Plex Mono 400/500/600) directly inside src/main.tsx.
  - Define Tailwind CSS v4 @theme tokens and spring custom easing variables (--ease-spring: cubic-bezier(0.22, 1.28, 0.36, 1)) plus @media print specimen styling and prefers-reduced-motion overrides inside src/index.css.
  - Organize the codebase into 20+ modular TypeScript files: src/content.ts (all brand copy, presets, specimen paragraphs, ink swatches), src/types/typography.ts, src/lib/clampMath.ts (fluid clamp() slope/intercept calculator and modular step engine), src/lib/wcag.ts (sRGB relative luminance and AA/AAA contrast evaluator), src/lib/readability.ts (characters-per-line ch measure estimator and optical line-height formula), src/lib/exporters.ts (CSS custom properties, Tailwind v4 @theme block, W3C JSON tokens, and standalone downloadable SVG specimen poster generator), src/lib/audio.ts (procedural Web Audio API mechanical tick, switch detent, and copy chime synthesizer initialized only after first user gesture), src/hooks/useLabState.ts (localStorage persistence, preset loader, undo/reset), src/hooks/useKeyboardShortcuts.ts, and modular UI components under src/components/: TopBar.tsx, ViewportScrubber.tsx, FluidSlopeChart.tsx, ParameterDeck.tsx, OpticalSpecimenStage.tsx, OpticalGridOverlay.tsx, ScaleMatrix.tsx, MeasureGrader.tsx, ContrastMatrix.tsx, ExportStudio.tsx, TactileSwitch.tsx, and Footer.tsx.

## Variables
- [BRAND] — Workbench brand name (default: "Picaform"). Short invented name displayed in the top masthead, SVG specimen poster header, and generated CSS token banner.
- [BRAND_SLUG] — CSS token prefix and filename slug (default: "picaform"). Lowercase hyphenated identifier used in --[BRAND_SLUG]-step-* variables, Tailwind v4 tokens, and downloaded filenames.
- [EDITORIAL_DOMAIN] — Live specimen editorial theme (default: "Swiss Architectural Monograph"). Subject matter for the editable editorial specimen article, pull quote, folio metadata, and index captions.
- [PRIMARY_SPECIMEN_HEADLINE] — Primary specimen display headline (default: "Optical Rhythm Across Every Viewport"). Headline rendered live in the optical specimen stage and exported SVG specimen poster.
- [DEFAULT_RATIO_PRESET] — Default modular ratio preset (default: "Augmented Fourth (1.414)"). Initial desktop modular scale ratio selected when the workbench loads.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/fluid-typography-optical-grid-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/fluid-typography-optical-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/fluid-typography-optical-grid-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
