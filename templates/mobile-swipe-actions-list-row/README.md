# Mobile Swipe Actions List Row

> Zero-chrome mobile swipe-to-act list component with spring-expanding action trays, elastic full-swipe thresholds, and undo.

<a href="https://vibefather.ai/templates/mobile-swipe-actions-list-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-swipe-actions-list-row/d7bbb606-8bb4-4ee4-9663-331e8be1f7cb/webp.7962d87d0d.webp" width="100%" alt="Mobile Swipe Actions List Row — Tactile Mobile Swipe-to-Act List Component built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-swipe-actions-list-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Swipe Actions List Row is a standalone interactive UI primitive built for mobile-first web apps, triage inboxes, dispatch queues, and task lists that demand native-feeling horizontal gesture physics in the browser. Presented on a pure solid studio daylight backdrop with zero outer headers, navigation chrome, or marketing copy, the component centers a sleek single-column card holding four crisp inbox and order rows divided by razor-thin one-pixel hairlines. Dragging any row left with mouse or touch smoothly glides the foreground surface to unveil proportionally expanding Pin, Archive, and Delete action pills colored in vivid amber, indigo, and coral. Pulling past the elastic full-swipe threshold snaps the coral delete tray across the full reveal zone with an unmistakable tactile detent and collapses the row smoothly upon release. Dragging right uncovers an emerald Read and Done tray alongside a warm Starred toggle, giving every item bidirectional gesture utility while automatically closing any previously open sibling row. Every destructive or triage action surfaces a sleek floating Undo toast pill with timed recovery directly beneath the list, paired with a quick Restore Demo trigger whenever rows have been dismissed so visitors can test every gesture repeatedly without refreshing. All sample rows, gesture labels, spring physics presets, and color tokens live in a clean content module, while a minimal bottom-right Controls and Code pill lets developers tune spring tension, adjust full-swipe thresholds, toggle synthesized Web Audio detents, and copy the standalone React and Tailwind source.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), [App Landing](../../types/app-landing.md) |
| Style | [Calm Modular Workspace](../../styles/calm-workspace.md), [Minimal](../../styles/minimal.md), [Frosted Daylight Product](../../styles/frosted-daylight.md) |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-swipe-actions-list-row?case=d7bbb606-8bb4-4ee4-9663-331e8be1f7cb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-swipe-actions-list-row/d7bbb606-8bb4-4ee4-9663-331e8be1f7cb/shot_desktop.1a75cf5af8.webp" width="100%" alt="Mobile Swipe Actions List Row — Studio Dispatch Inbox, built by GPT-6.3 Astra in Codex"></a><br>
<b>Studio Dispatch Inbox</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/mobile-swipe-actions-list-row?case=d7bbb606-8bb4-4ee4-9663-331e8be1f7cb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Copy [prompt.md](prompt.md), or run `npx vibefather add mobile-swipe-actions-list-row` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a mobile swipe actions list row website template with AI?
Copy the prompt from this page or run npx vibefather add mobile-swipe-actions-list-row, replace [BRAND], [LIST_TITLE], [PRIMARY_SWIPE_ACTION] and [SECONDARY_SWIPE_ACTION] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile Swipe Actions List Row website template demo?
The Studio Dispatch Inbox case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile Swipe Actions List Row website template use?
Mobile Swipe Actions List Row is a single-page website template tailored for showcasing work and product launches, built with React and Tailwind CSS and drag & physics, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Mobile Swipe Actions List Row website template for a client or a business?
The Mobile Swipe Actions List Row website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Mobile Swipe Actions List Row website template work on mobile?
Yes. Every Mobile Swipe Actions List Row build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile Swipe Actions List Row on VibeFather](https://vibefather.ai/templates/mobile-swipe-actions-list-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
