# Bento Metric Cards UI Kit

> 12 interactive Swiss & SaaS Bento KPI metric cards with live sparklines, heatmaps, ring gauges, theme toggle & 1-click TSX/Tailwind copy.

<a href="https://vibefather.ai/templates/bento-metric-cards-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/bento-metric-cards-ui-kit/1090ec13-f1b7-4495-8dfa-c8bd2f05bb50/webp.52c8e075e1.webp" width="100%" alt="Bento Metric Cards UI Kit — 12 Interactive Bento Metric &amp; KPI Cards UI Kit built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/bento-metric-cards-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A production-ready collection of 12 interactive Bento KPI and telemetry cards designed for SaaS dashboards, analytics apps, and founder status pages. Includes smooth SVG sparklines with pointer scrub tooltips, contribution heatmaps, revenue split bars, latency percentile histograms, live uptime grids, and goal progress rings — with Light/Dark theme switch, live mock-data refresh, and 1-click React/Tailwind copy.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), UI Kit |
| Style | [Bento Grid](../../styles/bento.md), [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md) |
| Effects | Micro-interactions, SVG Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Cursor |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/bento-metric-cards-ui-kit?case=1090ec13-f1b7-4495-8dfa-c8bd2f05bb50&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/bento-metric-cards-ui-kit/1090ec13-f1b7-4495-8dfa-c8bd2f05bb50/shot_desktop.89b1c26869.webp" width="100%" alt="Bento Metric Cards UI Kit — MetricGrid — Swiss Bento Telemetry Cards, built by Claude Opus 5.6 in Cursor"></a><br>
<b>MetricGrid — Swiss Bento Telemetry Cards</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Cursor · <a href="https://vibefather.ai/templates/bento-metric-cards-ui-kit?case=1090ec13-f1b7-4495-8dfa-c8bd2f05bb50&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[KIT_TITLE]` | Component kit title | Bento Metric Cards |
| `[PRIMARY_METRIC]` | Hero revenue figure | $94,280 |
| `[WORKSPACE_NAME]` | Sample workspace name | Meridian Analytics |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add bento-metric-cards-ui-kit` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An indie founder's status page: set WORKSPACE_NAME to your product, point the uptime strip and latency histogram at your own checks, and keep the revenue sparkline as the hero card.
- A developer tools team building a shared analytics view: switch the accent palette to Cobalt, replace the channel attribution bar with your plan mix, and link each card's Copy Code drawer to your internal component docs.
- A product designer prototyping a pricing dashboard: set PRIMARY_METRIC to the plan figure, swap the cohort retention matrix for churn by cohort, and use the 7D/30D/90D/1Y switcher to preview each view.
- An agency pitching analytics work: replace the workspace name with the client's, keep the goal milestone track and pass-rate donut ring, and export single cards as TSX samples for the proposal.

## FAQ

### What do the 12 Bento Metric Cards UI Kit cards actually show?
The Bento Metric Cards UI Kit includes 12 interactive cards: a scrubbable area sparkline revenue card, a 90-day service uptime bar strip, a semi-circular radial quota gauge, a stacked channel attribution bar, a P50/P95/P99 API latency histogram, a 7×12 activity contribution heatmap, a live active regions dot-matrix map, a multi-currency wallet switcher, a goal milestone progress track, a cohort retention matrix, a build pipeline pass-rate donut ring and a real-time event velocity ticker.

### Can I copy the TSX and Tailwind code for a single card instead of the whole kit?
Yes. Clicking Copy Code on any card in the Bento Metric Cards UI Kit opens a slide-over inspector showing that card on its own with production React and Tailwind TSX and a matching AI prompt. The snippet uses clean npm imports and no external CDN links, so you can paste one card into an existing dashboard without bringing in the full grid.

### Is there a free prompt for building a SaaS dashboard metric card library with AI?
The Bento Metric Cards UI Kit prompt is free for personal, non-commercial use under CC BY-NC 4.0, and the DESIGN.md is free as well. Commercial or client work needs a VibeFather Pro license. The prompt describes the 12-card Bento grid, the Light/Dark toggle, the 7D/30D/90D/1Y timeframe switcher and the accent colour picker in full.

### How do I change the revenue figure and workspace name in the Bento Metric Cards UI Kit?
The Bento Metric Cards UI Kit prompt exposes four values: KIT_TITLE for the kit heading, PRIMARY_METRIC for the hero revenue figure on the lead sparkline card, WORKSPACE_NAME for the sample workspace shown in the studio header, and CREDIT for the footer link. Replace them in the prompt before you run it, and rewrite any headline or label that references the defaults.

### Does the Bento Metric Cards UI Kit need a backend or live data to work?
No. The Bento Metric Cards UI Kit ships with deterministic mock datasets for the 7D, 30D, 90D and 1Y timeframes, and the Shuffle Live Data button regenerates them in the browser. The build produces static files with no backend, no server code and no external API calls, so you can wire the cards to a real endpoint later or leave them as a demo.

### How do I build a bento metric cards UI kit website template with AI?
Copy the prompt from this page or run npx vibefather add bento-metric-cards-ui-kit, replace [KIT_TITLE], [PRIMARY_METRIC] and [WORKSPACE_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Bento Metric Cards UI Kit website template demo?
The MetricGrid — Swiss Bento Telemetry Cards case was built by Claude Opus 5.6 in Cursor. Each build used the published prompt with nothing added.

### What tech stack and pages does the Bento Metric Cards UI Kit website template use?
Bento Metric Cards UI Kit is a single-page website template tailored for data & metrics and showcasing work, built with React, Tailwind CSS and Typescript and micro-interactions and svg animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Bento Metric Cards UI Kit website template for a client or a business?
The Bento Metric Cards UI Kit website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Bento Metric Cards UI Kit website template work on mobile?
Yes. Every Bento Metric Cards UI Kit build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Bento Metric Cards UI Kit on VibeFather](https://vibefather.ai/templates/bento-metric-cards-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
