---
name: "3D Hydrofoil Electric Boat Configurator"
rounded: "full"
colors:
  abyssal_marine_midnight: "#06111B"
  hull_carbon_slate: "#0E1D2C"
  warm_sailcloth_ivory: "#F3EEE5"
  sunlit_teak_brass: "#C99A5B"
  hydrofoil_seafoam_cyan: "#2DD4BF"
  cavitation_coral: "#EA7652"
  mist_horizon_slate: "#8FA6BC"
typography:
  display_serif_headings_vessel_designation_luxury_commissioning_sheet_title: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  primary_ui_navigation_configurator_controls_editorial_engineering_prose: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  knot_readouts_drag_kn_telemetry_kwh_nm_figures_ride_height_gauges_itemized_prices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Fluid studio viewport on top (100svh, min 760px desktop with 20px outer HUD gutters) transitioning into spacious 1280px max-width architectural editorial sections with 96px vertical section padding on desktop and 56px on mobile."
radius: "Crisp precision nautical geometry: 2px-4px micro-chamfered radii on technical badges and charts, 10px-12px on floating studio HUD panels and swatch controls, 999px pill buttons for camera presets and throttle quick-stops."
---

# 3D Hydrofoil Electric Boat Configurator — Design System

## Overview
Build a museum-grade interactive Three.js 3D carbon-fiber electric hydrofoil day-cruiser configurator and live foiling flight-height simulator for [BRAND], featuring the [MODEL_NAME] vessel. The centerpiece is a full-bleed procedural 3D marine viewport floating over sunlit animated ocean swells where users drag a 0-32 knot throttle to watch the boat physically lift out of the water onto submerged carbon T-foils above 16 knots with wake dissipation, real-time drag and kWh/nm efficiency curves, tactile hull/teak/bimini/battery customization, and offline 2x PNG and print-to-PDF itemized marine build sheet export.

- Audience: Prospective electric yacht owners, marine naval architects, industrial designers, and luxury mobility collectors evaluating hydrofoil efficiency and commissioning bespoke vessel trim.
- Tone: Architectural, precision nautical, calm Mediterranean luxury — tactile engineering clarity with zero hype clichés and zero calendar dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Abyssal Marine Midnight** `#06111B` — Primary page ground, deep nautical canvas, editorial dark sections
- **Hull Carbon Slate** `#0E1D2C` — Elevated telemetry panels, configurator dock surfaces, hairline card fills
- **Warm Sailcloth Ivory** `#F3EEE5` — Primary display headlines, high-contrast UI typography, crisp metric numerals
- **Sunlit Teak Brass** `#C99A5B` — Luxury metallic accents, active trim highlights, warm maritime framing
- **Hydrofoil Seafoam Cyan** `#2DD4BF` — Live foiling flight-active indicators, efficiency telemetry curves, takeoff active badge
- **Cavitation Coral** `#EA7652` — 16 kn takeoff threshold marker, displacement drag warning curve, thermal peak cue
- **Mist Horizon Slate** `#8FA6BC` — Secondary engineering labels, axis ticks, subtle borders and metadata

## Typography
- **Display serif headings, vessel designation, luxury commissioning sheet title** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Primary UI navigation, configurator controls, editorial engineering prose** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Knot readouts, drag kN telemetry, kWh/nm figures, ride-height gauges, itemized prices** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Fluid studio viewport on top (100svh, min 760px desktop with 20px outer HUD gutters) transitioning into spacious 1280px max-width architectural editorial sections with 96px vertical section padding on desktop and 56px on mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D marine craft + CanvasTexture PBR surfaces + precision SVG hydrodynamic charts and naval blueprint diagrams. Zero external images or CDN assets. The procedural 3D vessel must be sculpted with unmistakable yacht-builder fidelity: sleek double-chine tapered bow hull constructed from lofted multi-station BufferGeometry (never a crude box), recessed anchor bow sprit, planked teak foredeck and walkaround side decks with crisp black caulk grooves, tinted wraparound frameless aerodynamic windshield with polished stainless mullions, dual ergonomic helm bolster seats and aft U-shaped sunpad lounge with stitched marine leather cushions, minimalist carbon helm console with glowing miniature navigation display, transom swim platform with chrome ladder accents, prominent submerged forward main carbon T-foil (swept hydrofoil wing with winglets + vertical hydro-strut) and aft steerable T-foil rudder with cylindrical direct-drive electric rim-thruster pod and spinning brass-anodized micro-propeller, plus toggleable architectural carbon cantilever sunshade bimini canopy (3 configurations) and animated translucent V-shaped stern wake & bow spray particles that dramatically vanish once airborne above 16 kn.

## Shapes
- Border radius: Crisp precision nautical geometry: 2px-4px micro-chamfered radii on technical badges and charts, 10px-12px on floating studio HUD panels and swatch controls, 999px pill buttons for camera presets and throttle quick-stops. (token: `full`)

## Components
- Top Floating Nautical Navigation Bar (Fixed/sticky 60px full-width floating glass header (`backdrop-filter: blur(12px)`, `rgba(6, 17, 27, 0.72)`, `1px solid rgba(243, 238, 229, 0.10)`). On 390px mobile, keep brand mark, compact camera dropdown/pills, audio button, and Export CTA cleanly aligned in one row with zero horizontal overflow.)
- Hero 3D Hydrofoil Studio & Live Flight-Height Simulator (Full-viewport desktop showcase (`min-h-[780px] h-[100svh] max-h-[960px]`) with unobstructed central 3D ocean stage occupying 100% width and HUD overlays anchored strictly to perimeter edges (top-left title, bottom-center throttle bar, right 348px dock) so the center 3D hydrofoil craft has generous breathing room. On mobile (`390px`), render a dedicated `440px`-tall full-width 3D canvas with compact top status badge and overlay camera pills, followed immediately below by the full-width Marine Throttle Console and tabbed Configure / Telemetry panel with zero overlapping elements.)
- Three-Phase Foiling Physics Band (Centered 1280px container on Abyssal Marine Midnight ground with 1px hairline rule dividers (`rgba(243, 238, 229, 0.10)`), 3-column equal grid on desktop, single column stack on mobile, active card highlighted in Seafoam Cyan or Sunlit Teak Brass when matching the current simulator speed phase.)
- Submerged Carbon Foil & Propulsion Blueprint (Asymmetric 7/5 split grid inside 1280px container on subtle `#0A1622` tonal band, collapsing cleanly to stacked blueprint + spec grid on mobile.)
- Itemized Marine Build Sheet & Commissioning Export (Centered 1120px architectural ledger framed in subtle Sunlit Teak Brass hairline accents (`rgba(201, 154, 91, 0.28)`), split into left itemized price/trim table and right commissioning dossier + action buttons on desktop, single column on mobile.)
- Minimal Luxury Shipyard Footer (1280px centered container with 1px top hairline border, 3-column grid desktop, stacked left-aligned mobile, generous 48px vertical padding.)

## Do's and Don'ts
- Don't: NEVER use PMREMGenerator, HalfFloatType/FloatType render targets, EffectComposer post-processing, or external HDRI/EXR/GLTF URLs — keep WebGL rendering rock-solid under headless Chromium/SwiftShader with zero black screens or shader errors.
- Don't: NEVER include any hardcoded calendar years or dates (such as 2024, 2025, 2026, 2027, or dated copyright lines) anywhere in the UI, build sheet, serial numbers, or footer.
- Don't: NEVER mention any real marine manufacturers, yacht brands, electric boat companies, or competitor names anywhere in copy, labels, code comments, or alt text.
- Don't: NEVER load external CDNs, Google Fonts links, analytics scripts, or backend API endpoints; every font, texture, shader, and audio synthesizer must run 100% locally offline.
- Don't: NEVER ship source maps (`build.sourcemap: false`) or copy `src/` into `dist/`; use relative asset paths (`base: './'`).
- Don't: NEVER hide sections with `clip-path` or zero opacity waiting for IntersectionObserver; all editorial content and telemetry charts must be visible by default.
- Don't: NEVER use blocky primitive-box placeholders for the boat — sculpt a genuine lofted double-chine tapered marine hull, curved wraparound windshield, planked teak deck, lounge seating, and authentic swept carbon T-foils.
- Don't: NEVER auto-play Web Audio on page load; initialize AudioContext strictly on an explicit user click of the sound toggle button.
- Don't: NEVER mention VibeFather inside the site UI except the optional [CREDIT] footer link.

## Motion
- Continuous 60fps procedural ocean swell mesh with multi-directional Gerstner-inspired wave superposition, sparkling golden-hour sun specular highlights, and smooth animated subsurface water tint.
- Physics-driven vessel ride envelope driven by the 0-32 kn throttle: gentle buoyant bobbing at 0-11 kn, progressive bow pitch-up (+5.5 deg) and stern wake buildup at 12-15.5 kn, then dramatic smooth vertical lift (+0.78 m ride height) above 16 kn as the hull clears the swells on its submerged carbon T-foils, pitch levels to +0.8 deg, dynamic wake foam ribbon shrinks by 80%, and submerged foil flaps visibly articulate.
- Smooth damped cubic-bezier camera preset interpolation (0.85s) across four angles (Quartering Chase, Underwater Foil Wing, Helm Cockpit, Overhead Deck) blended cleanly with interactive pointer drag-orbit and scroll-zoom.
- Respect prefers-reduced-motion: default to paused wave animation (with crisp static sunlit swells and immediate vessel ride-height updates when scrubbing the throttle) and provide a visible Freeze / Animate Sea toggle.

## Imagery
100% procedural Three.js 3D marine craft + CanvasTexture PBR surfaces + precision SVG hydrodynamic charts and naval blueprint diagrams. Zero external images or CDN assets. The procedural 3D vessel must be sculpted with unmistakable yacht-builder fidelity: sleek double-chine tapered bow hull constructed from lofted multi-station BufferGeometry (never a crude box), recessed anchor bow sprit, planked teak foredeck and walkaround side decks with crisp black caulk grooves, tinted wraparound frameless aerodynamic windshield with polished stainless mullions, dual ergonomic helm bolster seats and aft U-shaped sunpad lounge with stitched marine leather cushions, minimalist carbon helm console with glowing miniature navigation display, transom swim platform with chrome ladder accents, prominent submerged forward main carbon T-foil (swept hydrofoil wing with winglets + vertical hydro-strut) and aft steerable T-foil rudder with cylindrical direct-drive electric rim-thruster pod and spinning brass-anodized micro-propeller, plus toggleable architectural carbon cantilever sunshade bimini canopy (3 configurations) and animated translucent V-shaped stern wake & bow spray particles that dramatically vanish once airborne above 16 kn.

## Tone
Architectural, precision nautical, calm Mediterranean luxury — tactile engineering clarity with zero hype clichés and zero calendar dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-hydrofoil-electric-boat-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
