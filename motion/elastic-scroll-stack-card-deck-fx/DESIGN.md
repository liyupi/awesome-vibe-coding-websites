---
name: "Elastic Scroll Stack Card Deck FX"
rounded: "full"
colors:
  gallery_alabaster: "#F4F1EA"
  cobalt_pulse: "#1D4ED8"
  signal_coral: "#E5482B"
  acid_chartreuse: "#C8F526"
  deep_plum: "#5B21B6"
  warm_obsidian: "#141417"
typography:
  card_display_headlines: { family: "Bricolage Grotesque", weights: [600, 700, 800] }
  step_counters_metrics: { family: "JetBrains Mono", weights: [400, 500, 600] }
  card_body_controls: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full 100vw x 100vh zero-scroll studio stage centering the 480px x 320px card deck (fluid min(88vw, 440px) with 3:2 aspect ratio on 390x844 mobile), with 28px internal card padding and 22px vertical depth fan offsets so all 5 tonal cards peek crisply above the active front card. Bottom-right chrome pill inset 16px."
radius: "Feature cards 24px with subtle 1px inner light rim, embedded diagram badges 12px, deck progress capsule pips 9999px, floating studio pill 9999px, drawers 16px."
---

# Elastic Scroll Stack Card Deck FX — Design System

## Overview
A pure full-viewport 100vw x 100vh gallery studio stage centering a five-card elastic spring-physics tonal feature deck for [BRAND], where saturated color-blocked cards peel with weighted rotational arcs, surge forward in z-depth on wheel scroll, pointer drag-and-flick, keyboard arrows, or deterministic 60fps auto-cycle via window.__vfRenderAt(t), paired with synthesized Web Audio API mechanical ticks, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Product designers, interactive frontend developers, brand studios, and video creators looking for a tactile, expressive stacked card deck ready for landing page showcases or 60fps launch reels.
- Tone: Tonal-expressive modern editorial tactility—bold color-blocked cards on warm architectural alabaster, punchy geometric typography, crisp physical snap, zero generic monochrome bloat.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Gallery Alabaster** `#F4F1EA` — Pure uniform studio stage canvas background on default Gallery Editorial theme
- **Cobalt Pulse** `#1D4ED8` — Card 01 vibrant saturated surface with crisp #FFFFFF / #DBEAFE typography
- **Signal Coral** `#E5482B` — Card 02 bold vermilion-coral surface with #FFF7F5 typography
- **Acid Chartreuse** `#C8F526` — Card 03 electric chartreuse surface paired with high-contrast #10160A dark ink
- **Deep Plum** `#5B21B6` — Card 04 jewel-toned plum-indigo surface with #F5F0FF typography
- **Warm Obsidian** `#141417` — Card 05 tactile charcoal card surface paired with #F4F1EA ink and #F59E0B amber accent

## Typography
- **Card Display Headlines** — Bricolage Grotesque (OFL), weights 600/700/800. Self-host the font files.
- **Step Counters & Metrics** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.
- **Card Body & Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full 100vw x 100vh zero-scroll studio stage centering the 480px x 320px card deck (fluid min(88vw, 440px) with 3:2 aspect ratio on 390x844 mobile), with 28px internal card padding and 22px vertical depth fan offsets so all 5 tonal cards peek crisply above the active front card. Bottom-right chrome pill inset 16px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original procedural SVG and Canvas 2D geometric micro-diagrams inside each of the 5 tonal cards (damped spring waveform, velocity vector arc, isometric depth stack, acoustic impulse bars, and frame timeline gauge). Zero external images or audio files.

## Shapes
- Border radius: Feature cards 24px with subtle 1px inner light rim, embedded diagram badges 12px, deck progress capsule pips 9999px, floating studio pill 9999px, drawers 16px. (token: `full`)

## Components
- Pure Studio Tonal Card Deck Stage (Fixed 100vw x 100vh flex column centered stage with perspective: 1300px, overflow: hidden. Card footprint 480px x 320px on desktop, scaling smoothly to min(88vw, 420px) with 3:2 aspect ratio on 390x844 mobile with generous breathing room for the upward fan and peel arc.)
- Tonal Themes, Web Audio Detents & Offline Canvas Export (Canvas exporter renders offscreen at 1920x1080 (2x PNG at 2880x1800) completely isolated from the bottom-right chrome pill.)
- Floating Studio Chrome Pill & Drawers (Fixed bottom-4 right-4 z-50 wrapper with data-vf-stage-chrome; single active popover anchored cleanly above the pill without clipping on 390px mobile.)

## Do's and Don'ts
- Don't: No permanent navigation bars, top headers, sidebars, marketing copy walls, or page footers around the centered card deck stage.
- Don't: Never omit data-vf-stage-chrome on the outer bottom-right floating control pill and drawer wrapper.
- Don't: Never use flat monochrome cards or hide cards behind IntersectionObserver triggers; all five vibrant tonal cards must fan crisply in 3D perspective right at t=0.
- Don't: Never load external .mp3 or .wav sound files; synthesize all mechanical ticks purely via Web Audio API and unlock audio only after user gesture.
- Don't: Never draw fake phone bezels, never include calendar dates or years, and never use real brand names or copied card-stack library source code.
- Don't: No backend, no external API calls, no CDN fonts or scripts, no external images, no source maps in dist/, and zero console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never mention VibeFather inside the demo UI or generated code snippets, respect prefers-reduced-motion, and keep dist/ under 20 MB.

## Motion
- Deterministic 10.0-second seamless 5-card cycle (2.0s per card beat) driven by window.__vfRenderAt(t): each beat holds crisply for 0.85s then executes a 1.15s elastic peel-and-restack choreography where the front card lifts along a weighted arc (translateX +210px, translateY -95px, rotateZ +11deg), drops in z-index at peak apex, and tucks smoothly onto the rear of the stack while Cards 02–05 surge forward with underdamped spring overshoot.
- Opening state at t=0.12s displays all 5 color-blocked cards stacked in crisp 3D perspective fan (scale steps 1.00, 0.945, 0.89, 0.835, 0.78; alternating subtle rotations 0deg, -1.6deg, +1.8deg, -1.4deg, +1.2deg) with rich layered elevation shadows immediately recognizable.
- Tactile pointer drag-and-flick on the active front card tracks cursor displacement with rotational tilt proportional to horizontal velocity; releasing beyond 75px snaps and flings the card to the rear with spring follow-through, while shorter drags snap elastically back to center.
- Smooth wheel scroll stepping (throttled cleanly with momentum detent) and Left/Right/Up/Down keyboard navigation plus clickable capsule pips underneath the stack.
- Web Audio API synthesized mechanical detent click (14ms bandpass impulse + muted harmonic tick, 0.06 gain) plays on each card snap when sound is unmuted after first user interaction.
- Respects prefers-reduced-motion by replacing parabolic fling arcs with crisp 160ms cross-depth card switches and pausing automatic cycling.

## Imagery
100% original procedural SVG and Canvas 2D geometric micro-diagrams inside each of the 5 tonal cards (damped spring waveform, velocity vector arc, isometric depth stack, acoustic impulse bars, and frame timeline gauge). Zero external images or audio files.

## Tone
Tonal-expressive modern editorial tactility—bold color-blocked cards on warm architectural alabaster, punchy geometric typography, crisp physical snap, zero generic monochrome bloat.

---
— Prompt by VibeFather · https://vibefather.ai/t/elastic-scroll-stack-card-deck-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
