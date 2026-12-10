# Camera Lens Optical Depth-of-Field Lab <sup>PRO</sup>

> Tactile machined-aluminum optical lens lab with live 9-blade SVG aperture iris, focal raytrace cone, and Canvas bokeh preview.

<a href="https://vibefather.ai/templates/camera-lens-optical-depth-of-field-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/camera-lens-optical-depth-of-field-lab/0766a1f4-8015-488d-bc9c-7cba4701371a/webp.2aff4b40d5.webp" width="100%" alt="Camera Lens Optical Depth-of-Field Lab — Tactile Camera Lens &amp; Depth-of-Field Lab built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/camera-lens-optical-depth-of-field-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A tactile German optical-engineering hardware simulator for photographers, cinematographers, and camera lens enthusiasts. Machined in Anodized Matte Barrel Black, Engraved Distance-Scale Ivory, Optical Aperture Signal Red, and Multi-Coated Emerald/Magenta Glass Tint, it pairs a smooth interactive SVG Mechanical Aperture Iris (adjustable blade counts 5/7/9/11 and exact 1/3-stop f/1.2 to f/16 rings), a real-time Optical Cross-Section Ray-Tracing & Depth-of-Field Zone Diagram SVG (Medium Format 44×33, Full Frame 36×24, Super35, M43; 24mm–135mm focal lengths; 0.4m–20m focus distance; Near/Far/Total DOF & Hyperfocal Distance), and a live HTML5 Canvas Polygonal Bokeh & Circle-of-Confusion Optical Preview with 6 classic prime/cinema lens presets and one-click Copy Field Optics Card.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tool](../../types/tool.md) |
| Style | [Dark](../../styles/dark.md), [Industrial](../../styles/industrial.md), [Tactile](../../styles/tactile.md) |
| Effects | Interactive Diagram, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/camera-lens-optical-depth-of-field-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/camera-lens-optical-depth-of-field-lab?case=0766a1f4-8015-488d-bc9c-7cba4701371a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/camera-lens-optical-depth-of-field-lab/0766a1f4-8015-488d-bc9c-7cba4701371a/shot_desktop.392c019e73.webp" width="100%" alt="Camera Lens Optical Depth-of-Field Lab — OptikLab M-50 — Optical Depth-of-Field Bench, built by Gemini 4 Neon in Antigravity"></a><br>
<b>OptikLab M-50 — Optical Depth-of-Field Bench</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/camera-lens-optical-depth-of-field-lab?case=0766a1f4-8015-488d-bc9c-7cba4701371a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Optical instrument brand name | OptikLab M-50 |
| `[ENGRAVING]` | Lens barrel engraved spec line | OPTICAL DEPTH-OF-FIELD & IRIS BENCH |
| `[DEFAULT_FOCAL]` | Initial focal length in mm | 50 |
| `[DEFAULT_APERTURE]` | Initial f-stop aperture | 1.4 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/camera-lens-optical-depth-of-field-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A cinema rental house: set BRAND to your company, ENGRAVING to your rental desk name, and load the Super35 and cinema presets so focus pullers can check DOF before a shoot.
- A photography school: rename the lab as a teaching bench, set DEFAULT_FOCAL to 50 and DEFAULT_APERTURE to 1.4, and use the ray diagram to explain hyperfocal distance in class.
- An optical design studio: put your instrument name in BRAND, engrave your model line in ENGRAVING, and use the 11-blade iris setting to show how blade count shapes bokeh.
- A camera store: set BRAND to the shop, DEFAULT_FOCAL to a lens you stock, and let customers copy the field optics card when comparing depth of field across sensor formats.

## FAQ

### What does the Camera Lens Optical Depth-of-Field Lab template actually calculate?
The Camera Lens Optical Depth-of-Field Lab template runs thin-lens optical equations in TypeScript: hyperfocal distance, near and far depth-of-field limits, total DOF, background circle-of-confusion diameter and 35mm-equivalent field of view. You set focal length from 24mm to 135mm, focus distance from 0.4m to 20m, aperture in third stops from f/1.2 to f/16, and a sensor format of Medium Format 44×33, Full Frame 36×24, Super35 or M43.

### How does the interactive aperture iris and bokeh preview work in this lens simulator?
The Camera Lens Optical Depth-of-Field Lab template draws a mechanical SVG aperture iris whose blades pivot as you turn the f-stop ring, and you can switch between 5, 7, 9 and 11 blades. The HTML5 Canvas preview uses the same settings to render polygonal bokeh and circle-of-confusion shapes, so a 9-blade iris produces a nine-sided highlight. Six prime and cinema lens presets load starting values, and Copy Field Optics Card saves the current settings as text.

### Can I rebrand the Camera Lens Optical Depth-of-Field Lab for my own lens or camera company?
Yes. The Camera Lens Optical Depth-of-Field Lab template has four variables: BRAND for the optical instrument name, ENGRAVING for the spec line on the faceplate, DEFAULT_FOCAL for the starting focal length between 24 and 135, and DEFAULT_APERTURE for the starting f-stop. Change them in the content file and rewrite the headlines and labels to match, keeping the layout, colors, type and motion as described.

### What do I need to run and host the Camera Lens Optical Depth-of-Field Lab template?
The Camera Lens Optical Depth-of-Field Lab template builds to static files with Vite, React, TypeScript and Tailwind CSS, with no backend, server code or external APIs, so any static host works. Install it with npx vibefather add camera-lens-optical-depth-of-field-lab. Full source code comes with Pro, and the build should use a relative base so the page loads its assets from the dist folder.

### Which AI tools can build a camera lens depth-of-field simulator from this prompt?
The published Camera Lens Optical Depth-of-Field Lab prompt works with coding agents such as Claude Code, Codex, Cursor, Windsurf, GitHub Copilot, Gemini CLI and Antigravity. The live demo on this page was built by Gemini 4 Neon in Antigravity. The prompt fixes the stack, the optical equations and the sections, so different agents produce the same structure and you compare the results on the demos.

### How do I build a camera lens optical Depth-of-Field lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add camera-lens-optical-depth-of-field-lab, replace [BRAND], [ENGRAVING], [DEFAULT_FOCAL] and [DEFAULT_APERTURE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Camera Lens Optical Depth-of-Field Lab website template demo?
The OptikLab M-50 — Optical Depth-of-Field Bench case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Camera Lens Optical Depth-of-Field Lab website template use?
Camera Lens Optical Depth-of-Field Lab is a single-page website template tailored for creative tool and interactive demo, built with Tailwind CSS, React, Vite and Canvas and interactive diagram and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Camera Lens Optical Depth-of-Field Lab website template free to use?
Camera Lens Optical Depth-of-Field Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Camera Lens Optical Depth-of-Field Lab website template work on mobile?
Yes. Every Camera Lens Optical Depth-of-Field Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Camera Lens Optical Depth-of-Field Lab on VibeFather](https://vibefather.ai/templates/camera-lens-optical-depth-of-field-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
