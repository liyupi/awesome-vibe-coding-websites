# Kinetic Glass Speaker Tag Intro FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 100vw x 100vh frosted-daylight studio motion block showcasing a refractive optical-glass speaker lower-third and chapter intro tag for [BRAND], featuring real offscreen-blur glass diffusion, diagonal specular rim sweep, critically-damped spring choreography at deterministic 60fps via window.__vfRenderAt(t), switchable studio/chroma/alpha backdrops, offline 60fps WebM and transparent 2x PNG export, optional crystalline Web Audio, and Web/HyperFrames/Remotion code tabs.

- Audience: YouTube creators, tech podcasters, conference producers, and SaaS founders adding polished speaker lower-thirds and chapter cards to video edits.
- Goal: Deliver an ultra-crisp, tactile optical-glass broadcast graphic that opens in its settled high-recognition state at t=0 on both 1440x900 desktop and 390x844 mobile and exports clean video/alpha stills offline.
- Tone: Luminous, precision-milled optical daylight minimalism with refined broadcast typography and physical spring poise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts for relative static hosting.
  - Import @fontsource/plus-jakarta-sans/600.css, @fontsource/plus-jakarta-sans/700.css, @fontsource/plus-jakarta-sans/800.css, @fontsource/inter/400.css, @fontsource/inter/500.css, @fontsource/inter/600.css, @fontsource/jetbrains-mono/500.css, and @fontsource/jetbrains-mono/600.css in src/main.tsx and await document.fonts.ready before painting.
  - Centralize editable defaults ([BRAND], [SPEAKER_NAME], [SPEAKER_ROLE], [CHAPTER_TAG], [ACCENT_COLOR]) and backdrop presets in src/content.ts.
  - Implement the deterministic optical-glass refraction renderer (using an offscreen backdrop canvas + Canvas 2D Gaussian blur sampling clipped to the spring-animated rounded glass card path so refraction works natively in PNG/WebM exports) in src/engine/glassTagEngine.ts, exposing renderAt(ctx, width, height, tSeconds, config) and window.__vfRenderAt(t).
  - Implement optional Web Audio API synthesis (soft crystalline harmonic glass chime on spring reveal and gentle tactile tick on collapse) in src/engine/audioEngine.ts, strictly muted until user gesture.

## Variables
- [BRAND] — Channel or Studio Name (default: "HELIO STUDIO"). Concise uppercase broadcast label anchored at the right divider of the glass speaker tag.
- [SPEAKER_NAME] — Presenter Full Name (default: "Nadia Linwood"). Fictional speaker or host name rendered in bold display weight; also auto-generates the monogram prism initials.
- [SPEAKER_ROLE] — Role or Title Subtitle (default: "Principal Optics Architect"). Clean presenter title displayed beneath the speaker name.
- [CHAPTER_TAG] — Chapter or Segment Eyebrow (default: "PART 02 · SPATIAL RENDERING"). Compact technical chapter badge accompanied by animated micro audio-level bars (no calendar dates).
- [ACCENT_COLOR] — Optical Accent Hex (default: "#2563EB"). Primary refractive edge tint, accent spine, and live chapter beacon color.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-glass-speaker-tag-intro-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Daylight Alabaster Studio `#EDF2F8` — Default frosted-daylight canvas base with luminous architectural light wash
- Glacial Caustic Mist `#CFE0F7` — Soft drifting optical caustic ribbons refracted smoothly behind the glass lens
- Refractive Glass Frost `#FFFFFF` — Translucent multi-layer frosted glass surface fill (64% alpha) and crisp specular top bevel
- Precision Cobalt Accent `#2563EB` — Leading spring spine, monogram prism highlight, chapter live bars, and specular rim tint
- Specular Cyan Glint `#38BDF8` — Iridescent prismatic edge reflection along diagonal light sweeps
- Broadcast Ink Slate `#0D1321` — WCAG AAA high-contrast speaker name typography and crisp hairline icons
- Muted Graphite Role `#475569` — Secondary presenter role subtitle and studio divider metadata

### Typography
- Speaker Name Display: Plus Jakarta Sans (OFL), weights 600/700/800
- Role Subtitle & UI Controls: Inter (OFL), weights 400/500/600
- Chapter Pill & Timecode: JetBrains Mono (OFL), weights 500/600

### Layout & motion
- Spacing: Full-bleed 100vw x 100vh pure stage; optical glass speaker tag sized at realistic broadcast proportions (640px x 124px on 1440x900 desktop, fluid calc(100vw - 32px) compact stack on 390x844 mobile) with 22px internal horizontal padding; floating bottom-right pill inset 16px.
- Radius: 24px optical lens radius on the main speaker glass slab, 14px radius on the left monogram prism block, 9999px pill radius on the chapter tag and bottom-right stage chrome capsule.
- Motion: Deterministic 5.0-second seamless broadcast cycle anchored at full high-recognition settled state right at t=0.00s so thumbnails and first paint look immediately iconic.
- Motion: Phase 1 (0.00s–2.20s): Hero Settled Dwell — glass card rests poised with +/-2.5px gentle vertical buoyancy, diagonal prismatic specular light beam sweeps cleanly across the glass surface from left to right (0.4s–1.6s), and 4 mini audio-level equalizer bars pulse smoothly inside the chapter badge.
- Motion: Phase 2 (2.20s–2.95s): Staggered Wipe Exit — role and name text mask neatly inward with 40ms stagger, glass capsule contracts fluidly along X into the vertical cobalt accent spine, then glides gracefully downward-out.
- Motion: Phase 3 (2.95s–3.28s): Clean Daylight Caustic Breath — 330ms visual punctuation showing only the drifting frosted studio caustics.
- Motion: Phase 4 (3.28s–5.00s): Critically-Damped Spring Entrance & Settle — accent spine pops upward with tactile physical overshoot (damping ratio 0.72, frequency 14 rad/s), expands horizontally into the refractive glass slab with an edge refraction flare, and reveals the monogram prism, chapter pill, speaker name, role subtitle, and brand lockup cleanly back into exact t=0.00s state.
- Imagery: 100% procedural HTML5 Canvas 2D optical graphics: animated daylight light caustics, subtle architectural studio grid, genuine offscreen-blurred refractive glass panel with layered prismatic bevel strokes, soft multi-stop drop shadows, and a geometric monogram prism — zero external photos or raster assets.

## Pages & Sections
### [BRAND] — Kinetic Glass Speaker Tag Intro FX (`index.html`)
1. **Pure Full-Viewport Frosted Daylight & Optical Glass Stage** — Fills 100vw x 100vh with zero headers, sidebars, marketing paragraphs, or footers. By default renders the luminous Frosted Daylight Studio backdrop (#EDF2F8 base with softly drifting glacial cobalt and pearl light caustics + whisper-faint architectural hairlines). Centered with monumental broadcast clarity (and repositionable to Lower-Left or Lower-Right via drawer) sits the sculpted refractive optical-glass speaker tag: (1) leading 4px luminous vertical [ACCENT_COLOR] spring spine; (2) 64x64 beveled glass monogram prism displaying auto-derived initials from '[SPEAKER_NAME]' inside a subtle rotating geometric ring; (3) crisp typographic core with pill eyebrow '[CHAPTER_TAG]' + live 4-bar equalizer pulse, bold 32px '[SPEAKER_NAME]', and 15px '[SPEAKER_ROLE]'; (4) delicate hairline vertical separator and uppercase monospace '[BRAND]' broadcast stamp on the right edge. Real offscreen Canvas blur refraction bends the animated backdrop caustics visibly through the frosted capsule.
   Layout: Full-screen DPR-aware `<canvas>` (`100vw x 100vh`). On 1440x900 desktop, the glass tag spans ~640px wide centered in the focal composition with ample daylight negative space. On 390x844 mobile portrait, automatically adapts to a crisp 354px wide layout with scaled 22px speaker headline, compact 48px monogram prism, and clean line-wrapped or stacked brand badge so ZERO glyphs clip, overlap, or crowd the bottom-right control pill.
   Motion: Continuous deterministic 60fps playback via requestAnimationFrame; exposes `window.__vfRenderAt = (seconds: number) => void` for frame-exact seeking and QA. Clicking stage toggles Play/Pause; respects `prefers-reduced-motion` by holding the crisp t=0 settled glass frame until played.
2. **Minimal Floating Bottom-Right Control Pill** — Pinned 16px from the bottom and right edges inside a single wrapper element carrying `data-vf-stage-chrome`. Collapsed on load into a refined light-frosted translucent capsule (automatically adapting contrast on dark obsidian backdrop mode) containing: Play/Pause toggle, interactive timeline scrub bar + monospace timecode (`00.00s / 05.00s`), Sound mute/unmute button (muted by default), Customize drawer button, Export trigger button, and Code drawer toggle.
   Layout: Fixed bottom-4 right-4 z-50 flex items-center gap-1.5 rounded-full border border-slate-900/12 bg-white/85 text-slate-900 backdrop-blur-md px-3 py-1.5 shadow-xl, fitting cleanly inside `calc(100vw - 32px)` on 390px mobile.
   Motion: Smooth 160ms hover highlight and tactile press scale with accent-tinted active drawer state.
3. **Collapsible Live Customize & Transparent Export Drawer** — Expands upward inside the `data-vf-stage-chrome` wrapper. Customize panel offers live inputs for `[SPEAKER_NAME]`, `[SPEAKER_ROLE]`, `[CHAPTER_TAG]`, `[BRAND]`, and `[ACCENT_COLOR]`, plus 4 instant Backdrop Modes ('Frosted Daylight' default, 'Keynote Obsidian' dark stage, 'Chroma Key Green' #00B140 matte, 'Transparent Alpha' checkerboard preview), Stage Placement switcher ('Center Showcase', 'Lower-Left Broadcast', 'Lower-Right Broadcast'), Glass Blur/Frost slider, Speed Multiplier (0.5x–2.0x), and Aspect Frame guides (`Full Stage`, `16:9`, `9:16`, `1:1`). Export panel provides real offline browser exports: 'Export 2x PNG' (renders at 2x DPR; when 'Transparent Alpha' backdrop is active, omits the checkerboard so the downloaded PNG has genuine crystal-clear alpha transparency ready to drop onto any video timeline!) and 'Export 60fps WebM' (records one clean 5-second seamless loop at 60fps via `captureStream(60)` + `MediaRecorder` with live progress indicator and `.webm` download).
   Layout: Anchored above the bottom-right pill (`w-[348px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto rounded-2xl border border-slate-900/12 bg-white/95 text-slate-900 backdrop-blur-xl p-4 shadow-2xl`).
   Motion: 180ms spring-outward open transition; all copy and backdrop edits reflect immediately on canvas.
4. **Collapsible Web, HyperFrames & Remotion Code Drawer** — Expands above the bottom-right pill inside `data-vf-stage-chrome` with three clean tabs populated dynamically with the user's current speaker details, accent color, backdrop mode, and placement: (1) 'Web' — standalone Canvas 2D + `renderAt(t)` runtime; (2) 'HyperFrames' — declarative HyperFrames HTML overlay block (`data-start='0' data-duration='5'`) wiring `window.__hfSeek(t)` to `renderAt(t)`; (3) 'Remotion' — TypeScript React component using `useCurrentFrame()` and `useVideoConfig()` driving `renderAt(frame / fps)`. Includes one-click Copy button with toast feedback.
   Layout: Anchored above the bottom-right pill (`w-[460px] max-w-[calc(100vw-32px)] max-h-[72vh] flex flex-col rounded-2xl border border-slate-900/12 bg-[#0F172A]/96 text-slate-100 backdrop-blur-xl overflow-hidden shadow-2xl`).
   Motion: Crisp tab underline slide and 1.5s copy-success confirmation badge.

## Assets
- font: Self-host @fontsource/plus-jakarta-sans (600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600) via npm packages bundled by Vite. Never use external font CDNs.
- icon: Use lucide-react (ISC) icons inside the bottom-right [data-vf-stage-chrome] control pill and drawers; the monogram prism, equalizer bars, specular glass slab, and daylight caustics are rendered procedurally on HTML5 Canvas.

## Don'ts
- Do not surround the studio stage with persistent headers, sidebars, marketing paragraphs, testimonials, or footers.
- Do not omit `data-vf-stage-chrome` on the outer wrapper enclosing the floating bottom-right control pill and all collapsible drawers.
- Do not start on an empty or hidden frame at t=0; t=0 must open directly on the crisp, full-visibility settled optical-glass speaker tag.
- Do not use any real people's names, third-party portraits, real conference/brand names, competitor names, calendar dates/years, or external CDN URLs.
- Do not include checkerboard squares inside the exported transparent PNG when Transparent Alpha mode is selected; clear the export canvas cleanly so the PNG preserves true alpha transparency.
- Do not auto-play Web Audio on initial load; never emit source maps or backend calls; verify zero console errors at 1440x900 and 390x844.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-glass-speaker-tag-intro-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
