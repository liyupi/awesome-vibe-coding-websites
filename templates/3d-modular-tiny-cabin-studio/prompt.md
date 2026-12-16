# 3D Modular Tiny Cabin Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a breathtaking, Kinfolk-monograph-grade Three.js 3D Modular Tiny Cabin Architecture Studio for [BRAND] showcasing '[CABIN_MODEL]' ('[ORIGIN_LINE]', [CURRENCY]). Styled in warm Nordic stone linen (`#F3F0EA`), spruce charcoal (`#191E1C`), weathered Corten ember (`#B85532`), and pine sage (`#325849`), it places a richly detailed off-grid architectural timber cabin on a sculpted terrain plinth surrounded by stylized architectural evergreens, granite boulders, and a gravel arrival deck. Users customize: (1) 4 Distinct Architectural Footprints (28m² Monolith Studio, 42m² Alpine Loft A-Frame, 56m² Cantilevered Glass Pavilion, 68m² Twin-Pod Courtyard with timber breezeway); (2) Exterior Craft & Modules — 4 procedural PBR claddings (Shou Sugi Ban Charred Cedar, Raw Siberian Larch, Weathered Corten Steel, Matte Standing-Seam Zinc), Roof Geometry (Mono-Pitch Shed / Gable / Butterfly), Glazing Ratio (Standard / Panoramic Corner / Floor-to-Ceiling Curtain Wall with animated sliding terrace doors), Cantilevered Timber Deck (`None / Front / Wrap-Around + Cedar Soaking Tub!`), Rooftop Bifacial Solar Array (`0–6.4 kW`), and Wood-Burning Hearth Stove with warm glowing flue & embers; (3) **4 Atmospheric Seasonal Biomes** transforming the entire lighting rig, terrain ground material, foliage palette, and interior warm-light glow (`Alpine Golden Hour`, `Nordic Pine Snow Twilight`, `Coastal Granite Mist`, `Autumn Birch Morning`) PLUS an instant **Interior Cutaway Toggle** lifting the roof cleanly to reveal the warm birch-lined furnished interior (platform bed, compact galley, hearth, oak dining table)!; (4) **Live Building Physics & Turnkey Prefab Engine** computing Wall/Roof Thermal R-Value, Passive-House Tightness Grade, Annual Heating kWh, Solar Off-Grid Autonomy %, Crane/Transport Readiness, and Itemized Turnkey Factory + Foundation Pricing; and (5) Synchronized 2D Architectural Plan & Elevation view + Offline Exports (2x Architectural Monograph PNG, 2D Plan SVG, JSON build save/load, and `@media print` Prefab Commission Dossier PDF).

- Audience: Prefab cabin builders, glamping & boutique hospitality developers, residential architects, and land-owners commissioning off-grid retreats.
- Goal: Create an emotionally magnetic 3D architectural configurator with atmospheric lighting biomes and transparent building-physics + turnkey pricing that drives immediate buyer inquiries.
- Tone: Nordic architectural monograph: quiet warmth, poetic daylight and twilight glow, rigorous building-science telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (cabinModel.ts, buildingPhysics.ts computing exact envelope surface area, composite U-value & R-value from insulation tier & glazing %, annual heating load kWh across climate zones, rooftop solar generation kWh & autonomy %, and itemized turnkey prefab BOM, pbrMaterials.ts procedural CanvasTexture charred Shou Sugi Ban vertical planks, warm golden larch, standing-seam zinc ribs, Corten patina, birch interior plywood & snow/moss/granite terrain maps, cabinGeometry.ts constructing all 4 architectural footprints with helical steel piers, beveled timber frames, double/triple reflective glazing, sliding terrace doors, cedar deck + soaking tub, rooftop solar panels, glowing interior hearth & warm birch interior furniture, scene3d.ts with 4 biome lighting/sky/fog rigs, architectural conifer/birch trees, soft shadows, smooth roof cutaway lift animation & camera presets), src/presets/ (editions.ts), src/store/ (cabinStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, Viewport3D.tsx, FloorplanElevation2D.tsx, ConfiguratorRail.tsx, CommissionDossierView.tsx), and src/exporters/ (exportCabin.ts).
  - Open onto the iconic 56m² Charred Cedar & Glass Pavilion in Alpine Golden Hour (long warm directional sunlight raking across vertical charred timber and casting crisp pine shadows across the cantilevered cedar deck, with warm amber interior light glowing softly through the panoramic glass!).
  - Implement full offline exports: 2x Architectural Monograph PNG render (with subtle serif caption & m²/R-Value/Price strip), 2D Plan & Elevation `.svg`, JSON config save/load, and `@media print` Prefab Commission Dossier PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 cabin footprints, all 4 seasonal biomes (incl. Snow Twilight!), Interior Roof Cutaway, Sliding Glass Door toggle, and exports with zero console errors.

## Variables
- [BRAND] — Cabin studio brand (default: "FjordHus"). Invented architectural prefab cabin brand
- [CABIN_MODEL] — Default cabin series (default: "Solvik 56 Pavilion"). Initial loaded modular cabin title
- [ORIGIN_LINE] — Craft origin line (default: "Prefabricated · Nordic Timber"). Subhead craft caption
- [CURRENCY] — Commission currency (default: "USD"). Currency code for turnkey pricing
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-modular-tiny-cabin-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-modular-tiny-cabin-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-tiny-cabin-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
