# Cap Table SAFE Dilution Modeler <sup>PRO</sup>

> Interactive Swiss equity workbench for SAFE conversions, option pool shuffles, dilution, and exits.

<a href="https://vibefather.ai/templates/cap-table-safe-dilution-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/cap-table-safe-dilution-modeler/4f558daa-f288-4601-99a2-323739fed21d/webp.0b6fc24360.webp" width="100%" alt="Cap Table SAFE Dilution Modeler — Swiss Equity &amp; SAFE Dilution SaaS Workbench built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/cap-table-safe-dilution-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This interactive cap table and SAFE dilution modeler is built for startup founders, early operators, angel investors, and fractional finance leads who want to verify equity math before signing a term sheet. Designed around a Daylight Swiss financial ledger aesthetic, it pairs archival paper surfaces and razor-sharp hairline dividers with tabular monospace figures and a decisive four-color equity palette in Swiss Cobalt, Treasury Emerald, Signal Vermilion, and Ledger Violet. Opening straight into a populated modeling console with zero login wall, visitors can inspect founder ownership, fully diluted share counts, implied price per share, and unallocated pool percentages alongside a synchronized multi-stage SVG ownership waterfall spanning formation through Series B. Users can add, edit, or remove Pre-Money and Post-Money SAFE tranches with custom valuation caps and discount rates, configure priced equity rounds with liquidation preferences, and drag an interactive option pool shuffle slider to measure the exact dilution difference between pre-money and post-money pool expansion. A dedicated exit proceeds waterfall plots shareholder payout curves across exit valuations from five million to five hundred million, highlighting liquidation overhangs and conversion crossover points by share class. Every adjustment persists locally in the browser and updates a downloadable CSV cap table ledger plus a copyable Markdown term-sheet summary. Because all startup assumptions, founder profiles, SAFE instruments, and round defaults live in one structured content file and pure TypeScript calculation module, teams can swap variables to model any company, currency, or financing path in minutes.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [SaaS](../../types/saas.md), [Dashboard](../../types/dashboard.md) |
| Style | [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/cap-table-safe-dilution-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/cap-table-safe-dilution-modeler?case=4f558daa-f288-4601-99a2-323739fed21d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/cap-table-safe-dilution-modeler/4f558daa-f288-4601-99a2-323739fed21d/shot_desktop.b1e62feb92.webp" width="100%" alt="Cap Table SAFE Dilution Modeler — AI infrastructure startup cap table, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>AI infrastructure startup cap table</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/cap-table-safe-dilution-modeler?case=4f558daa-f288-4601-99a2-323739fed21d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Workbench product name | LedgerGrid |
| `[COMPANY_NAME]` | Modeled startup company name | Kestrel Compute Inc. |
| `[FOUNDER_PAIR]` | Co-founder names | Nadia Okafor & Owen Lind |
| `[PRIMARY_ROUND]` | Featured priced round label | Series A |
| `[CURRENCY]` | Reporting currency code | USD |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/cap-table-safe-dilution-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An angel investor tracking a portfolio: set the company name to one holding, load your SAFE tranches, and use the exit waterfall to compare payout curves.
- A fractional finance lead: swap the currency code and founder pair for each client, then export the CSV ledger and Markdown term-sheet summary as a deliverable.
- A seed-stage SaaS founder: replace the default SAFE tranches with your real caps and discounts, then drag the option pool slider before a board conversation.
- An accelerator running a fundraising workshop: preset the primary round to seed, rename the workbench, and walk founders through dilution live in the browser.

## FAQ

### What does the Cap Table SAFE Dilution Modeler actually calculate?
The Cap Table SAFE Dilution Modeler converts Pre-Money and Post-Money SAFE tranches by comparing valuation caps against discount rates, then solves an iterative option pool shuffle to show the dilution difference between pre-money and post-money pool expansion. It also models priced rounds with liquidation preferences and plots an exit proceeds waterfall from five million to five hundred million, marking liquidation overhangs and conversion crossover points by share class.

### Can I export my cap table and term sheet summary from this modeler?
The Cap Table SAFE Dilution Modeler produces a downloadable CSV cap table ledger and a copyable Markdown term-sheet summary from whatever assumptions are active in the console. Both exports carry the workbench name and the modeled company name in their headers, and every adjustment you make to founder shares, SAFE tranches, or rounds persists locally in the browser until you reset to defaults.

### How do I change the company name, founders, and currency in the modeler?
All startup assumptions live in one structured content file, so you set the workbench name, the modeled company, the co-founder pair, the featured priced round, and the reporting currency in a single place. Changing the currency code reformats every valuation cap, share price, and ownership figure, and the founder names split into the initial common stock ledger rows.

### Can I use the Cap Table SAFE Dilution Modeler for client work or an investor deck?
Commercial and client use of the Cap Table SAFE Dilution Modeler requires Pro. Pro members see the full prompt and get the source code of the demo, while the brief, stack, and variables are public. Free templates on VibeFather are licensed for personal, non-commercial use, so modeling a live fundraise for a client needs Pro.

### Which AI tools can build a cap table and SAFE dilution workbench like this?
The Cap Table SAFE Dilution Modeler demo was built with Claude Opus 5.6 inside Claude Code from one published prompt. The prompt specifies the calculation logic, the SVG ownership and exit waterfalls, and the CSV and Markdown exporters, so you can hand the same prompt to Claude Code, Codex, Cursor, Windsurf, or Gemini CLI and compare the results.

### How do I build a cap table SAFE dilution modeler website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add cap-table-safe-dilution-modeler, replace [BRAND], [COMPANY_NAME], [FOUNDER_PAIR] and [PRIMARY_ROUND] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Cap Table SAFE Dilution Modeler website template demo?
The AI infrastructure startup cap table case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Cap Table SAFE Dilution Modeler website template use?
Cap Table SAFE Dilution Modeler is a single-page website template tailored for fundraising & pitches and data & metrics, built with React and Tailwind CSS and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Cap Table SAFE Dilution Modeler website template free to use?
Cap Table SAFE Dilution Modeler is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Cap Table SAFE Dilution Modeler website template work on mobile?
Yes. Every Cap Table SAFE Dilution Modeler build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Cap Table SAFE Dilution Modeler on VibeFather](https://vibefather.ai/templates/cap-table-safe-dilution-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
