# Fluid Typography Scale & Grid Lab <sup>PRO</sup>

> Swiss editorial typography workbench calculating modular ratios, CSS clamp() tokens, line-measure grades, and WCAG contrast.

<a href="https://vibefather.ai/templates/fluid-typography-scale-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/fluid-typography-scale-grid-lab/be810512-1aac-4d1a-b6ff-b4b7ec8dd833/webp.fe81e5a795.webp" width="100%" alt="Fluid Typography Scale &amp; Grid Lab — Swiss Fluid Typography &amp; CSS clamp() Lab built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/fluid-typography-scale-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A tactile Swiss Bauhaus editorial typography & responsive optical-grid workbench for design engineers and frontend developers. Styled on Warm Archival Paper with Carbon Ink, International Vermilion Grid Lines, and Baseline Cyan Overlays, it computes mathematically smooth responsive CSS `clamp()` fluid type scales across customizable min/max viewports and modular ratios (1.125 Minor Second to 1.618 Golden Ratio), pairs an interactive Viewport Scrubbing Specimen Stage (360px ↔ 1440px) with toggleable 4px/8px Baseline Grids, 12-Column Swiss Grids, a live Character-Measure (`45–75ch`) readability indicator, self-hosted Font Pairing Switcher, WCAG 2.1 AA/AAA Contrast Ratio Checker, and one-click Copy Production CSS `:root`, Tailwind `fontSize`, and W3C Design Tokens JSON.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Tool](../../types/tool.md) |
| Style | [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md), [Light](../../styles/light.md) |
| Effects | Live Preview, Interactive Diagram, Code Editor |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/fluid-typography-scale-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/fluid-typography-scale-grid-lab?case=be810512-1aac-4d1a-b6ff-b4b7ec8dd833&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/fluid-typography-scale-grid-lab/be810512-1aac-4d1a-b6ff-b4b7ec8dd833/shot_desktop.6cce7673bf.webp" width="100%" alt="Fluid Typography Scale &amp; Grid Lab — GridType Lab — Fluid Scale &amp; Clamp Bench, built by Gemini 4 Neon in Antigravity"></a><br>
<b>GridType Lab — Fluid Scale &amp; Clamp Bench</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/fluid-typography-scale-grid-lab?case=be810512-1aac-4d1a-b6ff-b4b7ec8dd833&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Typography lab brand name | GridType Lab |
| `[SYSTEM_TAG]` | Header technical spec badge | SWISS FLUID TYPE · CSS CLAMP ENGINE |
| `[DEFAULT_RATIO]` | Default desktop modular ratio label | 1.333 Perfect Fourth |
| `[SPECIMEN_TITLE]` | Default live editorial specimen headline | Clarity Through Proportion & Rhythm |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/fluid-typography-scale-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A design-system team: set [BRAND] to your library name and [DEFAULT_RATIO] to your house ratio, then export the Tailwind fontSize block as your type tokens.
- An editorial studio: use [SPECIMEN_TITLE] for a client headline, pick a serif and grotesk pairing, and check the 45–75ch measure before handoff.
- A frontend developer learning fluid type: keep the default grid toggles on, scrub 360px to 1440px, and copy the :root CSS into a side project.
- A brand consultant: switch paper and ink colors to the client palette, run the WCAG AA/AAA checker, and save the Design Tokens JSON as the deliverable.

## FAQ

### How does the Fluid Typography Scale & Grid Lab calculate CSS clamp() values?
The Fluid Typography Scale & Grid Lab uses exact CSS linear interpolation to build each token: a minimum rem size, an intercept rem plus a slope in viewport units, and a maximum rem size. You set your min and max viewports and a modular ratio from 1.125 Minor Second up to 1.618 Golden Ratio, and the workbench generates the matching clamp() for every step in the scale.

### Can I export the fluid type scale to Tailwind or design tokens?
Yes. The Fluid Typography Scale & Grid Lab has one-click exporters for production CSS :root custom properties, a Tailwind fontSize configuration, and W3C Design Tokens JSON. Each export reflects the ratios, viewport bounds and font pairing currently set in the workbench, so you can paste the result straight into your stylesheet, tailwind config or token pipeline.

### How do I check line length and contrast in the typography workbench?
The Fluid Typography Scale & Grid Lab includes a live character-measure indicator that grades your specimen against the 45–75ch readability range as you scrub the viewport, plus a WCAG 2.1 AA and AAA contrast checker for your ink and paper colors. Both update as you change the type scale, so you can confirm a headline and body pairing reads well before copying the CSS.

### Can I change the fonts and headline in the live specimen stage?
The Fluid Typography Scale & Grid Lab ships with a self-hosted font pairing switcher covering Instrument Serif, Space Grotesk, Inter and JetBrains Mono, and the specimen headline defaults to "Clarity Through Proportion & Rhythm." You can swap the pairing and the specimen text, then toggle the 4px and 8px baseline grids and the 12-column Swiss grid to inspect the result.

### Do I need Pro to use this typography template for client design systems?
The Fluid Typography Scale & Grid Lab is a Pro template. Its brief, stack and variables are public, while the full prompt and the demo source code come with Pro membership. Free templates' prompts and every DESIGN.md are licensed CC BY-NC 4.0 for personal, non-commercial use; commercial and client work requires Pro.

### How do I build a fluid typography scale & grid lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add fluid-typography-scale-grid-lab, replace [BRAND], [SYSTEM_TAG], [DEFAULT_RATIO] and [SPECIMEN_TITLE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Fluid Typography Scale & Grid Lab website template demo?
The GridType Lab — Fluid Scale & Clamp Bench case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Fluid Typography Scale & Grid Lab website template use?
Fluid Typography Scale & Grid Lab is a single-page website template tailored for creative tool and devtools, built with React, Tailwind CSS and Vite and live preview, interactive diagram and code editor. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Fluid Typography Scale & Grid Lab website template free to use?
Fluid Typography Scale & Grid Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Fluid Typography Scale & Grid Lab website template work on mobile?
Yes. Every Fluid Typography Scale & Grid Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Fluid Typography Scale & Grid Lab on VibeFather](https://vibefather.ai/templates/fluid-typography-scale-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
