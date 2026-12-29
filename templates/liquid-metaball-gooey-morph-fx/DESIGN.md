---
name: "Liquid Metaball Gooey Morph FX"
rounded: "full"
colors:
  abyssal_ink: "#06080A"
  graphite_glass: "#11151B"
  electric_volt: "#D4FF00"
  liquid_silver: "#E6EDF5"
  emerald_current: "#00E599"
  slate_muted: "#7D8896"
typography:
  display_title_lockup: { family: "Syne", weights: [600, 700, 800] }
  subline_and_drawer_ui: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  timecode_shader_metrics_and_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh viewport (overflow: hidden) with generous studio margin framing the centered 3D metaball sculpture (spanning ~56% of viewport height on desktop and ~72% width on mobile); bottom-right floating pill inset 16px from viewport edges."
radius: "9999px sleek floating bottom-right control pill; 14px frosted Graphite Glass card for Customize and Code drawers with 1px rgba(230,237,245,0.12) border."
---

# Liquid Metaball Gooey Morph FX — Design System

## Overview
A pure full-viewport 100vw x 100vh obsidian studio stage rendering interactive 3D signed-distance-field liquid metaball spheres with specular studio softbox reflections, magnetic pointer attraction, smooth droplet fusion, crisp fintech typography lockup, and three switchable metallic finishes (Volt, Chrome, Obsidian), paired with a deterministic 60fps timeline, offline WebM/PNG export, and copyable Web/HyperFrames/Remotion code inside a compact corner pill.

- Audience: Frontend engineers, creative technologists, fintech product teams, and motion designers looking for a tactile liquid-metal shader hero or video stinger with zero external HDRIs or stock assets.
- Tone: High-voltage, sculptural, surgical fintech craft—liquid precision with crisp specular highlights and zero gimmicky blur.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Abyssal Ink** `#06080A` — Pure obsidian studio stage canvas background
- **Graphite Glass** `#11151B` — Floating corner pill shell, drawer background, and deep metaball core tone
- **Electric Volt** `#D4FF00` — Primary acid-volt Fresnel rim highlight, specular energy edge, and active pill indicator
- **Liquid Silver** `#E6EDF5` — Razor-sharp studio softbox reflections and crisp display typography
- **Emerald Current** `#00E599` — Secondary iridescent subsurface rim sheen and hover pulse accent
- **Slate Muted** `#7D8896` — Subtle hairline framing ticks and compact control labels

## Typography
- **Display title lockup** — Syne (OFL), weights 600/700/800. Self-host the font files.
- **Subline and drawer UI** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **Timecode, shader metrics, and code drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh viewport (overflow: hidden) with generous studio margin framing the centered 3D metaball sculpture (spanning ~56% of viewport height on desktop and ~72% width on mobile); bottom-right floating pill inset 16px from viewport edges.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL2 GLSL 3D signed-distance-field raymarching (with automatic Canvas 2D specular fallback) rendering smooth-minimum liquid metal spheres, mathematical 3-light studio softbox reflections, chromatic Fresnel rim lighting, and crisp canvas-composited Syne/Space Grotesk typography plus subtle corner crosshair ticks. Zero external HDRIs, textures, or photos.

## Shapes
- Border radius: 9999px sleek floating bottom-right control pill; 14px frosted Graphite Glass card for Customize and Code drawers with 1px rgba(230,237,245,0.12) border. (token: `full`)

## Components
- Pure Full-Viewport Liquid Metaball Stage (Full-viewport fixed container (100vw x 100dvh, overflow: hidden) with DPR-capped (max 2x) WebGL2 shader canvas composited seamlessly with a 2D vector typography/HUD pass so both desktop (1440x900) and mobile (390x844) maintain balanced negative space and sharp legibility.)
- Floating Bottom-Right Stage Chrome Pill (Single compact horizontal pill (height 42px) pinned fixed bottom-4 right-4 z-50; gracefully compacts on 390px mobile screens with zero horizontal overflow.)
- Customize Drawer & Offline Export Engine (Floating 320px dark glass panel (calc(100vw - 32px) on mobile) anchored bottom-16 right-4 with clean spacing and crisp contrast.)
- Web / HyperFrames / Remotion Code Drawer (Clean frosted dark drawer (max-width 640px, max-height 76dvh) with tab pills, JetBrains Mono code viewer, and keyboard Esc dismissal.)

## Do's and Don'ts
- Don't: Do NOT add permanent page headers, navbars, feature cards, marketing paragraphs, or footers around the pure 100vw x 100vh studio canvas.
- Don't: Do NOT start on a blank or faded frame at t=0: the sculpted liquid metaballs and sharp specular highlights must be fully formed and visible from frame zero.
- Don't: Do NOT forget data-vf-stage-chrome on the bottom-right pill wrapper and on every opened Customize/Export/Code drawer.
- Don't: Do NOT load external HDRIs, textures, CDN fonts, or scripts—and never embed CDN URLs (fonts.googleapis.com, fonts.gstatic.com, unpkg.com, jsdelivr.net, cdnjs.cloudflare.com) inside copyable code tabs.
- Don't: Do NOT reference real fintech, crypto, or hardware brands, competitor names, or calendar dates/years anywhere in copy or code.
- Don't: Do NOT output source maps (sourcemap: false), leak src/ into dist/, trigger external network requests, or produce console errors on desktop or mobile.

## Motion
- Immediate peak-sculpture state at t=0: 9 raymarched liquid spheres are already mid-fusion at center stage with taut molten necks, razor-sharp studio strip reflections, and glowing Electric Volt (#D4FF00) Fresnel edges alongside the crisp display title—never empty or faded out.
- Deterministic 6.0s periodic loop via window.__vfRenderAt(t): spheres follow exact integer-harmonic Lissajous and orbital orbits (sin/cos multiples of 2*PI*t/6) so droplets continuously orbit, stretch viscous necks, fuse into sculptural forms, and split cleanly back to t=0 with zero seam.
- Interactive live magnetism: pointer movement attracts a dedicated magnetic satellite sphere with spring-damped velocity (forming elastic gooey bridges when passing near the central cluster); click triggers a damped radial burst impulse that momentarily separates outer droplets before elastic coalescence; drag shifts the procedural studio softbox reflection angle.
- Prefers-reduced-motion holds a crisp sculpted mid-fusion frame at t=0.4s while keeping interactive material presets, customization, and offline export active.

## Imagery
100% procedural WebGL2 GLSL 3D signed-distance-field raymarching (with automatic Canvas 2D specular fallback) rendering smooth-minimum liquid metal spheres, mathematical 3-light studio softbox reflections, chromatic Fresnel rim lighting, and crisp canvas-composited Syne/Space Grotesk typography plus subtle corner crosshair ticks. Zero external HDRIs, textures, or photos.

## Tone
High-voltage, sculptural, surgical fintech craft—liquid precision with crisp specular highlights and zero gimmicky blur.

---
— Prompt by VibeFather · https://vibefather.ai/t/liquid-metaball-gooey-morph-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
