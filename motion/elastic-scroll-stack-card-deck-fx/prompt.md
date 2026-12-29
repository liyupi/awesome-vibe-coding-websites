# Elastic Scroll Stack Card Deck FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 100vw x 100vh gallery studio stage centering a five-card elastic spring-physics tonal feature deck for [BRAND], where saturated color-blocked cards peel with weighted rotational arcs, surge forward in z-depth on wheel scroll, pointer drag-and-flick, keyboard arrows, or deterministic 60fps auto-cycle via window.__vfRenderAt(t), paired with synthesized Web Audio API mechanical ticks, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Product designers, interactive frontend developers, brand studios, and video creators looking for a tactile, expressive stacked card deck ready for landing page showcases or 60fps launch reels.
- Goal: Deliver an unmistakably tactile, vibrant tonal-expressive 3D card deck vivid at t=0 with buttery spring physics, real scroll and drag responsiveness, clean offline 60fps WebM and 2x PNG export, and zero page chrome clutter.
- Tone: Tonal-expressive modern editorial tactility—bold color-blocked cards on warm architectural alabaster, punchy geometric typography, crisp physical snap, zero generic monochrome bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets resolve cleanly.
  - Import @fontsource/bricolage-grotesque (600, 700, 800), @fontsource/jetbrains-mono (400, 500, 600), and @fontsource/inter (400, 500, 600) in src/main.tsx.
  - Implement deterministic analytical underdamped spring choreography in src/motion/deckPhysics.ts so both live interactive scrubbing/auto-cycle (window.__vfRenderAt(t)) and pointer drag/wheel transitions share exact card transforms.
  - Synthesize subtle mechanical detent clicks purely in code via Web Audio API in src/motion/detentAudio.ts (zero external audio files; only unlocked after user gesture and controlled by a mute toggle).
  - Centralize the 5 tonal cards and 3 studio theme presets in src/content.ts and build a matched high-DPI 2D Canvas compositor in src/export/deckExporter.ts for pixel-accurate offline 2x PNG and 60fps WebM export.

## Variables
- [BRAND] — Studio / Product Name (default: "TRESTLE"). Short fictional studio or product name printed subtly on each card corner tag.
- [DECK_SERIES] — Deck Collection Label (default: "MOTION SYSTEM // 05"). Compact monospace series label displayed on the active card header.
- [CARD_ONE_TITLE] — Lead Card Headline (default: "Elastic Spring Solvers"). Short 2–4 word headline on Card 01 (also editable live in Customize Drawer).
- [CARD_ONE_METRIC] — Lead Card Spec Metric (default: "260 N/m · 0.68 DAMPING"). Concise monospace spec telemetry shown in the footer of Card 01.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/elastic-scroll-stack-card-deck-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Gallery Alabaster `#F4F1EA` — Pure uniform studio stage canvas background on default Gallery Editorial theme
- Cobalt Pulse `#1D4ED8` — Card 01 vibrant saturated surface with crisp #FFFFFF / #DBEAFE typography
- Signal Coral `#E5482B` — Card 02 bold vermilion-coral surface with #FFF7F5 typography
- Acid Chartreuse `#C8F526` — Card 03 electric chartreuse surface paired with high-contrast #10160A dark ink
- Deep Plum `#5B21B6` — Card 04 jewel-toned plum-indigo surface with #F5F0FF typography
- Warm Obsidian `#141417` — Card 05 tactile charcoal card surface paired with #F4F1EA ink and #F59E0B amber accent

### Typography
- Card Display Headlines: Bricolage Grotesque (OFL), weights 600/700/800
- Step Counters & Metrics: JetBrains Mono (OFL), weights 400/500/600
- Card Body & Controls: Inter (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full 100vw x 100vh zero-scroll studio stage centering the 480px x 320px card deck (fluid min(88vw, 440px) with 3:2 aspect ratio on 390x844 mobile), with 28px internal card padding and 22px vertical depth fan offsets so all 5 tonal cards peek crisply above the active front card. Bottom-right chrome pill inset 16px.
- Radius: Feature cards 24px with subtle 1px inner light rim, embedded diagram badges 12px, deck progress capsule pips 9999px, floating studio pill 9999px, drawers 16px.
- Motion: Deterministic 10.0-second seamless 5-card cycle (2.0s per card beat) driven by window.__vfRenderAt(t): each beat holds crisply for 0.85s then executes a 1.15s elastic peel-and-restack choreography where the front card lifts along a weighted arc (translateX +210px, translateY -95px, rotateZ +11deg), drops in z-index at peak apex, and tucks smoothly onto the rear of the stack while Cards 02–05 surge forward with underdamped spring overshoot.
- Motion: Opening state at t=0.12s displays all 5 color-blocked cards stacked in crisp 3D perspective fan (scale steps 1.00, 0.945, 0.89, 0.835, 0.78; alternating subtle rotations 0deg, -1.6deg, +1.8deg, -1.4deg, +1.2deg) with rich layered elevation shadows immediately recognizable.
- Motion: Tactile pointer drag-and-flick on the active front card tracks cursor displacement with rotational tilt proportional to horizontal velocity; releasing beyond 75px snaps and flings the card to the rear with spring follow-through, while shorter drags snap elastically back to center.
- Motion: Smooth wheel scroll stepping (throttled cleanly with momentum detent) and Left/Right/Up/Down keyboard navigation plus clickable capsule pips underneath the stack.
- Motion: Web Audio API synthesized mechanical detent click (14ms bandpass impulse + muted harmonic tick, 0.06 gain) plays on each card snap when sound is unmuted after first user interaction.
- Motion: Respects prefers-reduced-motion by replacing parabolic fling arcs with crisp 160ms cross-depth card switches and pausing automatic cycling.
- Imagery: 100% original procedural SVG and Canvas 2D geometric micro-diagrams inside each of the 5 tonal cards (damped spring waveform, velocity vector arc, isometric depth stack, acoustic impulse bars, and frame timeline gauge). Zero external images or audio files.

## Pages & Sections
### [BRAND] — Elastic Scroll Stack Card Deck FX (`index.html`)
1. **Pure Studio Tonal Card Deck Stage** — A full-viewport 100vw x 100vh uniform gallery canvas (#F4F1EA on Gallery Editorial theme) with zero top header, zero sidebar, zero marketing copy paragraphs, and zero footer. Centered in 3D perspective sits a stacked deck of five bold tonal-expressive feature cards for [BRAND]: Card 01 (Cobalt Pulse #1D4ED8): [CARD_ONE_TITLE], subcopy 'Underdamped physical curves with instant velocity handoff.', metric [CARD_ONE_METRIC], paired with a crisp procedural harmonic spring wave SVG; Card 02 (Signal Coral #E5482B): 'Velocity Flick Capture', subcopy 'Pointer inertia maps drag momentum straight into rotational lift.', metric '60FPS · <1.2MS INPUT', with directional vector arc diagram; Card 03 (Acid Chartreuse #C8F526 with #10160A ink): 'Layered Depth Cascade', subcopy 'Five perspective planes fan upward with live elevation shadows.', metric '5 Z-PLANES · 3D FAN', with isometric stacked-plane diagram; Card 04 (Deep Plum #5B21B6): 'Tactile Audio Detents', subcopy 'Synthesized Web Audio clicks fire cleanly on every card snap.', metric 'WEB AUDIO · 0 KB', with impulse waveform bars; Card 05 (Warm Obsidian #141417 with #F59E0B accent): 'Deterministic Loop Export', subcopy 'Frame-exact renderAt(t) outputs clean 60fps WebM and 2x PNG.', metric 'WEBM 60FPS · 2X PNG', with timeline frame tick gauge. Every card features top-left monospace step index (01 / 05), top-right [BRAND] · [DECK_SERIES] micro-tag, bold Bricolage Grotesque headline, concise 1-line descriptor, procedural graphic emblem, and crisp bottom spec line. Directly beneath the centered card deck sit 5 subtle interactive tonal capsule pips indicating the active card.
   Layout: Fixed 100vw x 100vh flex column centered stage with perspective: 1300px, overflow: hidden. Card footprint 480px x 320px on desktop, scaling smoothly to min(88vw, 420px) with 3:2 aspect ratio on 390x844 mobile with generous breathing room for the upward fan and peel arc.
   Motion: Opens at t=0.12s showing all 5 tonal cards crisply fanned in perspective with active motion immediately visible. Responds to mouse wheel scroll, pointer drag-and-flick, card clicks, keyboard arrows, and continuous 60fps deterministic loop synced to window.__vfRenderAt(t).
2. **Tonal Themes, Web Audio Detents & Offline Canvas Export** — Three curated tonal themes switchable live: (1) Gallery Editorial (#F4F1EA alabaster stage with Cobalt, Coral, Chartreuse, Plum, and Obsidian cards), (2) Nocturne Neon (#08090C obsidian stage with Electric Azure, Hot Magenta, Acid Volt, Molten Amber, and Deep Indigo cards), and (3) Bauhaus Primary (#F8F9FA crisp chalk stage with Ultramarine, Vermilion, Cadmium Gold, Forest Pine, and Jet Black cards). Synthesized Web Audio detent engine produces a subtle, pleasant mechanical snap on each transition once enabled by user gesture (muted by default until toggled or clicked after gesture). Dedicated high-DPI 2D Canvas compositor replicates the full 5-card perspective stack, rounded corners, drop shadows, tonal fills, procedural diagrams, and exact spring-peel transforms at every timestamp t to export crisp 2x PNG snapshots and smooth watermark-free 60fps 10-second WebM loops completely offline.
   Layout: Canvas exporter renders offscreen at 1920x1080 (2x PNG at 2880x1800) completely isolated from the bottom-right chrome pill.
   Motion: Unified spring kinematics function guarantees live DOM 3D stack and offline Canvas WebM/PNG frames match cleanly frame for frame.
3. **Floating Studio Chrome Pill & Drawers** — One minimal bottom-right floating control pill pinned 16px inset carrying the mandatory attribute data-vf-stage-chrome on its outer wrapper so thumbnail and preview capture hide it automatically. Collapsed pill shows Play/Pause, compact interactive timeline scrub slider with tabular timestamp (0.0s / 10.0s), subtle Sound On/Off button, and Customize, Export, and Code toggles. Customize drawer exposes live inputs for Brand ([BRAND]), Series ([DECK_SERIES]), Lead Card Headline ([CARD_ONE_TITLE]), Lead Card Metric ([CARD_ONE_METRIC]), 3 tonal theme swatches, Spring Stiffness slider (160–420), Cycle Speed slider (0.3x–2.2x), and Web Audio toggle. Export drawer provides Download 2x PNG and Record 60fps WebM (10s loop) with live recording progress bar. Code drawer provides live-parameterized copyable snippets across three tabs: Web (React + TSX spring stack), HyperFrames (deterministic renderAt(t) block), and Remotion (useCurrentFrame spring deck composition).
   Layout: Fixed bottom-4 right-4 z-50 wrapper with data-vf-stage-chrome; single active popover anchored cleanly above the pill without clipping on 390px mobile.
   Motion: Popovers reveal with crisp 180ms cubic-bezier(0.22, 1, 0.36, 1) ease-out; copy button gives 1.5s copied checkmark confirmation.

## Assets
- font: Self-hosted via @fontsource/bricolage-grotesque, @fontsource/jetbrains-mono, and @fontsource/inter (OFL-1.1), bundled locally by Vite.
- icon: Minimal studio control icons imported from lucide-react (ISC).
- image: 100% code-drawn procedural SVG and Canvas 2D geometric card micro-diagrams and synthesized Web Audio API micro-detents; zero external images or audio files.

## Don'ts
- No permanent navigation bars, top headers, sidebars, marketing copy walls, or page footers around the centered card deck stage.
- Never omit data-vf-stage-chrome on the outer bottom-right floating control pill and drawer wrapper.
- Never use flat monochrome cards or hide cards behind IntersectionObserver triggers; all five vibrant tonal cards must fan crisply in 3D perspective right at t=0.
- Never load external .mp3 or .wav sound files; synthesize all mechanical ticks purely via Web Audio API and unlock audio only after user gesture.
- Never draw fake phone bezels, never include calendar dates or years, and never use real brand names or copied card-stack library source code.
- No backend, no external API calls, no CDN fonts or scripts, no external images, no source maps in dist/, and zero console errors at 1440x900 desktop or 390x844 mobile.
- Never mention VibeFather inside the demo UI or generated code snippets, respect prefers-reduced-motion, and keep dist/ under 20 MB.

---
— Prompt by VibeFather · https://vibefather.ai/t/elastic-scroll-stack-card-deck-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
