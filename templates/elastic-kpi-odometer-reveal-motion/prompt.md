# Elastic KPI Odometer Reveal Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone atomic 60fps motion studio for [BRAND] centered on one high-craft mechanical KPI odometer counter and glowing sparkline reveal. Visitors immediately watch the [METRIC_LABEL] card roll cleanly into [METRIC_VALUE] at 60fps on an interactive cinema stage, scrub the deterministic timeline, edit metric copy, curve shapes, palettes, and spring physics in a compact inspector, capture offline 60fps WebM video or 2x transparent PNG frames, and copy clean multi-engine motion code.

- Audience: Founders, product marketers, video creators, and designers crafting metric callouts for product launch videos, social clips, and investor presentations.
- Goal: Let any user customize, preview at deterministic 60fps, export as real WebM or transparent PNG, and copy clean production code for an elastic KPI odometer reveal in under thirty seconds.
- Tone: Precision dark-room motion instrument — focused, tactile, zero marketing fluff, every pixel dedicated to the stage and its parameters.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @vitejs/plugin-react, @tailwindcss/vite, and build: { sourcemap: false, minify: 'esbuild' } so all assets resolve relatively under static CDN hosting.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx and wait for document.fonts.ready before painting final crisp canvas numerals.
  - Structure the project across at least 16 modular TypeScript and React files: src/main.tsx, src/App.tsx, src/index.css, src/content.ts, src/types/motion.ts, src/engine/easings.ts, src/engine/odometerMath.ts, src/engine/sparklineRenderer.ts, src/engine/canvasRenderer.ts, src/engine/exporter.ts, src/engine/codeGenerator.ts, src/engine/soundEngine.ts, src/hooks/useMotionClock.ts, src/components/TopBar.tsx, src/components/CinemaStage.tsx, src/components/TimelineScrubber.tsx, src/components/ParameterSidebar.tsx, and src/components/CodeDrawer.tsx.
  - Centralize all default copy, palette presets, sparkline data presets, and variable values inside src/content.ts so changing variables updates the stage defaults, document title, and generated code snippets automatically.
  - Implement pure deterministic Canvas2D rendering in renderOdometerFrame(ctx, t, state, width, height, transparent) where t is strictly in [0, 1] so live playback, playhead scrubbing, 60fps WebM recording, and 2x transparent PNG capture share the exact same render path.
  - Use href="#" with onClick preventDefault (never href="./") for any anchor controls, and ensure zero external CDN URLs exist anywhere in HTML, CSS, TypeScript, or exported code templates.

## Variables
- [BRAND] — Studio brand name (default: "Dialcraft"). Displayed in the minimal top bar mark and HTML title
- [METRIC_LABEL] — KPI headline label (default: "Annual Recurring Revenue"). Upper caption identifying the animated metric on the cinema stage
- [METRIC_VALUE] — Target KPI number (default: "$4,820,500"). Formatted target figure including optional currency symbol, commas, decimal, or suffix
- [METRIC_DELTA] — Growth delta pill (default: "+38.4% velocity"). Compact change indicator animated beside the headline
- [SUBTITLE] — Supporting caption (default: "Net expansion across enterprise workspaces"). Short footer line anchored below the sparkline on the KPI card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/elastic-kpi-odometer-reveal-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Obsidian Void `#070B0E` — Primary workspace background and deep cinema stage canvas
- Instrument Chassis `#10171D` — Machined KPI odometer card surface, top bar, and parameter inspector panels
- Machined Rim `#1E2B34` — 1px architectural card borders, recessed digit drum grooves, and control hairlines
- Phosphor Emerald `#00E5A0` — Primary hero luminescence: sparkline stroke and fill glow, delta pill accent, active playhead, and primary export CTA
- Solar Amber `#FFB020` — Secondary hero accent: odometer roller index ticks, leading sparkline comet beacon, and overshoot specular glints
- Crisp Titanium `#F2F7F9` — High-contrast odometer numerals, card headline, and active button labels
- Slate Steel `#8FA4B2` — Secondary captions, timeline frame markers, and parameter form labels

### Typography
- Display & Odometer Numerals: Space Grotesk (OFL), weights 500/600/700
- Studio UI Body: Plus Jakarta Sans (OFL), weights 400/500/600
- Telemetry Readouts & Code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport desktop studio grid (100dvh, zero wasted chrome): 56px top bar, flexible centered cinema stage with 24px breathing margin and 68px timeline dock below, paired with a fixed 348px right parameter inspector; stacks cleanly on mobile (< 1024px) with cinema stage and timeline above full-width inspector controls.
- Radius: 20px outer KPI card chassis, 10px recessed mechanical digit drum windows, 12px studio control groups, 8px segmented switches and export buttons, full pill (9999px) delta badge and playhead handle.
- Motion: Deterministic t in [0, 1] 60fps clock driven by requestAnimationFrame with configurable cycle duration (1.6s to 5.0s, default 3.0s) and seamless looping.
- Motion: Staggered mechanical odometer reels (t = 0.08 to 0.72): each numeric slot spins smoothly through multiple 0-9 revolutions with right-to-left 28ms column stagger, subtle vertical streak blur proportional to angular velocity, and tunable elastic spring overshoot (0% to 55%) before locking dead-center.
- Motion: Synchronized cubic-Bezier sparkline reveal (t = 0.24 to 0.80): smooth telemetry path draws left-to-right with luminous phosphor emerald gradient fill underneath and a bright Solar Amber leading comet dot.
- Motion: Card arrival and specular finish (t = 0.00 to 0.16 and 0.64 to 0.88): subtle 20px vertical lift, 1px diagonal metallic sheen sweep across the bezel, delta badge spring pop, and endpoint pulse ring.
- Motion: Under prefers-reduced-motion: reduce, auto-loop pauses on the settled hero frame (t = 0.92) so every number and sparkline is immediately legible while still allowing manual scrubbing and on-demand Replay.
- Imagery: 100% pure Canvas2D procedural visual engineering — recessed cylindrical odometer drums with vertical specular shading, finely calibrated micro-ticks, anti-aliased Bezier sparkline ribbons, radial ambient blooms, and crisp Lucide vector UI icons; zero raster photos or external images.

## Pages & Sections
### [BRAND] — Elastic KPI Odometer Motion Studio (`index.html`)
1. **Compact Studio Top Bar** — Left side: minimalist geometric dial icon drawn in inline SVG alongside [BRAND] wordmark and a subtle monochrome badge reading '60FPS ATOMIC STUDIO'. Center-right: quick Web Audio SFX toggle ('Sound Off' / 'Sound On' with Volume2/VolumeX icon, initialized strictly on click), 'Code' drawer trigger button showing Code2 icon, 'PNG 2x' transparent capture button, and highlighted Phosphor Emerald 'Export WebM' primary action button showing recording progress percentage when capturing.
   Layout: Fixed 56px full-width header bar in #10171D with 1px bottom border #1E2B34, horizontal flex space-between, 16px horizontal padding on mobile and 24px on desktop. On 390px viewports, text labels on secondary icon buttons compact cleanly so zero buttons wrap or cause horizontal overflow.
   Motion: Crisp 120ms tactile press detent (scale 0.97) on action buttons and subtle emerald pulse dot while WebM encoding is active.
2. **Centered Atomic Cinema Stage** — One focal live-rendered HTML5 Canvas2D viewport showcasing the floating KPI odometer instrument card for [METRIC_LABEL], rolling mechanical digit drums targeting [METRIC_VALUE], animated [METRIC_DELTA] pill, luminous 8-point Bezier sparkline with Solar Amber apex beacon, subtle calibration tick rail, and [SUBTITLE] footer line. Above the stage sits a compact floating segmented aspect switcher offering four live frame modes: '16:9' (1280x720 logical), '9:16' (720x1280 logical), '1:1' (1000x1000 logical), and 'Transparent' (alpha channel enabled over a subtle architectural checkerboard backdrop).
   Layout: Centered inside the primary left studio workspace column (flex-1 min-w-0) with deep #070B0E backdrop and subtle radial grid dots. Canvas scales proportionally via CSS aspect-ratio and devicePixelRatio (clamped to 2) so 16:9, 9:16, and 1:1 fit comfortably without page scroll on 1440x900 desktop and cleanly inside 390px mobile width.
   Motion: Auto-plays immediately on load at 60fps from t = 0 to t = 1 on a smooth continuous loop (or holds at settled hero frame when prefers-reduced-motion is active). Clicking the canvas toggles Play/Pause; double-clicking triggers an immediate Replay from t = 0.
3. **Deterministic Timeline Scrubber Dock** — Anchored directly beneath the cinema stage: Play/Pause button, Replay from zero button, Loop toggle, custom scrubbable horizontal timeline track displaying normalized progress t in [0, 1] with subtle phase ticks ('Card', 'Reels', 'Sparkline', 'Lock'), live monospace frame readout (e.g. '108 / 180 · 60 FPS'), and elapsed time ('1.80s / 3.00s').
   Layout: Horizontal glass-rimmed dock bar (#10171D, 1px #1E2B34 border, 12px radius) matching the stage width with >= 44px touch target buttons on mobile and full pointer/touch scrubbing across the track.
   Motion: Smooth 60fps playhead fill in Phosphor Emerald with Solar Amber milestone pip highlights as playback crosses each choreography phase; scrubbing updates renderOdometerFrame instantaneously with zero lag.
4. **Live Parameter Inspector Sidebar** — Organized into four compact, immediately interactive groups with live two-way updates to the stage: (1) Quick Presets strip (4 curated KPI presets: default [METRIC_LABEL] / [METRIC_VALUE], 'Active Seats · 92,450', 'Latency Cut · -64.8ms', and 'Daily Events · 1.28B' — clicking applies values and replays from t = 0); (2) Metric Copy inputs for Headline ([METRIC_LABEL]), Target Value ([METRIC_VALUE]), Delta Pill ([METRIC_DELTA]), and Caption ([SUBTITLE]); (3) Visual Style controls with 4 palette swatches ('Emerald Telemetry', 'Cobalt Pulse', 'Infrared Surge', 'Ivory Horology'), custom primary & accent hex pickers, sparkline curve selector ('Breakout', 'Compound', 'Step Surge', 'Recovery'), and card glow intensity slider; (4) Motion Physics controls for Duration slider (1.6s–5.0s), Easing curve selector ('Elastic Spring', 'Mechanical Quint', 'Crisp Expo', 'Heavy Detent'), Overshoot intensity slider (0%–55%), and Reel Revolutions toggle (1x / 2x / 3x).
   Layout: Right-hand 348px scrollable inspector rail on desktop (>= 1024px) separated by a 1px #1E2B34 divider; collapses cleanly below the timeline dock as a full-width stacked control sheet on mobile/tablet (< 1024px) with zero horizontal overflow.
   Motion: Tactile active swatch rings and subtle mechanical Web Audio tick (when sound is enabled) upon switching presets, palettes, or easing curves.
5. **Multi-Engine Code Export Drawer** — Slide-over or modal code studio triggered from the top bar 'Code' button, featuring three switchable engine tabs: 'HTML + GSAP', 'Remotion TSX', and 'React Motion'. Each tab renders clean, complete, production-ready code dynamically interpolated with the user's current metric label, target value, delta, subtitle, chosen hex palette, duration, easing, and overshoot settings — using only local npm imports (import gsap from 'gsap', import { useCurrentFrame, spring } from 'remotion', import { motion } from 'motion/react') and strictly zero external CDN URLs. Includes a one-click 'Copy Snippet' button with checkmark feedback and a minimal footer link slot for [CREDIT].
   Layout: Right slide-over drawer (max-width 620px on desktop, full-screen sheet on 390px mobile) in #0B1116 with JetBrains Mono 13px code block, line numbers, horizontal scroll inside the code pre element only, and keyboard Escape dismissal.
   Motion: 220ms cubic-bezier(0.22, 1, 0.36, 1) slide-in drawer with backdrop blur dimming and instant 'Copied' badge transition.

## Assets
- font: Install @fontsource/space-grotesk, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono (OFL-1.1) and import them locally in src/main.tsx; zero external font CDN calls.
- icon: Use lucide-react (ISC license) for studio toolbar, transport controls, export actions, audio toggle, and code drawer icons; draw the minimalist [BRAND] dial emblem inline in SVG.
- image: All cinema stage artwork — machined KPI odometer card, recessed cylindrical digit drums, cylindrical shading gradients, cubic-Bezier sparkline, Solar Amber comet beacon, radial bloom, and checkerboard backdrop — is rendered procedurally in HTML5 Canvas2D with zero external raster assets.

## Don'ts
- Do not include any external CDN URLs (no cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, or fonts.googleapis.com) anywhere in index.html, CSS, TypeScript, or inside generated HTML+GSAP / Remotion TSX / React Motion code snippets.
- Do not use href="./" or bare directory links; use href="#" with preventDefault or real button elements for all studio actions.
- Do not mention VibeFather (except the optional [CREDIT] footer slot), never use the phrase 'Vibe Motion', and never name any third-party motion platform or competitor.
- Do not include real company names, stock tickers, commercial hardware bezels, OS window frames, or calendar dates and years anywhere in default metrics, presets, or UI chrome.
- Do not turn this into a multi-section marketing landing page; keep the entire experience an atomic, single-effect 60fps cinema stage and parameter studio.
- Do not fake WebM or PNG export: wire real offline 60fps WebM recording via canvas.captureStream(60) + MediaRecorder (recording one full deterministic t=0..1 pass with vp9/vp8 codec fallback) and real 2x transparent PNG capture via offscreen Canvas2D toBlob('image/png').
- Do not emit source maps in production (sourcemap: false) and do not exceed 20 MB in dist/.
- Do not trigger Web Audio before a user click gesture, and do not ignore prefers-reduced-motion.
- Do not allow horizontal overflow or clipped buttons at 390x844 mobile or 1440x900 desktop, and ensure zero console errors.

---
— Prompt by VibeFather · https://vibefather.ai/t/elastic-kpi-odometer-reveal-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
