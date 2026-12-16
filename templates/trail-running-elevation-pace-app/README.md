# Trail Running Elevation Pace App <sup>PRO</sup>

> Zero-bezel alpine topographic trail-running PWA with scrubbable ridge elevation profile, Grade-Adjusted Pace splits, and fueling timer.

<a href="https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/trail-running-elevation-pace-app/ccb6392c-d1d3-4c87-a8bf-43b334d47e24/webp.fb740d4165.webp" width="100%" alt="Trail Running Elevation Pace App — Zero-Bezel Trail Running Pace &amp; GAP PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A crisp, sun-washed zero-bezel topographic daylight mobile PWA crafted for mountain trail and ultra runners. Centered cleanly at mobile ergonomics (`max-w-[430px]` over quiet alpine-chalk on desktop, edge-to-edge on `390×844` mobile — zero fake phone bezels or notches!), it anchors on a **touch-scrubbable SVG Mountain Ridge Elevation Profile** shaded by live climb steepness (`<5%` runnable teal, `5–12%` amber climb, `>12%` vermilion power-hike) with clickable Aid Station pins. Enter your **Flat Threshold Pace (`min/km` or `min/mi`)** and **Late-Race Fatigue Drift %** to calculate realistic **Minetti Grade-Adjusted Pace (GAP) Splits**, arrival times, and cutoff margins across **5 Fictional Alpine Courses** (*Granite Ridge 50K*, *Pine Valley Skyrace 28K*, *Glacier Pass Vertical K*, *Red Mesa Loop 35K*, *Coastal Bluff 21K*), run a built-in **Carb & Hydration Fueling Timer (`60g/hr`)**, and log completed mountain runs offline in `localStorage`.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Daylight](../../styles/daylight.md), [Technical](../../styles/technical.md) |
| Effects | SVG Data Viz, Offline PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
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

- A mountain ultra race organizer: set BRAND to your event, replace the five courses with your race routes and aid station cutoffs, and share the PWA with entrants.
- A trail running coach: keep the GAP engine, set DEFAULT_COURSE to an athlete's target race, and use the split table to plan pacing and fueling before race day.
- A skyrunning club: rename BRAND to the club, load your local ridge routes as courses, and point runners to the offline trail log for shared training records.
- A hiking and fastpacking brand: swap the running copy for trekking language, keep the elevation scrubbing and fueling timer, and use the PWA as a route planning tool.

## FAQ

### How does the Grade-Adjusted Pace calculation work in the Trail Running Elevation Pace App?
The Trail Running Elevation Pace App uses a Minetti-style polynomial to convert the climb steepness of each segment into an effort cost, then applies your Flat Threshold Pace to produce grade-adjusted splits. You enter your threshold pace in min/km or min/mi and a Late-Race Fatigue Drift percentage, and the app returns segment pace, cumulative elapsed time, vertical gain and loss, aid station arrival times and cutoff margins across the five fictional alpine courses.

### Can I use the Trail Running Elevation Pace App for my own race or training course?
The Trail Running Elevation Pace App ships with five fictional alpine courses, including Granite Ridge 50K, Pine Valley Skyrace 28K and Glacier Pass Vertical K. To plan your own race, edit the course data in the content file so each segment carries its distance, elevation change and aid station cutoffs, then set the default course and stats variables to your event. The GAP engine, elevation scrubbing and fueling timer work from that data.

### What does the carb and hydration fueling timer in the Trail Running Elevation Pace App do?
The Trail Running Elevation Pace App includes a built-in carb and hydration fueling timer set to 60g per hour, so you can count down intake reminders while you run. It sits alongside the elevation profile and GAP split table, which means you can check fueling intervals against aid station arrivals and cutoff margins on the same mobile screen instead of switching apps.

### How do I change the brand name and default course in the Trail Running Elevation Pace App template?
Set the BRAND variable to your app name and the DEFAULT_COURSE and DEFAULT_STATS variables to the course and distance-elevation line shown on the first frame. The Trail Running Elevation Pace App keeps its copy in one content file keyed by section, so you rewrite headlines, labels and course descriptions there without touching layout or the GAP engine. The default values are RidgePace, Granite Ridge 50K and 50.2 km with +2,480 m D+.

### Does the Trail Running Elevation Pace App work offline and store my runs?
The Trail Running Elevation Pace App is built as an offline PWA and logs completed mountain runs in localStorage on your device, so your trail journal stays available without a connection. The demo is a static Vite build with no backend or external APIs, which means the elevation profile, GAP splits and fueling timer all run in the browser. You can install it to a phone home screen and use it on the trail.

### How do I build a trail running elevation pace app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add trail-running-elevation-pace-app, replace [BRAND], [DEFAULT_COURSE] and [DEFAULT_STATS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Trail Running Elevation Pace App template demo?
The RidgePace — Trail Elevation & GAP Planner PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Trail Running Elevation Pace App template use?
Trail Running Elevation Pace App is a single-page website template tailored for outdoors and fitness, built with React, Tailwind CSS and Vite and svg data viz and offline pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Trail Running Elevation Pace App template free to use?
Trail Running Elevation Pace App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Trail Running Elevation Pace App template work on mobile?
Yes. Every Trail Running Elevation Pace App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Trail Running Elevation Pace App on VibeFather](https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
