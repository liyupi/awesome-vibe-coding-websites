# Pathfinding Algorithms Visualizer

> Interactive grid, hex, maze, and city-road pathfinding lab comparing BFS, Dijkstra, Greedy Best-First, and A* with live pseudocode.

<a href="https://vibefather.ai/templates/pathfinding-algorithms-visualizer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/pathfinding-algorithms-visualizer/9a20a83b-3e97-4a7a-bbf4-31e9cd6ca3b2/webp.19a079c484.webp" width="100%" alt="Pathfinding Algorithms Visualizer — Interactive Pathfinding Algorithms Visualizer built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/pathfinding-algorithms-visualizer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

An interactive computer-science monograph and sandbox showing how maps and games find shortest paths. Paint Walls, Mud (cost 3), and Water (cost 6), toggle between Square Grid and Hex Grid, drag Start and Goal pins, and run BFS, Dijkstra, Greedy Best-First, and A* individually or side-by-side with step controls, frontier teal (#2BB3A3) and visited lavender (#B9A7FF) heatmaps, glowing orange paths (#FF7A1A), live explored-node and path-cost counters, and live line-highlighted pseudocode. Includes dedicated views for Heuristics Compared (Manhattan, Euclidean, Chebyshev), a Recursive Maze Generator, and Weighted Routing on a Code-Drawn City Road Map.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Interactive Explainer](../../types/explainer.md), [Tool](../../types/tool.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md), [Clean](../../styles/clean.md) |
| Effects | Interactive Canvas, Micro-interactions |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/pathfinding-algorithms-visualizer?case=9a20a83b-3e97-4a7a-bbf4-31e9cd6ca3b2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/pathfinding-algorithms-visualizer/9a20a83b-3e97-4a7a-bbf4-31e9cd6ca3b2/shot_desktop.59b70f2857.webp" width="100%" alt="Pathfinding Algorithms Visualizer — RouteLogic Studio (Heuristic Explorer), built by GPT-6.2 Sol in Codex"></a><br>
<b>RouteLogic Studio (Heuristic Explorer)</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/pathfinding-algorithms-visualizer?case=9a20a83b-3e97-4a7a-bbf4-31e9cd6ca3b2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/pathfinding-algorithms-visualizer?case=e1271149-f631-4fa3-bd29-ac3429803200&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/pathfinding-algorithms-visualizer/e1271149-f631-4fa3-bd29-ac3429803200/shot_desktop.8cbd8f9bac.webp" width="100%" alt="Pathfinding Algorithms Visualizer — GraphCraft Lab (Square &amp; Hex Edition), built by Gemini 4 Neon in Antigravity"></a><br>
<b>GraphCraft Lab (Square &amp; Hex Edition)</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/pathfinding-algorithms-visualizer?case=e1271149-f631-4fa3-bd29-ac3429803200&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Lab Name | GraphCraft Lab |
| `[SUBTITLE]` | Subtitle | How Maps & Games Find the Shortest Route |
| `[CITY_NAME]` | Fictional City Map Name | Northbridge |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add pathfinding-algorithms-visualizer` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A university algorithms course: set [BRAND] to your module name, [SUBTITLE] to the topic, and rewrite the sandbox explainer text to match your lecture notes on BFS and A*.
- A game development studio: keep the hex grid sandbox and maze generator, set [BRAND] to your studio, and use the weighted terrain brushes to show how your NPC navigation handles mud and water costs.
- A coding bootcamp: set [BRAND] to the cohort name and [SUBTITLE] to the week's topic, then use the heuristics view to walk students through Manhattan versus Euclidean distance tradeoffs.
- A logistics demo: set [CITY_NAME] to your fictional depot town, rename the city tab to fleet routing, and use the congestion toggle to show how bridge delays change A* versus Dijkstra routes.

## FAQ

### What can I change first in the Pathfinding Algorithms Visualizer template to make it my own?
Start with the three variables: set [BRAND] to your lab or course name, [SUBTITLE] to the line under the header, and [CITY_NAME] to the fictional city used on the road map tab. All copy sits in one content file keyed by section, so you can rewrite the sandbox, heuristics, maze and city text without touching the components.

### How does the Pathfinding Algorithms Visualizer compare BFS, Dijkstra, Greedy Best-First and A* side by side?
The sandbox view has a Side-by-Side Comparison mode that runs two algorithms in lockstep on the exact same map. You paint walls, Mud at cost 3 and Water at cost 6, drag the Start and Goal pins, then step or play both runs while the live Nodes Explored, Frontier Size and Path Cost counters and the line-highlighted pseudocode update together.

### Is there a free interactive tool for teaching pathfinding algorithms like A* and Dijkstra?
The Pathfinding Algorithms Visualizer on VibeFather is a free template you can build with an AI coding agent. It includes the grid and hex sandbox, a heuristics comparison view for Manhattan, Euclidean and Chebyshev distance, a recursive maze generator and a code-drawn city road map. Free prompts and DESIGN.md files are licensed for personal, non-commercial use.

### How do I add my own city map to the weighted routing view?
Set [CITY_NAME] to the fictional city you want, then redraw the procedural SVG road network in the city view so its intersections, avenues and bridges match your layout. The city tab keeps clickable intersections, a bridge congestion toggle at 3x travel weight and live A* versus Dijkstra route totals, so the new map plugs straight into the same routing logic.

### Can I use the Pathfinding Algorithms Visualizer template in a classroom or a course?
Yes, for personal, non-commercial teaching you can use the free prompt as it is. The template is written for computer science students, game developers and algorithm educators, with a sandbox, heuristic explorer, maze generator and city routing view. Commercial or client use, such as a paid course platform, needs a VibeFather Pro license.

### How do I build a pathfinding algorithms visualizer website template with AI?
Copy the prompt from this page or run npx vibefather add pathfinding-algorithms-visualizer, replace [BRAND], [SUBTITLE] and [CITY_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Pathfinding Algorithms Visualizer website template demo?
The RouteLogic Studio (Heuristic Explorer) case was built by GPT-6.2 Sol in Codex; the GraphCraft Lab (Square & Hex Edition) case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Pathfinding Algorithms Visualizer website template use?
Pathfinding Algorithms Visualizer is a 4-page website template tailored for teaching & explaining and showcasing work, built with React, Tailwind CSS and Typescript and interactive canvas and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Pathfinding Algorithms Visualizer website template for a client or a business?
The Pathfinding Algorithms Visualizer website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Pathfinding Algorithms Visualizer website template work on mobile?
Yes. Every Pathfinding Algorithms Visualizer build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Pathfinding Algorithms Visualizer on VibeFather](https://vibefather.ai/templates/pathfinding-algorithms-visualizer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
