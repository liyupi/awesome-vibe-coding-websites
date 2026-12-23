# Music Audio Visualizer

> Reactive Three.js 3D audio visualizer with built-in Web Audio synth track, mic input, 5 beat-reactive scenes, band mixer, and PNG capture.

<a href="https://vibefather.ai/templates/music-audio-visualizer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/music-audio-visualizer/6b44b8bd-118d-4a64-8bb3-681074957785/webp.769dc7796a.webp" width="100%" alt="Music Audio Visualizer — Reactive 3D WebGL Music Audio Visualizer built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/music-audio-visualizer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Transform sound into luminous Three.js geometry right in the browser. Start the built-in procedural 124 BPM Web Audio synth track with one click—or switch to live microphone input—to drive five reactive 3D scenes: Neon Tunnel, Wireframe Terrain, Particle Galaxy, Pulsing Rings, and Liquid Chrome Sphere. Features real FFT beat and onset detection, Auto Scene-Switch on energy drops, an interactive Bass / Mid / High Frequency Band Mixer with live level meters, four neon color themes (default Midnight #0B0820 with Magenta #FF2E88 and Cyan #29E3FF), Fullscreen mode, one-click PNG screenshot download, and a Keyboard Shortcut Sheet.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md), [App Landing](../../types/app-landing.md) |
| Style | [Dark](../../styles/dark.md), [Aurora](../../styles/aurora.md), [Minimal](../../styles/minimal.md) |
| Effects | 3D / WebGL, Generative / Canvas, Micro-interactions |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 4 + three + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/music-audio-visualizer?case=6b44b8bd-118d-4a64-8bb3-681074957785&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/music-audio-visualizer/6b44b8bd-118d-4a64-8bb3-681074957785/shot_desktop.1fdc846c12.webp" width="100%" alt="Music Audio Visualizer — ChromaBeat (Solar Pulse), built by GPT-6.2 Sol in Codex"></a><br>
<b>ChromaBeat (Solar Pulse)</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/music-audio-visualizer?case=6b44b8bd-118d-4a64-8bb3-681074957785&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/music-audio-visualizer?case=815af05d-90d7-46d6-86c8-24c1b04f88de&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/music-audio-visualizer/815af05d-90d7-46d6-86c8-24c1b04f88de/shot_desktop.ad4bf2a8b9.webp" width="100%" alt="Music Audio Visualizer — SynapseWave (Midnight Neon), built by Gemini 4 Neon in Antigravity"></a><br>
<b>SynapseWave (Midnight Neon)</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/music-audio-visualizer?case=815af05d-90d7-46d6-86c8-24c1b04f88de&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Visualizer Brand Name | SynapseWave |
| `[TRACK_TITLE]` | Demo Track Title | Midnight Pulse · 124 BPM Synth |
| `[DEFAULT_THEME]` | Default Color Theme | Midnight Neon |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add music-audio-visualizer` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An electronic musician: set BRAND to your artist name, TRACK_TITLE to your latest single, and DEFAULT_THEME to Solar Flare for a warmer stage look.
- A VJ or live visuals performer: keep all five scenes, enable Auto-Drop, and use the microphone input to react to the room during a set.
- A creative coding teacher: use the Frequency Band Mixer and beat meters to demonstrate how FFT data maps to 3D geometry in class.
- A producer showcasing a release: set TRACK_TITLE to the track name, capture PNG stills for social posts, and link the footer credit to your own site.

## FAQ

### How does the Music Audio Visualizer react to sound without an audio file?
The Music Audio Visualizer template generates its own music in the browser with the Web Audio API. A procedural synth sequencer plays the built-in track, and an AnalyserNode reads the frequency data to drive FFT bass, mid and high bands plus beat and onset detection. You can also switch to live microphone input, and the five Three.js scenes respond to either source.

### Can I change the built-in demo track title and brand name in the Music Audio Visualizer?
Yes. The Music Audio Visualizer template exposes BRAND, TRACK_TITLE and DEFAULT_THEME as variables. Set BRAND to your artist or project name, TRACK_TITLE to the label of your demo track, and DEFAULT_THEME to one of the four palettes: Midnight Neon, Solar Flare, Emerald Cyber or Liquid Gold. The prompt asks you to rewrite the surrounding copy to match your values.

### What are the five scenes and the keyboard shortcuts in the Music Audio Visualizer?
The Music Audio Visualizer template includes five reactive Three.js scenes: Neon Tunnel, Wireframe Terrain, Particle Galaxy, Pulsing Rings and Liquid Chrome Sphere. A keyboard shortcut sheet lists Space for play/pause, 1 to 5 for scenes, A for Auto-Drop, T for theme, S for screenshot, F for fullscreen and ? for the shortcut sheet. A bottom dock also switches scenes with one click.

### Can I capture a still image or go fullscreen during a Music Audio Visualizer session?
The Music Audio Visualizer template includes a one-click PNG screenshot download and a fullscreen toggle in the top control bar. The Three.js renderer keeps the drawing buffer so the captured PNG matches the current frame, and the page is built to fill the viewport with no scrollbars on desktop or mobile.

### Is there a free music visualizer template I can build with an AI coding agent?
The Music Audio Visualizer template on VibeFather is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs a Pro license, which also gives access to the source code of the live demos. You can add it to a project with the VibeFather CLI or copy the prompt into Claude Code, Codex, Cursor or another agent.

### How do I build a music audio visualizer website template with AI?
Copy the prompt from this page or run npx vibefather add music-audio-visualizer, replace [BRAND], [TRACK_TITLE] and [DEFAULT_THEME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Music Audio Visualizer website template demo?
The ChromaBeat (Solar Pulse) case was built by GPT-6.2 Sol in Codex; the SynapseWave (Midnight Neon) case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Music Audio Visualizer website template use?
Music Audio Visualizer is a single-page website template tailored for fun & play and showcasing work, built with React, Tailwind CSS and Three.js and 3d / webgl, generative / canvas and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Music Audio Visualizer website template for a client or a business?
The Music Audio Visualizer website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Music Audio Visualizer website template work on mobile?
Yes. Every Music Audio Visualizer build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Music Audio Visualizer on VibeFather](https://vibefather.ai/templates/music-audio-visualizer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
