---
name: "Spatial OS Flagship Keynote Deck"
rounded: "full"
colors:
  obsidian_stage: "#06080D"
  titanium_panel: "#111622"
  quartz_white: "#F4F7FB"
  muted_silver: "#94A3B8"
  spectral_cyan: "#38BDF8"
  refractive_gold: "#F59E0B"
typography:
  display: { family: "Space Grotesk", weights: [500, 600, 700] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh 16:9 presentation canvas with 48px desktop / 20px mobile safe margins and compact bottom floating deck bar."
radius: "16px telemetry panels, 999px control pills."
---

# Spatial OS Flagship Keynote Deck — Design System

## Overview
Build a museum-grade **12-Slide 3D Hardware Launch Keynote Deck** for '[COMPANY_NAME]' unveiling '[PRODUCT_NAME]' ('[KEYNOTE_TAGLINE]', starting at '[PRICE_POINT]'). Instead of any wearable headset or goggles, the centerpiece hero hardware is a **100% original architectural tabletop holographic prism projector** — a sculpted faceted crystal octahedron seated on a milled anodized titanium circular plinth with concentric brass-and-glass aperture rings projecting luminous floating geometric UI rings above the table (built procedurally in Three.js with `OctahedronGeometry`, `TorusGeometry`, `CylinderGeometry`, physical transmission/clearcoat materials, and dramatic studio rim lighting). Every slide smoothly transitions the live 3D camera angle, exploded-view ring separation, and light color across **12 narrative slides**: (01) Hero Reveal, (02) The Flat-Screen Bottleneck, (03) Monolithic Quartz Optics (interactive exploded prism view), (04) Photon Core Architecture (animated wafer throughput chart), (05) Zero-Friction Gestural Field, (06) Acoustic Beamforming Plinth, (07) Spatial Canvas Workspace Preview, (08) Thermal & Silent Acoustics (live dB comparison), (09) Studio & Architecture Use Cases, (10) Developer SDK & Open Protocols, (11) Configurations & '[PRICE_POINT]' Pricing Tier, (12) Availability & Live Interactive 3D Sandbox Inspect Mode. Includes keyboard arrows/space navigation, slide filmstrip overview drawer (`G`), Presenter Notes & timer toggle (`N`), fullscreen toggle, Web Audio subtle slide transitions, clean 16:9 `@media print` sheet, and **strict responsive centering so both 1440x900 desktop and 390x844 mobile viewports frame the 3D sculpture and typography dead-center with zero overflow or right-shift**.

- Audience: Hardware founders, product marketers, and design leaders delivering flagship launch keynotes.
- Tone: Architectural photonics flagship keynote: obsidian void, precision brushed titanium, luminous refractive cyan-gold spectrum.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#06080D` — Cinema-grade keynote void backdrop
- **Titanium Panel** `#111622` — Elevated telemetry cards and presenter drawer
- **Quartz White** `#F4F7FB` — Primary bold keynote headlines
- **Muted Silver** `#94A3B8` — Secondary specs and slide captions
- **Spectral Cyan** `#38BDF8` — Holographic optical projection accent
- **Refractive Gold** `#F59E0B` — Precision aperture brass and highlight metrics

## Typography
- **Display** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh 16:9 presentation canvas with 48px desktop / 20px mobile safe margins and compact bottom floating deck bar.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% real-time Three.js procedural crystal prism & anodized titanium plinth with subtle studio volumetric glow; zero external images.

## Shapes
- Border radius: 16px telemetry panels, 999px control pills. (token: `full`)

## Components
- Live 3D Prism Stage & 12-Slide Viewport (Split stage on desktop, centered vertical stack on mobile)
- Floating Keynote HUD & Filmstrip Overview (Fixed bottom floating pill bar + overlay drawers)

## Do's and Don'ts
- Don't: Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Don't: Never use real company, OS, or commercial hardware brand names or calendar years.
- Don't: Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- Don't: NEVER model a wearable headset, ski-goggle visor, headband, or eyewear silhouette — ONLY the tabletop architectural octahedral crystal prism sculpture.

## Motion
- Smooth cubic-bezier 3D camera orbit, ring-explosion lerp, and keylight color morph across all 12 slides
- Staggered typographic entrance and crisp 280ms slide crossfade

## Imagery
100% real-time Three.js procedural crystal prism & anodized titanium plinth with subtle studio volumetric glow; zero external images.

## Tone
Architectural photonics flagship keynote: obsidian void, precision brushed titanium, luminous refractive cyan-gold spectrum.

---
— Prompt by VibeFather · https://vibefather.ai/t/spatial-os-flagship-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
