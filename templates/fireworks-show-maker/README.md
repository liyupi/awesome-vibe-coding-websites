# Fireworks Show Maker

> Compose, preview, and share a luminous fireworks show above an original city skyline.

<a href="https://vibefather.ai/templates/fireworks-show-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/fireworks-show-maker/dc008a9a-7ae1-4a33-ae48-819de7e743e8/webp.af79390b70.webp" width="100%" alt="Fireworks Show Maker — Interactive Fireworks Timeline and Canvas built by Kimi K3.1 Pro and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/fireworks-show-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Fireworks Show Maker is a single-page creative tool for composing a small pyrotechnic performance in the browser. It is designed for creators, event concepts, classroom demonstrations, and anyone who enjoys an interactive canvas rather than a static gallery. An original waterfront skyline, glowing particles, and reflected light make the editor feel like a complete scene from the first screen.

The workflow stays compact: choose a shell, give it one of six named colors, place it on three timeline tracks, then adjust its burst position and timing. Peony, ring, willow, comet, and crackle shells have distinct geometry and movement. The starter show provides a useful sequence to edit, while drag controls, keyboard nudges, duplication, deletion, and a scrubbable playhead make the timeline practical rather than decorative.

Playback uses a seeded Canvas 2D simulation with gravity, drag, fading trails, and water reflections. Web Audio supplies synthesized launches, bursts, and crackles after a user gesture, so the project needs no sound downloads or external services. A share action stores the show in the URL hash and copies a reproducible link; nothing is uploaded and no account is required.

The default content follows a fictional harbor celebration. Variables can change the studio name, show title, skyline name, audience, and duration for a lakeside gathering, festival finale, or another invented setting. The layout adapts to touch screens with a compact canvas, horizontally scrollable timeline, and bottom-sheet inspector. Reduced-motion behavior, keyboard alternatives, capped particle counts, and local assets keep the static build approachable and self-contained for first-time visitors and experienced timeline editors alike.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md) |
| Style | [Dark](../../styles/dark.md), [Playful](../../styles/playful.md) |
| Effects | Generative / Canvas, Drag & Physics, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Vanilla CSS + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/fireworks-show-maker?case=dc008a9a-7ae1-4a33-ae48-819de7e743e8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/fireworks-show-maker/dc008a9a-7ae1-4a33-ae48-819de7e743e8/shot_desktop.39d36b7dc2.webp" width="100%" alt="Fireworks Show Maker — Harbor celebration, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Harbor celebration</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/fireworks-show-maker?case=dc008a9a-7ae1-4a33-ae48-819de7e743e8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/fireworks-show-maker?case=7925ddcf-6884-4b63-89a0-623ef3818dee&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/fireworks-show-maker/7925ddcf-6884-4b63-89a0-623ef3818dee/shot_desktop.04b6b54455.webp" width="100%" alt="Fireworks Show Maker — Lakeside solstice, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Lakeside solstice</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/fireworks-show-maker?case=7925ddcf-6884-4b63-89a0-623ef3818dee&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio or project name | Nightloom Studio |
| `[SHOW_TITLE]` | Show title | Harbor Afterglow |
| `[CITY_NAME]` | Fictional skyline name | Port Aurelia |
| `[AUDIENCE]` | Audience | celebration designers and creative coders |
| `[SHOW_DURATION]` | Show duration in seconds | 24 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add fireworks-show-maker` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A lakeside festival organizer: set BRAND and SHOW_TITLE to your event, rename CITY_NAME to your waterfront, and extend SHOW_DURATION for a longer finale sequence.
- A classroom teacher demonstrating physics: keep the default shells, lower SHOW_DURATION to a short span, and use the timeline to show how burst position and timing change the scene.
- A creative coder building a portfolio piece: set AUDIENCE to fellow coders, replace the starter events with your own shell and color combinations, and share the URL hash as the project link.
- An event concept studio pitching a harbor celebration: set BRAND to the studio, SHOW_TITLE to the client's working title, and adapt the skyline name for each invented venue.

## FAQ

### How do I create a firework show in the browser with this template?
The Fireworks Show Maker opens on a starter show above the fictional Port Aurelia skyline. Pick one of five shells in the shell library, give it one of the six named colors, place it on one of three timeline tracks, then drag to set its burst position and timing. The playhead scrubs, and Play with sound restarts the timeline with synthesized launches and crackles.

### What can I change in the Fireworks Show Maker template without touching the code?
Five variables drive the page: BRAND sets the studio name, SHOW_TITLE the show title above the canvas, CITY_NAME the invented skyline name, AUDIENCE the helper copy, and SHOW_DURATION the show length from 12 to 60 seconds, scaling starter-event times when it changes. Shell definitions, named colors and starter events live in the same content file, so a full rewrite of the show stays in one place.

### Does the Fireworks Show Maker need a server, account or sound files?
No. The Fireworks Show Maker is a static build with no backend, no external APIs and no account. Sound is generated at runtime with Web Audio after you press Play, so there are no audio downloads. Sharing encodes the show into the URL hash on your device and copies a reproducible link; nothing is uploaded, and the same link restores the same show for anyone who opens it.

### Is there a free AI website prompt maker I can use to build a fireworks show?
The Fireworks Show Maker prompt is free to read and use for personal, non-commercial projects under CC BY-NC 4.0, and its DESIGN.md is free too. Commercial or client work needs Pro, which also unlocks the full prompt for Pro templates and the source code of the demos. You can add the template to a project with npx vibefather add fireworks-show-maker.

### How does the shared link keep the same fireworks show when someone else opens it?
The Fireworks Show Maker derives all random variation from a stable seed based on each event's id and particle index, so burst geometry, trails and reflections replay identically. The share action serializes the versioned show as base64url-encoded JSON under the #show= hash, validates it on import and caps shows at 60 events. Playback, seeking and shared links therefore produce the same performance without any network call.

### How do I build a fireworks show maker website template with AI?
Copy the prompt from this page or run npx vibefather add fireworks-show-maker, replace [BRAND], [SHOW_TITLE], [CITY_NAME] and [AUDIENCE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Fireworks Show Maker website template demo?
The Harbor celebration case was built by Kimi K3.1 Pro in Kimi Code; the Lakeside solstice case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Fireworks Show Maker website template use?
Fireworks Show Maker is a single-page website template tailored for fun & play and creative, built with React and generative / canvas, drag & physics and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Fireworks Show Maker website template for a client or a business?
The Fireworks Show Maker website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Fireworks Show Maker website template work on mobile?
Yes. Every Fireworks Show Maker build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Fireworks Show Maker on VibeFather](https://vibefather.ai/templates/fireworks-show-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
