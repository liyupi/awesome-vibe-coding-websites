# 3D Glass Notification Cascade Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed midnight aurora (#060D18 with soft volumetric emerald, cyan, and indigo glow curtains) 60fps deterministic motion block showcasing a 3D perspective product-launch reveal where 4 luminous optical frosted-glass notification cards ('Deploy Live', 'MRR Milestone', 'Zero Downtime', 'Global Sync') glide forward in staggered spring choreography with Fresnel specular rim light, crisp metric badges, animated micro-telemetry sparks, and optional gesture-gated Web Audio glass chimes driven by a pure t in [0, 1] Canvas 2D engine. On initial load, only the live looping 60fps aurora motion stage occupying 75%+ dead-center and ONE collapsed bottom-right floating capsule tagged with data-vf-stage-chrome (<= 40px tall) appear; Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: SaaS founders, developer-tool teams, product marketers, and motion engineers creating dark-aurora launch reels, changelog teasers, and live-momentum hero loops.
- Goal: Deliver an immediate cinema-grade midnight-aurora 60fps 3D frosted-glass notification cascade with zero permanent headers or sidebars, live text/color/preset customization, 16:9/9:16/1:1/Alpha aspect switching, gesture-gated Web Audio glass chimes, and deterministic offline 60fps WebM, 2x PNG, and zero-CDN code export for HyperFrames, Remotion, and Web.
- Tone: Luminous, atmospheric, optical, kinetic, and engineering-crisp — midnight aurora depth paired with surgical frosted-glass clarity and silky spring physics.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @vitejs/plugin-react, @tailwindcss/vite, and build: { sourcemap: false, target: 'es2020' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource weights in src/main.tsx (@fontsource/space-grotesk/500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and configure display, sans, and mono font tokens in src/index.css via @theme.
  - Organize the project cleanly across 19 modular TypeScript/TSX source files: src/main.tsx, src/App.tsx, src/content.ts, src/types/cascade.ts, src/engine/prng.ts, src/engine/easing.ts, src/engine/choreography.ts, src/engine/canvasRenderer.ts, src/engine/layers/auroraFieldLayer.ts, src/engine/layers/ambientDepthLayer.ts, src/engine/layers/glassNotificationLayer.ts, src/engine/layers/fresnelRimLayer.ts, src/engine/layers/metricBadgeLayer.ts, src/audio/glassChimeSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/AuroraCascadeStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic normalized-time engine renderNotificationCascadeFrame(ctx, width, height, t, config) where t in [0, 1] maps linearly from frame / totalFrames (default 420 frames = 7.0s seamless loop at 60fps) so live playback, scrubber inspection, 2x PNG snapshots, transparent Alpha rendering, and offline 60fps WebM recordings match frame-for-frame.
  - Centralize all default variables ([BRAND], [CARD_1_BADGE], [CARD_2_BADGE], [CARD_3_BADGE], [CARD_4_BADGE]), 3 curated 4-card launch presets (Product Launch Cascade, Growth & Revenue Pulse, Infrastructure Telemetry), 4 midnight-aurora optical palettes, aspect ratio canvas dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Invented cloud or SaaS product name (default: "Lumera Cloud"). Short invented product name shown subtly in the frosted notification channel tag and used as the exported WebM/PNG filename prefix.
- [CARD_1_BADGE] — First notification card metric badge title (default: "Deploy Live"). Crisp 2-word launch event title for Notification Card 01.
- [CARD_2_BADGE] — Second notification card metric badge title (default: "MRR Milestone"). Crisp 2-word launch event title for Notification Card 02.
- [CARD_3_BADGE] — Third notification card metric badge title (default: "Zero Downtime"). Crisp 2-word launch event title for Notification Card 03.
- [CARD_4_BADGE] — Fourth notification card metric badge title (default: "Global Sync"). Crisp 2-word launch event title for Notification Card 04.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-glass-notification-cascade-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-glass-notification-cascade-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-glass-notification-cascade-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
