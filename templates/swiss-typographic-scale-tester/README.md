# Swiss Typographic Scale Tester

> Sharp-cornered Swiss typography hierarchy inspector with base-size slider, modular scale presets, vermilion px/rem badges, and Copy CSS.

<a href="https://vibefather.ai/templates/swiss-typographic-scale-tester?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/swiss-typographic-scale-tester/deaef2f5-9049-4fab-bdf0-3578d2974e23/webp.7d339306c5.webp" width="100%" alt="Swiss Typographic Scale Tester — Swiss Modular Type Scale Inspector Widget built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/swiss-typographic-scale-tester?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Swiss Typographic Scale Tester is an austere International Typographic Style utility component centered on a uniform Swiss alabaster studio canvas. Freed from surrounding page navigation, hero marketing copy, or footers, the sharp-cornered 2px architectural card arranges a live modular hierarchy workbench divided by crisp 1px ink hairlines. Designers and frontend engineers can scrub the Base Font Size slider smoothly from 14px to 20px and switch instantly across four mathematical ratios — 1.125 Minor, 1.250 Major, 1.333 Fourth, and 1.618 Golden — watching every stacked Display, H1, H2, Body, and Caption specimen recalibrate with razor-sharp mathematical fidelity. Each row pairs its live rendered specimen with a signature signal-vermilion badge reporting exact pixel size, rem value, and calculated line-height in aligned tabular monospace figures. A dedicated one-click Copy CSS Custom Properties button exports ready-to-paste root design tokens with immediate inline confirmation, while specimen text remains click-to-edit right inside the card for rapid hierarchy checks. Crafted in React, TypeScript, and Tailwind CSS with self-hosted Inter and IBM Plex Mono fonts and zero external network calls, it tucks display Controls and a clean copyable shadcn and Tailwind React TypeScript component snippet into a collapsed bottom-right corner capsule marked with data-vf-stage-chrome.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Visual Generator](../../types/visual-asset.md) |
| Style | [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md) |
| Effects | Micro-interactions |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/swiss-typographic-scale-tester?case=deaef2f5-9049-4fab-bdf0-3578d2974e23&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/swiss-typographic-scale-tester/deaef2f5-9049-4fab-bdf0-3578d2974e23/shot_desktop.0f78d2fb74.webp" width="100%" alt="Swiss Typographic Scale Tester — Modular grid type inspector, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Modular grid type inspector</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/swiss-typographic-scale-tester?case=deaef2f5-9049-4fab-bdf0-3578d2974e23&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Swiss Design Studio Name | Helvetik Studio |
| `[CARD_TITLE]` | Inspector Card Heading | Typographic Scale |
| `[SPEC_CODE]` | Grid System Reference Tag | GRID / RATIO-01 |
| `[SAMPLE_HEADLINE]` | Display Specimen Phrase | Form follows grid |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add swiss-typographic-scale-tester` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- For a design system team: set [BRAND] to your library name, change [CARD_TITLE] to your scale name, and paste the copied CSS tokens straight into your root stylesheet.
- For a typography workshop: set [SAMPLE_HEADLINE] to a teaching phrase and use the ratio buttons to show students how 1.125 Minor and 1.618 Golden diverge across five levels.
- For a freelance frontend developer pitching a rebrand: set [BRAND] to the client, edit each specimen to their headline copy, and export the tokens as evidence of the proposed hierarchy.
- For an editorial studio: set [SPEC_CODE] to your grid reference, adjust the weight preset, and embed the card in a process page that documents how your publication's type scale was chosen.

## FAQ

### What does the Swiss Typographic Scale Tester actually calculate for each type level?
The Swiss Typographic Scale Tester computes five levels from your base size and chosen ratio: Display, H1, H2, Body and Caption. Each row shows the live rendered specimen next to a vermilion badge with the exact pixel size, the rem value and the calculated line-height, so you can see how a 1.250 Major or 1.618 Golden ratio changes every step before you commit to tokens.

### How do I get the type scale values out of the tester and into my own project?
Press the Copy CSS button in the Swiss Typographic Scale Tester and it writes a set of root CSS custom properties to your clipboard, covering the base size, the ratio and the Display through Caption tokens with rem values and pixel comments. A small preview pill shows the Display and H1 tokens inline, and the corner capsule offers a copyable React and Tailwind CSS component snippet.

### Can I change the specimen text and base size to match my own brand?
Yes. The Swiss Typographic Scale Tester lets you scrub the base font size slider from 14px to 20px and click any specimen line to edit it in place, so you can test your own headline instead of the default phrase. The controls capsule also holds font weight presets, a root rem base switch and a reset, and the brand name, card title and grid tag are variables in the prompt.

### Is the Swiss Typographic Scale Tester free to use?
The Swiss Typographic Scale Tester is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, while commercial and client work needs Pro. You can add it to a project with the VibeFather command line, and the demo was built by Claude Opus 5.6 in Claude Code.

### Does the tester load any external fonts or make network requests?
The Swiss Typographic Scale Tester self-hosts Inter and IBM Plex Mono, so the grotesque specimens and the monospace px and rem badges render without external font links or network calls. It is a single-page React and Tailwind CSS build with no backend, which means the whole inspector can be dropped into a design system documentation page or shared as a static file.

### How do I build a swiss typographic scale tester website template with AI?
Copy the prompt from this page or run npx vibefather add swiss-typographic-scale-tester, replace [BRAND], [CARD_TITLE], [SPEC_CODE] and [SAMPLE_HEADLINE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Swiss Typographic Scale Tester website template demo?
The Modular grid type inspector case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Swiss Typographic Scale Tester website template use?
Swiss Typographic Scale Tester is a single-page website template tailored for showcasing work and teaching & explaining, built with React and Tailwind CSS and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Swiss Typographic Scale Tester website template for a client or a business?
The Swiss Typographic Scale Tester website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Swiss Typographic Scale Tester website template work on mobile?
Yes. Every Swiss Typographic Scale Tester build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Swiss Typographic Scale Tester on VibeFather](https://vibefather.ai/templates/swiss-typographic-scale-tester?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
