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

- A synth teacher: set BRAND to your studio, DEFAULT_PATCH to the lesson patch, and use Arpeggiator Hold so students hear ratio changes while watching the Lissajous scope.
- A sound-design course: keep the six FM presets as exercises and rewrite PLAY_HINT to walk learners through sweeping Modulation Index on the carrier scope.
- A hardware-inspired instrument brand: set BRAND and BRAND_SLUG to your product name, and rewrite SCOPE_BADGE to describe your own two-operator architecture.
- A Web Audio developer portfolio: keep the dual scopes and ratio dials, set BRAND to your handle, and use the localStorage patch saving as a working demo of browser audio.

## FAQ

### How do I play the FM synthesizer without a MIDI keyboard?
The FM Synthesizer Lissajous Scope Lab plays from three inputs: click or tap the two-octave piano keys from C3 to C5, press the QWERTY keys A, W, S, E, D, F, T, G, Y, H, U, J and K, or switch on Arpeggiator Hold so a pattern runs hands-free while you turn the Carrier and Modulator dials. The PLAY_HINT text under the keys tells visitors which of the three to use.

### What does the Lissajous oscilloscope actually show when I change the ratio?
The Lissajous scope plots the carrier against the modulator in X and Y, so the shape reflects the harmonic relationship between the two operators. Sweeping the Modulator Ratio from 0.5x to 12x twists the figure into different geometric knots, and the Modulation Index from 0 to 12 thickens it. A second time-domain scope shows the same voice as a waveform.

### Can I save my own FM patches in the browser?
The FM Synthesizer Lissajous Scope Lab saves custom patches in localStorage, so a sound you dial in stays available in the same browser after a reload. The BRAND_SLUG variable sets the lowercase handle used in the exported patch JSON filename. The six built-in presets, from Glass Electric Tine to Crystalline Pad, stay as starting points you can overwrite with your own settings.

### How do I turn this synthesizer template into a branded instrument for my studio?
Change BRAND to your studio or instrument name, BRAND_SLUG to the matching lowercase handle, DEFAULT_PATCH to the patch that loads first, SCOPE_BADGE to the spec line across the top panel and PLAY_HINT to your own keyboard instruction. The brief asks you to keep all copy in one content file, so a rebrand is a content edit rather than a rebuild of the panel.

### Does the FM synthesizer need a backend or external audio service to run?
No. The FM Synthesizer Lissajous Scope Lab runs entirely on the native Web Audio API and two HTML5 Canvas displays, with no backend, server code or external APIs. The build produces static files, so you can host the instrument on any static host. Sound only starts after a visitor interacts with the page, which is normal browser behavior for Web Audio.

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
