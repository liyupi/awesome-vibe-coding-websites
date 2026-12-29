# Glass Floating Spatial Media Player <sup>PRO</sup>

> Refractive liquid-glass spatial audio player with procedural cover art, real Web Audio chords, and queue drawer.

<a href="https://vibefather.ai/templates/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/glass-floating-spatial-media-player/f353c13e-d260-460c-8ee2-067fb9dfbc28/webp.33b9d6f7db.webp" width="100%" alt="Glass Floating Spatial Media Player — Liquid Glass Spatial Audio Player UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Glass Floating Spatial Media Player is a standalone pure-stage spatial UI component floating on a deep obsidian canvas. Engineered with hairline specular Fresnel rim lighting, translucent layered glass surfaces, and generative procedural gradient album cover art, the compact widget packs real Web Audio polyphonic synthesis inside zero external audio dependencies. Visitors can pick from three original ambient and lo-fi tracks—each synthesizing lush, warm harmonic chord progressions with soft low-pass pads and delicate melodic plucks when unmuted and played—while watching an animated frequency bar equalizer respond dynamically to the live audio spectrum. A pointer-draggable glass progress scrubber with tabular monospace timecodes lets users seek smoothly through each track, and an integrated mini track-queue drawer expands cleanly within the glass shell without disturbing the minimalist studio framing. Built for creative engineers, audio apps, and modern spatial interfaces using React and Tailwind CSS, the player keeps all track metadata centralized for quick swapping and tucks audio mute, glass optical controls, and a clean copyable React TypeScript snippet behind a collapsed bottom-right corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md), [App Landing](../../types/app-landing.md) |
| Style | [Glass](../../styles/glass.md), [Aurora](../../styles/aurora.md), [Dark](../../styles/dark.md) |
| Effects | Micro-interactions, Generative / Canvas, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/glass-floating-spatial-media-player?case=f353c13e-d260-460c-8ee2-067fb9dfbc28&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/glass-floating-spatial-media-player/f353c13e-d260-460c-8ee2-067fb9dfbc28/shot_desktop.b16d9b6e1a.webp" width="100%" alt="Glass Floating Spatial Media Player — Ambient synth trio, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Ambient synth trio</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/glass-floating-spatial-media-player?case=f353c13e-d260-460c-8ee2-067fb9dfbc28&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Spatial Audio Studio | Lumenfield Audio |
| `[TRACK_ONE_TITLE]` | Default Featured Track Title | Nocturne in Glass |
| `[TRACK_ONE_ARTIST]` | Default Featured Artist Name | Mara Solis |
| `[AUDIO_BADGE]` | Spatial Format Micro-Badge | SPATIAL · 48kHz |
| `[QUEUE_LABEL]` | Mini Queue Drawer Label | Up Next |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A podcast studio: set the brand to your show, rename the three tracks to recent episodes and replace the spatial badge with your release schedule.
- An indie game composer's portfolio: swap the track titles for your own pieces, keep the procedural cover art and let the queue drawer list your latest releases.
- A music app landing page: use the player as the centerpiece, change the queue label to your product's playlist name and link the code drawer snippet to your docs.
- A design engineer's case study: keep the default ambient trio, rename the brand to your studio and use the optical controls popover to demonstrate the glass rim treatment.

## FAQ

### Does the Glass Floating Spatial Media Player actually play audio, or is it just a visual mockup?
The Glass Floating Spatial Media Player plays real audio synthesized in the browser with the Web Audio API, with no audio files and no external dependencies. Three original tracks, including Nocturne in Glass by Mara Solis, run warm chord progressions through a low-pass filter and stereo delay. Audio starts only after a click on Play or a track, so nothing plays until the visitor asks for it.

### How do I swap in my own tracks or change the track titles and artist names?
Track titles, artist names and palette choices live in one content file, so you can rename the three tracks, change the artist credits and update the brand name without touching the player components. The current tracks are generated chord progressions rather than recordings; to play real audio files you would replace the synthesis step with file playback while keeping the cover art, equalizer and scrubber.

### What is the bottom-right pill on the Glass Floating Spatial Media Player, and what does it contain?
The collapsed pill in the bottom-right corner holds the mute toggle, an optical glass controls popover and a code drawer with a copyable React TypeScript snippet for the player. It is marked so that card thumbnails and hover videos on VibeFather can hide it while it stays fully interactive in the live demo. The player itself has no header, navbar, hero copy or footer.

### Can I use the Glass Floating Spatial Media Player in a commercial audio app or client project?
The Glass Floating Spatial Media Player is a Pro template, so commercial and client work is covered by Pro membership. Pro shows the full prompt, the stack and the variables publicly, and the demo source code comes with Pro. The prompt and every DESIGN.md on VibeFather are free for personal, non-commercial use under CC BY-NC 4.0.

### How do I run the Glass Floating Spatial Media Player locally and change the brand name first?
Run npx vibefather add glass-floating-spatial-media-player to pull the template into your project, then start the Vite dev server. The brand name, featured track title, artist name, spatial badge and queue label are the variables to change first, all collected in the content file. The output builds to static files, so it can be hosted on any static host without a backend.

### How do I build a glass floating spatial media player website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add glass-floating-spatial-media-player, replace [BRAND], [TRACK_ONE_TITLE], [TRACK_ONE_ARTIST] and [AUDIO_BADGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Glass Floating Spatial Media Player website template demo?
The Ambient synth trio case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Glass Floating Spatial Media Player website template use?
Glass Floating Spatial Media Player is a single-page website template tailored for showcasing work and fun & play, built with React and Tailwind CSS and micro-interactions, generative / canvas and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Glass Floating Spatial Media Player website template free to use?
Glass Floating Spatial Media Player is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Glass Floating Spatial Media Player website template work on mobile?
Yes. Every Glass Floating Spatial Media Player build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Glass Floating Spatial Media Player on VibeFather](https://vibefather.ai/templates/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
