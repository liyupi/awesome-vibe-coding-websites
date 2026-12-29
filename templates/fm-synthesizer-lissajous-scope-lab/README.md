# FM Synthesizer Lissajous Scope Lab <sup>PRO</sup>

> Tactile polyphonic Web Audio 2-operator FM synthesizer with Carrier/Modulator ratio dials, playable keyboard, and live X-Y Lissajous CRT.

<a href="https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/fm-synthesizer-lissajous-scope-lab/18daeb87-aaed-4931-98c2-d8caf23a9e37/webp.a0f4b789e0.webp" width="100%" alt="FM Synthesizer Lissajous Scope Lab — Web Audio FM Synth &amp; Lissajous Scope built by GPT-6.3 Astra and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A deeply tactile Japanese laboratory-instrument 2-Operator FM Synthesizer powered 100% by the native Web Audio API and dual 60fps HTML5 Canvas phosphor oscilloscopes. Styled in Brushed Charcoal Chassis, CRT Phosphor Emerald, Modulator Amber, and Carrier Cyan, it wires a real polyphonic FM synthesis engine (`Modulator Oscillator → Modulator ADSR Depth Gain → Carrier Oscillator.frequency → Carrier ADSR Amp → Stereo Chorus/Delay → Master Compressor`) directly into two live synchronized Canvas displays: a **Time-Domain Waveform Scope** AND a glowing **X-Y Carrier-vs-Modulator Lissajous Phase Oscilloscope** that twists into geometric harmonic knots as you sweep the **Modulator Ratio (`0.5×`–`12×`, Fine Detune, Harmonic Snap)** and **Modulation Index (`0–12`)**. Musicians play via clickable 2-octave piano keys, physical computer QWERTY keys, or a built-in **Arpeggiator Hold**, switch 6 iconic FM presets (*Glass Electric Tine*, *Bronze Tubular Bell*, *Wood Marimba*, *Warm FM Bass*, *Analog Brass Swell*, *Crystalline Pad*), and save custom patches in `localStorage`.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Dark](../../styles/dark.md), [Tactile](../../styles/tactile.md), [Minimal](../../styles/minimal.md) |
| Effects | Tactile Sound, Canvas Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?case=18daeb87-aaed-4931-98c2-d8caf23a9e37&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/fm-synthesizer-lissajous-scope-lab/18daeb87-aaed-4931-98c2-d8caf23a9e37/shot_desktop.b1e0cc9fa4.webp" width="100%" alt="FM Synthesizer Lissajous Scope Lab — RatioLab — Polyphonic FM &amp; Phase Scope Synth, built by GPT-6.3 Astra in Codex"></a><br>
<b>RatioLab — Polyphonic FM &amp; Phase Scope Synth</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?case=18daeb87-aaed-4931-98c2-d8caf23a9e37&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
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

- A university audio DSP course: set BRAND to your lab name and SCOPE_BADGE to the module title, then use the Lissajous scope to demonstrate harmonic ratios in class.
- An independent synth plugin maker: set BRAND_SLUG to your product handle and DEFAULT_PATCH to your flagship patch, so exported JSON filenames match your release naming.
- A music school teaching FM synthesis: set PLAY_HINT to your lesson prompt and keep the six presets as starting points for students to compare ratios by ear and eye.
- A sound-design portfolio piece: set BRAND to your studio name and rewrite the panel copy around your own presets, keeping the brushed charcoal chassis and CRT phosphor palette.

## FAQ

### How do I play the FM Synthesizer Lissajous Scope Lab without a MIDI keyboard?
The FM Synthesizer Lissajous Scope Lab plays from three inputs: clickable two-octave piano keys, your computer's QWERTY keys (A, W, S, E, D, F, T, G, Y, H, U, J, K), and an Arpeggiator Hold button that runs a chord hands-free. The PLAY_HINT variable sets the instruction text under the keyboard, so rewrite it if you change the key layout or default behavior.

### What does the Lissajous oscilloscope actually show when I sweep the modulator ratio?
The X-Y Lissajous scope plots the carrier against the modulator in real time, so harmonic ratios form geometric knots that twist as you move the Modulator Ratio dial from 0.5x to 12x. A second Canvas display shows the time-domain waveform. Together they let you see FM timbre change, not just hear it, which is why the template suits sound-design learners.

### Can I save my own FM patches and come back to them later?
The FM Synthesizer Lissajous Scope Lab saves custom patches in your browser's localStorage, so they persist on the same device and browser. The template ships with six presets, including Glass Electric Tine, Bronze Tubular Bell, Wood Marimba, Warm FM Bass, Analog Brass Swell and Crystalline Pad, and DEFAULT_PATCH controls which one loads first.

### Can I use the FM Synthesizer Lissajous Scope Lab for a client project or a commercial music tool?
Commercial and client use of the FM Synthesizer Lissajous Scope Lab requires VibeFather Pro. The template is a Pro template, so its brief, stack and variables are public while the full prompt and the demo source code come with Pro membership. Free prompts and DESIGN.md files are licensed for personal, non-commercial use only.

### How do I rebrand the FM Synthesizer Lissajous Scope Lab for my own synth or audio project?
Set BRAND to your synth name, BRAND_SLUG to the lowercase handle used in exported patch filenames, DEFAULT_PATCH to your opening preset label, SCOPE_BADGE to your telemetry pill text, and PLAY_HINT to your keyboard instruction. Then rewrite the surrounding headlines and labels to match, keeping the layout, colors, type and motion as described.

### How do I build a FM synthesizer lissajous scope lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add fm-synthesizer-lissajous-scope-lab, replace [BRAND], [BRAND_SLUG], [DEFAULT_PATCH] and [SCOPE_BADGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the FM Synthesizer Lissajous Scope Lab website template demo?
The RatioLab — Polyphonic FM & Phase Scope Synth case was built by GPT-6.3 Astra in Codex; the LissaFM — 2-Op FM Synth & Oscilloscope Bench case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the FM Synthesizer Lissajous Scope Lab website template use?
FM Synthesizer Lissajous Scope Lab is a single-page website template tailored for music tool and interactive demo, built with React, Tailwind CSS and Vite and tactile sound, canvas animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the FM Synthesizer Lissajous Scope Lab website template free to use?
FM Synthesizer Lissajous Scope Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the FM Synthesizer Lissajous Scope Lab website template work on mobile?
Yes. Every FM Synthesizer Lissajous Scope Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [FM Synthesizer Lissajous Scope Lab on VibeFather](https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
