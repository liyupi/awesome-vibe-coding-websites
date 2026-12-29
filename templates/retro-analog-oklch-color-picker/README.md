# Retro Analog OKLCH Color Picker <sup>PRO</sup>

> Warm archival print-studio OKLCH color picker with 2D chromatic canvas, mechanical notch sliders, WCAG contrast, and 1-click copy.

<a href="https://vibefather.ai/templates/retro-analog-oklch-color-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/retro-analog-oklch-color-picker/17c95ddf-bf5f-44da-9305-4242cbf4ff4a/webp.5749def71e.webp" width="100%" alt="Retro Analog OKLCH Color Picker — Retro Analog OKLCH Color Picker Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/retro-analog-oklch-color-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A tactile Pure Studio Stage OKLCH color studio component styled after vintage print-shop ink calibration instruments. Centered on a uniform warm archival linen canvas with generous gallery breathing room, the cream paper-stock studio card pairs a mathematically accurate 2D Lightness-by-Chroma OKLCH canvas—complete with an etched sRGB gamut boundary contour and precision crosshair reticle—with three analog graduated sliders for Lightness, Chroma, and Hue. Each slider features a live OKLCH-computed gradient rail, engraved mechanical notch ruler ticks, a machined thumb carriage, and user-gesture Web Audio mechanical detent clicks as values cross graduations. An integrated specimen header renders the active swatch alongside a real-time WCAG 2.1 AA/AAA contrast readout pill against both light archival paper and dark print ink. Below the sliders, an interactive harmony swatch strip computes perceptual Analogous, Triad, and Complementary palettes in true OKLCH space so clicking any chip loads it directly into the instrument. A recessed bottom copy bar provides instant 1-click clipboard copy for HEX, OKLCH, and Tailwind arbitrary-value tokens, while mute, curated ink presets, and a clean decoupled shadcn/Tailwind React TypeScript snippet live inside the collapsible corner pill.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Visual Generator](../../types/visual-asset.md), [SaaS](../../types/saas.md) |
| Style | [Retro](../../styles/retro.md), [Warm](../../styles/warm.md), [Tactile](../../styles/tactile.md) |
| Effects | Generative / Canvas, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/retro-analog-oklch-color-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/retro-analog-oklch-color-picker?case=17c95ddf-bf5f-44da-9305-4242cbf4ff4a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/retro-analog-oklch-color-picker/17c95ddf-bf5f-44da-9305-4242cbf4ff4a/shot_desktop.f1c928a274.webp" width="100%" alt="Retro Analog OKLCH Color Picker — Alder Press Vermilion, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Alder Press Vermilion</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/retro-analog-oklch-color-picker?case=17c95ddf-bf5f-44da-9305-4242cbf4ff4a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional archival print studio engraved on the instrument header | Alder Press |
| `[DEFAULT_SWATCH_NAME]` | Poetic ink specimen label for the initial OKLCH color | Vermilion Press |
| `[DEFAULT_L]` | Initial OKLCH Lightness (0.00 to 1.00) | 0.62 |
| `[DEFAULT_C]` | Initial OKLCH Chroma (0.000 to 0.370) | 0.190 |
| `[DEFAULT_H]` | Initial OKLCH Hue angle (0 to 360 degrees) | 32 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/retro-analog-oklch-color-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A design-system team: set BRAND to your product name, open on your primary ink, and use the copied Tailwind token as the first entry in your color scale.
- A print shop or ink foundry: rename the swatch label to your ink names and keep the WCAG readout to check label contrast on your paper stock.
- A design educator: set the default hue to a teaching example and walk students through how Analogous, Triad and Complementary chips shift in OKLCH.
- A freelance designer pitching palettes: set BRAND to your studio, then copy HEX, oklch() and Tailwind values straight into client style guides.

## FAQ

### What does the OKLCH color picker actually do, and which color formats can I copy out of it?
The Retro Analog OKLCH Color Picker is a single color studio card on a warm archival linen stage. You drag a crosshair across a 2D Lightness-by-Chroma canvas, tune Lightness, Chroma and Hue on three graduated sliders, and read a live WCAG 2.1 AA/AAA contrast ratio against light paper and dark ink. The bottom copy bar gives one-click clipboard copies of the HEX value, the CSS oklch() string and a Tailwind arbitrary-value class.

### Can I use the OKLCH picker for client projects or inside a product I sell?
The Retro Analog OKLCH Color Picker is a Pro template, so commercial and client use is covered. The brief, stack and variables are shown publicly and the full prompt is available to Pro members, along with the source code of the live demo. Free templates on VibeFather are limited to personal, non-commercial use, so a paid client build needs Pro.

### How do I brand the picker as my own print studio and change the starting ink?
Edit the variables in the prompt before you run it: set BRAND to your studio name engraved in the card's upper-left corner, then set DEFAULT_SWATCH_NAME, DEFAULT_L, DEFAULT_C and DEFAULT_H to the ink you want the instrument to open on. The default opens on Alder Press with a swatch called Vermilion Press at lightness 0.62, chroma 0.190 and hue 32.

### How do the harmony swatches and the mechanical click sounds work?
The harmony strip computes Analogous, Triad and Complementary palettes in true OKLCH space, so the chips are perceptually spaced rather than blended in RGB, and clicking any chip loads it into the instrument. The clicks are synthesized in the browser with Web Audio, not loaded from audio files: a short woody tick as sliders cross graduations and a double-tap on copy. A mute toggle sits in the corner pill.

### Can I drop the color picker into an existing React and Tailwind project?
Yes. The Retro Analog OKLCH Color Picker is built on Vite, React, TypeScript and Tailwind CSS, and the color math, contrast readout and sound are kept separate from the floating corner controls. The collapsible corner pill includes a copyable shadcn and Tailwind React TypeScript snippet for the picker itself, so you can paste the instrument into a design system without the stage around it.

### How do I build a retro analog OKLCH color picker website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add retro-analog-oklch-color-picker, replace [BRAND], [DEFAULT_SWATCH_NAME], [DEFAULT_L] and [DEFAULT_C] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Retro Analog OKLCH Color Picker website template demo?
The Alder Press Vermilion case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Retro Analog OKLCH Color Picker website template use?
Retro Analog OKLCH Color Picker is a single-page website template tailored for showcasing work and teaching & explaining, built with React and Tailwind CSS and generative / canvas, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Retro Analog OKLCH Color Picker website template free to use?
Retro Analog OKLCH Color Picker is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Retro Analog OKLCH Color Picker website template work on mobile?
Yes. Every Retro Analog OKLCH Color Picker build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Retro Analog OKLCH Color Picker on VibeFather](https://vibefather.ai/templates/retro-analog-oklch-color-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
