# Group Expense Split Bill App

> Zero-bezel mobile group bill-split PWA with exact debt simplification, split modes, and settle up.

<a href="https://vibefather.ai/templates/group-expense-split-bill-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/group-expense-split-bill-app/3079bde7-8eb0-46bc-aeff-e11ab01d7646/webp.7bba8c601c.webp" width="100%" alt="Group Expense Split Bill App — Mobile-First Group Expense &amp; Bill Split PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/group-expense-split-bill-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Group Expense Split Bill App is a tactile, zero-bezel mobile-first group expense tracker and trip bill-splitting PWA built for friends traveling together, roommates, and indie mobile web builders. Rendering edge-to-edge on mobile and neatly centered at 440px on desktop with zero artificial phone frames, the app lets users switch cleanly across multiple group trips—such as Kyoto Autumn Trip or Tahoe Ski Cabin—or spin up a new shared group persisted in localStorage. Adding an expense takes seconds via the dedicated Add Expense sheet supporting Payer selection, category tagging (Dining, Lodging, Transit, Groceries, Tickets), and three genuine split modes: Equal Split, Exact Dollar Amounts, and Percentage Shares with live validation preventing cent mismatch. Under the hood, a deterministic minimum-transfer Debt Simplification algorithm calculates each friend's exact net balance and reduces tangled IOUs into the fewest possible settlement transfers (for example, 'Maya pays Kenji $48.50'). Tapping Mark Settled records a live settlement entry that zeroes balances immediately, while the Insights tab plots a clean SVG Category Spend donut and Per-Person Contribution bars. Built with Vite, React, TypeScript, Tailwind CSS, and self-hosted Plus Jakarta Sans and JetBrains Mono fonts.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), [SaaS](../../types/saas.md) |
| Style | [Minimal](../../styles/minimal.md), [Bento Grid](../../styles/bento.md), [Swiss](../../styles/swiss.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/group-expense-split-bill-app?case=3079bde7-8eb0-46bc-aeff-e11ab01d7646&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/group-expense-split-bill-app/3079bde7-8eb0-46bc-aeff-e11ab01d7646/shot_desktop.a8550ee627.webp" width="100%" alt="Group Expense Split Bill App — Evenly — Group Trip &amp; Bill Split PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Evenly — Group Trip &amp; Bill Split PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/group-expense-split-bill-app?case=3079bde7-8eb0-46bc-aeff-e11ab01d7646&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App name | Evenly |
| `[DEFAULT_TRIP]` | Initial active group trip | Kyoto Autumn Trip · 4 Friends |
| `[CURRENCY_SYMBOL]` | Currency symbol | $ |
| `[CURRENT_USER]` | Local user first name | Maya |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add group-expense-split-bill-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A housemate group: set [DEFAULT_TRIP] to your flat name, rename categories to Rent, Utilities and Groceries, and make [CURRENT_USER] the person who tracks shared bills.
- A dinner host or supper club: use [BRAND] as your table name, keep Dining and Tickets categories, and record each guest's share through the Exact split mode.
- A small travel agency or retreat organizer: set [CURRENCY_SYMBOL] to your market, create one group per departure, and use Copy Settlement Summary to send clients a plain-text plan.
- An indie fintech builder: keep the default Evenly name, swap the sample trips for your own test groups, and restyle the brand-teal action color to match your product.

## FAQ

### How does the Group Expense Split Bill App simplify who owes whom?
The Group Expense Split Bill App runs a deterministic minimum-transfer debt simplification algorithm. It calculates each friend's exact net balance, then matches creditors and debtors greedily to reduce tangled IOUs into the fewest possible settlement transfers, shown as plain lines like "Maya pays Kenji $48.50". Tapping Mark Settled records the payment and zeroes that transfer immediately.

### What split modes does the Add Expense sheet support for group bills?
The Add Expense sheet in the Group Expense Split Bill App offers three split modes: Equal Split, Exact Dollar Amounts, and Percentage Shares. Equal divides cents fairly across selected participants, Exact shows a live remaining-to-allocate counter, and Percent validates that shares sum to 100 percent before saving. All math runs in integer cents to avoid floating-point drift.

### Can I run several group trips like a ski cabin and a city break in one app?
Yes. The Group Expense Split Bill App includes a group trip switcher pill in the header, with the default Kyoto Autumn Trip and a second Tahoe Ski Cabin group, plus a New Group modal. Each group keeps its own expense feed, member balances and settlement plan, all persisted in the browser via localStorage, so switching trips does not mix ledgers.

### Is the Group Expense Split Bill App template free to use?
The Group Expense Split Bill App is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and the live demo is public. Commercial or client use needs a VibeFather Pro license, which also gives you the source code of the demos. You can add the template to a project with the VibeFather CLI.

### What does the Insights tab show about group spending?
The Insights tab in the Group Expense Split Bill App renders a custom SVG Category Spend donut chart and a horizontal Per-Person Paid versus Fair Share bar chart. Categories cover Dining, Lodging, Transit, Groceries and Tickets. Both charts update from the same localStorage expense data, so they reflect every group you switch to without any external service.

### How do I build a group expense split bill app template with AI?
Copy the prompt from this page or run npx vibefather add group-expense-split-bill-app, replace [BRAND], [DEFAULT_TRIP], [CURRENCY_SYMBOL] and [CURRENT_USER] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Group Expense Split Bill App template demo?
The Evenly — Group Trip & Bill Split PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Group Expense Split Bill App template use?
Group Expense Split Bill App is a single-page website template tailored for data & metrics and fun & play, built with React and Tailwind CSS and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Group Expense Split Bill App template for a client or a business?
The Group Expense Split Bill App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Group Expense Split Bill App template work on mobile?
Yes. Every Group Expense Split Bill App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Group Expense Split Bill App on VibeFather](https://vibefather.ai/templates/group-expense-split-bill-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
