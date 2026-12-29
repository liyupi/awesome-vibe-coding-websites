# Spring Command Palette Dialog <sup>PRO</sup>

> Keyboard-first Cmd+K command palette studio with fuzzy search, gliding highlight, nested pages, and TSX.

<a href="https://vibefather.ai/components/spring-command-palette-dialog?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/spring-command-palette-dialog/105782f4-04d1-4c72-8734-a3b090139d26/webp.c9949cd642.webp" width="100%" alt="Spring Command Palette Dialog — Spring Cmd+K Command Palette Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/spring-command-palette-dialog?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Spring Command Palette Dialog is a standalone atomic UI component studio centered on a generously scaled, keyboard-first quick-action launcher that opens immediately playable on first paint. Designed for frontend engineers, developer-tools builders, and product designers who want a flagship command menu without constructing a full SaaS shell, the stage puts every micro-interaction under glass over a calm, refined backdrop free of distracting ribbons or marketing clutter. Visitors can start typing right away to test real-time subsequence fuzzy search with live highlighted character spans, press Arrow Up and Arrow Down to watch a shared-layout spring highlight glide smoothly across grouped actions, or hit Enter to run commands with crisp execution toast feedback. Built-in nested drill-down pages for Themes, Shortcuts, and Recent activity animate cleanly with directional horizontal spring transitions, breadcrumb back pills, and Escape or Backspace step-back physics. Selecting Themes inside the palette drives the exact same unified Obsidian Studio, Porcelain Daylight, and Tinted Glass surface state as the single top-bar backdrop switcher, avoiding redundant controls. Optional Web Audio API synthesis delivers subtle mechanical navigation ticks and soft execution chimes strictly after an explicit user click. Keyboard keycap badges automatically hide on touch and coarse-pointer screens so the mobile layout at 390 by 844 stays uncluttered while keeping the interactive palette and Copy TSX drawer comfortably accessible. Beneath the dialog, a minimal dock tunes spring stiffness presets, row density, and one-click drill-down demos, while a slide-up code drawer outputs live-parameterized shadcn-compatible React TSX, Tailwind CSS 4 styles, and the zero-dependency fuzzy matcher ready for one-click copy. Swap the workspace brand, placeholder prompt, primary action, and accent color in one centralized content file to adapt the entire studio cleanly.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Minimal, Dark, Glass |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + motion + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/spring-command-palette-dialog.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/spring-command-palette-dialog?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/spring-command-palette-dialog?case=105782f4-04d1-4c72-8734-a3b090139d26&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/spring-command-palette-dialog/105782f4-04d1-4c72-8734-a3b090139d26/shot_desktop.c7b63388ca.webp" width="100%" alt="Spring Command Palette Dialog — Engineering workspace launcher, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Engineering workspace launcher</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/spring-command-palette-dialog?case=105782f4-04d1-4c72-8734-a3b090139d26&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Invented workspace studio name | Meridian |
| `[WORKSPACE_NAME]` | Active workspace context pill | Meridian Core |
| `[SEARCH_PLACEHOLDER]` | Command input placeholder text | Search commands, pages, or themes... |
| `[PRIMARY_ACTION]` | Featured top quick-action label | Deploy Preview Branch |
| `[ACCENT_HEX]` | Primary focus and match highlight hex | #2563EB |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/spring-command-palette-dialog?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A developer-tools team shipping a keyboard-first launcher: set the brand and workspace name, then replace the sample commands with your real deploy, search and settings actions.
- A design-system team documenting a command menu: keep the Themes and Shortcuts pages, point the accent hex at your brand color and swap the recent activity for your own release notes.
- A solo frontend engineer building a portfolio piece: rename the workspace to your studio, change the primary action to a contact or hire command and trim the command list to your projects.
- A product designer prototyping a SaaS shell: use the palette as the entry point, rename the drill-down pages to your settings groups and copy the TSX into your own app.

## FAQ

### Can I drop the Spring Command Palette Dialog into an existing React app without the studio scaffolding?
Yes. The Spring Command Palette Dialog prompt keeps the palette in its own exported module, so you can lift the dialog, the fuzzy matcher and the Motion spring highlight into an existing React project and leave the studio stage behind. The slide-up code drawer also outputs self-contained React TSX with Tailwind CSS styles and the zero-dependency fuzzy matcher ready for one-click copy.

### How does the fuzzy search highlight matched characters inside the command palette?
The Spring Command Palette Dialog runs a deterministic subsequence fuzzy matcher that returns ranked commands plus the index of every matched character, and those spans render highlighted inside each command title and subtitle as you type. The same matcher ships in the copied TSX, so the highlighting behaves the same in your own project without adding a search library.

### What do the nested Themes, Shortcuts and Recent pages inside the palette do?
The Spring Command Palette Dialog includes drill-down sub-pages for Themes, Shortcuts and Recent activity that animate with directional horizontal spring transitions, breadcrumb back pills and Escape or Backspace step-back. Selecting Themes drives the same Obsidian Studio, Porcelain Daylight and Tinted Glass surface state as the top-bar switcher, so there is one theme state rather than two competing controls.

### How do I rebrand the command palette for my own product or developer tool?
Rebranding the Spring Command Palette Dialog happens in one centralized content file: set the brand name, workspace name, search placeholder, featured primary action and accent hex, then replace the sample commands, shortcut rows and recent-activity entries. Because both the live dialog and the generated TSX read from that file, one edit updates the studio and the code you copy out.

### Does the command palette play sounds, and can I turn them off?
The Spring Command Palette Dialog uses Web Audio synthesis for subtle mechanical navigation ticks and soft execution chimes, and those sounds only start after an explicit click on the sound toggle. The toggle lives in the floating Controls popover, so visitors who prefer silence never hear anything, and keyboard keycap badges hide automatically on touch and coarse-pointer screens.

### How do I install or reuse the Spring Command Palette Dialog UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/spring-command-palette-dialog.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add spring-command-palette-dialog) and replace [BRAND], [WORKSPACE_NAME], [SEARCH_PLACEHOLDER] and [PRIMARY_ACTION] inside Claude Code, Cursor, or Codex.

### Does Spring Command Palette Dialog work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Spring Command Palette Dialog includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Spring Command Palette Dialog component free or Pro?
You can play with the live Spring Command Palette Dialog demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Spring Command Palette Dialog on VibeFather](https://vibefather.ai/components/spring-command-palette-dialog?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
