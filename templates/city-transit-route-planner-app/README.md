# City Transit & Route Planner App

> Swiss-style responsive coastal metro & bus route planner PWA with interactive SVG map.

<a href="https://vibefather.ai/templates/city-transit-route-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/city-transit-route-planner-app/206d9c8d-f7a0-42de-a0d6-9ed5c5af3739/webp.21975dcbaf.webp" width="100%" alt="City Transit &amp; Route Planner App — Swiss Style Urban Metro Route Planner PWA built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/city-transit-route-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

City Transit & Route Planner App is a crisp Swiss-style urban mobility PWA built for a fictional coastal city metro network. Designed with true three-breakpoint responsiveness and zero fake phone frames, it renders a bottom four-tab bar (Route, Lines, Nearby, Saved) on mobile screens under 768px and expands into a split interactive map plus itinerary console on tablets and desktops. Under the hood sits a real client-side shortest-path routing engine across 18 fictional coastal stations linked by three color-coded metro lines—Blue Bay Line (#0284C7), Amber Pier Line (#D97706), and Emerald Ridge Line (#059669). Commuters pick any origin and destination, sort results by Fastest Time or Fewest Transfers, and inspect step-by-step boarding instructions with exact stop counts and platform transfer cues. The zoomable stylized SVG network diagram lets riders tap any station to inspect live countdown departures and interchange links. Nearby stops show live ticking arrival minutes, Saved hosts one-tap Home and Work commute cards plus pinned routes persisted in localStorage, and a service status strip surfaces real-time-feeling line advisories. Swap the transit brand, city name, home/work commute stops, and currency fare label in src/content.ts.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/city-transit-route-planner-app?case=206d9c8d-f7a0-42de-a0d6-9ed5c5af3739&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/city-transit-route-planner-app/206d9c8d-f7a0-42de-a0d6-9ed5c5af3739/shot_desktop.8e769342da.webp" width="100%" alt="City Transit &amp; Route Planner App — Alpine valley rail &amp; tram planner, built by GLM-5.4 in ZCode"></a><br>
<b>Alpine valley rail &amp; tram planner</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/city-transit-route-planner-app?case=206d9c8d-f7a0-42de-a0d6-9ed5c5af3739&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/city-transit-route-planner-app?case=f0db240f-9e68-4536-80fc-2e492ba287a4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/city-transit-route-planner-app/f0db240f-9e68-4536-80fc-2e492ba287a4/shot_desktop.6c52c093c0.webp" width="100%" alt="City Transit &amp; Route Planner App — Coastal metro transit companion, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Coastal metro transit companion</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/city-transit-route-planner-app?case=f0db240f-9e68-4536-80fc-2e492ba287a4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Transit app name | HarborLine |
| `[CITY_NAME]` | Fictional coastal city | Port Maris |
| `[HOME_STATION]` | Saved Home station | Seaview Terrace |
| `[WORK_STATION]` | Saved Work station | Central Harbor |
| `[SINGLE_FARE]` | Standard metro fare | $2.75 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add city-transit-route-planner-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A university shuttle service: set BRAND to the campus transport name, CITY_NAME to the campus, and replace the 18 coastal stations with your halls, library and park-and-ride stops.
- A regional bus operator: keep the Nearby and Saved tabs, relabel the three lines to your routes, and update SINGLE_FARE to your ticket price and the advisory ticker to your real service notices.
- A tourist ferry and tram network: rename the lines after your waterfront routes, set HOME_STATION to the main terminal, and rewrite the itinerary copy for visitors rather than daily commuters.
- A civic wayfinding prototype: swap CITY_NAME and the station list for a proposed line, then use the Fastest and Fewest Transfers views to show planners how trips would compare.

## FAQ

### Is there a free transit app template I can build with AI?
The City Transit & Route Planner App on VibeFather is a free template. Its prompt is free for personal, non-commercial use under CC BY-NC 4.0, and you can add it to a project with the VibeFather command line, then hand the prompt to an AI coding agent. Commercial or client work needs a Pro license, and the source code of the live demos comes with Pro.

### How does the route planner work out the fastest trip between two stations?
The City Transit & Route Planner App runs a real client-side shortest-path routing engine over 18 fictional coastal stations linked by three metro lines. You pick an origin and destination, then sort results by Fastest Time or Fewest Transfers. Each result shows a line badge, boarding station, stop count, platform transfer cue, estimated duration and the single fare label.

### Can I change the city, brand and saved commute stops in the transit app?
Yes. The City Transit & Route Planner App collects its editable values in one content file: BRAND for the app name, CITY_NAME for the city shown in the header and map legend, SINGLE_FARE for the fare on route cards, and HOME_STATION and WORK_STATION for the one-tap commute chips. Change those and rewrite the headlines and labels to match your own network.

### Does the transit app save my favourite trips between visits?
The City Transit & Route Planner App keeps saved trips and the Home and Work commute shortcuts in the browser's localStorage, so they survive a page reload on the same device. The Saved tab holds one-tap Home and Work launchers plus any route you add with the Save Trip toggle. Nothing is sent to a server, since the template has no backend.

### What do I need to change before using this route planner for a real bus network?
Start with the transit graph: the City Transit & Route Planner App ships with 18 fictional coastal stations and three lines, so replace those stations, interchanges and line colors with your own network before anything else. Then set BRAND, CITY_NAME, SINGLE_FARE, HOME_STATION and WORK_STATION, and rewrite the service advisory ticker and line names to match your operators.

### How do I build a city transit & route planner app template with AI?
Copy the prompt from this page or run npx vibefather add city-transit-route-planner-app, replace [BRAND], [CITY_NAME], [HOME_STATION] and [WORK_STATION] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the City Transit & Route Planner App template demo?
The Alpine valley rail & tram planner case was built by GLM-5.4 in ZCode; the Coastal metro transit companion case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the City Transit & Route Planner App template use?
City Transit & Route Planner App is a single-page website template tailored for data & metrics and fun & play, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the City Transit & Route Planner App template for a client or a business?
The City Transit & Route Planner App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the City Transit & Route Planner App template work on mobile?
Yes. Every City Transit & Route Planner App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [City Transit & Route Planner App on VibeFather](https://vibefather.ai/templates/city-transit-route-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
