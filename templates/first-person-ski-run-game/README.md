# First-Person Ski Run Game

> Carve down a procedural 3D alpine mountain through slalom gates, moguls, pine trees, and freeride jumps with live snow spray and wind audio.

<a href="https://vibefather.ai/templates/first-person-ski-run-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/first-person-ski-run-game/8edde067-23c8-4ff0-a579-7bef876f99a5/webp.b910063ce1.webp" width="100%" alt="First-Person Ski Run Game — Procedural 3D First-Person Alpine Ski Game built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/first-person-ski-run-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Drop into a sunlit procedural 3D alpine mountain built entirely in Three.js with no model files. Carve down groomed pistes, moguls, and pine tree runs beneath a moving overhead gondola toward the valley village below. Includes responsive lean-to-turn, tuck, and edge-brake carving physics, slalom gates against the clock, freeride jump kickers with trick scoring, 3 runs of rising difficulty (Blue, Red, Black), a localStorage ghost replay of your fastest run, interactive SVG trail map, Bluebird / Snowfall / Fog weather, Morning / Noon / Alpenglow lighting, First-Person and Chase cameras, synthesized Web Audio wind and carving edges, and keyboard, mouse, gamepad, and mobile touch controls.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [3D Experience](../../types/3d-experience.md), [Browser Game](../../types/game.md) |
| Style | [Minimal](../../styles/minimal.md), [Daylight](../../styles/daylight.md) |
| Effects | Tactile Sound, 3D / WebGL |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 4 + three + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/first-person-ski-run-game?case=8edde067-23c8-4ff0-a579-7bef876f99a5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/first-person-ski-run-game/8edde067-23c8-4ff0-a579-7bef876f99a5/shot_desktop.8508e00a5e.webp" width="100%" alt="First-Person Ski Run Game — Glacier Line (Kestrel Peak), built by GPT-6.2 Sol in Codex"></a><br>
<b>Glacier Line (Kestrel Peak)</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/first-person-ski-run-game?case=8edde067-23c8-4ff0-a579-7bef876f99a5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/first-person-ski-run-game?case=3c8995ab-63b5-4bdc-83db-ffca59a27223&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/first-person-ski-run-game/3c8995ab-63b5-4bdc-83db-ffca59a27223/shot_desktop.3c0fdf1ce5.webp" width="100%" alt="First-Person Ski Run Game — Crestline Powder (Mount Alabaster), built by Gemini 4 Neon in Antigravity"></a><br>
<b>Crestline Powder (Mount Alabaster)</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/first-person-ski-run-game?case=3c8995ab-63b5-4bdc-83db-ffca59a27223&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Game Title | Crestline Powder |
| `[MOUNTAIN_NAME]` | Fictional Mountain Name | Mount Alabaster |
| `[VILLAGE_NAME]` | Base Village Name | Larch Hollow |
| `[ELEVATION_DROP]` | Vertical Drop Label | 840m Vertical |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add first-person-ski-run-game` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A local ski club: set BRAND to the club name, MOUNTAIN_NAME to your home hill and VILLAGE_NAME to the base lodge, then rename the three runs after your actual pistes.
- A winter sports shop: keep the carving game and replace the trail map labels with your product categories, linking the finish card to a seasonal gear guide.
- A tourism board for a mountain town: use VILLAGE_NAME for the real village, set ELEVATION_DROP to the valley drop and rewrite the summit copy to invite visitors.
- A school or university game project: set BRAND to the course name, keep the Blue run as the tutorial and use the ghost replay to show students how physics tuning changes a run.

## FAQ

### What is included in the First-Person Ski Run Game template?
The First-Person Ski Run Game template is a single-page browser game built with Three.js and React. It includes a procedural alpine mountain with groomed pistes, moguls, pine forests, a moving gondola and a valley village, plus three runs (Blue, Red, Black), timed slalom gates, freeride jumps with trick scoring, a localStorage ghost replay, an SVG trail map, weather and time-of-day toggles, first-person and chase cameras, synthesized wind and carving audio, and keyboard, mouse, gamepad and touch controls.

### How do I change the mountain name, village and vertical drop in this ski game?
The First-Person Ski Run Game template exposes four variables: BRAND for the game title, MOUNTAIN_NAME for the fictional peak, VILLAGE_NAME for the base village and ELEVATION_DROP for the HUD badge. Set them in the content file the prompt asks you to keep, and rewrite every headline, label and paragraph that mentions the defaults so the summit vista, trail map and finish card match your own mountain.

### Can I add a ski club or resort-branded version of this game?
Yes. The First-Person Ski Run Game template is designed for fictional alpine branding, so you can set BRAND to a ski club or resort name, MOUNTAIN_NAME to your local peak and VILLAGE_NAME to the base town, then rewrite the run names and trail map labels to match. Keep the Blue, Red and Black difficulty structure so players still understand the progression, and avoid naming real resorts or peaks in the copy.

### How does the ghost replay and personal best work in the ski game?
The First-Person Ski Run Game template saves your fastest descent in localStorage and replays it as a translucent ghost skier on the slope. The HUD shows a ghost split delta against your current run, and the SVG trail map lists saved personal best times and ghost status for each of the three runs. Clearing the finish banner opens a card with your time, gates hit, trick bonus and a new-record badge when you beat the ghost.

### Is the First-Person Ski Run Game template free to use?
The First-Person Ski Run Game template is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and play your own version at home. Commercial or client use needs Pro, which also gives you the full prompt and the source code of the demos.

### How do I build a First-Person ski run game template with AI?
Copy the prompt from this page or run npx vibefather add first-person-ski-run-game, replace [BRAND], [MOUNTAIN_NAME], [VILLAGE_NAME] and [ELEVATION_DROP] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the First-Person Ski Run Game template demo?
The Glacier Line (Kestrel Peak) case was built by GPT-6.2 Sol in Codex; the Crestline Powder (Mount Alabaster) case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the First-Person Ski Run Game template use?
First-Person Ski Run Game is a single-page website template tailored for play game and entertainment, built with Three.js, React, Vite and Webgl and tactile sound and 3d / webgl. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the First-Person Ski Run Game template for a client or a business?
The First-Person Ski Run Game template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the First-Person Ski Run Game template work on mobile?
Yes. Every First-Person Ski Run Game build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [First-Person Ski Run Game on VibeFather](https://vibefather.ai/templates/first-person-ski-run-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
