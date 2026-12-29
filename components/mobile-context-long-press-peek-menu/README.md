# Mobile Context Long-Press Peek Menu <sup>PRO</sup>

> Zero-chrome obsidian glass mobile long-press peek menu lifting a focused tile over a blurred backdrop.

<a href="https://vibefather.ai/components/mobile-context-long-press-peek-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-context-long-press-peek-menu/8b7e831f-4422-4ec9-9d87-bf053a782d36/webp.458c88d05e.webp" width="100%" alt="Mobile Context Long-Press Peek Menu — Dark Glass Mobile Long-Press Peek Menu built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-context-long-press-peek-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Context Long-Press Peek Menu is a standalone, zero-chrome dark-glass interaction component engineered for mobile media vaults, photo galleries, asset managers, and precision dark SaaS companions. Centered cleanly on a deep obsidian studio canvas (#090B10) with zero outer navigation bars, marketing headers, page footers, or fake commercial phone bezels, the component mounts inside a precision dark mobile gallery container housing four bespoke, code-drawn procedural media tiles. Opening directly in its signature active Peek state so visitors immediately experience its spatial hierarchy, the focused tile rises cleanly above a frosted blurred backdrop with spring scale elevation, luminous specular border framing, and an expanding subtle haptic pulse ring. Directly below the elevated tile floats a translucent smoked-glass grouped action sheet organized into a primary utility group (Pin, Share, Duplicate, Archive) and a separated crimson destructive group (Delete), each with crisp Lucide icons, tactile hover/press states, and real working mutations backed by subtle floating confirmation and Undo toasts. Dismissing the menu smoothly returns the tile to the dark 2x2 library grid, where users can long-press any tile (with smooth pre-pop compression and subtle radial hold feedback) or tap-to-peek to lift a new asset with optional synthesized Web Audio micro-haptic pulse feedback. A single compact dark-glass Controls and Code pill pinned strictly at the bottom-right corner with data-vf-stage-chrome lets developers toggle peek focus across tiles, switch trigger modes, adjust long-press hold latency and backdrop blur, restore tiles, or copy clean reusable TSX and CSS snippets.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Precision Dark SaaS, Glass, Dark |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-context-long-press-peek-menu.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-context-long-press-peek-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-context-long-press-peek-menu?case=8b7e831f-4422-4ec9-9d87-bf053a782d36&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-context-long-press-peek-menu/8b7e831f-4422-4ec9-9d87-bf053a782d36/shot_desktop.d53034d4a6.webp" width="100%" alt="Mobile Context Long-Press Peek Menu — KinoVault dark media reels, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>KinoVault dark media reels</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-context-long-press-peek-menu?case=8b7e831f-4422-4ec9-9d87-bf053a782d36&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Invented mobile media vault brand | KinoVault |
| `[LIBRARY_TITLE]` | Media library collection heading | Color Grading Reels |
| `[FEATURED_ASSET]` | Default peek-focused media filename | Nocturne Horizon.mov |
| `[ASSET_SPEC]` | Focused media technical spec | 4K RAW · 01:42 · 186 MB |
| `[COLLECTION_META]` | Library summary caption | 4 Studio Clips · Local Cache |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-context-long-press-peek-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A photo-sharing app team: set [BRAND] and [LIBRARY_TITLE] to your album name, then replace the four procedural tiles with your own media and keep the grouped action sheet as is.
- A design-system team documenting gestures: relabel [FEATURED_ASSET] and [ASSET_SPEC] with your own component names and specs so the peek menu doubles as an internal interaction reference.
- A video editing or asset manager product: tune [COLLECTION_META] to your cache or storage status and rename Pin and Archive to match your library's real actions.
- A portfolio for a motion designer: set [BRAND] to your studio name, point the tiles at your reels, and use the Share action to open your contact or booking link.

## FAQ

### What does the Mobile Context Long-Press Peek Menu actually do when it loads?
The Mobile Context Long-Press Peek Menu opens in its active Peek state, so the focused tile rises above a frosted blurred backdrop while a smoked-glass action sheet floats beneath it. That sheet groups Pin, Share, Duplicate and Archive, with Delete separated in crimson. Dismissing the menu returns the tile to a dark 2x2 library grid where you can long-press or tap any tile to lift it.

### How do I change the long-press hold time and the backdrop blur on this peek menu?
The pinned Controls and Code pill in the bottom-right corner of the Mobile Context Long-Press Peek Menu lets you switch trigger modes between Long-Press plus Tap and Long-Press Only, choose hold-duration presets of 220ms, 350ms or 550ms, and adjust backdrop blur intensity. The same pill toggles peek focus across tiles, restores tiles, and copies the TSX and CSS snippets.

### Do the action sheet buttons in the peek menu really work, or are they just visuals?
The action sheet in the Mobile Context Long-Press Peek Menu performs real mutations. Pin, Share, Duplicate and Archive apply to the lifted tile, Delete removes it, and each action is confirmed by a subtle floating toast with an Undo option, so you can restore a tile. The four procedural dark-studio media tiles are code-drawn, so there are no image files to replace before you start.

### How do I add a haptic pulse sound to a long-press menu built with AI?
The Mobile Context Long-Press Peek Menu includes a Web Audio pulse synthesizer that plays an ultra-soft low-frequency 115Hz pop when a tile lifts and a crisp micro-click when an action is selected, with an optional vibration fallback. Sound starts only after the first user gesture and stays silent while muted, so the menu never plays audio on page load.

### Can I use this peek menu component inside my own app or client project?
The Mobile Context Long-Press Peek Menu is a Pro template, so commercial and client use requires Pro membership. Pro members see the full prompt and get the demo source code, and the pinned Controls and Code pill copies clean TSX and CSS snippets you can drop into your own React and Tailwind CSS project. Free templates and every DESIGN.md are free for personal, non-commercial use.

### How do I install or reuse the Mobile Context Long-Press Peek Menu UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-context-long-press-peek-menu.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-context-long-press-peek-menu) and replace [BRAND], [LIBRARY_TITLE], [FEATURED_ASSET] and [ASSET_SPEC] inside Claude Code, Cursor, or Codex.

### Does Mobile Context Long-Press Peek Menu work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Context Long-Press Peek Menu includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Context Long-Press Peek Menu component free or Pro?
You can play with the live Mobile Context Long-Press Peek Menu demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Context Long-Press Peek Menu on VibeFather](https://vibefather.ai/components/mobile-context-long-press-peek-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
