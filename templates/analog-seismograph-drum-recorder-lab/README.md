# Analog Seismograph Drum Recorder Lab <sup>PRO</sup>

> Tactile brass drum seismograph studio with live ink stylus physics, Web Audio, and PNG strip export.

<a href="https://vibefather.ai/templates/analog-seismograph-drum-recorder-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/analog-seismograph-drum-recorder-lab/f4922db7-a5ac-4327-822f-bf957dae2709/webp.620e8d3d55.webp" width="100%" alt="Analog Seismograph Drum Recorder Lab — Tactile Brass Drum Seismograph Recorder Lab built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/analog-seismograph-drum-recorder-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Analog Seismograph Drum Recorder Lab is an interactive scientific instrument workbench inspired by mid-century mechanical geophysical observatories. Designed for creative technologists, tactile UI designers, physics educators, and hardware-minded developers, it recreates a rotating archival-paper drum recorder mounted inside a cast-iron and brushed-brass benchtop console. At the center sits a real-time Canvas2D drum cylinder wrapped in warm millimeter-ruled chart paper, where an articulated brass pendulum arm and crimson capillary ink nib trace continuous background microseisms alongside user-triggered earthquakes. Clicking directly on the drum paper, pressing the bakelite impulse plunger, or choosing geological fault presets injects physically modeled P-wave compression, S-wave shear, and rolling surface-wave coda oscillations driven by a damped harmonic oscillator. Five machined knurled-brass rotary dials respond to pointer drag, scroll wheel, and keyboard arrows with crisp mechanical detents to control amplifier gain, eddy-current damping, drum rotation speed, magnitude, and focal depth. A dedicated crustal cross-section pad lets users relocate the epicenter and inspect expanding wavefront arcs and arrival-time lag, while a live Modified Mercalli Intensity ledger highlights the matching severity tier and maintains a replayable tremor log. Optional procedural Web Audio synthesis generates clockwork escapement ticks, velocity-sensitive stylus paper scratch, switch clicks, and sub-bass seismic rumble with an always-visible mute toggle and zero audio files. An offline Canvas2D exporter downloads high-DPI archival seismogram PNG strips stamped with station calibration details.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Retro](../../styles/retro.md), [Editorial](../../styles/editorial.md) |
| Effects | Micro-interactions, Tactile Sound, Drag & Physics |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/analog-seismograph-drum-recorder-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/analog-seismograph-drum-recorder-lab?case=f4922db7-a5ac-4327-822f-bf957dae2709&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/analog-seismograph-drum-recorder-lab/f4922db7-a5ac-4327-822f-bf957dae2709/shot_desktop.00bc072b68.webp" width="100%" alt="Analog Seismograph Drum Recorder Lab — Brass drum seismograph lab, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Brass drum seismograph lab</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/analog-seismograph-drum-recorder-lab?case=f4922db7-a5ac-4327-822f-bf957dae2709&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Instrument maker or observatory name | Alder & Vance Geophysical |
| `[MODEL_NO]` | Instrument model designation | Model MK-IV Drum Recorder |
| `[STATION_CODE]` | Seismic vault callsign and location | AV-04 · CALDERA RIDGE |
| `[DEFAULT_FAULT]` | Default preloaded seismic fault scenario | Shallow Strike-Slip (M 4.8) |
| `[CALIBRATION_NOTE]` | Instrument calibration inscription | Pendulum Period 1.0s · Paper 60 mm/min |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/analog-seismograph-drum-recorder-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A university geophysics course: set the brand and station code to your teaching lab, then preload a fault preset that matches the week's lecture on wave arrival times.
- A science museum kiosk: engrave the nameplate with the exhibit name and rename the calibration note to your display's drum speed so visitors read the right numbers.
- A creative technologist's portfolio piece: swap the brand for your studio name, pick a fault preset that suits your demo, and export PNG strips as shareable case-study images.
- A hardware maker's product page: set the model designation to your instrument and rewrite the calibration inscription to match your own recorder's pendulum period and paper feed.

## FAQ

### What can I actually change in the Analog Seismograph Drum Recorder Lab, since it has no variables?
The Analog Seismograph Drum Recorder Lab prompt carries six editable values: brand name, model designation, station code, default fault preset, calibration note and credit line. Changing them rewrites the brass nameplate, the drum paper margin, the telemetry bezel and the footer of the exported PNG strip. The dials, wave physics and Mercalli ledger stay as described, so you only rewrite the copy that names your instrument.

### Can I use the Analog Seismograph Drum Recorder Lab for a client project or a museum exhibit?
Commercial and client use of the Analog Seismograph Drum Recorder Lab needs a VibeFather Pro membership, which also unlocks the full prompt and the demo source code. The brief, stack and variable list are public, so you can read the spec first. Free prompts and every DESIGN.md are licensed for personal, non-commercial use only, so a paid exhibit or agency build falls under Pro.

### How do the dials, the plunger and the crustal cross-section pad work in the Analog Seismograph Drum Recorder Lab?
Five knurled brass dials control amplifier gain, eddy-current damping, drum rotation speed, magnitude and focal depth, and each responds to pointer drag, scroll wheel and keyboard arrows with mechanical detents. Clicking the drum paper or pressing the bakelite impulse plunger injects a tremor, while the crustal cross-section pad moves the epicenter so you can watch wavefront arcs and arrival lag. The Mercalli ledger highlights the matching severity tier.

### Does the Analog Seismograph Drum Recorder Lab make sound, and can I turn it off?
The Analog Seismograph Drum Recorder Lab synthesizes its own audio with Web Audio, producing clockwork escapement ticks, velocity-sensitive stylus scratch, switch clicks and sub-bass seismic rumble with no audio files to host. Sound only starts after your first click or tap, opens at a soft gain, and a brass mute switch stays visible on the top faceplate at all times.

### Can I export the seismogram as an image from the Analog Seismograph Drum Recorder Lab?
The Analog Seismograph Drum Recorder Lab includes an offline exporter that downloads a high-DPI PNG strip of the drum trace, stamped with your station calibration details and the calibration note from the brass plinth. The export runs entirely in the browser with no server or external API, so it works from a static build, and it stays available even when reduced motion is enabled.

### How do I build an analog seismograph drum recorder lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add analog-seismograph-drum-recorder-lab, replace [BRAND], [MODEL_NO], [STATION_CODE] and [DEFAULT_FAULT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Analog Seismograph Drum Recorder Lab website template demo?
The Brass drum seismograph lab case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Analog Seismograph Drum Recorder Lab website template use?
Analog Seismograph Drum Recorder Lab is a single-page website template tailored for teaching & explaining and fun & play, built with React and Tailwind CSS and micro-interactions, tactile sound and drag & physics. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Analog Seismograph Drum Recorder Lab website template free to use?
Analog Seismograph Drum Recorder Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Analog Seismograph Drum Recorder Lab website template work on mobile?
Yes. Every Analog Seismograph Drum Recorder Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Analog Seismograph Drum Recorder Lab on VibeFather](https://vibefather.ai/templates/analog-seismograph-drum-recorder-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
