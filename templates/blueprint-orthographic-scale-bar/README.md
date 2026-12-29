# Blueprint Orthographic Scale Bar

> Cyanotype architectural scale-bar and draggable caliper widget with four orthographic ratios, mm/ft toggle, and drafting clicks.

<a href="https://vibefather.ai/templates/blueprint-orthographic-scale-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/blueprint-orthographic-scale-bar/f74d6e18-7059-4879-8fa1-154b0bd88c9c/webp.b49e95e709.webp" width="100%" alt="Blueprint Orthographic Scale Bar — Cyanotype Architectural Scale &amp; Caliper UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/blueprint-orthographic-scale-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Blueprint Orthographic Scale Bar is a precision cyanotype architectural measurement component presented centered on a pure Prussian blue studio canvas with zero surrounding application toolbars, marketing copy, or footers. Modeled after classic orthographic engineering plates, the crisp 1px chalk-white drafting frame combines a selectable orthographic ratio selector — 1:20, 1:50, 1:100, and 1:250 — with a live Metric and Imperial unit toggle that displays synchronized millimeter and feet readouts such as 4,200 mm and 13.78 ft with strict mathematical accuracy. At the center of the drafting plate lies an original technical pavilion floorplan rendered over a calibrated 1px blueprint coordinate grid, complete with structural wall sections, glazing mullions, an architectural door-swing arc, and north-arrow registration ticks. Visitors can drag the luminous white vertical caliper cursor smoothly across the floorplan rail, click anywhere along the precision ruler track, use keyboard arrow keys, or tap architectural snap-bay markers to measure spans in real time while a crisp double-headed dimension arrow and tabular readout badge track the exact distance. Switching scale ratios instantly recalibrates the subdivided graphical scale bar and live span geometry, accompanied by crisp mechanical drafting click audio synthesized purely in Web Audio. Built in React, TypeScript, and Tailwind CSS with self-hosted Space Grotesk, IBM Plex Sans, and IBM Plex Mono fonts, it neatly tucks Mute, Controls, and a copyable shadcn and Tailwind React TypeScript snippet into a collapsed bottom-right corner pill carrying data-vf-stage-chrome.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Visual Generator](../../types/visual-asset.md), [Dashboard](../../types/dashboard.md) |
| Style | Blueprint, [Architectural](../../styles/architectural.md), [Dark](../../styles/dark.md) |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/blueprint-orthographic-scale-bar?case=f74d6e18-7059-4879-8fa1-154b0bd88c9c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/blueprint-orthographic-scale-bar/f74d6e18-7059-4879-8fa1-154b0bd88c9c/shot_desktop.25f97de93c.webp" width="100%" alt="Blueprint Orthographic Scale Bar — Architectural floorplan scale caliper, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Architectural floorplan scale caliper</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/blueprint-orthographic-scale-bar?case=f74d6e18-7059-4879-8fa1-154b0bd88c9c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Architectural Practice Name | Vektor Drafting Studio |
| `[SHEET_TITLE]` | Drafting Plate Heading | PAVILION PLAN · ORTHOGRAPHIC |
| `[SHEET_CODE]` | Drawing Index Stamp | SHEET A-104 · GRID 01 |
| `[DATUM_LABEL]` | Live Span Readout Eyebrow | MEASURED SPAN |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add blueprint-orthographic-scale-bar` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An architecture studio's site: set the brand to your practice, change the sheet title to your own plan name, and swap the pavilion drawing for a project floorplan.
- A CAD or BIM tool's marketing page: keep the caliper widget, change the datum label to your feature name, and point the sheet code at your product release.
- An engineering teaching module: set the sheet title to the lesson topic and use the four ratio pills to show students how span readouts rescale.
- A design portfolio for a draftsman: replace the pavilion with one of your own drawings and set the brand and sheet code to your studio and project number.

## FAQ

### How do I change the architectural scale ratios or units on the Blueprint Orthographic Scale Bar?
The Blueprint Orthographic Scale Bar template ships with four ratio pills (1:20, 1:50, 1:100, 1:250) and a Metric/Imperial toggle that switches between millimeter and feet readouts. The ratios and the default 1:50 starting state are set in the scale math module, and the unit labels live in the content file, so you can edit either without touching the caliper drag logic or the floorplan drawing.

### How do I replace the sample pavilion floorplan with my own drawing in the Blueprint Orthographic Scale Bar?
The Blueprint Orthographic Scale Bar template renders its floorplan as a single vector drawing inside the drafting plate, with walls, glazing mullions, a door swing arc, column bays and a north arrow. Swap that drawing for your own plan, keep the horizontal datum axis and the caliper track aligned to the same left and right edges, and the live span readout will keep measuring correctly across all four ratios.

### Is the Blueprint Orthographic Scale Bar template free to use for a personal project?
The Blueprint Orthographic Scale Bar template is free. Its prompt and the DESIGN.md are licensed CC BY-NC 4.0, which covers personal, non-commercial use. Commercial work, client projects and anything you sell need a Pro membership, which also unlocks the full prompt and the source code of the live demo built with Claude Code.

### What does the Blueprint Orthographic Scale Bar actually measure and how do I read the caliper?
The Blueprint Orthographic Scale Bar template measures a span along a 160 mm drafting rail, scaled by the selected ratio. At 1:50 the default caliper position reads 4,200 mm and 13.78 ft. Drag the white caliper across the floorplan, click the ruler track, use the arrow keys, or tap the Entry Bay, Gallery Span and Full Axis snap buttons to move it and update the readout.

### How do I add the Blueprint Orthographic Scale Bar to my own React project?
The Blueprint Orthographic Scale Bar template includes a collapsed corner pill with a copyable React and Tailwind CSS snippet, so you can paste the measuring widget into an existing project without the surrounding stage. Run the VibeFather add command to pull the template locally, then adjust the brand name, sheet title, sheet code and datum label in the content file to match your studio.

### How do I build a blueprint orthographic scale bar website template with AI?
Copy the prompt from this page or run npx vibefather add blueprint-orthographic-scale-bar, replace [BRAND], [SHEET_TITLE], [SHEET_CODE] and [DATUM_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Blueprint Orthographic Scale Bar website template demo?
The Architectural floorplan scale caliper case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Blueprint Orthographic Scale Bar website template use?
Blueprint Orthographic Scale Bar is a single-page website template tailored for data & metrics and teaching & explaining, built with React and Tailwind CSS and drag & physics, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Blueprint Orthographic Scale Bar website template for a client or a business?
The Blueprint Orthographic Scale Bar website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Blueprint Orthographic Scale Bar website template work on mobile?
Yes. Every Blueprint Orthographic Scale Bar build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Blueprint Orthographic Scale Bar on VibeFather](https://vibefather.ai/templates/blueprint-orthographic-scale-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
