# Bento Live System Status Bar

> Obsidian bento uptime telemetry card with 60-day hover pill bar, region tabs, incident drawer, and Web Audio pings.

<a href="https://vibefather.ai/templates/bento-live-system-status-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/bento-live-system-status-bar/5bff290f-e075-4f45-99fa-f52c49af6948/webp.e05b2aa383.webp" width="100%" alt="Bento Live System Status Bar — Dark Bento System Uptime Status Bar UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/bento-live-system-status-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Bento Live System Status Bar is a standalone pure-stage observability UI component centered on a deep obsidian canvas. Designed for cloud platforms, developer tools, and real-time API products, the compact bento card pairs a softly pulsing emerald status beacon and tabular uptime headline with segmented region tab pills for US-East, EU-Central, and AP-Tokyo. At its heart sits an interactive 60-day health pill bar built from sixty sculpted vertical capsules in emerald, amber, and rose states; hovering, focusing, or tapping any capsule reveals a precision floating tooltip card detailing relative day offset, uptime percentage, p95 latency, and concise incident context without ever displaying calendar years. Beneath the capsule strip, three tabular telemetry micro-tiles display live regional latency, request success rate, and active edge nodes, while an expandable incident log footer opens smoothly inside the card to inspect recent resolved events. Built with React, TypeScript, and Tailwind CSS using zero external network dependencies, the component synthesizes subtle gesture-gated Web Audio telemetry pings on region shifts and interactions, and tucks audio mute, status simulation controls, and a clean copyable shadcn and Tailwind React TypeScript snippet into a collapsed bottom-right corner capsule carrying data-vf-stage-chrome.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [SaaS](../../types/saas.md) |
| Style | [Bento Grid](../../styles/bento.md), [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/bento-live-system-status-bar?case=5bff290f-e075-4f45-99fa-f52c49af6948&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/bento-live-system-status-bar/5bff290f-e075-4f45-99fa-f52c49af6948/shot_desktop.ed0c2269ed.webp" width="100%" alt="Bento Live System Status Bar — Cloud edge telemetry, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Cloud edge telemetry</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/bento-live-system-status-bar?case=5bff290f-e075-4f45-99fa-f52c49af6948&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Copy [prompt.md](prompt.md), or run `npx vibefather add bento-live-system-status-bar` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a bento live system status bar website template with AI?
Copy the prompt from this page or run npx vibefather add bento-live-system-status-bar, replace [BRAND], [STATUS_HEADLINE], [UPTIME_VALUE] and [SERVICE_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Bento Live System Status Bar website template demo?
The Cloud edge telemetry case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Bento Live System Status Bar website template use?
Bento Live System Status Bar is a single-page website template tailored for data & metrics and product launches, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Bento Live System Status Bar website template for a client or a business?
The Bento Live System Status Bar website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Bento Live System Status Bar website template work on mobile?
Yes. Every Bento Live System Status Bar build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Bento Live System Status Bar on VibeFather](https://vibefather.ai/templates/bento-live-system-status-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
