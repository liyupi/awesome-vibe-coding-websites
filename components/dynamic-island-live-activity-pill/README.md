# Dynamic Island Live Activity Pill

> Zero-chrome spring-physics morphing Live Activity pill component across five live states with Web Audio haptic ticks.

<a href="https://vibefather.ai/components/dynamic-island-live-activity-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/dynamic-island-live-activity-pill/9b7decc7-1340-4169-81c9-dcab7de046f5/webp.4e6debaafb.webp" width="100%" alt="Dynamic Island Live Activity Pill — Spring-Physics Live Activity Morphing Pill built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/dynamic-island-live-activity-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Dynamic Island Live Activity Pill is a standalone, zero-chrome interactive UI component presented on a crisp frosted daylight studio stage. Designed for product engineers, interaction designers, and design-system teams, the component demonstrates fluid spring-physics geometry interpolation as a deep obsidian matte capsule seamlessly morphs width, height, and corner radius across five live operational states: Compact Idle, Music Player, Live Upload Progress, Delivery Countdown, and Voice Call. It opens directly in its signature expanded Music Player state with procedural geometric album art, live animated stereo EQ bars, interactive play and pause controls, track cycling, and a scrubbable timeline bar. Directly beneath the capsule sits a frosted glass five-state switcher dock with a shared spring active indicator so visitors can snap between every activity mode or trigger states via number keys one through five. Switching to Upload reveals a live animated circular progress ring with transfer speed and completion chime; Delivery displays an animated route track with a gliding courier marker and ticking ETA badge; Voice Call renders a reactive symmetric voice waveform with interactive microphone mute and call controls. Optional procedural Web Audio haptic micro-ticks add crisp tactile feedback after the first pointer interaction, while unobtrusive bottom-right Controls and Code pills let you tune spring stiffness, damping, and surface finish or copy clean React and Motion TSX code without cluttering the studio canvas.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Frosted Daylight Product, Glass, Minimal |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/dynamic-island-live-activity-pill.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/dynamic-island-live-activity-pill?case=9b7decc7-1340-4169-81c9-dcab7de046f5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/dynamic-island-live-activity-pill/9b7decc7-1340-4169-81c9-dcab7de046f5/shot_desktop.5fa8f93183.webp" width="100%" alt="Dynamic Island Live Activity Pill — Media and live telemetry pill, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Media and live telemetry pill</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/dynamic-island-live-activity-pill?case=9b7decc7-1340-4169-81c9-dcab7de046f5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Idle status mark | CADENCE |
| `[TRACK_TITLE]` | Default track title | Glass Meridian |
| `[ARTIST_NAME]` | Default artist name | Kora Vale |
| `[UPLOAD_FILE]` | Upload filename | studio-reel-master.mov |
| `[MERCHANT_NAME]` | Delivery merchant | Sora Roasters |
| `[CALLER_NAME]` | Voice caller name | Nadia Chen |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/dynamic-island-live-activity-pill.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add dynamic-island-live-activity-pill`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A music streaming product: set [TRACK_TITLE] and [ARTIST_NAME] to your catalogue and swap the procedural album art for your own cover art in the Music Player state.
- A delivery or courier service: set [MERCHANT_NAME] to your business and reword the route and ETA labels for your own order tracking copy.
- A design-system team: keep the obsidian capsule as a reference component and document the spring presets and five states in your internal component library.
- A studio portfolio page: use the pill as a live interactive piece on your work page, with [BRAND] set to your studio name and the dock left as the interaction.

## FAQ

### What are the five live states the Dynamic Island Live Activity Pill can morph between?
The Dynamic Island Live Activity Pill morphs across five states: Compact Idle, Music Player, Live Upload Progress, Delivery Countdown and Voice Call. Each state has its own capsule dimensions, corner radius and inner content, and the frosted glass dock beneath switches between them with a shared spring indicator. You can also jump to any state with number keys one through five.

### Which labels and text do I change to put my own brand on the Live Activity Pill?
The Dynamic Island Live Activity Pill keeps its copy in one content file. Set [BRAND] for the idle wordmark, [TRACK_TITLE] and [ARTIST_NAME] for the default track, [UPLOAD_FILE] for the upload filename, [MERCHANT_NAME] for the delivery state and [CALLER_NAME] for the voice call. Swapping those values updates both the live component and the code you copy out.

### How do I tune the spring physics and the capsule finish in the Live Activity Pill?
The Dynamic Island Live Activity Pill opens a Controls drawer in the bottom-right corner where you can adjust spring stiffness, damping and the surface finish. The default spring uses stiffness 380, damping 30 and mass 0.9, and the finish switches between the obsidian matte capsule, a graphite frosted look and daylight glass. The controls sit over the canvas without changing the centered component.

### Are the haptic ticks in the Dynamic Island Live Activity Pill real audio files?
The Dynamic Island Live Activity Pill synthesizes its haptic ticks, spring pops and upload completion chime in the browser with the Web Audio API, so there are no external audio files to load. Sound unlocks only after your first pointer or keyboard interaction and respects the mute state. The demo uses procedural vector artwork for album covers, the progress ring and the courier marker.

### Can I copy the React and Motion code for the Live Activity Pill into my own project?
The Dynamic Island Live Activity Pill includes a Code drawer that copies clean React and Motion TSX for the capsule. The demo is built with Vite, React, TypeScript, Tailwind CSS and Motion, and you can also add the template with the vibefather add command. The full prompt is free for personal, non-commercial use, while source code and commercial use come with Pro.

### How do I install or reuse the Dynamic Island Live Activity Pill UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/dynamic-island-live-activity-pill.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add dynamic-island-live-activity-pill) and replace [BRAND], [TRACK_TITLE], [ARTIST_NAME] and [UPLOAD_FILE] inside Claude Code, Cursor, or Codex.

### Does Dynamic Island Live Activity Pill work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Dynamic Island Live Activity Pill includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Dynamic Island Live Activity Pill in personal and commercial projects?
Dynamic Island Live Activity Pill's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Dynamic Island Live Activity Pill on VibeFather](https://vibefather.ai/components/dynamic-island-live-activity-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
