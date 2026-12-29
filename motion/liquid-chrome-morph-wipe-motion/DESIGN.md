---
name: "Liquid Chrome Morph Wipe Motion"
rounded: "full"
colors:
  deep_midnight_void: "#06070B"
  obsidian_glass_chamber: "#0D1018"
  platinum_prism_surface: "#141A27"
  liquid_mercury_silver: "#C8D0DC"
  mirror_specular_white: "#F7F9FC"
  smoked_mercury_trough: "#1B2130"
  iridescent_cobalt_fresnel: "#38BDF8"
  ultraviolet_thin_film_rim: "#A78BFA"
  champagne_titanium_glint: "#E9CFA4"
  signal_emerald_confirm: "#10B981"
typography:
  showcase_scene_headlines_synthesis_precision: { family: "Syne", weights: [700, 800] }
  popover_controls_presets_tint_chips: { family: "Inter", weights: [400, 500, 600] }
  scene_index_badges_scene_a_b_telemetry_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep midnight (#06070B) stage with zero page scroll and zero permanent top/side/bottom chrome. On 1440x900 desktop, the framed optical glass cinema canvas sits dead-center occupying ~84% width x ~80% height with generous midnight framing margins; on 390x844 mobile and 9:16 portrait mode, the stage adapts into a bespoke tall portrait cinema frame occupying ~90% width x ~80% height with bold stacked typography (all labels >= 12px effective rendered size, hero headline generously scaled) so there are zero giant empty bands and zero clipping. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "24px chamfered optical-glass outer viewport frame on desktop (18px on mobile); 999px full-pill scene indicator badges ('SCENE A · 01' / 'SCENE B · 02') and bottom-right floating action capsule; 16px on the dark frosted Controls/Export popover; 10px on tint swatches, inputs, and code tabs."
---

# Liquid Chrome Morph Wipe Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep midnight (#06070B) 60fps deterministic motion block showcasing a cinema-grade liquid mercury chrome morph wipe transition between two architectural high-contrast scenes ('SCENE A · [SCENE_A_TITLE]' and 'SCENE B · [SCENE_B_TITLE]'). At t = 0.00s, the focal stage is ALREADY rich, sharp, and visually captivating: Scene A ('SCENE A · SYNTHESIS') stands centered in bold sculptural Syne 800 silver-white typography over subtle optical crosshairs and an orbiting specular glass torus emblem, while a glossy crescent of molten liquid chrome with luminous iridescent Cobalt (#38BDF8) and Ultraviolet (#A78BFA) Fresnel edge reflections already crests and ripples along the right diagonal perimeter before sweeping cleanly across the viewport to reveal Scene B ('SCENE B · PRECISION') and sweeping seamlessly back in an 8.0-second deterministic loop exposed via window.__vfSeek(t). On initial load, only the live looping 60fps stage occupying >= 78% dead-center and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Motion designers, creative directors, launch marketers, and creative technologists building futuristic Y2K showreel transitions, hero stingers, and glossy metallic product reveal clips.
- Tone: Sculptural, liquid-metallic, optical, avant-garde Y2K cinema — pitch midnight void contrasted with mirror-polished mercury highlights and thin-film prismatic Fresnel edges.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Midnight Void** `#06070B` — Full-bleed 100dvh studio backdrop surrounding the sculpted chrome cinema stage
- **Obsidian Glass Chamber** `#0D1018` — Scene A dark glass interior plane with crisp optical reticle guides and subtle radial sheen
- **Platinum Prism Surface** `#141A27` — Scene B high-contrast cool slate-platinum interior plane with fine brushed grid and luminous ring geometry
- **Liquid Mercury Silver** `#C8D0DC` — Primary molten chrome wave body tone carrying sculpted reflective contour gradients
- **Mirror Specular White** `#F7F9FC` — Intense curved softbox studio reflection streaks cresting across the convex mercury spine
- **Smoked Mercury Trough** `#1B2130` — Deep internal concave shadow bands inside the liquid metal fold giving unmistakable 3D chrome volume
- **Iridescent Cobalt Fresnel** `#38BDF8` — Leading-edge chromatic Fresnel rim refraction and active optical accent along the sweeping fluid lip
- **Ultraviolet Thin-Film Rim** `#A78BFA` — Secondary prismatic thin-film interference halo trailing the liquid mercury crest
- **Champagne Titanium Glint** `#E9CFA4` — Warm specular gold-champagne highlight tone used in the Champagne tint preset and micro-caustic glints
- **Signal Emerald Confirm** `#10B981` — Subtle active playback telemetry dot and Code Drawer copied confirmation indicator

## Typography
- **Showcase Scene Headlines (SYNTHESIS / PRECISION)** — Syne (OFL), weights 700/800. Self-host the font files.
- **Popover Controls, Presets & Tint Chips** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Scene Index Badges (SCENE A / B), Telemetry & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep midnight (#06070B) stage with zero page scroll and zero permanent top/side/bottom chrome. On 1440x900 desktop, the framed optical glass cinema canvas sits dead-center occupying ~84% width x ~80% height with generous midnight framing margins; on 390x844 mobile and 9:16 portrait mode, the stage adapts into a bespoke tall portrait cinema frame occupying ~90% width x ~80% height with bold stacked typography (all labels >= 12px effective rendered size, hero headline generously scaled) so there are zero giant empty bands and zero clipping. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D molten liquid-mercury surface renderer on deep midnight (#06070B): multi-band studio softbox environment reflections warped smoothly along the fluid wave normal, dark concave smoked-mercury folds, dual thin-film iridescent Cobalt/Ultraviolet Fresnel rim strokes with subtle optical bloom, detached trailing chrome droplets with individual specular catch-lights, and two contrasting architectural dark-glass showcase scenes with geometric prism rings and crisp optical crosshairs. Zero external photos, bitmaps, or third-party logos.

## Shapes
- Border radius: 24px chamfered optical-glass outer viewport frame on desktop (18px on mobile); 999px full-pill scene indicator badges ('SCENE A · 01' / 'SCENE B · 02') and bottom-right floating action capsule; 16px on the dark frosted Controls/Export popover; 10px on tint swatches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Midnight 60fps Liquid Chrome Morph Stage (Fixed 100vw x 100dvh deep midnight (#06070B) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 78% focal dominance across 1440x900 desktop and 390x844 portrait mobile with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and zero horizontal overflow on 390x844 mobile.)
- On-Demand Chrome Tint, Scrubber & Export Popover (Fixed bottom-16 right-4 z-40 dark obsidian glass panel (bg-[#0D1018]/95 backdrop-blur-2xl border border-[#F7F9FC]/15 rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#090C13]/96 backdrop-blur-2xl border-l border-[#F7F9FC]/14 with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep midnight (#06070B) 100dvh stage must center the liquid-chrome morph showcase at >= 78% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on a blank, dark, or faded-in frame at t = 0.00s–0.80s: Scene A ('SCENE A · SYNTHESIS') must already be razor-sharp and balanced while an iridescent liquid-chrome crescent already crests visibly along the right perimeter from frame 0.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real trademarked brands, studios, software names, or competitors (no Apple, Sony, Balenciaga, After Effects, Blender, Figma, Linear, Stripe, Vercel), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; maintain zero console errors, bespoke portrait mobile layout (no tiny <12px labels or oversized empty bands), and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Pure deterministic 60fps seamless 8.0-second bidirectional loop (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderChromeWipeFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every multi-harmonic meniscus vertex, specular highlight streak, Fresnel rim thickness, trailing mercury droplet, and scene reveal mask is 100% reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.80s): Scene A ('SCENE A · SYNTHESIS') opens immediately at 100% sharp opacity and geometric contrast—framed by fine optical corner reticles, subtle concentric chrome ring geometry, and crisp silver-white typography—while an already-formed sculpted crescent of glossy molten liquid chrome with luminous Cobalt (#38BDF8) and Ultraviolet (#A78BFA) Fresnel rim reflections actively crests and ripples across the right ~26% diagonal edge of the stage so frame 0 is immediately magnetic and unmistakable.
- Forward Chrome Morph Wipe (0.80s–3.40s): A multi-harmonic procedural fluid front (sum of 4 phase-locked sinusoidal lobes with subtle surface-tension curvature and 6 trailing detached liquid-mercury beads) surges smoothly along a dramatic 18° diagonal from right to left using an asymmetric cubic-quintic ease-in-out curve. Behind the sweeping wave's glossy metallic ridge, an exact Canvas clip mask reveals Scene B ('SCENE B · PRECISION') with distinct cool platinum geometry, radial prism wireframe, and inverted high-contrast index pill while subtle horizontal specular refraction shimmers along the fluid boundary.
- Scene B Hold & Reverse Counter-Sweep (3.40s–8.00s): Scene B gleams sharply from 3.40s–4.70s while a reflective liquid mercury meniscus gathers and shimmers along the lower-left edge; from 4.70s–7.30s a counter-directional chrome morph wave sweeps diagonally left-to-right back into Scene A, settling smoothly from 7.30s–8.00s into the exact opening crescent pose at t = 0.00s for an invisible seamless loop.
- Tint-aware metallic specular shading & reduced-motion fallback: switching between Silver, Cobalt, and Champagne chrome tints dynamically recalculates the 7-stop environmental reflection map and dual-edge Fresnel interference colors in real time; under prefers-reduced-motion: reduce, pause deterministically at the signature diagonal mid-wipe hero frame (t = 2.05s, showing both Scene A and Scene B bisected cleanly by the gleaming iridescent liquid-chrome crest) while keeping scrubbing, tint presets, live text inputs, and exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D molten liquid-mercury surface renderer on deep midnight (#06070B): multi-band studio softbox environment reflections warped smoothly along the fluid wave normal, dark concave smoked-mercury folds, dual thin-film iridescent Cobalt/Ultraviolet Fresnel rim strokes with subtle optical bloom, detached trailing chrome droplets with individual specular catch-lights, and two contrasting architectural dark-glass showcase scenes with geometric prism rings and crisp optical crosshairs. Zero external photos, bitmaps, or third-party logos.

## Tone
Sculptural, liquid-metallic, optical, avant-garde Y2K cinema — pitch midnight void contrasted with mirror-polished mercury highlights and thin-film prismatic Fresnel edges.

---
— Prompt by VibeFather · https://vibefather.ai/t/liquid-chrome-morph-wipe-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
