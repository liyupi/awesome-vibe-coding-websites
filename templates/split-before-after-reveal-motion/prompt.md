# Split Before-After Reveal Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed studio white (#FFFFFF) 60fps deterministic motion block showcasing an optical glass comparison wiper gliding smoothly across a crisp before/after visual card (Wireframe Spec -> Polished Optical UI default, plus Raw Log -> Graded Cinema preset) with velocity easing, glowing hairline lens handle, subtle refracted edge shimmer, and live interactive scrub override on hover or drag. On initial load, only the live looping 60fps comparison card and one tiny collapsed bottom-right translucent action pill appear; floating glass Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: Product designers, design engineers, SaaS launch teams, colorists, and motion creators showcasing visual upgrades, UI refactors, and look-development comparisons.
- Goal: Provide an effortless gallery-white 60fps comparison reveal block that captivates immediately on load, lets viewers scrub live via hover or touch drag, switches cleanly across 16:9, 9:16, 1:1, and Alpha aspect ratios, previews optional gesture-gated optical sweep SFX, and exports deterministic 60fps WebM, 2x PNG, and zero-CDN code for HyperFrames, Remotion, and React Motion.
- Tone: Architectural, crisp, tactile, optical, and Swiss-minimal — pure studio white gallery precision where every hairline and glass refraction counts.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @vitejs/plugin-react, @tailwindcss/vite, and build: { sourcemap: false, target: 'es2020' } so dist/ deploys as clean static files with relative asset paths.
  - Import self-hosted Fontsource weights in src/main.tsx (@fontsource/plus-jakarta-sans/500.css, 600.css, 700.css, 800.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and bind display, sans, and mono tokens in src/index.css via @theme.
  - Structure the project across 18 focused modular source files: src/main.tsx, src/App.tsx, src/content.ts, src/types/reveal.ts, src/engine/easing.ts, src/engine/canvasRenderer.ts, src/engine/scenes/uiWireframeScene.ts, src/engine/scenes/uiPolishedScene.ts, src/engine/scenes/cinemaGradeScene.ts, src/engine/layers/opticalWiperLayer.ts, src/engine/layers/stageBadgesLayer.ts, src/audio/opticalSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/SplitRevealStage.tsx, src/components/FloatingActionPill.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Build a pure deterministic 60fps kinematic curve (default 360 frames = 6.0s seamless periodic back-and-forth sweep between 14% and 86% with soft quintic-spring acceleration/deceleration and analytical velocity magnitude) so live auto-play, 2x PNG exports, Alpha compositing, and 60fps WebM recordings match frame-for-frame.
  - Centralize all default variables ([BRAND], [SCENE_TITLE], [BEFORE_LABEL], [AFTER_LABEL], [METRIC_CALLOUT]), scene presets (UI Redesign and Color Grade), 4 optical light-studio palettes, aspect ratio dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Studio or product brand inside the visual card (default: "LumaGrid"). Short invented product name shown inside the before/after visual card header and used as the export filename prefix.
- [SCENE_TITLE] — Visual card composition headline (default: "Optical Surface Pass"). Crisp 2–4 word card title shared across both wireframe and polished optical layers.
- [BEFORE_LABEL] — Left layer comparison pill label (default: "Wireframe Spec"). Short corner badge identifying the left unpolished/raw state.
- [AFTER_LABEL] — Right layer comparison pill label (default: "Polished Optical UI"). Short corner badge identifying the right refined/graded state.
- [METRIC_CALLOUT] — Primary hero metric inside the refined layer (default: "99.4% Optical Fidelity"). Short concrete performance or craft metric highlighted inside the polished visual card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/split-before-after-reveal-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/split-before-after-reveal-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/split-before-after-reveal-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
