# Bento Metric Cards UI Kit

> 12 interactive Swiss & SaaS Bento KPI metric cards with live sparklines, heatmaps, ring gauges, theme toggle & 1-click TSX/Tailwind copy.

<a href="https://vibefather.ai/templates/bento-metric-cards-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/bento-metric-cards-ui-kit/1090ec13-f1b7-4495-8dfa-c8bd2f05bb50/webp.44cb7add3f.webp" width="100%" alt="Bento Metric Cards UI Kit — 12 Interactive Bento Metric &amp; KPI Cards UI Kit built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/bento-metric-cards-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A production-ready collection of 12 interactive Bento KPI and telemetry cards designed for SaaS dashboards, analytics apps, and founder status pages. Includes smooth SVG sparklines with pointer scrub tooltips, contribution heatmaps, revenue split bars, latency percentile histograms, live uptime grids, and goal progress rings — with Light/Dark theme switch, live mock-data refresh, and 1-click React/Tailwind copy.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [UI Kit](../../types/ui-kit.md) |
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
<a href="https://vibefather.ai/templates/bento-metric-cards-ui-kit?case=1090ec13-f1b7-4495-8dfa-c8bd2f05bb50&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/bento-metric-cards-ui-kit/1090ec13-f1b7-4495-8dfa-c8bd2f05bb50/shot_desktop.bc1af6b80a.webp" width="100%" alt="Bento Metric Cards UI Kit — MetricGrid — Swiss Bento Telemetry Cards, built by Claude Opus 5.6 in Cursor"></a><br>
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

- An indie founder building a status page: set the workspace name to your product and the headline metric to monthly recurring revenue, then swap the uptime strip for your own service checks.
- A developer tools team shipping an API: replace the latency histogram and pipeline ring with your P50/P95/P99 figures and build pass rate, keeping the dark theme as the default.
- A product designer pitching a metrics redesign: keep the timeframe switcher and accent picker as the demo frame, and set the kit title to the client's dashboard name.
- An analytics agency assembling a client report: point the channel attribution bar and cohort matrix at the client's numbers, then copy the cards that fit into the deliverable.

## FAQ

### Is the Bento Metric Cards UI Kit free to use on my own dashboard?
The Bento Metric Cards UI Kit prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work, including a revenue-generating SaaS dashboard, needs a VibeFather Pro license. Pro members get the full prompt and the source code of the demo, which was built by Claude Opus 5.6 in Cursor.

### What metric cards come in the Bento Metric Cards UI Kit?
The Bento Metric Cards UI Kit includes 12 interactive cards: a scrubbable revenue sparkline with crosshair tooltips, a 90-day uptime bar strip, a semi-circular quota gauge, a stacked channel attribution bar, a P50/P95/P99 latency histogram, a 7x12 activity heatmap, an active regions dot map, a multi-currency wallet switcher, a goal milestone track with target slider, a cohort retention matrix, a build pipeline pass-rate ring, and a live event velocity ticker.

### How do I copy one card's React and Tailwind code out of the kit?
Clicking Copy Code on any card in the Bento Metric Cards UI Kit opens a slide-over inspector showing the isolated card plus its production React and Tailwind CSS TSX, with clean npm imports and no CDN links. You can copy the TSX or copy the AI prompt from the same drawer, then paste the card into your own dashboard project.

### Can I change the colors, timeframe and sample data in the Bento Metric Cards UI Kit?
The Bento Metric Cards UI Kit has a control bar with a 7D, 30D, 90D and 1Y timeframe switcher that animates all 12 cards together, a Light and Dark theme toggle, an accent swatch picker for Emerald, Cobalt, Amber and Coral, and a Shuffle Live Data button. The editable variables are the kit title, the workspace name and the headline revenue figure on the lead sparkline card.

### Do I need a backend or external chart library to run these metric cards?
No. The Bento Metric Cards UI Kit ships as a static Vite, React, Typescript and Tailwind CSS build with no backend, no server code and no external APIs. Charts are inline SVG and the Inter and JetBrains Mono fonts are self-hosted, so the demo runs from static files and the sample data is deterministic for each timeframe.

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
