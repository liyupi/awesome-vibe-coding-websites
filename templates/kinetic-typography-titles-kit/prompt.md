# Kinetic Typography Titles Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an interactive **16-Block Deterministic Kinetic Typography Motion Studio** for '[STUDIO_NAME]' previewing '[HEADLINE_TEXT]' with kicker '[KICKER_TEXT]'. Studio layout features a crisp left block library (`16` kinetic openers grouped into `Mask Reveals / Swiss Grids / Editorial Serifs / Tech Decodes`), a centerpiece **60fps Deterministic Canvas Stage** (`16:9` / `9:16` / `1:1` aspect switcher + `Dark / Light / Transparent Alpha Checker` backdrop switcher + frame-accurate scrubbable timeline bar `0.00s – 3.50s` with Play/Pause/Loop & Frame Counter `000–210`), and a right inspector panel for live Headline/Kicker editing, Accent Color presets, Speed/Easing tuning, **Export 60fps WebM Video** (`MediaRecorder` on canvas), **Export 2x PNG Frame**, and a **3-Tab Code Exporter (`HTML + GSAP / HyperFrames` · `Remotion TSX` · `AI Motion Prompt`)**. Every single one of the 16 title blocks renders cleanly via a pure deterministic `renderTitleAt(ctx, width, height, progress, params)` function (zero `Date.now()`, zero unseeded random): Split-Line Curtain Rise, Editorial Serif Tracking Bloom, Swiss Crosshair Wipe, Monospace Glyph Scramble Decode, Staggered Word Stamp, Elastic Ribbon Stretch, Kinetic Mask Box Slide, Dual-Axis Mirror Flip, Film-Frame Counter Opener, Horizontal Ticker Lockup, Perspective Tilt Slam, Ink-Reveal Brush Mask, Brutalist Block Stamp, Minimal Hairline Underline, Chromatic Offset Flash, and Chapter Numeral Split.

- Audience: Video creators, motion designers, SaaS marketers, and AI video builders using HyperFrames or Remotion.
- Goal: Let anyone preview, customize, export 60fps video, or copy deterministic GSAP/Remotion code for 16 kinetic title openers.
- Tone: Broadcast motion-design workstation: obsidian monitor chrome, razor-sharp display typography, frame-accurate timecode.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL), @fontsource/space-grotesk (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/motion/ (easings.ts cubic-bezier/spring math, seededRng.ts deterministic PRNG, titleBlocks.ts 16 pure renderAt(ctx, w, h, t, params) renderers, codeGenerators.ts dynamic HTML+GSAP / Remotion TSX / AI Prompt generators), src/export/ (videoRecorder.ts 60fps Canvas MediaRecorder WebM & 2x PNG snapshot), and src/components/ (BlockSidebar.tsx, StageCanvas.tsx, TimelineBar.tsx, InspectorPanel.tsx).
  - Initialize playhead at progress=0.58 (mid-reveal sweet spot) and play smoothly so initial screenshot displays bold, sharp typography immediately.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [STUDIO_NAME] — Motion studio name (default: "TypeMotion"). Studio wordmark
- [HEADLINE_TEXT] — Default hero title (default: "SHIP WITHOUT LIMITS"). Main kinetic title rendered on canvas
- [KICKER_TEXT] — Default kicker line (default: "SERIES 04 · MOTION SPEC"). Small uppercase eyebrow text
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-typography-titles-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Monitor Obsidian `#080B11` — Workstation frame and dark stage backdrop
- Rack Panel `#111622` — Sidebar and inspector panel surfaces
- Studio Chalk `#F8FAFC` — Primary kinetic display letters
- Timecode Mint `#34D399` — Active playhead scrubber and primary export CTA
- Signal Amber `#F59E0B` — Accent highlights and kinetic rules

### Typography
- Display: Syne (OFL), weights 700/800
- Body: Space Grotesk (OFL), weights 400/500/600
- Mono: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Compact 3-pane NLE workstation: 260px left preset rail, fluid centered stage, 300px right inspector.
- Radius: 14px monitor canvas, 10px preset tiles and inspector inputs.
- Motion: Pure deterministic 60fps Canvas `renderAt(t)` frame rendering with zero drift
- Motion: Instant scrubbing across 0–210 frames
- Imagery: Pure procedural vector typography and crisp editorial framing on HTML5 Canvas; zero external images.

## Pages & Sections
### Kinetic Typography Titles Kit (`index.html`)
1. **16-Preset Kinetic Title Library** — Filterable left sidebar listing all 16 kinetic title animations with animated mini thumbnails and category pills.
   Layout: 260px scrollable left rail
2. **60fps Deterministic Stage & Timeline Scrubber** — Centered 16:9/9:16/Alpha preview monitor with play/pause, frame-accurate playhead, and timecode readout.
   Layout: Fluid centered monitor + bottom scrubber
3. **Live Editor, WebM Export & GSAP/Remotion Code Panel** — Live headline/kicker/color controls, Export WebM & PNG buttons, and 3-tab deterministic code exporter.
   Layout: 300px right studio inspector

## Assets
- font: Self-hosted @fontsource OFL typefaces bundled locally via Vite.
- icon: Crisp lucide-react ISC vector icons plus pure procedural Canvas/WebGL/SVG motion rendering.

## Don'ts
- Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Never use real trademarked company/product names or calendar years.
- Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Never write CDN script tags in the code exporter; always use clean ES module imports.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-typography-titles-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
