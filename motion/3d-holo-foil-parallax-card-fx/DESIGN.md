---
name: "3D Holo Foil Parallax Card FX"
rounded: "full"
colors:
  obsidian_stage: "#040507"
  machined_titanium: "#12161E"
  electric_volt: "#CCFF00"
  spectral_cyan: "#00F0FF"
  prismatic_magenta: "#FF2E93"
  titanium_white: "#F4F7FA"
  etched_slate: "#8B95A7"
typography:
  card_wordmark_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  serial_telemetry_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
  drawer_ui_controls: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full 100vw x 100vh zero-scroll studio viewport with centered card stage (460px x 290px on desktop, fluid min(88vw, 440px) with 1.586:1 aspect ratio on mobile). Floating corner chrome pill pinned 16px from bottom and right edges with 8px internal gaps."
radius: "Card outer bezel 20px, internal micro-chip 6px, floating studio pill 9999px, popover drawers 16px, inner control inputs 10px."
---

# 3D Holo Foil Parallax Card FX — Design System

## Overview
A pure full-viewport studio motion stage presenting one precision-engineered 3D holographic diffraction foil membership card for [BRAND] ([CARD_TIER]), combining procedural CNC micro-guilloche engraving, rainbow spectral sheen, extruded metallic edge depth, deterministic 60fps figure-eight auto-orbit via window.__vfRenderAt(t), spring-damped cursor parallax, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Product designers, frontend engineers, fintech teams, and motion creators who need a razor-sharp 3D holographic card centerpiece for web hero sections or 60fps launch videos.
- Tone: Razor-sharp volt-fintech industrial precision—obsidian titanium surfaces, electric acid-volt accents, optical clarity, zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#040507` — Full-viewport uniform dark studio background canvas
- **Machined Titanium** `#12161E` — Primary card face dark anodized metallic substrate
- **Electric Volt** `#CCFF00` — Signature volt-fintech accent for status diode, micro-reticle, and active chrome highlights
- **Spectral Cyan** `#00F0FF` — Primary holographic diffraction dispersion band
- **Prismatic Magenta** `#FF2E93` — Secondary iridescent foil shift band opposite specular angle
- **Titanium White** `#F4F7FA` — High-contrast engraved brand wordmark and cardholder ink
- **Etched Slate** `#8B95A7` — Secondary micro-telemetry labels and subtle chrome captions

## Typography
- **Card Wordmark & Display** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Serial Telemetry & Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.
- **Drawer UI Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full 100vw x 100vh zero-scroll studio viewport with centered card stage (460px x 290px on desktop, fluid min(88vw, 440px) with 1.586:1 aspect ratio on mobile). Floating corner chrome pill pinned 16px from bottom and right edges with 8px internal gaps.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn visuals: live HTML5 Canvas 2D holographic diffraction grating, CNC micro-guilloche wave curves, anisotropic brushed-metal grain, geometric hexagonal security chip SVG, and offscreen high-DPI Canvas renderer for offline 2x PNG and 60fps WebM export. Zero external image URLs.

## Shapes
- Border radius: Card outer bezel 20px, internal micro-chip 6px, floating studio pill 9999px, popover drawers 16px, inner control inputs 10px. (token: `full`)

## Components
- Pure Studio 3D Card Stage (Fixed 100vw x 100vh flex center stage with perspective: 1200px, overflow: hidden, zero page scrollbar. Card dimensions 460px x 290px on desktop, scaling cleanly to min(88vw, 440px) with aspect-ratio 460/290 on 390x844 mobile without clipping during maximum 22-degree tilt.)
- Procedural Diffraction Foil & Extruded Depth Engine (Canvas fills the 460x290 card face at 2x devicePixelRatio with border-radius 20px clipping and crisp 1px metallic rim border; offscreen export canvas renders at 1920x1080 (2x PNG at 2880x1800) completely decoupled from DOM chrome.)
- Floating Studio Chrome Pill & Drawers (Outer wrapper fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; pill max-width calc(100vw - 32px) with crisp single-row layout on desktop and compact wrap on 390px mobile. Only one popover drawer (Customize, Export, or Code) opens at a time with Escape key and outside-click dismissal.)

## Do's and Don'ts
- Don't: No permanent top navigation bars, page headers, sidebars, marketing headlines, feature grids, or footers outside the pure 100vw x 100vh studio stage.
- Don't: Never omit data-vf-stage-chrome on the outer bottom-right floating control pill and drawer wrapper.
- Don't: Never open on a flat, static, or un-tilted card at t=0; the card must render at an active dramatic 3D tilt angle with visible rainbow diffraction sheen on the very first frame.
- Don't: Never use real credit card network logos (Visa, Mastercard, Amex), real bank names, recognizable hardware card silhouettes, calendar dates, or expiration years.
- Don't: No backend, no external API calls, no CDN fonts or scripts, no external image URLs, no source maps in dist/, and zero console errors on desktop 1440x900 or mobile 390x844.
- Don't: Never mention VibeFather inside the demo UI or generated code snippets, and never copy third-party shader or UI kit source code.
- Don't: Always respect prefers-reduced-motion and keep dist/ well under 20 MB.

## Motion
- Deterministic 8.0-second seamless figure-eight auto-orbit loop: tiltY = -18deg * cos(2*pi*t/8 + 0.45), tiltX = 12deg * sin(4*pi*t/8 + 0.65), starting at an active high-drama angled pose right at t=0 so rainbow diffraction and 3D bezel thickness are immediately visible.
- Spring-damped pointer tilt and touch drag parallax (stiffness 180, damping 20) blending seamlessly over the card when the pointer enters the stage, smoothly returning to deterministic auto-orbit on pointer leave or Auto mode.
- Real-time procedural diffraction phase coupling: card tilt angles directly drive rainbow grating frequency shift, diagonal specular glare sweep, guilloche shimmer intensity, and opposing ambient studio floor shadow offset.
- Extruded multi-layer 3D depth separation: card substrate at translateZ(0px), extruded machined rim stack across -1px to -10px, holographic prism medallion at translateZ(14px), and crisp engraved typography at translateZ(20px).
- Respects prefers-reduced-motion by pausing autonomous orbit by default while preserving manual scrub, pointer tilt, customization, and export.

## Imagery
100% procedural code-drawn visuals: live HTML5 Canvas 2D holographic diffraction grating, CNC micro-guilloche wave curves, anisotropic brushed-metal grain, geometric hexagonal security chip SVG, and offscreen high-DPI Canvas renderer for offline 2x PNG and 60fps WebM export. Zero external image URLs.

## Tone
Razor-sharp volt-fintech industrial precision—obsidian titanium surfaces, electric acid-volt accents, optical clarity, zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-holo-foil-parallax-card-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
