# FM Synthesizer Lissajous Scope Lab <sup>PRO</sup>

> Tactile polyphonic Web Audio 2-operator FM synthesizer with Carrier/Modulator ratio dials, playable keyboard, and live X-Y Lissajous CRT.

<a href="https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/fm-synthesizer-lissajous-scope-lab/054c9d0c-1633-46be-b050-5c7714568f6c/webp.b33424a107.webp" width="100%" alt="FM Synthesizer Lissajous Scope Lab — Web Audio FM Synth &amp; Lissajous Scope built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A deeply tactile Japanese laboratory-instrument 2-Operator FM Synthesizer powered 100% by the native Web Audio API and dual 60fps HTML5 Canvas phosphor oscilloscopes. Styled in Brushed Charcoal Chassis, CRT Phosphor Emerald, Modulator Amber, and Carrier Cyan, it wires a real polyphonic FM synthesis engine (`Modulator Oscillator → Modulator ADSR Depth Gain → Carrier Oscillator.frequency → Carrier ADSR Amp → Stereo Chorus/Delay → Master Compressor`) directly into two live synchronized Canvas displays: a **Time-Domain Waveform Scope** AND a glowing **X-Y Carrier-vs-Modulator Lissajous Phase Oscilloscope** that twists into geometric harmonic knots as you sweep the **Modulator Ratio (`0.5×`–`12×`, Fine Detune, Harmonic Snap)** and **Modulation Index (`0–12`)**. Musicians play via clickable 2-octave piano keys, physical computer QWERTY keys, or a built-in **Arpeggiator Hold**, switch 6 iconic FM presets (*Glass Electric Tine*, *Bronze Tubular Bell*, *Wood Marimba*, *Warm FM Bass*, *Analog Brass Swell*, *Crystalline Pad*), and save custom patches in `localStorage`.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md), [Tactile](../../styles/tactile.md) |
| Effects | Tactile Sound, Micro-interactions, Canvas Animation |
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

- A sound-design school: set BRAND to your course name, keep the six FM presets as starting points and use the Lissajous scope to show students how ratio changes alter timbre.
- A synth plugin maker: set DEFAULT_PATCH to your flagship preset and SCOPE_BADGE to your product spec, then link the footer to your plugin download page.
- An electronic music producer: set BRAND_SLUG to your artist handle, save your signature patches in localStorage and export the patch JSON to share with collaborators.
- A Web Audio workshop: set PLAY_HINT to your exercise instruction and use Arpeggiator Hold so attendees hear the FM engine while they study the waveform and Lissajous displays.

## FAQ

### How does the Lissajous oscilloscope in the FM Synthesizer Lissajous Scope Lab react to the synth controls?
The FM Synthesizer Lissajous Scope Lab plots the carrier against the modulator in real time on an X-Y phosphor canvas, so the shape changes as you turn the Modulator Ratio dial from 0.5× to 12× and sweep the Modulation Index from 0 to 12. Simple integer ratios draw stable loops, while fine detune and non-integer ratios twist the knot into denser geometric figures. A second canvas shows the time-domain waveform.

### Can I play the FM synthesizer with my computer keyboard instead of clicking the piano keys?
Yes. The FM Synthesizer Lissajous Scope Lab maps the physical QWERTY row A, W, S, E, D, F, T, G, Y, H, U, J, K to a two-octave C3–C5 keyboard, and the same keys work alongside clickable piano keys. If you want to tweak knobs hands-free, enable Arpeggiator Hold and the patch plays itself while you adjust the ratio, modulation index and envelopes.

### What FM presets ship with the FM Synthesizer Lissajous Scope Lab template?
The template includes six FM patches: Glass Electric Tine, Bronze Tubular Bell, Wood Marimba, Warm FM Bass, Analog Brass Swell and Crystalline Pad. Each one sets the carrier-to-modulator ratio, modulation index and both ADSR envelopes, so switching presets changes both the sound and the Lissajous figure on screen. The default patch is 01 · Glass Electric Tine at a 1:7 carrier-to-modulator ratio.

### Can I save my own FM patches in the FM Synthesizer Lissajous Scope Lab?
Custom patches in the FM Synthesizer Lissajous Scope Lab are saved in the browser's localStorage, so they stay on the device and browser you used. There is no account or backend, and the template ships as static files. The brand slug is used in the exported patch JSON filename, so set it to your own handle if you plan to share patch files.

### What should I change first to make the FM Synthesizer Lissajous Scope Lab my own instrument?
Start with the content variables: set BRAND to your synth name, BRAND_SLUG to your lowercase handle, DEFAULT_PATCH to the patch you want loaded on arrival, SCOPE_BADGE to your spec line and PLAY_HINT to your keyboard instruction. Then rewrite the headlines and labels in the content file to match. The FM engine, Lissajous plotting and keyboard mapping stay as built.

### How do I build a FM synthesizer lissajous scope lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add fm-synthesizer-lissajous-scope-lab, replace [BRAND], [BRAND_SLUG], [DEFAULT_PATCH] and [SCOPE_BADGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the FM Synthesizer Lissajous Scope Lab website template demo?
The LissaFM — 2-Op FM Synth & Oscilloscope Bench case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the FM Synthesizer Lissajous Scope Lab website template use?
FM Synthesizer Lissajous Scope Lab is a single-page website template tailored for music tool and interactive demo, built with Tailwind CSS, React and Vite and tactile sound, micro-interactions and canvas animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the FM Synthesizer Lissajous Scope Lab website template free to use?
FM Synthesizer Lissajous Scope Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the FM Synthesizer Lissajous Scope Lab website template work on mobile?
Yes. Every FM Synthesizer Lissajous Scope Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [FM Synthesizer Lissajous Scope Lab on VibeFather](https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
