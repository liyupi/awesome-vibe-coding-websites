# Bento Live Revenue KPI Card

> Interactive revenue KPI card studio with rolling counters, scrubbable SVG sparkline, and shadcn TSX.

<a href="https://vibefather.ai/components/bento-live-revenue-kpi-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/bento-live-revenue-kpi-card/b3202a4e-b322-441b-920a-1f26c55249f4/webp.2876342361.webp" width="100%" alt="Bento Live Revenue KPI Card — Interactive Revenue KPI Card with Sparkline built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/bento-live-revenue-kpi-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Bento Live Revenue KPI Card is a focused atomic UI component studio presenting one flagship financial telemetry card right at the center of the viewport. Rather than burying a single metric inside a noisy multi-panel admin template, the canvas puts all visual weight on a generously scaled, immediately interactive revenue card engineered for modern SaaS and fintech dashboards. Switching between 7D, 30D, and 1Y ranges glides a spring-animated segmented capsule while smoothly morphing the 24-point Catmull-Rom curved SVG sparkline and rolling the tabular-nums currency counter to the new figure alongside an animated percentage delta badge. Hovering or dragging across the sparkline activates a crisp vertical hairline reticle and glowing curve beacon that tracks exact bucket points in real time, pairing soft Web Audio API pitched micro-ticks with an instant scrubbed readout of period revenue and variance before returning smoothly to the aggregate total on release. Product teams can test three card surface finishes—Light Porcelain, Dark Obsidian, and Frosted Glass—against Light, Dark, and Gradient studio backdrops to verify contrast and optical layering before shipping. Directly beneath the stage, a compact prop bar exposes four practical controls: growth scenario preset (Surge, Steady, or Dip), currency symbol switcher, a live micro-tick revenue simulator with a subtle pulse beacon, and curved-versus-crisp stroke geometry. A collapsible bottom drawer keeps the hero uncluttered while delivering live-synced, copy-ready React, Tailwind CSS v4, and shadcn-compatible TSX with zero external charting libraries or CDN links.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Bento Grid, Glass, Minimal |
| Effects | Micro-interactions, Cursor Effects, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS v4 + lucide-react + @tailwindcss/vite + clsx |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/bento-live-revenue-kpi-card.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/bento-live-revenue-kpi-card?case=b3202a4e-b322-441b-920a-1f26c55249f4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/bento-live-revenue-kpi-card/b3202a4e-b322-441b-920a-1f26c55249f4/shot_desktop.dc9d191df2.webp" width="100%" alt="Bento Live Revenue KPI Card — SaaS net recurring revenue, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>SaaS net recurring revenue</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/bento-live-revenue-kpi-card?case=b3202a4e-b322-441b-920a-1f26c55249f4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio or product name displayed in the minimal top header | Marrow Ledger |
| `[METRIC_LABEL]` | Primary revenue KPI title displayed at the top-left of the card | Net Recurring Revenue |
| `[CURRENCY_SYMBOL]` | Default currency symbol prefix for the rolling counter | $ |
| `[BASE_AMOUNT]` | Baseline 30-day revenue integer value used to scale all timeframes | 148920 |
| `[ACCENT_HEX]` | Primary positive growth accent hex color for the sparkline and delta highlights | #10B981 |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/bento-live-revenue-kpi-card.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add bento-live-revenue-kpi-card`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A SaaS analytics team: set the metric label to Net Recurring Revenue, the currency to your billing symbol and the baseline amount to your last 30-day figure.
- A fintech founder pitching investors: switch to the Dark Obsidian card finish and the Surge growth scenario, then copy the TSX for a live dashboard mock.
- A billing product designer: test all three card finishes against the Light, Dark and Gradient backdrops to check contrast before shipping the metric card.
- A creator-commerce operator: rename the brand, set the currency symbol and point the live revenue simulator at your monthly payout total for a public stats page.

## FAQ

### Is the Bento Live Revenue KPI Card template free to use?
The Bento Live Revenue KPI Card template is free. Its prompt and the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and you can run the live demo and copy the generated TSX from the code drawer. Commercial or client work needs Pro, which also covers the source code of the demo.

### Does the Bento Live Revenue KPI Card need a charting library or any CDN links?
No. The Bento Live Revenue KPI Card template draws its 24-point sparkline with plain TypeScript Catmull-Rom curve math and React, so there is no charting library and no CDN link in the output. The stack is Vite, React, TypeScript, Tailwind CSS v4, lucide-react and clsx, and the copyable TSX is self-contained.

### Can I change the currency symbol, metric name and growth numbers in the Bento Live Revenue KPI Card?
Yes. The Bento Live Revenue KPI Card template is driven by five variables: the brand name, the metric label, the currency symbol, a baseline 30-day revenue figure and an accent hex color. Change them in the content file and both the rendered card and the copyable TSX update, and the prop bar also lets you switch currency and growth scenario live.

### What makes the Bento Live Revenue KPI Card interactive when you hover or drag the sparkline?
Dragging or hovering across the Bento Live Revenue KPI Card sparkline locks a vertical hairline reticle and a glowing beacon to the nearest bucket point. The readout swaps from the period total to that point's revenue and variance, and a soft Web Audio tick plays per bucket until you release and the counter rolls back to the aggregate.

### How do I install the Bento Live Revenue KPI Card into my own React project?
Run npx vibefather add bento-live-revenue-kpi-card to pull the Bento Live Revenue KPI Card template into your project, or open the collapsible code drawer on the demo and use the one-click TSX copy. The generated component expects Tailwind CSS v4 and shadcn-style tokens, so check your theme variables before pasting.

### How do I install or reuse the Bento Live Revenue KPI Card UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/bento-live-revenue-kpi-card.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add bento-live-revenue-kpi-card) and replace [BRAND], [METRIC_LABEL], [CURRENCY_SYMBOL] and [BASE_AMOUNT] inside Claude Code, Cursor, or Codex.

### Does Bento Live Revenue KPI Card work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Bento Live Revenue KPI Card includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Bento Live Revenue KPI Card in personal and commercial projects?
Bento Live Revenue KPI Card's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Bento Live Revenue KPI Card on VibeFather](https://vibefather.ai/components/bento-live-revenue-kpi-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
