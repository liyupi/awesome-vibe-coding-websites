# Morphing Expandable Search Pill

> Pure studio-white porcelain-glass search pill that springs smoothly into a live-filtered quick search bar with Copy TSX.

<a href="https://vibefather.ai/templates/morphing-expandable-search-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/morphing-expandable-search-pill/9aeb7a4d-2c16-4746-9fce-070d0d89c7fe/webp.53143d2607.webp" width="100%" alt="Morphing Expandable Search Pill — White Glass Morphing Search Pill UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/morphing-expandable-search-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Morphing Expandable Search Pill is a pure-stage minimalist atomic UI component built for developers and design systems teams who need a fluid, sculptural quick-search bar that transitions cleanly between a compact trigger capsule and an expansive live-filtered search panel. Framed solo on a pure crisp studio white (#FFFFFF) full-viewport canvas with abundant calm gallery whitespace, the component opens pre-expanded at generous hero scale so the glowing search input, live category filter chips for All, Docs, Components, and Flows, and three instant-highlighted match rows are immediately legible. Clicking the collapse toggle or pressing Escape springs the entire porcelain-glass shell seamlessly into a compact floating Search pill, and clicking the pill or pressing the slash key expands it right back with smooth Hooke's-law spring physics. Live query filtering updates category counters in tabular monospace numerals, highlights matched character spans in warm sunlit amber, supports full ArrowUp, ArrowDown, and Enter keyboard selection, and pairs every transition with soft gesture-gated Web Audio micro-acoustics. All studio tools remain tucked inside one compact bottom-right floating corner pill: Controls reveals a unified four-finish switcher, live spring physics sliders, and a mute toggle, while Code opens a slide-over drawer with one-click Copy TSX for the fully isolated React 19 and Tailwind CSS 4 module. Swap the brand name, pill label, placeholder, and starter query variables in the centralized content file to adapt it to any workspace.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md), [Docs](../../types/docs.md) |
| Style | [Minimal](../../styles/minimal.md), [Glass](../../styles/glass.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/morphing-expandable-search-pill?case=9aeb7a4d-2c16-4746-9fce-070d0d89c7fe&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/morphing-expandable-search-pill/9aeb7a4d-2c16-4746-9fce-070d0d89c7fe/shot_desktop.5b2fa0d8aa.webp" width="100%" alt="Morphing Expandable Search Pill — Design system quick search, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design system quick search</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/morphing-expandable-search-pill?case=9aeb7a4d-2c16-4746-9fce-070d0d89c7fe&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Copy [prompt.md](prompt.md), or run `npx vibefather add morphing-expandable-search-pill` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a morphing expandable search pill website template with AI?
Copy the prompt from this page or run npx vibefather add morphing-expandable-search-pill, replace [BRAND], [PILL_LABEL], [SEARCH_PLACEHOLDER] and [INITIAL_QUERY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Morphing Expandable Search Pill website template demo?
The Design system quick search case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Morphing Expandable Search Pill website template use?
Morphing Expandable Search Pill is a single-page website template tailored for showcasing work and product launches, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Morphing Expandable Search Pill website template for a client or a business?
The Morphing Expandable Search Pill website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Morphing Expandable Search Pill website template work on mobile?
Yes. Every Morphing Expandable Search Pill build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Morphing Expandable Search Pill on VibeFather](https://vibefather.ai/templates/morphing-expandable-search-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
