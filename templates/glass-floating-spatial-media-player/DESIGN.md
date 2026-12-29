---
name: "Glass Floating Spatial Media Player"
rounded: "none"
colors:
  pure_obsidian_stage: "#060911"
  refractive_smoked_glass: "#101626"
  specular_fresnel_rim: "#DCE8FF"
  glass_hairline_divider: "#242E45"
  luminous_frost_ink: "#F4F7FF"
  mist_slate_ink: "#8F9BB8"
  aurora_cyan_glow: "#5CE1E6"
  spatial_indigo_prism: "#7B61FF"
  nebula_rose_tint: "#E86FA8"
  orbital_teal_emerald: "#38D9A9"
typography:
  track_titles_play_state_labels_drawer_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  artist_subtitle_queue_tracks_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  tabular_elapsed_total_timecodes_spatial_badge_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage placing ONE compact refractive liquid-glass media player dead-center over generous #060911 obsidian whitespace. Desktop card width clamp(416px, 34vw, 468px) with 22px internal glass padding, 88px x 88px procedural cover tile, 16px vertical rhythm across cover/equalizer/scrubber/transport/queue zones, and >=44px touch targets. Mobile 390x844 spans calc(100vw - 28px) with 18px internal padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "24px liquid-glass outer player shell with hairline 1px Fresnel specular edge; 14px rounded square procedural album cover art; 9999px full pill for scrubber rail, Play/Pause glass orb, equalizer bar caps, spatial micro-badge, and bottom-right corner chrome pill; 16px for Controls popover and inline queue rows."
---

# Glass Floating Spatial Media Player — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian canvas (#060911) with zero permanent headers, navbars, hero copy, sidebars, or footers. Presents ONE refractive liquid-glass floating mini media player featuring a crisp hairline 1px specular Fresnel rim, generative procedural aurora gradient album cover art drawn locally on canvas/SVG, a real Web Audio API polyphonic ambient/lo-fi chord progression synthesizer powering 3 selectable fictional tracks that genuinely play pleasant warm music when unmuted and Play is clicked, a live animated frequency bar equalizer fed by an AnalyserNode, a smooth pointer-draggable glass progress scrubber with tabular timecodes, and an expandable mini track-queue drawer nested cleanly inside the card. Mute toggle, optical glass Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner pill wrapped in data-vf-stage-chrome.

- Audience: Design engineers, creative frontend developers, and audio product teams crafting refractive spatial glass media widgets in React and Tailwind CSS.
- Tone: Luminous, spatial, nocturnal obsidian, calm acoustic warmth, and precision refractive glass minimalism.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Obsidian Stage** `#060911` — Default uniform 100dvh pure solid studio backdrop
- **Refractive Smoked Glass** `#101626` — Translucent liquid-glass player shell core (layered with 72% alpha and backdrop blur)
- **Specular Fresnel Rim** `#DCE8FF` — Hairline 1px diagonal Fresnel specular border highlight and glass top-edge sheen
- **Glass Hairline Divider** `#242E45` — Subtle inner separation rules, scrubber track channel, and secondary button rings
- **Luminous Frost Ink** `#F4F7FF` — Track titles, primary icons, and active queue labels (>15:1 contrast)
- **Mist Slate Ink** `#8F9BB8` — Artist names, tabular timecodes, audio badge, and inactive track rows (>6.2:1 contrast)
- **Aurora Cyan Glow** `#5CE1E6` — Track 1 procedural cover art, equalizer peaks, and active scrubber aurora gradient start
- **Spatial Indigo Prism** `#7B61FF` — Track 1-2 aurora refraction midpoint, active queue accent, and liquid-glass sheen tint
- **Nebula Rose Tint** `#E86FA8` — Track 2 procedural aurora palette highlight and favorited heart accent
- **Orbital Teal Emerald** `#38D9A9` — Track 3 procedural aurora cover art and live audio active status dot

## Typography
- **Track titles, play state labels & drawer headers** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Artist subtitle, queue tracks & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular elapsed/total timecodes, spatial badge & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage placing ONE compact refractive liquid-glass media player dead-center over generous #060911 obsidian whitespace. Desktop card width clamp(416px, 34vw, 468px) with 22px internal glass padding, 88px x 88px procedural cover tile, 16px vertical rhythm across cover/equalizer/scrubber/transport/queue zones, and >=44px touch targets. Mobile 390x844 spans calc(100vw - 28px) with 18px internal padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn aurora gradient cover artwork via local Canvas/SVG, layered CSS liquid-glass Fresnel rim reflections, live frequency bars, and Lucide vector icons — zero raster images, audio files, or external URLs.

## Shapes
- Border radius: 24px liquid-glass outer player shell with hairline 1px Fresnel specular edge; 14px rounded square procedural album cover art; 9999px full pill for scrubber rail, Play/Pause glass orb, equalizer bar caps, spatial micro-badge, and bottom-right corner chrome pill; 16px for Controls popover and inline queue rows. (token: `none`)

## Components
- Pure Obsidian Studio Stage (min-h-[100dvh] w-full bg-[#060911] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.)
- Refractive Glass Shell, Procedural Cover Art & Live Equalizer (px-5 pt-5 pb-4 flex items-center gap-4; live 18-bar equalizer spans cleanly beneath track identity with 24px bar ceiling.)
- Draggable Glass Progress Scrubber & Transport Controls (px-5 pb-4 flex flex-col gap-4; transport row centered flex items-center justify-between max-w-[300px] mx-auto w-full.)
- Expandable Inline Mini Track-Queue Drawer (border-t border-white/10 px-4 py-3 flex flex-col gap-1.5; expandable list transitions smoothly inside the rounded-b-[24px] card footer.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing copy, full playlist page, sidebar, or page footer outside the floating glass media player.
- Don't: Do NOT paint large radial aurora halos or background gradients across the full-viewport #060911 studio backdrop; keep the outer viewport perimeter strictly pure uniform solid #060911.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT use real streaming service names, real musicians, real song titles, or external album art URLs.
- Don't: Do NOT display any calendar years or release dates anywhere in UI copy.
- Don't: Do NOT load external .mp3/.wav audio files, CDN fonts, or external network requests; synthesize all 3 pleasant ambient chord tracks purely via Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT start Web Audio playback automatically on page load before the first user gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never hide the player behind scroll or IntersectionObserver opacity-0 gating.
- Don't: Do NOT import demo chrome inside GlassSpatialMediaPlayer.tsx or the exported Copy TSX snippet.

## Motion
- Procedural aurora cover art drift: 60fps smooth silk-wave canvas/SVG motion inside the 88px album art frame that flows gently when playing and rests softly when paused.
- Live frequency bar equalizer: 18 vertical aurora bars driven by real Web Audio AnalyserNode FFT bands with smooth frame interpolation (28ms attack, 90ms decay).
- Draggable glass progress scrubber: fluid pointer-captured thumb scrubbing with specular bead scale-up (1.0 -> 1.25) and live tabular timecode readout.
- Inline mini track-queue drawer accordion: smooth 240ms cubic-bezier(0.22, 1, 0.36, 1) height and opacity expansion nested cleanly inside the lower glass shell.
- Tactile liquid-glass transport detents: Play/Pause orb and Prev/Next glass buttons compress crisply (scale 0.94) with soft Fresnel highlight shift.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, cover art freezes on a rich static aurora composition and equalizer/drawer updates transition cleanly without rapid oscillation.

## Imagery
100% procedural code-drawn aurora gradient cover artwork via local Canvas/SVG, layered CSS liquid-glass Fresnel rim reflections, live frequency bars, and Lucide vector icons — zero raster images, audio files, or external URLs.

## Tone
Luminous, spatial, nocturnal obsidian, calm acoustic warmth, and precision refractive glass minimalism.

---
— Prompt by VibeFather · https://vibefather.ai/t/glass-floating-spatial-media-player · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
