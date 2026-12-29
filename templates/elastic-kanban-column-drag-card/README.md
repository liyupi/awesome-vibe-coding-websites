# Elastic Kanban Column Drag Card <sup>PRO</sup>

> Tactile 3-column mini sprint Kanban widget with pointer drag-and-drop, spring lift tilt, quick task composer, and drop audio.

<a href="https://vibefather.ai/templates/elastic-kanban-column-drag-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/elastic-kanban-column-drag-card/0d6b353f-97a6-4370-9b67-7787eb2c8cf8/webp.f0129e4686.webp" width="100%" alt="Elastic Kanban Column Drag Card — Tactile 3-Column Spring Kanban Drag Widget built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/elastic-kanban-column-drag-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Elastic Kanban Column Drag Card is a tactile, minimal standalone project-board component framed on a uniform crisp porcelain studio canvas. Designed without surrounding app chrome, sidebars, marketing copy, or footers, the centered bento-proportioned card houses a sleek 3-column mini sprint workspace spanning To Do, In Progress, and Shipped. Five realistic product engineering tasks open ready to move, each dressed with a crisp issue key, color-coded priority dot chip, concise effort tag, and hover-revealed directional advance arrows alongside true pointer drag-and-drop across columns. Grabbing any card lifts it onto a softly elevated spring plane with subtle horizontal velocity tilt, draws a precision dashed magnetic target slot inside the destination lane, and snaps cleanly into place with a live tabular column counter update and a quiet gesture-gated Web Audio mechanical detent click. Teams can also add fresh tasks right inside the card using the inline Quick Task composer with priority cycling and Enter-to-create keyboard flow. Built in React, TypeScript, and Tailwind CSS with self-hosted Plus Jakarta Sans, Inter, and JetBrains Mono fonts and zero external network calls, it tucks sound mute, physics/density Controls, and a clean copyable shadcn and Tailwind React TypeScript component snippet inside a collapsed bottom-right corner capsule marked with data-vf-stage-chrome.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md), [Bento Grid](../../styles/bento.md), [Tactile](../../styles/tactile.md) |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/elastic-kanban-column-drag-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/elastic-kanban-column-drag-card?case=0d6b353f-97a6-4370-9b67-7787eb2c8cf8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/elastic-kanban-column-drag-card/0d6b353f-97a6-4370-9b67-7787eb2c8cf8/shot_desktop.927773a4e6.webp" width="100%" alt="Elastic Kanban Column Drag Card — Design system sprint board, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design system sprint board</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/elastic-kanban-column-drag-card?case=0d6b353f-97a6-4370-9b67-7787eb2c8cf8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Product Studio Name | Veltrix Labs |
| `[BOARD_TITLE]` | Mini Sprint Widget Title | Core UI Sprint |
| `[SPRINT_CODE]` | Cycle Badge Label | SPRINT 14 |
| `[QUICK_ADD_LABEL]` | Inline Task Composer Trigger | Quick Task |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/elastic-kanban-column-drag-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A design systems team: set BRAND to your studio, rename the three lanes to Backlog, Review and Released, and swap the five sample tasks for your current component work.
- A freelance frontend developer: use the Quick Task composer for client requests, label the sprint code with the engagement name, and export the TSX snippet into each project.
- A product engineering squad: replace the fictional VLT issue keys with your real tracker prefixes and set priority chips to match your team's triage levels.
- A developer tools startup: retitle the board to your release cycle, adjust the spring tilt and density controls, and keep the drop audio for internal demo videos.

## FAQ

### How do I add a quick task composer to a Kanban board built with AI?
The Elastic Kanban Column Drag Card template ships with an inline composer built into the bottom of the To Do lane. Click the Quick Task trigger, type a title, cycle the priority chip between Normal, High and Urgent, then press Enter to create the card. The new task gets an auto-incremented issue key, the column counter pill updates immediately, and a soft chime plays. Escape cancels the composer without adding anything.

### Can I change the Kanban card to use my own brand name and sprint title?
Yes. The Elastic Kanban Column Drag Card template exposes four prompt variables: BRAND for the studio name shown in the page title and exported component header, BOARD_TITLE for the mini sprint widget title, SPRINT_CODE for the monospace cycle badge, and QUICK_ADD_LABEL for the inline composer trigger. Set them before generating, or edit the single content file afterward so every label updates without touching the layout.

### How does the drag-and-drop work in the Elastic Kanban Column Drag Card?
The Elastic Kanban Column Drag Card template uses pointer events with pointer capture and a small drag threshold, so a click never starts a drag by accident. Grabbing a card lifts it onto a spring plane with a subtle velocity-based tilt, leaves a dashed target slot in the destination lane, and snaps it into place on release. Each card also has click-to-advance arrows for keyboard and touch users.

### Where can I get the React and Tailwind CSS source for this Kanban component?
The full prompt for the Elastic Kanban Column Drag Card template is available to Pro members, and the demo source code comes with Pro. The live demo also includes a collapsed corner capsule with a Code drawer that exports a copy-ready React TypeScript and Tailwind CSS component snippet, so you can paste the board into an existing project without the surrounding stage.

### Can I use the Elastic Kanban Column Drag Card for a client project?
Commercial and client use of the Elastic Kanban Column Drag Card template requires Pro. Free templates on VibeFather, along with every DESIGN.md, are licensed for personal, non-commercial use under CC BY-NC 4.0. With Pro you get the full prompt, the demo source code, and the right to adapt the Kanban board for paying clients or your own product.

### How do I build an elastic kanban column drag card website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add elastic-kanban-column-drag-card, replace [BRAND], [BOARD_TITLE], [SPRINT_CODE] and [QUICK_ADD_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Elastic Kanban Column Drag Card website template demo?
The Design system sprint board case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Elastic Kanban Column Drag Card website template use?
Elastic Kanban Column Drag Card is a single-page website template tailored for data & metrics and showcasing work, built with React and Tailwind CSS and drag & physics, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Elastic Kanban Column Drag Card website template free to use?
Elastic Kanban Column Drag Card is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Elastic Kanban Column Drag Card website template work on mobile?
Yes. Every Elastic Kanban Column Drag Card build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Elastic Kanban Column Drag Card on VibeFather](https://vibefather.ai/templates/elastic-kanban-column-drag-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
