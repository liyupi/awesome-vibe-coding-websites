# Running Cycling Route Tracker App <sup>PRO</sup>

> Mobile-first running & cycling PWA with simulated live GPS map recorder, elevation profile, PR badges, and gear tracker.

<a href="https://vibefather.ai/templates/running-cycling-route-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/running-cycling-route-tracker-app/7a4910df-54ac-4da6-8d89-2e8a8ca850cc/webp.595b66b69c.webp" width="100%" alt="Running Cycling Route Tracker App — Mobile-First Running &amp; Cycling Route Tracker PWA built by MiniMax M4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/running-cycling-route-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A kinetic, responsive mobile-first outdoor running and cycling telemetry PWA (strictly zero fake phone bezel — the viewport itself is the live app). Features a sticky 4-tab bottom bar on mobile and a left navigation rail + split topographic SVG map workspace on desktop, pre-populated with realistic trail and road workouts, an interactive simulated Live Activity Recorder (live pace, distance, split clock, cadence, and moving GPS beacon along a stylized SVG topographic route map that logs directly to Feed), elevation & split charts, personal record badges, shoe mileage gear tracker, and weekly training load persisted in localStorage.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [SaaS](../../types/saas.md) |
| Style | [Bold](../../styles/bold.md), [Dark](../../styles/dark.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/running-cycling-route-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/running-cycling-route-tracker-app?case=7a4910df-54ac-4da6-8d89-2e8a8ca850cc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/running-cycling-route-tracker-app/7a4910df-54ac-4da6-8d89-2e8a8ca850cc/shot_desktop.aa2a181a78.webp" width="100%" alt="Running Cycling Route Tracker App — CadencePeak — Alpine Gravel Tracker, built by MiniMax M4 in MiniMax Code"></a><br>
<b>CadencePeak — Alpine Gravel Tracker</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/running-cycling-route-tracker-app?case=7a4910df-54ac-4da6-8d89-2e8a8ca850cc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/running-cycling-route-tracker-app?case=2152e207-80b2-4d3e-b995-62c45df4ccd5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/running-cycling-route-tracker-app/2152e207-80b2-4d3e-b995-62c45df4ccd5/shot_desktop.3bd6e7a2f7.webp" width="100%" alt="Running Cycling Route Tracker App — Strideline — Trail Run &amp; Ride PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Strideline — Trail Run &amp; Ride PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/running-cycling-route-tracker-app?case=2152e207-80b2-4d3e-b995-62c45df4ccd5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Activity tracker app name | Strideline |
| `[ATHLETE_NAME]` | Default athlete profile name | Sora Lind |
| `[HOME_TRAILS]` | Default trail region label | Pacific Headlands · Coastal Loops |
| `[WEEKLY_GOAL_KM]` | Weekly distance target | 55 km |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/running-cycling-route-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A running club: set BRAND to the club name, HOME_TRAILS to your city loops, and swap the five Routes courses for your weekly group run and ride routes.
- An endurance coach: use ATHLETE_NAME for the client profile, set WEEKLY_GOAL_KM to their target, and record sessions in the Record tab to fill the Feed.
- A bike shop or shoe store: keep the gear mileage tracker, rename the wear bars to your stocked shoes and bikes, and use the Add Gear modal for customer setups.
- A fitness app maker: set BRAND to your product, replace the pre-populated workouts in the content file with your own sample data, and keep the localStorage persistence.

## FAQ

### How does the live GPS recorder in the Running Cycling Route Tracker App template work?
The Record tab has a Run and Ride sport switcher, a selectable route course, and Start, Pause and Finish & Save controls. Pressing Start drives a real ticking duration, simulated live distance in km, current pace, cadence in spm and a glowing beacon moving along a multi-contour SVG topographic map. Finish & Save prepends the workout to Feed and updates Stats in localStorage.

### Can I add my own running and cycling routes to the Running Cycling Route Tracker App template?
Yes. The Routes tab ships with five curated courses filterable by Road, Trail and Gravel, each with a stylized SVG map and an elevation profile chart showing climb grades. To use your own, replace the route paths and elevation arrays in the content file, then set HOME_TRAILS to your region label so the app names your local area instead of the default Pacific Headlands.

### What does the stats tab track in the Running Cycling Route Tracker App template?
The Stats tab shows a weekly training load bar chart from Monday to Sunday in km, personal record medals for 5K, 10K, Half and Longest Ride, and a shoe and bike gear mileage tracker with visual wear bars such as 418 of 600 km. A plus Add Gear modal lets you log new gear, and recorded workouts and gear mileage persist in localStorage.

### How do I change the brand name and athlete profile in the Running Cycling Route Tracker App template?
Set BRAND to your app name, ATHLETE_NAME to the default athlete profile, HOME_TRAILS to your local running or cycling area and WEEKLY_GOAL_KM to your weekly distance target. The template ships with Strideline, Sora Lind, Pacific Headlands and 55 km as defaults. The prompt asks you to rewrite every headline, paragraph and label for your values, keeping the same length and tone.

### Can I use the Running Cycling Route Tracker App template for a client fitness app?
Commercial and client use of the Running Cycling Route Tracker App template needs Pro. Pro templates publish the brief, stack and variables publicly and give Pro members the full prompt, and the source code of the demos comes with Pro. Free prompts and DESIGN.md files are licensed for personal, non-commercial use under CC BY-NC 4.0.

### How do I build a running cycling route tracker app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add running-cycling-route-tracker-app, replace [BRAND], [ATHLETE_NAME], [HOME_TRAILS] and [WEEKLY_GOAL_KM] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Running Cycling Route Tracker App template demo?
The CadencePeak — Alpine Gravel Tracker case was built by MiniMax M4 in MiniMax Code; the Strideline — Trail Run & Ride PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Running Cycling Route Tracker App template use?
Running Cycling Route Tracker App is a single-page website template tailored for data & metrics and fitness, built with React and Tailwind CSS and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Running Cycling Route Tracker App template free to use?
Running Cycling Route Tracker App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Running Cycling Route Tracker App template work on mobile?
Yes. Every Running Cycling Route Tracker App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Running Cycling Route Tracker App on VibeFather](https://vibefather.ai/templates/running-cycling-route-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
