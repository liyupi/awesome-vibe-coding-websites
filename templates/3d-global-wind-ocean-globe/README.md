# 3D Global Wind & Ocean Globe <sup>PRO</sup>

> Interactive Three.js 3D planetary globe visualizing live animated jet streams, ocean currents, thermal anomalies and ocean buoys.

<a href="https://vibefather.ai/templates/3d-global-wind-ocean-globe?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-global-wind-ocean-globe/e8b42974-ff43-479f-85fc-d656be39a595/webp.7318e185b1.webp" width="100%" alt="3D Global Wind &amp; Ocean Globe — Interactive 3D Earth Wind &amp; Current Globe built by Claude Fable 5.2"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-global-wind-ocean-globe?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A museum-grade Three.js interactive 3D planetary atmosphere and oceanography observatory set in deep abyssal marine darkness lit by bioluminescent teal, thermal coral, and solar gold streamlines. Orbit a procedural 3D Earth globe featuring continental relief, bathymetry contours, and a luminous atmospheric Fresnel rim shader wrapped in thousands of smooth GPU-friendly animated flow particles. Switch live climate layers (Global Jet Streams, Ocean Thermohaline Currents, Sea-Surface Thermal Anomaly, Tropical Storm Tracks), scrub atmospheric pressure altitude from Surface (1000 hPa) to Upper Jet Stream (250 hPa), click 8 glowing 3D telemetry buoys positioned across Earth's ocean basins to inspect real-time metrics and SVG trend sparklines, and export high-DPI planetary snapshots offline.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Interactive Explainer](../../types/explainer.md), [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md) |
| Effects | Generative / Canvas, 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Fable 5.2](../../models/claude-fable-5-2.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-global-wind-ocean-globe?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-global-wind-ocean-globe?case=e8b42974-ff43-479f-85fc-d656be39a595&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-global-wind-ocean-globe/e8b42974-ff43-479f-85fc-d656be39a595/shot_desktop.d3acfff241.webp" width="100%" alt="3D Global Wind &amp; Ocean Globe — Pelagic Atlas — Planetary Flow Observatory, built by Claude Fable 5.2 in Claude Code"></a><br>
<b>Pelagic Atlas — Planetary Flow Observatory</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Fable 5.2 in Claude Code · <a href="https://vibefather.ai/templates/3d-global-wind-ocean-globe?case=e8b42974-ff43-479f-85fc-d656be39a595&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Observatory platform name | Pelagic Atlas |
| `[MISSION_LABEL]` | Simulation header badge | Global Circulation Observatory |
| `[OBSERVATORY_CITY]` | Research hub city | Reykjavik |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-global-wind-ocean-globe?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A climate-tech startup: set [BRAND] to your platform, point the eight buoys at your own sensor locations and rewrite the layer labels for the datasets you publish.
- A science museum kiosk: raise the globe scale for a large touchscreen, keep the jet stream and thermohaline layers and simplify the buoy readouts to two metrics.
- A university oceanography course: use [MISSION_LABEL] as the module title, relabel the four layers as lessons and populate the sparklines with your teaching dataset.
- An interactive data journalist: set [OBSERVATORY_CITY] to your newsroom, replace the storm track layer with your region's season and export snapshots for article headers.

## FAQ

### What can I actually change in the 3D Global Wind & Ocean Globe template?
The 3D Global Wind & Ocean Globe template keeps its brand settings in one content file: [BRAND], [MISSION_LABEL] and [OBSERVATORY_CITY]. The same file holds the four climate layers, the atmospheric pressure levels and the eight telemetry stations with their coordinates, wind vectors, sea-surface temperatures and trend series. Rewrite the headlines and station readouts for your own observatory, then leave the globe, shaders and motion untouched.

### How do the clickable ocean buoys and their trend sparklines work?
Eight glowing 3D telemetry buoys sit at real latitude and longitude coordinates across Earth's ocean basins. Clicking a buoy opens a local readout with wind vector, sea-surface temperature and pressure values plus an SVG trend sparkline drawn from a twelve-point series. All station data lives in the content file, so you can replace the numbers and labels with your own datasets without editing the 3D scene.

### Can I use the 3D Global Wind & Ocean Globe for a client project or a commercial climate site?
The 3D Global Wind & Ocean Globe is a Pro template, so commercial and client use requires Pro. Pro members see the brief, stack and variables publicly and get the full prompt plus the source code of the demos. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only.

### How do I export the planetary telemetry snapshot and does it need a server?
The 3D Global Wind & Ocean Globe exports a 2x high-DPI Planetary Telemetry Snapshot PNG entirely offline. The export combines the live globe canvas capture, the active layer legend scale and the selected buoy readout, and credits [OBSERVATORY_CITY]. The build produces static files with no backend, no server code and no external APIs, so you can host the output anywhere that serves static assets.

### Which AI coding tools can build a Three.js globe site like this from the prompt?
The published demo of the 3D Global Wind & Ocean Globe was built in Claude Code with Claude Fable 5.2. The prompt is written for any AI coding agent that can run a Vite, React and Three.js project, including Codex, Cursor, GitHub Copilot, Windsurf and Gemini CLI. VibeFather's model comparison pages show how different agents handle template prompts.

### How do I build a 3D global wind & ocean globe website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-global-wind-ocean-globe, replace [BRAND], [MISSION_LABEL] and [OBSERVATORY_CITY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Global Wind & Ocean Globe website template demo?
The Pelagic Atlas — Planetary Flow Observatory case was built by Claude Fable 5.2 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Global Wind & Ocean Globe website template use?
3D Global Wind & Ocean Globe is a single-page website template tailored for teaching & explaining and data & metrics, built with Three.js, Tailwind CSS and React and generative / canvas, 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Global Wind & Ocean Globe website template free to use?
3D Global Wind & Ocean Globe is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Global Wind & Ocean Globe website template work on mobile?
Yes. Every 3D Global Wind & Ocean Globe build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D Global Wind & Ocean Globe on VibeFather](https://vibefather.ai/templates/3d-global-wind-ocean-globe?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
