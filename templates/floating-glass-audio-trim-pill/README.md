# Floating Glass Audio Trim Pill <sup>PRO</sup>

> Refractive optical-glass audio trimmer bar with 64-bar waveform, magnetic crop handles, live chord loop, and fade envelopes.

<a href="https://vibefather.ai/templates/floating-glass-audio-trim-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/floating-glass-audio-trim-pill/abe14a72-f00f-465d-9e2c-d9538d257d21/webp.ad0dd45853.webp" width="100%" alt="Floating Glass Audio Trim Pill — Refractive Glass Audio Waveform Trimmer Pill built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/floating-glass-audio-trim-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Floating Glass Audio Trim Pill is a sculptural optical-glass audio range trimmer centered on a pure deep obsidian studio canvas. Designed without surrounding editor toolbars, marketing hero copy, or page footers, the translucent refractive pill houses an interactive 64-bar audio waveform framed by two pointer-draggable magnetic crop handles. Bars outside the selected span recede into muted slate shadow while bars inside the active trim window illuminate in a crisp emerald-to-cyan gradient, flanked by optional diagonal Fade-In and Fade-Out envelope overlays that visibly sculpt both ends of the clip. Live monospace tabular pills read the exact start, end, and clip duration continuously as either handle glides along the rail or snaps smoothly to 0.2-second detents. Clicking the integrated Play and Pause button sweeps a glowing cyan playhead across the trimmed region in a seamless loop while triggering a soft, gesture-gated Web Audio polyphonic ambient chord synthesizer that genuinely honors the live Fade-In and Fade-Out ramps alongside a quick mute control. Engineered in React, TypeScript, and Tailwind CSS with self-hosted Space Grotesk, Inter, and JetBrains Mono fonts and zero external network dependencies, the component folds audio mute, trimmer Controls, and a clean copyable shadcn and Tailwind React TypeScript snippet into one collapsed bottom-right corner capsule tagged with data-vf-stage-chrome.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md), [Visual Generator](../../types/visual-asset.md) |
| Style | [Glass](../../styles/glass.md), [Dark](../../styles/dark.md), [Tactile](../../styles/tactile.md) |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/floating-glass-audio-trim-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/floating-glass-audio-trim-pill?case=abe14a72-f00f-465d-9e2c-d9538d257d21&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/floating-glass-audio-trim-pill/abe14a72-f00f-465d-9e2c-d9538d257d21/shot_desktop.b643ba8fb3.webp" width="100%" alt="Floating Glass Audio Trim Pill — Ambient field stem trimmer, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Ambient field stem trimmer</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/floating-glass-audio-trim-pill?case=abe14a72-f00f-465d-9e2c-d9538d257d21&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Get the full prompt on the [template page](https://vibefather.ai/templates/floating-glass-audio-trim-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a floating glass audio trim pill website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add floating-glass-audio-trim-pill, replace [BRAND], [CLIP_TITLE], [CLIP_META] and [PLAY_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Floating Glass Audio Trim Pill website template demo?
The Ambient field stem trimmer case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Floating Glass Audio Trim Pill website template use?
Floating Glass Audio Trim Pill is a single-page website template tailored for showcasing work and fun & play, built with React and Tailwind CSS and drag & physics, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Floating Glass Audio Trim Pill website template free to use?
Floating Glass Audio Trim Pill is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Floating Glass Audio Trim Pill website template work on mobile?
Yes. Every Floating Glass Audio Trim Pill build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Floating Glass Audio Trim Pill on VibeFather](https://vibefather.ai/templates/floating-glass-audio-trim-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
