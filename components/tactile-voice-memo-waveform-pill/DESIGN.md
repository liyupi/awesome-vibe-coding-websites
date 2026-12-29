---
name: "Tactile Voice Memo Waveform Pill"
rounded: "full"
colors:
  acoustic_vermilion: "#E85D3F"
  warm_amber_peak: "#F59E0B"
  studio_teal: "#14B8A6"
  velvet_slate_glass: "#0F1624"
  anodized_obsidian: "#0A0D12"
  archival_warm_paper: "#F5F3EE"
  frosted_rim: "#2A3447"
  porcelain_ink: "#F8FAFC"
  slate_whisper: "#94A3B8"
typography:
  brand_wordmark_speaker_title_studio_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  memo_captions_transcript_peek_lines_control_dock_labels: { family: "DM Sans", weights: [400, 500, 600] }
  tabular_elapsed_total_timers_1x_1_5x_2x_speed_badge_scrub_tooltip_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Viewport-centered atomic studio rhythm: min-h-dvh flex column with a crisp 56px top bar, spacious centered focal arena (px-3 sm:px-6, py-6 sm:py-10) centering the max-w-[600px] w-full Voice Memo Pill cleanly above the fold, and a compact max-w-[600px] w-full control dock underneath so both the 48-bar player and Copy TSX button remain immediately reachable at 1440x900 desktop and 390x844 mobile."
radius: "Primary Voice Memo Pill 32px capsule (rounded-[32px]) with 9999px circular Play/Pause trigger and 9999px Speed Pill, 9999px rounded stadium waveform bars (or 2px crisp ends in Needle mode), 16px control dock, 24px top corners on the slide-up code drawer."
---

# Tactile Voice Memo Waveform Pill — Design System

## Overview
A museum-grade standalone atomic UI component studio for [BRAND] centered on one generously scaled, immediately playable and scrubbable 48-bar Tactile Voice Memo Waveform Pill pre-loaded with a voice note from [SPEAKER_NAME] ([MEMO_TITLE], [MEMO_DURATION]). Features direct click and pointer-drag scrubbing across 48 live acoustic bars, spring Play/Pause icon morphing, a cycling 1x/1.5x/2x speed pill, a gesture-gated procedural Web Audio API warm melodic voice-pad preview with tactile micro-clicks, a single unified Glass/Obsidian/Paper theme switcher over calm refined backdrops, live waveform prop controls, and a slide-up copyable React + Tailwind v4 TSX drawer.

- Audience: Frontend engineers, design engineers, messaging app builders, and voice-AI interface teams integrating a high-craft tactile audio note capsule in React.
- Tone: Tactile acoustic hardware precision: warm coral-vermilion energy against velvety glass, anodized obsidian, and archival paper surfaces — calm, crisp, uncluttered.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Acoustic Vermilion** `#E85D3F` — Primary tactile accent ([ACCENT_HEX]) for played waveform bars, Play/Pause button glow, and Copy TSX CTA
- **Warm Amber Peak** `#F59E0B` — Subtle warm peak tint on active scrub tooltip, live playhead stem, and harmonic bar crests
- **Studio Teal** `#14B8A6` — Audio-active indicator LED, speed-boost highlight accent, and copied-code confirmation badge
- **Velvet Slate Glass** `#0F1624` — Default Glass theme calm deep canvas backdrop behind frosted translucent pill surface
- **Anodized Obsidian** `#0A0D12` — Obsidian theme deep matte hardware canvas paired with #141923 recessed pill chassis
- **Archival Warm Paper** `#F5F3EE` — Paper theme tactile daylight studio canvas paired with pure #FFFFFF pill surface and #18181B graphite ink
- **Frosted Rim** `#2A3447` — Crisp 1px optical edge hairlines and subtle pill borders in dark themes
- **Porcelain Ink** `#F8FAFC` — High-contrast primary speaker title, speed numeral, and active time readout on Glass and Obsidian themes
- **Slate Whisper** `#94A3B8` — Secondary duration text, muted waveform bars, and quiet studio labels

## Typography
- **Brand wordmark, speaker title & studio section labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Memo captions, transcript peek lines & control dock labels** — DM Sans (OFL), weights 400/500/600. Self-host the font files.
- **Tabular elapsed/total timers, 1x/1.5x/2x speed badge, scrub tooltip & TSX code viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport-centered atomic studio rhythm: min-h-dvh flex column with a crisp 56px top bar, spacious centered focal arena (px-3 sm:px-6, py-6 sm:py-10) centering the max-w-[600px] w-full Voice Memo Pill cleanly above the fold, and a compact max-w-[600px] w-full control dock underneath so both the 48-bar player and Copy TSX button remain immediately reachable at 1440x900 desktop and 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn interactive SVG and optical CSS craft: crisp 48-bar responsive vector waveform scrubber with gradient progress mask and hover stem, custom geometric [BRAND] acoustic-capsule SVG emblem, animated live-playing audio ring pulse, and serene diffuse studio lighting across Glass, Obsidian, and Paper themes (zero external images or bitmaps).

## Shapes
- Border radius: Primary Voice Memo Pill 32px capsule (rounded-[32px]) with 9999px circular Play/Pause trigger and 9999px Speed Pill, 9999px rounded stadium waveform bars (or 2px crisp ends in Needle mode), 16px control dock, 24px top corners on the slide-up code drawer. (token: `full`)

## Components
- Minimal Studio Header Bar (Full-width h-14 max-w-[1040px] w-full mx-auto px-3 sm:px-6 flex items-center justify-between gap-2 with crisp 1px bottom divider adapting cleanly to Glass, Obsidian, and Paper themes with zero horizontal overflow at 390px.)
- Calm Acoustic Stage & Centered 48-Bar Voice Memo Pill (Flex-1 centered stage arena keeping the entire 48-bar Voice Memo Pill comfortably scaled and immediately playable above the fold at 1440x900 desktop and cleanly fitted inside 390x844 mobile (with all 48 bars crisp, individually visible, and finger-scrubbable inside a single responsive SVG/flex well, zero clipping or overflow).)
- Compact Track & Acoustic Prop Control Dock (Centered rounded-2xl dock adapting materiality to Glass, Obsidian, or Paper. Desktop arranges track pills cleanly above a balanced horizontal prop bar; 390px mobile stacks into neat >= 44px touch-friendly rows with the "Copy TSX" button always comfortably accessible and zero horizontal overflow.)
- Slide-Up Copyable React TSX & Web Audio Code Drawer (Fixed bottom drawer with soft translucent scrim, sticky tab header and Copy action, and self-contained horizontal scrolling inside the JetBrains Mono `<pre>` viewer; dismisses via Escape, scrim tap, or close button.)

## Do's and Don'ts
- Don't: NEVER create hard-edged gradient ribbons, neon diagonal stripes, or harsh striped bands in any backdrop; keep Glass, Obsidian, and Paper studio stages calm, velvety, and refined.
- Don't: NEVER duplicate the Glass/Obsidian/Paper theme switcher in both the header and control dock; render ONE unified theme switcher in the header only.
- Don't: NEVER autoplay Web Audio on page load and never load external .mp3 or .wav audio files; strictly synthesize the warm melodic voice-pad preview and tactile ticks via the Web Audio API only after a direct user gesture, with a clear mute/unmute toggle in the top bar.
- Don't: NEVER render fewer than 48 waveform bars or make them static; all 48 bars must be individually visible, clickable, and smoothly pointer-draggable on both 1440x900 desktop and 390x844 mobile.
- Don't: NEVER display keyboard shortcut chips or keyboard legends on touch/coarse-pointer devices; hide them cleanly with both Tailwind hidden sm:inline-flex and @media (hover: none), (pointer: coarse).
- Don't: NEVER render 'VibeFather' or 'Template by VibeFather' anywhere inside the demo UI, voice note metadata, transcript lines, copyable TSX snippets, or footer.
- Don't: NEVER include external CDN URLs (cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, fonts.googleapis.com, fonts.gstatic.com) anywhere in index.html, TypeScript, CSS, comments, or copyable code strings.
- Don't: NEVER use href='./' or bare directory links; use semantic <button type='button'> elements or href='#' with event.preventDefault().
- Don't: NEVER mention real messaging apps, voice recorder apps, podcast platforms, audio hardware brands, or calendar dates/years anywhere in the studio.
- Don't: NEVER emit production source maps (build.sourcemap: false), never hide content behind clip-path + IntersectionObserver, and ensure zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Play/Pause trigger performs a crisp tactile press detent (scale 0.92 -> 1) while morphing smoothly between Play triangle and dual Pause bars with spring easing (stiffness 460, damping 28).
- All 48 waveform bars respond smoothly to pointer click, continuous Pointer Capture drag scrubbing, and hover preview—lifting bars subtly under the pointer while displaying a floating tabular timestamp tooltip directly over the scrub position.
- During active playback, bars surrounding the moving playhead perform subtle organic harmonic bounce synchronized to the procedural Web Audio voice-pad envelope (respecting prefers-reduced-motion by keeping steady crisp progress fill).
- Cycling the speed pill (1x -> 1.5x -> 2x) animates a vertical spring odometer flip inside the pill capsule and smoothly adjusts both playback clock rate and Web Audio synth cadence.
- Switching Glass, Obsidian, or Paper themes transitions background luminance, frosted specular borders, and bar contrast smoothly over 260ms with zero layout jump.
- Gesture-gated Web Audio API synthesizer plays a warm melodic chordal voice-pad preview on Play plus whisper-soft mechanical ticks on scrub steps and speed switches, always controllable via the top-bar mute toggle.

## Imagery
100% code-drawn interactive SVG and optical CSS craft: crisp 48-bar responsive vector waveform scrubber with gradient progress mask and hover stem, custom geometric [BRAND] acoustic-capsule SVG emblem, animated live-playing audio ring pulse, and serene diffuse studio lighting across Glass, Obsidian, and Paper themes (zero external images or bitmaps).

## Tone
Tactile acoustic hardware precision: warm coral-vermilion energy against velvety glass, anodized obsidian, and archival paper surfaces — calm, crisp, uncluttered.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-voice-memo-waveform-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
