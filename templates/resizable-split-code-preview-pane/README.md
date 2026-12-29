# Resizable Split Code Preview Pane <sup>PRO</sup>

> Minimal dual-pane code and preview workbench with magnetic draggable divider, ratio pills, and live CSS tokens.

<a href="https://vibefather.ai/templates/resizable-split-code-preview-pane?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/resizable-split-code-preview-pane/8a77d26f-f2b3-4d05-b84d-e7b57ca4e9f6/webp.3ec635e492.webp" width="100%" alt="Resizable Split Code Preview Pane — Minimal Resizable Split Code &amp; Live Preview built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/resizable-split-code-preview-pane?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A Pure Studio Stage standalone developer documentation and design-system workbench component crafted for UI library docs, interactive design token guides, component playgrounds, and minimal developer tools. Centered on a uniform crisp alabaster porcelain canvas with generous architectural whitespace and zero surrounding page chrome, the sleek dual-pane bento card pairs a syntax-highlighted CSS token editor on the left with a live rendered mini UI card preview on the right, separated by a tactile vertical resize handle. Dragging the center handle smoothly resizes both panes between 30% and 70% with subtle magnetic detents and visual snap dots at 35%, 50%, and 65%, accompanied by a crisp floating percentage badge and three instant quick ratio pills—35/65, 50/50, and 65/35—right in the card toolbar. Inside the left code pane, every core CSS custom property value is directly interactive: clicking the accent color token cycles or picks between Cobalt Indigo, Emerald, Rose Coral, and Warm Amber; clicking border radius switches smoothly among 8px, 16px, and 24px; and clicking backdrop blur toggles 0px, 12px, and 24px frosted glass refraction. Every single click immediately re-renders the translucent mini UI telemetry card in the right pane over a geometric architectural lattice so color, corner geometry, and optical blur shifts read unmistakably at a glance. Subtle gesture-gated Web Audio adds delicate magnetic snap ticks, while Sound Mute, Controls, and a clean decoupled shadcn/Tailwind React TypeScript code drawer stay collapsed inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | UI Component, [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md), [Terminal](../../styles/terminal.md), [Bento Grid](../../styles/bento.md) |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/resizable-split-code-preview-pane?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/resizable-split-code-preview-pane?case=8a77d26f-f2b3-4d05-b84d-e7b57ca4e9f6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/resizable-split-code-preview-pane/8a77d26f-f2b3-4d05-b84d-e7b57ca4e9f6/shot_desktop.5ff18e1944.webp" width="100%" alt="Resizable Split Code Preview Pane — Draftframe Token Workbench, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Draftframe Token Workbench</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/resizable-split-code-preview-pane?case=8a77d26f-f2b3-4d05-b84d-e7b57ca4e9f6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional design-system brand name used in title and exported TSX comments | Draftframe UI |
| `[TOKEN_FILE]` | CSS token filename shown in the split-pane toolbar | draftframe-tokens.css |
| `[PREVIEW_CARD_TITLE]` | Headline of the live rendered mini UI card in the right preview pane | Realtime Sync Node |
| `[PREVIEW_METRIC]` | Live telemetry figure shown inside the preview mini card | 14ms p95 · Healthy |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/resizable-split-code-preview-pane?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A UI library team: set [BRAND] to your library name, point [TOKEN_FILE] at your tokens file, and swap the accent, radius and blur options for your real design tokens.
- A SaaS product designer: rename [PREVIEW_CARD_TITLE] and [PREVIEW_METRIC] to a live status widget from your app so the preview card shows your own component.
- A frontend instructor: keep the 35/65, 50/50 and 65/35 pills and walk students through how one accent or radius change redraws the whole preview card.
- A component playground for a docs site: embed the workbench card on a token reference page and let readers copy the exported React and Tailwind CSS snippet.

## FAQ

### How do I add a resizable split code preview pane to my own design system docs?
Run npx vibefather add resizable-split-code-preview-pane, then set [BRAND], [TOKEN_FILE], [PREVIEW_CARD_TITLE] and [PREVIEW_METRIC] in the content file. The workbench ships as one self-contained card with a dark CSS token editor on the left, a live preview on the right, a draggable vertical divider, and three ratio pills, so you can drop it into a documentation page without headers, navbars or footers.

### Can visitors drag the divider and click the CSS tokens to change the preview?
Yes. The Resizable Split Code Preview Pane divider drags between 30% and 70% with magnetic snap dots at 35%, 50% and 65%, a floating percentage badge, and keyboard support with ArrowLeft, ArrowRight, Home and End. Clicking the --accent, --radius or --blur values in the code, or the option pills beneath them, re-renders the preview card immediately so color, corner radius and frosted blur are visible at a glance.

### What do I need to change first to make the Resizable Split Code Preview Pane match my brand?
Start with the four variables: [BRAND] appears in the title and the exported code comments, [TOKEN_FILE] is the CSS filename in the toolbar, and [PREVIEW_CARD_TITLE] plus [PREVIEW_METRIC] fill the mini preview card. After that, edit the accent swatches, radius steps and blur steps in the token presets so the clickable options match your own design tokens.

### Is the Resizable Split Code Preview Pane usable for client work or a commercial product?
The Resizable Split Code Preview Pane is a Pro template on VibeFather. Pro members see the full prompt and get the demo source code, and commercial or client use requires Pro. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0.

### Where does the sound come from, and can I turn the snap ticks off?
The Resizable Split Code Preview Pane synthesizes its magnetic detent clicks and token toggle ticks with Web Audio inside the browser, so there are no audio files to host, and sound only starts after a direct click or drag. A Sound mute toggle sits in the floating corner pill, alongside a Controls popover and a Code drawer that exports a React and Tailwind CSS snippet.

### How do I build a resizable split code preview pane website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add resizable-split-code-preview-pane, replace [BRAND], [TOKEN_FILE], [PREVIEW_CARD_TITLE] and [PREVIEW_METRIC] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Resizable Split Code Preview Pane website template demo?
The Draftframe Token Workbench case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Resizable Split Code Preview Pane website template use?
Resizable Split Code Preview Pane is a single-page website template tailored for showcasing work and teaching & explaining, built with React and Tailwind CSS and drag & physics, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Resizable Split Code Preview Pane website template free to use?
Resizable Split Code Preview Pane is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Resizable Split Code Preview Pane website template work on mobile?
Yes. Every Resizable Split Code Preview Pane build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Resizable Split Code Preview Pane on VibeFather](https://vibefather.ai/templates/resizable-split-code-preview-pane?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
