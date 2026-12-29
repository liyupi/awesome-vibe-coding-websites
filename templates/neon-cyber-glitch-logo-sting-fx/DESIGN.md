---
name: "Neon Cyber Glitch Logo Sting FX"
rounded: "none"
colors:
  obsidian_arena_void: "#05070B"
  gunmetal_telemetry_surface: "#0D121B"
  electric_volt_core: "#CCFF00"
  laser_cyan_split: "#00F0FF"
  cyber_magenta_shear: "#FF2A85"
  titanium_white_ink: "#F8FAFC"
  tactical_steel_slate: "#94A3B8"
  grid_hairline: "#1E293B"
typography:
  kinetic_monogram_channel_title: { family: "Chakra Petch", weights: [600, 700] }
  studio_controls_tagline_sans: { family: "Space Grotesk", weights: [500, 700] }
  timecode_hex_code_mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Full-viewport 100vw x 100dvh locked studio stage with zero page scrolling; the live kinetic canvas fills 85%+ of viewport area cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 20px desktop safe margin and >= 12px mobile safe margin so zero rings, brackets, or text clip at 1440x900 or 390x844."
radius: "0px chamfered tactical emblem cuts on canvas, 9999px compact floating bottom-right control pill, 14px collapsible Studio drawer, 8px swatches and input fields."
---

# Neon Cyber Glitch Logo Sting FX — Design System

## Overview
A pure studio-stage 60fps high-voltage kinetic logo sting motion generator where concentric segmented laser rings converge into a crisp RGB chromatic slice shockwave that reveals an editable geometric monogram emblem, bold channel title, and tracked tagline with synthesized Web Audio sub-bass impact, Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Esports broadcasters, gaming video creators, creative technologists, electronic audio labels, and dark-mode product launch editors needing crisp repeatable channel intro stings.
- Tone: High-voltage tactical esports precision: pitch-black obsidian void, electric volt and laser cyan geometry, razor-clean chromatic splits, and punchy mechanical velocity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Arena Void** `#05070B` — Default deep studio canvas backdrop with subtle tactical reticle grid
- **Gunmetal Telemetry Surface** `#0D121B` — Floating bottom-right control pill, collapsible studio drawer surface, and emblem interior fill
- **Electric Volt Core** `#CCFF00` — Primary high-voltage laser ring arc, chamfered emblem frame, and kinetic voltage bar
- **Laser Cyan Split** `#00F0FF` — Secondary counter-rotating reticle arc, cyan RGB chromatic offset layer, and active control focus
- **Cyber Magenta Shear** `#FF2A85` — Opposing chromatic aberration slice channel and peak shockwave flash rim
- **Titanium White Ink** `#F8FAFC` — Main channel headline [BRAND], core monogram lettering, and primary UI labels
- **Tactical Steel Slate** `#94A3B8` — Tracked subtitle [TAGLINE], calibration micro-labels, and secondary drawer metadata
- **Grid Hairline** `#1E293B` — Subtle tactical background crosshair lines and translucent drawer borders

## Typography
- **Kinetic Monogram & Channel Title** — Chakra Petch (OFL), weights 600/700. Self-host the font files.
- **Studio Controls & Tagline Sans** — Space Grotesk (OFL), weights 500/700. Self-host the font files.
- **Timecode, Hex & Code Mono** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked studio stage with zero page scrolling; the live kinetic canvas fills 85%+ of viewport area cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 20px desktop safe margin and >= 12px mobile safe margin so zero rings, brackets, or text clip at 1440x900 or 390x844.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D vector and pixel-slice art: concentric segmented tactical laser arcs, chamfered octagonal monogram shield, RGB horizontal slice buffers, radial energy sparks, scanline bloom, and calibrated corner crosshairs. Zero external images or video textures.

## Shapes
- Border radius: 0px chamfered tactical emblem cuts on canvas, 9999px compact floating bottom-right control pill, 14px collapsible Studio drawer, 8px swatches and input fields. (token: `none`)

## Components
- Full-Viewport Kinetic Logo Sting Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-5`). Canvas fits 16:9 default (plus 1:1 and 9:16 modes) responsively inside safe viewport insets so 1440x900 desktop and 390x844 mobile display every graphic and letter cleanly without cropping or horizontal scrollbar.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp `1px` border (`#1E293B`), subtle blur, and guaranteed touch targets.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image assets.
- Don't: Do not reference or imitate any real esports teams, game publishers, streaming platforms, hardware brands, or commercial motion software names.
- Don't: Do not display any calendar dates, years, or dated broadcast stamps anywhere in the canvas or UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); derive all glitch slice offsets and spark coordinates deterministically from t so scrubbing and WebM export stay frame-consistent.
- Don't: Do not surround the studio stage with permanent sidebars, marketing navbars, prose blocks, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right floating chrome wrapper.
- Don't: Do not place the VibeFather credit on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, clipped canvas rings, or overflowing mobile drawers at 390x844 or 1440x900.
- Don't: Do not auto-start Web Audio before a user click gesture; keep audio muted by default with an obvious unmute toggle.

## Motion
- Deterministic 60fps renderAt(t) timeline looping seamlessly over 6.0 seconds; initial load starts mid-reveal at t = 2.6s progressing live (or static crisp hero hold at t = 2.6s when prefers-reduced-motion is enabled).
- Charge convergence (0.0s to 1.1s): three counter-rotating segmented laser rings contract radially with cubic ease-in acceleration while 36 radial spark streaks pull inward toward center.
- Shockwave & chromatic slice impact (1.1s to 1.85s): radial shockwave ring expands outward with sharp flash bloom as horizontal RGB glitch slices (cyan/volt/magenta offsets proportional to glitch intensity) displace and lock the chamfered monogram shield into place with damped spring overshoot (scale 1.28 -> 0.96 -> 1.0).
- Headline lock-in & tactical pulse (1.85s to 4.7s): [BRAND] reveals via staggered horizontal slice-unmasking over 380ms, a razor-thin dual-neon voltage bar sweeps outward from center, [TAGLINE] tracks cleanly into position, and a crisp micro chromatic twitch pulses at t = 3.25s.
- Clean kinetic exit (4.7s to 6.0s): horizontal scan-line collapse and fast ring implosion reset smoothly into the next cycle with zero abrupt jump.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D vector and pixel-slice art: concentric segmented tactical laser arcs, chamfered octagonal monogram shield, RGB horizontal slice buffers, radial energy sparks, scanline bloom, and calibrated corner crosshairs. Zero external images or video textures.

## Tone
High-voltage tactical esports precision: pitch-black obsidian void, electric volt and laser cyan geometry, razor-clean chromatic splits, and punchy mechanical velocity.

---
— Prompt by VibeFather · https://vibefather.ai/t/neon-cyber-glitch-logo-sting-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
