# Website Analytics Dashboard

> Follow a publication’s traffic from the overview to the article, referral or campaign behind it.

<a href="https://vibefather.ai/templates/website-analytics-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/website-analytics-dashboard/defc9487-5d03-48bd-be39-b5c28bb710be/webp.f04290a506.webp" width="100%" alt="Website Analytics Dashboard — Privacy-Friendly Blog Traffic Reports built by GPT-6.2 Astra and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/website-analytics-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

This analytics workspace gives a small publication a way to investigate its readership without connecting a tracking service. It opens on a populated report with a visitor trend, the previous period and an article ranking. A second series shows pageviews. Moving along the plot reveals the counts behind each point. Selecting an article limits every report to its traffic, and selecting a country or referral source narrows the same audience again.

Ninety days of anonymous sample activity feed the summary, the campaign table and the device and browser breakdowns. The source adapter is separate from the display components, so a publisher can replace the sample with aggregated traffic from an existing service. The range selector supports presets and a custom window. A zero-result combination leaves the filters within reach and gives the reader a direct way back.

Editors can define a goal around an article or action, assemble the steps that lead to it, and inspect how many sessions make it from one step to the next. A sharing control opens a read-only version of the current report with its range and filters intact. The overview works in light and dark modes. On a narrow screen the plot, active filters and most-read articles move ahead of the detailed tables. Change the publication, its sections and its domain to put the same investigative workflow to use for a different editorial desk.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | React 19 + Vite + Vanilla CSS |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Astra](../../models/gpt-6-2-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/website-analytics-dashboard?case=defc9487-5d03-48bd-be39-b5c28bb710be&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/website-analytics-dashboard/defc9487-5d03-48bd-be39-b5c28bb710be/shot_desktop.ad22298e4c.webp" width="100%" alt="Website Analytics Dashboard — Fieldwork publication, built by GPT-6.2 Astra in Codex"></a><br>
<b>Fieldwork publication</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Astra in Codex · <a href="https://vibefather.ai/templates/website-analytics-dashboard?case=defc9487-5d03-48bd-be39-b5c28bb710be&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/website-analytics-dashboard?case=c408f5e6-8c5b-4c85-bcdd-c81a9eb6e9da&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/website-analytics-dashboard/c408f5e6-8c5b-4c85-bcdd-c81a9eb6e9da/shot_desktop.f7352b2ba6.webp" width="100%" alt="Website Analytics Dashboard — Timber journal, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Timber journal</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/website-analytics-dashboard?case=c408f5e6-8c5b-4c85-bcdd-c81a9eb6e9da&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Analytics workspace | Index Lantern |
| `[PUBLICATION]` | Publication | Fieldwork Dispatch |
| `[DOMAIN]` | Publication domain | fieldwork.example |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add website-analytics-dashboard` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A local newsroom: set PUBLICATION to your masthead and DOMAIN to your site, then rewrite the top pages and referrer rankings for your sections and the outlets that link to you.
- A newsletter operator: keep the workspace name, replace the article ranking with your issues, and rename the seeded newsletter signup goal to match your own subscribe action.
- A membership desk: use the funnel builder to trace visits from an article to a join page, and adjust the country ranking to the regions where your members live.
- A freelance audience consultant: change BRAND to your studio, set the publication to a client outlet, and share read-only reports with the range and filters already locked in.

## FAQ

### Does the Website Analytics Dashboard template connect to Google Analytics or another tracking service?
No. The Website Analytics Dashboard template runs on ninety days of anonymous sample activity held in one replaceable data adapter, with no tracker, consent dialog, backend or external API. A publisher can swap the sample adapter for aggregated traffic from an existing service, keeping the display components and the investigative workflow unchanged.

### What can I change in the Website Analytics Dashboard template to make it my own publication?
Set BRAND to your analytics workspace name, PUBLICATION to your outlet and DOMAIN to its address. The prompt asks you to rewrite every headline, paragraph, label and ranking entry for those values, and to keep the sections, colors, type and motion as described. Sections and article rankings come from the same content module, so one edit updates the report.

### How do I share a filtered report from the Website Analytics Dashboard with an editor?
Use the Share report control. The Website Analytics Dashboard template copies a working link that encodes the selected range, every active filter and any custom goal or funnel definitions needed to reproduce the view. Opening that link shows a read-only report with the publication header and a Read-only label, without edit controls or access to personal local settings.

### Can I build goals and funnels for newsletter signups in the Website Analytics Dashboard?
Yes. The Goals & funnels page seeds two working goals, one of them a newsletter signup, and lets you add, rename or delete goals with event or path conditions. The funnel builder starts with a three-step reading funnel; you can add, remove and reorder steps, name and save it, and see drop-off and conversion counts that recompute under stacked filters.

### Is there a free website analytics dashboard template I can build with AI?
Yes. The Website Analytics Dashboard template is free and its published prompt is available for personal, non-commercial use under CC BY-NC 4.0, as is every DESIGN.md. Commercial or client work needs a Pro license. Two live demos are published: a Fieldwork publication built with GPT-6.2 Astra in Codex and a Timber journal built with Gemini 4 Neon in Antigravity.

### How do I build a website analytics dashboard with AI?
Copy the prompt from this page or run npx vibefather add website-analytics-dashboard, replace [BRAND], [PUBLICATION] and [DOMAIN] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Website Analytics Dashboard demo?
The Fieldwork publication case was built by GPT-6.2 Astra in Codex; the Timber journal case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Website Analytics Dashboard template use?
Website Analytics Dashboard is a 4-page site built with React, with micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Website Analytics Dashboard template for a client or a business?
The Website Analytics Dashboard prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Website Analytics Dashboard template work on mobile?
Yes. Every Website Analytics Dashboard build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Website Analytics Dashboard on VibeFather](https://vibefather.ai/templates/website-analytics-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
