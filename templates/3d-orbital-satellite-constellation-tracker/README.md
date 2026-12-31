# 3D Satellite Constellation Tracker <sup>PRO</sup>

> Interactive Three.js 3D LEO constellation command center with 96 satellites, laser ISLs, and live telemetry.

<a href="https://vibefather.ai/templates/3d-orbital-satellite-constellation-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-orbital-satellite-constellation-tracker/8d8d6199-dc59-417b-bc49-0594f82fc78d/webp.9dbf3bedc1.webp" width="100%" alt="3D Satellite Constellation Tracker — 3D LEO Satellite Mission Control Simulator built by Claude Opus 5.6 and GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-orbital-satellite-constellation-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This interactive 3D orbital mission control application simulates a 96-satellite low-Earth-orbit Walker-Delta constellation with real-time optical inter-satellite links and steerable ground-station tracking cones. Built around a full-viewport Three.js WebGL stage, it pairs a procedurally generated day-and-night Earth globe—complete with bathymetric oceans, illuminated nightside metropolitan clusters, drifting clouds, and a Fresnel atmospheric rim halo—with multi-plane Keplerian orbital mechanics computed live in the browser. Aerospace engineers, creative technologists, data-visualization designers, and product teams can use it as a flagship telemetry workbench, technical showcase, or interactive systems explainer. Visitors can orbit freely around the globe, click any spacecraft or ground gateway to lock focus, adjust orbital altitude from 450 km to 1,200 km, tilt orbital inclination across equatorial to sun-synchronous polar shells, vary orbital plane counts, and toggle a dynamic global latency heatmap projected directly onto the planet. An optical pathfinder highlights multi-hop laser mesh routes between global ground stations while comparing live space-mesh round-trip latency against subsea fiber baselines. Right-hand telemetry panels stream calculated link-budget figures including free-space path loss, carrier-to-noise density, optical receive power, Doppler shift, and upcoming ground-station pass windows expressed in Mission Elapsed Time. All fictional mission branding, gateways, presets, and copy live in a single content module so teams can rebrand the constellation in minutes and export live simulation snapshots as CSV or JSON files directly offline.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Dashboard](../../types/dashboard.md), [SaaS](../../types/saas.md) |
| Style | [Dark](../../styles/dark.md), [Futuristic](../../styles/futuristic.md), [Cinematic](../../styles/cinematic.md) |
| Effects | 3D / WebGL, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/3d-orbital-satellite-constellation-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-orbital-satellite-constellation-tracker?case=8d8d6199-dc59-417b-bc49-0594f82fc78d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-orbital-satellite-constellation-tracker/8d8d6199-dc59-417b-bc49-0594f82fc78d/shot_desktop.24bac63042.webp" width="100%" alt="3D Satellite Constellation Tracker — HeliosNet maritime relay, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>HeliosNet maritime relay</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/3d-orbital-satellite-constellation-tracker?case=8d8d6199-dc59-417b-bc49-0594f82fc78d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-orbital-satellite-constellation-tracker?case=d978f9ac-4eb3-422e-8fbb-b093fc773622&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-orbital-satellite-constellation-tracker/d978f9ac-4eb3-422e-8fbb-b093fc773622/shot_desktop.f9c33f7bdd.webp" width="100%" alt="3D Satellite Constellation Tracker — AetherOrbit optical constellation, built by GPT-6.3 Astra in Codex"></a><br>
<b>AetherOrbit optical constellation</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-orbital-satellite-constellation-tracker?case=d978f9ac-4eb3-422e-8fbb-b093fc773622&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Mission command name | AetherOrbit Command |
| `[CONSTELLATION_CODE]` | Constellation identifier | AETHER-LEO-96 |
| `[MISSION_SUBTITLE]` | Mission desk subtitle | Optical Inter-Satellite Constellation Mission Control |
| `[DEFAULT_ROUTE]` | Default optical route | Reykjavik North Gate to Hokkaido Coastal Node |
| `[EXPORT_PREFIX]` | Telemetry export filename prefix | aetherorbit-telemetry |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-orbital-satellite-constellation-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A university aerospace course: set BRAND to your department, rename the ground stations to campus or regional nodes, and use the altitude and inclination sliders to explain orbital shells in class.
- A maritime connectivity pitch: set CONSTELLATION_CODE to your network name, point DEFAULT_ROUTE at two coastal gateways, and compare space-mesh latency against subsea fiber for shipping lanes.
- A data-visualization portfolio piece: keep the 96-satellite globe, set MISSION_SUBTITLE to your own project line, and export CSV snapshots to document how link budgets shift with altitude.
- A developer-tools product demo: set BRAND to your platform, swap the gateway catalog for your own edge regions, and use the latency heatmap to show global coverage in a sales call.

## FAQ

### Can I rebrand the 3D Satellite Constellation Tracker with my own mission name and export prefix?
Yes. All mission branding, gateways, presets and copy live in one content module, so you change BRAND, CONSTELLATION_CODE, MISSION_SUBTITLE, DEFAULT_ROUTE and EXPORT_PREFIX in one place and every label, telemetry header and exported CSV or JSON filename updates with them. The top command bar, page title and exported reports all read from those values, so a rename takes minutes rather than a search through components.

### What orbital settings can I change in the 3D Satellite Constellation Tracker?
The 3D Satellite Constellation Tracker lets you tune orbital altitude from 450 km to 1,200 km, tilt inclination from equatorial to sun-synchronous polar shells, vary the number of orbital planes and adjust time-warp. Each change recomputes the 96-satellite Walker-Delta constellation live in the browser, so the laser inter-satellite links, ground-station visibility cones, latency heatmap and pass windows all update from the same orbital math.

### Can I export the satellite link-budget telemetry as CSV or JSON?
The 3D Satellite Constellation Tracker exports live simulation snapshots as CSV or JSON files directly from the browser, with no backend or external API involved. Exports carry the CONSTELLATION_CODE in their metadata and use EXPORT_PREFIX as the filename prefix. The panels stream free-space path loss, carrier-to-noise density, optical receive power, Doppler shift and upcoming ground-station pass windows in Mission Elapsed Time, so a snapshot captures the figures you were looking at.

### Does the 3D Satellite Constellation Tracker have sound effects, and can I mute them?
The 3D Satellite Constellation Tracker synthesizes subtle mission-control clicks and satellite-lock chirps with the Web Audio API, with no external audio files. Sound stays off until your first interaction and is controlled by an explicit Mute toggle in the top command bar, so you can leave it silent for a presentation or a shared screen and turn it on when you want the tactile feedback.

### What does the 3D Satellite Constellation Tracker show about optical inter-satellite links and ground stations?
The 3D Satellite Constellation Tracker simulates glowing laser mesh beams and optical photon pulses between satellites, plus 8 steerable ground-station visibility cones. An optical pathfinder highlights multi-hop laser routes between ground stations and compares space-mesh round-trip latency against subsea fiber baselines, while Dijkstra routing picks the shortest laser path. Clicking any spacecraft or gateway locks focus on it, and the latency heatmap can be projected onto the globe.

### How do I build a 3D satellite constellation tracker website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-orbital-satellite-constellation-tracker, replace [BRAND], [CONSTELLATION_CODE], [MISSION_SUBTITLE] and [DEFAULT_ROUTE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Satellite Constellation Tracker website template demo?
The HeliosNet maritime relay case was built by Claude Opus 5.6 in Claude Code; the AetherOrbit optical constellation case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Satellite Constellation Tracker website template use?
3D Satellite Constellation Tracker is a single-page website template tailored for data & metrics and teaching & explaining, built with React, Three.js and Tailwind CSS and 3d / webgl, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Satellite Constellation Tracker website template free to use?
3D Satellite Constellation Tracker is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Satellite Constellation Tracker website template work on mobile?
Yes. Every 3D Satellite Constellation Tracker build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [3D Satellite Constellation Tracker on VibeFather](https://vibefather.ai/templates/3d-orbital-satellite-constellation-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
