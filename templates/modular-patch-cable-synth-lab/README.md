# Modular Patch Cable Synth Lab <sup>PRO</sup>

> Interactive Web Audio Eurorack modular synth where you drag drooping patch cables between VCO, VCF, LFO, sequencer, and oscilloscope.

<a href="https://vibefather.ai/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/modular-patch-cable-synth-lab/fa656f45-f4c3-47c5-be2c-317d6718a7f6/webp.84cabf14c7.webp" width="100%" alt="Modular Patch Cable Synth Lab — Interactive Eurorack Patch Cable Synth Lab built by GPT-6.3 Astra and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

An irresistible, studio-grade brushed-aluminum 3U Eurorack modular synthesizer framed in warm walnut end-cheeks that runs 100% live in the browser via the **Web Audio API**. Click or drag **physical catenary SVG patch cables** between color-coded CV, Gate, and Audio jacks across **6 Tactile Hardware Modules** (*Dual VCO Oscillator*, *Resonant Low-Pass VCF*, *Multi-Wave LFO*, *ADSR Envelope Generator*, *8-Step Pitch/Gate Sequencer*, and *Stereo Tape Delay + Live Phosphor CRT Oscilloscope*). Switch between **5 Instant Patched Presets** (*Berlin Arpeggio*, *Acid 303 Squelch*, *Ambient Drift Drone*, *FM Metallic Bell*, *Dub Chord Pulse*) to watch real cables re-route across the faceplate, tweak rotary knobs directly with vertical mouse drag, jam on the integrated 1-octave keyboard (`Z`–`M`), adjust cable translucency, and save custom patches to `localStorage`.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Tactile](../../styles/tactile.md), [Dark](../../styles/dark.md) |
| Effects | Tactile Sound, Audio |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/modular-patch-cable-synth-lab?case=fa656f45-f4c3-47c5-be2c-317d6718a7f6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/modular-patch-cable-synth-lab/fa656f45-f4c3-47c5-be2c-317d6718a7f6/shot_desktop.d5a96e5a11.webp" width="100%" alt="Modular Patch Cable Synth Lab — VoltRack — Web Audio Patch Cable Synthesizer Lab, built by GPT-6.3 Astra in Codex"></a><br>
<b>VoltRack — Web Audio Patch Cable Synthesizer Lab</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/modular-patch-cable-synth-lab?case=fa656f45-f4c3-47c5-be2c-317d6718a7f6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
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

- A boutique Eurorack maker: set BRAND to your skiff name, make DEFAULT_PATCH your signature patch and use the sequencer to demo your module lineup.
- A music production school: set BRAND to the course name and DEFAULT_PATCH to a teaching patch so students learn CV, Gate and Audio routing by repatching cables.
- A sound design portfolio: set BRAND to your studio and DEFAULT_PATCH to an ambient drone, then record the oscilloscope and patch cables for your showreel.
- A synth plugin launch page: set BRAND to the plugin name and DEFAULT_BPM to your demo tempo, and use the 5 presets as interactive feature walkthroughs.

## FAQ

### How does the patch cable system work in the Modular Patch Cable Synth Lab template?
The Modular Patch Cable Synth Lab template lets you patch modules two ways: click a source jack and then a destination jack, or drag from one jack to the other. Drooping catenary SVG cables connect color-coded CV, Gate and Audio jacks across the Dual VCO, VCF, LFO, ADSR, sequencer and delay modules. Click an existing cable to unplug it, and the Web Audio routing engine updates the sound and oscilloscope immediately.

### Can I save my own patches and presets in the Modular Patch Cable Synth Lab template?
Yes. The Modular Patch Cable Synth Lab template saves custom patches to localStorage in the browser, so your cable routing survives a page reload on the same device. It also ships with 5 instant patched presets, including Berlin Arpeggio, Acid 303 Squelch, Ambient Drift Drone, FM Metallic Bell and Dub Chord Pulse. Loading a preset re-routes the visible cables across the faceplate and updates the sound.

### What do the BRAND, DEFAULT_PATCH and DEFAULT_BPM variables change in this template?
BRAND sets the boutique Eurorack skiff name shown on the faceplate and in the page copy. DEFAULT_PATCH chooses which of the 5 presets is pre-cabled on first load, and DEFAULT_BPM sets the sequencer tempo label. The defaults are PatchSkiff, Berlin Arpeggio and 118 BPM. If you change them, rewrite the headlines, labels and paragraphs that mention the old values so the copy stays consistent.

### Can I use the Modular Patch Cable Synth Lab template for a client project or commercial synth site?
Commercial and client use of the Modular Patch Cable Synth Lab template requires Pro. The template is a Pro template: its brief, stack and variables are public, while the full prompt and the demo source code come with Pro membership. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only. Every site built from the template is in English.

### What can I change first to make the Modular Patch Cable Synth Lab fit my own synth brand?
Start with the BRAND variable to put your own synthesizer name on the brushed-aluminum faceplate, then pick DEFAULT_PATCH and DEFAULT_BPM so the lab opens on the patch and tempo you want to show. Keep all copy, image paths and links in one content file so labels, module legends and preset descriptions can be swapped later without touching the components. The rotary knobs, cable translucency and 1-octave keyboard stay as built.

### How do I build a modular patch cable synth lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add modular-patch-cable-synth-lab, replace [BRAND], [DEFAULT_PATCH] and [DEFAULT_BPM] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Modular Patch Cable Synth Lab website template demo?
The VoltRack — Web Audio Patch Cable Synthesizer Lab case was built by GPT-6.3 Astra in Codex; the PatchSkiff — Interactive Eurorack Modular Synth case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Modular Patch Cable Synth Lab website template use?
Modular Patch Cable Synth Lab is a single-page website template tailored for interactive demo and interactive lab, built with React, Tailwind CSS and Vite and tactile sound and audio. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Modular Patch Cable Synth Lab website template free to use?
Modular Patch Cable Synth Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Modular Patch Cable Synth Lab website template work on mobile?
Yes. Every Modular Patch Cable Synth Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Modular Patch Cable Synth Lab on VibeFather](https://vibefather.ai/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
