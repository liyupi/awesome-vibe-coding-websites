---
name: "3D Modular Synthesizer Eurorack Lab"
rounded: "full"
colors:
  anodized_carbon_slate: "#0E1013"
  machined_gunmetal: "#171B21"
  brushed_aluminum_trim: "#262C36"
  phosphor_ivory: "#ECE9E1"
  technical_ash: "#8E96A4"
  crt_signal_amber: "#F29F3D"
  oxide_vermilion: "#E05A3F"
  phosphor_mint: "#3CE3A8"
typography:
  hardware_studio_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  inspector_ui_descriptions: { family: "Inter", weights: [400, 500, 600] }
  silkscreen_legends_telemetry: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Desktop (1440x900) fills the viewport cleanly without wasted dead space: 56px top telemetry bar, expansive left Three.js 3D viewport stage (~64% width) with floating camera preset pills top-left and compact docked CRT oscilloscope + 8-step transport bar along the bottom edge, paired with a 420px scrollable right-hand industrial inspector panel. Mobile (390x844) stacks a 320px-tall touch-orbitable 3D stage above the oscilloscope/play bar and tabbed inspector with 14px horizontal padding and zero horizontal overflow."
radius: "Precision industrial chamfers: 12px inspector cards and oscilloscope frame, 8px module bay tiles and camera preset pills, 6px step-sequencer keys, and 9999px status LED indicators."
---

# 3D Modular Synthesizer Eurorack Lab — Design System

## Overview
Build [BRAND], an interactive Three.js 3D bespoke Eurorack modular synthesizer case configurator and live Web Audio sound laboratory showcasing the [CHASSIS_SERIES] built in [WORKSHOP_CITY] (pricing in [CURRENCY_SYMBOL], delivery: [LEAD_TIME]). Visitors orbit a procedurally generated 3D machined-aluminum 84HP skiff case, switch chassis cheek finishes, swap original VCO/VCF/Delay/Sequencer/Envelope/Wavefolder modules across 5 live rack slots with real-time 3D geometry and HP/mA recalculation, route glowing drooping 3D silicone patch cables between 3.5mm jacks, and play real Web Audio API analog synth tones via an 8-step sequencer and audition keyboard pads with a live 60fps CRT oscilloscope readout and slide-over build quote drawer — all running 100% locally with zero external assets, zero backend APIs, and zero calendar dates.

- Audience: Electronic musicians, sound designers, hardware synth builders, bespoke audio storefronts, and creative developers looking for an interactive 3D hardware configurator with live Web Audio.
- Tone: Tactile industrial engineering and cassette-futurism studio laboratory: crisp silkscreen clarity, calibrated phosphor telemetry, authoritative hardware detail, zero gimmickry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Anodized Carbon Slate** `#0E1013` — Primary full-bleed studio backdrop, WebGL stage surround, and oscilloscope screen base.
- **Machined Gunmetal** `#171B21` — Top command bar, right-hand configurator inspector panels, module slot cards, and build quote drawer.
- **Brushed Aluminum Trim** `#262C36` — 1px technical grid dividers, segmented button housings, knob bezels, and inactive step pads.
- **Phosphor Ivory** `#ECE9E1` — Primary Space Grotesk headlines, module titles, silkscreen labels, and high-contrast body text.
- **Technical Ash** `#8E96A4` — Secondary telemetry captions, HP width tags, +12V/-12V mA readouts, and oscilloscope axis legends.
- **CRT Signal Amber** `#F29F3D` — Primary oscilloscope phosphor trace, active step LEDs, VCO->VCF silicone patch cable glow, and primary Quote/Play CTA.
- **Oxide Vermilion** `#E05A3F` — VCF modulation cable color, peak resonance indicator, high-draw warning cue, and swap highlight.
- **Phosphor Mint** `#3CE3A8` — Clock sync pulse, safe PSU power headroom meter, Delay feedback cable glow, and audio-live status indicator.

## Typography
- **Hardware Studio Display** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Inspector UI & Descriptions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Silkscreen Legends & Telemetry** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Desktop (1440x900) fills the viewport cleanly without wasted dead space: 56px top telemetry bar, expansive left Three.js 3D viewport stage (~64% width) with floating camera preset pills top-left and compact docked CRT oscilloscope + 8-step transport bar along the bottom edge, paired with a 420px scrollable right-hand industrial inspector panel. Mobile (390x844) stacks a 320px-tall touch-orbitable 3D stage above the oscilloscope/play bar and tabbed inspector with 14px horizontal padding and zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D geometry and crisp CanvasTexture silkscreen graphics: machined anodized aluminum 84HP skiff with chamfered cheeks, slotted rack rail screws, tactile knurled aluminum knobs with white indicator lines, chrome hex-nut 3.5mm patch jacks, illuminated step LEDs, glowing catenary silicone patch cables, and a calibrated 2D Canvas CRT oscilloscope. Zero external 3D models, HDRIs, or remote bitmaps.

## Shapes
- Border radius: Precision industrial chamfers: 12px inspector cards and oscilloscope frame, 8px module bay tiles and camera preset pills, 6px step-sequencer keys, and 9999px status LED indicators. (token: `full`)

## Components
- Top Telemetry Command Bar (Full-width 56px flex bar with 1px #262C36 bottom hairline; collapses cleanly on mobile to brand, live price, audio mute, and Quote button.)
- Interactive Three.js 3D Eurorack Skiff Viewport (Left 64% full-height viewport on desktop (>=1024px), crisp 320px-tall full-width stage on mobile with touch drag/pinch orbit.)
- Docked Live CRT Oscilloscope & 8-Step Synth Transport (Compact dark gunmetal dock with 1px #262C36 border, 2-part horizontal split on desktop and clean 2-row stack on mobile.)
- Right-Hand Industrial Configurator Inspector (Rack / Patchbay / Synth) (Fixed-width 420px scrollable right rail on desktop with sticky tab strip; full-width tabbed panel on mobile with >=44px controls.)
- Slide-Over Build Quote & Spec Sheet Drawer (460px right-aligned slide-over drawer with dimmed backdrop on desktop, full-screen sheet on mobile, crisp JetBrains Mono tabular pricing.)

## Do's and Don'ts
- Don't: Do not load any external .glb, .gltf, .hdr, audio sample (.mp3/.wav), CDN font, or remote image URL — all 3D meshes, textures, oscilloscope traces, and Web Audio synthesis must be 100% procedural and local.
- Don't: Do not auto-play Web Audio on initial page load; initialize AudioContext strictly after the user clicks Play, a note pad, or Unmute, and always show a visible audio/mute toggle.
- Don't: Do not leave the 3D scene dark or unreadable; calibrate studio three-point + rim lighting and procedural metallic roughness so the anodized skiff, faceplate labels, knobs, and glowing cables are crisp and high-contrast immediately on load.
- Don't: Do not display any calendar years or dates (2024, 2025, 2026, 2027, etc.) anywhere in the UI, serial badges, or build quote sheet.
- Don't: Do not mention any real synthesizer manufacturers, Eurorack brands, or trademarked hardware series.
- Don't: Do not include any backend code, external API fetches, CDN references (no fonts.googleapis.com, unpkg, jsdelivr), or source maps (`build.sourcemap: false`, `base: './'`).
- Don't: Do not clip content with `clip-path: inset(...)` or cause horizontal overflow at 1440x900 desktop or 390x844 mobile; keep console errors at zero.
- Don't: Do not mention VibeFather inside the app UI except for the optional [CREDIT] footer link.

## Motion
- Smooth 60fps OrbitControls damping (dampingFactor 0.06) and 480ms eased camera-angle transitions between Hero 3/4, Front Faceplate, Patch Macro, and Side Cheek presets (immediately yielding on manual pointer drag).
- Real-time 3D potentiometer knob rotation synchronized with the Cutoff, Resonance, Detune, and Delay sliders, plus pulsing emissive LEDs locked to the 8-step sequencer BPM.
- Crisp 220ms mechanical slide-in for swapping a 3D Eurorack module in its rack bay and smooth curve interpolation when toggling glowing 3D silicone patch cables.
- 60fps CRT phosphor oscilloscope canvas trace with subtle afterglow trail (degrading cleanly to a crisp static preview waveform when audio is paused or prefers-reduced-motion is active).
- 240ms cubic-bezier(0.22, 1, 0.36, 1) slide-over animation for the Build Quote & Spec Drawer.

## Imagery
100% procedural Three.js 3D geometry and crisp CanvasTexture silkscreen graphics: machined anodized aluminum 84HP skiff with chamfered cheeks, slotted rack rail screws, tactile knurled aluminum knobs with white indicator lines, chrome hex-nut 3.5mm patch jacks, illuminated step LEDs, glowing catenary silicone patch cables, and a calibrated 2D Canvas CRT oscilloscope. Zero external 3D models, HDRIs, or remote bitmaps.

## Tone
Tactile industrial engineering and cassette-futurism studio laboratory: crisp silkscreen clarity, calibrated phosphor telemetry, authoritative hardware detail, zero gimmickry.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-synthesizer-eurorack-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
