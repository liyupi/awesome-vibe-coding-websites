# 3D Modular Synthesizer Eurorack Lab <sup>PRO</sup>

> Interactive Three.js 3D Eurorack skiff configurator with swappable HP modules, glowing patch cables, Web Audio synth, and quote drawer.

<a href="https://vibefather.ai/templates/3d-modular-synthesizer-eurorack-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-modular-synthesizer-eurorack-lab/de2814c8-f8a6-4579-9371-71c8df9f3c87/webp.996cfaf10c.webp" width="100%" alt="3D Modular Synthesizer Eurorack Lab — Interactive 3D Eurorack Synth Configurator built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-modular-synthesizer-eurorack-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

An interactive Three.js 3D bespoke Eurorack modular synthesizer case configurator and live browser sound laboratory styled in industrial dark and cassette-futurism craft. Built for boutique electronic instrument makers, audio hardware storefronts, and sound-design product studios, it pairs anodized carbon slate and machined gunmetal panels with phosphor ivory faceplate silkscreen, CRT signal amber waveform traces, oxide vermilion filter accents, and phosphor mint sync pulses. Visitors orbit a procedurally modeled 84HP 3U machined-aluminum skiff case with switchable cheek finishes, inspect recessed DIN mounting rails, knurled rotary knobs, 3.5mm chrome jack sockets, and live illuminated step LEDs, and click directly on rack bays or inspector slots to swap original VCO, Ladder VCF, Analog Delay, 8-Step Sequencer, Wavefolder, and Dual ADSR modules in real time. Toggling patch routings strings drooping 3D silicone catenary patch cables across the faceplate while dynamically rewiring an authentic Web Audio API analog synthesizer engine featuring selectable oscillator waveforms, resonant lowpass cutoff and resonance controls synchronized to the 3D knobs, feedback delay, an interactive 8-step sequencer, playable note pads, and a 60fps CRT phosphor oscilloscope readout. A live header bar tracks HP rack usage, power supply milliamp headroom, and total price, opening a slide-over build quote drawer with custom chassis serial badge, braided cable bundle options, spec JSON copy, and localStorage build persistence. Customize the studio name, flagship chassis line, workshop city, currency symbol, and lead time from one content file.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md) |
| Style | [Industrial](../../styles/industrial.md), [Dark](../../styles/dark.md), [Cassette Futurism](../../styles/cassette-futurism.md) |
| Effects | 3D / WebGL, Tactile Sound, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-modular-synthesizer-eurorack-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-modular-synthesizer-eurorack-lab?case=de2814c8-f8a6-4579-9371-71c8df9f3c87&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-modular-synthesizer-eurorack-lab/de2814c8-f8a6-4579-9371-71c8df9f3c87/shot_desktop.da1d2df9e9.webp" width="100%" alt="3D Modular Synthesizer Eurorack Lab — PatchGrid Studio 84HP skiff, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>PatchGrid Studio 84HP skiff</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/3d-modular-synthesizer-eurorack-lab?case=de2814c8-f8a6-4579-9371-71c8df9f3c87&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Modular synth studio brand name | PatchGrid Studio |
| `[CHASSIS_SERIES]` | Flagship Eurorack skiff model label | Skiff-84 · 3U Machined Case |
| `[WORKSHOP_CITY]` | Fabrication workshop location | Portland · Analog Assembly |
| `[CURRENCY_SYMBOL]` | Currency symbol for modules and quotes | $ |
| `[LEAD_TIME]` | Custom bench-build turnaround note | Bench-tested in 4–6 business days |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-modular-synthesizer-eurorack-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A boutique Eurorack module maker: set the brand to your studio, keep the 84HP skiff, and swap the module list for your own faceplates, HP widths, milliamp draws, and prices.
- A custom case builder: rename the chassis series to your skiff line, adjust the cheek finish options, and edit the lead time note to match your bench turnaround.
- A sound-design school or workshop: change the brand to your program, keep the Web Audio lab, and point the quote drawer at enrollment instead of a build reservation.
- A hardware rental shop: set the currency and prices to your daily rates, and reword the quote drawer as a rental request with braided cable and module bundle options.

## FAQ

### How does the 3D Eurorack configurator actually work, and what can visitors do in it?
The 3D Modular Synthesizer Eurorack Lab template lets visitors orbit a procedurally modeled 84HP 3U machined-aluminum skiff case, switch cheek finishes, and click rack bays or inspector slots to swap VCO, Ladder VCF, Analog Delay, 8-Step Sequencer, Wavefolder, and Dual ADSR modules in real time. A header bar recalculates HP usage, power supply milliamp headroom, and total price as modules change, and a slide-over build quote drawer handles the reservation.

### Do visitors need a real synthesizer to hear the patch cables, or is the sound generated in the browser?
The 3D Modular Synthesizer Eurorack Lab template generates all sound in the browser with the Web Audio API, so no hardware is required. Toggling a patch routing draws a drooping 3D silicone cable and rewires the synth engine, which offers selectable oscillator waveforms, resonant lowpass cutoff and resonance controls synced to the 3D knobs, feedback delay, an 8-step sequencer, playable note pads, and a CRT phosphor oscilloscope readout. Audio starts only after a visitor interacts with the page.

### Can I change the studio name, currency, and lead time shown in the build quote?
Every brand value in the 3D Modular Synthesizer Eurorack Lab template lives in one content file. Set the studio name, flagship chassis series label, workshop city, currency symbol, and lead time note there, and the top bar, skiff nameplate, module prices, and quote drawer follow. The default content uses PatchGrid Studio, the Skiff-84 3U Machined Case, Portland, a dollar symbol, and a bench-tested turnaround note.

### Does the configurator remember each visitor's build if they leave and come back?
The 3D Modular Synthesizer Eurorack Lab template saves each visitor's current five-slot module rack, skiff cheek finish, active patch cables, synth settings such as waveform, cutoff, resonance, delay time, tempo, and active sequencer steps, plus quote accessories in localStorage keyed by the studio name. Returning visitors pick up their build where they left it, and the quote drawer can copy the build spec as JSON.

### Is the 3D Modular Synthesizer Eurorack Lab template available for client work or my own hardware storefront?
The 3D Modular Synthesizer Eurorack Lab template is a Pro template, so commercial and client use is covered. The brief, stack, and variables are public, while the full prompt and the demo source code come with Pro membership. Free templates' prompts and every DESIGN.md are limited to personal, non-commercial use under CC BY-NC 4.0. The template runs as a static site with no backend, so you can host the built files wherever you serve your storefront.

### How do I build a 3D modular synthesizer eurorack lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-modular-synthesizer-eurorack-lab, replace [BRAND], [CHASSIS_SERIES], [WORKSHOP_CITY] and [CURRENCY_SYMBOL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Modular Synthesizer Eurorack Lab website template demo?
The PatchGrid Studio 84HP skiff case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Modular Synthesizer Eurorack Lab website template use?
3D Modular Synthesizer Eurorack Lab is a single-page website template tailored for selling online and product launches, built with React, Tailwind CSS and Three.js and 3d / webgl, tactile sound and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Modular Synthesizer Eurorack Lab website template free to use?
3D Modular Synthesizer Eurorack Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Modular Synthesizer Eurorack Lab website template work on mobile?
Yes. Every 3D Modular Synthesizer Eurorack Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [3D Modular Synthesizer Eurorack Lab on VibeFather](https://vibefather.ai/templates/3d-modular-synthesizer-eurorack-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
