---
name: "3D Acoustic Vinyl Listening Room Sim"
rounded: "full"
colors:
  nocturnal_walnut_obsidian: "#130F0C"
  smoked_cedar_surface: "#1E1814"
  warm_parchment_paper: "#F2E9D8"
  roasted_ink_on_paper: "#1C1511"
  ivory_cream_text: "#EFE5D4"
  tungsten_tube_amber: "#E88A38"
  antique_brushed_brass: "#CCA055"
  acoustic_crimson_velvet: "#8E3427"
typography:
  display_headings_studio_wordmark_and_vinyl_album_typography: { family: "Fraunces", weights: [500, 600, 700] }
  controls_treatment_descriptions_and_room_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  hz_frequency_scales_db_deltas_rt60_seconds_and_room_coordinates: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport desktop studio layout (100dvh split: ~66% interactive 3D listening sanctuary on left, 430px tabbed dark-and-warm-paper console rail on right; 56px slim top bar; 16px-20px interior card padding). On mobile (< 1024px), clean vertical stack with a 54vh (min 360px) 3D sanctuary above the tabbed acoustic console, minimum 44px touch targets, and zero horizontal overflow."
radius: "Warm mid-century modernist radii: 12px outer acoustic instrument cards, 8px toggle cards and parchment meter wells, 9999px capsule pills for camera views and transport triggers."
---

# 3D Acoustic Vinyl Listening Room Sim — Design System

## Overview
Build an atmospheric museum-grade Three.js 3D mid-century audiophile vinyl listening room and live Web Audio room acoustics simulator for [BRAND] featuring the [SYSTEM_NAME] inside a [ROOM_DIMENSIONS] sanctuary designed by [STUDIO_LOCATION]. Visitors inspect a procedural walnut-slat chamber with glowing vacuum tubes, a spinning turntable with cued tonearm playing [VINYL_PRESSING], twin horn floorstanding speakers, and a movable sculpted walnut-and-leather lounge chair. Toggling 3D acoustic treatment panels (quadratic wood diffusers, corner bass traps, heavy velvet drapes, wool floor rug) and dragging the chair position audibly transforms synthesized Web Audio audiophile test tracks via live room-mode BiquadFilters, stereo sweet-spot panning, and RT60 reverberation while updating warm-paper analog VU meters, parametric EQ response curves, 3D acoustic wave rays, and an exportable PNG/PDF Acoustic Room Report.

- Audience: Audiophiles, acoustic architects, interior designers, studio engineers, and creative technologists exploring room acoustics and hi-fi spatial staging.
- Tone: Nocturnal, intimate mid-century listening sanctuary paired with crisp warm-paper acoustic laboratory instrumentation—tactile, atmospheric, and technically credible.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Nocturnal Walnut Obsidian** `#130F0C` — Primary dark studio canvas, top cinema bar, and listening chamber exterior frame
- **Smoked Cedar Surface** `#1E1814` — Floating dark transport bar, camera controls, and recessed dark panel containers
- **Warm Parchment Paper** `#F2E9D8` — Signature warm-paper instrument cards (live parametric EQ graph, analog VU dial faces, acoustic telemetry card, and printable room report)
- **Roasted Ink on Paper** `#1C1511` — Crisp high-contrast typography, chart grid labels, and scales on warm-paper parchment modules
- **Ivory Cream Text** `#EFE5D4` — Primary readable labels and headings on dark nocturnal surfaces
- **Tungsten Tube Amber** `#E88A38` — Primary luminous hero accent for glowing vacuum-tube filaments, live EQ response curves, acoustic wave rings, and play CTA
- **Antique Brushed Brass** `#CCA055` — Secondary warm metallic accent for turntable strobe rim, VU bezels, RT60 sweet-spot corridor, and active panel badges
- **Acoustic Crimson Velvet** `#8E3427` — Secondary rich heritage accent for heavy velvet drapes, stereo reflection rays, and untamed room-mode resonance highlights

## Typography
- **Display headings, studio wordmark, and vinyl album typography** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Controls, treatment descriptions, and room controls** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Hz frequency scales, dB deltas, RT60 seconds, and room coordinates** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport desktop studio layout (100dvh split: ~66% interactive 3D listening sanctuary on left, 430px tabbed dark-and-warm-paper console rail on right; 56px slim top bar; 16px-20px interior card padding). On mobile (< 1024px), clean vertical stack with a 54vh (min 360px) 3D sanctuary above the tabbed acoustic console, minimum 44px touch targets, and zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL Three.js mid-century interior architecture and hi-fi equipment with dynamically generated HTML5 Canvas PBR wood, oak herringbone, velvet, leather, woven rug, vinyl groove, and VU dial textures, paired with crisp Lucide icons and SVG/Canvas acoustic response graphs. Zero external images, zero external audio files, zero CDN HDRIs, zero third-party 3D models.

## Shapes
- Border radius: Warm mid-century modernist radii: 12px outer acoustic instrument cards, 8px toggle cards and parchment meter wells, 9999px capsule pills for camera views and transport triggers. (token: `full`)

## Components
- Top Nocturnal Cinema & Studio Bar (Fixed 56px top bar in #130F0C/95 with 1px bottom hairline #322821, clean horizontal alignment, responsive compaction at 390px mobile without crowding.)
- Procedural Three.js 3D Listening Sanctuary Stage (Dominant left 3D viewport (~66% width, full remaining height at 1440x900 desktop; 54vh min 360px full-width at 390x844 mobile). Top-left hosts a compact Warm-Paper Parchment (#F2E9D8/95, #1C1511 ink) Live Acoustic Telemetry Card showing RT60 (seconds), Sweet-Spot Lock (%), Low-End Variance (±dB), and Room Grade badge. Bottom-center hosts a floating dark-walnut Transport & A/B Bar: 'Play / Pause Vinyl', quick source switcher ('Nocturne Jazz', 'Analog Pad', 'Pink Noise', 'Tone Sweep'), and one-click 'Untreated vs Treated A/B' toggle so visitors immediately see and hear the difference.)
- Acoustic Console Rail — Tab 1: Room Treatments & Sweet-Spot Positioning (Right 430px scrollable console panel on desktop (tab bar + live RT60/Sweet-Spot status strip pinned at top); cleanly stacked below the 3D canvas on mobile with comfortable touch spacing.)
- Acoustic Console Rail — Tab 2: Warm-Paper Parametric EQ, RT60 & Dual VU Meters (Warm-paper parchment instrument cards nestled cleanly inside the right rail with crisp JetBrains Mono tabular numerals and zero overlapping axis text at both desktop and mobile widths.)
- Acoustic Console Rail — Tab 3: Hi-Fi Rig Tuning & Offline Room Report Export (Clean structured tuning cards above a warm-paper specification summary ledger and full-width Tungsten Amber + Smoked Cedar export action buttons.)
- Printable Warm-Paper Acoustic Measurement Sheet (@media print) (Clean single-page portrait A4 / US Letter print layout in dark ink on clean paper with zero clipped tables or split cards.)

## Do's and Don'ts
- Don't: Never mention or imitate any real hi-fi audio brands, turntable makers, speaker manufacturers, vacuum-tube brands, electric-piano trademarks, or famous mid-century furniture designers; keep [BRAND], [SYSTEM_NAME], and all equipment geometry 100% original and fictional.
- Don't: Never include any hardcoded calendar years or dates anywhere in the UI, vinyl record labels, measurement reports, or footer copy.
- Don't: Never load external CDN scripts, Google Fonts links, external .mp3/.wav audio files, external .hdr/.exr HDRI maps, or third-party .glb/.gltf models.
- Don't: Never use fragile HalfFloatType or PMREMGenerator pipelines that can crash or produce a black WebGL canvas under headless Chromium; use a procedural CanvasTexture equirectangular studio reflection map paired with balanced physical directional, spot, point, and hemisphere lights.
- Don't: Never auto-play Web Audio before a user click/gesture; lazily unlock AudioContext cleanly on the first interaction, protect against clipping with a DynamicsCompressorNode, and always show a clear Mute/Unmute toggle.
- Don't: Never allow OrbitControls to clip outside the listening room walls or floor; clamp polar angle, azimuth, and distance safely inside the architectural chamber.
- Don't: Never add backend calls, API endpoints, analytics, or source maps (build.sourcemap must be false), and keep dist/ well under 20 MB.
- Don't: Never hide elements behind clip-path or opacity:0 intersection-observer traps; ensure the full 3D listening sanctuary and warm-paper telemetry render immediately at 1440x900 desktop and 390x844 mobile with zero console errors or horizontal overflow.
- Don't: Never mention VibeFather inside the site copy except the optional subtle [CREDIT] footer link.

## Motion
- Smooth damped OrbitControls constrained safely inside the 3D listening chamber boundaries, paired with 0.08-lerp cinematic camera transitions across Listening Chair, Turntable & Tubes, Horn Stage, and Room Plan Top views.
- Continuous 60fps audio-reactive 3D animations: rotating vinyl platter (33 1/3 or 45 RPM), articulated tonearm lifting and cueing cleanly onto the vinyl record groove on Play, subtle woofer cone excursion synced to low-frequency FFT energy, warm breathing vacuum-tube filament glow, expanding translucent acoustic wave rings from both horn speakers, and smooth physical slide/unfurl animations as acoustic treatment panels and the lounge chair move.
- Live 60fps warm-paper analog VU meter needle physics (fast attack, smooth vintage ballistic release), real-time FFT spectrum bars overlaid under the smooth parametric room EQ curve, and crisp 150ms tactile switch transitions.
- Full prefers-reduced-motion compliance: when enabled, pause expanding wave ring animations and idle camera sway while preserving manual orbit, acoustic treatment deployment, live audio playback, and telemetry charts.

## Imagery
100% procedural WebGL Three.js mid-century interior architecture and hi-fi equipment with dynamically generated HTML5 Canvas PBR wood, oak herringbone, velvet, leather, woven rug, vinyl groove, and VU dial textures, paired with crisp Lucide icons and SVG/Canvas acoustic response graphs. Zero external images, zero external audio files, zero CDN HDRIs, zero third-party 3D models.

## Tone
Nocturnal, intimate mid-century listening sanctuary paired with crisp warm-paper acoustic laboratory instrumentation—tactile, atmospheric, and technically credible.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-acoustic-vinyl-listening-room-sim · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
