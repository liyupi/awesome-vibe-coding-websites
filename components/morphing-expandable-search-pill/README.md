# Morphing Expandable Search Pill

> Pure studio-white porcelain-glass search pill that springs smoothly into a live-filtered quick search bar with Copy TSX.

<a href="https://vibefather.ai/components/morphing-expandable-search-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/morphing-expandable-search-pill/9aeb7a4d-2c16-4746-9fce-070d0d89c7fe/webp.53143d2607.webp" width="100%" alt="Morphing Expandable Search Pill — White Glass Morphing Search Pill UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/morphing-expandable-search-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Morphing Expandable Search Pill is a pure-stage minimalist atomic UI component built for developers and design systems teams who need a fluid, sculptural quick-search bar that transitions cleanly between a compact trigger capsule and an expansive live-filtered search panel. Framed solo on a pure crisp studio white (#FFFFFF) full-viewport canvas with abundant calm gallery whitespace, the component opens pre-expanded at generous hero scale so the glowing search input, live category filter chips for All, Docs, Components, and Flows, and three instant-highlighted match rows are immediately legible. Clicking the collapse toggle or pressing Escape springs the entire porcelain-glass shell seamlessly into a compact floating Search pill, and clicking the pill or pressing the slash key expands it right back with smooth Hooke's-law spring physics. Live query filtering updates category counters in tabular monospace numerals, highlights matched character spans in warm sunlit amber, supports full ArrowUp, ArrowDown, and Enter keyboard selection, and pairs every transition with soft gesture-gated Web Audio micro-acoustics. All studio tools remain tucked inside one compact bottom-right floating corner pill: Controls reveals a unified four-finish switcher, live spring physics sliders, and a mute toggle, while Code opens a slide-over drawer with one-click Copy TSX for the fully isolated React 19 and Tailwind CSS 4 module. Swap the brand name, pill label, placeholder, and starter query variables in the centralized content file to adapt it to any workspace.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Minimal, Glass |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/morphing-expandable-search-pill.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/morphing-expandable-search-pill?case=9aeb7a4d-2c16-4746-9fce-070d0d89c7fe&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/morphing-expandable-search-pill/9aeb7a4d-2c16-4746-9fce-070d0d89c7fe/shot_desktop.5b2fa0d8aa.webp" width="100%" alt="Morphing Expandable Search Pill — Design system quick search, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design system quick search</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/morphing-expandable-search-pill?case=9aeb7a4d-2c16-4746-9fce-070d0d89c7fe&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Workspace / Docs Brand Name | Porcelain Index |
| `[PILL_LABEL]` | Collapsed Pill Trigger Label | Search |
| `[SEARCH_PLACEHOLDER]` | Expanded Input Placeholder | Search docs, components, or flows... |
| `[INITIAL_QUERY]` | Initial Pre-Populated Query | Spring |
| `[AUDIENCE]` | Target Builder Audience | Frontend engineers and design systems teams |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/morphing-expandable-search-pill.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add morphing-expandable-search-pill`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A developer docs site: set BRAND to your product name and replace the local search index with your own Docs, Components and Flows entries.
- A design system team: point PILL_LABEL at your component library and swap the category chips for your real component groups and counters.
- A SaaS launch page: set INITIAL_QUERY to a feature name so three highlighted matches appear on load, and use the pill as a quick command launcher.
- A portfolio for a frontend engineer: set BRAND to your name, change SEARCH_PLACEHOLDER to your project topics, and embed the pill as a live demo of your interaction work.

## FAQ

### Is the Morphing Expandable Search Pill template free to use?
The Morphing Expandable Search Pill template is free. Its prompt and DESIGN.md are available under CC BY-NC 4.0 for personal, non-commercial use. Commercial or client projects require Pro, which also gives you the full prompt and the demo source code. The page shows the brief, stack and variables publicly, and you can add the template to a project with the VibeFather CLI command.

### How do I change the brand name, pill label and starter query in the search pill?
Open the centralized content file and edit four variables: BRAND sets the workspace or docs name, PILL_LABEL is the word shown in the collapsed pill, SEARCH_PLACEHOLDER is the prompt inside the expanded input, and INITIAL_QUERY is the query pre-filled on load. Changing them updates both the live preview and the TSX you copy out, so the exported component matches your workspace.

### Can I copy the search pill into my own React and Tailwind CSS project?
Yes. The search pill is built as an isolated module, separate from the demo controls, code drawer and floating corner pill. Open the Code drawer in the bottom-right corner pill and use Copy TSX to take the self-contained component into any project using React and Tailwind CSS. The category chips and match rows travel with it, and the four studio finishes are driven by one finish attribute.

### Does the search pill support keyboard navigation and shortcuts?
The Morphing Expandable Search Pill supports full keyboard control. Pressing the slash key or Cmd/Ctrl+K expands and focuses the search bar from the collapsed pill, Escape clears the query or collapses it back, and ArrowUp, ArrowDown and Enter move through and select matches. On touchscreens the shortcut badges are hidden, and reduced-motion settings swap the spring morph for a short direct transition.

### How do I tune the spring animation and sound on the search pill?
Open the Controls popover from the bottom-right floating pill. It holds a four-finish switcher, live spring physics sliders for stiffness, damping and morph overshoot, and a mute toggle for the gesture-gated Web Audio micro-acoustics. The sliders adjust the Hooke's-law spring that morphs the shell between the compact pill and the expanded panel, and the sound only plays after a user gesture.

### How do I install or reuse the Morphing Expandable Search Pill UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/morphing-expandable-search-pill.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add morphing-expandable-search-pill) and replace [BRAND], [PILL_LABEL], [SEARCH_PLACEHOLDER] and [INITIAL_QUERY] inside Claude Code, Cursor, or Codex.

### Does Morphing Expandable Search Pill work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Morphing Expandable Search Pill includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Morphing Expandable Search Pill in personal and commercial projects?
Morphing Expandable Search Pill's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Morphing Expandable Search Pill on VibeFather](https://vibefather.ai/components/morphing-expandable-search-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
