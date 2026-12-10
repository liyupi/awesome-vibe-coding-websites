# Fluid Typography Scale & Grid Lab <sup>PRO</sup>

> Swiss editorial typography workbench calculating modular ratios, CSS clamp() tokens, line-measure grades, and WCAG contrast.

<a href="https://vibefather.ai/templates/fluid-typography-scale-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/fluid-typography-scale-grid-lab/be810512-1aac-4d1a-b6ff-b4b7ec8dd833/webp.fe81e5a795.webp" width="100%" alt="Fluid Typography Scale &amp; Grid Lab — Swiss Fluid Typography &amp; CSS clamp() Lab built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/fluid-typography-scale-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A tactile Swiss Bauhaus editorial typography & responsive optical-grid workbench for design engineers and frontend developers. Styled on Warm Archival Paper with Carbon Ink, International Vermilion Grid Lines, and Baseline Cyan Overlays, it computes mathematically smooth responsive CSS `clamp()` fluid type scales across customizable min/max viewports and modular ratios (1.125 Minor Second to 1.618 Golden Ratio), pairs an interactive Viewport Scrubbing Specimen Stage (360px ↔ 1440px) with toggleable 4px/8px Baseline Grids, 12-Column Swiss Grids, a live Character-Measure (`45–75ch`) readability indicator, self-hosted Font Pairing Switcher, WCAG 2.1 AA/AAA Contrast Ratio Checker, and one-click Copy Production CSS `:root`, Tailwind `fontSize`, and W3C Design Tokens JSON.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Tool](../../types/tool.md) |
| Style | [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md), [Light](../../styles/light.md) |
| Effects | Interactive Diagram, Live Preview, Code Editor |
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

- An editorial design studio: set [BRAND] to your studio name, use [SPECIMEN_TITLE] for a client headline, and export the CSS tokens as the type foundation for the pitch.
- A design-system team: keep the Swiss grid and baseline overlays, set [DEFAULT_RATIO] to your house ratio, and paste the W3C JSON export into your token repository.
- A frontend developer building a publication: use the 45–75ch measure indicator to tune article line length, then copy the Tailwind fontSize export into the site config.
- A typography instructor: set [SYSTEM_TAG] to a lesson label, scrub the viewport stage in class to show how clamp() interpolation and modular ratios behave.

## FAQ

### How does the Fluid Typography Scale & Grid Lab calculate clamp() values?
The Fluid Typography Scale & Grid Lab computes each font size with CSS linear interpolation: clamp(minRem, interceptRem + slopeVw, maxRem). You set the min and max viewport widths and a modular ratio from 1.125 Minor Second to 1.618 Golden Ratio, and the workbench derives the intercept and slope so every step scales smoothly between those viewports. The resulting tokens are copy-ready for production CSS.

### Can I copy the generated type scale into Tailwind or design tokens?
Yes. The Fluid Typography Scale & Grid Lab exports three formats with one click: a production CSS :root block of clamp() custom properties, a Tailwind fontSize configuration, and W3C Design Tokens JSON. Each export reflects the ratios, viewport bounds and font pairing currently set in the workbench, so you can paste the output straight into your project without retyping values.

### What do the baseline grid, 12-column Swiss grid and line-measure indicator show?
The Fluid Typography Scale & Grid Lab overlays toggleable 4px and 8px baseline grids plus a 12-column Swiss grid on the live specimen stage, so you can check vertical rhythm and column alignment while scrubbing viewport widths from 360px to 1440px. A character-measure indicator grades line length against the 45–75ch readability range, flagging paragraphs that run too wide or too narrow.

### Does the template check color contrast for WCAG compliance?
The Fluid Typography Scale & Grid Lab includes a WCAG 2.1 contrast ratio checker that calculates relative luminance for your text and background colors and reports whether each pairing meets AA or AAA thresholds. You can test the Carbon Ink on Warm Archival Paper default or your own palette before exporting tokens, which helps keep the type system accessible at every scale step.

### Can I change the fonts and headline in the specimen stage?
The Fluid Typography Scale & Grid Lab ships with a self-hosted font pairing switcher covering Instrument Serif, Space Grotesk, Inter and JetBrains Mono, and you can swap pairings to preview the scale in each. The specimen headline is a variable, defaulting to Clarity Through Proportion & Rhythm, so you can replace it with your own editorial line and see how it sets across the fluid range.

### How do I build a fluid typography scale & grid lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add fluid-typography-scale-grid-lab, replace [BRAND], [SYSTEM_TAG], [DEFAULT_RATIO] and [SPECIMEN_TITLE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Fluid Typography Scale & Grid Lab website template demo?
The GridType Lab — Fluid Scale & Clamp Bench case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Fluid Typography Scale & Grid Lab website template use?
Fluid Typography Scale & Grid Lab is a single-page website template tailored for devtools and creative tool, built with Tailwind CSS, React and Vite and interactive diagram, live preview and code editor. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Fluid Typography Scale & Grid Lab website template free to use?
Fluid Typography Scale & Grid Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Fluid Typography Scale & Grid Lab website template work on mobile?
Yes. Every Fluid Typography Scale & Grid Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Fluid Typography Scale & Grid Lab on VibeFather](https://vibefather.ai/templates/fluid-typography-scale-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
