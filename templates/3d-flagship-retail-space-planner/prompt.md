# 3D Flagship Retail Space Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade Three.js 3D Luxury Flagship Retail & Merchandising Space Planner for [BRAND] preloaded with '[STORE_CONCEPT]' ('[FLOORPLATE]', [CURRENCY]). Framed in warm gallery travertine (`#F4F1EA`), terrazzo linen (`#EAE4D9`), architectural ink (`#171717`), warm brass spotlight accents (`#B48544`), and footfall telemetry emerald (`#266858`), it combines a sculpted Three.js architectural retail cutaway with synchronized 2D floorplan CAD and commercial retail economics: (1) 4 Curated Flagship Concepts (Milan Minimalist Apparel Gallery, Optical & Fragrance Boutique, Espresso & Ceramics Concept Store, Modular Industrial Tech Showroom) with 18 snap-grid architectural fixtures (honed travertine hero plinth, brushed-steel hanging rail, ribbed oak display table, backlit glass vitrine, sculptural stone POS monolith, curved linen banquette, draped fitting-room pavilion, sculptural ficus planter, window display podium, acoustic wall shelving); (2) Dramatic Gallery Track Spotlighting & Lighting Moods (`Morning Clerestory Daylight`, `Gallery Evening Spotlights`, `Launch Event Warm Amber`) with toggleable volumetric-look translucent spotlight cones highlighting key merchandising plinths; (3) Animated **Customer Foot-Traffic Flow Paths & Dwell-Zone Overlay** tracing glowing curved buyer trajectories from entry decompression zone through focal displays to POS checkout, identifying Dead Corners vs Golden Dwell Zones; (4) Live Retail Economics & Merchandising Telemetry Engine (SKU Facing Count, Circulation Ratio %, Decompression Clearance, Estimated Daily Visitors, Avg Basket Size, Monthly Revenue/m², and Rent-to-Revenue Health %); (5) 4 Materiality Palettes (Roman Travertine & Brushed Steel, Kyoto Cedar & Raw Plaster, Terrazzo & Smoked Oak, Matte Concrete & Brass), 50-step Undo/Redo, and offline exports (2x Gallery Render PNG, Dimensioned 2D Retail Plan `.svg`, JSON save/load, and `@media print` Landlord Lease & Buildout Proposal PDF).

- Audience: Retail architects, luxury DTC brands opening flagships, visual merchandisers, pop-up store agencies, and commercial leasing teams.
- Goal: Unite breathtaking Milan/Tokyo gallery-retail 3D materiality with actionable foot-traffic flow and sales-per-sqft commercial economics.
- Tone: Quiet architectural gallery luxury: sunlit limestone serenity, luminous track-light drama, crisp retail analytics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (retailModel.ts, retailEconomics.ts computing SKU capacity, circulation aisle %, dwell-zone score, projected monthly revenue/m², rent-to-sales %, and turnkey fit-out CapEx BOM, materialsPbr.ts procedural travertine veining, terrazzo aggregate flecks, smoked oak & raw lime plaster CanvasTextures, scene3d.ts Three.js cutaway storefront with corner glass facade, ceiling track rails with soft translucent spotlight cones, sculpted plinths/garment rails/vitrines/checkout monolith, animated glowing customer flow spline ribbons & camera presets), src/presets/ (concepts.ts with 4 full retail concepts & 18 fixtures), src/store/ (retailStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, FixtureCatalogRail.tsx, Viewport3D.tsx, FloorplanTraffic2D.tsx, EconomicsInspector.tsx, LeaseProposalView.tsx), and src/exporters/ (exportRetail.ts).
  - Open directly on the sunlit Milan Apparel Flagship in Split/3D Showcase mode showing honed limestone plinths, brushed steel racks with minimal folded garments, dramatic ceiling spotlight beams, and sleek animated customer traffic paths.
  - Implement full offline exports: 2x Studio Render PNG, 2D Retail Plan & Traffic SVG, JSON save/load, and `@media print` Commercial Lease & Buildout Proposal PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 concepts, Lighting Moods, Traffic Flow toggle, fixture placement, Economics view, and exports with zero console errors.

## Variables
- [BRAND] — Retail architecture tool (default: "GalerieForm"). Invented retail space design platform
- [STORE_CONCEPT] — Default store preset (default: "Milan Apparel Flagship"). Initial loaded retail flagship concept
- [FLOORPLATE] — Floorplate spec badge (default: "118 m² · Corner Glass Facade"). Store size & facade spec
- [CURRENCY] — Economics currency (default: "USD"). Currency code for revenue & fit-out model
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-flagship-retail-space-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-flagship-retail-space-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-flagship-retail-space-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
