---
name: "Floating Glass Audio Trim Pill"
rounded: "full"
colors:
  pure_deep_obsidian: "#070A10"
  refractive_glass_body: "#0E1525"
  waveform_well_abyss: "#080D18"
  muted_slate_bar: "#2A364B"
  fresnel_glass_rim: "#334155"
  optical_white_ink: "#F1F5F9"
  cool_slate_telemetry: "#94A3B8"
  luminous_emerald_trim: "#10B981"
  prism_cyan_edge: "#22D3EE"
  ice_specular_beam: "#A5F3FC"
typography:
  clip_title_pill_header_accent: { family: "Space Grotesk", weights: [500, 600, 700] }
  fade_in_out_toggles_controls_popover_code_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  tabular_start_end_duration_pills_01_2s_06_0s_4_8s_format_tag_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE sleek floating optical-glass audio trimmer bar over generous #070A10 deep obsidian breathing room. Desktop pill width clamp(560px, 52vw, 680px) with 22px internal padding, compact header bar (clip title + crisp start/end/duration tabular pill), 104px tall recessed 64-bar waveform rail with >=20px wide magnetic grab targets on both crop handles, and sleek bottom transport bar (Play/Pause button, live playhead timer, Fade-In & Fade-Out tactile toggle pills, Mute button). Mobile 390x844 spans calc(100vw - 24px) with crisp responsive waveform bars, wrapping transport pills, >=44px touch targets, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "28px refractive glass pill chassis with crisp top-left Fresnel specular border; 16px recessed 64-bar waveform trough; 9999px circular Play/Pause transport button, tabular timecode pill, Fade-In/Out pills, and bottom-right corner chrome capsule; 8px sculpted magnetic crop handles."
---

# Floating Glass Audio Trim Pill — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure deep obsidian solid canvas (#070A10) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE sleek translucent refractive glass audio-clip range trimmer bar labeled '[CLIP_TITLE]' ('[BRAND] · [CLIP_META]') featuring a 64-bar interactive sculpted waveform (8.0s total duration), pointer-draggable left and right magnetic crop handles highlighting the active clip region in luminous emerald-to-cyan (#10B981 -> #22D3EE) with default pre-trimmed window '01.2s – 06.0s · 4.8s', a live '[PLAY_LABEL]' / Pause toggle sweeping a glowing vertical playhead smoothly across the trimmed loop with a real gentle gesture-gated Web Audio ambient chord synth + mute toggle, crisp start/end/duration tabular monospace pills, and interactive Fade-In and Fade-Out envelope toggles that render luminous diagonal fade curves over the waveform ends and audibly ramp the live chord gain. Mute toggle, Controls popover (Clip Waveform Presets, Magnetic 0.2s Snap toggle, Reset Crop 01.2s–06.0s), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Audio product designers, AI voice and podcast toolmakers, video-editor engineers, and UI craftsmen building refractive glass timeline controls in React and Tailwind CSS.
- Tone: Refractive optical glass precision, deep obsidian calm, luminous emerald-cyan audio energy, and machined magnetic tactility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Deep Obsidian** `#070A10` — Default uniform 100dvh pure solid studio stage canvas
- **Refractive Glass Body** `#0E1525` — Translucent optical-glass trimmer pill surface with subtle top Fresnel sheen
- **Waveform Well Abyss** `#080D18` — Recessed horizontal 64-bar waveform rail trough and timecode pill well
- **Muted Slate Bar** `#2A364B` — Inactive waveform bars outside the trimmed start/end handles
- **Fresnel Glass Rim** `#334155` — 1px optical glass chassis hairline paired with top white/25 specular catchlight
- **Optical White Ink** `#F1F5F9` — Clip title, tabular timecodes, active toggle labels, and play icon (>14:1 contrast)
- **Cool Slate Telemetry** `#94A3B8` — Format badge, inactive toggle copy, and waveform ruler ticks (>6.4:1 contrast)
- **Luminous Emerald Trim** `#10B981` — Active trimmed waveform lower gradient, active Fade toggle indicator, and playhead aura
- **Prism Cyan Edge** `#22D3EE` — Active waveform peaks, magnetic crop handles, sweeping playhead beam, and fade curve stroke
- **Ice Specular Beam** `#A5F3FC` — Glowing playhead needle core and active crop handle top specular highlight

## Typography
- **Clip title & pill header accent** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Fade-In/Out toggles, Controls popover & Code drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular start/end/duration pills (01.2s – 06.0s · 4.8s), format tag & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE sleek floating optical-glass audio trimmer bar over generous #070A10 deep obsidian breathing room. Desktop pill width clamp(560px, 52vw, 680px) with 22px internal padding, compact header bar (clip title + crisp start/end/duration tabular pill), 104px tall recessed 64-bar waveform rail with >=20px wide magnetic grab targets on both crop handles, and sleek bottom transport bar (Play/Pause button, live playhead timer, Fade-In & Fade-Out tactile toggle pills, Mute button). Mobile 390x844 spans calc(100vw - 24px) with crisp responsive waveform bars, wrapping transport pills, >=44px touch targets, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code refractive glass CSS optics, custom SVG/DOM 64-bar audio waveform with fade envelope overlays, glowing playhead beam, and Lucide vector icons — zero external images, audio files, or CDN requests.

## Shapes
- Border radius: 28px refractive glass pill chassis with crisp top-left Fresnel specular border; 16px recessed 64-bar waveform trough; 9999px circular Play/Pause transport button, tabular timecode pill, Fade-In/Out pills, and bottom-right corner chrome capsule; 8px sculpted magnetic crop handles. (token: `full`)

## Components
- Deep Obsidian Pure Studio Stage (min-h-[100dvh] w-full bg-[#070A10] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Glass Trimmer Header & Tabular Timecode Readout (flex flex-wrap items-center justify-between gap-2.5 pb-4.)
- Interactive 64-Bar Waveform & Magnetic Crop Handles (relative h-[108px] w-full rounded-[16px] bg-[#080D18] border border-white/10 px-3 py-3 select-none touch-none overflow-hidden.)
- Transport Controls, Fade-In/Out & Mute Strip (mt-4 flex flex-wrap items-center justify-between gap-2.5 pt-3.5 border-t border-white/10.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, audio editor sidebar, marketing hero copy, or page footer outside the centered Floating Glass Audio Trim Pill.
- Don't: Do NOT bleed ambient radial glow gradients to the outer viewport edges; keep the outer 100dvh canvas strictly uniform solid #070A10 and clip any glass sheen strictly inside the rounded pill.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute dates anywhere on the trimmer pill.
- Don't: Do NOT use real DAW, audio plugin, or podcast platform trademarks (no Logic, Ableton, Descript, Riverside, Audacity, Apple).
- Don't: Do NOT load external audio files, images, CDN fonts, or external network requests; synthesize the ambient chord loop and magnetic detent clicks strictly via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow horizontal overflow or cramped unclickable handles at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside FloatingAudioTrimPill.tsx or the exported Copy TSX snippet.

## Motion
- Magnetic crop handle drag: direct 1:1 60fps pointer tracking with active cyan Fresnel rim brightening, soft magnetic 0.2s snap micro-detent tick, and instant tabular timecode update.
- Live playhead sweep: requestAnimationFrame 60fps glowing cyan vertical beam traversing smoothly from startSec to endSec in a seamless loop, softly illuminating each waveform bar as it passes.
- Fade-In and Fade-Out envelope morph: 220ms smooth SVG diagonal curve reveal/fade on the trimmed waveform ends synchronized with real Web Audio gain ramping.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, remove decorative aura pulses while keeping crisp playhead movement and handle dragging fully responsive.

## Imagery
100% pure code refractive glass CSS optics, custom SVG/DOM 64-bar audio waveform with fade envelope overlays, glowing playhead beam, and Lucide vector icons — zero external images, audio files, or CDN requests.

## Tone
Refractive optical glass precision, deep obsidian calm, luminous emerald-cyan audio energy, and machined magnetic tactility.

---
— Prompt by VibeFather · https://vibefather.ai/t/floating-glass-audio-trim-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
