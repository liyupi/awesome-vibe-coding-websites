# EV Charging Route Companion App <sup>PRO</sup>

> Mobile-first EV fast-charger map & road-trip range planner PWA with live SoC charging curve gauge and battery settings.

<a href="https://vibefather.ai/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/ev-charging-route-companion-app/09971c3f-8beb-4c20-b175-50df290f5705/webp.564d4c8e80.webp" width="100%" alt="EV Charging Route Companion App — Mobile-First EV Charging &amp; Route Planner PWA built by MiniMax M4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A clean, responsive mobile-first electric vehicle charging station finder and road-trip range planner PWA (strictly zero fake phone bezel — the viewport itself is the live app). Features a sticky 4-tab bottom bar on mobile and an adaptive left navigation rail + split map/telemetry workspace on desktop, pre-populated with an interactive stylized SVG highway fast-charger map filterable by kW speed and connector type, a live simulated fast-charging session gauge (SoC % ring, kW tapering curve, session cost, target limit slider), a range-adjusted trip stop calculator, and saved vehicle battery settings persisted in localStorage.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md), [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ev-charging-route-companion-app?case=09971c3f-8beb-4c20-b175-50df290f5705&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ev-charging-route-companion-app/09971c3f-8beb-4c20-b175-50df290f5705/shot_desktop.81a1aafc2c.webp" width="100%" alt="EV Charging Route Companion App — GridPulse — Alpine Fast-Charge, built by MiniMax M4 in MiniMax Code"></a><br>
<b>GridPulse — Alpine Fast-Charge</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/ev-charging-route-companion-app?case=09971c3f-8beb-4c20-b175-50df290f5705&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ev-charging-route-companion-app?case=87368137-02ae-4a51-9f08-91761b86f51c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ev-charging-route-companion-app/87368137-02ae-4a51-9f08-91761b86f51c/shot_desktop.627fe26fb3.webp" width="100%" alt="EV Charging Route Companion App — VoltRoute — Pacific EV Corridor, built by Gemini 4 Neon in Antigravity"></a><br>
<b>VoltRoute — Pacific EV Corridor</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/ev-charging-route-companion-app?case=87368137-02ae-4a51-9f08-91761b86f51c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | EV companion app name | VoltRoute |
| `[VEHICLE_MODEL]` | Default EV profile name | Nordic E-400 Long Range |
| `[CORRIDOR_REGION]` | Default highway network label | Pacific Coast Corridor |
| `[BATTERY_KWH]` | Usable battery pack size | 82 kWh |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A charging network operator: set BRAND to your network, replace the eight invented hubs with your own stalls and amenities, and keep the kW and connector filters.
- An electric mobility startup: set VEHICLE_MODEL and BATTERY_KWH to your launch car, then rewrite the map corridor to your first service region.
- An automotive HMI designer: use the dark cockpit palette and the live state-of-charge gauge as a reference for an in-car charging screen, swapping copy for your cluster labels.
- A road-trip blog or driver community: set CORRIDOR_REGION to a popular highway route, list real rest stops as hubs, and link the trip planner from your articles.

## FAQ

### What can drivers actually do inside the EV Charging Route Companion App template?
The EV Charging Route Companion App template gives drivers four working areas: a stylized SVG highway map with charging hubs filterable by minimum kW and connector type, a live simulated fast-charging session with a state-of-charge ring and power tapering curve, a road-trip range and stop planner that reacts to starting charge and outside temperature, and a vehicle tab for battery capacity, efficiency, preferred connector and off-peak tariff. All four are pre-populated on load.

### How do I change the charging network, vehicle and region to match my own EV app?
Set BRAND to your app name, VEHICLE_MODEL to the default car profile, CORRIDOR_REGION to your highway network label and BATTERY_KWH to your usable pack size. The prompt tells the AI agent to rewrite every headline, label and paragraph for your values while keeping layout, colors and motion. The eight invented charging hubs, three routes and taper curve points live in one content file, so swapping them later does not touch the interface.

### How does the live charging session gauge work and can I adjust the charge limit?
The Charge tab in the EV Charging Route Companion App template runs a simulated fast-charging session: an animated state-of-charge percentage ring, a real-time kW power tapering curve that peaks at 240kW and tapers past 80%, kWh added, elapsed minutes, live estimated cost and a Start/Stop button. A charge limit slider runs from 70% to 100%, and the chosen limit plus the vehicle battery profile and favorite stations persist in localStorage.

### Can I use the EV Charging Route Companion App template for a client project or a charging network brand?
Commercial and client use of the EV Charging Route Companion App template requires Pro, and the source code of the demos comes with Pro. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use under CC BY-NC 4.0. Pro templates publish the brief, stack and variables publicly, with the full prompt available to Pro members. The site is in English.

### How do I add a cold-weather range warning or a new route corridor to the trip planner?
The Trips tab of the EV Charging Route Companion App template already recalculates arrival battery percentage and optimal fast-charge stop durations from starting state of charge, outside temperature between -5°C and 30°C, and the selected route corridor. To add a corridor, extend the route list in the content file and rewrite the corridor label; to change the temperature range, edit the slider bounds and the cold-weather range factor in the same content file.

### How do I build an EV charging route companion app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add ev-charging-route-companion-app, replace [BRAND], [VEHICLE_MODEL], [CORRIDOR_REGION] and [BATTERY_KWH] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the EV Charging Route Companion App template demo?
The GridPulse — Alpine Fast-Charge case was built by MiniMax M4 in MiniMax Code; the VoltRoute — Pacific EV Corridor case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the EV Charging Route Companion App template use?
EV Charging Route Companion App is a single-page website template tailored for navigation and mobility, built with Tailwind CSS and React and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the EV Charging Route Companion App template free to use?
EV Charging Route Companion App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the EV Charging Route Companion App template work on mobile?
Yes. Every EV Charging Route Companion App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [EV Charging Route Companion App on VibeFather](https://vibefather.ai/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
