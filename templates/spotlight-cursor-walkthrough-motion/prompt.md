# Spotlight Cursor Walkthrough Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed obsidian-aurora (#080B12) 60fps deterministic SaaS feature-launch camera-zoom walkthrough motion block. Right from t = 0.00s, a finely crafted miniature frosted-glass SaaS app window ([BRAND] 'LumenFlow') is centered, illuminated, and razor-sharp at 1.00x camera scale with workspace titlebar, segmented filter tabs ('Overview' | [TAB_ACTIVE] 'Automations' | 'Metrics'), and structured automation cards while a glowing vector spotlight cursor already hovers poised near the tab bar casting soft radial glass illumination. Across an 8.0-second deterministic seamless loop exposed via window.__vfSeek(t), the cursor glides along natural Bezier paths, clicks the segmented filter tab, triggers a smooth spring camera zoom (1.00x -> 1.45x) onto the interactive automation toggle ([TOGGLE_TITLE] 'Zero-Downtime Edge Sync'), clicks it with a crisp concentric click ripple, watches live status badges flip emerald green ([STATUS_LIVE] 'Deployed · 18ms'), and pulls smoothly back out to 1.00x, accompanied by gesture-gated crisp click/pop Web Audio SFX (mute toggle). On initial load, only the live looping 60fps aurora-glass stage occupying >= 80% dead-center and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: SaaS founders, product marketers, design engineers, and launch-film creators producing sleek cursor-driven feature reveal clips without manual screen recording.
- Goal: Deliver an unmistakably crisp, kinetic 60fps SaaS spotlight cursor walkthrough immediately rich and balanced from frame 0 with deterministic window.__vfSeek(t) seeking, live workflow copy customization, aurora palette presets, gesture-gated click and toggle-pop Web Audio SFX with mute toggle, timeline scrubber and speed controls, real offline 60fps WebM and 2x PNG export, and live synchronized React/Motion, GSAP, and Plain HTML code export with zero external network requests.
- Tone: Crisp, modern SaaS glass, luminous aurora depth, tactile spring precision, and executive clarity — frosted obsidian surfaces lit by electric cyan cursor focus and live emerald status confirmation.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/plus-jakarta-sans/500.css, 600.css, 700.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css; @fontsource/inter/400.css, 500.css, 600.css) and define ui-display, mono, and sans font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D UI labels and immediately re-render on resolve so miniature app window typography is razor-sharp on frame 0.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/walkthrough.ts, src/engine/cameraRig.ts, src/engine/cursorPath.ts, src/engine/canvasRenderer.ts, src/engine/layers/auroraBackdropLayer.ts, src/engine/layers/appWindowLayer.ts, src/engine/layers/automationRowsLayer.ts, src/engine/layers/spotlightCursorLayer.ts, src/audio/uiClickPopSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/WalkthroughStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderWalkthroughFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 8.0) (480 frames = 8.0s seamless loop at 60fps, speed-scalable 0.5x–2.0x) and expose window.__vfSeek = (t: number) => void, window.__vfDuration = 8.0, and window.__vfPlay = () => void on window so headless video recorders, timeline scrubbing, live playback, 2x PNG snapshots, and offline 60fps WebM exports render identical pixel-for-pixel frames.
  - Centralize all default variables ([BRAND], [TAB_ACTIVE], [TOGGLE_TITLE], [STATUS_LIVE]), secondary workspace cards ('Regional Failover Mesh', 'Adaptive Rate Guard'), 3 one-click workflow presets (Edge Automation Deploy, AI Guardrail Toggle, Realtime Cache Sync), 3 aurora palettes (Obsidian Aurora default, Midnight Rose, Nordic Slate), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional SaaS workspace brand shown in the miniature frosted app window header (default: "LumenFlow"). Short invented product name displayed in the miniature window breadcrumb and used as the exported WebM/PNG filename prefix.
- [TAB_ACTIVE] — Target segmented filter tab label clicked by the spotlight cursor (default: "Automations"). Center segmented control tab inside the app window clicked during the opening cursor glide.
- [TOGGLE_TITLE] — Featured automation workflow row headline zoomed in by the spring camera (default: "Zero-Downtime Edge Sync"). Primary interactive feature row toggled on at 1.45x camera zoom.
- [STATUS_LIVE] — Emerald live status badge text revealed immediately when the toggle activates (default: "Deployed · 18ms"). Crisp monospace confirmation pill flipping green with a subtle live pulse dot.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spotlight-cursor-walkthrough-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/spotlight-cursor-walkthrough-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/spotlight-cursor-walkthrough-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
