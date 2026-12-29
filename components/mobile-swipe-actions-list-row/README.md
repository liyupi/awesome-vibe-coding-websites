# Mobile Swipe Actions List Row

> Zero-chrome mobile swipe-to-act list component with spring-expanding action trays, elastic full-swipe thresholds, and undo.

<a href="https://vibefather.ai/components/mobile-swipe-actions-list-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-swipe-actions-list-row/d7bbb606-8bb4-4ee4-9663-331e8be1f7cb/webp.7962d87d0d.webp" width="100%" alt="Mobile Swipe Actions List Row — Tactile Mobile Swipe-to-Act List Component built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-swipe-actions-list-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Swipe Actions List Row is a standalone interactive UI primitive built for mobile-first web apps, triage inboxes, dispatch queues, and task lists that demand native-feeling horizontal gesture physics in the browser. Presented on a pure solid studio daylight backdrop with zero outer headers, navigation chrome, or marketing copy, the component centers a sleek single-column card holding four crisp inbox and order rows divided by razor-thin one-pixel hairlines. Dragging any row left with mouse or touch smoothly glides the foreground surface to unveil proportionally expanding Pin, Archive, and Delete action pills colored in vivid amber, indigo, and coral. Pulling past the elastic full-swipe threshold snaps the coral delete tray across the full reveal zone with an unmistakable tactile detent and collapses the row smoothly upon release. Dragging right uncovers an emerald Read and Done tray alongside a warm Starred toggle, giving every item bidirectional gesture utility while automatically closing any previously open sibling row. Every destructive or triage action surfaces a sleek floating Undo toast pill with timed recovery directly beneath the list, paired with a quick Restore Demo trigger whenever rows have been dismissed so visitors can test every gesture repeatedly without refreshing. All sample rows, gesture labels, spring physics presets, and color tokens live in a clean content module, while a minimal bottom-right Controls and Code pill lets developers tune spring tension, adjust full-swipe thresholds, toggle synthesized Web Audio detents, and copy the standalone React and Tailwind source.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Calm Modular Workspace, Minimal, Frosted Daylight Product |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-swipe-actions-list-row.json` |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-swipe-actions-list-row?case=d7bbb606-8bb4-4ee4-9663-331e8be1f7cb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-swipe-actions-list-row/d7bbb606-8bb4-4ee4-9663-331e8be1f7cb/shot_desktop.1a75cf5af8.webp" width="100%" alt="Mobile Swipe Actions List Row — Studio Dispatch Inbox, built by GPT-6.3 Astra in Codex"></a><br>
<b>Studio Dispatch Inbox</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/components/mobile-swipe-actions-list-row?case=d7bbb606-8bb4-4ee4-9663-331e8be1f7cb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional workspace label | Kestrel Relay |
| `[LIST_TITLE]` | Compact card list heading | Dispatch Inbox |
| `[PRIMARY_SWIPE_ACTION]` | Destructive full-swipe left action label | Delete |
| `[SECONDARY_SWIPE_ACTION]` | Middle left-tray action label | Archive |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/mobile-swipe-actions-list-row.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add mobile-swipe-actions-list-row`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A support triage inbox: set [LIST_TITLE] to Tickets, rename [SECONDARY_SWIPE_ACTION] to Snooze, and swap the four rows for real conversations with unread dots.
- A warehouse dispatch queue: keep the Pin, Archive and Delete trays and replace the sample rows with order codes, courier notes and relative timestamps.
- A personal task and to-do app: change the right-swipe tray to Done and Starred, and load your own tasks with monogram badges instead of sender names.
- A design or development portfolio demo: set [BRAND] to your studio name and use the four rows to show off gesture interactions to potential clients.

## FAQ

### Is the Mobile Swipe Actions List Row template free to use?
The Mobile Swipe Actions List Row template is free, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial and client work needs Pro. The demo is a single page built with React and Tailwind CSS, and the full prompt plus the demo source code come with Pro.

### How do I change the swipe action labels and the inbox rows to match my own app?
The Mobile Swipe Actions List Row template keeps its copy in one content module. Set [BRAND] and [LIST_TITLE] for the workspace and card heading, then rename [PRIMARY_SWIPE_ACTION] (the coral full-swipe action, Delete by default) and [SECONDARY_SWIPE_ACTION] (the indigo middle action, Archive by default). Replace the four sample inbox and order rows with your own items and icons.

### Can I tune the swipe physics and turn off the clicking sounds?
Yes. The Mobile Swipe Actions List Row template has a floating Controls and Code pill in the bottom-right corner. There you can adjust spring tension, change the full-swipe threshold (58 percent left by default), and toggle the synthesized Web Audio detents on or off. The sound only starts after a user gesture, and all motion respects prefers-reduced-motion.

### What happens when someone swipes a row all the way past the threshold?
Dragging past the full-swipe threshold snaps the coral Delete pill across the whole reveal tray with a small icon scale pop and a detent tick, then commits the action and collapses the row when released. Every action shows a floating Undo toast beneath the list, and a Restore Demo button appears once rows are dismissed so you can test the gestures again.

### Does the swipe list work with a mouse as well as touch, and can I copy the component code?
The Mobile Swipe Actions List Row template uses unified pointer events, so dragging works with both mouse and touch, with damped resistance past most of the card width. Open the Controls and Code pill to tune the physics and copy the standalone React and Tailwind source. The component has no backend or external API calls, so the built files can be hosted as static files.

### How do I install or reuse the Mobile Swipe Actions List Row UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-swipe-actions-list-row.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add mobile-swipe-actions-list-row) and replace [BRAND], [LIST_TITLE], [PRIMARY_SWIPE_ACTION] and [SECONDARY_SWIPE_ACTION] inside Claude Code, Cursor, or Codex.

### Does Mobile Swipe Actions List Row work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Swipe Actions List Row includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Mobile Swipe Actions List Row in personal and commercial projects?
Mobile Swipe Actions List Row's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Swipe Actions List Row on VibeFather](https://vibefather.ai/components/mobile-swipe-actions-list-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
