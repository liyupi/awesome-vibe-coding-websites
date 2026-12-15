# Mechanical Morse Telegraph Lab <sup>PRO</sup>

> Tactile brass straight-key and iambic paddle telegraph workbench with Web Audio CW sidetone, live paper-tape recorder, and decoder.

<a href="https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mechanical-morse-telegraph-lab/2f897b09-3945-454c-b066-c4d1400ae949/webp.6028d3b88c.webp" width="100%" alt="Mechanical Morse Telegraph Lab — Tactile Brass Morse Telegraph Web Audio Lab built by Claude Opus 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A tactile, museum-grade brass and Bakelite mechanical telegraph instrument workbench built purely in HTML5 Canvas, precision SVG, and the Web Audio API. Press the machined brass straight-key lever (`Space` or mouse/touch hold) or switch to a dual-lever **Iambic Squeeze Paddle (`Z` dot / `X` dash)** to drive a synthesized CW sidetone oscillator (`400–900 Hz` pitch dial, smooth raised-cosine envelope preventing audio clicks, subtle mechanical relay clack, and instant top-bar Mute toggle). Every keying pulse inks an authentic moving **cream paper-tape Morse strip** in real time while a timing-adaptive decoder translates dots and dashes into crisp ASCII copy. Includes a **Text-to-CW Automated Beacon Transmitter** with rotary **WPM (`8–32 WPM`)** and **Farnsworth Spacing** dials, quick maritime/aviation callsign presets, and an interactive International Morse reference matrix that keys any character on click.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Retro](../../styles/retro.md), [Warm](../../styles/warm.md), Skeuomorphic |
| Effects | Tactile Sound, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mechanical-morse-telegraph-lab?case=2f897b09-3945-454c-b066-c4d1400ae949&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mechanical-morse-telegraph-lab/2f897b09-3945-454c-b066-c4d1400ae949/shot_desktop.1b4d7e5a0b.webp" width="100%" alt="Mechanical Morse Telegraph Lab — BrassKey — Mechanical CW Telegraph &amp; Paper-Tape Lab, built by Claude Opus 5.5 in Claude Code"></a><br>
<b>BrassKey — Mechanical CW Telegraph &amp; Paper-Tape Lab</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Claude Code · <a href="https://vibefather.ai/templates/mechanical-morse-telegraph-lab?case=2f897b09-3945-454c-b066-c4d1400ae949&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Telegraph workbench name | BrassKey |
| `[CALLSIGN]` | Default beacon practice message | CQ DE BK4V AR K |
| `[DEFAULT_FREQ]` | Default sidetone pitch label | 650 Hz |
| `[DEFAULT_WPM]` | Default keying speed label | 16 WPM |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An amateur radio club: set [BRAND] to your club name, [CALLSIGN] to your club call, and adjust [DEFAULT_WPM] to the speed you teach beginners at.
- A science museum kiosk: keep the brass key and paper-tape strip, set [CALLSIGN] to a short visitor message, and lower [DEFAULT_FREQ] for quieter rooms.
- A Morse code tutor: set [BRAND] to your course name, use the beacon transmitter for practice drills, and set [DEFAULT_WPM] to the student's starting speed.
- An audio synthesis portfolio piece: set [BRAND] to your studio, tune [DEFAULT_FREQ] to your preferred tone, and show the CW sidetone and relay clack as your work.

## FAQ

### How do I change the brand name, callsign and default speed in the Mechanical Morse Telegraph Lab?
The Mechanical Morse Telegraph Lab template exposes four variables: BRAND engraves the brass serial nameplate, CALLSIGN loads the beacon transmitter input, DEFAULT_FREQ sets the sidetone pitch label and DEFAULT_WPM sets the starting keying speed. Edit them in the content file, then rewrite every headline and label that references the defaults so the copy matches your own call sign and settings.

### What can I actually do in the Mechanical Morse Telegraph Lab besides press the key?
The Mechanical Morse Telegraph Lab template is a working telegraph bench. Hold the machined brass straight-key lever with Space or mouse and touch, or switch to the dual-lever iambic paddle for Z dots and X dashes. A Web Audio CW sidetone runs from 400 to 900 Hz, the cream paper-tape strip inks every pulse, a timing-adaptive decoder prints ASCII, and the beacon transmitter sends typed text at 8 to 32 WPM with Farnsworth spacing.

### Is the Morse code sound in the Mechanical Morse Telegraph Lab a real audio file?
No audio files ship with the Mechanical Morse Telegraph Lab template. Every CW sidetone and relay clack is synthesized in the browser with the Web Audio API, starting only after the first user gesture. The oscillator gain uses short attack and release ramps so keying does not click, and a persistent Mute toggle plus volume dial sit in the top bench bar.

### Can I use the Mechanical Morse Telegraph Lab template for a museum exhibit or a teaching demo?
The Mechanical Morse Telegraph Lab template suits educators, interaction designers and hardware enthusiasts who want a hands-on Morse and CW demonstration. Its International Morse reference matrix keys any character on click, which makes it usable as a teaching aid. Free template prompts and DESIGN.md files are for personal, non-commercial use; running it for a museum, school or client needs Pro, which also includes the demo source code.

### How do I install the Mechanical Morse Telegraph Lab template in my project?
Run npx vibefather add mechanical-morse-telegraph-lab to pull the Mechanical Morse Telegraph Lab template into your project. The build is Vite with React and Tailwind CSS and produces static files in dist, so it deploys to any static host with no backend and no external APIs. Pro members get the full prompt and the demo source code; the brief, stack and variables are public.

### How do I build a mechanical morse telegraph lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mechanical-morse-telegraph-lab, replace [BRAND], [CALLSIGN], [DEFAULT_FREQ] and [DEFAULT_WPM] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mechanical Morse Telegraph Lab website template demo?
The BrassKey — Mechanical CW Telegraph & Paper-Tape Lab case was built by Claude Opus 5.5 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mechanical Morse Telegraph Lab website template use?
Mechanical Morse Telegraph Lab is a single-page website template tailored for interactive tool and sound lab, built with React, Tailwind CSS and Vite and tactile sound and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mechanical Morse Telegraph Lab website template free to use?
Mechanical Morse Telegraph Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mechanical Morse Telegraph Lab website template work on mobile?
Yes. Every Mechanical Morse Telegraph Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Mechanical Morse Telegraph Lab on VibeFather](https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
