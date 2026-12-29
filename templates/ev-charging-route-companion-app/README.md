# EV Charging Route Companion App <sup>PRO</sup>

> Mobile-first EV fast-charger map & road-trip range planner PWA with live SoC charging curve gauge and battery settings.

<a href="https://vibefather.ai/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/ev-charging-route-companion-app/09971c3f-8beb-4c20-b175-50df290f5705/webp.564d4c8e80.webp" width="100%" alt="EV Charging Route Companion App — Mobile-First EV Charging &amp; Route Planner PWA built by MiniMax M4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A clean, responsive mobile-first electric vehicle charging station finder and road-trip range planner PWA (strictly zero fake phone bezel — the viewport itself is the live app). Features a sticky 4-tab bottom bar on mobile and an adaptive left navigation rail + split map/telemetry workspace on desktop, pre-populated with an interactive stylized SVG highway fast-charger map filterable by kW speed and connector type, a live simulated fast-charging session gauge (SoC % ring, kW tapering curve, session cost, target limit slider), a range-adjusted trip stop calculator, and saved vehicle battery settings persisted in localStorage.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [SaaS](../../types/saas.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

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

- A charging network operator: set BRAND to your network, swap the eight invented hubs for your real stations with live stall counts and kWh rates, and keep the kW and connector filters.
- An electric mobility startup: set VEHICLE_MODEL and BATTERY_KWH to your launch vehicle, rewrite the Trips corridor for your region and use the Vehicle tab as your settings screen.
- An automotive HMI designer: keep the zero-bezel layout, restyle the cockpit palette around your instrument cluster and present the Charge tab gauge as a charging demo for stakeholders.
- A road-trip content publisher: set CORRIDOR_REGION to a scenic highway, rename the hubs after real rest stops and link each station drawer to your route guides.

## FAQ

### How does the charging session simulator work in the EV Charging Route Companion App?
The Charge tab runs a live simulated fast-charging session: an animated circular state-of-charge gauge, a power tapering curve that peaks at 240kW and falls away past 80%, kWh added, elapsed minutes and a running cost estimate. You press Start or Stop Charge and drag the charge limit slider between 70% and 100% to see how the taper and session cost change.

### Can I change the battery size and vehicle model in the EV Charging Route Companion App?
Yes. The template ships with four variables: BRAND for the app name, VEHICLE_MODEL for the default EV profile, CORRIDOR_REGION for the highway network label and BATTERY_KWH for usable pack size, defaulting to 82 kWh. The Vehicle tab also holds battery capacity, efficiency in Wh/km, preferred connector and home off-peak tariff, and those settings persist in localStorage.

### How does the road-trip range planner handle cold weather and charging stops?
The Trips tab recalculates arrival battery percentage and suggested fast-charge stop durations as you adjust starting SoC, outside temperature from -5°C to 30°C and the route corridor. Temperature acts as a cold-weather range factor, so a colder setting shortens projected range and adds time at stops. The map and its eight charging hubs give you the stations to plan those stops around.

### Can I use the EV Charging Route Companion App template for a client charging network project?
Commercial and client work needs a Pro membership, and the EV Charging Route Companion App is a Pro template. Pro shows the brief, stack and variables publicly and gives members the full prompt plus the source code of the demos. Free prompts and every DESIGN.md are licensed for personal, non-commercial use only.

### What do I need to change first to turn this into my own EV charging app?
Start with the four variables: set BRAND to your app name, VEHICLE_MODEL to your default car profile, CORRIDOR_REGION to your highway network and BATTERY_KWH to your pack size. Then replace the eight invented charging hubs and three highway routes with your real stations and corridors, and adjust the kW filters and connector options to match your network.

### How do I build an EV charging route companion app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add ev-charging-route-companion-app, replace [BRAND], [VEHICLE_MODEL], [CORRIDOR_REGION] and [BATTERY_KWH] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the EV Charging Route Companion App template demo?
The GridPulse — Alpine Fast-Charge case was built by MiniMax M4 in MiniMax Code; the VoltRoute — Pacific EV Corridor case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the EV Charging Route Companion App template use?
EV Charging Route Companion App is a single-page website template tailored for navigation and mobility, built with React and Tailwind CSS and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the EV Charging Route Companion App template free to use?
EV Charging Route Companion App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the EV Charging Route Companion App template work on mobile?
Yes. Every EV Charging Route Companion App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [EV Charging Route Companion App on VibeFather](https://vibefather.ai/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
