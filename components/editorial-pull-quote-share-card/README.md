# Editorial Pull-Quote Share Card

> Broadsheet pull-quote highlighter and share-card builder with four ink tints, serif/sans toggle, Markdown copy, and 2x PNG export.

<a href="https://vibefather.ai/components/editorial-pull-quote-share-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/editorial-pull-quote-share-card/183ed93f-bda1-4ad0-aff4-7befa1420fe3/webp.ff4dda74bc.webp" width="100%" alt="Editorial Pull-Quote Share Card — Broadsheet Pull-Quote Highlighter &amp; PNG Card built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/editorial-pull-quote-share-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Editorial Pull-Quote Share Card is a Pure Studio Stage broadsheet typography and share-card widget centered on warm archival newsprint with zero surrounding publication navigation, marketing hero copy, or footers. Framed by classic newspaper double rules, a crisp masthead folio line, and an ornamental typographic quotation glyph, the component renders an eloquent fictional pull-quote where every individual word is directly interactive: clicking any word paints or lifts a tactile highlighter ink streak across the phrase. Four calibrated broadsheet highlighter tints — Amber, Sage, Crimson, and Ink — instantly recolor all marked phrases with high-contrast legibility, paired with a crisp Serif and Editorial Sans typography toggle that shifts the voice between authoritative Playfair Display broadsheet print and contemporary Inter editorial clarity. A clean inline Edit toggle lets readers rewrite the quote, author name, and publication column live while preserving word-level highlights. At the base of the card, two practical creator actions deliver immediate utility: a 1-click Copy Markdown button formatting the quote and bolded highlights cleanly to the clipboard, and a genuine offline HTML5 Canvas 2x PNG exporter rendering a razor-sharp retina share card locally with zero backend or tainted fonts. Soft felt-marker click audio accompanies every highlight and swatch tap, while Mute, Controls, and a copyable shadcn and Tailwind React TypeScript snippet tuck cleanly into a collapsed bottom-right corner pill carrying data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Broadsheet, Editorial, Warm |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/editorial-pull-quote-share-card.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/editorial-pull-quote-share-card?case=183ed93f-bda1-4ad0-aff4-7befa1420fe3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/editorial-pull-quote-share-card/183ed93f-bda1-4ad0-aff4-7befa1420fe3/shot_desktop.18afc7a915.webp" width="100%" alt="Editorial Pull-Quote Share Card — Broadsheet essay pull-quote card, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Broadsheet essay pull-quote card</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/editorial-pull-quote-share-card?case=183ed93f-bda1-4ad0-aff4-7befa1420fe3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Broadsheet Publication Name | The Meridian Review |
| `[MASTHEAD_TAG]` | Editorial Desk / Column Tag | ISSUE XIV · DESIGN CRITICISM |
| `[DEFAULT_QUOTE]` | Default Pull-Quote Text | Clarity is never an accident of taste; it is the quiet discipline of removing what hesitates. |
| `[AUTHOR_NAME]` | Fictional Essayist Name | Arthur Pendelton |
| `[AUTHOR_ROLE]` | Author Editorial Byline | Chief Design Essayist |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/editorial-pull-quote-share-card.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add editorial-pull-quote-share-card`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A newsletter writer: set the brand to your publication, paste a line from your latest issue as the default quote, and export the 1:1 PNG for a social post.
- An essayist building a personal site: use the Edit toggle to compose pull-quotes on the page, then copy the Markdown blockquote straight into your draft.
- A design studio's case-study page: set the masthead tag to the project name and highlight the client's key sentence in Crimson for a quotable proof point.
- A book or podcast promo page: set the author name and role to the guest, drop their best line into the default quote, and export the 4:5 PNG.

## FAQ

### What can I actually do with the Editorial Pull-Quote Share Card once it's running?
The Editorial Pull-Quote Share Card lets you click any word in the quote to paint or lift a highlighter streak, switch between Amber, Sage, Crimson and Ink tints, toggle Serif and Editorial Sans typography, and edit the quote, author name and role inline. Two buttons then export the result: Copy Markdown with bolded highlights, and Download 2x PNG rendered on an offscreen canvas.

### Is the Editorial Pull-Quote Share Card template free to use?
The Editorial Pull-Quote Share Card is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and experiment with it yourself. Commercial or client work needs Pro, which also unlocks the full prompt and the demo source code. Every site is in English.

### How do I change the publication name, masthead tag and default quote in the template?
Set the brand, masthead tag, default quote, author name and author role in the template's content file rather than editing the component. The defaults are "The Meridian Review", "ISSUE XIV · DESIGN CRITICISM", a line about clarity being the discipline of removing what hesitates, and Arthur Pendelton as Chief Design Essayist. Visitors can still rewrite the quote live with the Edit toggle.

### Does the PNG export need a server or external fonts?
No. The Editorial Pull-Quote Share Card draws its PNG locally on an HTML5 canvas at 2x, after waiting for the self-hosted Playfair Display and Inter fonts to load. Because no external font CDN is used, the canvas is not tainted and the download works offline with no backend. Controls let you pick a 16:10, 1:1 or 4:5 card aspect ratio.

### Can I reuse just the quote card in my own React project?
Yes. The Editorial Pull-Quote Share Card is built as a standalone widget, separate from the corner controls, so the code drawer gives you a copy-ready shadcn and Tailwind CSS snippet in React and TypeScript with a one-click copy button. The stack is Vite, React, TypeScript, Tailwind CSS and lucide-react, installed with the VibeFather CLI.

### How do I install or reuse the Editorial Pull-Quote Share Card UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/editorial-pull-quote-share-card.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add editorial-pull-quote-share-card) and replace [BRAND], [MASTHEAD_TAG], [DEFAULT_QUOTE] and [AUTHOR_NAME] inside Claude Code, Cursor, or Codex.

### Does Editorial Pull-Quote Share Card work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Editorial Pull-Quote Share Card includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Editorial Pull-Quote Share Card in personal and commercial projects?
Editorial Pull-Quote Share Card's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Editorial Pull-Quote Share Card on VibeFather](https://vibefather.ai/components/editorial-pull-quote-share-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
