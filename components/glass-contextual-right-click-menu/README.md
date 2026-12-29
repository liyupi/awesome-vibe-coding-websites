# Glass Contextual Right-Click Menu <sup>PRO</sup>

> Translucent midnight glass right-click menu with spring spawn, shortcuts, hover submenu, color tags, and click audio.

<a href="https://vibefather.ai/components/glass-contextual-right-click-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/glass-contextual-right-click-menu/f3f59bfb-7243-4c71-93b3-cd65a461577f/webp.cc8484bfa0.webp" width="100%" alt="Glass Contextual Right-Click Menu — Dark Glass Contextual Right-Click Menu UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/glass-contextual-right-click-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Glass Contextual Right-Click Menu is a standalone pure-stage refractive UI component floating over a deep midnight obsidian canvas. Showcased open and dead-center on initial load so every specular rim detail is immediately legible, the menu also listens for true right-click gestures across the entire stage—re-spawning smoothly at the pointer coordinates with spring scale physics and automatic viewport clamping. Inside its translucent frosted shell, hairline glass dividers organize precision action groups with monospace keyboard shortcuts for Copy, Duplicate, Export, and Lock, alongside an interactive hoverable and keyboard-navigable nested submenu under Export As offering PNG, SVG, and JSON formats with smart edge-flipping on desktop and overflow-free inline expansion on mobile. A compact row of six jewel-toned color tag dots updates the active layer indicator live, while a crimson-highlighted destructive action row provides safe confirmation feedback with undo. Built in React, TypeScript, and Tailwind CSS with self-hosted typography and gesture-gated Web Audio optical hover and click tones, the component isolates demo controls, audio mute, and a clean copyable shadcn and Tailwind React TypeScript snippet inside a collapsed bottom-right corner capsule carrying data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Glass, Dark, Minimal |
| Effects | Micro-interactions, Cursor Effects, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/glass-contextual-right-click-menu.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/glass-contextual-right-click-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/glass-contextual-right-click-menu?case=f3f59bfb-7243-4c71-93b3-cd65a461577f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/glass-contextual-right-click-menu/f3f59bfb-7243-4c71-93b3-cd65a461577f/shot_desktop.3e1f07376b.webp" width="100%" alt="Glass Contextual Right-Click Menu — Design canvas menu, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design canvas menu</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/glass-contextual-right-click-menu?case=f3f59bfb-7243-4c71-93b3-cd65a461577f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Creative Tool Name | Vespera Studio |
| `[TARGET_OBJECT]` | Selected Layer Context Label | Hero Frame · Glass Card |
| `[SUBMENU_LABEL]` | Nested Submenu Trigger Label | Export As |
| `[TAG_ROW_LABEL]` | Color Tag Selector Row Label | Color Tag |
| `[DESTRUCTIVE_LABEL]` | Destructive Action Label | Delete Layer |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/glass-contextual-right-click-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A design-tool startup: set the brand to your product, point the layer label at your canvas objects and rename the export options to your file formats.
- A creative studio portfolio: use the menu as a showcase piece, set the target label to your project name and replace the destructive row with a contact action.
- A SaaS dashboard builder: swap the color tag row for status labels and change the export submenu to report or CSV downloads.
- A frontend team's component library: keep the six color dots as theme tokens and label the submenu with your design system's asset exports.

## FAQ

### Can I use the Glass Contextual Right-Click Menu template in a commercial product or client project?
Commercial and client use of the Glass Contextual Right-Click Menu template needs Pro. The template is a Pro listing: its brief, stack and variables are public, while the full prompt and the demo source code come with Pro membership. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use under CC BY-NC 4.0.

### What does the right-click menu actually do when I right-click on the canvas?
The Glass Contextual Right-Click Menu listens for right-click anywhere on the midnight obsidian stage, blocks the browser's native menu, and re-spawns the translucent glass menu at the pointer with a spring pop animation, clamped inside the viewport with safe padding. The menu is already open and centered on load, and clicking the empty backdrop reveals a quiet pill so you can reopen it with another right-click.

### How do the nested Export As submenu and keyboard shortcuts work in this menu?
The Export As row in the Glass Contextual Right-Click Menu opens a nested glass flyout with PNG, SVG and JSON options on hover, click or ArrowRight, using a forgiving hover bridge so the pointer can cross the gap without closing it. Shortcuts such as Copy, Duplicate, Lock Position and the destructive action are listed in monospace and also work live, updating an inline feedback pill.

### Is the menu sound on by default, and can I turn it off?
The Glass Contextual Right-Click Menu synthesizes its hover ticks, glass chime and spring pop with the Web Audio API, with no audio files, and only starts after your first gesture on the page. A mute toggle sits in the collapsed bottom-right corner capsule alongside the Controls popover and the code drawer, so you can silence the effects without touching the menu itself.

### What do I need to change to rebrand the Glass Contextual Right-Click Menu for my own tool?
The Glass Contextual Right-Click Menu prompt exposes five variables: the brand name, the selected layer label in the menu header, the submenu trigger label, the color tag row label and the destructive action label. Set them to your product's wording and rewrite any matching copy in the content file, while the glass shell, dividers, tag dots and motion stay as described.

### How do I install or reuse the Glass Contextual Right-Click Menu UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/glass-contextual-right-click-menu.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add glass-contextual-right-click-menu) and replace [BRAND], [TARGET_OBJECT], [SUBMENU_LABEL] and [TAG_ROW_LABEL] inside Claude Code, Cursor, or Codex.

### Does Glass Contextual Right-Click Menu work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Glass Contextual Right-Click Menu includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Glass Contextual Right-Click Menu component free or Pro?
You can play with the live Glass Contextual Right-Click Menu demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Glass Contextual Right-Click Menu on VibeFather](https://vibefather.ai/components/glass-contextual-right-click-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
