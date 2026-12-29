# Mobile Intermittent Water Hydration App

> Frosted daylight mobile hydration tracker with live sloshing liquid wave tank, cup-size logging, caffeine offset, and 7-day streak.

<a href="https://vibefather.ai/templates/mobile-intermittent-water-hydration-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-intermittent-water-hydration-app/79b47bb7-3273-40e3-b56c-6c40749fb6f6/webp.417faa337a.webp" width="100%" alt="Mobile Intermittent Water Hydration App — Frosted Glass Water Hydration Wave Mobile App built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-intermittent-water-hydration-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This mobile-first intermittent hydration tracker wraps tactile fluid animation inside a luminous frosted-daylight glass interface. Built for wellness makers, mobile product designers, and indie developers crafting high-craft habit apps, the first screen opens directly onto a live sloshing SVG and Canvas liquid wave vessel shimmering in marine turquoise and cerulean hues with rising micro-bubbles. Users select a beverage type—Pure Water, Green Tea, Espresso Coffee, or Electrolyte Mix—and tap quick-pour vessel sizes (+150ml, +250ml, or +500ml) to watch the animated water level surge with realistic wave slosh physics and synthesized Web Audio water droplet acoustics. A live Caffeine Offset Gauge calculates mild diuretic debit from coffee entries and displays the exact net hydration balance needed to stay on pace. Beyond the main Wave stage, an Intermittent Cadence tab structures sipping windows throughout the day with an active interval countdown and editable intake log, a Streak tab visualizes seven-day circular mini-wave orbs and beverage ratios, and a Target tab adjusts daily goals, climate multipliers, and audio settings with full localStorage persistence. On viewports up to 640px wide, the app runs as an edge-to-edge native mobile shell with zero horizontal overflow; on desktop screens, it centers inside a clean unbranded frosted architectural mobile showcase frame paired with live synced hydration telemetry. Swap the brand name, daily milliliter target, cadence interval, and profile variables to personalize the entire experience.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Frosted Daylight Product](../../styles/frosted-daylight.md), [Dynamic Tonal Pill UI](../../styles/tonal-expressive.md), [Glass](../../styles/glass.md) |
| Effects | Micro-interactions, Generative / Canvas, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-intermittent-water-hydration-app?case=79b47bb7-3273-40e3-b56c-6c40749fb6f6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-intermittent-water-hydration-app/79b47bb7-3273-40e3-b56c-6c40749fb6f6/shot_desktop.b52966b44a.webp" width="100%" alt="Mobile Intermittent Water Hydration App — Daily hydration wave tracker, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Daily hydration wave tracker</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/mobile-intermittent-water-hydration-app?case=79b47bb7-3273-40e3-b56c-6c40749fb6f6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App brand name | HydroPulse |
| `[DAILY_GOAL_ML]` | Default daily hydration target in ml | 2500 |
| `[CADENCE_INTERVAL]` | Intermittent sip reminder cadence | Every 90 min |
| `[PROFILE_NAME]` | User display name | Maya Lin |
| `[VESSEL_UNIT]` | Volume unit label | ml |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add mobile-intermittent-water-hydration-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A wellness studio launching a habit app: set the brand name and daily goal to your program, then rewrite the cadence tab around your class schedule.
- A personal trainer building a client tracker: change the profile name, lower the default goal and keep the caffeine offset gauge for coffee reminders.
- A mobile product designer showing a portfolio piece: swap the brand and profile, edit the pre-populated pours and keep the frosted showcase frame for case studies.
- A hydration or electrolyte brand: set the brand name, adjust the electrolyte coefficient and rewrite the beverage chips around your own product line.

## FAQ

### Is the Mobile Intermittent Water Hydration App template free to use for my own project?
The Mobile Intermittent Water Hydration App template is free to use for personal, non-commercial projects. Its prompt and the DESIGN.md are released under CC BY-NC 4.0, so you can build and experiment with it at no cost. Commercial use, client work or anything you sell needs Pro, which also gives you the full source code of the demo. The demo on this page was built with Claude Opus 5.6 in Claude Code.

### How does the caffeine offset gauge work when I log coffee?
The Mobile Intermittent Water Hydration App template tracks each beverage with its own hydration coefficient: Pure Water counts at 1.0, Green Tea at 0.95, Espresso Coffee at 0.60 with caffeine milligrams recorded, and Electrolyte Mix at 1.15. Coffee entries feed a semi-circular caffeine offset gauge that shows the diuretic debit and the exact net hydration balance still needed to reach your daily target. The net figure updates live as you pour.

### Can I change the daily water goal, brand name and sipping interval?
Yes. The Mobile Intermittent Water Hydration App template is driven by a small set of variables: the brand name, the daily goal in milliliters, the intermittent sipping cadence label, the profile name, and the volume unit shown on the cup buttons. The default goal is 2500 ml with an interval of every 90 minutes. Change the values in the content file and the tank readout, header badge, cadence tab and desktop companion cards all follow.

### Does the hydration tracker save my logged drinks after I close the browser?
The Mobile Intermittent Water Hydration App template stores logged beverages, the daily target, the cadence interval, the climate mode, the caffeine offset preference and the audio mute state in localStorage under a brand-namespaced key. Reload the page and your pours, streak orbs and settings are still there. There is no backend or account, so the data lives only in that browser and does not sync between devices.

### What do I need to change first to make the hydration app my own?
Start with the brand name, daily goal in milliliters, cadence interval label and profile name, which appear in the header, the wave tank readout, the cadence tab and the desktop companion cards. Then edit the beverage coefficients and pre-populated intake entries so the starting numbers match your audience. The frosted daylight colors and the sloshing wave animation can stay as they are while you swap copy and content.

### How do I build a mobile intermittent water hydration app template with AI?
Copy the prompt from this page or run npx vibefather add mobile-intermittent-water-hydration-app, replace [BRAND], [DAILY_GOAL_ML], [CADENCE_INTERVAL] and [PROFILE_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile Intermittent Water Hydration App template demo?
The Daily hydration wave tracker case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile Intermittent Water Hydration App template use?
Mobile Intermittent Water Hydration App is a single-page website template tailored for data & metrics and health, built with React and Tailwind CSS and micro-interactions, generative / canvas and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Mobile Intermittent Water Hydration App template for a client or a business?
The Mobile Intermittent Water Hydration App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Mobile Intermittent Water Hydration App template work on mobile?
Yes. Every Mobile Intermittent Water Hydration App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile Intermittent Water Hydration App on VibeFather](https://vibefather.ai/templates/mobile-intermittent-water-hydration-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
