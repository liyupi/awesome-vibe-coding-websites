# Trail Running Elevation Pace App <sup>PRO</sup>

> Zero-bezel alpine topographic trail-running PWA with scrubbable ridge elevation profile, Grade-Adjusted Pace splits, and fueling timer.

<a href="https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/trail-running-elevation-pace-app/14d428d0-5e6f-4266-a57b-b62ff68d2c0c/webp.ca75e91ddf.webp" width="100%" alt="Trail Running Elevation Pace App — Zero-Bezel Trail Running Pace &amp; GAP PWA built by GPT-6.3 Astra and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A crisp, sun-washed zero-bezel topographic daylight mobile PWA crafted for mountain trail and ultra runners. Centered cleanly at mobile ergonomics (`max-w-[430px]` over quiet alpine-chalk on desktop, edge-to-edge on `390×844` mobile — zero fake phone bezels or notches!), it anchors on a **touch-scrubbable SVG Mountain Ridge Elevation Profile** shaded by live climb steepness (`<5%` runnable teal, `5–12%` amber climb, `>12%` vermilion power-hike) with clickable Aid Station pins. Enter your **Flat Threshold Pace (`min/km` or `min/mi`)** and **Late-Race Fatigue Drift %** to calculate realistic **Minetti Grade-Adjusted Pace (GAP) Splits**, arrival times, and cutoff margins across **5 Fictional Alpine Courses** (*Granite Ridge 50K*, *Pine Valley Skyrace 28K*, *Glacier Pass Vertical K*, *Red Mesa Loop 35K*, *Coastal Bluff 21K*), run a built-in **Carb & Hydration Fueling Timer (`60g/hr`)**, and log completed mountain runs offline in `localStorage`.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Daylight](../../styles/daylight.md), [Technical](../../styles/technical.md) |
| Effects | SVG Data Viz, Offline PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/trail-running-elevation-pace-app?case=14d428d0-5e6f-4266-a57b-b62ff68d2c0c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/trail-running-elevation-pace-app/14d428d0-5e6f-4266-a57b-b62ff68d2c0c/shot_desktop.54f264af1a.webp" width="100%" alt="Trail Running Elevation Pace App — VertSplit — Alpine Ultra Pacing &amp; Fueling Companion, built by GPT-6.3 Astra in Codex"></a><br>
<b>VertSplit — Alpine Ultra Pacing &amp; Fueling Companion</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/trail-running-elevation-pace-app?case=14d428d0-5e6f-4266-a57b-b62ff68d2c0c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/trail-running-elevation-pace-app?case=ccb6392c-d1d3-4c87-a8bf-43b334d47e24&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/trail-running-elevation-pace-app/ccb6392c-d1d3-4c87-a8bf-43b334d47e24/shot_desktop.1976f169b2.webp" width="100%" alt="Trail Running Elevation Pace App — RidgePace — Trail Elevation &amp; GAP Planner PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>RidgePace — Trail Elevation &amp; GAP Planner PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/trail-running-elevation-pace-app?case=ccb6392c-d1d3-4c87-a8bf-43b334d47e24&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Trail running pace app name | RidgePace |
| `[DEFAULT_COURSE]` | Default mountain trail course | Granite Ridge 50K |
| `[DEFAULT_STATS]` | Course distance & elevation gain | 50.2 km · +2,480 m D+ |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A skyrunning race organizer: set BRAND to the event name, swap DEFAULT_COURSE for your race route and add aid station pins at each real checkpoint.
- An ultra-running coach: use the flat threshold pace and fatigue drift inputs to build pacing plans for each athlete, then share the GAP split table before race day.
- A mountain running club: replace the five fictional courses with your local trails and set DEFAULT_STATS to the club's signature loop distance and gain.
- A trail gear brand: set BRAND to your label and use the fueling timer and offline log as a companion tool runners open before and during long mountain days.

## FAQ

### How does the Trail Running Elevation Pace App calculate Grade-Adjusted Pace splits?
The Trail Running Elevation Pace App uses Minetti-style grade-adjusted pace equations to turn your flat threshold pace into realistic segment times. You enter your flat threshold pace in min/km or min/mi plus a late-race fatigue drift percentage, and the app computes GAP splits, arrival times and cutoff margins for each course. The elevation profile shades climb steepness: under 5% runnable, 5–12% climb, and above 12% power-hike.

### What trail courses come preloaded in the Trail Running Elevation Pace App template?
The Trail Running Elevation Pace App template ships with five fictional alpine courses: Granite Ridge 50K, Pine Valley Skyrace 28K, Glacier Pass Vertical K, Red Mesa Loop 35K and Coastal Bluff 21K. Granite Ridge 50K is the default course at 50.2 km with 2,480 m of gain. You can set DEFAULT_COURSE and DEFAULT_STATS to your own race so the app opens on your event.

### Can I use the Trail Running Elevation Pace App template for a real race or running club?
Commercial and client use of the Trail Running Elevation Pace App template requires Pro, which includes the full prompt and the demo source code. Free template prompts and every DESIGN.md are licensed for personal, non-commercial use only. A running club or race organizer with Pro can set BRAND to the event name, replace the fictional courses with real ones and adjust the fueling timer defaults.

### How does the fueling timer and offline trail log work in the Trail Running Elevation Pace App?
The Trail Running Elevation Pace App includes a carb and hydration fueling timer set to 60g/hr that counts down during your run. Completed mountain runs are saved offline in localStorage, so the journal stays on your phone without an account or server. The app is a static PWA built with Vite, React and Tailwind CSS, so it loads from any static host and keeps working without a backend.

### What should I change first in the Trail Running Elevation Pace App template?
Start with the three variables: set BRAND to your app or race name, DEFAULT_COURSE to the course you want loaded on the first screen, and DEFAULT_STATS to that course's distance and elevation gain. Then edit the elevation profile and aid station pins to match your route. The template keeps copy in one content file so headlines and labels can be swapped without touching components.

### How do I build a trail running elevation pace app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add trail-running-elevation-pace-app, replace [BRAND], [DEFAULT_COURSE] and [DEFAULT_STATS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Trail Running Elevation Pace App template demo?
The VertSplit — Alpine Ultra Pacing & Fueling Companion case was built by GPT-6.3 Astra in Codex; the RidgePace — Trail Elevation & GAP Planner PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Trail Running Elevation Pace App template use?
Trail Running Elevation Pace App is a single-page website template tailored for outdoors and fitness, built with React, Tailwind CSS and Vite and svg data viz and offline pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Trail Running Elevation Pace App template free to use?
Trail Running Elevation Pace App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Trail Running Elevation Pace App template work on mobile?
Yes. Every Trail Running Elevation Pace App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Trail Running Elevation Pace App on VibeFather](https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
