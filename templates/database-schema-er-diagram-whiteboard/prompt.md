# Database Schema ER Diagram Whiteboard

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive dark-blueprint SQL entity-relationship whiteboard called [BRAND] editing `[SCHEMA_NAME]` ([ENGINE_BADGE]). Lets developers visually drag database table cards, wire and inspect foreign-key relationships via live SVG Crow's-Foot curves, add/edit columns and constraints inline, inspect live generated PostgreSQL DDL SQL, and export `.sql` or `.svg` files completely offline.

- Audience: Backend engineers, full-stack developers, database architects, and technical leads designing relational schemas.
- Goal: Make visual data modeling immediately interactive on first load with zero account walls and genuine, copy-ready PostgreSQL migration DDL output.
- Tone: Engineering blueprint clarity — dark IDE ergonomics, color-coded PK/FK semantics, razor-sharp monospace typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Build a clean PostgreSQL DDL serializer + SVG diagram exporter in src/ddlExporter.ts (downloading [EXPORT_PREFIX].sql and [EXPORT_PREFIX].svg purely via Blob URLs) and pre-populate 3 rich 5-to-6-table starter schemas (SaaS Billing, E-Commerce Orders, Collaborative Docs) in src/content.ts with localStorage persistence in src/storage.ts

## Variables
- [BRAND] — Schema workbench name (default: "SchemaForge"). Invented SQL diagramming tool brand
- [SCHEMA_NAME] — Active schema namespace (default: "saas_billing_core"). Displayed in header and SQL comments
- [STARTER_PRESET] — Default loaded schema preset (default: "SaaS Billing"). Preset active on first load
- [ENGINE_BADGE] — SQL dialect pill (default: "PostgreSQL 16 · DDL"). Displayed in toolbar badge
- [EXPORT_PREFIX] — Downloaded file name stem (default: "schemaforge_ddl"). Used for .sql and .svg downloads
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/database-schema-er-diagram-whiteboard in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/database-schema-er-diagram-whiteboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/database-schema-er-diagram-whiteboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
