# 3D Topographic Route Planner <sup>PRO</sup>

> Sunlit 3D displaced elevation terrain and trail planner with contour shaders, live elevation profile, sun shadows and PNG export.

<a href="https://vibefather.ai/templates/3d-topographic-route-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-topographic-route-planner/9a43498c-9102-4b4b-abbe-e3c6ff751cb5/webp.97797d0aa2.webp" width="100%" alt="3D Topographic Route Planner — Interactive 3D Terrain &amp; Trail Route Map built by Claude Fable 5.2"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-topographic-route-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A sunlit Swiss-cartography Three.js 3D topographic terrain and outdoor route planner built for trail runners, alpine hikers, bikepackers, and outdoor platforms. Explore four procedural high-resolution 3D mountain massifs with razor-sharp contour bands and optional slope-grade heatmaps, place or reorder route waypoints directly draped across the 3D ridgelines, scrub a synchronized SVG elevation profile linked to a glowing 3D trail beacon, slide solar time-of-day shadows from Dawn to Night Contour, and export crisp high-DPI 3D topographic route posters (PNG) or real GPX route files offline.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Dashboard](../../types/dashboard.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Editorial](../../styles/editorial.md), [Swiss](../../styles/swiss.md) |
| Effects | Generative / Canvas, 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Fable 5.2](../../models/claude-fable-5-2.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-topographic-route-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-topographic-route-planner?case=9a43498c-9102-4b4b-abbe-e3c6ff751cb5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-topographic-route-planner/9a43498c-9102-4b4b-abbe-e3c6ff751cb5/shot_desktop.899345bfda.webp" width="100%" alt="3D Topographic Route Planner — CairnTopo — Valora Alpine Traverse, built by Claude Fable 5.2 in Claude Code"></a><br>
<b>CairnTopo — Valora Alpine Traverse</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Fable 5.2 in Claude Code · <a href="https://vibefather.ai/templates/3d-topographic-route-planner?case=9a43498c-9102-4b4b-abbe-e3c6ff751cb5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Mapping app brand | CairnTopo |
| `[ROUTE_NAME]` | Default featured trail route | Valora Alpine Traverse |
| `[REGION_TITLE]` | Primary terrain massif name | Valora Massif |
| `[BASE_ELEVATION_M]` | Valley base elevation label | 1,180m |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-topographic-route-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A trail running club: set BRAND to the club name, ROUTE_NAME to your weekly ridge loop, and use the Trail Run pace preset for estimated times.
- An alpine hiking guide: set REGION_TITLE to your local massif, load your guided route waypoints, and export the PNG poster as a trip handout.
- A bikepacking gear brand: set BRAND to your label, feature a test route across the High Desert Mesa region, and point the GPX export at your route library.
- A mapping startup: keep the four procedural regions, rename each to your coverage areas, and use the slope heatmap to show steep terrain in your launch demo.

## FAQ

### What can people actually do on the 3D Topographic Route Planner template?
The 3D Topographic Route Planner is an interactive Three.js terrain workspace where visitors orbit a displaced 3D mountain massif, click the mesh to append or undo waypoints, and scrub a synchronized SVG elevation profile to glide a glowing trail beacon. It shows distance, ascent, descent, steepest grade and estimated time, switches between four procedural regions, moves sun shadows from Dawn to Night Contour, and exports a high-DPI route poster PNG or a GPX file.

### How do I change the brand name, route and region on the 3D Topographic Route Planner?
Every editable value sits in the template's content file. Set BRAND to your mapping brand, ROUTE_NAME to your featured trail, REGION_TITLE to your massif label and BASE_ELEVATION_M to your trailhead altitude. The default values are CairnTopo, Valora Alpine Traverse, Valora Massif and 1,180m. Once you change them, rewrite the headlines, paragraphs and labels in the same tone so the Swiss cartography voice stays consistent.

### Can I use the 3D Topographic Route Planner for a client project or an outdoor gear brand?
Commercial and client use of the 3D Topographic Route Planner needs Pro. Pro members see the full prompt, the brief, stack and variables, and get the demo source code. Free prompts and every DESIGN.md are licensed CC BY-NC 4.0 for personal, non-commercial use only. A trail running club, bikepacking outfitter or mapping startup that wants the terrain workspace on its own domain should work from the Pro version.

### Does the 3D Topographic Route Planner export GPX files and route posters?
Yes. The 3D Topographic Route Planner exports a valid downloadable GPX XML file so the waypoints you clicked can open in outdoor route tools, and it renders a high-DPI 3D route poster PNG that combines the terrain snapshot, the elevation profile and the route metrics header. Both exports run offline in the browser with no backend, no external APIs and no server code, so the site can be hosted as static files.

### What should I check first after building the 3D Topographic Route Planner with an AI agent?
Open the live demo and test the terrain interaction first: click to add waypoints, undo them, reorder the route and confirm the waypoints drape on the ridgelines. Then scrub the elevation profile and check the 3D beacon follows. Move the solar slider through Dawn, Alpine Noon, Golden Hour and Night Contour, switch all four regions, and run both the PNG and GPX exports. On a phone, confirm the orbit controls and the profile scrub still respond to touch.

### How do I build a 3D topographic route planner website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-topographic-route-planner, replace [BRAND], [ROUTE_NAME], [REGION_TITLE] and [BASE_ELEVATION_M] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Topographic Route Planner website template demo?
The CairnTopo — Valora Alpine Traverse case was built by Claude Fable 5.2 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Topographic Route Planner website template use?
3D Topographic Route Planner is a single-page website template tailored for teaching & explaining and data & metrics, built with React, Tailwind CSS and Three.js and generative / canvas, 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Topographic Route Planner website template free to use?
3D Topographic Route Planner is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Topographic Route Planner website template work on mobile?
Yes. Every 3D Topographic Route Planner build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D Topographic Route Planner on VibeFather](https://vibefather.ai/templates/3d-topographic-route-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
