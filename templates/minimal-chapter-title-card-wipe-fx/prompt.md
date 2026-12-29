# Minimal Chapter Title Card Wipe FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps Swiss International Typographic Style chapter title card & geometric curtain wipe motion studio occupying 85%+ of the viewport, featuring razor-sharp dual-blade curtain sweeps, an architectural 12-column hairline coordinate grid with corner registration marks, an oversized neo-grotesque chapter numeral, vermilion hairline rule, tight-tracked display headline and subtitle, synthesized minimalist Web Audio percussion, Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Video essayists, motion designers, documentary editors, architectural studios, and product storytellers building crisp editorial chapter dividers.
- Goal: Deliver an unmistakably authentic, full-viewport 60fps Swiss editorial chapter wipe motion studio that looks razor-sharp from t=0.8s–1.5s onward, works cleanly on both 1440x900 desktop and 390x844 mobile, exports genuine 60fps WebM and 2x PNG locally with zero external dependencies, and outputs live Web, HyperFrames, and Remotion code.
- Tone: Disciplined Zurich modernist precision: razor-sharp hairline grids, stark ink contrast, signal-vermilion geometric punctuation, crisp percussive timing, and zero decorative noise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/archivo (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static asset paths resolve cleanly and zero source maps ship.
  - Import @fontsource/archivo (weights 600, 700, 800), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 500, 600) locally in src/main.tsx and await document.fonts.ready before initial canvas draw so Swiss typography renders crisply on frame one.
  - Centralize default brand series mark, chapter index, headline, subtitle, wipe style presets, Swiss accent swatches, and backdrop themes in a single src/content.ts file.
  - Build a deterministic HTML5 Canvas 2D renderer in src/engine/renderChapterWipeFx.ts exposing renderAt(ctx, width, height, tSeconds, config) so live 60fps playback, manual timeline scrubbing, 2x PNG snapshots, and 60fps WebM export are 100% frame-identical with zero Math.random() calls.
  - Synthesize minimalist Swiss percussion (dry filtered-noise curtain whoosh, crisp short pitched woodblock rim-click on chapter lock, and subtle drafting-tick transient on rule arrival) purely via Web Audio API in src/engine/sound.ts, unlocked strictly on user gesture.
  - Implement live parameter-synced code generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Series or studio label (default: "HELVETIA MONOGRAPH"). Fictional editorial publication, design series, or studio header printed in tracked monospace at the top grid margin.
- [CHAPTER_INDEX] — Chapter number (default: "02"). Two-digit chapter numeral displayed at oversized Swiss poster scale in the left structural column.
- [CHAPTER_TITLE] — Chapter headline (default: "STRUCTURAL CLARITY"). Short bold uppercase or tight-tracked grotesque section title (2–4 words work best across 16:9, 1:1, and 9:16).
- [SUBTITLE] — Editorial subtitle (default: "SYSTEMS, PROPORTION & SPATIAL RHYTHM"). Concise tracked descriptor beneath the hairline accent rule (no calendar dates or years).
- [ACCENT_COLOR] — Swiss signal accent hex (default: "#E5321C"). Primary geometric accent color used for the trailing wipe blade, hairline divider rule, and index registration marker.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/minimal-chapter-title-card-wipe-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Swiss Alabaster Paper `#F4F3EF` — Default warm-cool archival studio canvas surface and clean poster field
- Stark Carbon Ink `#0E0F11` — Oversized chapter numeral, primary tight-tracked headline, leading geometric wipe blade, and dark Carbon Monolith backdrop preset
- International Signal Vermilion `#E5321C` — Trailing razor-sharp geometric wipe strip, central horizontal hairline rule, chapter index square registration dot, and active progress tick
- Architectural Hairline Gray `#D6D4CE` — Subtle 12-column Swiss grid guide lines, outer frame border, and millimeter ruler edge marks on light backdrop
- Drafting Slate Ink `#52555B` — Tracked [BRAND] series kicker, [SUBTITLE] descriptor, grid coordinate labels ('COL 01'–'COL 12'), and secondary registration crosshairs
- Carbon Grid Graphite `#24262B` — Subtle architectural grid rules and control drawer dividers in Carbon Monolith dark theme
- Porcelain High Ink `#F7F6F2` — Inverted primary display typography and crisp icons on Carbon Monolith dark backdrop and floating dark pill

### Typography
- Swiss Oversized Index & Tight-Tracked Headline: Archivo (OFL), weights 600/700/800
- Clean Subtitle & Studio Controls: Inter (OFL), weights 400/500/600
- Grid Coordinates, Series Kicker & Timecode Mono: JetBrains Mono (OFL), weights 500/600

### Layout & motion
- Spacing: Full-viewport 100vw x 100dvh locked zero-scroll studio stage. The Swiss chapter title card canvas occupies 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 20px desktop safe padding and >= 12px mobile safe padding, ensuring zero clipped numerals, registration crosshairs, or text at 1440x900 or 390x844.
- Radius: 0px razor-sharp Swiss poster card, geometric curtain blades, and structural grid frame; 9999px compact bottom-right floating control pill; 12px collapsible Studio drawer; 6px color swatches and inputs.
- Motion: Deterministic 60fps renderAt(t) timeline looping cleanly over 6.0 seconds; initial load starts at t = 0.90s advancing live at 60fps so the razor-sharp vermilion blade exit, oversized '02' chapter numeral, architectural grid, hairline rule, and bold headline are already crisp and legible between t = 0.8s and 1.5s (holds statically at t = 2.40s when prefers-reduced-motion is enabled).
- Motion: Dual-blade geometric curtain wipe (0.00s to 0.72s): a stark Carbon Ink primary curtain followed closely by a vibrant [ACCENT_COLOR] trailing razor band sweeps swiftly across the frame with exponential quartic deceleration (Horizontal Blade left-to-right default, switchable to Vertical Shutter top-to-bottom or Split Curtain center-out), uncovering the 12-column hairline grid and corner registration crosshairs.
- Motion: Typographic baseline rise & hairline lock (0.28s to 1.15s): oversized chapter index ('02') glides upward from a clipped architectural baseline mask with subtle micro-settle; a precision 2px [ACCENT_COLOR] hairline rule shoots cleanly across the focal row while [BRAND], tight-tracked [CHAPTER_TITLE], and [SUBTITLE] reveal in crisp masked increments.
- Motion: Precision editorial hold & telemetry cadence (1.15s to 4.85s): crisp readable hold with calibrated micro-motion—a thin bottom hairline progress bar tracks chapter dwell time, corner registration crosshairs settle with crisp contrast, and a tiny coordinate marker ('SEC / 02') ticks cleanly along the upper grid rail.
- Motion: Clean reverse curtain reset (4.85s to 6.00s): a crisp trailing [ACCENT_COLOR] + Carbon Ink geometric curtain sweeps back across the composition to wipe the typography cleanly into the seamless loop boundary.
- Imagery: 100% deterministic procedural Swiss graphic composition rendered in high-DPI HTML5 Canvas 2D: twelve-column hairline grid, four corner registration crosshairs, millimeter edge tick ruler, dual-blade solid geometric curtain wipe geometry, masked kinetic typography layers, signal-accent index square, and subtle archival grain toggle. Zero external images.

## Pages & Sections
### [BRAND] — Minimal Chapter Title Card Wipe FX (`index.html`)
1. **Full-Viewport Swiss Chapter Wipe Canvas Stage** — Fills 100vw x 100dvh with crisp Swiss Alabaster Paper (#F4F3EF, switchable to Carbon Monolith #0E0F11 or subtle checkerboard preview for Transparent Alpha mode; exported WebM and 2x PNG honor genuine alpha transparency with the Swiss card geometry intact). Occupying 85%+ of the viewport at full devicePixelRatio is the crisp HTML5 Canvas composition rendering: (1) A calibrated 12-column architectural hairline grid with subtle column indices ('01'–'12'), perimeter precision frame, four corner registration crosshairs, and bottom millimeter tick scale. (2) Top grid header rail showing tracked monospace [BRAND] ('HELVETIA MONOGRAPH') on the left and chapter metadata label ('CHAPTER // 02') with an [ACCENT_COLOR] square registration pip on the right. (3) Asymmetric Swiss focal layout: oversized Archivo 800 chapter numeral [CHAPTER_INDEX] ('02') anchored boldly on the left third, separated by a razor-sharp vertical structural hairline and intersected by a vibrant horizontal [ACCENT_COLOR] (#E5321C) rule that drives the eye straight into the tight-tracked uppercase [CHAPTER_TITLE] ('STRUCTURAL CLARITY') and crisp [SUBTITLE] ('SYSTEMS, PROPORTION & SPATIAL RHYTHM'). (4) Dual-layer obsidian + signal-vermilion geometric curtain wipe slicing cleanly across the composition on entry (0.00s–0.72s) and exit (4.85s–6.00s), dynamically adapting its layout spacing cleanly for 16:9 widescreen, 1:1 square, and 9:16 vertical short-form ratios. Initial load begins at t = 0.90s advancing live at 60fps so the hero Swiss chapter layout and geometric accent wipe are unmistakably crisp immediately at t = 0.8s–1.5s. Clicking anywhere on the stage toggles Play/Pause.
   Layout: Fixed full-viewport centered studio stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-5`). Canvas container maintains exact chosen aspect ratio (16:9 default, 1:1, or 9:16) filling 85%+ of viewport cleanly on both 1440x900 desktop and 390x844 mobile with zero overflow or clipped text.
   Motion: 60fps requestAnimationFrame loop advancing t = (t + dt * speed) % 6.0; when unmuted after a user gesture, triggers synthesized Web Audio API dry geometric air-blade whoosh at t = 0.05s and t = 4.90s, crisp minimalist percussive rim-click at t = 0.48s when '02' locks, and fine drafting-tick snap at t = 0.92s when the vermilion rule hits its terminal crosshair.
2. **Corner Floating Control Pill & Collapsible Studio Drawer** — Wrapped in a single bottom-right container carrying the mandatory `data-vf-stage-chrome` attribute so thumbnail/video captures hide UI chrome cleanly while keeping the live demo 100% interactive. Collapsed pill sits cleanly at bottom-right in stark Carbon Ink (#0E0F11) with hairline border and displays: Play/Pause toggle, interactive timeline scrubber with live monospace timecode (`00.9s / 06.0s`), Web Audio mute/unmute toggle, Transparent/Solid backdrop quick cycle button, and 'Controls' drawer toggle. Expanded Studio drawer opens upward from bottom-right (max-height capped with smooth internal scroll on 390px mobile) with three clean tabs: (1) Customize — live inputs for Chapter Number ([CHAPTER_INDEX]), Headline ([CHAPTER_TITLE]), Subtitle ([SUBTITLE]), Series Brand ([BRAND]), Wipe Choreography selector (Horizontal Blade / Vertical Shutter / Split Curtain), Signal Accent color picker + 4 Swiss swatches (#E5321C Signal Vermilion, #1D4ED8 Zurich Cobalt, #D97706 Bauhaus Ochre, #059669 Alpine Emerald), Backdrop Preset (Swiss Alabaster / Carbon Monolith / Transparent Alpha), Grid Overlay toggle, Aspect Ratio (16:9 / 1:1 / 9:16), Speed (0.75x / 1x / 1.25x), and Reset defaults. (2) Export — 'Export 60fps WebM' (deterministic full 6.0s loop recording via canvas.captureStream(60) + MediaRecorder with live percentage progress bar and true alpha support in Transparent mode, watermark-free) and 'Export 2x PNG' (instant 2x high-DPI frame download preserving alpha). (3) Code — parameter-synced Web (Canvas/JS), HyperFrames, and Remotion (TSX) code snippets with one-click Copy confirmation. Subtle [CREDIT] link ('Template by VibeFather' -> https://vibefather.ai) appears exclusively in the footer of the expanded Controls drawer.
   Layout: Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 left-3 right-3 sm:left-auto z-30` on 390x844 mobile with compact spacing, 40px+ touch targets, and zero viewport clipping.
   Motion: 200ms cubic-bezier(0.22, 1, 0.36, 1) drawer open/close transition; crisp 0.96 tactile press scale on pill buttons.

## Assets
- font: Self-hosted via @fontsource/archivo, @fontsource/inter, and @fontsource/jetbrains-mono (OFL).
- icon: Minimalist UI icons for Play/Pause, audio, backdrop, export, and drawer tabs imported from lucide-react (ISC).
- image: All Swiss architectural grids, registration crosshairs, millimeter ticks, dual-blade geometric curtains, and masked kinetic typography are rendered purely in code via high-DPI HTML5 Canvas 2D with zero external images.

## Don'ts
- Do not include any backend, external API requests, CDN fonts, CDN scripts, or external image/audio files.
- Do not reference or imitate any real publishing house, film studio, broadcast network, or commercial video editing software names.
- Do not display any calendar dates, years, or dated issue stamps anywhere on the title card or studio UI.
- Do not use non-deterministic Math.random() inside renderAt(t); every wipe position, typography mask, and grid element must be a pure function of t so scrubbing, 2x PNG export, and 60fps WebM capture match frame for frame.
- Do not surround the studio stage with permanent sidebars, marketing navbars, explanatory paragraphs, or page footers.
- Do not omit the `data-vf-stage-chrome` attribute on the bottom-right floating control pill and drawer wrapper.
- Do not display the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Controls drawer footer.
- Do not leave the canvas blank or obscured by a curtain at t = 0.8s–1.5s; ensure the chapter numeral, hairline rule, and title card are already crisp and legible during that window.
- Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Do not allow horizontal overflow, clipped typography, or unscrollable clipped drawers on 390x844 mobile or 1440x900 desktop.
- Do not start Web Audio before an explicit user interaction; keep audio muted by default with an obvious unmute toggle.

---
— Prompt by VibeFather · https://vibefather.ai/t/minimal-chapter-title-card-wipe-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
