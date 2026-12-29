# Neumorphism Smart Thermostat <sup>PRO</sup>

> Extruded soft-UI porcelain aluminum rotary thermostat dial (16°C–28°C) with shifting thermal color ring, mode pills, and detent ticks.

<a href="https://vibefather.ai/components/neumorphism-smart-thermostat?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/neumorphism-smart-thermostat/0f1db041-9d69-4577-9835-57d9288e6e1f/webp.46cc18eb18.webp" width="100%" alt="Neumorphism Smart Thermostat — Soft-UI Neumorphism Rotary Thermostat Dial built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/neumorphism-smart-thermostat?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Neumorphism Smart Thermostat is a sculpted soft-UI rotary climate dial presented centered on a uniform matte porcelain aluminum studio canvas. Crafted with zero surrounding home-app navigation, marketing hero copy, or page footers, the extruded console pairs crisp white top-left specular bevels with cool architectural drop shadows to form a tactile physical object resting naturally on the matte surface. At its core sits a smooth pointer-draggable radial arc spanning 16.0°C to 28.0°C in crisp half-degree steps, surrounded by precision radial scale ticks and a luminous ambient thermal ring that interpolates continuously from glacier cyan at 16°C through balanced botanical emerald at 21°C to warm solar amber at 28°C. Turning the sculpted thumb handle, nudging the fine minus and plus buttons, or using keyboard arrows updates the crisp tabular target temperature, room climate state, and gentle Web Audio mechanical rotary detent clicks in real time. Beneath the dial, four tactile mode pills — Eco, Comfort, Cool, and Boost — depress smoothly into soft recessed inset wells with glowing indicator dots, while the top telemetry strip monitors live indoor humidity and ambient room status. Engineered in React, TypeScript, and Tailwind CSS with self-hosted Plus Jakarta Sans, Inter, and JetBrains Mono fonts and zero external dependencies, it tucks audio mute, thermostat Controls, and a copyable shadcn and Tailwind React TypeScript snippet into one collapsed bottom-right corner capsule carrying data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Neumorphism, Tactile, Minimal |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/neumorphism-smart-thermostat.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/neumorphism-smart-thermostat?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/neumorphism-smart-thermostat?case=0f1db041-9d69-4577-9835-57d9288e6e1f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/neumorphism-smart-thermostat/0f1db041-9d69-4577-9835-57d9288e6e1f/shot_desktop.9b40733b5d.webp" width="100%" alt="Neumorphism Smart Thermostat — Porcelain room climate dial, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Porcelain room climate dial</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/neumorphism-smart-thermostat?case=0f1db041-9d69-4577-9835-57d9288e6e1f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Smart-Home Brand Name | Veloce Air |
| `[ROOM_NAME]` | Room Zone Label | Living Studio |
| `[SENSOR_TAG]` | Zone Telemetry Badge | ZONE 01 · AUTO |
| `[HUMIDITY_LABEL]` | Humidity Metric Caption | Humidity |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/neumorphism-smart-thermostat?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A smart-home brand launch page: set [BRAND] to your product name, [ROOM_NAME] to the featured room and [SENSOR_TAG] to your zone label, then change the four mode pills to your own presets.
- A design-system showcase for a studio: keep the porcelain canvas, replace [BRAND] with your studio name and let the code drawer snippet serve as the live component sample.
- An HVAC installer's demo for clients: set [ROOM_NAME] to the customer's room and adjust the Eco, Comfort, Cool and Boost preset temperatures to match the system you install.
- A portfolio piece for a product designer: rename [BRAND] to your own mark, keep the dial and detent ticks, and swap the humidity caption for the metric your case study highlights.

## FAQ

### How do I change the room name, brand and humidity label on the Neumorphism Smart Thermostat?
The Neumorphism Smart Thermostat template reads four placeholder values: [BRAND] sets the smart-home brand shown in the document title and header eyebrow, [ROOM_NAME] sets the room zone label at the top-left of the console, [SENSOR_TAG] sets the monospace zone badge, and [HUMIDITY_LABEL] sets the caption next to the relative humidity percentage. Replace them in the prompt before you generate the site, or edit the single content file afterwards so every label changes without touching the dial.

### Can the thermostat dial be dragged with a mouse or finger, and does it work from the keyboard?
The Neumorphism Smart Thermostat dial is a pointer-draggable 270-degree arc running from 16.0°C to 28.0°C in half-degree steps, with no wrap-around glitches at the open bottom of the arc. The same control responds to ArrowUp, ArrowRight, ArrowDown and ArrowLeft keys, and the flanking minus and plus buttons step the temperature by 0.5°C. Every step also updates the thermal color ring and the room climate caption.

### Where does the thermostat's thermal color ring and tick sound come from?
The Neumorphism Smart Thermostat template interpolates its ambient ring continuously from glacier cyan at 16°C through botanical emerald at 21°C to warm solar amber at 28°C, so the glow matches the temperature rather than a fixed accent color. The mechanical rotary detent ticks are synthesized in the browser with the Web Audio API and stay silent until the first user gesture, so nothing plays on page load. A mute toggle sits in the bottom-right corner capsule.

### Is there a code snippet I can copy out of the Neumorphism Smart Thermostat?
The Neumorphism Smart Thermostat template keeps a collapsed corner capsule in the bottom-right of the stage that holds a mute toggle, a Controls popover and a code drawer. The drawer exports a standalone shadcn and Tailwind CSS React TypeScript snippet of the thermostat with a one-click copy button. The Controls popover handles the Celsius and Fahrenheit unit toggle, the room zone switcher and a reset to the default 21.5°C.

### Why is the Neumorphism Smart Thermostat just one dial with no navigation or footer?
The Neumorphism Smart Thermostat template is built as a pure studio stage: one extruded porcelain aluminum console centered on a uniform matte canvas, with no header, navbar, hero copy, sidebar or footer. That makes it a single interactive object rather than a full website, which suits a product launch visual, a design-system showcase or an embeddable widget. Everything outside the dial, including controls and the code drawer, lives in the collapsed bottom-right capsule.

### How do I install or reuse the Neumorphism Smart Thermostat UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/neumorphism-smart-thermostat.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add neumorphism-smart-thermostat) and replace [BRAND], [ROOM_NAME], [SENSOR_TAG] and [HUMIDITY_LABEL] inside Claude Code, Cursor, or Codex.

### Does Neumorphism Smart Thermostat work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Neumorphism Smart Thermostat includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Neumorphism Smart Thermostat component free or Pro?
You can play with the live Neumorphism Smart Thermostat demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Neumorphism Smart Thermostat on VibeFather](https://vibefather.ai/components/neumorphism-smart-thermostat?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
