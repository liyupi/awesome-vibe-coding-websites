# Mobile Audio Trim Voice Note Bubble <sup>PRO</sup>

> Zero-chrome frosted-daylight mobile voice-note bubble with waveform scrubbing, trim handles, speed cycle & audio.

<a href="https://vibefather.ai/components/mobile-audio-trim-voice-note-bubble?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-audio-trim-voice-note-bubble/d1b0c24c-f121-4cfa-8fdc-612f4aee3b86/webp.614411cca3.webp" width="100%" alt="Mobile Audio Trim Voice Note Bubble — Mobile Voice Note Waveform Player Bubble built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-audio-trim-voice-note-bubble?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Audio Trim Voice Note Bubble is a standalone, zero-chrome frosted-daylight glass UI component engineered for mobile messaging apps, calm team workspaces, and async voice collaboration feeds. Centered cleanly on a bright #F5F7FA studio canvas with zero outer navbars, hero copy, footers, or fake phone frames, the component renders inside a translucent floating voice-note card crafted for effortless one-thumb playback and precision editing. At its core sits a 44-bar sculpted speech-cadence waveform with buttery pointer-capture click-and-drag scrubbing, paired with a circular morphing Play/Pause button and a spring-animated 1x / 1.5x / 2x playback speed cycle pill. Opening directly in its signature active state at 38% playback progress (0:14 / 0:38) so the illuminated cobalt progress bars, live monospace duration counter, and synchronized phrase-level transcript preview read immediately, the bubble springs to life the moment a user presses Play or scrubs the bars. Activating the inline Trim pill reveals draggable In and Out frosted glass clip handles directly along the waveform so listeners can isolate and preview a custom audio segment with live trimmed duration feedback. Built-in procedural Web Audio API synthesis (strictly unlocked on user gesture, zero external MP3 files) renders a warm, gentle voice-cadence harmonic tone preview dynamically modulated by each waveform bar's amplitude and the selected playback speed, complete with a quick mute toggle. A single compact floating Controls and Code pill pinned strictly at the bottom-right corner with data-vf-stage-chrome lets developers switch bubble variants, voice-note presets, daylight accent palettes, trim handles, and copy clean TSX and CSS snippets.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Frosted Daylight Product, Glass, Calm Modular Workspace |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-audio-trim-voice-note-bubble.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-audio-trim-voice-note-bubble?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-audio-trim-voice-note-bubble?case=d1b0c24c-f121-4cfa-8fdc-612f4aee3b86&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-audio-trim-voice-note-bubble/d1b0c24c-f121-4cfa-8fdc-612f4aee3b86/shot_desktop.f208b2c67c.webp" width="100%" alt="Mobile Audio Trim Voice Note Bubble — Alder Note design voice memo, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Alder Note design voice memo</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-audio-trim-voice-note-bubble?case=d1b0c24c-f121-4cfa-8fdc-612f4aee3b86&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional workspace chat brand name | Alder Note |
| `[SENDER_NAME]` | Fictional voice-note speaker name | Nora Chen |
| `[CHANNEL_LABEL]` | Workspace channel or note label | Product Design · Voice Memo |
| `[NOTE_CAPTION]` | Short voice note topic summary | Updated card spacing & frosted border tokens |
| `[ACCENT_HEX]` | Primary played waveform accent hex | #2563EB |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-audio-trim-voice-note-bubble?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A messaging app team: set the brand, sender name and channel label to your product's voice notes, then keep the trim handles and speed cycle as the default composer preview.
- A design-system team: use the bubble as the reference for a frosted voice-note card, swapping the accent hex to match your palette and copying the TSX and CSS snippets into your library.
- A podcast or voice-memo product: replace the synthetic tone with your own recordings and use the phrase transcript preview to show synced captions under the waveform.
- A calm team workspace: set the channel label to your workspace context and the caption to a short update summary, then present the bubble as an async standup note in your product tour.

## FAQ

### What can I change on the Mobile Audio Trim Voice Note Bubble without touching the code?
The Mobile Audio Trim Voice Note Bubble exposes five variables: the workspace brand, the sender name shown beside the geometric monogram avatar, the channel label under it, a short note caption, and the accent hex used for played waveform bars, the Play/Pause button and the trim handles. Swapping those turns the Alder Note demo into your own product's voice note while the waveform, scrubbing and trim behaviour stay as designed.

### How does the waveform scrubbing and audio trim actually work in this bubble?
The Mobile Audio Trim Voice Note Bubble renders a 44-bar speech-cadence waveform you can click or drag to scrub, with a floating timestamp tooltip following the pointer and a spring pulse on the active bar. Turning on the Trim pill reveals draggable In and Out frosted handles along the waveform, so a listener can isolate a segment and see the trimmed duration update live before previewing it.

### Does the voice note play real audio files, or is the sound generated in the browser?
The Mobile Audio Trim Voice Note Bubble synthesises its preview in the browser with the Web Audio API and ships no MP3 files. A warm voice-cadence harmonic tone is modulated by each waveform bar's amplitude and the selected playback speed, and it only starts after a user gesture. A mute pill sits next to the speed cycle, so you can wire your own recordings in later without changing the layout.

### Can I use the Mobile Audio Trim Voice Note Bubble in a commercial client project?
The Mobile Audio Trim Voice Note Bubble is a Pro template. Its brief, stack and variables are public, while the full prompt and the demo source code come with Pro, which is the licence you need for commercial and client work. Free templates on VibeFather are limited to personal, non-commercial use, so a messaging product shipped to customers falls under Pro.

### How do I install the Mobile Audio Trim Voice Note Bubble and get the component code out?
Run npx vibefather add mobile-audio-trim-voice-note-bubble to pull the template into your project, or open the floating Controls and Code pill pinned at the bottom-right of the demo to copy the TSX and CSS snippets directly. That pill also switches bubble variants, voice-note presets, daylight accent palettes and the trim handles, so you can settle on a look before exporting.

### How do I install or reuse the Mobile Audio Trim Voice Note Bubble UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-audio-trim-voice-note-bubble.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-audio-trim-voice-note-bubble) and replace [BRAND], [SENDER_NAME], [CHANNEL_LABEL] and [NOTE_CAPTION] inside Claude Code, Cursor, or Codex.

### Does Mobile Audio Trim Voice Note Bubble work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Audio Trim Voice Note Bubble includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Audio Trim Voice Note Bubble component free or Pro?
You can play with the live Mobile Audio Trim Voice Note Bubble demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Audio Trim Voice Note Bubble on VibeFather](https://vibefather.ai/components/mobile-audio-trim-voice-note-bubble?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
