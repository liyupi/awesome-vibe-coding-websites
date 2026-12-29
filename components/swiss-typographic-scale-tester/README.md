# Swiss Typographic Scale Tester

> Sharp-cornered Swiss typography hierarchy inspector with base-size slider, modular scale presets, vermilion px/rem badges, and Copy CSS.

<a href="https://vibefather.ai/components/swiss-typographic-scale-tester?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/swiss-typographic-scale-tester/deaef2f5-9049-4fab-bdf0-3578d2974e23/webp.7d339306c5.webp" width="100%" alt="Swiss Typographic Scale Tester — Swiss Modular Type Scale Inspector Widget built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/swiss-typographic-scale-tester?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Swiss Typographic Scale Tester is an austere International Typographic Style utility component centered on a uniform Swiss alabaster studio canvas. Freed from surrounding page navigation, hero marketing copy, or footers, the sharp-cornered 2px architectural card arranges a live modular hierarchy workbench divided by crisp 1px ink hairlines. Designers and frontend engineers can scrub the Base Font Size slider smoothly from 14px to 20px and switch instantly across four mathematical ratios — 1.125 Minor, 1.250 Major, 1.333 Fourth, and 1.618 Golden — watching every stacked Display, H1, H2, Body, and Caption specimen recalibrate with razor-sharp mathematical fidelity. Each row pairs its live rendered specimen with a signature signal-vermilion badge reporting exact pixel size, rem value, and calculated line-height in aligned tabular monospace figures. A dedicated one-click Copy CSS Custom Properties button exports ready-to-paste root design tokens with immediate inline confirmation, while specimen text remains click-to-edit right inside the card for rapid hierarchy checks. Crafted in React, TypeScript, and Tailwind CSS with self-hosted Inter and IBM Plex Mono fonts and zero external network calls, it tucks display Controls and a clean copyable shadcn and Tailwind React TypeScript component snippet into a collapsed bottom-right corner capsule marked with data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Swiss, Minimal, Editorial |
| Effects | Micro-interactions |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/swiss-typographic-scale-tester.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/swiss-typographic-scale-tester?case=deaef2f5-9049-4fab-bdf0-3578d2974e23&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/swiss-typographic-scale-tester/deaef2f5-9049-4fab-bdf0-3578d2974e23/shot_desktop.0f78d2fb74.webp" width="100%" alt="Swiss Typographic Scale Tester — Modular grid type inspector, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Modular grid type inspector</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/swiss-typographic-scale-tester?case=deaef2f5-9049-4fab-bdf0-3578d2974e23&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/swiss-typographic-scale-tester.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add swiss-typographic-scale-tester`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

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

### How do I install or reuse the Swiss Typographic Scale Tester UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/swiss-typographic-scale-tester.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add swiss-typographic-scale-tester) and replace [BRAND], [CARD_TITLE], [SPEC_CODE] and [SAMPLE_HEADLINE] inside Claude Code, Cursor, or Codex.

### Does Swiss Typographic Scale Tester work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Swiss Typographic Scale Tester includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Swiss Typographic Scale Tester in personal and commercial projects?
Swiss Typographic Scale Tester's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Swiss Typographic Scale Tester on VibeFather](https://vibefather.ai/components/swiss-typographic-scale-tester?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
