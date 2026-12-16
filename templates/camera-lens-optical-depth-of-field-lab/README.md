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

- A camera rental house: set BRAND to your shop, list your real prime and zoom lenses as presets, and engrave your rental desk name in the faceplate subtitle.
- A film school or photography course: keep the default optics, rename the brand to the course, and use the Copy Field Optics Card output in depth-of-field assignments.
- A cinematographer's portfolio: set DEFAULT_FOCAL and DEFAULT_APERTURE to your go-to lens, then link the bokeh preview section to your reel.
- A lens repair or calibration workshop: rebrand as your bench, use the iris blade counts to explain aperture service, and point the footer link to your booking page.

## FAQ

### What does the Camera Lens Optical Depth-of-Field Lab actually calculate?
The Camera Lens Optical Depth-of-Field Lab runs thin-lens equations in the browser: hyperfocal distance, near and far depth-of-field limits, total DOF, background circle of confusion, and 35mm-equivalent field of view. You set sensor format (Medium Format 44x33, Full Frame 36x24, Super35, M43), focal length from 24mm to 135mm, f-stop from f/1.2 to f/16 in 1/3 stops, and focus distance from 0.4m to 20m.

### Can I change the aperture blade count and see the iris move?
Yes. The Camera Lens Optical Depth-of-Field Lab draws the mechanical aperture iris as an SVG and lets you switch blade counts between 5, 7, 9 and 11. Each blade pivots as you turn the aperture ring, so the opening changes shape as well as size. The blade count also shapes the polygonal bokeh in the Canvas preview, which is why a 5-blade lens renders pentagonal highlights and a 9-blade lens renders rounder ones.

### What are the lens presets and the Copy Field Optics Card for?
The Camera Lens Optical Depth-of-Field Lab ships with six classic prime and cinema lens presets that load a starting focal length, aperture and format in one click. The Copy Field Optics Card button copies your current settings and the resulting depth-of-field figures as a text card, so you can paste them into a shot list, a client note or a focus-pulling sheet without retyping the numbers.

### How do I rebrand the lens lab for my own optical or camera business?
The Camera Lens Optical Depth-of-Field Lab prompt exposes four variables: BRAND for the instrument name, ENGRAVING for the technical subtitle on the faceplate, DEFAULT_FOCAL for the opening focal length between 24 and 135, and DEFAULT_APERTURE for the starting f-stop. Set those in the content file, then rewrite the headline and section copy to match. The optical math, iris animation and bokeh preview stay as they are.

### Can I use the Camera Lens Optical Depth-of-Field Lab for a commercial photography site?
The Camera Lens Optical Depth-of-Field Lab is a Pro template. Commercial and client use needs Pro, which also gives you the full published prompt and the source code of the demos, while free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use. The demo was built by Gemini 4 Neon in Antigravity, and you can rebuild it with Claude Code, Codex, Cursor or Windsurf from the same prompt.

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
