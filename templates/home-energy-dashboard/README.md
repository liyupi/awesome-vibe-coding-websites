# Home Energy Dashboard

> A dark home-energy dashboard with hand-built SVG charts, a range switcher and live device toggles.

<a href="https://vibefather.ai/templates/home-energy-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/home-energy-dashboard/8582df9a-5a8e-42b4-adad-913ec0b7c6a0/webp.efa9003889.webp" width="100%" alt="Home Energy Dashboard — Dark Energy Monitoring Dashboard with Animated SVG Charts built by Gemini 4 Carbon and Claude Opus 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/home-energy-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Wattline is a dark analytics dashboard template for a home energy-monitoring app, built with Vite, React, TypeScript and Tailwind CSS. It is a single static page with a fixed sidebar, a sticky top bar with a Day / Week / Month / Year switcher, four KPI tiles, a consumption-versus-solar line chart, a live load gauge, a breakdown by room or by hour, a device list with working toggles, a time-of-use tariff strip and an activity feed. Every chart is hand-written SVG, so you can change a curve, color or animation without working around a chart library.

It suits founders and developers prototyping a smart-home, solar or building-management product, agencies pitching an IoT client, and anyone who wants a realistic data screen for studying React state and SVG animation. All numbers come from one data file with four fixed data sets. Nothing uses the system clock or random values, so the screen looks the same on every load and works as a dependable demo.

The look is near-black blue-grey panels with thin borders. One lime accent marks good news and active data, and amber marks peaks and warnings. Numbers use tabular figures in Space Grotesk and JetBrains Mono, so they don't jitter while counting. When you change the range, the line chart morphs into its new shape, the KPI values count to their new totals and the bars grow back in one after another. Flipping a device switch updates the gauge, the live pill and the sidebar badge at once, and the gauge turns amber when the load goes over the peak limit. All motion stops when reduced motion is turned on.

To adapt it, change the five variables for brand, site, operator, currency and focus, then rewrite the device names, rooms, tips and activity items in the content file. A bakery kitchen, a small office or a greenhouse fits the same layout with no visual changes.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md) |
| Style | [Dark](../../styles/dark.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Carbon](../../models/gemini-4-carbon.md) in Cursor, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Cursor |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/home-energy-dashboard?case=8582df9a-5a8e-42b4-adad-913ec0b7c6a0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/home-energy-dashboard/8582df9a-5a8e-42b4-adad-913ec0b7c6a0/shot_desktop.c7f4210221.webp" width="100%" alt="Home Energy Dashboard — Household energy monitor, built by Gemini 4 Carbon in Cursor"></a><br>
<b>Household energy monitor</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Carbon in Cursor · <a href="https://vibefather.ai/templates/home-energy-dashboard?case=8582df9a-5a8e-42b4-adad-913ec0b7c6a0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/home-energy-dashboard?case=6e35690e-e3cd-4434-8a4e-7434040f1990&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/wattline/6e35690e-e3cd-4434-8a4e-7434040f1990/shot_desktop.ba18b931cb.webp" width="100%" alt="Home Energy Dashboard — Home energy monitor, built by Claude Opus 5.5 in Cursor"></a><br>
<b>Home energy monitor</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Cursor · <a href="https://vibefather.ai/templates/home-energy-dashboard?case=6e35690e-e3cd-4434-8a4e-7434040f1990&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/home-energy-dashboard?case=7e8de294-a31b-4fe9-8bf0-886ea034b66b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/wattline/7e8de294-a31b-4fe9-8bf0-886ea034b66b/shot_desktop.f524f31d74.webp" width="100%" alt="Home Energy Dashboard — Bakery kitchen energy, built by Claude Opus 5.5 in Cursor"></a><br>
<b>Bakery kitchen energy</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Cursor · <a href="https://vibefather.ai/templates/home-energy-dashboard?case=7e8de294-a31b-4fe9-8bf0-886ea034b66b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Brand name | Gridlark |
| `[SITE_NAME]` | Monitored site | Juniper Lane house |
| `[OPERATOR_NAME]` | Signed-in person | Noor Halloran |
| `[CURRENCY_SYMBOL]` | Currency symbol | € |
| `[FOCUS]` | What is monitored | Home energy |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add home-energy-dashboard` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A bakery owner: set BRAND and FOCUS to the shop, then rename devices to ovens, proofers and fridges and keep the tariff strip for your opening hours.
- A small office manager: point OPERATOR_NAME at your company, swap rooms to meeting rooms and desks, and use the hour breakdown to spot after-hours load.
- A greenhouse grower: change FOCUS to growing rooms, rename devices to heaters, fans and lights, and set CURRENCY_SYMBOL for your local cost figures.
- An IoT product team: keep the layout, replace the data sets with your pilot readings and use the device list as the starting screen for a building-management app.

## FAQ

### What can I change on the Home Energy Dashboard template without touching the charts?
The Home Energy Dashboard template is driven by five variables: BRAND, FOCUS, SITE_NAME, OPERATOR_NAME and CURRENCY_SYMBOL. Set those, then rewrite the device names, rooms, tips and activity items in the content file. Because every chart is hand-written SVG and all numbers come from one data file, the layout and animation stay intact while the copy and figures become yours.

### How do the device toggles and the live load gauge work together?
In the Home Energy Dashboard template, each device has a rated wattage and an on or off state. The live load is a 90 W base load plus the rated watts of every device that is on, with a small repeating jitter every 2000 ms. Flipping a switch updates the gauge, the live pill and the sidebar badge at once, and the gauge turns amber when load passes the peak limit.

### Is there a home assistant energy dashboard template I can build with an AI agent?
The Home Energy Dashboard template is a free, single-page dashboard for home energy monitoring, built with React, TypeScript and Tailwind CSS. It gives you KPI tiles, a consumption-versus-solar chart, a live load gauge, a room and hour breakdown, device toggles and a tariff strip. It does not connect to Home Assistant or any API; all figures come from one fixed data file you edit.

### How do I add a home assistant energy dashboard template sensor of my own?
You do not add a sensor integration to the Home Energy Dashboard template. The screen is static and deterministic: the data file holds four fixed sets for Day, Week, Month and Year, and nothing reads the system clock or random values. To show your own readings, replace the arrays and device entries in that file, or wire the same structure to a real data source yourself.

### What does the Day, Week, Month and Year switcher actually change?
In the Home Energy Dashboard template, one range state swaps every view. The line chart morphs into its new shape, the four KPI values count to their new totals, the breakdown bars grow back in one after another, and the tariff and activity feed follow the same range. All motion stops when reduced motion is turned on.

### How do I build a home energy dashboard template with AI?
Copy the prompt from this page or run npx vibefather add home-energy-dashboard, replace [BRAND], [SITE_NAME], [OPERATOR_NAME] and [CURRENCY_SYMBOL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Home Energy Dashboard template demo?
The Household energy monitor case was built by Gemini 4 Carbon in Cursor; the Home energy monitor case was built by Claude Opus 5.5 in Cursor; the Bakery kitchen energy case was built by Claude Opus 5.5 in Cursor. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Home Energy Dashboard template use?
Home Energy Dashboard is a single-page website template tailored for data & metrics and energy, built with React and Tailwind CSS and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Home Energy Dashboard template for a client or a business?
The Home Energy Dashboard template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Home Energy Dashboard template work on mobile?
Yes. Every Home Energy Dashboard build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Home Energy Dashboard on VibeFather](https://vibefather.ai/templates/home-energy-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
