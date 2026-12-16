# FM Synthesizer Lissajous Scope Lab <sup>PRO</sup>

> Tactile polyphonic Web Audio 2-operator FM synthesizer with Carrier/Modulator ratio dials, playable keyboard, and live X-Y Lissajous CRT.

<a href="https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/fm-synthesizer-lissajous-scope-lab/054c9d0c-1633-46be-b050-5c7714568f6c/webp.b33424a107.webp" width="100%" alt="FM Synthesizer Lissajous Scope Lab — Web Audio FM Synth &amp; Lissajous Scope built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A deeply tactile Japanese laboratory-instrument 2-Operator FM Synthesizer powered 100% by the native Web Audio API and dual 60fps HTML5 Canvas phosphor oscilloscopes. Styled in Brushed Charcoal Chassis, CRT Phosphor Emerald, Modulator Amber, and Carrier Cyan, it wires a real polyphonic FM synthesis engine (`Modulator Oscillator → Modulator ADSR Depth Gain → Carrier Oscillator.frequency → Carrier ADSR Amp → Stereo Chorus/Delay → Master Compressor`) directly into two live synchronized Canvas displays: a **Time-Domain Waveform Scope** AND a glowing **X-Y Carrier-vs-Modulator Lissajous Phase Oscilloscope** that twists into geometric harmonic knots as you sweep the **Modulator Ratio (`0.5×`–`12×`, Fine Detune, Harmonic Snap)** and **Modulation Index (`0–12`)**. Musicians play via clickable 2-octave piano keys, physical computer QWERTY keys, or a built-in **Arpeggiator Hold**, switch 6 iconic FM presets (*Glass Electric Tine*, *Bronze Tubular Bell*, *Wood Marimba*, *Warm FM Bass*, *Analog Brass Swell*, *Crystalline Pad*), and save custom patches in `localStorage`.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Dark](../../styles/dark.md), [Tactile](../../styles/tactile.md), [Minimal](../../styles/minimal.md) |
| Effects | Tactile Sound, Canvas Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?case=054c9d0c-1633-46be-b050-5c7714568f6c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/fm-synthesizer-lissajous-scope-lab/054c9d0c-1633-46be-b050-5c7714568f6c/shot_desktop.ea8b9bb96d.webp" width="100%" alt="FM Synthesizer Lissajous Scope Lab — LissaFM — 2-Op FM Synth &amp; Oscilloscope Bench, built by Gemini 4 Neon in Antigravity"></a><br>
<b>LissaFM — 2-Op FM Synth &amp; Oscilloscope Bench</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?case=054c9d0c-1633-46be-b050-5c7714568f6c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | FM synthesizer workbench brand | LissaFM |
| `[BRAND_SLUG]` | Lowercase domain handle | lissafm |
| `[DEFAULT_PATCH]` | Initial loaded FM patch label | 01 · Glass Electric Tine (C:M 1:7) |
| `[SCOPE_BADGE]` | Oscilloscope telemetry badge | 2-Op Poly FM · Live Waveform & Lissajous CRT |
| `[PLAY_HINT]` | Keyboard play instruction text | Click Keys, Press A–K, or Enable Arp Hold |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A synth plugin maker: set BRAND to your instrument name, DEFAULT_PATCH to your flagship sound and SCOPE_BADGE to your product spec line, then link the demo from your store page.
- A sound-design teacher: rewrite PLAY_HINT as a lesson prompt and keep the six presets as listening examples so students hear how ratio changes reshape the Lissajous figure.
- An electronic music artist: set BRAND to your project name and DEFAULT_PATCH to a signature patch, then save your own presets in localStorage as a shareable performance bench.
- A Web Audio developer portfolio: set BRAND_SLUG to your handle for exported patch files and use the waveform and Lissajous scopes as the centrepiece of a DSP case study.

## FAQ

### How does the FM Synthesizer Lissajous Scope Lab make FM synthesis visible?
The FM Synthesizer Lissajous Scope Lab plots two live Canvas displays from the same Web Audio signal: a time-domain waveform scope and an X-Y Lissajous oscilloscope comparing the carrier against the modulator. Sweep the Modulator Ratio between 0.5x and 12x or raise the Modulation Index from 0 to 12 and the Lissajous knot twists into new harmonic geometry while the sound changes with it.

### Can I play the FM Synthesizer Lissajous Scope Lab without a MIDI keyboard?
Yes. The FM Synthesizer Lissajous Scope Lab is played with clickable two-octave piano keys from C3 to C5, with physical computer keys mapped across A, W, S, E, D, F, T, G, Y, H, U, J and K, or hands-free with the Arpeggiator Hold button. No MIDI hardware, backend or external API is needed; the synthesis engine runs entirely in the browser through the native Web Audio API.

### What presets and patches come with the FM Synthesizer Lissajous Scope Lab?
The FM Synthesizer Lissajous Scope Lab loads with the Glass Electric Tine patch and includes six FM presets: Glass Electric Tine, Bronze Tubular Bell, Wood Marimba, Warm FM Bass, Analog Brass Swell and Crystalline Pad. You can shape the carrier and modulator ADSR envelopes, ratio, fine detune, harmonic snap and modulation index, then save custom patches in the browser's localStorage for later sessions.

### How do I rebrand the FM Synthesizer Lissajous Scope Lab for my own synth project?
Set BRAND to your synth name, BRAND_SLUG to your lowercase handle for exported patch filenames, DEFAULT_PATCH to the patch the lab opens with, SCOPE_BADGE to your top-panel telemetry line and PLAY_HINT to the keyboard instruction strip. The prompt keeps all copy in one content file, so you can rewrite the headlines and labels for your brand without touching the FM engine or the scope drawing.

### Can I use the FM Synthesizer Lissajous Scope Lab for a commercial music tool or client project?
The FM Synthesizer Lissajous Scope Lab is a Pro template. Its brief, stack and variables are public, but the full prompt and the demo source code come with Pro membership, which is what commercial and client use requires. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only, so check your plan before shipping a paid synth.

### How do I build a FM synthesizer lissajous scope lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add fm-synthesizer-lissajous-scope-lab, replace [BRAND], [BRAND_SLUG], [DEFAULT_PATCH] and [SCOPE_BADGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the FM Synthesizer Lissajous Scope Lab website template demo?
The LissaFM — 2-Op FM Synth & Oscilloscope Bench case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the FM Synthesizer Lissajous Scope Lab website template use?
FM Synthesizer Lissajous Scope Lab is a single-page website template tailored for music tool and interactive demo, built with React, Tailwind CSS and Vite and tactile sound, canvas animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the FM Synthesizer Lissajous Scope Lab website template free to use?
FM Synthesizer Lissajous Scope Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the FM Synthesizer Lissajous Scope Lab website template work on mobile?
Yes. Every FM Synthesizer Lissajous Scope Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [FM Synthesizer Lissajous Scope Lab on VibeFather](https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
