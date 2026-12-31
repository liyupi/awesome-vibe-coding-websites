# Split Group Travel Expense App

> Playful multi-currency travel bill splitter with minimum-transfer settlement, donut charts, and exports.

<a href="https://vibefather.ai/templates/split-group-travel-expense-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/split-group-travel-expense-app/5e06a2ea-122d-494f-9dc0-e3a29affb2da/webp.10276cb3e9.webp" width="100%" alt="Split Group Travel Expense App — Multi-Currency Travel Bill Splitter Web App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/split-group-travel-expense-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Split Group Travel Expense App is a playful, tactile light-mode mobile web application built for shared vacations, weekend road trips, and multi-currency group expenses. Designed as a full-viewport native-feeling app without any artificial smartphone bezel, it adapts fluidly from a fixed bottom tab bar and slide-up bottom sheets on mobile screens to a compact navigation rail, live trip pulse summary, and multi-column split workspace on tablets and desktops. Users open directly into a richly pre-populated multi-currency group trip across USD, EUR, JPY, GBP, and CNY with editable reference exchange rates and instant base-currency conversion. Adding or editing an expense supports four real splitting modes—Even Split, Exact Amounts, Percentage Split, and Itemized Shares—with immediate balance validation and localStorage persistence. A client-side minimum-transfer graph algorithm compresses tangled group IOUs into the fewest possible who-pays-whom payments, displayed both as an interactive SVG settlement flow diagram and actionable settlement cards with one-tap Mark Settled controls. The Insights screen pairs an interactive SVG category donut chart with a zero-baseline traveler contribution versus fair-share bar chart, while the Export studio generates genuine offline CSV ledgers, full JSON trip backups with restore support, one-click clipboard group-chat summaries, and a crisp print-ready settlement receipt. Every label, traveler roster, currency rate, and sample expense lives in a single content file parameterized by five brand variables.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Playful](../../styles/playful.md), [Tactile](../../styles/tactile.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/split-group-travel-expense-app?case=5e06a2ea-122d-494f-9dc0-e3a29affb2da&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/split-group-travel-expense-app/5e06a2ea-122d-494f-9dc0-e3a29affb2da/shot_desktop.f2875f7889.webp" width="100%" alt="Split Group Travel Expense App — Multi-currency group rail trip, built by GPT-6.3 Astra in Codex"></a><br>
<b>Multi-currency group rail trip</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/split-group-travel-expense-app?case=5e06a2ea-122d-494f-9dc0-e3a29affb2da&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App name | EvenTrip |
| `[TRIP_NAME]` | Sample trip title | Kyoto & Alps Rail Loop |
| `[BASE_CURRENCY]` | Default display currency | USD |
| `[CREW_LEAD]` | Lead organizer name | Maya |
| `[TAGLINE]` | Short product subtitle | Split every currency, settle in the fewest transfers |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add split-group-travel-expense-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- For a ski club trip: set [BRAND] to your club name, change [TRIP_NAME] to the resort week, and swap the seed expenses for lift passes and chalet nights.
- For a startup retreat organizer: set [CREW_LEAD] to the ops lead, change [BASE_CURRENCY] to EUR, and replace the traveler roster with your team's names.
- For a digital nomad housemate group: rename [TRIP_NAME] to the apartment address, keep the multi-currency rates, and log rent and utilities as itemized shares.
- For a wedding party abroad: set [BRAND] to the couple's name, use [TRIP_NAME] for the destination, and export the receipt as a shared group-chat summary.

## FAQ

### How does the minimum-transfer settlement work in the Split Group Travel Expense App?
The Split Group Travel Expense App runs a client-side minimum-transfer graph algorithm that compresses group IOUs into the fewest possible who-pays-whom payments. Results appear as an interactive SVG settlement flow diagram and actionable settlement cards with one-tap Mark Settled controls. Balances reconcile to the cent across USD, EUR, JPY, GBP and CNY, and settled transfers persist in localStorage.

### Can the Split Group Travel Expense App handle expenses in more than one currency?
Yes. The Split Group Travel Expense App opens with a pre-populated trip spanning USD, EUR, JPY, GBP and CNY, editable reference exchange rates, and instant base-currency conversion. You can switch the display currency from the top-bar pill, and every ledger row shows the converted amount alongside the original. No external rate API is called, so the app works fully offline.

### What splitting modes can I use for a shared bill?
The Split Group Travel Expense App supports four splitting modes: Even Split, Exact Amounts, Percentage Split and Itemized Shares. Each mode validates balances immediately as you enter figures, and the Add or Edit Expense sheet slides up on mobile and becomes a centered dialog on desktop. Every split recalculates the settlement graph and category totals live.

### Can I export the trip ledger to share with my group?
The Export screen in the Split Group Travel Expense App generates offline CSV ledgers, full JSON trip backups with restore support, one-click clipboard group-chat summaries and a print-ready settlement receipt. Exports run entirely in the browser with no backend, so nothing leaves the device and the receipt prints cleanly from the browser.

### Is the Split Group Travel Expense App free to use and edit?
The Split Group Travel Expense App prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs Pro, which also unlocks the full prompt and the demo source code. The template is parameterized by five brand variables, including the app name, trip title, base currency, crew lead and tagline.

### How do I build a split group travel expense app template with AI?
Copy the prompt from this page or run npx vibefather add split-group-travel-expense-app, replace [BRAND], [TRIP_NAME], [BASE_CURRENCY] and [CREW_LEAD] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Split Group Travel Expense App template demo?
The Multi-currency group rail trip case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Split Group Travel Expense App template use?
Split Group Travel Expense App is a 4-page website template tailored for data & metrics and fun & play, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Split Group Travel Expense App template for a client or a business?
The Split Group Travel Expense App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Split Group Travel Expense App template work on mobile?
Yes. Every Split Group Travel Expense App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Split Group Travel Expense App on VibeFather](https://vibefather.ai/templates/split-group-travel-expense-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
