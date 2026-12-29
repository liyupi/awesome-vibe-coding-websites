# 3D PCB Circuit Board Inspector <sup>PRO</sup>

> Interactive 3D 4-layer PCB visualizer with immersion-gold traces, stackup explode slider, thermal heatmap and BOM sheet export.

<a href="https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-pcb-circuit-board-inspector/215c6f67-d31e-4023-bf7d-e67c2f395a52/webp.5ecb8a34cb.webp" width="100%" alt="3D PCB Circuit Board Inspector — Interactive 3D 4-Layer PCB &amp; Thermal Lab built by Claude Opus 5.6, GPT-6.3 Astra and Claude Fable 5.2"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A precision dark-hardware Three.js 4-layer printed circuit board inspector and real-time thermal visualizer crafted for robotics startups, IoT hardware teams, and embedded systems engineers. Inspect a richly modeled procedural 3D circuit board populated with a QFN microcontroller SoC, USB-C receptacle, power inductors, crystal oscillator, SMD passives, gold mounting holes, crisp silkscreen labels, and animated immersion-gold signal bus pulses. Scrub a 0-100% 4-Layer PCB Stackup Explode Slider to inspect L1 Signal, L2 Ground Plane, L3 Power Plane, and L4 Bottom Copper, toggle real-time Thermal Heatmap Mode with a live Compute Load (W) slider, click any IC component directly in 3D to inspect pinout, temperature and BOM unit pricing, switch 5 solder-mask colors, and export a high-DPI 3D + BOM Fabrication Spec Card PNG offline.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Dashboard](../../types/dashboard.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Dark](../../styles/dark.md), [Minimal](../../styles/minimal.md) |
| Effects | 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Fable 5.2](../../models/claude-fable-5-2.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?case=215c6f67-d31e-4023-bf7d-e67c2f395a52&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-pcb-circuit-board-inspector/215c6f67-d31e-4023-bf7d-e67c2f395a52/shot_desktop.3de6b33507.webp" width="100%" alt="3D PCB Circuit Board Inspector — TraceCore — Edge AI Compute Board R4, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>TraceCore — Edge AI Compute Board R4</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?case=215c6f67-d31e-4023-bf7d-e67c2f395a52&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?case=81ceaef2-947e-4ba5-90d4-85b989b1a048&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-pcb-circuit-board-inspector/81ceaef2-947e-4ba5-90d4-85b989b1a048/shot_desktop.88c99fbe81.webp" width="100%" alt="3D PCB Circuit Board Inspector — Kanso Robotics — Motor Driver PCB v2, built by GPT-6.3 Astra in Codex"></a><br>
<b>Kanso Robotics — Motor Driver PCB v2</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?case=81ceaef2-947e-4ba5-90d4-85b989b1a048&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?case=f00d754d-573f-42c4-a89b-d8935cad6e6c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-pcb-circuit-board-inspector/f00d754d-573f-42c4-a89b-d8935cad6e6c/shot_desktop.b4cfbd3d0c.webp" width="100%" alt="3D PCB Circuit Board Inspector — TraceCore — Edge AI Compute Board R4, built by Claude Fable 5.2 in Claude Code"></a><br>
<b>TraceCore — Edge AI Compute Board R4</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Fable 5.2 in Claude Code · <a href="https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?case=f00d754d-573f-42c4-a89b-d8935cad6e6c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Hardware company name | TraceCore |
| `[BOARD_MODEL]` | Circuit board model code | EdgeCore R4 |
| `[BOARD_SPEC]` | Stackup & finish summary | 4-Layer FR-4 · ENIG Gold · 1.6mm |
| `[CITY]` | Hardware engineering city | Austin |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A robotics startup: set BRAND and BOARD_MODEL to your motor driver board, then swap the ten inspectable components and BOM pricing for your own parts list.
- An embedded systems course: keep the stackup explode slider and thermal load slider, and rewrite the component pinouts as teaching notes for each lesson.
- An IoT hardware team: change BOARD_SPEC to your stackup and finish, and use the exported fabrication spec card as the datasheet cover image.
- A hardware investor showcase: set CITY to your lab, choose a solder-mask color, and lead with the thermal heatmap to show compute load behavior.

## FAQ

### What can I actually inspect on the 3D circuit board in this template?
The 3D PCB Circuit Board Inspector shows a modeled 4-layer board with a QFN microcontroller SoC, USB-C receptacle, power inductors, crystal oscillator, SMD passives and gold mounting holes. You can scrub the 0-100% stackup explode slider to separate L1 Signal, L2 Ground Plane, L3 Power Plane and L4 Bottom Copper, then click any IC in 3D to see its reference designator, pinout, temperature and BOM unit cost.

### How does the thermal heatmap mode work in the PCB inspector?
Thermal Heatmap Mode in the 3D PCB Circuit Board Inspector is driven by a live Compute Load slider running from 1W to 18W, which maps to a 28°C to 78°C infrared range. The heatmap is generated live from each component's wattage and thermal resistance, so dragging the load slider moves the hotspots across the board in real time instead of showing a fixed image.

### Can I export a fabrication spec sheet and BOM from the board visualizer?
Yes. The 3D PCB Circuit Board Inspector exports a high-DPI 3D plus BOM Fabrication Spec Card as a PNG, generated offline in the browser. The card combines the captured 3D board render, the layer stackup callout, the thermal peak readout and a structured bill of materials table, so you can drop a single image into a design review or investor deck.

### Which variables do I change to put my own hardware brand on the board?
The 3D PCB Circuit Board Inspector uses four variables: BRAND for the hardware company name, BOARD_MODEL for the board code printed on the silkscreen and header, BOARD_SPEC for the stackup and finish summary, and CITY for the engineering lab credit. Changing them updates the silkscreen legend, telemetry bar and exported spec sheet, so rewrite the surrounding copy to match.

### Is the 3D PCB Circuit Board Inspector usable for client work or a commercial product page?
The 3D PCB Circuit Board Inspector is a Pro template. Its brief, stack and variables are public, while the full prompt and the demo source code come with Pro membership. Commercial and client use also requires Pro; free templates' prompts and every DESIGN.md are available for personal, non-commercial use under CC BY-NC 4.0.

### How do I build a 3D PCB circuit board inspector website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-pcb-circuit-board-inspector, replace [BRAND], [BOARD_MODEL], [BOARD_SPEC] and [CITY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D PCB Circuit Board Inspector website template demo?
The TraceCore — Edge AI Compute Board R4 case was built by Claude Opus 5.6 in Claude Code; the Kanso Robotics — Motor Driver PCB v2 case was built by GPT-6.3 Astra in Codex; the TraceCore — Edge AI Compute Board R4 case was built by Claude Fable 5.2 in Claude Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D PCB Circuit Board Inspector website template use?
3D PCB Circuit Board Inspector is a single-page website template tailored for data & metrics and teaching & explaining, built with React, Tailwind CSS and Three.js and 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D PCB Circuit Board Inspector website template free to use?
3D PCB Circuit Board Inspector is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D PCB Circuit Board Inspector website template work on mobile?
Yes. Every 3D PCB Circuit Board Inspector build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D PCB Circuit Board Inspector on VibeFather](https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
