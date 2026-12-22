# EV Charging Network Website

> A dark technical EV charging site with a filterable station map, pricing and a host form.

<a href="https://vibefather.ai/templates/ev-charging-network-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/ev-charging-network-website/e4dba3c7-d7f4-4088-9a04-985b08839992/webp.2fd5381a53.webp" width="100%" alt="EV Charging Network Website — EV Charging Map with Filters built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/ev-charging-network-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page site for an EV charging network, drawn entirely in code — no photography anywhere. The first screen is the product itself: a stylized city map rendered in SVG, thin graphite street lines with a river cutting through, and fourteen charging stations as electric-green dots pulsing softly across the grid. Filter chips for speed, connector and availability sit docked on the map, and every change re-lights the city in real time: matching stations glow and pulse while the rest fade to faint dots, each one hoverable for a mono readout of name, speed and state. All station data is invented sample data, labeled as such. Below the map the page stays technical: a mono stats strip, a per-kilowatt pricing block with a 24-hour day/night rate bar and a three-tier tariff table, and an app preview built as a CSS phone mockup — a charging session with a battery ring that fills to 68 percent once it scrolls into view. A fleet section covers depot chargers, corridor planning and per-kWh invoicing, and the host-a-charger form collects property type and spot count, saving to local storage only and saying so. The look is locked: graphite grounds with hairline grid textures, one electric green (amber reserved for busy states), Space Grotesk display over JetBrains Mono labels, restrained motion that honors prefers-reduced-motion. Swap brand, city, headline rate and station count in one content file; the second demo case turns the same layout into an e-bike share network.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Landing Page](../../types/landing-page.md), [SaaS](../../types/saas.md) |
| Style | [Dark](../../styles/dark.md), [Terminal](../../styles/terminal.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ev-charging-network-website?case=e4dba3c7-d7f4-4088-9a04-985b08839992&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ev-charging-network-website/e4dba3c7-d7f4-4088-9a04-985b08839992/shot_desktop.a36d602a2e.webp" width="100%" alt="EV Charging Network Website — E-bike share network, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>E-bike share network</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/ev-charging-network-website?case=e4dba3c7-d7f4-4088-9a04-985b08839992&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ev-charging-network-website?case=807b4d36-1963-44e1-a401-0f11eccd36f2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ev-charging-network-website/807b4d36-1963-44e1-a401-0f11eccd36f2/shot_desktop.78695d254b.webp" width="100%" alt="EV Charging Network Website — EV charging network, built by GLM-5.3 in ZCode"></a><br>
<b>EV charging network</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/ev-charging-network-website?case=807b4d36-1963-44e1-a401-0f11eccd36f2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Network name | Ampline |
| `[CITY]` | City name | Norhaven |
| `[RATE]` | Headline rate | $0.34 / kWh |
| `[STATIONS]` | Station count | 412 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add ev-charging-network-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A regional charging network: set BRAND and CITY to your territory, replace the fourteen sample stations with your live locations and rewrite the tariff table around your per-kWh rates.
- An e-bike share operator: keep the map and filters, change the station readouts to docks and bikes, switch RATE to a per-minute price and rename the fleet section for depot swaps.
- A fleet charging installer: use the fleet section for depot chargers and corridor planning, collect property type and spot count in the host form, and add your contact email to the content file.
- An energy startup launching a charging product: set BRAND and RATE, keep the battery ring and phone mockup as the app preview, and rewrite the stats strip with your own network numbers.

## FAQ

### What is included in the EV Charging Network Website template?
The EV Charging Network Website template is a single-page site with a live SVG city map, fourteen sample charging stations and filter chips for speed, connector and availability. Below the map sit a mono stats strip, per-kilowatt pricing with a day/night rate bar and tariff table, a CSS phone mockup with a battery ring that fills to 68 percent, a fleet section and a host-a-charger form that saves to local storage. Everything is drawn in code, with no photography.

### Is there an EV charging station website template I can build with AI?
Yes. The EV Charging Network Website template on VibeFather is a free prompt and live demo for an EV charging station site, built from one published prompt. It gives you a dark technical layout with a filterable station map, per-kWh pricing and a host form, so you can start from a tested structure instead of a blank chat. The prompt and DESIGN.md are free for personal, non-commercial use.

### How do I change the city, rate and station count in the EV Charging Network Website template?
The EV Charging Network Website template keeps every user-facing string and all sample data in one content file, with four variables: CITY, RATE, BRAND and STATIONS. Set CITY to your metro, RATE to your headline per-kilowatt price, BRAND to your network name and STATIONS to your network-wide count. The map itself always shows the fourteen sample dots, so swap the station array if you need different names, speeds or states.

### Can I use the EV Charging Network Website template for an e-bike share or other mobility business?
Yes. A second live demo of the EV Charging Network Website template turns the same layout into an e-bike share network, built by DeepSeek V4.1 Flash in DeepSeek Harness. The map, filter chips, pricing block and phone mockup carry over; you rewrite the station readouts, rate unit and fleet copy for bikes. The first demo was built by GLM-5.3 in ZCode.

### What should I change first in the EV Charging Network Website template?
Start with the content file: set BRAND, CITY, RATE and STATIONS, then replace the fourteen sample stations with your own names, speeds and states so the map filters show real options. Next, rewrite the pricing tariff table and fleet cards for your product, and point the host-a-charger form at your own intake process. The host form saves to local storage only and says so, so connect it before launch.

### How do I build an EV charging network website template with AI?
Copy the prompt from this page or run npx vibefather add ev-charging-network-website, replace [BRAND], [CITY], [RATE] and [STATIONS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the EV Charging Network Website template demo?
The E-bike share network case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the EV charging network case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the EV Charging Network Website template use?
EV Charging Network Website is a single-page website template tailored for product launches and lead generation, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the EV Charging Network Website template for a client or a business?
The EV Charging Network Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the EV Charging Network Website template work on mobile?
Yes. Every EV Charging Network Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [EV Charging Network Website on VibeFather](https://vibefather.ai/templates/ev-charging-network-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
