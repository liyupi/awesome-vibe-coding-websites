# Bento Live Server Heatmap Grid

> Dark bento 16x7 server throughput heatmap with 5 intensity tiers, floating metric tooltip, range tabs, and palette switcher.

<a href="https://vibefather.ai/templates/bento-live-server-heatmap-grid?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/bento-live-server-heatmap-grid/90d06dcb-08a4-4f35-ad5c-19b276b474f1/webp.607d3d9370.webp" width="100%" alt="Bento Live Server Heatmap Grid — Dark Bento Server Throughput Heatmap Grid built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/bento-live-server-heatmap-grid?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Bento Live Server Heatmap Grid is a high-clarity developer observability component framed on a pure deep obsidian studio canvas. Built with zero permanent dashboard navigation, marketing hero copy, sidebars, or footers, the centered bento telemetry card distills real-time edge cluster load into an ultra-clean 16 by 7 matrix of 112 calibrated micro-cells spanning five perceptual luminance levels. Resting already focused on a high-load hotspot cell, a sleek floating glass inspection tooltip displays structured live cell telemetry—showing slot number, exact request volume, and p99 latency—and glides smoothly above any cell as you sweep across the grid without clipping card boundaries. Compact segmented range tabs switch seamlessly between 7D, 30D, and 90D deterministic throughput profiles, cascading cell luminance transitions while updating three bottom tabular KPI tiles for peak load, median p99 latency, and total window volume. Directly beside the range tabs sits a three-swatch palette switcher cycling instantaneously across Emerald, Cyan, and Amber intensity ramps along with the calibrated five-step legend. Sweeping over cells emits a whisper-quiet, intensity-pitched micro-tick synthesized purely via gesture-gated Web Audio API. Engineered in React, TypeScript, and Tailwind CSS with self-hosted Inter and JetBrains Mono fonts and zero external network calls, it tucks audio mute, grid inspection controls, and a copyable shadcn and Tailwind React TypeScript snippet into a collapsed bottom-right floating pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [SaaS](../../types/saas.md) |
| Style | [Bento Grid](../../styles/bento.md), [Dark](../../styles/dark.md), [Technical](../../styles/technical.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/bento-live-server-heatmap-grid?case=90d06dcb-08a4-4f35-ad5c-19b276b474f1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/bento-live-server-heatmap-grid/90d06dcb-08a4-4f35-ad5c-19b276b474f1/shot_desktop.d47595d526.webp" width="100%" alt="Bento Live Server Heatmap Grid — Edge mesh throughput, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Edge mesh throughput</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/bento-live-server-heatmap-grid?case=90d06dcb-08a4-4f35-ad5c-19b276b474f1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Edge Infrastructure Brand | Kestrel Edge |
| `[CLUSTER_NAME]` | Monospace Server Cluster ID | us-east-mesh-01 |
| `[METRIC_UNIT]` | Throughput Unit Suffix | req |
| `[UPTIME_BADGE]` | Live Availability Pill Text | 99.98% LIVE |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add bento-live-server-heatmap-grid` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An observability startup: set [BRAND] to your product name, [CLUSTER_NAME] to a customer region, and [METRIC_UNIT] to ops so the card works as a live load widget.
- A frontend engineer building a contribution heatmap: keep the 16 by 7 matrix and range tabs, swap the shard labels for weeks and set [METRIC_UNIT] to commits.
- A developer tools team: point [UPTIME_BADGE] at your status page wording and use the Controls popover to highlight the peak slot during demos.
- A startup founder preparing a launch page: set [BRAND] and [CLUSTER_NAME] to your edge cluster and drop the card into a dark section as the live metric.

## FAQ

### Is the Bento Live Server Heatmap Grid free to use, and what can I do with the prompt?
The Bento Live Server Heatmap Grid is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and study it on your own. Commercial work, client projects and the demo source code require Pro membership, which also unlocks the full prompt for Pro templates.

### How do I change the brand name, cluster ID and metric unit in the heatmap?
Open the content file and edit the four variables: [BRAND] sets the cluster identity in the card header, [CLUSTER_NAME] sets the monospace cluster badge, [METRIC_UNIT] sets the suffix shown in the floating tooltip (req, ops, jobs), and [UPTIME_BADGE] sets the availability pill. Rewrite the header copy to match your values and keep the layout, colors and motion unchanged.

### How does the floating inspection tooltip work when I hover over the 112 cells?
Hovering, clicking or focusing any cell in the 16 by 7 matrix glides a dark glass tooltip above that cell, showing the slot number, exact request volume and p99 latency plus a shard badge and intensity dot. The tooltip clamps left and right inside the card so edge cells never clip, and flips below the top row. The card loads already focused on the Slot 14 hotspot on row N03.

### Can I switch the heatmap between 7D, 30D and 90D ranges and change the color palette?
Yes. The segmented range tabs inside the bento card switch between 7D, 30D and 90D deterministic throughput profiles, cascading the cell luminance and updating the three bottom KPI tiles for peak load, median p99 latency and total window volume. Beside the tabs, the Emerald, Cyan and Amber palette pills switch all 112 cells, the focus glow, status LED and five-step legend.

### What does the heatmap sound like, and can I turn the hover ticks off?
Sweeping across cells emits a quiet, intensity-pitched micro-tick synthesized with the Web Audio API, with no external audio files, and range or palette switches add a short detent click. Audio only starts after your first interaction. A mute toggle sits in the collapsed bottom-right corner pill alongside the Controls popover, which also holds the Live Pulse Shimmer toggle, Inspect Peak Cell and Reset View.

### How do I build a bento live server heatmap grid website template with AI?
Copy the prompt from this page or run npx vibefather add bento-live-server-heatmap-grid, replace [BRAND], [CLUSTER_NAME], [METRIC_UNIT] and [UPTIME_BADGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Bento Live Server Heatmap Grid website template demo?
The Edge mesh throughput case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Bento Live Server Heatmap Grid website template use?
Bento Live Server Heatmap Grid is a single-page website template tailored for data & metrics and product launches, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Bento Live Server Heatmap Grid website template for a client or a business?
The Bento Live Server Heatmap Grid website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Bento Live Server Heatmap Grid website template work on mobile?
Yes. Every Bento Live Server Heatmap Grid build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Bento Live Server Heatmap Grid on VibeFather](https://vibefather.ai/templates/bento-live-server-heatmap-grid?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
