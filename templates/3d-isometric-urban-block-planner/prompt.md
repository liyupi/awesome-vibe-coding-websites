# 3D Isometric Urban Block Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade Three.js 3D Isometric Urban Block & Plaza Architecture Studio for [BRAND] preloaded with '[DISTRICT_NAME]' ([SITE_AREA], [UNIT_SYSTEM]). Crafted with the serene tactile aesthetic of a Copenhagen/Zurich architectural basswood-and-plaster competition model (`#F3EFE6` gallery warm linen, `#1A1D1F` drafting charcoal, `#C8623B` terracotta roof accents, `#3A6653` architectural canopy sage, `#2C4C69` canal/plaza slate), it lets urban designers interact with a calibrated 10×10 parcel masterplan grid (12×12m parcels). Features 14 procedural multi-story architectural building & civic typologies (CLT Mass-Timber Mid-Rise with balcony fins & rooftop greenhouse, European Courtyard Block, Stepped Terracotta Housing, Cantilevered Cultural Pavilion, Solar-Canopy Light Rail Stop, Pocket Birch Park, Reflecting Canal Basin, Ground-Floor Retail Arcade, Civic Library Rotunda, Urban Orchard Plaza, Pedestrian Boulevard, Timber Footbridge, Corner Brick Loft, Botanical Glasshouse). Users click/paint parcels on the 3D board to build, adjust floor count (`1–12` stories), rotate orientation, or switch 4 complete urban district presets (Nordhavn Timber Superblock, Zurich Courtyard Quarter, Kyoto Canal Precinct, Mediterranean Terraced Plaza). Includes 4 visual analysis modes (`Architectural Model`, `Basswood Monograph`, `Land-Use Zoning Colors`, `Microclimate Thermal Map`), real-time **Solar Hour (06:00–20:00) & Season (Summer / Equinox / Winter) Shadow Study** with PCFSoftShadowMap, a live **Interactive Cross-Section Clipping Plane Slider** slicing across the 3D block, synchronized 2D Zoning Plan mini-map, real-time quantitative Urbanism KPI Engine (FAR, Total GFA m², Housing Units, Permeable Green Cover %, Daylight Street Access %, Walkability Index, Urban Heat Island `Δ°C`), 50-step Undo/Redo, and true offline exports (2x Architectural Presentation Plate PNG with title legend, 2D Zoning Masterplan `.svg`, JSON district save/load, and `@media print` Urban Design Competition Brief PDF).

- Audience: Urban designers, architecture firms, real estate masterplanners, civic innovation teams, and architectural educators.
- Goal: Deliver a breathtaking competition-model 3D urbanism studio where every parcel edit immediately updates shadows, microclimate, zoning density, and visual storytelling.
- Tone: Nordic architectural competition monograph: serene materiality, razor-sharp zoning telemetry, zero video-game cartoon styling.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (urbanModel.ts, urbanMetrics.ts calculating FAR, GFA by use, housing units, green cover %, permeable runoff retention, canyon H/W sky-view ratio, walkability score & UHI delta °C, solarMath.ts computing real azimuth & altitude vector from solar hour + season latitude, buildingMeshes.ts procedural architectural massing with window mullions, timber louvers, recessed courtyards, pitched/green roofs, slender tree clusters, water shimmer & plinth bevels, scene3d.ts with renderer.localClippingEnabled for live X/Z cross-section plane slicing & damped ortho/perspective camera presets), src/presets/ (districts.ts with 4 richly composed 10x10 urban masterplans), src/store/ (urbanStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, TypologyPalette.tsx, Viewport3D.tsx, ZoningMiniMap.tsx, UrbanKpiInspector.tsx, BriefExportView.tsx), and src/exporters/ (exportDistrict.ts).
  - Make the Architectural Model finish look truly museum-grade: warm beveled basswood site plinth with north arrow compass etching, crisp thin facade window grids via CanvasTexture, rooftop greenery/solar arrays, and soft sunlight shadows sweeping smoothly across courtyards.
  - Wire real Three.js `ClippingPlane` cross-section slicing so dragging the Section Cut slider slices cleanly across buildings and reveals crisp architectural section geometry.
  - Implement full offline exports: 2x Architectural Presentation Plate PNG (compositing high-DPI 3D render + crisp serif title block, north arrow, FAR & Green Cover telemetry bar!), standalone 2D Zoning Plan `.svg`, JSON save/load, and `@media print` Competition Brief PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 districts, all 4 analysis visual modes, solar shadow scrub, section cut slider, parcel painting, and exports with zero console errors.

## Variables
- [BRAND] — Urban studio name (default: "Civitas Form"). Invented architecture & urbanism studio tool name
- [DISTRICT_NAME] — Default urban district (default: "Nordhavn Timber Superblock"). Initial loaded city block preset name
- [SITE_AREA] — Parcel block dimensions (default: "1.44 Hectares (120×120m)"). Site area badge
- [UNIT_SYSTEM] — Planning metrics label (default: "Metric (m² / FAR)"). Unit system label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-isometric-urban-block-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-isometric-urban-block-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-isometric-urban-block-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
