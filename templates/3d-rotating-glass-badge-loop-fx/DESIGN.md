---
name: "3D Rotating Glass Badge Loop FX"
rounded: "full"
colors:
  obsidian_velvet_stage: "#07080D"
  smoked_crystal_core: "#121622"
  champagne_prism_gold: "#F6D38B"
  prismatic_ice_cyan: "#67E8F9"
  amethyst_caustic_tint: "#C4B5FD"
  specular_pure_crystal: "#FFFFFF"
  porcelain_engraving_ink: "#F8FAFC"
  muted_platinum_label: "#94A3B8"
  warm_gallery_ivory: "#F6F3EC"
typography:
  engraved_luxury_emblem_title_hallmark_wordmark: { family: "Cormorant Garamond Variable", weights: [600, 700] }
  category_micro_labels_subtitle_studio_drawer_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  engraved_edition_number_timecode_scrubber_code_export_tabs: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The 3D chamfered crystal medallion and its subtle orbiting rings are optically centered with proportional scale (`radius = min(width, height) * 0.30` in 16:9 / 1:1 and `min(width, height) * 0.33` in 9:16), guaranteeing generous breathing space around the badge and orbital glints plus >= 72px bottom clearance above the corner control pill at both 1440x900 desktop and 390x844 mobile with zero clipping or overlap."
radius: "Precision chamfered octagonal 3D crystal medallion with crisp beveled facet edges, 9999px circular inner engraved ring, orbital halos, and bottom-right dark frosted floating control pill, 16px Studio popover drawer."
---

# 3D Rotating Glass Badge Loop FX — Design System

## Overview
A pure studio-stage 60fps deterministic 3D refractive glass award emblem loop for [BRAND] ('[CATEGORY]', '[BADGE_TITLE]', '[BADGE_NUMBER]', '[SUBTITLE]', prismatic tint [PRISM_TINT]) exposing renderAt(t) and window.__VF_RENDER_AT__(t). A luminous chamfered crystal medallion is clearly framed from t=0.4s with smooth 3D orbital spin, multi-facet extruded glass rim thickness, sweeping prismatic caustic reflections, subtle orbiting glints, and engraved front/back faces. Includes live editable badge title, number, and labels, Obsidian Dark / Transparent Alpha / Warm Ivory stage toggle, 16:9 / 1:1 / 9:16 aspect switcher, watermark-free 60fps WebM & 2x PNG local export, and Web / HyperFrames / Remotion code tabs inside a bottom-right data-vf-stage-chrome pill.

- Audience: Brand designers, motion directors, indie product founders, and creative engineers producing luxury award badges, milestone seals, hero glass emblems, and transparent video overlays.
- Tone: Quiet dark luxury optical crystal: obsidian velvet depth, champagne gold and prismatic sapphire dispersion, haute-horlogerie bevel precision, and serene orbital weightlessness.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Velvet Stage** `#07080D` — Default deep dark-luxury studio canvas showcasing luminous glass refraction and caustic floor bounce
- **Smoked Crystal Core** `#121622` — Translucent interior refractive body of the chamfered glass medallion and dark frosted control pill
- **Champagne Prism Gold** `#F6D38B` — Default [PRISM_TINT] driving engraved serif gold gleam, chamfer bevel catchlights, and orbital glints
- **Prismatic Ice Cyan** `#67E8F9` — Chromatic optical dispersion cool edge shimmer sweeping across the extruded crystal bevel facets
- **Amethyst Caustic Tint** `#C4B5FD` — Secondary spectral refraction dispersion stop inside sweeping diagonal caustic bands
- **Specular Pure Crystal** `#FFFFFF` — Razor-sharp 1px chamfer highlights, four-point star glints, and bright caustic flare core
- **Porcelain Engraving Ink** `#F8FAFC` — High-contrast engraved award title, edition number, and crisp control bar icons
- **Muted Platinum Label** `#94A3B8` — Subtle timecode readouts, orbital micro-labels, and Studio drawer secondary copy
- **Warm Gallery Ivory** `#F6F3EC` — Optional bright luxury editorial backdrop preset alongside Dark Obsidian and Transparent Alpha

## Typography
- **Engraved Luxury Emblem Title & Hallmark Wordmark** — Cormorant Garamond Variable (OFL), weights 600/700. Self-host the font files.
- **Category Micro-Labels, Subtitle & Studio Drawer UI** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Engraved Edition Number, Timecode Scrubber & Code Export Tabs** — JetBrains Mono Variable (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The 3D chamfered crystal medallion and its subtle orbiting rings are optically centered with proportional scale (`radius = min(width, height) * 0.30` in 16:9 / 1:1 and `min(width, height) * 0.33` in 9:16), guaranteeing generous breathing space around the badge and orbital glints plus >= 72px bottom clearance above the corner control pill at both 1440x900 desktop and 390x844 mobile with zero clipping or overlap.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI 3D-projected HTML5 Canvas 2D luxury glass optics: chamfered 8-sided refractive crystal slab with extruded multi-facet glass walls, chromatic Fresnel edge dispersion, depth-offset internal star-compass engraving, perspective-mapped serif & monospace typography on obverse and reverse faces, sweeping diagonal prismatic caustic reflection, split-depth elliptical orbital hairline rings, and four-point diamond star glints. Zero external images.

## Shapes
- Border radius: Precision chamfered octagonal 3D crystal medallion with crisp beveled facet edges, 9999px circular inner engraved ring, orbital halos, and bottom-right dark frosted floating control pill, 16px Studio popover drawer. (token: `full`)

## Components
- Full-Viewport 3D Refractive Glass Badge Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Strict 0px horizontal overflow and zero overlapping pills on 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp frosted border, compact non-wrapping controls, and strict 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render a blank, empty, or awkwardly thin edge-on medallion at t = 0.4s-0.8s; frame the chamfered crystal badge proudly at its luminous three-quarter hero angle across t = 0.0s-1.6s before sweeping through the full 360-degree turn.
- Don't: Do NOT rely on a WebGL context that can fail or drop transparency in headless Chromium; build the deterministic 3D projection purely on high-DPI HTML5 Canvas 2D so alpha-transparent WebM and 2x PNG exports work 100% reliably.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Don't: Do NOT display any calendar years (no 2024/2025/2026/2027), ceremony dates, or copyright years anywhere on the badge or controls; use ordinal edition stamps like `NO. 01` or `TIER I`.
- Don't: Do NOT mention any real award organizations, luxury brands, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT autoplay Web Audio before an explicit user gesture; default to muted with a clear mute/unmute toggle.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external CDN/network requests, or allow clipped text or overlapping pills on 1440x900 desktop or 390x844 mobile.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 6.0-second 3D orbital loop mirrored on window.__VF_RENDER_AT__(t). Initial live load starts smoothly at t = 0.55s (radiant three-quarter luxury hero angle with full caustic gleam). Across t = 0.0s to 1.6s, the crystal medallion glides serenely across its luminous front hero display arc (`yaw` smoothly sweeping from -22deg through 0deg to +22deg) so t = 0.4s-0.8s is ALWAYS bold, fully legible, centered, and dazzling (never blank or turned edge-on!). From t = 1.6s to 4.9s it executes a weighted, luxurious 360-degree 3D orbital turn revealing its thick chromatic-dispersed glass bevel facets and engraved crystal reverse before easing smoothly back into -22deg at t = 6.0s = 0.0s. When prefers-reduced-motion is active, hold statically at t = 0.55s.
- Continuous optical levitation and subtle pitch tilt (`pitch = 9deg * sin(2 * PI * t / 6.0)`, `verticalFloat = 7px * sin(2 * PI * t / 6.0)`) keep the crystal emblem effortlessly buoyant across the full loop seam.
- Sweeping prismatic caustic reflection: a crisp layered chromatic specular band (`#67E8F9` -> `#FFFFFF` -> `#F6D38B` -> `#C4B5FD` blended softly with screen/lighter compositing clipped strictly inside the front/back crystal polygon) glides across the chamfered face in physical sync with yaw angle, accompanied by a soft dancing caustic glow pool cast onto the obsidian stage below (hidden cleanly in Transparent Alpha mode).
- Orbiting optical glints & hairline rings: two ultra-thin tilted 3D elliptical orbital rings split cleanly around the medallion's Z-depth (rear arc behind, front arc in front) while 10 deterministic four-point specular star glints drift along harmonic 3D orbits and peak in brightness when light catches the chamfer edges.

## Imagery
100% procedural high-DPI 3D-projected HTML5 Canvas 2D luxury glass optics: chamfered 8-sided refractive crystal slab with extruded multi-facet glass walls, chromatic Fresnel edge dispersion, depth-offset internal star-compass engraving, perspective-mapped serif & monospace typography on obverse and reverse faces, sweeping diagonal prismatic caustic reflection, split-depth elliptical orbital hairline rings, and four-point diamond star glints. Zero external images.

## Tone
Quiet dark luxury optical crystal: obsidian velvet depth, champagne gold and prismatic sapphire dispersion, haute-horlogerie bevel precision, and serene orbital weightlessness.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-rotating-glass-badge-loop-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
