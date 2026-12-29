---
name: "Mobile QR Member Code Brightness Card"
rounded: "full"
colors:
  obsidian_stage: "#0A0B0F"
  smoked_glass_card: "#141722"
  luminous_scan_bay: "#F8F9FC"
  carbon_optical_ink: "#0B0D14"
  champagne_foil: "#E5C185"
  glacier_halo: "#8CCBFF"
  porcelain_ink: "#F4F5F8"
  mist_slate: "#9AA3B8"
typography:
  brand_display: { family: "Instrument Serif", weights: [400] }
  ui_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  code_telemetry_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100svh flex-centered studio stage with minimum 24px desktop padding and 16px mobile margin; single standalone pass card strictly sized to 384px max-width (100% up to 358px on 390px viewports) with 24px internal pass padding and 16px vertical rhythm so the entire card sits effortlessly above the fold with zero scrolling needed."
radius: "28px outer pass card shell with nested 20px luminous scan bay, 999px segmented QR/Barcode toggle pill, tier pills, and compact bottom-right chrome buttons."
---

# Mobile QR Member Code Brightness Card — Design System

## Overview
A pure zero-chrome studio stage showcasing one standalone interactive Mobile VIP Member QR & Linear Barcode Scan Pass Card on a deep obsidian canvas (#0A0B0F). The pass features a physical 3D Y-axis flip between a live-refreshing deterministic QR matrix with a 30-second circular countdown ring and a high-contrast linear barcode face, a simulated screen-brightness boost mode with optical luminance halo and stage dimming, switchable editorial metallic tiers, subtle pointer specular sheen, optional Web Audio tactile feedback, and a collapsible compact Controls + Copyable React/TSX Code pill strictly pinned at fixed bottom-4 right-4.

- Audience: Design engineers, mobile product designers, and frontend developers integrating tactile loyalty, lounge access, or check-in pass UI into web and mobile apps.
- Tone: Quiet editorial luxury, precise optical instrumentation, tactile and uncluttered.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#0A0B0F` — Default zero-chrome studio stage background; smoothly transitions to #040507 when Brightness Boost is engaged.
- **Smoked Glass Card** `#141722` — Primary frosted dark glass pass surface with translucent layered gradient and 1px hairline bevel.
- **Luminous Scan Bay** `#F8F9FC` — High-contrast porcelain code container behind QR and linear barcode; elevates to pure #FFFFFF under Brightness Boost.
- **Carbon Optical Ink** `#0B0D14` — Ultra-crisp foreground modules for the QR matrix and Code-128 bars guaranteeing optical contrast.
- **Champagne Foil** `#E5C185` — Signature editorial tier accent for active countdown ring arc, Obsidian tier foil edge, and luminous highlight.
- **Glacier Halo** `#8CCBFF` — Secondary cool luminance accent for optical scanner boost aura, Ice Platinum tier sheen, and laser sweep.
- **Porcelain Ink** `#F4F5F8` — Primary crisp light typography for brand display title, member name, and key numeric values.
- **Mist Slate** `#9AA3B8` — Secondary labels, perk subtitles, countdown helper copy, and inactive segmented controls.

## Typography
- **Brand Display** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **UI Sans** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Code & Telemetry Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100svh flex-centered studio stage with minimum 24px desktop padding and 16px mobile margin; single standalone pass card strictly sized to 384px max-width (100% up to 358px on 390px viewports) with 24px internal pass padding and 16px vertical rhythm so the entire card sits effortlessly above the fold with zero scrolling needed.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-drawn SVG and CSS optical craft: deterministic 29x29 QR matrix generator with authentic 7x7 finder corners, timing rails, alignment target, and center emblem cutout; deterministic Code-128-style multi-weight linear barcode SVG with quiet zones; brushed micro-grain SVG noise texture at 3% opacity and metallic hairline gradients. Zero external images.

## Shapes
- Border radius: 28px outer pass card shell with nested 20px luminous scan bay, 999px segmented QR/Barcode toggle pill, tier pills, and compact bottom-right chrome buttons. (token: `full`)

## Components
- Zero-Chrome Studio Stage (min-h-svh w-full flex items-center justify-center p-4 sm:p-8 relative overflow-x-clip; on Brightness Boost ON, an ambient soft radial halo blooms strictly behind the pass card while outer stage darkens for high scanner contrast.)
- 3D Flip Mobile Member Pass Card (Front QR & Back Linear Barcode) (Centered 384px max-width (w-full max-w-[384px]) glass card container with fixed matched height (~540px on desktop, compact ~510px on mobile so it fits inside 844px mobile viewport with zero overflow), preserve-3d inner wrapper, two backface-hidden faces stacked via absolute inset-0, frosted layered border rgba(255,255,255,0.12) with tier-tinted top specular highlight.)
- Corner Controls & Code Studio Chrome (Floating bottom-right container `fixed bottom-4 right-4 z-40` with `data-vf-stage-chrome`; popover drawers positioned `fixed bottom-16 right-4` with max-width `min(360px, calc(100vw - 32px))` for Controls and `min(540px, calc(100vw - 32px))` for Code, max-height `72vh` scrollable, backdrop-blur-xl dark glass panel.)

## Do's and Don'ts
- Don't: Never draw a fake smartphone frame, bezel, notch, status bar clock, or battery icon around the pass card.
- Don't: Never add permanent top navigation bars, marketing hero copy, feature grids, or visible page footers on the studio canvas; place the [CREDIT] link exclusively inside the collapsible Controls drawer.
- Don't: Always place the attribute data-vf-stage-chrome on the fixed bottom-4 right-4 floating Controls/Code corner wrapper so automated thumbnail and preview capture hides the corner chrome cleanly.
- Don't: Never display any calendar date, calendar year (e.g. 2025, 2026), 'Member since', or expiration date anywhere on the card or controls.
- Don't: Never use real wallet, airline, coffee, or tech brand names (no Apple Wallet, Google Wallet, Starbucks, etc.) or any competitor names.
- Don't: Never render a fake random noise grid for the QR code; always generate authentic-looking 7x7 finder corners, separators, timing tracks, alignment square, and deterministic seeded modules from MEMBER_CODE + rotating salt.
- Don't: No backend, no external APIs, no CDN scripts or remote fonts, no source maps in dist/, and zero console errors at 1440x900 desktop and 390x844 mobile.
- Don't: Respect prefers-reduced-motion by disabling 3D pointer tilt and replacing 3D flip spin with a crisp cross-fade.

## Motion
- 3D Y-axis spring perspective flip (680ms cubic-bezier(0.22, 1.18, 0.36, 1) under perspective: 1300px) between front QR Matrix face and back Linear Barcode face with synced specular flash across the card spine.
- Continuous 60fps SVG stroke-dashoffset ring countdown ticking down smoothly from 30s to 0s; on cycle reset or manual tap, a subtle vertical optical sweep glides across the 29x29 QR matrix as the rotating salt regenerates crisp data modules.
- Brightness Boost transition (420ms cubic-bezier(0.16, 1, 0.3, 1)): stage dims from #0A0B0F to #040507, scan bay elevates from #F8F9FC to #FFFFFF, multi-layer optical bloom radiates 0 0 64px rgba(140,203,255,0.28) + 0 0 110px rgba(229,193,133,0.18), and nit gauge eases smoothly from 620 nits to 2000 nits.
- Subtle pointer/tilt metallic specular sheen capped to ±5deg rotateX/rotateY on desktop pointer hover with radial sheen overlay; instantaneously flattened on mobile touch or prefers-reduced-motion.

## Imagery
100% precision code-drawn SVG and CSS optical craft: deterministic 29x29 QR matrix generator with authentic 7x7 finder corners, timing rails, alignment target, and center emblem cutout; deterministic Code-128-style multi-weight linear barcode SVG with quiet zones; brushed micro-grain SVG noise texture at 3% opacity and metallic hairline gradients. Zero external images.

## Tone
Quiet editorial luxury, precise optical instrumentation, tactile and uncluttered.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-qr-member-code-brightness-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
