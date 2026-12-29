---
name: "3D Modular Glass Sunroom Planner"
rounded: "full"
colors:
  sunlit_alabaster: "#FBF8F3"
  warm_travertine: "#F2EAE0"
  botanical_forest: "#1A3C34"
  fired_terracotta: "#C85A32"
  espresso_ink: "#1E1B18"
  warm_umber: "#5C534A"
  bronze_hairline: "#DDD2C3"
  deep_conservatory_night: "#12211D"
typography:
  architectural_display_headings: { family: "Fraunces", weights: [500, 600, 700] }
  ui_controls_and_body_prose: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  measurements_thermal_metrics_and_bom_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100% viewport configurator workbench (min-height 680px, desktop height calc(100vh - 64px)) with 16px–24px inspector padding, 12px control card gaps, and 72px vertical rhythm for the architectural specification section below."
radius: "14px cards and drawers, 10px tactile segmented controls and swatch tiles, 999px camera preset pills and status chips."
---

# 3D Modular Glass Sunroom Planner — Design System

## Overview
A flagship interactive Three.js 3D glass sunroom and botanical conservatory planner for [BRAND]. Visitors customize bay layout, structural framing materials, glazing performance, seasonal solar lighting, sliding doors, and interior furniture presets directly in real-time 3D, with live thermal telemetry and an itemized turnkey quote drawer.

- Audience: Homeowners planning a glass sunroom addition, residential architects, landscape studios, and custom conservatory fabricators.
- Tone: Warm humanist, architectural, tactile, clear, and deeply grounded in physical craft and daylight.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Alabaster** `#FBF8F3` — Primary page background and warm gallery surface
- **Warm Travertine** `#F2EAE0` — Secondary panel surfaces, control trays, and specification rows
- **Botanical Forest** `#1A3C34` — Primary brand anchor for hero badges, active states, primary buttons, and architectural callouts
- **Fired Terracotta** `#C85A32` — Secondary warm accent for sun-path sliders, active tab indicators, thermal highlights, and quote badges
- **Espresso Ink** `#1E1B18` — Primary headings and high-contrast body text (WCAG AAA on alabaster)
- **Warm Umber** `#5C534A` — Secondary labels, architectural measurements, and captions
- **Bronze Hairline** `#DDD2C3` — Subtle 1px borders separating cards, inspector sections, and table rows
- **Deep Conservatory Night** `#12211D` — Dark footer banner and high-contrast quote summary header

## Typography
- **Architectural display headings** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **UI controls and body prose** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Measurements, thermal metrics, and BOM pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100% viewport configurator workbench (min-height 680px, desktop height calc(100vh - 64px)) with 16px–24px inspector padding, 12px control card gaps, and 72px vertical rhythm for the architectural specification section below.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js architectural geometry and offscreen HTML5 Canvas PBR textures (cedar grain, bluestone terrace, herringbone oak, terracotta pavers, plastered house wall) plus crisp Lucide SVG icons — zero external image URLs.

## Shapes
- Border radius: 14px cards and drawers, 10px tactile segmented controls and swatch tiles, 999px camera preset pills and status chips. (token: `full`)

## Components
- Top Studio Header Bar (Sticky 64px top bar in #FBF8F3/92 with subtle backdrop blur and 1px #DDD2C3 bottom border. On mobile 390px, hides secondary nav text links into clean compact triggers while keeping brand mark, audio toggle, and primary quote button unobstructed with zero wrapping overflow.)
- Interactive 3D Conservatory Viewport & Inspector Workbench (Desktop (>= 1024px): CSS Grid 1fr 372px filling calc(100vh - 64px) with min-height 640px so the entire 3D sunroom and inspector fit cleanly above the fold. Mobile (390px): 3D canvas occupies top 48vh (min 340px) with compact floating camera pills; below sits the full-width 4-tab inspector panel and sticky price bar with >= 44px touch targets and zero horizontal overflow.)
- Architectural Engineering & Four-Season Envelope Section (Centered max-w-6xl container with 72px vertical padding on #FBF8F3; 3-column card grid collapsing cleanly to 1 column on mobile 390px; interactive climate comparison panel in Botanical Forest #1A3C34 surface with alabaster typography and terracotta progress bars.)
- Itemized Bill-of-Materials & Specification Quote Modal (Accessible centered modal dialog (max-w-2xl, max-h-88vh scrollable body) with Deep Conservatory Night #12211D header strip, clean tabular monospace pricing table, and full-width bottom sheet behavior on 390px mobile.)
- Architectural Showroom Footer (Compact 3-column desktop footer collapsing cleanly to stacked single column on mobile 390px with generous breathing room.)

## Do's and Don'ts
- Don't: Never set failIfMajorPerformanceCaveat: true on WebGLRenderer; ensure the Three.js conservatory renders immediately on frame 1 in both GPU and software WebGL contexts.
- Don't: Never load external images, HDRIs, textures, 3D models, fonts, scripts, or stylesheets from any CDN or remote URL.
- Don't: Never use real conservatory manufacturers, window brands, or architectural firm names anywhere in code or copy.
- Don't: Never display calendar years or dates anywhere in the UI, footer, spec sheet, or sample copy.
- Don't: Never use bare href='./' links; use valid fragment anchors (#engineering) or button actions.
- Don't: Never include backend API calls, live form submissions, analytics scripts, or source maps in the production build.
- Don't: Never hide elements with clip-path or opacity: 0 awaiting IntersectionObserver triggers; keep all sections visible by default.
- Don't: Never mention VibeFather inside the site copy except the optional [CREDIT] footer link.

## Motion
- Smooth damped OrbitControls with interpolated 550ms cubic-out camera transitions between Exterior 3/4, Interior Lounge, Overhead Plan, and Garden Dusk presets
- Real-time 60fps solar arc lighting sweep updating directional shadow matrices, sky dome gradient, and warm dusk interior pendant glow smoothly as the hour slider moves
- Spring-eased sliding glass front doors gliding along aluminum tracks from 0% to 100% open
- Tactile 160ms detent transitions on inspector tabs, material swatches, and toggle switches paired with optional soft Web Audio clicks
- Respect prefers-reduced-motion by snapping camera presets and UI tab indicators cleanly without continuous sway

## Imagery
100% procedural Three.js architectural geometry and offscreen HTML5 Canvas PBR textures (cedar grain, bluestone terrace, herringbone oak, terracotta pavers, plastered house wall) plus crisp Lucide SVG icons — zero external image URLs.

## Tone
Warm humanist, architectural, tactile, clear, and deeply grounded in physical craft and daylight.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-glass-sunroom-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
