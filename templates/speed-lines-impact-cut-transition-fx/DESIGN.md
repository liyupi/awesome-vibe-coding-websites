---
name: "Speed Lines Impact Cut Transition FX"
rounded: "none"
colors:
  tactical_carbon_obsidian: "#07080C"
  hyper_volt_chartreuse: "#CEFF1A"
  plasma_crimson: "#FF2449"
  optical_tungsten_white: "#FAFBFF"
  gunmetal_armor_slate: "#151924"
typography:
  impact_cut_hero_headline: { family: "Archivo Black", weights: [400] }
  tactical_subheads_ui: { family: "Chakra Petch", weights: [600, 700] }
  telemetry_timecode: { family: "JetBrains Mono", weights: [500, 700] }
spacing: "Full-bleed 100vw x 100vh stage with zero outer margins; tactical viewfinder corner brackets inset 28px on desktop and 16px on mobile; bottom-right floating control pill pinned 16px from viewport edges."
radius: "Hard-edged 0px–2px chamfered tactical cuts on stage speed badges and HUD bars; 9999px capsule on the minimal floating bottom-right chrome pill and 12px chamfered container on collapsible drawers."
---

# Speed Lines Impact Cut Transition FX — Design System

## Overview
A pure full-viewport 100vw x 100vh tactical esports motion block rendering high-velocity radial kinetic speed lines, a chromatic zoom-punch shockframe, and a two-scene impact cut for [BRAND], engineered with deterministic 60fps renderAt(t) playback, live headline/color/intensity customization, offline 60fps WebM and 2x PNG export, optional synthesized Web Audio impact hits, and copyable Web, HyperFrames, and Remotion code.

- Audience: Esports editors, gaming content creators, trailer directors, and launch marketers crafting fast-cut intro hooks and high-energy scene wipes.
- Tone: High-voltage, razor-sharp, tactical esports kineticism with heavy editorial impact contrast.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Tactical Carbon Obsidian** `#07080C` — Primary full-screen studio stage void and deep impact backdrop
- **Hyper-Volt Chartreuse** `#CEFF1A` — Signature voltage accent for kinetic speed streaks, skewed badge fill, and impact shockwave rings
- **Plasma Crimson** `#FF2449` — Secondary kinetic chromatic split layer, danger chevrons, and Scene B slash highlight
- **Optical Tungsten White** `#FAFBFF` — Razor-sharp hero display typography and split-second optical flash shockframes
- **Gunmetal Armor Slate** `#151924` — Subtle tactical background geometric plates, diagonal hazard bands, and HUD frame accents

## Typography
- **Impact Cut Hero Headline** — Archivo Black (OFL), weights 400. Self-host the font files.
- **Tactical Subheads & UI** — Chakra Petch (OFL), weights 600/700. Self-host the font files.
- **Telemetry & Timecode** — JetBrains Mono (OFL), weights 500/700. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh stage with zero outer margins; tactical viewfinder corner brackets inset 28px on desktop and 16px on mobile; bottom-right floating control pill pinned 16px from viewport edges.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural HTML5 Canvas 2D vector geometry: seeded tapered radial speed-line wedges, starburst impact polygons, diagonal hazard chevron strips, halftone energy rings, and crisp corner HUD brackets — zero external images or video clips.

## Shapes
- Border radius: Hard-edged 0px–2px chamfered tactical cuts on stage speed badges and HUD bars; 9999px capsule on the minimal floating bottom-right chrome pill and 12px chamfered container on collapsible drawers. (token: `none`)

## Components
- Full-Viewport Kinetic Impact Cut Stage (Full-screen DPR-aware `<canvas>` (`100vw x 100vh`). On 1440x900 desktop, display headline scales to ~128px with generous radial speedline runway framing the central ellipse. On 390x844 mobile portrait, automatically wraps multi-word headlines cleanly onto 2 bold stacked lines (~54px–64px) and adapts the inner clear ellipse radius so radial speed lines frame the type dynamically without cutting through letter legibility.)
- Minimal Floating Bottom-Right Control Pill (Fixed bottom-4 right-4 z-50 flex items-center gap-1.5 rounded-full border border-white/15 bg-[#0C0E14]/88 backdrop-blur-md px-3 py-1.5 shadow-2xl, constrained cleanly inside `calc(100vw - 32px)` on 390px mobile.)
- Collapsible Live Customize & Offline Export Drawer (Anchored cleanly above the bottom-right pill (`w-[344px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto rounded-xl border border-white/15 bg-[#0C0E14]/95 backdrop-blur-xl p-4`).)
- Collapsible Web, HyperFrames & Remotion Code Drawer (Anchored above the bottom-right pill (`w-[460px] max-w-[calc(100vw-32px)] max-h-[72vh] flex flex-col rounded-xl border border-white/15 bg-[#0C0E14]/95 backdrop-blur-xl overflow-hidden`).)

## Do's and Don'ts
- Don't: Do not add any persistent top navbars, sidebars, footers, marketing copy, or feature grids around the studio stage.
- Don't: Do not omit `data-vf-stage-chrome` from the wrapper around the bottom-right floating pill and its collapsible drawers.
- Don't: Do not open on a blank or faded screen at t=0; t=0 must immediately show the iconic high-voltage radial speed-line impact lockup.
- Don't: Do not use Math.random() inside the per-frame render function; all streak angles, lengths, and micro-shake impulses must come from deterministic functions of `t` and a fixed PRNG seed.
- Don't: Do not include real esports leagues, copyrighted anime assets, calendar dates/years, competitor names, or external CDN URLs.
- Don't: Do not auto-play Web Audio without user interaction; never ship source maps or backend routes; guarantee zero console errors at 1440x900 and 390x844.

## Motion
- Deterministic 4.0-second seamless 4-beat editorial loop anchored on full-adrenaline Hero Impact Peak right at t=0.00s.
- Beat 1 (0.00s–0.90s): Scene A '[PRIMARY_HEADLINE]' locked center with skewed -7deg kinetic slant, RGB chromatic offset shadow ([ACCENT_COLOR] + #FF2449), pulsing concentric shock-rings, and 160 seeded tapered radial speed lines streaming around a clear central focal ellipse.
- Beat 2 (0.90s–1.45s): Vortex wind-up — radial streak count and stroke thickness ramp up exponentially, camera FOV zooms in (1.0 -> 1.22x) with deterministic high-frequency micro-recoil jitter, and diagonal tactical shutter blades converge.
- Beat 3 (1.45s–1.72s): 3-frame optical impact shockframe burst (inverted tungsten #FAFBFF starburst polygon with sharp black ink fracture rays -> hyper-volt [ACCENT_COLOR] inverted silhouette flash -> razor crimson/obsidian cross-slash wipe).
- Beat 4 (1.72s–4.00s): Scene B '[SECONDARY_HEADLINE]' slams in with critically-damped zoom overshoot (1.45x -> 1.0x), expanding twin shockwave rings, dynamic speedline velocity surge, and a final diagonal whip-blade wipe (3.25s–4.00s) snapping cleanly back into t=0.00s.

## Imagery
100% procedural HTML5 Canvas 2D vector geometry: seeded tapered radial speed-line wedges, starburst impact polygons, diagonal hazard chevron strips, halftone energy rings, and crisp corner HUD brackets — zero external images or video clips.

## Tone
High-voltage, razor-sharp, tactical esports kineticism with heavy editorial impact contrast.

---
— Prompt by VibeFather · https://vibefather.ai/t/speed-lines-impact-cut-transition-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
