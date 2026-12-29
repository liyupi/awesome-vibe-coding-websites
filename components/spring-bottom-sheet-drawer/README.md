# Spring Bottom Sheet Drawer <sup>PRO</sup>

> Pure studio white spring bottom-sheet drawer with 40/65/90% snap detents, rubber-band drag, and Copy TSX.

<a href="https://vibefather.ai/components/spring-bottom-sheet-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/spring-bottom-sheet-drawer/dbad17c3-ac9f-4d05-8ff9-9bb7f1f8c85c/webp.7774aa14a0.webp" width="100%" alt="Spring Bottom Sheet Drawer — Physics Spring Bottom Sheet Drawer UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/spring-bottom-sheet-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Spring Bottom Sheet Drawer is a pure-stage atomic UI component showcase built on an uncluttered studio white canvas that places a single sculptural floating interactive bottom-sheet drawer dead center at heroic scale. Designed for frontend engineers, mobile-web product teams, and design engineers crafting tactile gesture surfaces in React, the showcase eliminates top navigation bars, permanently open preset panels, and page footers so the physical sheet mechanics take complete focus on first paint. The drawer opens immediately at a balanced 58 percent resting detent inside an architectural frameless preview card, making its machined grab handle, clickable 40, 65, and 90 percent snap detent controls, and crisp action rows immediately playable. Dragging the handle upward past the 90 percent ceiling engages logarithmic rubber-band over-stretch resistance before springing smoothly back into place, while dragging downward or flicking with momentum smoothly dismisses the sheet and restores the underlying workspace scene. As the sheet moves, the depth backdrop scales down, shifts subtly, and adjusts its scrim attenuation in continuous real time. Once dismissed, a centered Re-open Sheet pill appears immediately so visitors can test open, drag, snap, and dismiss loops endlessly across desktop and mobile viewports. In the bottom-right corner, one compact floating translucent pill stays collapsed by default and opens either a floating glass Controls popover with one unified four-finish switcher, live spring stiffness, damping, and rubber-band sliders, and a gesture-gated Web Audio SFX toggle, or a slide-over Code drawer delivering self-contained React 19 and Tailwind CSS 4 TSX ready for one-click copy. All brand copy, labels, and accent tokens live in a single content file for fast adaptation.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Minimal, Swiss, Glass |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + motion + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/spring-bottom-sheet-drawer.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/spring-bottom-sheet-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/spring-bottom-sheet-drawer?case=dbad17c3-ac9f-4d05-8ff9-9bb7f1f8c85c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/spring-bottom-sheet-drawer/dbad17c3-ac9f-4d05-8ff9-9bb7f1f8c85c/shot_desktop.c5e8c46292.webp" width="100%" alt="Spring Bottom Sheet Drawer — Document share sheet drawer, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Document share sheet drawer</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/spring-bottom-sheet-drawer?case=dbad17c3-ac9f-4d05-8ff9-9bb7f1f8c85c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Invented studio product name | Vellum |
| `[WORKSPACE_LABEL]` | Backdrop workspace header title | Vellum Drafts |
| `[SHEET_TITLE]` | Bottom sheet header heading | Share & Export |
| `[PRIMARY_ACTION]` | Featured first action row label | Publish Live Link |
| `[ACCENT_HEX]` | Primary interactive accent hex | #2563EB |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/spring-bottom-sheet-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A mobile file-sharing app: set the sheet title to Share File, swap the action rows for copy link, download and email, and point the accent hex at your product color.
- A design system team: keep the 40, 65 and 90 percent detents, rename the workspace label to your component library, and use the Copy TSX output as the documented reference implementation.
- A subscription tool: rename the primary action to Manage Plan, add rows for pause, upgrade and cancel, and use the 90 percent detent for the full settings list.
- A portfolio or product launch page: set the brand name to your studio, change the sheet title to Get in Touch, and replace the action rows with contact and booking links.

## FAQ

### What exactly does the Spring Bottom Sheet Drawer template show on first load?
The Spring Bottom Sheet Drawer opens on a studio white canvas with the sheet already resting at its 58 percent detent, so the machined grab handle, the 40, 65 and 90 percent snap detent pills and the action rows are playable immediately. Dragging upward past the 90 percent ceiling engages rubber-band over-stretch, and dismissing the sheet reveals a centered Re-open Sheet pill so you can repeat the loop.

### How do I copy the drawer component into my own React project?
Open the collapsed floating pill in the bottom-right corner and choose Code to slide open a drawer with the standalone React and Tailwind CSS component, then use the one-click Copy TSX button. The component takes typed props for open state, initial detent, snap detents, stiffness, damping, rubber resistance, accent color and finish, with no demo chrome attached.

### Can I tune the spring physics and sound inside the Spring Bottom Sheet Drawer template?
Yes. The glass Controls popover in the bottom-right pill holds one unified four-finish switcher, live spring stiffness, damping and rubber-band sliders, plus a Web Audio sound toggle that only activates after a gesture. Adjusting the sliders changes how the sheet snaps between the 40, 65 and 90 percent detents and how it resists over-stretch at the top.

### Where do I change the brand name and action labels in the Spring Bottom Sheet Drawer?
All copy lives in one content file, including the brand name, the workspace label shown on the scaled backdrop, the sheet title, the primary action row label, the accent hex token and the sample action rows. Editing those values updates both the live sheet and the generated Copy TSX output, so the exported component matches what you see on screen.

### What should I check before using the Spring Bottom Sheet Drawer in a client project?
The Spring Bottom Sheet Drawer is a Pro template, so commercial and client work needs Pro access, which also includes the demo source code. Before shipping, test drag and flick dismissal on a real touch device, confirm the reduced-motion behavior reads well, and replace the sample action rows with your own share or export steps.

### How do I install or reuse the Spring Bottom Sheet Drawer UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/spring-bottom-sheet-drawer.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add spring-bottom-sheet-drawer) and replace [BRAND], [WORKSPACE_LABEL], [SHEET_TITLE] and [PRIMARY_ACTION] inside Claude Code, Cursor, or Codex.

### Does Spring Bottom Sheet Drawer work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Spring Bottom Sheet Drawer includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Spring Bottom Sheet Drawer component free or Pro?
You can play with the live Spring Bottom Sheet Drawer demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Spring Bottom Sheet Drawer on VibeFather](https://vibefather.ai/components/spring-bottom-sheet-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
