# Tactile Voice Memo Waveform Pill <sup>PRO</sup>

> Tactile 48-bar voice memo pill studio with drag scrubbing, speed control, Web Audio synth, and TSX.

<a href="https://vibefather.ai/components/tactile-voice-memo-waveform-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/tactile-voice-memo-waveform-pill/081dc9af-7267-44aa-8fcd-1b51b5a74ecd/webp.e4902ea9de.webp" width="100%" alt="Tactile Voice Memo Waveform Pill — Tactile Voice Memo Waveform Pill Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/tactile-voice-memo-waveform-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Tactile Voice Memo Waveform Pill is a standalone atomic UI component studio spotlighting one generously scaled, immediately playable audio voice-note capsule centered over a calm, refined stage. Crafted for frontend engineers, messaging product teams, and design engineers building voice notes, async team updates, or AI speech previews, the studio eliminates surrounding app chrome so every acoustic micro-interaction stands out clearly on first paint. Inside the centered pill, a spring-morphing Play and Pause button pairs with an interactive 48-bar waveform where visitors can click anywhere or press-and-drag smoothly to scrub playback position, complete with an inline hover preview stem, floating timestamp tooltip, tabular elapsed-and-total time readout, and live harmonic bar animation during playback. A crisp cycling speed pill transitions smoothly across 1x, 1.5x, and 2x with spring numeral flips while accelerating both the playback clock and the synthesized audio cadence in real time. Clicking Play unlocks a gesture-gated procedural Web Audio API engine that performs a warm melodic voice-pad preview along with subtle mechanical play, scrub, and speed-switch detents—requiring zero external audio files and paired with an explicit top-bar mute toggle. One unified Glass, Obsidian, and Paper theme switcher transforms both the calm studio backdrop and the pill's optical materiality without duplicate theme controls. Directly below, a streamlined dock switches between three realistic voice-note contours, toggles Capsule versus Needle waveform bars and synchronized transcript peek, and provides immediate access to a slide-up code drawer outputting parameterized React TSX, Tailwind CSS 4 styles, and the procedural Web Audio synthesizer ready for one-click copy.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Glass, Dark, Minimal |
| Effects | Micro-interactions, Drag & Physics, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + motion + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/tactile-voice-memo-waveform-pill.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/tactile-voice-memo-waveform-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/tactile-voice-memo-waveform-pill?case=081dc9af-7267-44aa-8fcd-1b51b5a74ecd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/tactile-voice-memo-waveform-pill/081dc9af-7267-44aa-8fcd-1b51b5a74ecd/shot_desktop.8ff1a99159.webp" width="100%" alt="Tactile Voice Memo Waveform Pill — Async design review voice note, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Async design review voice note</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/tactile-voice-memo-waveform-pill?case=081dc9af-7267-44aa-8fcd-1b51b5a74ecd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Invented acoustic studio brand name | Sona |
| `[SPEAKER_NAME]` | Fictional voice memo speaker name | Clara Osei |
| `[MEMO_TITLE]` | Default voice memo subject label | Checkout motion cadence note |
| `[MEMO_DURATION]` | Default voice memo duration string | 0:28 |
| `[ACCENT_HEX]` | Active waveform and play button accent hex | #E85D3F |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/tactile-voice-memo-waveform-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A messaging app team: set [BRAND] to your product, replace [SPEAKER_NAME] and [MEMO_TITLE] with a real voice note, and drop the capsule into your conversation thread.
- A voice AI company: use the pill as a speech preview, set [MEMO_DURATION] to your sample clip length, and swap the transcript peek for your model's output text.
- A design engineer's portfolio: keep the calm white stage, set [ACCENT_HEX] to your signature color, and link the Code drawer so visitors can copy the component.
- An async team tool: label the three voice-note contours for standups, design reviews and bug reports, and set [SPEAKER_NAME] to whoever recorded the note.

## FAQ

### Does the voice memo pill need an audio file to play the sound?
No. The Tactile Voice Memo Waveform Pill synthesizes its preview with the Web Audio API, generating a warm melodic voice-pad progression from a low-pass filtered triangle and sine chord sequence, plus small mechanical clicks on play, scrub and speed changes. The audio starts only when someone clicks Play, so nothing plays on load, and the top bar carries an explicit mute toggle.

### How do I change the speaker name, memo title, duration and accent color on the voice memo pill?
Set [SPEAKER_NAME], [MEMO_TITLE], [MEMO_DURATION], [ACCENT_HEX] and [BRAND] in the content file the prompt describes. The pill shows the speaker name and memo title on the capsule, the duration sets the default playback length, and the accent hex colors the played waveform bars and the Play button. The generated TSX code drawer picks up the same values, so the copied component matches what you see.

### Can I use the Tactile Voice Memo Waveform Pill in a client project?
Commercial and client work needs VibeFather Pro. The Tactile Voice Memo Waveform Pill is a Pro template: the brief, stack and variables are public, the full prompt and the demo source code come with Pro membership. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only. Pro also gives you the slide-up code drawer's parameterized React TSX and Tailwind CSS styles to drop into a client build.

### What can I switch in the dock below the voice memo pill?
The dock below the Tactile Voice Memo Waveform Pill switches between three voice-note contours, toggles Capsule or Needle waveform bars, and shows a synchronized transcript peek that follows playback. The floating corner controls hold the Glass, Obsidian and Paper theme switcher and the sound toggle, and the Code button opens a slide-up drawer with the TSX, Tailwind styles and Web Audio synthesizer ready to copy.

### How does scrubbing work on the 48-bar waveform, and does it work on touch screens?
Clicking anywhere on the 48-bar waveform jumps playback to that point, and press-and-drag scrubs smoothly across the bars. A hover preview stem and floating timestamp tooltip show where you are before you release, and the elapsed and total time readout uses tabular numerals so it does not jitter. The scrubber responds to pointer input, so dragging works on touch screens as well as with a mouse.

### How do I install or reuse the Tactile Voice Memo Waveform Pill UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/tactile-voice-memo-waveform-pill.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add tactile-voice-memo-waveform-pill) and replace [BRAND], [SPEAKER_NAME], [MEMO_TITLE] and [MEMO_DURATION] inside Claude Code, Cursor, or Codex.

### Does Tactile Voice Memo Waveform Pill work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Tactile Voice Memo Waveform Pill includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Tactile Voice Memo Waveform Pill component free or Pro?
You can play with the live Tactile Voice Memo Waveform Pill demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Tactile Voice Memo Waveform Pill on VibeFather](https://vibefather.ai/components/tactile-voice-memo-waveform-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
