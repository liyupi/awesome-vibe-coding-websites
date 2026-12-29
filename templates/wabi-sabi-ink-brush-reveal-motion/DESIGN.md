---
name: "Wabi-Sabi Ink Brush Reveal Motion"
rounded: "full"
colors:
  unbleached_washi_paper: "#F3EFE6"
  aged_mulberry_edge: "#E5DEC9"
  deep_sumi_charcoal: "#1C1A18"
  diluted_ink_wash: "#4E4942"
  kiln_ash_stone: "#7D766A"
  vermilion_hanko_seal: "#C43B2B"
  moss_patina_ink: "#556852"
typography:
  poised_serif_title_quiet_craft_editorial_edition_subtitle: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  tracked_atelier_micro_note_controls_popover_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  geometric_hanko_engraving_accent_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh raw unbleached washi paper (#F3EFE6) stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, generous contemplative negative space frames a luminous organic sumi-ink enso arc (~440px diameter, subtly imperfect hand-brushed openness toward the top-right) slightly offset for authentic wabi-sabi balance, gracefully cradling the crisp centered serif title 'QUIET CRAFT' (64px–72px Cormorant Garamond 600, refined wide letter-spacing) with 'VOLUME I' beneath a delicate 48px sumi hairline, accompanied by a tactile 54px x 54px carved vermilion geometric hanko seal (#C43B2B) anchored cleanly in the lower-right compositional quadrant with generous separation from the bottom-right capsule. On 9:16 and 390x844 mobile portrait, the enso arc scales cleanly to ~76% viewport width centered vertically above the serif title and vermilion hanko seal with >= 72px bottom safe clearance above the collapsed floating capsule and zero overlapping elements. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "4px organically distressed hand-carved corner edges on the vermilion geometric hanko seal; 999px full capsule on the bottom-right floating action capsule; 14px serene corners on the warm washi Controls/Export popover; 8px on inputs, preset buttons, and palette swatches."
---

# Wabi-Sabi Ink Brush Reveal Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed raw unbleached washi paper (#F3EFE6) 60fps deterministic Wabi-Sabi Japanese sumi-ink brand sting and title opener for fictional craft atelier [BRAND] ('Sora Kiln'). Right at t = 0.00s, the contemplative focal composition ALREADY rests gracefully on the paper—never empty or faded out—featuring a rich organic hand-brushed sumi-ink enso arc sweep rendered with authentic multi-bristle dry-brush kasure texture framing a poised, razor-sharp Cormorant Garamond serif title ('[TITLE_MAIN] · [VOLUME_SUB]', default 'QUIET CRAFT · VOLUME I'), a fine vertical sumi ink hairline rule, warm drifting kiln-ash particles, and a crisp vermilion (#C43B2B) carved geometric hanko seal in the corner. Across a seamless 7.5-second deterministic loop exposed via window.__vfSeek(t), the enso brush arc gently completes its feathered dry-bristle tail while organic wet-edge sumi tendrils bloom delicately outward into the washi fibers, the vermilion hanko seal delivers a dignified stamp impression pulse, and kiln-ash motes drift softly across the serene negative space before wrapping invisibly back to t = 0.00s. On initial load, only the live 60fps wabi-sabi washi stage occupying >= 84% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Ceramic studios, artisanal brands, architectural filmmakers, tea ateliers, book publishers, and contemplative creators crafting organic Japanese-inspired title stings.
- Tone: Serene wabi-sabi Japanese craft reverence — raw unbleached washi paper, deep organic sumi charcoal bristles, disciplined vermilion seal punctuation, and tranquil architectural stillness.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Unbleached Washi Paper** `#F3EFE6` — Full-bleed 100dvh raw organic handmade paper stage with delicate procedural mulberry fibers
- **Aged Mulberry Edge** `#E5DEC9` — Subtle warm deckle vignette and faint organic fiber inclusions across the washi sheet
- **Deep Sumi Charcoal** `#1C1A18` — Primary wet sumi-ink enso brush core, poised Cormorant Garamond title, and crisp typography
- **Diluted Ink Wash** `#4E4942` — Soft nijimi ink bleed tendrils feathering outward into paper fibers and secondary dry-bristle strokes
- **Kiln Ash Stone** `#7D766A` — Subtle subtitle tracking, fine 1px calligraphic alignment hairlines, and floating kiln-ash specks
- **Vermilion Hanko Seal** `#C43B2B` — Carved geometric corner artist seal stamp, active control accent, and focal warm vermilion punctuation
- **Moss Patina Ink** `#556852` — Subtle botanical accent in alternate washi theme and Code Drawer copied confirmation

## Typography
- **Poised Serif Title ('QUIET CRAFT') & Editorial Edition Subtitle** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Tracked Atelier Micro-Note, Controls Popover & Capsule Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Geometric Hanko Engraving Accent, Timecode & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh raw unbleached washi paper (#F3EFE6) stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, generous contemplative negative space frames a luminous organic sumi-ink enso arc (~440px diameter, subtly imperfect hand-brushed openness toward the top-right) slightly offset for authentic wabi-sabi balance, gracefully cradling the crisp centered serif title 'QUIET CRAFT' (64px–72px Cormorant Garamond 600, refined wide letter-spacing) with 'VOLUME I' beneath a delicate 48px sumi hairline, accompanied by a tactile 54px x 54px carved vermilion geometric hanko seal (#C43B2B) anchored cleanly in the lower-right compositional quadrant with generous separation from the bottom-right capsule. On 9:16 and 390x844 mobile portrait, the enso arc scales cleanly to ~76% viewport width centered vertically above the serif title and vermilion hanko seal with >= 72px bottom safe clearance above the collapsed floating capsule and zero overlapping elements. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D unbleached washi paper (#F3EFE6) composition: tiled deterministic mulberry-bark paper fibers, 28-bristle organic hand-brushed sumi-ink enso sweep with dry-brush kasure texture, seeded capillary nijimi ink tendrils, carved vermilion geometric hanko seal with negative-space frame lines and monogram, and floating kiln-ash specks. Zero external brush PNGs, stock calligraphy, or third-party trademarks.

## Shapes
- Border radius: 4px organically distressed hand-carved corner edges on the vermilion geometric hanko seal; 999px full capsule on the bottom-right floating action capsule; 14px serene corners on the warm washi Controls/Export popover; 8px on inputs, preset buttons, and palette swatches. (token: `full`)

## Components
- Full-Bleed Washi Paper 60fps Sumi-Ink Reveal Stage (Fixed 100vw x 100dvh raw unbleached washi paper (#F3EFE6) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 84% focal dominance across 1440x900 desktop and 390x844 portrait mobile (gracefully proportioned enso, crisp legible serif title, clean corner hanko seal, and >= 72px bottom safe clearance above the collapsed capsule) and zero page scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Wabi-Sabi Title, Paper Palette & Export Popover (Fixed bottom-16 right-4 z-40 warm washi glass panel (bg-[#F8F4EC]/96 backdrop-blur-2xl border border-[#1C1A18]/14 rounded-2xl p-4 shadow-2xl text-[#1C1A18]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#1A1816]/97 backdrop-blur-2xl border-l border-[#E5DEC9]/18 text-[#F3EFE6] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed raw unbleached washi paper (#F3EFE6) 100dvh stage must center the sumi-ink enso, serif title, and vermilion hanko seal at >= 84% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on bare empty washi paper or hidden text during t = 0.00s–1.20s: right from t = 0.00s, the hand-brushed sumi-ink enso arc sweep, poised 'QUIET CRAFT · VOLUME I' serif title, and crisp vermilion geometric hanko seal MUST already be gracefully composed and unmistakably legible.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real Japanese craft brands, calligrapher names, or copyrighted brushstroke images, and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, serene centered mobile framing at 390x844 with >= 72px bottom safe clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 7.5-second cycle (450 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderWabiInkFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every bristle stroke, ink tendril feather, hanko seal impression, and kiln-ash drift coordinate is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.20s): NEVER open on empty blank washi paper or invisible text! Right at t = 0.00s, the multi-bristle sumi-ink enso arc is ALREADY gracefully swept through 82% of its organic curve with rich wet charcoal core and authentic kasure dry-brush streaks, the poised serif title 'QUIET CRAFT · VOLUME I' is ALREADY razor-sharp and fully legible, and the crisp vermilion geometric hanko seal is clearly present in the lower corner.
- Dry-Brush Tail Completion & Ink Tendril Feathering (0.00s–2.20s): Over the opening 1.80s, the final feathered dry-brush bristle wisps glide organically from 82% to 100% of the enso arc while 18 delicate seeded wet-ink nijimi tendrils slowly capillary-bleed 6px–18px outward from the richest ink reservoirs into the surrounding washi paper fibers.
- Vermilion Hanko Seal Impression Pulse (2.20s–3.40s): The carved vermilion geometric hanko seal (#C43B2B) executes a refined tactile seal-press pulse (subtle downward scale 1.07 -> 1.00 over 380ms with delicate translucent vermilion pigment absorption halo settling into the washi grain) synchronized cleanly with the optional temple-bell Web Audio harmonic chime.
- Contemplative Hold & Seamless Periodic Wrap (3.40s–7.50s): From 3.40s–5.70s the complete ink enso, feathered tendrils, poised title, and vermilion hanko rest in calm equilibrium while 28 translucent kiln-ash motes drift lazily upward with gentle sinusoidal sway; from 5.70s–7.50s the farthest dry-brush wisps and outermost capillary halo gently exhale back to exact t = 0.00s geometry (never erasing the enso or title) for an imperceptible loop. Clicking the stage triggers a fresh hanko impression pulse and cycles presets; Spacebar toggles Play/Pause. Under prefers-reduced-motion: reduce, pause deterministically at t = 2.80s (full completed enso, feathered tendrils, crisp title, and stamped vermilion hanko seal) while live editing, scrubbing, and exports stay active.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D unbleached washi paper (#F3EFE6) composition: tiled deterministic mulberry-bark paper fibers, 28-bristle organic hand-brushed sumi-ink enso sweep with dry-brush kasure texture, seeded capillary nijimi ink tendrils, carved vermilion geometric hanko seal with negative-space frame lines and monogram, and floating kiln-ash specks. Zero external brush PNGs, stock calligraphy, or third-party trademarks.

## Tone
Serene wabi-sabi Japanese craft reverence — raw unbleached washi paper, deep organic sumi charcoal bristles, disciplined vermilion seal punctuation, and tranquil architectural stillness.

---
— Prompt by VibeFather · https://vibefather.ai/t/wabi-sabi-ink-brush-reveal-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
