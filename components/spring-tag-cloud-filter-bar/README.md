# Spring Tag Cloud Filter Bar

> Playful multi-select facet filter card with 10 tactile category chips, spring bounce, Match Any/All toggle, and live result chips.

<a href="https://vibefather.ai/components/spring-tag-cloud-filter-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/spring-tag-cloud-filter-bar/1108fb27-53cd-42c1-b6e0-5cdcccc5d090/webp.a21745be5f.webp" width="100%" alt="Spring Tag Cloud Filter Bar — Playful Multi-Select Spring Tag Filter Card built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/spring-tag-cloud-filter-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Spring Tag Cloud Filter Bar is an airy, tactile multi-select facet filter card presented centered on a pure crisp white studio canvas. Built without surrounding directory navbars, marketing copy, or footers, the bento-proportioned card organizes ten clickable category chips — All, Design Systems, 3D Shaders, 60fps Motion, Typography, Audio, CLI Tools, Glass, Bento, and Tokens — each paired with a live tabular count badge reflecting an underlying library of fictional creative kits. Selecting or deselecting any chip triggers a silky physical spring bounce, illuminates the chip with a distinct accent hue and check mark, and emits a gentle gesture-gated Web Audio pop click. At the top right sits a sliding segmented toggle switching instantaneously between Match Any and Match All logic alongside a crisp Reset pill whenever filters are active. Directly beneath the tag cloud, a live filtered preview tray renders compact, color-coded result chips that animate smoothly in and out as selections narrow or widen, including a friendly one-click Clear Filters prompt if an intersection yields zero matches. Engineered in React, TypeScript, and Tailwind CSS with self-hosted Plus Jakarta Sans, Inter, and JetBrains Mono fonts and zero external network calls, it tucks sound mute, Controls, and a clean copyable shadcn and Tailwind React TypeScript snippet into a collapsed bottom-right corner capsule marked with data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Minimal, Playful, Bento Grid |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/spring-tag-cloud-filter-bar.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/spring-tag-cloud-filter-bar?case=1108fb27-53cd-42c1-b6e0-5cdcccc5d090&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/spring-tag-cloud-filter-bar/1108fb27-53cd-42c1-b6e0-5cdcccc5d090/shot_desktop.52a5843029.webp" width="100%" alt="Spring Tag Cloud Filter Bar — Creative kit facet filter, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Creative kit facet filter</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/spring-tag-cloud-filter-bar?case=1108fb27-53cd-42c1-b6e0-5cdcccc5d090&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Resource Library Name | Kite Shelf |
| `[FILTER_TITLE]` | Filter Card Heading | Explore Components |
| `[CATALOG_TAG]` | Collection Counter Label | 14 CURATED KITS |
| `[RESET_LABEL]` | Reset Pill Copy | Reset |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/spring-tag-cloud-filter-bar.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add spring-tag-cloud-filter-bar`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A design-system team: set [BRAND] to your library name, rename the ten chips to your component families and point the result chips at your real published packages.
- A SaaS documentation site: use the card as a docs index, set [FILTER_TITLE] to your guides section and swap the sample kits for your article titles and topic tags.
- A freelance designer's portfolio: replace the fictional kits with your own projects, keep the Match Any and Match All toggle and tag each project with the work it shows.
- An indie maker's tool directory: set [CATALOG_TAG] to your listing count and rewrite the content file with your tools, keeping the spring bounce and Web Audio pops as the browsing feel.

## FAQ

### What does the Spring Tag Cloud Filter Bar template include out of the box?
The Spring Tag Cloud Filter Bar template is a single-page React and Tailwind CSS component: one centered bento card on a pure white canvas with ten counted category chips, a sliding Match Any and Match All toggle, a Reset pill, and a live tray of compact result chips with category color dots. It ships with a fictional creative kit library so every chip shows a real count, and it pre-selects two chips on load so the active state is visible immediately.

### How do I replace the example kits and category chips with my own catalog?
The Spring Tag Cloud Filter Bar template keeps its sample data in one content file, so you swap the fictional kit list and the ten chip labels there and the counts, result chips and empty-state message follow automatically. Set [BRAND], [FILTER_TITLE], [CATALOG_TAG] and [RESET_LABEL] to your own wording, then rewrite any headline or label that still refers to the old catalog so the copy matches your items.

### Does the Spring Tag Cloud Filter Bar template make sound when you click a chip?
Yes, and only after a gesture. The Spring Tag Cloud Filter Bar template synthesizes short Web Audio pops in the browser with no audio files: an upward pop when a chip is selected, a softer downward one when deselected, a tick for the Match Any and Match All switch and a two-note pluck on Reset. A mute toggle sits in the collapsed corner capsule, and nothing plays until the visitor clicks.

### What happens when a Match All combination returns no results?
The Spring Tag Cloud Filter Bar template shows a short empty-state message in the result tray telling visitors that no items match every selected tag, with a one-click option to switch to Match Any or reset. Because the sample library is tagged across all nine facets, intersections usually return something, but the empty state is there for narrow combinations and for your own catalog.

### Is the Spring Tag Cloud Filter Bar template free to use?
The Spring Tag Cloud Filter Bar template is a free template: its prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial work and client projects need Pro, which also covers the source code of the demos. You can add the template to a project with the VibeFather command line tool and open the live demo built with Claude Code.

### How do I install or reuse the Spring Tag Cloud Filter Bar UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/spring-tag-cloud-filter-bar.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add spring-tag-cloud-filter-bar) and replace [BRAND], [FILTER_TITLE], [CATALOG_TAG] and [RESET_LABEL] inside Claude Code, Cursor, or Codex.

### Does Spring Tag Cloud Filter Bar work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Spring Tag Cloud Filter Bar includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Spring Tag Cloud Filter Bar in personal and commercial projects?
Spring Tag Cloud Filter Bar's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Spring Tag Cloud Filter Bar on VibeFather](https://vibefather.ai/components/spring-tag-cloud-filter-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
