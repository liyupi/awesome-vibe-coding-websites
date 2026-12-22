# Data Warehouse DAG Lineage Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-crisp, staff-engineer-grade Data Warehouse Pipeline DAG & Column-Level Lineage Studio for [BRAND] preloaded with '[PIPELINE_NAME]' ('[WAREHOUSE_STATS]', [CURRENCY]). Framed in deep data-console graphite (`#0C1017`), elevated model cards (`#141A24`), tier accents (Source Amber, Staging Sky, Intermediate Indigo, Mart Emerald, BI Rose), glowing cyan active column-lineage wires, and crimson blast-radius alerts — PLUS a toggleable Clean Light Documentation Theme! Features: (1) Interactive Pan/Zoom 5-Tier Warehouse DAG Canvas organizing 14–18 structured models cleanly across 5 aligned architectural columns (`01 Raw Sources`, `02 Staging`, `03 Intermediate`, `04 Analytics Marts`, `05 BI Dashboards`); each model card displays its materialization badge (`RAW`, `VIEW`, `INCR`, `TABLE`, `DASH`), Freshness SLA dot (`Fresh · 4m` / `Warning · 42m`), Monthly Query Spend `$`, Test Pass pill (`8/8`), and interactive expandable **Column Schema List** with data types (`uuid`, `numeric`, `timestamp`, `varchar`) and lineage port handles; (2) **True Column-Level Upstream & Downstream Tracer** — click ANY column (e.g. `mart_arr_monthly.net_expansion_usd`) and the engine traverses the real column-dependency graph, dimming unrelated nodes while illuminating exact upstream source columns and downstream executive dashboard metrics with glowing directed Bezier paths and transformation expression badges (`SUM(delta)`, `COALESCE`, `JOIN`); (3) **Interactive Schema-Change Blast-Radius Simulator** — toggle `⚡ Simulate Breaking Change` on any column (`Drop Column` or `Change Type numeric → text`) to compute live downstream impact: Affected Models count, Broken Executive BI Dashboards, Impacted Teams, and a prioritized Migration Checklist; (4) **Docked Model Inspector & SQL CTE Drawer** — 4 crisp tabs: `SQL Definition` (syntax-highlighted multi-CTE SQL with highlighted active column references), `Column Lineage Table` (exact upstream -> transform -> downstream mapping), `Data Quality & Freshness` (automated test suite `not_null`, `unique`, `accepted_values`, `freshness` + latency sparkline), and `Sample Rows` (realistic preview records with zero calendar years, using relative `T-1d` / `Cycle 14` timestamps); (5) **Add Model / Edit Lineage Mode + Live Cost & SLA Ops Overview** (bar chart ranking most expensive SQL models and slowest incremental runs); (6) 4 Complete Production Data Stacks (SaaS Revenue & Churn Lakehouse, E-Commerce Attribution & Inventory Mart, Fintech Ledger & Fraud Pipeline, AI Telemetry & Eval Warehouse); and (7) True Offline Exports (Complete DAG Vector `.svg`, Bundled SQL Models `.sql`, Mermaid `flowchart LR` `.mmd`, JSON lineage graph save/load, and `@media print` Data Architecture RFC).

- Audience: Analytics engineers, data platform engineers, staff backend developers, BI leads, and data startup founders.
- Goal: Deliver a shockingly authentic column-level data lineage & blast-radius observability IDE that solves real warehouse engineering pain right in the browser.
- Tone: Modern data-platform craft: razor-sharp dark-console hierarchy, luminous lineage tracing, authentic SQL engineering.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 13+ modular TypeScript files across src/engine/ (lineageTypes.ts, lineageGraph.ts real BFS upstream & downstream model + column-level graph traversal, blastRadius.ts computing impacted models, broken BI KPIs, severity score & migration checklist, exporters.ts generating valid Mermaid LR, bundled SQL models & crisp vector DAG SVG), src/presets/ (warehouses.ts with 4 richly authored 14–16 model data pipelines with authentic multi-CTE SQL, real column-to-column edge mappings, tests, compute costs & zero calendar dates), src/store/ (dagStore.ts), src/components/ (TopBar.tsx, ModelTreeSidebar.tsx, LineageDagCanvas.tsx, SqlInspectorDrawer.tsx, CostSlaOpsView.tsx, BlastRadiusBanner.tsx), and src/exporters/ (exportDag.ts).
  - Open directly with a signature column ALREADY actively traced (e.g. `mart_arr_monthly.net_expansion_usd`) so frame 1 immediately showcases glowing cyan column-to-column Bezier lineage paths flowing cleanly across all 5 tiers from Raw Sources straight into Executive BI Dashboards with zero node collisions!
  - Make nodes draggable on the infinite pan/zoom canvas with smooth SVG cubic-Bezier path recalculation, Search/Filter by model/column/tag, and instant Zoom-to-Fit.
  - Implement full offline exports: DAG Vector `.svg`, Bundled SQL `.sql`, Mermaid `.mmd`, JSON save/load, and `@media print` Lineage RFC.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 data stacks, column-level lineage click tracing, Breaking Schema Blast-Radius simulation, SQL CTE drawer, Cost/SLA Ops view, Light/Dark mode, and exports with zero console errors.

## Variables
- [BRAND] — Data platform name (default: "LineageOS"). Invented data lineage studio brand
- [PIPELINE_NAME] — Default warehouse stack (default: "SaaS Revenue Lakehouse"). Initial loaded DAG architecture
- [WAREHOUSE_STATS] — Pipeline scale badge (default: "16 Models · 142 Columns"). Summary scale badge
- [CURRENCY] — Compute cost currency (default: "USD"). Currency for monthly query cost attribution
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/data-warehouse-dag-lineage-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/data-warehouse-dag-lineage-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/data-warehouse-dag-lineage-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
