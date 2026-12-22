# Mechanical Morse Telegraph Lab <sup>PRO</sup>

> Tactile brass straight-key and iambic paddle telegraph workbench with Web Audio CW sidetone, live paper-tape recorder, and decoder.

<a href="https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mechanical-morse-telegraph-lab/7be1b90f-cec5-4de9-baf3-b7c2b4f933a9/webp.bbdff19278.webp" width="100%" alt="Mechanical Morse Telegraph Lab — Tactile Brass Morse Telegraph Web Audio Lab built by GPT-6.3 Astra and Claude Opus 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A tactile, museum-grade brass and Bakelite mechanical telegraph instrument workbench built purely in HTML5 Canvas, precision SVG, and the Web Audio API. Press the machined brass straight-key lever (`Space` or mouse/touch hold) or switch to a dual-lever **Iambic Squeeze Paddle (`Z` dot / `X` dash)** to drive a synthesized CW sidetone oscillator (`400–900 Hz` pitch dial, smooth raised-cosine envelope preventing audio clicks, subtle mechanical relay clack, and instant top-bar Mute toggle). Every keying pulse inks an authentic moving **cream paper-tape Morse strip** in real time while a timing-adaptive decoder translates dots and dashes into crisp ASCII copy. Includes a **Text-to-CW Automated Beacon Transmitter** with rotary **WPM (`8–32 WPM`)** and **Farnsworth Spacing** dials, quick maritime/aviation callsign presets, and an interactive International Morse reference matrix that keys any character on click.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | Skeuomorphic, [Warm](../../styles/warm.md), [Retro](../../styles/retro.md) |
| Effects | Tactile Sound, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mechanical-morse-telegraph-lab?case=7be1b90f-cec5-4de9-baf3-b7c2b4f933a9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mechanical-morse-telegraph-lab/7be1b90f-cec5-4de9-baf3-b7c2b4f933a9/shot_desktop.3bb7e9f05f.webp" width="100%" alt="Mechanical Morse Telegraph Lab — MarconiBench — Dual-Paddle Brass Keyer &amp; Signal Strip, built by GPT-6.3 Astra in Codex"></a><br>
<b>MarconiBench — Dual-Paddle Brass Keyer &amp; Signal Strip</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/mechanical-morse-telegraph-lab?case=7be1b90f-cec5-4de9-baf3-b7c2b4f933a9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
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

- An amateur radio club: set BRAND to your club name, CALLSIGN to your club call, and point the beacon presets at your weekly practice message.
- A museum education kiosk: keep the brass key and paper tape, rewrite the copy for visiting school groups, and set DEFAULT_WPM low for first-time keyers.
- An interaction design portfolio piece: rename BRAND to your studio, keep the iambic paddle and decoder, and use the tape strip as the centerpiece demo.
- An audio engineering course: set DEFAULT_FREQ to a teaching pitch, raise DEFAULT_WPM for demonstrations, and use the beacon transmitter to send example strings.

## FAQ

### How do I change the sidetone pitch and keying speed in the Mechanical Morse Telegraph Lab?
The Mechanical Morse Telegraph Lab exposes DEFAULT_FREQ and DEFAULT_WPM as variables. Set DEFAULT_FREQ to your preferred sidetone pitch label, such as 700 Hz, and DEFAULT_WPM to your starting speed, such as 20 WPM. Both values appear in the prompt's variable list, so you can rewrite them in your content file before handing the brief to an AI coding agent. The finished bench still lets visitors adjust pitch on the 400–900 Hz dial and speed on the 8–32 WPM rotary dial.

### What does the paper-tape recorder and Morse decoder actually do on this telegraph workbench?
The Mechanical Morse Telegraph Lab inks every keying pulse onto a moving cream paper-tape strip drawn in HTML5 Canvas, so dots and dashes appear as they are sent. A timing-adaptive decoder reads those pulses and translates them into ASCII copy in real time. The tape keeps scrolling while you key, giving a physical record of the session, and the decoder output sits alongside it so learners can compare what they sent with what was received.

### Can I use the Mechanical Morse Telegraph Lab template for a client project or a paid course?
The Mechanical Morse Telegraph Lab is a Pro template. Commercial and client use needs Pro, and Pro members see the full prompt and get the source code of the demos. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, but this one is not in that group. If you are building a paid radio course or a museum kiosk for a client, plan on Pro access first.

### How do I add a wine club signup to a winery website built with AI?
That question belongs to a different template. The Mechanical Morse Telegraph Lab is a brass straight-key and iambic paddle workbench with Web Audio CW sidetone, a paper-tape recorder and a decoder, built for interaction designers, audio engineers and amateur radio learners. It has no winery sections, no signup form and no mailing list fields. For a winery site, look at the winery templates on VibeFather instead.

### What should I change first after generating the Mechanical Morse Telegraph Lab?
Start with the four variables: set BRAND to your workbench name so it is engraved on the brass serial nameplate, set CALLSIGN to your practice message so the text transmitter opens with it, and adjust DEFAULT_FREQ and DEFAULT_WPM to your preferred pitch and speed. Then check the International Morse reference matrix and the beacon presets still read correctly with your values, and confirm the Mute toggle and volume dial behave on touch screens.

### How do I build a mechanical morse telegraph lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mechanical-morse-telegraph-lab, replace [BRAND], [CALLSIGN], [DEFAULT_FREQ] and [DEFAULT_WPM] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Mechanical Morse Telegraph Lab website template demo?
The MarconiBench — Dual-Paddle Brass Keyer & Signal Strip case was built by GPT-6.3 Astra in Codex; the BrassKey — Mechanical CW Telegraph & Paper-Tape Lab case was built by Claude Opus 5.5 in Claude Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Mechanical Morse Telegraph Lab website template use?
Mechanical Morse Telegraph Lab is a single-page website template tailored for interactive tool and sound lab, built with React, Tailwind CSS and Vite and tactile sound and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mechanical Morse Telegraph Lab website template free to use?
Mechanical Morse Telegraph Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mechanical Morse Telegraph Lab website template work on mobile?
Yes. Every Mechanical Morse Telegraph Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Mechanical Morse Telegraph Lab on VibeFather](https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
