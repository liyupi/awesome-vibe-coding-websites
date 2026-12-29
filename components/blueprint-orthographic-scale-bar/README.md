# Blueprint Orthographic Scale Bar

> Cyanotype architectural scale-bar and draggable caliper widget with four orthographic ratios, mm/ft toggle, and drafting clicks.

<a href="https://vibefather.ai/components/blueprint-orthographic-scale-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/blueprint-orthographic-scale-bar/f74d6e18-7059-4879-8fa1-154b0bd88c9c/webp.b49e95e709.webp" width="100%" alt="Blueprint Orthographic Scale Bar — Cyanotype Architectural Scale &amp; Caliper UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/blueprint-orthographic-scale-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Blueprint Orthographic Scale Bar is a precision cyanotype architectural measurement component presented centered on a pure Prussian blue studio canvas with zero surrounding application toolbars, marketing copy, or footers. Modeled after classic orthographic engineering plates, the crisp 1px chalk-white drafting frame combines a selectable orthographic ratio selector — 1:20, 1:50, 1:100, and 1:250 — with a live Metric and Imperial unit toggle that displays synchronized millimeter and feet readouts such as 4,200 mm and 13.78 ft with strict mathematical accuracy. At the center of the drafting plate lies an original technical pavilion floorplan rendered over a calibrated 1px blueprint coordinate grid, complete with structural wall sections, glazing mullions, an architectural door-swing arc, and north-arrow registration ticks. Visitors can drag the luminous white vertical caliper cursor smoothly across the floorplan rail, click anywhere along the precision ruler track, use keyboard arrow keys, or tap architectural snap-bay markers to measure spans in real time while a crisp double-headed dimension arrow and tabular readout badge track the exact distance. Switching scale ratios instantly recalibrates the subdivided graphical scale bar and live span geometry, accompanied by crisp mechanical drafting click audio synthesized purely in Web Audio. Built in React, TypeScript, and Tailwind CSS with self-hosted Space Grotesk, IBM Plex Sans, and IBM Plex Mono fonts, it neatly tucks Mute, Controls, and a copyable shadcn and Tailwind React TypeScript snippet into a collapsed bottom-right corner pill carrying data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Blueprint, Architectural, Dark |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/blueprint-orthographic-scale-bar.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/blueprint-orthographic-scale-bar?case=f74d6e18-7059-4879-8fa1-154b0bd88c9c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/blueprint-orthographic-scale-bar/f74d6e18-7059-4879-8fa1-154b0bd88c9c/shot_desktop.25f97de93c.webp" width="100%" alt="Blueprint Orthographic Scale Bar — Architectural floorplan scale caliper, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Architectural floorplan scale caliper</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/blueprint-orthographic-scale-bar?case=f74d6e18-7059-4879-8fa1-154b0bd88c9c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/blueprint-orthographic-scale-bar.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add blueprint-orthographic-scale-bar`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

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

### How do I install or reuse the Blueprint Orthographic Scale Bar UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/blueprint-orthographic-scale-bar.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add blueprint-orthographic-scale-bar) and replace [BRAND], [SHEET_TITLE], [SHEET_CODE] and [DATUM_LABEL] inside Claude Code, Cursor, or Codex.

### Does Blueprint Orthographic Scale Bar work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Blueprint Orthographic Scale Bar includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Blueprint Orthographic Scale Bar in personal and commercial projects?
Blueprint Orthographic Scale Bar's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Blueprint Orthographic Scale Bar on VibeFather](https://vibefather.ai/components/blueprint-orthographic-scale-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
