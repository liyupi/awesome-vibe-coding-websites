# Weather Forecast App

> Atmospheric weather app with live animated Canvas sky scenes, 10-day bars, AQI, wind compass, radar timeline, and 6 cities.

<a href="https://vibefather.ai/templates/weather-forecast-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/weather-forecast-app/dde3ed94-1f57-47db-ba84-1b321162e232/webp.f24fb1d446.webp" width="100%" alt="Weather Forecast App — Animated Atmospheric Weather Dashboard App built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/weather-forecast-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A vivid atmospheric weather forecast web app powered by a real-time HTML5 Canvas sky backdrop that shifts palette and particle physics across 7 weather conditions (Sunny, Cloudy, Rain, Snow, Fog, Thunderstorm, Clear Night with Stars). Features current conditions, a 24-hour hourly strip, a 10-day forecast with temperature range bars, Air Quality Index gauge, UV index, SVG Wind Compass, Sunrise/Sunset and Moon Phase dial, stylized interactive Radar Map with playback slider, saved cities in localStorage, °C/°F unit toggles, and six seeded cities cleanly isolated behind one weatherAdapter.ts file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Web App](../../types/web-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md), [Glassmorphism](../../styles/glassmorphism.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 2 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/weather-forecast-app?case=dde3ed94-1f57-47db-ba84-1b321162e232&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/weather-forecast-app/dde3ed94-1f57-47db-ba84-1b321162e232/shot_desktop.15e702e7c7.webp" width="100%" alt="Weather Forecast App — Cirrus Forecast, built by GPT-6.2 Sol in Codex"></a><br>
<b>Cirrus Forecast</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/weather-forecast-app?case=dde3ed94-1f57-47db-ba84-1b321162e232&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/weather-forecast-app?case=37f386ec-a4a0-4e2d-bed9-c44e8c8f6fc7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/weather-forecast-app/37f386ec-a4a0-4e2d-bed9-c44e8c8f6fc7/shot_desktop.c2cd3bca47.webp" width="100%" alt="Weather Forecast App — Skyloom Weather, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Skyloom Weather</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/weather-forecast-app?case=37f386ec-a4a0-4e2d-bed9-c44e8c8f6fc7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App Name | Skyloom Weather |
| `[TAGLINE]` | Short Subtitle | Live atmospheric skies and precision local forecasts. |
| `[DEFAULT_CITY]` | Default Starting City | San Francisco |
| `[ADAPTER_LABEL]` | Adapter Badge Label | weatherAdapter.ts · Seeded Data |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add weather-forecast-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A ski resort: set [DEFAULT_CITY] to the mountain, keep the Snow sky scene, and rewrite the 10-day copy around snow depth and lift status.
- A coastal sailing club: use the wind compass and radar map as the centerpiece, and set [BRAND] to the club name in the top bar.
- A travel app landing page: set [TAGLINE] to your pitch and swap the saved cities shelf for your destination list behind the weather adapter.
- A developer portfolio piece: keep the six seeded cities, label [ADAPTER_LABEL] with your own adapter and show the seven sky scenes as a demo.

## FAQ

### Is the Weather Forecast App template free to use?
The Weather Forecast App template's prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client use needs Pro, which also unlocks the full prompt and the demo source code. The brief, stack and variables are visible publicly either way.

### Can I connect the Weather Forecast App to a real weather API?
Yes. All six seeded cities, the 24-hour series, the 10-day forecasts and the radar storm cells sit behind one weatherAdapter.ts module with a single adapter interface. Replace the seeded data there with your API calls and the sky scenes, gauges and radar map keep working. The [ADAPTER_LABEL] variable names the adapter in the footer.

### What does the animated sky background actually change with the weather?
The Weather Forecast App template renders a full-viewport Canvas scene for seven conditions: Sunny, Cloudy, Rain, Snow, Fog, Thunderstorm and Clear Night with Stars. Each condition swaps the palette and the particle physics, from drifting clouds and slanted rain to lightning flashes and twinkling stars, with smooth transitions when you switch cities or preview a scene. Reduced-motion settings get a static scene.

### How do I change the default city and app name in the Weather Forecast App?
Set [DEFAULT_CITY] to the city you want loaded on first visit, and set [BRAND] and [TAGLINE] for the name and subtitle shown in the top bar and the Saved Cities header. The template ships with six seeded cities, so pick a default from those or add your own through the weather adapter.

### Is there a weather forecasting example I can use as a dashboard starter?
The Weather Forecast App template is a working weather dashboard example: current conditions, a 24-hour strip, a 10-day forecast with temperature range bars, an air quality index bar, a UV meter, a wind compass, a sunrise and sunset arc, a moon phase dial and a scrubbable radar map. It runs as two pages, a live forecast and a saved cities manager.

### How do I build a weather forecast app template with AI?
Copy the prompt from this page or run npx vibefather add weather-forecast-app, replace [BRAND], [TAGLINE], [DEFAULT_CITY] and [ADAPTER_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Weather Forecast App template demo?
The Cirrus Forecast case was built by GPT-6.2 Sol in Codex; the Skyloom Weather case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Weather Forecast App template use?
Weather Forecast App is a 2-page website template tailored for productivity and utility, built with Canvas, React, Tailwind CSS and Vite and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Weather Forecast App template for a client or a business?
The Weather Forecast App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Weather Forecast App template work on mobile?
Yes. Every Weather Forecast App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Weather Forecast App on VibeFather](https://vibefather.ai/templates/weather-forecast-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
