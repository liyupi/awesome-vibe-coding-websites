---
name: "3D Tilt Holographic Cards Kit"
rounded: "full"
colors:
  obsidian_gallery: "#07090F"
  velvet_slate: "#101521"
  chalk_light: "#F8FAFC"
  champagne_gold: "#F2C45A"
  holo_cyan: "#38BDF8"
  prism_violet: "#A855F7"
typography:
  display: { family: "Space Grotesk", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "32px generous gallery spacing so 3D perspective edges never clip adjacent cards."
radius: "20px collector card corners, 14px control surfaces."
---

# 3D Tilt Holographic Cards Kit — Design System

## Overview
Build a museum-grade **10-Card 3D Tilt & Holographic Foil Component Workbench** for '[STUDIO_NAME]' personalized live with holder '[HOLDER_NAME]' and edition '[MEMBER_NO]'. Deep obsidian gallery stage (`#07090F`) paired with an optional Warm Gallery Light toggle. Top control bar lets users adjust live **Max Tilt Angle (5°–28°)**, **Foil Dispersion Intensity**, **Specular Glare Softness**, **Auto-Float Ambient Sway**, **Holder Name**, and toggle subtle Web Audio metallic micro-clicks. Displays **10 radically distinct, tactile 3D cards** with real multi-layer `translateZ` depth, pointer-angle-driven prismatic rainbow foil, anisotropic brushed metal sheen, embossed deboss typography, and click-to-flip back faces: (1) Obsidian & Gold Founder Pass (`[MEMBER_NO]`); (2) Iridescent Prism Collector Ticket; (3) Brushed Titanium Vertical Debit Card; (4) Limited Edition Vinyl Record Sleeve (disc slides out on hover!); (5) Swiss Architectural Museum Member Badge; (6) Holographic Botanical Postage Stamp; (7) Translucent Frosted Acrylic Studio ID; (8) Midnight Sapphire Boarding Pass; (9) Copper-Foil Letterpress Event Invite; (10) Kinetic Cyber-Mesh Developer Keycard. Clicking `Inspect & Code` isolates any card in a centered 3D studio lightbox with flip toggle, live physics sliders, and 1-click Copy React/CSS TSX & AI Prompt.

- Audience: Design engineers, SaaS teams building membership/referral cards, and creative developers.
- Tone: Tactile luxury object photography translated into real-time CSS 3D optical shaders.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Gallery** `#07090F` — Dark gallery stage making foil highlights glow
- **Velvet Slate** `#101521` — Control bar and lightbox panel surface
- **Chalk Light** `#F8FAFC` — High-contrast typography and light gallery mode
- **Champagne Gold** `#F2C45A` — Metallic foil accent on founder cards
- **Holo Cyan** `#38BDF8` — Primary iridescent diffraction spectrum band
- **Prism Violet** `#A855F7` — Secondary holographic rainbow reflection band

## Typography
- **Display** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 32px generous gallery spacing so 3D perspective edges never clip adjacent cards.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% layered CSS conic/linear foil shaders, procedural SVG geometric emblems, and crisp metallic micro-textures; zero external images.

## Shapes
- Border radius: 20px collector card corners, 14px control surfaces. (token: `full`)

## Components
- Optics & Physics Control Bar (Sticky obsidian control header)
- 10-Card 3D Perspective Gallery (3-column spacious 3D perspective grid)
- Isolated 3D Card Lightbox & Code Exporter (Centered lightbox modal)

## Do's and Don'ts
- Don't: Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Don't: Never use real company, OS, or commercial hardware brand names or calendar years.
- Don't: Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- Don't: No real credit card network logos (Visa/Mastercard/Amex) or real bank/brand marks; use invented geometric emblems.

## Motion
- Spring-interpolated rotateX/rotateY 3D tilt following cursor position
- 600ms 3D Y-axis card flip revealing embossed back details

## Imagery
100% layered CSS conic/linear foil shaders, procedural SVG geometric emblems, and crisp metallic micro-textures; zero external images.

## Tone
Tactile luxury object photography translated into real-time CSS 3D optical shaders.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-tilt-holographic-cards-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
