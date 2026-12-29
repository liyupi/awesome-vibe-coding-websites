# Glass Floating Spatial Media Player <sup>PRO</sup>

> Refractive liquid-glass spatial audio player with procedural cover art, real Web Audio chords, and queue drawer.

<a href="https://vibefather.ai/components/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/glass-floating-spatial-media-player/f353c13e-d260-460c-8ee2-067fb9dfbc28/webp.33b9d6f7db.webp" width="100%" alt="Glass Floating Spatial Media Player — Liquid Glass Spatial Audio Player UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Glass Floating Spatial Media Player is a standalone pure-stage spatial UI component floating on a deep obsidian canvas. Engineered with hairline specular Fresnel rim lighting, translucent layered glass surfaces, and generative procedural gradient album cover art, the compact widget packs real Web Audio polyphonic synthesis inside zero external audio dependencies. Visitors can pick from three original ambient and lo-fi tracks—each synthesizing lush, warm harmonic chord progressions with soft low-pass pads and delicate melodic plucks when unmuted and played—while watching an animated frequency bar equalizer respond dynamically to the live audio spectrum. A pointer-draggable glass progress scrubber with tabular monospace timecodes lets users seek smoothly through each track, and an integrated mini track-queue drawer expands cleanly within the glass shell without disturbing the minimalist studio framing. Built for creative engineers, audio apps, and modern spatial interfaces using React and Tailwind CSS, the player keeps all track metadata centralized for quick swapping and tucks audio mute, glass optical controls, and a clean copyable React TypeScript snippet behind a collapsed bottom-right corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Glass, Aurora, Dark |
| Effects | Micro-interactions, Generative / Canvas, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/glass-floating-spatial-media-player.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/glass-floating-spatial-media-player?case=f353c13e-d260-460c-8ee2-067fb9dfbc28&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/glass-floating-spatial-media-player/f353c13e-d260-460c-8ee2-067fb9dfbc28/shot_desktop.b16d9b6e1a.webp" width="100%" alt="Glass Floating Spatial Media Player — Ambient synth trio, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Ambient synth trio</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/glass-floating-spatial-media-player?case=f353c13e-d260-460c-8ee2-067fb9dfbc28&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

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

### How do I install or reuse the Glass Floating Spatial Media Player UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/glass-floating-spatial-media-player.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add glass-floating-spatial-media-player) and replace [BRAND], [TRACK_ONE_TITLE], [TRACK_ONE_ARTIST] and [AUDIO_BADGE] inside Claude Code, Cursor, or Codex.

### Does Glass Floating Spatial Media Player work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Glass Floating Spatial Media Player includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Glass Floating Spatial Media Player component free or Pro?
You can play with the live Glass Floating Spatial Media Player demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Glass Floating Spatial Media Player on VibeFather](https://vibefather.ai/components/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
