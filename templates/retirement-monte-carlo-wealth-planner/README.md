# Retirement Monte Carlo Wealth Planner <sup>PRO</sup>

> Responsive FIRE and retirement Monte Carlo PWA with draggable life-events timeline, 1,000-trial wealth fan chart and PDF export.

<a href="https://vibefather.ai/templates/retirement-monte-carlo-wealth-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/retirement-monte-carlo-wealth-planner/3a360cfc-6d54-431e-8f5d-ff164bb4c487/webp.2326fac90a.webp" width="100%" alt="Retirement Monte Carlo Wealth Planner — Responsive FIRE &amp; Monte Carlo Wealth PWA built by MiniMax M4"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/retirement-monte-carlo-wealth-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A calm, editorial-grade personal wealth, FIRE, and retirement Monte Carlo planning application engineered as a true 3-breakpoint responsive PWA (desktop left-rail split workbench + mobile native bottom-tab app with zero fake phone frames). Opens pre-populated with a realistic multi-account household portfolio and runs a real 1,000-trial client-side Monte Carlo simulation across ages 32 to 95. Users drag major life milestones horizontally along an interactive Life-Events Timeline (Home Downpayment, Career Sabbatical, College Tuition, Equity Exit, Target FIRE Age, Pension Start) and watch the high-DPI Canvas P10/P25/P50/P75/P90 wealth fan chart, Plan Survival Rate %, and Coast-FIRE age update instantaneously. Includes Asset Allocation & Tax-Bucket Glidepath controls (Taxable, Tax-Deferred, Tax-Free across Equities/Bonds/Real Estate/Cash), an Inflation & Safe Withdrawal Rate stress tester, Scenario A vs. Scenario B side-by-side comparison, a Debt Snowball vs. Avalanche payoff calculator, localStorage persistence, and true offline export to a clean `@media print` Executive Financial Plan PDF, year-by-year CSV projection, and JSON backup.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Drag & Physics, Generative / Canvas, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/retirement-monte-carlo-wealth-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/retirement-monte-carlo-wealth-planner?case=3a360cfc-6d54-431e-8f5d-ff164bb4c487&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/retirement-monte-carlo-wealth-planner/3a360cfc-6d54-431e-8f5d-ff164bb4c487/shot_desktop.3dfac502a2.webp" width="100%" alt="Retirement Monte Carlo Wealth Planner — HarborPlan — Age 32→95 FIRE Blueprint, built by MiniMax M4 in MiniMax Code"></a><br>
<b>HarborPlan — Age 32→95 FIRE Blueprint</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/retirement-monte-carlo-wealth-planner?case=3a360cfc-6d54-431e-8f5d-ff164bb4c487&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Wealth app brand name | HarborPlan |
| `[PLAN_TITLE]` | Default plan profile title | Age 32→95 FIRE Blueprint |
| `[CURRENCY_SYM]` | Display currency symbol | $ |
| `[TARGET_SWR]` | Default withdrawal rate note | 3.75% SWR |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/retirement-monte-carlo-wealth-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A financial educator: set BRAND to your teaching brand, keep the three pre-populated household profiles as classroom examples and walk students through the Stress Lab in live sessions.
- An indie founder planning an equity exit: set PLAN_TITLE to your company name, drag the Equity Exit chip to your target age and compare Scenario A against Scenario B side by side.
- A fee-only financial planner: set CURRENCY_SYM and TARGET_SWR to your practice defaults, then export the Executive Financial Plan PDF for each client meeting.
- A dual-income household: start from the Dual-Income Family profile, add college tuition and pension milestones to the timeline and save the JSON backup as your shared plan.

## FAQ

### How does the Monte Carlo simulation in the Retirement Monte Carlo Wealth Planner template actually work?
The Retirement Monte Carlo Wealth Planner template runs a seeded 1,000-trial Box-Muller Monte Carlo simulation entirely in the browser, with no backend or external API. Each trial models inflation-adjusted returns across Equities, Bonds, Real Estate and Cash, annual savings, tax-bucket withdrawal order and your life events, then reports P10 through P90 wealth percentiles for every age from your current age to 95.

### Can I drag life events like a home purchase or early retirement and see the plan update?
Yes. The Retirement Monte Carlo Wealth Planner template includes a draggable Life-Events Timeline below the fan chart. You drag milestone chips such as Home Downpayment, Career Sabbatical, College Tuition, Equity Exit, Target FIRE Age and Pension Start left or right, and the P10 to P90 fan chart, Plan Survival Rate and Coast-FIRE age recalculate across all 1,000 trials immediately.

### What can I export from the Retirement Monte Carlo Wealth Planner, and does it work offline?
The Retirement Monte Carlo Wealth Planner template exports three things without a server: a clean Executive Financial Plan PDF through print styles, a year-by-year CSV projection of the age-based table, and a JSON backup you can reload later. Plans also persist in localStorage, so a household portfolio survives a page refresh and the exports work offline once the app is loaded.

### How do I change the brand name, currency and withdrawal rate in this template?
The Retirement Monte Carlo Wealth Planner template keeps its copy in one content file with four variables: BRAND for the app name, PLAN_TITLE for the default household plan, CURRENCY_SYM for the balance symbol and TARGET_SWR for the safe withdrawal rate pill. Set those values, then rewrite the headlines and labels that reference them so the tone and structure stay consistent.

### Who is the Retirement Monte Carlo Wealth Planner template built for, and can I use it with clients?
The Retirement Monte Carlo Wealth Planner template suits tech professionals, indie founders, households planning financial independence and personal finance educators. Its prompt is free for personal, non-commercial use under CC BY-NC 4.0, while commercial or client work needs Pro, which also includes the full prompt and the demo source code.

### How do I build a retirement monte carlo wealth planner website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add retirement-monte-carlo-wealth-planner, replace [BRAND], [PLAN_TITLE], [CURRENCY_SYM] and [TARGET_SWR] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Retirement Monte Carlo Wealth Planner website template demo?
The HarborPlan — Age 32→95 FIRE Blueprint case was built by MiniMax M4 in MiniMax Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Retirement Monte Carlo Wealth Planner website template use?
Retirement Monte Carlo Wealth Planner is a single-page website template tailored for data & metrics and teaching & explaining, built with React and Tailwind CSS and drag & physics, generative / canvas and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Retirement Monte Carlo Wealth Planner website template free to use?
Retirement Monte Carlo Wealth Planner is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Retirement Monte Carlo Wealth Planner website template work on mobile?
Yes. Every Retirement Monte Carlo Wealth Planner build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Retirement Monte Carlo Wealth Planner on VibeFather](https://vibefather.ai/templates/retirement-monte-carlo-wealth-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
