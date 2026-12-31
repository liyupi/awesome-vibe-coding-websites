# SQL & ER Schema Visualizer Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a high-utility, zero-backend browser SQL and Entity-Relationship (ER) schema visualizer studio for [TARGET_AUDIENCE]. It opens directly into a sleek dark obsidian dot-matrix infinite canvas preloaded with three complete production relational schemas (defaulting to [DEFAULT_WORKSPACE]), featuring draggable table cards, auto-routed crow's-foot foreign-key curves, inline column/index/enum editing, live schema linting, real-time bidirectional PostgreSQL DDL / Drizzle TypeScript / Prisma code generation, SQL DDL import parsing, and offline vector SVG, 2x PNG, and code file export with automatic localStorage persistence.

- Audience: Full-stack developers, database architects, staff engineers, and technical founders designing relational data models prior to writing production migrations.
- Goal: Enable instant visual schema modeling, structural quality linting, bidirectional SQL/ORM code generation, and shareable diagram export entirely inside the browser with zero server dependencies.
- Tone: Precision dark developer-tool craftsmanship: crisp, quiet, engineering-first, dense yet uncluttered, zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so static assets resolve under any subpath and zero source maps ship in dist/.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: display ('Space Grotesk'), sans ('Inter'), and mono ('JetBrains Mono'), plus custom obsidian surface colors and subtle glow box-shadows.
  - Keep all editable copy, brand metadata, preloaded schema presets, sample SQL import snippets, and UI labels centralized in one clean src/content.ts file so changing [BRAND] or presets requires editing only that file.
  - Organize pure deterministic logic cleanly under src/lib/: schemaTypes.ts (data structures), codegen.ts (PostgreSQL DDL, Drizzle TS, Prisma generators + syntax tokenizer), sqlParser.ts (client-side CREATE TABLE / ALTER TABLE / ENUM SQL importer), linter.ts (real-time schema lint rules engine), autoLayout.ts (topological layered layout solver), and exporter.ts (standalone SVG serializer and untainted 2x HiDPI PNG renderer).
  - Persist workspace state to localStorage under a key derived from [BRAND_SLUG] (for example, <BRAND_SLUG>:workspace:v1) with an explicit Reset to Preset control and full undo/redo history stack (up to 40 snapshots).
  - Respect prefers-reduced-motion across all canvas transitions, curve pulse effects, and panel animations.

## Variables
- [BRAND] — Studio brand name (default: "SchemaForge Canvas"). Fictional developer tool name displayed in the top bar and page title.
- [BRAND_SLUG] — URL and storage slug (default: "schemaforge-canvas"). Lowercase hyphenated slug used for exported filenames and localStorage keys.
- [DEFAULT_WORKSPACE] — Primary preloaded schema preset (default: "SaaS Billing"). Name of the first active schema loaded on initial render.
- [TARGET_AUDIENCE] — Primary user role (default: "backend engineers and technical founders"). Describes who the schema studio is built for.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/sql-er-schema-visualizer-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-sql-er-schema-visualizer-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-sql-er-schema-visualizer-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
