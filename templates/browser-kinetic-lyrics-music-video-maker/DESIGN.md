---
name: "Kinetic Lyrics Music Video Maker"
rounded: "full"
colors:
  theater_void: "#06070B"
  mastering_console: "#0F121A"
  anodized_surface: "#171C28"
  silver_screen_ivory: "#F3EFE6"
  studio_slate_ink: "#A6B0C6"
  vermilion_flare: "#FF4D3D"
  anamorphic_cyan: "#38D9F5"
  tungsten_gold: "#F4B860"
  signal_mint: "#34D399"
typography:
  sculptural_bold_display_for_swiss_impact_and_shatter_beat_kinetic_lyrics: { family: "Syne", weights: [600, 700, 800] }
  filmic_editorial_serif_roman_and_italic_for_analog_editorial_and_minimal_whisper_kinetic_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  precision_geometric_sans_for_mastering_console_ui_controls_and_neon_horizon_lyric_display: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  monospace_for_smpte_timecodes_lrc_timestamp_badges_bpm_fft_meters_and_frame_counters: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Balanced mastering-suite workstation grid at 1440x900: 56px top frosted transport/export bar, 296px left Audio & Visual Director dock, spacious central 60fps Cinema Canvas stage with 20px–28px matte framing, 328px right Timestamped Lyrics & LRC Cue dock, and a 112px bottom Interactive Waveform Transport & Cue Timeline dock plus slim 32px footer strip — all fitting cleanly within a single 100vh desktop screen with independent internal scrolling in side docks and zero wasted vertical void. On mobile (< 1024px), pin the compact live 16:9 cinema canvas and compact Play/Timecode bar sticky directly below the 52px header (~220px tall) so users can tap all 5 kinetic styles, switch built-in tracks, or edit lyric lines underneath while watching the live canvas respond immediately, with >= 44px touch targets and zero horizontal overflow."
radius: "Anodized cinema hardware radii: 14px for main cinema viewport bezel and floating modals, 10px for kinetic style tiles, track selector cards, and primary export buttons, 8px for cue editor rows and segmented switches, and 999px pills for aspect-ratio toggles, BPM badges, and live REC indicator."
---

# Kinetic Lyrics Music Video Maker — Design System

## Overview
A zero-backend, browser-native 60fps kinetic typography lyric music-video and audio-reactive visualizer studio ([BRAND]) featuring 3 built-in lush procedural Web Audio API musical tracks, local MP3/WAV upload through real-time FFT analysis, 5 filmic kinetic lyric choreography engines, an interactive timestamped LRC cue editor with Tap-to-Stamp sync, 16:9 / 9:16 / 1:1 stage switching, and local 60fps MediaRecorder WebM video plus 2x PNG cover export.

- Audience: Independent musicians, electronic beatmakers, motion designers, audio storytellers, and visual directors producing lyric videos and animated audio teasers directly in the browser.
- Tone: Cinematic dark editorial mastering console: anamorphic studio discipline, sculptural kinetic typography, vermilion and cyan filmic lighting, tactile hardware transport precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Theater Void** `#06070B` — Primary full-viewport cinema canvas matte and obsidian stage backdrop
- **Mastering Console** `#0F121A` — Dark anodized header bar, left/right studio docks, and bottom waveform transport bar with crisp 1px rgba(255,255,255,0.09) borders
- **Anodized Surface** `#171C28` — Active lyric cue cards, kinetic style selector tiles, segmented pills, and input fields
- **Silver Screen Ivory** `#F3EFE6` — Primary kinetic lyric typography, headline ink, and high-contrast studio controls
- **Studio Slate Ink** `#A6B0C6` — Secondary labels, SMPTE timecodes, BPM/key telemetry, and inactive lyric lines at crisp full opacity (>= 12px)
- **Vermilion Flare** `#FF4D3D` — Primary cinematic accent for active word blocks, Record 60fps WebM button, live REC pulse, and Shatter Beat shockwaves
- **Anamorphic Cyan** `#38D9F5` — Secondary luminous accent for Neon Horizon lens flares, active playhead needle, FFT frequency bars, and audio track badges
- **Tungsten Gold** `#F4B860` — Editorial cinema accent for Analog Editorial serif titles, active cue highlight border, and Export 2x PNG button
- **Signal Mint** `#34D399` — Web Audio ready indicator, synced LRC confirmation, and completed video export toast

## Typography
- **Sculptural bold display for Swiss Impact and Shatter Beat kinetic lyrics** — Syne (OFL), weights 600/700/800. Self-host the font files.
- **Filmic editorial serif (roman and italic) for Analog Editorial and Minimal Whisper kinetic titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Precision geometric sans for mastering console UI controls and Neon Horizon lyric display** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **Monospace for SMPTE timecodes, LRC timestamp badges, BPM/FFT meters, and frame counters** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Balanced mastering-suite workstation grid at 1440x900: 56px top frosted transport/export bar, 296px left Audio & Visual Director dock, spacious central 60fps Cinema Canvas stage with 20px–28px matte framing, 328px right Timestamped Lyrics & LRC Cue dock, and a 112px bottom Interactive Waveform Transport & Cue Timeline dock plus slim 32px footer strip — all fitting cleanly within a single 100vh desktop screen with independent internal scrolling in side docks and zero wasted vertical void. On mobile (< 1024px), pin the compact live 16:9 cinema canvas and compact Play/Timecode bar sticky directly below the 52px header (~220px tall) so users can tap all 5 kinetic styles, switch built-in tracks, or edit lyric lines underneath while watching the live canvas respond immediately, with >= 44px touch targets and zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% deterministic code-drawn 60fps HTML5 Canvas 2D cinematic graphics and inline SVG vector badges. Zero external audio URLs, zero remote images, zero external video files. Every kinetic style renders layered volumetric gradients, dynamic particle fields driven by real-time Web Audio FFT bass/mid/treble energy, anamorphic horizontal lens flares, acoustic frequency ribbons, Swiss registration grids, procedural 35mm grain overlays, and optional cinema letterbox framing.

## Shapes
- Border radius: Anodized cinema hardware radii: 14px for main cinema viewport bezel and floating modals, 10px for kinetic style tiles, track selector cards, and primary export buttons, 8px for cue editor rows and segmented switches, and 999px pills for aspect-ratio toggles, BPM badges, and live REC indicator. (token: `full`)

## Components
- Top Cinema Mastering Bar (Sticky 56px full-width dark mastering header (#0F121A with subtle blur and 1px bottom border rgba(255,255,255,0.09)). On mobile (< 768px), displays brand + primary 'WebM' and '2x PNG' actions on row one, with aspect switcher integrated cleanly into the sticky preview control strip.)
- Left Audio Source & Visual Director Dock (Fixed 296px left column on desktop (>= 1024px) with crisp 1px border-right and independent smooth dark scrollbar. On mobile (< 1024px), merges cleanly into tabbed bottom drawers ('Tracks', 'Styles & FX', 'Lyrics') below the sticky live video canvas.)
- Central 60fps Cinema Preview Stage (Hero View) (Fluid center column over Theater Void (#06070B) with subtle radial studio lighting. Dynamically sizes the canvas inside the stage while strictly maintaining exact 16:9, 9:16, or 1:1 proportions with zero clipping at 1440x900 and 1280x800. On mobile (390x844), sticks cleanly beneath the top header at compact height (~195px for 16:9) with inline Play, Aspect toggle, and timecode pills so edits below remain continuously visible.)
- Five Filmic Kinetic Typography Engines (Unified multi-aspect layout engine computing exact safe margins, responsive font scaling (distinct tuned hierarchies for 16:9 landscape, 9:16 vertical stack, and 1:1 square), and pixel-sharp 2x backing resolution for cover PNG downloads.)
- Right Timestamped Lyrics & LRC Sync Dock (Fixed 328px right column on desktop (>= 1024px) matching the left dock height with crisp 1px border-left and clean internal scrolling. On mobile (< 1024px), accessible via the 'Lyrics' tab directly below the sticky cinema preview.)
- Bottom Interactive Waveform Transport & Timeline Dock (104px tall mastering dock spanning full viewport width above a slim 32px bottom studio footer showing keyboard shortcuts ('Space Play · 1–5 Styles · T Stamp Cue · R Record') and the subtle footer credit link '[CREDIT]' ('Template by VibeFather'). On mobile, condenses cleanly into a tactile scrubber + Play/Timecode bar inside the sticky preview header with zero overflow.)

## Do's and Don'ts
- Don't: No backend, no external audio CDN URLs, no remote MP3 or WAV links, no remote font CDNs, no server-side FFmpeg calls, and no analytics.
- Don't: Zero real musical artist names, bands, record labels, copyrighted song lyrics, streaming platform brands, or competitor product names anywhere in defaults, tracks, or UI.
- Don't: Zero hardcoded calendar years, release dates, or copyright year strings anywhere in UI chrome, track metadata, lyrics, or sample presets.
- Don't: Never open to a blank black canvas waiting for the user to upload a file or click Play; open directly on a lush, animated mid-phrase kinetic lyric composition with active particles and harmonic glow so frame one looks like a finished music video.
- Don't: Never allow audio playback errors before user interaction; lazily initialize or resume AudioContext cleanly on the first Play/Track click while keeping silent visual preview and timeline scrubbing 100% functional from load.
- Don't: Never use identical icons for distinct actions or tiny low-contrast text below 12px; keep all telemetry labels, timecodes, and buttons crisp, distinct, and WCAG AA readable on both 1440x900 desktop and 390x844 mobile.
- Don't: No source maps in production build (sourcemap: false), keep vite base: './', keep dist/ under 20 MB, ensure zero console errors on desktop and mobile, and respect prefers-reduced-motion.
- Don't: Do not mention VibeFather anywhere inside the app UI or defaults except the single subtle [CREDIT] link in the bottom footer.

## Motion
- Continuous 60fps Canvas loop: renders word-by-word kinetic choreography, spring-interpolated word scale/slide envelopes, 64-bin FFT frequency spectrums, bass-driven particle emitters, volumetric radial glow blooms, and subtle 35mm film grain at locked 60fps.
- Live Studio Preview Pulse before first Play click: opens positioned mid-phrase on the hero opening lyric (e.g. t = 4.6s) with gentle autonomous beat-locked particle drift and harmonic bar motion so the first screen immediately showcases cinematic kinetic typography and depth; pressing Play or Space smoothly hands reactivity over to the live Web Audio AnalyserNode FFT.
- Aspect ratio morph: switching 16:9 Widescreen, 9:16 Vertical Reel, and 1:1 Square animates the cinema viewport frame cleanly over 220ms cubic-bezier(0.22, 1, 0.36, 1) while immediately recalibrating logical canvas resolution and typographic composition.
- Live REC capture telemetry: clicking Record 60fps WebM pulses a Vermilion recording dot with elapsed frame timecode and live stop/download control.
- Respect prefers-reduced-motion: reduce by calming high-frequency camera shake, particle velocity, and UI panel transitions while keeping clean, legible kinetic lyric transitions and full export functionality.

## Imagery
100% deterministic code-drawn 60fps HTML5 Canvas 2D cinematic graphics and inline SVG vector badges. Zero external audio URLs, zero remote images, zero external video files. Every kinetic style renders layered volumetric gradients, dynamic particle fields driven by real-time Web Audio FFT bass/mid/treble energy, anamorphic horizontal lens flares, acoustic frequency ribbons, Swiss registration grids, procedural 35mm grain overlays, and optional cinema letterbox framing.

## Tone
Cinematic dark editorial mastering console: anamorphic studio discipline, sculptural kinetic typography, vermilion and cyan filmic lighting, tactile hardware transport precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-lyrics-music-video-maker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
