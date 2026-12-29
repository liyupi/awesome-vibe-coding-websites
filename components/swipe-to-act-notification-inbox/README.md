# Swipe-to-Act Notification Inbox <sup>PRO</sup>

> Frosted porcelain notification popover with pointer swipe-to-archive and mark-read, hover buttons, undo banner, and ticks.

<a href="https://vibefather.ai/components/swipe-to-act-notification-inbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/swipe-to-act-notification-inbox/e68403f8-8b17-419e-9b48-c5411af4fc60/webp.842bcade7e.webp" width="100%" alt="Swipe-to-Act Notification Inbox — Tactile Glass Swipe-to-Act Notification UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/swipe-to-act-notification-inbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Swipe-to-Act Notification Inbox is a tactile frosted-porcelain standalone notification center built for modern SaaS workspaces, collaborative editors, and web apps. Centered cleanly on a uniform crisp porcelain studio canvas with zero surrounding headers, navbars, marketing copy, or footers, the floating glass popover opens populated with six realistic workspace alerts across comments, mentions, deployment checks, and review approvals. At the top sit animated All, Unread, and Mentions segmented tabs alongside a live unread badge counter and a one-click Mark all read action that sweeps smoothly across unread items. Every notification row supports genuine pointer-captured horizontal drag gestures—swiping left uncovers a warm amber Archive tray while swiping right reveals an emerald Mark-Read tray with physical threshold detent—paired with crisp hover action buttons for effortless desktop mouse and keyboard triage. Archiving any row collapses its height cleanly without layout jump and raises an inline bottom undo banner reading Archived · Undo so users can recover items instantaneously. Subtle gesture-gated Web Audio tactile ticks mark swipe thresholds, tab clicks, and batch sweeps. Built in React, TypeScript, and Tailwind CSS with self-hosted Plus Jakarta Sans, Inter, and JetBrains Mono fonts and zero remote assets, it folds mute controls, incoming alert simulation, and a clean copyable shadcn and Tailwind React TypeScript snippet into a collapsed bottom-right corner pill carrying data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Glass, Minimal, Tactile |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/swipe-to-act-notification-inbox.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/swipe-to-act-notification-inbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/swipe-to-act-notification-inbox?case=e68403f8-8b17-419e-9b48-c5411af4fc60&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/swipe-to-act-notification-inbox/e68403f8-8b17-419e-9b48-c5411af4fc60/shot_desktop.b008725fdc.webp" width="100%" alt="Swipe-to-Act Notification Inbox — Design workspace inbox, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design workspace inbox</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/swipe-to-act-notification-inbox?case=e68403f8-8b17-419e-9b48-c5411af4fc60&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Collaborative SaaS Brand | Vesper Desk |
| `[INBOX_TITLE]` | Popover Header Heading | Notifications |
| `[WORKSPACE_TAG]` | Active Workspace Pill Label | design-systems |
| `[SWIPE_HINT]` | Subtle Footer Gesture Hint | Swipe left to archive · right to mark read |
| `[EMPTY_LABEL]` | Empty Tab Copy | All caught up in this view |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/swipe-to-act-notification-inbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A collaborative editor team: set [BRAND] to your product, rewrite the six alerts as comment and mention activity, and keep the Mentions tab as the default triage view.
- A developer tool for deploy alerts: replace the rows with build and deployment check messages, and point the Archive tray at your own notification log.
- A design system team shipping a component library: keep [INBOX_TITLE] as Notifications, set [WORKSPACE_TAG] to your repo name, and publish the copyable snippet as your starter.
- A mobile app companion inbox: shorten [SWIPE_HINT] to a single gesture line, keep the hover buttons for desktop, and lean on the undo banner for touch recovery.

## FAQ

### How do I change the brand name, inbox title and workspace label in the Swipe-to-Act Notification Inbox?
The Swipe-to-Act Notification Inbox prompt exposes five variables: [BRAND] for the product name shown in the document title and notification rows, [INBOX_TITLE] for the popover heading, [WORKSPACE_TAG] for the monospace workspace pill, [SWIPE_HINT] for the footer gesture legend, and [EMPTY_LABEL] for the zero-state copy. Set each one before you run the prompt, and every label, document title and exported snippet updates together.

### Can I use the Swipe-to-Act Notification Inbox in a client project or a commercial SaaS app?
The Swipe-to-Act Notification Inbox is a Pro template, so commercial and client use is covered, and the full prompt plus the demo source code come with Pro membership. Free templates on VibeFather are limited to personal, non-commercial use under CC BY-NC 4.0, while every DESIGN.md on the site is free to read regardless of which template it belongs to.

### How do I add my own notifications and teammate names to the swipeable inbox?
All notification copy lives in one content file, so you replace the six fictional workspace alerts there with your own comments, mentions, deployment checks and review approvals. Each row carries a monogram, a category badge, a relative timestamp and an unread flag, and the inbox ships with four unread items and two read items so the unread pill and the All, Unread and Mentions tabs filter meaningfully from the first load.

### Does the swipe-to-archive gesture work with a mouse, or only on touchscreens?
The Swipe-to-Act Notification Inbox uses pointer-captured horizontal drags, so swiping left past the threshold archives a row and swiping right marks it read with a mouse, trackpad or finger. Each row also carries hover and focus action buttons for mark read and archive, so keyboard and mouse users can triage without dragging at all.

### What do the tactile sounds in the notification inbox do, and can I turn them off?
The Swipe-to-Act Notification Inbox synthesizes soft Web Audio ticks with no external audio files: a detent when a swipe crosses the commit threshold, a settle tone on archive, a ping on mark read, a click on tab switches and a cascading sweep on Mark all read. Sounds only start after your first interaction, and the Mute toggle in the corner capsule silences them.

### How do I install or reuse the Swipe-to-Act Notification Inbox UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/swipe-to-act-notification-inbox.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add swipe-to-act-notification-inbox) and replace [BRAND], [INBOX_TITLE], [WORKSPACE_TAG] and [SWIPE_HINT] inside Claude Code, Cursor, or Codex.

### Does Swipe-to-Act Notification Inbox work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Swipe-to-Act Notification Inbox includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Swipe-to-Act Notification Inbox component free or Pro?
You can play with the live Swipe-to-Act Notification Inbox demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Swipe-to-Act Notification Inbox on VibeFather](https://vibefather.ai/components/swipe-to-act-notification-inbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
