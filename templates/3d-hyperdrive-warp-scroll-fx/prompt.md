# 3D Hyperdrive Warp Scroll FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 100vw x 100vh studio stage presenting an interactive 3D WebGL/Canvas hyperdrive starfield and chamfered geometric light-tunnel warp portal that reacts to wheel scroll, pointer tilt, and hold-to-boost overdrive while locking a razor-sharp display headline into tactical focus, paired with a deterministic 60fps timeline, offline WebM/PNG export, and copyable Web/HyperFrames/Remotion code inside a compact corner pill.

- Audience: Creative developers, motion designers, esports and gaming studios, and hardware launch teams needing an immediately deployable 3D warp title sequence for both live web heroes and rendered video intros.
- Goal: Deliver an unmistakable, razor-sharp 3D warp-speed motion effect visible immediately at t=0 that works seamlessly as an interactive web hero and as a deterministic 60fps video asset.
- Tone: Razor-sharp, high-velocity tactical precision; futuristic broadcast craft with zero visual clutter or cheesy neon haze.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/chakra-petch (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts for clean static hosting under any subpath.
  - Import @fontsource/chakra-petch (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and wait for document.fonts.ready before locking final canvas text metrics.
  - Centralize all default copy, variable mappings, palettes, and geometry presets in src/content.ts so swapping [BRAND], [HEADLINE], [SUBLINE], and [SECTOR_TAG] updates both the live stage and generated code snippets.
  - Implement a pure deterministic 60fps renderer in src/engine/warpEngine.ts with a seeded PRNG (Mulberry32) so renderFrame(ctx, width, height, tSeconds, config, interactionState) produces identical frames at any timestamp t in [0, 6.0], and expose window.__vfRenderAt = (t: number) => void on window.
  - Use a unified high-DPI HTML5 Canvas 2D (or WebGL2 with preserveDrawingBuffer: true composited onto a 2D export canvas, with clean Canvas 2D fallback) rendering the 3D perspective starfield, chamfered tunnel gates, shockwave arrival rings, chromatic edge split, tactical reticle, and hero title lock-in in one crisp pass so offline 2x PNG and 60fps WebM export match the live stage pixel for pixel.
  - Implement offline export in src/utils/exportMedia.ts: 2x PNG renders the current timestamp t onto a 2x resolution offscreen canvas and downloads a clean watermark-free PNG; 60fps WebM steps deterministically across a full 6.0s loop (360 frames) using canvas.captureStream(60) + MediaRecorder (video/webm;codecs=vp9 fallback video/webm) without capturing any [data-vf-stage-chrome] UI.

## Variables
- [BRAND] — Studio or product name (default: "KESTREL ZERO"). Short uppercase brand label rendered in the tactical overline and code export snippets.
- [HEADLINE] — Hero lock-in headline (default: "HYPERDRIVE ENGAGED"). Primary 2-3 word impact title locked cleanly in the warp portal focal zone.
- [SUBLINE] — Technical subheadline (default: "SUB-MILLISECOND TELEMETRY ENGINE"). Crisp uppercase descriptor sitting beneath the hero lock-in headline.
- [SECTOR_TAG] — HUD telemetry tag (default: "SECTOR 09 // MACH 9.4"). Compact monospace status stamp rendered on the corner reticle inside the canvas.
- [ACCENT_MODE] — Color preset (default: "Tactical Crimson & Cyan"). Default palette preset name; switchable live inside the Customize drawer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-hyperdrive-warp-scroll-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-hyperdrive-warp-scroll-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-hyperdrive-warp-scroll-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
