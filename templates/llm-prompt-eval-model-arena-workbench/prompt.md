# LLM Prompt Eval Model Arena Workbench

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-density Swiss light-mode LLM evaluation and model arena workbench for [BRAND] inspecting run '[EXPERIMENT_ID]' ([SUITE_COUNT], '[PASS_DELTA]'). Pairs an interactive per-case rubric scoring matrix with a clickable JSON/Token Diff inspection drawer, SVG Cost-vs-Latency Pareto scatter plot, simulated re-run sweep, and real CSV/JSON export.

- Audience: AI engineers, ML platform teams, prompt engineers, and B2B SaaS engineering leads.
- Goal: Provide an authoritative, distraction-free daylight engineering console that catches prompt regressions, compares model cost-quality tradeoffs, and exports audit-ready evaluation tables.
- Tone: Swiss technical monograph meets precision observability — crisp rules, tabular numerals, zero dark-neon fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement genuine client-side CSV and JSON report download (`[BRAND_SLUG]-[EXPERIMENT_ID].csv` / `.json`) plus a smooth simulated live evaluation sweep animation with real-time progress bar.

## Variables
- [BRAND] — Eval workbench product name (default: "BenchGrid"). Invented AI eval platform name
- [BRAND_SLUG] — Export filename prefix (default: "benchgrid"). Lowercase prefix for CSV/JSON export
- [EXPERIMENT_ID] — Active evaluation run ID (default: "exp_router_v32"). Monospace run identifier
- [SUITE_COUNT] — Suite size summary pill (default: "96 Graded Cases · 4 Models"). Header coverage badge
- [PASS_DELTA] — Headline delta callout (default: "+5.8% Rubric Pass vs v3.1"). Primary KPI lift badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/llm-prompt-eval-model-arena-workbench in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/llm-prompt-eval-model-arena-workbench?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/llm-prompt-eval-model-arena-workbench · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
