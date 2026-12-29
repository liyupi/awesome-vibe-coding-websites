# Desktop to Mobile Responsive Morph

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed obsidian-slate (#090C13) 60fps deterministic SaaS responsive showcase motion block centering a sleek abstract frosted-glass floating viewport (strictly zero commercial hardware silhouettes, notches, or Dynamic Island cutouts) that starts ALREADY vibrant, crisp, and populated in 1440px Desktop 3-column bento layout right at t = 0.00s. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the outer glass frame, corner radii, adaptive navigation chrome (sidebar rail -> compact top header -> mobile bottom tab bar), and all internal bento cards smoothly spring-interpolate across three breakpoints: Desktop (1440px) -> Tablet (768px) -> Mobile (390px) -> back to Desktop (1440px). Above the morphing frame sits a razor-sharp live tabular pixel-width ticker badge ('DESKTOP · 1440px' -> 'TABLET · 768px' -> 'MOBILE · 390px') tethered to subtle architectural width caliper hairlines and three clean breakpoint indicator pills. Paired with gesture-gated tactile click Web Audio SFX on breakpoint lock-in, 3 SaaS bento presets, 4 dark glass palettes, live brand/KPI customization, real offline 60fps WebM and 2x PNG export, and live synchronized React/Motion, GSAP, and Plain HTML code tabs. On initial load, only the live 60fps responsive morph stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear.

- Audience: SaaS founders, design-system engineers, product designers, and agency creative directors showcasing fluid cross-breakpoint responsiveness in hero loops, launch films, and social reels.
- Goal: Deliver an unmistakably fluid, high-craft 60fps Desktop-to-Tablet-to-Mobile responsive bento layout morph right from t = 0.00s with deterministic window.__vfSeek(t) seeking, smooth FLIP-style bento tile rect interpolation, live tabular pixel-width caliper ticker, gesture-gated tactile click transition Web Audio SFX with mute toggle, 3 SaaS bento presets, live copy/KPI inputs, 4 dark glass palettes, timeline scrubber, real offline 60fps WebM and 2x PNG export, and live synchronized React/Motion, GSAP, and Plain HTML code tabs with zero external network requests.
- Tone: Minimal, frosted-glass architectural precision, tactile bento fluidity — deep obsidian slate contrasted with crisp cobalt-violet specular edges, glowing emerald live metrics, and effortless layout geometry.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/plus-jakarta-sans/500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and define display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D KPI numbers and ticker readouts and immediately repaint once ready so frame 0 renders crisply.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/responsiveMorph.ts, src/engine/layoutSpring.ts, src/engine/canvasRenderer.ts, src/engine/layers/stageGridLayer.ts, src/engine/layers/viewportFrameLayer.ts, src/engine/layers/bentoTilesLayer.ts, src/engine/layers/widthTickerLayer.ts, src/audio/tactileClickSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/ResponsiveMorphStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderResponsiveMorphFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 8.0) (480 frames = 8.0s seamless loop at 60fps, speed-scalable 0.5x–2.0x) using analytical spring-damped FLIP rect interpolation between Desktop (1440px), Tablet (768px), and Mobile (390px) tile layouts so zero bento tiles ever overlap or clip text mid-transition, and expose window.__vfSeek = (t: number) => void, window.__vfDuration = 8.0, and window.__vfPlay = () => void on window.
  - Centralize all default variables ([BRAND], [HERO_METRIC], [HERO_LABEL], [DELTA_BADGE]), 3 curated SaaS dashboard presets ('Analytics Suite', 'Cloud Telemetry', 'Commerce Pulse'), 4 obsidian-glass color palettes (Obsidian Cobalt default, Midnight Emerald, Slate Violet, Graphite Coral), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional SaaS product name shown inside the morphing viewport header (default: "Vektor Flow"). Short invented SaaS app name shown inside the responsive UI chrome and used as the exported WebM/PNG filename prefix.
- [HERO_METRIC] — Primary tabular hero metric displayed inside the main bento chart tile (default: "$84,920"). Bold tabular KPI figure anchoring the primary sparkline card across all 3 breakpoints.
- [HERO_LABEL] — Concise caption describing the primary hero metric tile (default: "Net Monthly Volume"). Clean two-to-four word metric label rendered above the sparkline KPI.
- [DELTA_BADGE] — Positive growth badge pinned beside the primary metric (default: "+18.4% live"). Short emerald status badge reflecting live growth or uptime (no calendar dates or years).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/desktop-to-mobile-responsive-morph in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/desktop-to-mobile-responsive-morph?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/desktop-to-mobile-responsive-morph · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
