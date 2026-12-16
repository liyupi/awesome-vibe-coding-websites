# 3D Residential Solar Roof Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-polished, high-converting Three.js 3D Residential Solar & Home Battery Roof Planner for [BRAND] preloaded with '[SITE_LABEL]' ('[LATITUDE_ZONE]', [CURRENCY]). Styled in crisp sunlit architectural alabaster (`#F5F6F3`), sage-stone panels (`#ECEEE9`), deep slate ink (`#141A21`), solar harvest gold (`#D97706`), clean-energy emerald (`#059669`), and utility-bill slate, it merges an interactive Three.js architectural residence with genuine solar-geometry and 25-year ROI physics: (1) 4 Architectural Home & Roof Topologies (`Modern Gable Residence`, `Split-Shed Architectural Home`, `Mediterranean Hip Villa`, `Twin-Wing Courtyard House`) with editable Roof Pitch (`15°–45°`), Building Compass Azimuth (`0°–360°` rotating the house relative to a visible North/East/South/West compass ring!), Obstruction toggles (`Chimney`, `Skylights`, `Shade Oak Tree`), and sleek dark slate/standing-seam roof textures; (2) **Interactive 3D Roof Solar Panel Array** — click directly on ANY roof slot to add/remove individual 440W all-black monocrystalline panels (rendered with crisp metallic silver cell gridlines & anodized mounting rails!), click **`⚡ Auto-Pack Max Array`** or **`Optimize Unshaded Only`**, and toggle **Solar Irradiance Heatmap Overlay** tinting roof planes & panels by cosine incidence + tree shade factor!; (3) **Real 3D Celestial Sun-Path Arc & 12-Month Shadow Casting** — scrub **Solar Hour (`06:00–19:30`)** and **Season/Month (`Winter Solstice` / `Equinox` / `Summer Solstice` or `Month 1–12`)** watching a glowing 3D sun orb travel along its translucent sky-dome arc while real directional shadows from the chimney and shade tree sweep across the solar array!; (4) **Genuine Energy & 25-Year Homeowner Financial Engine** — interactive Household Monthly Utility Bill (`$80–$650`), Electricity Tariff (`$/kWh`), Utility Inflation (`%/yr`), Home Battery Bank (`0 / 13.5 / 27 / 40.5 kWh` rendered visibly as sleek wall-mounted battery modules on the exterior garage wall!), and Cash vs Solar Loan toggle, dynamically driving 5 Executive KPIs (`System Size kW`, `Annual Generation kWh`, `Energy Offset %`, `Estimated Payback Yr`, `25-Year Net Savings $`) + two crisp interactive SVG charts (**Monthly Solar Yield vs Household Load** and **25-Year Cumulative Cashflow & Break-Even Curve**) + Outage Backup Hours readout!; and (5) True Offline Exports (2x Aerial Annotated Proposal PNG, 2D Roof Layout `.svg`, JSON project save/load, and `@media print` Homeowner Solar Proposal PDF).

- Audience: Solar installation companies, clean-tech SaaS startups, home-energy architects, real estate developers, and eco-conscious homeowners.
- Goal: Deliver an unmistakable lead-converting clean-tech 3D workbench combining tactile architectural beauty, real seasonal shadow physics, and crystal-clear 25-year savings math.
- Tone: Nordic clean-tech architecture: sunlit clarity, trustworthy energy math, zero loud gimmicks.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (solarModel.ts, sunPhysics.ts real solar declination, altitude & azimuth equations by latitude/day-of-year/hour + roof plane cosine incidence factor + geometric tree/chimney shadow loss model, financeEngine.ts computing 12-month kWh yield, self-consumption % boosted by battery kWh, outage backup hours, gross/net system cost, payback year & 25-year cumulative savings with 0.5%/yr panel degradation, materialsPbr.ts procedural monocrystalline solar cell grid, slate roof & warm timber siding CanvasTextures, scene3d.ts Three.js modern architectural house on landscaped plinth with compass ring, visible exterior wall-mounted battery packs, clickable roof panel grid, glowing 3D celestial sun arc & orb, shade tree casting PCFSoftShadowMap shadows & camera presets Aerial 3/4, Roof Top, Sun-Path Low, Street View), src/presets/ (homes.ts with 4 full architectural residences), src/store/ (solarStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, Viewport3D.tsx, RoofControlRail.tsx, YieldRoiDeck.tsx, ProposalReportView.tsx), and src/exporters/ (exportSolar.ts).
  - Open directly onto the sunlit Modern Gable Residence with 22 crisp monocrystalline roof panels installed, the translucent golden 3D sun-path arc visible overhead, soft late-morning tree shadows across the lawn, and the live System Size / Annual kWh / 25-Year Savings KPI strip immediately legible.
  - Implement full offline exports: 2x Aerial Proposal PNG (with crisp title & kW / Payback / 25Y Savings footer), 2D Roof Array `.svg`, JSON save/load, and `@media print` Homeowner Solar & Battery Proposal PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 house styles, clicking roof panels on/off, Auto-Pack, scrubbing Solar Hour & Season, Irradiance Heatmap, Battery sizing, and exports with zero console errors.

## Variables
- [BRAND] — Solar platform name (default: "HelioRoof"). Invented residential solar planner brand
- [SITE_LABEL] — Default residence title (default: "Hillcrest Modern Gable"). Initial loaded home & roof preset
- [LATITUDE_ZONE] — Solar climate latitude badge (default: "37.8° N · Temperate Sun"). Latitude & sun climate zone label
- [CURRENCY] — ROI currency code (default: "USD"). Currency code for 25-year financial model
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-residential-solar-roof-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-residential-solar-roof-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-residential-solar-roof-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
