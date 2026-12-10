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

- A museum exhibit: set [BRAND] to the collection name, load a historic callsign into [CALLSIGN], and leave the straight-key and decoder running as a hands-on station.
- An amateur radio club: put the club callsign in [CALLSIGN], set [DEFAULT_WPM] to your practice speed, and use the beacon presets for weekly sending drills.
- A classroom teacher: set [BRAND] to your course, lower [DEFAULT_WPM] for beginners, and use the Morse reference matrix as a clickable alphabet during lessons.
- An audio or interaction design portfolio: keep the brass workbench, set [BRAND] to your studio, and tune [DEFAULT_FREQ] to the sidetone pitch you want visitors to hear first.

## FAQ

### How does the Morse code decoder on the Mechanical Morse Telegraph Lab actually work?
The Mechanical Morse Telegraph Lab decoder reads each keying pulse in real time and adapts its timing to how fast you send, so dots and dashes become ASCII copy without you setting a speed first. The decoded text appears beside the moving cream paper-tape strip, which inks the same pulses as they happen. You can key with the brass straight-key lever on Space or a mouse and touch hold, or switch to the iambic paddle on Z for dots and X for dashes.

### Can I use the Mechanical Morse Telegraph Lab to practice sending a callsign for amateur radio?
The Mechanical Morse Telegraph Lab includes a Text-to-CW Automated Beacon Transmitter with rotary speed and Farnsworth spacing dials and quick maritime and aviation callsign presets. Load your own practice message into the transmitter input, set the words-per-minute dial between 8 and 32, and the beacon keys the sidetone for you. You can also key the same message by hand on the straight-key or iambic paddle and compare your timing with the decoded output.

### What can I change in the Mechanical Morse Telegraph Lab to make it my own telegraph bench?
The Mechanical Morse Telegraph Lab keeps its copy, image paths and links in one content file, so you can swap the brand name engraved on the brass serial nameplate, the default beacon message, the starting sidetone pitch and the starting keying speed without touching layout or motion. The prompt lists those as variables for brand, callsign, default frequency and default words per minute, and asks you to rewrite every headline and label to match your values.

### Can I change the sidetone pitch and mute the sound on the Mechanical Morse Telegraph Lab?
The Mechanical Morse Telegraph Lab has a sidetone pitch dial that runs from 400 to 900 Hz and a Mute toggle in the top bench bar. All CW audio and the soft relay click are synthesized with the Web Audio API, so there are no audio files to load, and the oscillator starts only after your first click or key press. The gain uses a smooth raised-cosine envelope so keying does not produce audio clicks.

### Is the Mechanical Morse Telegraph Lab useful for teaching Morse code in a classroom or workshop?
The Mechanical Morse Telegraph Lab suits educators and amateur radio learners because the interactive International Morse reference matrix keys any character on click, and the paper-tape strip and decoder show the result of each press immediately. Students can start on the straight-key lever, move to the iambic paddle, then use the automated beacon transmitter to hear a correct message at a chosen speed and spacing before sending it themselves.

### How do I build a mechanical morse telegraph lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mechanical-morse-telegraph-lab, replace [BRAND], [CALLSIGN], [DEFAULT_FREQ] and [DEFAULT_WPM] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mechanical Morse Telegraph Lab website template demo?
The BrassKey — Mechanical CW Telegraph & Paper-Tape Lab case was built by Claude Opus 5.5 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mechanical Morse Telegraph Lab website template use?
Mechanical Morse Telegraph Lab is a single-page website template tailored for interactive tool and sound lab, built with Tailwind CSS, React and Vite and tactile sound and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mechanical Morse Telegraph Lab website template free to use?
Mechanical Morse Telegraph Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mechanical Morse Telegraph Lab website template work on mobile?
Yes. Every Mechanical Morse Telegraph Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Mechanical Morse Telegraph Lab on VibeFather](https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
