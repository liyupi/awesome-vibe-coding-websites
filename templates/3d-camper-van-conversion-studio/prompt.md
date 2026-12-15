# 3D Camper Van Conversion Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-complex, industrial-design-grade 3D Camper Van Conversion & Off-Grid Upfitter Studio for [BRAND] preloaded with '[BUILD_TITLE]' ([WHEELBASE_CLASS], [CURRENCY]). Framed in warm topographic parchment, expedition olive, anodized titanium, and campfire terracotta, it unites four synchronized modes: Split Studio (Three.js 3D Cutaway + 2D Plan & Weight CoG Overlay), Full 3D Cutaway Showroom, Off-Grid Electrical & Water Autonomy Lab, and Upfitter BOM & Build Spec. Users choose between 3 generic wheelbase shells (Compact 144WB, Long 170WB, Extended 170EXT), toggle Exterior Cutaway (Full Shell / Side Cutaway / Open Interior + animated rear barn doors & deployable side awning), place/swap/rotate 20 snap-grid interior & roof modules (fixed platform bed, convertible dinette, cedar-slat ceiling, induction galley with walnut butcher block, 85L fridge, compact wet-bath shower, 400Ah–800Ah LiFePO4 battery bank, 400W–800W roof solar array, 120L wheel-well water tank, diesel cabin heater, gear garage slide-out), monitor live Front/Rear/Left/Right axle weight distribution vs GVWR limit with a real 2D Center-of-Gravity crosshair, simulate daily Wh appliance consumption vs solar + alternator charging across Sun/Cloudy/Winter profiles, switch 4 material palettes (Baltic Birch & Felt, Charred Cedar & Matte Black, Desert Bamboo & Brass, Alpine Aluminum & Wool), and export 2x PNG renders, dimensioned 2D SVG plans, JSON configs, and printable Upfitter Build Sheets.

- Audience: Custom camper van upfitters, DIY overland builders, outdoor gear brands, and adventure vehicle buyers.
- Goal: Combine jaw-dropping Three.js cutaway industrial design with genuine weight-balance and off-grid electrical engineering calculators that make buyers feel ready to commission a build.
- Tone: Outdoor architectural precision, Nordic expedition craft, clean technical telemetry, zero clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ TypeScript modules across src/engine/ (vanModel.ts, physicsCoG.ts calculating exact front/rear/L/R axle loads & GVWR safety margin from every module's kg mass and xyz centroid, powerWaterSim.ts modeling 24h Wh battery SOC curve, solar irradiance by season, alternator drive hours & freshwater days, materialsPbr.ts procedural birch/walnut/felt/diamond-plate/solar-cell CanvasTextures, scene3d.ts), src/presets/ (builds.ts with 4 full expedition builds & 20 catalog modules), src/store/ (vanStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, ModuleCatalog.tsx, Viewport3D.tsx, BlueprintCoG2D.tsx, ElectricalWaterLab.tsx, InspectorPanel.tsx, BuildSheetView.tsx), and src/exporters/ (exportVan.ts).
  - In src/engine/scene3d.ts, build a sleek sculpted generic high-roof expedition van chassis (wheel arches, all-terrain tires with tread ribs, front cab seats, roof rack with monocrystalline solar panels, rear ladder, side awning, hinged rear doors) with crisp cutaway clipping/hiding of the driver/passenger wall and roof so the furnished wood-slatted interior, butcher-block galley, woven mattress, battery locker, and warm LED puck lights look museum-grade on frame 1.
  - In src/components/BlueprintCoG2D.tsx, render an interactive 2D overhead van floorplan showing wheel wells, front cab, draggable snap modules, exterior mm dimensions, AND a live calculated Center-of-Gravity reticle shifting dynamically as modules move.
  - In src/components/ElectricalWaterLab.tsx, render a live 24-hour State-of-Charge (%) SVG area chart + solar/alternator/appliance Wh waterfall breakdown + interactive appliance usage sliders (Induction, Fridge, Starlink-style Sat Dish, Heater, Laptop, Roof Fan) and Days-of-Autonomy readout.
  - Implement offline exports: 2x studio PNG render, dimensioned 2D SVG van plan with CoG marker, JSON build save/load, and printable @media print Upfitter Build Sheet & BOM.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across cutaway modes, rear-door animation, module placement, Electrical Lab, and exports with zero console errors.

## Variables
- [BRAND] — Upfitter studio name (default: "Vandra Upfitters"). Invented overland conversion brand
- [BUILD_TITLE] — Default build name (default: "170WB Nordic Expedition"). Initial loaded van layout name
- [WHEELBASE_CLASS] — Chassis wheelbase label (default: "Long 170WB High-Roof"). Generic van wheelbase class (no automaker brands)
- [CURRENCY] — Build sheet currency (default: "USD"). Currency code for BOM pricing
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-camper-van-conversion-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-camper-van-conversion-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-camper-van-conversion-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
