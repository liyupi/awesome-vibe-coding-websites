# Postgres Migration Lock Analyzer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp daylight Swiss Postgres DDL migration lock analyzer ([BRAND], target '[DB_TARGET]', sample '[DEFAULT_MIGRATION]', policy '[GUARD_POLICY]'). Analyzes multi-statement Postgres SQL migrations client-side, reveals exact lock modes and lock-queue cascading outages on an interactive SVG timeline, and generates ready-to-deploy multi-step zero-downtime SQL rewrites.

- Audience: Backend engineers, staff infrastructure architects, DBAs, and SaaS engineering leads running high-traffic PostgreSQL clusters.
- Goal: Prevent accidental production downtime from blocking DDL locks by visualizing lock-queue contention mechanics and handing engineers copy-ready safe SQL rewrites in seconds.
- Tone: Authoritative Swiss systems-engineering clarity — crisp alabaster canvas, surgical crimson/emerald risk semantics, monospace SQL precision, and zero dark-neon fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a deterministic client-side Postgres DDL static analyzer (`src/lib/ddlAnalyzer.ts`) supporting at least 8 real Postgres lock hazards (`CREATE INDEX` missing `CONCURRENTLY`, `ALTER TABLE ... ALTER COLUMN TYPE` full rewrite, `ADD COLUMN ... NOT NULL` with volatile default or missing default, `ADD CONSTRAINT ... FOREIGN KEY` missing `NOT VALID`, `ADD CHECK` missing `NOT VALID`, `SET NOT NULL` without prior check constraint, missing `SET lock_timeout`, and multi-DDL inside explicit `BEGIN/COMMIT` holding locks across statements).
  - Persist saved audit runs in localStorage and provide real one-click Copy Safe SQL and Download `.sql` migration file export.

## Variables
- [BRAND] — Postgres lock analyzer app name (default: "LockGuard"). Invented Swiss DevOps tool brand
- [BRAND_SLUG] — Lowercase domain handle (default: "lockguard"). Used in exported SQL filename
- [DB_TARGET] — Cluster profile header label (default: "PostgreSQL 16 · Orders Primary (64M rows)"). Target cluster telemetry tag
- [DEFAULT_MIGRATION] — Preloaded SQL migration filename (default: "0038_orders_customer_fk_and_idx.sql"). Shown in SQL editor tab
- [GUARD_POLICY] — Active safety policy rule (default: "lock_timeout = 2000ms · Strict Zero-Downtime"). Policy badge in top bar
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/postgres-migration-lock-analyzer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/postgres-migration-lock-analyzer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/postgres-migration-lock-analyzer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
