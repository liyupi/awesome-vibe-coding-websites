# Dusk Track Racing Game

> Chase a banked dusk circuit, fill a drift boost, and beat the ghost of your best lap.

<a href="https://vibefather.ai/templates/dusk-track-racing-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/dusk-track-racing-game/cc9e7fc5-6f0f-4c5d-96ad-c0fe10eb3c3c/webp.cdfe04d643.webp" width="100%" alt="Dusk Track Racing Game — Golden-Hour Banked Circuit Racer built by MiniMax M4 and Grok 4.7"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/dusk-track-racing-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Dusk Track Racing Game is a browser race on a single page. The first screen is the circuit: a low-poly car on a banked ribbon, a low sun, long shadows, and a sky that runs from warm copper at the horizon to deep blue overhead. A side panel on desktop, or a bottom sheet on a phone, carries the club name and the start button. The car and the track stay in view.

The car is a closed wedge of boxes, cylinders, and a short cabin. It is built in code, not loaded from a model, and it is not a known road car. The loop measures 1000 meters and includes a banked sweeper, a hairpin, four checkpoint gates, and edge obstacles: hay bales, tire stacks, and cones. Drift fills a boost meter that spends as a short burst of speed. Three rivals hold fixed lines. A translucent ghost repeats the best lap saved in this browser. Place, lap, time, and speed sit in the HUD, and a circular minimap shows the ribbon and the field. Off the asphalt the car slows, then returns to the last gate instead of stalling. Three laps end on a podium.

The keyboard covers desktop play. Narrow screens add a steer pad and gas, brake, and drift buttons, placed clear of the minimap. Reduced motion keeps the race and removes camera roll, dust, and extra pulses. Optional sound stays off until switched on.

Developers and indie hackers can reskin the heat from one content file: club, ridge, circuit, car, driver, and the three rivals. Those values rewrite the start panel, the trackside sign, the podium, and the saved-lap key. The ribbon, gates, speeds, and HUD stay the same, so another invented club can run the same race. Times stay in the browser.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Browser Game](../../types/game.md) |
| Style | [Playful](../../styles/playful.md) |
| Effects | 3D / WebGL, Micro-interactions |
| Stack | Vite 6 + TypeScript 5 + Vanilla CSS + three |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/grok.svg"><img src="https://vibefather.ai/icons/tools/grok.svg" width="13" height="13" alt=""></picture> [Grok 4.7](../../models/grok-4-7.md) in Grok Build |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/dusk-track-racing-game?case=cc9e7fc5-6f0f-4c5d-96ad-c0fe10eb3c3c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/dusk-track-racing-game/cc9e7fc5-6f0f-4c5d-96ad-c0fe10eb3c3c/shot_desktop.8aa07f35a6.webp" width="100%" alt="Dusk Track Racing Game — Wickpenny dusk heat, built by MiniMax M4 in MiniMax Code"></a><br>
<b>Wickpenny dusk heat</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/dusk-track-racing-game?case=cc9e7fc5-6f0f-4c5d-96ad-c0fe10eb3c3c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/dusk-track-racing-game?case=78a80404-72e7-4bfe-97cf-4cef2f809eb8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/dusk-track-racing-game/78a80404-72e7-4bfe-97cf-4cef2f809eb8/shot_desktop.32e27456f4.webp" width="100%" alt="Dusk Track Racing Game — Wickpenny dusk heat, built by Grok 4.7 in Grok Build"></a><br>
<b>Wickpenny dusk heat</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/grok.svg"><img src="https://vibefather.ai/icons/tools/grok.svg" width="12" height="12" alt=""></picture>&nbsp;Grok 4.7 in Grok Build · <a href="https://vibefather.ai/templates/dusk-track-racing-game?case=78a80404-72e7-4bfe-97cf-4cef2f809eb8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/dusk-track-racing-game?case=63b071cd-e5d6-42c5-ac76-8a9ecd270853&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/dusk-track-racing-game/63b071cd-e5d6-42c5-ac76-8a9ecd270853/shot_desktop.2328ff1986.webp" width="100%" alt="Dusk Track Racing Game — Bramble wick heat, built by Grok 4.7 in Grok Build"></a><br>
<b>Bramble wick heat</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/grok.svg"><img src="https://vibefather.ai/icons/tools/grok.svg" width="12" height="12" alt=""></picture>&nbsp;Grok 4.7 in Grok Build · <a href="https://vibefather.ai/templates/dusk-track-racing-game?case=63b071cd-e5d6-42c5-ac76-8a9ecd270853&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Racing club | Pennyglass |
| `[PLACE]` | Ridge name | Wickpenny |
| `[TRACK]` | Circuit name | Barleycut |
| `[CAR]` | Car name | Skiff 4 |
| `[DRIVER]` | Player name | Nell Harp |
| `[RIVALS]` | Three rivals | Nia Pell, Omar Voss, Bess Calder |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add dusk-track-racing-game` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An indie game studio: set BRAND to your label, TRACK to your fictional circuit and RIVALS to your own characters, then keep the car mesh and the golden-hour palette as they are.
- A sim-racing club night: use PLACE for your real ridge or region and DRIVER for the host, and leave the three laps, checkpoint gates and ghost lap untouched.
- A developer portfolio piece: set BRAND and DRIVER to your own name, rename TRACK to a personal circuit, and link the start panel to your other work.
- A game jam entry: swap CAR and RIVALS for jam-themed names, adjust the club copy for the jam, and keep the banked sweeper, hairpin and podium that already ship.

## FAQ

### How do I change the club name, circuit and rivals in the Dusk Track Racing Game?
The Dusk Track Racing Game template keeps every name in one content file. Set BRAND to your racing club, PLACE to the ridge, TRACK to the circuit, CAR to the invented car, DRIVER to the player and RIVALS to three comma-separated names. Those values rewrite the start panel, the trackside hut sign, the podium and the saved-lap key, so a different club runs the same race.

### Is there a free 3D racing game template I can build with AI?
Yes. The Dusk Track Racing Game is a free browser racing game template on VibeFather, built with Three.js and shipping as static files. You get one page with a banked circuit, three laps, three rivals, a drift boost, checkpoint gates, a minimap and a podium. The prompt is free for personal, non-commercial use; commercial and client work needs Pro.

### How does the drift boost and the saved-lap ghost work in this racing game?
Drifting fills a boost meter in the Dusk Track Racing Game, and the meter spends as a short burst of speed. Your best lap is saved in the browser and comes back as a translucent ghost car that repeats that lap. Both the boost bar and the ghost are part of the template as published, so you do not need to build them yourself.

### What controls does the Dusk Track Racing Game use on a phone?
Desktop play uses the keyboard. On narrow screens the Dusk Track Racing Game adds a circular steer pad plus gas, brake and drift buttons, placed clear of the minimap. The start panel becomes a bottom sheet that stays within 58 vh and scrolls inside itself, and the camera lifts so the car and sky fill the top of the screen.

### Can I run the Dusk Track Racing Game as a static site without a backend?
The Dusk Track Racing Game builds to static files with Vite, with no backend, server code or external APIs. The race, the rivals, the minimap and the ghost all run in the browser, and lap times stay in local storage. You can host the built files on any static host and the game plays the same way.

### How do I build a dusk track racing game template with AI?
Copy the prompt from this page or run npx vibefather add dusk-track-racing-game, replace [BRAND], [PLACE], [TRACK] and [CAR] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Dusk Track Racing Game template demo?
The Wickpenny dusk heat case was built by MiniMax M4 in MiniMax Code; the Wickpenny dusk heat case was built by Grok 4.7 in Grok Build; the Bramble wick heat case was built by Grok 4.7 in Grok Build. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Dusk Track Racing Game template use?
Dusk Track Racing Game is a single-page website template tailored for fun & play, built with Three.js and 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Dusk Track Racing Game template for a client or a business?
The Dusk Track Racing Game template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Dusk Track Racing Game template work on mobile?
Yes. Every Dusk Track Racing Game build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

## Credits

- Inspired by [Grok 4.7 In The Agent OS: 20 Games, One Shot, Real Scores](https://agentos.guide/grok-4-7-agent-os) by @JulianGoldieSEO
- Everything in the demos — code, copy and imagery — was generated for VibeFather; nothing was copied from the source of inspiration.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Dusk Track Racing Game on VibeFather](https://vibefather.ai/templates/dusk-track-racing-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
