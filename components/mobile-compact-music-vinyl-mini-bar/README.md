# Mobile Compact Music Vinyl Mini Bar <sup>PRO</sup>

> Dark glass morphing mini-player bar and vinyl audio sheet with procedural spinning disc, live visualizer, and Web Audio synth.

<a href="https://vibefather.ai/components/mobile-compact-music-vinyl-mini-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-compact-music-vinyl-mini-bar/622386fa-be53-4fca-a39d-e2e32dd5239b/webp.07a8765bde.webp" width="100%" alt="Mobile Compact Music Vinyl Mini Bar — Dark Glass Morphing Vinyl Mini Audio Player built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-compact-music-vinyl-mini-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This standalone interactive UI component delivers a tactile mobile music player that morphs seamlessly between a compact floating mini-player bar and an expanded full cover art vinyl audio sheet against a pure obsidian studio backdrop. Designed with precision dark glass surfaces and subtle ambient color halos, the player features a procedural SVG vinyl record etched with concentric micro-grooves, stationary specular light highlights, an animated tonearm indicator, and bespoke geometric center sleeve artwork across three original ambient tracks. Pressing play initializes a pure Web Audio API ambient beat and warm chord-pad synthesizer directly in the browser with zero external audio files, feeding a live AnalyserNode that animates crisp stereo equalizer bars in both expanded and collapsed mini-bar states. A pointer-captured progress rail supports smooth scrubbing with tabular elapsed and total duration counters, while a fluid spring transition collapses the full cover sheet into a sleek 76px floating mini-bar complete with spinning mini disc, compact visualizer, play toggle, and hairline bottom progress bar. Every fictional track title, artist credit, accent palette, and chord voicing lives cleanly in a single content file so teams can adapt the player for podcasts, soundscapes, or audio previews effortlessly. A compact floating Controls and Code pill anchored to the bottom-right corner lets users switch views, change tracks, adjust synth volume, or copy standalone React and TypeScript code with zero horizontal overflow on 390px mobile screens.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Glass, Dark, Precision Dark SaaS |
| Effects | Micro-interactions, Tactile Sound, Drag & Physics |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-compact-music-vinyl-mini-bar.json` |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-compact-music-vinyl-mini-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-compact-music-vinyl-mini-bar?case=622386fa-be53-4fca-a39d-e2e32dd5239b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-compact-music-vinyl-mini-bar/622386fa-be53-4fca-a39d-e2e32dd5239b/shot_desktop.ee378c00f5.webp" width="100%" alt="Mobile Compact Music Vinyl Mini Bar — Late-night ambient vinyl player, built by GPT-6.3 Astra in Codex"></a><br>
<b>Late-night ambient vinyl player</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/components/mobile-compact-music-vinyl-mini-bar?case=622386fa-be53-4fca-a39d-e2e32dd5239b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional audio label or player name | Velvet Signal |
| `[TRACK_TITLE]` | Default featured track title | Nocturne Pulse |
| `[ARTIST]` | Default fictional artist name | Sora Lind |
| `[AUDIO_SPEC]` | Audio quality technical badge | 24-BIT · 96 kHz |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-compact-music-vinyl-mini-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- For an indie record label: set the brand to your label, retitle the three tracks with your releases and artist names, and keep the vinyl sheet as a release preview.
- For a podcast studio: replace the track titles with episode names, put the host in the artist slot, and use the mini-bar as a persistent episode player.
- For a meditation or soundscape app: rename the tracks after sessions, soften the accent colors, and describe the audio badge as your recording format.
- For a product launch page: use the vinyl sheet to preview a soundtrack or sonic logo, and set the brand to the product name.

## FAQ

### Where does the music in the Mobile Compact Music Vinyl Mini Bar actually come from?
The Mobile Compact Music Vinyl Mini Bar plays no audio files. Pressing play starts a Web Audio API synth in the browser that schedules a filtered ambient chord pad and a soft rhythmic pulse, voiced differently for each of the three tracks. Volume, mute and an optional vinyl warmth layer are controlled from the corner pill, and an analyser feeds the stereo equalizer bars.

### Can I use the Mobile Compact Music Vinyl Mini Bar for a real podcast or my own tracks?
The Mobile Compact Music Vinyl Mini Bar ships with three invented ambient tracks, their titles, artist credits, accent colors and chord voicings held in one content file. Swapping the titles, artists, durations and accent colors is a content edit; playing real recordings instead of the built-in synth means adding your own audio source and pointing the visualizer at it.

### How do I change the brand name, track titles and audio badge on the Mobile Compact Music Vinyl Mini Bar?
The Mobile Compact Music Vinyl Mini Bar prompt defines five variables: the brand or label name, the featured track title, the artist name, the audio quality badge and the footer credit. Set the brand to your label, replace the default track and artist with your own, and pick a fidelity badge that matches your audio. All copy sits in one content file so headlines and labels follow.

### What makes the Mobile Compact Music Vinyl Mini Bar different from a normal audio player component?
The Mobile Compact Music Vinyl Mini Bar morphs between a compact floating mini-player bar and a full cover art vinyl sheet with a spring transition. The record is drawn in SVG with concentric micro-grooves, a stationary sheen and an articulated tonearm, and the progress rail can be scrubbed by dragging. Both the expanded sheet and the collapsed bar show live equalizer bars.

### Can I use the Mobile Compact Music Vinyl Mini Bar in a client project or commercial app?
The Mobile Compact Music Vinyl Mini Bar is a Pro template, so commercial and client use is covered. The brief, stack and variables are public, the full prompt and the demo source code come with Pro membership, and you can add it to a project with the VibeFather command line tool or copy the standalone React and TypeScript code from the corner pill.

### How do I install or reuse the Mobile Compact Music Vinyl Mini Bar UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-compact-music-vinyl-mini-bar.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-compact-music-vinyl-mini-bar) and replace [BRAND], [TRACK_TITLE], [ARTIST] and [AUDIO_SPEC] inside Claude Code, Cursor, or Codex.

### Does Mobile Compact Music Vinyl Mini Bar work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Compact Music Vinyl Mini Bar includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Compact Music Vinyl Mini Bar component free or Pro?
You can play with the live Mobile Compact Music Vinyl Mini Bar demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Compact Music Vinyl Mini Bar on VibeFather](https://vibefather.ai/components/mobile-compact-music-vinyl-mini-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
