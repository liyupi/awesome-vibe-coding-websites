# Sustainability ESG Impact Report Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Crisp editorial data-journalism 12-slide 16:9 sustainability and ESG impact report presentation for [BRAND], a fictional circular materials and architectural hardware company reporting [CARBON_REDUCTION] operational carbon reduction across its [FACILITY_COUNT] production sites. Grounded in alabaster linen (#F3F5F0), deep forest canopy (#18362B), sage moss (#4D7C5D), solar ochre (#C78D2C), and terracotta risk accent (#B4533C) with Fraunces + DM Sans + JetBrains Mono typography. Flows across 12 scannable 16:9 slides: (01) Impact Report Monograph Cover ([BRAND], [REPORT_TITLE], botanical geometric line-art SVG, zero calendar years); (02) Executive Materiality & Impact Thesis; (03) Headline ESG Scorecard ([CARBON_REDUCTION], 86% Renewable Electricity, 94% Packaging Circularity, 100% Tier-1 Audited Suppliers); (04) Scope 1, 2 & 3 Emissions Breakdown (clean SVG proportional bar & ring telemetry showing 8% Scope 1, 14% Scope 2, 78% Scope 3 value chain); (05) Signature Interactive Slide — Scope 1/2/3 Net-Zero Decarbonization Pathway Calculator (drag sliders for Renewable Grid Adoption 50%–100%, Fleet & Freight Electrification 20%–100%, and Recycled Feedstock Share 30%–95% to live-update an SVG Baseline vs Intervention emissions trajectory curve across Baseline → Phase I → Phase II → Phase III → Net-Zero Horizon, displaying tCO2e avoided, residual carbon offset need, and Target Achieved status badge); (06) Renewable Energy & Microgrid Transition Across Facilities; (07) Circular Packaging & Zero-Landfill Diversion Flow SVG; (08) Supply Chain Audits & Ethical Mineral Traceability; (09) Closed-Loop Water Stewardship & Watershed Recovery; (10) Workforce Equity, Safety & Living-Wage Transparency; (11) Governance Oversight & Independent Assurance Scope; (12) Open Data Appendix & Sustainability Desk ([ESG_EMAIL]) with Print-to-PDF button. Complete presenter ergonomics: Arrow/Space/Home/End keys, touch swipe, bottom progress rail, G overview grid, N speaker notes + live timer, F fullscreen, and crisp @media print 16:9 landscape PDF export.

- Audience: Sustainability leads, ESG consultants, climate-tech founders, and corporate communications teams publishing annual impact reports.
- Goal: Turn dense sustainability metrics into an inviting, verifiable editorial data-journalism deck with an interactive decarbonization modeler that brings net-zero trade-offs to life.
- Tone: Transparent, grounded, editorial, evidence-driven — serious climate journalism free of greenwashing clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all 12 slides, Scope 1/2/3 baseline emissions numbers, interactive pathway formulas, and presenter speaker notes centralized in src/content.ts.
  - Include a dedicated @media print stylesheet rendering all 12 16:9 slides cleanly one per landscape page with UI chrome hidden.

## Variables
- [BRAND] — Company name (default: "Sylva Materials"). Fictional sustainable manufacturing or materials brand
- [REPORT_TITLE] — Impact report title (default: "Circular Operations & Carbon Ledger"). 4-6 word sustainability impact report title
- [CARBON_REDUCTION] — Headline emissions reduction (default: "-42% Carbon Intensity"). Headline carbon intensity metric
- [FACILITY_COUNT] — Operational footprint (default: "6 Zero-Landfill Sites"). Facility scope summary
- [ESG_EMAIL] — Sustainability desk email (default: "impact@sylvamaterials.example"). Fictional ESG report contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/sustainability-esg-impact-report-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/sustainability-esg-impact-report-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/sustainability-esg-impact-report-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
