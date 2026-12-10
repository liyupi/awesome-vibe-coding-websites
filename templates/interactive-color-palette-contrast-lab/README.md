# Interactive Color Palette Contrast Lab

> OKLCH design-system palette builder with live WCAG AA/AAA matrix, CVD simulator, and CSS export.

<a href="https://vibefather.ai/templates/interactive-color-palette-contrast-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/interactive-color-palette-contrast-lab/39eb6fba-b17e-463f-a517-672a6a3c4da9/webp.21293ac45a.webp" width="100%" alt="Interactive Color Palette Contrast Lab — OKLCH Color Scale &amp; WCAG Contrast Matrix Lab built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/interactive-color-palette-contrast-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Interactive Color Palette Contrast Lab is a precision Swiss-style color engineering studio built for product designers, frontend developers, and design-system architects who want perceptually uniform scales and verified accessibility in one workspace. Rather than juggling guesswork hex sliders, the lab generates an 11-step perceptual OKLCH ramp (50 through 950) with tactile Hue, Chroma, and Lightness Curve controls plus five curated starter systems. An interactive NxN WCAG 2.1 Contrast Matrix evaluates every shade pairing live, displaying exact contrast ratios and AAA, AA, or Large-Text compliance badges while clicking any cell pins that foreground/background pair into a dedicated readability inspector. Designers can toggle a real-time Color Vision Deficiency simulator across Protanopia, Deuteranopia, Tritanopia, and Achromatopsia to inspect both swatches and a live UI component specimen containing buttons, alerts, badges, and metric cards. When the palette passes checks, one-click tabs export clean CSS custom properties, Tailwind CSS theme objects, or design-token JSON completely offline. Built with Vite, React, TypeScript, Tailwind CSS, and self-hosted Space Grotesk, Inter, and JetBrains Mono fonts, all palettes persist cleanly in localStorage with zero backend dependencies. Customize the lab name, starter hue, and specimen brand via prompt variables.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [SaaS](../../types/saas.md), [Interactive Toy](../../types/toy.md) |
| Style | [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md), [Bento Grid](../../styles/bento.md) |
| Effects | Generative / Canvas, Micro-interactions |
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

- A design-system team: set [BRAND] to your library name and [DEFAULT_PALETTE_NAME] to your core ramp, then export the Tailwind theme object straight into your tokens.
- An accessibility consultant: keep the WCAG matrix and CVD toggle, set [SPECIMEN_PRODUCT] to the client's product name, and use the pair inspector in audits.
- A frontend course: start students at [DEFAULT_HUE] on a neutral ramp and have them fix failing pairs until the matrix shows AA across the specimen.
- A brand studio: load the Vermilion Ink or Forest Sage starter, adjust Peak Chroma to your brand intensity, and save each client palette in localStorage.

## FAQ

### How does the Interactive Color Palette Contrast Lab check WCAG contrast?
The Interactive Color Palette Contrast Lab builds an interactive NxN matrix that tests every key step, from White and 50 through 950 to Black, as foreground against background using the W3C relative luminance formula. Each cell shows the exact ratio plus AAA, AA or Large-Text badges, and you can filter to Show All, Passing AA at 4.5 or Passing AAA at 7.0.

### Can I export the palette as CSS variables, a Tailwind theme or design tokens?
Yes. Once a palette passes your checks, the Interactive Color Palette Contrast Lab offers three export tabs: CSS custom properties, a Tailwind CSS theme object and design-token JSON. Each snippet has one-click copy and a file download for .css or .json, and everything runs offline because the lab has no backend or external APIs.

### What does the color vision deficiency simulator show in this template?
The Interactive Color Palette Contrast Lab has a real-time CVD toggle for Normal, Protanopia, Deuteranopia, Tritanopia and Mono. Switching modes re-renders both the 11-step swatch strip and a live UI specimen with buttons, alerts, badges, an input field and a stat card, so you can see whether your palette and components stay readable for those viewers.

### How do the OKLCH sliders and the 11-step ramp work?
The Interactive Color Palette Contrast Lab generates an 11-step perceptual ramp from 50 to 950, with each swatch showing its hex, its OKLCH lightness, chroma and hue readout, and a white or black contrast pill. Sliders for Base Hue, Peak Chroma, Lightness Contrast Spread and Warm/Cool Hue Shift update the ramp and a live SVG lightness-chroma curve as you drag.

### Is the Interactive Color Palette Contrast Lab free to use?
The Interactive Color Palette Contrast Lab is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and commercial or client work needs a Pro license. The live demo was built by Gemini 4 Neon in Antigravity, and you can add the template to a project with the VibeFather CLI.

### How do I build an interactive color palette contrast lab website template with AI?
Copy the prompt from this page or run npx vibefather add interactive-color-palette-contrast-lab, replace [BRAND], [DEFAULT_PALETTE_NAME], [DEFAULT_HUE] and [SPECIMEN_PRODUCT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Interactive Color Palette Contrast Lab website template demo?
The ChromaGrid — OKLCH Token Studio case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Interactive Color Palette Contrast Lab website template use?
Interactive Color Palette Contrast Lab is a single-page website template tailored for teaching & explaining and showcasing work, built with Tailwind CSS and React and generative / canvas and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Interactive Color Palette Contrast Lab website template for a client or a business?
The Interactive Color Palette Contrast Lab website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Interactive Color Palette Contrast Lab website template work on mobile?
Yes. Every Interactive Color Palette Contrast Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Interactive Color Palette Contrast Lab on VibeFather](https://vibefather.ai/templates/interactive-color-palette-contrast-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
