# Spring Tag Cloud Filter Bar

> Playful multi-select facet filter card with 10 tactile category chips, spring bounce, Match Any/All toggle, and live result chips.

<a href="https://vibefather.ai/templates/spring-tag-cloud-filter-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/spring-tag-cloud-filter-bar/1108fb27-53cd-42c1-b6e0-5cdcccc5d090/webp.a21745be5f.webp" width="100%" alt="Spring Tag Cloud Filter Bar — Playful Multi-Select Spring Tag Filter Card built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/spring-tag-cloud-filter-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Spring Tag Cloud Filter Bar is an airy, tactile multi-select facet filter card presented centered on a pure crisp white studio canvas. Built without surrounding directory navbars, marketing copy, or footers, the bento-proportioned card organizes ten clickable category chips — All, Design Systems, 3D Shaders, 60fps Motion, Typography, Audio, CLI Tools, Glass, Bento, and Tokens — each paired with a live tabular count badge reflecting an underlying library of fictional creative kits. Selecting or deselecting any chip triggers a silky physical spring bounce, illuminates the chip with a distinct accent hue and check mark, and emits a gentle gesture-gated Web Audio pop click. At the top right sits a sliding segmented toggle switching instantaneously between Match Any and Match All logic alongside a crisp Reset pill whenever filters are active. Directly beneath the tag cloud, a live filtered preview tray renders compact, color-coded result chips that animate smoothly in and out as selections narrow or widen, including a friendly one-click Clear Filters prompt if an intersection yields zero matches. Engineered in React, TypeScript, and Tailwind CSS with self-hosted Plus Jakarta Sans, Inter, and JetBrains Mono fonts and zero external network calls, it tucks sound mute, Controls, and a clean copyable shadcn and Tailwind React TypeScript snippet into a collapsed bottom-right corner capsule marked with data-vf-stage-chrome.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [Docs](../../types/docs.md) |
| Style | [Minimal](../../styles/minimal.md), [Playful](../../styles/playful.md), [Bento Grid](../../styles/bento.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/spring-tag-cloud-filter-bar?case=1108fb27-53cd-42c1-b6e0-5cdcccc5d090&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/spring-tag-cloud-filter-bar/1108fb27-53cd-42c1-b6e0-5cdcccc5d090/shot_desktop.52a5843029.webp" width="100%" alt="Spring Tag Cloud Filter Bar — Creative kit facet filter, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Creative kit facet filter</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/spring-tag-cloud-filter-bar?case=1108fb27-53cd-42c1-b6e0-5cdcccc5d090&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Copy [prompt.md](prompt.md), or run `npx vibefather add spring-tag-cloud-filter-bar` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a spring tag cloud filter bar website template with AI?
Copy the prompt from this page or run npx vibefather add spring-tag-cloud-filter-bar, replace [BRAND], [FILTER_TITLE], [CATALOG_TAG] and [RESET_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Spring Tag Cloud Filter Bar website template demo?
The Creative kit facet filter case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Spring Tag Cloud Filter Bar website template use?
Spring Tag Cloud Filter Bar is a single-page website template tailored for data & metrics and showcasing work, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Spring Tag Cloud Filter Bar website template for a client or a business?
The Spring Tag Cloud Filter Bar website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Spring Tag Cloud Filter Bar website template work on mobile?
Yes. Every Spring Tag Cloud Filter Bar build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Spring Tag Cloud Filter Bar on VibeFather](https://vibefather.ai/templates/spring-tag-cloud-filter-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
