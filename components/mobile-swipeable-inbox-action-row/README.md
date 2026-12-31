# Mobile Swipeable Inbox Action Row <sup>PRO</sup>

> Zero-chrome warm-paper dual-threshold swipeable inbox stack with rubber-band spring physics, height collapse, and Undo toast.

<a href="https://vibefather.ai/components/mobile-swipeable-inbox-action-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-swipeable-inbox-action-row/1b3a2b45-7dd9-4bdd-a25b-a3c6cbe14e44/webp.66f9809158.webp" width="100%" alt="Mobile Swipeable Inbox Action Row — Minimal Tactile Swipeable Inbox Row Stack built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-swipeable-inbox-action-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Swipeable Inbox Action Row is a standalone, zero-chrome tactile mobile gesture component crafted for email clients, priority message feeds, and productivity triage tools. Centered on a pure crisp-white minimalist studio canvas (#FFFFFF) with zero outer navigation bars, marketing headings, sidebars, page footers, or commercial smartphone frames, the warm-paper card stack opens with five editorial message rows in authentic mobile proportions and an unmistakable swipe-reveal preview on the second row so the dual-threshold mechanic reads at a glance. Dragging any row horizontally with mouse or touch engages custom rubber-band spring physics and progressive two-stage color reveals: pulling right crosses Stage 1 for warm amber Pin and Stage 2 for botanical forest Archive, while pulling left crosses Stage 1 for dusk indigo Snooze and Stage 2 for vermilion Delete. Each threshold boundary fires a snappy icon scale pop and visual detent shift, and committing a dismissive swipe executes a smooth height-and-opacity collapse paired with an instant floating Undo toast pill that cleanly restores the thread to its exact position. Built-in filter tabs, keyboard action shortcuts, Inbox Zero recovery, and an animated Auto-Swipe Demo make every gesture testable on desktop and touchscreens alike. A single collapsed floating Controls and Code pill pinned strictly at bottom-right with data-vf-stage-chrome lets developers tune Stage 1 and Stage 2 drag thresholds, switch spring presets, enable optional Web Audio tactile ticks, and copy self-contained React, Tailwind, and shadcn-compatible TSX code.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Minimal, Tactile, Warm Paper |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-swipeable-inbox-action-row.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-swipeable-inbox-action-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-swipeable-inbox-action-row?case=1b3a2b45-7dd9-4bdd-a25b-a3c6cbe14e44&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-swipeable-inbox-action-row/1b3a2b45-7dd9-4bdd-a25b-a3c6cbe14e44/shot_desktop.fe7c1037e3.webp" width="100%" alt="Mobile Swipeable Inbox Action Row — Vellum Post priority inbox, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Vellum Post priority inbox</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-swipeable-inbox-action-row?case=1b3a2b45-7dd9-4bdd-a25b-a3c6cbe14e44&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional editorial email or messaging product brand | Vellum Post |
| `[INBOX_TITLE]` | Inbox stack header title | Priority Inbox |
| `[STAGE1_RIGHT_LABEL]` | Short right-swipe stage 1 action label | Pin |
| `[STAGE2_RIGHT_LABEL]` | Deep right-swipe stage 2 action label | Archive |
| `[STAGE1_LEFT_LABEL]` | Short left-swipe stage 1 action label | Snooze |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-swipeable-inbox-action-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A freelance designer triaging client messages: set [BRAND] to your studio name, [INBOX_TITLE] to Client Requests, and relabel Stage 2 right from Archive to Done.
- A product team building a support inbox: set [BRAND] to your app, change [STAGE1_RIGHT_LABEL] to Assign and [STAGE1_LEFT_LABEL] to Hold, and replace the sample threads with real ticket subjects.
- A developer documenting a gesture library: keep [BRAND] as Vellum Post, set [INBOX_TITLE] to Gesture Playground, and use the Auto-Swipe Demo to record each threshold behavior.
- A productivity coach teaching inbox zero: set [INBOX_TITLE] to Daily Triage, relabel [STAGE2_RIGHT_LABEL] to Filed, and replace the five sample rows with realistic example messages.

## FAQ

### How do the two-stage swipe actions work in the Mobile Swipeable Inbox Action Row?
Each message row in the Mobile Swipeable Inbox Action Row responds to a horizontal drag with two progressive thresholds. Pulling right crosses Stage 1 for Pin and Stage 2 for Archive; pulling left crosses Stage 1 for Snooze and Stage 2 for Delete. Each threshold fires a snapping icon scale pop and a color reveal, and committing a dismissive swipe collapses the row's height and opacity before an Undo toast appears.

### Can I change the swipe action labels and drag thresholds without editing the code?
The Mobile Swipeable Inbox Action Row exposes a collapsed floating Controls and Code pill at the bottom right. From that pill you can tune the Stage 1 and Stage 2 drag thresholds, switch between the Crisp, Bouncy and Weighted spring presets, and turn the optional Web Audio tactile ticks on or off. The action labels themselves are set as variables in the prompt and content file: Pin, Archive and Snooze by default.

### Does the Mobile Swipeable Inbox Action Row support keyboard shortcuts and reduced motion?
Yes. Focused rows in the Mobile Swipeable Inbox Action Row respond to keyboard shortcuts: P toggles Pin, E archives, S snoozes, Backspace or Delete removes the row, and Cmd/Ctrl+Z restores it. The component also honors the prefers-reduced-motion setting, replacing the spring and collapse animations with instant clean state transitions so the triage flow stays usable for people who turn motion down.

### How do I get the React and Tailwind code for the swipeable inbox row?
The Mobile Swipeable Inbox Action Row is a Pro template, so the full prompt and the demo source code come with Pro membership. You can also add it to a project with the command npx vibefather add mobile-swipeable-inbox-action-row. The floating Controls and Code pill inside the demo lets you copy self-contained React, Tailwind CSS and shadcn-compatible TSX snippets for the swipeable row and its styles.

### Can I use the Mobile Swipeable Inbox Action Row in a client project or commercial email app?
Commercial and client use of the Mobile Swipeable Inbox Action Row requires Pro. The template's brief, stack and variables are shown publicly, and the full prompt plus the demo source code are available to Pro members. Free templates on VibeFather are licensed for personal, non-commercial use only, so if you plan to ship this swipe gesture inside a paid product or for a client, choose Pro.

### How do I install or reuse the Mobile Swipeable Inbox Action Row UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-swipeable-inbox-action-row.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-swipeable-inbox-action-row) and replace [BRAND], [INBOX_TITLE], [STAGE1_RIGHT_LABEL] and [STAGE2_RIGHT_LABEL] inside Claude Code, Cursor, or Codex.

### Does Mobile Swipeable Inbox Action Row work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Swipeable Inbox Action Row includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Swipeable Inbox Action Row component free or Pro?
You can play with the live Mobile Swipeable Inbox Action Row demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Swipeable Inbox Action Row on VibeFather](https://vibefather.ai/components/mobile-swipeable-inbox-action-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
