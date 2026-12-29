---
name: "Scrolling History Era Timeline FX"
rounded: "none"
colors:
  archival_obsidian: "#0B0C0E"
  smoked_vellum: "#14161B"
  editorial_bone: "#F3EFE6"
  burnished_brass: "#D6A954"
  swiss_signal_vermilion: "#E04632"
  ash_slate: "#8B909C"
  telemetry_teal: "#2A9D8F"
  chroma_broadcast_green: "#00B140"
typography:
  editorial_display_serif: { family: "Newsreader", weights: [400, 500, 600] }
  ruler_graduations_telemetry: { family: "IBM Plex Mono", weights: [400, 500, 600] }
  studio_controls_captions: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full-viewport 100vw x 100vh zero-scroll stage; the 16:9 logical documentary frame (1920x1080) occupies 85%+ of viewport centered cleanly, allocating the upper 54% to the archival milestone dossier card, middle 24% to the full-bleed Swiss tick-mark ruler and vermilion crosshair needle, and lower 22% to the ordinal epoch progress rail and telemetry strip."
radius: "Crisp Swiss editorial geometry: 4px architectural corners on archival milestone cards with hairline registration crosses (+), sharp 0px ruler ticks, 12px radius on the floating corner chrome toolbar."
---

# Scrolling History Era Timeline FX — Design System

## Overview
A pure studio-stage 60fps horizontal documentary era timeline generator featuring a four-tier Swiss tick-mark ruler, inertia deceleration curves, magnetic milestone lock-on with archival serif stat cards and vector schematic glyphs, synthesized Web Audio mechanical ratchet clicks, live milestone/palette editing, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Documentary filmmakers, video essayists, science explainers, editorial motion studios, and educators producing chronological or phased visual breakdowns.
- Tone: Archival Swiss documentary authority: deep matte obsidian, burnished brass precision instruments, crisp vermilion crosshair telemetry, and dignified editorial serif hierarchy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Obsidian** `#0B0C0E` — Primary full-viewport matte studio canvas with subtle radial vignette to #060708
- **Smoked Vellum** `#14161B` — Elevated archival milestone dossier card background with fine brass border and corner registration marks
- **Editorial Bone** `#F3EFE6` — High-contrast Newsreader serif milestone titles and primary card reading ink
- **Burnished Brass** `#D6A954` — Default primary accent for major ruler ticks, key metric figures, vector schematics, and progress rail
- **Swiss Signal Vermilion** `#E04632` — Center-stage vertical playhead hairline needle, top chevron reticle, and active era lock dot
- **Ash Slate** `#8B909C` — Subordinate ruler graduations, tabular sub-tick markers, and archival card explanatory captions
- **Telemetry Teal** `#2A9D8F` — Secondary relative-scale telemetry bar and schematic wave highlight inside milestone cards
- **Chroma Broadcast Green** `#00B140` — Optional chroma-key green backdrop mode for instant NLE compositing

## Typography
- **Editorial Display Serif** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Ruler Graduations & Telemetry** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.
- **Studio Controls & Captions** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100vh zero-scroll stage; the 16:9 logical documentary frame (1920x1080) occupies 85%+ of viewport centered cleanly, allocating the upper 54% to the archival milestone dossier card, middle 24% to the full-bleed Swiss tick-mark ruler and vermilion crosshair needle, and lower 22% to the ordinal epoch progress rail and telemetry strip.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure Canvas 2D precision vector graphics: four-tier Swiss ruler graduations, vermilion optical crosshair reticle with micro-vernier scale, archival card corner registration marks, subtle cached procedural film grain overlay, and six bespoke animated technical schematic diagrams (Movable Type letterpress matrix, Telegraph Line Morse waveform, Broadcast Wave dipole arcs, Silicon Switch die bus, Optical Fiber photonic refraction conduit, Neural Fabric node lattice). Zero raster photographs, zero real brand marks, zero calendar years.

## Shapes
- Border radius: Crisp Swiss editorial geometry: 4px architectural corners on archival milestone cards with hairline registration crosses (+), sharp 0px ruler ticks, 12px radius on the floating corner chrome toolbar. (token: `none`)

## Components
- Full-Viewport 60fps Documentary Timeline Stage (Occupies 100vw x 100vh with zero top navbar, zero permanent sidebar, zero marketing prose, and zero footer. Scales cleanly across 1440x900 desktop and 390x844 mobile viewports while occupying 85%+ of available screen space with zero overflow.)
- Corner Transport & Epoch Scrubber Dock (Pinned 16px inset from the bottom-right edge on desktop and docked cleanly along the bottom edge on 390px mobile without obstructing the central ruler or dossier card.)
- Collapsible Milestone & Motion Customization Drawer (348px floating smoked-obsidian glass panel anchored above the bottom-right corner dock (full-width sheet on mobile) with internal scroll and instant zero-latency Canvas feedback.)
- Offline 60fps WebM & 2x PNG Export Panel (Compact floating popover card anchored above the bottom-right dock with clear format specifications and export progress bar.)
- Copyable Web / HyperFrames / Remotion Code Drawer (460px floating dark monospace drawer anchored above the bottom-right dock (responsive sheet on mobile) with tab bar and scrollable code pane.)

## Do's and Don'ts
- Don't: Do NOT include any calendar dates, four-digit years, century numbers, or copyright stamps anywhere in the ruler graduations, milestone cards, UI labels, or exported artwork — use ordinal Era/Epoch/Phase indices only.
- Don't: Do NOT mention any real media publications, broadcast networks, video platforms, or proprietary editing software brand names anywhere in copy, code, or comments.
- Don't: Do NOT add a top navigation bar, permanent side panel, marketing paragraphs, feature cards, or footer — present a pure studio stage with controls folded into a bottom-right data-vf-stage-chrome wrapper.
- Don't: Do NOT render an empty or blank stage on frame 0 (t = 0.00s); the ruler, center reticle, and ERA 01 dossier card must be immediately visible and razor-sharp.
- Don't: Do NOT load external CDN fonts, remote audio files, or remote images — bundle all fonts via Fontsource and synthesize all graphics and Web Audio ratchet foley locally with zero network requests.
- Don't: Do NOT enable source maps in production (build.sourcemap must be false) and always configure Vite base: './'.
- Don't: Do NOT use non-deterministic Math.random() inside renderAt(t); all grain tiles, curves, and schematic animations must be 100% deterministic for frame-accurate scrubbing and WebM export.
- Don't: Do NOT mention VibeFather or any third-party template marketplace anywhere inside the generated app.

## Motion
- 12.00-second seamless deterministic timeline (720 frames at 60fps) traversing six ordinal milestones (2.00s per epoch chapter) driven strictly by pure renderAt(t) math.
- Frame 0 (t = 0.00s) opens cleanly locked onto ERA 01 (Movable Type) with the Swiss tick ruler, vermilion reticle, and archival dossier card fully rendered and crisp — never empty on initial load.
- Each 2.00-second milestone beat splits into a 1.15s magnetic lock-on dwell phase and a 0.85s high-inertia horizontal ruler glide phase.
- During the 1.15s lock-on dwell, the elevated dossier card reveals cleanly via subtle vertical translation + hairline brass border perimeter trace, animates its bespoke Canvas vector schematic emblem, and fills its relative-capacity progress gauge.
- During the 0.85s glide, the previous card retracts smoothly while the four-tier tick ruler accelerates leftward under the chosen speed curve (Quintic Inertia default, Expo Decel, or Spring Overshoot), generating crisp velocity-scaled tick trail highlights and a live speed readout in the telemetry strip before decelerating magnetically onto the next Era marker.
- Sub-tick graduations (01.2, 01.4, 01.6, 01.8...) glide smoothly beneath the fixed vermilion center needle while major Era badges lift in brightness and scale slightly as they enter the central magnetic lock zone.
- At t = 11.15s-12.00s, a smooth return-sweep or circular wrap glides cleanly back to ERA 01 so looping playback and exported WebM reels repeat seamlessly.
- Respect prefers-reduced-motion by pausing autoplay on load at the signature keyframe (t = 4.35s, cleanly locked on ERA 03 · Broadcast Wave with its archival dossier card, dipole transmission schematic, and graduated ruler fully visible) while keeping manual scrubbing, Era jumping, and export active.

## Imagery
100% pure Canvas 2D precision vector graphics: four-tier Swiss ruler graduations, vermilion optical crosshair reticle with micro-vernier scale, archival card corner registration marks, subtle cached procedural film grain overlay, and six bespoke animated technical schematic diagrams (Movable Type letterpress matrix, Telegraph Line Morse waveform, Broadcast Wave dipole arcs, Silicon Switch die bus, Optical Fiber photonic refraction conduit, Neural Fabric node lattice). Zero raster photographs, zero real brand marks, zero calendar years.

## Tone
Archival Swiss documentary authority: deep matte obsidian, burnished brass precision instruments, crisp vermilion crosshair telemetry, and dignified editorial serif hierarchy.

---
— Prompt by VibeFather · https://vibefather.ai/t/scrolling-history-era-timeline-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
