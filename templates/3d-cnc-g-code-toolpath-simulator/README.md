# 3D CNC G-Code Toolpath Simulator <sup>PRO</sup>

> Three.js 3D CNC milling and 3D-print G-code simulator with live G0/G1/G2/G3 parser, animated spindle, pass scrubbing and cycle-time.

<a href="https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-cnc-g-code-toolpath-simulator/87df6fb1-8ff7-44e3-86ac-570c6eafba57/webp.9ba15bc94c.webp" width="100%" alt="3D CNC G-Code Toolpath Simulator — 3D CNC &amp; 3D-Print G-Code Toolpath Studio built by GLM-5.4"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A precision browser CAM and G-code verification workbench combining a real RS-274 G-code parser with an interactive Three.js 3D toolpath simulator and animated spindle assembly. Preloaded with five complete multi-pass CNC milling and additive manufacturing programs—including a Billet Impeller Pocket, Precision Servo Flange, Topographic Relief, Helical Gear Blank, and Spiral Vase—machinists edit G00/G01/G02/G03 lines live in a synchronized code console, scrub individual Z-passes and motion segments, toggle rapid-travel visibility, stock billet bounding box, and feedrate heat coloring, monitor real machining cycle time, cut distance, and material removal rates, and export verified .gcode programs, 2x studio renders, and printable machinist setup sheets offline.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Dashboard](../../types/dashboard.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Dark](../../styles/dark.md), [Terminal](../../styles/terminal.md), [Swiss](../../styles/swiss.md) |
| Effects | 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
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

- A machine-shop portfolio: set [BRAND] to your shop name, [PART_NAME] to a signature job, and export the 2x PNG renders for a capabilities page.
- A CAM training course: load a student part, use the Z-pass scrubber and segment timeline to walk through each pass, and print the setup sheet as a handout.
- A hardware startup demo: replace the preloaded programs with your own fixture toolpaths and use the feedrate heatmap to show cutting strategy to investors.
- A 3D-printing maker site: switch to the additive Spiral Vase program, relabel [MACHINE_MODE] for your printer and show the 48-layer build as a teaching example.

## FAQ

### What G-code commands can the 3D CNC Toolpath Simulator actually parse?
The 3D CNC G-Code Toolpath Simulator includes a real RS-274 parser that reads G00, G01, G02 and G03 moves, including arcs defined with I/J center offsets or an R radius, plus G90 and G91 positioning, F feedrate, S spindle speed and comments. Editing any line in the code console re-parses the whole program and redraws the 3D toolpath and cycle time immediately.

### Can I paste my own G-code program into the simulator instead of using the preloaded parts?
Yes. The 3D CNC G-Code Toolpath Simulator opens with five complete multi-pass programs, including the Billet Impeller Pocket, Precision Servo Flange, Topographic Relief, Helical Gear Blank and Spiral Vase, but the code console is fully editable. Replace the lines with your own G00, G01, G02 and G03 moves and the parser rebuilds the toolpath, pass layers and telemetry from what you typed.

### How do I show a machined part and its toolpath in a portfolio or engineering presentation?
The 3D CNC G-Code Toolpath Simulator is built for showing toolpaths clearly. Set the brand and part name to your own work, load the matching program, then use the 2x studio PNG export for stills or the printable machinist setup sheet for a PDF. The viewport dims completed passes and keeps upcoming moves visible, so a screenshot reads as a real machining sequence.

### What does the simulator show about cycle time and material removal?
The 3D CNC G-Code Toolpath Simulator displays estimated cycle time in minutes and seconds, cutting versus rapid distance in millimeters, rapid ratio percentage, maximum depth, stock bounding envelope, live XYZ readout, active feedrate, spindle and tool states, and material removal rate in cubic centimeters per minute. These values update as you edit the program or scrub through passes.

### Can I use the 3D CNC G-Code Toolpath Simulator for client work or a commercial product page?
The 3D CNC G-Code Toolpath Simulator is a Pro template, so commercial and client use requires Pro. Pro members see the full prompt and get the source code of the demos. The DESIGN.md is free for personal, non-commercial use under CC BY-NC 4.0, and the template brief, stack and variables are public on the page.

### How do I build a 3D CNC G-Code toolpath simulator website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-cnc-g-code-toolpath-simulator, replace [BRAND], [PART_NAME], [MACHINE_MODE] and [UNITS_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D CNC G-Code Toolpath Simulator website template demo?
The MillTrace CAM — Billet Impeller Pocket case was built by GLM-5.4 in ZCode. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D CNC G-Code Toolpath Simulator website template use?
3D CNC G-Code Toolpath Simulator is a single-page website template tailored for showcasing work and teaching & explaining, built with React, Tailwind CSS and Three.js and 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D CNC G-Code Toolpath Simulator website template free to use?
3D CNC G-Code Toolpath Simulator is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D CNC G-Code Toolpath Simulator website template work on mobile?
Yes. Every 3D CNC G-Code Toolpath Simulator build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D CNC G-Code Toolpath Simulator on VibeFather](https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
