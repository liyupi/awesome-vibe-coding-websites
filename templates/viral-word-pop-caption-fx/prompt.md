# Viral Word Pop Caption FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps kinetic karaoke caption studio for [BRAND] engineered for high-retention short-form video: active words pop with spring overshoot scale inside a vibrant highlight pill with bold stroke legibility, micro-burst ticks, and subtle beat pulse across 16:9, 9:16, and 1:1 framing, with live transcript editing, optional Web Audio beat-pop synthesis, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Short-form video creators, startup founders, growth marketers, and motion editors crafting punchy captions for Reels, Shorts, podcasts, and product promos.
- Goal: Deliver a razor-sharp, immediately readable kinetic word-pop caption block that shines on desktop and 390px mobile without overlap, lets users paste any script and customize colors/framing in seconds, exports local 60fps WebM and 2x PNG, and provides ready-to-drop Web, HyperFrames, and Remotion code.
- Tone: Tonal-expressive kinetic punch—high-contrast tactile playfulness, bold editorial impact, rhythmic energy, and effortless short-form legibility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL), @fontsource/plus-jakarta-sans (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ serves cleanly as static files with no source maps.
  - Import @fontsource/bricolage-grotesque (700, 800), @fontsource/plus-jakarta-sans (500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and re-render the canvas immediately after document.fonts.ready resolves.
  - Keep default transcript lines, caption style presets, color palettes, and code snippet generators in src/content.ts so variable swaps update everything cleanly.
  - Expose window.__vfRenderAt = (t: number) => void on mount to synchronously render the exact deterministic 60fps Canvas 2D frame at timestamp t (seconds).
  - Configure Tailwind font families: display ('Bricolage Grotesque', sans-serif), sans ('Plus Jakarta Sans', sans-serif), and mono ('JetBrains Mono', monospace).

## Variables
- [BRAND] — Creator or channel name (default: "Kinetix Audio"). Fictional studio or creator label shown subtly only in the code export metadata and document title.
- [TRANSCRIPT] — Pipe-separated caption phrases (default: "SHIP YOUR LAUNCH | FASTER THAN LIGHT | SIXTY FRAMES PURE | ZERO TIMELINE PAIN"). Phrases separated by | (2 to 4 punchy words per phrase) timed automatically to the kinetic karaoke loop.
- [HIGHLIGHT_COLOR] — Active word highlight pill hex (default: "#C8FF2E"). High-visibility vibrant accent fill for the active popping word pill.
- [SECONDARY_ACCENT] — Tonal aura secondary accent hex (default: "#FF3D7F"). Expressive coral-magenta tonal accent used for alternate emphasis words, beat pulse rings, and stage depth.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/viral-word-pop-caption-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Deep Plum Obsidian `#0F0B1A` — Primary tonal-expressive studio stage ground providing rich depth behind vibrant neon highlight pills.
- Electric Lime Pop `#C8FF2E` — Signature active-word highlight pill fill with razor-sharp contrast against deep ink lettering.
- Vivid Coral Punch `#FF3D7F` — Expressive secondary tonal aura glow, alternating emphasis pill accent, and kinetic spark ticks.
- Ultraviolet Cobalt `#5B6CFF` — Soft ambient tonal gradient depth orb and rhythmic audio-visualizer halo behind the active caption block.
- Crisp Pure White `#FFFFFF` — Primary inactive caption glyph fill with heavy dark exterior outline stroke for maximum retention legibility.
- Carbon Ink Stroke `#0A0812` — Heavy 8px outer glyph outline stroke, hard offset drop shadow, and high-contrast ink inside Electric Lime highlight pills.

### Typography
- Kinetic Caption Display: Bricolage Grotesque (OFL), weights 700/800
- Control UI Sans: Plus Jakarta Sans (OFL), weights 500/600/700
- Code & Timecode Mono: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-bleed 100vw x 100vh studio canvas; active caption block centered dynamically inside an 84% width safe zone with automatic multi-line wrapping, generous horizontal word gaps (0.34em) and line height (1.38em) so tilted highlight pills and outer strokes never touch or clip on 390x844 mobile; corner chrome pill pinned 16px from bottom-right.
- Radius: 18px-24px dynamic highlight pill corner radius scaled proportionally to glyph height; 9999px pill radius on the collapsed bottom-right chrome bar; 16px rounded corners on the popover drawer.
- Motion: Deterministic 5.6s seamless loop covering all words in [TRANSCRIPT] (evenly timed per word at customizable BPM from 90 to 165 BPM), exposed strictly via window.__vfRenderAt(t).
- Motion: At t=0.0s, the opening phrase ('SHIP YOUR LAUNCH') is immediately centered at high impact with 'SHIP' popped at peak spring overshoot (1.13x scale, -2.5deg playful tilt) inside its glowing [HIGHLIGHT_COLOR] pill and radiating 4 crisp geometric accent burst ticks.
- Motion: Elastic critically-underdamped spring curve (`1 + A * exp(-d*t) * cos(w*t)`) pops each active word as its beat arrives while the highlight pill smoothly morphs/slides to the active word's measured bounding box with zero layout jitter.
- Motion: Subtle radial beat-pulse ring and soft tonal aurora blobs breathe rhythmically on every word hit behind the caption stack.
- Motion: Respects prefers-reduced-motion by disabling tilt wobble and radial burst ticks while keeping crisp word highlighting, scrubbing, and export active.
- Imagery: 100% procedural Canvas 2D kinetic typography and tonal-expressive motion graphics: layered deep-plum gradient stage, soft drifting coral and cobalt radial aura clouds, rhythmic concentric beat-pulse wave ring, dynamic measured highlight pills with crisp ink borders, heavy multi-pass rounded stroke outlines, hard drop shadows, and crisp geometric spark bursts with zero external image URLs.

## Pages & Sections
### [BRAND] — Viral Word Pop Caption FX (`index.html`)
1. **Pure Full-Viewport Kinetic Caption Stage** — A singular edge-to-edge 100vw x 100vh HTML5 Canvas 2D studio stage with zero permanent headers, sidebars, marketing paragraphs, or footers. Renders the editable [TRANSCRIPT] phrases one punchy chunk at a time ('SHIP YOUR LAUNCH', 'FASTER THAN LIGHT', 'SIXTY FRAMES PURE', 'ZERO TIMELINE PAIN') in heavy uppercase Bricolage Grotesque 800. Inactive words render in crisp Pure White #FFFFFF with a thick Carbon Ink #0A0812 rounded exterior stroke (`lineJoin = 'round'`) and tactile offset shadow; the active spoken word pops dynamically with elastic spring scale inside a vibrant tilted [HIGHLIGHT_COLOR] rounded pill (alternating emphasis phrases can accent with [SECONDARY_ACCENT]), crisp ink lettering, and radial micro-spark ticks. Behind the captions, a refined tonal-expressive backdrop blends deep plum obsidian #0F0B1A with soft drifting coral and cobalt radial light pools plus a subtle concentric beat-pulse waveform ring that expands softly on every word pop. Users can toggle backdrop modes inside the drawer: Tonal Studio (default), Transparent Alpha Grid (exports true alpha PNG and clean overlay), Chroma Key Green (#00FF00), and Warm Light Paper (#F7F3EA).
   Layout: Fixed 100vw x 100vh container (`overflow-hidden select-none`) housing one high-DPI `<canvas>`. Supports aspect framing modes (Full Viewport, 9:16 Vertical Reel, 16:9 Widescreen, 1:1 Square) centered with crisp subtle guide frame when constrained. Uses real-time `ctx.measureText()` greedy line-wrapping inside 82% of the active frame width (and max 2-3 lines per chunk) with dynamically scaled font size so 1440x900 desktop looks theatrical and 390x844 mobile stays large, bold, centered, and 100% overlap-free.
   Motion: Locked 60fps playback driven by `window.__vfRenderAt(t)`. Opens at t=0.0s with Word 1 already popped at its iconic visual peak so thumbnails and initial load look immediately punchy. Each word transition fires an elastic spring scale pop, subtle alternating pill tilt (-2.6deg / +2.2deg), crisp 180ms spark-tick burst, and gentle beat-pulse ring expansion.
2. **Procedural Web Audio Tactile Pop Synth** — Zero-asset Web Audio API rhythmic micro-sound synthesizer producing crisp, satisfying muted marimba/woodblock pop ticks on every word transition and a subtly deeper accent thump on phrase changes. Strictly muted on initial load until the user enables sound via the floating corner pill.
   Layout: Background audio engine wired to the active word index boundary, toggled via the compact audio icon button in the corner chrome.
   Motion: Synthesizes a short 45ms pitch-swept sine + filtered transient click (520Hz -> 240Hz) on regular words and a punchy harmonic dual-tone pop on phrase downbeats.
3. **Floating Bottom-Right Stage Chrome & Live Transcript Editor** — Minimal dark-glass floating pill pinned 16px from the bottom-right corner carrying `data-vf-stage-chrome`. Collapsed pill houses: Play/Pause button, compact interactive timeline scrub slider with time readout, Audio Mute/Unmute toggle, Customize button, Export button, and Code button. Opening Customize reveals a tidy popover panel inside the `data-vf-stage-chrome` wrapper with: live multi-phrase Transcript textarea (phrases separated by `|` or new lines, updating the canvas instantly!), Caption Style presets (Electric Pill, Coral Bounce, Outline Slam, Editorial Minimal), Backdrop presets (Tonal Studio, Chroma Green, Transparent Alpha, Warm Light), Aspect Ratio switcher (Full, 9:16, 16:9, 1:1), BPM / Speed slider (90-165 BPM), Stroke Thickness slider, and Color Pickers for Highlight Pill and Secondary Accent.
   Layout: Fixed bottom-4 right-4 z-50 wrapper tagged `data-vf-stage-chrome`. Single-row pill constrained to `max-w-[calc(100vw-32px)]` with upward-opening scrollable popover (`w-[344px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto`) designed cleanly for both desktop and 390x844 mobile.
   Motion: Snappy 160ms spring-out reveal when toggling the Customize, Export, or Code drawer.
4. **Offline 60fps WebM / 2x PNG Export & Multi-Target Code Panel** — Inside the `data-vf-stage-chrome` popover: Export tab provides 'Export 60fps WebM' (renders one complete deterministic loop at 60fps on an offscreen canvas sized to the chosen aspect ratio via `canvas.captureStream(60)` + `MediaRecorder` with automatic VP9/VP8/WebM fallback and live encoding percentage bar) and 'Snapshot 2x PNG' (downloads a 2x resolution PNG—preserving true alpha transparency when Transparent Alpha backdrop is active!). Code tab provides copyable standalone Web (Canvas/React), HyperFrames (HTML + `renderAt(t)`), and Remotion (`useCurrentFrame()` + `spring()` TSX component) tabs populated live with the user's edited transcript, BPM, colors, and caption style.
   Layout: Clean tabbed popover interface with monospace code box, one-click Copy button with copied confirmation state, and live export progress indicator.
   Motion: Smooth progress readout from 0% to 100% during local offline WebM capture.

## Assets
- font: Self-hosted via @fontsource/bricolage-grotesque (OFL), @fontsource/plus-jakarta-sans (OFL), and @fontsource/jetbrains-mono (OFL) imported in src/main.tsx.
- icon: Compact control icons in the [data-vf-stage-chrome] floating pill and drawers imported from lucide-react (ISC).
- image: All tonal-expressive backdrops, beat-pulse rings, spark burst geometry, and high-DPI stroked kinetic captions are 100% procedurally rendered in HTML5 Canvas 2D with zero external image URLs.

## Don'ts
- Do not add permanent top headers, sidebars, landing page hero copy, or footers around the 100vw x 100vh caption stage.
- Do not omit the data-vf-stage-chrome attribute on the bottom-right floating pill and its collapsible drawers.
- Do not open t=0 on an empty canvas or before the first word appears; window.__vfRenderAt(0) must display the opening phrase with the active word popped inside its vibrant highlight pill immediately.
- Do not allow words, strokes, or tilted highlight pills to overlap each other or clip outside the viewport on 390x844 mobile screens.
- Do not start Web Audio automatically before a user gesture; keep sound muted by default with an accessible toggle.
- Do not load external Google Fonts links, CDNs, external images, stock video loops, or audio files.
- Do not mention real creator names, social media platform logos, competitor names, or calendar years/dates anywhere in the canvas or code tabs.
- Do not emit source maps in production (sourcemap: false), always set base: './' in vite.config.ts, and guarantee zero console errors at 1440x900 and 390x844.

---
— Prompt by VibeFather · https://vibefather.ai/t/viral-word-pop-caption-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
