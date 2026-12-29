# Luxury Editorial Serif Curtain Opener

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed deep obsidian-charcoal (#0B0A09) 60fps deterministic motion block presenting a cinema-grade luxury editorial serif title opener: a sweeping champagne-gold hairline curtain rule parts a razor-sharp horizon mask from which a high-contrast Cormorant Garamond display serif headline ([HEADLINE_LINE_1] and [HEADLINE_LINE_2]), refined sub-caption ([SUB_CAPTION]), and monograph chapter tag ([MONOGRAPH_TAG] / [BRAND]) emerge amid softly drifting warm bokeh particles. On initial load, only the live full-bleed 60fps motion stage and ONE collapsed bottom-right translucent dark-glass floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and multi-engine slide-over Code drawer open strictly on demand.

- Audience: Creative directors, fashion and luxury brand teams, architectural studios, editorial filmmakers, and motion designers creating quiet-luxury title cards and monograph chapter openers.
- Goal: Deliver a museum-grade obsidian and champagne-gold 60fps serif curtain opener that commands the viewport immediately on load, enables instant live copy, monograph toggle, palette, bokeh, and aspect-ratio customization (16:9, 9:16, 1:1, Alpha), and exports deterministic watermark-free 60fps WebM, 2x PNG, and zero-CDN code for HyperFrames, Remotion, and Web React Motion.
- Tone: Quiet luxury, sculptural, architectural, high-contrast editorial, and unhurried — deep obsidian velvet ground with warm champagne-gold precision and museum monograph poise.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ runs as clean static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/cormorant-garamond/300.css, 400.css, 500.css, 600.css, 400-italic.css, 600-italic.css; @fontsource/plus-jakarta-sans/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css) and bind serif, sans, and mono tokens in src/index.css via @theme. Explicitly await document.fonts.ready and load Cormorant Garamond faces before first Canvas 2D paint so high-contrast serif strokes render sharply on frame 0.
  - Organize the project into 18 clean modular TypeScript/TSX source files: src/main.tsx, src/App.tsx, src/content.ts, src/types/opener.ts, src/engine/easing.ts, src/engine/bokehField.ts, src/engine/canvasRenderer.ts, src/engine/layers/obsidianBackdropLayer.ts, src/engine/layers/bokehParticleLayer.ts, src/engine/layers/curtainRuleLayer.ts, src/engine/layers/serifTitleLayer.ts, src/engine/layers/folioChromeLayer.ts, src/audio/atelierChimeSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/EditorialOpenerStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic normalized-time engine renderEditorialOpenerFrame(ctx, width, height, t, config) where t in [0, 1] maps linearly from frame / totalFrames (default 360 frames = 6.0s seamless loop at 60fps, speed-scalable 0.5x–2.0x) so real-time playback, manual scrubbing, 2x PNG snapshots, transparent Alpha rendering, and offline 60fps WebM recordings produce pixel-identical frames.
  - Centralize all default variables ([BRAND], [HEADLINE_LINE_1], [HEADLINE_LINE_2], [SUB_CAPTION], [MONOGRAPH_TAG]), 3 curated editorial presets (Monograph Opener, Atelier Lookbook, Film Title Card), 4 luxury dark palettes, aspect-ratio export dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers inside src/content.ts.

## Variables
- [BRAND] — Invented atelier, publication, or house name (default: "ATELIER VERAISON"). Short fictional studio or editorial house name rendered cleanly in tracked small-caps and used as the exported WebM/PNG filename prefix.
- [HEADLINE_LINE_1] — First line of the display serif headline (default: "THE SILENCE"). Concise 2–3 word upper or title-case serif opening phrase emerging above the champagne-gold curtain rule.
- [HEADLINE_LINE_2] — Second line of the display serif headline (default: "OF ARCHITECTURE"). Concise 2–3 word display serif line (optionally styled in refined Cormorant Garamond italic) completing the title centerpiece.
- [SUB_CAPTION] — Refined editorial sub-caption below the rule (default: "A Study in Monolithic Shadow & Sculpted Brass"). Single-line quiet luxury descriptor revealed symmetrically below the sweeping hairline rule.
- [MONOGRAPH_TAG] — Optional monograph chapter or edition tag (default: "MONOGRAPH IV · LIGHT & FORM"). Tracked uppercase editorial folio tag (avoid real calendar dates or years).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/luxury-editorial-serif-curtain-opener in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/luxury-editorial-serif-curtain-opener?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/luxury-editorial-serif-curtain-opener · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
