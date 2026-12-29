# Documentary Map Route Tracker FX <sup>PRO</sup>

> Deterministic 60fps 2.5D cartographic route animation studio with live HUD telemetry and WebM/PNG export.

<a href="https://vibefather.ai/motion/documentary-map-route-tracker-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/documentary-map-route-tracker-fx/8e54d739-83ff-4461-83c9-f6b90b34f7b2/webp.107d5322ea.webp" width="100%" alt="Documentary Map Route Tracker FX — 60fps Cartographic Map Route Motion FX built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/motion/documentary-map-route-tracker-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Documentary Map Route Tracker FX is a browser-based 60fps motion graphics studio built for video essayists, documentary editors, journalists, and explainer creators who need crisp animated cartography without GIS software or third-party tile servers. The full-viewport stage renders an original 2.5D tilted topographic map purely on HTML5 Canvas 2D, complete with layered elevation contours, bathymetric coastal rings, latitude and longitude graticules, a subtle archival paper-grain texture, and an animated dashed geodesic route arc linking selectable waypoints. As the route advances across the map, a smooth camera pan-and-zoom rig tracks the moving craft marker while triggering expanding radar sonar rings and floating tabular-mono telemetry callouts for bearing, elevation, and distance. Creators can switch instantly between Warm Archival Parchment with vermilion ink and Dark Tactical Blueprint with amber signal telemetry, or toggle a transparent alpha backdrop for direct compositing over video timelines. A minimal floating pill dock pinned to the bottom edge houses play/pause transport, a deterministic frame scrubber, speed controls, a synthesized Web Audio sonar tick toggle, a collapsible live editor for waypoint labels, corridor presets, and route colors, real client-side 60fps WebM and 2x PNG exports, and a tabbed code drawer generating synchronized Web Canvas, HyperFrames, and Remotion snippets. All copy and corridor presets live in a single content module, all typography is self-hosted, and every visual runs offline with zero external requests.

| | |
|---|---|
| Asset kind | [60fps Motion & Video Effect](../README.md) |
| Style | Editorial, Blueprint, Stark Monolith Grid |
| Effects | Generative / Canvas, Tactile Sound, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/motion/documentary-map-route-tracker-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/motion/documentary-map-route-tracker-fx?case=8e54d739-83ff-4461-83c9-f6b90b34f7b2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/documentary-map-route-tracker-fx/8e54d739-83ff-4461-83c9-f6b90b34f7b2/shot_desktop.441c72be18.webp" width="100%" alt="Documentary Map Route Tracker FX — Maritime Strait Freight Corridor, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Maritime Strait Freight Corridor</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/motion/documentary-map-route-tracker-fx?case=8e54d739-83ff-4461-83c9-f6b90b34f7b2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio or publication mark | Cartograph Desk |
| `[ROUTE_TITLE]` | Featured corridor title | Strait of Vellen Cargo Transit |
| `[ORIGIN_LABEL]` | Origin waypoint label | PORT VELLON |
| `[MIDPOINT_LABEL]` | Intermediate waypoint label | CAPE OSTRA |
| `[DESTINATION_LABEL]` | Destination waypoint label | ISLA MAREN |

## How to use it

1. Open the [live 60fps stage](https://vibefather.ai/motion/documentary-map-route-tracker-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) to edit text, colors and speed, then export watermark-free 60fps WebM video or 2x PNG frames locally.
2. Get the full prompt, runnable source and HyperFrames / Remotion / Web snippets on the [motion page](https://vibefather.ai/motion/documentary-map-route-tracker-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro).
3. Swap the `[VARIABLES]` and drop it into your product video or website.

## Make it yours

- An investigative newsroom: set [BRAND] to your desk, rename the waypoints to the towns in your report and switch to Dark Tactical Blueprint for broadcast graphics.
- A history educator: set [ROUTE_TITLE] to a migration or expedition, relabel the origin, midpoint and destination, and export a 2x PNG for slides.
- A maritime logistics channel: keep the freight corridor framing, edit the corridor presets to your shipping lanes and export transparent WebM over port footage.
- A travel video essayist: use Warm Archival Parchment, relabel the waypoints to stops on your itinerary and scrub to the mid-corridor frame for a thumbnail.

## FAQ

### Can I export the animated route as a video or image to drop into a documentary edit?
Yes. Documentary Map Route Tracker FX exports a client-side 60fps WebM video and a 2x PNG still straight from the browser, with no upload or server step. The transparent alpha backdrop option lets you composite the route animation over footage in your video timeline. Playback, the frame scrubber, the PNG and the WebM all render from the same deterministic frame function, so the export matches what you see on the stage.

### How do I change the waypoint names and route on the map for my own story?
Open the collapsible live editor in the floating bottom dock to edit waypoint labels, corridor presets and route colors, then watch the camera track and HUD callouts update. For a permanent change, set [BRAND], [ROUTE_TITLE], [ORIGIN_LABEL], [MIDPOINT_LABEL] and [DESTINATION_LABEL] in the single content module, where the waypoint coordinates and corridor presets also live.

### Does the map need an internet connection or a map tile service to render?
No. Documentary Map Route Tracker FX draws its 2.5D tilted topographic map entirely on HTML5 Canvas 2D, with elevation contours, coastal bathymetric rings, latitude and longitude graticules and an archival paper grain, all generated in the browser. Typography is self-hosted and nothing is fetched from third-party tile servers or APIs, so the studio runs offline and keeps your corridor data local.

### What is the transparent alpha export for, and how do I use it over video footage?
Documentary Map Route Tracker FX includes a transparent alpha backdrop toggle that turns off the parchment or blueprint background while keeping the route, contours, radar rings and telemetry callouts visible. Export the WebM or 2x PNG with alpha on, then place it on a layer above your footage in your editing timeline so the animated route sits directly over interviews, archival shots or satellite imagery.

### Can I reuse the route animation in my own React or video project instead of the studio page?
Yes. A tabbed code drawer in the bottom dock generates synchronized Web Canvas, HyperFrames and Remotion snippets for the current corridor, so you can paste the same deterministic route animation into a web page, a HyperFrames composition or a Remotion timeline. The snippets reflect the waypoint labels, corridor preset and route colors you have set in the live editor.

### How do I export 60fps video or code from Documentary Map Route Tracker FX?
Customize the text, palette, and timing directly in the live Documentary Map Route Tracker FX stage above to export watermark-free 60fps WebM video or crisp PNG frames locally. Developers can also copy the HyperFrames (HTML+GSAP), Remotion TSX, or Web snippets right below.

### Can my AI coding agent assemble Documentary Map Route Tracker FX into a full video automatically?
Yes. Connect VibeFather's remote MCP server or Agent Skill in Claude Code or Cursor, then ask your agent to pull documentary-map-route-tracker-fx and compose it with your other scenes in HyperFrames, Remotion, or a React web app.

### What is included with VibeFather Pro for Documentary Map Route Tracker FX?
The interactive preview and DESIGN.md palette are free to inspect. VibeFather Pro unlocks the full generation prompt, complete runnable source code, private shadcn Registry access, and commercial video/web distribution rights.

---

[← All assets](../../README.md) · [All motion effects](../README.md) · [Documentary Map Route Tracker FX on VibeFather](https://vibefather.ai/motion/documentary-map-route-tracker-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
