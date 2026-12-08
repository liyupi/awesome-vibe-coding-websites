# Multi-Cloud AI GPU FinOps Spend Console

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss AI infrastructure FinOps console for [BRAND] ('[ORG_BADGE]', '[BILLING_CYCLE]', baseline monthly burn '[MONTHLY_BURN]'). Surfaces idle GPU waste, visualizes SM/Tensor utilization heatmaps across workloads, simulates Reserved/Spot/Auto-Suspend savings live, and exports a CFO-ready optimization brief.

- Audience: VP of AI Engineering, FinOps directors, ML platform leads, and technical CFOs reigning in six-figure monthly GPU cloud bills.
- Goal: Turn opaque multi-cloud accelerator invoices into clear, dollar-denominated waste diagnostics and one-click commitment/right-sizing actions.
- Tone: Daylight Swiss financial precision — crisp tabular numerals, high-density clarity without visual noise, and instant executive credibility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Keep all GPU cluster utilization metrics, pricing tiers (On-Demand vs 1-Yr Reserved vs Preemptible Spot), and interactive right-sizing actions deterministic client-side state persisted cleanly in localStorage.

## Variables
- [BRAND] — AI FinOps console brand name (default: "TensorLedger"). Invented GPU FinOps SaaS brand
- [ORG_BADGE] — Fleet size & organization pill (default: "PROD ML FLEET · 512 GPUS"). Cluster summary badge in top bar
- [BILLING_CYCLE] — Billing period label (no calendar years) (default: "BILLING CYCLE W1–W12"). Timeframe pill without years
- [MONTHLY_BURN] — Baseline monthly GPU spend readout (default: "$412,800"). Reference baseline run-rate label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/multi-cloud-ai-gpu-finops-spend-console in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/multi-cloud-ai-gpu-finops-spend-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/multi-cloud-ai-gpu-finops-spend-console · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
