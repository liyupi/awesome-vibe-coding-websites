# Optical Prism Ray Optics Lab <sup>PRO</sup>

> Interactive darkroom optical bench with real Snell law refraction, Cauchy rainbow dispersion, draggable prisms, and spectrometer.

<a href="https://vibefather.ai/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/optical-prism-ray-optics-lab/db99a7f1-56a5-4a1c-b597-1b56da98306c/webp.652315b6f5.webp" width="100%" alt="Optical Prism Ray Optics Lab — Interactive Prism Dispersion Ray Optics Lab built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A breathtaking interactive geometric optics laboratory rendered on a precision milled darkroom optical breadboard. Drag and rotate equilateral glass prisms, biconvex lenses, plane mirrors, and beam splitters directly on an HTML5 Canvas to watch real-time **Snell's Law refraction**, **Total Internal Reflection**, and **7-wavelength Cauchy chromatic dispersion (`400 nm` violet to `700 nm` crimson)** illuminate the bench at 60fps. Switch glass substrates (`BK7 Crown`, `SF11 Dense Flint`, `Fused Silica`, `Optical Diamond`), toggle monochromatic laser vs full-spectrum white beam, inspect live incidence/critical angles and exit dispersion spread in a tactile spectrometer rail, load 5 famous optical setups (*Newton Rainbow Dispersion*, *Total Internal Reflection Prism*, *Dual-Prism Achromat Recombiner*, *Convex Focal Telescope*, *Beam-Splitter Interferometer*), and export crisp PNG lab plates.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Dark](../../styles/dark.md), [Technical](../../styles/technical.md), [Tactile](../../styles/tactile.md) |
| Effects | Canvas Physics |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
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

- A university physics course: set [BRAND] to your lab name, [DEFAULT_PRESET] to Total Internal Reflection Prism and rewrite labels for your module.
- An optics instrument maker: set [BRAND] to your product line, [DEFAULT_GLASS] to the substrate you sell and swap preset copy for your demo setups.
- A science museum exhibit: keep the darkroom bench, set [DEFAULT_PRESET] to Newton Rainbow Dispersion and add short labels explaining each draggable component.
- A developer portfolio piece: set [BRAND] to your name, choose Optical Diamond as [DEFAULT_GLASS] and link the PNG export to your case-study page.

## FAQ

### What physics does the Optical Prism Ray Optics Lab actually simulate?
The Optical Prism Ray Optics Lab template traces light with real Snell's law refraction, Total Internal Reflection and Fresnel reflected secondary rays on an HTML5 Canvas. Chromatic dispersion follows the Cauchy equation n(λ) = A + B/λ² across 7 spectral bands from 400 nm violet to 700 nm crimson. You can drag prisms, lenses, mirrors and beam splitters and watch incidence angles, critical angles and exit dispersion spread update live.

### Which glass materials and light sources can I switch between in the lab?
The Optical Prism Ray Optics Lab template ships with four substrates: BK7 Crown, SF11 Dense Flint, Fused Silica and Optical Diamond. Each has its own dispersion curve, so the rainbow spread changes when you swap glass. The beam can be toggled between a monochromatic laser and a full-spectrum white beam, and the default scene loads the Newton Rainbow Dispersion preset with SF11 Dense Flint as the starting substrate.

### What famous optical experiments are included as presets?
The Optical Prism Ray Optics Lab template includes five loadable setups: Newton Rainbow Dispersion, Total Internal Reflection Prism, Dual-Prism Achromat Recombiner, Convex Focal Telescope and Beam-Splitter Interferometer. Each preset places the components on the breadboard so you can inspect the ray paths, then drag or rotate any element to see how the geometry changes the result.

### Can I use the Optical Prism Ray Optics Lab for teaching or in a classroom?
The Optical Prism Ray Optics Lab template suits physics educators and engineering students because it turns refraction, critical angle and dispersion into something you can grab and move. You can load a preset, pause on a component to read the live angle telemetry, and export a crisp PNG lab plate for slides or worksheets. Commercial or classroom use of the full prompt and source requires Pro.

### How do I rebrand the Optical Prism Ray Optics Lab for my own course or optics product?
The Optical Prism Ray Optics Lab prompt uses three variables: BRAND for the workbench name, DEFAULT_GLASS for the starting substrate and DEFAULT_PRESET for the scene loaded on first paint. Change those to your course title, preferred glass and opening experiment, then rewrite the headlines and labels in the single content file so the copy matches. The darkroom bench layout, spectral rendering and interaction model stay as described.

### How do I build an optical prism ray optics lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add optical-prism-ray-optics-lab, replace [BRAND], [DEFAULT_GLASS] and [DEFAULT_PRESET] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Optical Prism Ray Optics Lab website template demo?
The SpectraBench — Interactive Prism & Ray Optics Lab case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Optical Prism Ray Optics Lab website template use?
Optical Prism Ray Optics Lab is a single-page website template tailored for interactive lab and interactive demo, built with Tailwind CSS, React and Vite and canvas physics. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Optical Prism Ray Optics Lab website template free to use?
Optical Prism Ray Optics Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Optical Prism Ray Optics Lab website template work on mobile?
Yes. Every Optical Prism Ray Optics Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Optical Prism Ray Optics Lab on VibeFather](https://vibefather.ai/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
