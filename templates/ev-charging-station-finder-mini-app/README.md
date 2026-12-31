# EV Charging Station Finder Mini-App <sup>PRO</sup>

> Dark EV charging mini-app with vector hub map, 350kW stall hold, live SOC gauge, kW curve & route planner.

<a href="https://vibefather.ai/templates/ev-charging-station-finder-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/ev-charging-station-finder-mini-app/c07be6a1-6cf1-4774-9fb2-6d8ef9786d6f/webp.4650945563.webp" width="100%" alt="EV Charging Station Finder Mini-App — Dark EV Charging Map &amp; Telemetry Mini-App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/ev-charging-station-finder-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

EV Charging Station Finder Mini-App is a dark, futuristic electric-vehicle fast-charging network finder, stall reservation cockpit, and live battery telemetry web app built entirely with crisp procedural SVG and Canvas instruments. Designed for EV charging operators, fleet platforms, and mobility startups, it adapts seamlessly across phones, tablets, and desktops without any artificial device bezel. On narrow viewports it renders a sleek full-bleed mobile app with a compact vehicle-SOC top bar and fixed bottom navigation tabs; on tablets and desktops it expands into an adaptive left instrument rail paired with a full-height split vector charging map and telemetry workspace. Drivers can explore a procedural dark city charging map with clickable 350kW and 150kW hub pins, inspect live stall-by-stall bay availability, reserve a charger bay with an active countdown hold, and compare off-peak versus peak tariff costs across a 24-hour rate bar. Switching to the live charging cockpit reveals a simulated scan-to-charge experience anchored by an animated radial SVG State-of-Charge arc gauge, a real-time kW charging power taper curve, thermal and voltage readouts, an adjustable charge limit slider, and fast-forward playback that saves completed sessions straight into receipt history. A built-in corridor range-anxiety stop planner computes optimal fast-charge stops based on vehicle battery physics, weather, and arrival buffer, while all hub catalogs, vehicles, tariffs, and routes live in a single src/content.ts file backed by localStorage persistence.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Dark](../../styles/dark.md), [Futuristic](../../styles/futuristic.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/ev-charging-station-finder-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ev-charging-station-finder-mini-app?case=c07be6a1-6cf1-4774-9fb2-6d8ef9786d6f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ev-charging-station-finder-mini-app/c07be6a1-6cf1-4774-9fb2-6d8ef9786d6f/shot_desktop.aacb09a436.webp" width="100%" alt="EV Charging Station Finder Mini-App — Urban EV Fast-Charge Network, built by GPT-6.3 Astra in Codex"></a><br>
<b>Urban EV Fast-Charge Network</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/ev-charging-station-finder-mini-app?case=c07be6a1-6cf1-4774-9fb2-6d8ef9786d6f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Charging network name | VoltGrid Mobility |
| `[CITY]` | Metro city name | Bayhaven |
| `[VEHICLE_NAME]` | Default EV profile name | Veloce E-GT 800V |
| `[FLAGSHIP_HUB]` | Flagship 350kW hub name | Harborline HyperHub |
| `[CURRENCY]` | Currency symbol | $ |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/ev-charging-station-finder-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A regional charging operator: set [BRAND] and [CITY] to your network, replace the hub list with your 350kW and 150kW sites, and adjust the 24-hour tariff bar to your rates.
- A fleet manager running delivery vans: set [VEHICLE_NAME] to your fleet model, tune the charging model to your battery curves, and use the corridor planner for depot-to-route stops.
- A mobility startup pitching investors: keep the dark cockpit and SOC gauge, set [FLAGSHIP_HUB] to your pilot location, and preload session receipts that reflect your tariff structure.
- An EV rental or car-share service: rename [BRAND] to your fleet, set [CURRENCY] to your market, and point the bay reservation hold at your own charger inventory.

## FAQ

### How do I rename the charging network, city and flagship hub in the EV Charging Station Finder Mini-App?
The EV Charging Station Finder Mini-App keeps its branding in one content file. Change [BRAND] from VoltGrid Mobility to your network name, [CITY] from Bayhaven to your metro area, [FLAGSHIP_HUB] from Harborline HyperHub to your highlighted 350kW site, and [VEHICLE_NAME] to your default EV profile. The prompt asks the AI agent to rewrite every headline, label and receipt for your values while keeping the layout, colors and motion as described.

### Can the EV Charging Station Finder Mini-App show real charging station data instead of fictional hubs?
The EV Charging Station Finder Mini-App ships with fictional hubs, stall bay inventories and vector map coordinates in its content file, with no backend and no external APIs. To show real stations you would replace those hub entries with your own charger list and coordinates, and a developer would need to connect the app to a live data source, since the template does not include one.

### How does the stall reservation hold and the 24-hour tariff comparison work in the EV Charging Station Finder Mini-App?
The EV Charging Station Finder Mini-App lists each bay in a stall-by-stall availability matrix, and reserving a bay starts an active countdown hold that persists in the browser between visits. A 24-hour rate bar compares off-peak, mid-peak and peak tariffs so drivers can see the cost difference before plugging in, and the currency prefix is set with [CURRENCY].

### What does the live charging cockpit simulate in the EV Charging Station Finder Mini-App?
The live charging cockpit in the EV Charging Station Finder Mini-App simulates a scan-to-charge session: an animated radial State-of-Charge gauge, a real-time kW power taper curve, thermal and voltage readouts, and an adjustable charge limit slider. Fast-forward playback finishes a session and saves an itemized receipt to history. The taper follows a deterministic charging model, and session state persists in the browser.

### Can I use the EV Charging Station Finder Mini-App for a client project or a mobility startup?
The EV Charging Station Finder Mini-App is a Pro template. Pro members get the full prompt, which is not shown publicly, plus the demo source code, and commercial and client use requires Pro. Free templates on VibeFather, and every DESIGN.md, are licensed for personal, non-commercial use only.

### How do I build an EV charging station finder Mini-App template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add ev-charging-station-finder-mini-app, replace [BRAND], [CITY], [VEHICLE_NAME] and [FLAGSHIP_HUB] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the EV Charging Station Finder Mini-App template demo?
The Urban EV Fast-Charge Network case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the EV Charging Station Finder Mini-App template use?
EV Charging Station Finder Mini-App is a 4-page website template tailored for data & metrics and bookings & reservations, built with React and Tailwind CSS and micro-interactions, page transitions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the EV Charging Station Finder Mini-App template free to use?
EV Charging Station Finder Mini-App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the EV Charging Station Finder Mini-App template work on mobile?
Yes. Every EV Charging Station Finder Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [EV Charging Station Finder Mini-App on VibeFather](https://vibefather.ai/templates/ev-charging-station-finder-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
