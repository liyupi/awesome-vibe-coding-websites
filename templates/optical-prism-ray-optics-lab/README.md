# Optical Prism Ray Optics Lab <sup>PRO</sup>

> Interactive darkroom optical bench with real Snell law refraction, Cauchy rainbow dispersion, draggable prisms, and spectrometer.

<a href="https://vibefather.ai/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/optical-prism-ray-optics-lab/e5435ffc-6648-4b0b-9db8-490876c94317/webp.8b34b0dca8.webp" width="100%" alt="Optical Prism Ray Optics Lab — Interactive Prism Dispersion Ray Optics Lab built by GPT-6.3 Astra and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A breathtaking interactive geometric optics laboratory rendered on a precision milled darkroom optical breadboard. Drag and rotate equilateral glass prisms, biconvex lenses, plane mirrors, and beam splitters directly on an HTML5 Canvas to watch real-time **Snell's Law refraction**, **Total Internal Reflection**, and **7-wavelength Cauchy chromatic dispersion (`400 nm` violet to `700 nm` crimson)** illuminate the bench at 60fps. Switch glass substrates (`BK7 Crown`, `SF11 Dense Flint`, `Fused Silica`, `Optical Diamond`), toggle monochromatic laser vs full-spectrum white beam, inspect live incidence/critical angles and exit dispersion spread in a tactile spectrometer rail, load 5 famous optical setups (*Newton Rainbow Dispersion*, *Total Internal Reflection Prism*, *Dual-Prism Achromat Recombiner*, *Convex Focal Telescope*, *Beam-Splitter Interferometer*), and export crisp PNG lab plates.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Dark](../../styles/dark.md), [Technical](../../styles/technical.md), [Tactile](../../styles/tactile.md) |
| Effects | Canvas Physics |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/optical-prism-ray-optics-lab?case=e5435ffc-6648-4b0b-9db8-490876c94317&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/optical-prism-ray-optics-lab/e5435ffc-6648-4b0b-9db8-490876c94317/shot_desktop.38fc74ad3d.webp" width="100%" alt="Optical Prism Ray Optics Lab — CauchyLab — Darkroom Dispersion &amp; Lens Workbench, built by GPT-6.3 Astra in Codex"></a><br>
<b>CauchyLab — Darkroom Dispersion &amp; Lens Workbench</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/optical-prism-ray-optics-lab?case=e5435ffc-6648-4b0b-9db8-490876c94317&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/optical-prism-ray-optics-lab?case=db99a7f1-56a5-4a1c-b597-1b56da98306c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/optical-prism-ray-optics-lab/db99a7f1-56a5-4a1c-b597-1b56da98306c/shot_desktop.a9ed4d7992.webp" width="100%" alt="Optical Prism Ray Optics Lab — SpectraBench — Interactive Prism &amp; Ray Optics Lab, built by Gemini 4 Neon in Antigravity"></a><br>
<b>SpectraBench — Interactive Prism &amp; Ray Optics Lab</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/optical-prism-ray-optics-lab?case=db99a7f1-56a5-4a1c-b597-1b56da98306c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Optical laboratory workbench name | SpectraBench |
| `[DEFAULT_GLASS]` | Default glass dispersion material | SF11 Dense Flint |
| `[DEFAULT_PRESET]` | Default optical experiment preset | Newton Rainbow Dispersion |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A university physics department: set BRAND to your course name, DEFAULT_PRESET to Total Internal Reflection Prism and DEFAULT_GLASS to BK7 Crown for an introductory optics lab.
- A science museum exhibit: brand the workbench for your gallery, open on Newton Rainbow Dispersion and let visitors drag prisms to sweep rainbows across the breadboard.
- An optics engineering consultancy: rename BRAND to your firm, default to Fused Silica and use the Beam-Splitter Interferometer preset to show clients how ray paths behave.
- A secondary-school physics teacher: set BRAND to your class, choose Optical Diamond for a dramatic first impression and use the live incidence and critical angle readouts in lessons.

## FAQ

### How does the Optical Prism Ray Optics Lab simulate real light refraction?
The Optical Prism Ray Optics Lab computes ray-polygon and ray-arc intersections on an HTML5 Canvas, applying Snell's law at every glass surface. Refraction uses Cauchy dispersion, so each of seven wavelengths from 400 nm violet to 700 nm crimson bends by a different refractive index. The engine also handles total internal reflection and Fresnel reflected secondary rays, which is why the rainbow spread looks physically consistent as you drag a prism.

### Which optical experiments and glass materials are included in the Optical Prism Ray Optics Lab?
The Optical Prism Ray Optics Lab ships with five preset scenes: Newton Rainbow Dispersion, Total Internal Reflection Prism, Dual-Prism Achromat Recombiner, Convex Focal Telescope and Beam-Splitter Interferometer. You can switch the glass substrate between BK7 Crown, SF11 Dense Flint, Fused Silica and Optical Diamond. The DEFAULT_GLASS variable sets which material loads first, and DEFAULT_PRESET picks the scene shown on first paint.

### Can I use the Optical Prism Ray Optics Lab template for teaching or in a classroom?
The Optical Prism Ray Optics Lab template suits physics teachers, engineering students and science communicators who want a visual optics demonstration. It is a Pro template, so commercial and classroom use needs Pro access. The single-page site runs as static files with no backend, which makes it easy to present on a projector or share a build with students. Set BRAND to your lab or course name before publishing.

### What can I change first to make the Optical Prism Ray Optics Lab my own?
Start with the three variables in the Optical Prism Ray Optics Lab template: set BRAND to your laboratory or project name, DEFAULT_GLASS to the substrate you want students to see first, and DEFAULT_PRESET to the experiment that should open. Then rewrite the headline and section copy in the content file to match your teaching context. The layout, darkroom styling and canvas physics stay as described in the prompt.

### How do I export a PNG image of an optical setup from the Optical Prism Ray Optics Lab?
The Optical Prism Ray Optics Lab includes an instant Save PNG capture that exports the current canvas as a crisp lab plate. Arrange your prisms, lenses, mirrors and beam splitters on the breadboard, then use the capture control to save the scene with its spectral rays and angle readouts. The export runs in the browser with no server, so nothing is uploaded anywhere.

### How do I build an optical prism ray optics lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add optical-prism-ray-optics-lab, replace [BRAND], [DEFAULT_GLASS] and [DEFAULT_PRESET] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Optical Prism Ray Optics Lab website template demo?
The CauchyLab — Darkroom Dispersion & Lens Workbench case was built by GPT-6.3 Astra in Codex; the SpectraBench — Interactive Prism & Ray Optics Lab case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Optical Prism Ray Optics Lab website template use?
Optical Prism Ray Optics Lab is a single-page website template tailored for interactive demo and interactive lab, built with React, Tailwind CSS and Vite and canvas physics. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Optical Prism Ray Optics Lab website template free to use?
Optical Prism Ray Optics Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Optical Prism Ray Optics Lab website template work on mobile?
Yes. Every Optical Prism Ray Optics Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Optical Prism Ray Optics Lab on VibeFather](https://vibefather.ai/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
