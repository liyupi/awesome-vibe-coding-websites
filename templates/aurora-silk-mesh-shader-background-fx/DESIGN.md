---
name: "Aurora Silk Mesh Shader Background FX"
rounded: "full"
colors:
  abyssal_navy: "#050916"
  electric_cobalt: "#2952FF"
  luminous_cyan: "#00E5FF"
  coral_prism: "#FF4D8D"
  pearl_mist: "#E8F8FF"
  ice_slate: "#B8CCE0"
typography:
  stage_overlay_display: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  eyebrow_code_snippets: { family: "JetBrains Mono", weights: [400, 500] }
  drawer_controls: { family: "Inter", weights: [400, 500, 600] }
spacing: "Zero-margin 100vw x 100vh full-bleed WebGL canvas with centered overlay container max-width 760px (24px horizontal padding on mobile). Bottom-right floating stage chrome pill pinned 16px from viewport edges."
radius: "Floating stage pill 9999px, overlay eyebrow hairline pill 9999px, Customize/Export/Code popovers 16px, palette swatches 10px."
---

# Aurora Silk Mesh Shader Background FX — Design System

## Overview
A pure full-viewport 100vw x 100vh real-time WebGL GLSL silk mesh gradient shader motion asset for [BRAND], featuring sculpted diagonal fluid folds, specular satin highlights, crisp film grain, interactive pointer turbulence, 5 curated studio palettes, deterministic 60fps seamless looping via window.__vfRenderAt(t), offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion snippets.

- Audience: Frontend developers, brand designers, SaaS founders, and video editors seeking a silky 60fps luminous mesh backdrop ready for live hero embeds or high-frame-rate video loops.
- Tone: Luminous-fintech optical elegance—sculpted liquid satin folds, jewel-like cobalt and cyan luminance, editorial restraint, zero generic muddy blur blobs.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Abyssal Navy** `#050916` — Deep shadow trough anchor of the default Luminous Cobalt shader
- **Electric Cobalt** `#2952FF` — Primary diagonal silk body midtone stop
- **Luminous Cyan** `#00E5FF` — High-energy satin ridge crest highlight
- **Coral Prism** `#FF4D8D` — Secondary warm chromatic inflection woven through upper silk folds
- **Pearl Mist** `#E8F8FF` — Crisp specular silk sheen peak and high-contrast display headline ink
- **Ice Slate** `#B8CCE0` — Supporting overlay subcaption and monospace telemetry tint

## Typography
- **Stage Overlay Display** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Eyebrow & Code Snippets** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.
- **Drawer Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Zero-margin 100vw x 100vh full-bleed WebGL canvas with centered overlay container max-width 760px (24px horizontal padding on mobile). Bottom-right floating stage chrome pill pinned 16px from viewport edges.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% real-time procedural WebGL GLSL fragment shader with fine procedural film grain dithering and an automatic high-DPI Canvas 2D multi-stop silk fallback. Zero external image or video files.

## Shapes
- Border radius: Floating stage pill 9999px, overlay eyebrow hairline pill 9999px, Customize/Export/Code popovers 16px, palette swatches 10px. (token: `full`)

## Components
- Full-Bleed WebGL Aurora Silk Stage (Fixed 100vw x 100vh viewport with overflow: hidden; WebGL canvas sized at devicePixelRatio up to 2x; centered pointer-events-none typographic veil spanning max-width 760px with fluid clamp(2.1rem, 5.4vw, 4.5rem) headline sizing so 1440x900 desktop and 390x844 mobile both frame symmetrically.)
- Five Curated Palettes & Offline Shader Export Pipeline (Palette uniform bank and offscreen compositor run entirely client-side with zero external assets and zero chrome bleed in exported frames.)
- Floating Studio Chrome Pill & Drawers (Fixed bottom-4 right-4 z-50 wrapper with data-vf-stage-chrome; single active popover anchored cleanly above the pill within viewport bounds on both desktop and 390px mobile.)

## Do's and Don'ts
- Don't: No permanent navigation bars, top headers, sidebars, feature cards, marketing sections, or footers outside the full-viewport shader stage.
- Don't: Never omit data-vf-stage-chrome on the outer bottom-right floating control pill and drawer wrapper.
- Don't: Never fake the effect with sluggish CSS blur divs alone; implement a real custom WebGL GLSL fragment shader with smooth diagonal satin ridges, specular lighting, and a clean Canvas 2D fallback.
- Don't: Never render a blank or washed-out low-contrast frame at t=0; sculpted luminous folds must span the viewport immediately on first frame.
- Don't: No backend, no external API requests, no CDN fonts or scripts, no external textures, no source maps in dist/, and zero console errors on 1440x900 desktop or 390x844 mobile.
- Don't: Never mention VibeFather inside the demo UI or generated code snippets, never include calendar years or real brand names, and never copy external shader code.
- Don't: Respect prefers-reduced-motion and keep dist/ well under 20 MB.

## Motion
- Seamless periodic 8.0-second loop math inside GLSL using circular phase coordinates (cos(angle), sin(angle)) mapped into 3-octave domain-warped diagonal silk ribbons so frame 0 and frame 480 match identically with vivid diagonal light folds already active at t=0.
- Finite-difference surface normal estimation inside the fragment shader drives crisp directional satin specular highlights along every fold crest, preventing flat blurry gradient aesthetics.
- Interactive pointer turbulence uniform (uPointer, uVelocity) applies smooth damped Gaussian swirl and wake displacement around the cursor or touch drag point with exponential decay.
- Smooth 420ms GPU uniform interpolation whenever switching among the 5 curated palettes so colors melt seamlessly into one another.
- Respects prefers-reduced-motion by slowing ambient drift to a calm paused hero frame while preserving manual scrubbing, palette switching, and export.

## Imagery
100% real-time procedural WebGL GLSL fragment shader with fine procedural film grain dithering and an automatic high-DPI Canvas 2D multi-stop silk fallback. Zero external image or video files.

## Tone
Luminous-fintech optical elegance—sculpted liquid satin folds, jewel-like cobalt and cyan luminance, editorial restraint, zero generic muddy blur blobs.

---
— Prompt by VibeFather · https://vibefather.ai/t/aurora-silk-mesh-shader-background-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
