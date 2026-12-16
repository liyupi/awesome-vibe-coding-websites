# Modular Patch Cable Synth Lab <sup>PRO</sup>

> Interactive Web Audio Eurorack modular synth where you drag drooping patch cables between VCO, VCF, LFO, sequencer, and oscilloscope.

<a href="https://vibefather.ai/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/modular-patch-cable-synth-lab/11319fea-9b2d-4cf4-a7a7-2cef504ca816/webp.36e5a9c54e.webp" width="100%" alt="Modular Patch Cable Synth Lab — Interactive Eurorack Patch Cable Synth Lab built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

An irresistible, studio-grade brushed-aluminum 3U Eurorack modular synthesizer framed in warm walnut end-cheeks that runs 100% live in the browser via the **Web Audio API**. Click or drag **physical catenary SVG patch cables** between color-coded CV, Gate, and Audio jacks across **6 Tactile Hardware Modules** (*Dual VCO Oscillator*, *Resonant Low-Pass VCF*, *Multi-Wave LFO*, *ADSR Envelope Generator*, *8-Step Pitch/Gate Sequencer*, and *Stereo Tape Delay + Live Phosphor CRT Oscilloscope*). Switch between **5 Instant Patched Presets** (*Berlin Arpeggio*, *Acid 303 Squelch*, *Ambient Drift Drone*, *FM Metallic Bell*, *Dub Chord Pulse*) to watch real cables re-route across the faceplate, tweak rotary knobs directly with vertical mouse drag, jam on the integrated 1-octave keyboard (`Z`–`M`), adjust cable translucency, and save custom patches to `localStorage`.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Tactile](../../styles/tactile.md), [Dark](../../styles/dark.md) |
| Effects | Tactile Sound, Audio |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/modular-patch-cable-synth-lab?case=11319fea-9b2d-4cf4-a7a7-2cef504ca816&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/modular-patch-cable-synth-lab/11319fea-9b2d-4cf4-a7a7-2cef504ca816/shot_desktop.4c8f38dc8d.webp" width="100%" alt="Modular Patch Cable Synth Lab — PatchSkiff — Interactive Eurorack Modular Synth, built by Gemini 4 Neon in Antigravity"></a><br>
<b>PatchSkiff — Interactive Eurorack Modular Synth</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/modular-patch-cable-synth-lab?case=11319fea-9b2d-4cf4-a7a7-2cef504ca816&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Modular synthesizer skiff brand | PatchSkiff |
| `[DEFAULT_PATCH]` | Initial loaded preset name | Berlin Arpeggio |
| `[DEFAULT_BPM]` | Initial sequencer clock display | 118 BPM |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A boutique Eurorack maker: set BRAND to your skiff name, DEFAULT_PATCH to a signature patch and DEFAULT_BPM to your demo tempo, then link the footer to your shop.
- A sound design course: keep the 6 modules, rename the presets to lesson names and use the oscilloscope as a visual aid for teaching signal flow.
- A synth YouTube channel: set BRAND to your channel, load your go-to patch as DEFAULT_PATCH and use the 1-octave keyboard for live jams on camera.
- A music tech portfolio: set BRAND to your studio name, choose a preset that fits your style and save custom patches to show your routing work.

## FAQ

### How do the patch cables on the Modular Patch Cable Synth Lab actually change the sound?
The Modular Patch Cable Synth Lab template routes real Web Audio nodes, so each cable you plug in rewires the signal path between the Dual VCO, Resonant Low-Pass VCF, Multi-Wave LFO, ADSR Envelope Generator, 8-Step Sequencer and Stereo Tape Delay. You can click a source jack then a destination jack, or drag from one jack to another, and the oscilloscope and audio update as the patch changes.

### What presets come with the Modular Patch Cable Synth Lab template?
The Modular Patch Cable Synth Lab template ships with 5 instant patched presets: Berlin Arpeggio, Acid 303 Squelch, Ambient Drift Drone, FM Metallic Bell and Dub Chord Pulse. Loading a preset re-routes the visible cables across the faceplate and updates the sound, so you can hear how a patch is built before saving your own. The starting preset is set by the DEFAULT_PATCH variable.

### Can I save my own synth patches in the Modular Patch Cable Synth Lab?
Yes. The Modular Patch Cable Synth Lab template saves custom patches to localStorage in the browser, so your cable routing and knob positions stay available on the same device. There is no backend or account system, so patches do not sync between devices. You can also adjust cable translucency and use the 1-octave keyboard mapped to the Z through M keys while you build a patch.

### How do I change the brand name and starting tempo in the Modular Patch Cable Synth Lab?
The Modular Patch Cable Synth Lab template uses three variables: BRAND for the skiff name, DEFAULT_PATCH for the preset loaded on first view and DEFAULT_BPM for the sequencer tempo label. Set them to your own values and rewrite the headlines and labels to match. All copy lives in one content file, so you can swap wording without touching the audio routing or cable rendering.

### Can I use the Modular Patch Cable Synth Lab template for a client project or commercial synth demo?
The Modular Patch Cable Synth Lab template is a Pro template. Commercial and client use needs Pro, and Pro members get the full prompt plus the source code of the demos. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. The Pro page shows the brief, stack and variables publicly before you decide.

### How do I build a modular patch cable synth lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add modular-patch-cable-synth-lab, replace [BRAND], [DEFAULT_PATCH] and [DEFAULT_BPM] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Modular Patch Cable Synth Lab website template demo?
The PatchSkiff — Interactive Eurorack Modular Synth case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Modular Patch Cable Synth Lab website template use?
Modular Patch Cable Synth Lab is a single-page website template tailored for interactive demo and interactive lab, built with React, Tailwind CSS and Vite and tactile sound and audio. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Modular Patch Cable Synth Lab website template free to use?
Modular Patch Cable Synth Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Modular Patch Cable Synth Lab website template work on mobile?
Yes. Every Modular Patch Cable Synth Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Modular Patch Cable Synth Lab on VibeFather](https://vibefather.ai/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
