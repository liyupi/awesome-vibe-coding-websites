---
name: "Audio Spectrum Podcast Wave Motion"
rounded: "full"
colors:
  pitch_obsidian: "#040507"
  acoustic_void: "#0B0E14"
  hairline_graphite: "#1C2333"
  sonic_cyan: "#22E4FF"
  ultraviolet_pulse: "#8B5CF6"
  amber_resonance: "#FF9E3D"
  luminous_pearl: "#F4F7FC"
  studio_mist: "#8C99B2"
typography:
  display_spoken_caption: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_popover: { family: "Inter", weights: [400, 500, 600] }
  timecode_frequency_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh stage with zero page scroll and zero outer chrome; live acoustic visualization occupies >= 75% of the centered canvas with generous pitch-obsidian breathing margins (minimum 6% safe inset on desktop and 5% on 390px mobile). Floating bottom-right action pill inset 16px from viewport edges; floating glass popover uses 16px internal padding and 12px control row rhythm."
radius: "999px full capsule on the floating action pill and segmented aspect tabs, 20px optical capsule on the canvas-rendered episode caption pill, 16px on the floating glass Controls popover, and 10px on code tabs and inputs."
---

# Audio Spectrum Podcast Wave Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed obsidian (#040507) 60fps deterministic motion block rendering a luminous multi-harmonic acoustic ribbon, a 72-bar concentric radial beat equalizer, seeded specular drift particles, and an integrated minimalist episode caption pill for podcast teasers, creator voiceovers, and audio launch clips. On initial load, only the live looping 60fps motion and one tiny collapsed bottom-right translucent action pill appear; floating glass Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: Podcast producers, audio creators, independent musicians, founder storytelling teams, and motion developers shipping dark-mode social audiograms and broadcast audio clips.
- Tone: Studio-grade, atmospheric, hypnotic, minimal, and acoustically precise — pure dark cinema craft with zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pitch Obsidian** `#040507` — Full-bleed 100dvh viewport surround and opaque motion stage backdrop
- **Acoustic Void** `#0B0E14` — Frosted episode caption pill fill, collapsed action pill substrate, and glass popover surface
- **Hairline Graphite** `#1C2333` — 1px translucent glass rims, radial compass tick baselines, and subtle drawer dividers
- **Sonic Cyan** `#22E4FF` — Fundamental multi-harmonic silk ribbon, inner beat core ring, and active control accents
- **Ultraviolet Pulse** `#8B5CF6` — Secondary counter-phase overtone ribbon, harmonic interference bloom, and outer equalizer petals
- **Amber Resonance** `#FF9E3D` — Transient vocal-peak wave crests, specular bokeh drift particles, and live recording indicator dot
- **Luminous Pearl** `#F4F7FC` — Hot filament wave cores, active highlighted spoken caption words, and crisp UI typography
- **Studio Mist** `#8C99B2` — Upcoming caption words, episode metadata tag, tabular timecode, and secondary control labels

## Typography
- **Display & Spoken Caption** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls & Popover** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Timecode, Frequency & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh stage with zero page scroll and zero outer chrome; live acoustic visualization occupies >= 75% of the centered canvas with generous pitch-obsidian breathing margins (minimum 6% safe inset on desktop and 5% on 390px mobile). Floating bottom-right action pill inset 16px from viewport edges; floating glass popover uses 16px internal padding and 12px control row rhythm.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D acoustic art — additive luminous silk ribbons, precision concentric radial beat bars, subtle compass hairlines, bokeh micro-particles, and canvas-rendered frosted caption typography on pure pitch obsidian (#040507). Zero bitmaps, zero external photos, zero microphone or commercial hardware illustrations.

## Shapes
- Border radius: 999px full capsule on the floating action pill and segmented aspect tabs, 20px optical capsule on the canvas-rendered episode caption pill, 16px on the floating glass Controls popover, and 10px on code tabs and inputs. (token: `full`)

## Components
- Full-Bleed Obsidian 60fps Acoustic Stage (Fixed 100vw x 100dvh container (overflow-hidden, bg-[#040507]) hosting the centered DPR-scaled <canvas> filling >= 75% of viewport area across desktop 1440x900 and mobile 390x844 with zero overflow and zero permanent chrome.)
- Integrated Episode Caption Pill & Audio Cadence (Centered horizontal capsule positioned at ~82% stage height (16:9 / 1:1) or ~78% stage height (9:16), max-width 68% of canvas width on landscape and 88% on portrait, toggleable via the Controls popover.)
- Collapsed Bottom-Right Floating Action Pill (Fixed bottom-4 right-4 z-30 inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full; never exceeds 40px height or causes horizontal scroll at 390x844.)
- On-Demand Glass Controls Popover & Multi-Engine Code Drawer (Floating popover positioned fixed bottom-16 right-4 z-40 with clean vertical section spacing; slide-over Code drawer positioned fixed inset-y-0 right-0 z-40 with sticky tab header and scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top toolbar, NO permanent right inspector sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the pure pitch obsidian (#040507) 100dvh motion stage must occupy 75%+ dead-center with only ONE collapsed bottom-right translucent action pill (<= 40px tall).
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating pill, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this zero-chrome pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: No backend, remote audio endpoints, telemetry scripts, analytics, or external network requests at runtime.
- Don't: Never include external CDN URLs (no jsDelivr, unpkg, cdnjs, or Google Fonts links) anywhere in index.html, TypeScript source, or the copyable HTML+GSAP (HyperFrames), Remotion TSX, and React Motion code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never reference real podcast networks, streaming platforms, audio hardware brands, or real shows (no Spotify, Apple Podcasts, Shure, Rode, Teenage Engineering, Descript, Headliner), never draw recognizable commercial microphones/headphones/phones, and never show real calendar dates or years anywhere.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Synth Bed toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) plus IntersectionObserver; the full-bleed motion canvas must paint immediately visible on load with zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Deterministic 60fps periodic loop (480 frames / 8.0s base cycle, speed-scalable 0.5x–2.0x) where all harmonic sine sums, radial equalizer bars, compass orbital glints, and particle paths use exact integer-multiple frequencies of 2*PI*progress for seamless frame-0 wrap.
- Vocal cadence envelope mixes slow breath swells (2 cycles/loop), syllabic vocal bursts (9 and 15 harmonic beats/loop with smooth raised-cosine gates), and subtle sub-bass thumps so waves breathe like real studio speech rather than rigid sine oscillation.
- Word-by-word caption highlight eases smoothly across tokens in sync with the vocal amplitude curve, crossfading upward by 6px over 280ms cubic-bezier(0.22, 1, 0.36, 1) between [CAPTION_LINE_1] and [CAPTION_LINE_2].
- Floating Controls popover opens with a crisp 220ms spring-out scale/opacity reveal (transform-origin bottom-right); Code drawer slides from right over 260ms cubic-bezier(0.22, 1, 0.36, 1).
- Under prefers-reduced-motion: reduce, pause continuous motion on a vivid golden-peak hero frame (frame 144, high harmonic crest + clear radial symmetry) while keeping Play/Pause, scrub slider, aspect switcher, and exports fully functional.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D acoustic art — additive luminous silk ribbons, precision concentric radial beat bars, subtle compass hairlines, bokeh micro-particles, and canvas-rendered frosted caption typography on pure pitch obsidian (#040507). Zero bitmaps, zero external photos, zero microphone or commercial hardware illustrations.

## Tone
Studio-grade, atmospheric, hypnotic, minimal, and acoustically precise — pure dark cinema craft with zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/audio-spectrum-podcast-wave-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
