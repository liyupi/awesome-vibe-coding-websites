# Tactile Polyrhythm Metronome Trainer Lab <sup>PRO</sup>

> Horological Web Audio API polyrhythm trainer with rotating beat rings, rotary aluminum BPM dial, Tap Tempo, and speed ramp.

<a href="https://vibefather.ai/templates/tactile-polyrhythm-metronome-trainer-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/tactile-polyrhythm-metronome-trainer-lab/755b8aea-2dff-4ba5-848e-a2dd4556f7d7/webp.15abf9fba9.webp" width="100%" alt="Tactile Polyrhythm Metronome Trainer Lab — Braun-Style Web Audio Polyrhythm Metronome built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/tactile-polyrhythm-metronome-trainer-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

An ultra-tactile industrial-horology Web Audio API polyrhythm and musical timing trainer dressed in Brushed Silver Aluminum, Matte Graphite, Signal Orange, Electric Cobalt, and Warm Cream Dial. Built for drummers, pianists, composers, and tactile UI enthusiasts, it runs a sample-accurate Web Audio API lookahead scheduler powering dual concentric geometric polyrhythm rings (presets for 3:2, 4:3, 5:4, 7:4, 5:3, 6:5 plus full custom 2–12 vs 2–12 beat ratios), real synthesized woodblock, rimshot, bell, muted marimba, and sine ping timbres (zero external MP3s), an interactive rotary brushed-aluminum BPM encoder dial (40–240 BPM) with Tap Tempo pad, clickable per-beat accent/normal/mute step pads for both Layer A and Layer B, groove swing fader, and an automatic Practice Speed-Ramp Trainer.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Interactive](../../types/interactive.md), [Tool](../../types/tool.md) |
| Style | [Tactile](../../styles/tactile.md), [Minimal](../../styles/minimal.md), [Industrial](../../styles/industrial.md) |
| Effects | Tactile Sound, Interactive Controls, Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/tactile-polyrhythm-metronome-trainer-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/tactile-polyrhythm-metronome-trainer-lab?case=755b8aea-2dff-4ba5-848e-a2dd4556f7d7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/tactile-polyrhythm-metronome-trainer-lab/755b8aea-2dff-4ba5-848e-a2dd4556f7d7/shot_desktop.aac6d4617b.webp" width="100%" alt="Tactile Polyrhythm Metronome Trainer Lab — ChronoPulse M4 — Polyrhythm Timing Desk, built by Gemini 4 Neon in Antigravity"></a><br>
<b>ChronoPulse M4 — Polyrhythm Timing Desk</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/tactile-polyrhythm-metronome-trainer-lab?case=755b8aea-2dff-4ba5-848e-a2dd4556f7d7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Metronome instrument name | ChronoPulse M4 |
| `[BRAND_SLUG]` | Lowercase preset key | chronopulse |
| `[CHASSIS_CODE]` | Engraved chassis serial line | CP-400 PRECISION POLYRHYTHM LAB |
| `[DEFAULT_RATIO]` | Default ratio display label | 3 : 2 Hemiola · 112 BPM |
| `[TIMBRE_NOTE]` | Audio engine status badge | Web Audio Lookahead · Zero-Drift |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/tactile-polyrhythm-metronome-trainer-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A drum teacher: set the brand to your studio name, save a few ratio presets for students and use the speed ramp for weekly tempo goals.
- A rhythm game designer: rename the chassis code to your project title and use the step pads to sketch accent patterns for levels.
- A composer's practice desk: set the default ratio label to a favorite hemiola and keep the woodblock and marimba timbres for score work.
- A hardware-inspired UI portfolio piece: set the brand to your name and point the footer link to your own site instead of the template credit.

## FAQ

### How does the polyrhythm metronome keep two different beat layers in time without drift?
The Tactile Polyrhythm Metronome Trainer Lab schedules every hit with a Web Audio API lookahead clock, queuing notes about 100ms ahead on a short interval while the rings animate on the screen refresh. That separates sound timing from drawing, so Layer A and Layer B stay locked to the audio clock rather than the browser frame rate. The result is a steady polyrhythm even when the page is busy.

### Which polyrhythm ratios can I practice with this trainer?
The Tactile Polyrhythm Metronome Trainer Lab ships with presets for 3:2, 4:3, 5:4, 7:4, 5:3 and 6:5, and you can set any custom ratio from 2 to 12 beats against 2 to 12 beats. Each layer has its own ring and its own row of accent, normal and mute step pads, so you can shape the two rhythms separately before playing them together.

### Can I use the metronome to build up speed for a difficult passage?
Yes. The Practice Speed-Ramp Trainer in the Tactile Polyrhythm Metronome Trainer Lab raises the tempo automatically over a practice session, so you start at a comfortable BPM and let the dial climb while you keep the groove. You set the starting tempo on the rotary aluminum dial between 40 and 240 BPM, and the ramp takes over from there.

### Does the metronome need audio files, or does it synthesize its own sounds?
The Tactile Polyrhythm Metronome Trainer Lab synthesizes all five percussion timbres in code: woodblock, rimshot, brass bell, marimba and soft click. There are no external MP3s to host or load, so the page stays a static build and the sounds start as soon as the AudioContext is running. The timbre note badge on the faceplate names the engine.

### What should I change first to make this metronome my own instrument?
Start with the brand variables: set the brand name, the lowercase preset key used for saved settings, the engraved chassis code and the default ratio label on the faceplate. Then adjust the timbre note badge to describe your audio engine. The prompt keeps all copy in one content file, so these changes stay in one place and the layout, colors and motion remain as designed.

### How do I build a tactile polyrhythm metronome trainer lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add tactile-polyrhythm-metronome-trainer-lab, replace [BRAND], [BRAND_SLUG], [CHASSIS_CODE] and [DEFAULT_RATIO] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Tactile Polyrhythm Metronome Trainer Lab website template demo?
The ChronoPulse M4 — Polyrhythm Timing Desk case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Tactile Polyrhythm Metronome Trainer Lab website template use?
Tactile Polyrhythm Metronome Trainer Lab is a single-page website template tailored for music tool and practice, built with React, Tailwind CSS and Vite and tactile sound, interactive controls and animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Tactile Polyrhythm Metronome Trainer Lab website template free to use?
Tactile Polyrhythm Metronome Trainer Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Tactile Polyrhythm Metronome Trainer Lab website template work on mobile?
Yes. Every Tactile Polyrhythm Metronome Trainer Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Tactile Polyrhythm Metronome Trainer Lab on VibeFather](https://vibefather.ai/templates/tactile-polyrhythm-metronome-trainer-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
