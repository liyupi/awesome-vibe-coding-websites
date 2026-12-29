---
name: "Vaporwave Synth Sunset Studio"
rounded: "none"
colors:
  deep_dusk_indigo: "#110826"
  electric_magenta: "#FF4FD8"
  neon_aqua: "#00F5D4"
  sunset_tangerine: "#FF8C42"
  twilight_violet_surface: "#1C0F3D"
  starlight_mist: "#F5EEFF"
  lavender_static: "#C4B5FD"
  solar_gold: "#FFD166"
typography:
  retro_futurist_chrome_display: { family: "Orbitron", weights: [600, 700, 800, 900] }
  console_ui_studio_narrative: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  bpm_chord_voicing_channel_telemetry: { family: "Space Mono", weights: [400, 700] }
spacing: "Crisp broadcast-console geometry inside a max-w-[1320px] container with 20px–28px framed console padding, neon horizon hairline dividers, and 64px–88px desktop vertical cadence (44px on 390px mobile)."
radius: "Clean geometric arcade chamfers and crisp 10px–14px synth rack panels paired with circular rotary BPM dials (9999px) and sharp 6px illuminated chord pads."
---

# Vaporwave Synth Sunset Studio — Design System

## Overview
A vivid retro-futurist Vaporwave audio and visual horizon studio for [BRAND] on [STUDIO_CHANNEL]. Crafted in deep dusk indigo (#110826), glowing electric magenta (#FF4FD8), neon aqua (#00F5D4), sunset tangerine (#FF8C42), and solar gold (#FFD166), the experience centers on a live 60fps HTML5 Canvas animated perspective laser horizon grid receding toward a sliced retro sun, crisp inline SVG wireframe vector palm trees and classical bust silhouettes, an interactive Web Audio API retrowave chord synthesizer and 8-step bassline deck coupled to a live BPM horizon-speed dial with a prominent top-bar audio mute switch, a playable cassette tracklist with live equalizer bars, and a Vaporwave neon visual grammar.

- Audience: Electronic music producers, creative technologists, synthwave artists, visual designers, and indie builders seeking an authentic, high-contrast Vaporwave and retrowave interactive web system.
- Tone: Dreamy, electric, nocturnal, and tactile—crisp synth chord voicings, tape-channel callsigns, resonant filter telemetry, and neon boardwalk warmth with strictly zero calendar years or decade dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Dusk Indigo** `#110826` — Primary nocturnal sky and studio canvas giving deep twilight contrast for luminous neon lines
- **Electric Magenta** `#FF4FD8` — Signature receding laser-grid strokes, sliced sunset lower gradient, and active primary buttons
- **Neon Aqua** `#00F5D4` — Wireframe palm and classical bust glow, active chord pads, oscilloscope bars, and telemetry accents
- **Sunset Tangerine** `#FF8C42` — Warm sliced horizon sun mid-band, cassette progress tracks, and BPM overdrive highlights
- **Twilight Violet Surface** `#1C0F3D` — Elevated synthesizer console panels, cassette deck housing, and visual grammar cards
- **Starlight Mist** `#F5EEFF` — Crisp high-contrast primary display headlines, pad labels, and body copy (WCAG AAA on #110826)
- **Lavender Static** `#C4B5FD` — Readable secondary descriptions, chord interval tags, and deck metadata (WCAG AA on #110826)
- **Solar Gold** `#FFD166` — Retro sun zenith crown highlight and active equalizer peak indicator

## Typography
- **Retro-Futurist Chrome Display** — Orbitron (OFL), weights 600/700/800/900. Self-host the font files.
- **Console UI & Studio Narrative** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **BPM, Chord Voicing & Channel Telemetry** — Space Mono (OFL), weights 400/700. Self-host the font files.

## Layout
- Spacing system: Crisp broadcast-console geometry inside a max-w-[1320px] container with 20px–28px framed console padding, neon horizon hairline dividers, and 64px–88px desktop vertical cadence (44px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted Vaporwave visuals: live 60fps HTML5 Canvas perspective laser horizon grid with sliced multi-stop sunset and mountain ridges, crisp bespoke inline SVG wireframe vector palm silhouettes and classical Greco-Roman bust artwork, live Canvas audio equalizer bars, and cassette reel geometry—zero external images or paid raster generation.

## Shapes
- Border radius: Clean geometric arcade chamfers and crisp 10px–14px synth rack panels paired with circular rotary BPM dials (9999px) and sharp 6px illuminated chord pads. (token: `none`)

## Components
- Neon Horizon & Audio Mute Header (Sticky 72px console header inside max-w-[1320px]; cleanly collapses on 390px mobile into a single-row bar keeping the sun emblem, brand name, Audio toggle, and menu button neatly aligned with zero horizontal overflow.)
- Hero & Live 60fps Canvas Perspective Laser Horizon (12-column widescreen studio split (5 cols typography & telemetry / 7 cols framed 16:10 live Canvas horizon stage with integrated atmosphere controls) inside max-w-[1320px]; stacks cleanly on 390px mobile with full-width Canvas above controls.)
- Interactive Web Audio Retrowave Chord Synth & BPM Horizon-Speed Dial (12-column synth rack inside max-w-[1320px] (4 cols rotary BPM Horizon-Speed Dial & analog knobs / 8 cols 8-pad chord grid + Canvas spectrum + 8-step bassline); adapts cleanly to single-column touch layout on 390px mobile.)
- Wireframe Palm, Classical Bust Vault & Cassette Tracklist Deck (2-column balanced 6/6 grid inside max-w-[1320px] with 24px gutters; stacks cleanly on 390px mobile.)
- Vaporwave Visual Grammar & Neon Swatch Strip (3-column grid (24px gutters) over a 6-chip horizontal swatch bar inside max-w-[1320px]; stacks to 1 column on 390px mobile.)
- Twilight Horizon Colophon & Studio Footer (3-column balanced console footer inside max-w-[1320px] with subtle #1C0F3D panel surface and magenta top rule; stacks cleanly on 390px mobile.)

## Do's and Don'ts
- Don't: No calendar years or decade strings (no 1980, 1984, 1980s, 1990s, 2024, 2025, 2026) anywhere on the front end.
- Don't: No external font CDNs, remote .mp3/.wav audio loops, stock photos, third-party APIs, or paid raster image generation.
- Don't: No unreadable low-contrast magenta text on dark backgrounds; keep primary text in crisp #F5EEFF Starlight Mist and secondary text in #C4B5FD Lavender Static (WCAG AA/AAA on #110826).
- Don't: No real hardware synthesizer brands, game console logos, cassette manufacturer trademarks, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on first paint and honor prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all chord voicings, cassette track progressions, atmosphere themes, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- 60fps HTML5 Canvas perspective laser horizon grid scrolls smoothly toward the viewer at a velocity directly proportional to the live BPM Horizon-Speed Dial (60–160 BPM).
- Sliced retro sun emits subtle horizontal scan-bar breathing while wireframe palm fronds sway gently; both settle cleanly into static high-craft frames under prefers-reduced-motion.
- Crisp 180ms cubic-bezier(0.22, 1, 0.36, 1) neon pad illumination, rotary dial indicator sweep, and live equalizer bar pulse synced to Web Audio chord triggers.
- Every section renders visible immediately on first paint (zero opacity: 0 or clip-path reveal traps) with full prefers-reduced-motion compliance.

## Imagery
100% pure code-crafted Vaporwave visuals: live 60fps HTML5 Canvas perspective laser horizon grid with sliced multi-stop sunset and mountain ridges, crisp bespoke inline SVG wireframe vector palm silhouettes and classical Greco-Roman bust artwork, live Canvas audio equalizer bars, and cassette reel geometry—zero external images or paid raster generation.

## Tone
Dreamy, electric, nocturnal, and tactile—crisp synth chord voicings, tape-channel callsigns, resonant filter telemetry, and neon boardwalk warmth with strictly zero calendar years or decade dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/vaporwave-synth-sunset-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
