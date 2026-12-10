# 3D Topographic Route Planner <sup>PRO</sup>

> Sunlit 3D displaced elevation terrain and trail planner with contour shaders, live elevation profile, sun shadows and PNG export.

<a href="https://vibefather.ai/templates/3d-topographic-route-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-topographic-route-planner/9a43498c-9102-4b4b-abbe-e3c6ff751cb5/webp.97797d0aa2.webp" width="100%" alt="3D Topographic Route Planner — Interactive 3D Terrain &amp; Trail Route Map built by Claude Fable 5.2"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-topographic-route-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A sunlit Swiss-cartography Three.js 3D topographic terrain and outdoor route planner built for trail runners, alpine hikers, bikepackers, and outdoor platforms. Explore four procedural high-resolution 3D mountain massifs with razor-sharp contour bands and optional slope-grade heatmaps, place or reorder route waypoints directly draped across the 3D ridgelines, scrub a synchronized SVG elevation profile linked to a glowing 3D trail beacon, slide solar time-of-day shadows from Dawn to Night Contour, and export crisp high-DPI 3D topographic route posters (PNG) or real GPX route files offline.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Interactive Explainer](../../types/explainer.md), [Dashboard](../../types/dashboard.md) |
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

- A trail-running club: set [BRAND] to the club name, [ROUTE_NAME] to your weekly loop and [REGION_TITLE] to your local massif, then swap the pace presets for your members' typical splits.
- An outdoor gear brand: keep the 3D terrain and contour shaders, change [BRAND] and [ROUTE_NAME] to a product-test route, and use the PNG poster export for campaign assets.
- A mapping startup: set [BASE_ELEVATION_M] to your valley altitude, replace the four procedural massifs with your own region metadata, and link the GPX export to your download page.
- An alpine hiking guide: set [ROUTE_NAME] to a guided traverse, [REGION_TITLE] to the range you cover, and rewrite the telemetry copy to describe difficulty and seasonal conditions.

## FAQ

### What can I actually do on the 3D Topographic Route Planner page?
The 3D Topographic Route Planner is a single interactive workspace. You orbit a procedural 3D displaced elevation massif, click the terrain to add or undo waypoints draped onto the ridgelines, scrub the bottom SVG elevation profile to move a glowing 3D trail beacon, switch between four mountain regions, slide sun shadows from Dawn to Night Contour, and export a high-DPI route poster PNG or a GPX file offline.

### How do I change the brand, route name and starting elevation in the prompt?
The 3D Topographic Route Planner prompt uses four variables: [BRAND] for your mapping brand, [ROUTE_NAME] for the featured trail, [REGION_TITLE] for the primary massif label and [BASE_ELEVATION_M] for the trailhead altitude. Replace them with your own values, then rewrite every headline, paragraph and label that referenced the defaults so the copy matches your route and region.

### Can the 3D Topographic Route Planner export a GPX file I can load into a watch or phone?
Yes. The 3D Topographic Route Planner generates a valid downloadable GPX XML file from the waypoints you place on the 3D terrain, and it works offline without a backend or external API. You can also export a high-DPI 3D topographic route poster PNG that combines the terrain snapshot, elevation profile and route metrics header for sharing or printing.

### What do the live route metrics show while I plan a trail?
The 3D Topographic Route Planner displays live distance, ascent, descent, steepest grade and estimated time as you add or reorder waypoints. Estimated time follows pace presets for Trail Run, Fast Hike and Alpine Trek, and the elevation profile stays synchronized with the glowing 3D beacon so you can see exactly where each climb and descent falls on the route.

### Can I use the 3D Topographic Route Planner for a client project or outdoor gear brand?
The 3D Topographic Route Planner is a Pro template. Commercial and client use requires Pro, which also gives you the full prompt and the source code of the demos. The brief, stack and variables are public, so you can review the structure before deciding, and the generated site is plain static files you can host anywhere.

### How do I build a 3D topographic route planner website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-topographic-route-planner, replace [BRAND], [ROUTE_NAME], [REGION_TITLE] and [BASE_ELEVATION_M] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Topographic Route Planner website template demo?
The CairnTopo — Valora Alpine Traverse case was built by Claude Fable 5.2 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Topographic Route Planner website template use?
3D Topographic Route Planner is a single-page website template tailored for teaching & explaining and data & metrics, built with Three.js, Tailwind CSS and React and generative / canvas, 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Topographic Route Planner website template free to use?
3D Topographic Route Planner is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Topographic Route Planner website template work on mobile?
Yes. Every 3D Topographic Route Planner build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D Topographic Route Planner on VibeFather](https://vibefather.ai/templates/3d-topographic-route-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
