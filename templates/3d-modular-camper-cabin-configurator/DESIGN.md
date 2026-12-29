---
name: "3D Modular Camper Cabin Configurator"
rounded: "full"
colors:
  warm_limestone_paper: "#F3EFE7"
  sanded_birch_surface: "#EAE3D5"
  charred_cedar_ink: "#161816"
  lichen_slate: "#595D56"
  alpine_pine_green: "#1F4A3B"
  kiln_copper_oxide: "#C45A28"
  drafting_hairline_rule: "#D5CDC0"
  alpine_dusk_slate: "#192028"
typography:
  architectural_display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_interface_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  cad_telemetry_dimensions_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max-width 1380px centered architectural container with 24px mobile / 40px desktop outer gutters, crisp 1px drafting-rule dividers between major bands, and 72px–96px vertical rhythm between editorial sections while keeping the hero 3D configurator visible immediately above the fold at 1440x900."
radius: "Industrial architectural crispness: 2px to 4px corner radius on structural panels, blueprint frames, and configuration cards; 9999px pill radius reserved strictly for compact 3D stage camera presets and status indicators."
---

# 3D Modular Camper Cabin Configurator — Design System

## Overview
Build a high-conversion 3D architectural modular micro-cabin and off-grid backyard studio configurator storefront for [BRAND]. The centerpiece is an interactive Three.js 3D cabin perched on a stylized alpine clearing platform where buyers switch footprint size (Studio 24, Loft 38, Sauna Wing 52), exterior cladding (Charred Cedar, Brushed Aluminum, Natural Larch), panoramic glazing, rooftop solar array, interior timber lining, and Daylight vs. Dusk Warm Interior lighting—live-updating CAD floor-area telemetry, a synchronized 2D architectural blueprint, an itemized price calculator, and a slide-over build reservation drawer.

- Audience: Design-conscious homeowners, remote founders, hospitality landowners, and off-grid retreat buyers looking for turnkey architectural backyard studios and alpine micro-cabins.
- Tone: Architectural, calm, tactile, and engineering-led: Nordic studio restraint paired with concrete structural specifications and transparent pricing.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Limestone Paper** `#F3EFE7` — Primary page background and architectural drafting sheet surface
- **Sanded Birch Surface** `#EAE3D5` — Secondary specification cards, CAD blueprint panels, and form containers
- **Charred Cedar Ink** `#161816` — Primary typography, hairline drafting rules, and high-contrast stage controls
- **Lichen Slate** `#595D56` — Secondary body copy, unit captions, and CAD dimension labels
- **Alpine Pine Green** `#1F4A3B` — Primary signature brand accent for active selections, telemetry chips, blueprint highlights, and structural callouts
- **Kiln Copper Oxide** `#C45A28` — High-contrast industrial action CTA, solar energy live indicator, and warm dusk glow accent
- **Drafting Hairline Rule** `#D5CDC0` — 1px architectural grid borders, table separators, and CAD crosshair strokes
- **Alpine Dusk Slate** `#192028` — Dark architectural contrast surface for Dusk lighting stage backdrop and off-grid engineering strip

## Typography
- **Architectural Display Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body Copy & Interface Labels** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **CAD Telemetry, Dimensions & Pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max-width 1380px centered architectural container with 24px mobile / 40px desktop outer gutters, crisp 1px drafting-rule dividers between major bands, and 72px–96px vertical rhythm between editorial sections while keeping the hero 3D configurator visible immediately above the fold at 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn visual craft with zero external bitmaps: real-time Three.js architectural cabin with procedurally generated CanvasTexture PBR wood grain and standing-seam metal bump maps, stylized alpine clearing platform with conifer silhouettes, precision 2D SVG architectural floorplan and structural wall cross-section diagrams, and Lucide icons.

## Shapes
- Border radius: Industrial architectural crispness: 2px to 4px corner radius on structural panels, blueprint frames, and configuration cards; 9999px pill radius reserved strictly for compact 3D stage camera presets and status indicators. (token: `full`)

## Components
- Architectural Top Navigation Bar (Sticky 68px top bar on #F3EFE7/95 with backdrop blur and 1px bottom hairline border (#D5CDC0); flex space-between inside max-w-[1380px] container.)
- Hero Interactive 3D Cabin Configurator Workspace (12-column asymmetric split directly below header (7 columns 3D WebGL stage at min-h-[620px] desktop / 390px mobile + 5 columns structured configurator panel separated by 1px #D5CDC0 drafting borders) inside max-w-[1380px] framed architectural sheet; stacks vertically cleanly on <1024px with zero horizontal overflow.)
- Synchronized 2D CAD Floorplan & Wall Assembly Blueprint (Two-column 7/5 drafting split framed by 1px #D5CDC0 border rules, collapsing cleanly into stacked single column on mobile.)
- Material Materiality & Off-Grid Engineering Band (Full-bleed dark contrast band with max-w-[1380px] inner container; 3-column material grid above a 4-column hairline-ruled engineering metric grid; stacks to 1 column on 390px mobile.)
- Four-Stage Fabrication & Crane Placement Process (4-column numbered hairline-bordered process grid on #F3EFE7 with Alpine Pine Green step numerals and JetBrains Mono duration badges.)
- Field Owner Reports & Technical FAQ (3-column hairline-framed owner report cards above a 5/7 split FAQ section; single column on mobile.)

## Do's and Don'ts
- Don't: Do not load any external CDN fonts, scripts, HDRIs, stock photos, or external 3D models; everything must run 100% locally with zero network requests.
- Don't: Do not display any calendar years, copyright years, launch dates, or dated blog posts anywhere on the frontend UI.
- Don't: Do not include any real-world prefab cabin, tiny-home, camper, or automotive brand names or trademarked silhouettes; use only fictional [BRAND] and [PRODUCT_LINE].
- Don't: Do not leave any section invisible behind scroll-triggered opacity:0 or clip-path traps; all content must be visible by default and respect prefers-reduced-motion.
- Don't: Do not ship source maps or include backend API calls; build static files to dist/ using Vite base: './' with zero console errors at 1440x900 desktop and 390x844 mobile.
- Don't: Do not allow horizontal overflow at 390px mobile or 1440px desktop; ensure every telemetry grid, swatch row, SVG blueprint, and drawer adapts cleanly.
- Don't: Do not mention VibeFather anywhere in site copy except the optional [CREDIT] footer variable, and never mention any competitor names.

## Motion
- Smooth Three.js camera preset interpolation (650ms cubic ease-out) and gentle continuous turntable drift when idle, immediately yielding to user pointer drag.
- Seamless Daylight-to-Dusk lighting crossfade (550ms) interpolating sky tone, directional sun elevation, shadow warmth, and interior architectural amber point lights.
- Crisp numeric rolling transitions (220ms) on itemized USD price totals and CAD floor-area telemetry counters using tabular-nums.
- Subtle 180ms border and indicator detent transitions on material swatch buttons, footprint tabs, and blueprint zone callouts; full instant-state fallback under prefers-reduced-motion.

## Imagery
100% code-drawn visual craft with zero external bitmaps: real-time Three.js architectural cabin with procedurally generated CanvasTexture PBR wood grain and standing-seam metal bump maps, stylized alpine clearing platform with conifer silhouettes, precision 2D SVG architectural floorplan and structural wall cross-section diagrams, and Lucide icons.

## Tone
Architectural, calm, tactile, and engineering-led: Nordic studio restraint paired with concrete structural specifications and transparent pricing.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-camper-cabin-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
