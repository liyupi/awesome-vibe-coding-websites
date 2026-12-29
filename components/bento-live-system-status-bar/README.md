# Bento Live System Status Bar

> Obsidian bento uptime telemetry card with 60-day hover pill bar, region tabs, incident drawer, and Web Audio pings.

<a href="https://vibefather.ai/components/bento-live-system-status-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/bento-live-system-status-bar/5bff290f-e075-4f45-99fa-f52c49af6948/webp.e05b2aa383.webp" width="100%" alt="Bento Live System Status Bar — Dark Bento System Uptime Status Bar UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/bento-live-system-status-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Bento Live System Status Bar is a standalone pure-stage observability UI component centered on a deep obsidian canvas. Designed for cloud platforms, developer tools, and real-time API products, the compact bento card pairs a softly pulsing emerald status beacon and tabular uptime headline with segmented region tab pills for US-East, EU-Central, and AP-Tokyo. At its heart sits an interactive 60-day health pill bar built from sixty sculpted vertical capsules in emerald, amber, and rose states; hovering, focusing, or tapping any capsule reveals a precision floating tooltip card detailing relative day offset, uptime percentage, p95 latency, and concise incident context without ever displaying calendar years. Beneath the capsule strip, three tabular telemetry micro-tiles display live regional latency, request success rate, and active edge nodes, while an expandable incident log footer opens smoothly inside the card to inspect recent resolved events. Built with React, TypeScript, and Tailwind CSS using zero external network dependencies, the component synthesizes subtle gesture-gated Web Audio telemetry pings on region shifts and interactions, and tucks audio mute, status simulation controls, and a clean copyable shadcn and Tailwind React TypeScript snippet into a collapsed bottom-right corner capsule carrying data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Bento Grid, Minimal, Dark |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/bento-live-system-status-bar.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/bento-live-system-status-bar?case=5bff290f-e075-4f45-99fa-f52c49af6948&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/bento-live-system-status-bar/5bff290f-e075-4f45-99fa-f52c49af6948/shot_desktop.ed0c2269ed.webp" width="100%" alt="Bento Live System Status Bar — Cloud edge telemetry, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Cloud edge telemetry</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/bento-live-system-status-bar?case=5bff290f-e075-4f45-99fa-f52c49af6948&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Cloud Platform Name | Vektor Cloud |
| `[STATUS_HEADLINE]` | Operational Status Headline | All Systems Operational |
| `[UPTIME_VALUE]` | Default 60-Day Uptime Percentage | 99.98% |
| `[SERVICE_LABEL]` | Monitored Service Scope Label | Edge Compute & Telemetry API |
| `[INCIDENT_HEADING]` | Expandable Incident Log Heading | Recent Incident Log |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/bento-live-system-status-bar.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add bento-live-system-status-bar`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A cloud platform team: set the brand to your product, replace the three region arrays with your real edges, and point the incident log at your recent resolved events.
- A developer-tools startup launching an API: keep the status headline and uptime figure, swap the service scope label for your API name, and publish the card as a standalone status page.
- A founder demoing reliability to investors: use the simulation controls to preview degraded and fault states, then record the 60-day bar and tooltip as a product walkthrough.
- A design team embedding a health widget: copy the exported React and Tailwind CSS snippet into your dashboard and change only the region tabs and telemetry tiles to match your product.

## FAQ

### What does the Bento Live System Status Bar template actually include?
The Bento Live System Status Bar template is one centered status card on a solid obsidian stage. It includes a pulsing emerald beacon with a tabular uptime headline, region tabs for US-East, EU-Central and AP-Tokyo, a 60-day pill bar whose capsules reveal a tooltip with relative day offset, uptime, p95 latency and incident note, three telemetry tiles, and an expandable incident log. A collapsed corner capsule holds mute, simulation controls and a copyable React and Tailwind CSS snippet.

### How do I change the brand name, status headline and uptime figure?
Set the brand, status headline, uptime value, service scope label and incident heading in the template's content file, then rewrite the surrounding copy to match. The default values are Vektor Cloud, All Systems Operational, 99.98% and Edge Compute & Telemetry API. The three regions, their 60-day telemetry arrays and their incident entries live in the same content file, so you can replace the sample data with your own figures without touching the card layout.

### How does the 60-day uptime bar and its hover tooltip work?
The 60-day bar renders sixty vertical capsules in emerald, amber and rose states, one per day. Hovering, focusing or tapping a capsule raises it and opens a floating dark tooltip above it, clamped inside the card so it never clips. The tooltip shows the relative day offset, a status badge, uptime percentage, p95 latency in milliseconds and a one-line incident detail. No calendar dates or years appear anywhere.

### Can I connect the status card to my own real monitoring data?
The Bento Live System Status Bar template ships with deterministic sample telemetry and no backend or external APIs, so it works as a static build. To show live data, replace the region arrays and incident entries in the content file with values fetched from your own monitoring service, keeping the same shape: region name, uptime, p95 latency, success rate, node count and per-day status. The card, tooltip and incident drawer need no changes.

### What are the Web Audio pings and how do I turn them off?
The Bento Live System Status Bar template synthesizes its sounds with the Web Audio API and no audio files: a soft harmonic ping when you switch regions, a damped tick when you hover a degraded day, and a mechanical click when the incident drawer opens. Sound only plays after a first click, key press or pointer gesture. The mute toggle sits in the collapsed corner capsule, and the simulation controls let you preview fault states.

### How do I install or reuse the Bento Live System Status Bar UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/bento-live-system-status-bar.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add bento-live-system-status-bar) and replace [BRAND], [STATUS_HEADLINE], [UPTIME_VALUE] and [SERVICE_LABEL] inside Claude Code, Cursor, or Codex.

### Does Bento Live System Status Bar work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Bento Live System Status Bar includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Bento Live System Status Bar in personal and commercial projects?
Bento Live System Status Bar's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Bento Live System Status Bar on VibeFather](https://vibefather.ai/components/bento-live-system-status-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
