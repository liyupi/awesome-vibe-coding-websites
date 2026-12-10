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

- A skyrunning coach: set [BRAND] to your coaching name, swap [DEFAULT_COURSE] for your athletes' target race and adjust the fatigue drift percentage to match their experience level.
- An ultra race director: replace the five fictional courses with your event's real aid station locations and cutoff times, keeping the elevation profile and GAP splits for runner planning.
- A mountain running club: rename [BRAND] for the club, use [DEFAULT_STATS] for your weekly hill route, and share the PWA so members can compare grade-adjusted splits.
- A personal training log: set [BRAND] to your own name, load your local ridge as [DEFAULT_COURSE], and use the offline trail journal to record every completed run.

## FAQ

### How does the Trail Running Elevation Pace App calculate grade-adjusted pace for climbs?
The Trail Running Elevation Pace App uses Minetti-polynomial Grade-Adjusted Pace equations to convert your flat threshold pace into realistic climbing and descending splits. You enter your flat threshold pace in min/km or min/mi plus a late-race fatigue drift percentage, and the app computes segment pace, cumulative elapsed time, vertical gain and loss, and cutoff margins across five fictional alpine courses such as Granite Ridge 50K and Glacier Pass Vertical K.

### Can I plan aid station cutoffs and fueling with this trail running template?
The Trail Running Elevation Pace App includes clickable aid station pins on the elevation profile and a built-in carb and hydration fueling timer set to 60g/hr. Each aid station shows arrival times and cutoff safety buffers based on your pace inputs, so you can see where you are ahead or behind before race day. The fueling countdown runs live while you review the course.

### What do the elevation profile colors mean in this trail running app?
The touch-scrubbable SVG Mountain Ridge Elevation Profile shades each climb by steepness: under 5% grade shows runnable teal, 5 to 12% shows amber climb, and above 12% shows vermilion for power-hiking sections. Scrubbing your finger along the ridge reveals the grade, distance and pace at that point, so you can read the course shape at a glance on your phone.

### Can I log my completed trail runs offline with this template?
The Trail Running Elevation Pace App stores completed mountain runs in localStorage, so your trail log stays on your device and works without a connection. The app is built as an offline PWA, meaning once loaded it continues to function on the trail with no signal. You can review logged runs later in the same browser.

### How do I customize the courses and branding in the Trail Running Elevation Pace App template?
The Trail Running Elevation Pace App template uses variables for brand name, default course and default stats, so you can set your own app name, pre-loaded course and distance and elevation figures. The five fictional alpine courses are defined in the prompt, and all copy sits in one content file so you can rewrite headlines and labels without touching components. Pro members get the full prompt and source code.

### How do I build a trail running elevation pace app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add trail-running-elevation-pace-app, replace [BRAND], [DEFAULT_COURSE] and [DEFAULT_STATS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Trail Running Elevation Pace App template demo?
The RidgePace — Trail Elevation & GAP Planner PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Trail Running Elevation Pace App template use?
Trail Running Elevation Pace App is a single-page website template tailored for outdoors and fitness, built with Tailwind CSS, React and Vite and svg data viz and offline pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Trail Running Elevation Pace App template free to use?
Trail Running Elevation Pace App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Trail Running Elevation Pace App template work on mobile?
Yes. Every Trail Running Elevation Pace App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Trail Running Elevation Pace App on VibeFather](https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
