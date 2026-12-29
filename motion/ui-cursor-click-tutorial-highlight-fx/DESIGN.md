---
name: "UI Cursor Click Tutorial Highlight FX"
rounded: "full"
colors:
  calm_alabaster_stage: "#F3F5F8"
  optical_glass_white: "#FFFFFF"
  electric_cobalt: "#2563EB"
  optical_cyan_halo: "#06B6D4"
  graphite_ink: "#111827"
  slate_steel: "#64748B"
  obsidian_studio: "#0D1117"
typography:
  callout_mock_display: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  workspace_ui_sans: { family: "Inter", weights: [400, 500, 600] }
  keycap_telemetry_mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Full-viewport 100vw x 100dvh studio canvas with zero page scroll; motion frame occupies 85%+ of viewport cleanly (16:9 widescreen default with optional 1:1 and 9:16 switches) with >= 24px desktop safe inset and >= 12px mobile inset so zero elements crop on 1440x900 or 390x844."
radius: "22px outer workspace canvas card, 14px interactive mock tiles, 12px tactile sculpted keycaps, 18px frosted shortcut HUD capsule, 9999px spotlight rings and floating studio pill, 16px collapsible drawer."
---

# UI Cursor Click Tutorial Highlight FX — Design System

## Overview
A pure studio-stage 60fps software tutorial cursor click ripple, magnified spotlight ring, and frosted glass keyboard shortcut HUD overlay studio with Calm Daylight Workspace, Obsidian Dark, and Transparent Alpha modes, Web Audio mechanical click/keystroke foley, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Product marketers, developer advocates, technical educators, and software makers producing tutorial videos and launch demos.
- Tone: Calm, optical, minimal, Swiss-clean software tutorial polish with crisp electric cobalt accents and tactile glass depth.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Calm Alabaster Stage** `#F3F5F8` — Default daylight studio backdrop with crisp optical neutrality
- **Optical Glass White** `#FFFFFF` — Workspace mock card surface and frosted keycap top face
- **Electric Cobalt** `#2563EB` — Primary accent for concentric click shockwaves, cursor spotlight ring, and active target focus
- **Optical Cyan Halo** `#06B6D4` — Secondary accent for velocity Bezier ribbon trail and specular glass shimmer
- **Graphite Ink** `#111827` — High-contrast cursor core fill, keycap legend text, and primary mock labels
- **Slate Steel** `#64748B` — Secondary workspace metadata, subtle crosshair coordinates, and inactive chrome labels
- **Obsidian Studio** `#0D1117` — Alternate dark mode stage background for dark-app tutorial recording

## Typography
- **Callout & Mock Display** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Workspace UI Sans** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Keycap & Telemetry Mono** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh studio canvas with zero page scroll; motion frame occupies 85%+ of viewport cleanly (16:9 widescreen default with optional 1:1 and 9:16 switches) with >= 24px desktop safe inset and >= 12px mobile inset so zero elements crop on 1440x900 or 390x844.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn high-DPI HTML5 Canvas optical studio graphic: crisp vector cursor silhouette with subtle drop shadow, translucent glass keycaps with top specular highlight lines, smooth anti-aliased Bezier trail ribbons, and minimalist clean workspace mock controls. Zero external images.

## Shapes
- Border radius: 22px outer workspace canvas card, 14px interactive mock tiles, 12px tactile sculpted keycaps, 18px frosted shortcut HUD capsule, 9999px spotlight rings and floating studio pill, 16px collapsible drawer. (token: `full`)

## Components
- Full-Viewport Deterministic Cursor & Keycap Canvas Stage (Fixed full-viewport centered flex stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`). Canvas dynamically sizes to 16:9 (default), 1:1, or 9:16 within viewport bounds at full devicePixelRatio so nothing ever clips or causes horizontal scroll at 1440x900 or 390x844.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390px mobile with clean glass border and zero clipping.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image assets.
- Don't: Do not reference or display real operating system brand names, real software logos, or recognizable commercial laptop/window hardware frames.
- Don't: Do not display any calendar dates, years, or dated timestamps anywhere in the UI or mock workspace.
- Don't: Do not surround the studio stage with permanent sidebars, marketing headers, documentation walls, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, cropped canvas edges, or clipped controls on 390x844 mobile or 1440x900 desktop.
- Don't: Do not auto-play Web Audio before a user gesture; keep sound muted by default with an obvious mute/unmute toggle.

## Motion
- Deterministic 60fps renderAt(t) timeline over a 9.0s seamless 3-beat choreography loop (paused on an active Beat 1 click ripple + depressed keycap frame at t = 1.45s when prefers-reduced-motion is active).
- Elastic precision cursor glides along cubic Bezier splines between 3 interactive targets, banking smoothly up to +/-12 deg with velocity and trailing a tapering cobalt-to-cyan Bezier motion ribbon.
- On each beat impact, cursor squishes elastically (scale 1.0 -> 0.82 -> 1.04 -> 1.0 over 260ms) while emitting 3 staggered concentric electric cobalt shockwave rings and a soft circular optical spotlight halo.
- Frosted glass keycap HUD renders sculpted 3D bevel keycaps parsed from [SHORTCUT_1..3] that physically depress 3px downward with an electric cobalt underglow synced to each beat.
- Interactive stage click spawns an extra transient ripple burst at the pointer coordinates without disrupting timeline determinism.

## Imagery
100% code-drawn high-DPI HTML5 Canvas optical studio graphic: crisp vector cursor silhouette with subtle drop shadow, translucent glass keycaps with top specular highlight lines, smooth anti-aliased Bezier trail ribbons, and minimalist clean workspace mock controls. Zero external images.

## Tone
Calm, optical, minimal, Swiss-clean software tutorial polish with crisp electric cobalt accents and tactile glass depth.

---
— Prompt by VibeFather · https://vibefather.ai/t/ui-cursor-click-tutorial-highlight-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
