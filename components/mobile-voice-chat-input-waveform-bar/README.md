# Mobile Voice Chat Input Waveform Bar <sup>PRO</sup>

> Zero-chrome mobile messaging composer morphing between text, attachment tray, live hold-to-talk waveform, and playable voice bubbles.

<a href="https://vibefather.ai/components/mobile-voice-chat-input-waveform-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-voice-chat-input-waveform-bar/c0cbfa42-c9cc-4fc4-9d8c-d0fd7b64bb58/webp.972e7b2a9d.webp" width="100%" alt="Mobile Voice Chat Input Waveform Bar — Mobile Voice Waveform Chat Composer Bar built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-voice-chat-input-waveform-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Voice Chat Input Waveform Bar is a standalone tactile messaging component engineered for mobile-first chat interfaces, audio collaboration rooms, and async voice-note workflows. Centered on a pure frosted daylight studio canvas with zero surrounding headers, navigation chrome, or marketing copy, the component pairs a compact preview stack of recent message bubbles above a fluidly morphing rounded input capsule. On initial load, visitors immediately encounter both a scrubbable recorded voice message bubble complete with twenty-eight emerald waveform bars and speed switcher, and an active live voice-recording capsule oscillating at sixty frames per second with a glowing indicator dot, monospace timer, vivid coral cancel trigger, and emerald send button. Sending or cancelling smoothly morphs the capsule into a clean text composer featuring a rotating plus trigger that unfolds a four-tile frosted attachment tray for Photo, Location, File, and Poll cards. Pressing and holding the emerald microphone pill engages true pointer-tracked hold-to-talk recording where sliding left toward the expanding coral trash target cancels with an elastic detent and sliding upward locks hands-free capture. Every recorded note appends straight into the preview stack as a genuinely playable voice bubble with interactive waveform scrubbing and subtle procedural Web Audio synthesis. All sample copy, recipient labels, attachment payloads, and waveform sensitivity defaults live in a single content file, accompanied by a compact bottom-right Controls and Code pill for switching composer modes and copying the standalone React and Tailwind source.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Frosted Daylight Product, Calm Modular Workspace, Minimal |
| Effects | Micro-interactions, Drag & Physics, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-voice-chat-input-waveform-bar.json` |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-voice-chat-input-waveform-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-voice-chat-input-waveform-bar?case=c0cbfa42-c9cc-4fc4-9d8c-d0fd7b64bb58&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-voice-chat-input-waveform-bar/c0cbfa42-c9cc-4fc4-9d8c-d0fd7b64bb58/shot_desktop.c87e9cce24.webp" width="100%" alt="Mobile Voice Chat Input Waveform Bar — Emerald Voice Composer, built by GPT-6.3 Astra in Codex"></a><br>
<b>Emerald Voice Composer</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/components/mobile-voice-chat-input-waveform-bar?case=c0cbfa42-c9cc-4fc4-9d8c-d0fd7b64bb58&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional workspace label | Verve Audio |
| `[RECIPIENT_NAME]` | Conversation contact name | Owen Mercer |
| `[SAMPLE_PROMPT]` | Incoming message preview text | Can you share the final booth mix notes before soundcheck? |
| `[INPUT_PLACEHOLDER]` | Text composer placeholder string | Message Owen Mercer... |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-voice-chat-input-waveform-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A podcast production team: set the workspace label to your studio, change the contact name to the episode producer and keep the playable voice bubble for mix notes.
- A field service app: replace the incoming message preview with a technician's job update and rename the attachment tiles for Photo, Location, File and Poll to match your tickets.
- An interaction design portfolio: keep the zero-chrome studio canvas and let the morphing composer and scrubbable waveform be the piece you present, with the placeholder text pointing to your own case study.
- A voice-note collaboration room: set the contact name to a channel or room label and use the slide-up hands-free lock as the demo of long-form async recording.

## FAQ

### Does the Mobile Voice Chat Input Waveform Bar actually record from the phone's microphone?
No. The Mobile Voice Chat Input Waveform Bar synthesizes its live waveform with procedural animation in the browser instead of asking for microphone permission, so the hold-to-talk pill, the sliding cancel target and the hands-free lock all work without a permission popup. Playback of recorded notes is also procedural Web Audio, which means the component is safe to drop into a demo or a prototype before you wire it to a real recorder.

### What can I change without touching the component itself?
All sample copy lives in one content file: the workspace label defaulting to Verve Audio, the contact name defaulting to Owen Mercer, the incoming message preview, the text composer placeholder and the attachment tile labels for Photo, Location, File and Poll. Swapping those values rebrands the composer and the preview stack. Layout, colors, type and motion are meant to stay as they are.

### How does the slide-to-cancel and slide-up-to-lock gesture work on touch screens?
The Mobile Voice Chat Input Waveform Bar tracks pointer events, so one gesture works with a finger or a mouse. Press and hold the emerald microphone pill to start capture, slide left toward the expanding coral trash target to cancel with an elastic detent, or slide upward to lock hands-free recording. Releasing without sliding sends the note, which then appears in the preview stack as a playable voice bubble.

### Can I use the Mobile Voice Chat Input Waveform Bar in a commercial client project?
The full prompt, the demo source code and the standalone component source are available to VibeFather Pro members, and commercial and client use needs Pro. Free templates on VibeFather are limited to personal, non-commercial use. The template page shows the brief, stack and variables publicly, and the source for the component can be copied from the Code drawer once you have access.

### How do I get the component into my own project?
Run the VibeFather add command for the Mobile Voice Chat Input Waveform Bar to pull the template into your workspace, or open the Controls and Code pill in the bottom right of the demo and copy the standalone React and Tailwind source. The component has no backend and no external APIs, so it builds to static files and can sit inside any React app.

### How do I install or reuse the Mobile Voice Chat Input Waveform Bar UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-voice-chat-input-waveform-bar.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-voice-chat-input-waveform-bar) and replace [BRAND], [RECIPIENT_NAME], [SAMPLE_PROMPT] and [INPUT_PLACEHOLDER] inside Claude Code, Cursor, or Codex.

### Does Mobile Voice Chat Input Waveform Bar work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Voice Chat Input Waveform Bar includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Voice Chat Input Waveform Bar component free or Pro?
You can play with the live Mobile Voice Chat Input Waveform Bar demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Voice Chat Input Waveform Bar on VibeFather](https://vibefather.ai/components/mobile-voice-chat-input-waveform-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
