# 3D Acoustic Vinyl Listening Room Sim <sup>PRO</sup>

> Shape a 3D walnut hi-fi listening room, toggle acoustic panels, and hear live Web Audio room EQ and RT60.

<a href="https://vibefather.ai/templates/3d-acoustic-vinyl-listening-room-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-acoustic-vinyl-listening-room-sim/6e2075d5-9dd7-4d63-80ab-415296a305b1/webp.346e3d0d35.webp" width="100%" alt="3D Acoustic Vinyl Listening Room Sim — 3D Hi-Fi Listening Room &amp; Acoustic Sim built by Claude Opus 5.6 and GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-acoustic-vinyl-listening-room-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

An atmospheric Three.js 3D mid-century audiophile listening sanctuary and live Web Audio room acoustics simulator built with React, TypeScript, and Tailwind CSS. Crafted for acoustic designers, hi-fi enthusiasts, architectural visualizers, and sound labs, it places visitors inside a moody walnut-slat listening chamber anchored by a spinning direct-drive vinyl turntable with animated tonearm cueing, a glowing Class-A vacuum-tube amplifier, twin folded-horn floorstanding speakers with bass-reactive woofer cones, and a sculpted bent-walnut lounge chair on an oiled herringbone oak floor. Every acoustic control drives both the 3D architecture and real-time synthesized Web Audio DSP: toggling corner bass traps, quadratic timber diffusers, heavy crimson velvet drapes, or a tufted wool rug visibly deploys each treatment inside the chamber while audibly flattening low-end standing waves, taming flutter reflections, and tightening RT60 reverberation decay. Visitors can also drag the listening chair across a 2D floorplan pad and adjust speaker toe-in to inspect 3D acoustic wave rings, early reflection paths, and stereo sweet-spot lock in real time. A warm-paper parchment measurement console pairs illuminated dual analog VU meters with a live 20 Hz to 20 kHz parametric room response graph, octave-band RT60 bars, and offline PNG or printable PDF acoustic room report exports. All brand labels, room dimensions, track presets, and acoustic parameters live cleanly inside a single content module.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../categories/explainers-slides.md) |
| Site type | [Visual Generator](../../types/visual-asset.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Warm Paper](../../styles/warm-paper.md), [Dark](../../styles/dark.md), [Cinematic](../../styles/cinematic.md) |
| Effects | 3D / WebGL, Tactile Sound, Micro-interactions |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/3d-acoustic-vinyl-listening-room-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-acoustic-vinyl-listening-room-sim?case=6e2075d5-9dd7-4d63-80ab-415296a305b1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-acoustic-vinyl-listening-room-sim/6e2075d5-9dd7-4d63-80ab-415296a305b1/shot_desktop.9f77d06f7f.webp" width="100%" alt="3D Acoustic Vinyl Listening Room Sim — Nordic cedar vinyl mastering lounge, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Nordic cedar vinyl mastering lounge</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/3d-acoustic-vinyl-listening-room-sim?case=6e2075d5-9dd7-4d63-80ab-415296a305b1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-acoustic-vinyl-listening-room-sim?case=47143a3e-98b0-4f23-8ac7-93135893ba29&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-acoustic-vinyl-listening-room-sim/47143a3e-98b0-4f23-8ac7-93135893ba29/shot_desktop.04cee7349f.webp" width="100%" alt="3D Acoustic Vinyl Listening Room Sim — Kyoto walnut hi-fi listening room, built by GPT-6.3 Astra in Codex"></a><br>
<b>Kyoto walnut hi-fi listening room</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-acoustic-vinyl-listening-room-sim?case=47143a3e-98b0-4f23-8ac7-93135893ba29&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Listening Studio Brand | Sonora Chamber |
| `[SYSTEM_NAME]` | Hi-Fi Reference System | Series IV Triode & Horn |
| `[STUDIO_LOCATION]` | Acoustic Lab City | Kyoto Acoustic Lab |
| `[ROOM_DIMENSIONS]` | Room Dimensions | 5.8 × 4.4 × 2.9 m |
| `[VINYL_PRESSING]` | Featured Vinyl Record | Velvet Nocturne · Side A |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-acoustic-vinyl-listening-room-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A hi-fi dealer: set [BRAND] and [SYSTEM_NAME] to your showroom rig, then demo speaker toe-in and treatment toggles during a listening appointment.
- An acoustic consultancy: stamp [STUDIO_LOCATION] and [ROOM_DIMENSIONS] on the exported room report and send it to clients as a first-pass treatment proposal.
- A vinyl label or record shop: set [VINYL_PRESSING] to a release, swap the synthesized track presets for that record's mood, and share the room as a launch page.
- An interior design studio: use the walnut, velvet and herringbone palette to pitch a mid-century listening room, changing drapes and rug to show treatment options.

## FAQ

### Does the 3D Acoustic Vinyl Listening Room Sim actually play sound, or is it only a visual?
The 3D Acoustic Vinyl Listening Room Sim plays real sound. Every acoustic control drives both the 3D chamber and a live Web Audio chain: toggling corner bass traps, quadratic timber diffusers, crimson velvet drapes or the wool rug visibly deploys each treatment while audibly changing low-end room modes and RT60 decay. Audio starts only after you press play, and the synthesized tracks, vinyl crackle and reverb are generated in the browser with no audio files.

### Can I export an acoustic room measurement report from the listening room simulator?
Yes. The 3D Acoustic Vinyl Listening Room Sim pairs illuminated analog VU meters with a live 20 Hz to 20 kHz room response graph and octave-band RT60 bars, then exports them as a PNG image or a printable PDF acoustic room report. The report carries your [BRAND], [SYSTEM_NAME], [STUDIO_LOCATION] and [ROOM_DIMENSIONS] values, so it reads as a dossier for your own studio rather than a generic screenshot.

### How do I rebrand the listening room simulator for my own hi-fi studio or acoustic lab?
Set the five variables in the content module: [BRAND] for the studio name in the header, amplifier badge and report, [SYSTEM_NAME] for the tube and horn rig, [STUDIO_LOCATION] for the lab city on the dossier, [ROOM_DIMENSIONS] for the mode readouts, and [VINYL_PRESSING] for the record label on the spinning turntable and the transport bar. Everything else, including lighting and layout, stays as built.

### Can I use the 3D Acoustic Vinyl Listening Room Sim for a client project or commercial acoustic demo?
Commercial and client use of the 3D Acoustic Vinyl Listening Room Sim requires Pro. The template is a Pro template, so its brief, stack and variables are public while the full prompt and the demo source code come with Pro membership. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only.

### What should I change first in the listening room simulator to make it feel like my own room?
Start with [ROOM_DIMENSIONS], because the acoustic mode readouts and RT60 figures are framed around that volume, then set [BRAND] and [SYSTEM_NAME] so the header, amplifier badge and exported report match your studio. After that, swap [VINYL_PRESSING] for your reference record and [STUDIO_LOCATION] for your city, and check the treatment toggles still read clearly in the measurement console.

### How do I build a 3D acoustic vinyl listening room sim website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-acoustic-vinyl-listening-room-sim, replace [BRAND], [SYSTEM_NAME], [STUDIO_LOCATION] and [ROOM_DIMENSIONS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Acoustic Vinyl Listening Room Sim website template demo?
The Nordic cedar vinyl mastering lounge case was built by Claude Opus 5.6 in Claude Code; the Kyoto walnut hi-fi listening room case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Acoustic Vinyl Listening Room Sim website template use?
3D Acoustic Vinyl Listening Room Sim is a single-page website template tailored for showcasing work and teaching & explaining, built with React, Three.js and Tailwind CSS and 3d / webgl, tactile sound and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Acoustic Vinyl Listening Room Sim website template free to use?
3D Acoustic Vinyl Listening Room Sim is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Acoustic Vinyl Listening Room Sim website template work on mobile?
Yes. Every 3D Acoustic Vinyl Listening Room Sim build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More Interactive Explainers & Slides](../../categories/explainers-slides.md) · [3D Acoustic Vinyl Listening Room Sim on VibeFather](https://vibefather.ai/templates/3d-acoustic-vinyl-listening-room-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
