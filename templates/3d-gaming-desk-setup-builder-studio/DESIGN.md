---
name: "3D Gaming Desk Setup Builder Studio"
rounded: "none"
colors:
  void_obsidian: "#07090D"
  gunmetal_chassis: "#111620"
  machined_slate: "#222B3B"
  titanium_mist: "#E6ECF5"
  steel_muted: "#8C9AB0"
  tactical_cyan: "#00E5FF"
  signal_ember: "#FF5E3A"
  walnut_warmth: "#A46D45"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_configuration_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  skus_dimensions_live_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max container width 1380px with 24px desktop / 16px mobile horizontal padding. Compact 64px sticky dark frosted header above a hero configurator designed to fit cleanly inside a 1440x900 desktop viewport; subsequent bands spaced at 84px desktop / 56px mobile with crisp 1px #222B3B architectural dividers."
radius: "Sharp machined-hardware geometry: 14px on primary 3D viewport and major workbench panels, 10px on nested control cards and cart rows, 8px on tactical swatches and CTA buttons, and 9999px pills solely for compact HUD status indicators and camera angles."
---

# 3D Gaming Desk Setup Builder Studio — Design System

## Overview
Build an interactive Three.js 3D minimalist creator and gaming desk setup configurator storefront for [BRAND], showcasing the modular [STUDIO_SERIES] motorized standing desk, [CHAIR_SERIES] ergonomic task chair, acoustic slatted wall system, and [LIGHT_SYSTEM] ambient bias RGB backlighting. Visitors customize tabletop material and width, animate real-time sit-to-stand desk height, switch monitor layouts, tune bias RGB wall-wash presets, pick desk mat and chair colorways, compute ergonomic heights, and review a live itemized gear cart with instant bundle pricing.

- Audience: PC gamers, software engineers, video editors, streamers, and industrial desk-hardware brands looking for a high-conversion 3D product configurator.
- Tone: Tactical, hardware-obsessed, crisp, and engineered—like an industrial CAD studio fused with a flagship peripheral launch.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Obsidian** `#07090D` — Primary dark studio page canvas and deep 3D stage background
- **Gunmetal Chassis** `#111620` — Elevated configurator console, hardware spec cards, and itemized cart surface
- **Machined Slate** `#222B3B` — Crisp 1px tactical micro-bevels, divider rules, and inactive pill borders
- **Titanium Mist** `#E6ECF5` — High-contrast primary display typography and active telemetry readouts
- **Steel Muted** `#8C9AB0` — Secondary engineering specs, SKUs, and supporting descriptions
- **Tactical Cyan** `#00E5FF` — Signature hero HUD accent for active selections, telemetry rails, and default RGB wall glow
- **Signal Ember** `#FF5E3A` — Secondary kinetic hero accent for bundle discount badges, live lighting highlights, and primary checkout CTAs
- **Walnut Warmth** `#A46D45` — Natural architectural wood accent echoing solid walnut surfaces and warm acoustic slats

## Typography
- **Display & Section Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body & Configuration Controls** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **SKUs, Dimensions & Live Pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max container width 1380px with 24px desktop / 16px mobile horizontal padding. Compact 64px sticky dark frosted header above a hero configurator designed to fit cleanly inside a 1440x900 desktop viewport; subsequent bands spaced at 84px desktop / 56px mobile with crisp 1px #222B3B architectural dividers.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn visuals: a moody sunlit-accented dark Three.js architectural desk studio with procedural CanvasTextures (solid walnut wood grain, woven matte carbon fiber, smoked ash, clean original vector telemetry/code monitor screens, felt desk mat weave), custom SVG ergonomic posture blueprints, and bespoke technical SVG cutaway hardware diagrams. Zero external photos or textures.

## Shapes
- Border radius: Sharp machined-hardware geometry: 14px on primary 3D viewport and major workbench panels, 10px on nested control cards and cart rows, 8px on tactical swatches and CTA buttons, and 9999px pills solely for compact HUD status indicators and camera angles. (token: `none`)

## Components
- Sticky Tactical Studio Header (Sticky 64px dark frosted bar (rgba(7,9,13,0.86) + backdrop-blur-md) bordered by a 1px #222B3B bottom line.)
- Hero 3D Desk Setup Configurator Stage (12-column responsive studio grid (7 cols 3D stage min-h-[580px] + 5 cols scrollable/compact control console on lg/xl; cleanly stacked on mobile with 380px 3D viewport height, clear touch-safe margins, and >= 40px tap targets).)
- Interactive Ergonomic Posture & Clearance Lab (12-column grid (5 cols inputs & readouts + 7 cols live technical SVG elevation blueprint) inside a Gunmetal Chassis card framed by 1px #222B3B rules.)
- Modular Hardware Engineering Bento (2x2 balanced desktop bento grid (1-column stack on mobile) with 1px #222B3B borders and subtle top Tactical Cyan/Ember micro-accent bars.)
- Live Itemized Gear Manifest, Checkout Modal & Studio FAQ (12-column split (7 cols manifest + 5 cols accordion FAQ; clean 1-column stack on mobile with wrapped row specs and zero horizontal table overflow).)
- Grounded Tactical Studio Footer (Full-width footer separated by a 1px #222B3B rule above a 4-column desktop / 1-column mobile grid.)

## Do's and Don'ts
- Don't: No backend code, API routes, external network requests, remote fonts, or CDN links; bundle every asset, font, icon, and procedural texture locally.
- Don't: Never mention real furniture, gaming, monitor, or lighting brand names (no Herman Miller, Secretlab, Govee, Nanoleaf, Steelcase, LG, Samsung, Elgato, Logitech, Razer, Corsair, Uplift, IKEA, etc.) and never copy recognizable commercial chair silhouettes.
- Don't: Never show calendar dates, copyright years, or specific years (such as 2024, 2025, 2026) anywhere in the interface, build manifests, or footer.
- Don't: Do not emit production source maps (build.sourcemap: false); configure Vite base: './' and keep dist/ well under 20 MB.
- Don't: Never allow horizontal overflow at 1440x900 desktop or 390x844 mobile; keep gear manifest rows responsive without clipped horizontal tables and keep mobile scrolling smooth past the 3D canvas.
- Don't: Never hide sections with opacity: 0 or clip-path gated on IntersectionObserver; all content must be visible by default and respect prefers-reduced-motion.
- Don't: Never mention VibeFather or any competitor anywhere in the site except the optional [CREDIT] footer link.
- Don't: Keep all editable copy, SKUs, prices, presets, and FAQs in src/content.ts and document all open-source dependencies in ASSETS.md.

## Motion
- Smooth damped Three.js camera glide when selecting view angles (Hero 3/4, Top-Down, RGB Wall, Standing View, Reset) plus fluid pointer-drag orbit with clamped floor-safe polar bounds.
- Continuous physical elevation interpolation on the 3D motorized desk legs, tabletop, monitors, and accessories when sliding sit-to-stand height between 72 cm and 122 cm, while the 3D task chair smoothly glides slightly back in standing posture.
- Live emissive LED lightbar and dynamic Three.js colored point-light transition across the vertical acoustic wall slats whenever the visitor switches [LIGHT_SYSTEM] RGB presets or adjusts ambient brightness.
- Crisp 180ms swatch selection detents and tabular-nums pricing transitions, strictly honoring prefers-reduced-motion to disable breathing light cycles and idle drift.

## Imagery
100% procedural code-drawn visuals: a moody sunlit-accented dark Three.js architectural desk studio with procedural CanvasTextures (solid walnut wood grain, woven matte carbon fiber, smoked ash, clean original vector telemetry/code monitor screens, felt desk mat weave), custom SVG ergonomic posture blueprints, and bespoke technical SVG cutaway hardware diagrams. Zero external photos or textures.

## Tone
Tactical, hardware-obsessed, crisp, and engineered—like an industrial CAD studio fused with a flagship peripheral launch.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-gaming-desk-setup-builder-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
