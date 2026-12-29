# Split-Screen Versus Stat Clash FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage 60fps diagonal split-screen versus and four-metric stat clash motion FX studio powered by a deterministic Canvas 2D broadcast graphics engine, synthesized Web Audio whoosh/impact foley, real local 60fps WebM and 2x PNG alpha export, and copyable Web, HyperFrames, and Remotion code snippets.

- Audience: Tech reviewers, hardware analysts, sports/esports video producers, and explainer creators who want instant broadcast-quality head-to-head stat clash overlays directly in the browser.
- Goal: Deliver a razor-sharp, zero-clutter diagonal split-screen stat comparison animation occupying 90%+ of the viewport with live score/color editing, automatic dynamic winner crown reveal, transparent export, and clean multi-framework code handoff.
- Tone: Razor-sharp tactical broadcast HUD meets kinetic arena showdown — high contrast, crisp geometric edges, energetic impact timing, zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/chakra-petch (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so the production bundle runs purely as relative static files with zero source maps.
  - Import @fontsource/chakra-petch (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 700) in src/main.tsx and await document.fonts.ready before initial canvas painting so exported frames render sharp geometric headings and aligned tabular numerals.
  - Centralize all default variables, four benchmark metrics, and team color presets in src/content.ts so swapping [BRAND], [SIDE_A_NAME], [SIDE_B_NAME], [MATCHUP_TAG], [SIDE_A_ACCENT], and [SIDE_B_ACCENT] dynamically updates the animation, auto-computed winner logic, and all three code export tabs.
  - Implement the entire 60fps split-screen versus renderer as a pure deterministic function renderAt(t, config, ctx, width, height) in src/engine/renderVersus.ts where t spans [0, 1] over a 6.0-second (360-frame) cycle, driving live playback, scrubbing, 2x PNG stills, and 60fps WebM captures from identical math.
  - Implement pure Web Audio synthesis in src/audio/synthEngine.ts (bandpass slash whoosh, sub-bass + FM metallic VS slam, stat-bar fill ratchet ticks, and harmonic crown victory chime) with zero external audio files and strict user-gesture activation.
  - Implement genuine local export in src/export/exporter.ts: 2x PNG (3840x2160) via offscreen canvas toBlob('image/png') preserving transparent alpha when Backdrop = Alpha, and 60fps WebM (1920x1080) via MediaRecorder on captureStream(60) iterating renderAt(t) across all 360 frames with live percentage progress.

## Variables
- [BRAND] — Broadcast studio or lab badge (default: "NEXUS BENCHMARK"). Compact fictional lab or channel mark shown in the top-left corner of the broadcast canvas.
- [SIDE_A_NAME] — Left contestant headline (default: "AETHER X9 PRO"). Fictional Side A product, model, or contender name (never a real brand).
- [SIDE_B_NAME] — Right contestant headline (default: "VORTEX M4 ULTRA"). Fictional Side B product, model, or contender name (never a real brand).
- [MATCHUP_TAG] — Comparison category pill (default: "NEURAL ENGINE CLASH"). Short uppercase category tag displayed along the top broadcast header rail.
- [SIDE_A_ACCENT] — Side A electric accent hex (default: "#00E5FF"). Primary luminous team color for Side A bars, diagonal glow, and corner telemetry.
- [SIDE_B_ACCENT] — Side B electric accent hex (default: "#FF7A00"). Primary luminous team color for Side B bars, diagonal glow, and corner telemetry.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/split-screen-versus-stat-clash-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Tactical Void `#06080C` — Primary full-viewport stage canvas and solid dark broadcast backdrop
- Carbon Tactical Panel `#0D121B` — Elevated stat rack chassis, contestant plaques, and frosted corner dock
- Stark Grid Wire `#1A2535` — Crisp background tactical coordinate grid, divider notches, and corner reticles
- Electric Cyan `#00E5FF` — Default Side A team accent, left split energy glow, and Side A performance bars
- Ice Volt Specular `#8CF6FF` — Side A bar leading-edge plasma flare and diagonal blade inner highlight
- Molten Amber `#FF7A00` — Default Side B team accent, right split energy glow, and Side B performance bars
- Crown Gold Flare `#FFD166` — Procedural metallic Winner Crown vector emblem, victory halo, and crown sparks
- Broadcast White `#F5F8FC` — High-contrast contestant display names, VS emblem lettering, and tabular scores
- Tactical Steel `#8395AB` — Secondary metric labels, coordinate ticks, and subtle corner UI controls

### Typography
- Contestant Titles & VS Emblem: Chakra Petch (OFL), weights 600/700
- Control Dock & Customization Drawer: Inter (OFL), weights 400/500/600
- Tabular Stat Counters & Code Tabs: JetBrains Mono (OFL), weights 500/700

### Layout & motion
- Spacing: Zero-chrome 100vw x 100vh studio viewport (overflow-hidden). The responsive 16:9 broadcast canvas fills at least 90% of the stage with generous visual margins around both contestants and the 4-bar central clash matrix; the corner chrome pill sits 16px from bottom-right.
- Radius: Sharp 45-degree chamfered broadcast polygons on contestant plaques, VS hex badge, and metric rail frames; compact 10px glass pills for the corner control dock.
- Motion: Deterministic 6.0-second (360-frame at 60fps) renderAt(t) loop with frame-exact scrubbing and zero drift.
- Motion: Start initial live mount playback at t = 0.68 (and freeze at crisp victory frame t = 0.78 when prefers-reduced-motion is active) so the landing screen immediately exhibits the electric diagonal slash, Side A vs Side B titles, all 4 filled stat bars, and the glowing Winner Crown flash before looping cleanly from t = 0.00.
- Motion: t = 0.00 to 0.16: Diagonal plasma blade slashes top-to-bottom at a crisp 10-degree tilt separating Side A cyan atmosphere from Side B amber atmosphere, emitting directional spark streaks along the seam.
- Motion: t = 0.12 to 0.26: Chamfered hexagonal VS emblem slams to center with spring overshoot, diamond shockwave ring, and 3-frame damped impact micro-shake while contestant headers slide outward into opposing upper bays.
- Motion: t = 0.24 to 0.62: Four comparative performance bars (THROUGHPUT 96 vs 84, THERMAL EFFICIENCY 92 vs 79, FRAME LATENCY 94 vs 88, ENDURANCE 81 vs 95) race outward from the center divider in staggered waves with segmented tactical ticks, rolling tabular score counters, and winning-bar edge pings.
- Motion: t = 0.62 to 0.88: Aggregate total locks dynamically (auto-calculated from the 4 scores, e.g. 363 vs 346), triggering a metallic vector Winner Crown stamp with golden radial shimmer beams and an OVERALL WINNER ribbon on the leading contestant's side.
- Imagery: 100% procedural code-drawn HTML5 Canvas 2D broadcast graphics: stark architectural coordinate grid, angled diagonal energy beam, chamfered geometric contestant emblems (abstract vector prism/core marks, never real hardware silhouettes), segmented glowing stat bars, metallic vector Winner Crown, and directional particle sparks. Zero external images or CDN requests.

## Pages & Sections
### [BRAND] — Split-Screen Versus Stat Clash FX (`index.html`)
1. **Pure Full-Viewport Diagonal Versus Motion Stage** — A full-viewport (100vw x 100vh) zero-chrome studio stage displaying a crisp 16:9 high-DPI HTML5 Canvas occupying 90%+ of the viewport. No site header, no sidebar, no marketing copy, no footer text. In Solid mode, the canvas renders Tactical Void (#06080C) overlaid with a precision stark coordinate grid (#1A2535), dual opposing radial atmosphere washes ([SIDE_A_ACCENT] top-left vs [SIDE_B_ACCENT] bottom-right), and micro broadcast corner reticles (zero calendar dates or years). In Transparent Alpha mode, the outer backdrop stays fully transparent (previewed over a subtle DOM checkerboard never baked into exports) while the floating diagonal split card, glowing slash beam, VS hex emblem, 4-row comparison matrix, and Winner Crown render cleanly with crisp alpha edges. Inside the canvas: (1) top broadcast header bar with [BRAND] geometric lab icon on left and [MATCHUP_TAG] pill on right; (2) razor-sharp 10-degree diagonal kinetic slash dividing Side A and Side B with luminous plasma core and sparks; (3) opposing upper contestant bays featuring abstract geometric core emblems, bold uppercase Chakra Petch titles ([SIDE_A_NAME] vs [SIDE_B_NAME]), subtle spec class taglines ('ARCHITECTURE A' / 'ARCHITECTURE B'), and live aggregate score readouts; (4) centered chamfered hexagonal VS badge; (5) four full-width mirrored comparative performance bar lanes ('THROUGHPUT', 'THERMAL EFFICIENCY', 'FRAME LATENCY', 'ENDURANCE') racing left and right from center with segmented ticks, live rolling JetBrains Mono counters (0–100), and glowing advantage diamonds on each lane's winning side; (6) automatic dynamic Winner Crown flash + 'OVERALL WINNER' chamfered ribbon + golden shimmer rays anchored above whichever contestant has the higher total score (or 'DEADLOCK DRAW' badge if scores tie).
   Layout: Full-screen locked viewport (w-screen h-screen overflow-hidden relative bg-[#06080C] flex items-center justify-center). Logical 1920x1080 canvas coordinates scaled cleanly with devicePixelRatio and responsive containment so every contestant header, stat label, numeric counter, and Winner Crown remains bold and unobstructed at both 1440x900 desktop and 390x844 mobile.
   Motion: Continuous 60fps requestAnimationFrame loop driving deterministic renderAt(t) across 6.0 seconds, starting at t = 0.68 on mount so the complete stat clash and Winner Crown reveal are instantly recognizable on load. Clicking the stage toggles Play/Pause; keyboard Space toggles Play/Pause and R replays from t = 0.00.
2. **Corner Broadcast Control Dock (data-vf-stage-chrome)** — A minimal single-row glassmorphic control pill pinned to the outer bottom-right corner (fixed bottom-4 right-4 z-30) wrapped inside a container bearing data-vf-stage-chrome='true' so automated thumbnail/video captures hide all chrome completely. Inside the pill: Play/Pause button, interactive timeline scrubber with tabular timecode (e.g. 4.08s / 6.00s) and Replay button, quick Swap Winner preset button, Web Audio foley mute/unmute toggle (muted on load; synthesizes slash whoosh, VS impact slam, stat ratchet ticks, and victory chime once enabled), Solid/Alpha backdrop toggle, Customize drawer toggle, quick 2x PNG and 60fps WebM export triggers (with live encoding percentage pill during recording), and Code drawer toggle.
   Layout: Compact frosted carbon glass pill (rgba(13,18,27,0.84) with 1px rgba(255,255,255,0.12) border, backdrop-blur-md, max-h-11 on desktop), folding cleanly into two tidy rows on 390px mobile with zero horizontal overflow.
   Motion: Crisp hover luminance lift, tactile press scale (0.96), pulsing export indicator during active WebM recording, and 200ms drawer transitions.
3. **Collapsible Live Versus Editor Drawer (inside data-vf-stage-chrome)** — A compact slide-over inspector anchored above the bottom-right dock (closed by default, inside data-vf-stage-chrome) for editing every piece of the versus clash live: Broadcast Mark ([BRAND]), Matchup Tag ([MATCHUP_TAG]), Side A & Side B Contestant Names, Side A & Side B Team Accent Color pickers + preset pair chips (Cyan vs Amber, Volt vs Magenta, Emerald vs Crimson, Ice vs Gold), interactive editor for all 4 Performance Metrics (editable metric label plus Side A and Side B score sliders/inputs 0–100 with live computed Winner indicator), Backdrop toggle (Solid Tactical vs Transparent Alpha), Playback Speed (0.5x / 1.0x / 1.5x), Reset Defaults button, and Export Studio footer buttons for 'Download 2x PNG (3840x2160)' and 'Record 60fps WebM (6.0s)'.
   Layout: Fixed floating panel (w-[340px] max-w-[calc(100vw-32px)] max-h-[calc(100vh-96px)] overflow-y-auto right-4 bottom-16) with clean dark inputs, color swatch chips, and compact paired numeric sliders.
   Motion: Smooth 200ms slide-and-fade entrance from right edge; every edit reflects immediately in the live 60fps canvas and recalculates the Winner Crown in real time.
4. **Copyable Web / HyperFrames / Remotion Code Drawer (inside data-vf-stage-chrome)** — A collapsible code handoff panel (closed by default, inside data-vf-stage-chrome) with three live-synced tabs reflecting the user's current contestant names, accent colors, 4 metric labels and scores, and backdrop mode: (1) 'Web' — standalone TypeScript HTML5 Canvas 2D runner invoking renderAt(t); (2) 'HyperFrames' — clean HyperFrames HTML composition block with data-composition-id='versus-stat-clash' binding deterministic timeline progress to renderAt(t); (3) 'Remotion' — clean React Remotion Composition component using useCurrentFrame() and useVideoConfig() to drive renderAt(frame / durationInFrames) at 1920x1080 60fps. Each tab includes a one-click 'Copy Code' button with copied confirmation state.
   Layout: Floating panel (w-[580px] max-w-[calc(100vw-32px)] max-h-[75vh]) with crisp segmented tabs, JetBrains Mono scrollable code viewer, and copy action button.
   Motion: Smooth 180ms scale-fade reveal and instant tab switching.

## Assets
- font: Self-hosted via npm packages @fontsource/chakra-petch, @fontsource/inter, and @fontsource/jetbrains-mono (OFL-1.1). Document all packages in ASSETS.md.
- icon: Corner dock icons from lucide-react (ISC license); VS hex badge, abstract contestant core emblems, and Winner Crown drawn procedurally with Canvas 2D paths.
- image: Zero external images — all split geometry, stark grid, energy beams, stat bars, crown vectors, and particle sparks are procedurally rendered on Canvas 2D.

## Don'ts
- Do NOT wrap the motion stage in permanent headers, marketing hero sections, feature grids, or footers — at least 90% of the viewport must remain pure broadcast animation canvas.
- Do NOT omit data-vf-stage-chrome='true' from the corner control dock or its collapsible customization/code drawers so preview thumbnails and hover videos remain completely clean.
- Do NOT mention or depict any real tech companies, smartphones, CPUs, GPUs, game consoles, esports leagues, or video/social platforms anywhere in defaults, UI, or exported code.
- Do NOT render any calendar dates, years, or historical timestamps anywhere in the UI or canvas.
- Do NOT make any external network requests — zero CDN fonts, zero external images, zero remote scripts, zero external audio files.
- Do NOT fake PNG or WebM downloads — 2x PNG must genuinely render and save a 3840x2160 PNG (with transparent alpha when Backdrop = Alpha) and 60fps WebM must genuinely record all 360 frames via MediaRecorder and save a playable .webm video.
- Do NOT emit source maps in production (build.sourcemap: false) and always configure Vite with base: './'.
- Do NOT open on an empty or black frame — start initial live playback at t = 0.68 so the split slash, 4 filled stat bars, and Winner Crown are immediately visible, and render crisp climax frame t = 0.78 under prefers-reduced-motion.

---
— Prompt by VibeFather · https://vibefather.ai/t/split-screen-versus-stat-clash-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
