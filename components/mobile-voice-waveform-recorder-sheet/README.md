# Mobile Voice Waveform Recorder Sheet <sup>PRO</sup>

> Zero-chrome dark glass mobile voice recorder with 60fps reactive waveform, slide-to-cancel morph, and scrub preview.

<a href="https://vibefather.ai/components/mobile-voice-waveform-recorder-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-voice-waveform-recorder-sheet/3d8d2fae-726b-41d7-a416-cc7a76f3fb9a/webp.deb669cc9e.webp" width="100%" alt="Mobile Voice Waveform Recorder Sheet — Dark Glass Mobile Voice Waveform Recorder UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-voice-waveform-recorder-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Voice Waveform Recorder Sheet is a standalone, zero-chrome dark-glass audio recording component crafted for mobile messaging clients, voice memo apps, and tactile React interfaces. Centered cleanly on a pitch-obsidian studio stage (#07090E) with generous gallery whitespace and zero outer navigation bars, marketing titles, sidebars, page footers, or fake smartphone bezels, the floating dark-glass recording capsule opens directly in its signature live recording state so visitors immediately see a 60fps 48-bar reactive frequency waveform pulsing above an interactive slide-to-cancel rail. Because the amplitude bars are driven by a realistic offline multi-syllable synthetic voice cadence envelope with natural speech bursts, harmonic formant spread, and damped spring smoothing, the recorder behaves smoothly out of the box without browser microphone permission prompts. A crisp JetBrains Mono header tracks elapsed recording time and live peak dB beside a pulsing crimson indicator. Dragging the tactile mic orb leftward along the recessed glass rail dynamically shifts the waveform toward crimson and morphs the left edge into an expanding red trash discard burst; tapping or dragging upward on the hands-free Lock toggle transitions cleanly into locked recording and pause-play preview modes where users can scrub directly across any bar of the captured waveform, cycle playback speed, discard, or send. A single compact Controls and Code corner pill pinned at bottom-right with data-vf-stage-chrome stays collapsed on load, revealing state presets, voice cadence energy, obsidian or porcelain themes, acoustic palettes, optional Web Audio cues, and copyable React, Tailwind CSS, and shadcn TSX code.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Dark, Glass, Minimal |
| Effects | Micro-interactions, Drag & Physics, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-voice-waveform-recorder-sheet.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-voice-waveform-recorder-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-voice-waveform-recorder-sheet?case=3d8d2fae-726b-41d7-a416-cc7a76f3fb9a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-voice-waveform-recorder-sheet/3d8d2fae-726b-41d7-a416-cc7a76f3fb9a/shot_desktop.ec6eb7a97a.webp" width="100%" alt="Mobile Voice Waveform Recorder Sheet — Sona voice note capsule, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Sona voice note capsule</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-voice-waveform-recorder-sheet?case=3d8d2fae-726b-41d7-a416-cc7a76f3fb9a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional voice messaging app brand | Sona |
| `[CHANNEL_LABEL]` | Active voice note thread or recipient label | Design Sync |
| `[ACCENT_HEX]` | Primary waveform bar luminance hex | #38BDF8 |
| `[MAX_DURATION]` | Maximum voice clip length in seconds | 60 |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-voice-waveform-recorder-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A voice memo app: set [BRAND] to your app name, [CHANNEL_LABEL] to a recipient or folder, and [MAX_DURATION] to your clip limit.
- A podcast or audio studio: use the Expressive cadence profile, swap [ACCENT_HEX] for your show color, and relabel the Send action as Publish.
- A messaging client: point [CHANNEL_LABEL] at the active conversation and connect the Send confirmation to your own upload step.
- An audio UI portfolio piece: keep the zero-chrome stage, set [BRAND] to your name, and use the Controls and Code pill to export the TSX for your case study.

## FAQ

### Does the Mobile Voice Waveform Recorder Sheet need microphone permission to show a waveform?
No. The Mobile Voice Waveform Recorder Sheet drives its 48-bar waveform from an offline synthetic voice cadence envelope, so the recorder shows a realistic moving waveform on load with no microphone permission prompt and no getUserMedia call. The demo is pre-seeded with captured waveform history, so visitors see the live recording state immediately. Your own app still needs to capture real audio if you want to record actual voice notes.

### What happens when a user slides the mic orb left to cancel a recording?
Dragging the mic orb left along the recessed glass rail shifts the waveform toward crimson and morphs the left edge into an expanding red trash discard burst. The Mobile Voice Waveform Recorder Sheet triggers the discard at 72 percent or more leftward travel with a magnetic detent, and releases back to the recording position if the user lets go early. The Lock toggle also accepts an upward drag to enter hands-free locked recording.

### Can users scrub through a recorded voice note and change playback speed in this template?
Yes. After locking the Mobile Voice Waveform Recorder Sheet, the capsule moves into a paused and playback preview mode where users can scrub directly across any bar of the captured waveform with a pointer or finger. The same state offers a 1x, 1.5x and 2x playback rate toggle, a Discard Trash action and a Send confirmation. A smooth horizontal progress split marks the playhead across the 48 bars.

### What can I change in the Mobile Voice Waveform Recorder Sheet prompt before I hand it to an AI coding agent?
The prompt exposes four variables: [BRAND] for the product name, [CHANNEL_LABEL] for the thread or recipient shown beside the live indicator, [ACCENT_HEX] for the waveform bar color and Send orb, and [MAX_DURATION] for the maximum clip length in seconds. The prompt also lists three acoustic palettes and three voice cadence profiles, plus an optional Web Audio cue layer that stays muted until a visitor opts in.

### Does the Mobile Voice Waveform Recorder Sheet respect reduced motion settings?
Yes. The Mobile Voice Waveform Recorder Sheet honors prefers-reduced-motion by rendering a static calibrated 48-bar voice envelope snapshot instead of the animated waveform, while keeping scrubbing and state changes instant. The optional Web Audio cue layer is separate and stays inactive on load, starting only inside a user gesture after a visitor turns it on in the Controls and Code pill.

### How do I install or reuse the Mobile Voice Waveform Recorder Sheet UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-voice-waveform-recorder-sheet.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-voice-waveform-recorder-sheet) and replace [BRAND], [CHANNEL_LABEL], [ACCENT_HEX] and [MAX_DURATION] inside Claude Code, Cursor, or Codex.

### Does Mobile Voice Waveform Recorder Sheet work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Voice Waveform Recorder Sheet includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Voice Waveform Recorder Sheet component free or Pro?
You can play with the live Mobile Voice Waveform Recorder Sheet demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Voice Waveform Recorder Sheet on VibeFather](https://vibefather.ai/components/mobile-voice-waveform-recorder-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
