---
name: "Velocity Skew Gallery Reel FX"
rounded: "none"
colors:
  warm_alabaster: "#F5F2EC"
  runway_noir: "#0E0E10"
  vermilion_silk: "#C93B2B"
  champagne_stone: "#D9D2C5"
  graphite_mist: "#5E5B55"
  deep_espresso: "#1B1715"
typography:
  editorial_serif_masthead_and_plate_titles: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  series_subtitle_and_drawer_ui: { family: "Space Grotesk", weights: [400, 500, 600] }
  look_index_stamps_timecode_and_code_tabs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh studio viewport (overflow: hidden) with generous vertical editorial breathing room around the centered horizontal lookbook strip (plates ~48% viewport height with 36px rhythm gaps on desktop, 22px on mobile); bottom-right corner pill inset 16px."
radius: "0px razor-sharp photographic print corners on all lookbook plates; 9999px sleek pill shell for bottom-right chrome; 14px refined frosted panel for Customize and Code drawers."
---

# Velocity Skew Gallery Reel FX — Design System

## Overview
A pure full-viewport 100vw x 100vh runway lookbook studio canvas presenting an inertia-driven horizontal editorial gallery strip of six 100% procedural high-fashion art plates that dynamically skew with drag/scroll velocity, glide with inner-plate parallax, and rebound via spring physics into sharp center spotlight focus, paired with a deterministic 60fps timeline, offline WebM/PNG export, and copyable Web/HyperFrames/Remotion code inside a compact corner pill.

- Audience: Creative directors, fashion and luxury web studios, editorial designers, and video editors seeking a tactile velocity-skew lookbook reel usable both on interactive websites and in campaign motion exports.
- Tone: Refined Paris/Milan runway editorial poise—tactile paper warmth, razor-sharp serif typography, disciplined architectural geometry, and zero cheesy clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster** `#F5F2EC` — Pure gallery-paper studio canvas background
- **Runway Noir** `#0E0E10` — High-contrast serif display ink, crisp plate borders, and dark editorial panels
- **Vermilion Silk** `#C93B2B` — Signature runway accent stripe, active spotlight indicator dot, and editorial focal plate tone
- **Champagne Stone** `#D9D2C5` — Hairline architectural guide rules and quiet plate framing borders
- **Graphite Mist** `#5E5B55` — Refined plate metadata, fabric index codes, and subtle hairline labels
- **Deep Espresso** `#1B1715` — Rich velvet dark tonal depth inside dramatic chiaroscuro lookbook plates

## Typography
- **Editorial serif masthead and plate titles** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Series subtitle and drawer UI** — Space Grotesk (OFL), weights 400/500/600. Self-host the font files.
- **Look index stamps, timecode, and code tabs** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh studio viewport (overflow: hidden) with generous vertical editorial breathing room around the centered horizontal lookbook strip (plates ~48% viewport height with 36px rhythm gaps on desktop, 22px on mobile); bottom-right corner pill inset 16px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Six 100% procedural high-fashion editorial graphic art plates rendered cleanly onto Canvas 2D with zero external photography: LOOK 01 MONOLITH COAT (sculpted obsidian-alabaster light shaft & sweeping draped curves), LOOK 02 VERMILION DRAPE (rich vermilion silk ribbons & diagonal chiaroscuro beam), LOOK 03 CHROME SILHOUETTE (brushed silver architectural plinth & precision grid marks), LOOK 04 NOIR ARCHITECT (deep espresso ground with ivory intersecting runway arches), LOOK 05 IVORY PLEAT (limestone tonal waves split by a crisp vermilion ribbon), and LOOK 06 VELVET HORIZON (midnight charcoal depth with champagne optical eclipse). Subtle procedural fine grain gives museum print authenticity.

## Shapes
- Border radius: 0px razor-sharp photographic print corners on all lookbook plates; 9999px sleek pill shell for bottom-right chrome; 14px refined frosted panel for Customize and Code drawers. (token: `none`)

## Components
- Pure Full-Viewport Editorial Lookbook Stage (Fixed 100vw x 100dvh root stage (overflow: hidden) hosting a DPR-aware responsive Canvas 2D renderer. On 1440x900 desktop, plates render ~310x420px centered vertically with generous alabaster studio whitespace; on 390x844 mobile, the active plate fills ~68% viewport width flanked cleanly by peeking neighbor plates with zero clipping.)
- Floating Bottom-Right Stage Chrome Pill (Single compact pill (height 42px) pinned fixed bottom-4 right-4 z-50; automatically tightens spacing on 390px mobile screens so there is zero overflow.)
- Customize Drawer & Offline Media Exporter (Refined 320px floating editorial card (calc(100vw - 32px) mobile) anchored bottom-16 right-4 with 1px hairline border and high-contrast controls.)
- Web / HyperFrames / Remotion Code Drawer (Clean modal/sheet (max-width 640px, max-height 76dvh) with tab pills, JetBrains Mono code block, and Esc key dismissal.)

## Do's and Don'ts
- Don't: Do NOT add permanent site headers, shopping bag icons, editorial paragraphs, or footers around the pure 100vw x 100vh gallery stage.
- Don't: Do NOT start on a static un-skewed or blank frame at t=0: the editorial strip must already display vivid procedural art plates in active velocity skew right at frame zero.
- Don't: Do NOT omit data-vf-stage-chrome on the bottom-right control pill wrapper and any expanded Customize/Export/Code drawer.
- Don't: Do NOT use real fashion houses, luxury brands, magazines, competitor names, external stock photos, or calendar dates/season years anywhere in plate stamps or copy.
- Don't: Do NOT load external fonts, scripts, or images from CDNs—and never put CDN URLs (fonts.googleapis.com, fonts.gstatic.com, unpkg.com, jsdelivr.net, cdnjs.cloudflare.com) inside copyable code snippets.
- Don't: Do NOT output source maps (sourcemap: false), copy src/ into dist/, or throw console errors at 1440x900 or 390x844.

## Motion
- Immediate active t=0 state: the infinite horizontal strip is already gliding at expressive velocity right at t=0, displaying 4-5 overlapping editorial plates across 1440px (2-3 on mobile) tilted at an unmistakable ~-7deg dynamic shear with inner artwork parallax and Look 01 approaching center spotlight.
- Deterministic 6.0s seamless loop via window.__vfRenderAt(t): smooth non-linear ease waves glide the continuous strip through 3 dramatic whip-accelerations (skew peaking cleanly to -12deg) alternating with spring-damped spotlight holds where the center plate scales up 1.05x, skew snaps back to 0deg with subtle overshoot rebound, and a hairline Vermilion Silk (#C93B2B) focus marker illuminates.
- Live interactive inertia physics: pointer drag-and-throw imparts smooth momentum with viscous damping (friction 0.94), mouse wheel scrolls horizontally with immediate velocity skew response, and clicking any flanking plate smoothly springs it into exact viewport center.
- Prefers-reduced-motion holds a poised centered 3-plate spotlight composition with zero continuous drift while keeping click-to-focus, customization, and export responsive.

## Imagery
Six 100% procedural high-fashion editorial graphic art plates rendered cleanly onto Canvas 2D with zero external photography: LOOK 01 MONOLITH COAT (sculpted obsidian-alabaster light shaft & sweeping draped curves), LOOK 02 VERMILION DRAPE (rich vermilion silk ribbons & diagonal chiaroscuro beam), LOOK 03 CHROME SILHOUETTE (brushed silver architectural plinth & precision grid marks), LOOK 04 NOIR ARCHITECT (deep espresso ground with ivory intersecting runway arches), LOOK 05 IVORY PLEAT (limestone tonal waves split by a crisp vermilion ribbon), and LOOK 06 VELVET HORIZON (midnight charcoal depth with champagne optical eclipse). Subtle procedural fine grain gives museum print authenticity.

## Tone
Refined Paris/Milan runway editorial poise—tactile paper warmth, razor-sharp serif typography, disciplined architectural geometry, and zero cheesy clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/velocity-skew-gallery-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
