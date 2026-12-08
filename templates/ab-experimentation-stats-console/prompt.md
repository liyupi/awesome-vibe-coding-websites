# AB Experimentation Stats Console

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-clarity daylight Swiss A/B experimentation and Bayesian statistics console for [BRAND] spotlighting '[ACTIVE_EXP]' ([TRAFFIC_PILL], '[WIN_PROB]'). Pairs interactive SVG Bayesian uplift posterior density curves with a live Sample-Size & Power Calculator, Guardrail Safety Matrix, Ship/Rollback simulator, and CSV/JSON export.

- Audience: Growth product managers, experimentation engineers, data scientists, and B2B/B2C SaaS teams.
- Goal: Transform statistical experiment evaluation into a crystal-clear, zero-jargon daylight decision desk that prevents false positives and protects core product guardrails.
- Tone: Swiss statistical journal meets modern product observability — ultra-clean alabaster surfaces, deep indigo authority, tabular precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Compute genuine normal-approximation Bayesian/Frequentist uplift curves, 95% credible intervals, and exact two-proportion z-test sample-size formulas client-side in TypeScript, plus real offline CSV & JSON report downloads.

## Variables
- [BRAND] — Experimentation console name (default: "SigLab"). Invented A/B analytics platform brand
- [BRAND_SLUG] — Export filename prefix (default: "siglab"). Lowercase prefix for CSV/JSON exports
- [ACTIVE_EXP] — Default selected experiment key (default: "exp_oneclick_checkout_v4"). Monospace experiment slug
- [TRAFFIC_PILL] — Sample exposure summary badge (default: "184,600 Subjects · SRM Check Pass"). Header integrity badge
- [WIN_PROB] — Primary verdict badge (default: "99.1% P(Beat Control) · +5.4% Lift"). Headline statistical result
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ab-experimentation-stats-console in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ab-experimentation-stats-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ab-experimentation-stats-console · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
