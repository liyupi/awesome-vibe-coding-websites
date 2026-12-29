---
name: "3D Custom Bicycle Frame Builder Store"
rounded: "none"
colors:
  studio_limestone: "#EFECE6"
  anodized_graphite: "#14171A"
  carbon_ink: "#121417"
  steel_slate: "#4E555E"
  weld_copper: "#C95B34"
  alpine_pine: "#1F4A3B"
  brass_caliper: "#C89849"
  machined_surface: "#F7F5F0"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_editorial_copy: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  telemetry_geometry_spec_tables: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Strict architectural stark-grid system with visible 1px solid #121417/15 structural rules separating major modules, 1440px max container with 24px desktop horizontal padding (16px mobile), 80px vertical rhythm between editorial bands, and compact 12px–16px internal padding inside telemetry readouts."
radius: "Machined industrial geometry: 0px sharp corners on grid cells, spec tables, and divider blocks; 2px micro-chamfer on interactive buttons, swatch tiles, and input sliders."
---

# 3D Custom Bicycle Frame Builder Store — Design System

## Overview
A high-conversion desktop flagship storefront for [BRAND], a bespoke titanium and carbon gravel bicycle workshop in [WORKSHOP_CITY]. The page centers on a real-time interactive Three.js 3D bike builder for the flagship [MODEL_NAME] frame, surrounded by stark 1px architectural grids, precision engineering telemetry, an interactive rider sizing and frame-geometry guide, and a live build-sheet reservation drawer.

- Audience: Discerning gravel cyclists, endurance riders, and custom-frame buyers who care about exact frame geometry, component weight in grams, metallurgy, and tactile industrial craft.
- Tone: Machined, technical, restrained, and authoritative—like an industrial design monograph paired with a precision bike-fitting bench.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Limestone** `#EFECE6` — Primary editorial page background and stark-grid panel ground.
- **Anodized Graphite** `#14171A` — High-contrast 3D studio stage bay, dark spec bands, and deep frame contrast surface.
- **Carbon Ink** `#121417` — Primary headlines, body copy, and crisp 1px architectural border lines.
- **Steel Slate** `#4E555E` — Secondary technical labels, captions, and inactive control metadata.
- **Weld Copper** `#C95B34` — Primary accent for interactive CTA buttons, active option rings, and geometry callout highlights.
- **Alpine Pine** `#1F4A3B` — Secondary strong color for engineering badges, live-weight delta bars, and forest matte accent blocks.
- **Brass Caliper** `#C89849` — Technical telemetry highlight for tanwall accents, studio markers, and sizing recommendation badges.
- **Machined Surface** `#F7F5F0` — Elevated table rows, card interiors, and build reservation drawer background.

## Typography
- **Display & Section Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body & Editorial Copy** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry, Geometry & Spec Tables** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Strict architectural stark-grid system with visible 1px solid #121417/15 structural rules separating major modules, 1440px max container with 24px desktop horizontal padding (16px mobile), 80px vertical rhythm between editorial bands, and compact 12px–16px internal padding inside telemetry readouts.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural real-time Three.js 3D bicycle assembly rendered inside a studio-lit Anodized Graphite (#14171A) bay with procedural RoomEnvironment reflections and soft ground contact shadow, paired with crisp bespoke inline SVG technical blueprints (tubing wall cross-sections and dynamic millimeter frame geometry drawing). Zero external photos, stock imagery, or downloaded 3D files.

## Shapes
- Border radius: Machined industrial geometry: 0px sharp corners on grid cells, spec tables, and divider blocks; 2px micro-chamfer on interactive buttons, swatch tiles, and input sliders. (token: `none`)

## Components
- Stark-Grid Top Navigation Bar (Full-width `#EFECE6` bar with 1px bottom border (`#121417/20`), CSS grid columns with hairline vertical separators.)
- Hero 3D Bike Studio & Live Configurator (Desktop 12-column asymmetric stark grid (8 cols dark 3D stage at min-height 640px / 4 cols light configurator rail with 1px left rule); on mobile (< 1024px) stacks cleanly with 3D stage at 380px height above full-width controls, strictly 0px horizontal overflow.)
- Engineering Telemetry & Metallurgy Monograph (3-column bordered stark grid (`grid-cols-1 md:grid-cols-3`) separated by 1px `#121417/20` vertical and horizontal rules; each cell has monospace index tag, display heading, 2-sentence engineering brief, 3 spec key-values, and crisp vector schematic.)
- Interactive Frame Geometry & Sizing Guide (Split 5/7 grid above a horizontally scroll-safe bordered table wrapper (`overflow-x-auto` inside the section container so mobile 390px never overflows the page viewport).)
- Live Build Specification & Weight Ledger (Full-width bordered ledger card on `#F7F5F0` with header filter pills, stacked weight distribution bar, and crisp 4-column tabular rows.)
- Workshop Build Process & Technical FAQ (2-column grid (`grid-cols-1 lg:grid-cols-12`, 5 cols process timeline / 7 cols bordered FAQ accordion).)

## Do's and Don'ts
- Don't: Never mention or depict any real commercial bicycle, drivetrain, wheel, tire, or component brand names or logos; all component and tubing names must be 100% fictional.
- Don't: Never display any calendar year, copyright year, or date anywhere in the UI, footer, build ticket, or copy.
- Don't: Never fetch external 3D models (.glb/.gltf), external HDRIs, CDN scripts, Google Fonts URLs, or third-party images; every texture, environment reflection, SVG, and font must be 100% local and self-hosted.
- Don't: Never build a backend, API route, external form submission, or network request; the build reservation drawer and clipboard spec export must operate entirely client-side.
- Don't: Never ship source maps (build.sourcemap must be false) or copy src/ into dist/; keep dist/ strictly under 20 MB and use Vite base: './'.
- Don't: Never allow horizontal overflow at 1440x900 desktop or 390x844 mobile; wrap wide tables in overflow-x-auto containers and constrain the 3D canvas cleanly.
- Don't: Never hide page sections behind opacity: 0 or clip-path awaiting IntersectionObserver; keep all content visible by default and respect prefers-reduced-motion.
- Don't: Never mention VibeFather anywhere in site copy except the optional [CREDIT] variable in the footer, and never mention any competitor product names.

## Motion
- Smooth Three.js OrbitControls damping (0.06) with optional gentle turntable rotation (0.14 rad/s) that pauses immediately when the user drags and respects prefers-reduced-motion.
- Animated camera preset transitions (450ms cubic ease-out) between Side Profile, 3/4 Studio, Cockpit Detail, and Drivetrain views.
- Crisp 160ms material color and roughness interpolation on the 3D frame, wheel rims, tire sidewalls, saddle, and bar tape whenever a swatch changes.
- Tabular-numeral weight (kg) and price ($) counter transitions plus smooth 220ms width animation on the component weight distribution bar.
- Subtle 240ms horizontal slide-in for the Build Sheet Reservation Drawer with backdrop blur and Escape-key close.

## Imagery
100% procedural real-time Three.js 3D bicycle assembly rendered inside a studio-lit Anodized Graphite (#14171A) bay with procedural RoomEnvironment reflections and soft ground contact shadow, paired with crisp bespoke inline SVG technical blueprints (tubing wall cross-sections and dynamic millimeter frame geometry drawing). Zero external photos, stock imagery, or downloaded 3D files.

## Tone
Machined, technical, restrained, and authoritative—like an industrial design monograph paired with a precision bike-fitting bench.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-custom-bicycle-frame-builder-store · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
