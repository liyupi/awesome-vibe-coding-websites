# Floating Glass Audio Trim Pill <sup>PRO</sup>

> Refractive optical-glass audio trimmer bar with 64-bar waveform, magnetic crop handles, live chord loop, and fade envelopes.

<a href="https://vibefather.ai/components/floating-glass-audio-trim-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/floating-glass-audio-trim-pill/abe14a72-f00f-465d-9e2c-d9538d257d21/webp.ad0dd45853.webp" width="100%" alt="Floating Glass Audio Trim Pill — Refractive Glass Audio Waveform Trimmer Pill built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/floating-glass-audio-trim-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Floating Glass Audio Trim Pill is a sculptural optical-glass audio range trimmer centered on a pure deep obsidian studio canvas. Designed without surrounding editor toolbars, marketing hero copy, or page footers, the translucent refractive pill houses an interactive 64-bar audio waveform framed by two pointer-draggable magnetic crop handles. Bars outside the selected span recede into muted slate shadow while bars inside the active trim window illuminate in a crisp emerald-to-cyan gradient, flanked by optional diagonal Fade-In and Fade-Out envelope overlays that visibly sculpt both ends of the clip. Live monospace tabular pills read the exact start, end, and clip duration continuously as either handle glides along the rail or snaps smoothly to 0.2-second detents. Clicking the integrated Play and Pause button sweeps a glowing cyan playhead across the trimmed region in a seamless loop while triggering a soft, gesture-gated Web Audio polyphonic ambient chord synthesizer that genuinely honors the live Fade-In and Fade-Out ramps alongside a quick mute control. Engineered in React, TypeScript, and Tailwind CSS with self-hosted Space Grotesk, Inter, and JetBrains Mono fonts and zero external network dependencies, the component folds audio mute, trimmer Controls, and a clean copyable shadcn and Tailwind React TypeScript snippet into one collapsed bottom-right corner capsule tagged with data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Glass, Dark, Tactile |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/floating-glass-audio-trim-pill.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/floating-glass-audio-trim-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/floating-glass-audio-trim-pill?case=abe14a72-f00f-465d-9e2c-d9538d257d21&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/floating-glass-audio-trim-pill/abe14a72-f00f-465d-9e2c-d9538d257d21/shot_desktop.b643ba8fb3.webp" width="100%" alt="Floating Glass Audio Trim Pill — Ambient field stem trimmer, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Ambient field stem trimmer</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/floating-glass-audio-trim-pill?case=abe14a72-f00f-465d-9e2c-d9538d257d21&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Audio Studio Name | Solis Foundry |
| `[CLIP_TITLE]` | Audio Clip Title | Glass Horizon Stem |
| `[CLIP_META]` | Audio Format Badge | WAV · 24-BIT · 08.0s |
| `[PLAY_LABEL]` | Play Preview Aria/Button Label | Play Trim |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/floating-glass-audio-trim-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A podcast editing studio: set BRAND to your production company, CLIP_TITLE to the episode stem, and point CLIP_META at your recording format.
- An AI voice tool landing page: keep the glass pill as the centerpiece and set CLIP_TITLE to a sample narration so visitors can trim and audition it.
- A music producer's portfolio: rename BRAND to your artist name and swap the three waveform presets for your own track stems.
- A video editor's showreel: label the clip with your reel name and use the fade toggles to demonstrate audio ducking on a voiceover.

## FAQ

### What can I change in the Floating Glass Audio Trim Pill without touching the layout?
The Floating Glass Audio Trim Pill template exposes four text variables: BRAND (default "Solis Foundry"), CLIP_TITLE (default "Glass Horizon Stem"), CLIP_META (default "WAV · 24-BIT · 08.0s") and PLAY_LABEL (default "Play Trim"). The 64-bar waveform, the 8.0-second clip length, the default 01.2s–06.0s trim window and the Fade-In and Fade-Out ramps stay as described, so swapping the studio name and clip label keeps the glass pill intact.

### How does the trimmer's waveform and fade envelope actually work?
The Floating Glass Audio Trim Pill renders 64 vertical bars on a fine horizontal axis. Bars outside your selection sit in muted slate, while the active span glows emerald to cyan between two pointer-draggable magnetic crop handles that snap to 0.2-second detents. Start, end and duration read out in monospace pills. Fade-In and Fade-Out toggles draw diagonal envelope curves over the first and last 0.7 seconds of the trimmed region and audibly ramp the ambient chord.

### Is there a real sound in the demo or is it just a visual animation?
The Floating Glass Audio Trim Pill plays a real sound. Pressing Play sweeps a glowing cyan playhead across the trimmed region in a loop and triggers a gesture-gated Web Audio polyphonic ambient chord pad built from sine and triangle oscillators through a warm lowpass filter. The gain follows the playhead, so the Fade-In and Fade-Out ramps are audible, and a mute toggle sits in the corner capsule. No external audio files are loaded.

### Can I run the Floating Glass Audio Trim Pill with Claude Code, Cursor or Codex?
Yes. The Floating Glass Audio Trim Pill prompt is plain text you paste into any AI coding agent, including Claude Code, Codex, Cursor, GitHub Copilot, Windsurf and Gemini CLI. The live demo on this page was built with Claude Opus 5.6 inside Claude Code. You can also install it with the command npx vibefather add floating-glass-audio-trim-pill, which pulls the template into your project.

### Can I use the Floating Glass Audio Trim Pill in a client project or commercial product?
The Floating Glass Audio Trim Pill is a Pro template. Pro members see the full prompt, the stack and the variables, and the demo source code comes with Pro. Commercial and client use requires Pro; free templates on VibeFather are limited to personal, non-commercial use. The page shows the brief and variables publicly so you can judge fit before subscribing.

### How do I install or reuse the Floating Glass Audio Trim Pill UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/floating-glass-audio-trim-pill.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add floating-glass-audio-trim-pill) and replace [BRAND], [CLIP_TITLE], [CLIP_META] and [PLAY_LABEL] inside Claude Code, Cursor, or Codex.

### Does Floating Glass Audio Trim Pill work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Floating Glass Audio Trim Pill includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Floating Glass Audio Trim Pill component free or Pro?
You can play with the live Floating Glass Audio Trim Pill demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Floating Glass Audio Trim Pill on VibeFather](https://vibefather.ai/components/floating-glass-audio-trim-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
