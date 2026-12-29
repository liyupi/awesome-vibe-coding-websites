# Ride-Hailing & Carpool Mobile App <sup>PRO</sup>

> Monochrome obsidian-and-white ride-hailing and carpool mobile app with interactive vector map, fare sheet, and live driver tracking.

<a href="https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/ride-hailing-carpool-mobile-app/aa0f4e75-a4c1-42ac-840a-63742c0b8f52/webp.e7490d2298.webp" width="100%" alt="Ride-Hailing &amp; Carpool Mobile App — Monochrome Ride-Hailing &amp; Carpool Mobile App built by Claude Opus 5.6 and GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This mobile-first urban ride-hailing and commuter carpool application is designed for electric mobility startups, city transit collectives, and shared-commute platforms that prioritize stark utility clarity and fast thumb-driven booking. On mobile screens at or below 640px, the app renders edge-to-edge with a full-bleed vector street map, floating origin and destination controls, an expandable fare comparison bottom sheet, and a compact four-tab navigation bar with zero horizontal overflow. On desktop viewports (1440x900), the interactive mobile viewport sits cleanly inside a sleek architectural studio stage paired with a live scenario dispatch rail so product reviewers can test route presets, carpool matching, driver approach phases, and safety sharing without commercial phone bezels. Styled around crisp monochrome obsidian and porcelain white with an electric emerald route polyline and cobalt transit accents, the default MetroGlide showcase draws its entire interactive city street grid, patrolling vehicles, route path, and driver tracking markers purely in inline SVG with zero external map tile requests. Commuters can tap quick neighborhood presets, compare transparent Eco, Comfort, and Carpool fares with ETA and carbon savings, request a matched driver with a live approaching vehicle animation and four-digit boarding PIN, send quick pickup messages, toggle live trip safety sharing with trusted contacts, and review saved places and receipts persisted in localStorage.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Stark Monolith Grid](../../styles/stark-grid.md), [Calm Modular Workspace](../../styles/calm-workspace.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?case=aa0f4e75-a4c1-42ac-840a-63742c0b8f52&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ride-hailing-carpool-mobile-app/aa0f4e75-a4c1-42ac-840a-63742c0b8f52/shot_desktop.a0d25ca8f3.webp" width="100%" alt="Ride-Hailing &amp; Carpool Mobile App — Campus shuttle carpool app, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Campus shuttle carpool app</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?case=aa0f4e75-a4c1-42ac-840a-63742c0b8f52&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?case=8158aea4-447e-4adf-a3aa-18cba35d28aa&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ride-hailing-carpool-mobile-app/8158aea4-447e-4adf-a3aa-18cba35d28aa/shot_desktop.83874822ad.webp" width="100%" alt="Ride-Hailing &amp; Carpool Mobile App — Urban EV mobility app, built by GPT-6.3 Astra in Codex"></a><br>
<b>Urban EV mobility app</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?case=8158aea4-447e-4adf-a3aa-18cba35d28aa&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Mobility app brand name | MetroGlide |
| `[CITY_ZONE]` | Operating city district | Harbor Metro Core |
| `[PRIMARY_CTA]` | Confirm ride CTA label | Confirm Ride |
| `[DEFAULT_PICKUP]` | Default pickup landmark | Cedar Loft · 412 Pine Ave |
| `[SAFETY_CONTACT]` | Default trusted safety contact | Claire Lin |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An electric scooter or bike-share operator: set BRAND to your fleet name, swap the Eco and Comfort tiers for scooter and e-bike rates, and rename the carpool corridors to your docking zones.
- A university campus shuttle service: set CITY_ZONE to your campus district, replace neighborhood presets with dorm and library stops, and point the Carpool tier at student ride sharing.
- A corporate commuter program: set DEFAULT_PICKUP to your office address, add employee shuttle corridors, and set SAFETY_CONTACT to your facilities desk for trip safety sharing.
- A city transit collective: rewrite the corridor cards for your bus and rail lines, keep the fare sheet for feeder ride pricing, and use the receipts tab as a trip log for riders.

## FAQ

### Does the Ride-Hailing & Carpool Mobile App template need a real map API or backend?
No. The Ride-Hailing & Carpool Mobile App template draws its entire city street grid, patrolling vehicles, route polyline and driver markers in inline SVG, with no external map tile requests and no backend or server code. Ride state, saved places, quick messages and receipts persist in the browser, so the demo runs as static files you can host anywhere.

### What do I change first to make this ride-hailing app my own?
Set BRAND to your mobility company name, CITY_ZONE to the district you operate in, and DEFAULT_PICKUP to your default origin landmark. Then update PRIMARY_CTA for your confirm button label and SAFETY_CONTACT for the trusted contact shown when Trip Safety Share is on. All copy lives in one content file, so headlines and corridor cards can be rewritten for your city without touching the layout.

### Can I use the Ride-Hailing & Carpool Mobile App template for a client's mobility startup?
Commercial and client work needs a VibeFather Pro membership. The Ride-Hailing & Carpool Mobile App template is a Pro template: its brief, stack and variables are shown publicly, while the full prompt and the demo source code come with Pro. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only.

### How does the carpool and fare comparison work in the demo?
The Ride-Hailing & Carpool Mobile App template opens an expandable bottom sheet that compares Eco, Comfort and Carpool fares with ETAs and carbon savings. Tapping a tier and confirming matches you with a fictional driver, plays an approaching vehicle animation along the emerald route line, and shows a four-digit boarding PIN. Carpool matching and corridor cards are driven by the route presets and fleet data in the content file.

### Which AI coding agents can build this mobile app template?
The two live demos of the Ride-Hailing & Carpool Mobile App were built from the same published prompt by GPT-6.3 Astra in Codex and Claude Opus 5.6 in Claude Code. Any agent that can run a Vite and React project should follow the prompt, and you can install the template into your project with the VibeFather CLI. Comparison pages on VibeFather show how models differ on these prompts.

### How do I build a Ride-Hailing & carpool mobile app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add ride-hailing-carpool-mobile-app, replace [BRAND], [CITY_ZONE], [PRIMARY_CTA] and [DEFAULT_PICKUP] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Ride-Hailing & Carpool Mobile App template demo?
The Campus shuttle carpool app case was built by Claude Opus 5.6 in Claude Code; the Urban EV mobility app case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Ride-Hailing & Carpool Mobile App template use?
Ride-Hailing & Carpool Mobile App is a 4-page website template tailored for bookings & reservations, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Ride-Hailing & Carpool Mobile App template free to use?
Ride-Hailing & Carpool Mobile App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Ride-Hailing & Carpool Mobile App template work on mobile?
Yes. Every Ride-Hailing & Carpool Mobile App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Ride-Hailing & Carpool Mobile App on VibeFather](https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
