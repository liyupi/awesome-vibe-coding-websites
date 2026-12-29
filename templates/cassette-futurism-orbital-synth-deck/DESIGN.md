---
name: "Cassette Futurism Orbital Synth Deck"
rounded: "full"
colors:
  anodized_graphite_chassis: "#15181C"
  machined_steel_bay: "#1E2329"
  warm_amber_crt_phosphor: "#FFB000"
  olive_aerospace_panel: "#5C6B50"
  signal_orange_actuator: "#EA580C"
  crt_deep_phosphor_well: "#0C0F11"
  silkscreen_cream_legend: "#E8E2D5"
  brushed_pewter_muted: "#8F98A3"
  phosphor_amber_dim: "#7A5200"
typography:
  industrial_aerospace_display: { family: "Chakra Petch", weights: [500, 600, 700] }
  technical_manual_body: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  crt_readouts_patchbay_legends: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Tightly engineered 19-inch rackmount modular layout inside max-w-[1320px] with crisp 1px machined bevel borders, slotted corner rack screws, 16px–20px inter-module panel gaps, and disciplined 56px–72px vertical bay separation (40px on 390px mobile)."
radius: "Machined hardware chamfers: strict 2px–4px beveled corners on chassis modules, switch caps, and CRT monitor frames (rounded-sm / rounded), zero bubbly pill bloat except tiny circular indicator LEDs and knurled rotary knobs."
---

# Cassette Futurism Orbital Synth Deck — Design System

## Overview
A museum-grade late-70s analog aerospace and hardware synthesizer Cassette Futurism specimen website for [BRAND] ([UNIT_SERIAL]). Engineered around matte dark slate and anodized graphite chassis modules (#15181C, #1E2329), luminous warm amber CRT phosphor displays (#FFB000), olive aerospace panel plates (#5C6B50), and signal-orange physical toggle switches (#EA580C). Pairs a real-time glowing amber vector oscilloscope HTML5 Canvas with a playable interactive magnetic cassette tape transport deck (spinning dual reels, swappable mission tape loops, mechanical counter) and a full Web Audio API analog synthesizer oscillator, resonant low-pass filter, patchbay matrix, and 8-key tactile keyboard, plus orthographic hardware specification blueprint plates and gesture-gated mechanical relay clack audio with a prominent top-panel mute switch.

- Audience: Audio software designers, retro-futurist UI engineers, hardware synth enthusiasts, game UI artists, and design teams seeking an authentic late-70s tactile analog console system.
- Tone: Technical, industrial, exact, and analog-authentic—silkscreened engineering legends, decibel/hertz figures, and physical switch nomenclature with zero modern SaaS fluff or calendar years.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Anodized Graphite Chassis** `#15181C` — Primary matte dark slate rackmount chassis background
- **Machined Steel Bay** `#1E2329` — Elevated hardware module faceplates, switch trays, and blueprint frames
- **Warm Amber CRT Phosphor** `#FFB000` — Signature glowing amber oscilloscope trace, digital telemetry readouts, active LEDs, and focal calibration ticks
- **Olive Aerospace Panel** `#5C6B50` — Late-70s utilitarian olive-drab module headers, cassette cartridge shells, and technical classification strips
- **Signal Orange Actuator** `#EA580C` — High-contrast tactile hardware toggle caps, PLAY/POWER physical push-buttons, and priority alert switches
- **CRT Deep Phosphor Well** `#0C0F11` — Deep recessed glass monitor cavity behind the glowing amber oscilloscope and tape viewing window
- **Silkscreen Cream Legend** `#E8E2D5` — Crisp screen-printed chassis labels, technical headings, and high-contrast body text (WCAG AAA on #15181C)
- **Brushed Pewter Muted** `#8F98A3` — Secondary engineering metadata, calibration numerals, and inactive switch legends (WCAG AA on #15181C)
- **Phosphor Amber Dim** `#7A5200` — Recessed CRT graticule gridlines, subtle amber phosphor decay halo, and unlit bar-meter segments

## Typography
- **Industrial Aerospace Display** — Chakra Petch (OFL), weights 500/600/700. Self-host the font files.
- **Technical Manual Body** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **CRT Readouts & Patchbay Legends** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Tightly engineered 19-inch rackmount modular layout inside max-w-[1320px] with crisp 1px machined bevel borders, slotted corner rack screws, 16px–20px inter-module panel gaps, and disciplined 56px–72px vertical bay separation (40px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-engineered analog hardware artwork: machined brushed-graphite panel bevels, slotted SVG rack screws, glowing amber HTML5 Canvas CRT vector oscilloscope with calibrated graticule, intricate SVG translucent magnetic cassette cartridge with animated dual cog reels, segmented amber VU meter, tactile beveled synth keys, and three crisp orthographic SVG hardware blueprint schematics—zero external images or stock photos.

## Shapes
- Border radius: Machined hardware chamfers: strict 2px–4px beveled corners on chassis modules, switch caps, and CRT monitor frames (rounded-sm / rounded), zero bubbly pill bloat except tiny circular indicator LEDs and knurled rotary knobs. (token: `full`)

## Components
- Rackmount Top Instrument Header (Full-width sticky rack bar housing max-w-[1320px] instrument alignment; adapts cleanly to 390px mobile with compact rack menu toggle while keeping brand badge and Relay Audio switch always visible with zero horizontal overflow.)
- Amber Vector CRT Oscilloscope & Telemetry Hero (12-column rackmount split (7 cols recessed CRT monitor bay / 5 cols aerospace nomenclature & actuator column) framed inside a corner-screwed #1E2329 chassis deck; stacks CRT monitor cleanly above headline on 390px mobile.)
- Interactive Magnetic Cassette Transport & Playable Analog Synth Patchbay (12-column dual-bay machined rack module (5 cols cassette transport / 7 cols analog synth & patchbay) with heavy 2px dark recess seams and recessed corner screw heads; stacks cleanly into two touch-friendly rack units on 390px mobile with >= 44px keys and actuators.)
- Hardware Specification Blueprint Plates (12-column engineering bay (7 cols SVG blueprint drafting plate on #0C0F11 / 5 cols structured monospace specification ledger on #1E2329); adapts smoothly to stacked layout on 390px mobile.)
- Chassis Nomenclature & Industrial Token Strip (4-column modular sub-rack strip (2x2 on tablet, 1-column on 390px mobile) with crisp 1px machined dividers.)
- Anodized Rack Colophon & Field Footer (3-column industrial rack footer inside max-w-[1320px] with slotted corner fasteners; stacks neatly into single column on 390px mobile.)

## Do's and Don'ts
- Don't: No calendar years (no 2024, 2025, 2026) or copyright year strings anywhere on the site.
- Don't: No external CDN font links, stock photo URLs, remote audio files, third-party APIs, or backend calls.
- Don't: No glossy modern frosted glassmorphism, neon purple-pink cyberpunk vaporwave gradients, or soft pastel SaaS bubbles that break authentic 1970s analog aerospace steel-and-amber hardware realism.
- Don't: No real synthesizer brands, space agency logos, movie franchise references, or competitor mentions anywhere in code or copy.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must render immediately visible on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and use relative Vite asset paths (base: './').
- Don't: Keep all copy, tape cartridge specs, synth presets, blueprint legends, and hardware tables centralized in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Snappy mechanical detents (90ms–160ms cubic-bezier(0.2, 0.9, 0.3, 1)) on beveled push-buttons, rocker switches, and patchbay latches so every control clicks like physical hardware.
- Real-time 60fps HTML5 Canvas Amber Vector Oscilloscope renders glowing phosphor time-domain waveforms, Lissajous XY phase loops, or segmented amber spectrum bars directly from the live Web Audio AnalyserNode (falling back gracefully to a live simulated carrier wave when audio is muted or idle).
- Dual magnetic cassette tape reels rotate continuously at accurate transport speeds (normal forward in PLAY, 4x high-speed spin in FF/REW, crisp inertia stop on STOP) while the 4-digit mechanical tape counter advances smoothly.
- All sections render immediately visible at full opacity on initial paint (zero opacity:0 or clip-path traps), and continuous reel/oscilloscope motion respects prefers-reduced-motion cleanly.

## Imagery
100% bespoke code-engineered analog hardware artwork: machined brushed-graphite panel bevels, slotted SVG rack screws, glowing amber HTML5 Canvas CRT vector oscilloscope with calibrated graticule, intricate SVG translucent magnetic cassette cartridge with animated dual cog reels, segmented amber VU meter, tactile beveled synth keys, and three crisp orthographic SVG hardware blueprint schematics—zero external images or stock photos.

## Tone
Technical, industrial, exact, and analog-authentic—silkscreened engineering legends, decibel/hertz figures, and physical switch nomenclature with zero modern SaaS fluff or calendar years.

---
— Prompt by VibeFather · https://vibefather.ai/t/cassette-futurism-orbital-synth-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
