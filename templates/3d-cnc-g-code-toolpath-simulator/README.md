# 3D CNC G-Code Toolpath Simulator <sup>PRO</sup>

> Three.js 3D CNC milling and 3D-print G-code simulator with live G0/G1/G2/G3 parser, animated spindle, pass scrubbing and cycle-time.

<a href="https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-cnc-g-code-toolpath-simulator/fd776158-7de1-4619-b81b-f97011ccdc24/webp.e13a627422.webp" width="100%" alt="3D CNC G-Code Toolpath Simulator — 3D CNC &amp; 3D-Print G-Code Toolpath Studio built by GPT-6.3 Astra and GLM-5.4"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A precision browser CAM and G-code verification workbench combining a real RS-274 G-code parser with an interactive Three.js 3D toolpath simulator and animated spindle assembly. Preloaded with five complete multi-pass CNC milling and additive manufacturing programs—including a Billet Impeller Pocket, Precision Servo Flange, Topographic Relief, Helical Gear Blank, and Spiral Vase—machinists edit G00/G01/G02/G03 lines live in a synchronized code console, scrub individual Z-passes and motion segments, toggle rapid-travel visibility, stock billet bounding box, and feedrate heat coloring, monitor real machining cycle time, cut distance, and material removal rates, and export verified .gcode programs, 2x studio renders, and printable machinist setup sheets offline.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Dashboard](../../types/dashboard.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Dark](../../styles/dark.md), [Terminal](../../styles/terminal.md), [Swiss](../../styles/swiss.md) |
| Effects | 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?case=fd776158-7de1-4619-b81b-f97011ccdc24&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-cnc-g-code-toolpath-simulator/fd776158-7de1-4619-b81b-f97011ccdc24/shot_desktop.e86d86572b.webp" width="100%" alt="3D CNC G-Code Toolpath Simulator — PathForge 3D — Precision Servo Flange, built by GPT-6.3 Astra in Codex"></a><br>
<b>PathForge 3D — Precision Servo Flange</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?case=fd776158-7de1-4619-b81b-f97011ccdc24&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?case=87df6fb1-8ff7-44e3-86ac-570c6eafba57&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-cnc-g-code-toolpath-simulator/87df6fb1-8ff7-44e3-86ac-570c6eafba57/shot_desktop.c21ea7ff1d.webp" width="100%" alt="3D CNC G-Code Toolpath Simulator — MillTrace CAM — Billet Impeller Pocket, built by GLM-5.4 in ZCode"></a><br>
<b>MillTrace CAM — Billet Impeller Pocket</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?case=87df6fb1-8ff7-44e3-86ac-570c6eafba57&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | CAM simulator name | MillTrace CAM |
| `[PART_NAME]` | Default machined part | Billet Impeller Pocket |
| `[MACHINE_MODE]` | Machine profile badge | 3-Axis VMC · 6061-T6 |
| `[UNITS_LABEL]` | Units & feedrate label | mm · mm/min |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A machine shop showing off five-axis work: set BRAND to your shop name, PART_NAME to a customer part, and MACHINE_MODE to the actual machine and material you run.
- A mechanical engineering course: load a simple facing program, then have students scrub each Z-pass and read cycle time and rapid ratio before comparing edits.
- A 3D-printing maker page: switch MACHINE_MODE to your printer, load the Spiral Vase program and use the additive extruder nozzle as the demo part.
- A hardware startup pitch: set PART_NAME to your enclosure or bracket, keep the stock billet visible and export the studio PNG as a still for the deck.

## FAQ

### Can I paste my own G-code into the 3D CNC G-Code Toolpath Simulator and watch it run?
Yes. The 3D CNC G-Code Toolpath Simulator has an editable, syntax-highlighted console where you replace the loaded program with your own lines. It parses G00, G01, G02 and G03 moves, including arcs written with I/J center offsets or an R radius, plus G90/G91, F feedrate, S spindle speed and comments. Each edit re-renders the toolpath and cycle time, and the console flags syntax problems as you type.

### What do the rapid, cut, arc and plunge colors mean in the 3D viewport?
The 3D CNC G-Code Toolpath Simulator colors every move by type: amber for rapid travel, cyan for cutting feed, emerald for finishing arcs and coral for plunge moves. A second color mode switches to a feedrate heatmap so you can see where the program runs fast or slow. You can also hide rapid travel and toggle the translucent stock billet and table grid.

### How does the Z-pass scrubber and playback speed work?
The 3D CNC G-Code Toolpath Simulator indexes the program by Z-layer, so you can scrub to a single pass and inspect only that slice of the toolpath. A segment timeline adds play, pause, step and speed controls from 0.5x to 20x. Clicking any console line jumps the animated spindle to that exact XYZ position, and the active line highlights during playback.

### What do the cycle time, rapid ratio and material removal readouts tell me?
The machinist telemetry panel in the 3D CNC G-Code Toolpath Simulator estimates cycle time in minutes and seconds, splits cutting distance from rapid distance in millimeters, and shows rapid ratio, maximum depth, stock bounding envelope, live XYZ readout, active feed and speed states, and material removal rate. These are estimates from the parsed program, useful for comparing passes before you cut metal.

### Can I export the toolpath, the G-code file and a setup sheet?
Yes. The 3D CNC G-Code Toolpath Simulator exports the verified program as a .gcode file, a 2x high-DPI PNG render of the toolpath, a CSV log of move telemetry, and a printable machinist setup and tooling sheet. All exports run in the browser with no backend, so the workbench keeps working offline once the page is loaded.

### How do I build a 3D CNC G-Code toolpath simulator website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-cnc-g-code-toolpath-simulator, replace [BRAND], [PART_NAME], [MACHINE_MODE] and [UNITS_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D CNC G-Code Toolpath Simulator website template demo?
The PathForge 3D — Precision Servo Flange case was built by GPT-6.3 Astra in Codex; the MillTrace CAM — Billet Impeller Pocket case was built by GLM-5.4 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D CNC G-Code Toolpath Simulator website template use?
3D CNC G-Code Toolpath Simulator is a single-page website template tailored for showcasing work and teaching & explaining, built with React, Tailwind CSS and Three.js and 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D CNC G-Code Toolpath Simulator website template free to use?
3D CNC G-Code Toolpath Simulator is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D CNC G-Code Toolpath Simulator website template work on mobile?
Yes. Every 3D CNC G-Code Toolpath Simulator build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D CNC G-Code Toolpath Simulator on VibeFather](https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
