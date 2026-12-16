# Euclidean Polymeter Groove Sequencer <sup>PRO</sup>

> Tactile 6-track Euclidean polymeter drum & acid bass synth with Web Audio engine, concentric SVG polygons, and MIDI export.

<a href="https://vibefather.ai/templates/euclidean-polymeter-groove-sequencer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/euclidean-polymeter-groove-sequencer/bb26a4f5-3e2c-468f-a140-ede0ac02494f/webp.f4b363734e.webp" width="100%" alt="Euclidean Polymeter Groove Sequencer — Tactile Web Audio Euclidean Drum Sequencer built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/euclidean-polymeter-groove-sequencer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A tactile, zero-latency Scandinavian hardware-inspired Euclidean polymeter groovebox running 100% locally in the browser on Web Audio API. Machined in Anodized Brushed Aluminum, Matte Graphite Faceplate, Braun Signal Orange, and Cyan Oscilloscope Phosphor, it combines a 6-ring Concentric SVG Euclidean Polygon Sequencer (independent Steps N, Hits K, Rotation R, Probability %, Mute/Solo per track) with a 6-voice analog-modeled Web Audio drum & acid-bass engine, real-time HTML5 Canvas stereo oscilloscope, master tape delay & drive saturation, 6 curated rhythmic presets, and one-click offline Standard MIDI (.mid) + JSON pattern export.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tool](../../types/tool.md) |
| Style | [Tactile](../../styles/tactile.md), [Industrial](../../styles/industrial.md), [Minimal](../../styles/minimal.md) |
| Effects | Tactile Sound, Interactive Diagram |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/euclidean-polymeter-groove-sequencer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/euclidean-polymeter-groove-sequencer?case=bb26a4f5-3e2c-468f-a140-ede0ac02494f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/euclidean-polymeter-groove-sequencer/bb26a4f5-3e2c-468f-a140-ede0ac02494f/shot_desktop.e80425e897.webp" width="100%" alt="Euclidean Polymeter Groove Sequencer — Polygroove EP-6 — Euclidean Rhythm Machine, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Polygroove EP-6 — Euclidean Rhythm Machine</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/euclidean-polymeter-groove-sequencer?case=bb26a4f5-3e2c-468f-a140-ede0ac02494f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Hardware groovebox name | Polygroove EP-6 |
| `[MODEL_CODE]` | Chassis faceplate model badge | EUCLIDEAN POLYMETER ENGINE |
| `[DEFAULT_BPM]` | Initial studio tempo BPM | 122 |
| `[STUDIO_TAG]` | Chassis silk-screen spec line | 6-VOICE WEB AUDIO · OFFLINE MIDI |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/euclidean-polymeter-groove-sequencer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A modular synth brand: set BRAND to your product line, MODEL_CODE to the module name, and swap the six presets for rhythms that showcase your hardware.
- A music production school: keep the sequencer, rewrite the faceplate copy for a lesson, and use the JSON export so students can save and share patterns.
- A live electronic act: set DEFAULT_BPM to your set tempo and tune the six voices to match the drums and bass in your performance.
- A creative coding workshop: use the concentric polygon view as a teaching aid for Bjorklund's algorithm, then have students export MIDI into a DAW.

## FAQ

### How does the Euclidean rhythm sequencer actually generate drum patterns?
The Euclidean Polymeter Groove Sequencer template uses Bjorklund's algorithm, E(k, n), to spread K hits as evenly as possible across N steps on each of its 6 tracks. Every track has its own Steps, Hits, Rotation and Probability controls, so the six rings drift in and out of phase as polymeters. You set the numbers and the concentric polygons redraw the pattern live.

### Can I export the patterns I make to a DAW as MIDI?
Yes. The Euclidean Polymeter Groove Sequencer template includes a one-click offline Standard MIDI File encoder written in TypeScript, so you can download a real binary .mid file that opens in any DAW. It also exports the pattern as JSON. The MIDI export works entirely in the browser with no server or external API involved.

### How do I change the brand name, model badge and starting tempo?
The Euclidean Polymeter Groove Sequencer template is driven by four variables: BRAND for the groovebox name, MODEL_CODE for the engraved faceplate subtitle, STUDIO_TAG for the chassis spec line, and DEFAULT_BPM for the starting tempo between 70 and 175. Set them in the prompt before you build, or edit the content file afterwards and rewrite the copy to match.

### Does the groovebox need any audio files or a backend to make sound?
No. The Euclidean Polymeter Groove Sequencer template synthesizes all six analog-modeled drum and acid bass voices directly with the Web Audio API, so there are no WAV or MP3 files to host. A sample-accurate lookahead scheduler runs 25ms ticks with 100ms scheduleAheadTime. Everything runs locally in the browser, and the build outputs static files with no server code.

### Can I use this template for a client project or a commercial release?
The Euclidean Polymeter Groove Sequencer is a Pro template. Commercial and client use needs Pro, and Pro membership also gives you the full prompt and the source code of the demos. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only under CC BY-NC 4.0.

### How do I build an euclidean polymeter groove sequencer website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add euclidean-polymeter-groove-sequencer, replace [BRAND], [MODEL_CODE], [DEFAULT_BPM] and [STUDIO_TAG] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Euclidean Polymeter Groove Sequencer website template demo?
The Polygroove EP-6 — Euclidean Rhythm Machine case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Euclidean Polymeter Groove Sequencer website template use?
Euclidean Polymeter Groove Sequencer is a single-page website template tailored for interactive demo and creative tool, built with Canvas, React, Tailwind CSS and Vite and tactile sound and interactive diagram. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Euclidean Polymeter Groove Sequencer website template free to use?
Euclidean Polymeter Groove Sequencer is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Euclidean Polymeter Groove Sequencer website template work on mobile?
Yes. Every Euclidean Polymeter Groove Sequencer build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Euclidean Polymeter Groove Sequencer on VibeFather](https://vibefather.ai/templates/euclidean-polymeter-groove-sequencer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
