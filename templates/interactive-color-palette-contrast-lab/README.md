# Interactive Color Palette Contrast Lab

> OKLCH design-system palette builder with live WCAG AA/AAA matrix, CVD simulator, and CSS export.

<a href="https://vibefather.ai/templates/interactive-color-palette-contrast-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/interactive-color-palette-contrast-lab/39eb6fba-b17e-463f-a517-672a6a3c4da9/webp.21293ac45a.webp" width="100%" alt="Interactive Color Palette Contrast Lab — OKLCH Color Scale &amp; WCAG Contrast Matrix Lab built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/interactive-color-palette-contrast-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Interactive Color Palette Contrast Lab is a precision Swiss-style color engineering studio built for product designers, frontend developers, and design-system architects who want perceptually uniform scales and verified accessibility in one workspace. Rather than juggling guesswork hex sliders, the lab generates an 11-step perceptual OKLCH ramp (50 through 950) with tactile Hue, Chroma, and Lightness Curve controls plus five curated starter systems. An interactive NxN WCAG 2.1 Contrast Matrix evaluates every shade pairing live, displaying exact contrast ratios and AAA, AA, or Large-Text compliance badges while clicking any cell pins that foreground/background pair into a dedicated readability inspector. Designers can toggle a real-time Color Vision Deficiency simulator across Protanopia, Deuteranopia, Tritanopia, and Achromatopsia to inspect both swatches and a live UI component specimen containing buttons, alerts, badges, and metric cards. When the palette passes checks, one-click tabs export clean CSS custom properties, Tailwind CSS theme objects, or design-token JSON completely offline. Built with Vite, React, TypeScript, Tailwind CSS, and self-hosted Space Grotesk, Inter, and JetBrains Mono fonts, all palettes persist cleanly in localStorage with zero backend dependencies. Customize the lab name, starter hue, and specimen brand via prompt variables.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md), [SaaS](../../types/saas.md) |
| Style | [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md), [Bento Grid](../../styles/bento.md) |
| Effects | Micro-interactions, Generative / Canvas |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/interactive-color-palette-contrast-lab?case=39eb6fba-b17e-463f-a517-672a6a3c4da9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/interactive-color-palette-contrast-lab/39eb6fba-b17e-463f-a517-672a6a3c4da9/shot_desktop.df465c1510.webp" width="100%" alt="Interactive Color Palette Contrast Lab — ChromaGrid — OKLCH Token Studio, built by Gemini 4 Neon in Antigravity"></a><br>
<b>ChromaGrid — OKLCH Token Studio</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/interactive-color-palette-contrast-lab?case=39eb6fba-b17e-463f-a517-672a6a3c4da9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Color lab name | ChromaGrid |
| `[DEFAULT_PALETTE_NAME]` | Starter ramp name | Studio Indigo |
| `[DEFAULT_HUE]` | Initial OKLCH hue (0-360) | 264 |
| `[SPECIMEN_PRODUCT]` | Preview component brand | Fieldnote UI |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add interactive-color-palette-contrast-lab` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A design-system team at a product company: set the lab name to your system, load your brand hue as the default, and export tokens straight into your component library.
- A frontend developer building an accessible dashboard: keep the UI specimen, rename the product to your app, and check every button and alert state in the CVD modes.
- A design instructor teaching accessibility: start from a curated preset, walk students through the contrast matrix filters, and have them export CSS variables as the exercise.
- A freelance brand designer pitching a palette: rename the starter ramp after the client, tune hue and chroma, then download the JSON tokens as part of the handoff.

## FAQ

### How does the Interactive Color Palette Contrast Lab check WCAG compliance?
The Interactive Color Palette Contrast Lab builds an NxN contrast matrix from the 11-step OKLCH ramp plus white and black, and calculates every foreground/background pair with the W3C relative luminance formula. Each cell shows the exact ratio and an AAA, AA, or Large-Text badge, and you can filter the grid to show only pairs passing AA at 4.5 or AAA at 7.0. Clicking a cell pins that pair into the readability inspector with Normal 16px, Bold 18px and UI Border 3:1 results.

### What does the color vision deficiency simulator change in the lab?
The CVD toggle in the Interactive Color Palette Contrast Lab switches the whole workspace between Normal, Protanopia, Deuteranopia, Tritanopia and Mono, using RGB matrix transforms. Both the 11-step swatch strip and the live UI specimen with buttons, alerts, badges and metric cards update in real time, so you can see whether your palette still separates states for viewers with color vision deficiency before you export anything.

### How do I export my palette as CSS variables, a Tailwind theme or design tokens?
The Interactive Color Palette Contrast Lab has three export tabs: CSS custom properties, a Tailwind CSS theme object and design-token JSON. Each tab shows clean syntax with a one-click copy button and a file download for .css or .json. Export runs entirely in the browser, so nothing is sent to a server, and saved palettes stay in localStorage on the same device.

### Can I rename the lab and change the starter palette in the prompt?
Yes. The Interactive Color Palette Contrast Lab prompt exposes four variables: the lab name, the starter palette name, the default OKLCH hue from 0 to 360, and the product name shown inside the live UI specimen. Set them to your own values and rewrite the headings and labels to match, so the studio reads as your tool or your design system rather than the default ChromaGrid setup.

### Is the Interactive Color Palette Contrast Lab free to use for personal projects?
The Interactive Color Palette Contrast Lab prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial work, client projects and anything you sell need a VibeFather Pro license, which also unlocks the full prompt for Pro templates and the source code of the demos. The live demo built by Gemini 4 Neon in Antigravity is public to try.

### How do I build an interactive color palette contrast lab website template with AI?
Copy the prompt from this page or run npx vibefather add interactive-color-palette-contrast-lab, replace [BRAND], [DEFAULT_PALETTE_NAME], [DEFAULT_HUE] and [SPECIMEN_PRODUCT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Interactive Color Palette Contrast Lab website template demo?
The ChromaGrid — OKLCH Token Studio case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Interactive Color Palette Contrast Lab website template use?
Interactive Color Palette Contrast Lab is a single-page website template tailored for showcasing work and teaching & explaining, built with React and Tailwind CSS and micro-interactions and generative / canvas. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Interactive Color Palette Contrast Lab website template for a client or a business?
The Interactive Color Palette Contrast Lab website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Interactive Color Palette Contrast Lab website template work on mobile?
Yes. Every Interactive Color Palette Contrast Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Interactive Color Palette Contrast Lab on VibeFather](https://vibefather.ai/templates/interactive-color-palette-contrast-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
