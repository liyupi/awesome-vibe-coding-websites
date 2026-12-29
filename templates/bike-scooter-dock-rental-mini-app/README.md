# Bike-Scooter Dock Rental Mini-App

> Volt-accented city e-bike & scooter unlock mini-app with vector dock map, QR progress ring, and live ride HUD.

<a href="https://vibefather.ai/templates/bike-scooter-dock-rental-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/bike-scooter-dock-rental-mini-app/76b33435-ff48-4a0a-ac94-2c82208b6e1f/webp.225329c2c6.webp" width="100%" alt="Bike-Scooter Dock Rental Mini-App — Volt Frosted Urban E-Bike Mini-App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/bike-scooter-dock-rental-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A mobile-first shared city e-bike and dockless commuter scooter unlock mini-app crafted for rapid urban commuting, dock discovery, and live ride telemetry. Styled in a frosted daylight visual language accented with electric volt-lime action fills, obsidian charcoal typography, and crisp tabular numerals, every screen stays legible outdoors without visual clutter. On viewports 640px and below, the interface runs completely edge-to-edge as a native-feeling mobile shell with zero outer chrome, zero horizontal overflow, sticky frosted controls, and a four-destination bottom navigation bar. On desktop displays, the same interactive mini-app sits inside a clean minimalist architectural viewport shell beside a synchronized overview rail displaying live fleet selection, battery telemetry, active ride speed, and view-switching pills. Every interaction works fully offline with localStorage persistence and zero external requests: explore a layered code-drawn vector neighborhood street map with e-bike and scooter battery range pins, filter by vehicle class or high-battery units, tap to ring a nearby vehicle with visual radar pulses and a synthesized Web Audio bicycle bell chime, complete a simulated QR unlock progress ring, and monitor real-time ride speed, fare, CO2 saved, and return-zone geofence status before locking the vehicle into a digital trip log. Ideal for urban mobility founders, smart-city prototypes, and mobile product teams. Update the fictional brand name, neighborhood zone, base unlock rate, active hub name, and commuter pass title via top-level variables in a single centralized content file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Electric Volt Dark Fintech](../../styles/volt-fintech.md), [Frosted Daylight Product](../../styles/frosted-daylight.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/bike-scooter-dock-rental-mini-app?case=76b33435-ff48-4a0a-ac94-2c82208b6e1f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/bike-scooter-dock-rental-mini-app/76b33435-ff48-4a0a-ac94-2c82208b6e1f/shot_desktop.6cd1717b14.webp" width="100%" alt="Bike-Scooter Dock Rental Mini-App — VeloHop urban e-bike fleet, built by GPT-6.3 Astra in Codex"></a><br>
<b>VeloHop urban e-bike fleet</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/bike-scooter-dock-rental-mini-app?case=76b33435-ff48-4a0a-ac94-2c82208b6e1f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Mobility mini-app brand name | VeloHop City |
| `[DISTRICT]` | Operating city district | Canal Quarter & Midtown |
| `[UNLOCK_RATE]` | Standard per-ride pricing | $1.00 + $0.28/min |
| `[PRIMARY_HUB]` | Flagship return dock hub | Cedar Promenade Dock P1 |
| `[PASS_NAME]` | Featured commuter pass | Volt Weekday Pass |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add bike-scooter-dock-rental-mini-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A campus bike-share operator: set BRAND to your fleet, DISTRICT to the campus, and PRIMARY_HUB to the main library dock so students see one clear return zone.
- A micromobility startup pitching investors: keep the vector map and ride HUD, swap UNLOCK_RATE for your pilot pricing, and rename PASS_NAME to your first subscription tier.
- A city transit team prototyping a scooter pilot: change DISTRICT to the pilot corridor and move the emerald geofence polygons to the approved parking blocks.
- A product team building a delivery courier tool: repurpose the trip log as shift receipts and set PRIMARY_HUB to the depot where riders must park.

## FAQ

### What does the Bike-Scooter Dock Rental Mini-App template actually do?
The Bike-Scooter Dock Rental Mini-App template is a single-screen mobile experience for unlocking shared e-bikes and commuter scooters. Riders browse a code-drawn vector neighborhood map with battery-coded vehicle pins, ring a nearby unit with radar pulses and a synthesized bell chime, complete a simulated QR unlock progress ring, then follow a live ride HUD showing speed, fare, CO2 saved and return-zone geofence status before the trip is saved to a digital log.

### Is the Bike-Scooter Dock Rental Mini-App template free to use?
The Bike-Scooter Dock Rental Mini-App template is free. Its published prompt and DESIGN.md are available under CC BY-NC 4.0 for personal, non-commercial use. Commercial use, client work and the demo source code require VibeFather Pro, which also unlocks the full prompt text. The page shows the brief, stack and variables publicly so you can judge whether it fits before deciding.

### How do I add my own brand, pricing and neighborhood to the rental mini-app?
Set the top-level variables in the centralized content file: BRAND for the fleet name, DISTRICT for the operating neighborhood, UNLOCK_RATE for the per-ride pricing string, PRIMARY_HUB for the flagship return dock, and PASS_NAME for the featured commuter pass. The prompt asks the agent to rewrite every headline, label and paragraph to match your values, keeping layout, color and motion as described.

### Does the rental mini-app need a backend or live map data to work?
The Bike-Scooter Dock Rental Mini-App template runs with no backend and no external requests. The neighborhood street map, vehicle pins, geofence polygons and QR unlock are code-drawn vector graphics, and wallet balance, active pass, reserved vehicle, live ride state and completed trips persist in localStorage. The sound effects are synthesized in the browser and stay silent until the first tap, with a visible mute toggle.

### How do I run the Bike-Scooter Dock Rental Mini-App template in my own project?
Run the command npx vibefather add bike-scooter-dock-rental-mini-app to pull the template into your project, then open the content file to swap the brand, district, rate and hub values. The build outputs static files, so the finished site can be hosted on any static host or subpath. The live demo on this page was built by GPT-6.3 Astra in Codex from the same published prompt.

### How do I build a Bike-Scooter dock rental Mini-App template with AI?
Copy the prompt from this page or run npx vibefather add bike-scooter-dock-rental-mini-app, replace [BRAND], [DISTRICT], [UNLOCK_RATE] and [PRIMARY_HUB] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Bike-Scooter Dock Rental Mini-App template demo?
The VeloHop urban e-bike fleet case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Bike-Scooter Dock Rental Mini-App template use?
Bike-Scooter Dock Rental Mini-App is a single-page website template tailored for bookings & reservations and product launches, built with React and Tailwind CSS and micro-interactions, page transitions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Bike-Scooter Dock Rental Mini-App template for a client or a business?
The Bike-Scooter Dock Rental Mini-App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Bike-Scooter Dock Rental Mini-App template work on mobile?
Yes. Every Bike-Scooter Dock Rental Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Bike-Scooter Dock Rental Mini-App on VibeFather](https://vibefather.ai/templates/bike-scooter-dock-rental-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
