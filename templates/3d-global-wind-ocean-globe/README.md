# 3D Global Wind & Ocean Globe <sup>PRO</sup>

> Interactive Three.js 3D planetary globe visualizing live animated jet streams, ocean currents, thermal anomalies and ocean buoys.

<a href="https://vibefather.ai/templates/3d-global-wind-ocean-globe?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-global-wind-ocean-globe/e8b42974-ff43-479f-85fc-d656be39a595/webp.7318e185b1.webp" width="100%" alt="3D Global Wind &amp; Ocean Globe — Interactive 3D Earth Wind &amp; Current Globe built by Claude Fable 5.2"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-global-wind-ocean-globe?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A museum-grade Three.js interactive 3D planetary atmosphere and oceanography observatory set in deep abyssal marine darkness lit by bioluminescent teal, thermal coral, and solar gold streamlines. Orbit a procedural 3D Earth globe featuring continental relief, bathymetry contours, and a luminous atmospheric Fresnel rim shader wrapped in thousands of smooth GPU-friendly animated flow particles. Switch live climate layers (Global Jet Streams, Ocean Thermohaline Currents, Sea-Surface Thermal Anomaly, Tropical Storm Tracks), scrub atmospheric pressure altitude from Surface (1000 hPa) to Upper Jet Stream (250 hPa), click 8 glowing 3D telemetry buoys positioned across Earth's ocean basins to inspect real-time metrics and SVG trend sparklines, and export high-DPI planetary snapshots offline.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Dashboard](../../types/dashboard.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Dark](../../styles/dark.md), [Minimal](../../styles/minimal.md) |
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

- A climate-tech startup: set [BRAND] to your product name, [MISSION_LABEL] to your monitoring focus and move the 8 telemetry buoys over the ocean basins you cover.
- A science museum kiosk: keep the jet stream and thermal anomaly layers, reword the layer descriptions for visitors and set [OBSERVATORY_CITY] to the museum's city.
- An interactive data journalist: use the storm tracks layer for a single story, relabel the stations for the affected coastlines and export snapshots for the article.
- A university oceanography course: rename the four layers to match your syllabus, set [MISSION_LABEL] to the course name and use the buoy readouts as discussion prompts.

## FAQ

### What can visitors actually do on the 3D Global Wind & Ocean Globe?
Visitors orbit a procedural 3D Earth and switch between four live layers: Global Jet Streams, Ocean Thermohaline Currents, Sea-Surface Thermal Anomaly and Tropical Storm Tracks. They scrub atmospheric altitude from Surface at 1000 hPa up to Upper Jet Stream at 250 hPa, toggle the day and night terminator, click 8 glowing telemetry buoys pinned to real coordinates to read wind, sea-surface temperature and pressure with SVG sparklines, and export a high-DPI Planetary Telemetry Snapshot PNG.

### How do I rebrand the globe observatory for my climate platform?
The 3D Global Wind & Ocean Globe template centralizes brand values in one content file. Set [BRAND] to your platform name, [MISSION_LABEL] to the badge shown in the top bar and [OBSERVATORY_CITY] to your research hub, which also appears on exported snapshots. Then rewrite the headlines and labels so they match your mission, keeping the same length and tone.

### Can I change the climate layers or add my own telemetry stations?
Yes. The four climate layers and the 8 telemetry stations live in the template's content file with their coordinates, wind vectors, sea-surface temperature, pressure and 12-point trend series. You can rename layers, adjust the pressure levels shown in the altitude scrubber, move stations to your own ocean basins and replace the trend values with your dataset, without touching the 3D rendering code.

### How do I turn the globe into an embeddable data story for a newsroom or classroom?
A newsroom or classroom can use the 3D Global Wind & Ocean Globe template as a standalone interactive page. Set [BRAND] and [MISSION_LABEL] to the publication or course, reword the layer descriptions for your audience, and point the telemetry stations at the regions your story covers. The build outputs static files, so it can be hosted on any static host and linked or framed from an article.

### What should I check before publishing the globe on a live site?
Check that the globe renders smoothly on a mid-range laptop and that the Canvas2D fallback appears when WebGL is unavailable, since the template includes one for that case. Confirm the four layers and altitude scrubber respond, that clicking each telemetry buoy opens the right readout, and that the exported Planetary Telemetry Snapshot PNG shows your [OBSERVATORY_CITY] credit correctly.

### How do I build a 3D global wind & ocean globe website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-global-wind-ocean-globe, replace [BRAND], [MISSION_LABEL] and [OBSERVATORY_CITY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Global Wind & Ocean Globe website template demo?
The Pelagic Atlas — Planetary Flow Observatory case was built by Claude Fable 5.2 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Global Wind & Ocean Globe website template use?
3D Global Wind & Ocean Globe is a single-page website template tailored for teaching & explaining and data & metrics, built with React, Tailwind CSS and Three.js and generative / canvas, 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Global Wind & Ocean Globe website template free to use?
3D Global Wind & Ocean Globe is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Global Wind & Ocean Globe website template work on mobile?
Yes. Every 3D Global Wind & Ocean Globe build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D Global Wind & Ocean Globe on VibeFather](https://vibefather.ai/templates/3d-global-wind-ocean-globe?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
