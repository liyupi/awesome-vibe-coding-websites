---
name: "Whip Pan Speed Ramp Transition FX"
rounded: "none"
colors:
  runway_obsidian: "#0A0A0D"
  alabaster_bone: "#F4F0E8"
  vermilion_slash: "#E63928"
  gilded_champagne: "#D9B978"
  chromatic_cyan: "#38BDF8"
  chrome_glass: "#14141A"
typography:
  editorial_display: { family: "Cormorant Garamond", weights: [600, 700] }
  kinetic_sans: { family: "Space Grotesk", weights: [500, 700] }
  technical_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100vh stage with zero outer margins; editorial frame interior uses proportional safe margins (8% horizontal, 10% vertical on desktop; 6% horizontal, 12% vertical on 390x844 mobile); floating corner chrome sits strictly at 16px inset from bottom and right edges."
radius: "0px razor-sharp architectural framing lines inside the runway lookbook artwork; 9999px pill radius on the collapsed bottom-right chrome bar; 16px rounded corners on the collapsible customize/export/code popover panel."
---

# Whip Pan Speed Ramp Transition FX — Design System

## Overview
A pure full-viewport 60fps studio stage and browser export tool for [BRAND] that demonstrates and exports cinema-grade directional whip-pan speed ramp transitions between three bold editorial lookbook scenes, complete with realistic directional motion blur smear, custom speed-ramp curves, procedural Web Audio whoosh synthesis, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Motion designers, video editors, creative directors, and founders producing product launch films, lookbook reels, and short-form social cuts.
- Tone: High-fashion runway editorial—razor-sharp contrast, architectural precision, kinetic authority, and tactile optical craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Runway Obsidian** `#0A0A0D` — Primary dark studio canvas, Scene 2 backdrop, and crisp high-contrast editorial ink on light scenes.
- **Alabaster Bone** `#F4F0E8` — Scene 1 luminous editorial gallery ground and high-contrast light display typography on dark scenes.
- **Vermilion Slash** `#E63928` — Scene 3 bold couture backdrop, kinetic framing hairlines, active timeline scrub accent, and optical edge flash.
- **Gilded Champagne** `#D9B978` — Scene 2 architectural rim-light beam, sculptural specular highlight, and refined lookbook metadata index.
- **Chromatic Cyan** `#38BDF8` — Subtle optical chromatic-aberration trailing fringe visible exclusively at peak whip-pan shutter velocity.
- **Chrome Glass** `#14141A` — Translucent backdrop for the floating bottom-right [data-vf-stage-chrome] control pill and collapsible drawer.

## Typography
- **Editorial Display** — Cormorant Garamond (OFL), weights 600/700. Self-host the font files.
- **Kinetic Sans** — Space Grotesk (OFL), weights 500/700. Self-host the font files.
- **Technical Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh stage with zero outer margins; editorial frame interior uses proportional safe margins (8% horizontal, 10% vertical on desktop; 6% horizontal, 12% vertical on 390x844 mobile); floating corner chrome sits strictly at 16px inset from bottom and right edges.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D architectural lookbook compositions rendered at crisp high-DPI (up to 2x devicePixelRatio): sculpted light-and-shadow geometric couture silhouettes, brushed studio paper grain, precision viewfinder corner hairlines, editorial index numbering (LOOK 01 / 02 / 03), and dynamic optical streaks with zero external image URLs.

## Shapes
- Border radius: 0px razor-sharp architectural framing lines inside the runway lookbook artwork; 9999px pill radius on the collapsed bottom-right chrome bar; 16px rounded corners on the collapsible customize/export/code popover panel. (token: `none`)

## Components
- Pure Full-Viewport Motion Stage (Fixed 100vw x 100vh viewport container (`overflow-hidden select-none`) housing a single responsive high-DPI `<canvas>` element sized dynamically via ResizeObserver. Typography scales proportionally to the active stage frame (`Math.min(frameW * 0.11, frameH * 0.16)`) with smart two-line wrapping and generous margins so every headline, sub-label, and geometric sculpture remains bold, legible, and overlap-free at both 1440x900 desktop and 390x844 mobile.)
- Procedural Web Audio Directional Whoosh Engine (Invisible audio engine bound to the timeline state, controlled by a single compact Volume icon button inside the bottom-right chrome pill with clear muted/active visual feedback.)
- Floating Bottom-Right Stage Chrome & Live Customize Drawer (Fixed bottom-4 right-4 z-50 wrapper bearing `data-vf-stage-chrome`. Compact single-row pill (`max-w-[calc(100vw-32px)]`) on both desktop and 390px mobile, with collapsible popover drawer (`w-[340px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto`) anchored cleanly above the pill so it never clips off-screen on 390x844 mobile.)
- Offline 60fps WebM / 2x PNG Export & Multi-Target Code Panel (Clean tabbed popover body with monospace syntax-highlighted `<pre>` scroll box, one-click Copy button, and crisp progress feedback bar during offline WebM capture.)

## Do's and Don'ts
- Don't: Do not add permanent headers, sidebars, marketing hero copy, or footers around the 100vw x 100vh motion stage.
- Don't: Do not omit the data-vf-stage-chrome attribute on the bottom-right floating control pill and its collapsible drawers.
- Don't: Do not render a blank, black, or faded-out canvas at t=0; window.__vfRenderAt(0) and first paint must display the bold Scene 1 editorial composition immediately.
- Don't: Do not allow headlines, sub-labels, or geometric shapes to overlap or overflow horizontally on 390x844 mobile viewports.
- Don't: Do not auto-play Web Audio before a user click/gesture; keep sound muted by default with an explicit mute toggle.
- Don't: Do not load external fonts, CDNs, images, stock videos, or audio files; everything must be local and self-hosted.
- Don't: Do not include real fashion house names, competitor product names, watermarks, or calendar years/dates anywhere in the scenes or code tabs.
- Don't: Do not emit source maps in production (sourcemap: false), always use base: './' in vite.config.ts, and guarantee zero console errors at 1440x900 and 390x844.

## Motion
- Deterministic 4.8s seamless 3-scene loop (1.6s per lookbook scene) controlled purely by renderAt(t) via window.__vfRenderAt(t).
- Asymmetric cinema speed-ramp easing curve (cubic-bezier / custom exponential bell velocity profile) driving a 0.46s whip-pan transition at t=0.68s, t=2.28s, and t=3.88s.
- Multi-pass 20-tap directional motion blur smear rendered along the active whip axis (Left, Right, Up, Down, or Alternating Cross-Axis) proportional to instantaneous derivative velocity v(t), paired with subtle 1.0 -> 1.065 -> 1.0 dynamic shutter zoom punch and red/cyan RGB chromatic edge split.
- Opening frame at t=0.0s displays Scene 1 at crisp 96% settle with a subtle trailing kinetic ghost echo on the sculptural runway arch so static thumbnails immediately convey high-speed motion craft.
- Respects prefers-reduced-motion by stepping cleanly across scenes with gentle cross-dissolve and zero intense directional strobe while keeping full scrubbing and export intact.

## Imagery
100% procedural Canvas 2D architectural lookbook compositions rendered at crisp high-DPI (up to 2x devicePixelRatio): sculpted light-and-shadow geometric couture silhouettes, brushed studio paper grain, precision viewfinder corner hairlines, editorial index numbering (LOOK 01 / 02 / 03), and dynamic optical streaks with zero external image URLs.

## Tone
High-fashion runway editorial—razor-sharp contrast, architectural precision, kinetic authority, and tactile optical craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/whip-pan-speed-ramp-transition-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
