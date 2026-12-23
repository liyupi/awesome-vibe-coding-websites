# 3D Autonomous Drone Swarm Show Sim <sup>PRO</sup>

> Three.js 500-drone night-sky light-show choreographer morphing across 6 3D formations & live custom sky-text with Boids avoidance, synth.

<a href="https://vibefather.ai/templates/3d-autonomous-drone-swarm-show-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-autonomous-drone-swarm-show-sim/f5718e24-4ef3-4232-ac36-5ef55a7ffdec/webp.b52f356ca1.webp" width="100%" alt="3D Autonomous Drone Swarm Show Sim — 3D 500-Drone Night Light-Show Choreographer built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-autonomous-drone-swarm-show-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

An electrifying Three.js aerial choreography simulator commanding five hundred illuminated RGB quadcopters above a starlit waterfront skyline. Watch the swarm fly smooth collision-avoidance trajectories into six volumetric 3D formations—including a flapping luminous Phoenix, orbiting Saturn rings, rotating DNA double helix, architectural arch, planetary globe, and any custom word you type live into the sky—reflected across dark harbor water below. Monitor live inter-drone separation, battery telemetry, and wind gusts, switch between harbor-wide, crowd, chase-drone, and tactical cameras synced to a procedural orchestral synth score, and export 24-second WebM light-show videos.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Dark](../../styles/dark.md), [Aurora](../../styles/aurora.md), [Terminal](../../styles/terminal.md) |
| Effects | 3D / WebGL, Generative / Canvas, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-autonomous-drone-swarm-show-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-autonomous-drone-swarm-show-sim?case=f5718e24-4ef3-4232-ac36-5ef55a7ffdec&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-autonomous-drone-swarm-show-sim/f5718e24-4ef3-4232-ac36-5ef55a7ffdec/shot_desktop.db9d0f2586.webp" width="100%" alt="3D Autonomous Drone Swarm Show Sim — AetherSwarm — 500-Drone Harbor Finale, built by GPT-6.3 Astra in Codex"></a><br>
<b>AetherSwarm — 500-Drone Harbor Finale</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-autonomous-drone-swarm-show-sim?case=f5718e24-4ef3-4232-ac36-5ef55a7ffdec&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[STUDIO_NAME]` | Swarm studio brand | AetherSwarm |
| `[SHOW_TITLE]` | Default light show | Harbor Nocturne · 500 LED Drones |
| `[ENGINE_TAG]` | Physics badge | Boids Collision-Avoidance · 60fps |
| `[TIMELINE_SPEC]` | Show duration badge | 24s 6-Cue Sky Choreography |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-autonomous-drone-swarm-show-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An event production studio: set STUDIO_NAME and SHOW_TITLE to your next event, then type the client's brand into the sky-text formation for the pitch.
- A creative coding portfolio: keep the harbor scene, swap the default formations order in the timeline and export a WebM reel of your best choreography.
- A robotics or swarm research demo: raise Wind Gust Turbulence and watch min separation and safety violations in the telemetry HUD during a live talk.
- A music festival visual team: set the LED color mode to Beat Pulse Strobe, trim trail length for a cleaner look and export the 24-second WebM as a stage backdrop loop.

## FAQ

### How do I put my own brand name or a client's name into the drone sky-text?
Type the word into the Custom Live Sky-Text formation input and the 3D Autonomous Drone Swarm Show Sim samples the glyphs from an offscreen Canvas font and maps them to 500 drone positions. Words up to 10 characters work. To change the default studio name and show title for a client, edit the STUDIO_NAME and SHOW_TITLE variables in the content file and rewrite the surrounding copy.

### Can the drone swarm sim export a video I can send to a client?
Yes. The 3D Autonomous Drone Swarm Show Sim exports a 24-second WebM video with the visuals and the procedural synth score included, plus a 2x night-sky poster PNG and flight-cue waypoint files in JSON and CSV. The exports run offline in the browser, so you can hand the WebM to a client as a preview of a show concept without recording your screen.

### What formations and camera angles does the drone show simulator include?
The 3D Autonomous Drone Swarm Show Sim flies 500 drones into six formations: a flapping Luminous Phoenix, tilted Saturn with ice rings, a DNA double helix, a celestial globe with satellites, a starburst portal and your own custom sky-text. Four broadcast cameras follow the show, including a harbor reflection wide shot, a low-angle crowd view, an inside-swarm chase drone and an overhead radar view, plus free orbit controls.

### How do the collision avoidance and wind settings work in the swarm simulation?
The 3D Autonomous Drone Swarm Show Sim assigns each drone a target point in the current formation and applies Boids-style repulsive forces to keep a safety bubble of at least 1.8 meters between drones, with clamped climb and descent speeds. The Wind Gust Turbulence slider pushes the swarm off course so you can show how the flock recovers, and the telemetry panel reports minimum separation, peak velocity, battery state and safety violations live.

### Can I use the drone swarm template for a paid client project or event pitch?
Commercial and client use of the 3D Autonomous Drone Swarm Show Sim needs Pro. Pro templates show the brief, stack and variables publicly and give Pro members the full prompt and the demo source code. Free template prompts and all DESIGN.md files are licensed for personal, non-commercial use only, so an event producer pitching a real show should work from a Pro copy.

### How do I build a 3D autonomous drone swarm show sim website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-autonomous-drone-swarm-show-sim, replace [STUDIO_NAME], [SHOW_TITLE], [ENGINE_TAG] and [TIMELINE_SPEC] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Autonomous Drone Swarm Show Sim website template demo?
The AetherSwarm — 500-Drone Harbor Finale case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Autonomous Drone Swarm Show Sim website template use?
3D Autonomous Drone Swarm Show Sim is a single-page website template tailored for showcasing work and fun & play, built with React, Three.js and Tailwind CSS and 3d / webgl, generative / canvas and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Autonomous Drone Swarm Show Sim website template free to use?
3D Autonomous Drone Swarm Show Sim is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Autonomous Drone Swarm Show Sim website template work on mobile?
Yes. Every 3D Autonomous Drone Swarm Show Sim build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [3D Autonomous Drone Swarm Show Sim on VibeFather](https://vibefather.ai/templates/3d-autonomous-drone-swarm-show-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
