# 3D Parametric Gridshell Stress CAD <sup>PRO</sup>

> Computational Three.js parametric pavilion & live 3D finite-element truss stress/deflection CAD solver with Wind/Snow loads, carbon BOM.

<a href="https://vibefather.ai/templates/3d-parametric-gridshell-stress-cad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-parametric-gridshell-stress-cad/b060281c-3b82-4bd3-a158-fbd5ae68916a/webp.dfa7d92068.webp" width="100%" alt="3D Parametric Gridshell Stress CAD — 3D Parametric Gridshell &amp; FEA Stress CAD built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-parametric-gridshell-stress-cad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A computational architecture and structural engineering workstation built in Three.js and pure TypeScript. Sculpt diagrid vaults, hyperbolic paraboloid saddles, geodesic domes, and cantilevered timber canopies via live parametric geometry controls, then solve real 3D finite-element truss equilibrium under gravity, lateral wind, snow, and point load vectors. Watch axial compression and tension stress heatmaps and amplified structural deflections update at 60fps across steel, glulam timber, aluminum, and CFRP materials—complete with embodied-carbon BOMs, 18-second showcase WebM films, 3D OBJ meshes, and SVG blueprints.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md), [Dashboard](../../types/dashboard.md) |
| Style | [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md), [Terminal](../../styles/terminal.md) |
| Effects | 3D / WebGL, Generative / Canvas, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-parametric-gridshell-stress-cad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-parametric-gridshell-stress-cad?case=b060281c-3b82-4bd3-a158-fbd5ae68916a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-parametric-gridshell-stress-cad/b060281c-3b82-4bd3-a158-fbd5ae68916a/shot_desktop.eab8fbdc88.webp" width="100%" alt="3D Parametric Gridshell Stress CAD — TrussForm — Diagrid Vault FEA Study, built by GPT-6.3 Astra in Codex"></a><br>
<b>TrussForm — Diagrid Vault FEA Study</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-parametric-gridshell-stress-cad?case=b060281c-3b82-4bd3-a158-fbd5ae68916a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[STUDIO_NAME]` | CAD software name | TrussForm |
| `[PAVILION_NAME]` | Default structural model | Diagrid Vault 28m · S355 Steel |
| `[SOLVER_TAG]` | FEA engine badge | 3D Direct-Stiffness FEA · 60fps |
| `[EXPORT_SPEC]` | Export formats badge | OBJ Mesh · Blueprint SVG · WebM |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-parametric-gridshell-stress-cad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A computational design studio: set the studio name to your practice, load your pavilion name and use the stress heatmap and OBJ export as a portfolio piece for competition boards.
- A structural engineering course: keep the four topologies and materials, set the pavilion to a teaching example, and use the load sliders to show students how wind and snow change member forces.
- A timber facade contractor: switch the material to glulam, adjust tube diameter and cladding opacity, and export the SVG blueprint and CSV member forces for early-stage coordination.
- An architecture firm pitching a canopy: start from the cantilevered canopy shell, set span and apex height to the site, and export the 18-second WebM film and PNG render for the client presentation.

## FAQ

### Does the 3D Parametric Gridshell Stress CAD template actually calculate structural forces, or is the heatmap just decoration?
The 3D Parametric Gridshell Stress CAD template runs a real 3D direct-stiffness finite-element truss solver in the browser. It builds the nodal graph from the selected topology, applies gravity, lateral wind, snow and a concentrated apex point load, then solves nodal displacements and axial strut forces. The stress heatmap, deflection values, utilization percentages and L/xxx code checks all come from that solve, not from a fixed visual.

### Can I change the gridshell shape and loads to match my own pavilion project?
Yes. The 3D Parametric Gridshell Stress CAD template exposes parametric sliders for span, apex height, mesh subdivision, curvature and twist, oculus opening, tube diameter and cladding opacity. You can switch between the diagrid vault, hyperbolic paraboloid saddle, geodesic dome and cantilevered canopy, then adjust wind, snow and point load values and watch the stress and deflection results update live.

### What file formats can I export from the 3D Parametric Gridshell Stress CAD template?
The 3D Parametric Gridshell Stress CAD template exports a 3D OBJ structural frame mesh, a dimensioned plan and elevation blueprint in SVG, a finite-element member force CSV, a 2x render PNG and an 18-second WebM stress-test video. These are generated in the browser from the current model and load case, so you can take the geometry and results into other engineering or presentation tools.

### Can I use the 3D Parametric Gridshell Stress CAD template for client work or a structural engineering firm?
The 3D Parametric Gridshell Stress CAD template is a Pro template. Commercial and client use requires Pro, while free templates' prompts and every DESIGN.md are free for personal, non-commercial use. Pro members see the full prompt and get the source code of the demos, which you can rebrand with your own studio name, pavilion name, solver tag and export spec.

### How do I adapt the 3D Parametric Gridshell Stress CAD template for a different material or building type?
The 3D Parametric Gridshell Stress CAD template includes four structural materials: structural steel S355, glulam timber GL28, aluminum 6061-T6 and carbon composite CFRP. Switching material recalculates elastic modulus, yield strength, self-weight, max deflection, utilization, cost and embodied carbon. To change building type, start from the closest of the four topologies and adjust span, height and subdivision before tuning loads.

### How do I build a 3D parametric gridshell stress CAD website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-parametric-gridshell-stress-cad, replace [STUDIO_NAME], [PAVILION_NAME], [SOLVER_TAG] and [EXPORT_SPEC] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Parametric Gridshell Stress CAD website template demo?
The TrussForm — Diagrid Vault FEA Study case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Parametric Gridshell Stress CAD website template use?
3D Parametric Gridshell Stress CAD is a single-page website template tailored for teaching & explaining and showcasing work, built with React, Three.js and Tailwind CSS and 3d / webgl, generative / canvas and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Parametric Gridshell Stress CAD website template free to use?
3D Parametric Gridshell Stress CAD is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Parametric Gridshell Stress CAD website template work on mobile?
Yes. Every 3D Parametric Gridshell Stress CAD build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [3D Parametric Gridshell Stress CAD on VibeFather](https://vibefather.ai/templates/3d-parametric-gridshell-stress-cad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
