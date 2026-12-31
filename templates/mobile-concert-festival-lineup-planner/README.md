# Concert & Festival Lineup Planner App

> Dark cinematic mobile-first festival timetable with glowing clash radar, walking map, #lineup= squad sync, and 9:16 lockscreen PNG.

<a href="https://vibefather.ai/templates/mobile-concert-festival-lineup-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-concert-festival-lineup-planner/d3524cd2-67ef-411b-8695-ca65c6deff51/webp.2ead1af3f3.webp" width="100%" alt="Concert &amp; Festival Lineup Planner App — Dark Mobile Festival Timetable &amp; Clash App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-concert-festival-lineup-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Concert & Festival Lineup Planner App is a zero-backend, true-responsive mobile-first web application built for multi-stage music festivals, indie concert weekends, and live event communities. Designed directly for the live viewport without any artificial phone frame, it delivers a native-feeling four-tab bottom navigation bar on mobile that expands gracefully into a left navigation rail, full four-stage horizontal schedule grid, and live clash-and-squad side panel on tablets and desktops. Visitors open immediately onto a vibrant preloaded festival weekend across four color-coded stages—Main Amphitheater, Electronic Dome, Acoustic Grove, and Late Warehouse—populated with twenty-eight fictional indie, synth-pop, acoustic, and electronic acts plus pre-starred favorites that demonstrate real-time overlap detection on first load. Whenever two starred acts overlap, glowing amber clash alerts calculate the exact overlap minutes and stage-to-stage walking distance, offering one-tap Keep First, Keep Second, or Split Set decisions. Switching to the interactive Grounds Map reveals an illustrated dark vector festival park with animated neon walking routes, stage transfer times, and amenity pins for water stations, shuttles, and squad meetup totems. Friends can compare schedules with zero sign-up by sharing a compact #lineup= URL hash that overlays squad picks directly onto timetable cards, then generate and download a crisp 1080x1920 9:16 lockscreen schedule wallpaper PNG offline in the browser. All festival branding, stages, artists, walking distances, and squad profiles live in one structured src/content.ts file for rapid customization.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [Event](../../types/event.md) |
| Style | [Dark](../../styles/dark.md), [Playful](../../styles/playful.md), [Cinematic](../../styles/cinematic.md) |
| Effects | Interactive Schedule, Interactive Map, PNG Export |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-concert-festival-lineup-planner?case=d3524cd2-67ef-411b-8695-ca65c6deff51&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-concert-festival-lineup-planner/d3524cd2-67ef-411b-8695-ca65c6deff51/shot_desktop.0fb6632770.webp" width="100%" alt="Concert &amp; Festival Lineup Planner App — Solstice indie &amp; electronic festival, built by GPT-6.3 Astra in Codex"></a><br>
<b>Solstice indie &amp; electronic festival</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/mobile-concert-festival-lineup-planner?case=d3524cd2-67ef-411b-8695-ca65c6deff51&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App brand name | StageSync Live |
| `[FESTIVAL_NAME]` | Festival title | Solstice Sound Fields |
| `[FESTIVAL_LOCATION]` | Festival venue subtitle | Harbor Meadow Park · 4 Stages |
| `[SQUAD_NAME]` | Default friend group name | Neon Drift Crew |
| `[PASS_EDITION]` | Weekend pass caption | 3-DAY WEEKEND PASS · ALL STAGES |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add mobile-concert-festival-lineup-planner` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An indie festival organizer: set the brand and festival title to your event, replace the four stages and acts with your lineup, and adjust the walking minutes between stages on the grounds map.
- A friend group heading to a multi-stage weekend: keep the default stages, star your must-see sets, resolve the clashes, then share the #lineup= link so everyone's picks overlay the timetable.
- A concert promoter running a single-venue weekend: collapse the four stages to your rooms, rename the squad to your street team, and export the lockscreen PNG as a printed pocket schedule.
- A developer building event schedule apps: reuse the content file as your data source, swap in your own stages and acts, and keep the clash detection, squad hash and lockscreen export as working reference features.

## FAQ

### How does the Concert & Festival Lineup Planner App detect clashes between two starred sets?
The Concert & Festival Lineup Planner App compares every starred set against the others on the same festival day and flags any overlap with a glowing amber clash alert. Each alert states the exact overlap in minutes and the walking distance between the two stages, then offers one-tap Keep First, Keep Second or Split Set decisions. The demo ships with pre-starred favorites and two intentional clashes so you can see the radar working on first load.

### How do friends share their picks without creating an account?
Squad sync in the Concert & Festival Lineup Planner App works through a compact #lineup= URL hash. One person stars their sets, copies the link and sends it to the group; anyone who opens it sees those picks overlaid directly onto the timetable cards, with squad overlap highlights on sets several people have starred. Nothing is stored on a server, and starred sets, split choices and the meetup note stay in the browser's local storage.

### Can I download my personal schedule as a phone lockscreen wallpaper?
Yes. The Concert & Festival Lineup Planner App renders a 1080x1920 9:16 lockscreen schedule PNG in the browser using Canvas, with your starred sets, stage colors, the festival name and the weekend pass caption. Fonts are self-hosted and all graphics are drawn in code, so the export works offline and the image downloads without any server round trip. A preview appears before you save it.

### Is there a free mobile festival timetable template I can customize for my own event?
The Concert & Festival Lineup Planner App is a free template on VibeFather. Its prompt and design notes are free for personal, non-commercial use under CC BY-NC 4.0, while commercial or client work needs Pro. All festival branding, the four stages, the fictional acts, walking distances and squad profiles sit in one content file, so you can swap in your own lineup and stage names without touching the layout.

### What should I change first to turn this planner into my own festival's timetable?
Start with the brand name, festival title, venue subtitle, squad name and weekend pass caption, then replace the four stages and the preloaded acts with your real lineup and set times. After that, update the walking time graph between stages and the amenity pins on the grounds map, since the clash alerts and transfer ETAs depend on those numbers. Reset Demo Schedule lets you check the result against the original.

### How do I build a concert & festival lineup planner app template with AI?
Copy the prompt from this page or run npx vibefather add mobile-concert-festival-lineup-planner, replace [BRAND], [FESTIVAL_NAME], [FESTIVAL_LOCATION] and [SQUAD_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Concert & Festival Lineup Planner App template demo?
The Solstice indie & electronic festival case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Concert & Festival Lineup Planner App template use?
Concert & Festival Lineup Planner App is a single-page website template tailored for events and scheduling, built with React, Tailwind CSS and Canvas and interactive schedule, interactive map and png export. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Concert & Festival Lineup Planner App template for a client or a business?
The Concert & Festival Lineup Planner App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Concert & Festival Lineup Planner App template work on mobile?
Yes. Every Concert & Festival Lineup Planner App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Concert & Festival Lineup Planner App on VibeFather](https://vibefather.ai/templates/mobile-concert-festival-lineup-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
