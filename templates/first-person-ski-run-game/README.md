# First-Person Ski Run Game

> Carve down a procedural 3D alpine mountain through slalom gates, moguls, pine trees, and freeride jumps with live snow spray and wind audio.

<a href="https://vibefather.ai/templates/first-person-ski-run-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/first-person-ski-run-game/8edde067-23c8-4ff0-a579-7bef876f99a5/webp.b910063ce1.webp" width="100%" alt="First-Person Ski Run Game — Procedural 3D First-Person Alpine Ski Game built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/first-person-ski-run-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Drop into a sunlit procedural 3D alpine mountain built entirely in Three.js with no model files. Carve down groomed pistes, moguls, and pine tree runs beneath a moving overhead gondola toward the valley village below. Includes responsive lean-to-turn, tuck, and edge-brake carving physics, slalom gates against the clock, freeride jump kickers with trick scoring, 3 runs of rising difficulty (Blue, Red, Black), a localStorage ghost replay of your fastest run, interactive SVG trail map, Bluebird / Snowfall / Fog weather, Morning / Noon / Alpenglow lighting, First-Person and Chase cameras, synthesized Web Audio wind and carving edges, and keyboard, mouse, gamepad, and mobile touch controls.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [3d Experience](../../types/3d-experience.md), [Browser Game](../../types/game.md) |
| Style | [Minimal](../../styles/minimal.md), Daylight |
| Effects | 3D / WebGL, Tactile Sound |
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

- A ski school or club: set BRAND and MOUNTAIN_NAME to your hill, point the Blue run at your beginner slope and use the trail map as a lesson overview.
- A winter sports brand running a giveaway: rename the three runs after your product lines and use the finish card to show a coupon code for players who clear all gates.
- A tourism board for a fictional resort: set VILLAGE_NAME to your valley town and use the weather and time-of-day toggles to show the destination in snowfall and alpenglow.
- A game jam entry: keep the procedural mountain, swap BRAND for your project title and add your own trick names and run definitions to stand apart from the demo.

## FAQ

### Is there a free first-person ski game template I can build with AI?
The First-Person Ski Run Game on VibeFather is a free template. Its published prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and play your own version at no cost. Commercial or client use needs Pro, which also unlocks the full prompt and the demo source code.

### What do I change first to make the ski game my own?
Start with the four variables: set BRAND to your game title, MOUNTAIN_NAME to your fictional peak, VILLAGE_NAME to your base village, and ELEVATION_DROP to the vertical drop shown in the HUD. The prompt asks you to rewrite every headline, label and paragraph for those values while keeping the layout, colors, type and motion as described.

### How does the ski game handle runs, slalom gates and the ghost replay?
The First-Person Ski Run Game includes three runs of rising difficulty — Blue Glacier Cruiser, Red Timber Ridge and Black Ice Chute — with timed slalom gates and gate bonuses. A translucent ghost replay of your fastest descent is saved in localStorage, and the SVG trail map shows your personal best times and ghost status for each run, with one click to teleport to a start gate.

### Which controls and cameras does the ski run game support?
The First-Person Ski Run Game supports keyboard, mouse, gamepad and mobile touch controls, with on-screen left, right, tuck and jump pads on phones. You lean to turn, tuck to accelerate and edge-brake to throw spray, and Space or the jump button launches off freeride kickers. Players can switch between First-Person and Chase cameras, and the HUD also toggles weather and time of day.

### Does the ski game need 3D model files or audio files to run?
No. The First-Person Ski Run Game renders the whole alpine world procedurally in Three.js with zero external model files, textures or CDN fonts, and its wind rush and ski-edge carving sounds are synthesized with the Web Audio API rather than loaded as audio files. The build produces static files with no backend, no server code and no external APIs.

### How do I build a First-Person ski run game with AI?
Copy the prompt from this page or run npx vibefather add first-person-ski-run-game, replace [BRAND], [MOUNTAIN_NAME], [VILLAGE_NAME] and [ELEVATION_DROP] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the First-Person Ski Run Game demo?
The Glacier Line (Kestrel Peak) case was built by GPT-6.2 Sol in Codex; the Crestline Powder (Mount Alabaster) case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the First-Person Ski Run Game template use?
First-Person Ski Run Game is a single-page site built with React, Three.js, Webgl and Vite, with 3d / webgl and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the First-Person Ski Run Game template for a client or a business?
The First-Person Ski Run Game prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the First-Person Ski Run Game template work on mobile?
Yes. Every First-Person Ski Run Game build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [First-Person Ski Run Game on VibeFather](https://vibefather.ai/templates/first-person-ski-run-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
