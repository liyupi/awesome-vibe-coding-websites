# Motion Graphics Timeline Editor

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A precision dark-room Browser Motion Graphics Compositor & Keyframe Timeline Editor for [BRAND] (default composition '[CLIP_TITLE]', '[FPS_BADGE]', '[ASPECT]'). Styled in matte obsidian charcoal, hairline slate panels, electric coral playhead/keyframe diamonds, and signal mint transport highlights, it features: (1) Top Composition Bar (Brand, 4 Pre-Built Motion Templates switcher, Aspect Ratio 16:9 / 9:16 / 1:1, Undo/Redo, Export 2x PNG Frame & Export WebM Clip), (2) Central 60fps HTML5 Canvas 2D Stage framed with crisp safe-area guides and opening paused/posed on an iconic hero timestamp (t = 2.10s of 6.00s) so frame 1 is visually rich and dynamic—clicking Play or pressing Space animates the full 6-second multi-layer composition smoothly, (3) Right Layer & Motion Inspector (edit selected clip text, subcopy, metric value, position X/Y, scale, rotation, opacity, color theme, entry/exit motion style — Slide Spring / Kinetic Mask / Pop Scale / Blur Rise — and easing curve visualizer), and (4) Full-Width Bottom Pro Multi-Track Keyframe Timeline with scrubbable SMPTE timecode ruler (`00:00:00`–`00:06:00`), coral playhead scrubber, track mute/hide eyes, draggable/trimmable colored layer bars, keyframe diamond markers, zoom slider, and loop/speed (0.5x/1x/2x) transport controls, plus localStorage persistence and true offline `.webm` MediaRecorder render + 2x `.png` still export.

- Audience: Indie founders, product marketers, motion designers, developer-relations teams, and social content creators.
- Goal: Deliver a genuinely tactile, Awwwards-grade browser motion editor that exports crisp product teaser clips and 2x launch posters offline with zero learning curve.
- Tone: Cinema color-suite restraint, crisp playhead precision, bold kinetic typography clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Bundle @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Build a deterministic frame-pure Canvas2D motion compositor engine (src/engine/compositor.ts) where renderFrame(ctx, project, timeSec, width, height) renders crisp vector motion graphics (animated architectural grid/aurora-mesh backdrop, kinetic clipped headline reveal, sleek floating UI metric/code card with animated live counter, orbiting badge pills, progress ribbon, subtle film grain) with real mathematical spring, easeOutExpo, easeInOutCubic, and bounce interpolation.
  - Ensure the default initial playhead time sits at t = 2.10s (NOT 0.00s blank intro!) so frame 1 desktop & mobile screenshots immediately show the fully formed, high-impact motion composition in action.
  - Build a tactile direct-manipulation Multi-Track Timeline (src/components/Timeline.tsx) with clickable/draggable playhead on the timecode ruler, draggable clip start/end trimming, clip horizontal repositioning, keyframe diamond indicators, track visibility/lock toggles, and keyboard transport (Space play/pause, Left/Right 1-frame nudge, Home reset).
  - Author 4 distinct, complete 6-second motion templates in src/content.ts: (1) SaaS Launch Teaser (Obsidian & Cobalt/Mint), (2) Metric Milestone Reveal (Warm Cream & Vermilion Swiss), (3) Feature Changelog Spotlight (Deep Forest & Amber), (4) Bold Kinetic Quote Reel (Charcoal & Gold).
  - Implement true offline exports: (1) 2x High-DPI `.png` frame capture directly from the offscreen compositor canvas, (2) Real browser `canvas.captureStream(60)` + `MediaRecorder` `.webm` clip recorder with live progress overlay (gracefully falling back to PNG sequence/still notice if browser codec unavailable), and (3) JSON project import/export + localStorage.
  - Respect prefers-reduced-motion (default paused at iconic t=2.10s hero frame) and guarantee zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Motion studio brand name (default: "Kinetix"). Invented browser motion editor name
- [CLIP_TITLE] — Default composition name (default: "SaaS Launch Teaser"). Initial active motion template title
- [FPS_BADGE] — Engine readout pill (default: "60 FPS · CANVAS 2D"). Technical engine indicator in header
- [ASPECT] — Default aspect label (default: "16:9 Launch"). Active frame ratio label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/motion-graphics-timeline-editor in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/motion-graphics-timeline-editor?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/motion-graphics-timeline-editor · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
