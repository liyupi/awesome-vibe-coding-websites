# Startup Cap Table & SAFE Modeler <sup>PRO</sup>

> Daylight Swiss startup equity console modeling post-money SAFE stacking, option-pool shuffle, Series A dilution, and exit waterfall.

<a href="https://vibefather.ai/templates/startup-cap-table-safe-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/startup-cap-table-safe-modeler/a21f31f7-9723-4470-a178-03f907440a47/webp.e5bfb0e998.webp" width="100%" alt="Startup Cap Table &amp; SAFE Modeler — Startup Cap Table &amp; SAFE Dilution Tool built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/startup-cap-table-safe-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A daylight Swiss financial precision console for venture-backed founders and seed investors to model startup equity ownership cleanly before signing a term sheet. Built in crisp Institutional Alabaster, Cobalt Ledger Ink, Emerald Ownership Mint, and Dilution Amber, it calculates exact YC-style Post-Money SAFE conversions (multiple stacked valuation caps & discount rates), Pre-Money vs Post-Money Option Pool Shuffle mechanics, Series A priced-round share price & new preferred issuance, interactive Dilution Waterfall SVG charts, an Exit Proceeds Simulator ($10M–$500M with 1x non-participating liquidation preference), scenario comparison snapshots saved in localStorage, and clean CSV / printable Term-Sheet Summary export.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [WebApp SaaS](../../types/webapp-saas.md) |
| Style | [Swiss](../../styles/swiss.md), [Light](../../styles/light.md), [Minimal](../../styles/minimal.md) |
| Effects | Calculator, Interactive Chart, Live Calculator |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/startup-cap-table-safe-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/startup-cap-table-safe-modeler?case=a21f31f7-9723-4470-a178-03f907440a47&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/startup-cap-table-safe-modeler/a21f31f7-9723-4470-a178-03f907440a47/shot_desktop.15dc4e3e98.webp" width="100%" alt="Startup Cap Table &amp; SAFE Modeler — CapLedger — Startup Cap Table &amp; SAFE Modeler, built by Gemini 4 Neon in Antigravity"></a><br>
<b>CapLedger — Startup Cap Table &amp; SAFE Modeler</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/startup-cap-table-safe-modeler?case=a21f31f7-9723-4470-a178-03f907440a47&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Equity modeling app name | CapLedger |
| `[BRAND_SLUG]` | Lowercase domain handle | capledger |
| `[COMPANY_SAMPLE]` | Preloaded startup sample name | Helios Robotics Inc. |
| `[ROUND_NAME]` | Preloaded priced round label | Series A · $10.0M @ $40.0M Pre |
| `[POOL_RULE]` | Default option pool rule badge | 10% Post-Money ESOP Refresh |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/startup-cap-table-safe-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- For a seed-stage founder: set the brand and sample company to your startup, then load your actual SAFE caps and discounts to see dilution before the term sheet.
- For an angel syndicate: rename the round label to your deal, add each member's SAFE amount, and export the CSV cap table to share with the group.
- For a startup CFO: adjust the pool rule badge to your ESOP refresh target and compare pre-money versus post-money pool shuffle snapshots.
- For a venture analyst: use the exit simulator range to stress-test 1x non-participating preference outcomes and copy the Markdown summary into an investment memo.

## FAQ

### How does the Startup Cap Table & SAFE Modeler calculate post-money SAFE conversions?
The Startup Cap Table & SAFE Modeler computes each post-money SAFE's ownership as the SAFE amount divided by its effective cap, taking the lower of the valuation cap and the Series A discounted price. You can stack multiple SAFEs with different caps and discount rates, and the console shows the resulting ownership percentages at share level before any priced round closes.

### What is the option pool shuffle and how do I compare pre-money versus post-money in this template?
The option pool shuffle is the practice of expanding the employee pool before a priced round, which shifts dilution onto founders. The Startup Cap Table & SAFE Modeler lets you toggle between pre-money and post-money pool expansion, sizes the pool algebraically so the final unallocated percentage hits your target, and shows exactly how each choice changes founder and investor ownership.

### Can I model an exit and see how liquidation preferences affect founder proceeds?
Yes. The Startup Cap Table & SAFE Modeler includes an Exit Proceeds Simulator covering $10M to $500M with a 1x non-participating liquidation preference. It compares what preferred investors receive by taking their preference versus converting to common, and shows the resulting payout to each founder and SAFE holder across the exit range.

### How do I save scenarios and export a term-sheet summary from the cap table tool?
The Startup Cap Table & SAFE Modeler saves scenario snapshots in the browser's localStorage so you can return to a comparison later. It exports a CSV cap table download and a printable term-sheet summary through the browser, and you can copy a Markdown summary for sharing with co-founders or counsel.

### Who is the Startup Cap Table & SAFE Modeler template designed for?
The Startup Cap Table & SAFE Modeler template suits startup founders negotiating seed SAFEs or a Series A term sheet, angel syndicates, seed VC analysts and startup CFOs. It is a single-page React and Tailwind CSS console built in a daylight Swiss style, with no backend and no external APIs, so the math runs entirely in the browser.

### How do I build a startup cap table & SAFE modeler website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add startup-cap-table-safe-modeler, replace [BRAND], [BRAND_SLUG], [COMPANY_SAMPLE] and [ROUND_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Startup Cap Table & SAFE Modeler website template demo?
The CapLedger — Startup Cap Table & SAFE Modeler case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Startup Cap Table & SAFE Modeler website template use?
Startup Cap Table & SAFE Modeler is a single-page website template tailored for finance tool and investor, built with React, Tailwind CSS and Vite and calculator, interactive chart and live calculator. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Startup Cap Table & SAFE Modeler website template free to use?
Startup Cap Table & SAFE Modeler is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Startup Cap Table & SAFE Modeler website template work on mobile?
Yes. Every Startup Cap Table & SAFE Modeler build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Startup Cap Table & SAFE Modeler on VibeFather](https://vibefather.ai/templates/startup-cap-table-safe-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
