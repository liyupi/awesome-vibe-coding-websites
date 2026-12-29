---
name: "Commercial 3D Film Production House"
rounded: "none"
colors:
  carbon_obsidian: "#07080B"
  gunmetal_telemetry: "#10131A"
  matte_titanium: "#181D27"
  tungsten_bone: "#F4F6FA"
  cool_slate: "#96A2B8"
  chassis_grid_rule: "#252C3B"
  acid_volt: "#C8FF2E"
  signal_vermilion: "#FF3B30"
  depth_cyan: "#38BDF8"
typography:
  tactical_wide_display_headings: { family: "Syne", weights: [600, 700, 800] }
  technical_ui_and_body_copy: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  smpte_timecodes_telemetry_and_budget_readouts: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Max container width 1320px with razor-sharp 1px #252C3B framing rails, 16px–20px mobile padding and 32px desktop padding; full-viewport impact hero (min-h-[680px] lg:min-h-[760px]) followed by 96px section spacing with hairline structural crosshairs."
radius: "4px sharp tactical corners on outer stage frames and estimator cards, 2px micro-chamfered telemetry buttons and pass switches, 9999px only for live REC indicator dots."
---

# Commercial 3D Film Production House — Design System

## Overview
A flagship dark tactical portfolio website for [BRAND], a commercial 3D motion and product film production house featuring a live procedural Three.js WebGL director reel stage with real-time Shaded/Clay/Wireframe pass switching, hover frame-scrubbing case studies with wireframe breakdown wipes, studio pipeline schematics, and an interactive commercial production budget and timeline estimator.

- Audience: Brand creative directors, hardware and industrial launch teams, creative agencies, and executive producers commissioning flagship 3D launch films.
- Tone: Surgical, cinematic, tactical, uncompromising studio telemetry — disciplined precision rather than vague agency fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Carbon Obsidian** `#07080B` — Primary full-bleed dark tactical stage background
- **Gunmetal Telemetry** `#10131A` — Elevated HUD panels, case study cards, and estimator workbench
- **Matte Titanium** `#181D27` — Interactive control pills, active sliders, and breakdown drawer surfaces
- **Tungsten Bone** `#F4F6FA` — Primary high-contrast display headlines and technical readouts
- **Cool Slate** `#96A2B8` — Secondary body copy, pipeline notes, and inactive telemetry labels
- **Chassis Grid Rule** `#252C3B` — 1px tactical HUD hairlines, reticle corner brackets, and structural frames
- **Acid Volt** `#C8FF2E` — Primary hero accent: primary CTA fill (with #07080B text), active rig reticle, wireframe highlights, and timeline progress
- **Signal Vermilion** `#FF3B30` — Secondary hero accent: live REC telemetry dot, active frame scrubber needle, and expedited schedule warning
- **Depth Cyan** `#38BDF8` — Clay/depth render pass indicator and lookdev shader telemetry

## Typography
- **Tactical wide display headings** — Syne (OFL), weights 600/700/800. Self-host the font files.
- **Technical UI and body copy** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **SMPTE timecodes, telemetry, and budget readouts** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max container width 1320px with razor-sharp 1px #252C3B framing rails, 16px–20px mobile padding and 32px desktop padding; full-viewport impact hero (min-h-[680px] lg:min-h-[760px]) followed by 96px section spacing with hairline structural crosshairs.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-generated 3D & motion graphics: live Three.js WebGL procedural hard-surface sculptures (abstract turbine gyro rig, faceted optical prism array, kinetic parametric slat monolith) with automatic 2D Canvas 3D-projection fallback, interactive multi-frame procedural Canvas case study storyboards with Final/Wireframe split-wipe breakdown, and bespoke technical SVG pipeline schematics. Zero external images, videos, GLTFs, or commercial hardware silhouettes.

## Shapes
- Border radius: 4px sharp tactical corners on outer stage frames and estimator cards, 2px micro-chamfered telemetry buttons and pass switches, 9999px only for live REC indicator dots. (token: `none`)

## Components
- Tactical Telemetry Header (Sticky 68px header, bg #07080B/92 backdrop-blur, 1px border-b #252C3B, max-w-[1320px] flex row.)
- Hero Live WebGL Director Reel Stage (12-column grid inside max-w-[1320px] with visible 1px tactical framing border, subtle blueprint coordinate ticks, cleanly stacked on 390px mobile with full touch drag support.)
- Hover Frame-Scrubbing Case Studies Grid (2-column grid on md+/lg+ (1 column on 390px mobile) with 24px gap, 1px #252C3B borders, monospace spec footer per card.)
- Interactive Wireframe & Render-Pass Breakdown Lab (12-column split (8-col comparison canvas / 4-col technical telemetry panel on lg+, stacked on mobile).)
- Four-Stage Production Pipeline Schematics (4-column tactical strip on lg+ (2x2 on tablet, 1-col stack on mobile) separated by hairline 1px #252C3B rules.)
- Interactive Production Budget & Timeline Estimator (12-column split (7-col configurator / 5-col live estimate dossier on lg+, stacked on mobile).)

## Do's and Don'ts
- Don't: NEVER pass failIfMajorPerformanceCaveat: true to THREE.WebGLRenderer; always provide a graceful automatic 2D Canvas 3D-projection fallback if WebGL context creation fails so the hero canvas is never blank.
- Don't: Do NOT depict recognizable commercial hardware silhouettes (smartphones, sneakers, real cars, headphones) inside the 3D rigs; build original abstract industrial sculptures and precision mechanisms.
- Don't: Zero external images, videos, HDRIs, GLTF models, CDN fonts, or backend requests.
- Don't: Never mention any real 3D software brand, VFX house, film studio, or competitor name anywhere in copy or UI.
- Don't: Never render calendar years, award years, or calendar dates anywhere on the page.
- Don't: Never use bare directory links like href='./'; every link must point to a valid on-page #anchor or ./index.html.
- Don't: Never hide sections with opacity: 0 or clip-path: inset(0 0 100% 0) scroll-reveal traps; keep all content visible by default.
- Don't: Build minified static output into dist/ with base: './' and sourcemap: false; ensure zero horizontal overflow and zero console errors at 1440x900 and 390x844.

## Motion
- Continuous 60fps Three.js procedural geometry rotation, gyroscopic sub-part articulation, and pointer-driven camera orbit with smooth damping (slows to crisp static frame under prefers-reduced-motion).
- Instant 120ms material pass swap across Final Shaded, Studio Clay, and Wireframe Rig modes with HUD flash confirmation.
- Real-time pointer horizontal hover-scrubbing and touch-slider scrubbing on commercial case study cards, interpolating procedural canvas shot frames and SMPTE timecodes continuously.
- Zero scroll-hidden sections: every block renders at opacity: 1 immediately on load.

## Imagery
100% procedural code-generated 3D & motion graphics: live Three.js WebGL procedural hard-surface sculptures (abstract turbine gyro rig, faceted optical prism array, kinetic parametric slat monolith) with automatic 2D Canvas 3D-projection fallback, interactive multi-frame procedural Canvas case study storyboards with Final/Wireframe split-wipe breakdown, and bespoke technical SVG pipeline schematics. Zero external images, videos, GLTFs, or commercial hardware silhouettes.

## Tone
Surgical, cinematic, tactical, uncompromising studio telemetry — disciplined precision rather than vague agency fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/commercial-3d-film-production-house · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
