# 3D Floorplan & Interior Studio <sup>PRO</sup>

> Dual-synchronized 2D CAD floorplan editor and Three.js 3D interior walkthrough studio with solar shadows, BOM and SVG/PNG export.

<a href="https://vibefather.ai/templates/3d-floorplan-interior-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-floorplan-interior-studio/691f5c17-9e02-4220-a583-ece986e4aa80/webp.1760608c6a.webp" width="100%" alt="3D Floorplan &amp; Interior Studio — 2D CAD &amp; 3D Architectural Interior Planner built by MiniMax M4 and Claude Fable 5.2"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-floorplan-interior-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A flagship browser-native architectural floorplan and interior design studio combining an interactive 2D orthographic CAD drafting board with a live synchronized Three.js 3D architectural renderer. Opens pre-furnished with a sunlit multi-room loft so visitors immediately orbit the extruded 3D cutaway, scrub solar time-of-day shadows across oak and travertine surfaces, drag or snap 24 procedural furniture and architectural fixture blocks in 2D or 3D, switch between four curated interior palettes, review live room areas and material BOM cost estimates, and export crisp 2D blueprint SVGs, 3D studio renders, or printable specification sheets completely offline.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [Visual Generator](../../types/visual-asset.md) |
| Style | [Editorial](../../styles/editorial.md), [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md) |
| Effects | Drag & Physics, 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Fable 5.2](../../models/claude-fable-5-2.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-floorplan-interior-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-floorplan-interior-studio?case=691f5c17-9e02-4220-a583-ece986e4aa80&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-floorplan-interior-studio/691f5c17-9e02-4220-a583-ece986e4aa80/shot_desktop.c677cfe88f.webp" width="100%" alt="3D Floorplan &amp; Interior Studio — Kanso Spatial — Kyoto Timber Residence, built by MiniMax M4 in MiniMax Code"></a><br>
<b>Kanso Spatial — Kyoto Timber Residence</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/3d-floorplan-interior-studio?case=691f5c17-9e02-4220-a583-ece986e4aa80&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-floorplan-interior-studio?case=d1811e86-3e45-452c-be41-e3c8dffbfc68&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-floorplan-interior-studio/d1811e86-3e45-452c-be41-e3c8dffbfc68/shot_desktop.e0df01f049.webp" width="100%" alt="3D Floorplan &amp; Interior Studio — Planform — Nordic Sunlit Loft, built by Claude Fable 5.2 in Claude Code"></a><br>
<b>Planform — Nordic Sunlit Loft</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Fable 5.2 in Claude Code · <a href="https://vibefather.ai/templates/3d-floorplan-interior-studio?case=d1811e86-3e45-452c-be41-e3c8dffbfc68&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio brand name | Planform |
| `[PROJECT_TITLE]` | Default project name | Nordic Sunlit Loft |
| `[UNIT_SYSTEM]` | Default unit label | Metric (m / m²) |
| `[CURRENCY]` | BOM currency code | USD |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-floorplan-interior-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An interior design studio: set BRAND to your practice, PROJECT_TITLE to a real residence, and swap the furniture catalog costs for your own supplier prices in CURRENCY.
- A residential architect: keep the 2D blueprint and dimension chains as the main view, and replace the room presets with your own apartment layouts and wall thicknesses.
- A furniture retailer: fill the 24-item catalog with your products, their dimensions and BOM costs, so customers drag real pieces into the loft and see a priced list.
- A homeowner planning a renovation: set UNIT_SYSTEM to your local units, load your own floorplan as the starting preset, and use the printable spec sheet to brief contractors.

## FAQ

### What can I actually do in the 3D Floorplan & Interior Studio template?
The 3D Floorplan & Interior Studio template is a browser-based spatial workbench. It opens with a furnished multi-room loft and lets you switch between Split View, Full 3D Walkthrough and Full 2D Blueprint Drafting. You drag, snap, rotate, duplicate and delete 24 furniture and fixture blocks, scrub solar hour from 07:00 to 20:00 to move cast shadows, switch four material schemes, read live room areas and a material BOM, and export SVG blueprints, PNG renders, JSON project files and printable spec sheets.

### How do I change the brand, project name, units and currency in the 3D Floorplan & Interior Studio?
The 3D Floorplan & Interior Studio template keeps its content in one central content file, so you edit four variables there: BRAND sets the studio name, PROJECT_TITLE sets the loaded floorplan name, UNIT_SYSTEM sets the dimension label such as Metric (m / m²), and CURRENCY sets the code used by the material and furniture estimator. Change those values and rewrite the headlines, labels and paragraphs that mention them to match, keeping the same length and tone.

### Can I use the 3D Floorplan & Interior Studio template for client work or a design studio website?
Yes, with Pro. The 3D Floorplan & Interior Studio template is a Pro template: its brief, stack and variables are public, the full prompt is available to Pro members, and the source code of the demos comes with Pro. Commercial and client use needs Pro, including a studio site, a homeowner-facing renovation planner or a furniture retailer's room configurator. Free prompts and every DESIGN.md are licensed for personal, non-commercial use only.

### Does the floorplan editor and 3D walkthrough work offline and without a backend?
The 3D Floorplan & Interior Studio template runs entirely in the browser with no backend, server code or external APIs, so the editor works offline once loaded. Its exports are generated locally: a standalone 2D architectural blueprint SVG, a high-DPI Three.js studio render PNG, a JSON project file for save and load, and a printable specification and BOM sheet. Projects also persist in the browser through localStorage.

### What should I change first in the 3D Floorplan & Interior Studio template?
Start with the four variables in the content file: BRAND, PROJECT_TITLE, UNIT_SYSTEM and CURRENCY. Then replace the default room presets and the 24-item furniture catalog with your own pieces, sizes, heights and costs, and adjust the four material schemes so the palette matches your studio. Finally rewrite the section copy for your project and check the layout at desktop and phone widths.

### How do I build a 3D floorplan & interior studio website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-floorplan-interior-studio, replace [BRAND], [PROJECT_TITLE], [UNIT_SYSTEM] and [CURRENCY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Floorplan & Interior Studio website template demo?
The Kanso Spatial — Kyoto Timber Residence case was built by MiniMax M4 in MiniMax Code; the Planform — Nordic Sunlit Loft case was built by Claude Fable 5.2 in Claude Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Floorplan & Interior Studio website template use?
3D Floorplan & Interior Studio is a single-page website template tailored for showcasing work and selling online, built with React, Tailwind CSS and Three.js and drag & physics, 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Floorplan & Interior Studio website template free to use?
3D Floorplan & Interior Studio is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Floorplan & Interior Studio website template work on mobile?
Yes. Every 3D Floorplan & Interior Studio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [3D Floorplan & Interior Studio on VibeFather](https://vibefather.ai/templates/3d-floorplan-interior-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
