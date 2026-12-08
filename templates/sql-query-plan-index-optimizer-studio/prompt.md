# SQL Query Plan Index Optimizer Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss developer workbench for [BRAND] ('[WORKSPACE]', '[SCHEMA_TAG]') that visualizes PostgreSQL EXPLAIN ANALYZE execution trees, pinpoints sequential scans, sort spills, and row-estimate miscalculations, simulates candidate indexes live, and exports safe concurrent migration DDL.

- Audience: Backend engineers, staff infrastructure architects, database reliability engineers (DBREs), and SaaS founders debugging slow production SQL queries.
- Goal: Turn dense, hard-to-read EXPLAIN ANALYZE text dumps into an instantaneous visual diagnosis and actionable, zero-downtime `CREATE INDEX CONCURRENTLY` recommendation.
- Tone: Daylight Swiss engineering precision — razor-sharp hairlines, zero visual clutter, authoritative tabular metrics, and immediate developer ergonomics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement a deterministic client-side PostgreSQL EXPLAIN ANALYZE node model & interactive parser supporting both built-in slow-query scenarios and custom pasted EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) or text plans.

## Variables
- [BRAND] — SQL optimizer workbench name (default: "PlanLens DB"). Invented developer tool brand
- [WORKSPACE] — Target database cluster badge (default: "core-commerce-ro · PG 16.4"). Cluster & engine badge in top bar
- [SCHEMA_TAG] — Database workload tag (default: "HIGH-THROUGHPUT OLTP"). Technical workload label
- [DEFAULT_QUERY] — Initial loaded slow-query scenario (default: "Multi-Tenant Order Ledger Seq Scan"). Selected preset scenario title
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/sql-query-plan-index-optimizer-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/sql-query-plan-index-optimizer-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/sql-query-plan-index-optimizer-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
