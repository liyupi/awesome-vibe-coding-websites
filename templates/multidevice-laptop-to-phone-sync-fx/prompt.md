# Multidevice Laptop-to-Phone Sync FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic cross-device handoff & cloud sync motion studio for [BRAND] ('[SYNC_TITLE]', payload '[PAYLOAD_LABEL]', confirmation '[SYNC_STATUS]', luminous accent [ACCENT_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). Stylized, trademark-free frosted glass silhouettes of a desktop workspace and handheld mobile frame are already crisply composed side-by-side by t=0.45s, streaming five luminous comet-tailed data packets along an elevated glowing cubic bezier arc into the handheld frame with live progress bars and an instant radial sync check pulse. Includes live editing, Obsidian Dark / Transparent Alpha / Frosted Midnight stage toggle, 16:9 / 1:1 / 9:16 switcher, watermark-free local 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs inside a bottom-right data-vf-stage-chrome pill.

- Audience: SaaS product founders, mobile/desktop cross-platform teams, product marketers, and motion designers creating cloud handoff visuals, feature reveal reels, and alpha-transparent UI overlays.
- Goal: Deliver a deterministic 60fps high-DPI Canvas 2D cross-device sync studio that is already cleanly composed and streaming luminous packets at t=0.45s-0.85s (zero blank frames or loop gaps), avoids all recognizable commercial hardware silhouettes, adapts cleanly across 1440x900 desktop and 390x844 mobile with zero clipping or pill overlap, exports true-alpha 60fps WebM and 2x PNG locally, and makes zero external network requests.
- Tone: Precision dark glass SaaS: obsidian translucent planes, razor-thin specular aluminum bevels, luminous electric cyan data currents, emerald confirmation clarity, and weightless architectural symmetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize all default variables ([BRAND], [SYNC_TITLE], [PAYLOAD_LABEL], [SYNC_STATUS], [ACCENT_COLOR]), 4 precision glass accent presets (Ice Cyan #38BDF8, Violet Prism #A78BFA, Signal Emerald #34D399, Electric Indigo #6366F1), backdrop modes ('dark', 'transparent', 'midnight'), and aspect ratios ('16:9', '1:1', '9:16') in src/content.ts.
  - Build the pure deterministic HTML5 Canvas 2D cross-device sync engine in src/engine/renderDeviceSyncFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls and ZERO WebGL dependencies (ensuring reliable headless Chromium rendering and genuine alpha transparency in WebM/PNG exports), and mount window.__VF_RENDER_AT__ = (t: number) => void on startup.
  - Draw clean, abstract, trademark-free architectural frosted-glass device silhouettes (minimal rectangular desktop workspace frame with hairline base plinth and minimal rounded rectangular handheld frame with zero commercial camera islands, notches, or OS traffic-light dots), computing adaptive side-by-side coordinates on wide canvases and balanced staggered vertical coordinates on narrow/portrait canvases (`width < 540` or `height > width * 1.1`) so both devices and the glowing cubic bezier packet stream stay comfortably framed with zero clipping or pill overlap.
  - Synthesize subtle crystalline packet-dock ticks and a clean harmonic two-tone sync completion chime purely via Web Audio API in src/engine/sound.ts, strictly muted by default and unlocked only after an explicit user click.
  - Build live parameter-synced code generators for Web (standalone Canvas/HTML using local/system fonts, zero CDN URLs), HyperFrames (deterministic 6.0s loop), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional workspace or cloud app (default: "RelayGrid"). Invented SaaS or cloud workspace name displayed subtly in the desktop workspace header bar.
- [SYNC_TITLE] — Primary handoff header title (default: "WORKSPACE HANDOFF"). Short uppercase label shown on the transmitting desktop workspace card and subtle stage header.
- [PAYLOAD_LABEL] — Syncing file or payload summary (default: "DESIGN SPEC · 14.2 MB"). Concise uppercase payload name and size streamed between the desktop and handheld frames.
- [SYNC_STATUS] — Sync completion pill text (default: "SYNCED · 12MS"). Short uppercase confirmation badge displayed inside the handheld check pulse when sync completes.
- [ACCENT_COLOR] — Primary glowing data stream hex (default: "#38BDF8"). Luminous electric accent driving the glowing bezier bridge, data packet comets, and device rim shimmer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/multidevice-laptop-to-phone-sync-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/multidevice-laptop-to-phone-sync-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/multidevice-laptop-to-phone-sync-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
