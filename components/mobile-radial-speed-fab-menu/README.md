# Mobile Radial Speed FAB Menu

> Zero-chrome frosted daylight mobile quarter-arc speed-dial FAB fanning 4 spring-staggered quick actions.

<a href="https://vibefather.ai/components/mobile-radial-speed-fab-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-radial-speed-fab-menu/a5063e01-be51-4860-837b-72123b7bc497/webp.cfb6b813cd.webp" width="100%" alt="Mobile Radial Speed FAB Menu — Frosted Daylight Mobile Quarter-Arc FAB Menu built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-radial-speed-fab-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Radial Speed FAB Menu is a standalone, zero-chrome frosted-daylight UI component built for mobile note apps, quick-capture utilities, and playful modern glass interfaces. Centered cleanly on a bright porcelain daylight studio canvas (#F5F7FA) with zero outer navigation bars, hero text, page footers, or commercial phone frames, the component mounts inside a crisp translucent capture card and opens directly in its signature fanned-out expanded state so visitors immediately see the quarter-arc choreography. A luminous cobalt floating action button rotates smoothly 45 degrees from a tactile plus into a close trigger while launching four spring-staggered frosted glass action bubbles — Scan, Voice, Note, and Camera — along a mathematically balanced 90-degree arc over a softly blurred canvas scrim. Each frosted orb carries its own playful accent tint, crisp floating glass pill label, hover lift, and optional synthesized Web Audio pentatonic pop sound. Selecting any radial action smoothly retracts the arc, appends a real interactive capture snippet to the live list, and presents a buoyant frosted confirmation toast with instant Undo support. A single compact frosted-daylight Controls and Code pill anchored strictly at bottom-right with data-vf-stage-chrome lets developers toggle arc expansion, mirror corner placement between bottom-right and bottom-left, adjust orbit radius and spring bounce feel, mute sound, and copy clean self-contained React and TypeScript code.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Glass, Frosted Daylight Product, Playful |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-radial-speed-fab-menu.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-radial-speed-fab-menu?case=a5063e01-be51-4860-837b-72123b7bc497&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-radial-speed-fab-menu/a5063e01-be51-4860-837b-72123b7bc497/shot_desktop.3f9ab8521c.webp" width="100%" alt="Mobile Radial Speed FAB Menu — PebblePad quick capture FAB, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>PebblePad quick capture FAB</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-radial-speed-fab-menu?case=a5063e01-be51-4860-837b-72123b7bc497&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional quick-capture app brand | PebblePad |
| `[BOARD_TITLE]` | Capture workspace card heading | Field Capture |
| `[ITEMS_META]` | Saved snippets count subtitle | 3 Saved Snippets · Synced |
| `[PRIMARY_ACTION]` | First quick-action label on the arc | Scan |
| `[TOAST_PREFIX]` | Selection toast prefix text | Captured |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/mobile-radial-speed-fab-menu.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add mobile-radial-speed-fab-menu`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A habit-tracking app: set the brand to your tracker, rename the first action to Log, and swap the capture snippets for habit entries with relative timestamps.
- A field-inspection tool: replace Scan, Voice, Note and Camera with photo, dictation, note and video actions and change the toast prefix to Logged.
- A design-system showcase: keep the frosted daylight canvas, point the card heading at your component name, and use the Controls pill to demonstrate radius and bounce presets.
- A personal journaling utility: set the heading to Journal, change the status line to entries saved, and tint the four action bubbles to match your own palette.

## FAQ

### What can I change in the Mobile Radial Speed FAB Menu prompt without breaking the arc?
The Mobile Radial Speed FAB Menu prompt exposes five variables: the brand name, the workspace card heading, the saved-snippets status line, the label of the first quick action, and the toast prefix. Change those and rewrite the matching headline and label copy. The four radial actions, the 90-degree arc, the radius and the spring presets are described in the brief and stay as they are unless you edit the brief itself.

### Can I reorder or rename the four quick actions on the radial arc?
Yes. The Mobile Radial Speed FAB Menu brief defines four radial actions with their own pastel-glass icon colors and snippet templates, and only the first one is a variable. To reorder or rename them, edit the action definitions in the content file, keep four items so the arc stays evenly spaced, and give each one an icon from the icon library and a short label that fits the floating pill.

### How do I change the arc radius, spring bounce or corner placement of the FAB?
The Mobile Radial Speed FAB Menu includes a compact Controls and Code pill anchored at bottom-right. It toggles arc expansion, mirrors the corner between bottom-right and bottom-left, adjusts the orbit radius and spring bounce feel, mutes the synthesized sound, and copies self-contained React and TypeScript code. The default arc radius is 132px with 50px action bubbles, and the bounce switches between Playful Bounce and Crisp Snappy presets.

### Does the Mobile Radial Speed FAB Menu make sound, and can I turn it off?
The Mobile Radial Speed FAB Menu synthesizes playful spring pops with the Web Audio API, activated lazily after the first user gesture: a rising four-note pentatonic cascade when the arc fans open, a soft descending tuck on close, and a chime when an action is selected. The Controls pill includes a mute toggle, and all motion falls back to instant transitions under reduced-motion preferences.

### Is the Mobile Radial Speed FAB Menu prompt free to use?
The Mobile Radial Speed FAB Menu prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs Pro, which also unlocks the full prompt and the source code of the demos. The live demo was built by Claude Opus 5.6 in Claude Code, and you can add the template to a project with the VibeFather CLI.

### How do I install or reuse the Mobile Radial Speed FAB Menu UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-radial-speed-fab-menu.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add mobile-radial-speed-fab-menu) and replace [BRAND], [BOARD_TITLE], [ITEMS_META] and [PRIMARY_ACTION] inside Claude Code, Cursor, or Codex.

### Does Mobile Radial Speed FAB Menu work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Radial Speed FAB Menu includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Mobile Radial Speed FAB Menu in personal and commercial projects?
Mobile Radial Speed FAB Menu's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Radial Speed FAB Menu on VibeFather](https://vibefather.ai/components/mobile-radial-speed-fab-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
