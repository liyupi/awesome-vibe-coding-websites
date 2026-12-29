# 3D Kinetic Milestone Burst Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed deep pitch obsidian (#040507) 60fps deterministic motion block showcasing a celebratory 3D brushed-metallic milestone counter (100K Builders default, plus $1M ARR and 50K Stars editable presets) with elastic perspective odometer digit flips, volumetric diagonal gold-cyan light shafts, specular metal sheen sweep, and floating luminous bokeh burst particles driven by a pure t in [0, 1] Canvas 2D engine. On initial load, only the live looping 60fps motion stage occupying 75%+ dead-center and ONE collapsed bottom-right translucent floating corner pill (<= 40px tall) appear; Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: Startup founders, indie hackers, developer-tool teams, open-source maintainers, and motion engineers creating dark-cinema milestone celebration clips for product launches and social feeds.
- Goal: Deliver an immediate keynote-grade pitch-obsidian 60fps metallic milestone canvas with zero permanent chrome, instant preset and live copy customization, 16:9/9:16/1:1/Alpha aspect switching, optional gesture-gated mechanical flip & chime SFX, and deterministic offline 60fps WebM, 2x PNG, and zero-CDN code export for HyperFrames, Remotion, and React Motion.
- Tone: Cinematic, sculptural, precision-machined, celebratory, and restrained — dark anodized metal and volumetric gold-cyan lighting with zero visual noise.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/outfit (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @vitejs/plugin-react, @tailwindcss/vite, and build: { sourcemap: false, target: 'es2020' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource weights in src/main.tsx (@fontsource/outfit/500.css, 600.css, 700.css, 800.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css, 700.css) and bind display, sans, and mono font tokens in src/index.css via @theme.
  - Organize the project cleanly across 20 modular TypeScript/TSX source files: src/main.tsx, src/App.tsx, src/content.ts, src/types/milestone.ts, src/engine/prng.ts, src/engine/easing.ts, src/engine/timeline.ts, src/engine/canvasRenderer.ts, src/engine/layers/volumetricShaftsLayer.ts, src/engine/layers/odometerChassisLayer.ts, src/engine/layers/metallicDigitsLayer.ts, src/engine/layers/bokehBurstLayer.ts, src/engine/layers/milestoneMetaLayer.ts, src/audio/milestoneSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/MilestoneMotionStage.tsx, src/components/FloatingActionPill.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic normalized-time engine renderMilestoneFrame(ctx, width, height, t, config) where t in [0, 1] maps linearly from frame / totalFrames (default 360 frames = 6.0s seamless loop at 60fps) so live playback, scrubber inspection, 2x PNG export, transparent Alpha compositing, and offline 60fps WebM recording match pixel-for-pixel.
  - Centralize all default variables ([BRAND], [MILESTONE_VALUE], [MILESTONE_UNIT], [MILESTONE_TAG], [SUBTITLE]), 3 one-click milestone presets (100K Builders, $1M ARR, 50K Stars), 4 obsidian-metallic studio palettes, aspect ratio canvas dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Invented product or community name (default: "HelioStack"). Short invented product name shown inside the top engraved milestone pill and used as the exported WebM/PNG filename prefix.
- [MILESTONE_VALUE] — Hero 3D metallic odometer figure (default: "100K"). Compact 2–7 character milestone counter value rendered inside the rotating 3D metallic odometer drums (e.g. 100K, $1M, 50K).
- [MILESTONE_UNIT] — Sculpted metallic milestone unit headline (default: "Builders"). 1–3 crisp words displayed in brushed metallic display typography directly alongside or beneath the 3D odometer drums.
- [MILESTONE_TAG] — Uppercase milestone category micro-tag (default: "COMMUNITY MILESTONE"). Short uppercase category label paired with [BRAND] above the metallic odometer monolith.
- [SUBTITLE] — Celebration sub-caption line (default: "Shipping faster together across every timezone"). Concise single-line celebration sub-caption etched softly beneath the hero milestone lockup.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-kinetic-milestone-burst-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-kinetic-milestone-burst-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-kinetic-milestone-burst-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
