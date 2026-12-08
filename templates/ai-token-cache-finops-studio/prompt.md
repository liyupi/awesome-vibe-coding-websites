# AI Token Cache FinOps Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp daylight Swiss AI token-cost, prompt-caching & GPU-breakeven FinOps workbench ([BRAND], default workload '[WORKLOAD_PRESET]', '[SEAT_PRICE]', '[FINOPS_BADGE]'). Models multi-turn cache hit rates, input/output token skew, async batch 50% savings, and SaaS gross margins across 4 editable generic model tiers with live stacked cost SVGs, GPU breakeven curves, and CSV export.

- Audience: AI startup founders, CTOs, FinOps leads, and product managers pricing AI-native SaaS tiers and agent workflows.
- Goal: Expose the true unit economics of prompt caching, output token inflation, and dedicated GPU break-even thresholds with instant transparent spreadsheet-grade math.
- Tone: Daylight Swiss institutional FinOps — crisp tabular numbers, clear emerald cache savings, surgical margin warnings, and zero dark AI hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement exact transparent token-billing math (`src/lib/tokenFinopsMath.ts`): uncached input tokens × inputRate + cached read tokens × (inputRate × (1 - cacheDiscount)) + output tokens × outputRate (halved when Async Batch 50% enabled), plus dedicated GPU cluster monthly reservation cost ($/hr × 730 × replicas required for peak TPS) solving exact daily-request breakeven intersection.
  - Persist saved scenarios in localStorage and provide real one-click CSV budget sheet download (`Blob`) + Copy Executive Markdown Table.

## Variables
- [BRAND] — AI FinOps console name (default: "TokenMargin"). Invented Swiss AI FinOps brand
- [BRAND_SLUG] — Lowercase domain handle (default: "tokenmargin"). Used in exported CSV filename
- [WORKLOAD_PRESET] — Initial workload archetype label (default: "RAG Support Copilot · 8K Context · 78% Cache Hit"). Preloaded FinOps scenario
- [SEAT_PRICE] — Reference SaaS seat pricing note (default: "$25 / Paid User · Target 75% Gross Margin"). Unit-economics benchmark
- [FINOPS_BADGE] — Capability summary badge (default: "Cache Read Math · Batch 50% · GPU Breakeven"). Top toolbar badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-token-cache-finops-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-token-cache-finops-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-token-cache-finops-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
