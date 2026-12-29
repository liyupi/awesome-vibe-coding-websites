# Glass Card Stack Shuffle Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed crisp studio white (#FFFFFF) 60fps deterministic motion block showcasing a silky 3D frosted optical-glass feature card stack automatically peeling, tilting, and shuffling cleanly through 4 crisp product-highlight cards with layered architectural depth shadows, diagonal specular sheen sweeps, and procedural card micro-diagrams driven by a pure t in [0, 1] Canvas 2D engine. On initial load, only the live looping 60fps motion stage occupying 75%+ dead-center and ONE collapsed bottom-right translucent corner pill (<= 40px tall) appear; Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: Product designers, design engineers, SaaS launch marketers, and creative developers crafting crisp light-mode feature reels and gallery-clean product showcase loops.
- Goal: Provide a museum-white 60fps 3D optical-glass card shuffle block that commands the viewport immediately on load, lets users edit brand copy, swap card deck presets and optical studio palettes, switch across 16:9, 9:16, 1:1, and Alpha aspect ratios, toggle gesture-gated tactile card-flick SFX, and export deterministic 60fps WebM, 2x PNG, and zero-CDN code for HyperFrames, Remotion, and React Motion.
- Tone: Architectural, airy, optical, silky, and Swiss-minimal — pure studio white daylight clarity with refractive glass depth and crisp kinetic poise.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @vitejs/plugin-react, @tailwindcss/vite, and build: { sourcemap: false, target: 'es2020' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource weights in src/main.tsx (@fontsource/plus-jakarta-sans/500.css, 600.css, 700.css, 800.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and configure display, sans, and mono font tokens in src/index.css via @theme.
  - Organize the project cleanly across 19 modular TypeScript/TSX source files: src/main.tsx, src/App.tsx, src/content.ts, src/types/deck.ts, src/engine/easing.ts, src/engine/kinematics.ts, src/engine/canvasRenderer.ts, src/engine/layers/stageShadowLayer.ts, src/engine/layers/glassCardLayer.ts, src/engine/layers/specularSheenLayer.ts, src/engine/layers/cardVisualsLayer.ts, src/engine/layers/deckIndicatorLayer.ts, src/audio/cardShuffleSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/GlassStackStage.tsx, src/components/FloatingActionPill.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic normalized-time engine renderGlassDeckFrame(ctx, width, height, t, config) where t in [0, 1] maps linearly from frame / totalFrames (default 480 frames = 8.0s seamless loop = 4 equal 2.0s shuffle beats at 60fps) so live playback, manual scrubbing, 2x PNG snapshots, transparent Alpha rendering, and offline 60fps WebM recordings match frame-for-frame.
  - Centralize all default variables ([BRAND], [CARD_1_TITLE], [CARD_2_TITLE], [CARD_3_TITLE], [CARD_4_TITLE]), 3 curated 4-card deck presets (Product Highlights, Design System Pillars, Launch Metrics Deck), 4 pure-white optical studio palettes, aspect ratio canvas dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Invented product or studio name on the cards (default: "Opaline"). Short invented product brand displayed cleanly in the frosted card micro-header and used as the exported WebM/PNG filename prefix.
- [CARD_1_TITLE] — First glass highlight card headline (default: "Sub-Millisecond Mesh"). Crisp 2–4 word product highlight headline for Card 01.
- [CARD_2_TITLE] — Second glass highlight card headline (default: "Optical Flow Engine"). Crisp 2–4 word product highlight headline for Card 02.
- [CARD_3_TITLE] — Third glass highlight card headline (default: "Adaptive Shield Vault"). Crisp 2–4 word product highlight headline for Card 03.
- [CARD_4_TITLE] — Fourth glass highlight card headline (default: "Edge Compute Fabric"). Crisp 2–4 word product highlight headline for Card 04.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/glass-card-stack-shuffle-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/glass-card-stack-shuffle-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/glass-card-stack-shuffle-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
