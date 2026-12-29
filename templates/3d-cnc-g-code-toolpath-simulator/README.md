# 3D CNC G-Code Toolpath Simulator <sup>PRO</sup>

> Three.js 3D CNC milling and 3D-print G-code simulator with live G0/G1/G2/G3 parser, animated spindle, pass scrubbing and cycle-time.

<a href="https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-cnc-g-code-toolpath-simulator/fd776158-7de1-4619-b81b-f97011ccdc24/webp.1d7d4e1219.webp" width="100%" alt="3D CNC G-Code Toolpath Simulator — 3D CNC &amp; 3D-Print G-Code Toolpath Studio built by GPT-6.3 Astra and GLM-5.4"></a>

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

- A machine shop's internal verification tool: set BRAND to your shop name, PART_NAME to a recurring job and MACHINE_MODE to your mill and stock, then replace the preloaded programs with your own posted G-code.
- A mechanical engineering course demo: keep the Billet Impeller Pocket and Topographic Relief parts, slow the transport to 0.5x and use the feedrate heatmap to teach rapid versus cutting motion.
- A hardware startup's CAM showcase: set BRAND to the product name, load your own part program and use the 2x PNG export for documentation of the toolpath and cycle time.
- A 3D-printing maker's layer viewer: set MACHINE_MODE to an additive profile, load the Spiral Vase program and scrub the Z-passes to explain layer-by-layer extrusion.

## FAQ

### What can I actually do with the 3D CNC G-Code Toolpath Simulator before I run a program on a real machine?
The 3D CNC G-Code Toolpath Simulator parses real RS-274 G-code and draws the toolpath in a Three.js viewport, so you can check motion before cutting metal. It handles G00, G01, G02 and G03, including I/J centre-offset and R-radius arcs, plus G90/G91, feedrate and spindle speed. You can scrub individual Z-passes, hide rapid moves, toggle the stock billet box and read cycle time, cut distance and material removal rate as you go.

### Which G-code commands and arc formats does the simulator understand?
The simulator's parser reads G00 rapids, G01 linear cuts, G02 and G03 arcs in both I/J centre-offset and R radius form, G90 and G91 positioning modes, F feedrate, S spindle RPM, T tool calls and comment lines. Arcs are subdivided into smooth 3D curves rather than drawn as straight chords. Anything outside that set is flagged with syntax diagnostics in the code console, so a typo shows up before you export the program.

### Can I edit the G-code live and see the toolpath and cycle time update?
Yes. The code console is editable and syntax-highlighted, and each keystroke recomputes the 3D toolpath, the Z-pass list and the estimated cycle time. Clicking any line jumps the animated spindle to that exact XYZ coordinate, and during playback the currently executing line is highlighted. That makes it practical to test a feedrate change or an extra finishing pass without leaving the page or re-uploading a file.

### What parts and machine setups come preloaded in the template?
The template loads five complete multi-pass programs: a Billet Impeller Pocket, a Precision Servo Flange with bolt circle and counterbores, a 3D sine-wave relief surface, an involute gear blank, and an additive spiral vase built up in Z-layers. The BRAND, PART_NAME, MACHINE_MODE and UNITS_LABEL variables set the default profile, so you can point it at your own machine and stock material.

### Can I export the verified program, a render and a setup sheet from the simulator?
The simulator exports offline with no backend: a verified .gcode file download, a 2x high-DPI PNG of the toolpath viewport, a CSV of move telemetry, and a machinist setup and tooling sheet that prints through the browser's print dialog. The setup sheet uses print styles, so the dark interface is dropped and the tooling and stock details come out on a clean page.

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
