# Personal Budget Dashboard

> Track spending, search transactions, and adjust goals in a warm budget workspace saved in your browser.

<a href="https://vibefather.ai/templates/personal-budget-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/personal-budget-dashboard/32da5ac6-1443-4006-82fb-157c5b37bb13/webp.1ed714f767.webp" width="100%" alt="Personal Budget Dashboard — Personal Budget App with Charts and Goals built by Kimi K3.1 Pro and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/personal-budget-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Personal Budget Dashboard is a working browser-based budget for people who want a clear monthly plan without connecting a bank account. The default content follows Maya's two-income household through a sample month, with income, everyday transactions, eight category budgets, and a plan that reconciles down to the cent. Overview, Transactions, and Goals share the same state, so adding an expense immediately changes the summary, donut, daily chart, ledger, and progress bars.

The visual direction is warm editorial finance rather than a conventional admin panel. A deep forest navigation rail frames an ivory workspace, Fraunces gives headings and important figures a distinctive voice, and Inter keeps dense controls readable. Hand-drawn SVG charts, crisp ruled surfaces, muted category colors, and tabular numerals make the information easy to compare. The first screen is the complete budget workspace itself, not a marketing hero.

The transaction ledger supports merchant and note search, category and type filters, amount or date sorting, and a designed empty state. Budget goals show spent, remaining, and over-budget states, with an accessible dialog for adjusting category targets. The add-transaction dialog validates its fields and persists entries locally. A reset action restores the original sample after confirmation.

Change the product name, owner, budget context, currency, and sample month through five variables. The alternate case turns the household plan into an independent illustrator's irregular-income budget while preserving the same layout and interactions. All merchants, employers, people, and amounts are fictional. Everything runs locally with localStorage; there is no account, bank sync, financial advice, exchange-rate service, backend, or external data request.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [App](../../types/app.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4.1 + motion + lucide-react |
| Pages | 3 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/personal-budget-dashboard?case=32da5ac6-1443-4006-82fb-157c5b37bb13&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/personal-budget-dashboard/32da5ac6-1443-4006-82fb-157c5b37bb13/shot_desktop.3f483f59c3.webp" width="100%" alt="Personal Budget Dashboard — Two-income household, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Two-income household</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/personal-budget-dashboard?case=32da5ac6-1443-4006-82fb-157c5b37bb13&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/personal-budget-dashboard?case=6e63d01a-4fd8-42a9-a2d2-7aaa5491a74d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/personal-budget-dashboard/6e63d01a-4fd8-42a9-a2d2-7aaa5491a74d/shot_desktop.03f27fbc8b.webp" width="100%" alt="Personal Budget Dashboard — Freelance illustration budget, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Freelance illustration budget</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/personal-budget-dashboard?case=6e63d01a-4fd8-42a9-a2d2-7aaa5491a74d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Budget app brand | Willowsum |
| `[OWNER_NAME]` | Sample budget owner | Maya Chen |
| `[BUDGET_CONTEXT]` | Sample budget context | a two-income household |
| `[CURRENCY]` | Display currency | USD |
| `[SAMPLE_MONTH]` | Primary sample month | May 2026 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add personal-budget-dashboard` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A student on a fixed term allowance: set OWNER_NAME and BUDGET_CONTEXT to campus life, then trim the eight category budgets to rent, food, books and travel.
- A freelance illustrator with irregular income: use the freelance sample, set CURRENCY to your code and adjust the Goals targets to smooth months between invoices.
- A couple merging finances: set BUDGET_CONTEXT to a shared household, rename the flexible category and seed transactions from both income sources.
- A budgeting coach showing a sample plan: set BRAND to your practice name, pick SAMPLE_MONTH and use the reset action so every visitor starts from the same clean example.

## FAQ

### Is there a free personal budget dashboard template I can build with AI?
Yes. The Personal Budget Dashboard is a free VibeFather template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and run the budget app yourself at no cost. Commercial or client use needs Pro, which also gives you the source code of the demos.

### How do I add a wine club signup to a winery website built with AI?
The Personal Budget Dashboard is a budgeting app, not a winery site, so it has no wine club form. If you want a signup on a winery site, start from a template that already has that section. This template's add-transaction dialog and localStorage saving show how a local form is built, but it stores budget entries, not memberships.

### How do I change the sample household to my own name and budget?
Set OWNER_NAME to your name, BUDGET_CONTEXT to a short phrase like "a two-income household" or "a freelance illustration budget", CURRENCY to your ISO code and SAMPLE_MONTH to the month you want to plan. Changing these rewrites the sample employers, merchants, notes and dates, so no household-specific content is left behind.

### Does the Personal Budget Dashboard connect to my bank or store my data online?
No. The Personal Budget Dashboard runs entirely in your browser with localStorage. There is no account, no bank sync, no backend and no external data request, so transactions and targets you add stay on your device. All merchants, employers, people and amounts in the sample are fictional, and the app gives no financial advice.

### What can I change first in the Personal Budget Dashboard template?
Start with the five variables: BRAND for the wordmark and storage namespace, OWNER_NAME, BUDGET_CONTEXT, CURRENCY and SAMPLE_MONTH. Then adjust the eight category budgets and the sample transactions to match your own month. The Overview, Transactions and Goals views share the same state, so edits update the summary, donut, daily chart and progress bars together.

### How do I build a personal budget dashboard template with AI?
Copy the prompt from this page or run npx vibefather add personal-budget-dashboard, replace [BRAND], [OWNER_NAME], [BUDGET_CONTEXT] and [CURRENCY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Personal Budget Dashboard template demo?
The Two-income household case was built by Kimi K3.1 Pro in Kimi Code; the Freelance illustration budget case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Personal Budget Dashboard template use?
Personal Budget Dashboard is a 3-page website template tailored for data & metrics and productivity, built with React, Tailwind CSS and Motion and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Personal Budget Dashboard template for a client or a business?
The Personal Budget Dashboard template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Personal Budget Dashboard template work on mobile?
Yes. Every Personal Budget Dashboard build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Personal Budget Dashboard on VibeFather](https://vibefather.ai/templates/personal-budget-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
