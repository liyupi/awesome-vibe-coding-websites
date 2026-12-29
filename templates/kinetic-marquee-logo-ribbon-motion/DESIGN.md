---
name: "Kinetic Marquee Logo Ribbon Motion"
rounded: "full"
colors:
  studio_pure_white: "#FFFFFF"
  ceramic_tile_surface: "#F8FAFC"
  hairline_silver: "#E2E8F0"
  precision_graphite: "#0B0F19"
  muted_slate: "#64748B"
  cobalt_prism: "#1D4ED8"
  cyan_specular_glint: "#0EA5E9"
  signal_vermilion: "#E11D48"
typography:
  marquee_wordmarks_display_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  floating_controls_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  timecode_dimensions_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh viewport with zero outer chrome. Centered motion composition occupies 75% to 88% of viewport width and height with generous studio white breathing room; dual marquee tracks separated by a 20px vertical gutter, glyph tiles spaced by 24px horizontal gaps (scaling proportionally for 9:16 and 1:1 frames). Floating control pill anchored 16px from bottom-right viewport edges."
radius: "16px sculpted glyph tile corners, 9999px pill radius on the collapsed bottom-right floating control bar and micro-eyebrow capsule, 20px outer radius on the floating glass Controls/Export popover, and 16px left-edge radius on the slide-over Code drawer."
---

# Kinetic Marquee Logo Ribbon Motion — Design System

## Overview
A pure-stage minimalist 60fps motion block for [BRAND] on a crisp studio white (#FFFFFF) 100dvh full-bleed canvas. It showcases a velvet-smooth dual-track counter-flowing kinetic brand-glyph marquee ribbon displaying invented abstract geometric studio marks ([MARQUEE_MARKS_TOP] on the upper track and [MARQUEE_MARKS_BOTTOM] on the lower track) beneath a refined micro-caption ([EYEBROW_LABEL]), complete with optical frosted edge fade masks, subtle harmonic velocity skew, and a passing diagonal specular sheen. Built around a deterministic t in [0, 1] HTML5 Canvas 2D engine with a single compact bottom-right floating translucent pill (collapsed by default) that reveals a glass Controls/Export popover (16:9, 9:16, 1:1, Alpha, live copy/palette/speed, gesture-gated Web Audio SFX, offline 60fps WebM and 2x PNG export) and a slide-over Code drawer with zero-CDN 1-click copy tabs for HTML+GSAP (HyperFrames), Remotion TSX, and React Motion.

- Audience: Design engineers, motion designers, startup founders, and video creators producing hero partner ribbons, launch trailers, and crisp alpha-channel motion overlays.
- Tone: Swiss optical minimalism, crisp architectural precision, effortless velvet kinetic polish, zero dashboard clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Pure White** `#FFFFFF` — Full-bleed 100dvh motion stage background and left/right optical frosted edge fade mask anchor.
- **Ceramic Tile Surface** `#F8FAFC` — Sculpted marquee emblem pill fill and subtle resting architectural card surface.
- **Hairline Silver** `#E2E8F0` — Crisp 1px tile borders, Swiss perimeter registration hairlines, and glass pill dividers.
- **Precision Graphite** `#0B0F19` — Primary geometric glyph ink, marquee wordmark typography, and active pill button contrast.
- **Muted Slate** `#64748B` — Micro-eyebrow caption, secondary telemetry readouts, and inactive control icons.
- **Cobalt Prism** `#1D4ED8` — Primary studio accent highlight for geometric glyph cores, active badge states, and export button focus.
- **Cyan Specular Glint** `#0EA5E9` — Diagonal passing optical light sheen band and rim reflection catching tile edges across the marquee.
- **Signal Vermilion** `#E11D48` — Alternate warm Swiss accent preset available in the Controls popover and live palette switcher.

## Typography
- **Marquee Wordmarks & Display Labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Floating Controls & Drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Timecode, Dimensions & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh viewport with zero outer chrome. Centered motion composition occupies 75% to 88% of viewport width and height with generous studio white breathing room; dual marquee tracks separated by a 20px vertical gutter, glyph tiles spaced by 24px horizontal gaps (scaling proportionally for 9:16 and 1:1 frames). Floating control pill anchored 16px from bottom-right viewport edges.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn vector geometry inside HTML5 Canvas 2D. Twelve completely original abstract geometric studio emblems (aperture diamond, dual-orbit rings, stepped prism chevron, split meridian disc, modular bracket knot, tri-facet hexagon, concentric wave gate, offset grid quartet, kinetic ribbon arc, radial compass star, chamfered monolith, and twin-tangent lens) rendered with crisp sub-pixel precision. Zero raster stock photography and zero real company logos.

## Shapes
- Border radius: 16px sculpted glyph tile corners, 9999px pill radius on the collapsed bottom-right floating control bar and micro-eyebrow capsule, 20px outer radius on the floating glass Controls/Export popover, and 16px left-edge radius on the slide-over Code drawer. (token: `full`)

## Components
- Pure Full-Bleed 60fps Motion Stage (Fixed 100dvh full-viewport stage flex-centered with zero scrollbars and zero overflow at both 1440x900 desktop and 390x844 mobile. When switching between 16:9 (1280x720), 9:16 (720x1280), 1:1 (1080x1080), and Alpha, the canvas stage smoothly fits inside the viewport with crisp Aspect-locked framing and full retina DPR clarity.)
- Floating Bottom-Right Control Pill (Fixed bottom-4 right-4 z-30, height strictly 38px (<= 40px), frosted translucent surface rgba(255,255,255,0.82) with backdrop-blur-md, 1px #E2E8F0 border, soft ambient elevation shadow, compact horizontal flex row that fits effortlessly on 390px mobile without crowding the centered motion ribbon.)
- Floating Glass Controls & Export Popover (Fixed bottom-16 right-4 z-40, width 340px on desktop and calc(100vw - 32px) max-w-[340px] on 390px mobile, max-height 72dvh with internal clean scroll if needed, frosted white glass rgba(255,255,255,0.92) + backdrop-blur-xl + 1px #E2E8F0 border and refined shadow.)
- Slide-Over Multi-Engine Code Drawer (Fixed inset-y-3 right-3 z-50, width 460px on desktop and calc(100vw - 24px) on 390px mobile, frosted light glass sheet rgba(255,255,255,0.96) with crisp #0B0F19 monospace code well (#0F172A dark code surface with clean syntax indentation), subtle dimmed backdrop click-to-close.)

## Do's and Don'ts
- Don't: Never render a permanent top toolbar, permanent right inspector sidebar, permanent heavy bottom timeline deck, or page footer on load; the viewport must open as a pure studio white (#FFFFFF) 100dvh full-bleed motion stage with only one collapsed <= 40px translucent floating pill in the bottom-right corner.
- Don't: Never include VibeFather or 'Template by VibeFather' strings anywhere in the rendered UI, canvas artwork, page footer, or copyable code snippets (omit any footer and do not render [CREDIT] inside the stage).
- Don't: Never use the phrase 'Vibe Motion' anywhere in visible UI copy, code comments, titles, or exported snippets; use 'Motion Block' or '60fps Motion'.
- Don't: Never draw or reference real company logos, trademarked brand marks, real client names, or Simple Icons brand silhouettes; every emblem must be an original abstract geometric vector drawn procedurally in src/engine/glyphs.ts.
- Don't: Never include external CDN URLs (no fonts.googleapis.com, unpkg.com, cdn.jsdelivr.net, cdnjs.cloudflare.com) in index.html, source code, or generated HTML+GSAP / Remotion / React Motion snippets.
- Don't: Never use href='./' or bare directory links anywhere; use href='#' only if an anchor element is needed, and button elements for all interactive controls.
- Don't: Never include calendar dates or calendar years anywhere in the UI, marquee tiles, or exported code.
- Don't: Never autoplay Web Audio on page load; create and resume AudioContext strictly after an explicit user click on the SFX unmute toggle, using zero external .mp3 or .wav files.
- Don't: Never ship source maps (set build.sourcemap: false), keep dist/ well under 20 MB, and never hide visible elements with clip-path + IntersectionObserver.
- Don't: Zero backend, zero remote API calls, zero horizontal overflow, and zero console errors at both 1440x900 desktop and 390x844 mobile.

## Motion
- Deterministic 60fps loop driven purely by normalized phase t in [0, 1] over a default 6.0-second cycle (adjustable via 0.5x, 1x, 1.5x, and 2x speed multipliers) with exact integer track wrap so frame t = 1.0 matches t = 0.0 seamlessly with zero jump.
- Dual-track counter-flow: upper track glides smoothly leftward by exactly one full modular sequence width per loop while the lower track glides rightward by one full sequence width with a 0.35 phase offset for rich woven visual rhythm.
- Harmonic velocity skew curve: horizontal drift velocity carries a subtle sinusoidal surge v(t) = 1 + 0.22 * sin(2 * PI * t), coupling tile horizontal shear skewX (-3.8deg to +3.8deg proportional to instantaneous acceleration) for tactile elastic inertia without losing legibility.
- Diagonal specular light sweep: a 22deg luminous optical sheen (#0EA5E9 + #FFFFFF soft gradient band) sweeps across both ribbons twice per loop, transiently brightening tile 1px borders, boosting geometric glyph accent opacity, and casting a crisp micro-highlight across each emblem it crosses.
- Optical frosted edge fade masks: smooth multi-stop horizontal feather masks on both left and right ends (18% width each) dissolve entering and exiting glyph cards seamlessly into pure #FFFFFF (or pure alpha 0 in Alpha mode) using Canvas destination-in masking on an offscreen ribbon layer.
- Respect prefers-reduced-motion: automatically starts paused on an iconic balanced composition frame (t = 0.28) where the specular sheen illuminates the central emblems while allowing manual play, scrub, and export.

## Imagery
100% procedural code-drawn vector geometry inside HTML5 Canvas 2D. Twelve completely original abstract geometric studio emblems (aperture diamond, dual-orbit rings, stepped prism chevron, split meridian disc, modular bracket knot, tri-facet hexagon, concentric wave gate, offset grid quartet, kinetic ribbon arc, radial compass star, chamfered monolith, and twin-tangent lens) rendered with crisp sub-pixel precision. Zero raster stock photography and zero real company logos.

## Tone
Swiss optical minimalism, crisp architectural precision, effortless velvet kinetic polish, zero dashboard clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-marquee-logo-ribbon-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
