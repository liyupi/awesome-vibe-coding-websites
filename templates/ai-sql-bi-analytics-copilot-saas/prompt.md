# AI SQL BI Analytics Copilot SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a high-conversion precision dark commercial SaaS landing page for [BRAND], an AI natural-language SQL and live executive BI dashboard copilot powered by [SEMANTIC_ENGINE] and zero-copy [PRIMARY_WAREHOUSE] connectivity. The centerpiece above the fold is a live interactive AI SQL and BI workbench where visitors choose sample executive questions or enter custom queries, watch syntax-highlighted SQL generate instantly with dialect switching and schema lineage, inspect live switchable SVG charts, sortable tables with local CSV download, and executive briefs, then explore governed semantic definitions, a fictional cloud warehouse connector grid, and interactive team pricing.

- Audience: Data teams, analytics engineers, SaaS founders, finance leads, and product managers evaluating an AI SQL and self-serve BI platform.
- Goal: Prove analytical accuracy and speed within five seconds via a tactile, interactive SQL-to-BI hero workbench, converting technical and executive buyers into sandbox workspace signups.
- Tone: Calm, razor-sharp, trustworthy, and engineering-led—like a modern dark IDE fused with an executive boardroom analytics suite.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so static output runs cleanly from any nested path with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them to font-display, font-sans, and font-mono in tailwind.config.js.
  - Centralize all brand variables, 5 pre-built analytical scenarios (questions, multi-dialect SQL strings, chart datasets, table rows, executive takeaways, schema lineage nodes), semantic metrics, fictional warehouse connectors, pricing tiers, and FAQ entries in src/content.ts.
  - Implement a lightweight zero-dependency SQL syntax tokenizer in src/lib/sqlHighlight.ts so keywords, functions, table aliases, strings, numbers, and comments render with crisp semantic color tokens without external highlighters.
  - Use tabular-nums on all KPI cards, execution latency readouts, pricing estimates, and data table numbers; apply overflow-x: clip on html/body and ensure 0px horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Variables
- [BRAND] — AI analytics SaaS brand name (default: "QueryMint"). Fictional AI SQL and executive BI copilot product name.
- [PRODUCT_TAGLINE] — Hero value proposition line (default: "Ask your warehouse in plain English. Ship verified SQL and live board charts in seconds."). Concise one-sentence hero subtitle explaining the product.
- [PRIMARY_WAREHOUSE] — Featured cloud data warehouse name (default: "GlacierDB Cloud"). Fictional zero-copy cloud warehouse connector name.
- [SEMANTIC_ENGINE] — Semantic metric governance layer name (default: "MintGraph Semantic Layer"). Fictional metric governance engine preventing AI SQL hallucinations.
- [CONTACT_EMAIL] — Workspace contact email (default: "hello@querymint.example"). Fictional placeholder contact email displayed in modal and footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-sql-bi-analytics-copilot-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-sql-bi-analytics-copilot-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-sql-bi-analytics-copilot-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
