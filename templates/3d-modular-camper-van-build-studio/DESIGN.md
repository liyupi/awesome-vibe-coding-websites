---
name: "3D Modular Camper Van Build Studio"
rounded: "full"
colors:
  architectural_warm_paper: "#F3EFE6"
  tactile_linen_surface: "#FAF7F1"
  draftsman_rule_stone: "#DDD5C6"
  deep_forest_pine: "#1F3B34"
  terracotta_canyon: "#C85A32"
  raw_brass_ochre: "#B5843A"
  smoked_espresso_ink: "#1E1B18"
  warm_slate_umber: "#5D554B"
typography:
  display_workshop_wordmark_section_headers_and_hero_off_grid_days_readout: { family: "Fraunces", weights: [600, 700] }
  ui_controls_carpentry_descriptions_and_navigation_tabs: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_watts_wh_energy_loads_kg_payload_mass_dimensions_and_usd_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Desktop (>=1024px) uses a full-bleed 100dvh split layout: expansive sunlit 3D studio stage (flex-1, min 60% width) paired with a crisp 420px tactile linen right configurator rail (20px inner padding, 14px card spacing, 1px stone dividers). Mobile (<1024px) stacks cleanly with a 48dvh interactive 3D stage above a smoothly scrolling 52dvh configurator sheet with 16px side margins and >=44px touch targets."
radius: "Tactile carpentry warmth: 6px on technical spec badges and slider tracks, 12px on swatch and module cards, 999px pill capsules on floating 3D stage state toggles and camera presets."
---

# 3D Modular Camper Van Build Studio — Design System

## Overview
An ultra-detailed Three.js 3D bespoke expedition camper van interior and pop-top roof cutaway configurator for [BRAND]. Set inside a sunlit warm-paper architectural studio, visitors orbit an original procedural 3D camper van with live wall cutaway, animating pop-top roof tent, opening rear barn doors, and convertible dinette-to-bed animation; customize cabinetry wood veneers (Nordic Birch, Smoked Walnut, Matte Sage), exterior overland paint, upholstery textiles, induction galley, compressor fridge, rooftop solar wattage, and lithium battery bank; analyze off-grid power autonomy days and GVWR payload weight balance in real time; enjoy subtle Web Audio wood-drawer and latch foley; and export a 2x studio PNG draftsman plate or printable architectural spec sheet.

- Audience: Overland travelers, custom camper van conversion clients, tiny-living architects, and bespoke vehicle outfitters specifying modular off-grid cabins.
- Tone: Warm architectural craft, grounded outdoor engineering, tactile Scandinavian drafting-room precision — inviting, honest, and richly detailed without cliched van-life hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Architectural Warm Paper** `#F3EFE6` — Primary sunlit studio backdrop, 3D stage background, and draftsman canvas
- **Tactile Linen Surface** `#FAF7F1` — Configurator rail panels, option cards, and floating control pills
- **Draftsman Rule Stone** `#DDD5C6` — 1px architectural hairline dividers, card outlines, and gauge tracks
- **Deep Forest Pine** `#1F3B34` — Primary brand accent for active tabs, CTA buttons, solar harvest bars, and autonomy highlights
- **Terracotta Canyon** `#C85A32` — Secondary warm overland accent for payload indicators, appliance load bars, active heat badges, and interactive accents
- **Raw Brass Ochre** `#B5843A` — Metallic hardware accent for lithium battery telemetry, timber joinery callouts, and warm LED sconce indicators
- **Smoked Espresso Ink** `#1E1B18` — Primary Fraunces headings, hero autonomy numbers, and high-contrast body text
- **Warm Slate Umber** `#5D554B` — Secondary technical descriptors, dimension labels, and chart axes (WCAG AA compliant)

## Typography
- **Display workshop wordmark, section headers, and hero off-grid days readout** — Fraunces (OFL), weights 600/700. Self-host the font files.
- **UI controls, carpentry descriptions, and navigation tabs** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular watts, Wh energy loads, kg payload mass, dimensions, and USD pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Desktop (>=1024px) uses a full-bleed 100dvh split layout: expansive sunlit 3D studio stage (flex-1, min 60% width) paired with a crisp 420px tactile linen right configurator rail (20px inner padding, 14px card spacing, 1px stone dividers). Mobile (<1024px) stacks cleanly with a 48dvh interactive 3D stage above a smoothly scrolling 52dvh configurator sheet with 16px side margins and >=44px touch targets.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D architectural camper van geometry and interior joinery, procedural 512x512 CanvasTexture PBR maps (Nordic Birch pale woodgrain, Smoked Walnut timber, Matte Sage architectural laminate, oak plank flooring, woven linen upholstery, ripstop canvas tent mesh, gridded monocrystalline solar cells, treaded all-terrain tires), crisp inline SVG power balance charts and GVWR payload arc gauge, and Lucide vector UI icons. Zero external images, HDRIs, or remote models.

## Shapes
- Border radius: Tactile carpentry warmth: 6px on technical spec badges and slider tracks, 12px on swatch and module cards, 999px pill capsules on floating 3D stage state toggles and camera presets. (token: `full`)

## Components
- Sunlit Warm-Paper 3D Camper Van Cutaway Stage & Interactive Cabin HUD (Desktop (>=1024px): Full-viewport 100dvh flex-row layout with flex-1 sunlit 3D stage on the left and a 420px tactile linen engineering rail on the right (independent vertical scroll, persistent bottom summary bar). Mobile (<1024px): Vertical split with 48dvh interactive 3D stage on top (compact brand/autonomy header top-left, Audio/Light/Export icons top-right, horizontal scrollable toggle & camera pills along bottom edge of canvas) and 52dvh configurator sheet below with zero horizontal overflow.)
- Interior Veneers, Paint & Convertible Layout Panel (Tab 1: Timber) (3-column visual veneer swatch cards showing procedural wood-tone swatches, weight delta, and price; 4-swatch horizontal exterior color row; 3-pill upholstery selector; and stacked floorplan option cards with live animated bed-conversion switch.)
- Galley, Cooling & Expedition Modules Panel (Tab 2: Modules) (Clean grouped vertical card stacks inside the tactile linen rail; each option clearly presents specs, daily Wh impact (if electrical), kg mass, and USD price in tabular JetBrains Mono.)
- Off-Grid Solar & Lithium Power Autonomy Calculator (Tab 3: Power) (Two-tier electrical hardware selectors at top, compact sun-condition segmented toggle, scrollable appliance load toggle rows with JetBrains Mono Wh/day badges, and an anchored Autonomy & 7-Day SoC SVG chart card.)
- GVWR Payload Weight Gauge & Itemized Build Ledger (Tab 4: Payload) (Top centered semicircular SVG gauge card with water/gear controls and 3-column tabular mass KPIs; below it, a clean draftsman-style ledger table with hairline stone dividers and highlighted total row.)
- Export Studio Plate Modal & Printable Architectural Build Dossier (Centered warm-linen modal (max-width 640px, 1px stone border, deep pine primary action) displaying live key spec chips, compact BOM preview, and 3 clear export action cards.)

## Do's and Don'ts
- Don't: NEVER mention or depict any real-world van, automotive, RV, solar, battery, heater, or fridge manufacturer names, grilles, emblems, or trademarks anywhere in code, 3D geometry, textures, or UI copy.
- Don't: NEVER display hardcoded calendar years (such as 2025, 2026, or 2027), copyright years, or calendar dates anywhere in the UI, build ledger, print dossier, or exported PNG plates.
- Don't: NEVER use Three.js PMREMGenerator with HalfFloatType / RoomEnvironment float render targets or load remote .hdr / .exr / .glb / image URLs from CDNs — build the warm-paper sunlit lighting rig using standard Three.js lights plus procedural CanvasTextures so headless Chromium renders crisply with zero black screens.
- Don't: NEVER load Google Fonts, CDN scripts, analytics, or external raster files; every font, icon, surface texture, and Web Audio foley sound must be local or synthesized in code.
- Don't: NEVER render generic untextured rectangular boxes for the camper van or interior — sculpt realistic rounded van bodywork, flared wheel arches, treaded tires, hinged pop-top tent walls, opening rear doors, recessed sink/faucet, induction stove, slatted ceiling, cushions, rooftop solar panels, and battery bank.
- Don't: NEVER autoplay Web Audio on load; initialize AudioContext strictly on user gesture and provide an always-visible Audio mute/unmute toggle.
- Don't: NEVER emit source maps in dist/ (set build.sourcemap: false) or exceed 20 MB total dist/ size; use Vite base: './'.
- Don't: NEVER leave horizontal overflow, clipped HUD pills, or sub-44px touch targets at 1440x900 desktop or 390x844 mobile viewports.
- Don't: NEVER hide elements behind opacity: 0 or clip-path IntersectionObserver reveal traps; every view must render bright and interactive immediately on load.
- Don't: NEVER mention VibeFather or any third-party template site inside the built app except the optional [CREDIT] footer link.

## Motion
- Smooth cubic-eased camera preset transitions (0.85s) across Cutaway 3/4, Pop-Top Loft, Galley & Cabin, Rear Garage, and Top Floorplan angles
- Hinged kinematic pop-top roof elevation smoothly lifting the wedge roof shell to 28 degrees while stretching canvas walls and opening screened loft windows
- Synchronized rear barn-door dual-hinge swing animation (0 to 135 degrees) revealing the slide-out gear garage and illuminated LiFePO4 battery bank
- Smooth convertible dinette-to-bed transformation lowering the timber dining table onto bench cleats and sliding woven cushions into a flush sleeping platform
- Seamless cutaway shell cross-fade smoothly revealing or enclosing the starboard cabin wall, plus full prefers-reduced-motion fallback to crisp instant states

## Imagery
100% procedural Three.js 3D architectural camper van geometry and interior joinery, procedural 512x512 CanvasTexture PBR maps (Nordic Birch pale woodgrain, Smoked Walnut timber, Matte Sage architectural laminate, oak plank flooring, woven linen upholstery, ripstop canvas tent mesh, gridded monocrystalline solar cells, treaded all-terrain tires), crisp inline SVG power balance charts and GVWR payload arc gauge, and Lucide vector UI icons. Zero external images, HDRIs, or remote models.

## Tone
Warm architectural craft, grounded outdoor engineering, tactile Scandinavian drafting-room precision — inviting, honest, and richly detailed without cliched van-life hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-camper-van-build-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
