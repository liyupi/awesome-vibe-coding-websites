# 3D Custom Kitchen Cabinetry Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-deep, museum-grade 3D Custom Kitchen & Cabinetry Architecture Studio for [BRAND] preloaded with '[PROJECT_NAME]' ([UNIT_SYSTEM], [CURRENCY]). Framed in warm Copenhagen limewash plaster, architectural ink, smoked oak, and brushed bronze, the workbench combines four tightly synchronized views: Split Studio (Three.js 3D + 2D Plan/Elevation CAD), Full 3D Showroom, Full 2D Architectural Blueprint (Plan + Wall Elevation toggle), and Contractor BOM & Rough-In Spec. Users customize 4 full room layouts (Copenhagen Island Pavilion, Milan Galley Loft, Kyoto Cedar L-Kitchen, Nordic U-Shape Atelier), place/swap/rotate/duplicate 18 modular cabinetry & appliance SKUs (base drawer banks, induction range + sculptural stone hood, integrated paneled fridge tower, fluted tall pantry, apron-front sink base, waterfall stone island with barstools, wall uppers, open oak shelving, wine column), toggle animated drawers & cabinet doors open/closed, switch 5 cabinet door styles (Slab, Fluted Reed, Shaker, Recessed Pull, Framed Glass), 5 countertop stones, and 4 hardware finishes, scrub solar hour (07:00–22:00) with automatic dusk under-cabinet LED illumination, monitor real-time NKBA work-triangle distance & clearance compliance, and export 2x PNG renders, dimensioned SVG blueprints, JSON project files, and printable contractor spec PDFs.

- Audience: Kitchen showrooms, residential architects, custom millwork studios, interior designers, and homeowners planning high-end renovations.
- Goal: Deliver a flagship browser-native architectural kitchen studio with commercial configurator polish, deep procedural 3D materiality, real ergonomic validation, and production-ready exports.
- Tone: Scandinavian architectural monograph clarity, tactile millwork precision, calm luxury, zero generic SaaS decoration.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all assets resolve cleanly in any subpath and zero .map files leak.
  - Import pure-Latin @fontsource/cormorant-garamond (500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (kitchenModel.ts, nkbaValidator.ts, materialsPbr.ts, scene3d.ts), src/presets/ (layouts.ts, catalog.ts), src/store/ (studioStore.ts with 50-step undo/redo & localStorage), src/components/ (TopBar.tsx, CatalogRail.tsx, Viewport3D.tsx, Blueprint2D.tsx, ElevationCAD.tsx, InspectorPanel.tsx, BomSpecView.tsx, ShortcutsModal.tsx), and src/exporters/ (exportKitchen.ts).
  - In src/engine/materialsPbr.ts, procedurally generate high-resolution HTML5 CanvasTexture albedo + bump + roughness maps for rift-cut Nordic oak, fluted smoked walnut, honed veined travertine, Calacatta viola marble, terrazzo, matte ceramic zellige backsplash, herringbone oak flooring, and brushed unlacquered brass.
  - In src/engine/scene3d.ts, construct detailed multi-part Three.js architectural meshes (recessed toe-kicks, framed doors with milled vertical fluting or brass pulls, waterfall mitered island overhangs, gooseneck brass faucet, induction cooktop burners with glowing rings, sculptural plaster range hood, ribbed glass pendant globes, clerestory sunlight window shafts) with PCFSoftShadowMap, smooth damped camera presets (Architectural Hero, Island Perspective, Front Elevation, Top Plan), raycast click-to-select, and smooth spring animation opening/closing cabinet doors and drawers.
  - In src/engine/nkbaValidator.ts, compute live Sink-Cooktop-Fridge work triangle leg lengths, total perimeter, aisle clearances (flagging <1050mm bottlenecks), counter landing zones, and itemized millwork + stone + hardware + appliance BOM with electrical/plumbing rough-in counts.
  - In src/components/Blueprint2D.tsx and ElevationCAD.tsx, render crisp architectural SVG CAD plans and wall elevations with exterior millimeter/imperial dimension chains, door swing arcs, live green/amber work-triangle overlay, snap-to-100mm drag/rotate editing, and zoom/pan.
  - Implement full offline exports in src/exporters/exportKitchen.ts: 2x studio PNG render, standalone dimensioned SVG blueprint (plan + elevation), JSON project save/load, and clean @media print contractor proposal & BOM specification sheet.
  - Run thorough Playwright self-verification across 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion, clicking view modes, layouts, door-open animation, material swatches, solar scrub, and exports with zero console errors or horizontal overflow.

## Variables
- [BRAND] — Studio brand name (default: "Køkken Atelier"). Invented architectural kitchen studio name
- [PROJECT_NAME] — Default project title (default: "Sunlit Copenhagen Pavilion"). Initial loaded kitchen layout name
- [UNIT_SYSTEM] — Measurement system (default: "Metric (mm)"). Default architectural measurement system
- [CURRENCY] — BOM currency code (default: "USD"). Currency code for contractor BOM pricing
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-custom-kitchen-cabinetry-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-custom-kitchen-cabinetry-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-custom-kitchen-cabinetry-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
