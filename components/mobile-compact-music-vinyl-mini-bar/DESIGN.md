---
name: "Mobile Compact Music Vinyl Mini Bar"
rounded: "full"
colors:
  obsidian_studio_backdrop: "#090A0E"
  smoked_glass_player_shell: "#12151E"
  vinyl_groove_matte_black: "#0B0D12"
  electric_violet_primary: "#8B5CF6"
  luminous_cyan_secondary: "#22D3EE"
  coral_sunset_track_accent: "#F43F5E"
  crisp_porcelain_ink: "#F4F6FB"
  muted_slate_ink: "#8B93A7"
typography:
  track_titles_artist_labels_ui_controls: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  elapsed_timers_audio_spec_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Centered zero-chrome studio composition with w-[min(368px,calc(100vw-32px))] morphing dark-glass container: Expanded Full Vinyl Sheet uses 20px padding with 208px centerpiece vinyl platter and balanced 16px vertical rhythm; Collapsed Floating Mini-Player Bar compacts cleanly to a 76px-tall pill with 12px horizontal padding and 48px spinning mini disc."
radius: "30px outer Expanded Vinyl Sheet, 24px Compact Floating Mini-Player Bar, 9999px vinyl disc, play/pause orb, progress rail, and corner stage-chrome pill, 14px Controls/Code drawers."
---

# Mobile Compact Music Vinyl Mini Bar — Design System

## Overview
A museum-grade standalone Mobile Floating Mini-Player Bar that expands and collapses smoothly via spring choreography into a Full Cover Art Vinyl Audio Sheet on a zero-chrome obsidian studio stage (#090A0E). Crafted for [BRAND], the dark-glass component showcases a spinning procedural SVG vinyl record with geometric label art, live stereo visualizer bars driven by a pure Web Audio API synthesized ambient beat loop, a pointer-scrubbable progress rail, and fluid morph transitions between compact mini-bar and full cover sheet.

- Audience: Design engineers, creative frontend developers, and mobile app teams building high-craft audio players, persistent bottom mini-bars, and Web Audio soundscape widgets.
- Tone: Atmospheric, tactile, hardware-inspired dark glass audio precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Studio Backdrop** `#090A0E` — Pure solid full-viewport studio stage canvas
- **Smoked Glass Player Shell** `#12151E` — Translucent dark glass housing for both expanded vinyl sheet and compact floating mini-bar
- **Vinyl Groove Matte Black** `#0B0D12` — Procedural vinyl platter body with etched concentric groove rings
- **Electric Violet Primary** `#8B5CF6` — Track 1 ambient halo, stereo visualizer peak glow, and active progress rail gradient start
- **Luminous Cyan Secondary** `#22D3EE` — Progress rail highlight tip, live stereo bar sheen, and active audio indicator
- **Coral Sunset Track Accent** `#F43F5E` — Track 2 bespoke vinyl sleeve label and dynamic ambient halo tint
- **Crisp Porcelain Ink** `#F4F6FB` — Primary track title, play button foreground, and active transport controls
- **Muted Slate Ink** `#8B93A7` — Artist credit, tabular duration timestamps, and secondary icons

## Typography
- **Track Titles, Artist Labels & UI Controls** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Elapsed Timers, Audio Spec & Code Inspector** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered zero-chrome studio composition with w-[min(368px,calc(100vw-32px))] morphing dark-glass container: Expanded Full Vinyl Sheet uses 20px padding with 208px centerpiece vinyl platter and balanced 16px vertical rhythm; Collapsed Floating Mini-Player Bar compacts cleanly to a 76px-tall pill with 12px horizontal padding and 48px spinning mini disc.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn visuals with zero external cover art or audio files: bespoke procedural SVG vinyl record featuring etched groove rings, stationary diagonal studio light reflection, center spindle hole, articulated tonearm, and 3 distinct geometric abstract center sleeve label artworks matching each track's mood palette.

## Shapes
- Border radius: 30px outer Expanded Vinyl Sheet, 24px Compact Floating Mini-Player Bar, 9999px vinyl disc, play/pause orb, progress rail, and corner stage-chrome pill, 14px Controls/Code drawers. (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Stage (min-h-screen w-full overflow-x-hidden bg-[#090A0E] flex items-center justify-center p-4 relative, with a restrained track-reactive radial ambient halo centered strictly behind the player.)
- Morphing Vinyl Audio Sheet & Compact Mini-Player Bar (w-[min(368px,calc(100vw-32px))] bg-[#12151E]/95 backdrop-blur-xl border border-white/10 shadow-[0_30px_80px_-24px_rgba(0,0,0,0.88),inset_0_1px_0_rgba(255,255,255,0.09)] overflow-hidden relative transition-all. Expanded state uses rounded-[30px] p-5 flex flex-col gap-4; Collapsed Mini-Bar uses rounded-[24px] px-3 py-3 h-[76px] flex items-center gap-3.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome on the outer wrapper. Drawers constrain width to min(340px, calc(100vw - 32px)) and max-h-[70vh] overflow-y-auto for 0px overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, navbar, hero headline, descriptive paragraph, or visible page footer outside the standalone morphing vinyl player; keep the studio backdrop pure #090A0E obsidian.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code wrapper (including its popovers and the subtle [CREDIT] link inside the Controls drawer).
- Don't: Do NOT load external MP3/WAV audio files, cover images, CDN fonts, or remote scripts; synthesize all ambient music and vinyl warmth strictly through the Web Audio API on user gesture and draw all vinyl artwork in SVG.
- Don't: Do NOT mention any real streaming services, record labels, real musicians, or mobile operating systems anywhere in UI copy or code.
- Don't: Do NOT display any release years, calendar dates, or wall-clock timestamps anywhere in the UI (only track playback duration like 01:12 / 03:28).
- Don't: Do NOT draw a fake smartphone frame, notch, status bar, or commercial hardware silhouette.
- Don't: Do NOT emit source maps in dist/ or use absolute /assets/ paths; keep vite base set to './' and guarantee zero horizontal overflow at 390x844 mobile and zero console errors.

## Motion
- Fluid spring morph between Expanded Full Cover Art Vinyl Sheet and Compact Floating Mini-Player Bar over 380ms (cubic-bezier(0.22, 1, 0.36, 1)) smoothly animating container height, padding, vinyl platter scale, and staggered control opacity; supports both button toggle and vertical drag-down/up gesture on the grabber bar.
- Procedural vinyl platter spins continuously while playing (smooth requestAnimationFrame angular rotation with gentle inertia deceleration on pause) while the specular light sheen stays fixed to simulate physical studio light.
- Articulated SVG tonearm smoothly pivots 14 degrees onto the vinyl edge over 320ms when playback starts and rests back cleanly when paused.
- Real-time 16-bar (expanded) and 5-bar (mini-bar) stereo visualizer updates at 60fps from the Web Audio AnalyserNode frequency buffer with silky spring falloff, settling into a calm low-amplitude resting line when paused.
- Pointer-captured progress rail scrubbing tracks horizontal drag 1:1 with touch-action: none, expanding the luminous playhead knob on press.
- All continuous rotation and visualizer animations honor prefers-reduced-motion: reduce with clean static high-contrast indicators.

## Imagery
100% pure code-drawn visuals with zero external cover art or audio files: bespoke procedural SVG vinyl record featuring etched groove rings, stationary diagonal studio light reflection, center spindle hole, articulated tonearm, and 3 distinct geometric abstract center sleeve label artworks matching each track's mood palette.

## Tone
Atmospheric, tactile, hardware-inspired dark glass audio precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-compact-music-vinyl-mini-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
