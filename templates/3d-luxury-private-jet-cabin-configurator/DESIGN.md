---
name: "3D Luxury Private Jet Cabin Configurator"
rounded: "full"
colors:
  hangar_obsidian: "#090B0E"
  smoked_carbon: "#12161D"
  charcoal_hairline: "#252C37"
  champagne_gold: "#D4AF6A"
  sunset_amber: "#E89D56"
  ivory_linen: "#F3EFE6"
  pewter_mist: "#9BA3B0"
  altitude_teal: "#4DA3B8"
typography:
  display_serif_headings_airframe_titles: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  primary_interface_controls_editorial_prose: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  aeronautical_telemetry_dimensions_coordinates_pricing: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 3D studio hero filling desktop viewport cleanly (min-h-[820px] / 100svh with max-w-[1600px] inner overlays); subsequent sections centered in a max-w-[1380px] container with 24px mobile / 48px desktop horizontal padding and generous 88px–112px vertical rhythm; inspector cards use 16px–20px internal padding and 12px swatch grid gaps."
radius: "Crisp architectural chamfered luxury feel: 2px–4px corners on technical ledger cards and blueprint frames, 8px on material swatch tiles and inspector drawers, full-pill 9999px only for compact floating camera presets and lighting toggles."
---

# 3D Luxury Private Jet Cabin Configurator — Design System

## Overview
Build a museum-grade interactive Three.js 3D luxury private jet interior cabin configurator and global non-stop range planner for [BRAND], showcasing the flagship [MODEL_NAME] ultra-long-range airframe. The site combines a full-viewport procedural 3D cutaway fuselage cabin with live PBR material swapping (leather, book-matched hardwood veneer, silk-wool carpet, and brushed architectural metals), interactive electrochromic oval window tint dimming, circadian lighting scenes (Daylight Cruise, Golden Sunset, Midnight Star), three switchable 3D cabin floorplans, a synchronized 2D blueprint inspector, a spherical great-circle global range map, optional Web Audio cabin acoustics, and offline PNG/PDF/JSON completion dossier exports.

- Audience: Ultra-high-net-worth aviation principals, bespoke cabin completion directors, flight department advisors, luxury industrial designers, and technical buyers evaluating custom long-range aircraft interiors.
- Tone: Architectural, restrained haute-aviation craftsmanship: calm authoritative precision, concrete aeronautical dimensions and material provenance, warm obsidian-and-champagne luxury without loud marketing superlatives.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Hangar Obsidian** `#090B0E` — Primary page canvas and deep 3D hangar studio surround
- **Smoked Carbon** `#12161D` — Elevated configurator inspector panels, blueprint framing, and map cards
- **Charcoal Hairline** `#252C37` — 1px architectural borders, swatch frames, and telemetry grid dividers
- **Champagne Gold** `#D4AF6A` — Signature luxury accent across hero highlights, active controls, metal trim telemetry, and primary great-circle range arcs
- **Sunset Amber** `#E89D56` — Secondary circadian warmth accent in hero ambient glow, sunset scene highlights, and active destination markers
- **Ivory Linen** `#F3EFE6` — High-contrast primary typography and key technical measurements (WCAG AAA on obsidian)
- **Pewter Mist** `#9BA3B0` — Secondary technical labels, captions, and inactive tab copy (WCAG AA compliant)
- **Altitude Teal** `#4DA3B8` — Daylight stratospheric sky indicator, pressurized cabin telemetry, and reachable range envelope tint

## Typography
- **Display serif headings & airframe titles** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Primary interface, controls & editorial prose** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Aeronautical telemetry, dimensions, coordinates & pricing** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 3D studio hero filling desktop viewport cleanly (min-h-[820px] / 100svh with max-w-[1600px] inner overlays); subsequent sections centered in a max-w-[1380px] container with 24px mobile / 48px desktop horizontal padding and generous 88px–112px vertical rhythm; inspector cards use 16px–20px internal padding and 12px swatch grid gaps.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL Three.js 3D architectural geometry, deterministic offscreen CanvasTexture PBR material maps (stitched leather grain, book-matched wood veneers, hand-tufted silk-wool carpet weave, brushed anodized metals, soft panoramic window sky domes), precision SVG architectural cabin floorplan schematics, and a code-drawn spherical projection world range map. Zero external bitmaps, zero stock photography, zero external HDRIs.

## Shapes
- Border radius: Crisp architectural chamfered luxury feel: 2px–4px corners on technical ledger cards and blueprint frames, 8px on material swatch tiles and inspector drawers, full-pill 9999px only for compact floating camera presets and lighting toggles. (token: `full`)

## Components
- Architectural Floating Navigation Bar (Fixed/sticky 68px height bar spanning 100% width with inner max-w-[1440px] flex space-between; collapses navigation links into a crisp slide-down drawer on mobile (< 768px) while keeping the brand mark, audio toggle, and export CTA always reachable with >= 44px touch targets.)
- 3D Cutaway Cabin Configurator Studio Hero (Desktop (>= 1024px): full-bleed split studio occupying calc(100vh - 68px) min-h-[760px] max-h-[960px] — left flex-1 interactive WebGL canvas with overlaid top-left nameplate and bottom-center camera bar, right 380px scrollable Smoked Carbon (#12161D) atelier inspector separated by a 1px #252C37 hairline. Mobile (390px): full-width 420px-tall interactive WebGL canvas with compact top nameplate and horizontally scrollable camera pills, followed directly below by the full-width tabbed Atelier Inspector with zero horizontal overflow.)
- Interactive Architectural Floorplan & Cabin Zone Explorer (Two-column asymmetric grid (7 cols SVG architectural blueprint canvas with fuselage station rulers & scale bar, 5 cols Zone Engineering Dossier card) below a clean section header with floorplan switcher pills; stacks vertically on mobile with responsive horizontal-safe SVG scaling.)
- Global Great-Circle Non-Stop Range Planner (Full-width dark telemetry showcase: top mission controls bar (Departure Hub pills, Mach Regime segmented control, Wind Component slider), main 12-column grid pairing an 8-column interactive vector map canvas with a 4-column City-Pair Flight Telemetry & Popular Non-Stop Routes card.)
- Itemized Completion Dossier & Export Studio (Balanced 2-column executive layout: left 7-column itemized specification table with tactile material swatch chips and live cost/weight deltas; right 5-column Export & Commission Action Card with render-card preview thumbnail and three crisp export triggers.)
- Atelier Footer (Clean horizontal grid inside max-w-[1380px] with 1px #252C37 top border and 48px vertical padding; stacks neatly on mobile.)

## Do's and Don'ts
- Don't: No real aircraft manufacturers, airframe models, avionics brands, or interior completion houses anywhere in UI copy, identifiers, comments, or sample data.
- Don't: No hardcoded calendar years or dates (never write 2024, 2025, 2026, 2027, or copyright years anywhere in the UI, footer, or exported dossiers).
- Don't: No external CDN scripts, stylesheets, Google Fonts links, HDRI/EXR downloads, glTF/GLB model URLs, map tile APIs, or stock photos — everything must bundle locally into dist/.
- Don't: No PMREMGenerator with HalfFloatType textures, no WebGL2-only EffectComposer bloom passes, and no MeshPhysicalMaterial transmission shaders that crash or render black under headless/software Chromium; stick to rock-solid MeshStandardMaterial, CanvasTexture PBR maps, and calibrated Three.js lights with preserveDrawingBuffer: true.
- Don't: No backend, API endpoints, database calls, or forms submitting to external URLs; all consultation drawer actions and exports run 100% locally in the browser.
- Don't: No source maps in production builds (vite build.sourcemap: false) and no bare-directory internal links.
- Don't: No hiding page sections at opacity 0 or clip-path inset waiting for IntersectionObserver; all content must be visible by default and gracefully degrade under prefers-reduced-motion.
- Don't: No unmuted autoplay audio: Web Audio API cabin ambiance and tactile clicks remain muted until the visitor explicitly clicks the Audio toggle.
- Don't: No mention of VibeFather or any competing platforms anywhere inside the built site other than the optional [CREDIT] footer variable.

## Motion
- 3D camera zone presets interpolate smoothly over 900ms using cubic ease-in-out and immediately release to manual OrbitControls when the user drags or scrolls.
- Circadian lighting scenes cross-fade DirectionalLight azimuth, color temperature, interior cove PointLight warmth, and exterior sky dome shader colors smoothly over 700ms per frame in the requestAnimationFrame loop.
- Electrochromic oval window tint smoothly transitions glass opacity (0.14 clear to 0.92 deep sapphire-smoked privacy) and dims incoming exterior key light proportionally in real time.
- Material swatch transitions interpolate base albedo colors and swap procedural CanvasTexture bump/roughness maps cleanly without recreating meshes or stalling frames.
- Great-circle flight arcs animate a luminous champagne-gold pulse dot along the spherical route spline at 60fps; all animations pause or snap cleanly under prefers-reduced-motion.

## Imagery
100% procedural WebGL Three.js 3D architectural geometry, deterministic offscreen CanvasTexture PBR material maps (stitched leather grain, book-matched wood veneers, hand-tufted silk-wool carpet weave, brushed anodized metals, soft panoramic window sky domes), precision SVG architectural cabin floorplan schematics, and a code-drawn spherical projection world range map. Zero external bitmaps, zero stock photography, zero external HDRIs.

## Tone
Architectural, restrained haute-aviation craftsmanship: calm authoritative precision, concrete aeronautical dimensions and material provenance, warm obsidian-and-champagne luxury without loud marketing superlatives.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-luxury-private-jet-cabin-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
