---
name: "3D Modular Podcast Desk Mic Studio"
rounded: "full"
colors:
  studio_obsidian_ground: "#0B0D10"
  anodized_rack_panel: "#13171D"
  machined_gunmetal_hairline: "#262D37"
  instrument_white: "#F1F5F9"
  tactical_steel: "#8E9AAB"
  broadcast_signal_amber: "#F59E0B"
  on_air_crimson: "#EF4444"
  smoked_acoustic_oak: "#B07A49"
  telemetry_cyan: "#22D3EE"
typography:
  industrial_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  technical_body_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  rt60_telemetry_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max-width 1380px split studio configurator above the fold and 1200px container for lower hardware sections; 72px–96px desktop vertical rhythm, 44px on mobile; tight 12px–16px rack control spacing separated by crisp 1px #262D37 dividers."
radius: "Precision machined geometry: 4px–6px corners on rack panels, viewport frames, and engineering tables; 999px pills solely for ON-AIR status indicators, camera preset buttons, and Web Audio A/B mode switches."
---

# 3D Modular Podcast Desk Mic Studio — Design System

## Overview
A dark industrial Three.js 3D broadcast desk configurator and acoustic studio storefront for [BRAND], a maker of modular creator desks, articulated boom arms, oak acoustic wall slats, and studio lighting rigs. Users orbit the 3D studio above the fold, toggle single/dual broadcast boom mics, oak acoustic slat panels, key-light Kelvin temperature, and rear RGB bias lighting in real time, audition a genuine Web Audio API Dry vs Acoustic-Treated room reverb A/B toggle, and configure an itemized broadcast kit.

- Audience: Podcasters, livestream hosts, video essayists, audio engineers, and independent media studios designing compact home or commercial broadcast rooms.
- Tone: Precise, tactical, studio-grade industrial engineering — grounded in acoustic RT60/NRC figures, machined tolerances, and direct utility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Obsidian Ground** `#0B0D10` — Deep non-reflective broadcast studio page background
- **Anodized Rack Panel** `#13171D` — Elevated hardware control rails, spec cards, and checkout drawer surface
- **Machined Gunmetal Hairline** `#262D37` — Crisp 1px structural borders, rack dividers, and input frames
- **Instrument White** `#F1F5F9` — Primary headlines, display readouts, and high-contrast body text
- **Tactical Steel** `#8E9AAB` — Secondary engineering labels, acoustic captions, and inactive control states
- **Broadcast Signal Amber** `#F59E0B` — Primary industrial accent for CTAs, active dials, key-light Kelvin bar, and configured highlights
- **On-Air Crimson** `#EF4444` — Secondary broadcast accent for live tally indicator, audio peak LEDs, and active A/B audio badges
- **Smoked Acoustic Oak** `#B07A49` — Organic timber tone tying the 3D oak wall slats and walnut desktop accents into UI swatches
- **Telemetry Cyan** `#22D3EE` — Precision acoustic curve accent and cool RGB rim-light option

## Typography
- **Industrial Display** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Technical Body & Controls** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **RT60 Telemetry & Pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max-width 1380px split studio configurator above the fold and 1200px container for lower hardware sections; 72px–96px desktop vertical rhythm, 44px on mobile; tight 12px–16px rack control spacing separated by crisp 1px #262D37 dividers.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% real-time Three.js WebGL broadcast studio visualization with high-density procedural CanvasTextures (oiled smoked walnut & natural oak wood grain, dark charcoal perforated acoustic felt, matte powder-coated carbon steel, ultrawide monitor live DAW waveform screen texture) paired with custom crisp engineering SVGs for the octave-band RT60 curve and schematic rig cards. Zero external photos or remote audio assets.

## Shapes
- Border radius: Precision machined geometry: 4px–6px corners on rack panels, viewport frames, and engineering tables; 999px pills solely for ON-AIR status indicators, camera preset buttons, and Web Audio A/B mode switches. (token: `full`)

## Components
- Tactical Broadcast Header (Sticky 60px obsidian rack header (#0B0D10/92 with backdrop-blur), bottom 1px #262D37 rule, compact mobile menu toggle below 900px.)
- 3D Broadcast Desk & Acoustic Room Studio (Hero) (Full-bleed 1380px split studio: 8-col Three.js canvas + docked Web Audio A/B comparator bar on the left, 4-col anodized rack configurator panel on the right; on mobile (< 768px) stacks vertically with unobstructed 3D viewport -> docked telemetry/camera row -> Web Audio A/B bar -> configurator controls.)
- Acoustic Absorption & RT60 Engineering Chart (12-column tactical split: 7-col dark grid SVG acoustic curve plot on the left, 5-col tabbed engineering readout card and NRC metric tiles on the right.)
- Loadable Creator Room Presets (3-column machined card grid on desktop, single stack on mobile, framed in 1px #262D37 borders with amber top accent rule on hover.)
- Modular Hardware Architecture & Cable Routing (4-column dark rack module grid on desktop (2x2 on tablet, 1-col on mobile) with subtle monospace spec codes ('SPEC-01' through 'SPEC-04').)
- Studio FAQ & Itemized Kit Checkout Modal (2-column FAQ layout (4-col sticky intro + studio desk specs on left, 8-col accordion on right); centered 720px obsidian-rack modal overlay for Kit Checkout.)

## Do's and Don'ts
- Don't: Do not include any calendar years or dates (such as 2024, 2025, 2026, 2027, or copyright years) anywhere in the visible UI, DAW screen texture, checkout modal, or footer.
- Don't: Do not mention any real microphone, audio interface, studio monitor, desk, or key-light brand names or trademarks.
- Don't: Do not load external audio files (.mp3/.wav), external HDRIs, remote fonts, or CDN scripts; synthesize the Dry vs Treated Room Reverb A/B audio 100% locally via the Web Audio API and only start audio after an explicit user click.
- Don't: Do not crowd the 3D canvas with oversized floating HUD overlays on mobile; dock telemetry and camera preset chips neatly below the canvas on viewports narrower than 768px.
- Don't: Do not generate source maps in dist/ and keep dist/ cleanly under 20 MB with relative base: './' paths.
- Don't: Do not hide any content section at opacity 0 or clip-path inset waiting for an IntersectionObserver trigger; all sections must render visible by default.
- Don't: Do not add backend API calls or external checkout submissions; keep all kit reservations, spec exports, and audio synthesis 100% client-side.

## Motion
- Smooth damped OrbitControls with generously framed 3/4 default camera plus 500ms cubic-eased camera transitions between '3/4 Studio', 'Mic & Mixer', 'Acoustic Wall', and 'Top Rig Plan'
- Real-time Three.js lighting interpolation as the Kelvin key-light slider moves (2800K warm amber to 6500K crisp daylight) and rear RGB LED bias strip washes color across the extruded oak acoustic wall slats
- Smooth mechanical scale/slide entry transitions when toggling Solo vs Dual boom mic arms, acoustic oak slat panels, corner bass traps, nearfield studio monitors, and overhead acoustic cloud
- Live 60fps canvas waveform/VU meter bars synced to the Web Audio API Dry vs Treated reverb comparator, plus subtle desktop mixer LED response; full prefers-reduced-motion compliance

## Imagery
100% real-time Three.js WebGL broadcast studio visualization with high-density procedural CanvasTextures (oiled smoked walnut & natural oak wood grain, dark charcoal perforated acoustic felt, matte powder-coated carbon steel, ultrawide monitor live DAW waveform screen texture) paired with custom crisp engineering SVGs for the octave-band RT60 curve and schematic rig cards. Zero external photos or remote audio assets.

## Tone
Precise, tactical, studio-grade industrial engineering — grounded in acoustic RT60/NRC figures, machined tolerances, and direct utility.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-podcast-desk-mic-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
