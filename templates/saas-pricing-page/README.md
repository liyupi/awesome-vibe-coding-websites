# SaaS Pricing Page

> Standalone SaaS pricing page with a monthly/annual toggle, a live seat calculator and a sticky-header comparison table.

<a href="https://vibefather.ai/templates/saas-pricing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/saas-pricing-page/3418259b-9e95-473f-83fd-a9b0da043007/webp.8f6cde16f6.webp" width="100%" alt="SaaS Pricing Page — SaaS Pricing Page with Seat Slider built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/saas-pricing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page SaaS pricing page: three tier cards under a monthly/annual toggle with a save-20% chip, a seat slider from 1 to 100 that recalculates every total and per-seat rate live, a trust strip, a full feature comparison table with a sticky header row, a plain-spoken enterprise block and a pricing FAQ. The default content prices an invented team-scheduling product at $12 per seat, doubling per tier, but the structure suits any per-seat SaaS: change the brand, product category, base price and default seats and every number, tier line and FAQ still reads true — the calculator derives everything from the base price. The look is modern SaaS minimal: white and soft gray, near-black ink, one vivid indigo accent, Space Grotesk headings over Inter, crisp hairlines and a quietly elevated featured tier. There is no photography — the product panel in the hero is a small app mock drawn entirely in SVG, and every check, dash and chip is code. To adapt it, swap the variables and rewrite the copy in one content file; tiers, table rows and FAQ all read from it.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Pricing Page](../../types/pricing.md) |
| Style | [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/saas-pricing-page?case=3418259b-9e95-473f-83fd-a9b0da043007&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/saas-pricing-page/3418259b-9e95-473f-83fd-a9b0da043007/shot_desktop.2651c58658.webp" width="100%" alt="SaaS Pricing Page — Field service SaaS pricing, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Field service SaaS pricing</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/saas-pricing-page?case=3418259b-9e95-473f-83fd-a9b0da043007&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/saas-pricing-page?case=966f4b78-ec1c-4594-9253-f958e677c9c4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/saas-pricing-page/966f4b78-ec1c-4594-9253-f958e677c9c4/shot_desktop.c425a1eb4b.webp" width="100%" alt="SaaS Pricing Page — Scheduling SaaS pricing, built by GLM-5.3 in ZCode"></a><br>
<b>Scheduling SaaS pricing</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/saas-pricing-page?case=966f4b78-ec1c-4594-9253-f958e677c9c4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Product name | Slateline |
| `[PRODUCT]` | What it does | team scheduling and time tracking |
| `[BASE_PRICE]` | Base monthly price | 12 |
| `[SEAT_DEFAULT]` | Default seats | 10 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add saas-pricing-page` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A per-seat analytics tool: set [BRAND] and [PRODUCT] to your platform, raise [BASE_PRICE] to your real seat rate and rewrite the comparison rows for your own metrics.
- An indie hacker launching a first paid product: keep the three tiers, set [SEAT_DEFAULT] to a typical solo or small-team count and rewrite the FAQ to answer billing questions honestly.
- A field service scheduling SaaS: follow the DeepSeek demo, rename the tiers around crew size and change the enterprise block to a mailto for multi-site deals.
- A team-tracking app sold to operations leads: keep the seat slider, rewrite the trust strip and feature lines around your integrations and set the featured tier to your most common plan.

## FAQ

### How does the seat calculator on the SaaS Pricing Page template work?
The SaaS Pricing Page template has a seat slider from 1 to 100 that recalculates every tier total and per-seat rate as you move it. Each tier price comes from [BASE_PRICE]: Starter is the base, Team doubles it and Business quadruples it, and annual billing takes 20% off. Change the base price and default seats and the whole page follows.

### Can I change the prices and tiers to match my own SaaS product?
Yes. The SaaS Pricing Page template derives every number from four variables: [BRAND], [PRODUCT], [BASE_PRICE] and [SEAT_DEFAULT]. Set your base per-seat monthly price and the tier cards, per-seat lines, totals, comparison numbers and FAQ answers all recalculate. The tier multipliers are fixed at one, two and four times the base, so pick a base that makes your three tiers sensible.

### Is there a SaaS pricing page example I can look at before building?
The SaaS Pricing Page template page links two live demos built from the same prompt: one for a scheduling SaaS by GLM-5.3 in ZCode and one for a field service SaaS by DeepSeek V4.1 Flash in DeepSeek Harness. Both show the monthly and annual toggle, the seat slider, the trust strip, the sixteen-row comparison table with a sticky header and the six-question FAQ.

### What should I change first in the SaaS Pricing Page template?
Start with the content file: set [BRAND] and [PRODUCT], then [BASE_PRICE] and [SEAT_DEFAULT] so the calculator shows realistic totals for your buyer. Rewrite the three tier feature lines, the sixteen comparison rows and the six FAQ answers for your own product, because those are written for the default team-scheduling tool. Layout, colors and motion can stay as they are.

### What does the SaaS Pricing Page template include besides the tier cards?
The SaaS Pricing Page template is one page with a hero that holds the monthly and annual toggle and the seat slider, three tier cards with the middle one featured, a trust strip, a sixteen-row feature comparison table with a sticky header row, an enterprise contact block with a sales email and a six-question pricing FAQ. The product panel in the hero is an app mock drawn in SVG, so there is no photography to replace.

### How do I build a SaaS pricing page website template with AI?
Copy the prompt from this page or run npx vibefather add saas-pricing-page, replace [BRAND], [PRODUCT], [BASE_PRICE] and [SEAT_DEFAULT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the SaaS Pricing Page website template demo?
The Field service SaaS pricing case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Scheduling SaaS pricing case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the SaaS Pricing Page website template use?
SaaS Pricing Page is a single-page website template tailored for selling online, built with React, Tailwind CSS and Motion and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the SaaS Pricing Page website template for a client or a business?
The SaaS Pricing Page website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the SaaS Pricing Page website template work on mobile?
Yes. Every SaaS Pricing Page build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [SaaS Pricing Page on VibeFather](https://vibefather.ai/templates/saas-pricing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
